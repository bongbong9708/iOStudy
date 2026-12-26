# 3. SwiftUI 생명주기

> SwiftUI의 View는 화면이 아니라 **화면을 설명하는 값(struct)** 이다.
> 그래서 "View가 언제 만들어지나"가 아니라 **"상태가 언제 생기고 사라지나"** 를 봐야 한다.

<br>

## 1. 핵심 개념

### 두 가지 수명을 구분하자

| | View struct | 화면에 있는 View (identity) |
|---|---|---|
| 수명 | 아주 짧다. 부모의 `body`가 실행될 때마다 새로 만든다 | 화면 구조에 있는 동안 유지된다 |
| 무엇이 딸려 있나 | 전달받은 값 | `@State`, `@StateObject`, `.task` |
| UIKit에 비유 | 설계도 | 실제 `UIView` |

```mermaid
flowchart LR
    A["identity 생성"] --> B["상태 생성<br/>@State, @StateObject"]
    B --> C["onAppear<br/>.task 시작"]
    C --> D["body 재실행<br/>상태가 바뀔 때마다"]
    D --> D
    D --> E["onDisappear<br/>.task 취소"]
    E -- "다시 나타남" --> C
    E -- "identity 제거" --> F["상태 해제"]

    style B fill:#EFF6FF,stroke:#3B82F6,color:#111827
    style D fill:#ECFDF5,stroke:#10B981,color:#111827
    style F fill:#F3F4F6,stroke:#9CA3AF,color:#111827
```

### identity는 어떻게 정해지나

| 종류 | 정하는 기준 | 예시 |
|---|---|---|
| **구조적 identity** | 코드에서의 위치 | `if`와 `else`에 있는 View는 서로 다른 View |
| **명시적 identity** | 직접 준 값 | `.id(run.id)`, `ForEach(runs)` |

**identity가 바뀌면 다른 View다.** 이전 상태는 버려지고 새로 시작한다.

```swift
// 색만 바뀌는데 다른 View가 되어 RunCard의 @State가 초기화된다
if isRunning {
    RunCard().background(.green)
} else {
    RunCard().background(.gray)
}

// ✅ 같은 View로 유지된다
RunCard().background(isRunning ? .green : .gray)
```

반대로 상태를 **일부러 초기화**하고 싶으면 `.id()`를 바꾸면 된다.

<br>

## 2. 앱 생명주기: App과 scenePhase

```swift
@main
struct RunningApp: App {
    @Environment(\.scenePhase) private var scenePhase
    @State private var tracker = RunTracker()

    var body: some Scene {
        WindowGroup {
            RunListView()
                .environment(tracker)
        }
        .onChange(of: scenePhase) { _, newPhase in
            if newPhase == .background {
                tracker.save()
            }
        }
    }
}
```

| `scenePhase` | UIKit에서는 |
|---|---|
| `.active` | `didBecomeActive` |
| `.inactive` | `willResignActive`, 또는 돌아오는 중 |
| `.background` | `didEnterBackground` |

```
켤 때       background → inactive → active
나갈 때     active → inactive → background
돌아올 때   background → inactive → active
```

- `.inactive`는 **나갈 때와 돌아올 때 모두** 거친다. 방향이 중요하면 이전 값과 함께 본다.
- `App`에서 읽으면 모든 Scene을 합친 상태, View에서 읽으면 그 View가 속한 Scene의 상태다.
- 푸시 토큰처럼 `AppDelegate`가 필요한 일은 `@UIApplicationDelegateAdaptor`로 연결한다.

<br>

## 3. onAppear · onDisappear · task

### 실제 호출 순서

> iOS 27.3 시뮬레이터에서 확인했다. 문서로 보장된 동작이 아닌 것도 있어서 버전에 따라 달라질 수 있다.

| 상황 | 원래 화면 | 새 화면 | 원래 화면의 상태 |
|---|---|---|:---:|
| `NavigationStack` push | `onDisappear`, task 취소 | `onAppear`, task 시작 | 유지 |
| pop | `onAppear`, **task 다시 시작** | `onDisappear`, task 취소 | 유지 |
| 탭 전환 | `onDisappear`, task 취소 | `onAppear`, task 시작 | 유지 |
| `sheet` | **아무것도 안 불림** | `onAppear`, task 시작 | 유지 |
| `fullScreenCover` | **아무것도 안 불림** | `onAppear` | 유지 |
| `if`로 제거, `.id()` 변경 | `onDisappear`, task 취소 | - | **해제** |

두 가지를 기억하자.

- **`onAppear`와 `.task`는 여러 번 불린다.** `viewDidLoad`가 아니다.
- UIKit의 `.fullScreen`은 아래 화면의 `viewWillDisappear`를 부르지만, **`fullScreenCover`는 `onDisappear`를 부르지 않았다.**

### onAppear보다 task

| | `onAppear { Task { } }` | `.task { }` |
|---|---|---|
| 화면이 사라지면 | 계속 실행된다 | **자동으로 취소된다** |
| 값이 바뀌면 다시 실행 | 직접 처리 | `.task(id:)` |

```swift
struct RunDetailView: View {
    let runID: UUID
    @State private var run: Run?
    @Environment(\.runService) private var service

    var body: some View {
        RunDetailContent(run: run)
            .task(id: runID) {                  // runID가 바뀌면 이전 요청을 취소하고 다시 실행
                run = try? await service.fetchRun(id: runID)
            }
    }
}
```

⚠️ 취소는 **"멈춰 달라"는 신호**다. `URLSession`, `Task.sleep`은 신호를 받으면 에러를 던지며 끝나지만, 직접 만든 무거운 반복문은 `Task.isCancelled`를 확인해야 멈춘다.
⚠️ 취소도 에러로 온다. `catch`에서 그대로 에러 알림을 띄우면 뒤로 가기만 해도 알림이 뜰 수 있으니 `CancellationError`와 `URLError.cancelled`는 걸러낸다.

<br>

## 4. 상태의 수명

| | 누가 소유하나 | 언제까지 살아 있나 |
|---|---|---|
| `@State` | 이 View | identity가 유지되는 동안 |
| `@StateObject` | 이 View (`ObservableObject`) | identity가 유지되는 동안 |
| `@ObservedObject` | **밖에서 받음** | 소유한 쪽에 달려 있다 |
| `@Binding`, `@Bindable` | 밖에서 받음 | 소유한 쪽에 달려 있다 |

### ❌ Before: 타이머가 자꾸 0으로 돌아간다

```swift
struct RunTimerView: View {
    @ObservedObject var viewModel = RunTimerViewModel()     // 직접 만들면서 ObservedObject
}
```

부모의 `body`가 다시 실행되면 View struct가 새로 만들어지고, **ViewModel도 새것으로 바뀐다.**

### ✅ After: 이 View가 만들었으면 이 View가 소유한다

```swift
// iOS 17+
@Observable final class RunTimerViewModel { /* ... */ }

struct RunTimerView: View {
    @State private var viewModel = RunTimerViewModel()
}

// iOS 16 이하: ObservableObject + @StateObject
```

### @State에 객체를 넣을 때 주의할 점

`@StateObject`는 처음 한 번만 객체를 만든다. 하지만 `@State`는 **View struct를 만들 때마다 객체도 새로 만들고, 쓰지 않는 것은 버린다.**
부모를 두 번 다시 그려 보면 `init` 횟수가 다르다.

| | 객체 `init` 횟수 | 화면이 쓰는 객체 |
|---|:---:|---|
| `@StateObject var o = O()` | 1번 | 첫 번째 것 |
| `@State var m = M()` | **3번** | 첫 번째 것 |

화면은 계속 첫 번째 객체를 쓰니 상태는 안전하다. 문제는 `init`에서 하는 일이다.
→ **`init`에서 네트워크 요청이나 구독을 시작하지 않는다.** 그런 일은 `.task`에서 한다.

<br>

## 5. body는 언제 다시 실행되나

- 이 View의 `@State`, 받은 `@Binding`이 바뀌었을 때
- `body`에서 **읽은** `@Observable` 프로퍼티가 바뀌었을 때 (읽지 않은 프로퍼티는 상관없다)
- `ObservableObject`는 `@Published`가 **하나라도** 바뀌었을 때
- 부모가 전달한 값이 바뀌었을 때

`body`가 실행됐다고 화면을 전부 다시 그리는 것은 아니다. SwiftUI가 이전 결과와 비교해 **달라진 부분만** 바꾼다.
그래도 `body`는 자주 실행되므로 정렬이나 `DateFormatter` 생성 같은 무거운 일은 넣지 않는다.

왜 다시 실행됐는지 궁금하면 `body` 안에 이렇게 찍어 본다. (디버깅용)

```swift
let _ = Self._printChanges()
```

<br>

## 6. 목록의 행은 언제 만들어지나

200pt 높이의 행 30개를 넣고, 15번까지 내렸다가 맨 위로 돌아와 봤다.

| | 처음에 만든 행의 상태 | 처음 `onAppear` | 화면 밖으로 나가면 | 다시 돌아오면 |
|---|:---:|:---:|---|---|
| `ScrollView` + `VStack` | **30개 전부** | **30개 전부** | - | - |
| `ScrollView` + `LazyVStack` | 4개 | 4개 | `onDisappear` | `onAppear` 다시 불림 |
| `List` | 5개 | 4개 | `onDisappear` | `onAppear` 다시 불림 |

- **`VStack`은 안 보이는 행도 `onAppear`를 부른다.** 여기에 "보이면 이미지 요청"을 넣으면 30개를 한꺼번에 요청한다.
- Lazy 목록은 행을 **조금 미리** 만들기도 한다. "만들어졌다 = 보인다"가 아니다.
- 행의 `onAppear`는 스크롤할 때마다 다시 불린다. 노출 로그나 다음 페이지 요청은 **중복을 막아야** 한다.
- 이번 실험에서는 화면 밖으로 나간 행의 `@StateObject`가 유지됐지만, 여기에 기대지 않는다. 지켜야 할 값은 행이 아니라 목록 밖의 모델에 둔다.

```swift
List(viewModel.runs) { run in
    RunRow(run: run)
        .onAppear {
            guard run.id == viewModel.runs.last?.id else { return }
            viewModel.loadNextPage()        // 안에서 isLoading을 확인해 중복 요청을 막는다
        }
}
```

<br>

## 7. UIKit과 섞어 쓸 때

### UIKit 안에 SwiftUI: UIHostingController

`UIHostingController`는 **VC이면서 SwiftUI를 담은 상자**다. 두 생명주기가 함께 돈다.

```
push   viewDidLoad → viewWillAppear → viewIsAppearing
       → SwiftUI 상태 생성 → onAppear → .task 시작 → viewDidAppear

pop    viewWillDisappear → viewDidDisappear → VC deinit
       → onDisappear → 상태 해제, .task 취소
```

- SwiftUI의 `@State`는 `viewDidLoad`가 아니라 **나타날 때** 만들어졌다. `viewDidLoad`에서 SwiftUI 쪽이 준비됐다고 가정하지 않는다.
- 다른 VC를 위에 push하면 `onDisappear`와 `.task` 취소까지 일어난다. SwiftUI 안에서만 화면을 옮길 때와 같다.
- 화면 일부로 넣을 때는 `hosting.view`만 붙이지 말고 [자식 VC 순서](02_ViewController.md)를 지킨다.

### SwiftUI 안에 UIKit: UIViewRepresentable

```swift
struct RunMapView: UIViewRepresentable {
    let route: MKPolyline?

    func makeCoordinator() -> Coordinator { Coordinator() }

    func makeUIView(context: Context) -> MKMapView {        // 한 번: 만들고 연결
        let mapView = MKMapView()
        mapView.delegate = context.coordinator
        return mapView
    }

    func updateUIView(_ mapView: MKMapView, context: Context) {     // 여러 번: 값만 반영
        guard context.coordinator.shownRoute !== route else { return }
        mapView.removeOverlays(mapView.overlays)
        if let route { mapView.addOverlay(route) }
        context.coordinator.shownRoute = route
    }

    static func dismantleUIView(_ mapView: MKMapView, coordinator: Coordinator) {   // 한 번: 정리
        mapView.delegate = nil
    }

    final class Coordinator: NSObject, MKMapViewDelegate {
        var shownRoute: MKPolyline?
        // rendererFor overlay 생략
    }
}
```

```
makeCoordinator → makeUIView → updateUIView → (값이 바뀔 때마다) updateUIView → dismantleUIView
```

- `makeUIView` 직후에도 `updateUIView`가 불린다. **초기값은 `updateUIView`에서만** 넣으면 된다.
- `updateUIView`에서 무언가를 **추가**하면 부를 때마다 쌓인다. 바뀌었는지 비교하고 반영한다.
- struct는 계속 새로 만들어지므로, 유지할 값과 delegate는 `Coordinator`에 둔다.

<br>

## 8. 자주 하는 실수

| 실수 | 결과 | 해결 |
|---|---|---|
| `onAppear`를 한 번만 불린다고 생각 | 돌아올 때마다 중복 요청 | 이미 불러왔는지 확인하고 요청 |
| 시트를 닫으면 `onAppear`가 불릴 거라 기대 | 목록이 갱신되지 않음 | `sheet(onDismiss:)`, 또는 공유 상태를 바꾸기 |
| `ForEach`에서 `id: \.self`나 매번 바뀌는 UUID 사용 | 상태 초기화, 이상한 애니메이션 | 변하지 않는 고유 id |
| View의 `init`에서 작업 시작 | 셀 수 없이 실행됨 | `.task` |

<br>

## 9. 면접 포인트

- **SwiftUI의 생명주기는 UIKit과 무엇이 다른가요?**
  → UIKit은 VC 객체가 살아 있는 동안 이벤트를 받지만, SwiftUI의 View는 값이라 계속 새로 만들어집니다. 그래서 View가 아니라 identity를 기준으로 상태의 수명이 정해지고, `onAppear`, `onDisappear`, `.task`로 나타남과 사라짐을 다룹니다.
- **onAppear와 task의 차이는?**
  → `.task`는 비동기 작업을 바로 실행할 수 있고, 화면이 사라지면 자동으로 취소됩니다. `.task(id:)`로 값이 바뀔 때 다시 실행할 수도 있습니다.
- **@StateObject와 @ObservedObject의 차이는?**
  → 소유권입니다. `@StateObject`는 View가 직접 소유해서 다시 그려져도 유지되고, `@ObservedObject`는 밖에서 받은 객체를 관찰만 합니다. View 안에서 만들면서 `@ObservedObject`를 쓰면 부모가 갱신될 때 상태가 초기화될 수 있습니다.
- **SwiftUI View는 언제 다시 그려지나요?**
  → 의존하는 상태가 바뀌면 `body`가 다시 실행되고, 이전 결과와 비교해 달라진 부분만 화면에 반영됩니다. `@Observable`은 `body`에서 읽은 프로퍼티만 추적해서 불필요한 실행이 줄어듭니다.
- **UIKit 프로젝트에 SwiftUI를 섞을 때 생명주기는 어떻게 되나요?**
  → `UIHostingController`는 VC라서 `viewWillAppear` 같은 이벤트를 그대로 받고, 그 안에서 SwiftUI의 `onAppear`와 `.task`가 함께 동작합니다. 반대로 UIKit 뷰를 SwiftUI에 넣을 때는 `makeUIView`에서 한 번 만들고, `updateUIView`에서 상태를 반영하고, `dismantleUIView`에서 정리합니다.
- **VStack과 LazyVStack의 차이는?**
  → `VStack`은 모든 행을 처음부터 만들고 `onAppear`도 모두 부르지만, `LazyVStack`은 화면에 가까워질 때 만듭니다. 대신 스크롤할 때마다 `onAppear`가 다시 불리므로 중복 처리를 막아야 합니다.
- **SwiftUI에서 백그라운드 진입은 어떻게 감지하나요?**
  → `@Environment(\.scenePhase)`를 `onChange`로 관찰해서 `.background`일 때 저장합니다.
