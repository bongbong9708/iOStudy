# iOS Interview

> Swift, iOS 프레임워크, 설계처럼 **iOS 개발 지식을 묻는 질문**을 모읍니다.
> 실제 면접에서 받은 질문은 ✅, 예상 질문은 📝로 표시합니다.

## Swift

- ✅ 접근제어자란 무엇인가요?
- 📝 struct와 class의 차이는 무엇이고, 각각 언제 쓰나요?
- 📝 값 타입과 참조 타입의 차이, Copy-on-Write는 무엇인가요?
- 📝 옵셔널이란 무엇이고, 언래핑하는 방법에는 어떤 것이 있나요?
- 📝 프로토콜 지향 프로그래밍이란 무엇인가요? 프로토콜 extension은 왜 쓰나요?
- 📝 제네릭과 associatedtype은 무엇인가요? some과 any의 차이는요?
- 📝 클로저란 무엇이고, @escaping은 언제 붙이나요?
- 📝 enum의 연관값(associated value)은 언제 쓰나요?
- 📝 Swift의 에러 처리 방식(throws, Result)을 설명해 주세요.
- 📝 Property Wrapper란 무엇인가요?

## 메모리 관리

- 📝 ARC는 어떻게 동작하나요?
- 📝 강한 순환 참조는 언제 생기고, 어떻게 해결하나요?
- 📝 weak와 unowned의 차이는 무엇인가요?
- 📝 클로저에서 [weak self]는 언제 써야 하나요?
- 📝 메모리 누수는 어떻게 찾나요?

## 앱 구조 · 생명주기

- 📝 앱의 상태(Not Running, Inactive, Active, Background, Suspended)를 설명해 주세요.
- 📝 AppDelegate와 SceneDelegate의 역할은 무엇인가요?
- 📝 UIViewController의 생명주기를 설명해 주세요.
- 📝 viewDidLoad와 viewWillAppear는 각각 어떤 작업을 하기에 적합한가요?
- 📝 RunLoop란 무엇인가요?

## UI

- 📝 신규 프로젝트를 시작한다면 SwiftUI와 UIKit 중 무엇을 쓰겠습니까?
- 📝 UI는 왜 메인 스레드에서 업데이트해야 하나요?
- 📝 frame과 bounds의 차이는 무엇인가요?
- 📝 Auto Layout에서 Hugging과 Compression Resistance는 무엇인가요?
- 📝 UITableView 셀 재사용은 어떻게 동작하고, prepareForReuse는 왜 필요한가요?
- 📝 SwiftUI의 @State, @Binding, @StateObject, @ObservedObject 차이는 무엇인가요?
- 📝 @Observable은 기존 ObservableObject와 무엇이 다른가요?
- 📝 SwiftUI View는 언제 다시 그려지나요?
- 📝 UIKit 프로젝트에 SwiftUI를 섞어 쓰려면 어떻게 하나요?

## 아키텍처

- ✅ MVVM이란 무엇인가요?
- ✅ 클린 아키텍처란 무엇인가요?
- ✅ UseCase를 어떤 기능에는 두고 어떤 기능에는 두지 않았다면, 그 판단 기준은 무엇인가요?
- 📝 MVC의 문제점은 무엇이고, MVVM은 이를 어떻게 해결하나요?
- 📝 MVVM에서 View와 ViewModel은 어떻게 바인딩하나요?
- 📝 의존성 주입(DI)이란 무엇이고, 왜 쓰나요?
- 📝 Repository 패턴은 왜 쓰나요?
- 📝 Coordinator 패턴은 어떤 문제를 해결하나요?
- 📝 Delegate 패턴과 클로저 콜백, NotificationCenter는 각각 언제 쓰나요?

## Concurrency

- ✅ 기본 액터 격리가 MainActor일 때, JSON 디코딩은 어느 스레드에서 실행되나요?
- ✅ nonisolated는 왜 쓰나요?
- ✅ 테스트를 @MainActor로 감싸면 어느 스레드에서 실행되나요?
- 📝 GCD와 async/await의 차이는 무엇인가요?
- 📝 Serial Queue와 Concurrent Queue, sync와 async의 차이는 무엇인가요?
- 📝 메인 큐에서 DispatchQueue.main.sync를 호출하면 어떻게 되나요?
- 📝 actor란 무엇이고, 어떤 문제를 해결하나요?
- 📝 Sendable은 무엇인가요?
- 📝 Task와 Task.detached의 차이는 무엇인가요?
- 📝 async let과 TaskGroup은 언제 쓰나요?
- 📝 Task 취소는 어떻게 동작하나요?

## 네트워크 · 데이터

- 📝 URLSession으로 네트워크 계층을 어떻게 설계하나요?
- 📝 Codable로 키 이름이 다른 JSON은 어떻게 처리하나요?
- 📝 이미지 캐싱은 어떻게 구현하나요?
- 📝 무한 스크롤(페이지네이션)은 어떻게 구현하나요?
- 📝 UserDefaults, Keychain, Core Data(SwiftData)는 각각 언제 쓰나요?
- 📝 토큰 같은 민감한 정보는 어디에 저장하나요?

## 시스템 연동

- 📝 푸시 알림(APNs)은 어떤 흐름으로 동작하나요?
- 📝 WKWebView와 네이티브는 어떻게 서로 통신하나요?
- 📝 딥링크와 Universal Link의 차이는 무엇인가요?
- 📝 CallKit과 PushKit은 어떤 역할을 하나요?
- 📝 App Extension은 무엇이고, 메인 앱과 데이터를 어떻게 공유하나요?

## 테스트

- 📝 단위 테스트를 작성해 본 경험이 있나요?
- 📝 테스트하기 쉬운 코드는 어떻게 만드나요?
- 📝 Mock과 Stub의 차이는 무엇인가요?
- 📝 XCTest와 Swift Testing의 차이는 무엇인가요?
- 📝 비동기 코드는 어떻게 테스트하나요?

## 성능 · 디버깅

- 📝 Instruments로 무엇을 분석해 봤나요?
- 📝 스크롤이 버벅일 때 어떻게 원인을 찾나요?
- 📝 크래시 로그는 어떻게 분석하나요? dSYM은 무엇인가요?
- 📝 앱 실행 속도는 어떻게 개선하나요?

## 배포

- ✅ iOS 인증서에는 어떤 종류가 있고, 각각 어떤 역할을 하나요?
- 📝 프로비저닝 프로파일은 무엇인가요?
- 📝 코드 사이닝은 왜 필요한가요?
- 📝 TestFlight 배포 과정을 설명해 주세요.
- 📝 Fastlane이나 CI/CD로 배포를 자동화해 본 경험이 있나요?
- 📝 앱 심사에서 리젝을 받아 본 경험이 있나요?
