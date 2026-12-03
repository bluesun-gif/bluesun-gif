<div align="center">
  <img src="./assets/header.svg" alt="Tanvir Ahmed Sohan — AI Engineer" width="100%" />
</div>

<p align="center">
  <a href="https://linkedin.com/in/tanvir-ahmed-sohan-37b225134"><img src="https://img.shields.io/badge/LinkedIn-Tanvir_Ahmed_Sohan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://toolzium.com"><img src="https://img.shields.io/badge/Live_App-toolzium.com-0F172A?style=flat-square" alt="Toolzium" /></a>
  <a href="https://video.toolzium.com"><img src="https://img.shields.io/badge/AI_Video_Work-video.toolzium.com-1D4ED8?style=flat-square" alt="AI Video Portfolio" /></a>
</p>

**AI engineer who builds whatever a business needs AI to do, end to end.** That means agents that run operations, LLM apps and RAG that cite their sources, computer vision, document AI, workflow automation with APIs and n8n, and AI video production pipelines. I take an idea from a messy real-world process to a tested, deployed system: backend, UI, evaluation, Docker and CI.

**What I work on**
- **AI agents & automation:** autonomous agents with tool calling and MCP, multi-agent pipelines, n8n / Zapier / Make, webhooks, REST integrations, browser automation
- **LLM applications & RAG:** hybrid search, embeddings, grounded answers with verified citations, evaluation harnesses with real metrics
- **Computer vision & on-device AI:** detection and tracking on CPU with ONNX Runtime, local models with no cloud lock-in
- **Document & data AI:** OCR plus LLM extraction, validation, reconciliation and search over business documents
- **Generative media:** automated video production, from script and voice to animation, render and QA
- **Optimisation & operations:** MILP scheduling, simulation and process design (Industrial & Production Engineering background)

Every flagship repository runs locally, avoids paid lock-in, and publishes the scripts behind every reported number.

---

### Pinned Flagship Projects

| Project | Domain | What It Proves | Quick Run |
|---|---|---|---|
| **[`proofdesk`](https://github.com/bluesun-gif/proofdesk)** | Document AI · FastAPI · Next.js · pgvector | 7-format invoice OCR & grounded extraction (source bounding boxes or `null`), deterministic validation, PDF↔Excel reconciliation, hybrid RRF search, Celery fan-out, and HMAC-SHA256 webhooks for n8n. | `docker compose up --build` |
| **[`open-track-onnx`](https://github.com/bluesun-gif/open-track-onnx)** | Computer Vision · ByteTrack · ONNX Runtime | Real-time object detection, ByteTrack multi-object tracking, line/zone crossing analytics, and live Web UI with reproducible CPU benchmarks (OpenCV DNN vs ONNX Runtime FP32 / INT8 / YOLOX-Nano). | `python -m open_track_onnx demo` |
| **[`open-cite-rag`](https://github.com/bluesun-gif/open-cite-rag)** | Agentic RAG · Tool Calling · Evaluation | Local-first agentic RAG: BM25 + BGE embeddings with RRF fusion, tool calling, verbatim sentence-level citation gate, Web UI, and CI Recall@k / MRR / faithfulness benchmark. | `python -m open_cite_rag serve` |
| **[`agentic-scm`](https://github.com/bluesun-gif/agentic-scm)** | Operations Research · Multi-Agent · SimPy | MILP job-shop scheduling (PuLP/CBC) coupled with discrete-event factory simulation and multi-agent disruption recovery. | `pytest -q` |
| **[Toolzium](https://toolzium.com)** *(live site)* | Full-Stack Web · TypeScript · Next.js | Browser-based utility suite covering PDF, text, developer, and QR workflows. | [toolzium.com](https://toolzium.com) |

---

### Live Demos in Action

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>ProofDesk — Grounded Document AI &amp; Review Workspace</strong><br/>
      <sub>Every extracted field links back to its exact bounding box or spreadsheet cell; ungrounded guesses are blocked to <code>null</code>.</sub><br/><br/>
      <img src="https://raw.githubusercontent.com/bluesun-gif/proofdesk/main/docs/screenshots/gate3_ui/04_review_workspace_dark_1440.png" alt="ProofDesk Review Workspace" width="100%" />
    </td>
    <td width="50%" valign="top">
      <strong>open-track-onnx — Real-Time Tracking &amp; Zone Analytics</strong><br/>
      <sub>ByteTrack multi-object tracking + crossing counters benchmarked across ONNX Runtime FP32 &amp; INT8 on CPU.</sub><br/><br/>
      <img src="https://raw.githubusercontent.com/bluesun-gif/open-track-onnx/main/docs/demo.gif" alt="open-track-onnx live tracking demo" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>open-cite-rag — Verbatim-Cited Agentic RAG &amp; Eval</strong><br/>
      <sub>Hybrid RRF search, tool calling, strict citation verification, and reproducible Recall@k / MRR benchmarks.</sub><br/><br/>
      <img src="https://raw.githubusercontent.com/bluesun-gif/open-cite-rag/main/docs/demo.gif" alt="open-cite-rag live cited QA demo" width="100%" />
    </td>
    <td width="50%" valign="top">
      <strong>ProofDesk — PDF ↔ Excel Cross-Verification</strong><br/>
      <sub>Exact invoice-number + fuzzy supplier/date/amount matching with side-by-side deltas and CSV/XLSX exports.</sub><br/><br/>
      <img src="https://raw.githubusercontent.com/bluesun-gif/proofdesk/main/docs/screenshots/gate3_ui/06_reconcile_1440.png" alt="ProofDesk Reconciliation" width="100%" />
    </td>
  </tr>
</table>

---

### Core Engineering Stack

- **AI & ML:** LLM APIs (Gemini, Claude, OpenAI), RAG, BGE embeddings (fastembed), BM25 + vector RRF hybrid search, pgvector, ONNX Runtime, YOLOX / ByteTrack, RapidOCR (PaddleOCR models), evaluation design
- **Agents & Workflow Automation:** autonomous agents, tool calling, Model Context Protocol (MCP), Claude Code, n8n, Zapier, Make, HMAC-SHA256 webhooks, Playwright, Celery + Redis, FastAPI
- **Web, Data & Operations:** TypeScript, Next.js 15/16, React 19, PostgreSQL 16, SQLite FTS5, Docker & Compose, GitHub Actions CI, Pytest, Ruff
- **Operations Research Background:** Industrial & Production Engineering (IPE) — MILP (PuLP/CBC), SimPy discrete-event simulation, queueing & scheduling systems

---

### Notes

- Looking for my **graduate research & Industrial AI / Operations Research** profile? The archived version is preserved in `README_research.md`.
- Open to **AI Engineer** and **AI Automation** roles, freelance AI builds for any business, and open-source collaborations — connect on [LinkedIn](https://linkedin.com/in/tanvir-ahmed-sohan-37b225134).
