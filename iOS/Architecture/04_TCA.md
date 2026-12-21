# 4. TCA (The Composable Architecture)

> Point-Free가 만든 **단방향 데이터 흐름** 라이브러리. Redux를 Swift답게 만들고, 의존성 관리와 테스트 도구까지 함께 준다.
> 기준: TCA **1.2x** (`@Reducer`, `@ObservableState` 매크로). 1.24~1.26에서 2.0을 준비하며 옛 API(`ViewStore`, `WithViewStore` 등)가 deprecated됐으니, 예전 블로그 코드와 다를 수 있다.

<br>

## 1. 핵심 개념

### MVVM에서 무엇이 불편했나

MVVM의 ViewModel에서는 `load()`, `refresh()`, `delete()`가 **각자 상태를 바꾼다.**
화면이 복잡해지면 "이 값이 왜 이렇게 됐지?"를 추적하기 어렵다.

TCA는 규칙 하나로 이걸 해결한다.
**상태를 바꿀 수 있는 곳은 Reducer 한 곳뿐이고, 상태를 바꾸려면 반드시 Action을 보내야 한다.**

### 구성 요소

| 요소 | 역할 | 러닝 앱 예시 |
|---|---|---|
| **State** | 화면에 필요한 모든 상태 (struct) | `runs`, `isLoading`, `errorMessage` |
| **Action** | 일어날 수 있는 모든 일 (enum) | `onAppear`, `runsLoaded`, `runTapped` |
| **Reducer** | `(State, Action) → State 변경 + Effect`. 유일하게 상태를 바꾸는 곳 | `switch action { ... }` |
| **Effect** | 바깥 세상과의 일 (네트워크, 타이머). 끝나면 Action을 다시 보낸다 | `.run { send in ... }` |
| **Store** | State를 들고 있고, Action을 받아 Reducer를 실행하는 런타임 | `StoreOf<RunListFeature>` |
| **Dependency** | Effect가 쓰는 외부 기능. 테스트에서 갈아끼운다 | `@Dependency(\.runClient)` |

### 단방향 흐름

```mermaid
flowchart LR
    V[View] -- "send(Action)" --> S[Store]
    S --> R[Reducer]
    R -- "State 변경" --> S
    R -- Effect --> E["Effect<br/>(API, DB)"]
    E -- "결과 Action" --> S
    S -. "State 관찰" .-> V

    style R fill:#EFF6FF,stroke:#3B82F6,color:#111827
```

데이터는 **한 방향으로만** 돈다. View는 상태를 직접 바꿀 수 없고, Action을 보낼 뿐이다.

<br>

## 2. 예시 코드: 러닝 기록 목록

### Dependency: 외부 기능을 클로저 묶음으로

```swift
import ComposableArchitecture

struct Run: Equatable, Identifiable, Sendable {
    let id: UUID
    let distance: Double
    let duration: TimeInterval
}

struct RunClient: Sendable {
    var fetchRuns: @Sendable () async throws -> [Run]
}

extension RunClient: DependencyKey {
    static let liveValue = RunClient(
        fetchRuns: { try await RunService().fetchRuns() }
    )
}

extension DependencyValues {
    var runClient: RunClient {
        get { self[RunClient.self] }
        set { self[RunClient.self] = newValue }
    }
}
```

- 프로토콜 대신 **클로저를 프로퍼티로** 가진 struct를 쓰는 게 TCA 스타일이다. 테스트에서 클로저 하나만 바꾸면 된다.
- `@DependencyClient` 매크로를 쓰면 보일러플레이트가 더 줄어든다.
- Clean Architecture와 함께 쓴다면 `liveValue`에서 UseCase를 부르면 된다.

### Feature (State + Action + Reducer)

```swift
@Reducer
struct RunListFeature {
    @ObservableState
    struct State: Equatable {
        var runs: [Run] = []
        var isLoading = false
        var errorMessage: String?
    }

    enum Action {
        case onAppear
        case runsLoaded([Run])
        case runsFailed
        case runTapped(Run.ID)
    }

    @Dependency(\.runClient) var runClient

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .onAppear:
                state.isLoading = true
                state.errorMessage = nil
                return .run { send in
                    let runs = try await runClient.fetchRuns()
                    await send(.runsLoaded(runs))
                } catch: { _, send in
                    await send(.runsFailed)
                }

            case let .runsLoaded(runs):
                state.isLoading = false
                state.runs = runs
                return .none

            case .runsFailed:
                state.isLoading = false
                state.errorMessage = "기록을 불러오지 못했어요"
                return .none

            case .runTapped:
                return .none        // 화면 전환은 부모 Feature가 처리
            }
        }
    }
}
```

- 상태 변경이 **모두 이 `switch` 안에** 있다. "isLoading이 왜 false가 됐지?" → `runsLoaded` 아니면 `runsFailed`. 끝.
- 네트워크는 상태를 직접 바꾸지 않는다. 끝나면 **Action을 다시 보낸다.**

### View

```swift
struct RunListView: View {
    let store: StoreOf<RunListFeature>

    var body: some View {
        List(store.runs) { run in
            Button {
                store.send(.runTapped(run.id))
            } label: {
                RunRow(run: run)
            }
        }
        .overlay {
            if store.isLoading { ProgressView() }
        }
        .onAppear { store.send(.onAppear) }
    }
}

// 앱 시작 지점
RunListView(
    store: Store(initialState: RunListFeature.State()) {
        RunListFeature()
    }
)
```

`@ObservableState` 덕분에 `store.runs`처럼 **그냥 읽으면** 관찰된다. (예전의 `WithViewStore`, `viewStore`는 더 이상 쓰지 않는다)

### 테스트: TestStore

```swift
@MainActor
final class RunListFeatureTests: XCTestCase {
    func test_불러오기_성공() async {
        let runs = [Run(id: UUID(), distance: 5000, duration: 1500)]
        let store = TestStore(initialState: RunListFeature.State()) {
            RunListFeature()
        } withDependencies: {
            $0.runClient.fetchRuns = { runs }
        }

        await store.send(.onAppear) {
            $0.isLoading = true
        }
        await store.receive(\.runsLoaded) {
            $0.isLoading = false
            $0.runs = runs
        }
    }

    func test_불러오기_실패() async {
        let store = TestStore(initialState: RunListFeature.State()) {
            RunListFeature()
        } withDependencies: {
            $0.runClient.fetchRuns = { throw URLError(.notConnectedToInternet) }
        }

        await store.send(.onAppear) { $0.isLoading = true }
        await store.receive(\.runsFailed) {
            $0.isLoading = false
            $0.errorMessage = "기록을 불러오지 못했어요"
        }
    }
}
```

**Exhaustive 테스트**: 바뀐 상태를 하나라도 빠뜨리거나, 받지 않은 Action이 남아 있으면 **테스트가 실패한다.**
"의도하지 않은 상태 변경"까지 잡아준다는 게 TCA 테스트의 가장 큰 장점이다.

<br>

## 3. 조합 (Composable)

이름처럼 작은 Feature를 **조립**해서 큰 Feature를 만든다.

```swift
@Reducer
struct AppFeature {
    @ObservableState
    struct State: Equatable {
        var runList = RunListFeature.State()
        var settings = SettingsFeature.State()
    }

    enum Action {
        case runList(RunListFeature.Action)
        case settings(SettingsFeature.Action)
    }

    var body: some ReducerOf<Self> {
        Scope(state: \.runList, action: \.runList) { RunListFeature() }
        Scope(state: \.settings, action: \.settings) { SettingsFeature() }

        Reduce { state, action in
            // 자식의 Action을 부모가 엿듣고 반응할 수 있다
            if case .runList(.runTapped(let id)) = action {
                // 상세 화면으로 이동 (StackState 등으로 처리)
            }
            return .none
        }
    }
}
```

- 화면 전환도 상태다: `@Presents`(시트, 알림), `StackState`(내비게이션 스택)로 관리한다.
- 그래서 TCA에서는 [Coordinator](Supporting/Coordinator.md)를 따로 두지 않고 **부모 Reducer가 그 역할**을 한다.

<br>

## 4. 장단점

| 👍 장점 | 👎 단점 |
|---|---|
| 상태 변경이 한 곳에 모여 **흐름을 예측하기 쉽다** | **러닝 커브가 높다** (Reducer, Effect, Scope, Dependency, 매크로) |
| `TestStore`로 **꼼꼼한 테스트**가 쉽다 | 서드파티 라이브러리에 **앱 구조 전체가 묶인다** |
| Dependency 시스템이 내장돼 있다 | 버전업마다 API가 꽤 바뀐다 (곧 2.0) |
| 작은 Feature를 조립하는 방식이라 **큰 앱에서 일관성**을 유지하기 좋다 | 매크로가 많아 **빌드 시간**이 늘고, 컴파일 에러 메시지가 어렵다 |
| SwiftUI와 잘 맞는다 | 작은 화면에도 보일러플레이트가 생긴다 |

**언제 쓰나?** SwiftUI 중심, 상태가 복잡한 화면이 많은 앱, 테스트를 중요하게 여기는 팀.
UIKit에서도 `observe { }`로 쓸 수 있지만 SwiftUI에서 가장 빛난다.

<br>

## 5. MVVM과 비교

| | MVVM | TCA |
|---|---|---|
| 상태를 바꾸는 곳 | ViewModel의 여러 메서드 | **Reducer 한 곳** |
| 데이터 흐름 | 양방향일 수 있음 | **단방향** |
| 부수 효과(네트워크) | 메서드 안에서 직접 | **Effect**로 분리, 결과는 Action |
| 의존성 | 생성자 주입 (직접 관리) | `@Dependency` 내장 |
| 테스트 | 원하는 값만 검사 | 모든 상태 변경을 검사 (exhaustive) |
| 화면 전환 | Coordinator 등 별도 | State로 관리 (`StackState`, `@Presents`) |
| 의존 라이브러리 | 없음 | TCA |

<br>

## 6. 면접 포인트

- **TCA를 쓰는 이유는?**
  → 상태 변경을 Reducer 한 곳으로 모아 흐름을 예측하기 쉽고, TestStore로 모든 상태 변경을 검증할 수 있고, 작은 Feature를 조합해 큰 앱을 일관되게 만들 수 있기 때문입니다.
- **Reducer에서 네트워크를 바로 하지 않는 이유는?**
  → Reducer는 상태만 바꾸는 순수한 함수로 두고, 부수 효과는 Effect로 분리해서 결과를 Action으로 다시 받게 해야 흐름을 추적하고 테스트하기 쉽기 때문입니다.
- **TCA의 단점은? 도입할 때 고려할 점은?**
  → 러닝 커브, 서드파티 의존, 버전업에 따른 API 변경, 빌드 시간입니다. 팀원들이 함께 학습할 수 있는지, 장기적으로 라이브러리를 따라갈 수 있는지를 먼저 봐야 합니다.
- **MVVM과 TCA 중 무엇을 고르겠나요?**
  → 화면이 단순하고 팀이 작으면 MVVM, 상태가 복잡하고 SwiftUI 중심이며 테스트가 중요하면 TCA를 고르겠습니다.
- **Dependency는 어떻게 테스트에서 바꾸나요?**
  → TestStore를 만들 때 `withDependencies`로 클로저를 바꿔 끼웁니다. 테스트에서 live 의존성을 쓰면 TCA가 실패로 알려줍니다.
