<div align="center">
  <img src="./assets/header.svg" alt="Tanvir Ahmed Sohan — AI Engineer" width="100%" />
</div>

<p align="center">
  <a href="https://linkedin.com/in/tanvir-ahmed-sohan-37b225134"><img src="https://img.shields.io/badge/LinkedIn-Tanvir_Ahmed_Sohan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://toolzium.com"><img src="https://img.shields.io/badge/Live_App-toolzium.com-0F172A?style=flat-square" alt="Toolzium" /></a>
  <a href="https://video.toolzium.com"><img src="https://img.shields.io/badge/AI_Video_Work-video.toolzium.com-1D4ED8?style=flat-square" alt="AI Video Portfolio" /></a>
</p>

I build local-first, verifiable AI systems that ship with real tests, Docker setups, and measured benchmarks instead of notebook prototypes. My work focuses on **Document AI (OCR + grounded LLM extraction)**, **multi-agent RAG with citation verification**, **real-time computer vision on ONNX Runtime**, and **webhook/n8n workflow automation**.

Every flagship repository below runs locally with one command, avoids paid lock-in, and publishes the scripts behind every reported metric.

---

### Pinned Flagship Projects

| Project | Domain | What It Proves | Quick Run |
|---|---|---|---|
| **[`proofdesk`](https://github.com/bluesun-gif/proofdesk)** | Document AI · FastAPI · Next.js · pgvector | 7-format invoice OCR & grounded extraction (source bounding boxes or `null`), deterministic validation, PDF↔Excel reconciliation, hybrid RRF search, Celery fan-out, and HMAC-SHA256 webhooks for n8n. | `docker compose up --build` |
| **[`open-track-onnx`](https://github.com/bluesun-gif/open-track-onnx)** | Computer Vision · ByteTrack · ONNX Runtime | Real-time object detection, ByteTrack multi-object tracking, line/zone crossing analytics, and live Web UI with reproducible CPU benchmarks (OpenCV DNN vs ONNX Runtime FP32 / INT8 / YOLOX-Nano). | `python -m open_track_onnx demo` |
| **[`open-cite-rag`](https://github.com/bluesun-gif/open-cite-rag)** | Agentic RAG · Tool Calling · Evaluation | Local-first Agentic RAG with hybrid BM25 + dense vector RRF search, function calling, verbatim sentence-level citation gate, Web UI, and CI Recall@k / MRR / faithfulness benchmark. | `python -m open_cite_rag serve` |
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

- **AI, RAG & Computer Vision:** Python, ONNX Runtime, YOLOX / ByteTrack, RapidOCR (PaddleOCR models), BM25 + vector RRF hybrid search, pgvector, Gemini API with grounding checks
- **Agents & Workflow Automation:** FastAPI, Celery + Redis, n8n, HMAC-SHA256 Webhooks, Playwright, Model Context Protocol (MCP)
- **Web, Data & Operations:** TypeScript, Next.js 15/16, React 19, PostgreSQL 16, SQLite FTS5, Docker & Compose, GitHub Actions CI, Pytest, Ruff
- **Operations Research Background:** Industrial & Production Engineering (IPE) — MILP (PuLP/CBC), SimPy discrete-event simulation, queueing & scheduling systems

---

### Notes

- Looking for my **graduate research & Industrial AI / Operations Research** profile? The archived version is preserved in `README_research.md`.
- Open to **AI Engineer**, **AI Automation Engineer**, and **open-source collaborations** — connect on [LinkedIn](https://linkedin.com/in/tanvir-ahmed-sohan-37b225134).
