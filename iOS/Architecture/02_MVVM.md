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

    style VM fill:#FFFBEB,stroke:#F59E0B,color:#111827
```

핵심 규칙은 **ViewModel은 View를 모른다**는 것이다.
- ViewModel에 `import UIKit`이 없다 → UIKit 없이 **단위 테스트**할 수 있다. (이유는 [3장](#3-viewmodel이-uikit을-몰라야-하는-이유))
- ViewModel은 "이 화면엔 이런 값이 보여야 해"라고 **상태만 바꾸고**, 그리는 건 View가 알아서 한다.
- 이걸 연결하는 장치가 **바인딩(Binding)** 이다.

### 바인딩 방법

| 방법 | 쓰는 곳 | 특징 |
|---|---|---|
| 클로저 / `Observable<T>` 직접 구현 | UIKit, 라이브러리 없이 | 가볍지만 직접 관리할 게 많다 |
| **Combine** `@Published` | UIKit | Apple 기본. `sink`로 구독 |
| **RxSwift** `BehaviorRelay` | UIKit | 기존 프로젝트에 많다. 연산자가 풍부 |
| **Observation** `@Observable` | SwiftUI (iOS 17+), UIKit (iOS 26+는 기본 지원) | 읽은 프로퍼티만 자동으로 추적. 구독 코드가 거의 없다 |

### 왜 MVC에서 MVVM으로 넘어왔나

> MVC에서 VC에 몰려 있던 "화면을 위한 상태와 로직"을, **UIKit을 모르는 곳(ViewModel)으로 꺼내서** 테스트하고 재사용하려고.

**① MVC의 문제: VC가 너무 많은 걸 안다**

iOS의 `UIViewController`는 `view`를 소유하고 생명주기도 직접 받는다. **View이면서 Controller**라서 이것들이 한 곳에 몰린다.

```
RunListViewController
├── 화면 구성 (레이아웃)               ← View의 일
├── 상태 보관 (runs 배열)              ← 화면 로직
├── 언제 불러오고 실패하면 뭘 보여줄지     ← 화면 로직
├── 페이스 "5'00\"" 같은 표시용 계산     ← 화면 로직
├── 네트워크, JSON 파싱                ← Model/Service의 일
└── 화면 전환                         ← 흐름의 일
```

| 문제 | 결과 |
|---|---|
| **Massive View Controller** | VC가 수천 줄이 되고, 어디를 고쳐야 할지 찾기 어렵다 |
| **로직 테스트가 어렵다** | "실패하면 에러 메시지"를 확인하려면 VC를 띄우고 생명주기를 실행해야 한다 |
| **재사용이 안 된다** | 같은 로직을 다른 화면이나 SwiftUI에서 쓰려면 복붙해야 한다 |

MVC 안에서도 Service를 분리하고 포맷팅을 Model로 옮기면 VC를 꽤 줄일 수 있다([MVC 3장](01_MVC.md#3-massive-vc를-줄이는-방법-mvc-안에서)).
그래도 **상태와 "언제 무엇을 보여줄지" 결정하는 로직은 VC에 남는다.** 이게 MVC로는 풀리지 않는 부분이다.

**② MVVM의 해결: 화면 로직을 UIKit 밖으로**

```
MVC:   View ⇄ [ViewController: 그리기 + 상태 + 화면 로직] ⇄ Model
MVVM:  View ⇄ [ViewController: 그리기만] ⇠ 바인딩 ⇠ [ViewModel: 상태 + 화면 로직] ⇄ Model
```

| MVC에서 VC가 하던 일 | MVVM에서 |
|---|---|
| `runs` 배열(상태) 보관 | ViewModel의 `state` |
| 언제 불러오고, 실패하면 뭘 보여줄지 결정 | ViewModel의 `load()` |
| 페이스 같은 표시용 계산 | ViewModel이 만드는 `RunCellModel` (Model은 깨끗하게 유지) |
| 테이블 그리기, 알림 띄우기 | **그대로 VC** |

**③ 사이에 있던 MVP**

MVC와 MVVM 사이에는 **MVP(Model-View-Presenter)** 도 있었다.

| | MVP | MVVM |
|---|---|---|
| View와 연결 | Presenter가 View를 **프로토콜로 참조** | ViewModel은 View를 **모른다** |
| 화면 갱신 방법 | Presenter가 **직접 명령**: `view.showRuns(items)` | ViewModel은 **상태만 바꾸고**, View가 바인딩으로 따라감 |
| 테스트 | Mock View를 만들어 어떤 메서드가 불렸는지 확인 | 상태 값만 비교 |
| 단점 | View 프로토콜과 메서드가 화면마다 많아진다 | 바인딩 도구가 필요하다 |

MVP도 테스트 문제는 풀었지만, MVVM은 "명령" 대신 **"상태 + 바인딩"** 으로 바꿔서 View 프로토콜을 없앴다.

**④ 왜 그 시기에 퍼졌나: 바인딩 도구의 등장**

MVVM의 핵심은 **바인딩**(상태가 바뀌면 View가 자동으로 따라 바뀜)이다. UIKit에는 바인딩이 없어서, 도구가 생기면서 MVVM도 함께 퍼졌다.

| 시기 | 일어난 일 |
|---|---|
| 2005 | Microsoft(WPF)에서 MVVM이 처음 나옴. 데이터 바인딩이 프레임워크에 내장돼 있었다 |
| 2014~2016 | iOS에서 ReactiveCocoa, **RxSwift**가 퍼지며 UIKit에서도 바인딩이 쉬워짐 → MVVM 유행 |
| 2019 | Apple이 **Combine**과 **SwiftUI** 발표 → 라이브러리 없이도 바인딩 가능 |
| 2023 | **`@Observable`** (iOS 17) → 구독 코드 없이 읽기만 하면 자동 추적 |

MVC 시절에도 ViewModel을 만들 수는 있었지만 연결 코드가 너무 많았다. **Rx가 그 비용을 낮춰 주면서** MVVM이 실용적인 선택이 됐다.

MVVM도 모든 걸 풀지는 못했다. 남은 문제는 [5장](#5-그래도-남는-문제)에서 다룬다.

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

## 3. ViewModel이 UIKit을 몰라야 하는 이유

> ViewModel은 화면에 **무엇이** 보여야 하는지를 **값으로만** 갖고, 그 값을 **어떻게** 그릴지는 View가 맡는다.

### 이유 5가지

| # | 이유 | 설명 |
|:---:|---|---|
| 1 | **테스트** (가장 중요) | UIKit을 알면 UIKit 객체를 만들고 화면을 그려야 테스트할 수 있다. MVC로 돌아간 것과 같다 |
| 2 | **재사용** | UIKit을 모르면 SwiftUI, 위젯, watchOS에서도 같은 ViewModel을 쓸 수 있다 |
| 3 | **책임 분리** | 디자인(색, 폰트, 알림 모양)이 바뀌어도 ViewModel은 고치지 않는다 |
| 4 | **메모리** | ViewModel이 View를 참조하면 순환 참조가 생기기 쉽다. View → ViewModel 한 방향으로만 연결한다 |
| 5 | **모듈화** | UIKit 없는 모듈로 나누면 `import UIKit`을 하는 순간 빌드가 실패한다. 규칙을 컴파일러가 지킨다 ([Tuist](06_Tuist.md)) |

```swift
// ❌ ViewModel이 UIKit을 안다
final class RunListViewModel {
    weak var tableView: UITableView?

    func load() async {
        runs = try await service.fetchRuns()
        tableView?.reloadData()          // 화면을 직접 건드림
    }
}

// ✅ 상태만 바꾼다
func load() async {
    state = .loaded(try await service.fetchRuns().map(RunCellModel.init))
}
```

### UIKit이 섞이면 테스트가 왜 어려운가

| 원인 | 무슨 일이 생기나 | 결과 |
|---|---|---|
| 메인 스레드 제약 | `@MainActor`가 필수. 병렬 실행에 제약이 생길 수 있다 (아래 참고) | 번거롭지만 **불안정의 주범은 아니다** |
| 화면 생명주기 | 직접 실행할 수는 있지만 실제와 다른 흉내이고, 준비 코드가 많다 (아래 참고) | 준비를 빠뜨리면 실패한다 |
| **비동기·애니메이션 타이밍** | 끝나기를 **시간으로 기다린다** (`asyncAfter(0.5)`) | 내 맥에선 통과, CI에선 실패 → **flaky 테스트** |
| 전역 상태 | `UIApplication.shared`, window를 테스트끼리 공유한다 | 실행 순서에 따라 결과가 달라진다 |

👉 **불안정해지는 주범은 메인 스레드가 아니라 타이밍과 전역 상태**다.

#### 메인 액터와 병렬 실행

| | `@MainActor` 테스트 병렬 실행 |
|---|---|
| **XCTest** (Execute in parallel) | ✅ 테스트 **프로세스를 여러 개** 띄우고, 프로세스마다 메인 스레드가 따로 있어서 동시에 돌아간다 |
| **Swift Testing** (한 프로세스 안에서 동시 실행) | ❌ 메인 액터는 프로세스에 하나뿐이라 `@MainActor` 테스트끼리는 **차례로** 실행된다. `await` 지점에서 섞일 수 있어서 전역 상태를 함께 건드리면 꼬일 수 있다 |

이건 UIKit 때문이라기보다 `@MainActor` 때문이다. UIKit을 모르는 ViewModel도 `@MainActor`를 붙이는 경우가 많다.

#### 생명주기는 테스트에서 직접 실행할 수 있다

```swift
let vc = RunListViewController(viewModel: viewModel)

vc.loadViewIfNeeded()                                   // viewDidLoad
vc.beginAppearanceTransition(true, animated: false)     // viewWillAppear
vc.endAppearanceTransition()                            // viewDidAppear
vc.view.frame = CGRect(x: 0, y: 0, width: 390, height: 844)
vc.view.layoutIfNeeded()                                // 레이아웃 (셀 생성)
```

⚠️ `vc.viewWillAppear(true)`처럼 직접 부르지 않는다. 자식 VC로 전달되지 않는 등 실제 흐름과 달라진다.

그래도 남는 문제가 있다.

| | 제어 가능? | 남는 문제 |
|---|:---:|---|
| viewDidLoad, viewWillAppear | ✅ | window에 안 붙어 있어서 safe area, trait(다크 모드, 글자 크기)이 실제와 다르다 |
| 레이아웃, 셀 생성 | ✅ | 준비 코드가 테스트마다 붙고 순서에 민감하다. `reloadData()`는 즉시 그리는 게 아니라 **예약**이다 |
| **생명주기 안에서 시작된 비동기 작업** | ❌ | `viewDidLoad`의 `Task { }`가 언제 끝나는지 모른다 → 시간으로 기다림 → flaky |
| 애니메이션, 화면 전환 완료 | 🤔 | `animated: false`로 피할 수는 있지만 실제 동작과 다르다 |

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    Task { await viewModel.load() }     // 테스트는 이 Task를 잡을 방법이 없다
}

// 테스트
vc.loadViewIfNeeded()                   // viewDidLoad는 끝났지만 Task는 아직 실행 중
XCTAssertEqual(...)                     // ❌ 너무 이르다
```

### 그래서 이렇게 나눈다

```swift
// 로직: ViewModel을 await로 확실하게
await sut.load()                                  // 함수가 끝난 순간 = 작업이 끝난 순간
XCTAssertEqual(sut.state, .loaded([cellModel]))   // window도, 레이아웃도, 대기 시간도 없음

// VC 테스트를 한다면: 비동기 없이 상태를 직접 넣는다
// (위 예제의 render는 private이라, 테스트하려면 internal로 열어야 한다)
vc.render(.loaded([cellModel]))
vc.view.layoutIfNeeded()
XCTAssertEqual(vc.tableView.numberOfRows(inSection: 0), 1)
```

화면이 실제로 제대로 그려지는지는 **UI 테스트(XCUITest)나 스냅샷 테스트**로 따로 확인한다.

### 헷갈리는 경계선

| 상황 | 판단 | 대안 |
|---|:---:|---|
| `@MainActor` 붙이기 | ✅ | UI 스레드에서 돈다는 뜻일 뿐, UIKit을 아는 게 아니다 |
| `UIImage`를 상태로 갖기 | 🤔 | `Data`나 URL로 두고 이미지 변환은 View가 한다 |
| `UIColor` 정하기 | ❌ | `enum PaceLevel`처럼 의미만 두고 색은 View가 정한다 |
| VC를 만들어서 push | ❌ | 클로저로 알리고 [Coordinator](Supporting/Coordinator.md)가 처리한다 |
| `UIApplication.shared.open(url)` | ❌ | 프로토콜로 감싸서 주입받는다 |

<br>

## 4. Input / Output 패턴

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

## 5. 그래도 남는 문제

| 문제 | 예시 | 다음 단계 |
|---|---|---|
| **비즈니스 로직이 어디 들어갈지** 애매하다 | "100m 미만 기록은 저장하지 않는다" 같은 규칙이 ViewModel에 들어가면, 같은 규칙을 쓰는 다른 화면에 복붙된다 | [Clean Architecture](03_CleanArchitecture.md)의 UseCase |
| ViewModel이 **데이터 출처를 직접** 안다 | 서버 → 로컬 캐시로 바꾸면 ViewModel을 고쳐야 한다 | [Repository](Supporting/Repository.md) |
| 상태가 **여러 메서드에서** 바뀐다 | `load()`, `refresh()`, `delete()`가 각자 `state`를 바꾸면 흐름 추적이 어렵다 | [TCA](04_TCA.md), [ReactorKit](05_ReactorKit.md) |
| 화면 전환 | `onRunSelected` 클로저를 누가 받을지 | [Coordinator](Supporting/Coordinator.md) |
| **Massive ViewModel** | 로직을 VC에서 ViewModel로 옮겼을 뿐, 한 곳에 몰리는 건 같다 | 위의 것들로 책임을 나눈다 |

<br>

## 6. 장단점

| 👍 장점 | 👎 단점 |
|---|---|
| 화면 로직을 **UIKit 없이 테스트**할 수 있다 | 바인딩 코드가 늘고, 디버깅할 때 흐름을 따라가기 어렵다 (특히 Rx) |
| View와 로직이 분리돼 **역할이 명확**하다 | 간단한 화면에도 ViewModel을 만들면 보일러플레이트가 된다 |
| SwiftUI의 상태 기반 UI와 **자연스럽게 맞는다** | 정해진 규칙이 적어서 팀마다 MVVM 모양이 다르다 |
| 러닝 커브가 낮고 레퍼런스가 많다 | ViewModel이 비대해지기 쉽다 |

**언제 쓰나?** 대부분의 앱의 **기본값**. UIKit이든 SwiftUI든 무난하다.

<br>

## 7. SwiftUI에서는? (MVVM vs MV 논쟁)

SwiftUI의 View는 이미 상태를 가지고(`@State`), 그 상태로 다시 그려진다. 그래서 "View가 곧 ViewModel 역할도 하는데, ViewModel을 또 만들 필요가 있나?"라는 의견이 나온다.

| | MVVM | MV |
|---|---|---|
| 구조 | View + `@Observable` ViewModel + Model | View + `@Observable` Model (Store) |
| 화면 로직 위치 | ViewModel | View 또는 공유 Model |
| 테스트 | ViewModel 단위 테스트 쉬움 | 화면 로직 테스트가 어렵다 |
| 어울리는 경우 | 화면 로직이 복잡하고 테스트가 중요할 때 | 화면이 단순하고 데이터를 여러 화면이 공유할 때 |

**정답은 없다.** 화면 로직이 있고 테스트하고 싶으면 ViewModel, 단순히 데이터를 보여주기만 하면 MV로 충분하다.

<br>

## 8. 면접 포인트

- **MVC에서 MVVM으로 발전한 이유는?**
  → MVC에서는 UIViewController가 View 생명주기와 Controller 역할을 함께 맡아서, 상태와 화면 로직, 네트워크까지 몰리는 Massive View Controller 문제가 생겼습니다. 이 로직은 UIKit에 묶여 있어서 테스트하거나 재사용하기도 어려웠습니다. MVVM은 화면 상태와 로직을 UIKit을 모르는 ViewModel로 꺼내고, View는 바인딩으로 상태를 받아 그리기만 하게 해서 이 문제를 풀었습니다. iOS에서는 RxSwift, Combine, SwiftUI처럼 바인딩 도구가 생기면서 MVVM이 실용적인 선택이 됐습니다.
- **MVP와 MVVM의 차이는?**
  → MVP는 Presenter가 View를 프로토콜로 참조해서 직접 명령하고, MVVM은 ViewModel이 View를 모르고 상태만 바꾸면 View가 바인딩으로 따라갑니다. 그래서 MVVM은 View 프로토콜이 필요 없습니다.
- **ViewModel에 UIKit을 import하면 안 되는 이유는?**
  → ViewModel이 UIKit을 알면 UIKit 없이 단위 테스트를 할 수 없고, SwiftUI 같은 다른 View에 재사용하기도 어렵습니다. UIKit 객체는 화면 생명주기와 레이아웃 타이밍에 따라 동작해서, 테스트에 준비 코드가 많이 붙고 비동기 갱신을 시간으로 기다려야 하면 결과가 들쭉날쭉해집니다. 그래서 ViewModel은 화면에 보일 상태를 값으로만 갖고, 그리는 건 View에 맡깁니다.
- **UIKit 테스트가 불안정한 건 메인 스레드 때문인가요?**
  → 주범은 아닙니다. XCTest는 프로세스를 나눠 병렬로 돌리기 때문에 메인 스레드 제약은 번거로운 정도입니다. 불안정해지는 건 비동기 갱신이나 애니메이션을 시간으로 기다리는 경우와, 테스트끼리 window 같은 전역 상태를 공유하는 경우입니다.
- **생명주기는 테스트에서 직접 실행하면 되지 않나요?**
  → `loadViewIfNeeded`, `beginAppearanceTransition`으로 실행할 수는 있습니다. 하지만 window 밖이라 실제 환경과 다르고, 생명주기 안에서 시작된 비동기 작업은 끝나는 시점을 알 수 없어서 로직은 ViewModel에서 `await`로 테스트하는 게 확실합니다.
- **바인딩은 어떻게 하셨나요?**
  → UIKit에서는 Combine의 `@Published`를 `sink`로 구독했고, SwiftUI에서는 `@Observable`을 써서 별도 구독 코드 없이 연결했습니다. (실제 경험에 맞춰 답하기)
- **ViewModel이 비대해지면 어떻게 하나요?**
  → 비즈니스 로직은 UseCase로, 데이터 접근은 Repository로, 화면 전환은 Coordinator로 나눕니다.
- **SwiftUI에서도 MVVM이 필요한가요?**
  → 화면 로직이 복잡하고 테스트가 필요하면 ViewModel을 두고, 단순한 화면은 View와 `@Observable` 모델만으로 충분하다고 생각합니다.
