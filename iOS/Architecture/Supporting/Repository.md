# Repository 패턴

> **데이터가 어디서 오는지(서버, DB, 캐시)를 숨기는** 추상화.
> 사용하는 쪽은 "러닝 기록 줘"라고만 하고, 서버에서 오는지 로컬 DB에서 오는지 모른다.

<br>

## 1. 핵심 개념

```mermaid
flowchart LR
    UC["UseCase / ViewModel"] --> R["RunRepository «protocol»"]
    RI[DefaultRunRepository] -. 구현 .-> R
    RI --> Remote["RemoteDataSource<br/>(API)"]
    RI --> Local["LocalDataSource<br/>(SwiftData, CoreData, 파일)"]

    style R fill:#ECFDF5,stroke:#10B981,color:#111827
    style RI fill:#EFF6FF,stroke:#3B82F6,color:#111827
```

| 구성 | 하는 일 |
|---|---|
| **Repository 프로토콜** | 필요한 데이터 연산을 **도메인 언어로** 선언 (`fetchRuns`, `save`). Domain 레이어에 둔다 |
| **Repository 구현** | 어떤 소스를 언제 쓸지 결정 (캐시 먼저? 서버 먼저?), DTO ↔ Entity 변환 |
| **DataSource** | 실제 소스 하나와 통신 (API 호출, DB 쿼리). 판단 로직 없음 |

### 왜 쓰나

- 서버 API가 바뀌거나, 오프라인 지원을 위해 로컬 DB를 붙여도 **사용하는 쪽(UseCase, ViewModel)은 그대로**다.
- 테스트에서 **Mock Repository**로 바꾸면 서버 없이 테스트할 수 있다.
- SwiftUI Preview에 **가짜 데이터**를 넣기도 쉽다.

<br>

## 2. 예시 코드: 캐시 + 서버

러닝 앱은 **오프라인에서도 기록을 볼 수 있어야** 한다. 그래서 "서버 먼저, 실패하면 로컬 캐시"로 만든다.

### Domain: 프로토콜

```swift
protocol RunRepository {
    func fetchRuns() async throws -> [Run]
    func save(_ run: Run) async throws
}
```

[Clean Architecture](../03_CleanArchitecture.md)의 그 프로토콜이다. Domain은 이것만 안다.

### Data: DataSource

```swift
protocol RunRemoteDataSource {
    func fetchRuns() async throws -> [RunDTO]
    func upload(_ dto: RunDTO) async throws
}

protocol RunLocalDataSource {
    func loadRuns() throws -> [Run]
    func saveRuns(_ runs: [Run]) throws
    func append(_ run: Run) throws
}
```

### Data: Repository 구현

```swift
final class DefaultRunRepository: RunRepository {
    private let remote: RunRemoteDataSource
    private let local: RunLocalDataSource

    init(remote: RunRemoteDataSource, local: RunLocalDataSource) {
        self.remote = remote
        self.local = local
    }

    func fetchRuns() async throws -> [Run] {
        do {
            let runs = try await remote.fetchRuns().compactMap { $0.toDomain() }
            try? local.saveRuns(runs)              // 성공하면 캐시 갱신
            return runs
        } catch {
            let cached = try local.loadRuns()       // 실패하면 캐시
            guard !cached.isEmpty else { throw error }
            return cached
        }
    }

    func save(_ run: Run) async throws {
        try local.append(run)                       // 먼저 로컬에 (오프라인에서도 기록이 사라지지 않게)
        try await remote.upload(RunDTO(run: run))
    }
}
```

**캐시 전략**은 Repository의 일이다. ViewModel이 "캐시 먼저 볼까 서버 먼저 볼까"를 고민하지 않는다.

### 테스트와 Preview: 가짜 Repository

```swift
final class InMemoryRunRepository: RunRepository {
    private var runs: [Run]

    init(runs: [Run] = []) {
        self.runs = runs
    }

    func fetchRuns() async throws -> [Run] { runs }
    func save(_ run: Run) async throws { runs.append(run) }
}

#Preview {
    RunListView(viewModel: RunListViewModel(
        fetchRuns: DefaultFetchRunsUseCase(repository: InMemoryRunRepository(runs: [
            Run(id: UUID(), distance: 5000, duration: 1500, startedAt: .now),
        ]))
    ))
}
```

Repository 구현도 따로 테스트할 수 있다: 가짜 Remote가 에러를 던지게 하고, 캐시가 반환되는지 확인한다.

<br>

## 3. 헷갈리는 것들 비교

| | Repository | Service / API Client | DataSource | UseCase |
|---|---|---|---|---|
| 역할 | 데이터 **출처를 숨기고** 도메인 데이터 제공 | 특정 기능(네트워크, 위치) 제공 | 소스 **하나**와 통신 | 비즈니스 **규칙** |
| 반환 | Entity | DTO, 원시 데이터 | DTO, DB 모델 | Entity |
| 예시 | `fetchRuns()` | `request(endpoint)` | `GET /runs` | "100m 미만은 저장 안 함" |
| 레이어 | 프로토콜: Domain / 구현: Data | Data | Data | Domain |

<br>

## 4. 주의할 점

| 실수 | 이렇게 |
|---|---|
| 모든 Entity에 똑같은 `Repository<T>` 제네릭 CRUD | 화면과 도메인에 **필요한 연산만** 선언한다 (`fetchRecentRuns(limit:)` 등) |
| Repository가 DTO를 그대로 반환 | Repository 밖으로는 **Entity만** 나가야 한다. DTO는 Data 레이어에 가둔다 |
| Repository에 비즈니스 규칙을 넣음 | "100m 미만 저장 금지"는 UseCase의 일. Repository는 **저장하라면 저장**한다 |
| 데이터 소스가 하나뿐인데 계층을 너무 많이 둠 | Remote 하나면 DataSource 없이 Repository가 API를 바로 불러도 된다 |

<br>

## 5. 면접 포인트

- **Repository 패턴을 쓰는 이유는?**
  → 데이터 출처를 추상화해서 서버나 DB가 바뀌어도 사용하는 쪽이 영향을 받지 않고, 테스트와 Preview에서 가짜 구현으로 바꾸기 쉽기 때문입니다.
- **Repository와 UseCase의 차이는?**
  → Repository는 데이터를 어디서 어떻게 가져오고 저장할지를 맡고, UseCase는 그 데이터로 지켜야 할 비즈니스 규칙을 맡습니다.
- **오프라인 지원은 어떻게 하나요?**
  → Repository 안에서 Remote와 Local DataSource를 조합합니다. 서버 응답을 로컬에 캐시하고, 실패하면 캐시를 돌려주는 식으로 처리하고, 이 전략은 Repository 밖에서는 보이지 않게 합니다.
- **Repository 프로토콜은 어느 레이어에 두나요?**
  → Domain에 두고 구현은 Data에 둡니다. 그래야 Domain이 Data에 의존하지 않습니다(DIP).
