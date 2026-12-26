# 1. 앱 생명주기 (App · Scene)

> 앱이 켜지고, 가려지고, 백그라운드로 가고, 종료되기까지의 과정.
> **"러닝 중에 앱이 백그라운드로 가면 기록을 어떻게 지킬까?"** 에 답할 수 있으면 이해한 것이다.

<br>

## 1. 핵심 개념

### 앱의 다섯 가지 상태

| 상태 | 화면 | 코드 실행 | 언제 |
|---|:---:|:---:|---|
| **Not Running** | ❌ | ❌ | 실행 전이거나 종료됨 |
| **Inactive** | ✅ | ✅ | 화면에는 보이지만 터치를 못 받음. 상태 전환 중, 앱 전환 화면, 알림 센터를 내렸을 때 |
| **Active** | ✅ | ✅ | 평소에 쓰는 상태 |
| **Background** | ❌ | ✅ (잠깐) | 홈으로 나간 직후, 또는 백그라운드 작업 중 |
| **Suspended** | ❌ | ❌ | 메모리에는 남아 있지만 멈춤 |

```mermaid
stateDiagram-v2
    [*] --> NotRunning
    NotRunning --> Inactive: 실행
    Inactive --> Active: didBecomeActive
    Active --> Inactive: willResignActive
    Inactive --> Background: didEnterBackground
    Background --> Inactive: willEnterForeground
    Background --> Suspended: 할 일이 끝나면 (콜백 없음)
    Suspended --> Background: 다시 깨어남
    Suspended --> NotRunning: 메모리 부족 등 (콜백 없음)
```

⚠️ **Suspended가 될 때와 Suspended에서 종료될 때는 아무 콜백도 오지 않는다.**
→ 저장은 "종료될 때"가 아니라 **백그라운드로 갈 때까지** 끝내야 한다.

### AppDelegate와 SceneDelegate

iOS 13부터 한 앱이 창(Scene)을 여러 개 가질 수 있게 되면서 역할이 나뉘었다.

| | AppDelegate | SceneDelegate |
|---|---|---|
| 담당 | **프로세스** (앱 전체에 하나) | **UI 창** (Scene마다 하나) |
| 하는 일 | SDK 초기화, 푸시 토큰 받기, Scene 설정 고르기 | window 만들기, 화면 상태 전환, 딥링크 받기 |
| 대표 메서드 | `didFinishLaunchingWithOptions` | `scene(_:willConnectTo:options:)`, `sceneDidEnterBackground` |

Scene을 채택하면 `applicationDidBecomeActive`, `applicationDidEnterBackground` 같은 **화면 상태 콜백은 AppDelegate로 오지 않고** SceneDelegate로 온다.

| AppDelegate (예전) | SceneDelegate (지금) |
|---|---|
| `applicationWillEnterForeground` | `sceneWillEnterForeground` |
| `applicationDidBecomeActive` | `sceneDidBecomeActive` |
| `applicationWillResignActive` | `sceneWillResignActive` |
| `applicationDidEnterBackground` | `sceneDidEnterBackground` |

### 🚨 이제 Scene은 필수다

- iOS 18.4 ~ 26: 채택하지 않으면 콘솔에 경고가 나온다.
- **iOS 26 다음 메이저 버전의 SDK로 빌드하면 채택하지 않은 앱은 실행되지 않는다.** ([TN3187](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle))

Scene 설정이 없는 앱을 Xcode 27.3으로 빌드해 iOS 27.3 시뮬레이터에서 실행해 보니, `didFinishLaunching`도 불리지 않고 바로 크래시가 났다.

```
Application failed to launch: UIScene life cycle is required for apps built with this SDK.
```

필수인 건 Scene 생명주기 채택이고, **창을 여러 개 지원하는 것은 선택**이다.

<br>

## 2. 호출 순서

> iOS 27.3 시뮬레이터에서 로그를 찍어 확인한 순서다.

### 앱을 처음 켤 때

```
AppDelegate    didFinishLaunchingWithOptions
AppDelegate    configurationForConnecting
SceneDelegate  scene(_:willConnectTo:)          ← window, rootViewController 만들기
SceneDelegate  sceneWillEnterForeground
첫 화면        viewDidLoad → viewWillAppear → viewIsAppearing → viewDidAppear
SceneDelegate  sceneDidBecomeActive
```

### 나갔다가 돌아올 때

```
나갈 때     sceneWillResignActive → sceneDidEnterBackground
돌아올 때   sceneWillEnterForeground → sceneDidBecomeActive
```

⚠️ **돌아올 때 첫 화면의 `viewWillAppear`는 불리지 않는다.** 화면은 사라진 적이 없고 앱만 가려졌기 때문이다.
"앱에 돌아오면 새로고침"은 `viewWillAppear`가 아니라 `willEnterForeground`에서 해야 한다.

### 앱은 살아 있는데 Scene만 해제될 수도 있다

시스템은 메모리를 확보하려고 백그라운드에 있는 **Scene만 먼저 해제**할 수 있다. 이때 `sceneDidDisconnect`가 불린다. 사용자가 앱 전환 화면에서 창을 닫을 때도 불린다.

| | Scene 해제 | 앱 종료 |
|---|---|---|
| 프로세스 | 살아 있을 수 있음 | 사라짐 |
| 다시 열면 | `willConnectTo`부터 | `didFinishLaunching`부터 |
| 할 일 | 이 창에만 쓰던 자원 정리 | (콜백을 기대할 수 없음) |

→ `sceneDidDisconnect`에서 **로그아웃하거나 러닝을 끝내지 않는다.** 창이 없어졌을 뿐 앱이 끝난 게 아니다.

보던 화면으로 되돌리려면 **상태 복원**을 쓴다.

```swift
// 저장: 시스템이 필요할 때 물어본다
func stateRestorationActivity(for scene: UIScene) -> NSUserActivity? {
    scene.userActivity          // 화면을 옮길 때마다 "지금 보는 러닝 id"를 넣어 둔다
}

// 복원: scene(_:willConnectTo:options:) 안에서
if let activity = session.stateRestorationActivity {
    restoreScreen(from: activity)
}
```

여기에는 **"어디를 보고 있었는지"만** 담는다. 러닝 기록 같은 데이터는 따로 저장한다.

### 실행의 종류

| | 프로세스 | 하는 일 |
|---|---|---|
| **콜드 스타트** | 없음. 디스크에서 읽어야 함 | 프로세스 생성부터 전부. 가장 느리다 |
| **웜 스타트** | 없음. 일부가 메모리에 남아 있음 | 전부 하지만 콜드보다 빠르다 |
| **재개 (Resume)** | 살아 있음 (Suspended) | 포그라운드로 오기만 한다. `didFinishLaunching` 안 불림 |

콜드와 웜은 코드가 하는 일이 같다. **재개만 다르다.**

**Prewarming:** 시스템이 사용자가 열기 전에 프로세스를 미리 만들고 라이브러리까지 읽어 둘 수 있다. 앱 코드는 실행되지 않고 멈춰 있다.
→ 실행 시간을 **프로세스 생성 시각부터** 재면 몇 시간이 나올 수도 있다. 측정은 MetricKit이나 Xcode Organizer를 쓴다.

**강제 종료:** 사용자가 앱 전환 화면에서 앱을 밀어 끄면, 다시 열 때까지 무음 푸시나 `BGAppRefreshTask`로 깨어나지 않고 background URLSession 전송도 취소된다.
→ "백그라운드에서 언젠가 처리되겠지"에만 기대지 말고, **다음 실행 때 남은 일을 이어서** 해야 한다.

<br>

## 3. 예시 코드: 러닝 기록 지키기

러닝 중에 사용자가 음악 앱으로 넘어간다. 무엇이 문제일까?

### ❌ Before: 앱이 계속 켜져 있다고 가정

```swift
final class RunTracker {
    private(set) var elapsed: TimeInterval = 0
    private var timer: Timer?

    func start() {
        timer = Timer.scheduledTimer(withTimeInterval: 1, repeats: true) { [weak self] _ in
            self?.elapsed += 1
        }
    }
}

// AppDelegate
func applicationWillTerminate(_ application: UIApplication) {
    saveRun()
}
```

- 앱이 Suspended가 되면 **타이머도 멈춘다.** 10분 뛰고 돌아왔는데 기록은 1분이다.
- `applicationWillTerminate`는 Suspended 상태에서 종료되면 **불리지 않는다.** 기록이 통째로 사라진다.

### ✅ After: 언제든 멈추고 종료될 수 있다고 가정

**① 시간은 세지 말고, 시각의 차이로 구한다**

```swift
struct RunSession: Codable {
    private(set) var accumulated: TimeInterval = 0      // 일시정지 전까지 쌓인 시간
    private(set) var resumedAt: Date?                   // nil이면 일시정지 상태
    var distance: Double = 0                            // 미터

    func elapsed(at now: Date = .now) -> TimeInterval {
        accumulated + (resumedAt.map { now.timeIntervalSince($0) } ?? 0)
    }

    mutating func resume(at now: Date = .now) {
        guard resumedAt == nil else { return }
        resumedAt = now
    }

    mutating func pause(at now: Date = .now) {
        accumulated = elapsed(at: now)
        resumedAt = nil
    }
}
```

타이머는 **화면을 갱신하는 용도로만** 쓴다. 멈췄다 돌아와도 값은 맞다.

⚠️ `Date`는 기기 시각을 바꾸면 같이 바뀐다. 앱이 살아 있는 동안만 잰다면 `ContinuousClock`이 더 정확하다. 다만 기기를 재부팅하면 이어서 쓸 수 없어서, 저장하고 복구할 값에는 `Date`를 썼다.

**② 러닝 기록은 앱이 소유하고, Scene은 받아서 쓴다**

러닝은 창이 아니라 **앱 전체의 상태**다. SceneDelegate가 만들면 창이 둘일 때 트래커도 둘이 된다.
시스템이 위치 이벤트로 앱을 백그라운드에서 켤 때도 화면과 상관없이 복구할 수 있어야 한다.

```swift
final class AppDelegate: UIResponder, UIApplicationDelegate {
    let tracker = RunTracker(store: RunSessionStore())      // 앱 전체에 하나 (구현 생략)

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        tracker.restoreIfNeeded()               // 지난번에 끝내지 못한 러닝 복구
        return true
    }
}

final class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?
    private var tracker: RunTracker? {
        (UIApplication.shared.delegate as? AppDelegate)?.tracker
    }

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession,
               options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene, let tracker else { return }

        let window = UIWindow(windowScene: windowScene)
        window.rootViewController = UINavigationController(
            rootViewController: RunListViewController(tracker: tracker)
        )
        self.window = window
        window.makeKeyAndVisible()
    }

    func sceneDidEnterBackground(_ scene: UIScene) {
        tracker?.save()                         // 여러 번 불려도 결과가 같아야 한다
    }
}
```

백그라운드에서 계속 뛰는 동안에도 종료될 수 있으니, 러닝 중에는 **일정 간격으로도 저장**하는 게 안전하다.

**③ 러닝 중 위치는 백그라운드 모드로 계속 받는다**

```swift
locationManager.activityType = .fitness
locationManager.allowsBackgroundLocationUpdates = true
locationManager.pausesLocationUpdatesAutomatically = false
```

- `Background Modes > Location updates`를 켜야 한다. 켜지 않고 `allowsBackgroundLocationUpdates`를 `true`로 바꾸면 크래시가 난다.
- 위치를 받는 동안에는 보통 Suspended로 가지 않고 Background에서 계속 실행된다.
- `pausesLocationUpdatesAutomatically`는 iOS에서 **기본값이 `true`** 다. 신호등 앞에 오래 서 있으면 시스템이 업데이트를 멈출 수 있고, **다시 시작하는 건 앱의 책임**이다. 러닝 앱은 끄고, 러닝이 끝나면 `stopUpdatingLocation()`으로 배터리를 아낀다.
- 그래도 시스템은 언제든 앱을 종료할 수 있다. ②의 저장과 복구는 여전히 필요하다.

### 백그라운드에서 시간이 더 필요할 때

`didEnterBackground`는 **약 5초 안에** 끝나야 한다. 서버 업로드처럼 더 걸리는 일은 시간을 더 요청한다.

```swift
@MainActor
func uploadRun(_ run: Run) async throws {
    let upload = Task { try await service.upload(run) }
    var taskID: UIBackgroundTaskIdentifier = .invalid

    func endTask() {
        guard taskID != .invalid else { return }
        UIApplication.shared.endBackgroundTask(taskID)
        taskID = .invalid
    }

    taskID = UIApplication.shared.beginBackgroundTask(withName: "uploadRun") {
        upload.cancel()                          // 시간이 다 되면 하던 일도 멈춘다
        endTask()
    }
    defer { endTask() }                          // 끝났을 때

    try await upload.value                       // 실패하면 호출한 쪽에서 다음에 재시도
}
```

- **일을 시작하기 전에** 부른다. 백그라운드로 간 뒤에 부르면 늦을 수 있다.
- `endBackgroundTask`를 부르지 않으면 시스템이 **앱을 종료한다.**

| 필요한 것 | 방법 |
|---|---|
| 하던 일 잠깐 마무리 | `beginBackgroundTask` |
| 큰 파일 업로드·다운로드 | `URLSessionConfiguration.background` |
| 나중에 주기적으로 갱신 | `BGAppRefreshTask` (BackgroundTasks) |
| 위치, 오디오처럼 계속 실행 | Background Modes |

<br>

## 4. 어디에서 무엇을 할까

| 시점 | 할 일 |
|---|---|
| `didFinishLaunching` | 앱 전체가 쓰는 의존성 조립([DI](../Architecture/Supporting/DI.md)), 꼭 필요한 초기화만. 무거우면 앱이 늦게 켜진다 |
| `willConnectTo` | window 구성, 앱이 가진 의존성을 첫 화면에 전달, 딥링크 처리 |
| `willEnterForeground` | 데이터 새로고침, 화면 갱신 준비 |
| `didBecomeActive` | 멈췄던 애니메이션·게임 재개 |
| `willResignActive` | 게임·영상 일시정지, 민감한 화면 가리기 |
| `didEnterBackground` | **저장**, 공유 자원 정리 |
| `sceneDidDisconnect` | 이 창에만 쓰던 자원 정리 |

### 자주 하는 실수

- **`willResignActive`를 "백그라운드로 갔다"로 이해한다.** 알림 센터만 내려도 불린다. 여기서 러닝을 끝내면 안 된다.
- **`willTerminate`에서 저장한다.** 안 불리는 경우가 많다.
- **`didFinishLaunching`을 "사용자가 앱을 열었다"로 센다.** 푸시나 위치 이벤트로 백그라운드에서 켜질 때도 불린다.
- **딥링크를 한 곳에서만 받는다.** 앱이 꺼져 있었으면 `willConnectTo`의 `connectionOptions`로, 켜져 있었으면 `scene(_:openURLContexts:)`로 온다. 둘 다 처리해야 한다.

<br>

## 5. SwiftUI에서는?

`AppDelegate`, `SceneDelegate` 대신 `App`과 `scenePhase`를 쓴다. → [SwiftUI 생명주기](03_SwiftUI.md)

<br>

## 6. 면접 포인트

- **앱의 상태를 설명해 주세요.**
  → Not Running, Inactive, Active, Background, Suspended 다섯 가지입니다. Inactive는 화면에 보이지만 이벤트를 받지 못하는 상태이고, Background는 화면 밖에서 잠깐 코드가 실행되는 상태, Suspended는 메모리에만 남고 멈춘 상태입니다. Suspended에서 종료될 때는 콜백이 없어서, 저장은 백그라운드로 갈 때 끝내야 합니다.
- **AppDelegate와 SceneDelegate의 역할은 무엇인가요?**
  → AppDelegate는 프로세스 단위의 일을, SceneDelegate는 UI 창 단위의 일을 맡습니다. iOS 13에서 멀티 윈도우를 지원하면서 나뉘었고, 이제는 최신 SDK로 빌드하면 Scene 생명주기를 채택해야 앱이 실행됩니다.
- **Inactive와 Background의 차이는?**
  → Inactive는 화면에 보이고 Background는 보이지 않습니다. 알림 센터를 내리면 Inactive만 됐다가 돌아오고, 홈으로 나가면 Inactive를 거쳐 Background로 갑니다.
- **Scene이 해제되는 것과 앱이 종료되는 것은 같은가요?**
  → 다릅니다. 시스템이 메모리를 위해 Scene만 해제하고 프로세스는 남겨 둘 수 있습니다. 그래서 앱 전체의 상태는 Scene이 아니라 앱 단위에서 소유하고, 보던 화면은 상태 복원으로 되돌립니다.
- **백그라운드에서 작업을 이어가려면?**
  → 짧은 마무리는 `beginBackgroundTask`, 큰 전송은 background URLSession, 주기적 갱신은 BackgroundTasks, 위치나 오디오처럼 계속 필요한 일은 Background Modes를 씁니다.
- **홈에 나갔다 오면 viewWillAppear가 불리나요?**
  → 불리지 않습니다. 뷰 계층은 바뀌지 않았기 때문입니다. 앱 복귀 시점의 갱신은 `sceneWillEnterForeground`나 `UIApplication.willEnterForegroundNotification`으로 처리합니다.
