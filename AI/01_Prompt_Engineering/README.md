# ① Prompt Engineering Interactive Tutorial

> [AI 엔지니어링의 5개 층](../AI_Engineering_Layers.md) 중 가장 안쪽인 🔵 **프롬프트** 층을 배운다.
> 강의: [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) · 무료 · 주피터 노트북 실습

📘 **[한눈에 보기 (Summary)](Summary.md)**: 10개 장 요약, 체크리스트, 프롬프트 템플릿, 앱 적용 정리

<br>

## 📋 챕터

| 챕터 | 주제 | 정리 |
|:---:|---|:---:|
| 1 | [Basic Prompt Structure: 기본 프롬프트 구조](01_Basic_Prompt_Structure.md) | ✅ |
| 2 | [Being Clear and Direct: 명확하고 직접적으로 쓰기](02_Being_Clear_and_Direct.md) | ✅ |
| 3 | [Role Prompting: 역할 부여](03_Role_Prompting.md) | ✅ |
| 4 | [Separating Data and Instructions: 데이터와 지시 분리](04_Separating_Data_and_Instructions.md) | ✅ |
| 5 | [Formatting Output: 출력 형식 지정, 응답 앞부분 미리 채우기](05_Formatting_Output.md) | ✅ |
| 6 | [Thinking Step by Step: 단계별로 생각하게 하기](06_Thinking_Step_by_Step.md) | ✅ |
| 7 | [Few-Shot Prompting: 예시 보여 주기](07_Few_Shot_Prompting.md) | ✅ |
| 8 | [Avoiding Hallucinations: 환각 줄이기](08_Avoiding_Hallucinations.md) | ✅ |
| 9 | [Complex Prompts: 복잡한 프롬프트 처음부터 짜기](09_Complex_Prompts.md) | ✅ |
| 10 | [Appendix: 프롬프트 체이닝, 도구 사용, 검색](10_Appendix.md) | ✅ |

<br>

## ⚠️ 2026년에 직접 돌려 보니 달라진 점

튜토리얼은 2024년(Claude 3) 기준이라 `claude-haiku-5-5`로는 그대로 돌아가지 않았다.

| 튜토리얼 | 2026년 12월 | 장 |
|---|---|:---:|
| `temperature=0` | 파라미터 삭제. 일관성은 프롬프트로 | 1, 8 |
| `content[0].text` | 답 앞에 **thinking 블록**이 올 수 있음 → `type == "text"` 블록만 꺼내기 | 1 |
| prefill (assistant 앞부분 채우기) | 최신 모델은 **미지원** → 출력 형식 지시, **Structured Outputs** | 5, 7 |
| `<scratchpad>`, `<brainstorm>`에 생각 쓰기 | 모델이 스스로 생각함. 추론을 본문에 쓰라고 하면 **`reasoning_extraction` 거절** → "근거/인용문을 써"로 | 6 |
| XML로 흉내 내는 도구 호출 | 공식 **`tools` 파라미터** + `tool_use` 블록 | 10 |
| Claude 3 Haiku / Sonnet | 서비스 종료 | - |

> 모델이 좋아져서 튜토리얼의 "실패 예시"가 지금은 성공하는 경우도 많았다. 그래도 **명확하게, 태그로 나누고, 근거를 먼저, 형식을 정해서** 쓰는 원칙은 그대로다.

<br>

## 📝 노트 형식

챕터마다 아래 순서로 정리한다.

1. **핵심 개념**
2. **Before / After 프롬프트**
3. **연습문제에서 배운 점**
4. **iOS · 앱에 적용한다면**
