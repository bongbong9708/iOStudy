# AI 엔지니어링 강의 추천

> [AI 엔지니어링의 5개 층](AI_Engineering_Layers.md)을 **안쪽부터** 배우기 위한 강의 모음.
> 무료 강의 위주로 고르고, 유료 강의는 참고용으로 둔다. (2026년 12월 기준)

<br>

## 🗺️ 수강 순서

```mermaid
flowchart LR
    A["① Anthropic<br/>Prompt Engineering<br/>Tutorial"] --> B["② Agent Harness<br/>Engineering"]
    B --> C["③ Claude Code:<br/>A Highly Agentic<br/>Coding Assistant"]
    C --> D["④ Loop Engineering<br/>with LangChain<br/>Deep Agents"]

    style A fill:#EFF6FF,stroke:#3B82F6
    style B fill:#FFFBEB,stroke:#F59E0B
    style C fill:#FFFBEB,stroke:#F59E0B
    style D fill:#ECFDF5,stroke:#10B981
```

| 순서 | 강의 | 층 | 제공 | 분량 | 비용 |
|:---:|---|---|---|---|---|
| ① | [Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | 🔵 프롬프트 (+ 컨텍스트 기초) | Anthropic | 노트북 실습 | 무료 |
| ② | [Agent Harness Engineering](https://www.deeplearning.ai/short-courses/agent-harness-engineering/) | 🟡 하네스 (개념) | DeepLearning.AI | 약 1시간 | 무료* |
| ③ | [Claude Code: A Highly Agentic Coding Assistant](https://learn.deeplearning.ai/courses/claude-code-a-highly-agentic-coding-assistant) | 🟡 하네스 (실전) | DeepLearning.AI × Anthropic | 1시간 50분 | 무료* |
| ④ | [Loop Engineering with LangChain Deep Agents](https://learn.deeplearning.ai/courses/loop-engineering-with-langchain-deep-agents/lesson/a4v41v/overview-of-loop-engineering) | 🟢 루프 | DeepLearning.AI | 짧은 강의 | 무료* |

\* DeepLearning.AI 강의 일부는 "베타 기간 한정 무료"로 안내되어 있다. 등록 전에 확인할 것.

<br>

## 📚 강의별 한 줄 소개

**① Prompt Engineering Interactive Tutorial**
주피터 노트북으로 직접 프롬프트를 고쳐 보며 배운다. 역할 지정, 예시, 단계별 사고, 출력 형식 등 기초를 잡는다.

**② Agent Harness Engineering**
2026년 12월에 나온 입문 강의 (Andrew Ng). 모델을 감싸는 하네스가 무엇이고 어떻게 만드는지 개념을 잡는다.

**③ Claude Code: A Highly Agentic Coding Assistant**
실제 하네스인 Claude Code로 코드베이스 이해, 기능 추가, 테스트, 디버깅, 리팩터링을 해 본다.

**④ Loop Engineering with LangChain Deep Agents**
에이전트 루프, 검증 루프, 이벤트 기반 루프를 다룬다. 종료 조건을 설계하는 법을 배운다.

<br>

## ➕ 함께 보면 좋은 무료 자료

| 자료 | 내용 |
|---|---|
| [Anthropic Academy](https://anthropic.skilljar.com/) | Claude API, MCP, Claude Code 무료 강의 |
| [Codecademy – Agentic AI in Claude](https://www.codecademy.com/learn/agentic-ai-in-claude) | Claude Code, Agent SDK |
| [DataCamp – Claude Code 101](https://www.datacamp.com/courses/claude-code-101) | 약 3시간 입문 강의 |
| [IBM – What is loop engineering?](https://www.ibm.com/think/topics/loop-engineering) | 루프 엔지니어링 개념 글 |
| [arXiv – Loop Engineering](https://arxiv.org/pdf/2608.21884) | 루프 엔지니어링 논문 |

<br>

## 💰 유료 강의 (참고)

주로 하네스 엔지니어링을 더 깊게 다룬다.

| 강의 | 특징 |
|---|---|
| [Educative – Harness Engineering](https://www.educative.io/courses/harness-engineering) | 신뢰성 중심: 세션 간 상태 유지, 검증으로 완료 판정 |
| [Udemy – Harness Engineering Masterclass](https://www.udemy.com/course/harness-engineering-masterclass-ai-coding-agents/) | Claude Code, Codex, Gemini CLI, MCP, 멀티 에이전트 |
| [Frontend Masters – Agent Harness](https://frontendmasters.com/courses/agent-harness/) | TypeScript로 하네스 직접 구현 (Node 경험 필요) |
| [Coursera (AWS) – Build AI Agents](https://www.coursera.org/learn/build-ai-agents) | Strands Agents 실습 (청강 시 무료일 수 있음) |
| [O'Reilly Live – Harness Engineering for AI Agents](https://www.oreilly.com/live-events/harness-engineering-for-ai-agents/0642572381264/) | 실시간 강의, 프로덕션 인프라 중심 |
