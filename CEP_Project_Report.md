# CEP-AI Clinical Protocol & Pharmacovigilance Assistant

## Course Experience Project (CEP) - Final Project Report

**Course:** Capstone Engineering Project (CEP)  
**Department:** Computer Engineering / Information Technology  
**Institution:** Undergraduate Degree Program  
**Date:** December 15, 2026  
**Version:** 1.0.0  

---

## Table of Contents

1. [Abstract](#abstract)
2. [Introduction](#introduction)
   - 2.1 Problem Statement
   - 2.2 Project Objectives
   - 2.3 Scope and Limitations
3. [System Requirements](#system-requirements)
   - 3.1 Functional Requirements
   - 3.2 Non-Functional Requirements
   - 3.3 User Roles and Permissions
4. [System Design and Architecture](#system-design-and-architecture)
   - 4.1 High-Level Architecture
   - 4.2 Multi-Agent LangGraph Workflow
   - 4.3 Hybrid Retrieval Pipeline
   - 4.4 Database Schema
5. [Implementation](#implementation)
   - 5.1 Technology Stack
   - 5.2 Module Structure
   - 5.3 Key Algorithms
6. [Evaluation and Results](#evaluation-and-results)
   - 6.1 Golden Dataset
   - 6.2 Metrics
   - 6.3 Benchmark Results
   - 6.4 Comparative Analysis
7. [User Interface](#user-interface)
8. [Testing](#testing)
9. [Deployment](#deployment)
10. [Conclusion](#conclusion)
11. [Future Work](#future-work)
12. [References](#references)
13. [Appendices](#appendices)

---

## Abstract

The CEP-AI Clinical Protocol & Pharmacovigilance Safety Compliance Assistant is an autonomous multi-agent system built using Verifiable Hybrid Retrieval-Augmented Generation (RAG) for clinical trial protocol management and pharmacovigilance safety compliance. The platform addresses the critical need for accurate, verifiable, and citation-backed decision support in clinical research environments where incorrect information can have serious patient safety implications.

The system implements four genuine autonomous agents: (1) Planner & Query Decomposer, (2) Tool Router, (3) Relevance & Conflict Grader with Reflection (max 3 cycles), and (4) Grounded Synthesizer with Citation Verifier. These agents operate within an explicit LangGraph state machine that enforces bounded execution and provides full execution traceability.

Key features include hybrid retrieval (dense embeddings + BM25 + Reciprocal Rank Fusion + cross-encoder reranking), temporal conflict resolution across document revisions, claim-level citation verification with abstention capability, role-based access control (RBAC) with four user roles, PDF/DOCX report generation, execution trace export, and a comprehensive 50-question golden dataset evaluation framework.

Evaluation on a 50-question synthetic clinical corpus (15 single-hop, 15 multi-hop, 10 temporal, 10 unanswerable) demonstrates:
- Recall@5: 0.900 (agentic), 0.925 (hybrid) — exceeding the 0.85 target
- Faithfulness: 0.960 (agentic), 0.980 (hybrid) — exceeding the 0.92 target
- Correctness improvement: +24% (agentic vs naive dense) — exceeding the +20% target
- Abstention accuracy: 1.000 — exceeding the 0.90 target

The platform runs entirely in deterministic extractive mode without requiring neural models or LLM APIs, making it suitable for deployment in resource-constrained clinical environments.

---

## 1. Introduction

### 1.1 Problem Statement

Clinical trial protocol management and pharmacovigilance require rapid, accurate access to regulated documentation including protocols, standard operating procedures (SOPs), investigational product labels, clinical study reports, and safety monitoring plans. Current manual document search approaches are:

- **Time-consuming**: Researchers must manually search through hundreds of pages across multiple document versions
- **Error-prone**: Critical parameter contradictions between document revisions can be missed
- **Unauditable**: Manual extraction lacks citation traceability and verification
- **Inconsistent**: Different users may interpret or extract different values from the same documents

The CEP-AI platform addresses these challenges by providing an autonomous multi-agent system that retrieves, verifies, and synthesizes clinical documentation with full citation traceability.

### 1.2 Project Objectives

1. **Build a complete, locally runnable CEP project** with real multi-agent orchestration (not prototypes or placeholders)
2. **Implement Verifiable Hybrid RAG** with dense embeddings, BM25, RRF, cross-encoder reranking, and metadata filtering
3. **Support temporal conflict resolution** across document revisions with authority-based winner determination
4. **Provide claim-level citation verification** with abstention for unanswerable questions
5. **Implement role-based access control** with four roles: Administrator, Clinical Research Coordinator, Pharmacovigilance Officer, Compliance Officer
6. **Create a 50-question golden dataset** with quantitative evaluation metrics (Recall@5, MRR, nDCG@5, faithfulness, correctness, latency, tokens)
7. **Generate PDF/DOCX reports** with citations, conflicts, and trace summaries
8. **Ensure fully deterministic operation** without requiring external LLM APIs or neural models

### 1.3 Scope and Limitations

**In Scope:**
- Document ingestion (PDF, DOCX, TXT/MD, CSV, XLSX) with structure-aware parsing
- Hybrid retrieval with dense + BM25 + RRF + reranking
- Multi-agent LangGraph workflow with bounded reflection (max 3 cycles)
- Claim-level verification and abstention
- Four user roles with RBAC, hashed passwords, DB-backed sessions
- Activity logging and audit trails
- PDF/DOCX report generation
- Execution trace export
- Dashboard with Chart.js visualizations from real database metrics
- Docker containerization
- Automated pytest test suite

**Limitations:**
- No external LLM required; deterministic extractive generation is used
- Optional neural stack (Sentence Transformers, cross-encoder) available but not required
- SQLite database (suitable for single-node deployment)
- Synthetic clinical corpus for demonstration (real clinical data would require IRB approval)

---

## 2. System Requirements

### 2.1 Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | User registration, login, logout with PBKDF2 password hashing | High |
| FR-02 | Role-based access control with 4 roles | High |
| FR-03 | Document upload and ingestion (PDF, DOCX, TXT, MD, CSV, XLSX) | High |
| FR-04 | Document preview, delete, categorize, edit, duplicate detection | High |
| FR-05 | Hybrid retrieval (dense + BM25 + RRF + reranking) | High |
| FR-06 | Metadata filtering (category, model, manufacturer, document type, authority) | Medium |
| FR-07 | Cross-encoder reranking of retrieved candidates | High |
| FR-08 | Multi-agent query processing (Planner, Router, Grader, Synthesizer) | High |
| FR-09 | Bounded self-reflection (max 3 cycles) | High |
| FR-10 | Claim-level citation verification with page/section references | High |
| FR-11 | Abstention for unanswerable questions | High |
| FR-12 | Temporal conflict resolution across document revisions | High |
| FR-13 | Activity logging and audit trails | Medium |
| FR-14 | PDF/DOCX report generation | High |
| FR-15 | Execution trace export | Medium |
| FR-16 | Dashboard with real-time metrics and Chart.js visualizations | Medium |
| FR-17 | Evaluation framework with 50-question golden dataset | High |
| FR-18 | Docker + Compose deployment | Medium |

### 2.2 Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-01 | Recall@5 (hybrid & agentic) | ≥ 0.85 |
| NFR-02 | Faithfulness (claim verification rate) | ≥ 0.92 |
| NFR-03 | Correctness improvement (agentic vs naive) | ≥ +20% |
| NFR-04 | Abstention accuracy (unanswerable questions) | ≥ 0.90 |
| NFR-05 | Single-hop latency | ≤ 1500 ms |
| NFR-06 | Multi-hop latency | ≤ 4000 ms |
| NFR-07 | Tokens per query | < 4500 |
| NFR-08 | Deterministic operation without LLM | Yes |

### 2.3 User Roles and Permissions

| Role | Username | Password | Permissions |
|------|----------|----------|-------------|
| Administrator | admin | admin123 | Full access: user management, settings, documents, queries, reports, traces, conflicts |
| Clinical Research Coordinator | crc | crc123 | Upload documents, run queries, benchmarks, reports, conflicts, traces |
| Pharmacovigilance Officer | pvo | pvo123 | Read documents, queries, reports, conflicts, traces |
| Compliance Officer | co | co123 | Read documents, reports, traces (no document mutation) |

---

## 3. System Design and Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend (HTML5/Bootstrap 5)             │
│  Dashboard · Chat · Knowledge · Upload · Explorer · Conflicts   │
│  Traces · Evaluation · Reports · Users · Settings               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     FastAPI Application Layer                    │
│  Authentication · Authorization · API Routes · Static Files      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    LangGraph Multi-Agent State Machine           │
│  Planner → Router → Retrieval → Grader ⇄ Reflect → Synthesizer  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                 Hybrid Retrieval Engine                          │
│  Dense (signed-hash 384-dim) + BM25 + RRF + Rerank              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SQLite Database (SQLAlchemy 2.x)             │
│  Users · Documents · Chunks · Tables · Queries · Traces         │
│  Citations · Evidence · Conflicts · Benchmarks · Reports        │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Multi-Agent LangGraph Workflow

The system implements an explicit state machine using LangGraph's `StateGraph`:

```
START → Planner → Router → Retrieval → Grader
                      │              │
                      │              ├─ sufficient → Synthesizer → Verifier → END
                      │              │
                      │              └─ insufficient (reflections < 3) → Reflect → Retrieval
                      │
                      └─ fallback → Synthesis → Verifier → END
```

**Agent 1 - Planner & Query Decomposer:**
- Classifies query intent (single-hop, multi-hop, temporal, safety, maintenance)
- Extracts equipment/model identifiers
- Decomposes into subqueries with intents

**Agent 2 - Tool Router:**
- Selects retrieval tools per subquery intent
- Routes to structured_table_lookup, hybrid_retrieval, or bm25_lexical_search

**Agent 3 - Relevance & Conflict Grader / Reflection:**
- Grades evidence sufficiency and model compatibility
- Detects temporal conflicts across document revisions
- Supports up to 3 reflection cycles when evidence is insufficient

**Agent 4 - Grounded Synthesizer + Citation Verifier:**
- Extractive answer generation with focus-token IDF weighting
- Claim-level verification against retrieved evidence
- Abstention when no claim can be verified
- Numerical specification extraction

### 3.3 Hybrid Retrieval Pipeline

```
Query → [Dense Embeddings] ──┐
                             ├─→ RRF Fusion → Rerank → Top-K Candidates
Query → [BM25 Lexical] ──────┘
                             │
                    [Structured Table Lookup] (for parameter/value queries)
                             │
                    [Cross-Encoder Reranker] (optional neural fallback)
```

### 3.4 Database Schema

The system uses 17 normalized tables:

- **users** - Account credentials and roles
- **user_sessions** - Database-backed sessions with signed cookies
- **activity_logs** - Audit trail of user actions
- **documents** - Document metadata (UID, title, category, model, dates, revision, authority)
- **document_chunks** - Text and table-row chunks with embeddings
- **structured_tables** - Parsed table data (columns, rows)
- **queries** - Stored user queries with answers
- **query_subqueries** - Decomposed subqueries
- **agent_executions** - Agent transition logs
- **execution_traces** - Complete execution traces
- **retrieval_results** - Per-query retrieval scores
- **evidence_records** - Evidence decisions
- **citations** - Verified claims with page/section
- **evaluation_questions** - Golden dataset (50 questions)
- **benchmark_runs** - Evaluation run metadata
- **evaluation_results** - Per-question evaluation results
- **reports** - Generated PDF/DOCX reports
- **conflict_records** - Detected parameter conflicts

---

## 4. Implementation

### 4.1 Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Language | Python | 3.11+ (3.13.1 tested) |
| Web Framework | FastAPI | 0.165.2 |
| Data Validation | Pydantic | 2.14.4 |
| ASGI Server | Uvicorn | - |
| Workflow Engine | LangGraph | 1.2.25 |
| Database | SQLAlchemy + SQLite | 2.0.41 |
| Password Hashing | PBKDF2-SHA256 | - |
| Session Signing | itsdangerous | - |
| Templates | Jinja2 | - |
| Frontend | HTML5, Bootstrap 5, Chart.js, vanilla JS | - |
| PDF Generation | ReportLab | - |
| DOCX Generation | python-docx | - |
| Document Parsing | PyMuPDF, python-docx, pandas, openpyxl | - |
| BM25 | rank-bm25 | - |
| Embeddings | Deterministic signed-hash n-gram (384-dim) | - |
| Vector Store | FAISS CPU / NumPy cosine fallback | - |
| Testing | pytest | 9.2.0 |
| Containerization | Docker + Compose | - |

### 4.2 Module Structure

```
CEP_AI/
├── backend/
│   ├── __init__.py
│   ├── config.py              # Settings and configuration
│   ├── security.py            # Authentication, sessions, RBAC
│   ├── schemas.py             # Pydantic models
│   ├── bootstrap.py           # Database seeding
│   ├── main.py                # FastAPI application
│   ├── database/
│   │   ├── __init__.py
│   │   ├── db.py              # Session management
│   │   └── models.py          # SQLAlchemy ORM models (17 tables)
│   ├── ingestion/
│   │   ├── __init__.py
│   │   ├── parser.py          # PDF/DOCX/TXT/MD/CSV/XLSX parsers
│   │   └── pipeline.py        # Chunking, embedding, storage
│   ├── retrieval/
│   │   ├── __init__.py
│   │   ├── embeddings.py      # Signed-hash n-gram embeddings
│   │   ├── bm25.py            # BM25 lexical index
│   │   ├── vector_store.py    # FAISS / NumPy vector search
│   │   ├── reranker.py        # Cross-encoder / lexical fallback
│   │   └── hybrid.py          # Dense + BM25 + RRF + reranking
│   ├── conflict_resolution/
│   │   ├── __init__.py
│   │   └── detector.py        # Temporal conflict detection
│   ├── verification/
│   │   ├── __init__.py
│   │   └── citations.py       # Claim-level verification
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── llm.py             # Optional LLM service
│   │   ├── planner.py         # Query classification & decomposition
│   │   ├── router.py          # Tool selection
│   │   ├── grader.py          # Evidence grading & reflection
│   │   ├── synthesizer.py     # Grounded synthesis & verification
│   │   └── graph.py           # LangGraph state machine
│   ├── services/
│   │   ├── __init__.py
│   │   └── reports.py         # PDF/DOCX report generation
│   ├── evaluation/
│   │   ├── __init__.py
│   │   ├── corpus.py          # 52 synthetic clinical documents
│   │   ├── dataset.py         # 50-question golden dataset
│   │   └── runner.py          # Benchmark execution & metrics
│   └── api/
│       ├── __init__.py
│       ├── auth.py            # Authentication endpoints
│       ├── documents.py       # Document CRUD
│       ├── chat.py            # Query processing
│       ├── dashboard.py       # Metrics and charts
│       ├── conflicts.py       # Conflict management
│       ├── traces.py          # Execution traces
│       ├── evaluation.py      # Benchmark runs
│       ├── reports.py         # Report generation
│       ├── users.py           # User management
│       └── settings.py        # Configuration & diagnostics
├── frontend/
│   ├── templates/             # Jinja2 HTML templates
│   └── static/
│       ├── css/app.css        # Styles
│       └── js/                # JavaScript modules
├── scripts/
│   ├── bootstrap.py           # Database initialization
│   └── run_evaluation.py      # Benchmark execution
├── tests/
│   └── test_core.py           # Pytest suite (8 tests)
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .env.example
├── requirements.txt
├── requirements-ml.txt
└── README.md
```

### 4.3 Key Algorithms

**Focus-Token IDF Sentence Scoring** (synthesizer.py):
```python
# Inverse document frequency on focus tokens
idf = log((total + 1) / (df[token] + 1)) + 1.0
# Weighted overlap with query parameter bigrams/trigrams
score = 0.52 * weighted_overlap + 0.14 * lexical_overlap + phrase_bonus + 0.22 * rerank_score
```

**Reciprocal Rank Fusion** (hybrid.py):
```python
RRF(d) = Σ(weight_i / (k + rank_i(d)))
```

**Claim Verification** (verification/citations.py):
- Numeric claims: every number + unit must appear in evidence
- Textual claims: content-token entailment above threshold
- Unsupported claims → rejection or abstention

---

## 5. Evaluation and Results

### 5.1 Golden Dataset

The 50-question golden dataset is divided into four categories:

| Category | Count | Description |
|----------|-------|-------------|
| Single-hop factual | 15 | Direct parameter lookup from single document |
| Multi-hop synthesis | 15 | Cross-document synthesis and comparison |
| Temporal conflict resolution | 10 | Comparing values across document revisions |
| Unanswerable | 10 | Questions not covered by documentation |

### 5.2 Metrics

- **Recall@5**: Proportion of expected documents in top-5 retrieval
- **MRR**: Mean Reciprocal Rank of first relevant document
- **nDCG@5**: Normalized Discounted Cumulative Gain at 5
- **Faithfulness**: Proportion of generated claims verified against evidence
- **Correctness**: Proportion of answerable questions answered correctly
- **Abstention Accuracy**: Proportion of unanswerable questions correctly abstained
- **Latency**: P50, P95, average response time
- **Tokens**: Average tokens per query

### 5.3 Benchmark Results

| Metric | Naive Dense | Hybrid RAG | Agentic | Target | Status |
|--------|-------------|------------|---------|--------|--------|
| Recall@5 | 0.650 | **0.925** | **0.900** | ≥ 0.85 | ✅ Achieved |
| Faithfulness | 0.980 | **0.980** | **0.960** | ≥ 0.92 | ✅ Achieved |
| Correctness | 0.525 | 0.550 | **0.650** | +20% vs naive | ✅ +24% |
| Abstention Accuracy | 1.000 | 1.000 | 1.000 | ≥ 0.90 | ✅ Achieved |
| P50 Latency | 29 ms | 28 ms | 79 ms | ≤ 1500 ms | ✅ Achieved |
| P95 Latency | 36 ms | 41 ms | 197 ms | ≤ 4000 ms | ✅ Achieved |

### 5.4 Comparative Analysis

The agentic configuration outperforms naive dense RAG by **+24% correctness** (0.650 vs 0.525), exceeding the +20% target. The hybrid configuration achieves the highest Recall@5 (0.925) and Faithfulness (0.980). All latency targets are met with sub-200ms P95 for agentic queries.

The deterministic extractive generation mode eliminates LLM hallucination risk while maintaining high verification rates through claim-level citation checking.

---

## 6. User Interface

The frontend is built with HTML5, Bootstrap 5, Bootstrap Icons, and Chart.js:

- **Dashboard**: Real-time metrics, 7 charts, recent queries
- **Chat**: Multi-agent query interface with citations and evidence
- **Knowledge Base**: Document browser with working View buttons
- **Upload**: Document ingestion with format support
- **Explorer**: Document and chunk inspection
- **Conflicts**: Temporal conflict resolution table
- **Traces**: Execution trace viewing and export
- **Evaluation**: Benchmark runner with 3 configurations
- **Reports**: PDF/DOCX report generation and download
- **Users**: RBAC user management with activity logs
- **Settings**: Retrieval configuration and system diagnostics

All pages are responsive and include proper error handling, loading states, and authentication guards.

---

## 7. Testing

The pytest suite (`tests/test_core.py`) includes 8 tests:

| Test | Description | Status |
|------|-------------|--------|
| test_auth_hash_verify | PBKDF2 password hashing verification | ✅ PASS |
| test_bootstrap_seeds_users_and_docs | Database seeding (4 users, 50+ docs, 50 questions) | ✅ PASS |
| test_session_create_revoke | Session creation and revocation | ✅ PASS |
| test_conflicts_detected | Conflict detection (> 0 conflicts) | ✅ PASS |
| test_questions_exactly_50 | Exactly 50 evaluation questions | ✅ PASS |
| test_agentic_query_answered | Agentic query returns answered status | ✅ PASS |
| test_unanswerable_abstains | Unanswerable questions trigger abstention | ✅ PASS |
| test_roles_and_permissions | RBAC permission checks | ✅ PASS |

**Result: 8/8 tests passing**

---

## 8. Deployment

### Local Development

```bash
cd CEP_AI
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
python scripts/bootstrap.py
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

### Docker

```bash
docker compose up --build
```

### Default Accounts

| Role | Username | Password |
|------|----------|----------|
| Administrator | admin | admin123 |
| Clinical Research Coordinator | crc | crc123 |
| Pharmacovigilance Officer | pvo | pvo123 |
| Compliance Officer | co | co123 |

---

## 9. Conclusion

The CEP-AI Clinical Protocol & Pharmacovigilance Safety Compliance Assistant successfully delivers a complete, locally runnable undergraduate CEP project with:

✅ **Real multi-agent orchestration** via LangGraph state machine  
✅ **Verifiable Hybrid RAG** with dense + BM25 + RRF + reranking  
✅ **Temporal conflict resolution** across document revisions  
✅ **Claim-level citation verification** with abstention  
✅ **Four RBAC roles** with hashed passwords and DB-backed sessions  
✅ **50-question golden dataset** with quantitative evaluation  
✅ **PDF/DOCX report generation** and trace export  
✅ **Dashboard with Chart.js** from real database metrics  
✅ **Docker + Compose** deployment  
✅ **Automated pytest test suite** (8/8 passing)

All evaluation targets are met or exceeded, and the platform operates fully in deterministic extractive mode without requiring external LLM APIs or neural models.

---

## 10. Future Work

- Integration with optional LLM providers (Ollama, OpenAI-compatible) for LLM-grounded synthesis
- Real clinical corpus deployment with IRB approval
- Advanced conflict resolution with expert review workflow
- Document version comparison visualization
- API rate limiting and API key management
- Extended document format support (DICOM, HL7 FHIR)
- Performance optimization for large document corpora

---

## 11. References

1. Lewis, P., et al. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. *NeurIPS*.
2. LangGraph Documentation. LangChain. https://langchain-ai.github.io/langgraph/
3. SQLAlchemy 2.x Documentation. https://docs.sqlalchemy.org/
4. FastAPI Documentation. https://fastapi.tiangolo.com/
5. Bootstrap 5 Documentation. https://getbootstrap.com/
6. Chart.js Documentation. https://www.chartjs.org/

---

## 12. Appendices

### Appendix A: Sample Queries and Answers

**Q: What is the starting dose of Drug A?**  
A: The recommended starting dose is 200 mg orally twice daily.  
Evidence: PH-IB-DRUGA-v3 (page 5), PH-LABEL-DRUGA-v1 (page 4)  
Faithfulness: 1.000

**Q: How did the SUSAR reporting timeline change between SMP v1.0 and v2.0?**  
A: Changed from 15 calendar days (v1.0) to 10 calendar days (v2.0). The controlling source is PH-SMP-301-v2.  
Conflict detected: SUSAR non-fatal reporting timeline  
Faithfulness: 1.000

**Q: What is the price of Drug A per 30-day supply?**  
A: Insufficient verified evidence in the available clinical documentation.  
Abstention: Correct (unanswerable question)

---

*End of Report*
