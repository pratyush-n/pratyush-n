<div align="center">

# Pratyush Nandan

### Applied AI, MLOps & Full-Stack Engineer

**Production RAG Systems • Temporal ML & Sub-Millisecond ONNX Serving • Hybrid Retrieval (`pgvector` + BM25 + RRF) • Full-Stack FastAPI, Next.js & TypeScript**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

[Live Observatory](https://pratyush-bit69.github.io/education-should-be-free/) · [Flagship Systems](#flagship-systems) · [Engineering Focus](#engineering-focus) · [Core Stack](#core-stack)

</div>

---

## Engineering Focus

I build **end-to-end applied AI and production ML systems** designed for real-world constraints — strict zero-leakage evaluation, deterministic citation guardrails, low-latency CPU/edge inference, and clean full-stack operator interfaces.

- **Production RAG & Agentic Workflows:** Layout-aware parent-child chunking, hybrid dense (`pgvector`) + sparse (BM25) retrieval with Reciprocal Rank Fusion (RRF), cross-encoder reranking, and deterministic verbatim citation verification.
- **MLOps, Drift & Sub-Millisecond Serving:** Chronological point-in-time feature pipelines in DuckDB, conformal 3-way risk routing, closed-loop PSI drift monitoring, TreeSHAP explainability, and ONNX Runtime serving.
- **Full-Stack Delivery:** Async FastAPI + Redis/Celery/ARQ backends, Next.js / React + TypeScript dashboards, PostgreSQL RLS, Three.js WebGL visualizations, and automated CI gates.

---

## Flagship Systems

| Project | Domain | Architecture & Quantified Engineering Highlights | Stack |
| :--- | :--- | :--- | :--- |
| [**`ClauseSentinel`**](https://github.com/Pratyush-bit69/ClauseSentinel) | **Legal & Security AI Agent** | Autonomous vendor contract triage with layout-aware parent-child RAG, hybrid `pgvector` + BM25 + RRF, cross-encoder reranking, Pydantic AI multi-agent auditing, deterministic verbatim citation guardrail, and React HITL workspace. | `Python` `FastAPI` `Pydantic AI` `pgvector` `React` `Docker` |
| [**`driftshield`**](https://github.com/Pratyush-bit69/driftshield) | **Production MLOps & Fraud ML** | Temporal fraud decisioning benchmarked on **1,000,000 real NeurIPS 2022 BAF applications**: zero-leakage DuckDB PIT SQL (`1 PRECEDING`), Conformal 3-Way Triage (**$2.34M saved**), 12-week closed-loop PSI auto-retrain, and **`0.083 ms` p99 ONNX CPU serving** + TreeSHAP + Prometheus. | `Python` `DuckDB` `ONNX` `LightGBM` `FastAPI` `Redis` |
| [**`education-should-be-free`**](https://github.com/Pratyush-bit69/education-should-be-free) | **Open Science & WebGL** | Free Zero-to-PhD Mathematics (**36 ch., 334p PDF**) & Physics (**63 ch., 407p PDF**) encyclopedias with **23,603 CI-validated KaTeX expressions**, a live 3D WebGL Observatory, and 16 interactive browser labs ([live site](https://pratyush-bit69.github.io/education-should-be-free/)). | `JavaScript` `Three.js` `KaTeX` `Python` `GitHub Pages` |
| [**`Ragandchunk`**](https://github.com/Pratyush-bit69/Ragandchunk) | **RAG Research & Benchmarking** | Modular RAG experimentation suite with 10 chunking strategies, hybrid dense/sparse retrieval, GraphRAG & temporal graph modules, non-circular gold-corpus evaluation, and FastAPI + Streamlit interfaces. | `Python` `FastAPI` `Chroma` `Streamlit` `Pytest` |
| [**`krishi-sathi`**](https://github.com/Pratyush-bit69/krishi-sathi) | **Geospatial & Edge AgriTech** | AMD Pervasive AI Contest platform pairing Sentinel-2 STAC imagery & Open-Meteo weather with soil moisture, pest anomaly, and yield models, PyTorch-to-ONNX export targeting Ryzen AI NPU, 5-language farmer nudges, and a Three.js 3D globe. | `Python` `Flask` `ONNX` `Three.js` `Leaflet` `SQLite` |
| [**`resume-evidence-api`**](https://github.com/Pratyush-bit69/resume-evidence-api) | **Async Backend & Workers** | Deterministic evidence-linked skill matcher with immutable analysis snapshots, SQLite WAL persistence, boundary-aware aliasing, Celery + Redis workers, and full Pytest CI. | `Python` `FastAPI` `Celery` `Redis` `SQLite` `Docker` |
| [**`75_hard`**](https://github.com/Pratyush-bit69/75_hard) | **Full-Stack Web App** | Public 75-day accountability scoreboard and proof gallery backed by Next.js 14 App Router, server-verified Supabase Auth, Postgres RLS, and browser-side 1600px image optimization. | `Next.js 14` `TypeScript` `Tailwind` `Supabase` |

---

## Core Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, SQL |
| **Applied AI & ML** | Pydantic AI, ONNX Runtime, LightGBM, XGBoost, CatBoost, scikit-learn, TreeSHAP, MAPIE / Conformal Prediction, Sentence-Transformers |
| **Data & Retrieval** | PostgreSQL (`pgvector` + `tsvector` FTS), DuckDB, SQLite (WAL), Redis, Chroma |
| **Backend & Ops** | FastAPI, Flask, Celery, ARQ, Docker & Docker Compose, Prometheus, GitHub Actions CI |
| **Frontend & Viz** | React, Next.js (App Router), Tailwind CSS, Three.js (WebGL), Leaflet, Chart.js |
