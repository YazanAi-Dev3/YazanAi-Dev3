# Yazan Abo Asa — Applied AI & LLM Systems Engineer

Building deterministic agentic workflows, evaluation harnesses, local-first LLM pipelines, and production Python/FastAPI microservices. Focus: structural trust boundaries (fail-closed verification, sandboxed execution, deterministic guardrails) and measurable latency/accuracy trade-offs on constrained hardware.

---

## Core Systems

### 1. [Local-First Research Assistant](https://github.com/YazanAi-Dev3/local-first-research-assistant) — Agentic RAG on 4 GB VRAM
Offline bilingual (EN/AR) document Q&A and tool-use system running `Qwen3-4B-Thinking` (`Q4_K_M`) via `llama.cpp` on a single 4 GB RTX 2050 — zero cloud APIs.
- **Architecture:** Fixed LangGraph state machine, grammar-constrained JSON routing/output, BGE-M3 dense+sparse hybrid retrieval in Qdrant (RRF → `bge-reranker-v2-m3` → MMR + per-doc cap), fail-closed CRAG grading & sentence-level groundedness verification, OS-enforced Python sandbox (AST allowlist + Job Objects/`rlimit`), fingerprint-gated semantic cache, FastAPI + SSE + React UI.
- **Measured Results:** **56/58 (96.6%)** deterministic golden-set accuracy (no LLM judge) · **47/47** routing · **37/37** retrieval · **30/30** infra · **88/88** unit tests · **0** verdict flips across runs (down from 12) · mean latency cut **135.5 s → 57.7 s** (**0.4 s** cached) by capping reasoning-to-answer ratio (**23:1 → 10.6:1**) · published 14-question composite-reasoning failure probe (**9 pass / 1 partial / 4 fail**).

### 2. [Realtime Dual-Fetch Hybrid LLM Trust Scorer](https://github.com/YazanAi-Dev3/Realtime-Dual-Fetch-Hybrid-LLM-Trust-Scorer) — FastAPI Microservice
Real-time Arabic e-commerce store vetting API combining deterministic extraction with LLM semantic reasoning.
- **Architecture:** Dual-fetch scraper (raw HTML for React/Next.js hydration JSON + Firecrawl Markdown for clean text), Saudi regulatory regex engine (VAT/CR/phone) + WHOIS OSINT + Gemini `flash-lite` policy extraction → 5-axis 100-point scoring engine (192 documented scenarios) + local Ollama `gemma3:4b` session-memory advisor.

### 3. [RAG-Augmented Prosody Analyzer](https://github.com/YazanAi-Dev3/RAG-Augmented-Prosody-Analyzer) — Hybrid Local/Cloud NLP Microservice
Layered FastAPI service (~3.1K LOC) for Arabic poetry meter, rhyme, and metrical-anomaly analysis.
- **Architecture:** CATT character-level diacritizer → triple-head AraBERT MTL (PCGrad + uncertainty-weighted focal loss) → Qdrant + BGE-M3 RAG → local Ollama `qwen:8b` with confidence-gated Gemini cloud fallback (`CONFIDENCE_THRESHOLD = 0.75`).

### 4. [Human Action Recognition](https://github.com/YazanAi-Dev3/Human-Action-Recognition) — Async FastAPI Video Inference System
Production-style video action recognition service built around Temporal Shift Module (TSM) with ResNet-50.
- **Architecture & Benchmark:** **92.4% Top-1** (**99.3% Top-5**, **0.919 F1**) at **27.6 FPS** on UCF-101 — **+10.7 pp accuracy** and **6.7× faster** than I3D (**81.7% @ 4.1 FPS**). Non-blocking FastAPI `BackgroundTasks` inference pipeline, JWT + RBAC auth (PBKDF2-SHA256 at 390k iterations), SQLModel persistence, and Streamlit admin analytics.

---

## Selected Additional Work

| System | Scope | Verified Metric |
|---|---|---|
| **Arabic Voice Agent Gateway** *(private)* | Server-authoritative voice orchestration (`preview → confirm → commit`, typed DAG planning, RBAC, Prometheus) | ~36K LOC · 112 modules *(architecture walkthrough on request)* |
| [Burn Severity MTL API](https://github.com/YazanAi-Dev3/Burn-Severity-MTL-API) | SimSiam SSL pre-training (26.4K images) → dual-head ResNet50 MTL with masked severity loss → FastAPI | Detection **F1 0.9717** · Severity **F1 0.8723** |
| [Multimodal Deepfake Detector](https://github.com/YazanAi-Dev3/AI-DeepfakeDetector) | 5-channel CoAtNet (RGB+ELA+FFT) + Whisper/XGBoost + temporal fusion with forensic CAM/ELA reports | Test AUC **0.917** (img) · **0.989** (audio) · **0.925** (video) |

---

## Technical Stack

- **Agentic & LLM Systems:** LangGraph, `llama.cpp` (GGUF + grammar-constrained decoding), Ollama, Gemini API, Qdrant (dense/sparse hybrid), BGE-M3, cross-encoder reranking, CRAG, deterministic evaluation harnesses
- **Backend & Production Python:** Python 3.12, FastAPI, Pydantic v2, Uvicorn, SSE streaming, SQLite/SQLModel/PostgreSQL, JWT/RBAC, `pytest`, `ruff`, `mypy`, `uv`, Docker
- **ML & Deep Learning:** PyTorch, HuggingFace Transformers, AraBERT, ONNX Runtime, scikit-learn, XGBoost, OpenCV

---

**Contact:** [yazanaboassa223@gmail.com](mailto:yazanaboassa223@gmail.com)
