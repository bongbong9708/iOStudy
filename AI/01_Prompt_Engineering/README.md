# ① Prompt Engineering Interactive Tutorial

> [AI 엔지니어링의 5개 층](../AI_Engineering_Layers.md) 중 가장 안쪽인 🔵 **프롬프트** 층을 배운다.
> 강의: [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) · 무료 · 주피터 노트북 실습
> 10개 장을 이 페이지에 요약했다. 자세한 실행 결과는 각 장의 노트에 있다. (모델 `claude-haiku-5-5`, 2026년 12월 직접 실행 기준)

<br>

## 🗺️ 전체 흐름

```mermaid
flowchart LR
    subgraph B["기초"]
        C1["1. 요청 구조"] --> C2["2. 명확하게"] --> C3["3. 역할"]
    end
    subgraph T["기법"]
        C4["4. 데이터 분리"] --> C5["5. 출력 형식"] --> C6["6. 단계별 사고"] --> C7["7. 예시"] --> C8["8. 환각 줄이기"]
    end
    subgraph A["조립"]
        C9["9. 복잡한 프롬프트"]
    end
    subgraph X["확장"]
        C10["10. 체이닝 · 도구 · 검색"]
    end
    B --> T --> A --> X

    style B fill:#EFF6FF,stroke:#3B82F6
    style T fill:#FFFBEB,stroke:#F59E0B
    style A fill:#ECFDF5,stroke:#10B981
    style X fill:#F5F3FF,stroke:#8B5CF6
```

<br>

## 📋 장별 한 줄 요약

| 장 | 주제 | 한 줄 요약 | 핵심 기법 |
|:---:|---|---|---|
| 1 | [Basic Prompt Structure](01_Basic_Prompt_Structure.md) | 요청은 `model` + `max_tokens` + `messages`, 역할과 규칙은 `system`에 | user ↔ assistant 번갈아, 시스템 프롬프트 |
| 2 | [Being Clear and Direct](02_Being_Clear_and_Direct.md) | Claude는 첫 출근한 신입사원. 원하는 건 **그냥 요구한다** | "서론 빼고", "하나만 골라", "이름만" |
| 3 | [Role Prompting](03_Role_Prompting.md) | 역할을 주면 말투·관점·정확도가 바뀐다. **청중**까지 주면 더 구체적 | `You are a ...` + 누구에게 말하는지 |
| 4 | [Separating Data and Instructions](04_Separating_Data_and_Instructions.md) | 고정된 지시와 바뀌는 데이터를 나누고, 데이터는 **XML 태그**로 감싼다 | 프롬프트 템플릿, `<email>...</email>` |
| 5 | [Formatting Output](05_Formatting_Output.md) | 출력도 태그나 JSON으로 받아 **코드로 꺼낸다** | `<answer>` 태그, Structured Outputs, `stop_sequences` |
| 6 | [Thinking Step by Step](06_Thinking_Step_by_Step.md) | 바로 답하게 하지 말고 **근거를 먼저**. 결론은 마지막에 | 양쪽 논거 먼저, 결론은 `<answer>`에 |
| 7 | [Few-Shot Prompting](07_Few_Shot_Prompting.md) | 설명보다 **예시**가 빠르다. 말투와 형식을 한 번에 고정 | `<examples>` + "위 예시와 같은 형식으로" |
| 8 | [Avoiding Hallucinations](08_Avoiding_Hallucinations.md) | **모르면 모른다고 할 출구**를 주고, 긴 문서는 **인용문 먼저** | "확실할 때만 답해", `<quotes>` → `<answer>` |
| 9 | [Complex Prompts](09_Complex_Prompts.md) | 1~8장을 **10요소 템플릿**으로 조립. 많이 넣어 동작시키고 줄인다 | 맥락은 앞, 질문·형식은 뒤 |
| 10 | [Appendix](10_Appendix.md) | 결과를 이어 부르고(체이닝), 기능을 열고(도구), 지식을 넣는다(검색) | 체이닝, `tools`, RAG |

<br>

## ✅ 프롬프트 쓰기 전 체크리스트

| # | 질문 | 장 |
|:---:|---|:---:|
| 1 | 동료가 이 프롬프트만 보고 **같은 결과**를 낼 수 있나? | 2 |
| 2 | Claude가 **누구로서, 누구에게** 말하는지 정했나? | 3 |
| 3 | 사용자 입력과 문서를 **태그로 감쌌나**? | 4 |
| 4 | 출력을 **코드가 꺼낼 수 있는 형식**으로 정했나? | 5 |
| 5 | 판단이 필요한 일이면 **근거 → 결론** 순서로 쓰게 했나? | 6 |
| 6 | 말투와 형식을 **예시**로 보여 줬나? | 7 |
| 7 | 모를 때 **"모른다"고 할 출구**를 줬나? | 8 |
| 8 | 긴 문서는 앞에, **질문과 당장 할 일은 뒤에** 뒀나? | 9 |
| 9 | 계산·최신 정보는 모델 대신 **도구와 데이터**로 줬나? | 8, 10 |
| 10 | 변수를 끼운 **최종 프롬프트를 직접 확인**했나? | 9 |

<br>

## 🧩 복잡한 프롬프트 템플릿 (9장)

```
[1. 작업 맥락]   너는 ○○ 앱의 ○○야. 목표는 ○○.            ← 앞쪽
[2. 톤]         친근하게, 짧게.
[3. 규칙]       ~하지 마 / 모르면 "모른다"고 해.            ← 출구 (8장)
[4. 예시]       <examples> 이상적인 답 2~3개 </examples>     ← 7장
[5. 입력 데이터] <document> ... </document>                 ← 4장, 긴 문서는 앞에
[6. 당장 할 일]  <question> ... </question> 에 답해 줘.      ← 뒤쪽
[7. 근거]       답하기 전에 관련 인용문을 <quotes>에 뽑아.    ← 6장, 8장
[8. 출력 형식]   결론은 <answer> 태그에.                     ← 5장, 뒤쪽
```

- 모든 요소가 항상 필요하진 않다. **일단 다 넣어서 동작시키고, 하나씩 빼면서** 다듬는다

<br>

## 🔁 Before / After

```diff
- 이 리뷰 긍정이야 부정이야?
+ 너는 영화 리뷰를 잘 읽는 사람이야.                         (3장 역할)
+ <review>{REVIEW}</review>                                   (4장 데이터 분리)
+ 먼저 긍정 논거와 부정 논거를 각각 짧게 쓰고,                 (6장 근거 먼저)
+ 판단이 어려우면 "판단 불가"라고 해.                          (8장 출구)
+ 최종 결론은 <answer>positive</answer> 또는
+ <answer>negative</answer> 형식으로만 써.                      (5장 출력 형식)
```

- 실제로 6장에서 질문만 줬을 땐 비꼬는 리뷰를 **긍정**으로 읽었고, 논거를 먼저 쓰게 하자 **부정**(반어법)으로 바로잡았다

<br>

## ⚠️ 튜토리얼(2024년)과 지금(2026년)의 차이

| 튜토리얼 | 지금 | 대신 이렇게 | 장 |
|---|---|---|:---:|
| `temperature=0` | 파라미터 삭제 (400 에러) | 일관성은 프롬프트로 | 1, 8 |
| `content[0].text` | 앞에 **thinking 블록**이 올 수 있음 | `type == "text"` 블록만 꺼내기 | 1 |
| prefill (assistant 앞부분 채우기) | 최신 모델 **미지원** | 출력 형식 지시, **Structured Outputs** | 5, 7 |
| `<scratchpad>`, `<brainstorm>`에 생각 쓰기 | 추론을 본문에 쓰라고 하면 **`reasoning_extraction` 거절** (HTTP 200, 과금) | "근거·인용문을 써", thinking 요약 보기 | 6 |
| XML로 흉내 내는 도구 호출 | 최신 모델에서 결과를 **지어냄** | 공식 **`tools`** 파라미터 | 10 |
| "실패 예시"들 | 모델이 좋아져서 **그냥 성공**하는 경우가 많음 | 그래도 원칙은 유효 | 2, 3, 8 |

> 모델이 바뀌면 같은 프롬프트의 효과도 바뀐다. 그래서 **프롬프트도 테스트 케이스를 두고 다시 돌려 봐야** 한다.

<br>

## 📱 앱에 넣을 때 (iOS 관점 종합)

| 하고 싶은 것 | 방법 | 장 |
|---|---|:---:|
| AI 성격과 말투 정하기 | 시스템 프롬프트에 역할·청중·규칙 + 답변 예시 | 3, 7 |
| 사용자 입력 안전하게 넣기 | 태그로 감싸서 **데이터로** 취급 (프롬프트 인젝션 대비) | 4 |
| 답을 `Codable`로 받기 | **Structured Outputs**로 JSON 스키마 고정 | 5 |
| 판정·분류 결과 쓰기 | 근거는 로그용, 결론은 `<answer>`나 JSON 필드 하나로 | 5, 6 |
| 틀린 정보 막기 | 사실·계산은 앱이 계산해서 넣고, 모델에겐 해석만 | 8 |
| 앱 기능 연결하기 | HealthKit 조회·알림 예약을 `tools`로. 실행은 앱 코드가 | 10 |
| 실패 처리 | `stop_reason`의 `refusal`, `max_tokens`를 따로 처리 | 6 |
| 비용 줄이기 | 길이 지정, `stop_sequences`, 고정 부분은 앞에 둬서 캐싱 | 2, 5, 9 |

### 🐢 터틀런 러닝 코치에 적용하면

```mermaid
flowchart LR
    U["사용자:<br/>내일 달려도 될까?"] --> M(("Claude"))
    M -- "tool_use" --> R["get_recent_runs(7)"]
    M -- "tool_use" --> W["get_weather(내일)"]
    R -- "tool_result" --> M
    W -- "tool_result" --> M
    M --> O["Structured Outputs<br/>{ summary, goodPoint, nextAction }"]
    O --> UI["앱 화면<br/>피드백 카드"]
```

- **시스템 프롬프트**: 러닝 코치 역할, 친근한 말투, "의학적 진단 금지 / 통증 언급 시 휴식 권유 / 데이터 부족하면 그렇다고 말하기"
- **데이터**: 거리·페이스·심박은 HealthKit에서 앱이 계산해서 `<recent_runs>`에
- **출력**: `RunFeedback` 구조체와 같은 JSON 스키마로 받아 바로 디코딩

<br>

## 📝 노트 형식

챕터마다 아래 순서로 정리한다.

1. **핵심 개념**
2. **Before / After 프롬프트**
3. **연습문제에서 배운 점**
4. **iOS · 앱에 적용한다면**

<br>

## ➡️ 다음 강의

프롬프트 하나를 잘 쓰는 법(🔵 프롬프트 층)을 배웠다. 10장에서 본 "도구 호출 → 결과 → 다시 판단"을 반복하는 구조가 다음 층이다.
→ [강의 추천](../Courses.md)의 ② **Agent Harness Engineering**
