# 👋 Hi, I'm Dongjin Ji

### AI Engineer · AI Researcher · AI Instructor

> ## Learn Fast. Build Faster. Teach Clearly.

**아이디어를 빠르게 현실로 만들고, 복잡한 기술을 쉽게 전달합니다.**

안녕하세요. AI 연구원이자 기업 AI 강사로 활동하고 있는 지동진입니다.

요구사항을 듣고 해결해야 할 문제를 구체화한 뒤, 생성형 AI와 다양한 기술을 활용해 빠르게 결과물을 만들어내는 데 강점이 있습니다.

새로운 기술을 배우고 직접 실험하는 과정을 즐깁니다. 서로 다른 분야의 기술을 접목해 문제를 해결하고, 배운 내용을 다른 사람이 이해하기 쉽게 전달하는 것을 좋아합니다.

현재는 기업의 AI 도입과 실무 활용을 위한 교육을 진행하며, 비즈니스 요구사항에 맞는 AI 솔루션을 직접 설계하고 개발하고 있습니다.

[📄 Portfolio](https://www.notion.so/Hi-I-m-JI-Dong-jin-1c52fbf75fd380a2af89c20eb0c08929) · [✍️ Tech Blog](https://velog.io/@hambur1203/posts) · [📧 Contact](mailto:hambur1203@gmail.com)

---

## ⚡ What I Do

### 🚀 Build — 아이디어를 빠르게 구현합니다.

- 추상적인 요구사항을 구체적인 기능과 개발 과제로 정의합니다.
- 생성형 AI와 AI 코딩 에이전트를 적극 활용해 개발 생산성을 높입니다.
- 빠르게 프로토타입을 제작하고 피드백을 반영하며 완성도를 높입니다.
- AI 모델, 데이터 파이프라인, 웹 서비스, 배포 환경까지 직접 구축합니다.

### 📚 Learn — 새로운 기술을 배우고 실험합니다.

- AI 논문과 기술 문서를 읽으며 새로운 기술의 원리를 탐구합니다.
- 직접 구현하고 실험하며 기술의 가능성과 한계를 파악합니다.
- 다양한 분야에서 배운 지식을 연결해 새로운 문제에 적용합니다.

### 🧑‍🏫 Teach — 복잡한 기술을 쉽게 전달합니다.

- 상대방의 배경지식과 업무 환경에 맞춰 기술을 설명합니다.
- 실제 업무에서 마주하는 문제를 중심으로 교육과 실습을 설계합니다.
- 학습자가 스스로 기술을 활용해 문제를 해결할 수 있도록 돕습니다.

---

## 🔥 Currently Building

관심 있는 기술을 직접 공부하고, 실험하고, 실제로 사용할 수 있는 서비스로 발전시키고 있습니다.

### 🎮 [Game Cat](https://github.com/Dongjin-1203/game_cat)

![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat-square)
![RL](https://img.shields.io/badge/Research-Reinforcement_Learning-blue?style=flat-square)

**강화학습으로 직접 학습시킨 AI와 대결할 수 있는 웹 게임 플랫폼**

강화학습을 공부하면서 배운 이론을 직접 구현하고, 학습 결과를 누구나 경험할 수 있는 서비스로 만들기 위해 시작한 프로젝트입니다.

첫 번째 게임인 **Volley Cat**을 통해 게임 환경 설계부터 AI 모델 학습, 성능 평가, 웹 서비스 연동까지 전 과정을 구현하고 있습니다.

#### 🧠 Reinforcement Learning

- Gymnasium 기반 강화학습 환경 구축
- Double DQN 기반 게임 AI 학습
- 규칙 기반 상대에서 Self-Play로 확장하는 단계별 학습
- Elo Rating 기반 모델 성능 평가
- MLflow 기반 실험 추적 및 모델 관리

#### 🕹️ Game Engineering

- Python과 TypeScript 기반 게임 물리 엔진 구현
- 학습 환경과 웹 플레이 환경 간 프레임 단위 동작 일치 검증
- 브라우저 환경에서 AI 모델 직접 추론
- AI 상대 난이도 4단계 구현

#### Progress

- [x] 게임 코어 및 물리 엔진 구현
- [x] 강화학습 환경 구축
- [x] AI 모델 학습 및 평가
- [x] 웹 게임 및 AI 대전 기능 구현
- [ ] 웹 서비스 배포

`Python` `PyTorch` `Gymnasium` `Stable-Baselines3` `MLflow` `TypeScript` `Next.js`

[Repository](https://github.com/Dongjin-1203/game_cat) · [Development History](https://github.com/Dongjin-1203/game_cat/pull/1)

---

### 💻 [CodeSoket](https://github.com/Dongjin-1203/codesoket)

![Status](https://img.shields.io/badge/Status-Research_%26_Design-orange?style=flat-square)
![Agent](https://img.shields.io/badge/Research-Coding_Agent-blue?style=flat-square)

**다양한 LLM API와 연결하고 원하는 서비스에 내장할 수 있는 코딩 에이전트**

평소 개발에 활용하는 AI 코딩 에이전트가 내부적으로 어떻게 동작하는지 궁금해 리버스 엔지니어링을 공부하며 시작한 프로젝트입니다.

OpenCode의 구조를 분석하고, 이를 기반으로 사용자가 원하는 모델과 개발 환경에 맞게 확장할 수 있는 코딩 에이전트를 설계하고 있습니다.

#### 🔍 Research

- 리버스 엔지니어링을 통한 코딩 에이전트 동작 원리 분석
- 오픈소스 코딩 에이전트 아키텍처 연구
- LLM Provider 등록 및 API 연동 구조 분석

#### 🎯 Goals

- 다양한 LLM API를 지원하는 범용 인터페이스
- 사용자 정의 LLM Provider 등록 기능
- 개발 환경에 맞는 에이전트 커스터마이징
- 외부 서비스에 내장 가능한 코딩 에이전트 구현

`Reverse Engineering` `Coding Agent` `LLM API` `OpenCode`

---

## 🚀 Recent Projects

### 📊 [AI Data Analysis Chatbot](https://github.com/Dongjin-1203/data-analysis-chatbot)

**자연어로 데이터를 분석하고, 예측하고, 관련 매뉴얼까지 탐색하는 AI Agent**

사용자가 CSV 데이터를 업로드하고 자연어로 요청하면 필요한 데이터 분석 작업을 수행하는 챗봇입니다.

생성형 AI를 개발 과정에 적극 활용해 기본적인 챗봇부터 코드 실행, 머신러닝 모델 연동, RAG까지 단계적으로 기능을 확장했습니다.

| Stage | Implementation |
|---|---|
| **01. Chatbot** | OpenAI SDK 기반 대화형 데이터 분석 인터페이스 |
| **02. AI Agent** | LangChain 기반 데이터 조회 및 Python 코드 실행 |
| **03. ML & RAG** | 반도체 공정 불량 예측 모델 및 점검 매뉴얼 검색 |

`Python` `FastAPI` `LangChain` `OpenAI` `PyTorch` `Pandas` `RAG`

[Repository](https://github.com/Dongjin-1203/data-analysis-chatbot) · [Development History](https://github.com/Dongjin-1203/data-analysis-chatbot/pull/1)

---

### 🧠 [AI Agent Skills](https://github.com/Dongjin-1203/my-skills)

**반복되는 업무 경험을 AI Agent가 활용할 수 있는 Skill로 구현하다**

기업 교육을 준비하면서 반복적으로 수행하는 업무를 분석하고, 그 과정에서 쌓은 경험과 작업 방식을 재사용 가능한 Agent Skills로 구현했습니다.

교육 기획부터 자료 조사, 교안 제작, 검수까지 각각의 작업에 맞는 역할과 절차를 설계했습니다.

| Agent Skill | Description |
|---|---|
| `curriculum-to-lesson` | 커리큘럼 분석, 시간표 구성 및 자료 조사 |
| `edu-create` | 강의 교안 및 실습자료 제작 |
| `education-prep` | 기존 교육자료 분석 및 강의 준비 |
| `education-review` | 교육자료 독립 검수 및 개선안 도출 |

`Agent Skills` `Claude Code` `Codex` `Prompt Engineering` `Workflow Automation`

---

### ✈️ [Trip Plan Agent](https://github.com/Dongjin-1203/trip-plan-agent)

**사용자의 요구사항을 파악하고 여행 계획을 수립하는 AI Agent**

사용자와의 대화를 통해 여행에 필요한 조건을 수집하고, 다양한 외부 정보를 조합해 맞춤형 여행 계획을 생성하는 서비스입니다.

- 대화 기반 사용자 요구사항 수집 및 검증
- 역할별 서브에이전트 설계
- 숙소, 날씨, 관광지 정보 연동
- 웹 검색을 활용한 장소 정보 탐색
- 사용자 확인을 거친 여행 계획 생성

`Python` `AI Agent` `Tool Calling` `Web Search` `External API`

---

## 💼 Selected Professional Projects

### 🏦 [중진공 AI 정책자금 내비게이터](https://github.com/Dongjin-1203/policy-fund-navigator)

**Development Lead**

중소기업의 정책자금 탐색과 정보 접근을 지원하는 AI 서비스

- 서비스 전체 아키텍처 설계
- 데이터 수집 및 처리 파이프라인 설계
- CI/CD 구축 및 배포 환경 구성

`Python` `LangChain` `LangGraph` `Airflow` `MLflow` `Docker` `AWS`

### 👕 [AdGen AI](https://github.com/Dongjin-1203/AdGen_AI_product)

**LLM & Multimodal AI Engineer**

의류 소매업자를 위한 멀티모달 AI 기반 광고 자동 생성 서비스

- 의류 이미지 분석을 위한 VLM 학습 시스템 개발
- 광고 이미지 및 카피 생성을 위한 AI 파이프라인 설계
- 생성형 AI 모델별 성능 및 응답속도 비교 실험

`Python` `LangGraph` `Gemini` `OpenAI` `FastAPI` `Docker` `GCP`

### 📑 [RFPilot](https://github.com/Dongjin-1203/Codeit-AI-1team-LLM-project)

**Project Manager & Development Lead**

공공입찰 제안요청서 분석 및 질의응답을 위한 RAG 서비스

- RAG 파이프라인 설계 및 구현
- BM25와 Vector Search를 결합한 하이브리드 검색
- Cross-Encoder 기반 Reranking 및 검색 성능 비교 실험

`Python` `LangChain` `ChromaDB` `Hugging Face` `RAGAS` `LangSmith`

### 🪖 Military AI & Software Projects

군 복무 중 직접 경험한 업무 문제를 해결하기 위해 머신러닝 및 소프트웨어 개발 프로젝트에 참여했습니다.

| Project | Role | Contribution |
|---|---|---|
| 탄약 수불 일정 스케줄링 모델 | Data Scientist | 데이터 파이프라인 설계 및 일정 예측 모델 개발 |
| 탄약고 저장 최적화 모델 | Data Scientist | 데이터 분석 및 모델 개발 지원 |
| [부대 상벌점 관리 시스템](https://github.com/Dongjin-1203/9AD-MAIN) | Full Stack Developer | 서비스 기획, 개발, 배포 및 유지보수 |

---

## 🧑‍🏫 Teaching Experience

### Making AI Accessible & Practical

**어려운 기술을 쉽게 이해하고, 자신의 업무에 직접 활용할 수 있도록 교육합니다.**

기업의 업무 환경과 교육 대상자의 기술 수준을 고려해 교육 과정을 설계합니다.

생성형 AI의 기본적인 활용법부터 데이터 분석, 업무 자동화, AI Agent 개발까지 실제 업무에서 마주하는 문제를 중심으로 실습형 교육을 진행하고 있습니다.

### 📚 Training Areas

| 교육 분야 | 주요 교육 내용 |
|---|---|
| **Generative AI** | ChatGPT, Claude, Gemini, 사내 생성형 AI 활용 |
| **AI Engineering** | LLM API, LangChain, RAG, AI Agent, MCP |
| **AI-Assisted Development** | 바이브 코딩, AI 코딩 에이전트, 웹 서비스 개발 |
| **Data Analytics** | Python, Pandas, Spotfire, 데이터 분석 및 시각화 |
| **Workflow Automation** | n8n, Google Apps Script, 업무 프로세스 자동화 |
| **Multimodal AI** | 이미지 분석 및 생성형 AI 콘텐츠 제작 |
| **AI Leadership** | 기업 AX 전략 및 조직 내 AI 도입 |
| **Domain-Specific AI** | 제조, 품질, 금융, 회계, 마케팅, 디자인 직무 특화 교육 |

### 🏢 Selected Training Experience

- **삼성전자** — AI·데이터 분석 및 사내 AI 도구 활용 교육
- **KG 가족사** — 개발 직군 AI 활용 교육
- **BNK투자증권** — 직무 특화 AI Agent 활용 및 바이브 코딩 교육
- **기아** — AX PM 역량평가 및 AI Agent 활용 교육

### 👥 Audience

- 기업 비개발 실무자 및 관리자
- 소프트웨어 개발자
- 기업 임원진
- 고등학생 및 대학생

[📄 Portfolio & Experience](https://www.notion.so/Hi-I-m-JI-Dong-jin-1c52fbf75fd380a2af89c20eb0c08929)

---

## 🛠️ Tech Stack

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

### AI & Machine Learning

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

### LLM & AI Agent

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=flat-square&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

### Data Engineering & MLOps

![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

### Backend & Frontend

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)

### Cloud & Infrastructure

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### AI Development Tools

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-121212?style=flat-square&logo=openai&logoColor=white)
![OpenCode](https://img.shields.io/badge/OpenCode-181818?style=flat-square)

---

## 💼 Experience & Education

| Period | Organization | Description |
|---|---|---|
| 2026.03 ~ Present | 콥스랩 | AI 연구원 · 기업 AI 강사 · AI 솔루션 개발 |
| 2025.07 ~ 2026.01 | 코드잇 스프린트 | AI 엔지니어 과정 수료 |
| 2022.03 ~ 2025.06 | 대한민국 육군 | 장교 복무 · 교관 · 머신러닝 프로젝트 참여 |
| 2017.03 ~ 2022.02 | 인천대학교 | 물리학과 전공 · 전자공학과 부전공 |

## 🏆 Awards & Certifications

| Year | Achievement | Organization |
|---|---|---|
| 2025 | 🥉 육군 데이터 한마당 경진대회 노력상 | 육군 탄약지원사령부 |
| 2024 | ADsP | 한국데이터산업진흥원 |
| 2021 | 🏆 물리학 연구 프로젝트 최우수상 | 인천대학교 자연과학대학 |

---

## 🔬 Currently Learning

새로운 기술을 공부하고, 배운 내용을 직접 구현하며 이해의 깊이를 넓혀가고 있습니다.

| Research Area | Interests |
|---|---|
| **Reinforcement Learning** | DQN, Self-Play, Game AI |
| **Reverse Engineering** | 기존 소프트웨어 동작 원리 및 아키텍처 분석 |
| **Agentic AI** | AI Agent, Multi-Agent Systems, Agent Orchestration |
| **AI-Assisted Development** | Coding Agent, Agent Skills, 개발 워크플로우 자동화 |
| **Multimodal AI** | Vision Language Model, 이미지 생성 |
| **LLM Training** | Fine-tuning, PEFT, 모델 최적화 |

## ✍️ Learning & Sharing

새롭게 배운 기술과 논문, 프로젝트를 진행하며 마주한 문제와 해결 과정을 기록합니다.

- [📚 Velog — 기술 블로그](https://velog.io/@hambur1203/posts)
- [💻 Code Snippets — 재사용 가능한 코드 기록](https://github.com/Dongjin-1203/code-snippet)
- [📖 Development Study — 개발 학습 기록](https://github.com/Dongjin-1203/develop-study)
- [🧠 Agent Skills — AI 활용 경험 공유](https://github.com/Dongjin-1203/my-skills)

---

## 📊 GitHub Activity

![GitHub Profile Summary](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Dongjin-1203&theme=github_dark)

---

<div align="center">

### Learn Fast. Build Faster. Teach Clearly.

**배우는 것을 즐기고, 아이디어를 구현하며, 배운 것을 나눕니다.**

</div>