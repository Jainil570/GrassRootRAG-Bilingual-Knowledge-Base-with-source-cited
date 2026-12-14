<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:064e3b,100:10b981&height=180&section=header&text=GrassRootRAG&fontSize=48&fontColor=ffffff&animation=fadeIn" alt="GrassRootRAG" width="100%" />

# GrassRootRAG

### Bilingual Knowledge Intelligence for Grassroots Innovation

Transform fragmented research documents and real-world innovation records into searchable, evidence-backed answers — in English and Hindi.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-111827?style=for-the-badge)

![RAG](https://img.shields.io/badge/Hybrid_RAG-RRF-059669?style=flat-square)
![Embeddings](https://img.shields.io/badge/BGE--M3-1024_dimensions-059669?style=flat-square)
![Languages](https://img.shields.io/badge/Languages-English_%7C_Hindi-059669?style=flat-square)
![Evaluation](https://img.shields.io/badge/Reported_checks-23%2F23-059669?style=flat-square)

[Demo](#demo) · [Features](#key-features) · [Architecture](#system-architecture) · [Setup](#local-setup) · [Evaluation](#evaluation) · [Documentation](#documentation)

</div>

---

## What is GrassRootRAG?

Grassroots innovation knowledge is often scattered across newsletters, presentations and institutional websites. Inconsistent spellings, multilingual documents and incomplete metadata make conventional search difficult. A general-purpose language model can compound the problem by supplying plausible but unsupported details.

GrassRootRAG is a domain-specific retrieval-augmented generation system built around the Grassroots Innovation Augmentation Network (GIAN) knowledge collection. It combines document engineering, multilingual search, structured entity relationships and evidence validation in one pipeline.

Rather than treating every question as a text-generation task, the system can answer certain questions directly from structured records, generate responses from retrieved evidence when appropriate, or decline when evidence is inadequate.

<div align="center">

| Student projects | Presentation slides | Source collections | Embedding dimensions |
| :---: | :---: | :---: | :---: |
| **640** | **94** | **3** | **1024** |

</div>

---

## Demo

Explore the [demo recording and screenshots](https://github.com/Jainil570/GrassRootRAG-Bilingual-Knowledge-Base-with-source-cited#readme) through the project documentation, or browse the [UI screenshots](docs/screenshots/) and [recorded evaluation examples](evaluation/EVALUATION_EXAMPLES.md).

The Streamlit interface exposes answer status, response latency, retrieval rankings, validation details, source passages and the system prompt. Hindi source text and image transcriptions can also be inspected when available.

---

## Key Features

| Feature | What it does |
| --- | --- |
| Bilingual retrieval | Accepts Hindi and English questions and searches a multilingual corpus. |
| Hybrid search | Combines semantic similarity, full-text matching and entity evidence. |
| Relationship-aware retrieval | Finds supporting passages through curated links between people, organizations and innovations. |
| Reciprocal Rank Fusion | Merges ranked candidate lists without requiring identical scoring scales. |
| Hindi document repair | Reconstructs damaged Devanagari text and retains the original alongside translations. |
| Entity resolution | Handles aliases and spelling differences without automatically merging similar identities. |
| Structured answer paths | Uses database queries for project lists, identity comparisons and other supported question types. |
| Evidence gating | Avoids model generation when retrieval does not provide adequate support. |
| Answer verification | Checks citations, names and numerical claims; retries or removes unsupported content. |
| Source attribution | Builds references from stored metadata rather than asking the model to invent bibliographic details. |
| Conflict awareness | Preserves contradictory facts and spelling variants with their respective evidence. |
| Local inference | Uses Ollama for embeddings and answer generation. |
| Explainable interface | Makes retrieved passages and verification results visible to users. |

---

## Knowledge Sources

| Collection | Content | Processing approach |
| --- | --- | --- |
| 51st Shodhyatra | Two Honey Bee newsletter articles (2024) | Column-aware extraction and article-level separation |
| 53rd Shodhyatra | Hindi presentation, 94 slides (2025) | Text-layer repair, translation and slide-level provenance |
| GIAN Nidhi | 640 student innovation projects | Website data collection, normalization and institution reconciliation |

See [source acquisition instructions](sources/README.md), the [analysis report](docs/DATA_ANALYSIS_REPORT.md) and the [processed project dataset](data/processed/gian_nidhi_projects.csv).

---

## System Architecture

```mermaid
flowchart TD
    A[Honey Bee articles] --> D[Extraction and cleaning]
    B[Hindi presentation] --> D
    C[GIAN Nidhi records] --> D
    D --> E[Chunks and provenance]
    D --> F[Entities and relationships]
    E --> G[BGE-M3 embeddings]
    G --> H[(PostgreSQL + pgvector)]
    F --> H
    E --> H
    I[English or Hindi question] --> J[Query understanding]
    J --> K[Hybrid retrieval and RRF]
    H --> K
    K --> L{Evidence sufficient?}
    L -->|No| M[Insufficient information]
    L -->|Yes| N{Structured answer available?}
    N -->|Yes| O[Database-backed answer]
    N -->|No| P[Ollama generation]
    P --> Q[Answer verification]
    Q --> R[Metadata-based attribution]
    O --> R
    R --> S[Streamlit or CLI response]
    M --> S
```

## How it Works

### 1. Data engineering

The ingestion workflow collects website records, cleans duplicates and formatting issues, extracts PDF content and assembles a corpus with stable source identifiers. Curated entities, mentions and relationships provide a second layer of searchable information beyond raw passages.

### 2. Hybrid retrieval

```mermaid
flowchart LR
    A[Question] --> B[Dense vector search]
    A --> C[Lexical search]
    A --> D[Entity matching]
    D --> E[Relationship evidence]
    B --> F[Reciprocal Rank Fusion]
    C --> F
    D --> F
    E --> F
    F --> G[Ranked evidence]
```

Dense retrieval uses cosine similarity with multilingual BGE-M3 vectors. PostgreSQL text search captures literal terms and names, while alias matching and curated links bring in relevant evidence that similarity alone may miss.

### 3. Answer routing and verification

The system checks evidence before invoking the language model. Supported structured questions use direct database-backed logic; other questions use numbered excerpts as model context. A validation stage checks generated factual claims against their references and can correct citations, regenerate or discard unsupported sentences.

### 4. Source attribution

Responses include references to the underlying article, slide or project record. Metadata supplies the source locator and relevant context. Missing authorship, ambiguous identities and conflicting source values are retained as uncertainties rather than silently resolved.

---

## Tech Stack

### Application

| Layer | Technology |
| --- | --- |
| Language | Python 3.10+ |
| Web interface | Streamlit |
| CLI | Python command-line scripts |
| Data presentation | pandas |

### Data & AI

| Layer | Technology |
| --- | --- |
| Embedding model | BAAI/bge-m3 via Ollama |
| Vector dimensions | 1024 |
| Default answer model | Qwen2.5 7B Instruct Q4_K_M |
| Model runtime | Ollama |
| Relational database | PostgreSQL |
| Vector search | pgvector / HNSW |
| Lexical search | PostgreSQL full-text search |
| Fuzzy matching | RapidFuzz |
| Rank fusion | RRF |
| Database driver | psycopg |

### Infrastructure

| Layer | Technology |
| --- | --- |
| Local database | Docker / pgvector PostgreSQL 17 image |
| Shared database | Neon PostgreSQL |
| Configuration | `.env` |

---

## Project Structure

```text
GrassRootRAG/
├── gian_kb/
│   ├── scrape_gian_nidhi.py   # Website ingestion
│   ├── clean_gian_nidhi.py    # Record normalization
│   ├── extract_pdfs.py       # Document extraction
│   ├── devanagari.py         # Hindi text repair
│   ├── build_kb.py           # Knowledge-base construction
│   ├── embed.py              # Embedding generation and cache
│   ├── db.py                 # Database initialization and loading
│   ├── retrieval.py          # Hybrid retrieval and entity linking
│   ├── rag.py                # Answer routing and validation
│   ├── llm.py                # Ollama integration
│   └── config.py             # Runtime configuration
├── data/
│   ├── raw/                  # Original collected records
│   ├── interim/              # Extracted document content
│   ├── curated/              # Reviewed entities and relationships
│   └── processed/            # Search-ready data and vectors
├── docs/                     # Reports, screenshots and system details
├── evaluation/               # Questions and recorded results
├── examples/                 # Database query example
├── sources/                  # Source acquisition instructions
├── sql/                      # Schema and SQL examples
├── app.py                    # Streamlit entry point
├── ask.py                    # CLI question answering
├── evaluate.py               # Evaluation runner
├── run_pipeline.py           # End-to-end ingestion
├── .env.example
└── requirements.txt
```

---

## Local Setup

### Prerequisites

- Python 3.10 or newer
- [Ollama](https://ollama.com/) installed and running
- Docker for a local database, or access to the shared Neon database
- Source PDFs for a full ingestion run

### 1. Clone the repository

```bash
git clone https://github.com/Jainil570/GrassRootRAG-Bilingual-Knowledge-Base-with-source-cited.git
cd GrassRootRAG-Bilingual-Knowledge-Base-with-source-cited
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
Copy-Item .env.example .env
```

macOS / Linux:

```bash
source .venv/bin/activate
cp .env.example .env
```

```bash
pip install -r requirements.txt
```

### 2. Download the models

```bash
ollama pull bge-m3
ollama pull qwen2.5:7b-instruct-q4_K_M
```

### 3. Configure the database

**Option A — Shared database:** follow [DATABASE_ACCESS.md](docs/DATABASE_ACCESS.md) and set `DATABASE_URL` in `.env`. The read-only database supports querying without rebuilding the corpus. Skip step 4.

**Option B — Local database:**

```bash
docker run -d --name gian-pgvector -e POSTGRES_USER=gian -e POSTGRES_PASSWORD=gian_local_dev -e POSTGRES_DB=gian_kb -p 5433:5432 pgvector/pgvector:pg17
```

Configure `.env` for local development:

```dotenv
DATABASE_URL=postgresql://gian:gian_local_dev@localhost:5433/gian_kb
OLLAMA_URL=http://127.0.0.1:11434
EMBED_MODEL=bge-m3
LLM_MODEL=qwen2.5:7b-instruct-q4_K_M
```

These database credentials are local development defaults only. Do not commit private credentials or expose the development database publicly.

### 4. Build the knowledge base (local database only)

Obtain the original PDFs using [sources/README.md](sources/README.md) before running:

```bash
python run_pipeline.py
```

Optional pipeline modes:

| Command | Purpose |
| --- | --- |
| `python run_pipeline.py --skip-scrape` | Reuse existing raw website data |
| `python run_pipeline.py --skip-db` | Produce processed artifacts without loading the database |
| `python run_pipeline.py --create-reader` | Also create a read-only database role using configured reader credentials |

### 5. Launch the application

```bash
streamlit run app.py
```

Open **http://localhost:8501** in your browser.

Or use the CLI:

```bash
python ask.py "Who developed the thornless Khejri?"
```

---

## Example Questions

| Question | Capability demonstrated |
| --- | --- |
| Who developed the thornless Khejri, and are the spellings consistent? | Cross-document name comparison |
| Which organizations are associated with both Shodhyatras? | Relationship intersection |
| List student projects related to helmets and their institutions. | Structured project search |
| नूरजहां आम का वजन कितना होता है? | Hindi question answering |
| Who won the Cricket World Cup in 2011? | Out-of-domain refusal |

See the [full recorded answers](evaluation/EVALUATION_EXAMPLES.md) for citations and evidence.

---

## Evaluation

<div align="center">

| Total checks | Answerable cases | Refusal cases |
| :---: | :---: | :---: |
| **23 / 23** | **18 / 18** | **5 / 5** |

</div>

These are the repository's reported results for its curated evaluation set, not a claim of universal accuracy. The project documentation reports matching results on the local and shared databases.

The test set exercises factual retrieval, Hindi questions, conflicting information, identity ambiguity, source attribution and questions lacking sufficient evidence.

Run the evaluation with the configured database and models:

```bash
python evaluate.py
```

Explore [test questions](evaluation/questions.json), [results](evaluation/results.json) and [answer examples](evaluation/EVALUATION_EXAMPLES.md).

---

## Documentation

| Resource | Description |
| --- | --- |
| [Data Analysis Report (PDF)](docs/DATA_ANALYSIS_REPORT.pdf) | Source structure, data quality, linking and cleaning decisions |
| [Data Analysis Report (Markdown)](docs/DATA_ANALYSIS_REPORT.md) | Text version of the analysis |
| [System specification](docs/SYSTEM.md) | Model configuration, retrieval, verification and complete prompt |
| [Database access](docs/DATABASE_ACCESS.md) | Shared read-only database instructions |
| [SQL examples](sql/example_queries.sql) | Direct database queries |
| [Python database example](examples/query_db.py) | Programmatic retrieval |
| [Sample vector records](data/processed/sample_vector_records.jsonl) | Embedding and metadata examples |
| [Demo script](docs/DEMO_SCRIPT.md) | Walkthrough plan |
| [Screenshots](docs/screenshots/) | Application evidence |

---

## Limitations

GrassRootRAG is bounded by the supplied corpus and the quality of its extraction and curation. Its verification rules reduce unsupported claims but do not guarantee factual correctness for every possible question. Similar names and incomplete records may require human review. The local model requires adequate hardware, and the shared database depends on external availability.

---

<div align="center">

**GrassRootRAG — Making grassroots knowledge discoverable, multilingual and traceable.**

[Back to top](#grassrootrag)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:064e3b,100:10b981&height=100&section=footer" width="100%" alt="" />

</div>
