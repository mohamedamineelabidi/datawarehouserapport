# Project Report — Job Intelligent

> **Version:** 1.0
> **Date:** May 2026
> **Repository:** `Ridadata/job-intelligent`
> **Working branch analysed:** `feature/amine-dev`
> **Document type:** Architecture & Engineering Report

---

## Table of Contents

1. Executive Summary
2. Context and Motivation
3. Project Objectives
4. Scope of the Project
5. Global Architecture
6. Data Architecture (Bronze → Silver → Gold)
7. Database Design
8. Backend Architecture
9. Frontend Architecture
10. NLP and Matching Engine
11. ETL / ELT Pipeline
12. Analytics and BI Layer
13. Deployment and Infrastructure
14. Supabase Quota and Professional Mitigation Strategy
15. Architecture Decision Records (ADRs)
16. Software Engineering Best Practices
17. Limitations
18. Future Improvements
19. Conclusion
20. Repository Evidence

---

## 1. Executive Summary

**Job Intelligent** is an AI-powered SaaS platform that centralizes data-related job opportunities (Data Engineer, Data Scientist, Machine Learning Engineer, BI Analyst, Data Analyst, Cloud / DevOps for data) and provides intelligent **job-to-candidate matching** through a combination of natural language processing, sentence embeddings, and vector similarity search.

The system is implemented as a **modular monolith** organized around four cooperating concerns:

- A **data platform** that ingests offers from public job APIs (Adzuna, JSearch, France Travail) and complements them with Scrapy spiders (Rekrute, Emploi.ma), normalizes them in a **Bronze → Silver → Gold medallion architecture**, and produces analytical, matching-ready datasets.
- A **FastAPI backend** that exposes a versioned REST API (`/api/v1`) organized in a strict *router → service → repository* layering, with JWT authentication, Redis caching, rate limiting, and a Pydantic-based settings layer.
- A **React + TypeScript single-page application** that lets candidates manage their profile, upload a CV, search and save jobs, view recommendations, and inspect a personal *skill-gap* analysis.
- An **AI services module** providing batch embedding generation (`all-MiniLM-L6-v2`, 384 dimensions), a four-signal scoring engine (skills, embedding, seniority, location), an explainability layer, and a CV parsing pipeline backed by spaCy.

The whole platform runs on **Supabase / PostgreSQL 15 with `pgvector`**, and a parallel **local PostgreSQL** snapshot powers Power BI dashboards in a cost-controlled way that decouples analytical workloads from the operational database.

The technical contribution of this project lies less in any individual component than in their **disciplined integration**: a single, source-agnostic ingestion contract; a strict medallion data model; vector search co-located with relational data; and an explainable matching engine whose weights and signals are visible to both the API and the end user.

---

## 2. Context and Motivation

The data job market is one of the most fragmented segments of online recruitment. A candidate looking for "Data Engineer" positions in Morocco, France, or remotely across Europe must routinely consult half a dozen platforms — Indeed, LinkedIn, Welcome to the Jungle, France Travail, Rekrute, Emploi.ma — each with its own filters, normalization quirks, and incomplete skill taxonomy. Worse, traditional keyword-based matching cannot distinguish a candidate skilled in *"data modelling for Snowflake"* from one whose résumé only mentions *"dbt with Snowflake"*, even though both are functionally equivalent on a daily basis.

This fragmentation creates three operational problems:

1. **Discovery cost.** Candidates spend disproportionate effort cross-checking near-duplicate offers from multiple sources.
2. **Semantic loss.** Keyword filters cannot capture closely related but lexically distinct skills (e.g., `Apache Beam` ↔ `Dataflow`, `Sklearn` ↔ `scikit-learn`).
3. **Lack of feedback.** Existing job boards rarely tell a candidate *why* they were recommended an offer or *what skill* they are missing.

The motivation for Job Intelligent is therefore to deliver a **unified, semantic, and explainable** job-matching surface dedicated to data professionals — one that not only centralizes offers but also gives candidates actionable insight into their position on the market.

---

## 3. Project Objectives

### 3.1 Functional Objectives

- Centralize data-related job offers from multiple public APIs and complementary scraping sources into a single normalized catalogue.
- Allow candidates to register, manage a structured profile, and upload a CV (PDF / DOCX) whose content enriches the profile automatically.
- Provide a list of personalized job recommendations with a transparent score breakdown and a list of matched / missing skills.
- Provide a **skill-gap** analysis that aggregates market demand against the candidate's profile and surfaces the most impactful skills to acquire next.
- Provide a semantic free-text search (`/api/v1/search?q=…`) that returns offers ranked by vector similarity rather than keyword overlap alone.

### 3.2 Technical Objectives

- Adopt a **medallion** data architecture (Bronze, Silver, Gold) to separate raw ingestion, validated normalization, and analytical enrichment with explicit immutability boundaries.
- Keep vector search **co-located with relational data** using `pgvector` to avoid an additional dedicated vector database.
- Enforce a **layered backend** (router → service → repository → database) with strict typing and explicit configuration.
- Make ingestion **source-agnostic**: every source — API or spider — must normalize to the same `JobItem` contract before reaching Bronze.
- Orchestrate the full pipeline through **Apache Airflow** with idempotent stages, run logging, and quality assertions.
- Build the platform as a **modular monolith on Docker Compose** to keep operational complexity proportional to the project scope.

### 3.3 Business / Product Objectives

- Demonstrate a credible MVP for an AI-driven recruitment vertical, deployable on a single small server.
- Keep cloud costs predictable by leveraging Supabase's free tier for development and a local PostgreSQL snapshot for analytical workloads.
- Produce a Power BI semantic model from the Gold layer to support market analysis (skill demand, salary distribution, source mix, contract mix, geographic distribution).
- Generate a documented, reproducible engineering artefact (architecture, ADRs, schema, tests, deployment) suitable for academic defence and technical review.

---

## 4. Scope of the Project

### 4.1 Implemented

- Database schema: 14+ tables, 9 numbered SQL migrations (`sql/001` to `sql/009`), pgvector HNSW index, materialized views, RPC functions for vector search.
- Ingestion: 3 API clients (Adzuna, JSearch, France Travail) and 2 Scrapy spiders (Rekrute, Emploi.ma).
- ETL: Bronze upsert with `(source_id, external_id)` deduplication, Silver transformation (validation, skill extraction, normalization, data-domain filtering, Jaccard deduplication, taxonomy), Gold enrichment (embeddings, seniority, dedup key).
- Orchestration: a single Airflow DAG (`job_etl_dag.py`) scheduled every 6 hours, with retries, max-active-runs guard, and per-stage logging in `pipeline_runs`.
- AI services: batch Sentence-BERT embeddings, four-signal scoring engine, explanation generator, skill-gap aggregator, spaCy-based skill extractor, CV parser (PyPDF2 / python-docx) with profile enrichment.
- Backend: 7 routers, 7 services, 5 repositories, JWT authentication (HS256 + bcrypt), CORS, rate limiting, request-ID middleware, global error handler.
- Frontend: 11 pages, ~10 reusable components, ~10 custom hooks, 3 Zustand stores, Tailwind + Shadcn UI, TanStack Query for all server state.
- Analytics: 5 materialized views, a star schema specification, DAX measures, a CSV export script, and two Power BI pages live (Market Overview and Salary Analysis).
- Tests: API client tests, embeddings, NLP, ETL transform / enrich, recommendation flow, data coherence, plus an integration suite.

### 4.2 Planned Improvements (visible in repository as backlog / partial work)

- Welcome to the Jungle spider (declared as planned, not yet implemented).
- Token-refresh endpoint and `/auth/me` hydration on app start.
- CV storage migration from local disk to Supabase Storage / S3.
- Admin pages backed by live data (`/admin/pipeline-runs`, `/admin/users`).
- Power BI pages 2 (Skills & Seniority Deep Dive) and 4 (Pipeline & Data Quality).
- GitHub Actions CI (Ruff + Pytest).
- Automated alerting on Airflow failure.

### 4.3 Out of Scope (current iteration)

- Mobile native applications.
- Employer-side portal (job posting, applicant tracking).
- Payment / subscription handling.
- Realtime websocket features.
- Production-grade Kubernetes deployment, Kafka streaming, or Spark batch processing — explicitly excluded in favour of a smaller, more maintainable stack.

---

## 5. Global Architecture

Job Intelligent is implemented as a **modular monolith** in which clearly bounded modules communicate either through in-process imports (AI services from the backend) or through the database (ETL writes; backend reads). There is no inter-service network call inside the platform, which keeps operational complexity low.

The global architecture is summarized below.

```mermaid
graph TD
    subgraph Sources["External Sources"]
        A1[Adzuna API]
        A2[JSearch / RapidAPI]
        A3[France Travail API]
        S1[Rekrute Spider]
        S2[Emploi.ma Spider]
    end

    subgraph DataPlatform["Data Platform (Airflow every 6h)"]
        ING[ingest.py<br/>Bronze upsert]
        TRA[transform.py<br/>Silver normalize]
        ENR[enrich.py<br/>Gold embeddings]
        MV[Refresh<br/>Materialized Views]
    end

    subgraph DB["Supabase PostgreSQL 15 + pgvector"]
        B[(raw_job_offers<br/>Bronze)]
        S[(job_offers<br/>Silver)]
        G[(dw_job_offers<br/>Gold)]
        C[(candidate_profiles<br/>cv_documents<br/>saved_jobs)]
        P[(pipeline_runs<br/>recommendation_history)]
    end

    subgraph AI["AI Services (library)"]
        EMB[embedding/generator]
        SCO[matching/scorer]
        EXP[matching/explainer]
        GAP[matching/skill_gap]
        CVP[cv_parser]
    end

    subgraph Backend["FastAPI Backend /api/v1"]
        R[Routers]
        SV[Services]
        RP[Repositories]
        MW[Middleware<br/>JWT, Rate-limit, CORS]
    end

    subgraph Cache["Redis"]
        RC[(Cache)]
    end

    subgraph Front["React SPA (Vite + TanStack Query)"]
        UI[Pages & Hooks]
    end

    subgraph BI["Analytics"]
        BP[Local PostgreSQL Snapshot]
        PB[Power BI Dashboards]
    end

    A1 --> ING
    A2 --> ING
    A3 --> ING
    S1 --> ING
    S2 --> ING

    ING --> B
    B --> TRA --> S
    S --> ENR --> G
    G --> MV
    MV --> P

    Backend --> AI
    Backend --> DB
    Backend --> Cache
    UI --> Backend

    DB --> BP --> PB
```

Three properties of this architecture are worth highlighting:

- **The database is the single source of truth.** Redis is strictly a cache; every cached value can be rebuilt from the database. The frontend never touches the database directly.
- **AI services are imported as a library**, not exposed as a separate API. This avoids the operational overhead of an additional service while keeping AI logic isolated in its own Python package (`ai_services/`).
- **The analytics path is intentionally separated** from the operational path (see §14). Power BI consumes either a local PostgreSQL snapshot or CSV exports of the Gold layer, never the live Supabase project, so analytical refreshes do not impact application latency or egress.

---

## 6. Data Architecture

The data platform follows a **medallion** (also known as multi-hop or Bronze / Silver / Gold) layering, popularized in the lakehouse community. It maps cleanly onto a relational store such as PostgreSQL when each tier is materialized as its own table and the transitions between tiers are codified as ETL jobs.

```mermaid
flowchart LR
    A[APIs + Spiders<br/>normalized JobItem] -->|upsert by<br/>source_id, external_id| B[(raw_job_offers<br/><b>Bronze</b><br/>immutable raw JSON)]
    B -->|Pydantic validate<br/>spaCy skill extraction<br/>contract normalization<br/>data-domain filter<br/>Jaccard dedup| S[(job_offers<br/><b>Silver</b><br/>validated, normalized)]
    S -->|Sentence-BERT 384d<br/>seniority classifier<br/>taxonomy mapping<br/>demand score| G[(dw_job_offers<br/><b>Gold</b><br/>analytics + matching)]
    G -->|REFRESH| MV[(Materialized Views<br/>mv_offers_by_skill<br/>mv_salary_by_role<br/>mv_offers_by_location<br/>mv_market_trends<br/>mv_top_companies)]
    G -->|pgvector HNSW<br/>match_job_offers RPC| API[FastAPI Recommendations]
    MV --> PBI[Power BI / CSV export]
```

### 6.1 Bronze — `raw_job_offers`

The Bronze layer stores every record exactly as received from each source. The `raw_json` column preserves the full original payload as JSONB so that downstream transformations are always reproducible.

- **Immutability**: rows are never modified after insertion. Re-ingestion of an existing offer is implemented as an upsert that sets `processed = false`, allowing the Silver job to re-run on it.
- **Deduplication key**: `(source_id, external_id)` is unique by constraint; the `external_id` is mandatory for every source.
- **Indexing**: a partial B-tree index on `processed = false` keeps incremental processing cheap.

### 6.2 Silver — `job_offers`

The Silver layer is the first place where the data is trustworthy. It contains validated, normalized, and filtered offers in a stable schema.

Transformations applied in this tier:

1. **Schema validation** via Pydantic (`etl/validation.py`).
2. **Skill extraction** with spaCy `fr_core_news_md` plus pattern matching against a canonical skill dictionary (`etl/skills_canonical.json`).
3. **Skill normalization** through alias resolution (e.g., `"sklearn"` → `"scikit-learn"`).
4. **Data-domain filtering**: title and description are matched against a regex of data-related keywords; non-data offers are dropped (`etl/transform.py`).
5. **Contract normalization**: 20+ aliases mapped to the canonical set `{CDI, CDD, Freelance, Stage, Alternance, Autre}`.
6. **Cross-source deduplication** via Jaccard similarity on `title + company` (`etl/dedup.py`).
7. **Taxonomy classification** into `data_engineering`, `data_science`, `machine_learning`, `analytics`, `cloud`, `devops`, `software_engineering`, `other` (`etl/taxonomy.py`).
8. **Quality checks**: NULL-rate, array-length, and outlier assertions (`etl/quality_checks.py`).

### 6.3 Gold — `dw_job_offers`

The Gold layer is the **analytical and matching-ready** representation. It carries the embedding vector, the standardized title, the seniority level, the tech stack, a demand score, and a cross-source dedup key.

Enrichments applied in this tier:

- **Embedding generation** with Sentence-BERT `all-MiniLM-L6-v2` (384 dimensions). Input template: `"{title}. {description}. Skills: {tech_stack_joined}"`.
- **Seniority inference** from years requirements and lexical cues (Junior / Mid / Senior).
- **Demand score** computed from skill-frequency aggregations.
- **HNSW index** on `embedding` with `vector_cosine_ops`, `m = 16`, `ef_construction = 64`, which gives sub-second approximate nearest-neighbour search.

### 6.4 Why this matters

This three-tier separation is not a stylistic choice — it imposes contracts that make the pipeline **debuggable and reproducible**:

- Any malformed source row is captured in Bronze rather than silently dropped.
- Any business rule change (e.g., a new contract type alias) is replayed by truncating Silver and re-running the Silver job, without re-scraping.
- Any change to the embedding model is replayed by truncating Gold and re-running the Gold job, without touching Silver.
- Analytical queries only touch Gold and the materialized views, so OLTP latency is unaffected by BI workloads.

This is essentially lakehouse thinking applied inside an OLTP database, which suits a project of this size far better than introducing a separate data lake.

---

## 7. Database Design

The schema is defined in nine numbered SQL migration files under `sql/`. They are idempotent (`CREATE TABLE IF NOT EXISTS`, `ON CONFLICT DO NOTHING`) so that the project can be set up from scratch by replaying them in order.

### 7.1 Logical Groups

| Group | Tables | Purpose |
|---|---|---|
| Sources & ingestion log | `sources`, `scraping_logs` | Source registry and per-run technical log. |
| Bronze | `raw_job_offers` | Immutable raw ingestion. |
| Silver | `job_offers` | Validated, normalized offers. |
| Gold | `dw_job_offers` | Embeddings, seniority, tech stack, demand score. |
| Identity & profile | `users`, `candidate_profiles`, `cv_documents` | Authentication and candidate domain. |
| Product features | `saved_jobs`, `applications` | Save / track per candidate. |
| AI feedback | `recommendation_history` | Logs every recommendation event for future learning-to-rank. |
| Observability | `pipeline_runs` | Per-stage, per-DAG-run telemetry. |
| Legacy (historical) | `candidates`, `recommendations` | Earlier flat model from `sql/001_schema.sql`, superseded by `candidate_profiles` and `recommendation_history` in later migrations *(inferred from migration history)*. |

### 7.2 Entity-Relationship Diagram

```mermaid
erDiagram
    SOURCES ||--o{ RAW_JOB_OFFERS : "scrapes"
    SOURCES ||--o{ JOB_OFFERS : "produces"
    SOURCES ||--o{ SCRAPING_LOGS : "logs"
    RAW_JOB_OFFERS ||--o| JOB_OFFERS : "normalized to"
    JOB_OFFERS ||--|| DW_JOB_OFFERS : "enriched as"

    USERS ||--o| CANDIDATE_PROFILES : "owns"
    CANDIDATE_PROFILES ||--o{ CV_DOCUMENTS : "uploads"
    CANDIDATE_PROFILES ||--o{ SAVED_JOBS : "saves"
    CANDIDATE_PROFILES ||--o{ APPLICATIONS : "applies"
    CANDIDATE_PROFILES ||--o{ RECOMMENDATION_HISTORY : "receives"

    JOB_OFFERS ||--o{ SAVED_JOBS : "saved as"
    JOB_OFFERS ||--o{ APPLICATIONS : "applied to"
    JOB_OFFERS ||--o{ RECOMMENDATION_HISTORY : "recommended as"

    SOURCES {
        uuid id PK
        text name UK
        text base_url
        timestamptz last_scraped_at
    }
    RAW_JOB_OFFERS {
        uuid id PK
        uuid source_id FK
        text external_id
        jsonb raw_json
        timestamptz scraped_at
        bool processed
    }
    JOB_OFFERS {
        uuid id PK
        uuid source_id FK
        uuid raw_offer_id FK
        text title
        text company
        text location
        text contract_type
        float salary_min
        float salary_max
        text_array required_skills
        text description
        timestamptz published_at
    }
    DW_JOB_OFFERS {
        uuid id PK
        uuid offer_id FK,UK
        vector384 embedding
        text normalized_title
        text seniority_level
        text_array tech_stack
        float demand_score
    }
    USERS {
        uuid id PK
        text email UK
        text password_hash
        text role
        bool is_active
    }
    CANDIDATE_PROFILES {
        uuid id PK
        uuid user_id FK,UK
        text name
        text title
        text_array skills
        int experience_years
        text education_level
        text location
        float salary_expectation
        text_array preferred_contract_types
        int profile_completeness
        vector384 embedding
    }
    CV_DOCUMENTS {
        uuid id PK
        uuid candidate_id FK
        text file_path
        text file_type
        text raw_text
        text_array parsed_skills
        int parsed_experience
        text parsing_status
    }
    SAVED_JOBS {
        uuid id PK
        uuid candidate_id FK
        uuid job_offer_id FK
        timestamptz saved_at
    }
    APPLICATIONS {
        uuid id PK
        uuid candidate_id FK
        uuid job_offer_id FK
        text status
        timestamptz applied_at
    }
    RECOMMENDATION_HISTORY {
        uuid id PK
        uuid candidate_id FK
        uuid job_offer_id FK
        float similarity_score
        jsonb score_breakdown
        text action
    }
```

### 7.3 Materialized Views and Functions

Five materialized views, defined in `sql/003_materialized_views.sql`, encapsulate the most-queried analytical aggregates and are refreshed by the function `refresh_all_analytics_views()` at the end of each Airflow run:

| View | Purpose |
|---|---|
| `mv_offers_by_skill` | Volume of offers per skill, per week. |
| `mv_salary_by_role` | Salary ranges per normalized title and contract type. |
| `mv_offers_by_location` | Volume per city / region. |
| `mv_market_trends` | Volume over time per source. |
| `mv_top_companies` | Most active hiring companies. |

Two RPC functions implement vector search inside the database (`sql/002_functions.sql`, `sql/007_recommendation_history.sql`):

- `match_job_offers(query_embedding, match_threshold, match_count, filter_contract, filter_location)` — used by the recommendation flow.
- `semantic_search_jobs(query_embedding, match_threshold, match_count, filter_contract, filter_location)` — used by `/api/v1/search`.

Performing the similarity ranking in SQL avoids transferring vectors out of the database, which is both faster and cheaper from an egress standpoint.

### 7.4 Indexing Strategy

| Index | Type | Rationale |
|---|---|---|
| `idx_raw_offers_unprocessed` | Partial B-tree (`processed = false`) | Cheap incremental scans. |
| `idx_job_offers_source`, `idx_job_offers_contract` | B-tree | Common filters. |
| `idx_job_offers_location` | GIN (`tsvector`) | Multilingual location text search. |
| `idx_job_offers_skills` | GIN (`text[]`) | Array-overlap queries. |
| `idx_dw_offers_embedding` | HNSW (`vector_cosine_ops`) | Sub-second ANN search on 384-d vectors. |
| `idx_dw_offers_seniority`, `idx_dw_offers_category` | B-tree | Filters on Gold. |
| `idx_recommendations_candidate`, `idx_recommendations_score` | B-tree | Per-candidate ranked retrieval. |

### 7.5 Row-Level Security

Every table has Row Level Security enabled with an explicit `service_role` policy. The backend connects with the Supabase service key and thereby bypasses RLS. Public-facing access to the database is intentionally not opened — all reads and writes go through the FastAPI layer.

---

## 8. Backend Architecture

The backend lives under `api/` and is built on **FastAPI 0.111 / Pydantic v2 / Uvicorn**. It enforces a strict four-layer separation:

```
Routers (HTTP) → Services (business logic) → Repositories (data access) → Supabase
```

Routers parse requests and return Pydantic responses; they never touch the database. Services contain business logic, raise domain exceptions, and are stateless. Repositories are thin wrappers over the Supabase client and one repository owns exactly one table. This discipline keeps the code testable and the layers replaceable in isolation.

### 8.1 Routers

| Router | Path | Responsibilities |
|---|---|---|
| `health.py` | `/health` | Liveness probe. |
| `auth.py` | `/auth/{register,login,me}` | Account creation, login (JWT issuance), current user. |
| `jobs.py` | `/jobs`, `/jobs/{id}`, `/jobs/{id}/save` | Paginated listing, detail, save / unsave. |
| `candidates.py` | `/candidates/profile`, `/candidates/cv` | Profile CRUD and CV upload (multipart). |
| `recommendations.py` | `/recommendations`, `/candidates/{id}/skill-gap` | Personalized recommendations and skill-gap. |
| `search.py` | `/search?q=...` | Semantic free-text search. |
| `admin.py` | `/admin/*` | Admin views — endpoints scaffolded, several still to be wired to live data. |

All list endpoints support `page` and `per_page` parameters and return a `PaginatedResponse[T]` envelope. POST endpoints that create resources return `201 Created`. Errors are normalized to `{"detail": "...", "code": "ERROR_CODE"}` by a global exception handler.

### 8.2 Services

The service layer is intentionally thin but covers all the platform's business logic:

- `auth_service.py` — registration, login, password hashing with `passlib[bcrypt]`, JWT signing with `python-jose` (HS256, 60-min TTL by default).
- `job_service.py` — listing with filters, save / unsave, single-job detail.
- `candidate_service.py` — profile creation and update, CV upload orchestration, candidate embedding regeneration after each meaningful change.
- `recommendation_service.py` — Redis cache lookup, vector RPC call, scoring, explanation, and `recommendation_history` logging.
- `search_service.py` — embedding the query string and calling the `semantic_search_jobs` RPC.
- `skill_gap_service.py` — aggregation of demanded skills across the candidate's nearest jobs and ranking of missing skills.
- `redis_service.py` — small typed wrapper over `redis-py` (`get_cached`, `set_cached`, `delete_cached`).

### 8.3 Repositories

One repository per table, returning domain objects or dictionaries — never `HTTPException`:

| Repository | Backing table(s) |
|---|---|
| `user_repository.py` | `users` |
| `candidate_repository.py` | `candidate_profiles` |
| `cv_repository.py` | `cv_documents` |
| `job_repository.py` | `job_offers`, `dw_job_offers`, `saved_jobs`, `recommendation_history` |
| `saved_jobs_repository.py` | `saved_jobs` |

### 8.4 Cross-Cutting Concerns

- **Configuration** — `api/core/config.py` defines a Pydantic `BaseSettings` accessed through `get_settings()` with `@lru_cache`. All secrets, model names, and URLs are read from environment variables; nothing is hardcoded.
- **Security** — `api/core/security.py` centralizes password hashing and JWT helpers. Routes are protected with `Depends(get_current_user)` and (for admin endpoints) `Depends(require_role("admin"))`.
- **Middleware** — request-ID injection, per-IP rate limiting (default 100 req / 60 s), restricted CORS (`CORS_ALLOWED_ORIGINS`), structured logging.
- **Error handling** — `api/core/exceptions.py` declares a base `AppError` plus domain-specific exceptions (`JobNotFoundError`, `DuplicateEmailError`, etc.) that are translated to HTTP responses by a single global handler.

The backend layer therefore never exposes raw database errors, never returns 200 with an error payload, and never accepts unvalidated input.

---

## 9. Frontend Architecture

The frontend lives under `frontend/` and is a **React 18 + TypeScript (strict) + Vite** single-page application. It is intentionally a thin client: it owns no business rules, only presentation, navigation, and ephemeral UI state.

### 9.1 Pages

| Page | Route | State |
|---|---|---|
| Landing | `/` | Public marketing page. |
| Register | `/register` | Public form. |
| Login | `/login` | Public form, sets JWT in Zustand. |
| Dashboard | `/dashboard` | KPI cards, animated counters. |
| Job Search | `/jobs` | Paginated listing, filters, debounced search. |
| Job Detail | `/jobs/:id` | Single offer, save action. |
| Recommendations | `/recommendations` | Score ring, matched / missing skills. |
| Skill Gap | `/skill-gap` | Ranked missing skills with priority. |
| Profile | `/profile` | Profile CRUD + CV upload. |
| Saved Jobs | `/saved-jobs` | Saved offers list. |
| Admin | `/admin/*` | Scaffolded, partial live-data wiring (planned improvement). |

### 9.2 Components, Hooks, Stores

- **Components** under `frontend/src/components/`: `JobCard`, `MatchScore`, `SkillBadge`, `FilterPanel`, `SearchBar`, `Pagination`, `PageSkeleton`, `EmptyState`, `ErrorBoundary`, `ProtectedRoute`, `AdminRoute`, plus Shadcn UI primitives under `components/ui/`.
- **Hooks** under `frontend/src/hooks/` — one hook per domain operation, all using **TanStack Query**: `useJobs`, `useJob`, `useSaveJob`, `useUnsaveJob`, `useRecommendations`, `useSkillGap`, `useSavedJobs`, `useSemanticSearch`, `useAuth`, `useDebounce`, `useCountUp`. Query keys follow a stable convention: `["jobs", filters]`, `["job", id]`, `["recommendations", candidateId]`, `["skill-gap", candidateId]`, `["search", q]`.
- **Stores** with **Zustand**: `auth.store` (token, user, hydration from localStorage), `theme.store` (light / dark), `filters.store` (job search filter state).
- **Services** under `frontend/src/services/`: a single `api-client.ts` injects the JWT, normalizes errors, and handles 401 → logout. Per-domain service modules (`auth`, `jobs`, `candidates`, `recommendations`) call it.

### 9.3 UI and UX Choices

- **Tailwind CSS** as the only styling system, with the `dark:` variant backed by the Zustand theme store.
- **Shadcn UI** for accessible primitives (Radix under the hood), avoiding the cost of a custom component library.
- **Framer Motion** for page-level transitions and the animated KPI counters.
- **Sonner** toasts for non-blocking notifications.
- Every page handles three explicit states: loading (skeleton), error (boundary or inline), empty (placeholder). This is enforced consistently across the codebase.

### 9.4 Data Contract

All API calls are typed against interfaces declared in `frontend/src/types/index.ts` (`Job`, `CandidateProfile`, `Recommendation`, `PaginatedResponse<T>`, …). The strict TypeScript configuration prevents `any` from leaking out of the API boundary, which makes refactors of backend schemas tractable on the client side.

---

## 10. NLP and Matching Engine

The AI module lives under `ai_services/` and is imported directly by the backend. It has four responsibilities: embedding generation, scoring, explanation, and CV parsing.

### 10.1 Embeddings

- **Model:** Sentence-BERT `all-MiniLM-L6-v2` (384-dimensional, normalized).
- **Job embedding text:** `"{title}. {description}. Skills: {skills_joined}"`.
- **Candidate embedding text:** `"{title}. Skills: {skills_joined}. {experience_summary}"`.
- **Batch encoding** is enforced everywhere: jobs in batches of 50 during Gold enrichment; candidates re-embedded on profile changes and CV enrichment.
- **Storage:** `vector(384)` columns on both `dw_job_offers.embedding` and `candidate_profiles.embedding`, both indexed with HNSW.

### 10.2 Composite Scoring

Recommendations combine four signals, computed in `ai_services/matching/scorer.py`:

$$
\text{score} = 0.5 \cdot \text{skill\_overlap} + 0.3 \cdot \text{embedding\_similarity} + 0.1 \cdot \text{seniority\_alignment} + 0.1 \cdot \text{location\_match}
$$

| Signal | Weight | Computation |
|---|---|---|
| Skill overlap | 0.5 | Fuzzy match against `required_skills`; normalized counts. |
| Embedding similarity | 0.3 | `1 − (candidate_embedding <=> job_embedding)` from `pgvector`. |
| Seniority alignment | 0.1 | `1.0` if candidate years ≥ job minimum, penalised by `0.2` per missing year, floored at `0.0`; `0.5` when unknown. |
| Location match | 0.1 | Case-insensitive substring match between candidate location and offer location; `0.5` when unknown. |

The fuzzy skill matcher normalizes case and whitespace, strips trailing version numbers (`"python 3"` → `"python"`), accepts substring matches (`"nlp"` ⊆ `"nlp engineer"`), and splits compound entries on `/` and `,`. A minimum score threshold (default `0.20`) is applied before returning results to the client.

### 10.3 Explainability

Every recommendation carries an explanation payload built by `ai_services/matching/explainer.py`:

- `matched_skills` — intersection of candidate and job skills.
- `missing_skills` — required skills the candidate does not yet have.
- `score_breakdown` — the four component scores.
- `explanation_text` — a short, human-readable summary ("You are a 73% match for Data Engineer…").

This means the same numerical decision shown to the user is exactly what the API logs in `recommendation_history.score_breakdown`, which is a prerequisite for any future learning-to-rank work.

### 10.4 Skill-Gap Analysis

`ai_services/matching/skill_gap.py` computes, for a given candidate, the skills most commonly required across their *k* most similar Gold offers (default top-20), filters out the ones the candidate already holds, and ranks the remainder by market frequency. It also returns a `coverage_score` indicating how well the candidate's current skill set covers the demanded skill space. The endpoint is `GET /api/v1/candidates/{id}/skill-gap`.

### 10.5 Semantic Search

`/api/v1/search?q=...` embeds the query string and delegates to the SQL function `semantic_search_jobs(...)`. Pre-filtering on contract type and location can be passed through, and pagination is applied to the result set.

### 10.6 CV Parsing

`ai_services/cv_parser/` handles PDF (PyPDF2) and DOCX (python-docx) uploads:

1. Raw text extraction.
2. spaCy NLP pipeline to extract skills, technologies, experience and education.
3. Smart merge with the existing profile: **union for skills**, **maximum for experience years**, **append for education**. Manual profile fields are never overwritten.
4. Re-generation of the candidate embedding once enrichment completes.

Parsing is asynchronous: the upload endpoint returns immediately, parsing runs in the background, and the result is stored in `cv_documents.parsing_status` (`pending`, `processing`, `success`, `failed`).

### 10.7 Boundaries and Honest Notes

- The skill canonical dictionary is finite (~100 entries in `etl/skills_canonical.json`). Adding new skills requires editing this file. A learned skill extractor is a planned improvement.
- The score weights are static. A *learning-to-rank* loop using `recommendation_history.action` is conceptually supported by the schema but not yet implemented (planned improvement).
- CV parsing currently stores files on local disk (`cv_uploads/`); migrating to Supabase Storage / S3 is in the backlog.

---

## 11. ETL / ELT Pipeline

The data platform is orchestrated by a single Airflow DAG, `airflow/dags/job_etl_dag.py`, scheduled every 6 hours with `catchup=False` and `max_active_runs=1`. Stages are deterministic, idempotent, and each one logs to `pipeline_runs`.

### 11.1 Stage Map

| Stage | Module | Input → Output |
|---|---|---|
| Scrape / fetch | `ingestion/api_clients/*`, `scrapers/job_scrapers/spiders/*` | External sources → normalized `JobItem` list |
| Ingest | `etl/ingest.py` | `JobItem` → `raw_job_offers` (Bronze, upsert) |
| Transform | `etl/transform.py` | `raw_job_offers (processed=false)` → `job_offers` (Silver) |
| Enrich | `etl/enrich.py` | `job_offers` (missing in Gold) → `dw_job_offers` (Gold) |
| Refresh | `sql/refresh_all_analytics_views()` | `dw_job_offers` → 5 materialized views |
| Summary | `etl/monitoring.py` | Each stage → row in `pipeline_runs` |

### 11.2 Ingestion Contract

Every source — API client or Scrapy spider — must yield records that conform to the shared `JobItem` schema with the following mandatory fields:

`external_id`, `title`, `company`, `location`, `description`, `contract_type`, `url`, `published_at`.

`external_id` is the deduplication key. API keys for Adzuna, JSearch, and France Travail are read from environment variables. Scrapy spiders run as **subprocesses** invoked from Airflow tasks rather than imported directly, because the Twisted reactor cannot be safely shared with Airflow workers.

### 11.3 Transformation

The Silver transformation is the most logic-heavy step. It applies, in order:

1. Pydantic validation (`etl/validation.py`).
2. Skill extraction (`etl/nlp.py`).
3. Skill normalization against `etl/skills_canonical.json` (`etl/skill_normalization.py`).
4. Data-domain filtering through a curated keyword regex (`etl/transform.py`).
5. Cross-source deduplication via Jaccard similarity (`etl/dedup.py`).
6. Contract type normalization.
7. Taxonomy classification (`etl/taxonomy.py`).
8. Post-transform quality checks (`etl/quality_checks.py`).

A Bronze row that fails validation is left with `processed = false` and a corresponding error in `pipeline_runs`, so transient failures can be retried later without re-scraping.

### 11.4 Enrichment

Enrichment generates the embedding, infers seniority, normalizes the title, computes the demand score, and computes a cross-source dedup key. Embeddings are produced in batches and written in a single `upsert` to keep round-trips to the database minimal.

### 11.5 Observability

`pipeline_runs` records `pipeline_name`, `stage`, `status`, `row_count`, `duration_ms`, `error_message`, and a `metadata` JSONB column for stage-specific context (batch size, embedding model name, etc.). This makes it possible to plot the entire pipeline's behaviour on a timeline and to wire a Power BI page dedicated to data quality (planned improvement, Page 4 of the dashboard plan).

---

## 12. Analytics and BI Layer

The Gold layer is intentionally structured to be friendly to BI tools. A dedicated star schema is documented under `powerbi/star_schema.md` and operationalized through `powerbi/export_to_csv.py`.

### 12.1 Star Schema

| Type | Table | Key columns |
|---|---|---|
| Dimension | `dim_date` | day, week, month, quarter, year |
| Dimension | `dim_source` | source name |
| Dimension | `dim_contract` | contract type |
| Dimension | `dim_company` | company, average salary |
| Dimension | `dim_location` | city, region, country |
| Dimension | `dim_role` | normalized title, seniority, category |
| Dimension | `dim_skill` | canonical skill |
| Fact | `fact_job_offers` | offer count, salary min / max, by date / source / company / location / contract |
| Fact | `fact_skill_demand` | offer count per skill |
| Fact | `fact_recommendation_events` | shown / clicked / saved / dismissed, similarity score |
| Fact | `fact_pipeline_runs` | duration, status, rows processed |

### 12.2 KPI Catalogue

| KPI | Source | Description |
|---|---|---|
| Total offers | `fact_job_offers` | Volume of active offers in the catalogue. |
| Offers by data role | `dim_role × fact_job_offers` | Counts per `data_engineering`, `data_science`, `machine_learning`, `analytics`, `cloud`, `devops`. |
| Offers by location | `mv_offers_by_location` | Top cities / regions. |
| Top requested skills | `mv_offers_by_skill` | Skill demand ranking, weekly. |
| Salary trends | `mv_salary_by_role` | Min / max / median per role and contract. |
| Top companies | `mv_top_companies` | Most active employers. |
| Contract mix | `dim_contract × fact_job_offers` | CDI / CDD / Freelance / Stage / Alternance share. |
| Market trends over time | `mv_market_trends` | Volume per week per source. |
| Recommendation save rate | `fact_recommendation_events` | `saved / shown`. |
| Pipeline success rate | `fact_pipeline_runs` | `success / total` per stage. |

### 12.3 DAX Measures (extract)

```dax
Total Offers          = COUNTROWS(fact_job_offers)
Unique Companies      = DISTINCTCOUNT(dim_company[company_name])
Median Salary Max     = MEDIAN(fact_job_offers[salary_max])
Offers Last 7 Days    = CALCULATE([Total Offers], DATESINPERIOD(...))
WoW Offer Growth %    = DIVIDE([Offers Last 7 Days] - [Offers Previous 7 Days],
                               [Offers Previous 7 Days], 0)
Recommendation Save % = DIVIDE([Recommendations Saved], [Recommendations Shown], 0)
Pipeline Success %    = DIVIDE([Pipeline Success Runs], [Pipeline Runs], 0)
```

### 12.4 Dashboard Status

The Power BI report is organized as a multi-page model with a persistent left-hand navigation rail (Home / Salary / Trends / Quality). Two pages are now live, two remain on the roadmap.

| Page | Status | Theme |
|---|---|---|
| 1 — AI & Data Job Market Overview | **Implemented** | Catalogue overview: KPIs, source mix, contract filter, skill demand, daily trend. |
| 2 — Skills & Seniority Deep Dive | Planned improvement | Skill co-occurrence, seniority distribution per role and source. |
| 3 — Salary Analysis | **Implemented** | Salary coverage, range per role, salary vs. volume per contract type, contract-level matrix. |
| 4 — Pipeline & Data Quality | Planned improvement | `pipeline_runs` and `scraping_logs` telemetry, success rate, durations, row counts. |

#### 12.4.1 Page 1 — AI & Data Job Market Overview

**Goal.** Give an executive snapshot of the data-jobs catalogue at a glance: how many offers, where they come from, which contract types they cover, and which skills are most in demand.

**Visuals.**

| Visual | Field(s) | Reading |
|---|---|---|
| KPI card — *Top In-Demand Skill* | `dim_skill[skill_name]` ranked by `[Skill Demand Count]` | Currently `machine learning`. |
| Slicer — *Contract Type* | `dim_contract[contract_type]` | Filters all visuals on the page (CDI, CDD, Stage, Autre…). |
| Donut — *Job Offers Distribution by Source* | `dim_source[source_name]` × `[Total Offers]` | Adzuna 909 (72.37%) · Rekrute 190 (15.13%) · Emploi_ma 147 (11.70%) · Seed (negligible). |
| KPI card — *Avg Salary Max* | `[Avg Salary Max]` | 47.16 K. |
| KPI card — *Unique Companies* | `[Unique Companies]` | 198. |
| KPI card — *Total Offers* | `[Total Offers]` | ≈ 1 K. |
| Line — *Job Offers Trend by Source* | `dim_date[day]` × `[Total Offers]` split by `dim_source[source_name]` | Daily ingestion volume per source; spikes correspond to scheduled DAG runs. |
| Horizontal bar — *Most In-Demand Skills* | `dim_skill[skill_name]` × `[Skill Demand Count]` | machine learning, sql, python, agile, ci/cd, azure, aws, spark. |

**Insights surfaced.** Source concentration on Adzuna is explicit (≈ 72%), which justifies the planned diversification of sources (Welcome to the Jungle, LinkedIn, additional French / European APIs). The skill ranking aligns with the canonical data-engineering / data-science profile the platform targets.

#### 12.4.2 Page 3 — Salary Analysis

**Goal.** Provide a defensible view of compensation given that salary publication is sparse in source data, and qualify every figure with an explicit coverage measure.

**Visuals.**

| Visual | Field(s) | Reading |
|---|---|---|
| KPI card — *Salary Coverage %* | `[Salary Coverage %] = DIVIDE([Offers With Salary], [Total Offers])` | 0.12 — only 12% of offers expose a numeric salary; every other salary figure on the page must be read with that caveat. |
| KPI card — *Avg Salary Max* | `[Avg Salary Max]` | 47.16 K. |
| KPI card — *Median Salary Max* | `[Median Salary Max]` | 50.00 K — the median above the mean indicates a left-skewed distribution (a long tail of low-paid offers, mostly stages / alternance). |
| Horizontal bar — *Salary Range by Job Role* | `dim_role[normalized_title]` × `Sum of salary_min` + `Sum of salary_max` | Data Scientist > Data Analyst > Data Engineer; Senior / Lead variants present with lower volume. |
| Scatter — *Salary vs Job Offers by Contract Type* | `[Total Offers]` × `[Avg Salary Max]` colored by `dim_contract[contract_type]` | Identifies high-pay / low-volume niches (e.g., senior CDI clusters) vs. high-volume / low-pay clusters (stages, alternance). |
| Matrix — *Salary Insights by Contract Type* | Rows: `dim_role[normalized_title]` · Columns: `dim_contract[contract_type]` · Values: `[Avg Salary Max]`, `[Total Offers]` | Cross-tabulation grand totals visible: Autre 40,860.77 (646 offers), CDD 38,000 (17), CDI 58,053.57 (589), Stage and others. |

**Editorial choices.** Every salary visual on this page is conditioned by the `Salary Coverage %` card placed top-left, so the reader cannot mistake a partial sample for the full catalogue. The matrix uses `normalized_title` (from the Gold layer) rather than the raw `title` field, so volatile wording is normalized before aggregation. Roles with no salary information are aggregated under `(Blank)` to keep the total honest rather than silently dropping them.

#### 12.4.3 Visual identity

Both implemented pages share a consistent visual language: a softly tinted gradient backdrop, rounded cards with subtle shadows, a left navigation rail with icon-based page jumps, and a unified KPI card pattern (icon · label · value · sparkline). This is in line with the project's product positioning as a polished SaaS demonstrator rather than a raw analyst report.

---

## 13. Deployment and Infrastructure

The project ships with a complete local stack defined in `docker-compose.yml` plus two custom Dockerfiles. There is **no Kubernetes, no Kafka, no Spark** — explicitly so, in keeping with the modular monolith principle.

### 13.1 Services

| Service | Image | Port | Purpose |
|---|---|---|---|
| `fastapi` | `Dockerfile` (python:3.11-slim) | 8000 | Backend API. |
| `frontend` | Node 20 (dev) | 5173 | React dev server (Vite). |
| `airflow-webserver` | `Dockerfile.airflow` | 8080 | Airflow UI. |
| `airflow-scheduler` | `Dockerfile.airflow` | — | Task scheduler. |
| `airflow-db` | postgres:15 | internal | Airflow metadata. |
| `redis` | redis:7 | 6379 | Cache for recommendations and search. |
| `studio` | supabase/studio | 54323 | Local Supabase UI. |
| `kong` | kong:3.9.1 | 54321 | Local Supabase API gateway. |
| `db` | supabase/postgres | 54322 | Local PostgreSQL with `pgvector`. |
| (Supabase aux services) | supabase/* | various | Auth, realtime, storage. |

### 13.2 Configuration

All configuration is environment-driven. Notable variables:

| Variable | Used by | Notes |
|---|---|---|
| `SUPABASE_URL`, `SUPABASE_KEY` | Backend, Airflow | Service-role key on the server side only. |
| `DATABASE_MODE` | Backend, ETL | `supabase` (cloud) or `local` — switch without code change. |
| `JWT_SECRET_KEY`, `JWT_EXPIRE_MINUTES` | Backend | Required in production. |
| `REDIS_URL` | Backend | Defaults to `redis://redis:6379/0`. |
| `SBERT_MODEL` | AI services | `all-MiniLM-L6-v2`. |
| `SPACY_MODEL` | ETL | `fr_core_news_md`. |
| `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`, `JSEARCH_API_KEY`, `FRANCE_TRAVAIL_*` | Ingestion | Optional per source. |
| `VITE_API_BASE_URL` | Frontend | Points to `http://localhost:8000/api/v1` by default. |
| `CORS_ALLOWED_ORIGINS` | Backend | Comma-separated whitelist. |

### 13.3 Deployment Considerations

- **Local development:** `docker compose up` brings the full stack online, including a local Supabase. Migrations are applied through `scripts/apply_sql_to_supabase.ps1`.
- **Cloud development:** Supabase Cloud is used as the operational database during active development.
- **Analytics path:** for BI and demo resilience, the operational dataset can be exported to a local PostgreSQL instance via `scripts/migrate_supabase_to_local.ps1`, which Power BI then connects to. See §14.
- **Production:** the same Docker images can be deployed on a single VM. The only stateful service that requires careful operation is PostgreSQL itself; everything else is rebuildable.

---

## 14. Supabase Quota and Professional Mitigation Strategy

Supabase Cloud was selected as the operational database because it bundles managed PostgreSQL 15, `pgvector`, authentication, storage, and an admin UI under a single free tier — an ideal substrate for a portfolio / academic project that must remain reproducible at zero cost.

The Free Plan, however, imposes two operational constraints relevant to a data-intensive product:

- A **monthly egress quota**, beyond which the project is throttled.
- **Connection limits and quiescence policies** that make heavy analytical workloads (Power BI direct queries, large CSV pulls) undesirable from the same project.

These constraints are not weaknesses of the platform — they are normal cost-control limits of any managed database — and they have driven a set of deliberate engineering decisions:

1. **Field selection over `SELECT *`.** Every repository explicitly lists the columns it needs. Vector columns are excluded from list responses to avoid transferring 384-dimensional arrays unnecessarily.
2. **Server-side similarity ranking.** Vector ranking happens inside PostgreSQL via the `match_job_offers` and `semantic_search_jobs` RPCs, so the backend only receives an ordered list of `(id, score)` rows.
3. **Pagination by default.** All list endpoints are paginated; the maximum page size is bounded.
4. **Redis caching of read-heavy endpoints.** Recommendations are cached per candidate with a short TTL, semantic search results are cached per query.
5. **Materialized views for analytics.** The five `mv_*` views pre-aggregate the data so neither the backend nor BI tools have to scan raw rows for every chart.
6. **Decoupled analytical path.** Power BI does not query the operational Supabase project directly. Instead:
   - The Gold layer is mirrored to a **local PostgreSQL** snapshot (`scripts/migrate_supabase_to_local.ps1`).
   - Alternatively, `powerbi/export_to_csv.py` produces CSV exports of the relevant tables and materialized views into `powerbi/exports/`.
   - Power BI connects to either of those, keeping analytical egress at zero.

The result is a deployment where the production-like operational database remains responsive even when a demo or a dashboard refresh is happening in parallel — a property that any real SaaS platform would have to engineer regardless of the underlying provider.

---

## 15. Architecture Decision Records

The following ADRs document the most consequential decisions taken during the project. Each follows the canonical *Context / Decision / Consequences / Alternatives* format.

### ADR-001 — Adopt a Bronze / Silver / Gold (medallion) data architecture

**Status:** Accepted
**Context:** The ingestion pipeline pulls data from heterogeneous sources (three APIs, two spiders) with inconsistent schemas and reliability. Storing all rows directly into the operational table would mix raw payloads, validation errors, and analytical aggregates in the same place and make any change of business rule destructive.
**Decision:** Materialize three explicit tiers: `raw_job_offers` (Bronze, immutable raw JSON), `job_offers` (Silver, validated and normalized), `dw_job_offers` (Gold, enriched with embeddings, seniority, dedup key, and demand score). Every transition is implemented as an Airflow task with its own observability row in `pipeline_runs`.
**Consequences:**
- Reproducibility: any tier can be rebuilt from the previous one without re-scraping.
- Storage cost rises (each row is potentially stored three times) — acceptable at this volume.
- Clear contracts for testing and validation.
**Alternatives considered:**
- A single flat `jobs` table — rejected because of poor debuggability and brittle business-rule evolution.
- A separate data lake (e.g., S3 + DuckDB) — rejected as disproportionate for the project size.

### ADR-002 — Use Supabase / PostgreSQL 15 as the operational database

**Status:** Accepted
**Context:** The project needs a managed PostgreSQL with `pgvector`, authentication, an admin UI, and zero operational overhead on a free tier.
**Decision:** Use Supabase Cloud during development and bundle the same Supabase stack via the official Docker Compose for local work. Connect from the backend with the service-role key over the standard PostgreSQL connection.
**Consequences:**
- Single managed dependency for OLTP, auth, and storage.
- Free-tier egress and quiescence limits constrain analytical workloads (mitigated in ADR-007).
- Database portability is preserved — the schema is plain PostgreSQL.
**Alternatives considered:**
- Self-managed PostgreSQL on a VM — rejected for operational cost.
- Cloud-managed PostgreSQL (e.g., RDS, Cloud SQL) — rejected for cost on the free / hobby tier.

### ADR-003 — Use `pgvector` for semantic similarity inside PostgreSQL

**Status:** Accepted
**Context:** Recommendations and semantic search require nearest-neighbour lookups over 384-dimensional embeddings. The dataset is in the tens of thousands of rows, comfortably within `pgvector`'s scalability envelope.
**Decision:** Store embeddings as `vector(384)` columns on `dw_job_offers` and `candidate_profiles`. Build HNSW indexes (`m = 16`, `ef_construction = 64`) with `vector_cosine_ops`. Expose ranking through SQL functions `match_job_offers` and `semantic_search_jobs`.
**Consequences:**
- No additional vector database to operate.
- Ranking is co-located with relational filters (contract, location), so a single query handles both.
- Egress is minimized: only `(id, score)` pairs leave the database.
**Alternatives considered:**
- Pinecone / Weaviate / Qdrant — rejected for cost, complexity, and the need to keep relational filters in sync.
- FAISS in-process — rejected because the index would not survive across processes and could not be filtered relationally.

### ADR-004 — Use Sentence-BERT `all-MiniLM-L6-v2` for embeddings

**Status:** Accepted
**Context:** The platform needs a multilingual-tolerant, low-latency embedding model that fits in modest memory and produces vectors of a size compatible with `pgvector` HNSW.
**Decision:** Use `sentence-transformers` with `all-MiniLM-L6-v2` (384 dimensions). Batch encode both jobs and candidates. Re-embed candidates on every profile change or CV enrichment.
**Consequences:**
- Fast, deterministic embeddings on CPU.
- 384-dimensional vectors keep both storage and HNSW build time low.
- Quality is sufficient for the data-jobs domain in French and English; not state-of-the-art for highly specialised technical jargon.
**Alternatives considered:**
- Larger English models (e.g., `all-mpnet-base-v2`, 768d) — better recall but heavier, with bigger HNSW index and slower encoding.
- Proprietary embedding APIs (OpenAI, Cohere) — rejected for cost and external dependency.

### ADR-005 — Expose the database only through a FastAPI gateway

**Status:** Accepted
**Context:** Supabase can be exposed directly to the frontend through PostgREST, but doing so leaks the schema, conflicts with custom business rules (scoring, caching, recommendation logging), and complicates authentication.
**Decision:** The frontend talks exclusively to the FastAPI backend on `/api/v1`. The backend connects to Supabase with the service-role key. RLS remains enabled on every table for defence in depth.
**Consequences:**
- One coherent place to enforce auth, validation, caching, and business rules.
- The API can be versioned and evolved independently of the database schema.
- Slightly more code than a direct PostgREST exposure.
**Alternatives considered:**
- Direct PostgREST exposure to the SPA — rejected for security and maintainability.
- A GraphQL gateway — rejected as disproportionate for the current API surface.

### ADR-006 — Build the frontend as a React + Vite SPA with TanStack Query and Zustand

**Status:** Accepted
**Context:** The product is dashboard-like, requires fast iteration on UX, and is not SEO-critical.
**Decision:** React 18 + TypeScript (strict) + Vite + Tailwind + Shadcn UI. **TanStack Query** for all server state. **Zustand** for the small amount of client-only state (auth, theme, filters). **React Router v6** for client-side navigation.
**Consequences:**
- Server state is centralized and cached with invalidation rules per mutation.
- Client state remains minimal and explicit.
- No SSR — acceptable because the product is behind authentication.
**Alternatives considered:**
- Next.js (SSR / RSC) — rejected as unnecessary complexity for an authenticated SPA.
- Redux Toolkit — rejected because Zustand covers the modest needs with far less boilerplate.

### ADR-007 — Use a local PostgreSQL snapshot for BI and demo resilience

**Status:** Accepted
**Context:** Power BI dashboards and live demos must remain available even when the Supabase free-tier egress is consumed or when the project is paused.
**Decision:** Maintain a **local PostgreSQL** snapshot of the Gold layer (`scripts/migrate_supabase_to_local.ps1`) and connect Power BI either to this local instance or to the CSV exports produced by `powerbi/export_to_csv.py`.
**Consequences:**
- Analytical workloads cannot consume operational egress.
- The local snapshot has to be refreshed periodically — automatable as an Airflow task (planned improvement).
- The Gold model becomes a stable, portable artefact, independent of the operational database.
**Alternatives considered:**
- Power BI DirectQuery against Supabase Cloud — works, but consumes egress and adds load to the operational database.
- A managed analytics warehouse (BigQuery, Snowflake) — rejected for cost.

### ADR-008 — Use Power BI as the BI front-end

**Status:** Accepted
**Context:** The project requires a professional BI surface with KPIs, time analytics, geographic charts, and drillthrough. The audience (academic and professional) recognises Power BI as a standard.
**Decision:** Document a star schema, write DAX measures (`powerbi/dax_measures.md`), specify a multi-page dashboard (`powerbi/dashboard_specs.md`), and provide both CSV export and local-PostgreSQL connection guides.
**Consequences:**
- A defensible analytical artefact independent of the operational system.
- Lock-in to the Microsoft ecosystem — acceptable given the project's audience.
**Alternatives considered:**
- Metabase / Apache Superset — open-source but require self-hosting.
- A custom dashboard inside the React app — rejected as duplicate effort and inferior to Power BI for analytical use.

### ADR-009 — Optimize egress and query payloads as a cost discipline

**Status:** Accepted
**Context:** The Supabase free tier and a small backend host both benefit from minimal payloads, particularly for vector columns.
**Decision:**
- Explicit column lists in every repository call (`.select("id, title, …")`).
- Never return the `embedding` column to clients.
- Paginate every list response.
- Cache hot reads in Redis with bounded TTLs.
- Compute similarity ranking inside the database, return only `(id, score)`.
**Consequences:**
- Predictable response sizes.
- Cache invalidation is now part of every mutation path.
- Slightly more code per repository method.
**Alternatives considered:**
- Default Supabase `.select("*")` with client-side filtering — rejected for cost and latency reasons.

### ADR-010 — Orchestrate ETL with Apache Airflow on LocalExecutor

**Status:** Accepted
**Context:** The pipeline has five distinct stages, has to run every six hours, must be retryable, and must produce structured run telemetry. A simple cron is too coarse; a managed scheduler is overkill.
**Decision:** A single Airflow DAG, `job_etl_dag.py`, with `PythonOperator` per stage, `catchup=False`, `max_active_runs=1`, three retries with a 3-minute delay, and a 2-hour DAG-level timeout. Scrapy spiders are invoked as subprocesses to keep the Twisted reactor out of Airflow workers.
**Consequences:**
- Free, well-known orchestrator with a UI suitable for academic demonstration.
- LocalExecutor is sufficient for the volume; can be upgraded to CeleryExecutor without code change if needed.
- Spider subprocess invocation adds a small amount of latency per stage — acceptable.
**Alternatives considered:**
- Prefect / Dagster — interesting but introduce a different operational learning curve.
- Plain cron + bash — rejected for lack of observability and retries.

---

## 16. Software Engineering Best Practices

The project adopts a small but firm set of engineering disciplines, visible in both the code and the developer documentation:

- **Strict layering.** Routers do not query the database; services know nothing about HTTP; repositories do not raise HTTP exceptions; AI services do not import FastAPI.
- **One module, one responsibility.** Every folder under `etl/`, `ai_services/`, `api/`, and `frontend/src/` has a single, narrow purpose. The medallion boundary is mirrored in the file layout (`ingest.py`, `transform.py`, `enrich.py`).
- **Configuration as code.** Pydantic `BaseSettings` is the only legitimate source of configuration values; `os.environ` is not accessed in business code.
- **Idempotent SQL migrations.** Every `sql/*.sql` file uses `IF NOT EXISTS` / `ON CONFLICT DO NOTHING`, so the schema can be reapplied at any time.
- **Idempotent ETL.** Upserts on `(source_id, external_id)`, `processed` flags, and unique constraints make every stage safe to re-run.
- **Conventional commits**, one logical change per commit (documented in `.github/copilot-instructions.md`).
- **Typed boundaries.** Pydantic on the backend, TypeScript strict on the frontend. The API contract is the single source of cross-stack truth.
- **Tests.** The `tests/` folder covers API clients, embeddings, NLP, ETL, recommendations, and data coherence; integration suites are in progress.
- **Documentation.** `docs/` holds dedicated documents per concern (`backend.md`, `frontend.md`, `data-platform.md`, `ai-system.md`, `ARCHITECTURE.md`), and Power BI artefacts have their own `powerbi/` documentation tree.
- **Reproducibility.** `docker-compose.yml` brings the entire stack up locally, and scripts under `scripts/` automate database snapshotting and migration to the local instance.

---

## 17. Limitations

The following limitations are visible in the repository and acknowledged honestly:

| Area | Limitation | Notes |
|---|---|---|
| Sources | LinkedIn and Welcome to the Jungle spiders are not implemented; Indeed remains best-effort. | Coverage is currently API-dominant (Adzuna ~72% in current snapshot). |
| Salary fields | `salary_min` / `salary_max` are sparse — many sources do not publish salary. | Salary KPIs use `Salary Coverage %` to qualify results. |
| CV storage | CV files are stored on local disk (`cv_uploads/`). | A Supabase Storage / S3 migration is in the backlog. |
| Authentication | No token-refresh endpoint; `auth.store` does not re-validate the JWT on hydration. | Backlog items B-01 / B-02. |
| Admin UI | Admin pages exist but are not yet wired to live data. | Backlog item F-02. |
| Skill extraction | Pattern + NER with a finite canonical list. | A learned extractor is a planned improvement. |
| Scoring weights | Static (0.5 / 0.3 / 0.1 / 0.1). | Feedback data is logged, but no learning loop is active yet. |
| Tests | No dedicated auth test suite. | Backlog item B-06. |
| Power BI | Pages 2 (Skills & Seniority) and 4 (Pipeline & Data Quality) not yet built. | Schema and DAX already support them. |
| Supabase free tier | Egress and quiescence constraints. | Mitigated explicitly — see §14 and ADR-007 / ADR-009. |

---

## 18. Future Improvements

In priority order:

1. **Authentication hardening.** Add `/api/v1/auth/refresh`, validate the JWT on app start through `/auth/me`, rotate signing keys, and add an auth test suite.
2. **CV storage hardening.** Move CV uploads to Supabase Storage or S3 with signed URLs.
3. **Stronger ingestion coverage.** Implement the Welcome to the Jungle spider; reinforce Indeed and LinkedIn best-effort spiders; add additional EU APIs.
4. **Continuous integration.** GitHub Actions running Ruff + Pytest on every push.
5. **Production caching strategy.** Per-route cache headers, ETags, and a CDN for static frontend assets.
6. **Improved orchestration observability.** Email / Slack alerts on Airflow failure, a Power BI page dedicated to pipeline health.
7. **Better data quality.** Expand `quality_checks.py` with per-field expectations and a row-level rejection table.
8. **Advanced ranking model.** A learning-to-rank model trained on `recommendation_history.action` to dynamically re-weight signals per candidate.
9. **Realtime feedback.** Real-time CV parsing status via Supabase Realtime or a polling endpoint.
10. **Improved BI semantic model.** Complete the Power BI pages 2–4, add drillthrough, and publish the dataset.
11. **Dockerized production deployment** with an HTTPS reverse proxy, environment-specific secrets, and database backups automated by a separate DAG.
12. **Internationalization** of the frontend (currently FR-EN content mixed; explicit i18n layer is planned).

---

## 19. Conclusion

Job Intelligent is a complete, opinionated implementation of an AI-driven job-matching platform for data professionals. Its technical value lies in the **disciplined integration of well-understood components** — Sentence-BERT, `pgvector`, FastAPI, React, Airflow, Supabase — into a coherent medallion pipeline that is both reproducible and explainable.

From a **business** perspective, the project demonstrates that a credible AI SaaS MVP can be built and operated within the constraints of a managed free tier, provided that analytical and operational workloads are kept on separate paths and that egress is treated as a first-class engineering concern.

From a **learning** perspective, the project exercises the full spectrum of modern data engineering: source-agnostic ingestion, medallion modelling, NLP-based enrichment, vector search co-located with relational data, layered backend design, typed frontend development, BI semantic modelling, and orchestration with observability.

The platform is not finished — several improvements remain in the backlog — but it is **structured to evolve**. The boundaries between Bronze / Silver / Gold, between router / service / repository, between operational and analytical paths, and between code and configuration are all deliberate and respected. That is what makes the next iteration tractable, and that, more than any single feature, is the contribution this report intends to document.

---

## 20. Repository Evidence

The following files and folders were inspected to produce this report. They are the primary evidence base for every claim made above.

### Documentation
- [docs/ARCHITECTURE.md](ARCHITECTURE.md)
- [docs/backend.md](backend.md)
- [docs/frontend.md](frontend.md)
- [docs/data-platform.md](data-platform.md)
- [docs/ai-system.md](ai-system.md)
- [docs/PROJECT_BACKLOG.md](PROJECT_BACKLOG.md)
- [docs/platform-e2e-presentation.md](platform-e2e-presentation.md)
- [README.md](../README.md)

### Database schema
- [sql/001_schema.sql](../sql/001_schema.sql)
- [sql/002_functions.sql](../sql/002_functions.sql)
- [sql/003_materialized_views.sql](../sql/003_materialized_views.sql)
- [sql/004_candidate_and_product.sql](../sql/004_candidate_and_product.sql)
- [sql/005_candidate_functions.sql](../sql/005_candidate_functions.sql)
- [sql/006_pipeline_monitoring.sql](../sql/006_pipeline_monitoring.sql)
- [sql/007_gold_schema_update.sql](../sql/007_gold_schema_update.sql)
- [sql/007_recommendation_history.sql](../sql/007_recommendation_history.sql)
- [sql/008_schema_fixes.sql](../sql/008_schema_fixes.sql)
- [sql/009_local_dev_post_restore.sql](../sql/009_local_dev_post_restore.sql)

### ETL and data platform
- [etl/ingest.py](../etl/ingest.py)
- [etl/transform.py](../etl/transform.py)
- [etl/enrich.py](../etl/enrich.py)
- [etl/embeddings.py](../etl/embeddings.py)
- [etl/nlp.py](../etl/nlp.py)
- [etl/dedup.py](../etl/dedup.py)
- [etl/validation.py](../etl/validation.py)
- [etl/skill_normalization.py](../etl/skill_normalization.py)
- [etl/quality_checks.py](../etl/quality_checks.py)
- [etl/taxonomy.py](../etl/taxonomy.py)
- [etl/monitoring.py](../etl/monitoring.py)
- [etl/skills_canonical.json](../etl/skills_canonical.json)
- [airflow/dags/job_etl_dag.py](../airflow/dags/job_etl_dag.py)

### Ingestion sources
- [ingestion/api_clients/](../ingestion/api_clients/) — Adzuna, JSearch, France Travail clients.
- [scrapers/job_scrapers/spiders/](../scrapers/job_scrapers/) — Rekrute and Emploi.ma spiders.

### AI services
- [ai_services/embedding/generator.py](../ai_services/embedding/generator.py)
- [ai_services/matching/scorer.py](../ai_services/matching/scorer.py)
- [ai_services/matching/explainer.py](../ai_services/matching/explainer.py)
- [ai_services/matching/skill_gap.py](../ai_services/matching/skill_gap.py)
- [ai_services/cv_parser/extractor.py](../ai_services/cv_parser/extractor.py)
- [ai_services/cv_parser/enrichment.py](../ai_services/cv_parser/enrichment.py)

### Backend
- [api/main.py](../api/main.py)
- [api/core/config.py](../api/core/config.py)
- [api/core/security.py](../api/core/security.py)
- [api/core/exceptions.py](../api/core/exceptions.py)
- [api/routers/](../api/routers/) — health, auth, jobs, candidates, recommendations, search, admin.
- [api/services/](../api/services/) — auth, job, candidate, recommendation, search, skill_gap, redis services.
- [api/repositories/](../api/repositories/) — user, candidate, cv, job, saved_jobs repositories.
- [api/middleware/](../api/middleware/) — request-id, rate-limit, error handler.

### Frontend
- [frontend/package.json](../frontend/package.json)
- [frontend/vite.config.ts](../frontend/vite.config.ts)
- [frontend/src/pages/](../frontend/src/pages/)
- [frontend/src/components/](../frontend/src/components/)
- [frontend/src/hooks/](../frontend/src/hooks/)
- [frontend/src/services/](../frontend/src/services/)
- [frontend/src/store/](../frontend/src/store/)
- [frontend/src/types/](../frontend/src/types/)

### Power BI and analytics
- [powerbi/star_schema.md](../powerbi/star_schema.md)
- [powerbi/dax_measures.md](../powerbi/dax_measures.md)
- [powerbi/dashboard_specs.md](../powerbi/dashboard_specs.md)
- [powerbi/connection_guide.md](../powerbi/connection_guide.md)
- [powerbi/local_connection_guide.md](../powerbi/local_connection_guide.md)
- [powerbi/export_to_csv.py](../powerbi/export_to_csv.py)
- [powerbi/star_schema.sql](../powerbi/star_schema.sql)

### Infrastructure
- [docker-compose.yml](../docker-compose.yml)
- [Dockerfile](../Dockerfile)
- [Dockerfile.airflow](../Dockerfile.airflow)
- [requirements.txt](../requirements.txt)
- [pyproject.toml](../pyproject.toml)
- [scripts/migrate_supabase_to_local.ps1](../scripts/migrate_supabase_to_local.ps1)
- [scripts/apply_sql_to_supabase.ps1](../scripts/apply_sql_to_supabase.ps1)

### Tests
- [tests/test_api_clients.py](../tests/test_api_clients.py)
- [tests/test_embeddings.py](../tests/test_embeddings.py)
- [tests/test_nlp.py](../tests/test_nlp.py)
- [tests/test_etl.py](../tests/test_etl.py)
- [tests/test_recommendations.py](../tests/test_recommendations.py)
- [tests/test_data_coherence.py](../tests/test_data_coherence.py)
- [tests/test_pipeline_integration.py](../tests/test_pipeline_integration.py)
- [tests/test_phase3.py](../tests/test_phase3.py)

---

*End of report.*
