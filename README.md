<div align="center">

# 👋 Hi, I'm Toshinobu Konno

**CEO & CTO @ Net Solution Co., Ltd.** · Tokyo, Japan

*Physical AI · Algorithmic Trading · LLM Applications · Robotics Simulation · Scientific Computing*

[![Website](https://www.netsolution.jp)

</div>

---

## 🚀 What I'm Building Now

### 📈 DayTrader V6 — Fully Automated Japanese Stock Trading System
- Screens **454 Prime Market × kabu Mini RT-eligible tickers** via a 3-stage pipeline
- **Stage 1:** Volume/momentum · **Stage 2:** Technical scoring · **Stage 3:** GPT macro/sector review
- React/TypeScript dashboard with real-time buy/sell signal management
- Integrating with **Rakuten Securities Market Speed II RSS / Excel VBA** — target go-live: **June 2025**
- `Python` `FastAPI` `React` `TypeScript` `GPT-4`

### 🏠 Digital Twin Pipeline — iPhone → Isaac Sim
- **Full pipeline:** iPhone video → ffmpeg → COLMAP SfM → Gaussian Splatting → NuRec USDZ → Isaac Sim 5.1
- Achieved **PSNR 34.23** at 30K iterations on RTX 5080
- Insta360 X5 for high-fidelity room capture (5.7K/8K 30fps)
- `COLMAP` `Gaussian Splatting` `NVIDIA Isaac Sim` `CUDA` `Python`

### 🤖 Humanoid Robot RL — Unitree G1
- Building RL models for humanoid locomotion and attitude control in Isaac Lab
- Targeting **Sim-to-Real** transfer with PPO/SAC in physics-accurate environments
- `Isaac Lab` `PyTorch` `PPO` `SAC` `CUDA 12.x (sm_120)`

---

## 🏗️ Projects

| Project | Description | Stack |
|---------|-------------|-------|
| **DayTrader V6** | Fully automated JPY stock trading — 454 Prime Market tickers, 3-stage AI pipeline | Python, GPT-4, React, FastAPI |
| **DayTrader V5** | NISA-compatible US stock simulator — 22 stocks across 9 sectors (AI semiconductors, DC-REITs, Big Tech, Defense…) | Python, FastAPI, React |
| **DayTrader V3** | Japanese stock manual dashboard — AI-scored candidates, hybrid momentum/contrarian strategy | React, TypeScript, Vite, FastAPI |
| **藍ちゃん (Ai-chan)** | AI voice companion deployed on Google Cloud Run — camera recognition, landmark detection, reverse geocoding | OpenAI Realtime API, Cloud Run, Firestore |
| **Home Security System** | CGNAT-compatible edge security — Tapo webhook + GPT Vision + Firebase FCM push | Docker, Firebase, GPT-4o, OCI |
| **Elderly Care AI** | Low-latency multimodal voice dialogue system for QOL improvement | OpenAI Realtime API, Python |
| **Meeting Transcription App** | Real-time transcription for Teams/Zoom (no host permissions) — 2-stage pipeline with speaker separation | FastAPI, WebSocket, Faster-Whisper |
| **Patent Search AI** | RAG-based patent search system with Neo4j → Databricks ETL pipeline | LangChain, Neo4j, Databricks, GPT-4 |
| **AI Sales Support** | NLP architecture + GPT-4/Whisper integration for major automotive manufacturer enterprise workflows | Azure OpenAI, CosmosDB, LangChain, Guidance |
| **3D Skeleton Estimation** | Deep learning model for body axis orientation estimation from camera images (NICT) | PyTorch, Deep Learning, OpenCV |

---

## 🧪 Built From Scratch — ゼロから作って理解する

A separate thread of work from the production systems above: small projects built **entirely from scratch to understand how things work from the inside out**, rather than just using existing tools. The value is not in scale, but in re-implementing core ideas by hand.

| Project | Description | Stack |
|---------|-------------|-------|
| **[ja-llm-from-scratch](https://github.com/KonnToshinobu/ja-llm-from-scratch)** | A small Japanese LLM (~124–135M) built from the ground up — SentencePiece tokenizer, pretraining on Japanese Wikipedia, SFT, and DPO. A Raschka-style GPT fully reworked for Japanese; DPO over-optimization solved with self-generated preference pairs. (Apache-2.0) | Python, PyTorch, SentencePiece |
| **[small-adas](https://github.com/KonnToshinobu/small-adas)** | A from-scratch end-to-end ADAS, extended into a state-carrying model and grown into a Three.js 3D driving simulation: a car runs errands through a town with traffic lights, pedestrians, oncoming cars, and parking lots (left-side / Japanese traffic). Implements state/render separation and a plan-and-control hierarchy. *Simulation only.* | PyTorch, Three.js, JavaScript |
| **[mono-no-aware-gemma](https://github.com/KonnToshinobu/mono-no-aware-gemma)** | Tanka generation in the style of Yosano Akiko — gemma-3-12b-it fine-tuned with QLoRA, served via FastAPI with a React/TypeScript/Vite frontend. | QLoRA, Gemma, FastAPI, React |

> これらは「使う」より「自分の手で作って理解する」ことを目的にした学びの成果です。状態と描画の分離・計画と制御の階層といった発想は、世界モデルや NVIDIA Isaac Sim / Omniverse の思想を、小さく再実装して学んだものです。

---

## 🛠️ Tech Stack

### Languages & Frameworks
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

### AI & LLM
![OpenAI](https://img.shields.io/badge/OpenAI_GPT--4-412991?style=flat&logo=openai&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-FF6B6B?style=flat&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat&logo=anthropic&logoColor=white)

### Robotics & Simulation
![Isaac Sim](https://img.shields.io/badge/Isaac_Sim-76B900?style=flat&logo=nvidia&logoColor=white)
![Isaac Lab](https://img.shields.io/badge/Isaac_Lab-76B900?style=flat&logo=nvidia&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-333333?style=flat&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA_12.x-76B900?style=flat&logo=nvidia&logoColor=white)

### Cloud & Infrastructure
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=google-cloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black)

### Data & Search
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat&logo=neo4j&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white)

---

## 💼 Work Experience

**CEO & CTO — Net Solution Co., Ltd.** *(June 2023 – Present)*
Physical AI research (Isaac Sim/Lab), digital twin construction, real-time algorithmic trading systems, elderly care AI with multimodal real-time voice dialogue

**AI Sales Support — Major Automotive Manufacturer** *(Nov 2022 – May 2023)*
Led NLP architecture design and prompt engineering; integrated GPT-4/Whisper into enterprise workflows

**AI Chatbot Consulting — SaaS Vendor** *(Apr 2022 – Nov 2022)*
AI chatbot system consulting, QA improvement, Python/ML training programs for engineers

**Technical Literature Search — Automotive Manufacturer** *(2021 – 2022)*
Designed semantic search system using Elasticsearch, BERT, and TF-IDF

**LCA / Carbon Credit Research** *(Jul 2021 – Dec 2021)*
LCA modeling and quantitative analysis of carbon fixation for R&D and business development

**Researcher — NICT (National Institute of Information and Communications Technology)** *(Apr 2018 – Jul 2020)*
3D skeleton estimation and body axis orientation from camera images via deep learning · Led 8-person research team

---

## 🌱 Interests

- **Physical AI & Robotics** — Sim-to-Real, humanoid locomotion, digital twins
- **Quantitative Trading** — Japanese equities (TSE Prime), US stocks, sentiment-driven strategies
- **LLM Engineering** — RAG, agent architecture, MLOps, MCP
- **Scientific Computing** — Molecular dynamics, quantum computing (IBM Quantum), LCA modeling
- **3D Reconstruction** — Gaussian Splatting, NeRF, photogrammetry

---

## 📊 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=KonnToshinobu&show_icons=true&theme=dark&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=KonnToshinobu&layout=compact&theme=dark&hide_border=true&bg_color=0d1117&title_color=58a6ff)

</div>username=KonnToshinobu&layout=compact&theme=dark&hide_border=true&bg_color=0d1117&title_color=58a6ff)

</div>

---

<div align="center">

*Building at the intersection of Physical AI, quantitative finance, and enterprise LLM systems.*

</div>
