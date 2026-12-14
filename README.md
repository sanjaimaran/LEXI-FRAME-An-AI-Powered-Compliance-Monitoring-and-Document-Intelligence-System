<div align="center">

# ⚖️ LexiFrame

### AI-Powered Compliance Monitoring & Document Intelligence System

Upload a policy or contract → find the regulatory requirements it should satisfy → get an evidence-linked **Compliant / Non-Compliant / Ambiguous** finding → export an audit report.

![Status](https://img.shields.io/badge/status-Phase--I%20prototype-orange)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-4169E1?logo=postgresql&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-vector%20store-FF6F00)
![Domain](https://img.shields.io/badge/domain-RegTech%20%2F%20LegalTech-6f42c1)

</div>

---

## 📌 Overview

Enterprises have to keep contracts, policies and internal controls aligned with several overlapping rule sets at once. Reviewing them clause by clause by hand is slow, subjective and doesn't scale. Keyword tools miss legal nuance, and ungrounded LLMs can invent statutory text.

**LexiFrame** is a RegTech system that reads enterprise documents, splits them into clause-level chunks, embeds them with a sentence transformer, and matches them against **framework-isolated** requirement libraries using dense vector retrieval. Every finding is meant to link back to the exact evidence, and every status change is meant to be hash-logged for audit.

> ⚠️ LexiFrame supports human reviewers. It does **not** give binding legal advice.

**Supported frameworks**

| Framework | Requirements in library |
|---|---|
| DPDP Act 2023 (India) | 40 |
| RBI Master Directions | 20 |
| GDPR | 18 |
| ISO/IEC 27001 / 27701 | 15 |

---

## ✨ Features

- **Document ingestion** – PDF, DOCX, DOC upload with file validation and metadata tracking
- **Integrity hashing** – SHA-256 digest per document (dedup + proof of which version was analysed)
- **Clause-level chunking** – overlapping sliding-window chunks with word-boundary handling
- **Semantic retrieval** – `all-MiniLM-L6-v2` embeddings stored in ChromaDB (HNSW index)
- **Framework isolation** – each framework lives in its own collection, so a GDPR article can't be cited as DPDP evidence
- **Tri-state verdicts** – Compliant / Non-Compliant / Ambiguous (borderline cases go to a human instead of faking certainty)
- **Evidence linking** – findings tied to the document text and the matched requirement
- **Role-based access** – JWT auth with `ADMIN`, `AUDITOR`, `ANALYST`, `VIEWER`
- **Dashboard** – React UI with risk-posture view, clause table and a document-intelligence drawer
- **Reporting** – audit reports for export (CSV / JSON / PDF)

---

## 🧭 Project Status (read this first)

This is a **Phase-I capstone**. Being upfront about what's built vs. designed:

| Area | Status |
|---|---|
| Auth + RBAC (JWT, 4 roles) | ✅ Implemented |
| PDF / DOCX / DOC text extraction | ✅ Implemented |
| Preprocessing + overlapping chunking | ✅ Implemented |
| SHA-256 document hashing | ✅ Implemented |
| Embeddings → ChromaDB | ✅ Implemented |
| React dashboard + FastAPI/PostgreSQL backend | ✅ Implemented |
| Compliance classification | 🟡 **Keyword-based / mock logic** – outputs are preliminary, not validated |
| CSV / JSON document ingestion | 🟡 Designed (paper), prototype extracts PDF/DOCX/DOC |
| 8-checkpoint validation pipeline | 🔵 Designed, not yet implemented |
| Hash-chained audit log | 🔵 Designed, not yet implemented |
| Threshold-calibrated semantic tri-state classifier | 🔵 Planned |
| 1,500-pair benchmark + metrics | 🔵 Planned – **no performance numbers are claimed yet** |

---

## 🏗️ Architecture

```
 Upload ──► Validate ──► Extract ──► Normalize ──► Chunk ──► Embed ──► ChromaDB
 (PDF/DOCX)  (type,size,   (PyMuPDF,   (clean text,  (sliding   (MiniLM-    (one collection
              SHA-256)      python-docx) whitespace)   window)    L6-v2)      per framework)
                                                                              │
 Dashboard ◄── Report ◄── Evidence linking ◄── Tri-state verdict ◄── Top-k retrieval
 (React)      (CSV/JSON/PDF)                     (C / NC / A)
                       ▲
         FastAPI + PostgreSQL (users, roles, documents, hashes, findings, audit)
```

### The designed 8-checkpoint validation pipeline

| ID | Checkpoint | Purpose |
|---|---|---|
| CP1 | Format validation | File size + signature check |
| CP2 | Integrity hashing | SHA-256 + duplicate detection |
| CP3 | Extraction completeness | Extracted text length vs. page count |
| CP4 | Section segmentation | Chunk-length bounds, section coherence |
| CP5 | Embedding validity | Expected dimensions, reject null/NaN |
| CP6 | Framework isolation | Retrieval only hits the selected framework's index |
| CP7 | Evidence grounding | Cited requirement exists; cited span is in the source doc |
| CP8 | Verdict logging | Verdict/score agree, append hash-chained audit record |

Verdict rule (design): high similarity + CP7 pass → **Compliant**; mid similarity or CP7 fail → **Ambiguous**; low similarity → **Non-Compliant**. Thresholds to be calibrated on a held-out dev split.

---

## 🛠️ Tech Stack

| Layer | Tech |
|---|---|
| Languages | Python 3.11+, TypeScript, JavaScript |
| Backend | FastAPI, SQLAlchemy 2.0, asyncpg |
| Frontend | React 18, Vite, TanStack Router/Query |
| NLP / retrieval | Sentence-Transformers (`all-MiniLM-L6-v2`), ChromaDB (HNSW) |
| Parsing | PyMuPDF, python-docx |
| Database | PostgreSQL 15+ |
| Infra | Docker, cloud or on-prem |
| Hardware | 8 GB+ RAM for local embedding inference, no GPU required |

---

## 🚀 Getting Started

> Adjust folder names and env vars to match your repo layout.

**Prerequisites:** Python 3.11+, Node 18+, PostgreSQL 15+

```bash
# 1. Clone
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 2. Backend
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # set DATABASE_URL, JWT_SECRET, etc.
uvicorn app.main:app --reload

# 3. Frontend (new terminal)
cd frontend
npm install
npm run dev
```

Backend API docs: `http://localhost:8000/docs` · Frontend: `http://localhost:5173`

---

## 📊 Evaluation Plan

A benchmark of **1,500 statutory clause–requirement pairs** (501 Compliant / 501 Non-Compliant / 498 Ambiguous) tagged Easy / Medium / Hard, split into dev (calibrate thresholds, k, chunk bounds) and held-out test.

Compared configurations: **Keyword baseline → Embedding-only → Ungrounded LLM → LexiFrame (full)**.
Metrics: Precision, Recall, Macro-F1, Cohen's κ, fabrication rate, review-time reduction (target > 70%).

| Method | Precision | Recall | Macro-F1 | κ |
|---|---|---|---|---|
| Keyword baseline | TBD | TBD | TBD | TBD |
| Embedding-only | TBD | TBD | TBD | TBD |
| Ungrounded LLM | TBD | TBD | TBD | TBD |
| LexiFrame (full) | TBD | TBD | TBD | TBD |

---

## 🚧 Limitations

- Not legal advice; verdicts support human decisions
- No OCR – scanned/handwritten PDFs without a text layer aren't supported
- Only DPDP, RBI, GDPR, ISO/IEC; requirement libraries are curated by hand and need updating when regulations change
- General sentence encoders may underperform on Indian statutory text
- Similarity ≠ implication; negations and exceptions can fool it
- Current classification is keyword/mock logic (see Project Status)

## 🔮 Future Work

Fine-tune the encoder with contrastive learning on Indian clause–requirement pairs · cross-encoder/NLI re-ranker · OCR for scans · sector-specific rule packs · constrained LLM explanation layer (rephrase verified evidence only) · user study with compliance professionals.

---

## 🌍 SDG Alignment

**SDG 8** (Decent Work & Economic Growth) · **SDG 9** (Industry, Innovation & Infrastructure) · **SDG 16** (Peace, Justice & Strong Institutions)

---

## 👥 Team

B.Tech CSE (AI & ML), Dayananda Sagar University, Bengaluru · Capstone Project 2026–27

| Name | USN |
|---|---|
| Sanjainaath E | ENG23AM0272 |
| Shareng S | ENG23AM0275 |
| S Siddarth | ENG23AM0269 |
| Qubeb Akbar F A | ENG23AM0264 |

**Supervisor:** Dr. Vegi Fernando · **Co-Supervisor:** Prof. Annu Kumari

---

## 📚 Key References

Lewis et al., *RAG for Knowledge-Intensive NLP* (NeurIPS 2020) · Reimers & Gurevych, *Sentence-BERT* (EMNLP 2019) · Malkov & Yashunin, *HNSW* (TPAMI 2020) · Hendrycks et al., *CUAD* (2021) · Chalkidis et al., *LEGAL-BERT* (2020) · Guha et al., *LegalBench* (2023)

---

## 📄 License

Academic project. Add a license (e.g. MIT) before making the repo public for reuse.
