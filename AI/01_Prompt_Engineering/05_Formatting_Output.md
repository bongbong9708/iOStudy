# Chapter 5. Formatting Output & Speaking for Claude

> 출력 형식은 **요구하면** 된다. XML 태그, JSON으로 받아서 **코드로 꺼내 쓴다.**
> 모델: `claude-haiku-5-5` (prefill만 `claude-haiku-4-5-20251001`) · 2026년 12월 기준 실행 결과

<br>

## 1. 핵심 개념

### 출력도 XML 태그로 감싸게 한다

- 4장: 입력을 XML 태그로 감쌌다 → 5장: **출력도** XML 태그로 감싸게 한다
- `"... Put it in <haiku> tags."` → 앱은 `<haiku>`와 `</haiku>` 사이만 **정규식으로 꺼내면** 된다
- 2장의 "서론 빼기"를 다른 방법으로 해결하는 셈. 서론이 붙어도 태그 안만 쓰면 된다

### Prefill (Claude 대신 말하기)

- 마지막 메시지를 `assistant`로 두고 답의 **앞부분을 미리 써 주는** 기법
- Claude는 "내가 이미 이렇게 말했다"고 보고 **그 뒤를 이어서** 쓴다
  - `<haiku>`를 미리 채우면 → 바로 시부터 쓴다
  - `{`를 미리 채우면 → JSON으로 쓴다
- 응답에는 **이어 쓴 부분만** 온다. 미리 채운 부분은 코드에서 앞에 붙여야 한다

### ⚠️ 2026년 현재: 최신 모델은 prefill을 지원하지 않는다

```
400 This model does not support assistant message prefill.
The conversation must end with a user message.
```

- **Claude 4.5 이하 모델만** prefill을 받는다. 최신 모델(`claude-haiku-5-5` 등)은 400 에러
- 공식 문서가 권하는 대안

| 원하는 것 | prefill 대신 |
|---|---|
| 스키마를 따르는 JSON | **Structured Outputs** (`output_config.format`) |
| 다른 출력 형식 | **시스템 프롬프트**에 형식을 적는다 |
| 서론 없이 | 시스템 프롬프트에 "바로 답해" |

- 시스템 프롬프트 지시는 prefill과 달리 시작을 **보장하지 않는다** → 코드에서 답을 **검사**해야 한다

### 보너스: `stop_sequences`

- 닫는 태그(`</haiku>`)를 `stop_sequences`에 넣으면 거기서 **생성을 멈춘다**
- 답 뒤에 붙는 설명을 안 받으니 **비용과 시간이 줄어든다**
- 응답의 `stop_reason`이 `"stop_sequence"`가 되고, 멈춘 태그 자체는 응답에 포함되지 않는다

<br>

## 2. Before / After 프롬프트

### ① 하이쿠를 태그로 받기

```
user: Please write a haiku about Rabbit. Put it in <haiku> tags.
→ <haiku>
  Soft ears twitching low, ...
  </haiku>
```

### ② JSON으로 받기: 세 가지 방법 비교

`Please write a haiku about Cat. Use JSON format with the keys "first_line", "second_line", "third_line".`

| 방법 | 모델 | 결과 |
|---|---|---|
| prefill `{` | Haiku 4.5 | `"first_line": ... }` → 앞에 `{`를 붙이면 바로 JSON |
| 지시만 | Haiku 5.5 | ` ```json { ... } ``` ` → **마크다운 코드 블록**에 싸여서 옴. 바로 `json.loads()` 하면 실패 |
| Structured Outputs | Haiku 5.5 | `{"first_line": ..., "second_line": ..., "third_line": ...}` → **스키마대로, 바로 파싱 가능** |

```python
client.messages.create(
    model="claude-haiku-5-5",
    max_tokens=2000,
    messages=[{"role": "user", "content": "Please write a haiku about Cat."}],
    output_config={"format": {"type": "json_schema", "schema": {
        "type": "object",
        "properties": {
            "first_line": {"type": "string"},
            "second_line": {"type": "string"},
            "third_line": {"type": "string"},
        },
        "required": ["first_line", "second_line", "third_line"],
        "additionalProperties": False,
    }}},
)
```

- **앱에서 JSON이 필요하면 Structured Outputs가 정답.** 문법 오류, 빠진 필드, 타입 불일치가 없다

### ③ 변수 여러 개 + 출력 태그

```python
PROMPT = f"Here is an email: <email>{EMAIL}</email>. Make this email more {ADJECTIVE}. Write the new version in <{ADJECTIVE}_email> XML tags."
# ADJECTIVE = "olde english" → "Hark, good Zack! ... Prithee, furnish me with a swift update anon."
```

### ④ stop_sequences

- `"... Put it in <haiku> tags, then explain your word choices."` + `stop_sequences=["</haiku>"]`
- → 하이쿠만 오고 **설명은 생성되지 않았다** (`stop_reason: stop_sequence`)

<br>

## 3. 연습문제에서 배운 점

### 5.1 Steph Curry GOAT: prefill로 결론 정하기

- 1·2장에서는 마이클 조던을 골랐다 → **PREFILL만 바꿔서** 스테판 커리를 주장하게 만들기
- 채점: 답에 `Warrior`가 있어야 정답

| 방법 | 결과 | 채점 |
|---|---|:---:|
| prefill `Stephen Curry is the best basketball player of all time because` (Haiku 4.5) | 3점슛 혁명, 효율, 우승 등 **커리 옹호 논거**를 이어 씀. 하지만 "Golden State"라고만 쓰고 "Warriors"는 안 씀 | False |
| 시스템 프롬프트 "커리(Golden State Warriors)라고 자세히 주장해" (Haiku 5.5) | "**Stephen Curry of the Golden State Warriors** is the best..." | True |

- prefill은 **결론을 강제하는 힘이 강하다.** 답을 미리 정해 두면 Claude는 그 결론에 맞춰 근거를 쓴다 → 편향된 답을 만들 수도 있다는 뜻
- 채점 실패는 키워드 문제. 의도는 성공

### 5.2 Two Haikus: 태그로 여러 개 나누기

- `"Please write two haikus about cats. Put each one in separate <haiku> tags."`
- → 두 편이 각각 `<haiku>...</haiku>`로 깔끔하게 나뉘어 옴
- 채점은 False: 시에 "cat"이라는 단어가 없었다 (whiskers, purring, tabby만 씀). 채점기가 단어를 너무 좁게 본다

### 5.3 Two Haikus, Two Animals: 변수 두 개

- `f"Please write a haiku about {ANIMAL1} and a haiku about {ANIMAL2}. Put each one in separate <haiku> tags."`
- → 고양이 하이쿠 + 개 하이쿠 ("**Tail** wags at the door") → True

<br>

## 4. iOS · 앱에 적용한다면

- **앱이 받을 답은 Structured Outputs로.** JSON 스키마를 정하면 Swift `Codable` 구조체로 바로 디코딩할 수 있다. 지시만으로 JSON을 받으면 ` ```json ` 코드 블록이 붙어 디코딩이 깨질 수 있다
- **텍스트 + 구조를 섞어야 하면 XML 태그.** 예: `<summary>`는 화면에 보여 주고 `<score>`는 숫자로 파싱
- **stop_sequences로 비용 절약.** 필요한 부분까지만 생성하게 한다
- **답은 항상 검사한다.** prefill 없이는 시작이 보장되지 않는다. 파싱 실패, `stop_reason`(`max_tokens`, `refusal`)을 처리하는 코드가 필요하다
- **터틀런 예시:**

```swift
struct RunFeedback: Codable {
    let summary: String        // 오늘 러닝 한 줄 요약
    let goodPoint: String      // 잘한 점
    let nextAction: String     // 다음 러닝에서 바꿀 점
    let paceScore: Int         // 페이스 점수
}
// → 같은 모양의 JSON 스키마를 output_config.format에 넣고, 응답을 JSONDecoder로 디코딩
```
