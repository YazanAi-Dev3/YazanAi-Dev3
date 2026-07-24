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

> My two largest bodies of work are **private / proprietary**. Their engineering is summarized here; architecture walkthroughs are available on request.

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

### Local-First Agentic RAG — `v1.0.0`
`private` · **~7.5K LOC + React UI · 11 test suites**

A fully **local** agentic RAG system around a **≤ 4B-parameter LLM** — runs offline on 4 GB VRAM, yet ships production-grade retrieval and safety.

- **Hybrid retrieval:** BGE-M3 dense + sparse → Reciprocal Rank Fusion → cross-encoder rerank → MMR → HyDE.
- **Corrective RAG (CRAG)** with web fallback + **sentence-level groundedness verification** — both fail *closed*.
- **Layered memory:** short-term + dual-store long-term facts + semantic answer cache with per-document invalidation.
- **Sandboxed tools:** OS-enforced memory/time limits beneath fail-closed AST validation; full SQLite audit log.
- Engineered to a documented standard: **SDD · LLD · ADRs** + a living-docs workflow.

<sub>*The definitive build. An earlier prototype explored a deterministic state-machine variant; **v1.0.0** is the mature, refined successor.*</sub>

</td>
</tr>
</table>

---

## In Production

> Not the most sophisticated system here — but the one **serving real users today**. Kept private (delivered commercial work), summarized fairly below.

### AI Music Generation Bot &nbsp;·&nbsp; `private`

A subscription-based Telegram product that turns prompts into songs, lyrics, covers, stems, and music videos through an external generation API — wrapped in the full machinery of a real SaaS, not a throwaway script.

- **Async webhook-callback architecture** — the aiogram bot submits generation jobs; a FastAPI backend receives the callbacks, processes them in the background, and streams the finished audio/video back to the user, so the bot never blocks.
- **Eight generation flows** — lyrics, full song (style · vocal · style-weight controls), karaoke stem split, cover, extension, music video, and timestamped lyrics.
- **Monetization built in** — subscription tiers, credit balances, daily free limits, and a transaction ledger (SQLModel).
- **Admin console (Streamlit)** — user management, admin roles, and billing / pricing settings.
- Throttling middleware · Dockerized.

<sub>*A Telegram bot at heart — but end to end it's the full loop of a live product: from a user's message to a monetized, delivered result.*</sub>

---

## Featured Projects

| Project | What it is | Highlights |
|---|---|---|
| **[Burn Severity — SSL → MTL → API](https://github.com/YazanAi-Dev3/Burn-Severity-MTL-API)** | SimSiam self-supervised pre-training → dual-head multi-task ResNet50 → FastAPI | Detection **F1 0.9717** · Severity **F1 0.8723** |
| **[Human Action Recognition (TSM)](https://github.com/YazanAi-Dev3/Human-Action-Recognition)** | Temporal Shift Module on UCF-101 with async FastAPI inference, JWT/RBAC, analytics | **92.4% Top-1 @ 27.6 FPS** — 6.7× faster than I3D |
| **[Multimodal Deepfake Detector](https://github.com/YazanAi-Dev3/AI-DeepfakeDetector)** | Image + audio + video forensics with explainable evidence | AUC **0.917 / 0.989 / 0.925** |
| **[Realtime Arabic Trust Scorer](https://github.com/YazanAi-Dev3/Realtime-Dual-Fetch-Hybrid-LLM-Trust-Scorer)** | Live dual-fetch scraping + hybrid Regex/Gemini extraction → 100-point trust score | Real-time FastAPI microservice · Arabic |
| **[ArabPoet — Prosody Analyzer](https://github.com/YazanAi-Dev3/RAG-Augmented-Prosody-Analyzer)** | Triple-head AraBERT MTL (meter · rhyme · anomaly) + CATT diacritizer + local RAG | PCGrad · ~3.1K LOC microservice |
| **[Comparative XAI — Chest X-rays](https://github.com/YazanAi-Dev3/ChexPert-XAI)** | ImageNet vs RadImageNet interpretability study vs radiologist annotations | Grad-CAM++ · best BBox IoU **0.238** |

<div align="center">
<sub>More end-to-end systems: diabetic-retinopathy dual-branch · vehicle-fault LSTM streaming · ConvNeXt nutrition MTL · Arabic contrastive sentiment · YOLOv8 accident detection · offline coding assistant — <a href="https://github.com/YazanAi-Dev3?tab=repositories">browse all repositories →</a></sub>
</div>

---

## Tech Arsenal

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,opencv,fastapi,docker,githubactions,postgres,sqlite,git,linux&theme=dark" alt="Core stack" />

</div>

| Area | Stack &nbsp;·&nbsp; techniques applied |
|---|---|
| **LLMs · Agents · RAG** | LangGraph · Qdrant · llama.cpp/GGUF · Ollama · OpenRouter · Gemini · Chainlit &nbsp;—&nbsp; hybrid retrieval (BGE-M3), Reciprocal Rank Fusion, cross-encoder reranking, MMR, HyDE, Corrective RAG, sentence-level groundedness verification, semantic caching, multi-agent orchestration (planner · critic · executor), sandboxed tool use, grammar-constrained JSON, local LLMs (Qwen · Gemma · Phi-2) |
| **Deep Learning** | PyTorch · TensorFlow · Hugging Face Transformers · scikit-learn · XGBoost · LightGBM · ONNX Runtime &nbsp;—&nbsp; ResNet, DenseNet, ConvNeXt, CoAtNet, U-Net, TSM, LSTM/BiLSTM, YOLOv8 · Multi-Task Learning, SimSiam (self-supervised), supervised contrastive, PCGrad gradient surgery, focal / asymmetric / masked loss, mixed precision (AMP), multi-GPU |
| **Computer Vision** | OpenCV · Albumentations · PaddleOCR · Pillow &nbsp;—&nbsp; semantic segmentation, video understanding, Grad-CAM++ / EigenCAM / ScoreCAM, ELA & FFT image forensics |
| **NLP · Arabic AI** | AraBERT · DistilBERT · XLM-RoBERTa · Sentence-BERT · Whisper · FinBERT-ESG &nbsp;—&nbsp; Arabic diacritization (CATT transformer), dialect-aware intent routing, prosody & meter analysis |
| **Backend · MLOps** | FastAPI · Docker · GitHub Actions (CI/CD) · Prometheus · Pydantic · pytest · PostgreSQL / SQLite · Gradio · Streamlit · uv |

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

**[yazanaidev3@gmail.com](mailto:yazanaidev3@gmail.com)** &nbsp;·&nbsp; **[GitHub](https://github.com/YazanAi-Dev3)**

<!-- Add when ready:  ·  [LinkedIn](https://linkedin.com/in/YOUR_HANDLE)  ·  [Hugging Face](https://huggingface.co/YOUR_HANDLE) -->

<br/>

<em>Building the next generation of intelligent systems — grounded, private, and production-ready.</em>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:00f0ff,100:0d1117&height=120&section=footer" width="100%"/>
