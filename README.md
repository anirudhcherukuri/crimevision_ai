# Enterprise Multi-Agent AI Data Analyst & Knowledge Intelligence Platform

An enterprise-grade, production-oriented artificial intelligence platform for conversing with structured relational data and unstructured document knowledge bases through natural language.

---

## 1. Architectural Foundation & Database Strategy

> [!IMPORTANT]
> **Database Engine Abstraction**:
> **SQLite is used for zero-cost local development. Production deployment targets Amazon Aurora PostgreSQL-Compatible Serverless.**
>
> All models, queries, and SQL validation routines are designed with PostgreSQL as the target dialect. Switching between local zero-dependency development and AWS Aurora Serverless is configured purely via the `DATABASE_URL` environment variable:
>
> * **Local Development**: `DATABASE_URL=sqlite:///./enterprise_data.db`
> * **AWS Production**: `DATABASE_URL=postgresql+psycopg2://<user>:<password>@<aurora-cluster-endpoint>:5432/enterprise_db`

```mermaid
graph TD
    subgraph Local_Development ["Local Development (Zero Cost)"]
        A1[Developer Workstation] --> B1[FastAPI Backend]
        B1 --> C1[SQLAlchemy ORM]
        C1 --> D1[(SQLite Local Engine\nWAL Mode)]
    end

    subgraph AWS_Production ["AWS Production (Serverless)"]
        A2[Enterprise Web User] --> B2[Amazon API Gateway / Lambda]
        B2 --> C2[LangGraph Supervisor]
        C2 --> D2[SQLAlchemy Connection Pool]
        D2 --> E2[(Amazon Aurora Serverless\nPostgreSQL-Compatible)]
        C2 --> F2[Amazon Bedrock Foundation Models]
        C2 --> G2[Amazon S3 + Vector Store]
    end
```

---

## 2. Platform Capabilities Roadmap

| Phase | Module | Scope | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1** | **Foundation & Scaffolding** | Engine-agnostic database, 10k customers, 100+ products, 22k+ orders, SQL Guard, FastAPI, React + Tailwind dashboard | **COMPLETED & VERIFIED** |
| **Phase 2** | **Bedrock Integration** | AWS Bedrock SDK, resilient multi-model client, streaming chat API | *Upcoming* |
| **Phase 3** | **RAG Pipeline** | S3 document upload, chunking, embeddings, vector store, strict citations | *Upcoming* |
| **Phase 4** | **SQL Agent** | Schema discovery, Text-to-PostgreSQL, safety validation, execution | *Upcoming* |
| **Phase 5** | **Multi-Agent Orchestration** | LangGraph Supervisor, Analysis Agent, Visualization Agent, Report Agent | *Upcoming* |
| **Phase 6** | **Security & Guardrails** | Prompt injection protection, strict tool permissions, rate limiting | *Upcoming* |
| **Phase 7** | **Evaluation Suite** | 60+ test cases (SQL, RAG, Adversarial), retrieval accuracy, citations | *Upcoming* |
| **Phase 8** | **AWS Cloud Infrastructure** | Terraform IaC (Lambda, API Gateway, DynamoDB, S3, IAM, CloudWatch) | *Upcoming* |
| **Phase 9** | **Production Polish** | Full UX polish, responsive data grids, PDF/Markdown report export | *Upcoming* |

---

## 3. Database Schema Overview

The database contains synthetic enterprise business transactions generated across multiple regions (NA, EU, APAC, India, LATAM, MEA) spanning 2023–2026:

* **`regions`**: Global operating branches and regional leaders.
* **`employees`**: Account executives, sales leaders, and solutions architects.
* **`customers`**: 10,000+ enterprise accounts categorized by segment (Enterprise, Mid-Market, SMB).
* **`products`**: 100+ cloud infrastructure, machine learning, analytics, and security SKUs.
* **`orders`**: 22,000+ customer orders with realistic seasonal variance.
* **`order_items`**: 55,000+ detailed line items calculating quantities, unit prices, discounts, and item totals.

---

## 4. SQL Safety & Security Layer (`SQL Guard`)

Before any query is sent to the database:
1. **AST Tokenization**: `sqlparse` parses query into syntax trees.
2. **Statement Isolation**: Rejects multiple/stacked queries (e.g. `SELECT 1; DROP TABLE customers;`).
3. **Strict Whitelist**: Permitted statements are strictly `SELECT`. Any DDL/DML (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`, `CREATE`, `GRANT`, `REVOKE`) is blocked.
4. **Table Boundary**: Queries can only touch verified enterprise schema tables.
5. **Memory DoS Protection**: Clamps or adds a safe `LIMIT` (default 500 rows).

---

## 5. Quickstart (Local Development)

### Prerequisites
* Python 3.11+
* Node.js v18+ & npm

### Backend Setup
```bash
cd backend
python -m venv .venv

# Activate virtual environment
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Seed the high-volume database
python -m app.database.seed

# Run automated tests
pytest -v

# Start FastAPI server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
FastAPI documentation will be available at `http://localhost:8000/docs`.

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
Frontend interface will be available at `http://localhost:5173`.
