# 2. MVVM (Model-View-ViewModel)

> MVC에서 VC에 몰려 있던 **"화면을 위한 상태와 로직"을 UIKit 밖으로** 꺼낸 구조.
> 지금 iOS 현업에서 가장 많이 쓰고, SwiftUI와도 잘 맞는다.

<br>

## 1. 핵심 개념

### 세 가지 역할

| 역할 | 하는 일 | UIKit을 아는가? |
|---|---|:---:|
| **Model** | 데이터와 비즈니스 규칙 | ❌ |
| **View** (+ ViewController) | 그리기, 입력을 ViewModel에 전달, ViewModel의 상태를 **구독해서** 화면 갱신 | ✅ |
| **ViewModel** | 화면 상태를 가지고, 입력을 받아 Model을 부르고, **표시용 값**으로 바꿔서 내보낸다 | ❌ |

```mermaid
flowchart LR
    V["View / ViewController"] -- "입력 (메서드 호출)" --> VM[ViewModel]
    VM -. "상태 변경 → 바인딩" .-> V
    VM -- "데이터 요청" --> M["Model / Service"]
    M -- 결과 --> VM

    style VM fill:#FFFBEB,stroke:#F59E0B
```

핵심 규칙은 **ViewModel은 View를 모른다**는 것이다.
- ViewModel에 `import UIKit`이 없다 → UIKit 없이 **단위 테스트**할 수 있다.
- ViewModel은 "이 화면엔 이런 값이 보여야 해"라고 **상태만 바꾸고**, 그리는 건 View가 알아서 한다.
- 이걸 연결하는 장치가 **바인딩(Binding)** 이다.

### 바인딩 방법

| 방법 | 쓰는 곳 | 특징 |
|---|---|---|
| 클로저 / `Observable<T>` 직접 구현 | UIKit, 라이브러리 없이 | 가볍지만 직접 관리할 게 많다 |
| **Combine** `@Published` | UIKit | Apple 기본. `sink`로 구독 |
| **RxSwift** `BehaviorRelay` | UIKit | 기존 프로젝트에 많다. 연산자가 풍부 |
| **Observation** `@Observable` | SwiftUI (iOS 17+), UIKit (iOS 26+는 기본 지원) | 읽은 프로퍼티만 자동으로 추적. 구독 코드가 거의 없다 |

### MVC에서 무엇이 바뀌었나

| MVC에서 VC가 하던 일 | MVVM에서 |
|---|---|
| `runs` 배열(상태) 보관 | ViewModel의 `state` |
| 언제 불러오고, 실패하면 뭘 보여줄지 결정 | ViewModel의 `load()` |
| 페이스 같은 표시용 계산 | ViewModel이 만드는 `RunCellModel` (Model은 깨끗하게 유지) |
| 테이블 그리기, 알림 띄우기 | **그대로 VC** |

<br>

## 2. 예시 코드: 러닝 기록 목록

### Model은 다시 순수하게

```swift
struct Run: Decodable, Equatable {
    let id: UUID
    let distance: Double        // 미터
    let duration: TimeInterval  // 초
}
```

MVC 정리에서 Model에 넣었던 `distanceText`, `paceText`는 **화면을 위한 값**이라 Model에서 빼고 ViewModel 쪽으로 옮긴다.

### 화면 전용 모델

```swift
struct RunCellModel: Equatable {
    let id: UUID
    let distanceText: String
    let paceText: String

    init(run: Run) {
        id = run.id
        distanceText = String(format: "%.2f km", run.distance / 1000)
        if run.distance > 0 {
            let secondsPerKm = Int(run.duration / (run.distance / 1000))
            paceText = String(format: "%d'%02d\" /km", secondsPerKm / 60, secondsPerKm % 60)
        } else {
            paceText = "-"
        }
    }
}
```

### ViewModel (UIKit + Combine)

```swift
import Combine   // UIKit은 import하지 않는다

@MainActor
final class RunListViewModel {
    enum State: Equatable {
        case idle
        case loading
        case loaded([RunCellModel])
        case failed(String)
    }

    @Published private(set) var state: State = .idle

    var onRunSelected: ((Run) -> Void)?      // 화면 전환은 밖(Coordinator)에 맡긴다

    private let service: RunServiceProtocol
    private var runs: [Run] = []

    init(service: RunServiceProtocol) {
        self.service = service
    }

    func load() async {
        state = .loading
        do {
            runs = try await service.fetchRuns()
            state = .loaded(runs.map(RunCellModel.init))
        } catch {
            state = .failed("기록을 불러오지 못했어요")
        }
    }

    func didSelectRow(at index: Int) {
        guard runs.indices.contains(index) else { return }
        onRunSelected?(runs[index])
    }
}
```

### ViewController: 바인딩하고 그리기만

```swift
import UIKit
import Combine

final class RunListViewController: UIViewController {
    private let viewModel: RunListViewModel
    private var cancellables = Set<AnyCancellable>()
    private var items: [RunCellModel] = []

    private let tableView = UITableView()
    private let indicator = UIActivityIndicatorView(style: .large)

    init(viewModel: RunListViewModel) {
        self.viewModel = viewModel
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { fatalError("init(coder:) has not been implemented") }

    override func viewDidLoad() {
        super.viewDidLoad()
        setupLayout()                       // 생략
        bind()
        Task { await viewModel.load() }
    }

    private func bind() {
        viewModel.$state
            .sink { [weak self] state in self?.render(state) }
            .store(in: &cancellables)
    }

    private func render(_ state: RunListViewModel.State) {
        switch state {
        case .idle:
            break
        case .loading:
            indicator.startAnimating()
        case .loaded(let items):
            indicator.stopAnimating()
            self.items = items
            tableView.reloadData()
        case .failed(let message):
            indicator.stopAnimating()
            showAlert(message)              // 생략
        }
    }
}

extension RunListViewController: UITableViewDataSource, UITableViewDelegate {
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        items.count
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "RunCell", for: indexPath)
        let item = items[indexPath.row]
        var content = cell.defaultContentConfiguration()
        content.text = item.distanceText
        content.secondaryText = item.paceText
        cell.contentConfiguration = content
        return cell
    }

    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        viewModel.didSelectRow(at: indexPath.row)
    }
}
```

VC에는 이제 **"무엇을 보여줄지"를 결정하는 코드가 없다.** 상태를 받아서 그대로 그릴 뿐이다.

### 테스트: UIKit 없이

```swift
struct StubRunService: RunServiceProtocol {
    let result: Result<[Run], Error>
    func fetchRuns() async throws -> [Run] { try result.get() }
}

@MainActor
final class RunListViewModelTests: XCTestCase {
    func test_불러오기_성공하면_셀_모델로_바뀐다() async {
        let run = Run(id: UUID(), distance: 5000, duration: 1500)
        let sut = RunListViewModel(service: StubRunService(result: .success([run])))

        await sut.load()

        XCTAssertEqual(sut.state, .loaded([RunCellModel(run: run)]))
    }

    func test_불러오기_실패하면_에러_메시지() async {
        let sut = RunListViewModel(service: StubRunService(result: .failure(URLError(.notConnectedToInternet))))

        await sut.load()

        XCTAssertEqual(sut.state, .failed("기록을 불러오지 못했어요"))
    }
}
```

MVC에서는 VC를 띄워야 했던 **"실패하면 에러 메시지"** 를 이제 한 줄로 검증한다.

### SwiftUI 버전 (`@Observable`)

```swift
import Observation

@MainActor
@Observable
final class RunListViewModel {
    private(set) var state: State = .idle
    // State, load(), 나머지는 위와 같다. @Published와 Combine만 빠진다.
}

struct RunListView: View {
    @State private var viewModel = RunListViewModel(service: RunService())

    var body: some View {
        Group {
            switch viewModel.state {
            case .idle, .loading:
                ProgressView()
            case .loaded(let items):
                List(items, id: \.id) { item in
                    LabeledContent(item.distanceText, value: item.paceText)
                }
            case .failed(let message):
                ContentUnavailableView(message, systemImage: "exclamationmark.triangle")
            }
        }
        .task { await viewModel.load() }
    }
}
```

- 바인딩 코드(`sink`, `cancellables`)가 없다. View가 `viewModel.state`를 **읽기만 하면** 자동으로 추적된다.
- ViewModel이 바깥에서 주입돼야 하면 `@State` 대신 생성자로 받는다.

<br>

## 3. Input / Output 패턴

ViewModel이 커지면 "무엇을 받고 무엇을 내보내는지"가 흐려진다. 그래서 RxSwift/Combine 프로젝트에서는 입력과 출력을 **타입으로 고정**하는 방식을 자주 쓴다.

```swift
final class RunListViewModel {
    struct Input {
        let viewDidLoad: AnyPublisher<Void, Never>
        let refresh: AnyPublisher<Void, Never>
        let selectRow: AnyPublisher<Int, Never>
    }

    struct Output {
        let items: AnyPublisher<[RunCellModel], Never>
        let isLoading: AnyPublisher<Bool, Never>
        let errorMessage: AnyPublisher<String, Never>
    }

    func transform(input: Input) -> Output {
        // 입력 스트림을 조합해서 출력 스트림을 만든다
    }
}
```

- 👍 ViewModel의 공개 API가 `transform` 하나라 **읽기 쉽다.**
- 👎 스트림 조합이 복잡해지고, 상태가 스트림 여러 곳에 흩어진다.
  → 이 문제를 **상태 하나 + 단방향 흐름**으로 푼 게 [ReactorKit](05_ReactorKit.md), [TCA](04_TCA.md)다.

<br>

## 4. 그래도 남는 문제

| 문제 | 예시 | 다음 단계 |
|---|---|---|
| **비즈니스 로직이 어디 들어갈지** 애매하다 | "100m 미만 기록은 저장하지 않는다" 같은 규칙이 ViewModel에 들어가면, 같은 규칙을 쓰는 다른 화면에 복붙된다 | [Clean Architecture](03_CleanArchitecture.md)의 UseCase |
| ViewModel이 **데이터 출처를 직접** 안다 | 서버 → 로컬 캐시로 바꾸면 ViewModel을 고쳐야 한다 | [Repository](Supporting/Repository.md) |
| 상태가 **여러 메서드에서** 바뀐다 | `load()`, `refresh()`, `delete()`가 각자 `state`를 바꾸면 흐름 추적이 어렵다 | [TCA](04_TCA.md), [ReactorKit](05_ReactorKit.md) |
| 화면 전환 | `onRunSelected` 클로저를 누가 받을지 | [Coordinator](Supporting/Coordinator.md) |
| **Massive ViewModel** | 로직을 VC에서 ViewModel로 옮겼을 뿐, 한 곳에 몰리는 건 같다 | 위의 것들로 책임을 나눈다 |

<br>

## 5. 장단점

| 👍 장점 | 👎 단점 |
|---|---|
| 화면 로직을 **UIKit 없이 테스트**할 수 있다 | 바인딩 코드가 늘고, 디버깅할 때 흐름을 따라가기 어렵다 (특히 Rx) |
| View와 로직이 분리돼 **역할이 명확**하다 | 간단한 화면에도 ViewModel을 만들면 보일러플레이트가 된다 |
| SwiftUI의 상태 기반 UI와 **자연스럽게 맞는다** | 정해진 규칙이 적어서 팀마다 MVVM 모양이 다르다 |
| 러닝 커브가 낮고 레퍼런스가 많다 | ViewModel이 비대해지기 쉽다 |

**언제 쓰나?** 대부분의 앱의 **기본값**. UIKit이든 SwiftUI든 무난하다.

<br>

## 6. SwiftUI에서는? (MVVM vs MV 논쟁)

SwiftUI의 View는 이미 상태를 가지고(`@State`), 그 상태로 다시 그려진다. 그래서 "View가 곧 ViewModel 역할도 하는데, ViewModel을 또 만들 필요가 있나?"라는 의견이 나온다.

| | MVVM | MV |
|---|---|---|
| 구조 | View + `@Observable` ViewModel + Model | View + `@Observable` Model (Store) |
| 화면 로직 위치 | ViewModel | View 또는 공유 Model |
| 테스트 | ViewModel 단위 테스트 쉬움 | 화면 로직 테스트가 어렵다 |
| 어울리는 경우 | 화면 로직이 복잡하고 테스트가 중요할 때 | 화면이 단순하고 데이터를 여러 화면이 공유할 때 |

**정답은 없다.** 화면 로직이 있고 테스트하고 싶으면 ViewModel, 단순히 데이터를 보여주기만 하면 MV로 충분하다.

<br>

## 7. 면접 포인트

- **MVC 대신 MVVM을 쓰는 이유는?**
  → 화면 상태와 로직을 UIKit에 의존하지 않는 ViewModel로 분리해서, 테스트가 쉬워지고 VC가 그리기에만 집중할 수 있기 때문입니다.
- **ViewModel에 UIKit을 import하면 안 되는 이유는?**
  → ViewModel이 View를 알게 되면 UIKit 없이 테스트할 수 없고, 같은 ViewModel을 SwiftUI 등 다른 View에 재사용하기도 어려워지기 때문입니다.
- **바인딩은 어떻게 하셨나요?**
  → UIKit에서는 Combine의 `@Published`를 `sink`로 구독했고, SwiftUI에서는 `@Observable`을 써서 별도 구독 코드 없이 연결했습니다. (실제 경험에 맞춰 답하기)
- **ViewModel이 비대해지면 어떻게 하나요?**
  → 비즈니스 로직은 UseCase로, 데이터 접근은 Repository로, 화면 전환은 Coordinator로 나눕니다.
- **SwiftUI에서도 MVVM이 필요한가요?**
  → 화면 로직이 복잡하고 테스트가 필요하면 ViewModel을 두고, 단순한 화면은 View와 `@Observable` 모델만으로 충분하다고 생각합니다.
