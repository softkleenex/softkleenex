# Sangjae Lee | AI/ML Engineer

현업이 손으로 하던 확인 업무를 AI 에이전트로 옮기고, 그 결과가 맞는지 데이터로 다시 재는 일을 합니다.  
경북대학교 글로벌소프트웨어융합전공(부전공 인공지능), 2027.02 졸업예정. 카카오테크 캠퍼스 4기 Agentic AI 서비스 개발 수료.

<p align="left">
  <a href="https://github.com/softkleenex"><img src="https://img.shields.io/badge/GitHub-softkleenex-181717?style=flat-square&logo=github&logoColor=white"/></a>
  <a href="https://kaggle.com/softkleenex"><img src="https://img.shields.io/badge/Kaggle-softkleenex-20BEFF?style=flat-square&logo=kaggle&logoColor=white"/></a>
  <a href="https://solved.ac/softkleenex"><img src="https://img.shields.io/badge/Solved.ac-Gold-dfb119?style=flat-square"/></a>
  <a href="https://softkleenex.github.io/"><img src="https://img.shields.io/badge/Blog-Softkleenex%20Archive-111111?style=flat-square&logo=githubpages&logoColor=white"/></a>
</p>

---

## Recent (2026 하반기)

| Project | 한 일 | Link |
|---|---|---|
| 선한레이더 (카카오테크 캠퍼스 4기, 6인 팀 팀장) | 결식아동 지원 가게 명단을 AI가 조사하고 LTE 모뎀으로 실제 전화해 확인. 본인은 Spring Boot 백엔드의 확인 전화 연동과 Flyway 도입, 경산시 명단 232건 공공 자료 대조(자동 판정 폐업 52건 → 8건)와 38곳 전화 확인 | [회고](https://softkleenex.github.io/posts/2026-kakao-tech-campus-retrospective/) (저장소 비공개) |
| 문서 파싱 API 독립 검증 | 공개 벤치마크 200쪽 × 7개 서비스 출력을 공식 평가기로 재채점해 리더보드 재현, 놓친 표·오검출·95% 신뢰구간 추가 측정, 한국어 30쪽 직접 제작 | [Kaggle](https://www.kaggle.com/code/softkleenex/upstage-dp-bench-independent-audit) · [한국어](https://www.kaggle.com/code/softkleenex/korean-docparse-check) |
| OOD 성능 예측 감사 연구 (개인) | 라벨 없는 OOD 성능 예측 점수가 모델 선택에 쓸 만한지 사전등록 실험으로 감사, TMLR 투고·심사 중 | [ood-performance-predictors-audit-public](https://github.com/softkleenex/ood-performance-predictors-audit-public) |
| ElasticMLA (개인) | MLA KV 캐시를 토큰별로 줄일 수 있는지 30M~250M 모델 직접 학습으로 측정, 부정적 결과까지 기록 | [elasticmla](https://github.com/softkleenex/elasticmla) |
| 카카오톡 LLM 상담 에이전트 | 1초 웹훅 제한을 즉시 응답 + 콜백 구조로 해결(최대 13ms), 대회 심사 33시간 무중단 운영 | [kakao-bot-llm-agent](https://github.com/softkleenex/kakao-bot-llm-agent) |
| open-primeagent | 코딩 에이전트용 MCP 서버, PyPI 배포, 불리한 벤치마크까지 공개 | [open-primeagent](https://github.com/softkleenex/open-primeagent) |
| claude-lb | Claude 구독·API 키를 묶어 쓰는 셀프호스팅 게이트웨이 | [claude-lb](https://github.com/softkleenex/claude-lb) |
| soem-qnx | EtherCAT 마스터(SOEM)를 QNX 8.0에 포팅, QEMU용 가상 세그먼트 | [soem-qnx](https://github.com/softkleenex/soem-qnx) |

---

## Blog

AI 대회 회고와 생성형 디자인 제작기를 씁니다. 점수만 적으면 다음에 쓸 수 없어서,
무엇을 검증했고 어디서 틀렸는지를 같이 남깁니다.

**[softkleenex.github.io](https://softkleenex.github.io/)** · [글 목록](https://softkleenex.github.io/posts/) · [소개](https://softkleenex.github.io/about/) · [RSS](https://softkleenex.github.io/feed.xml)

### 회고 25편

| 회고 | 날짜 | 코드 |
|---|---|---|
| [문서 파싱 API 독립 검증](https://softkleenex.github.io/posts/2026-document-parse-independent-audit/) | 2026-11-24 | [Kaggle](https://www.kaggle.com/code/softkleenex/upstage-dp-bench-independent-audit) |
| [카카오테크캠퍼스 4기 회고](https://softkleenex.github.io/posts/2026-kakao-tech-campus-retrospective/) | 2026-11-20 | 비공개 |
| [AI_TOP_100 2026 온라인 예선 회고](https://softkleenex.github.io/posts/2026-ai-top-100-preliminary/) | 2026-11-04 | - |
| [국립국어원 AI말평 글쓰기 채점 능력 평가 회고](https://softkleenex.github.io/posts/korean-writing-assessment-2026/) | 2026-08-28 | - |
| [Global Quantum AI 회고](https://softkleenex.github.io/posts/2026-quantum-ai-competition/) | 2026-08-10 | [quantum-ai-competition-2026](https://github.com/softkleenex/quantum-ai-competition-2026) |
| [THE COLOR HOUSE 제작기](https://softkleenex.github.io/posts/2026-the-color-house/) | 2026-07-21 | [2026-bbia-aibb-color-house](https://github.com/softkleenex/2026-bbia-aibb-color-house) |
| [2026 NYPC 회고록](https://softkleenex.github.io/posts/2026-nypc-retrospective/) | 2026-07-20 | [2026_nypc](https://github.com/softkleenex/2026_nypc) |
| [Hull Tactical 시장 예측](https://softkleenex.github.io/posts/kaggle-hull-tactical-prediction/) | 2026-06-30 | [kaggle-hull-tactical-prediction](https://github.com/softkleenex/kaggle-hull-tactical-prediction) |
| [한화생명 공모전 LifeTwin AI](https://softkleenex.github.io/posts/hlftc/) | 2026-06-28 | [hlftc](https://github.com/softkleenex/hlftc) |
| [웹 미니게임 해커톤 회고](https://softkleenex.github.io/posts/dacon-webgamming/) | 2026-06-28 | [dacon-webgamming](https://github.com/softkleenex/dacon-webgamming) |
| [ETRI 휴먼 이해 대회 회고](https://softkleenex.github.io/posts/dacon-etri-human-understanding/) | 2026-06-26 | [dacon-etri-human-understanding](https://github.com/softkleenex/dacon-etri-human-understanding) |
| [모기 궤적 예측 대회 회고](https://softkleenex.github.io/posts/dacon-mosquito-trajectory-prediction/) | 2026-05-06 | [dacon-mosquito-trajectory-prediction](https://github.com/softkleenex/dacon-mosquito-trajectory-prediction) |
| [DACON 대회 시작 템플릿](https://softkleenex.github.io/posts/dacon-base/) | 2026-05-06 | [dacon-base](https://github.com/softkleenex/dacon-base) |
| [Stanford RNA 3D 예측](https://softkleenex.github.io/posts/kaggle-stanford-rna-3d-folding-2/) | 2026-05-04 | [kaggle-stanford-rna-3d-folding-2](https://github.com/softkleenex/kaggle-stanford-rna-3d-folding-2) |
| [Deep Past 아카드어 번역](https://softkleenex.github.io/posts/kaggle-dpc-tate/) | 2026-05-04 | [kaggle-dpc-tate](https://github.com/softkleenex/kaggle-dpc-tate) |
| [MedGemma 임상 RAG 번역](https://softkleenex.github.io/posts/kaggle-medgemma-clinical-rag-pipeline/) | 2026-02-21 | [kaggle-medgemma-clinical-rag-pipeline](https://github.com/softkleenex/kaggle-medgemma-clinical-rag-pipeline) |
| [Kaggle S6E2 심장질환 예측](https://softkleenex.github.io/posts/kaggle-heart-disease-prediction/) | 2026-02-13 | [kaggle-heart-disease-prediction](https://github.com/softkleenex/kaggle-heart-disease-prediction) |
| [HAI 2025 딥페이크 탐지 회고](https://softkleenex.github.io/posts/dacon-hai-2025/) | 2026-01-28 | [kaggle-hai-2025](https://github.com/softkleenex/kaggle-hai-2025) |
| [K리그 패스 좌표 예측 회고](https://softkleenex.github.io/posts/dacon-k-league-pass-prediction/) | 2026-01-18 | [dacon-k-league-pass-prediction](https://github.com/softkleenex/dacon-k-league-pass-prediction) |
| [MAI 유전체 모델 대회 회고](https://softkleenex.github.io/posts/dacon-mai-glm-2025/) | 2025-11-28 | [dacon-mai-glm-2025](https://github.com/softkleenex/dacon-mai-glm-2025) |
| [ARC Prize 2025 추상 추론](https://softkleenex.github.io/posts/kaggle-arc-prize-2025/) | 2025-11-17 | [kaggle-arc-prize-2025](https://github.com/softkleenex/kaggle-arc-prize-2025) |
| [Jigsaw ACRC 룰 위반 분류](https://softkleenex.github.io/posts/kaggle-jigsaw-acrc-portfolio/) | 2025-10-25 | [kaggle-jigsaw-acrc-portfolio](https://github.com/softkleenex/kaggle-jigsaw-acrc-portfolio) |
| [Toss CTR 예측 대회 회고](https://softkleenex.github.io/posts/dacon-toss-ctr-prediction/) | 2025-10-13 | [dacon-toss-ctr-prediction](https://github.com/softkleenex/dacon-toss-ctr-prediction) |
| [해운물류 센서 이상탐지 회고](https://softkleenex.github.io/posts/dacon-shipping-anomaly-detection/) | 2025-10-02 | [dacon-shipping-anomaly-detection](https://github.com/softkleenex/dacon-shipping-anomaly-detection) |
| [자동차 뉴스 분류 프롬프트 대회 회고](https://softkleenex.github.io/posts/dacon-car-news-classification/) | 2025-09-23 | [dacon-car-news-classification](https://github.com/softkleenex/dacon-car-news-classification) |

---
## Profile

- **AI Service Engineering**: LLM/RAG/Agent를 활용한 사용자-facing 서비스 구현
- **Evaluation-Driven Development**: 프롬프트 실험, 테스트셋 구성, 오분류/오답 패턴 분석
- **Data & ML Competitions**: DACON/Kaggle 기반 분류, 예측, 이상탐지, 과학 ML 실험
- **Backend & API**: FastAPI, REST API, Docker, cloud deployment, DB/API 연동
- **Product Prototyping**: 공모전/리빙랩 기반 문제 정의, MVP, 발표자료, 실서비스 흐름 정리
- **Collaboration**: SKT FLY AI, 해커톤, 학교 팀 프로젝트 기반 기획-개발 협업 경험

---

## Featured Projects

### LLM / RAG / Agent

| Project | Summary | Keywords |
|---|---|---|
| [AI Movie Finder](https://github.com/softkleenex/AImoviefinder) | 사용자의 모호한 영화 취향을 검색 조건으로 변환하고, IMDb 데이터와 웹 검색 결과를 함께 활용해 추천 근거를 제공하는 MCP 기반 영화 검색 에이전트 | MCP, GPT-4o-mini, Gemini, Tavily, Streamlit, GCP |
| [Weather Life MCP](https://github.com/softkleenex/weather-life-mcp) | 날씨, 대기질, 생활지수, 카카오맵 장소 검색을 MCP 도구로 연결한 생활형 AI 도구 서버 | FastMCP, REST API, Kakao Maps, Railway |
| [MedGemma Clinical RAG Pipeline](https://github.com/softkleenex/kaggle-medgemma-clinical-rag-pipeline) | 의료 문서를 검색해 의료진용 분석과 환자용 쉬운 설명을 분리하는 dual-agent RAG 파이프라인 | RAG, FAISS, MedGemma, SentenceTransformers |
| [DACON Car News Classification](https://github.com/softkleenex/dacon-car-news-classification) | GPT-4o-mini 프롬프트만으로 자동차 뉴스 여부를 분류하고, 프롬프트별 정확도와 오분류 패턴을 비교한 평가 프로젝트 | Prompt Engineering, Evaluation, Test Set |
| [SilverLink](https://github.com/softkleenex/silverlink-hackathon-2025) | 어르신의 음성/텍스트 입력을 바탕으로 복지 혜택을 추천하는 AI 복지 도우미. AI-conic 해커톤 최우수상 수상 | Gemini, Streamlit, STT/TTS, Validation |

### Product / Service Prototypes

| Project | Summary | Keywords |
|---|---|---|
| [MDGA / LivingLab 2026](https://github.com/softkleenex/livinglab_2026) | 농림/스마트팜 데이터를 결합해 합성 데이터와 AI 인사이트를 제공하는 리빙랩 프로젝트. 기획, MVP, 발표, 수료/선정 자료까지 정리 | FastAPI, React, PostgreSQL, Gemini, Product |
| [Barrier-Free AI Travel Orchestrator](https://github.com/softkleenex/tour_prompton) | 보행 약자를 위한 무장애 여행 코스 추천 프로토타입. 날씨 위험 감지, 무장애 API/RAG 검증, 멀티에이전트 오케스트레이션 설계 | LangGraph, RAG, OpenAPI, Multi-Agent |
| [Cloud-I (작심삼일 방지템 콘테스트 대상)](https://github.com/softkleenex/piix_contest_award) | 감정 회고 무드등 제품 콘셉트로 2026 작심삼일 방지템 만들기 콘테스트 대상(주식회사 프롬프트타운). 생성형 AI 이미지 반복 실험과 제품 설명 정리 | Generative AI, Product Design, Prompting |

### ML / Data / Backend

| Project | Summary | Keywords |
|---|---|---|
| [K-League Pass Coordinate Prediction](https://github.com/softkleenex/dacon-k-league-pass-prediction) | K리그 패스 도착 좌표 예측 대회 private leaderboard 121/1,782, 상위 6.8%. 좌표 변화량 예측과 pseudo-labeling 적용 | CatBoost, LightGBM, XGBoost, Validation |
| [Stanford RNA 3D Folding 2](https://github.com/softkleenex/kaggle-stanford-rna-3d-folding-2) | LLM agent 기반 autonomous MLOps 실험 루프로 Kaggle RNA 3D 구조 예측 대회 상위 48.2% 기록 | PyTorch, Kaggle API, LLM Agents |
| [AIMO Prize 3 Solver](https://github.com/softkleenex/kaggle-aimo-prize-3) | 수학 문제 풀이를 위한 tool-integrated reasoning 및 self-correction 기반 LLM solver | Qwen2.5-Math, TIR, Self-Correction |
| [Toss CTR Prediction](https://github.com/softkleenex/dacon-toss-ctr-prediction) | 광고 클릭률 예측을 위한 feature engineering 및 tree-based ensemble 실험 | CTR, LightGBM, XGBoost |
| [LLM Dashboard API](https://github.com/softkleenex/llm-dashboard-api) | LLM 서비스의 사용자, 프로젝트, 모델, 세션, 로그 관리를 위한 FastAPI 백엔드 | FastAPI, Oracle DB, Docker |

### Additional Case Studies

| Project | Summary | Keywords |
|---|---|---|
| [Genomic Variant Detection](https://github.com/softkleenex/dacon-mai-glm-2025) | 유전체 변이 민감도 예측 대회 상위 11.1%. DNA sequence embedding과 contrastive learning 실험 | PyTorch, Genomics, Embedding |
| [Shipping Anomaly Detection](https://github.com/softkleenex/dacon-shipping-anomaly-detection) | 해운물류 센서 이상신호 분류 대회 상위 24.9%. 52개 센서에서 통계/상호작용/클러스터링 피처 구성 | Anomaly Detection, Feature Engineering |
| [Jigsaw ACRC Debugging Case Study](https://github.com/softkleenex/kaggle-jigsaw-acrc-portfolio) | 커뮤니티 규칙 위반 분류 대회에서 LoRA adapter/base model mismatch를 분석한 production ML 디버깅 회고 | NLP, LoRA, Debugging |
| [LLM Database Platform](https://github.com/softkleenex/llm-database-project) | LLM 플랫폼 운영을 가정한 10개 테이블, 6,118개 레코드, 세션/로그/모델/프로젝트 관리를 포함한 DB 설계 | Oracle SQL, ERD, Data Modeling |

---

## Open Source Contributions

| Project | Contribution | Status |
|---|---|---|
| [Soju06/codex-lb #1000](https://github.com/Soju06/codex-lb/pull/1000) | 계정 용량이 회복되는 동안 스트림이 끊기지 않도록 keepalive/status frame과 재시도 흐름, 테스트 보강 | Merged |
| [Soju06/codex-lb #1401](https://github.com/Soju06/codex-lb/pull/1401) | 멈춘 HTTP bridge 요청을 새 계정으로 페일오버 | Merged |
| [Soju06/codex-lb #1417](https://github.com/Soju06/codex-lb/pull/1417) | 쓸 수 없게 된 계정에 묶인 오래된 세션 매핑 정리 | Merged |
| [openai/codex](https://github.com/openai/codex/issues/28445) | Responses-compatible streaming provider가 non-content status update를 turn status UI에 표시할 수 있도록 `StreamStatus` 경로와 compare branch를 제안 | Open issue / proposal |
| [nth5693/gemini-kit](https://github.com/nth5693/gemini-kit/pull/21) | 최신 Gemini CLI 호환을 위해 agent Markdown 파일에 mandatory YAML frontmatter를 추가하는 수정 제안 | Closed PR |

---

## Timeline

### 2026

- **Jun**: [Barrier-Free AI Travel Orchestrator](https://github.com/softkleenex/tour_prompton) - 무장애 여행 멀티에이전트 프로토타입
- **May**: [Stanford RNA 3D Folding 2](https://github.com/softkleenex/kaggle-stanford-rna-3d-folding-2) - autonomous LLM MLOps 실험
- **Mar - May**: [MDGA / LivingLab 2026](https://github.com/softkleenex/livinglab_2026) - 리빙랩 기반 AI 데이터 플랫폼 MVP
- **Mar - Apr**: [Cloud-I](https://github.com/softkleenex/piix_contest_award) - 작심삼일 방지템 만들기 콘테스트 대상
- **Jan - Feb**: [MedGemma Clinical RAG Pipeline](https://github.com/softkleenex/kaggle-medgemma-clinical-rag-pipeline) - 의료 RAG/dual-agent 파이프라인
- **Jan - Feb**: [Heart Disease Prediction](https://github.com/softkleenex/kaggle-heart-disease-prediction) - 정형 데이터 ML 앙상블
- **Jan**: [Weather Life MCP](https://github.com/softkleenex/weather-life-mcp) - MCP 기반 생활/날씨 도구 서버

### 2025

- **Dec - Jan**: [K-League Pass Coordinate Prediction](https://github.com/softkleenex/dacon-k-league-pass-prediction) - DACON 상위 6.8%
- **Nov - Dec**: [LLM Database Platform](https://github.com/softkleenex/llm-database-project) - LLM 운영 플랫폼 DB 설계
- **Nov - Dec**: [Genomic Variant Detection](https://github.com/softkleenex/dacon-mai-glm-2025) - 유전체 변이 민감도 예측
- **Oct - Nov**: [SilverLink](https://github.com/softkleenex/silverlink-hackathon-2025) - AI-conic 해커톤 최우수상
- **Sep - Oct**: [Toss CTR Prediction](https://github.com/softkleenex/dacon-toss-ctr-prediction) - 광고 CTR 예측
- **Sep - Oct**: [Shipping Anomaly Detection](https://github.com/softkleenex/dacon-shipping-anomaly-detection) - 해운물류 센서 이상탐지
- **Aug - Sep**: [DACON Car News Classification](https://github.com/softkleenex/dacon-car-news-classification) - GPT-4o-mini 프롬프트 평가
- **Aug**: [AI Movie Finder](https://github.com/softkleenex/AImoviefinder) - MCP 기반 영화 검색 에이전트

---

## Skills

### AI / ML

`Python` `PyTorch` `Scikit-learn` `LightGBM` `XGBoost` `CatBoost` `Pandas` `NumPy`

### LLM / RAG / Agent

`RAG` `FAISS` `SentenceTransformers` `MCP` `FastMCP` `Tool Calling` `Prompt Evaluation` `Gemini API` `OpenAI API`

### Backend / Data / Deployment

`FastAPI` `Java` `Spring Boot` `PostgreSQL` `Flyway` `REST API` `Docker` `GCP` `Railway` `Oracle DB` `SQL` `Streamlit`

### Product / Frontend

`React` `Tailwind CSS` `Streamlit` `Product Documentation` `Pitch Deck` `Prototype`

---

## Current Interests

- 검색 품질 평가와 Agentic RAG
- LLM 응답의 근거 충실성, hallucination, regression evaluation
- 외부 API와 연결되는 MCP/tool-calling 서비스
- 데이터 기반 문제 정의와 실제 서비스 배포
