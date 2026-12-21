# 5. ReactorKit

> **RxSwift 기반**의 단방향 아키텍처 프레임워크. 국내에서 만들어졌고, RxSwift를 쓰는 국내 회사에서 많이 쓴다.
> [TCA](04_TCA.md)와 생각은 같다: **Action → 상태 변경 → View**. 다만 더 가볍고 UIKit에 잘 맞는다.

<br>

## 1. 핵심 개념

### 구성 요소

| 요소 | 역할 |
|---|---|
| **View** | Action을 보내고 State를 구독해서 그린다. `View` 프로토콜을 채택 |
| **Reactor** | Action을 받아 State를 만든다. UI를 모른다 (= 단방향 ViewModel) |
| **Action** | 사용자 입력 (enum) |
| **Mutation** | 상태를 **어떻게 바꿀지** (enum). Action과 State 사이의 중간 단계 |
| **State** | 화면 상태 (struct) |

### 흐름

```mermaid
flowchart LR
    V[View] -- Action --> M["mutate()<br/>비동기 작업"]
    M -- Mutation --> R["reduce()<br/>상태 변경"]
    R -- State --> V

    style M fill:#FFFBEB,stroke:#F59E0B,color:#111827
    style R fill:#EFF6FF,stroke:#3B82F6,color:#111827
```

- `mutate(action:)`: Action을 받아 **비동기 작업**(네트워크 등)을 하고 Mutation을 내보낸다. `Observable<Mutation>`을 돌려준다.
- `reduce(state:mutation:)`: Mutation을 받아 **새 State를 만든다.** 순수 함수, 부수 효과 없음.

**왜 Action과 Mutation을 나누나?**
"새로고침" Action 하나가 `로딩 시작 → 데이터 받기 → 로딩 끝`처럼 **상태 변경 여러 개**를 만들기 때문이다.

<br>

## 2. 예시 코드: 러닝 기록 목록

### Reactor

```swift
import ReactorKit
import RxSwift

protocol RunRxServiceProtocol {
    func fetchRuns() -> Observable<[Run]>
}

final class RunListReactor: Reactor {
    enum Action {
        case refresh
        case selectRun(index: Int)
    }

    enum Mutation {
        case setLoading(Bool)
        case setRuns([Run])
        case setError(String)
        case setSelectedRun(Run)
    }

    struct State {
        var items: [RunCellModel] = []
        var isLoading = false
        @Pulse var errorMessage: String?
        @Pulse var selectedRun: Run?
        fileprivate var runs: [Run] = []
    }

    let initialState = State()
    private let service: RunRxServiceProtocol

    init(service: RunRxServiceProtocol) {
        self.service = service
    }

    func mutate(action: Action) -> Observable<Mutation> {
        switch action {
        case .refresh:
            guard !currentState.isLoading else { return .empty() }   // 중복 요청 막기
            return .concat([
                .just(.setLoading(true)),
                service.fetchRuns()
                    .map { Mutation.setRuns($0) }
                    .catchAndReturn(.setError("기록을 불러오지 못했어요")),
                .just(.setLoading(false)),
            ])

        case let .selectRun(index):
            guard currentState.runs.indices.contains(index) else { return .empty() }
            return .just(.setSelectedRun(currentState.runs[index]))
        }
    }

    func reduce(state: State, mutation: Mutation) -> State {
        var newState = state
        switch mutation {
        case let .setLoading(isLoading):
            newState.isLoading = isLoading
        case let .setRuns(runs):
            newState.runs = runs
            newState.items = runs.map(RunCellModel.init)
        case let .setError(message):
            newState.errorMessage = message
        case let .setSelectedRun(run):
            newState.selectedRun = run
        }
        return newState
    }
}
```

`RunCellModel`은 [MVVM](02_MVVM.md)에서 만든 표시용 모델이다.

### `@Pulse`: 한 번만 일어나는 이벤트

State는 계속 유지되는 값이라 "에러 알림" 같은 **한 번짜리 이벤트**를 표현하기 애매하다.
- 같은 에러 메시지가 두 번 오면 `distinctUntilChanged`에 걸려서 알림이 안 뜬다.
- 다른 State가 바뀔 때마다 알림이 또 뜰 수도 있다.

`@Pulse`를 붙이고 `reactor.pulse(\.$errorMessage)`로 구독하면, **값이 새로 할당될 때만** 이벤트가 나온다.

### View

```swift
import UIKit
import ReactorKit
import RxCocoa

final class RunListViewController: UIViewController, View {
    var disposeBag = DisposeBag()

    private let tableView = UITableView()
    private let refreshControl = UIRefreshControl()

    // reactor가 할당되면 bind(reactor:)가 자동으로 불린다
    func bind(reactor: RunListReactor) {
        // Action: View → Reactor
        Observable.merge(
            .just(()),                                              // 처음 한 번
            refreshControl.rx.controlEvent(.valueChanged).asObservable()
        )
        .map { Reactor.Action.refresh }
        .bind(to: reactor.action)
        .disposed(by: disposeBag)

        tableView.rx.itemSelected
            .map { Reactor.Action.selectRun(index: $0.row) }
            .bind(to: reactor.action)
            .disposed(by: disposeBag)

        // State: Reactor → View
        reactor.state.map(\.items)
            .distinctUntilChanged()
            .bind(to: tableView.rx.items(cellIdentifier: "RunCell")) { _, item, cell in
                var content = cell.defaultContentConfiguration()
                content.text = item.distanceText
                content.secondaryText = item.paceText
                cell.contentConfiguration = content
            }
            .disposed(by: disposeBag)

        reactor.state.map(\.isLoading)
            .distinctUntilChanged()
            .bind(to: refreshControl.rx.isRefreshing)
            .disposed(by: disposeBag)

        reactor.pulse(\.$errorMessage)
            .compactMap { $0 }
            .subscribe(onNext: { [weak self] message in
                self?.showAlert(message)      // 생략
            })
            .disposed(by: disposeBag)
    }
}

// 사용
let viewController = RunListViewController()
viewController.reactor = RunListReactor(service: RunRxService())
```

`bind(reactor:)` 하나만 보면 **이 화면이 무엇을 보내고 무엇을 받는지** 다 보인다.

### 테스트

**Reactor 테스트**: Action을 넣고 State를 확인한다.

```swift
struct StubRunRxService: RunRxServiceProtocol {
    let runs: [Run]
    func fetchRuns() -> Observable<[Run]> { .just(runs) }
}

final class RunListReactorTests: XCTestCase {
    func test_새로고침하면_목록이_채워진다() {
        let run = Run(id: UUID(), distance: 5000, duration: 1500)
        let reactor = RunListReactor(service: StubRunRxService(runs: [run]))

        reactor.action.onNext(.refresh)

        XCTAssertEqual(reactor.currentState.items, [RunCellModel(run: run)])
        XCTAssertFalse(reactor.currentState.isLoading)
    }
}
```

**View 테스트**: `isStubEnabled`로 Reactor를 가짜로 만들어 View만 검증할 수도 있다.

```swift
func test_당겨서_새로고침하면_refresh_액션을_보낸다() {
    let reactor = RunListReactor(service: StubRunRxService(runs: []))
    reactor.isStubEnabled = true
    let viewController = RunListViewController()
    viewController.reactor = reactor

    viewController.refreshControl.sendActions(for: .valueChanged)  // 테스트용으로 접근 가능하다고 가정

    XCTAssertEqual(reactor.stub.actions.last, .refresh)            // Action이 Equatable이어야 한다
}
```

<br>

## 3. TCA와 비교

| | ReactorKit | TCA |
|---|---|---|
| 기반 | **RxSwift** | Swift Concurrency + Observation |
| 잘 맞는 UI | **UIKit** | **SwiftUI** |
| 상태 변경 | `mutate` → Mutation → `reduce` | Reducer에서 State 직접 수정 + Effect |
| 화면 단위 | Reactor 하나 = 화면 하나 (독립적) | Feature를 Scope로 **조합**해서 트리 구성 |
| 의존성 | 생성자 주입 (직접) | `@Dependency` 내장 |
| 화면 전환 | 별도 (Coordinator, RxFlow) | State로 관리 |
| 라이브러리 크기 | **작다** (코드 몇 백 줄 수준) | 크다 |
| 러닝 커브 | RxSwift를 알면 낮다 | 높다 |

<br>

## 4. 장단점

| 👍 장점 | 👎 단점 |
|---|---|
| 단방향 흐름이라 **상태 추적이 쉽다** | **RxSwift에 묶인다**. Rx를 모르면 시작이 어렵다 |
| 라이브러리가 **가볍고** 규칙이 단순하다 | Swift Concurrency, SwiftUI 흐름과는 거리가 있다 |
| 화면마다 구조가 같아서 **코드 리뷰가 쉽다** | Action / Mutation / State 보일러플레이트 |
| 기존 RxSwift + MVVM 프로젝트에 **점진적으로 도입**하기 좋다 | 화면 간 상태 공유는 따로 설계해야 한다 (전역 Service 등) |

**언제 쓰나?** RxSwift를 이미 쓰는 UIKit 프로젝트. 국내 채용 공고에서 자주 보인다.

<br>

## 5. 면접 포인트

- **ReactorKit에서 Action과 Mutation을 나누는 이유는?**
  → 하나의 Action이 로딩 시작, 데이터 반영, 로딩 끝처럼 여러 상태 변경을 만들 수 있어서, 비동기 작업(`mutate`)과 순수한 상태 변경(`reduce`)을 분리하기 위해서입니다.
- **`@Pulse`는 왜 쓰나요?**
  → 에러 알림처럼 한 번만 일어나야 하는 이벤트를 State로 다룰 때, 같은 값이 다시 와도 이벤트가 나오고 다른 State 변경에는 반응하지 않게 하려고 씁니다.
- **MVVM(Input/Output)과 ReactorKit의 차이는?**
  → Input/Output은 상태가 여러 스트림에 흩어지기 쉽지만, ReactorKit은 State 하나와 `reduce` 한 곳에서만 상태가 바뀌어서 흐름을 추적하기 쉽습니다.
- **ReactorKit과 TCA 중 무엇을 고르겠나요?**
  → RxSwift 기반 UIKit 프로젝트면 ReactorKit, SwiftUI와 Swift Concurrency 중심의 새 프로젝트면 TCA를 고르겠습니다.
