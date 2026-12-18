# Chapter 7. Using Examples (Few-Shot Prompting)

> 원하는 답을 말로 설명하는 것보다 **예시를 보여 주는 게** 빠르고 정확하다.
> 모델: `claude-haiku-5-5` (prefill 비교만 `claude-haiku-4-5-20251001`) · 2026년 12월 기준 실행 결과

<br>

## 1. 핵심 개념

### Few-shot 프롬프팅

- 원하는 동작(또는 원하지 **않는** 동작)의 **예시**를 프롬프트에 넣는다
- 효과가 큰 두 가지
  - **정답**을 맞히게 하기
  - **형식**을 맞추게 하기
- 예시 개수에 따라 부르는 이름: zero-shot(0개), one-shot(1개), few-shot / n-shot(여러 개)

### 말투도 예시로 가르친다

- 원하는 말투를 길게 설명하는 것보다 **이상적인 답 몇 개를 보여 주는 게** 훨씬 쉽다

### 형식도 예시로 가르친다

- 추출 규칙을 하나하나 설명하는 대신, **올바른 형식의 예시**를 주면 Claude가 패턴을 따라 한다

<br>

## 2. Before / After 프롬프트

### ① 아이에게 답하는 "부모 봇": 말투

`user: Will Santa bring me presents on Christmas?` (산타가 선물 가져다줄까?)

| | 프롬프트 | 결과 |
|---|---|---|
| zero-shot | 질문만 | "그건 집에 있는 어른들한테 물어볼 질문이야! ... 선물이 올지는 너를 돌봐 주는 사람들에게 달려 있어" → 조심스럽고 **어른스러운** 답 |
| one-shot | 이빨 요정 Q&A 예시 1개 (`A: Of course, sweetie. ...`) + 산타 질문 | "**Of course he will, sweetie.** 올해 착하게 지내고 양말 걸어 두면 크리스마스 아침에 뭔가 기다리고 있을 거야" → 예시의 **다정한 말투를 그대로** 따라 함 |

- 예시 하나로 말투, 호칭(sweetie), 문장 구조까지 바뀌었다

### ② 인물과 직업 추출: 형식

- 마을 소개글 + `<individuals>` 정답 예시 2개 → 세 번째 마을 소개글
- 예시 형식: `1. Dr. Liam Patel [NEUROSURGEON]`

| 방법 | 모델 | 결과 |
|---|---|---|
| prefill `<individuals>` | Haiku 4.5 | ✅ `1. Laura Simmons [ORGANIC FARMER]` ... 형식 그대로. 하지만 **닫는 태그 뒤에 요약을 덧붙임** |
| 예시만 (지시 없음) | Haiku 5.5 | ❌ "질문이 없네요. 제가 발견한 건: 이사벨라 토레스가 한 곳에선 셰프, 다른 곳에선 화가로 나와요..." → 패턴을 이어 쓰지 않고 **글을 분석**함 |
| 예시 + 지시 "위 `<individuals>` 예시와 똑같은 형식으로 마지막 글의 인물을 추출해. `<individuals>` 블록만 출력해" | Haiku 5.5 | ✅ `<individuals>` 블록만 정확히 |

- **예시만 던지는 방식은 prefill이 있던 시절의 기법.** prefill로 "다음은 이 패턴이야"라는 신호를 줬기 때문에 동작했다
- 최신 모델은 prefill을 못 쓰니 **"예시와 같은 형식으로 해 줘"라는 지시를 같이** 줘야 한다 (2장: 직접 요구하기)
- Haiku 5.5가 이사벨라 토레스의 모순(셰프 vs 화가)을 짚은 건 덤. 모델은 똑똑해졌지만 **무엇을 할지 모르면** 자기가 할 일을 정한다

<br>

## 3. 연습문제에서 배운 점

### 7.1 Email Formatting via Examples: 6.2를 예시로 다시 풀기

- 채점: 답의 **마지막 글자**가 정답 카테고리 글자여야 한다

```
Please classify emails into the following categories, and do not include explanations:
<category>
(A) Pre-sale question
(B) Broken or defective item
(C) Billing question
(D) Other (please explain)
</category>

Here are a few examples of correct answer formatting:
<examples>
Q: How much does it cost to buy a Mixmaster4000?
A: The correct category is: A

Q: My Mixmaster won't turn on.
A: The correct category is: B

Q: Please remove me from your mailing list.
A: The correct category is: D
</examples>

Here is the email for you to categorize: <email>{email}</email>
```

| 이메일 | 결과 | 채점 |
|---|---|:---:|
| 믹서 타는 냄새 | `The correct category is: B` | ✅ |
| 페인트 섞어도 돼? | `The correct category is: A` | ✅ |
| 4달째 요금 | `The correct category is: C` | ✅ |
| 컴퓨터 몰라요 | `The correct category is: D` | ✅ |

- 형식을 말로 설명하지 않았는데 **예시의 형식을 그대로** 따라서 마지막 글자가 정답 글자가 됐다
- 예시는 `<examples>` 태그로 감싼다 (4장). 예시가 실제 입력과 섞이지 않게
- 6.2와 비교: 6.2는 "이유를 쓰고 태그에 답"이었고, 7.1은 "예시로 형식 고정". 같은 문제를 **다른 기법**으로 풀 수 있다 (3장의 메시지)

<br>

## 4. 좋은 예시를 만드는 요령 (정리)

- **예시는 다양하게.** 같은 유형만 넣으면 그 유형으로 쏠린다. 카테고리마다 골고루
- **예시는 태그로 감싼다.** `<examples>`, `<example>`
- **예시의 형식 = 원하는 출력 형식.** 대소문자, 줄바꿈까지 그대로 따라 한다
- **최신 모델은 지시도 같이.** "위 예시와 같은 형식으로"를 명시한다

<br>

## 5. iOS · 앱에 적용한다면

- **앱의 톤 & 매너는 예시로 고정한다.** 시스템 프롬프트에 "친근하게"라고 쓰는 것보다 실제 답변 예시 2~3개를 넣는 게 일관된다
- **분류, 태깅 기능은 few-shot이 기본.** 카테고리별 예시를 넣으면 정확도와 형식이 함께 잡힌다
- **예시도 토큰이다.** 매 요청마다 예시가 같이 가니 입력 비용이 늘어난다. 예시는 짧고 핵심만. 반복되는 앞부분은 프롬프트 캐싱으로 줄일 수 있다
- **터틀런 예시:** 러닝 피드백 톤을 예시로 고정

```
<examples>
<example>
기록: 5km, 6'30"/km, 평소보다 20초 느림, 심박 낮음
피드백: 오늘은 편하게 잘 달렸어요! 심박이 안정적이니 회복 러닝으로 딱 좋았어요. 다음엔 마지막 1km만 살짝 올려 봐요.
</example>
<example>
기록: 10km, 5'40"/km, 개인 최고 기록
피드백: 10km 개인 최고 기록 축하해요! 🎉 후반에도 페이스가 유지된 게 가장 큰 성과예요. 내일은 꼭 쉬어 주세요.
</example>
</examples>
```
