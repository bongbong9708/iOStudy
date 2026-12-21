# 1. MVC (Model-View-Controller)

> Apple이 UIKit에서 기본으로 제시하는 구조. 모든 아키텍처의 출발점이다.
> "Massive View Controller"가 **왜 생기는지** 이해하면 다음 아키텍처들이 왜 나왔는지 보인다.

<br>

## 1. 핵심 개념

### 세 가지 역할

| 역할 | 하는 일 | 러닝 앱 예시 |
|---|---|---|
| **Model** | 데이터와 비즈니스 규칙. UI를 모른다 | `Run` (거리, 시간), 기록 저장·불러오기 |
| **View** | 화면에 그리기, 사용자 입력 받기. 데이터를 직접 가지지 않는다 | `UITableView`, `RunCell` |
| **Controller** | Model과 View 사이를 중재. 입력을 받아 Model을 바꾸고, 바뀐 Model로 View를 갱신 | `RunListViewController` |

### 전통 MVC vs Apple(Cocoa) MVC

```mermaid
flowchart LR
    subgraph T["전통 MVC (Smalltalk)"]
        direction LR
        TV[View] -- 입력 --> TC[Controller]
        TC -- 변경 --> TM[Model]
        TM -. 변경 알림 .-> TV
    end
    subgraph A["Apple MVC"]
        direction LR
        AV[View] -- "target-action, delegate" --> AC[Controller]
        AC -- 화면 갱신 --> AV
        AC -- 변경 요청 --> AM[Model]
        AM -. "Notification, KVO, 콜백" .-> AC
    end

    style T fill:#F3F4F6,stroke:#9CA3AF,color:#111827
    style A fill:#EFF6FF,stroke:#3B82F6,color:#111827
```

- 전통 MVC: View가 Model을 **직접 관찰**한다. 세 요소가 서로 얽힌다.
- Apple MVC: View와 Model은 **서로 모른다**. 모든 소통이 Controller를 거친다.
  → View와 Model은 재사용하기 쉬워지지만, **Controller에 모든 게 몰린다.**

### Controller ↔ View 소통 방법

| 방법 | 방향 | 예시 |
|---|---|---|
| Outlet / 프로퍼티 | Controller → View | `label.text = ...` |
| Target-Action | View → Controller | `button.addTarget(self, action: #selector(...))` |
| Delegate / DataSource | View → Controller | `UITableViewDataSource` |

### 문제: UIViewController는 View이면서 Controller

`UIViewController`는 `view`를 소유하고, `viewDidLoad`, `viewWillAppear` 같은 **View 생명주기**를 직접 받는다.
그래서 iOS의 MVC는 실제로는 **View + Controller가 한 덩어리**가 되기 쉽다.
여기에 네트워크, 포맷팅, 화면 전환까지 들어가면 **Massive View Controller**가 된다.

<br>

## 2. 예시 코드: 러닝 기록 목록

### ❌ Before: Massive View Controller

```swift
struct Run: Decodable {
    let id: UUID
    let distance: Double        // 미터
    let duration: TimeInterval  // 초
}

final class RunListViewController: UIViewController {
    private let tableView = UITableView()
    private var runs: [Run] = []

    override func viewDidLoad() {
        super.viewDidLoad()
        // ① 화면 구성
        view.addSubview(tableView)
        tableView.frame = view.bounds
        tableView.dataSource = self
        tableView.delegate = self
        tableView.register(UITableViewCell.self, forCellReuseIdentifier: "RunCell")
        // ② 네트워크
        fetchRuns()
    }

    private func fetchRuns() {
        let url = URL(string: "https://api.example.com/runs")!
        URLSession.shared.dataTask(with: url) { [weak self] data, _, _ in
            guard let data,
                  let runs = try? JSONDecoder().decode([Run].self, from: data) else { return }
            DispatchQueue.main.async {
                self?.runs = runs
                self?.tableView.reloadData()
            }
        }.resume()
    }
}

extension RunListViewController: UITableViewDataSource, UITableViewDelegate {
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        runs.count
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "RunCell", for: indexPath)
        let run = runs[indexPath.row]
        // ③ 표시용 계산(포맷팅)
        let km = run.distance / 1000
        let secondsPerKm = Int(run.duration / km)
        var content = cell.defaultContentConfiguration()
        content.text = String(format: "%.2f km", km)
        content.secondaryText = String(format: "%d'%02d\" /km", secondsPerKm / 60, secondsPerKm % 60)
        cell.contentConfiguration = content
        return cell
    }

    // ④ 화면 전환
    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        let detail = RunDetailViewController(run: runs[indexPath.row])
        navigationController?.pushViewController(detail, animated: true)
    }
}
```

한 클래스가 **화면 구성 · 네트워크 · JSON 파싱 · 포맷팅 · 화면 전환**을 모두 맡는다.

- 페이스 계산이 맞는지 테스트하려면 VC를 만들고 테이블 셀까지 꺼내야 한다.
- 거리가 0이면 0으로 나누는 버그가 있는데, UI 코드 속에 묻혀 있어서 눈에 잘 안 띈다.
- 에러는 조용히 무시된다 (`try?`).

### ✅ After: MVC를 지키면서 다이어트하기

**① 표시용 계산은 Model로**

```swift
struct Run: Decodable {
    let id: UUID
    let distance: Double
    let duration: TimeInterval

    var distanceText: String {
        String(format: "%.2f km", distance / 1000)
    }

    var paceText: String {
        guard distance > 0 else { return "-" }
        let secondsPerKm = Int(duration / (distance / 1000))
        return String(format: "%d'%02d\" /km", secondsPerKm / 60, secondsPerKm % 60)
    }
}
```

**② 네트워크는 별도 Service로 (프로토콜로 감싸서 교체 가능하게)**

```swift
protocol RunServiceProtocol {
    func fetchRuns() async throws -> [Run]
}

final class RunService: RunServiceProtocol {
    func fetchRuns() async throws -> [Run] {
        let url = URL(string: "https://api.example.com/runs")!
        let (data, _) = try await URLSession.shared.data(from: url)
        return try JSONDecoder().decode([Run].self, from: data)
    }
}
```

**③ Controller는 "중재"만**

```swift
final class RunListViewController: UIViewController {
    private let tableView = UITableView()
    private let service: RunServiceProtocol
    private var runs: [Run] = []

    init(service: RunServiceProtocol = RunService()) {
        self.service = service
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { fatalError("init(coder:) has not been implemented") }

    override func viewDidLoad() {
        super.viewDidLoad()
        setupTableView()                 // 레이아웃 코드는 생략
        Task { await loadRuns() }
    }

    private func loadRuns() async {
        do {
            runs = try await service.fetchRuns()
            tableView.reloadData()
        } catch {
            showErrorAlert(error)        // 생략
        }
    }
}

extension RunListViewController: UITableViewDataSource {
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        runs.count
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "RunCell", for: indexPath)
        let run = runs[indexPath.row]
        var content = cell.defaultContentConfiguration()
        content.text = run.distanceText
        content.secondaryText = run.paceText
        cell.contentConfiguration = content
        return cell
    }
}
```

이제 `Run.paceText`는 UIKit 없이 테스트할 수 있다.

```swift
func test_페이스_계산() {
    let run = Run(id: UUID(), distance: 5000, duration: 1500)   // 5km, 25분
    XCTAssertEqual(run.paceText, "5'00\" /km")
}
```

### 그래도 남는 문제

- **상태(`runs`)와 흐름(언제 불러오고, 언제 reload할지)은 여전히 VC 안에** 있다.
  → "로딩 실패하면 에러 알림을 띄운다"를 테스트하려면 여전히 VC를 띄워야 한다.
- `distanceText`, `paceText`는 **화면을 위한 값**인데 Model에 들어갔다.
  화면이 늘어날수록 Model이 특정 화면에 묶인다.
- 화면 전환(`pushViewController`)도 VC가 직접 한다.

👉 **"화면을 위한 상태와 로직"을 UIKit 밖으로 꺼내자** → 이게 [MVVM](02_MVVM.md)이 나온 이유다.
👉 화면 전환을 꺼내는 건 [Coordinator](Supporting/Coordinator.md)가 맡는다.

<br>

## 3. Massive VC를 줄이는 방법 (MVC 안에서)

| 방법 | 설명 |
|---|---|
| **Model을 두껍게** | 계산·검증·포맷팅을 Model이나 별도 타입으로 |
| **Service 분리** | 네트워크, DB, 위치 등은 별도 객체로 빼고 프로토콜로 주입 |
| **DataSource 분리** | `UITableViewDataSource`를 별도 클래스로. 또는 `UITableViewDiffableDataSource` 사용 |
| **Child View Controller** | 큰 화면을 작은 VC 여러 개로 쪼개서 조립 |
| **Custom View** | 레이아웃 코드를 `UIView` 서브클래스로 옮기기 |

⚠️ `extension`으로 파일만 나누는 건 **해결이 아니다**. 읽기는 편해져도 책임은 여전히 한 클래스에 있다.

<br>

## 4. 장단점

| 👍 장점 | 👎 단점 |
|---|---|
| Apple 기본 구조라 **러닝 커브가 낮다** | Controller가 비대해지기 쉽다 (Massive VC) |
| 보일러플레이트가 적어 **작은 앱을 빨리** 만들 수 있다 | View와 Controller가 붙어 있어 **로직 테스트가 어렵다** |
| UIKit API(delegate, target-action)와 자연스럽게 맞는다 | 역할 경계가 느슨해서 사람마다 코드 위치가 달라진다 |

**언제 쓰나?** 화면이 몇 개 안 되는 작은 앱, 프로토타입, 혼자 빠르게 만드는 경우.

<br>

## 5. SwiftUI에서는?

SwiftUI에는 `UIViewController` 같은 Controller가 없다. View가 **상태를 직접 가지고**(`@State`), 상태가 바뀌면 다시 그려진다.
그래서 SwiftUI에서는 MVC 대신 다음 둘 중 하나로 이야기가 넘어간다.

- **MVVM**: 상태와 로직을 `@Observable` ViewModel로 분리
- **MV**: ViewModel 없이 View + `@Observable` Model만으로 구성

<br>

## 6. 면접 포인트

- **Massive View Controller는 왜 생기나요?**
  → `UIViewController`가 View 생명주기와 Controller 역할을 함께 가지고 있어서, 네트워크·포맷팅·화면 전환까지 한곳에 몰리기 쉽기 때문입니다.
- **Apple MVC와 전통 MVC의 차이는?**
  → 전통 MVC는 View가 Model을 직접 관찰하지만, Apple MVC는 View와 Model이 서로 모르고 Controller가 모든 소통을 중재합니다.
- **MVC에서 테스트가 어려운 이유는?**
  → 로직이 VC에 있으면 테스트할 때 UIKit 객체를 만들고 생명주기를 실행해야 하기 때문입니다.
- **MVC를 유지하면서 VC를 줄이는 방법은?**
  → Service 분리와 프로토콜 주입, DataSource 분리, Child VC, 로직은 Model로 옮기기 등이 있습니다.
