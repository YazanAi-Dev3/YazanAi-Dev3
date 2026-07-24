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

![Agentic AI](https://img.shields.io/badge/Agentic_AI-00f0ff?style=flat-square&labelColor=0d1117)
![Local-First LLMs](https://img.shields.io/badge/Local--First_LLMs-7c3aed?style=flat-square&labelColor=0d1117)
![Arabic NLP](https://img.shields.io/badge/Arabic_NLP-00f0ff?style=flat-square&labelColor=0d1117)
![MLOps](https://img.shields.io/badge/MLOps-7c3aed?style=flat-square&labelColor=0d1117)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-00f0ff?style=flat-square&labelColor=0d1117)

</div>

---

## `whoami`

I engineer AI systems where a language model **proposes** and the server **verifies** — so nothing reaches a database, a user, or production without being grounded, authorized, and checked. My focus is the hard, underserved edge of applied AI:

- **🤖 Agentic systems** with real trust boundaries — deterministic orchestration, tool sandboxing, self-verification, and full audit trails.
- **🔒 Local-first / sovereign AI** — full agentic pipelines running offline on **≤4 GB VRAM**, for privacy-critical and low-cost deployments.
- **🌐 Arabic-native AI** — sentiment, poetry prosody, dialect-aware speech, and consumer-safety systems for a market most tools ignore.
- **👁️ Deep learning at large** — multi-task medical imaging, video understanding, multimodal forensics, and explainable AI.

> Portfolio of **25+ end-to-end systems** — every one taken from raw data to a working, deployed service.

---

## 🧠 Flagship Systems

> My two largest bodies of work are **private / proprietary**. Their engineering is summarized here; architecture walkthroughs are available on request.

<table>
<tr>
<td width="50%" valign="top">

### 🔊 Arabic Voice Agent Gateway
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

### 🧩 Local-First Agentic RAG — `v1.0.0`
`private` · **~7.5K LOC + React UI · 11 test suites**

A fully **local** agentic RAG system around a **≤4B-parameter LLM** — runs offline on 4 GB VRAM, yet ships production-grade retrieval and safety.

- **Hybrid retrieval:** BGE-M3 dense + sparse → Reciprocal Rank Fusion → cross-encoder rerank → MMR → HyDE.
- **Corrective RAG (CRAG)** with web fallback + **sentence-level groundedness verification** — both fail *closed*.
- **Layered memory:** short-term + dual-store long-term facts + semantic answer cache with per-document invalidation.
- **Sandboxed tools:** OS-enforced memory/time limits beneath fail-closed AST validation; full SQLite audit log.
- Engineered to a documented standard: **SDD · LLD · ADRs** + a living-docs workflow.

<sub>*The definitive build. An earlier public prototype explored a deterministic state-machine variant; **v1.0.0** is the mature, refined successor.*</sub>

</td>
</tr>
</table>

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### [🩺 Burn Severity — SSL → MTL → API](https://github.com/YazanAi-Dev3/Burn-Severity-MTL-API)
SimSiam self-supervised pre-training → dual-head multi-task ResNet50 → FastAPI.
`Detection F1 0.9717` · `Severity F1 0.8723`

</td>
<td width="50%" valign="top">

#### [🎬 Human Action Recognition (TSM)](https://github.com/YazanAi-Dev3/Human-Action-Recognition)
TSM on UCF-101 with async FastAPI inference, JWT/RBAC, analytics dashboard.
`92.4% Top-1 @ 27.6 FPS` · `6.7× faster than I3D`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [🕵️ Multimodal Deepfake Detector](https://github.com/YazanAi-Dev3/AI-DeepfakeDetector)
Image + audio + video forensics with explainable evidence.
`AUC 0.917 / 0.989 / 0.925`

</td>
<td width="50%" valign="top">

#### [🛡️ Realtime Arabic Trust Scorer](https://github.com/YazanAi-Dev3/Realtime-Dual-Fetch-Hybrid-LLM-Trust-Scorer)
Live dual-fetch scraping + hybrid Regex/Gemini extraction → 100-point trust score.
`FastAPI microservice` · `Arabic`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [📜 ArabPoet — Prosody Analyzer](https://github.com/YazanAi-Dev3/RAG-Augmented-Prosody-Analyzer)
Triple-head AraBERT MTL (meter · rhyme · anomaly) + CATT diacritizer + local RAG.
`PCGrad` · `~3.1K LOC microservice`

</td>
<td width="50%" valign="top">

#### [🫁 Comparative XAI — Chest X-rays](https://github.com/YazanAi-Dev3/ChexPert-XAI)
ImageNet vs RadImageNet interpretability study vs radiologist annotations.
`Grad-CAM++` · `Best BBox IoU 0.238`

</td>
</tr>
</table>

<div align="center">
<sub>More end-to-end systems: diabetic-retinopathy dual-branch · vehicle-fault LSTM streaming · ConvNeXt nutrition MTL · Arabic contrastive sentiment · YOLOv8 accident detection · offline coding assistant — <a href="https://github.com/YazanAi-Dev3?tab=repositories">browse all repositories →</a></sub>
</div>

---

## 🛠️ Tech Arsenal

<div align="center">

<sub>◆ Tools &nbsp;·&nbsp; ◇ Techniques & methods applied across my projects</sub>

<br/><br/>

<!-- ─────────────  LLMs · AGENTS · RAG  ───────────── -->
### 🤖 LLMs · Agents · RAG

![LangGraph](https://img.shields.io/badge/LangGraph-0d1117?style=for-the-badge&logo=langchain&logoColor=1C3C3C)
![Qdrant](https://img.shields.io/badge/Qdrant-0d1117?style=for-the-badge&logo=qdrant&logoColor=DC244C)
![llama.cpp](https://img.shields.io/badge/llama.cpp_·_GGUF-0d1117?style=for-the-badge&logo=meta&logoColor=0081FB)
![Ollama](https://img.shields.io/badge/Ollama-0d1117?style=for-the-badge&logo=ollama&logoColor=FFFFFF)
![OpenRouter](https://img.shields.io/badge/OpenRouter-0d1117?style=for-the-badge&logo=openai&logoColor=00A67E)
![Gemini](https://img.shields.io/badge/Gemini-0d1117?style=for-the-badge&logo=googlegemini&logoColor=8E75B2)
![Chainlit](https://img.shields.io/badge/Chainlit-0d1117?style=for-the-badge&logoColor=F80061)
![Streamlit UI](https://img.shields.io/badge/Streamlit-0d1117?style=for-the-badge&logo=streamlit&logoColor=FF4B4B)

<br/>

![Hybrid Retrieval](https://img.shields.io/badge/Hybrid_Retrieval_(BGE--M3)-00f0ff?style=flat-square)
![RRF](https://img.shields.io/badge/Reciprocal_Rank_Fusion-00f0ff?style=flat-square)
![Reranking](https://img.shields.io/badge/Cross--Encoder_Reranking-00f0ff?style=flat-square)
![MMR](https://img.shields.io/badge/MMR_Diversification-00f0ff?style=flat-square)
![HyDE](https://img.shields.io/badge/HyDE-00f0ff?style=flat-square)
![CRAG](https://img.shields.io/badge/Corrective_RAG-00f0ff?style=flat-square)
![Groundedness](https://img.shields.io/badge/Groundedness_Verification-00f0ff?style=flat-square)
![Semantic Cache](https://img.shields.io/badge/Semantic_Caching-00f0ff?style=flat-square)
![Multi-Agent](https://img.shields.io/badge/Multi--Agent_(Planner·Critic·Executor)-00f0ff?style=flat-square)
![Tool Sandboxing](https://img.shields.io/badge/Sandboxed_Tool_Use-00f0ff?style=flat-square)
![Structured Output](https://img.shields.io/badge/Grammar--Constrained_JSON-00f0ff?style=flat-square)
![Local LLMs](https://img.shields.io/badge/Local_LLMs_(Qwen·Gemma·Phi--2)-00f0ff?style=flat-square)

<br/>

<!-- ─────────────  DEEP LEARNING  ───────────── -->
### 🧬 Deep Learning

![PyTorch](https://img.shields.io/badge/PyTorch-0d1117?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![TensorFlow](https://img.shields.io/badge/TensorFlow-0d1117?style=for-the-badge&logo=tensorflow&logoColor=FF6F00)
![Transformers](https://img.shields.io/badge/Transformers-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0d1117?style=for-the-badge&logo=scikitlearn&logoColor=F7931E)
![XGBoost](https://img.shields.io/badge/XGBoost-0d1117?style=for-the-badge&logo=xgboost&logoColor=189FDD)
![LightGBM](https://img.shields.io/badge/LightGBM-0d1117?style=for-the-badge&logo=microsoft&logoColor=9ACD32)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-0d1117?style=for-the-badge&logo=onnx&logoColor=FFFFFF)

<br/>

![Architectures](https://img.shields.io/badge/◇_ARCHITECTURES-7c3aed?style=flat-square)
![ResNet](https://img.shields.io/badge/ResNet-7c3aed?style=flat-square)
![DenseNet](https://img.shields.io/badge/DenseNet-7c3aed?style=flat-square)
![ConvNeXt](https://img.shields.io/badge/ConvNeXt-7c3aed?style=flat-square)
![CoAtNet](https://img.shields.io/badge/CoAtNet-7c3aed?style=flat-square)
![U-Net](https://img.shields.io/badge/U--Net-7c3aed?style=flat-square)
![TSM](https://img.shields.io/badge/TSM_(Temporal_Shift)-7c3aed?style=flat-square)
![LSTM](https://img.shields.io/badge/LSTM_·_BiLSTM-7c3aed?style=flat-square)
![YOLOv8](https://img.shields.io/badge/YOLOv8-7c3aed?style=flat-square)

<br/>

![Training](https://img.shields.io/badge/◇_TRAINING-00f0ff?style=flat-square)
![MTL](https://img.shields.io/badge/Multi--Task_Learning-00f0ff?style=flat-square)
![SimSiam](https://img.shields.io/badge/SimSiam_(Self--Supervised)-00f0ff?style=flat-square)
![SupCon](https://img.shields.io/badge/Supervised_Contrastive-00f0ff?style=flat-square)
![PCGrad](https://img.shields.io/badge/PCGrad_Gradient_Surgery-00f0ff?style=flat-square)
![Loss](https://img.shields.io/badge/Focal_·_Asymmetric_·_Masked_Loss-00f0ff?style=flat-square)
![AMP](https://img.shields.io/badge/Mixed_Precision_(AMP)-00f0ff?style=flat-square)
![Multi-GPU](https://img.shields.io/badge/Multi--GPU_(DataParallel)-00f0ff?style=flat-square)

<br/>

<!-- ─────────────  COMPUTER VISION  ───────────── -->
### 👁️ Computer Vision

![OpenCV](https://img.shields.io/badge/OpenCV-0d1117?style=for-the-badge&logo=opencv&logoColor=5C3EE8)
![Albumentations](https://img.shields.io/badge/Albumentations-0d1117?style=for-the-badge&logo=albumentations&logoColor=F06292)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-0d1117?style=for-the-badge&logo=paddlepaddle&logoColor=0062B0)
![Pillow](https://img.shields.io/badge/Pillow-0d1117?style=for-the-badge&logo=python&logoColor=3776AB)

![Segmentation](https://img.shields.io/badge/Semantic_Segmentation-7c3aed?style=flat-square)
![Video](https://img.shields.io/badge/Video_Understanding-7c3aed?style=flat-square)
![XAI](https://img.shields.io/badge/Grad--CAM++_·_EigenCAM_·_ScoreCAM-7c3aed?style=flat-square)
![Forensics](https://img.shields.io/badge/ELA_·_FFT_Forensics-7c3aed?style=flat-square)

<br/>

<!-- ─────────────  NLP  ───────────── -->
### 🗣️ NLP & Arabic AI

![AraBERT](https://img.shields.io/badge/AraBERT-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![DistilBERT](https://img.shields.io/badge/DistilBERT-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![XLM-R](https://img.shields.io/badge/XLM--RoBERTa-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![SBERT](https://img.shields.io/badge/Sentence--BERT-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![Whisper](https://img.shields.io/badge/Whisper-0d1117?style=for-the-badge&logo=openai&logoColor=FFFFFF)

![FinBERT](https://img.shields.io/badge/FinBERT--ESG-00f0ff?style=flat-square)
![Diacritization](https://img.shields.io/badge/Arabic_Diacritization_(CATT)-00f0ff?style=flat-square)
![Dialect](https://img.shields.io/badge/Dialect--Aware_Routing-00f0ff?style=flat-square)
![Prosody](https://img.shields.io/badge/Prosody_·_Meter_Analysis-00f0ff?style=flat-square)

<br/>

<!-- ─────────────  BACKEND · MLOps  ───────────── -->
### ⚙️ Backend · MLOps

![Python](https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-0d1117?style=for-the-badge&logo=fastapi&logoColor=009688)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=for-the-badge&logo=docker&logoColor=2496ED)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0d1117?style=for-the-badge&logo=githubactions&logoColor=2088FF)
![Prometheus](https://img.shields.io/badge/Prometheus-0d1117?style=for-the-badge&logo=prometheus&logoColor=E6522C)
![Pydantic](https://img.shields.io/badge/Pydantic-0d1117?style=for-the-badge&logo=pydantic&logoColor=E92063)
![pytest](https://img.shields.io/badge/pytest-0d1117?style=for-the-badge&logo=pytest&logoColor=0A9EDC)
![SQL](https://img.shields.io/badge/PostgreSQL_·_SQLite-0d1117?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![Gradio](https://img.shields.io/badge/Gradio-0d1117?style=for-the-badge&logo=gradio&logoColor=F97316)
![Streamlit](https://img.shields.io/badge/Streamlit-0d1117?style=for-the-badge&logo=streamlit&logoColor=FF4B4B)

</div>

---

## 📊 GitHub Analytics

<div align="center">

<a href="https://github.com/YazanAi-Dev3">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=YazanAi-Dev3&show_icons=true&theme=radical&hide_border=true&bg_color=0d1117&title_color=00f0ff&icon_color=7c3aed&text_color=c9d1d9&include_all_commits=true&count_private=true" alt="GitHub Stats" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YazanAi-Dev3&layout=compact&theme=radical&hide_border=true&bg_color=0d1117&title_color=00f0ff&text_color=c9d1d9&langs_count=8" alt="Top Languages" />
</a>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=YazanAi-Dev3&bg_color=0d1117&color=00f0ff&line=7c3aed&point=00f0ff&area=true&area_color=7c3aed&hide_border=true" width="95%" alt="Activity Graph" />

</div>

---

## 📫 Connect

<div align="center">

<a href="mailto:yazanaidev3@gmail.com">
  <img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=00F0FF" alt="Email" />
</a>
<!-- Add your links when ready:
<a href="https://linkedin.com/in/YOUR_HANDLE">
  <img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=00F0FF" alt="LinkedIn" />
</a>
<a href="https://huggingface.co/YOUR_HANDLE">
  <img src="https://img.shields.io/badge/HuggingFace-0d1117?style=for-the-badge&logo=huggingface&logoColor=FFD21E" alt="HuggingFace" />
</a>
-->

<br/><br/>

<em>Building the next generation of intelligent systems — grounded, private, and production-ready.</em>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:00f0ff,100:0d1117&height=120&section=footer" width="100%"/>
