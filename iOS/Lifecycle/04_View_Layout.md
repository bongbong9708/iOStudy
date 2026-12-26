# 4. 뷰 업데이트 주기 (UIView Layout · Draw)

> 뷰의 값을 바꿨을 때 화면에 실제로 반영되기까지의 과정.
> 핵심은 하나다. **바꾸는 즉시 그려지지 않는다. 표시만 해 두고, 한꺼번에 처리한다.**

<br>

## 1. 핵심 개념

### 세 단계

```mermaid
flowchart LR
    A["① 제약 조건<br/>updateConstraints"] --> B["② 레이아웃<br/>layoutSubviews"] --> C["③ 그리기<br/>draw(_:)"]

    style A fill:#FFFBEB,stroke:#F59E0B,color:#111827
    style B fill:#EFF6FF,stroke:#3B82F6,color:#111827
    style C fill:#ECFDF5,stroke:#10B981,color:#111827
```

| 단계 | 하는 일 | 다음 주기에 해 달라고 표시 | 지금 바로 |
|---|---|---|---|
| **제약 조건** | 제약 조건을 갱신한다 | `setNeedsUpdateConstraints()` | `updateConstraintsIfNeeded()` |
| **레이아웃** | 서브뷰의 위치와 크기를 정한다 | `setNeedsLayout()` | `layoutIfNeeded()` |
| **그리기** | 뷰의 내용을 그린다 | `setNeedsDisplay()` | `layer.displayIfNeeded()` (쓸 일은 거의 없다) |

⚠️ `updateConstraints`, `layoutSubviews`, `draw`는 **시스템이 부르는 메서드다. 직접 호출하지 않는다.**

### 여러 번 표시해도 한 번만 실행된다

`setNeedsLayout`, `setNeedsDisplay`, `setNeedsUpdateConstraints`를 각각 3번씩 부르고 로그를 찍어 봤다. (iOS 27.3 시뮬레이터)

```
setNeeds... 9번 호출 끝                  ← 아직 아무 일도 없다
updateConstraints                       ← 한 번
viewWillLayoutSubviews
layoutSubviews                          ← 한 번
viewDidLayoutSubviews
draw                                    ← 한 번
```

덕분에 텍스트, 색, 크기를 연달아 바꿔도 계산은 한 번만 한다.

### setNeedsLayout vs layoutIfNeeded

| | `setNeedsLayout()` | `layoutIfNeeded()` |
|---|---|---|
| 하는 일 | "레이아웃이 필요하다"고 **표시만** | 표시가 있으면 **지금 바로** 레이아웃 |
| 실행 시점 | 다음 업데이트 주기 | 호출한 그 자리 |
| 표시가 없으면 | 표시를 남긴다 | **아무 일도 안 한다** |

<br>

## 2. 런루프와 업데이트 주기

메인 스레드는 **런루프(RunLoop)** 를 돌면서 이벤트를 기다리고 처리한다.

```mermaid
flowchart LR
    A["이벤트 받기<br/>터치, 타이머, 네트워크 콜백"] --> B["내 코드 실행<br/>label.text = ..."]
    B --> C["업데이트 주기<br/>제약 조건 → 레이아웃 → 그리기"]
    C --> D["화면에 반영할 내용 전달"]
    D --> E["대기"]
    E --> A

    style B fill:#FFFBEB,stroke:#F59E0B,color:#111827
    style C fill:#EFF6FF,stroke:#3B82F6,color:#111827
```

이 그림으로 설명되는 것들:

- **메인 스레드를 오래 막으면 화면이 멈춘다.** 내 코드가 끝나야 업데이트 주기로 넘어간다.
- **로딩 표시를 켜고 바로 무거운 일을 하면 표시가 안 보인다.** 그려질 기회가 없었기 때문이다.
- **한 프레임은 60Hz에서 약 16.7ms, 120Hz에서 약 8.3ms**다. 늦으면 프레임이 밀려 버벅인다(hitch).

```swift
// ❌ 인디케이터가 보이지 않는다
indicator.startAnimating()
let stats = calculateYearlyStats(runs)      // 메인 스레드에서 2초
indicator.stopAnimating()

// ✅ 무거운 일은 메인 스레드 밖에서
indicator.startAnimating()
Task {
    let stats = await Task.detached { calculateYearlyStats(runs) }.value
    indicator.stopAnimating()
    show(stats)
}
```

### 내 앱이 끝내도 화면이 버벅일 수 있다

앱은 레이어 정보를 **커밋**할 뿐이고, 실제로 합성하는 건 **렌더 서버**라는 다른 프로세스다. 그래서 hitch도 두 가지다.

| | 커밋 hitch | 렌더 hitch |
|---|---|---|
| 늦은 곳 | **내 앱** (메인 스레드) | **렌더 서버** |
| 흔한 원인 | 무거운 레이아웃, `draw`, 셀 안에서 이미지 디코딩 | 그림자, 마스크, 블러가 겹친 복잡한 레이어 |
| 해결 | 일을 줄이거나 메인 스레드 밖으로 | `shadowPath` 지정, 레이어 단순화 |

그림자는 `shadowPath`가 없으면 렌더 서버가 레이어 모양을 보고 직접 계산해야 한다(오프스크린 렌더링).

```swift
override func layoutSubviews() {
    super.layoutSubviews()
    layer.shadowPath = UIBezierPath(roundedRect: bounds, cornerRadius: 12).cgPath
}
```

어느 쪽인지는 추측하지 말고 Instruments의 **Animation Hitches**로 확인한다.

<br>

## 3. 예시 코드

### 사례 ① 러닝 패널 펼치기 애니메이션

**❌ Before: 애니메이션 없이 툭 바뀐다**

```swift
UIView.animate(withDuration: 0.3) {
    self.panelHeight.constant = 300
}
```

`constant`를 바꾸는 것은 표시일 뿐이다. 실제 `frame`은 애니메이션 블록이 끝난 뒤 다음 주기에 바뀐다.

**✅ After: 블록 안에서 레이아웃까지 끝낸다**

```swift
view.layoutIfNeeded()                   // 밀려 있던 변경을 먼저 처리
panelHeight.constant = 300
UIView.animate(withDuration: 0.3) {
    self.view.layoutIfNeeded()          // frame 변경이 블록 안에서 일어난다
}
```

제약 조건이 걸린 뷰 자신이 아니라 **함께 움직일 뷰들의 공통 부모**에서 부른다.

### 사례 ② 둥근 프로필 이미지

```swift
final class AvatarView: UIImageView {
    override func layoutSubviews() {
        super.layoutSubviews()
        layer.cornerRadius = bounds.height / 2      // 크기가 정해진 뒤에 계산
    }
}
```

`init`에서는 `bounds`가 0이라 둥글어지지 않는다.

### 사례 ③ 페이스 그래프 직접 그리기

```swift
final class PaceGraphView: UIView {
    var paces: [Double] = [] {
        didSet { setNeedsDisplay() }        // draw를 직접 부르지 않고 표시만
    }

    override func draw(_ rect: CGRect) {
        guard paces.count > 1, let maxPace = paces.max(), maxPace > 0 else { return }
        let path = UIBezierPath()
        for (index, pace) in paces.enumerated() {
            let point = CGPoint(
                x: bounds.width * CGFloat(index) / CGFloat(paces.count - 1),
                y: bounds.height * (1 - CGFloat(pace / maxPace))
            )
            index == 0 ? path.move(to: point) : path.addLine(to: point)
        }
        UIColor.systemBlue.setStroke()
        path.stroke()
    }
}
```

- 크기가 바뀔 때도 다시 그리려면 `contentMode = .redraw`로 둔다. 기본값은 이미 그린 그림을 늘리기만 한다.
- `draw`는 CPU로 그리고 뷰 크기만큼 메모리를 쓴다. 단순한 선이나 도형은 `CAShapeLayer`가 낫다.
- **빈 `draw`를 남겨 두지 않는다.** 구현만 있어도 그리기 비용이 든다.

<br>

## 4. layoutSubviews는 언제 불리나

- `setNeedsLayout()`을 불렀을 때
- 뷰의 **크기**가 바뀌었을 때
- 서브뷰를 추가하거나 제거했을 때
- 제약 조건이 바뀌어 서브뷰의 위치나 크기가 달라질 때
- `UIScrollView`를 스크롤할 때 (스크롤 뷰 자신의 `layoutSubviews`)

### layoutSubviews에서 하면 안 되는 것

| ❌ | 이유 |
|---|---|
| `setNeedsLayout()` 부르기 | 레이아웃이 끝없이 반복될 수 있다 |
| 뷰나 레이어를 조건 없이 추가 | 불릴 때마다 쌓인다 |
| 무거운 계산 | 자주 불려서 버벅인다 |

VC의 `viewWillLayoutSubviews`와 `viewDidLayoutSubviews`는 **VC의 `view`가 `layoutSubviews`를 하기 전과 후**에 불린다. → [화면 생명주기](02_ViewController.md)

<br>

## 5. iOS 26에서 달라진 점

### updateProperties

텍스트나 색처럼 **레이아웃과 상관없는 값**을 갱신하는 단계가 생겼다. `layoutSubviews`보다 먼저 실행된다.

```swift
final class RunStatusView: UIView {
    private let tracker: RunTracker         // @Observable
    private let distanceLabel = UILabel()
    // init 생략

    override func updateProperties() {
        super.updateProperties()
        distanceLabel.text = tracker.distanceText
    }
}
```

예전에는 이런 코드를 `layoutSubviews`에 넣는 경우가 많아서, 글자만 바꿔도 레이아웃 코드가 같이 실행됐다.
다시 실행하고 싶으면 `setNeedsUpdateProperties()`를 부른다.

### @Observable 자동 추적

`updateProperties`나 `layoutSubviews`에서 읽은 `@Observable` 값이 바뀌면 **UIKit이 알아서 다시 불러 준다.**
위 코드에서 `tracker`의 값만 바꿔도 라벨이 갱신된다. 시뮬레이터에서도 값만 바꾸니 `updateProperties`만 다시 불리고 `layoutSubviews`는 불리지 않았다.

<br>

## 6. SwiftUI에서는?

`setNeedsLayout` 같은 표시를 직접 하지 않는다. **상태를 바꾸는 것이 곧 표시**다.

| UIKit | SwiftUI |
|---|---|
| `setNeedsLayout()`, `setNeedsDisplay()` | 상태 변경 |
| `layoutSubviews` | `Layout` 프로토콜 |
| `draw(_:)` | `Canvas`, `Shape` |
| `UIView.animate` + `layoutIfNeeded` | `withAnimation { 상태 변경 }` |

모아서 한 번에 처리하는 것도 같다. 한 이벤트 안에서 상태를 여러 번 바꿔도 보통 `body`는 한 번만 다시 실행된다.

<br>

## 7. 면접 포인트

- **setNeedsLayout과 layoutIfNeeded의 차이는?**
  → `setNeedsLayout`은 다음 업데이트 주기에 레이아웃하도록 표시만 하고, `layoutIfNeeded`는 표시가 있으면 즉시 레이아웃합니다. 제약 조건 애니메이션은 블록 안에서 `layoutIfNeeded`를 불러야 동작합니다.
- **layoutSubviews는 언제 불리나요?**
  → 크기가 바뀌거나, 서브뷰가 추가되거나, `setNeedsLayout`이 불렸을 때 다음 업데이트 주기에 시스템이 부릅니다. 직접 호출하지 않습니다.
- **setNeedsLayout과 setNeedsDisplay의 차이는?**
  → 앞의 것은 서브뷰의 위치와 크기를 다시 계산하고, 뒤의 것은 뷰의 내용을 `draw`로 다시 그립니다.
- **RunLoop란 무엇인가요?**
  → 스레드가 이벤트를 기다리고 처리하는 반복 구조입니다. 메인 런루프는 이벤트를 처리한 뒤 밀린 레이아웃과 그리기를 한 번에 반영합니다. 그래서 메인 스레드를 막으면 터치도 화면 갱신도 멈춥니다.
- **스크롤이 버벅이면 어떻게 접근하나요?**
  → Instruments로 커밋 hitch인지 렌더 hitch인지 먼저 구분합니다. 커밋이 늦으면 메인 스레드의 레이아웃이나 이미지 디코딩을 줄이고, 렌더가 늦으면 그림자나 마스크 같은 레이어 효과를 단순하게 만듭니다.
- **제약 조건, 레이아웃, 그리기는 어떤 순서로 처리되나요?**
  → 제약 조건으로 규칙을 정하고, 레이아웃으로 위치와 크기를 계산하고, 마지막에 내용을 그립니다.
