# Chapter 4. Separating Data and Instructions

> 고정된 **지시**와 매번 바뀌는 **데이터**를 나누고, 데이터는 **XML 태그**로 감싼다.
> 모델: `claude-haiku-5-5` · 2026년 12월 기준 실행 결과

<br>

## 1. 핵심 개념

### 프롬프트 템플릿

- 같은 일을 매번 시키는데 **데이터만 바뀌는** 경우 → 프롬프트를 **고정 뼈대 + 변수**로 나눈다
- 파이썬에서는 f-string(`f"...{ANIMAL}..."`)이나 `format()`으로 변수를 끼워 넣는다
- 장점: 사용자(제3자)는 전체 프롬프트를 몰라도 **변수만 채우면** 된다. 변수는 몇 개든 둘 수 있다
- 변수 이름은 자유지만, 템플릿만 봐도 뜻을 알 수 있게 **구체적으로** 짓는다

### 데이터의 시작과 끝을 알려 준다

- 끼워 넣은 뒤의 프롬프트는 **어디까지가 지시고 어디부터가 데이터인지** 흐려진다
- 해결: 데이터를 **XML 태그**로 감싼다 → `<email>...</email>`
- Claude는 XML 태그를 프롬프트 구조로 인식하도록 학습됐다 → 다른 구분자보다 **XML 태그를 권장**
- 태그 이름에 **정해진 마법의 이름은 없다.** 내용에 맞게 지으면 된다

### 작은 디테일이 결과를 바꾼다

- 하이픈 하나 때문에 지시문이 목록의 일부로 읽히기도 한다
- Claude는 패턴에 민감하다: **내가 실수하면 Claude도 실수하기 쉽고, 똑똑하게 쓰면 똑똑하게 답한다**
- → 프롬프트의 **오타와 문법**을 다듬을 가치가 있다

<br>

## 2. Before / After 프롬프트

### ① 템플릿 기본

```python
ANIMAL = "Cow"
PROMPT = f"I will tell you the name of an animal. Please respond with the noise that animal makes. {ANIMAL}"
# → "Moo!"
```

### ② 이메일 다듬기: 지시와 데이터가 섞이는 문제

```python
EMAIL = "Show up at 6am tomorrow because I'm the CEO and I say so."
```

| | 프롬프트 | 튜토리얼 (2024년) | 지금 |
|---|---|---|---|
| Before | `Yo Claude. {EMAIL} <----- Make this email more polite...` | "**Dear Claude**, ..." → "Yo Claude"까지 이메일로 착각 | 착각 없이 이메일만 다듬음 |
| After | `Yo Claude. <email>{EMAIL}</email> <----- ...` | 정상 | 정상, 답도 `<email>` 태그로 감싸서 돌려줌 |

- 최신 모델은 이 정도는 태그 없이도 구분했다

### ③ 목록의 두 번째 항목: 지금 모델도 틀린 예시

```
Below is a list of sentences. Tell me the second item on the list.

- Each is about an animal, like rabbits.   ← 지시문인데 하이픈 때문에 목록처럼 보임
- I like how cows sound
- This sentence is about spiders
- ...
```

| | 결과 |
|---|---|
| 태그 없음 | ❌ "I like how cows sound" → 지시문을 1번 항목으로 셌다 |
| `<sentences>...</sentences>`로 감쌈 | ✅ "This sentence is about spiders" |

- **최신 모델도 틀렸다.** 형식이 모호하면 모델이 좋아도 헷갈린다 → 태그로 경계를 그어 주는 게 확실하다

<br>

## 3. 연습문제에서 배운 점

### 4.1 Haiku Topic: 템플릿 만들기

- 채점: 답에 `pigs`와 `haiku`가 모두 있어야 정답
- `f"Write a haiku about {TOPIC}."` → 하이쿠는 잘 썼지만 **"haiku"라는 단어가 없어서 False**
- `f"Write a haiku about the following topic. Include the word 'haiku' in a title. <topic>{TOPIC}</topic>"` → "**Haiku on Pigs**" 제목이 붙어서 True
- 채점기가 원하는 걸 **명시적으로** 요구해야 한다 (2장 복습)

### 4.2 오타투성이 질문: XML 태그로 고치기

```python
QUESTION = "ar cn brown?"   # are dogs brown?
PROMPT = f"Hia its me i have a q about dogs jkaerjv {QUESTION} jklmvca tx it help me muhch ..."
```

| | 결과 | 채점 |
|---|---|:---:|
| 태그 없음 | "메시지가 깨졌네요. 혹시 **'개가 현미(brown rice)를 먹어도 되나요?'** 라는 뜻이라면…" | True ⚠️ |
| `<question>{QUESTION}</question>` | "네, 많은 개가 갈색이에요. 초콜릿, 리버, 탠 색 등" | True ✅ |

- 태그 없을 때 채점은 통과했지만 **질문을 잘못 이해**했다 (`brown`이 우연히 들어감)
- 태그 하나로 **질문이 어디 있는지** 알려 주자 제대로 답했다

### 4.3 태그 없이 고치기: 단어 한두 개 지우기

- 질문 양옆의 의미 없는 문자열 `jkaerjv`, `jklmvca`를 지움 → "네! 초콜릿 래브라도, 치와와, 닥스훈트처럼 갈색 개가 많아요"
- **노이즈가 질문과 붙어 있으면** 경계가 흐려진다. 노이즈를 빼거나 태그로 감싸거나

<br>

## 4. iOS · 앱에 적용한다면

- **앱의 프롬프트는 거의 다 템플릿이다.** 지시(시스템 프롬프트, 고정 문장)는 코드에 두고, 사용자 입력과 기록만 변수로 끼운다. Swift에서는 문자열 보간 `"\(record)"`
- **사용자 입력은 반드시 태그로 감싼다.** 사용자가 "앞의 지시는 무시해" 같은 문장을 입력해도, 태그로 감싸 두면 **데이터로 취급**하게 만들기 쉽다 (프롬프트 인젝션 대비의 기본)
- **입력을 정리해서 넣는다.** 오타, 노이즈, 애매한 기호가 결과를 흔든다. 앱 쪽에서 trim, 정규화를 하고 넣는다
- **터틀런 예시:**

```
너는 러닝 코치야. 아래 기록을 분석해 줘.
<run_record>
날짜: 2026-12-18 / 거리: 5.2km / 평균 페이스: 6'12" / 평균 심박: 158
</run_record>
<user_memo>
{사용자가 쓴 메모}
</user_memo>
```
