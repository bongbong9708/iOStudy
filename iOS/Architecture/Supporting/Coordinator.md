# Coordinator / Router

> **화면 전환 책임을 ViewController 밖으로** 꺼내는 패턴.
> MVC, MVVM과 함께 쓰고, 보통 "MVVM-C"라고 부른다.

<br>

## 1. 왜 필요한가

```swift
// RunListViewController 안
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    let detail = RunDetailViewController(run: runs[indexPath.row])
    navigationController?.pushViewController(detail, animated: true)
}
```

이 코드의 문제는 이렇다.
- 목록 화면이 **상세 화면을 직접 알고**, 만드는 방법(의존성)까지 안다.
- 같은 목록을 다른 흐름(예: 온보딩)에서 재사용하려면, 탭했을 때 다른 화면으로 가야 해서 **분기 코드가 생긴다.**
- 화면 흐름이 VC 여기저기에 흩어져서 **전체 흐름이 한눈에 안 보인다.**

**Coordinator는 "어떤 화면 다음에 어떤 화면"을 한곳에서 결정한다.** 화면은 "탭됐어요"라고 알리기만 한다.

<br>

## 2. UIKit: Coordinator 패턴

### 구조

```mermaid
flowchart TB
    SD[SceneDelegate] --> AC[AppCoordinator]
    AC --> RC[RunCoordinator]
    AC --> SC[SettingsCoordinator]
    RC -- "만들고 push" --> L[RunListVC]
    RC -- "만들고 push" --> D[RunDetailVC]
    L -. "onRunSelected" .-> RC

    style AC fill:#F5F3FF,stroke:#8B5CF6,color:#111827
    style RC fill:#F5F3FF,stroke:#8B5CF6,color:#111827
```

### 코드

```swift
@MainActor
protocol Coordinator: AnyObject {
    var childCoordinators: [Coordinator] { get set }
    func start()
}

@MainActor
final class RunCoordinator: Coordinator {
    var childCoordinators: [Coordinator] = []
    var onFinish: (() -> Void)?

    private let navigationController: UINavigationController
    private let container: AppContainer               // 의존성 조립 (DI 문서 참고)

    init(navigationController: UINavigationController, container: AppContainer) {
        self.navigationController = navigationController
        self.container = container
    }

    func start() {
        let viewModel = container.makeRunListViewModel()
        viewModel.onRunSelected = { [weak self] run in
            self?.showDetail(run)
        }
        let viewController = RunListViewController(viewModel: viewModel)
        navigationController.setViewControllers([viewController], animated: false)
    }

    private func showDetail(_ run: Run) {
        let viewController = RunDetailViewController(run: run)
        navigationController.pushViewController(viewController, animated: true)
    }
}
```

```swift
// SceneDelegate
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options: UIScene.ConnectionOptions) {
    guard let windowScene = scene as? UIWindowScene else { return }
    let navigationController = UINavigationController()
    let coordinator = AppCoordinator(navigationController: navigationController, container: AppContainer())
    coordinator.start()
    self.appCoordinator = coordinator                 // 강하게 붙잡아 둬야 사라지지 않는다

    window = UIWindow(windowScene: windowScene)
    window?.rootViewController = navigationController
    window?.makeKeyAndVisible()
}
```

ViewModel은 `onRunSelected` 클로저로 **"선택됐다"만 알리고**, 어디로 갈지는 모른다. ([MVVM](../02_MVVM.md) 예제의 그 클로저)

### 주의할 점: 자식 Coordinator 정리

- 부모가 `childCoordinators`에 자식을 **강하게 붙잡고**, 흐름이 끝나면 **빼줘야** 한다. 안 빼면 메모리에 남는다.
- 사용자가 **뒤로 가기 버튼이나 스와이프**로 나가면 Coordinator는 모른다.
  → `UINavigationControllerDelegate`의 `didShow`에서 pop된 VC를 확인해서 자식 Coordinator를 정리하는 방법을 많이 쓴다.
- 클로저에서 `[weak self]`를 빼먹으면 Coordinator ↔ ViewModel 사이에 **순환 참조**가 생긴다.

<br>

## 3. SwiftUI: Router (NavigationStack + path)

SwiftUI는 `NavigationStack(path:)` 덕분에 **화면 스택을 데이터(배열)로** 다룰 수 있다. 이 배열을 관리하는 객체를 보통 Router라고 부른다.

```swift
enum Route: Hashable {
    case runDetail(Run.ID)
    case settings
}

@MainActor
@Observable
final class Router {
    var path: [Route] = []

    func push(_ route: Route) { path.append(route) }
    func pop() { _ = path.popLast() }
    func popToRoot() { path.removeAll() }
}

struct RootView: View {
    @State private var router = Router()

    var body: some View {
        NavigationStack(path: $router.path) {
            RunListView(runs: [])
                .navigationDestination(for: Route.self) { route in
                    switch route {
                    case .runDetail(let id): RunDetailView(runID: id)
                    case .settings: SettingsView()
                    }
                }
        }
        .environment(router)
    }
}

struct RunListView: View {
    @Environment(Router.self) private var router
    let runs: [Run]                                   // 데이터 불러오기는 생략

    var body: some View {
        List(runs) { run in
            Button("\(run.distance / 1000, specifier: "%.2f") km") {
                router.push(.runDetail(run.id))
            }
        }
    }
}
```

- 화면 스택이 배열이라 **딥링크**(`path = [.runDetail(id)]`)나 **루트로 돌아가기**(`removeAll`)가 쉽다.
- 화면은 `Route`만 알고, 그 Route가 **어떤 View로 그려지는지는 RootView 한곳**에서 정한다.

<br>

## 4. 다른 아키텍처에서는

| 아키텍처 | 화면 전환 방법 |
|---|---|
| MVC / MVVM (UIKit) | Coordinator |
| MVVM (SwiftUI) | Router + `NavigationStack(path:)` |
| [TCA](../04_TCA.md) | 부모 Reducer가 `StackState`, `@Presents`로 관리 (별도 Coordinator 없음) |
| [ReactorKit](../05_ReactorKit.md) | Coordinator 또는 **RxFlow** 라이브러리 |
| VIPER | Router가 구조의 일부 |

<br>

## 5. 장단점

| 👍 장점 | 👎 단점 |
|---|---|
| 화면끼리 서로 몰라서 **재사용하기 쉽다** | Coordinator 클래스와 보일러플레이트가 늘어난다 |
| 화면 흐름이 **한곳에 모인다** | 자식 Coordinator 생명주기(뒤로 가기) 처리가 까다롭다 |
| 화면 생성 시 **의존성 주입**을 한곳에서 한다 | 작은 앱에는 과하다 |

<br>

## 6. 면접 포인트

- **Coordinator 패턴을 쓰는 이유는?**
  → 화면 전환과 화면 생성 책임을 VC 밖으로 꺼내서, 화면끼리 서로 모르게 하고 흐름을 한곳에서 관리하기 위해서입니다.
- **Coordinator에서 메모리 누수가 생기는 경우는?**
  → 자식 Coordinator를 흐름이 끝나도 배열에서 빼지 않거나, 클로저에서 self를 강하게 잡는 경우입니다. 뒤로 가기는 `UINavigationControllerDelegate`로 감지해서 정리합니다.
- **SwiftUI에서는 화면 전환을 어떻게 관리하나요?**
  → `NavigationStack(path:)`에 Route 배열을 바인딩하고, 그 배열을 Router 객체로 관리합니다. 딥링크나 루트로 돌아가기를 배열 조작으로 처리할 수 있습니다.
