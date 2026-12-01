# Cloudera Blueprint: Document AI — accounts payable with Mistral OCR 4.1

[![Author-Neelabh Pant](https://img.shields.io/badge/Author-Neelabh%20Pant-555555)](https://github.com/neelabhpant)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](#license)
[![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](requirements.txt)
[![Cloudera Blueprint](https://img.shields.io/badge/Cloudera-Blueprint-f96702.svg)](.project-metadata.yaml)
[![Mistral OCR](https://img.shields.io/badge/Mistral-OCR%204.1-fa520f.svg)](https://docs.mistral.ai/capabilities/document_ai/basic_ocr)
[![Stars](https://img.shields.io/github/stars/cloudera-applied-ai/AI_Blueprint_Mistral-OCR-for-Accounts-Payable?logo=github&cacheSeconds=300)](https://github.com/cloudera-applied-ai/AI_Blueprint_Mistral-OCR-for-Accounts-Payable/stargazers)
[![Forks](https://img.shields.io/github/forks/cloudera-applied-ai/AI_Blueprint_Mistral-OCR-for-Accounts-Payable?logo=github&cacheSeconds=300)](https://github.com/cloudera-applied-ai/AI_Blueprint_Mistral-OCR-for-Accounts-Payable/network/members)

<p align="center">
  <img src="static/logos/Mistral-Lockup-Gradient-RGB.png" alt="Mistral" width="420">
</p>

## Table of Contents

- [Overview](#overview)
- [Demo](#demo)
- [Use Case](#use-case)
- [Key Features](#key-features)
- [Quickstart](#quickstart)
- [Architecture / Software Components](#architecture--software-components)
- [Target Audience](#target-audience)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Hardware Requirements](#hardware-requirements)
- [Documentation](#documentation)
- [Tests](#tests)
- [License](#license)
- [Disclaimer](#disclaimer)

## Overview

Supplier invoices land as PDFs in the governed data lake. [Mistral OCR 4.1](https://docs.mistral.ai/capabilities/document_ai/basic_ocr) reads them inside the environment and returns fields as JSON (schema mode), plus layout blocks and word confidence. Impala joins every field against enterprise data in Iceberg—vendor master, purchase orders, goods receipts, and payments—and produces a prioritized **action queue**. Each action links back to the exact spot on the page and to the record that triggered it.

On Cloudera, extraction is not a silo and enterprise data alone cannot read a PDF. Together they produce auditable actions: governed storage, SQL rules, and a web app on Cloudera AI and CDW. This blueprint ships as an AMP (Accelerator for ML Projects) with synthetic AP data, a batch pipeline, and live ingest.

## Demo

**[Interactive demo on Reprise](https://app.getreprise.com/launch/W68LN26/)**

Walk through the running application after [Quickstart](#quickstart) deployment:

1. **Action queue** — 40 invoices processed, planted issues surfaced; open an exception to see page highlights next to master data.
2. **Human review** — low-confidence fields route to a person instead of payment; confirm a value and rules rerun.
3. **Ingest an invoice** — upload a held-back sample from `data/ap/live/`; OCR and rules run on the same path as the batch job.
4. **Under the hood** — OCR output, schema and prompt, chat with the invoice, Iceberg tables, SQL rules, and accuracy scores.

See [Demo flow](#demo-flow) for scripted scenarios.

## Use Case

Accounts payable teams receive supplier invoices as PDFs (email, portal, scan, SFTP). Manual entry and disconnected OCR tools slow payment cycles, miss fraud signals (for example remit-to changes), and weaken audit trails. This blueprint shows how to land documents in the data lake, extract structured fields with Mistral OCR 4.1, persist evidence (page, bounding box, confidence) in Iceberg, and apply SQL reconciliation against POs, receipts, and payments—so finance sees a single prioritized queue with click-through evidence.

## Key Features

- **Schema-mode OCR** — invoice header and line items via `document_annotation_format` and prompt.
- **Click-to-evidence** — layout blocks and bounding boxes tie each flag to a region on the PDF.
- **Confidence-aware routing** — low-confidence key fields go to human review instead of straight-through payment.
- **Governed lakehouse** — extractions and enterprise tables in Iceberg; rules in Impala (or Trino).
- **End-to-end AMP** — setup job, pipeline job, and FastAPI web application from one GitHub URL.
- **Synthetic demo data** — 40 batch invoices with planted issues, ground truth, and live ingest samples.
- **Self-hostable OCR option** — Mistral OCR can run in a container so documents need not leave the environment (demo uses Mistral API).

| OCR 4.1 capability | What it does in the demo |
|---|---|
| Schema mode (`document_annotation_format` + prompt) | Extracts the invoice fields and line items |
| Layout blocks with bounding boxes | Click-to-evidence: each flag highlights its spot on the page |
| Word confidence scores | Low-confidence key fields go to human review instead of payment |
| Self-hostable in one container | The documents never leave the environment |

## Quickstart

### Launch as an AMP (recommended)

The repo is an AMP: a new Cloudera AI project can set itself up from the GitHub URL.

1. In Cloudera AI: **New Project**, choose **AMPs** under *Initial Setup*, and paste  
   `https://github.com/cloudera-applied-ai/AI_Blueprint_Mistral-OCR-for-Accounts-Payable`. Create the project.
2. Fill in the form: `MISTRAL_API_KEY`, your Impala data connection (`AP_IMPALA_CONNECTION`), and database (`AP_DB`). Leave `AP_S3_ROOT` blank to use your folder in the data lake. **Launch Project.**
3. Launch runs these steps (about 10 minutes):
   - **AP setup** job (`setup_demo.py`): installs `requirements.txt`, preflight checks, Iceberg tables, enterprise data, and 40 batch invoices in the data lake.
   - **AP pipeline** job (`run_pipeline.py`): Mistral OCR 4.1 on each invoice, then SQL rules for the action queue.
   - **Application** (`launch_app.py`): open the web app from the project's *Applications* page.

Setup drops and recreates tables in `AP_DB`. Use another database name if the demo already runs in the same environment. On failure, check the job log and project environment variables (Project Settings → Advanced), or run `python -m ap.preflight` from a session.

### Manual setup in an existing project

Set `MISTRAL_API_KEY` as a project environment variable (Project Settings → Advanced) and restart your session.

```bash
python -m ap.preflight                        # Mistral key, Impala connection, data lake access
python -m ap.setup_lake --reset               # Iceberg tables + PDFs in S3, from the shipped data/ap/
python -m ap.pipeline --pending               # OCR 4.1 + rules (or run the "AP pipeline" Job)
python -m ap.evaluate                         # accuracy vs ground truth
python deploy_app.py                          # Application + Job
```

`python -m ap.generate --vendors 15 --seed 7` regenerates `data/ap/` with the same seed as the shipped data.

The app and Job use a Python 3.12 runtime and install `requirements.txt` on first start (`ensure_deps.py`).

### Demo flow

1. **Action queue**: 40 invoices processed, 9 planted issues found, 2 sent to review. Open the bank-change invoice (B021): the remit-to account is highlighted on the page, next to the vendor master record that disagrees.
2. **Human review**: B001 is a smudged fax. OCR 4.1 misread the invoice number (A05319 instead of A05519) with low confidence, so it went to a person instead of payment. Confirm the value and the rules rerun.
3. **Ingest an invoice**: pick a held-back sample (`data/ap/live/`), for example L043. It lands in S3, OCR 4.1 reads it, and the rules flag it within seconds using the same code as the batch Job.
4. **Under the hood**: OCR output, schema and prompt, chat with the invoice, Iceberg tables, SQL rules, and accuracy score. **Remove live uploads** resets the demo.

## Architecture / Software Components

![Reference architecture: Document AI on Cloudera with Mistral](docs/architecture.svg)

1. **Arrive:** an invoice reaches email, the supplier portal, a scanner, or SFTP.
2. **Land:** Cloudera DataFlow (NiFi) writes the PDF to the governed landing zone.
3. **Read:** Mistral OCR 4.1 extracts fields, layout, and confidence inside the environment.
4. **Store:** every field lands in Iceberg with its page, bounding box, and confidence.
5. **Join:** SQL rules (Impala or Trino) check each field against the vendor master, POs, receipts, and payments.
6. **Act:** the queue ranks actions; low-confidence fields go to a person; results flow back to the ERP.

The demo implements storage, rules, and the app on Cloudera AI and CDW, and calls Mistral OCR 4.1 through Mistral's API (see [Quickstart](#quickstart)). Regenerate the diagram with `python -m ap.architecture docs/architecture.svg`; it also appears in the app under *Under the hood → Architecture*. Product names and logos are trademarks of their respective owners.

## Target Audience

- **Solution architects** designing governed document AI on CDP with lakehouse storage and SQL reconciliation.
- **Data engineers** wiring NiFi landing zones, Iceberg tables, and pipeline jobs.
- **AP / finance stakeholders** evaluating exception queues with page-level evidence and human-in-the-loop review.
- **Developers** extending OCR schema, rules (`ap/rules.sql`), or the FastAPI application.

## Repository Structure

| Path | Description |
|---|---|
| `data/ap/` | Synthetic AP data: enterprise tables as CSVs, 40 batch invoice PDFs, 4 live samples, `ground_truth.json` |
| `ap/generate.py` | Regenerates `data/ap/` (vendors, POs, receipts, payments, PDFs, ground truth) |
| `ap/setup_lake.py` | Creates Iceberg tables in `docai_ap`, loads enterprise data, lands batch PDFs in S3 |
| `ap/pipeline.py` | PDF in S3 → OCR 4.1 → `extractions` → rules; batch CLI and live `ingest()` |
| `ap/rules.sql` | Joins producing `exceptions` (bank mismatch, duplicate, PO/receipt checks, low confidence, etc.) |
| `ap/ocr.py` | Mistral client, OCR 4.1 call, per-page markdown |
| `ap/evidence.py` | Links extracted values to OCR blocks, bboxes, and word confidence |
| `ap/evaluate.py` | Scores extraction and action queue vs ground truth |
| `app.py` | FastAPI API and front-end server (queue, evidence, review, ingest, chat, tables) |
| `static/` | HTML, CSS, JavaScript (no build step), fonts and logos |
| `docs/` | Architecture diagram (`architecture.svg`) |
| `ap/architecture.py` | Generates the reference architecture SVG |
| `ap/brand.py` | Cloudera + Mistral palette (`/brand.css`) |
| `ap/preflight.py` | Preflight: Python, Mistral key, Impala, data lake write access |
| `.project-metadata.yaml` | AMP definition: launch form, runtime, setup tasks |
| `setup_demo.py`, `run_pipeline.py`, `launch_app.py` | Entry points for setup Job, pipeline Job, and Application |
| `deploy_app.py` | Create or update Application and pipeline Job in an existing project |

Settings live in `ap/config.py` (override via environment): `AP_S3_ROOT`, `AP_DB`, `AP_IMPALA_CONNECTION`, `AP_AS_OF`, `AP_MIN_CONFIDENCE`.

## Prerequisites

- Cloudera AI workbench in a CDP environment with data lake access (IDBroker)
- CDW Impala Virtual Warehouse exposed as a Cloudera AI data connection
- Python 3.11+ (AMP uses Python 3.12 runtime)
- Outbound HTTPS to `api.mistral.ai`
- Mistral API key with access to OCR 4.1 (`mistral-ocr-4-1`)
- Git, and locally: `pip` / `requirements.txt` for tests

## Hardware Requirements

| Deployment | Minimum |
|---|---|
| AMP launch (setup job) | 2 CPU, 4 GiB RAM (per `.project-metadata.yaml`) |
| AP pipeline job | 1 CPU, 4 GiB RAM |
| Web application | 1 CPU, 4 GiB RAM |
| Production / enterprise | Size Impala VW, Ozone/S3 capacity, and OCR throughput to invoice volume; not specified by this PoC blueprint |

## Documentation

- [Mistral Document AI / OCR](https://docs.mistral.ai/capabilities/document_ai/basic_ocr)
- Architecture diagram: [`docs/architecture.svg`](docs/architecture.svg)
- Catalog and AMP fields: [`.project-metadata.yaml`](.project-metadata.yaml)

## Tests

Tests use stand-ins for Impala (SQLite), S3 (temp folder), and the Mistral API (`tests/fakes.py`)—no Cloudera cluster or API key required:

```bash
pip install -r requirements.txt httpx            # FastAPI TestClient needs httpx
python -m unittest discover -s tests -t . -v   # API, pipeline and rules
node --test                                    # front-end markdown renderer
```

## License

This project is licensed under the [Apache License 2.0](LICENSE).

## Disclaimer

*This blueprint is intended for Proof-of-Concept and research use only. It is not designed for production deployment. Use in production environments is at the user's own risk. The authors and contributors accept no liability for operational impacts or damages.*