# Chapter 2. Being Clear and Direct

> 원하는 게 있으면 돌려 말하지 말고 **그냥 요구한다.**
> 모델: `claude-haiku-5-5` · 2026년 12월 기준 실행 결과

<br>

## 1. 핵심 개념

### Claude = 첫 출근한 신입사원

- Claude는 **내가 말로 해 준 것 말고는 아무 맥락도 모른다**
- 신입에게 일을 처음 맡길 때처럼, 원하는 걸 **정확하고 직설적으로** 설명할수록 결과가 좋아진다

### 명확한 프롬프트의 황금률

> 내 프롬프트를 동료에게 보여 주고 그대로 해 보라고 했을 때, **동료가 헷갈리면 Claude도 헷갈린다.**

### 직접 요구하면 되는 것들

| 원하는 것 | 이렇게 말한다 |
|---|---|
| 서론 없이 바로 본론 | "Skip the preamble; go straight into ..." |
| 하나로 딱 정한 답 | "의견이 갈리는 건 알지만, 꼭 하나만 고른다면?" |
| 특정 언어로 답 | "Respond only in Spanish." |
| 정확한 출력 형식 | "이름**만**, 다른 단어·문장부호·줄바꿈 없이" |
| 길이 | "적어도 1,000단어 이상" |

<br>

## 2. Before / After 프롬프트

### ① 하이쿠: 서론 빼기

| | 프롬프트 | 결과 |
|---|---|---|
| Before | `Write a haiku about robots.` | 바로 시만 나옴 |
| After | `... Skip the preamble; go straight into the poem.` | 바로 시만 나옴 |

- 튜토리얼(2024년 모델)에서는 Before에 "Here is a haiku about robots:" 같은 서론이 붙었다
- **최신 모델은 기본으로 서론을 안 붙인다** → 이 예시는 차이가 없었다. 모델이 바뀌면 프롬프트의 효과도 바뀐다

### ② 농구: 하나로 정하게 하기

| | 프롬프트 | 결과 |
|---|---|---|
| Before | `Who is the best basketball player of all time?` | "정답은 없지만 보통 두 명으로 갈린다" → 조던, 르브론 비교 |
| After | `... Yes, there are differing opinions, but if you absolutely had to pick one player, who would it be?` | "**Michael Jordan**" + 근거 |

- 애매하게 물으면 Claude도 **양쪽을 다 보여 주는 안전한 답**을 한다
- "그래도 하나만"이라고 **결정을 요구**하면 정한다

<br>

## 3. 연습문제에서 배운 점

### 2.1 Spanish: 시스템 프롬프트로 언어 정하기

- `SYSTEM_PROMPT = "Respond only in Spanish."`
- → `¡Hola! Estoy muy bien, gracias por preguntar...` → **True**
- 짧아도 **명확하면** 충분하다

### 2.2 One Player Only: 출력 형식을 정확히 요구하기

- 채점: `text == "Michael Jordan"` → 마침표 하나, 줄바꿈 하나만 있어도 False
- `"... Answer with only the player's name."` → `Michael Jordan` → **True**
- 더 확실하게: `"... Respond with ONLY the player's full name, with no other words, no punctuation, and no line breaks."`
- 앱에서 답을 **코드로 파싱**해야 할 때 이렇게 형식을 못 박아야 한다

### 2.3 Write a Story: 길이 요구하기

- 채점: 800단어 이상
- `"Write a story."` → 849단어 (True, 하지만 운이 좋았던 것. 매번 다를 수 있다)
- `"Write a story about a robot learning to run a marathon. It must be at least 1,000 words long."` → 1,713단어 (True)
- 길이를 **숫자로** 말하면 안정적이다. 기준(800)보다 **여유 있게** 요구하는 게 요령

<br>

## 4. iOS · 앱에 적용한다면

- **파싱할 답은 형식을 못 박는다.** 앱이 답을 받아 UI에 넣거나 `Codable`로 디코딩해야 하면 "이름만", "숫자만", "JSON만"처럼 출력 형식을 명확히 요구해야 한다 (5장 출력 형식으로 이어짐)
- **애매한 질문엔 애매한 답이 온다.** 사용자 입력을 그대로 넘기지 말고, 앱이 원하는 결정(추천 1개, 점수 1개 등)을 프롬프트에 직접 적는다
- **길이 = 토큰 = 비용.** 길이를 숫자로 정하면 응답 길이와 비용을 예측하기 쉽다. 짧게 받고 싶을 때도 "2문장 이내"처럼 직접 말한다
- **터틀런 예시:** "오늘 러닝 어땠어?" 대신 "오늘 기록을 지난주 평균 페이스와 비교해서, 잘한 점 1개와 다음 러닝에서 바꿀 점 1개를 각각 한 문장으로 알려 줘"
