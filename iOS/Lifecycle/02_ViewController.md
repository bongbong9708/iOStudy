# 2. 화면 생명주기 (UIViewController)

> 화면 하나가 만들어지고, 나타나고, 사라지고, 해제되기까지의 과정.
> 메서드 이름보다 **"몇 번 불리나"** 와 **"그 시점에 무엇이 준비돼 있나"** 가 중요하다.

<br>

## 1. 핵심 개념

```mermaid
flowchart TD
    A["init"] --> B["loadView<br/>view 만들기"]
    B --> C["viewDidLoad<br/>한 번만"]
    C --> D["viewWillAppear<br/>아직 화면에 안 붙음"]
    D --> E["viewIsAppearing<br/>크기와 trait 확정"]
    E --> F["viewWillLayoutSubviews<br/>viewDidLayoutSubviews<br/>여러 번"]
    F --> G["viewDidAppear<br/>전환 끝"]
    G --> H["viewWillDisappear"]
    H --> I["viewDidDisappear"]
    I -- "다시 나타남" --> D
    I -- "참조가 사라짐" --> J["deinit"]

    style C fill:#EFF6FF,stroke:#3B82F6,color:#111827
    style E fill:#ECFDF5,stroke:#10B981,color:#111827
    style J fill:#F3F4F6,stroke:#9CA3AF,color:#111827
```

### 언제 무엇을 할까

| 메서드 | 횟수 | 적합한 작업 |
|---|---|---|
| `loadView` | 1번 | 코드로 만든 커스텀 뷰를 `view`에 넣기. **`super`를 부르지 않는다** |
| `viewDidLoad` | 1번 | 서브뷰 추가, 제약 조건, 바인딩, 첫 데이터 요청 |
| `viewWillAppear` | 나타날 때마다 | 내비게이션 바 설정, 전환과 함께하는 애니메이션 |
| `viewIsAppearing` | 나타날 때마다 | **화면 갱신, 크기가 필요한 작업**(스크롤 위치 등) |
| `viewDidLayoutSubviews` | 여러 번 | 뷰 크기에 맞춰 레이어 `frame` 조정 |
| `viewDidAppear` | 나타날 때마다 | 화면 조회 로그, 무거운 애니메이션 시작, 키보드 올리기 |
| `viewWillDisappear` | 사라질 때마다 | 편집 종료, 키보드 내리기 |
| `viewDidDisappear` | 사라질 때마다 | 타이머·센서 정지, 보일 때만 필요한 구독 해제 |
| `deinit` | 1번 | 남은 자원 정리 |

`loadView`는 `init` 때가 아니라 **`view`에 처음 접근할 때** 불린다. 그래서 `init`에서 `view`를 건드리면 `viewDidLoad`가 너무 일찍 불린다.

### 시점마다 준비된 것이 다르다

> iOS 27.3 시뮬레이터(iPhone 17)에서 코드로 만든 화면을 push하고 찍은 값이다.

| | `view.bounds.width` | safe area 위쪽 | `view.window` |
|---|:---:|:---:|:---:|
| `viewDidLoad` | 0 | - | ❌ 없음 |
| `viewWillAppear` | 402 | **0** (틀림) | ❌ 없음 |
| `viewIsAppearing` | 402 | **116** | ✅ 있음 |

- `viewDidLoad`에서 크기를 재면 안 된다.
- `viewWillAppear`에서는 너비가 맞아 보여도 safe area는 틀리다. fullScreen으로 띄우면 너비도 0이었다.
- **`viewIsAppearing`부터 믿을 수 있다.** Xcode 15에서 공개됐지만 iOS 13부터 쓸 수 있고, Apple도 화면 갱신은 여기서 하라고 권한다.

<br>

## 2. 호출 순서

> 모두 iOS 27.3 시뮬레이터에서 확인한 순서다. 문서에 없는 세부 순서는 버전에 따라 달라질 수 있다. (List = 러닝 목록, Detail = 러닝 상세)

### push / pop

```
push   Detail viewDidLoad
       List   viewWillDisappear
       Detail viewWillAppear → viewIsAppearing
       List   viewDidDisappear
       Detail viewDidAppear

pop    Detail viewWillDisappear
       List   viewWillAppear → viewIsAppearing
       Detail viewDidDisappear
       List   viewDidAppear
       Detail deinit
```

push해도 List는 **해제되지 않는다.** 내비게이션 스택이 잡고 있다. 그래서 돌아올 때 `viewDidLoad`는 안 불리고 `viewWillAppear`만 불린다.

### present: 방식에 따라 다르다

| | `.fullScreen` | `.pageSheet` (기본) |
|---|:---:|:---:|
| 띄울 때 아래 화면의 `viewWillDisappear` | ✅ 불림 | ❌ **안 불림** |
| 닫을 때 아래 화면의 `viewWillAppear` | ✅ 불림 | ❌ **안 불림** |

시트는 아래 화면이 뒤에 계속 보인다. 사라진 적이 없으니 다시 나타나지도 않는다.

### 스와이프로 뒤로 가다가 취소

```
시작   Detail viewWillDisappear
       List   viewWillAppear → viewIsAppearing
취소   List   viewWillDisappear → viewDidDisappear
       Detail viewWillAppear → viewIsAppearing → viewDidAppear
```

Detail의 `viewWillDisappear`는 불렸지만 **`viewDidDisappear`는 불리지 않았다.** 실제로 사라지지 않았기 때문이다.
→ `will`은 "그럴 예정", `did`는 "그렇게 됐다". **되돌리기 어려운 일은 `did`에서** 한다.

⚠️ 반대로 Detail의 `viewWillAppear`는 `viewDidDisappear` 없이 **한 번 더** 불렸다. **나타남과 사라짐은 항상 짝이 맞지 않는다.**
`viewWillAppear`에서 알림을 구독하고 `viewDidDisappear`에서 해제하면, 취소할 때마다 구독이 하나씩 쌓일 수 있다. → 사례 ③

<br>

## 3. 예시 코드

### 사례 ① 시트를 닫았는데 목록이 갱신되지 않는다

러닝 추가 화면을 시트로 띄우고, 저장하면 목록이 새로고침되기를 기대한다.

**❌ Before**

```swift
final class RunListViewController: UIViewController {
    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        reloadRuns()                    // 시트를 닫을 때는 불리지 않는다
    }

    private func didTapAdd() {
        present(AddRunViewController(), animated: true)
    }
}
```

**✅ After: 생명주기에 기대지 말고 결과를 직접 받는다**

```swift
private func didTapAdd() {
    let addVC = AddRunViewController()
    addVC.onSave = { [weak self] in
        self?.reloadRuns()
    }
    present(addVC, animated: true)
}
```

저장했을 때만 갱신되고, 표시 방식을 바꿔도 동작이 그대로다.

### 사례 ② 뒤로 가기를 취소했는데 경로 재생이 멈췄다

러닝 상세 화면에서 지도 위에 달린 경로를 애니메이션으로 재생한다.

**❌ Before**

```swift
override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    routePlayer.stop()                  // 살짝 밀었다 놓기만 해도 멈춘다
}
```

**✅ After**

```swift
override func viewDidDisappear(_ animated: Bool) {
    super.viewDidDisappear(animated)
    if isMovingFromParent {             // pop으로 완전히 나갔을 때만
        routePlayer.stop()
    }
}
```

`isMovingFromParent`는 pop, `isBeingDismissed`는 dismiss를 뜻한다. 다른 화면을 push해서 가려진 경우와 구분할 수 있다.
내비게이션 컨트롤러를 통째로 dismiss하는 경우는 안쪽 화면이 아니라 `navigationController?.isBeingDismissed`로 확인한다.

⚠️ 화면과 함께 끝나야 하는 것만 이렇게 멈춘다. **러닝 측정은 화면이 아니라 앱의 상태**라서 화면을 나가도 계속돼야 한다. → [앱 생명주기](01_App_Scene.md)

### 사례 ③ 알림이 두 번씩 온다

**❌ Before**

```swift
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    NotificationCenter.default.addObserver(self, selector: #selector(refresh),
                                           name: .runDidSave, object: nil)     // 불릴 때마다 추가된다
}
```

**✅ After: 여러 번 불려도 하나만 남게 한다**

```swift
private var runDidSave: AnyCancellable?

override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    runDidSave = NotificationCenter.default.publisher(for: .runDidSave)
        .sink { [weak self] _ in self?.refresh() }      // 새로 넣으면 이전 구독은 해제된다
}

override func viewDidDisappear(_ animated: Bool) {
    super.viewDidDisappear(animated)
    runDidSave = nil
}
```

화면이 안 보일 때도 받아야 하면 `viewDidLoad`에서 **한 번만** 구독하는 게 가장 단순하다.

### 사례 ④ 그라데이션이 화면에 안 나온다

```swift
private let gradientLayer = CAGradientLayer()

override func viewDidLoad() {
    super.viewDidLoad()
    view.layer.insertSublayer(gradientLayer, at: 0)
    // ❌ gradientLayer.frame = view.bounds   → 아직 크기가 정해지지 않았다
}

override func viewDidLayoutSubviews() {
    super.viewDidLayoutSubviews()
    gradientLayer.frame = view.bounds   // ✅ 회전해도 따라간다
}
```

`CALayer`는 Auto Layout을 따르지 않아서 직접 맞춰야 한다.
이 메서드는 여러 번 불리므로 **레이어를 추가하는 코드는 여기에 넣지 않는다.** 부를 때마다 쌓인다.

<br>

## 4. deinit이 안 불린다면

화면을 닫았는데 `deinit`이 안 불리면 누군가 VC를 **강하게 잡고 있다**는 뜻이다.

| 원인 | 해결 |
|---|---|
| 저장된 클로저가 `self`를 캡처 | `[weak self]` |
| delegate를 `strong`으로 선언 | `weak var delegate` |
| 반복 `Timer`가 `self`를 잡음 | `viewDidDisappear`에서 `invalidate()`, 클로저 방식 + `[weak self]` |
| **끝나지 않는 `Task`** | `[weak self]` + `cancel()` |

`Task`는 특히 놓치기 쉽다. `Task { }`는 `self.`을 안 써도 컴파일되기 때문에 캡처한 줄 모른다.

```swift
// ❌ 위치 스트림은 끝나지 않으므로 VC도 영원히 해제되지 않는다
Task {
    for await location in tracker.locations {
        updateMap(location)
    }
}

// ✅
locationTask = Task { [weak self, tracker] in
    for await location in tracker.locations {
        self?.updateMap(location)
    }
}

deinit {
    locationTask?.cancel()
}
```

- `guard let self`를 **반복문 밖에서** 풀면 다시 강하게 잡는다. 안에서 `self?`를 쓴다.
- 한 번 요청하고 끝나는 `Task`는 잠깐 잡고 있다가 끝나면 놓아주므로 누수는 아니다. 해제가 늦어질 뿐이다.

**찾는 방법:** `deinit`에 로그를 찍어 보고, 안 불리면 Xcode의 **Memory Graph Debugger**로 누가 잡고 있는지 본다.

<br>

## 5. 자식 View Controller

VC 안에 VC를 넣을 때는 순서를 지켜야 자식도 생명주기를 제대로 받는다.

```swift
// 추가
addChild(mapVC)
view.addSubview(mapVC.view)
mapVC.didMove(toParent: self)

// 제거
mapVC.willMove(toParent: nil)
mapVC.view.removeFromSuperview()
mapVC.removeFromParent()
```

`addSubview`만 하면 화면에는 보여도 부모-자식 관계가 없어서 회전, trait, 나타남·사라짐 이벤트가 제대로 전달되지 않을 수 있다.

<br>

## 6. SwiftUI에서는?

| UIKit | SwiftUI |
|---|---|
| `viewDidLoad` | 딱 맞는 것은 없다. `@State` 초기화나 `.task`가 대신한다 |
| `viewWillAppear` / `viewDidAppear` | `onAppear` |
| `viewDidDisappear` | `onDisappear` |
| `deinit` | View는 struct라 없다. `@State`로 가진 객체의 `deinit`으로 본다 |

1:1로 대응되지는 않는다. → [SwiftUI 생명주기](03_SwiftUI.md)

<br>

## 7. 면접 포인트

- **UIViewController의 생명주기를 설명해 주세요.**
  → `loadView`에서 뷰를 만들고 `viewDidLoad`가 한 번 불립니다. 나타날 때마다 `viewWillAppear`, `viewIsAppearing`, `viewDidAppear`가, 사라질 때마다 `viewWillDisappear`, `viewDidDisappear`가 불리고, 참조가 모두 사라지면 `deinit`됩니다. 레이아웃 메서드는 그 사이에 여러 번 불릴 수 있습니다.
- **viewDidLoad와 viewWillAppear는 각각 어떤 작업에 적합한가요?**
  → `viewDidLoad`는 한 번만 불리므로 뷰 구성과 바인딩 같은 초기 설정에, `viewWillAppear`는 나타날 때마다 불리므로 내비게이션 바 설정처럼 매번 맞춰야 하는 일에 적합합니다. 크기나 trait이 필요하면 `viewIsAppearing`을 씁니다.
- **viewIsAppearing은 왜 나왔나요?**
  → `viewWillAppear`는 뷰가 계층에 붙기 전이라 크기와 trait이 정확하지 않고, `viewDidAppear`는 전환이 끝난 뒤라 바꾸면 깜빡여 보입니다. 그 사이에서 정확한 값으로 한 번만 불리는 시점이 필요했습니다.
- **시트를 닫을 때 아래 화면의 viewWillAppear가 불리나요?**
  → `pageSheet`는 불리지 않고 `fullScreen`은 불립니다. 그래서 갱신은 생명주기 대신 클로저나 delegate로 결과를 받아 처리합니다.
- **deinit이 안 불리면 어떻게 찾나요?**
  → 클로저, delegate, Timer, 끝나지 않는 Task가 `self`를 강하게 잡고 있는지 확인하고, Memory Graph Debugger로 참조를 추적합니다.
