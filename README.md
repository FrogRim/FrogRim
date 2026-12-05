# FrogRim / 이강림

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/light.svg">
    <img src="assets/light.svg" alt="FrogRim - Build agents. Close with evidence." width="760">
  </picture>
</p>

평가·품질에 강한 AI 에이전트 엔지니어입니다. 에이전트를 만들고, 그 결과가 맞는지·어디까지 믿을 수 있는지를 루브릭·테스트·증거로 닫습니다.

## AI Workflow Telemetry

<p align="center">
  <img width="760" src="https://raw.githubusercontent.com/FrogRim/FrogRim/main/cards/ai-usage-combo.svg" alt="AI coding usage telemetry" />
</p>

Local AI coding logs are summarized with `ccusage` and committed as SVG cards. I treat this as workflow telemetry, not a skill claim: the important part is still whether the output is framed, tested, reviewed, and documented.

<p align="center">
  <a href="https://frogrim.github.io/">
    <img src="https://img.shields.io/badge/OPEN_FULL_PORTFOLIO-frogrim.github.io-00E5FF?style=for-the-badge&logo=githubpages&logoColor=white&labelColor=0B1017" alt="Open full portfolio: frogrim.github.io" />
  </a>
</p>

```txt
role      = AI agent engineer, strong in evaluation and quality
base      = 동아대학교 AI학과 (2026.08 졸업) · Outlier AI Evaluator (2026.06~)
method    = build the agent -> set criteria -> verify failure and completion -> document limits
portfolio = https://frogrim.github.io/
```

## How To Read My Work

| Lens | Read first | What I prove |
| --- | --- | --- |
| AI Agent Evaluation / QA | HaltTrace + Signature Harness -> LLM-First Robot Control (졸업논문) | 완료 판정, benchmark / regression, baseline 비교, 실패 유형 분류, 루브릭 평가(Outlier) |
| AI Agent Engineer | HaltTrace + Signature Harness -> LinguaCall | agent hook·CLI·harness 구현, Realtime 런타임, API/worker 분리 |
| FDE / AX | LinguaCall -> Robot Data Forge | 제품 흐름 구현·배포, 데이터 계층과 주장 범위 문서화 |

## Featured Proof Matrix

| Repository | Problem I framed | Decision I made | Verification |
| --- | --- | --- | --- |
| [HaltTrace](https://github.com/FrogRim/halttrace) (2026.05) | 코딩 에이전트가 멈춘 뒤 실패 맥락이 흩어지는 문제 | 제어 흐름을 바꾸지 않는 observer-only 덤프, explain / handoff / doctor 진단 | npm test 31/31, no retry/network/provider dependency |
| [Signature Harness](https://github.com/FrogRim/signature-harness) (2026.05) | 에이전트의 '완료' 선언을 증거 없이 믿게 되는 문제 | 완료 판정을 자기 선언과 분리, evidence·Oracle 검증과 benchmark / regression 게이트, fail-closed | benchmark 23 / regression 5 (과제 수, 기본 3 trials) |
| [LLM-First Robot Control](https://github.com/FrogRim/LLM-First-Robot-Control) (졸업논문, 2025.09–2026.02) | 자유 텍스트 출력은 맞는지 기계적으로 확인하기 어려운 문제 | 출력을 JSON control contract로 제한, 규칙 기반·RL baseline과 비교, 실패를 과도한 보수성·재질 중의성으로 분류 | task success 5/9 vs RL 4/9, rule 3/9 (quick test, sim disabled), valid JSON 30/30 (base and fine-tuned) |
| [Robot Data Forge](https://github.com/FrogRim/RobotDataForge) (2026.05) | 원시 로봇 궤적만으로 학습에 쓸 수 있는지 판단할 수 없는 문제 | 과제 단위 검증, trust record·Proof Package, Isaac held-out 큐레이션 전후 비교 | held-out 50 rollouts: 5/50 -> 40/50, uplift 0.70, 범위 밖 명시: real robot, HMD/OpenXR, 배포 가능한 policy |
| [LinguaCall](https://github.com/FrogRim/LinguaCall) (2026.03–04) | 브라우저 음성 입력부터 배포까지 한 제품 흐름으로 닫는 문제 | OpenAI Realtime·WebRTC, API/worker 분리, Docker·VPS 배포, latency와 비용을 scope 기준으로 조정 | 브라우저 음성 왕복, Realtime client secret/SDP 흐름, Docker Compose 배포 |
| Cairn (개인 프로젝트, 2026.07~) | 비개발자가 한 AI의 피드백을 다음 AI에 매번 다시 설명해야 하는 문제 | 피드백을 다음 실행에 넘기고, 다음 결과에 반영됐는지 확인 | 예비창업 단계(사업자등록 전), OverEdge 1기 기간에 시작. 공개 저장소·성과 수치 없음 |

## What I Optimize For

| Principle | What it means in my projects |
| --- | --- |
| Build, then judge against criteria | 에이전트를 만들되, 결과는 미리 정한 루브릭·테스트·evidence로 직접 판정합니다. |
| Separate failure capture from verdict | 실패를 남기는 도구와 완료를 판정하는 도구를 분리합니다. |
| Evidence over claims | "검증했다"는 말 대신 실행 명령, 수치와 표본 크기, 실패 유형, known limit을 남깁니다. |
| Say what is out of scope | 주장할 수 없는 범위(real robot, 배포 policy, host-level E2E 등)를 README에 적습니다. |

## Stack By Problem Class

![TypeScript](https://img.shields.io/badge/TypeScript-0b1017?style=flat-square&logo=typescript&logoColor=00E5FF)
![Python](https://img.shields.io/badge/Python-0b1017?style=flat-square&logo=python&logoColor=00FF88)
![Node.js](https://img.shields.io/badge/Node.js-0b1017?style=flat-square&logo=nodedotjs&logoColor=00FF88)
![React](https://img.shields.io/badge/React-0b1017?style=flat-square&logo=react&logoColor=00E5FF)
![FastAPI](https://img.shields.io/badge/FastAPI-0b1017?style=flat-square&logo=fastapi&logoColor=00FF88)
![OpenAI](https://img.shields.io/badge/OpenAI_Realtime-0b1017?style=flat-square&logo=openai&logoColor=00FF88)
![Docker](https://img.shields.io/badge/Docker-0b1017?style=flat-square&logo=docker&logoColor=00E5FF)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0b1017?style=flat-square&logo=postgresql&logoColor=00E5FF)

## Contact

- Full portfolio: https://frogrim.github.io/
- Email: kangrim1025@gmail.com
