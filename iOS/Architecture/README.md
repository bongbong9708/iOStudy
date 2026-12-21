# 🏛️ iOS Architecture

> iOS 앱에서 자주 쓰는 아키텍처를 **나온 순서대로** 공부하고, 실무에서는 어떻게 조합하는지까지 정리한다.
> 모든 예제는 같은 앱(**러닝 기록 목록**)을 각 아키텍처로 다시 만들면서 차이를 비교한다.

<br>

## 🗺️ 전체 흐름

각 아키텍처는 **앞 단계의 문제**를 풀려고 나왔다.

```mermaid
flowchart LR
    MVC["1. MVC"] -- "Massive VC<br/>로직 테스트 어려움" --> MVVM["2. MVVM"]
    MVVM -- "비즈니스 로직·데이터 출처가<br/>ViewModel에 섞임" --> CLEAN["3. Clean Architecture"]
    MVVM -- "상태가 여러 곳에서 바뀜" --> UDF["4. TCA<br/>5. ReactorKit"]
    CLEAN -- "레이어 규칙이 안 지켜짐<br/>빌드가 느림" --> TUIST["6. Tuist 모듈화"]
    UDF --> TUIST

    style MVC fill:#F3F4F6,stroke:#9CA3AF,color:#111827
    style MVVM fill:#FFFBEB,stroke:#F59E0B,color:#111827
    style CLEAN fill:#ECFDF5,stroke:#10B981,color:#111827
    style UDF fill:#EFF6FF,stroke:#3B82F6,color:#111827
    style TUIST fill:#F5F3FF,stroke:#8B5CF6,color:#111827
```

<br>

## 📋 파일별 한 줄 요약

### 아키텍처

| # | 주제 | 한 줄 요약 | 핵심 키워드 |
|:---:|---|---|---|
| 1 | [MVC](01_MVC.md) | Apple 기본 구조. Controller가 모든 걸 떠안으면 Massive VC가 된다 | Massive VC, Apple MVC vs 전통 MVC |
| 2 | [MVVM](02_MVVM.md) | 화면 상태와 로직을 UIKit 없는 ViewModel로. View는 바인딩해서 그리기만 | Combine, `@Observable`, Input/Output |
| 3 | [Clean Architecture](03_CleanArchitecture.md) | 앱 전체를 Domain · Data · Presentation 레이어로. 의존성은 안쪽으로만 | 의존성 규칙, DIP, UseCase, DTO |
| 4 | [TCA](04_TCA.md) | 상태는 Reducer 한 곳에서만 바뀐다. 부수 효과는 Effect, 테스트는 TestStore | State · Action · Reducer · Effect, `@Dependency` |
| 5 | [ReactorKit](05_ReactorKit.md) | RxSwift 기반 단방향 구조. Action → Mutation → State | `mutate` / `reduce`, `@Pulse` |
| 6 | [Tuist](06_Tuist.md) | 프로젝트를 Swift 코드로 정의하고 모듈로 나눈다. 레이어 규칙을 컴파일러가 강제 | `Project.swift`, µFeatures, Interface 모듈 |

### 보조 개념 (Supporting)

| 주제 | 한 줄 요약 | 핵심 키워드 |
|---|---|---|
| [Coordinator / Router](Supporting/Coordinator.md) | 화면 전환 책임을 VC 밖으로. 화면은 "탭됐어요"만 알린다 | MVVM-C, `NavigationStack(path:)` |
| [DI](Supporting/DI.md) | 필요한 걸 직접 만들지 말고 밖에서 받는다. 조립은 한곳에서 | 생성자 주입, Composition Root, Swinject · Needle |
| [Repository](Supporting/Repository.md) | 데이터가 서버에서 오는지 캐시에서 오는지 숨긴다 | DataSource, 캐시 전략, DTO ↔ Entity |

<br>

## ⚖️ 아키텍처 비교

| | MVC | MVVM | Clean | TCA | ReactorKit |
|---|:---:|:---:|:---:|:---:|:---:|
| 다루는 범위 | 화면 | 화면 | **앱 전체 (레이어)** | 화면 + 조합 | 화면 |
| 데이터 흐름 | 양방향 | 양방향 가능 | (화면 패턴에 따름) | **단방향** | **단방향** |
| 상태를 바꾸는 곳 | VC 곳곳 | ViewModel 메서드들 | (화면 패턴에 따름) | Reducer 하나 | `reduce` 하나 |
| 테스트 용이성 | ⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| 보일러플레이트 | 적음 | 보통 | 많음 | 많음 | 보통 |
| 러닝 커브 | 낮음 | 낮음 | 중간 | **높음** | 중간 (Rx 필요) |
| 외부 라이브러리 | 없음 | 없음 (선택: Rx) | 없음 | TCA | ReactorKit + RxSwift |
| 잘 맞는 UI | UIKit | UIKit, SwiftUI | 무관 | **SwiftUI** | **UIKit** |

⚠️ **Clean Architecture는 다른 것들과 같은 층위가 아니다.** MVC·MVVM·TCA·ReactorKit은 "화면 하나를 어떻게 나눌지", Clean은 "앱 전체를 어떻게 나눌지"다. 그래서 **함께** 쓴다.

<br>

## 🧱 객체지향 관점에서 보면

MVC → MVVM → Clean으로 가는 흐름은 **SOLID 원칙을 점점 더 지키는 과정**이다.

| 원칙 | MVC에서 | MVVM / Clean에서 |
|---|---|---|
| **S** 단일 책임 | VC가 바뀌는 이유가 너무 많다 (디자인, 서버, 규칙, 흐름) | View는 그리기, ViewModel은 화면 로직, UseCase는 규칙, Repository는 데이터. **바뀌는 이유가 하나씩** |
| **O** 개방-폐쇄 | 서버를 캐시로 바꾸면 VC를 고친다 | 새 Repository 구현만 추가한다. UIKit → SwiftUI로 바꿔도 ViewModel은 그대로 |
| **L** 리스코프 치환 | 구체 타입을 직접 써서 바꿔 끼울 일이 없다 | `RunRepository` 자리에 진짜든 Mock이든 넣을 수 있다. **테스트가 이 원칙에 기댄다** |
| **I** 인터페이스 분리 | MVP의 큰 View 프로토콜이 반대 사례 | `FetchRunsUseCase`, `SaveRunUseCase`처럼 필요한 것만 담은 작은 프로토콜 |
| **D** 의존성 역전 | VC가 `RunService()`를 직접 만든다 | 프로토콜에 의존하고 구현은 밖에서 주입받는다. Repository 프로토콜이 Domain에 있는 이유 ([Clean](03_CleanArchitecture.md), [DI](Supporting/DI.md)) |

SOLID 말고도 좋아지는 것:
- **캡슐화**: `private(set) var state`로 View는 상태를 읽기만 한다. 상태를 바꾸는 길이 ViewModel 메서드뿐이라 잘못된 상태가 생길 경로가 줄어든다.
- **낮은 결합도, 높은 응집도**: 관련된 것끼리 모이고, 서로는 프로토콜로만 안다.
- **다형성**: 같은 프로토콜 뒤에서 Live, Mock, InMemory 구현을 상황에 따라 바꿔 쓴다.

### 그다음은 오히려 객체지향에서 멀어진다

[TCA](04_TCA.md), [ReactorKit](05_ReactorKit.md)은 상태를 **값 타입(struct)** 으로 두고, Reducer는 `(State, Action) → 새 State`인 **순수 함수**다. 고전적인 객체지향보다 **함수형** 쪽 아이디어다.

Swift가 클래스 상속보다 **프로토콜과 값 타입** 중심(프로토콜 지향)이라, iOS 아키텍처도 이렇게 흘러간다.
**객체지향 원칙(SOLID)으로 책임을 나누고, 상태는 값 타입과 단방향 흐름으로 안정적으로 관리한다.**

> 💬 면접 답변: MVC에서 MVVM, Clean Architecture로 가는 흐름은 단일 책임 원칙에 맞게 VC의 책임을 나누고, 의존성 역전으로 구체 구현 대신 프로토콜에 의존하게 만드는 과정이라고 생각합니다. 덕분에 구현을 바꿔 끼울 수 있어서 테스트와 확장이 쉬워집니다.

<br>

## 🧩 실무 조합

실무에서는 하나만 고르지 않고 **층마다 하나씩 골라 조합**한다.

```mermaid
flowchart TB
    subgraph PROJ["프로젝트 구조: Tuist / SPM 모듈화"]
        direction TB
        subgraph PRES["Presentation 레이어"]
            P1["화면 패턴: MVVM 또는 TCA 또는 ReactorKit"]
            P2["화면 전환: Coordinator / Router"]
        end
        subgraph DOM["Domain 레이어"]
            D1["Entity · UseCase · Repository 프로토콜"]
        end
        subgraph DATA["Data 레이어"]
            DA1["Repository 구현 · DataSource · DTO"]
        end
        PRES --> DOM
        DATA -.-> DOM
    end
    DI["DI: 앱 시작 지점에서 전부 조립"] -.-> PROJ

    style PRES fill:#FFFBEB,stroke:#F59E0B,color:#111827
    style DOM fill:#ECFDF5,stroke:#10B981,color:#111827
    style DATA fill:#EFF6FF,stroke:#3B82F6,color:#111827
    style PROJ fill:#FAFAFA,stroke:#D1D5DB,color:#111827
```

| 자주 보는 조합 | 특징 |
|---|---|
| **MVVM + Coordinator + Clean** (UIKit) | UIKit 프로젝트에서 가장 흔히 보이는 조합 |
| **MVVM(`@Observable`) + Router + Clean** (SwiftUI) | SwiftUI 신규 프로젝트의 무난한 선택 |
| **TCA + Clean(Domain/Data) + Tuist** | SwiftUI 중심 큰 앱. 화면 전환도 TCA가 맡는다 |
| **ReactorKit + Coordinator(RxFlow) + Clean** | RxSwift 기반 UIKit 앱 |

<br>

## ✅ 아키텍처 고르기 체크리스트

| # | 상황 | 고려할 선택 |
|:---:|---|---|
| 1 | 화면 몇 개짜리 작은 앱, 혼자, 빨리 | MVC 또는 MV(SwiftUI). 과설계하지 않기 |
| 2 | 화면 로직을 테스트하고 싶다 | MVVM |
| 3 | 비즈니스 규칙이 많고 여러 화면이 공유한다 | Clean Architecture (UseCase) |
| 4 | 서버 + 로컬 DB, 오프라인 지원 | Repository |
| 5 | 상태가 복잡하고 "이 값이 왜 바뀌었지?"가 잦다 | 단방향: SwiftUI면 TCA, Rx 기반 UIKit이면 ReactorKit |
| 6 | 화면 흐름이 복잡하고 화면을 재사용한다 | Coordinator / Router |
| 7 | 여러 명이 작업하고 빌드가 느리다, 레이어 규칙이 자꾸 깨진다 | Tuist / SPM 모듈화 |
| 8 | 팀이 새 라이브러리를 학습하고 계속 따라갈 수 있나? | 아니라면 TCA·ReactorKit보다 MVVM |

**기준은 "유행"이 아니라 팀 규모, 앱 수명, 테스트 필요성, 팀이 이미 아는 것이다.**
