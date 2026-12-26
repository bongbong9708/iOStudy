# 🔄 iOS Lifecycle

> 앱 → 화면 → 뷰로, **큰 단위에서 작은 단위로** 내려가며 생명주기를 공부한다.
> 예제는 [아키텍처 노트](../Architecture/README.md)와 같은 러닝 앱이다.
> 호출 순서는 외운 것이 아니라 **iOS 27.3 시뮬레이터에서 로그를 찍어 확인한 것**이다. 문서에 없는 세부 동작은 버전에 따라 달라질 수 있다.

<br>

## 🗺️ 전체 흐름

```mermaid
flowchart TD
    subgraph APP["① 앱 (App · Scene)"]
        direction LR
        A1["실행"] --> A2["Active"] --> A3["Background"] --> A4["Suspended"]
    end
    subgraph VC["② 화면 (UIViewController)"]
        direction LR
        B1["viewDidLoad"] --> B2["나타남"] --> B3["사라짐"] --> B4["deinit"]
    end
    subgraph SUI["③ 화면 (SwiftUI)"]
        direction LR
        C1["상태 생성"] --> C2["onAppear · task"] --> C3["onDisappear"] --> C4["상태 해제"]
    end
    subgraph V["④ 뷰 업데이트 (UIView)"]
        direction LR
        D1["제약 조건"] --> D2["레이아웃"] --> D3["그리기"]
    end
    APP -- "UIKit" --> VC
    APP -- "SwiftUI" --> SUI
    VC --> V

    style APP fill:#F3F4F6,stroke:#9CA3AF,color:#111827
    style VC fill:#EFF6FF,stroke:#3B82F6,color:#111827
    style SUI fill:#F5F3FF,stroke:#8B5CF6,color:#111827
    style V fill:#ECFDF5,stroke:#10B981,color:#111827
```

<br>

## 📋 파일별 한 줄 요약

| # | 주제 | 한 줄 요약 | 핵심 키워드 |
|:---:|---|---|---|
| 1 | [App · Scene](01_App_Scene.md) | 언제든 종료될 수 있으니 백그라운드로 갈 때 저장한다 | 앱 상태 5가지, Scene 해제와 복원, `beginBackgroundTask` |
| 2 | [ViewController](02_ViewController.md) | 몇 번 불리는지, 그 시점에 무엇이 준비됐는지가 중요하다 | `viewIsAppearing`, 시트, 중복 구독, `deinit` |
| 3 | [SwiftUI](03_SwiftUI.md) | View가 아니라 identity가 상태의 수명을 정한다 | `.task`, `@State`, Lazy 목록, UIKit 혼용 |
| 4 | [View 레이아웃](04_View_Layout.md) | 바로 그리지 않고 표시해 뒀다가 한꺼번에 처리한다 | `setNeedsLayout`, `layoutIfNeeded`, RunLoop, hitch |

<br>

## ⚡ 헷갈리는 것 모음

| 상황 | 결과 |
|---|---|
| 홈에 나갔다가 돌아왔다 | `viewWillAppear` ❌ → `sceneWillEnterForeground`를 쓴다 |
| `pageSheet`를 닫았다 | 아래 화면의 `viewWillAppear` ❌ |
| `fullScreen`을 닫았다 | 아래 화면의 `viewWillAppear` ✅ |
| SwiftUI `sheet`, `fullScreenCover`를 닫았다 | 아래 화면의 `onAppear` ❌ |
| push했다가 돌아왔다 | `viewDidLoad` ❌, `viewWillAppear` ✅ / SwiftUI는 `onAppear`와 `.task` 모두 다시 실행 |
| 스와이프로 뒤로 가다가 취소했다 | `viewWillDisappear` ✅, `viewDidDisappear` ❌ |
| ↳ 이때 `viewWillAppear`는 | 짝 없이 한 번 더 불린다 → 중복 구독 주의 |
| Suspended 상태에서 앱이 종료됐다 | 콜백 없음 |
| 시스템이 Scene만 해제했다 | `sceneDidDisconnect` ✅, 앱은 살아 있을 수 있다 |
| `VStack`의 안 보이는 행 | `onAppear` ✅ (`LazyVStack`, `List`는 ❌) |

<br>

## 🔁 UIKit ↔ SwiftUI

| 하고 싶은 일 | UIKit | SwiftUI |
|---|---|---|
| 백그라운드로 갈 때 저장 | `sceneDidEnterBackground` | `onChange(of: scenePhase)` |
| 화면을 처음 구성 | `viewDidLoad` | `body`, `@State` 초기값 |
| 화면이 보일 때 데이터 요청 | `viewDidLoad` 또는 `viewIsAppearing` + `Task` | `.task` |
| 화면을 떠날 때 작업 취소 | `viewDidDisappear`에서 직접 취소 | `.task`가 자동으로 취소 |
| 값이 바뀌면 화면 갱신 | `setNeedsLayout`, iOS 26부터 `updateProperties` | 상태 변경 |
