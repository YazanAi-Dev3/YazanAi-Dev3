<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--                          YAZAN — GITHUB PROFILE                            -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

<div align="center">

<!-- ─── HERO ────────────────────────────────────────────────────────────────── -->

<a href="https://github.com/YazanAi-Dev3">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=30&duration=3000&pause=1000&color=00F0FF&center=true&vCenter=true&multiline=true&repeat=true&width=820&height=100&lines=Yazan+Abo+Asa;AI+Systems+Engineer" alt="Yazan Abo Asa — AI Systems Engineer" />
</a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:00f0ff,100:7c3aed&height=3&section=header" width="100%"/>

<br/>

<a href="https://github.com/YazanAi-Dev3">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=4000&pause=2000&color=8b949e&center=true&vCenter=true&multiline=true&repeat=true&width=1000&height=55&lines=Agentic+AI+%C2%B7+Local-First+LLMs+%C2%B7+Arabic+NLP+%C2%B7+Computer+Vision;I+build+production+AI+systems+%E2%80%94+from+raw+data+to+deployed%2C+trustworthy+services." alt="Subtitle" />
</a>

<br/>

<code>Agentic AI</code> &nbsp;·&nbsp; <code>Local-First LLMs</code> &nbsp;·&nbsp; <code>Arabic NLP</code> &nbsp;·&nbsp; <code>MLOps</code> &nbsp;·&nbsp; <code>Computer Vision</code>

</div>

---

## `whoami`

I'm an AI engineer who builds complete systems, not demos — I take an idea from raw data through model training and evaluation into a deployed service people actually use. I work across the whole modern AI stack and move fluidly between its layers: agentic LLM systems and RAG, deep learning for vision and language, speech, classical machine learning, and the backend and MLOps that put it all into production.

What I care about is building things that hold up in the real world. My agents run on genuine trust boundaries — the model *proposes* and the server *verifies*, so nothing reaches a user or a database ungrounded or unauthorized. I get ambitious systems to run cheaply and privately, down to full agentic pipelines on **≤ 4 GB VRAM** with no cloud dependency at all. And I bring uncommon depth to Arabic-language AI, from dialect-aware speech to classical prosody — a space most tools treat as an afterthought.

Give me a problem that has to be **accurate, auditable, and affordable at the same time** — that's exactly where I do my best work.

---

## Flagship Systems

> My two largest bodies of work. **The Local-First Research Assistant is fully open — code, design docs, and the evaluation harness that scores it.** The voice gateway remains proprietary; its engineering is summarized here, and an architecture walkthrough is available on request.

<table>
<tr>
<td width="50%" valign="top">

### Arabic Voice Agent Gateway
`private` · **~36K LOC · 112 modules**

A **server-authoritative orchestration gateway** for a real-time Arabic voice agent operating on live business data. The model may *request* work, but every read and write is validated, authorized, previewed, confirmed by voice, and committed **by the server — never by the model.**

- **Structural safety:** commit tools are *never* exposed to the model; the server picks the commit from a trusted preview receipt.
- **Two-phase writes:** `preview → confirm → commit` with single-use tokens, argument hashes, and record-version rechecks.
- **Typed DAG planning** for compound requests, with per-value provenance and bounded self-repair.
- **Reliability:** idempotency keys, commit journals, crash recovery, `unresolved`-state write locks.
- **Dual voice runtimes** (Realtime duplex + sequential STT→LLM→TTS) behind one shared trusted core.
- HMAC request signing · RBAC · redaction · Prometheus metrics · staged evaluation gates.

</td>
<td width="50%" valign="top">

### [Local-First Research Assistant](https://github.com/YazanAi-Dev3/local-first-research-assistant) — `v1.0.0`
**`public` · open source** · **~7.5K LOC + React UI · 11 test suites**

[![Answers correct](https://img.shields.io/badge/answers%20correct-56%2F58%20%E2%80%94%2096.6%25-2a78d6?style=flat-square)](https://github.com/YazanAi-Dev3/local-first-research-assistant)
[![Unit tests](https://img.shields.io/badge/unit%20tests-88%2F88-2a78d6?style=flat-square)](https://github.com/YazanAi-Dev3/local-first-research-assistant/tree/main/tests/unit)
[![VRAM](https://img.shields.io/badge/VRAM-4%20GB-1baf7a?style=flat-square)](https://github.com/YazanAi-Dev3/local-first-research-assistant)

An offline **research & Q&A assistant** that answers from **your own documents** and takes real actions — web search, retrieval, tool use, persistent memory — as an agentic RAG system around a **≤ 4B-parameter LLM** on 4 GB VRAM, with no cloud and no API keys.

- **Hybrid retrieval:** BGE-M3 dense + sparse → Reciprocal Rank Fusion → cross-encoder rerank → MMR → HyDE.
- **Corrective RAG (CRAG)** with web fallback + **sentence-level groundedness verification** — both fail *closed*.
- **Layered memory:** short-term + dual-store long-term facts + semantic answer cache with per-document invalidation.
- **Sandboxed tools:** OS-enforced memory/time limits beneath fail-closed AST validation; full SQLite audit log.
- **Measured, not claimed:** 56/58 golden-set answers correct with deterministic scoring — no LLM judge — plus a published probe of what it *still gets wrong*.
- Engineered to a documented standard: **SDD · LLD · ADRs** + a living-docs workflow.

<sub>*The definitive build. An earlier prototype explored a deterministic state-machine variant; **v1.0.0** is the mature, refined successor.*</sub>

</td>
</tr>
</table>

---

## Featured Projects

| Project | What it is | Highlights |
|---|---|---|
| **AI Music Generation Bot** · `private` | **Suno**-powered Telegram bot — generates songs, lyrics, covers, karaoke / stem splits, track extensions & music videos | **[▶ Try on Telegram](https://t.me/TestMusicV3bot)** |
| **[Burn Detection & Severity Grading](https://github.com/YazanAi-Dev3/Burn-Severity-MTL-API)** | SimSiam self-supervised pre-training → dual-head multi-task ResNet50 → FastAPI | Detection **F1 0.9717** · Severity **F1 0.8723** |
| **[Human Action Recognition](https://github.com/YazanAi-Dev3/Human-Action-Recognition)** | Temporal Shift Module (TSM) on UCF-101 with async FastAPI inference, JWT/RBAC, analytics | **92.4% Top-1 @ 27.6 FPS** — 6.7× faster than I3D |
| **[Multimodal Deepfake Detector](https://github.com/YazanAi-Dev3/AI-DeepfakeDetector)** | Image + audio + video forensics with explainable evidence | AUC **0.917 / 0.989 / 0.925** |
| **[Arabic E-Commerce Trust Scorer](https://github.com/YazanAi-Dev3/Realtime-Dual-Fetch-Hybrid-LLM-Trust-Scorer)** | Live dual-fetch scraping + hybrid Regex/Gemini extraction → 100-point trust score | Real-time FastAPI microservice · Arabic |
| **[Arabic Poetry Analyzer](https://github.com/YazanAi-Dev3/RAG-Augmented-Prosody-Analyzer)** | Triple-head AraBERT MTL (meter · rhyme · anomaly) + CATT diacritizer + local RAG | PCGrad · ~3.1K LOC microservice |
| **[Explainable Chest X-Ray Diagnosis](https://github.com/YazanAi-Dev3/ChexPert-XAI)** | ImageNet vs RadImageNet interpretability study vs radiologist annotations | Grad-CAM++ · best BBox IoU **0.238** |

<div align="center">
<sub>More end-to-end systems: diabetic-retinopathy dual-branch · vehicle-fault LSTM streaming · ConvNeXt nutrition MTL · Arabic contrastive sentiment · YOLOv8 accident detection · offline coding assistant — <a href="https://github.com/YazanAi-Dev3?tab=repositories">browse all repositories →</a></sub>
</div>

---

## Tech Arsenal

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,opencv,fastapi,docker,githubactions,postgres,sqlite,git,linux&theme=dark" alt="Core stack" />

<h3><img src="https://cdn.simpleicons.org/langchain/00F0FF" height="22" align="top" />&nbsp; LLMs · Agents · RAG</h3>

![LangGraph](https://img.shields.io/badge/LangGraph-0d1117?style=for-the-badge&logo=langchain&logoColor=1C3C3C)
![Qdrant](https://img.shields.io/badge/Qdrant-0d1117?style=for-the-badge&logo=qdrant&logoColor=DC244C)
![llama.cpp](https://img.shields.io/badge/llama.cpp_·_GGUF-0d1117?style=for-the-badge&logo=meta&logoColor=0081FB)
![Ollama](https://img.shields.io/badge/Ollama-0d1117?style=for-the-badge&logo=ollama&logoColor=FFFFFF)
![OpenRouter](https://img.shields.io/badge/OpenRouter-0d1117?style=for-the-badge&logo=openai&logoColor=00A67E)
![Gemini](https://img.shields.io/badge/Gemini-0d1117?style=for-the-badge&logo=googlegemini&logoColor=8E75B2)
![Chainlit](https://img.shields.io/badge/Chainlit-0d1117?style=for-the-badge&logoColor=F80061)

<sub>Hybrid retrieval (BGE-M3) · Reciprocal Rank Fusion · cross-encoder reranking · MMR · HyDE · Corrective RAG · sentence-level groundedness verification · semantic caching · multi-agent orchestration (planner · critic · executor) · sandboxed tool use · local LLMs (Qwen · Gemma · Phi-2)</sub>

<h3><img src="https://cdn.simpleicons.org/pytorch/00F0FF" height="22" align="top" />&nbsp; Deep Learning</h3>

![PyTorch](https://img.shields.io/badge/PyTorch-0d1117?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![TensorFlow](https://img.shields.io/badge/TensorFlow-0d1117?style=for-the-badge&logo=tensorflow&logoColor=FF6F00)
![Transformers](https://img.shields.io/badge/Transformers-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0d1117?style=for-the-badge&logo=scikitlearn&logoColor=F7931E)
![XGBoost](https://img.shields.io/badge/XGBoost-0d1117?style=for-the-badge&logo=xgboost&logoColor=189FDD)
![LightGBM](https://img.shields.io/badge/LightGBM-0d1117?style=for-the-badge&logo=microsoft&logoColor=9ACD32)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-0d1117?style=for-the-badge&logo=onnx&logoColor=FFFFFF)

<sub>ResNet · DenseNet · ConvNeXt · CoAtNet · U-Net · TSM · LSTM/BiLSTM · YOLOv8 · Multi-Task Learning · SimSiam (self-supervised) · supervised contrastive · PCGrad gradient surgery · focal / asymmetric / masked loss · mixed precision (AMP) · multi-GPU</sub>

<h3><img src="https://cdn.simpleicons.org/opencv/00F0FF" height="22" align="top" />&nbsp; Computer Vision</h3>

![OpenCV](https://img.shields.io/badge/OpenCV-0d1117?style=for-the-badge&logo=opencv&logoColor=5C3EE8)
![Albumentations](https://img.shields.io/badge/Albumentations-0d1117?style=for-the-badge&logo=albumentations&logoColor=F06292)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-0d1117?style=for-the-badge&logo=paddlepaddle&logoColor=0062B0)
![Pillow](https://img.shields.io/badge/Pillow-0d1117?style=for-the-badge&logo=python&logoColor=3776AB)

<sub>Semantic segmentation · video understanding · Grad-CAM++ / EigenCAM / ScoreCAM · ELA & FFT image forensics</sub>

<h3><img src="https://cdn.simpleicons.org/huggingface/00F0FF" height="22" align="top" />&nbsp; NLP · Arabic AI</h3>

![AraBERT](https://img.shields.io/badge/AraBERT-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![DistilBERT](https://img.shields.io/badge/DistilBERT-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![XLM-R](https://img.shields.io/badge/XLM--RoBERTa-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![SBERT](https://img.shields.io/badge/Sentence--BERT-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![Whisper](https://img.shields.io/badge/Whisper-0d1117?style=for-the-badge&logo=openai&logoColor=FFFFFF)

<sub>Arabic diacritization (CATT transformer) · dialect-aware intent routing · prosody & meter analysis · FinBERT-ESG domain tuning</sub>

<h3><img src="https://cdn.simpleicons.org/fastapi/00F0FF" height="22" align="top" />&nbsp; Backend · MLOps</h3>

![Python](https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-0d1117?style=for-the-badge&logo=fastapi&logoColor=009688)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=for-the-badge&logo=docker&logoColor=2496ED)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0d1117?style=for-the-badge&logo=githubactions&logoColor=2088FF)
![Prometheus](https://img.shields.io/badge/Prometheus-0d1117?style=for-the-badge&logo=prometheus&logoColor=E6522C)
![Pydantic](https://img.shields.io/badge/Pydantic-0d1117?style=for-the-badge&logo=pydantic&logoColor=E92063)
![pytest](https://img.shields.io/badge/pytest-0d1117?style=for-the-badge&logo=pytest&logoColor=0A9EDC)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_·_SQLite-0d1117?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![Gradio](https://img.shields.io/badge/Gradio-0d1117?style=for-the-badge&logo=gradio&logoColor=F97316)
![Streamlit](https://img.shields.io/badge/Streamlit-0d1117?style=for-the-badge&logo=streamlit&logoColor=FF4B4B)

</div>

---

## GitHub Analytics

<div align="center">

<a href="https://github.com/YazanAi-Dev3">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=YazanAi-Dev3&show_icons=true&theme=radical&hide_border=true&bg_color=0d1117&title_color=00f0ff&icon_color=7c3aed&text_color=c9d1d9&include_all_commits=true&count_private=true" alt="GitHub Stats" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YazanAi-Dev3&layout=compact&theme=radical&hide_border=true&bg_color=0d1117&title_color=00f0ff&text_color=c9d1d9&langs_count=8" alt="Top Languages" />
</a>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=YazanAi-Dev3&bg_color=0d1117&color=00f0ff&line=7c3aed&point=00f0ff&area=true&area_color=7c3aed&hide_border=true" width="95%" alt="Activity Graph" />

</div>

---

## Connect

<div align="center">

[![WhatsApp](https://img.shields.io/badge/WhatsApp-0d1117?style=for-the-badge&logo=whatsapp&logoColor=25D366)](https://wa.me/963980766663)
[![Gmail](https://img.shields.io/badge/Gmail-0d1117?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:yazanaboassa223@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=FFFFFF)](https://github.com/YazanAi-Dev3)

**WhatsApp** &nbsp;+963 980 766 663 &nbsp;·&nbsp; **Email** &nbsp;yazanaboassa223@gmail.com &nbsp;·&nbsp; yazanaidev3@gmail.com

<br/>

<em>Building the next generation of intelligent systems — grounded, private, and production-ready.</em>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:00f0ff,100:0d1117&height=120&section=footer" width="100%"/>
