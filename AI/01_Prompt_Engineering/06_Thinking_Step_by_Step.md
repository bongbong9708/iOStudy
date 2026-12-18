# Chapter 6. Precognition (Thinking Step by Step)

> 바로 답하게 하지 말고 **생각할 시간**을 준다. 단, 2026년 모델에서는 "생각을 어디에 쓰게 하느냐"가 중요해졌다.
> 모델: `claude-haiku-5-5` (비교용 `claude-haiku-4-5-20251001`) · 2026년 12월 기준 실행 결과

<br>

## 1. 핵심 개념 (튜토리얼)

### 생각할 시간을 주면 정확해진다

- 자다 깨서 바로 어려운 질문에 답하면 틀리기 쉽다. Claude도 같다
- 복잡한 작업일수록 **단계별로 생각하게 하면** 더 정확해진다
- 튜토리얼의 원칙: **생각은 소리 내서 써야 생각한 것이다.** "생각만 하고 답만 출력해"라고 하면 실제로는 아무 생각도 안 한 것

### 생각하는 방법을 구체적으로 적어 준다

- "먼저 긍정 논거와 부정 논거를 각각 쓰고, 그다음 답해"처럼 **생각의 순서**를 프롬프트에 적는다
- 역할 부여(3장)와 같이 쓰면 효과가 더 좋다

### 순서에 민감하다

- 두 선택지를 주면 Claude는 **두 번째 선택지를 고르는 경향**이 있다 (웹 데이터에서 두 번째가 정답인 경우가 많았기 때문일 수 있음)
- 선택지 순서를 바꿔 보고 결과가 흔들리는지 확인할 가치가 있다

<br>

## 2. ⚠️ 2026년에 달라진 점: 모델이 스스로 생각한다

### 최신 모델은 답 전에 thinking 블록을 만든다

- 1장에서 겪은 `ThinkingBlock` 에러가 바로 이것. `claude-haiku-5-5`는 질문에 따라 **스스로 먼저 생각하고** 답한다
- 즉 "소리 내서 생각하기"를 프롬프트로 시키지 않아도 **모델 안에서 이미 하고 있다**
- 생각 내용을 보고 싶으면 요약본을 요청할 수 있다

```python
client.messages.create(
    model="claude-haiku-5-5",
    max_tokens=2000,
    thinking={"type": "adaptive", "display": "summarized"},
    messages=[{"role": "user", "content": "Name a famous movie starring an actor who was born in the year 1956."}],
)
# thinking 블록 요약: "1956년생 배우를 찾는다. 톰 행크스는 7월 9일생이고 포레스트 검프가 있다.
#                   케빈 코스트너는 1955년생이라 제외..."
# text 블록: "Forrest Gump (1994) stars Tom Hanks, who was born in 1956."
```

### "생각을 답에 써 줘"는 거절될 수 있다 (`reasoning_extraction`)

튜토리얼의 `<brainstorm>` 예시를 그대로 보냈더니:

```
stop_reason: "refusal"
stop_details.category: "reasoning_extraction"
content: "<brainstor"   ← 쓰다가 끊김
```

- 최신 모델(Haiku 5.5, Sonnet 5.5, Opus 5.5 등)은 **내부 추론을 답 본문에 그대로 옮겨 적으라는 요청**을 거절할 수 있다
- 걸리기 쉬운 표현: `<thinking>`, `<reasoning>`, `<brainstorm>`, scratchpad, JSON의 `reasoning` 필드, "생각을 그대로/전부 써"
- 이 거절은 **에러가 아니라 HTTP 200**으로 오고, **비용도 청구된다** → 앱에서 `stop_reason == "refusal"`을 꼭 확인해야 한다
- 공식 문서의 대안
  - 추론 대신 **짧은 설명, 근거(evidence), 결과 요약**을 요청한다
  - 추론 과정이 필요하면 `thinking.display: "summarized"`로 **thinking 블록**에서 읽는다

| 요청 | 모델 | 결과 |
|---|---|---|
| `First brainstorm ... in <brainstorm> tags, then give your answer.` | Haiku 5.5 | ❌ refusal (`reasoning_extraction`) |
| 같은 요청 | Haiku 4.5 | ✅ 브레인스토밍 + 답. 하지만 **브레인스토밍에 틀린 정보** (아래 참고) |
| `List a few candidate actors with their birth years in <candidates> tags as evidence, then give your answer.` | Haiku 5.5 | ✅ 톰 행크스(1956), 지나 데이비스(1956) → Forrest Gump |
| 질문만 + `thinking.display: "summarized"` | Haiku 5.5 | ✅ thinking 요약에서 후보 검토 과정 확인 가능 |

- 생각을 "쓰게" 하는 대신 **근거를 쓰게** 하면 된다. 차이는 작지만 결과는 거절 vs 정상 응답

<br>

## 3. Before / After 프롬프트

### ① 영화 리뷰 감정 분석

> "이 영화는 신선함과 독창성으로 내 머리를 날려 버렸다. **전혀 상관없는 얘기지만**, 나는 1900년부터 바위 밑에 살았다."
> → 사람이 읽으면 **비꼬는 말** (1900년부터 세상을 모른 사람에게나 신선하다 = 진부하다)

| 프롬프트 | 결과 |
|---|---|
| "긍정이야 부정이야?" | **긍정.** "상관없다고 했으니 둘째 문장은 무시" → "unrelated"를 **글자 그대로** 받아들임 |
| + 역할(리뷰를 잘 읽는 사람) + "긍정 논거, 부정 논거를 각각 태그에 쓰고 나서 답해" | **부정.** "'상관없다'는 말이 오히려 관련 있다는 신호, 칭찬은 반어법" |
| 논거 순서를 바꿈 (부정 → 긍정) | **부정** (비꼬는 해석) |

- 양쪽 논거를 **먼저 쓰게 하자** 숨은 뜻을 읽어 냈다
- 튜토리얼(2024년)에서는 순서를 바꾸면 답이 긍정으로 바뀌었지만, 지금 모델은 **순서와 상관없이 부정**으로 일관됐다

### ② 1956년생 배우가 나온 영화

| 프롬프트 | 모델 | 결과 |
|---|---|---|
| 질문만 | Haiku 5.5 | ✅ Forrest Gump, 톰 행크스(1956) |
| `<brainstorm>` 요청 | Haiku 4.5 | ✅ 답은 Forrest Gump. 하지만 브레인스토밍 목록에 **에디 머피 1956년(실제 1961년), 커트 러셀 1956년(실제 1951년)** |

- 튜토리얼 시절 모델은 질문만 주면 틀렸고, 브레인스토밍을 시키면 맞혔다
- 지금은 질문만 줘도 맞힌다. 오히려 **소리 내서 쓴 생각 속에 틀린 사실**이 섞였다 → 생각을 쓰게 한다고 그 내용이 맞는 건 아니다. 근거는 검증해야 한다 (8장 환각으로 이어짐)

<br>

## 4. 연습문제에서 배운 점

### 6.1 Classifying Emails: 분류만 출력하기

- 카테고리: (A) 구매 전 질문 (B) 고장·불량 (C) 결제 (D) 기타
- 채점: `(B) Broken...`처럼 **괄호 + 글자 + 카테고리 이름**이 있어야 정답

```
Please classify this email into one of the following categories:
(A) Pre-sale question
(B) Broken or defective item
(C) Billing question
(D) Other (please explain)

<email>{email}</email>

Respond with ONLY the letter in parentheses and the category name,
for example "(B) Broken or defective item". No other text.
```

| 이메일 | 결과 | 채점 |
|---|---|:---:|
| 믹서에서 타는 냄새, 교체 원함 | `(B) Broken or defective item` | ✅ |
| 믹서로 페인트 섞어도 돼? | `(D) Other (please explain)` | ✅ (A, D 둘 다 정답) |
| 해지했는데 4달째 요금 나감!! | `(C) Billing question` | ✅ |
| 여기 어떻게 왔지 컴퓨터 몰라요 | `(D) Other (please explain)` | ✅ |

- 카테고리 목록 + 이메일 태그(4장) + 출력 형식 예시(5장)를 합치니 4개 모두 정답

### 6.2 Email Classification Formatting: 생각 + 정답 태그

- 채점: `<answer>B</answer>`처럼 **글자만** 태그에 있어야 정답
- 프롬프트 끝: `First think briefly about which category fits best, then put ONLY the letter of your final answer in <answer></answer> tags.`
- 4개 모두 정답. 짧게 이유를 쓰고 마지막에 `<answer>D</answer>`
  - 페인트 질문: "'**my** Mixmaster'라고 했으니 이미 산 사람 → 구매 전 질문이 아니라 기타" → 이유를 쓰게 하니 **판단 근거가 보인다**
- "생각을 써"가 아니라 "**짧게 이유를 쓰고** 결론은 태그에"라서 거절되지 않았다
- 이 구조면 앱은 `<answer>` 안만 꺼내 쓰고, 이유는 로그나 디버깅에 쓴다

<br>

## 5. iOS · 앱에 적용한다면

- **결론은 마지막, 정해진 태그나 필드에.** 3장 3.1처럼 결론을 먼저 말하고 뒤집는 문제를 막는다. 앱은 `<answer>`만 파싱한다
- **"생각을 써"가 아니라 "근거를 써".** 최신 모델에서 `<thinking>`, `reasoning` 필드를 요구하면 거절될 수 있다. Structured Outputs 스키마에도 `reasoning` 대신 `explanation`, `evidence` 같은 **짧은 설명 필드**를 둔다
- **`stop_reason`을 항상 처리한다.** `refusal`은 HTTP 200이라 에러 모니터링에 안 잡힌다. Swift에서도 `switch response.stopReason`으로 `refusal`, `max_tokens`를 따로 처리
- **생각에는 토큰이 든다.** thinking도 출력 토큰으로 청구된다. 간단한 분류는 짧게, 어려운 분석만 길게
- **터틀런 예시:** "이번 주 러닝이 과훈련인가?" 같은 판단은 "최근 7일 거리·심박·휴식일을 근거로 짧게 설명하고, 결론은 `<overtraining>yes/no</overtraining>`에" → 앱은 태그만 읽어 경고 배너를 띄운다
