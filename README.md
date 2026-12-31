# RetrievAI — AI Document Intelligence & RAG Platform

A full-stack Retrieval-Augmented Generation (RAG) platform for uploading documents, running semantic vector search, and asking natural-language questions with grounded, streaming source citations powered by **Google Gemini** and **MongoDB Atlas**.


## Overview

RetrievAI turns static documents and scanned images into an interactive research workspace.

The application is split into two independently deployable layers backed by managed cloud services:

- **Frontend:** React 19 + Vite single-page interface with a marketing landing page, JWT auth modal, responsive collapsible sidebar, drag-and-drop uploader, and SSE streaming chat workspace.
- **Backend:** Node.js + Express REST API handling JWT authentication, multi-format document parsing, Gemini Flash OCR, word-boundary-aware chunking, cosine similarity retrieval, and Server-Sent Events (SSE) streaming.
- **Database:** MongoDB Atlas (via Mongoose) storing users, chat sessions, document metadata, chunk text with dense embedding vectors, and message history with citations.
- **AI Layer:** Google Gemini `gemini-embedding-001` for embeddings and `gemini-2.5-flash` for image OCR and grounded answer streaming.

The objective is to deliver verifiable, document-grounded answers with inline `[Source X]` references, expandable excerpt cards, and similarity match ratings while keeping session history persistent per user.


## Architecture

![RetrievAI system and RAG pipeline architecture](screenshots/architecture.svg)


## Screenshots

<table>
  <tr>
    <td width="50%"><img src="screenshots/landing-hero.png" alt="RetrievAI landing page hero" width="100%"><br><strong>Landing Page:</strong> Interactive particle canvas hero with navigation and product preview.</td>
    <td width="50%"><img src="screenshots/landing-features.png" alt="RetrievAI core features section" width="100%"><br><strong>Core Features:</strong> Instant indexing, contextual citations, and cross-document analysis cards.</td>
  </tr>
  <tr>
    <td><img src="screenshots/auth-modal.png" alt="RetrievAI sign in and registration modal" width="100%"><br><strong>Authentication Modal:</strong> JWT-backed Sign In and Create Account flow with password visibility toggle.</td>
    <td><img src="screenshots/beta-pricing.png" alt="RetrievAI early access beta pricing section" width="100%"><br><strong>Beta Access Plan:</strong> Simplified early-access pricing offering 120 days free.</td>
  </tr>
  <tr>
    <td><img src="screenshots/chat-workspace.png" alt="RetrievAI streaming chat workspace with expanded citation" width="100%"><br><strong>Chat Workspace:</strong> Grounded AI response with clickable source pills and expanded similarity excerpt.</td>
    <td><img src="screenshots/chat-empty-state.png" alt="RetrievAI empty session state prompting document upload" width="100%"><br><strong>Empty Session Guard:</strong> Sidebar dropzone and prompt requiring at least one document before querying.</td>
  </tr>
</table>

---

| Engineering objective | Implementation |
|---|---|
| Grounded Q&A | Strict RAG prompt instructing inline `[Source X]` citations only from retrieved chunks |
| Multi-format ingestion | `pdf-parse` (PDF), `mammoth` (DOCX), UTF-8 (TXT), Gemini Flash multimodal OCR (PNG/JPEG/WEBP) |
| Semantic chunking | Word-boundary-aware splitter (`1,200` chars, `200`-char overlap) |
| Vector retrieval | Dense embeddings via `gemini-embedding-001` ranked with cosine similarity (top `10`) |
| Real-time UX | Server-Sent Events (SSE) token & citation streaming |
| Authentication | `bcryptjs` password hashing and 7-day JWT Bearer middleware |
| Session persistence | MongoDB Atlas collections (`Users`, `Sessions`, `Documents`, `Chunks`, `Messages`) |
| Quota flexibility | Optional user-supplied Gemini API key via `x-gemini-api-key` header |


## At a Glance

| Component | Implementation |
|---|---|
| Architecture | Full-stack REST + SSE streaming RAG app |
| Frontend | React 19, Vite 8, Tailwind CSS (CDN), Lucide Icons, Material Symbols |
| Backend | Node.js, Express 4 (ESM) |
| Database | MongoDB Atlas (Mongoose 8) |
| Embedding model | Google Gemini `gemini-embedding-001` |
| Generation & OCR model | Google Gemini `gemini-2.5-flash` |
| File upload limit | 10 MB (`multer` memory storage) |
| Supported file types | PDF, DOCX, TXT, PNG, JPG/JPEG, WEBP |
| Chunk size / overlap | `1,200` characters / `200` characters |
| Retrieved context | Top `10` chunks by cosine similarity |
| Authentication | JWT (`7d` expiry) + `bcryptjs` |
| Deployment | Vercel (frontend) + Render (backend) |


## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite 8, JavaScript (ESM), Tailwind CSS |
| Backend | Node.js, Express 4, Multer, CORS, dotenv |
| Database | MongoDB Atlas, Mongoose 8 |
| AI / Embeddings | `@google/generative-ai` (`gemini-embedding-001`, `gemini-2.5-flash`) |
| Document Parsing | `pdf-parse`, `mammoth`, Gemini multimodal OCR |
| Security & Auth | `jsonwebtoken`, `bcryptjs` |
| Tooling | Nodemon, Concurrently, Oxlint |
| Hosting | Vercel (frontend), Render (backend) |


## RAG Pipeline

RetrievAI processes every uploaded file and user query through two server-side pipelines.

### 1. Document Ingestion (`POST /api/documents/upload`)

| Stage | Responsibility |
|---|---|
| Validation | Checks JWT auth, session ownership, 10 MB size cap, and MIME type |
| Text Extraction | Parses PDF (`pdf-parse`), DOCX (`mammoth`), TXT, or runs Gemini Flash OCR on images |
| Chunking | Normalizes whitespace and splits into `1,200`-char chunks with `200`-char overlap at word boundaries |
| Embedding | Generates vectors with `gemini-embedding-001` (with `150ms` pacing and `429` retry backoff) |
| Persistence | Saves `Document` metadata and `Chunk` records (text + vector) to MongoDB Atlas |

### 2. Retrieval & Grounded Streaming (`POST /api/documents/sessions/:sessionId/query`)

1. Verifies JWT auth and confirms the target session belongs to the authenticated user.
2. Persists the user message and auto-titles the session from the first question (truncated to 35 chars).
3. Blocks querying with HTTP `400` if the session has no uploaded documents.
4. Embeds the question with `gemini-embedding-001` and fetches all session chunks.
5. Computes cosine similarity against every stored chunk vector and selects the **top 10** chunks.
6. Streams an initial `citations` SSE event containing matched excerpts and similarity scores.
7. Streams `token` SSE events from `gemini-2.5-flash` using a strict grounding prompt.
8. Saves the complete assistant message and citation metadata to MongoDB Atlas and emits `done`.


## API Endpoints

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/health` | Public | Health check returning status and timestamp |
| `POST` | `/api/auth/register` | Public | Register user account and issue 7-day JWT |
| `POST` | `/api/auth/login` | Public | Authenticate credentials and issue JWT |
| `GET` | `/api/auth/me` | JWT | Fetch current user profile |
| `POST` | `/api/documents/upload` | JWT | Upload, parse, chunk, embed, and store a document |
| `GET` | `/api/documents?sessionId=<id>` | JWT | List documents for a session |
| `DELETE` | `/api/documents/:id` | JWT | Delete a document and its chunks |
| `POST` | `/api/documents/sessions` | JWT | Create a new chat session |
| `GET` | `/api/documents/sessions` | JWT | List authenticated user's sessions |
| `DELETE` | `/api/documents/sessions/:sessionId` | JWT | Cascade delete session, documents, chunks, and messages |
| `GET` | `/api/documents/sessions/:sessionId/messages` | JWT | Retrieve persisted message history |
| `POST` | `/api/documents/sessions/:sessionId/query` | JWT | Stream grounded RAG answer and citations via SSE |

> All `/api/documents/*` routes also accept an optional `x-gemini-api-key` header so users can supply their own Gemini API key directly from **Settings**.


## Prerequisites

| Requirement | Purpose |
|---|---|
| Node.js 18+ | Runtime for backend and Vite build tooling |
| npm | Dependency management |
| MongoDB Atlas cluster | Persistent storage for users, documents, vectors, and chats |
| Google Gemini API key | Embeddings, image OCR, and grounded answer streaming |


## Quickstart

### 1. Clone the Repository

```bash
git clone https://github.com/bettercallsoham/RetrievAI.git
cd RetrievAI
```

### 2. Install Dependencies

Install root, backend, and frontend packages:

```bash
npm install
npm run install-all
```

### 3. Configure Backend Environment

Create `backend/.env` from `backend/.env.template`:

```bash
cp backend/.env.template backend/.env
```

Fill in the required variables:

```env
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/?appName=Cluster0
GEMINI_API_KEY=your_gemini_api_key_here
JWT_SECRET=your_random_jwt_secret
PORT=5000
```

### 4. Run Locally

Start both backend (`:5000`) and frontend (`:5173`) concurrently from the repo root:

```bash
npm run dev
```

Or run them separately:

```bash
# Terminal 1 — Backend
npm run dev --prefix backend

# Terminal 2 — Frontend
npm run dev --prefix frontend
```

Vite proxies `/api` requests to `http://localhost:5000` automatically in development (`frontend/vite.config.js`).

### 5. Build Frontend for Production

```bash
npm run build --prefix frontend
```

### 6. Smoke-Test Utilities

```bash
# Verify MongoDB connection
node backend/test-db.js

# Verify Gemini embedding API access
node backend/test-embedding.js
```


## Deployment

### Backend (Render)

| Setting | Value |
|---|---|
| Root directory | `backend` |
| Build command | `npm install` |
| Start command | `node server.js` |
| Env variables | `MONGODB_URI`, `GEMINI_API_KEY`, `JWT_SECRET`, `PORT` |

### Frontend (Vercel)

| Setting | Value |
|---|---|
| Root directory | `frontend` |
| Build command | `npm run build` |
| Output directory | `dist` |
| Env variables | `VITE_API_URL` (your deployed Render backend URL) |


## Security

| Layer | Measure |
|---|---|
| Password storage | Salted hashing with `bcryptjs` (`10` salt rounds) |
| Route protection | `requireAuth` middleware validates Bearer JWT on all `/api/documents/*` endpoints |
| Tenant isolation | Every session, document, and message query checks ownership via `userId: req.user.id` |
| Upload safety | `multer` memory storage enforces a 10 MB limit and strict MIME type allowlist |
| Bring-your-own key | Custom Gemini API keys stay in browser `localStorage` and are sent only via request header |
| Secrets hygiene | `.env` files are gitignored; templates provide placeholder keys only |


## Engineering Decisions and Failure Scenarios

| Issue | Root Cause | Resolution |
|---|---|---|
| Answers hallucinated outside document scope | Open-ended LLM prompt and small retrieved context | Increased chunk size to `1,200` chars (`200` overlap), retrieved top `10` chunks, and enforced strict source-only instructions |
| Gemini `429` rate-limit errors during ingestion | Rapid sequential embedding calls on large files | Added `150ms` inter-chunk delay and a 5-second retry backoff on HTTP `429` |
| Upload race condition / missing `sessionId` | File uploads triggered before an active session existed | Added client-side `sessionId` validation in `DocumentUpload` and `ChatArea`, plus backend session check |
| Mobile viewport scrolling broke fixed bars | Dynamic mobile browser chrome shifted `100vh` layout | Locked `html`/`body` overflow and height to `100dvh` while in chat mode with sticky header and collapsible drawer |
| Empty sessions returned unhelpful answers | Users could query sessions with zero uploaded files | Blocked queries until at least one document is uploaded and improved empty-state messaging |
| Image scans produced no extractable text | Standard text parsers ignore raster images | Routed `image/*` uploads through Gemini 2.5 Flash multimodal OCR |


## What I'd Improve With More Time

- **Hybrid search:** Combine cosine vector similarity with BM25 keyword matching for exact-term and short queries
- **Re-ranking:** Add a cross-encoder re-ranker pass after top-K retrieval to improve citation precision
- **Inline streaming citations:** Render clickable source links inline as tokens arrive, alongside excerpt cards
- **Structure-aware chunking:** Split on headings, tables, and page breaks instead of fixed character windows
- **Atlas Vector Search:** Move similarity scoring from in-memory Node loops into a native MongoDB Atlas vector index for large document libraries
- **Rate limiting & quotas:** Add per-user API usage tracking and request throttling
- **Keep-alive health ping:** Schedule periodic `/health` checks to reduce Render free-tier cold starts


## Repository Structure

```text
RetrievAI/
│
├── backend/
│   ├── config/
│   │   └── db.js                   # MongoDB Atlas connection
│   ├── controllers/
│   │   ├── authController.js       # Register, login, profile handlers
│   │   └── documentController.js   # Upload, chunk, retrieve, SSE query, sessions
│   ├── middleware/
│   │   └── auth.js                 # JWT Bearer auth guard
│   ├── models/
│   │   └── Document.js             # User, Session, Document, Chunk, Message schemas
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── documentRoutes.js
│   ├── utils/
│   │   ├── documentParser.js       # PDF, DOCX, TXT, and Gemini OCR parser
│   │   ├── embedder.js             # Gemini embeddings & grounded answer stream
│   │   └── pdfParser.js
│   ├── .env.template
│   ├── package.json
│   ├── server.js
│   ├── test-db.js
│   └── test-embedding.js
│
├── frontend/
│   ├── public/                     # Favicon, icons, and feature showcase images
│   ├── src/
│   │   ├── components/
│   │   │   ├── ChatArea.jsx        # Streaming chat UI, citations, inline attach
│   │   │   ├── DocumentList.jsx    # Session file list with delete controls
│   │   │   ├── DocumentUpload.jsx  # Drag-and-drop uploader with validation
│   │   │   └── LandingPage.jsx     # Particle canvas landing, beta pricing, auth modal
│   │   ├── App.jsx                 # App shell, session state, mobile drawer, modals
│   │   ├── config.js               # VITE_API_URL base resolver
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html                  # Primary SEO, Open Graph, and Twitter meta tags
│   ├── package.json
│   └── vite.config.js
│
├── screenshots/
│   ├── architecture.svg
│   ├── landing-hero.png
│   ├── landing-features.png
│   ├── auth-modal.png
│   ├── beta-pricing.png
│   ├── chat-workspace.png
│   └── chat-empty-state.png
│
├── .gitignore
├── package.json                    # Root concurrently dev & install-all runner
└── README.md
```

---

Feel free to fork it and play around :)

**Built with React, Express, MongoDB Atlas, Google Gemini, ☕ and ❤️.**
