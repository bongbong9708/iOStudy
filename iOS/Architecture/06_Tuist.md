# 6. Tuist (프로젝트 생성과 모듈화)

> 앞의 1~5가 **코드를 어떻게 나눌지**였다면, Tuist는 **프로젝트를 어떻게 나눌지**다.
> Xcode 프로젝트를 Swift 코드로 정의하고 생성해 주는 도구로, 모듈화를 쉽게 해준다.
> 기준: Tuist **4.x** (2026년 기준 4.2xx 버전대)

<br>

## 1. 왜 필요한가

### 문제 1: `.xcodeproj` 충돌

`project.pbxproj`는 사람이 읽기 어려운 파일이다. 두 명이 동시에 파일을 추가하면 **머지 충돌**이 나고, 고치기도 어렵다.
→ Tuist는 `Project.swift`(Swift 코드)를 **진짜 원본**으로 두고, `.xcodeproj`는 매번 생성한다. `.xcodeproj`는 git에 올리지 않는다.

### 문제 2: 앱이 커지면 빌드가 느려진다

하나의 타깃에 모든 코드가 있으면, 파일 하나만 고쳐도 영향 범위가 넓어 빌드가 느리다.
→ **모듈(프레임워크)로 나누면** 바뀐 모듈과 그 모듈에 의존하는 것만 다시 빌드한다.

### 문제 3: 아키텍처 규칙이 지켜지지 않는다

[Clean Architecture](03_CleanArchitecture.md)에서 "Domain은 Data를 모른다"를 폴더로만 나누면, 누군가 실수로 써도 **컴파일이 된다.**
→ Domain과 Data를 **별도 모듈**로 나누고 의존성을 선언하면, 규칙을 어기는 순간 **빌드가 깨진다.**

**그런데 Xcode에서 모듈을 직접 수십 개 관리하는 건 너무 힘들다.** → Tuist가 이걸 코드로 관리하게 해준다.

<br>

## 2. 기본 사용법

### 설치와 명령어

```bash
mise install tuist        # 권장 설치 방법 (버전 고정 가능)
tuist init                # 새 프로젝트 만들기
tuist install             # 외부 패키지(SPM) 받기
tuist generate            # .xcodeproj / .xcworkspace 생성 후 Xcode 열기
tuist graph               # 모듈 의존성 그래프 그리기
tuist edit                # 매니페스트(Project.swift)를 Xcode에서 편집
```

### 폴더 구조

```
RunApp/
├── Tuist.swift                 # Tuist 전체 설정
├── Tuist/
│   ├── Package.swift           # 외부 의존성 (SPM)
│   └── ProjectDescriptionHelpers/   # 매니페스트에서 쓰는 공통 함수
├── Project.swift               # 프로젝트 정의
├── App/
├── Features/
├── Domain/
└── Data/
```

### Project.swift

```swift
import ProjectDescription

let project = Project(
    name: "RunApp",
    targets: [
        .target(
            name: "RunApp",
            destinations: .iOS,
            product: .app,
            bundleId: "dev.example.runapp",
            deploymentTargets: .iOS("17.0"),
            infoPlist: .extendingDefault(with: [
                "UILaunchScreen": ["UIColorName": "", "UIImageName": ""],
            ]),
            sources: ["App/Sources/**"],
            resources: ["App/Resources/**"],
            dependencies: [
                .target(name: "RunListFeature"),
            ]
        ),
        .target(
            name: "RunListFeature",
            destinations: .iOS,
            product: .staticFramework,
            bundleId: "dev.example.runapp.runlist",
            sources: ["Features/RunList/Sources/**"],
            dependencies: [
                .target(name: "Domain"),
                .external(name: "ComposableArchitecture"),
            ]
        ),
        .target(
            name: "Domain",
            destinations: .iOS,
            product: .staticFramework,
            bundleId: "dev.example.runapp.domain",
            sources: ["Domain/Sources/**"],
            dependencies: []                     // 아무것도 모른다
        ),
        .target(
            name: "Data",
            destinations: .iOS,
            product: .staticFramework,
            bundleId: "dev.example.runapp.data",
            sources: ["Data/Sources/**"],
            dependencies: [
                .target(name: "Domain"),          // Data → Domain (DIP)
            ]
        ),
        .target(
            name: "DomainTests",
            destinations: .iOS,
            product: .unitTests,
            bundleId: "dev.example.runapp.domain.tests",
            sources: ["Domain/Tests/**"],
            dependencies: [.target(name: "Domain")]
        ),
    ]
)
```

이 상태에서 `Domain` 안에 `import Data`를 쓰면 **빌드가 실패**한다. 아키텍처 규칙을 컴파일러가 지켜준다.

### 외부 의존성: Tuist/Package.swift

```swift
// swift-tools-version: 6.0
import PackageDescription

#if TUIST
    import struct ProjectDescription.PackageSettings

    let packageSettings = PackageSettings(
        productTypes: [:]          // 패키지를 static/dynamic 중 무엇으로 만들지
    )
#endif

let package = Package(
    name: "RunApp",
    dependencies: [
        .package(url: "https://github.com/pointfreeco/swift-composable-architecture", from: "1.20.0"),
    ]
)
```

`tuist install`로 받고, 타깃에서는 `.external(name: "ComposableArchitecture")`로 쓴다.

### 반복 줄이기: ProjectDescriptionHelpers

모듈이 많아지면 `.target(...)` 블록이 반복된다. 공통 함수로 만든다.

```swift
// Tuist/ProjectDescriptionHelpers/Target+Module.swift
import ProjectDescription

extension Target {
    public static func module(
        _ name: String,
        path: String,
        dependencies: [TargetDependency] = []
    ) -> Target {
        .target(
            name: name,
            destinations: .iOS,
            product: .staticFramework,
            bundleId: "dev.example.runapp.\(name.lowercased())",
            deploymentTargets: .iOS("17.0"),
            sources: ["\(path)/Sources/**"],
            dependencies: dependencies
        )
    }
}

// Project.swift
import ProjectDescriptionHelpers

let project = Project(
    name: "RunApp",
    targets: [
        .module("Domain", path: "Domain"),
        .module("Data", path: "Data", dependencies: [.target(name: "Domain")]),
    ]
)
```

<br>

## 3. 모듈을 어떻게 나눌까

### 레이어 구조

```mermaid
flowchart TB
    App[App] --> F1[RunListFeature]
    App --> F2[RecordFeature]
    App --> F3[SettingsFeature]
    F1 --> Domain
    F2 --> Domain
    F3 --> Domain
    App --> Data
    Data --> Domain
    F1 --> DS[DesignSystem]
    F2 --> DS
    F3 --> DS
    Data --> Core
    Domain --> Core

    style App fill:#F5F3FF,stroke:#8B5CF6,color:#111827
    style Domain fill:#ECFDF5,stroke:#10B981,color:#111827
    style Data fill:#EFF6FF,stroke:#3B82F6,color:#111827
```

| 레이어 | 예시 | 규칙 |
|---|---|---|
| **App** | 앱 타깃, 조립(Composition Root), 화면 전환 | 모든 모듈을 알 수 있다 |
| **Feature** | RunList, Record, Settings | **Feature끼리 서로 의존하지 않는다** |
| **Domain** | Entity, UseCase, Repository 프로토콜 | 다른 레이어를 모른다 |
| **Data** | Repository 구현, API, DB | Domain만 안다 |
| **Shared / Core** | DesignSystem, Utils, Logger | 누구나 쓰지만 아무도 모른다 |

App이 Data를 아는 이유: Feature는 Domain의 프로토콜만 보고, 실제 구현(Data)은 **App이 조립할 때 주입**하기 때문이다. → [DI](Supporting/DI.md)

### µFeatures (마이크로 피처) 구조

Tuist가 제안하는 Feature 모듈 쪼개기 방식이다. Feature 하나를 5개 타깃으로 나눈다.

| 타깃 | 내용 | 누가 의존하나 |
|---|---|---|
| `RunListInterface` | 공개 프로토콜, 모델 | 다른 Feature |
| `RunList` | 실제 구현 | App만 |
| `RunListTesting` | Mock, Stub | 테스트 |
| `RunListTests` | 단위 테스트 | |
| `RunListExample` | 이 Feature만 띄우는 **작은 앱** | 개발할 때 |

- 다른 Feature가 필요하면 **Interface에만** 의존한다 → 구현이 바뀌어도 다시 빌드할 범위가 좁다.
- **Example 앱**으로 전체 앱을 빌드하지 않고 Feature 하나만 빠르게 띄워볼 수 있다.

<br>

## 4. 비교: Tuist vs 다른 방법

| | Tuist | XcodeGen | SPM만 사용 |
|---|---|---|---|
| 정의 방법 | Swift (`Project.swift`) | YAML | Swift (`Package.swift`) |
| 타입 체크, 자동완성 | ✅ | ❌ | ✅ |
| 모듈 그래프, 공통 헬퍼 | ✅ | 제한적 | 제한적 |
| 바이너리 캐시 | ✅ (`tuist cache`, 원격 캐시는 계정 필요) | ❌ | ❌ |
| 앱 타깃 설정 | ✅ | ✅ | ❌ (앱 타깃은 여전히 .xcodeproj) |
| 러닝 커브 | 중간 | 낮음 | 낮음 |

**SPM만으로 모듈화**하는 방법도 많이 쓴다. 로컬 패키지 하나에 여러 타깃을 두고 앱 프로젝트가 그걸 쓰는 방식이다. 작은 팀이면 이것만으로도 충분하다.

<br>

## 5. 장단점

| 👍 장점 | 👎 단점 |
|---|---|
| `.xcodeproj` **머지 충돌이 사라진다** | 팀원 모두 Tuist를 설치하고 `generate`해야 한다 |
| 모듈화로 **빌드 시간**이 줄고 경계가 분명해진다 | 매니페스트 문법과 Tuist 버전업을 따라가야 한다 |
| 아키텍처 규칙을 **컴파일러가 강제**한다 | 작은 앱에는 설정 비용이 더 크다 |
| 모듈 그래프를 눈으로 볼 수 있다 (`tuist graph`) | 모듈을 너무 잘게 쪼개면 오히려 관리가 힘들다 |

**언제 쓰나?** 여러 명이 함께 작업하는 앱, 모듈이 5개 이상으로 늘어나는 앱, 빌드 시간이 문제인 앱.

<br>

## 6. 면접 포인트

- **모듈화를 왜 하나요?**
  → 빌드 시간을 줄이고, 모듈 간 경계를 명확히 해서 아키텍처 규칙을 컴파일러가 지키게 하고, 기능별로 독립적으로 개발하고 테스트하기 위해서입니다.
- **Tuist를 쓰면 무엇이 좋은가요?**
  → 프로젝트를 Swift 코드로 정의해서 `.xcodeproj` 충돌이 없어지고, 많은 모듈을 일관된 규칙으로 관리할 수 있습니다.
- **Feature끼리 의존하면 안 되는 이유는?**
  → Feature끼리 서로 의존하면 순환 의존이 생기거나 하나를 고칠 때 다른 Feature까지 다시 빌드해야 합니다. 필요하면 Interface 모듈에만 의존하게 합니다.
- **static framework와 dynamic framework의 차이는?**
  → static은 앱 바이너리에 합쳐져서 실행 속도(앱 시작 시간)에 유리하고, dynamic은 런타임에 로드돼서 여러 타깃(앱, 익스텐션)이 공유할 때 용량에 유리합니다.
