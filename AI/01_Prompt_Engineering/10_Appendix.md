# Chapter 10. Appendix: Chaining · Tool Use · Search

> 프롬프트 하나로 끝내지 않고 **여러 번 이어서** 부르고(체이닝), **외부 기능을 쓰게** 하고(도구 사용), **외부 지식을 넣어 준다**(검색).
> 이 셋이 [AI 엔지니어링의 5개 층](../AI_Engineering_Layers.md)에서 프롬프트 다음 층인 **하네스와 루프의 출발점**이다.
> 모델: `claude-haiku-5-5` (비교용 `claude-haiku-4-5-20251001`) · 2026년 12월 기준 실행 결과

<br>

## 10.1 Chaining Prompts (프롬프트 체이닝)

### 핵심 개념

- "글쓰기는 고쳐 쓰기다." Claude도 **다시 보라고 하면** 답이 좋아지는 경우가 많다
- 체이닝 = 한 번 부른 **결과를 다음 프롬프트에 넣어서** 다시 부르는 것
  - 이전 답을 `assistant` 메시지로 넣고 → 새 `user` 메시지로 "고쳐 줘", "더 좋게 해 줘"
- 다시 확인시킬 때도 **출구**(8장)를 준다: "다 맞으면 원래 목록을 그대로 돌려줘"
- 체이닝으로 결과를 다음 호출에 넣는 것 = **도구 사용(10.2)의 원리**와 같다

### 실행 결과

**① 'ab'로 끝나는 단어 10개 → 가짜 단어 고치기**

| 단계 | 결과 |
|---|---|
| 1차 | cab, lab, jab, tab, crab, grab, slab, stab, scab, kebab → **모두 진짜 단어** |
| 2차 "가짜 단어를 바꿔 줘" | "10개 모두 진짜 영어 단어라 바꿀 게 없다" |

- 튜토리얼 시절 모델은 1차에서 가짜 단어를 섞었고, 2차에서 고쳤다. 지금은 1차부터 정확했다

**② 맞는 목록을 주고 "가짜 단어를 바꿔 줘"**: 괜히 고치지 않을까?

| 프롬프트 | 결과 (3번 실행) |
|---|---|
| 출구 없음 | 3번 모두 "모두 진짜 단어, 바꿀 필요 없음" |
| + "다 맞으면 원래 목록을 돌려줘" | "모두 진짜 단어, 원래 목록 그대로" |

- 튜토리얼: 출구가 없으면 **가끔 멀쩡한 단어를 바꿨다** (시키니까 고침). 지금 모델은 출구 없이도 버텼지만, 출구를 주는 습관은 그대로 유효하다

**③ 3문장 소설 → "더 좋게 해 줘"**

- 1차: 매일 새벽 달리는 마야, 첫 레이스 완주, "이기는 게 아니라 계속 달리는 사람이 되는 것"
- 2차: 같은 뼈대에 **감각 묘사**(소나무와 젖은 돌 냄새), **장면**(결승선에서 구겨진 응원 피켓을 든 아빠)이 더해짐

**④ 이름 추출 → 정렬** (결과를 다음 단계 입력으로)

- 1단계: `<names>` 태그에 Jesse, Erin, Joey, Keisha, Mel
- 2단계: 1단계 결과를 넣고 "알파벳순으로" → Erin, Jesse, Joey, Keisha, Mel
- 튜토리얼은 1단계에서 prefill `<names>`를 썼다 → 최신 모델은 prefill이 안 되니 "`<names>` 태그에 넣어 줘"라고 **지시**로 바꿈 (5장)

<br>

## 10.2 Tool Use (도구 사용 / Function Calling)

### 핵심 개념

- Claude는 도구를 **직접 실행하지 못한다.** 대신
  1. Claude가 "이 도구를 이 인자로 불러 줘"라고 **출력**하고
  2. 생성을 **멈추고**
  3. **우리 코드가** 도구를 실행해서 결과를 다시 넣어 주면
  4. Claude가 결과를 보고 답을 마무리한다
- 즉 도구 사용 = **치환(4장) + 체이닝(10.1)**. 새 마법이 아니다
- 쓸모: 계산기, 단어 수 세기, DB 조회, 날씨 API 등 **모델이 못하거나 틀리기 쉬운 일**을 맡긴다

### 튜토리얼 방식 (2024년): 시스템 프롬프트 + XML + stop_sequences

- 시스템 프롬프트에 도구 설명을 XML로 쓰고, Claude가 `<function_calls>` 블록을 출력하면 `stop_sequences=["</function_calls>"]`로 멈춤 → 정규식으로 인자 파싱 → `<function_results>`로 결과를 넣어 다시 호출
- 튜토리얼 스스로 "곧 더 간결한 형식으로 바뀐다"고 예고했다 → **지금은 API에 `tools` 파라미터가 있다**

### 실행 결과: 1,984,135 × 9,343,116 (정답 18,538,003,464,660)

| 방식 | 모델 | 결과 |
|---|---|---|
| 옛 XML 방식 | Haiku 4.5 | 형식대로 `<function_calls>` 호출 블록을 만들고 멈춤 |
| 옛 XML 방식 | Haiku 5.5 | ❌ 호출 블록을 쓴 뒤 **멈추지 않고 결과를 스스로 지어냄** `{"result": 18537603432660}` (**틀린 값**) → 이후 혼자 호출을 반복하다 `max_tokens` |
| **공식 `tools` 파라미터** | Haiku 5.5 | ✅ `stop_reason: "tool_use"` + `{"first_operand": 1984135, "second_operand": 9343116, "operator": "*"}` → 코드로 계산해 `tool_result`로 넣자 "**18,538,003,464,660**" |
| 공식 `tools` + "프랑스 수도는?" | Haiku 5.5 | 도구를 안 쓰고 "Paris" → **필요할 때만** 도구를 쓴다 |

- 옛 방식은 결국 "모델이 텍스트로 흉내 내는" 도구 사용이라 **모델이 바뀌면 깨진다.** 결과를 지어낸 건 8장의 환각 그 자체
- 공식 방식은 도구 호출이 **`tool_use` 블록**이라는 구조화된 형태로 오고, `stop_reason`으로 판단한다. 파싱용 정규식이 필요 없다

```python
tools = [{
    "name": "calculator",
    "description": "Calculator for basic arithmetic on two integers.",
    "input_schema": {
        "type": "object",
        "properties": {
            "first_operand": {"type": "integer"},
            "second_operand": {"type": "integer"},
            "operator": {"type": "string", "enum": ["+", "-", "*", "/"]},
        },
        "required": ["first_operand", "second_operand", "operator"],
    },
}]

# 1) 첫 호출 → stop_reason == "tool_use", content에 tool_use 블록
# 2) 우리 코드가 계산
# 3) 이전 assistant content + tool_result를 넣어 다시 호출
messages = [
    {"role": "user", "content": "Multiply 1,984,135 by 9,343,116"},
    {"role": "assistant", "content": first.content},
    {"role": "user", "content": [{"type": "tool_result", "tool_use_id": tool_use.id, "content": str(result)}]},
]
```

### 연습문제 10.2.1 SQL: 작은 "DB" 도구 4개

- 도구: `get_user(user_id)`, `get_product(product_id)`, `add_user(name, email)`, `add_product(name, price)` → 공식 `tools`로 정의

| 요청 | 결과 |
|---|---|
| "Deborah라는 사용자 추가해 줘" | 도구를 부르지 않고 "**이메일이 필수인데** Deborah의 이메일이 뭔가요?" |
| "Thingo라는 상품 추가해 줘" | "**가격이 필요해요.** 얼마로 할까요?" |
| "User 2의 이름은?" | `get_user({"user_id": 2})` |
| "Product 3의 이름은?" | `get_product({"product_id": 3})` |

- 튜토리얼이 기대한 정답은 add_user, add_product도 바로 호출하는 것. 하지만 스키마에서 email, price를 **필수**로 정했더니 Claude가 **값을 지어내지 않고 되물었다**
- 이게 더 올바른 동작이다. 필수 인자를 임의로 채우면 DB에 가짜 데이터가 들어간다 → **스키마의 `required`가 곧 규칙**

<br>

## 10.3 Search & Retrieval (검색과 RAG)

- 노트북에는 코드 없이 안내만 있다
- 핵심: Claude의 지식에는 한계(학습 시점, 우리 회사 문서는 모름)가 있으니 **검색해서 가져온 내용을 프롬프트에 넣어 준다** = **RAG** (Retrieval-Augmented Generation)
  - 검색 대상: 위키피디아, 인터넷, 내 문서, **벡터 DB**(임베딩으로 의미가 비슷한 문서를 찾음)
  - 가져온 문서는 4장처럼 태그로 감싸고, 8장처럼 **인용문을 먼저 뽑고** 답하게 한다 → 9장 법률 예시의 `<search_results>`가 바로 이 형태
- 8.1 비욘세 문제와 연결: 모델이 모르는 **최신 정보**는 검색 결과를 넣어 줘야 정확해진다
- 더 공부할 곳: Anthropic Cookbook의 Wikipedia 검색 예제, RAG 아키텍처 자료

<br>

## 4. iOS · 앱에 적용한다면

- **체이닝 = 단계 나누기.** "기록 요약 → 요약을 보고 조언"처럼 단계를 나누면 각 단계의 프롬프트가 단순해지고, 중간 결과를 검사할 수 있다
- **앱 기능은 도구로 연다.** HealthKit 조회, 기록 저장, 알림 예약을 `tools`로 정의하면 Claude가 "언제 무엇을 부를지" 판단하고, 실행은 **앱 코드가** 한다. 권한과 실행은 항상 앱이 쥔다
- **필수 인자는 `required`로.** 값이 없으면 지어내지 않고 사용자에게 되묻는다 (10.2.1). 그 질문을 그대로 UI에 띄우면 된다
- **계산과 사실은 도구와 검색으로.** 큰 수 계산, 오늘 날씨, 최신 정보는 모델의 기억 대신 도구 결과를 쓴다 (옛 방식에서 모델이 곱셈 결과를 틀리게 지어낸 것 참고)
- **터틀런 예시:**

```
tools:
- get_recent_runs(days: Int)              → 최근 N일 러닝 기록
- get_weather(date: String)               → 러닝 예정일 날씨
- schedule_reminder(date, message)        → 러닝 알림 예약 (사용자 확인 후 실행)

"내일 러닝 해도 될까?" → get_recent_runs(7) → get_weather(내일)
→ "최근 5일 연속으로 달렸고 내일 비 예보가 있어요. 하루 쉬고 모레 달리는 건 어때요?"
```

- 이 "도구 호출 → 결과 → 다시 판단"을 반복하는 구조가 다음 강의(② Agent Harness Engineering)에서 배울 **에이전트 루프**다
