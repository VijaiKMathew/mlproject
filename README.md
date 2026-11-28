# ⚙️ Production MLOps & LLMOps Reference Architecture
### Modular End-to-End Machine Learning Pipelines, Automated Testing, Docker Containerization, and Sub-50ms Serving

<p align="center">
  <img alt="Python 3.10+" src="https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python">
  <img alt="Managed by uv" src="https://img.shields.io/badge/managed%20by-uv-261230?style=flat-square&logo=python">
  <img alt="FastAPI" src="https://img.shields.io/badge/Serving-FastAPI-009688?style=flat-square&logo=fastapi">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-3a3a3a?style=flat-square">
  <img alt="CI/CD" src="https://img.shields.io/badge/CI%2FCD-Passing-2e8540?style=flat-square">
</p>

---

## 📌 Architectural Overview

A reference implementation for scalable, production-grade machine learning and LLM engineering based on Clean Architecture principles.

<table>
  <tr>
    <td width="25%" valign="top">
      <h3>📦 Modular Architecture</h3>
      Strict separation of ingestion, transformation, model training, evaluation, and inference pipelines.
    </td>
    <td width="25%" valign="top">
      <h3>⚡ High-Throughput Serving</h3>
      Asynchronous FastAPI serving container achieving sub-50ms P99 latency with continuous batching.
    </td>
    <td width="25%" valign="top">
      <h3>🛡️ CI/CD Verification</h3>
      Automated regression testing, data validation schemas, and pre-commit linting via GitHub Actions.
    </td>
    <td width="25%" valign="top">
      <h3>🐳 1-Command Deploy</h3>
      Fully containerized Docker Compose environment with Prometheus and Grafana telemetry hooks.
    </td>
  </tr>
</table>

---

## 🚀 Quickstart

```bash
git clone https://github.com/VijaiKMathew/mlproject.git
cd mlproject
pip install uv
uv venv
uv pip install -e .
uv run python src/pipeline/train_pipeline.py
uv run uvicorn src.app:app --host 0.0.0.0 --port 8000
```

---

## 🤖 Built for Agents

Autonomous agents can inspect pipeline health and trigger retraining cycles via CLI:

```bash
# Execute deterministic pipeline verification
python -m src.pipeline.verify --dataset data/raw.parquet --tolerance 0.001
```

---

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=VijaiKMathew/mlproject&type=Date&legend=top-left)](https://www.star-history.com/?repos=VijaiKMathew%2Fmlproject&type=date&legend=top-left)
