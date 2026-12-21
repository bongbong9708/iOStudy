# DI (Dependency Injection, 의존성 주입)

> 객체가 필요한 것을 **직접 만들지 않고 밖에서 받는** 것.
> 모든 아키텍처의 "테스트하기 쉽다"는 장점은 사실 DI 덕분이다.

<br>

## 1. 핵심 개념

### DI가 없으면

```swift
final class RunListViewModel {
    private let service = RunService()     // 직접 만든다
}
```

- 테스트에서 진짜 서버를 부른다. 실패 상황을 만들 수 없다.
- `RunService`를 다른 구현(로컬 캐시, Mock)으로 바꾸려면 ViewModel을 고쳐야 한다.

### DI를 하면

```swift
final class RunListViewModel {
    private let service: RunServiceProtocol

    init(service: RunServiceProtocol) {    // 밖에서 받는다
        self.service = service
    }
}

// 앱
RunListViewModel(service: RunService())
// 테스트
RunListViewModel(service: StubRunService(result: .failure(URLError(.timedOut))))
```

### 헷갈리는 용어 정리

| 용어 | 뜻 |
|---|---|
| **DI** (의존성 주입) | 필요한 객체를 **밖에서 넣어주는 기법** |
| **DIP** (의존성 역전 원칙) | 구체 타입이 아니라 **추상(프로토콜)에 의존**하라는 설계 원칙 (SOLID의 D) |
| **IoC** (제어의 역전) | 객체 생성과 흐름의 제어권을 **바깥(프레임워크, 컨테이너)에 넘기는** 더 넓은 개념 |
| **DI Container** | 의존성을 등록하고 꺼내주는 객체 (Swinject의 `Container` 등) |

DIP로 "프로토콜에 의존하게" 설계하고, DI로 "실제 구현을 넣어준다." 둘은 함께 쓴다.

### 주입 방법 3가지

| 방법 | 코드 | 언제 |
|---|---|---|
| **생성자 주입** | `init(service: RunServiceProtocol)` | **기본값.** 필수 의존성. `let`으로 둘 수 있다 |
| 프로퍼티 주입 | `var service: RunServiceProtocol?` | 스토리보드 VC처럼 init을 못 바꿀 때 |
| 메서드 주입 | `func load(using service: RunServiceProtocol)` | 그 메서드에서만 필요할 때 |

<br>

## 2. Composition Root: 조립은 한곳에서

생성자 주입을 하다 보면 "그럼 누가 다 만들어서 넣어주지?"가 문제가 된다.
답은 **앱 시작 지점 한곳(Composition Root)에서 전부 조립**하는 것이다.

### 직접 만든 Container (라이브러리 없이)

```swift
@MainActor
final class AppContainer {
    // 앱 전체에서 하나만 쓰는 것 (싱글턴처럼, 하지만 전역 변수는 아님)
    private lazy var runRepository: RunRepository = DefaultRunRepository(session: .shared)

    // 화면마다 새로 만드는 것
    func makeRunListViewModel() -> RunListViewModel {
        RunListViewModel(fetchRuns: DefaultFetchRunsUseCase(repository: runRepository))
    }

    func makeRecordViewModel() -> RecordViewModel {
        RecordViewModel(saveRun: DefaultSaveRunUseCase(repository: runRepository))
    }
}
```

- 작은~중간 규모 앱이면 **이걸로 충분하다.** 컴파일 타임에 다 검사되고, 라이브러리도 필요 없다.
- [Coordinator](Coordinator.md)가 이 Container를 받아서 화면을 만든다.
- 모듈화했다면 Container는 **App 모듈**에 둔다 ([Tuist](../06_Tuist.md) 참고).

<br>

## 3. DI 라이브러리

### Swinject: 런타임 컨테이너

```swift
import Swinject

let container = Container()

container.register(RunRepository.self) { _ in
    DefaultRunRepository()
}
.inObjectScope(.container)                 // 하나만 만들어서 재사용

container.register(FetchRunsUseCase.self) { resolver in
    DefaultFetchRunsUseCase(repository: resolver.resolve(RunRepository.self)!)
}

let useCase = container.resolve(FetchRunsUseCase.self)!
```

- 👍 사용법이 쉽고 레퍼런스가 많다.
- 👎 등록을 빠뜨리면 **런타임에 크래시**(`!`)가 난다. 컴파일러가 못 잡는다.

### Needle: 컴파일 타임 DI (Uber)

```swift
import NeedleFoundation

protocol RunListDependency: Dependency {
    var runRepository: RunRepository { get }       // "나는 이게 필요해"
}

final class RunListComponent: Component<RunListDependency> {
    var viewModel: RunListViewModel {
        RunListViewModel(fetchRuns: DefaultFetchRunsUseCase(repository: dependency.runRepository))
    }
}
```

- 부모 Component가 필요한 걸 갖고 있는지 **코드 생성기가 빌드할 때 검사**한다.
- 👍 의존성 누락을 컴파일 타임에 잡는다. 큰 앱에 적합.
- 👎 코드 생성 단계가 추가되고 설정이 복잡하다.

### swift-dependencies: TCA의 의존성 시스템

```swift
@Dependency(\.runClient) var runClient
```

- [TCA](../04_TCA.md)에서 쓰는 그것. TCA 없이 **따로 써도 된다.**
- `liveValue` / `testValue` / `previewValue`를 나눠 정의하고, 테스트에서 `withDependencies`로 바꾼다.
- 👍 SwiftUI Preview, 테스트에서 바꾸기가 매우 쉽다.
- 👎 생성자에 드러나지 않아서 **무엇에 의존하는지 init만 보고는 모른다.**

### SwiftUI `@Environment`

```swift
struct RunListView: View {
    @Environment(Router.self) private var router
}
```

- SwiftUI 기본 제공. View 트리를 따라 값을 내려준다.
- View 계층 안에서만 쓸 수 있고, ViewModel 같은 일반 객체에는 쓰기 어렵다.

### 비교

| | 직접 Container | Swinject | Needle | swift-dependencies |
|---|---|---|---|---|
| 검사 시점 | 컴파일 | **런타임** | 컴파일 (코드 생성) | 컴파일 (기본값 필수) |
| 설정 난이도 | 쉬움 | 쉬움 | 어려움 | 중간 |
| 어울리는 규모 | 작음~중간 | 중간 | 큰 앱 | TCA, SwiftUI |

<br>

## 4. 주의: Service Locator 안티패턴

```swift
final class RunListViewModel {
    private let service = Container.shared.resolve(RunServiceProtocol.self)!   // ❌
}
```

컨테이너를 **객체 안에서 직접 꺼내 쓰면** DI가 아니라 Service Locator다.
- init만 봐서는 무엇에 의존하는지 모른다.
- 테스트에서 전역 컨테이너를 바꿔야 한다.

**컨테이너는 Composition Root에서만 쓰고, 객체에는 생성자로 넣는다.**

<br>

## 5. 면접 포인트

- **DI를 왜 하나요?**
  → 객체가 의존성을 직접 만들지 않으니 테스트에서 Mock으로 바꿀 수 있고, 구현을 바꿔도 사용하는 쪽을 고치지 않아도 되기 때문입니다.
- **DI와 DIP의 차이는?**
  → DIP는 구체 타입이 아니라 추상에 의존하라는 설계 원칙이고, DI는 그 추상에 실제 구현을 밖에서 넣어주는 기법입니다.
- **Swinject의 단점은?**
  → 등록을 빠뜨리거나 타입이 틀려도 컴파일은 되고 런타임에 크래시가 납니다. 그래서 큰 앱에서는 컴파일 타임에 검사하는 Needle 같은 도구를 쓰기도 합니다.
- **DI 라이브러리 없이 어떻게 관리하나요?**
  → 앱 시작 지점에 Container 객체를 두고, 공유 객체는 lazy 프로퍼티로, 화면 객체는 make 함수로 만들어 생성자로 주입합니다.
- **Service Locator와 DI의 차이는?**
  → Service Locator는 객체가 컨테이너에서 직접 꺼내 쓰기 때문에 의존성이 숨겨지고, DI는 생성자로 받아서 의존성이 드러납니다.
