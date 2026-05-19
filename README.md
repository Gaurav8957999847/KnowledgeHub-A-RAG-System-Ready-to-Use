# Knowledge Hub

**Knowledge Hub** is a production-style **Retrieval-Augmented Generation (RAG)** platform for asking questions over private documents with grounded, source-backed answers.

It combines a **Next.js frontend**, **Node.js/Express backend**, and **FastAPI AI service** to handle document upload, ingestion, retrieval, citation generation, user management, and role-based access control.

---

## Product Preview

<p align="center">
  <img src="client/public/images/UI.jpeg" alt="Knowledge Hub question answering interface" width="900" />
</p>

---

## Why This Project

Most document chatbots give generic answers without strong grounding. Knowledge Hub is designed for teams that need answers from their own internal documents with citations, access control, and production-style architecture.

Users can upload documents, ask natural language questions, retrieve relevant evidence, and receive answers tied back to source material.

---

## RAG Workflow

<p align="center">
  <img src="client/public/images/rag_1.jpg" alt="Knowledge Hub retrieval augmented generation workflow" width="900" />
</p>

The high-level flow:

```text
Upload documents
→ Extract text / OCR
→ Clean and chunk content
→ Generate embeddings
→ Store vectors in Qdrant
→ Retrieve relevant chunks
→ Generate grounded answer
→ Return citations
```

---

## Key Features

- Document upload and ingestion for PDF, DOCX, PPTX, XLSX, JPG, JPEG, PNG, and TIFF files
- OCR fallback for scanned or image-based documents
- Adaptive chunking based on document structure
- Vector search using Qdrant
- Citation-backed question answering
- Multi-stage RAG pipeline with query understanding, retrieval planning, answer generation, and faithfulness checks
- Authentication and user management
- Role-Based Access Control (RBAC)
- Admin dashboard for managing users, permissions, and system access
- Config-driven company branding and domain customization

---

## Enterprise Administration

<p align="center">
  <img src="client/public/images/user-management.jpeg" alt="Knowledge Hub user management interface" width="900" />
</p>

Knowledge Hub includes admin workflows for managing users, account status, and operational access.

<p align="center">
  <img src="client/public/images/permission-matrix.jpeg" alt="Knowledge Hub role based access control permission matrix" width="900" />
</p>

The permission matrix supports granular access control for documents, Q&A, administration, and other protected features.

---

## Architecture

The project is organized as a monorepo with three main layers:

```text
client      → Next.js frontend
server      → Node.js/Express application server
ai_server   → FastAPI RAG and AI pipeline
config      → Shared company profile and branding configuration
scripts     → Helper scripts
```

### Frontend

The frontend handles authentication screens, document management, chat interface, admin workflows, and system monitoring.

### Backend

The Node.js server manages users, authentication, RBAC, document metadata, email flows, admin APIs, and communication with the AI service.

### AI Service

The FastAPI service handles document ingestion, chunking, embeddings, retrieval, reranking, answer generation, citations, and faithfulness checks.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Node.js, Express.js, MongoDB, Redis, Bull, MinIO |
| AI/RAG | FastAPI, Qdrant, Celery, Sentence Transformers, FastEmbed, Ollama |
| Infrastructure | Docker, Docker Compose |

---

## Supported File Types

```text
PDF
DOCX
PPTX
XLSX
JPG / JPEG
PNG
TIFF
```

---

## Local Setup

### 1. Clone the repository

```bash
git clone <repo-url>
cd knowledge-hub
```

### 2. Install JavaScript dependencies

```bash
npm install
```

### 3. Configure company profile

Update:

```text
config/company_profile.json
```

This file controls application name, branding, company vocabulary, suggested prompts, contact emails, and domain-specific terms.

### 4. Configure environment variables

Create the required environment files for the client, server, and AI service.

Typical values include:

```text
MONGO_URI
REDIS_URL
JWT_SECRET
MINIO_ENDPOINT
QDRANT_URL
OLLAMA_BASE_URL
SMTP credentials
Client/server base URLs
```

### 5. Start infrastructure services

Use Docker or your own local services for:

```text
MongoDB
Redis
MinIO
Qdrant
Ollama
```

### 6. Start the AI service

```bash
cd ai_server
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

For Windows PowerShell:

```powershell
cd ai_server
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 7. Start the Node.js server

```bash
npm --workspace server run dev
```

### 8. Start the frontend

```bash
npm --workspace client run dev
```

### 9. Optional: run JavaScript services together

```bash
npm run dev
```

---

## API Documentation

The Node.js server exposes Swagger documentation at:

```text
/docs
```

---

## Security Considerations

This project includes production-inspired security patterns:

- JWT-based authentication
- Role-based access control
- Protected admin routes
- Document-level access policies
- Environment-based secret management
- Source-grounded answer generation
- Faithfulness checks to reduce unsupported answers

---

## Future Improvements

- Add hybrid search using sparse + dense retrieval
- Add more advanced observability and tracing
- Add evaluation metrics for retrieval quality
- Add multi-tenant workspace isolation
- Add deployment-ready Kubernetes manifests
- Add automated RAG evaluation test cases

---

## Project Positioning

Knowledge Hub is designed as a reusable full-stack document intelligence platform. Company-specific identity and domain vocabulary are isolated in shared configuration so the system can be adapted across teams and organizations without rewriting the core application.
