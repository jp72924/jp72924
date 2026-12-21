<!-- Profile README: jp72924 -->
# Jesus Perez

**Full-Stack & Backend Software Developer** · Python · Django · FastAPI · PostgreSQL · Linux · AI Agents (MCP / OpenClaw)

Barquisimeto, Venezuela (`UTC-4`, US Eastern overlap) · Spanish (Native) · English (B2) · Open to remote & on-site roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jp72924-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/jp72924/)
[![Email](https://img.shields.io/badge/Email-jp72924%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:jp72924@gmail.com)

---

## Featured Ecosystem — RetailOps, VEPay & Kia

An independent, multi-repository software suite built to explore production-grade retail operations, OCR automation, and MCP-backed AI agents *(pre-commercial open-source portfolio)*:

```mermaid
flowchart LR
    K["konteo-express<br/>Self-Checkout PWA (JS)"] -->|"KioskKey"| R["retailops<br/>Django 4.2 + DRF + PostgreSQL"]
    C["retailops-cli<br/>Typer + httpx CLI"] -->|"Token / KioskKey"| R
    A["kia<br/>OpenClaw AI Agent (Telegram)"] -->|"MCP (57 filtered tools)"| R
    R -->|"OCR Verify"| V["vepay-api<br/>FastAPI + Tesseract OCR (Docker)"]
```

| Project | Role & Highlights | Stack |
| --- | --- | --- |
| **[retailops](https://github.com/jp72924/retailops)** | 15-model backend with event-sourced inventory (`SELECT FOR UPDATE`), SHA-256-interned immutable currency snapshots, routed GCS/S3 storage, OpenAPI 3, out-of-process FastMCP server, **385 tests** & GitHub Actions CI (Python 3.10–3.12). | `Python` `Django 4.2` `DRF` `PostgreSQL` `FastMCP` |
| **[vepay-api](https://github.com/jp72924/vepay-api)** | HTTP API & CLI extracting structured JSON/JSONL/CSV from payment receipt screenshots across 5 Venezuelan banks, with deterministic dedup keys, async jobs, `/ui` audit client & privacy-safe path redaction. | `FastAPI` `Pydantic v2` `Tesseract OCR` `Docker` |
| **[kia](https://github.com/jp72924/kia)** | OpenClaw AI assistant persona, hard tool-denial policy (no shell, hidden login/logout), idempotent `apply.sh` installer & **11-test server-log-verified QA suite** incl. indirect prompt injection testing. | `OpenClaw` `MCP` `Prompt Engineering` `Bash` |
| **[retailops-cli](https://github.com/jp72924/retailops-cli)** | Standalone terminal client with `pipx` installers (Bash/PowerShell), `--dry-run` secret masking, `ruff`, `pytest-httpx` & GitHub Actions CI. | `Python` `Typer` `httpx` `CI` |
| **[konteo-express](https://github.com/jp72924/konteo-express)** | Zero-build self-checkout PWA (vanilla ES modules, Service Worker, Capacitor wrapper) forked from [retailops-kiosk](https://github.com/jp72924/retailops-kiosk). | `HTML5` `CSS3` `JavaScript` `PWA` |

## Additional Notable Work

- **[heimdall](https://github.com/jp72924/heimdall)** — Remote RFID smart-lock access management web app (`Django`, `WeasyPrint`, `Arduino/IoT`) built for **Hotel Jirahara** (2024).

## Core Stack

- **Backend & APIs:** Python · Django · Django REST Framework · FastAPI · Pydantic · REST APIs · OpenAPI/Swagger
- **Databases & Storage:** SQL · PostgreSQL · SQLite · Google Cloud Storage (GCS) · S3-compatible storage
- **Frontend:** HTML5 · CSS3 · JavaScript (ES Modules) · PWAs · jQuery
- **AI & Automation:** MCP (`FastMCP`) · OpenClaw AI Agents · Prompt Engineering · LLM QA · Tesseract OCR
- **Infrastructure & QA:** Linux/Bash · NGINX · Gunicorn · Docker · Git · GitHub Actions CI · `pytest` · `ruff` · Typer
- **Embedded / Secondary:** C/C++ · Arduino · RFID/IoT · WeasyPrint · PowerShell

## Background

Previously deployed a full-stack Django + PostgreSQL + Gunicorn + NGINX web app on bare-metal Ubuntu at **Branar C.A.** (2023), delivered IT/network support at **Contraloría General del Estado Lara** (2023), built the **Heimdall** RFID system at **Hotel Jirahara** (2024), and taught technology at **Unidad Educativa Colegio María Auxiliadora** (2024–2026).

---
📫 Reach out on [LinkedIn](https://www.linkedin.com/in/jp72924/) or via [jp72924@gmail.com](mailto:jp72924@gmail.com).
