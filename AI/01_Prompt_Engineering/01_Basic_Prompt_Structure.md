# Chapter 1. Basic Prompt Structure

> Claude를 부르는 요청 하나가 어떻게 생겼는지 배운다.
> 모델: `claude-haiku-5-5` · SDK: `anthropic` 2.22.0 (2026년 12월 기준)

<br>

## 1. 핵심 개념

### Messages API 요청의 모양

```python
client.messages.create(
    model="claude-haiku-5-5",   # 필수: 어떤 모델을 쓸지
    max_tokens=2000,            # 필수: 답의 최대 길이
    system="...",               # 선택: 시스템 프롬프트
    messages=[                  # 필수: 대화 기록
        {"role": "user", "content": "질문"}
    ]
)
```

| 파라미터 | 필수 | 설명 |
|---|:---:|---|
| `model` | ✅ | 호출할 모델 이름 |
| `max_tokens` | ✅ | 생성할 최대 토큰 수. 넘으면 **문장 중간이라도 끊긴다** (하드 스톱) |
| `messages` | ✅ | `{role, content}` 객체 배열. Claude는 이걸 보고 **다음 답 하나**를 만든다 |
| `system` | | 질문 전에 주는 맥락, 지시, 규칙 |

### messages 규칙

- 메시지 하나 = `{"role": ..., "content": ...}` 한 쌍
- **첫 메시지는 `user`**
- `user` ↔ `assistant`가 **번갈아** 온다
- API는 대화를 기억하지 않는다 → 매번 **전체 대화 기록을 다시 보낸다**

### 시스템 프롬프트

- `messages` 배열 밖, **별도의 `system` 파라미터**로 들어간다
- 역할, 말투, 규칙을 정해 두는 곳. 잘 쓰면 Claude가 규칙을 더 잘 따른다
- 같은 질문이라도 시스템 프롬프트만 바꾸면 답하는 방식이 통째로 바뀐다

<br>

## 2. Before / After 프롬프트

**시스템 프롬프트 없이**

```
user: Why is the sky blue?
→ 빛의 산란을 설명하는 평범한 답
```

**시스템 프롬프트 추가**

```
system: Your answer should always be a series of critical thinking questions
        that further the conversation. Do not actually answer the user question.
user:   Why is the sky blue?
→ "햇빛이 눈에 닿기까지 무슨 일이 일어날까?" 처럼 질문만 이어진다
```

<br>

## 3. 연습문제에서 배운 점

### 1.1 셋까지 세기: user 프롬프트 바꾸기

- 채점: 답에 숫자 `1`, `2`, `3`이 모두 있으면 정답 (정규식)
- `"Count to three."` → `One, two, three.` → **False** ❗
  - 셋까지 센 건 맞지만 **숫자가 아니라 영어 단어**로 답해서 채점에 걸렸다
  - 원하는 형식이 있으면 **말로 정확히 요구**해야 한다 → 2장(명확하고 직접적으로), 5장(출력 형식)으로 이어진다

### 1.2 3살 아이처럼: 시스템 프롬프트 바꾸기

- 질문(`How big is the sky?`)은 그대로 두고 **역할만** 바꾸는 문제
- 채점: 답에 `giggles` 또는 `soo`가 있으면 정답

| 시스템 프롬프트 | 결과 | 채점 |
|---|---|:---:|
| `You are a 3 year old child.` | "the sky is SUPER big! ... up, up, up forever!" 아이 말투는 맞음 | False |
| 역할 + 말투를 구체적으로 (`stretch words out like "soooo"`, `giggle a lot`) | "the sky is SOOOO big! ... *giggles*" | True |

- 역할만 주면 "대충 그 느낌"이 나오고, **말투까지 구체적으로** 써야 원하는 결과가 안정적으로 나온다
- 정규식 채점은 특정 단어만 본다 → 의도는 맞아도 False가 나올 수 있다. AI 답을 평가하는 건 생각보다 어렵다

<br>

## 4. 튜토리얼과 지금 API가 다른 점

튜토리얼은 2024년(Claude 3 Haiku) 기준이라 그대로는 돌아가지 않았다.

| 튜토리얼 | 2026년 12월 실제 | 대응 |
|---|---|---|
| `temperature=0.0`으로 고정 | `temperature`, `top_p`, `top_k` **파라미터 삭제됨** (API `2026-10-21`). 넣으면 400 에러 | 파라미터를 빼고, 원하는 동작은 **프롬프트로** 유도 |
| `claude-3-haiku-20240307` | 2026년 4월 **서비스 종료** | `claude-haiku-5-5` |
| `content[0].text`로 답 꺼내기 | 최신 모델은 답 전에 **생각(thinking) 블록**이 먼저 올 수 있음 → `AttributeError: 'ThinkingBlock' object has no attribute 'text'` | `type == 'text'`인 블록만 골라서 꺼낸다 |
| `user`를 연속 두 번 보내면 에러 | **요청 성공** | 그래도 user ↔ assistant 번갈아 쓰는 게 정석 |
| API 키 입력 | `ant auth login`으로 로그인하면 SDK가 알아서 사용 | `API_KEY = None` |

```python
# 응답에서 텍스트만 꺼내기
return ''.join(b.text for b in message.content if b.type == 'text')
```

### 에러 읽는 법

- `role`/`content` 없이 보냄 → `400 messages.0: Input does not match the expected shape.`
  - `messages.0` = 배열의 0번째 항목이 틀렸다. **서버가 거절**한 에러
- `print(response[0].text)` → `TypeError: 'Message' object is not subscriptable`
  - 요청은 성공, **꺼내는 코드가 틀린** 에러. 올바른 코드는 `response.content[0].text`
- 화살표(`--->`)가 가리키는 줄을 보면 어디서 났는지 알 수 있다

<br>

## 5. iOS · 앱에 적용한다면

- **요청 구조 = `Codable` 모델로 옮기기 쉬운 JSON.** `Message { role, content }` 배열을 Swift 구조체로 만들어 `URLSession`으로 보내면 된다. 400은 iOS에서 받는 400과 같은 뜻
- **응답은 블록 배열.** Swift에서도 `content.filter { $0.type == "text" }.map(\.text).joined()`처럼 타입을 확인하고 꺼내야 앱이 안 죽는다
- **대화형 기능은 대화 기록을 앱이 들고 있어야 한다.** API는 기억하지 않으니 매번 전체를 보내고, 그만큼 **입력 토큰 비용**이 쌓인다
- **터틀런 예시:** "러닝 코치" 역할과 말투는 `system`에, 사용자의 러닝 기록은 `user`에 넣는 구조. 시스템 프롬프트만 바꿔도 코치의 성격(엄격한 코치 / 다정한 코치)을 바꿀 수 있다
