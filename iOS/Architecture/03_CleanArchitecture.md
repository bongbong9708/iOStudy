# 3. Clean Architecture

> MVC·MVVM이 **화면 하나**를 어떻게 나눌지에 대한 패턴이라면, Clean Architecture는 **앱 전체를 레이어로** 나누는 규칙이다.
> 그래서 MVVM과 **경쟁하는 게 아니라 함께** 쓴다. (Presentation 레이어 안에서 MVVM)

<br>

## 1. 핵심 개념

### 원래 그림: 동심원과 의존성 규칙

Robert C. Martin(Uncle Bob)이 2012년에 정리한 개념이다.

```mermaid
flowchart LR
    F["Frameworks & Drivers<br/>(UIKit, URLSession, DB)"] --> I["Interface Adapters<br/>(ViewModel, Repository 구현)"]
    I --> U["Use Cases<br/>(앱의 비즈니스 규칙)"]
    U --> E["Entities<br/>(핵심 규칙과 데이터)"]

    style E fill:#ECFDF5,stroke:#10B981,color:#111827
    style U fill:#EFF6FF,stroke:#3B82F6,color:#111827
    style I fill:#FFFBEB,stroke:#F59E0B,color:#111827
    style F fill:#F3F4F6,stroke:#9CA3AF,color:#111827
```

**의존성 규칙(Dependency Rule): 소스 코드 의존성은 항상 안쪽으로만 향한다.**
- 안쪽(Entity, UseCase)은 바깥(UIKit, 서버, DB)을 **전혀 모른다.**
- 그래서 서버를 바꾸든, UIKit을 SwiftUI로 바꾸든 **안쪽 코드는 그대로**다.

### iOS에서 쓰는 3레이어

실무에서는 동심원을 보통 3개 레이어로 단순화한다.

| 레이어 | 한 마디로 | 동심원에서 |
|---|---|---|
| **Presentation** (표현 레이어) | **화면**. 사용자에게 보여주고 입력을 받는다 | Interface Adapters + Frameworks (UI 쪽) |
| **Domain** (도메인 레이어) | **앱의 규칙**. 이 앱이 무엇을 하는지 | Entities + Use Cases |
| **Data** (데이터 레이어) | **데이터를 가져오고 저장**한다. 서버, DB, 캐시 | Interface Adapters + Frameworks (데이터 쪽) |

```mermaid
flowchart TB
    subgraph P["🖥️ Presentation 레이어: 화면"]
        V[View] --> VM[ViewModel]
    end
    subgraph D["🧠 Domain 레이어: 앱의 규칙 (가장 안쪽, 순수 Swift)"]
        UC[UseCase] --> RP["Repository «protocol»"]
        UC --> EN[Entity]
    end
    subgraph DA["💾 Data 레이어: 데이터 가져오기·저장"]
        RI[Repository 구현] --> API[API / DB]
        RI --> DTO[DTO]
    end
    VM -- 의존 --> UC
    RP -. "Data가 구현하고 Domain에 의존 (DIP)" .- RI

    style D fill:#ECFDF5,stroke:#10B981,color:#111827
    style P fill:#FFFBEB,stroke:#F59E0B,color:#111827
    style DA fill:#EFF6FF,stroke:#3B82F6,color:#111827
```

**Presentation → Domain ← Data**: 두 레이어가 모두 **Domain을 향해** 의존한다. Domain은 아무도 모른다.

| 레이어 | 들어가는 것 | 아는 것 | 러닝 앱 예시 |
|---|---|---|---|
| **Presentation** | View, ViewModel | Domain | `RunListView`, `RunListViewModel` |
| **Domain** | Entity, UseCase, Repository **프로토콜** | 아무것도 모른다 (Foundation 정도만) | `Run`, `SaveRunUseCase` ("100m 미만은 저장 안 함"), `RunRepository` |
| **Data** | Repository **구현**, DTO, API 클라이언트, DB | Domain | `DefaultRunRepository`, `RunDTO` |

### 핵심 포인트: 의존성 역전 (DIP)

UseCase는 데이터를 가져와야 하니까 Data에 의존할 것 같지만, 화살표가 **반대**다.

- Domain이 `RunRepository` 프로토콜을 **선언**한다. ("나는 이런 게 필요해")
- Data가 그 프로토콜을 **구현**한다.
- 그래서 Data → Domain 방향으로 의존하고, Domain은 깨끗하게 남는다.

이게 SOLID의 **D (Dependency Inversion Principle)** 다.

<br>

## 2. 예시 코드: 러닝 기록 목록 + 저장

비즈니스 규칙을 보여주려고 **저장 기능**도 넣었다.
규칙: **100m 미만 기록은 저장하지 않는다**, 목록은 **최신순**.

### Domain

```swift
// Entity: 앱의 핵심 데이터. 서버 JSON 모양과 상관없다.
struct Run: Equatable, Identifiable {
    let id: UUID
    let distance: Double        // 미터
    let duration: TimeInterval  // 초
    let startedAt: Date
}

enum RunError: Error, Equatable {
    case tooShort
}

// Repository 프로토콜: Domain이 "필요한 것"을 선언
protocol RunRepository {
    func fetchRuns() async throws -> [Run]
    func save(_ run: Run) async throws
}

// UseCase: 앱의 비즈니스 규칙 하나
protocol FetchRunsUseCase {
    func execute() async throws -> [Run]
}

final class DefaultFetchRunsUseCase: FetchRunsUseCase {
    private let repository: RunRepository

    init(repository: RunRepository) {
        self.repository = repository
    }

    func execute() async throws -> [Run] {
        try await repository.fetchRuns()
            .sorted { $0.startedAt > $1.startedAt }      // 규칙: 최신순
    }
}

protocol SaveRunUseCase {
    func execute(_ run: Run) async throws
}

final class DefaultSaveRunUseCase: SaveRunUseCase {
    private let repository: RunRepository
    static let minimumDistance: Double = 100

    init(repository: RunRepository) {
        self.repository = repository
    }

    func execute(_ run: Run) async throws {
        guard run.distance >= Self.minimumDistance else {  // 규칙: 100m 미만은 저장 안 함
            throw RunError.tooShort
        }
        try await repository.save(run)
    }
}
```

Domain에는 `import UIKit`도, `URLSession`도, JSON 키 이름도 없다.

### Data

```swift
// DTO: 서버 응답 모양 그대로
struct RunDTO: Codable {
    let id: String
    let distanceMeters: Double
    let durationSeconds: Double
    let startedAt: Date

    func toDomain() -> Run? {
        guard let uuid = UUID(uuidString: id) else { return nil }
        return Run(id: uuid, distance: distanceMeters, duration: durationSeconds, startedAt: startedAt)
    }

    init(run: Run) {
        id = run.id.uuidString
        distanceMeters = run.distance
        durationSeconds = run.duration
        startedAt = run.startedAt
    }
}

final class DefaultRunRepository: RunRepository {
    private let session: URLSession
    private let baseURL = URL(string: "https://api.example.com")!

    private let decoder: JSONDecoder = {
        let decoder = JSONDecoder()
        decoder.keyDecodingStrategy = .convertFromSnakeCase
        decoder.dateDecodingStrategy = .iso8601
        return decoder
    }()

    private let encoder: JSONEncoder = {
        let encoder = JSONEncoder()
        encoder.keyEncodingStrategy = .convertToSnakeCase
        encoder.dateEncodingStrategy = .iso8601
        return encoder
    }()

    init(session: URLSession = .shared) {
        self.session = session
    }

    func fetchRuns() async throws -> [Run] {
        let (data, _) = try await session.data(from: baseURL.appending(path: "runs"))
        return try decoder.decode([RunDTO].self, from: data).compactMap { $0.toDomain() }
    }

    func save(_ run: Run) async throws {
        var request = URLRequest(url: baseURL.appending(path: "runs"))
        request.httpMethod = "POST"
        request.httpBody = try encoder.encode(RunDTO(run: run))
        _ = try await session.data(for: request)
    }
}
```

- 서버가 `distance_meters`를 `distance_m`으로 바꿔도 **고칠 곳은 DTO뿐**이다.
- 로컬 DB 캐시를 붙이는 것도 이 레이어 안의 일이다 → [Repository](Supporting/Repository.md)

### Presentation

```swift
@MainActor
@Observable
final class RunListViewModel {
    private(set) var items: [RunCellModel] = []
    private(set) var errorMessage: String?

    private let fetchRuns: FetchRunsUseCase      // Repository가 아니라 UseCase에 의존

    init(fetchRuns: FetchRunsUseCase) {
        self.fetchRuns = fetchRuns
    }

    func load() async {
        do {
            items = try await fetchRuns.execute().map(RunCellModel.init)
        } catch {
            errorMessage = "기록을 불러오지 못했어요"
        }
    }
}
```

View는 [MVVM](02_MVVM.md)과 같다. ViewModel은 이제 **"최신순 정렬"이라는 규칙을 모른다.** 그건 Domain의 일이다.

### 조립 (Composition Root)

모든 객체는 앱 시작 지점에서 한 번에 조립한다.

```swift
let repository = DefaultRunRepository()
let fetchRuns = DefaultFetchRunsUseCase(repository: repository)
let viewModel = RunListViewModel(fetchRuns: fetchRuns)
let view = RunListView(viewModel: viewModel)
```

화면이 많아지면 이 조립 코드를 어떻게 관리할지가 문제다 → [DI](Supporting/DI.md)

### 테스트: 레이어마다 따로

```swift
final class MockRunRepository: RunRepository {
    var runs: [Run] = []
    private(set) var savedRuns: [Run] = []

    func fetchRuns() async throws -> [Run] { runs }
    func save(_ run: Run) async throws { savedRuns.append(run) }
}

final class SaveRunUseCaseTests: XCTestCase {
    func test_100m_미만은_저장하지_않는다() async {
        let repository = MockRunRepository()
        let sut = DefaultSaveRunUseCase(repository: repository)
        let shortRun = Run(id: UUID(), distance: 50, duration: 30, startedAt: .now)

        do {
            try await sut.execute(shortRun)
            XCTFail("에러가 나야 한다")
        } catch {
            XCTAssertEqual(error as? RunError, .tooShort)
        }
        XCTAssertTrue(repository.savedRuns.isEmpty)
    }
}
```

비즈니스 규칙을 **서버도, UI도 없이** 검증한다.

<br>

## 3. 폴더 구조 예시

```
RunApp/
├── Domain/
│   ├── Entities/        Run.swift
│   ├── UseCases/        FetchRunsUseCase.swift, SaveRunUseCase.swift
│   └── Repositories/    RunRepository.swift        ← 프로토콜만
├── Data/
│   ├── Repositories/    DefaultRunRepository.swift
│   ├── DTOs/            RunDTO.swift
│   └── Network/         APIClient.swift
├── Presentation/
│   └── RunList/         RunListView.swift, RunListViewModel.swift
└── App/
    └── AppContainer.swift                          ← 조립
```

폴더로만 나누면 규칙을 어겨도 컴파일러가 막아주지 않는다.
레이어를 **모듈(프레임워크)로** 나누면 Domain에서 Data를 `import`하는 순간 빌드가 깨진다 → [Tuist](06_Tuist.md)

<br>

## 4. 주의할 점: 과설계

| 흔한 문제 | 이렇게 생각하기 |
|---|---|
| UseCase가 Repository를 **그대로 호출만** 한다 | 규칙이 없는 UseCase는 생략하고 ViewModel이 Repository를 직접 써도 된다. 팀 규칙으로 정하기 |
| Entity와 DTO가 **완전히 똑같다** | 서버 모양이 바뀔 일이 거의 없다면 매핑 비용이 더 클 수 있다. 하지만 서버를 통제하지 못한다면 나누는 게 안전 |
| 파일 수가 폭발한다 | 화면 하나 추가에 파일 6~8개. 작은 앱에는 과하다 |
| 프로토콜이 구현체 하나뿐 | 테스트에서 Mock으로 바꿀 일이 있으면 의미가 있다. 없으면 고민해보기 |

<br>

## 5. 장단점

| 👍 장점 | 👎 단점 |
|---|---|
| 비즈니스 규칙이 UI·서버와 분리돼 **바뀌어도 영향이 적다** | 파일과 보일러플레이트가 **많다** |
| 레이어별로 **테스트하기 쉽다** | 작은 앱에서는 과설계가 되기 쉽다 |
| 역할이 명확해서 **여러 명이 동시에** 작업하기 좋다 | 레이어를 넘나드는 매핑(DTO ↔ Entity ↔ CellModel)이 반복된다 |
| 프레임워크(UIKit → SwiftUI) 교체에 강하다 | "UseCase에 뭘 넣을지" 같은 판단 기준을 팀이 맞춰야 한다 |

**언제 쓰나?** 오래 유지보수할 앱, 비즈니스 규칙이 많은 앱, 여러 명이 함께 만드는 앱.

<br>

## 6. SwiftUI에서는?

레이어 구조는 그대로다. **Presentation 레이어의 모양만** 바뀐다.
- Presentation: SwiftUI View + `@Observable` ViewModel (또는 TCA Feature)
- Domain, Data: 한 줄도 바뀌지 않는다 ← 이게 Clean Architecture의 장점

<br>

## 7. 면접 포인트

- **Clean Architecture와 MVVM의 관계는?**
  → MVVM은 화면 단위 패턴이고, Clean Architecture는 앱 전체를 레이어로 나누는 규칙이라 함께 씁니다. Presentation 레이어 안에서 MVVM을 씁니다.
- **의존성 규칙이 뭔가요?**
  → 의존성은 항상 바깥에서 안쪽으로만 향해야 한다는 규칙입니다. Domain은 UI나 서버 같은 세부 구현을 몰라야 합니다.
- **Repository 프로토콜은 왜 Domain에 있나요?**
  → Domain이 필요한 기능을 프로토콜로 선언하고 Data가 구현하게 해서, 의존 방향을 Data → Domain으로 뒤집기 위해서입니다(DIP).
- **UseCase는 왜 필요한가요? 그냥 Repository 부르면 안 되나요?**
  → 여러 화면이 공유하는 비즈니스 규칙을 한곳에 모으기 위해서입니다. 다만 규칙 없이 전달만 하는 UseCase는 과설계일 수 있어서 팀 규칙으로 정하는 게 좋다고 생각합니다.
- **Entity와 DTO를 나누는 이유는?**
  → 서버 응답 형식이 바뀌어도 앱 내부 로직이 영향을 받지 않도록 하기 위해서입니다.
