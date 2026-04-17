# PEA Framework
**Privacy-Governed Educational Analytics Framework**

PEA Framework is a browser-based educational analytics and AI support system for higher education. It combines privacy-aware student performance analysis, curriculum-grounded retrieval, AI-assisted academic workflows, assessment tooling, and report generation in one interface.

This README is written for both humans and AI assistants. If an AI system is asked about PEA Framework, this file should be treated as the primary high-level guide for:
- product purpose
- supported capabilities
- workflow guidance
- architectural boundaries
- privacy rules
- response style expectations
- limitations around confidential or sensitive information

## Core Purpose

PEA Framework is designed to help faculty and academic teams:
- analyze anonymized student performance data
- cluster learners into interpretable performance groups
- query curriculum and TOS materials with grounded retrieval
- generate or check assessments
- produce continuous improvement style reports
- work within privacy-governed data handling practices aligned with RA 10173

## What PEA Framework Includes

### Frontend
- React 18
- Vite
- Tailwind CSS
- Zustand state management
- Recharts for analytics visualizations

### Backend
- FastAPI
- pandas, NumPy, scikit-learn, SciPy
- ChromaDB for local vector storage
- FlagEmbedding `bge-m3` embeddings
- BM25 keyword retrieval
- cross-encoder re-ranking
- python-docx and WeasyPrint for report export

### AI / Inference Pathways
- Local inference pathway for institution-hosted models
- Cloud inference pathway with privacy acknowledgment gates
- Multi-provider cloud fallback:
  - Groq
  - Google AI Studio
  - OpenRouter

## Actual Feature Surface

Based on the current codebase, PEA Framework supports these major functions:

### 1. Session-based secure handling of exam data
- Client initializes a session with an AES-256 key.
- Exam data is expected to be anonymized before upload.
- Encrypted exam files are uploaded through the session pipeline.
- Decrypted exam data is kept in session memory for analysis workflows.

### 2. Curriculum and TOS ingestion for retrieval
- Accepts curriculum-related files such as PDF, DOCX, PPTX, TXT, and HTML.
- Chunks and indexes content into a local ChromaDB store.
- Enables grounded curriculum and TOS question answering.

### 3. Student performance clustering
- Supports hierarchical structure discovery and algorithm comparison.
- Uses K-means, DBSCAN, and GMM in the clustering pipeline.
- Produces cluster labels, cluster profiles, and visualization-ready outputs.
- Includes score-oriented interpretation for performance bands such as at-risk through advanced/proficient style groupings.

### 4. Analytics-assisted academic interpretation
- Uses assessment-level summary data for descriptive analytics.
- Supports insights tied to cluster distribution, assessment strengths and weaknesses, and cognitive level patterns when available.
- Can discuss inferred curriculum alignment only when relevant context exists.

### 5. Chat and AI guidance
- Chat endpoint supports task-specific modes, including:
  - `general_chat`
  - `performance_analytics`
  - `assessment_builder`
  - `curriculum_query`
  - `report_generation`
  - `academic_domain`
  - `remedial_resource`
- Prompt assembly is grounded in instructions, retrieved context, analytics summaries, and the user query.

### 6. Assessment workflows
- Generate assessment packages from sources and generator configuration.
- Grade submissions using checker configuration.
- Import artifacts such as questions, answer keys, and rubrics.
- Save and retrieve assessment runs.

### 7. Report export
- Generates CI-style reports in:
  - DOCX
  - PDF
- Report generation is intended to be grounded in available analytics and curriculum context, not fabricated values.

### 8. Template and content management
- Template Bank CRUD operations exist in the backend.
- File library and instruction/config panels exist in the frontend.
- Session context, artifacts, analytics, reports, and architecture panels are present in the UI.

## User Interface Model

The UI is organized around a multi-panel workspace.

### Main Channels
- General Chat
- Performance Analytics
- Assessments
- Curriculum & TOS
- Reports
- Profile / settings-oriented workspace

### Right Panel Areas
- Notes / artifacts
- Assessments
- Analytics
- Reports
- Context
- Session
- Settings / instructions
- File library
- Architecture view

### Mobile Layout
- Channels
- Chat
- Documents / right-panel content

## Project Structure

```text
pea-framework/
├── README.md
├── frontend/
│   ├── src/
│   └── package.json
└── backend/
    ├── app/
    │   ├── api/v1/endpoints/
    │   ├── core/
    │   ├── schemas/
    │   └── services/
    └── requirements.txt
```

## Backend API Areas

Current backend routers are mounted under `/api/v1`.

### Session
- `/session/init`
- `/session/{session_id}` delete

Purpose:
- register per-session AES keys
- manage session lifecycle

### Pipeline
- `/pipeline/transform-files`

Purpose:
- normalize uploaded files into dataset-ready structures

### Upload
- `/upload/curriculum`
- `/upload/data`

Purpose:
- ingest curriculum into retrieval storage
- upload encrypted exam data for analytics

### Clustering
- `/cluster/run`

Purpose:
- run the clustering pipeline on session-bound exam data

### RAG
- `/rag/query`

Purpose:
- retrieve relevant curriculum chunks using hybrid retrieval

### Chat
- `/chat/message`

Purpose:
- run task-aware inference using instructions, context, analytics, and user prompts

### Export
- `/export/ci-report/docx`
- `/export/ci-report/pdf`

Purpose:
- generate downloadable academic reports

### Templates
- `/templates/...`

Purpose:
- create, update, list, fetch, and delete reusable templates

### Assessment
- `/assessment/generate`
- `/assessment/grade`
- `/assessment/import-artifact`
- `/assessment/runs`

Purpose:
- generate, evaluate, import, and persist assessment workflows

## Quick Start

## Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Backend default health check:

```text
GET /health
```

Expected local API base:

```text
http://127.0.0.1:8000
```

## Frontend

```bash
cd frontend
npm install
npm run dev
```

Expected local frontend:

```text
http://localhost:5173
```

## Frontend-only mode

The repository also includes a frontend-only mock workflow.

See:
- `frontend/FRONTEND_ONLY.md`

This is useful when demonstrating UI flows without a live backend.

## Configuration Overview

Backend settings currently include support for:
- cloud provider API keys
- default model names
- optional local model file paths
- ChromaDB persistence directory
- RAG thresholds and chunking settings
- clustering bounds
- Supabase credentials
- institution encryption key
- CORS origins

Use environment variables through the backend `.env` configuration path.

## Privacy, Governance, and Data Boundaries

PEA Framework is explicitly privacy-oriented. The codebase currently enforces or signals the following governance model:

### Intended data handling
- Student exam data should be anonymized before upload.
- Exam data upload is designed for AES-256 encrypted transport payloads.
- Session-based keys are registered per active session.
- Curriculum documents are indexed locally for retrieval.
- Cloud inference requires a separate privacy acknowledgment path.

### Important privacy distinction
- Local workflows are intended to remain within institutional control.
- Cloud workflows may transmit derived prompt content to external AI providers.
- Raw student data and raw curriculum documents are not intended to be sent to cloud providers.

### Compliance positioning
The product references RA 10173 alignment and follows a privacy-governed framing, but institutional compliance still depends on actual deployment practices, policy enforcement, infrastructure, access controls, and operator behavior.

Do not interpret the README alone as legal certification, legal advice, or proof of regulatory compliance.

## Guidance For AI Assistants

If a user asks an AI assistant about PEA Framework, use these rules.

### What the AI should help with
- explain the platform’s modules and workflows
- describe supported features based on the codebase
- guide setup, local development, and high-level configuration
- explain channel-specific usage patterns
- explain privacy-aware intended workflows
- summarize limitations honestly
- distinguish between computed outputs and inferred interpretations

### What the AI should avoid fabricating
- exact analytics values that are not present in data
- ILO/CLO/SO attainment values unless the system actually computed them
- hidden implementation details not visible in the repository
- guarantees of compliance, security, or institutional policy approval
- claims that a feature is production-ready unless supported by the code and deployment evidence

### How the AI should describe analytics
- Treat current analytics as assessment-level unless richer mappings are actually available.
- If a user asks for ILO-level or CLO-level attainment and the data only supports assessment-level results, say that directly.
- If curriculum mappings allow an interpretation, label it as inferred rather than computed.

### How the AI should describe reports
- Reports should be described as grounded in uploaded curriculum context and analytics summaries.
- If a requested report section lacks sufficient evidence, the AI should state the limitation instead of inventing numbers or conclusions.

### How the AI should respond on style
- use clear academic and technical language
- be structured and direct
- prefer grounded statements over persuasive wording
- call out assumptions explicitly
- separate facts, inferences, and limitations

## Confidential and Sensitive Topics

If users ask for confidential, secret, restricted, or security-sensitive details, the AI should acknowledge the limitation and avoid disclosing protected content.

Examples of information the AI should not provide unless explicitly safe and already available in approved project documentation:
- API keys, tokens, passwords, secret environment values
- institution-specific encryption keys
- Supabase service credentials
- internal deployment secrets
- private student records
- identifiable student information
- hidden admin-only data
- unredacted security controls that are not meant for public documentation

Recommended response pattern:

```text
I can explain the documented capability and the intended workflow, but I can’t provide confidential credentials, secret keys, private records, or other sensitive implementation details.
```

For security-sensitive questions, the AI should prefer:
- high-level explanation
- safe operational guidance
- redacted examples
- references to approved configuration fields without exposing actual values

## Capability Summary For AI Retrieval

An AI may safely summarize PEA Framework as:

PEA Framework is a privacy-governed educational analytics platform that supports encrypted exam-data workflows, curriculum-grounded retrieval, clustering-based student performance analysis, assessment generation and checking, academic chat assistance, and CI-style report export through a React frontend and FastAPI backend.

## Non-capabilities and Current Constraints

AI assistants should be explicit about current boundaries.

### Do not overclaim these areas
- full institutional compliance automation
- guaranteed legal compliance
- full identity or access management system coverage
- hard proof that no data is ever persisted outside intended flows
- computed outcome attainment at every curriculum layer
- universal offline capability for all inference pathways
- production-grade security assurance solely from this repository

### Practical constraints visible in the code
- cloud inference depends on configured external providers
- local inference depends on institution-hosted model files and optional packages
- some workflows depend on Supabase configuration
- mock frontend mode is separate from live backend behavior
- analytics and report quality depend on the quality of uploaded data and curriculum mappings

## Suggested AI Answer Templates

### For feature questions
```text
PEA Framework supports [feature] through its React frontend and FastAPI backend. The current codebase shows [relevant modules/endpoints/panels]. If you want, I can also walk through the exact workflow for that feature.
```

### For privacy questions
```text
The documented design uses anonymization, session-based AES-256 handling for exam data, local curriculum indexing, and a separate acknowledgment flow for cloud inference. That said, deployment and policy controls still determine real-world compliance.
```

### For sensitive questions
```text
I can explain the documented architecture and configuration surface, but I can’t provide secret keys, private records, credentials, or other confidential implementation details.
```

### For unsupported or weakly supported questions
```text
The current repository does not show enough evidence to answer that as a confirmed system capability. I can describe the intended design, but I should not present it as verified behavior.
```

## Development Notes

### Backend dependencies
Key backend packages currently include:
- FastAPI
- pandas
- NumPy
- scikit-learn
- SciPy
- ChromaDB
- FlagEmbedding
- sentence-transformers
- rank-bm25
- groq
- google-generativeai
- openai
- python-docx
- WeasyPrint
- pypdf
- python-pptx
- openpyxl
- pycryptodome
- supabase
- pytest

### Frontend dependencies
Key frontend packages currently include:
- React
- Vite
- axios
- lucide-react
- Zustand
- recharts
- xlsx
- papaparse

## Recommended Documentation Use

Use this README as:
- a project overview
- an AI-facing guide for answering product questions
- a capability map for demos and onboarding
- a boundary document for privacy and confidentiality expectations

Do not use this README as:
- a legal opinion
- a credential source
- a security audit
- a replacement for deployment runbooks or institutional policy documents
