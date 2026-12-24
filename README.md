# DocMind

### AI-Powered Document Intelligence Platform

Currently Building **DocMind**  a full-stack web application that aims to make understanding and interacting with documents easier through Artificial Intelligence and Retrieval-Augmented Generation (RAG).

The idea is simple: upload a document, let DocMind process its content, and interact with the information through an AI-powered assistant.

This project is currently under active development. The goal is to build it step by step while exploring full-stack development, RAG implementation, backend architecture, and system design.

---

## Project Vision

DocMind aims to provide a centralized platform where users can upload documents and interact with their content instead of manually searching through lengthy files.

The application is planned to support:

- Uploading PDF, DOCX, and PPTX documents.
- AI-generated document summaries.
- Extraction of important points and key insights.
- Context-aware question answering.
- An AI chatbot that answers questions based on uploaded documents.
- Generation of notes and quizzes from document content.
- Conversation history and document management.
- Source references to identify where answers came from.

*These are planned features and will be implemented progressively.*

---

## Proposed Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Animations | GSAP, Framer Motion |
| Backend | Node.js, Express.js |
| AI Service | Python, FastAPI |
| Database | PostgreSQL |
| Vector Search | pgvector |
| Background Jobs | Redis, BullMQ |
| Authentication | JWT, bcrypt |
| Document Storage | S3-compatible object storage |
| AI Integration | Embedding Models, LLM APIs |

The technology stack may evolve during development as architectural requirements become clearer.

---

## System Design

### 1. High-Level Architecture (HLD)

DocMind is planned around a **Modular Monolith architecture with a separate Python AI service**.

The main backend will handle application logic, authentication, document management, and conversations. The Python service will handle document processing and RAG-related operations.

```mermaid
flowchart TD
    U[User] --> FE[React Frontend]
    FE --> BE[Node.js / Express Backend]

    BE --> AUTH[Authentication Module]
    BE --> DOC[Document Module]
    BE --> CHAT[Chat Module]
    BE --> CONV[Conversation Module]

    AUTH --> DB[(PostgreSQL)]
    DOC --> DB
    CHAT --> DB
    CONV --> DB

    DOC --> STORE[Object Storage]
    DOC --> QUEUE[Redis / BullMQ]

    QUEUE --> WORKER[Background Worker]
    WORKER --> AI[Python FastAPI AI Service]

    AI --> PARSE[Document Parsing]
    AI --> CHUNK[Text Chunking]
    AI --> EMBED[Embedding Generation]

    EMBED --> VECTOR[(PostgreSQL + pgvector)]

    CHAT --> AI
    AI --> RETRIEVE[Semantic Retrieval]
    RETRIEVE --> VECTOR
    RETRIEVE --> LLM[LLM Integration]
    LLM --> BE
```

*This is the proposed architecture, not the current implementation.*

### 2. Backend Architecture

The Node.js backend will follow a modular structure to maintain separation of concerns.

Planned modules:

| Module | Responsibility |
|---|---|
| Auth | Signup, login, authentication |
| Users | User profiles and account management |
| Documents | Uploading and managing documents |
| Chat | Handling user questions and AI responses |
| Conversations | Managing chat history |
| Analytics | Usage statistics (future scope) |

Each module can follow a layered structure:

```text
Module
  ├── Routes
  ├── Controllers
  ├── Services
  ├── Repositories
  └── Validators
```

This approach separates HTTP handling, business logic, database operations, and input validation.

### 3. Document Processing Pipeline

When a user uploads a document, the planned processing flow is:

```mermaid
flowchart TD
    A[Document Upload] --> B[File Validation]
    B --> C[Store Original Document]
    C --> D[Create Processing Job]
    D --> E[Extract Text]
    E --> F[Clean Extracted Text]
    F --> G[Split into Chunks]
    G --> H[Generate Embeddings]
    H --> I[Store Chunks and Vectors]
    I --> J[Document Ready]
```

Document processing will run asynchronously so that users do not have to wait for the entire pipeline to finish during the upload request.

### 4. RAG-Based Question Answering

DocMind will use Retrieval-Augmented Generation to answer questions using the content of uploaded documents.

The planned workflow:

```mermaid
flowchart TD
    A[User Asks a Question] --> B[Generate Query Embedding]
    B --> C[Similarity Search]
    C --> D[Retrieve Relevant Chunks]
    D --> E[Build Context]
    E --> F[Send Context and Question to LLM]
    F --> G[Generate Answer]
    G --> H[Return Answer with Sources]
```

The objective is to generate responses grounded in the user's documents rather than relying only on the language model's general knowledge.

---

## Project Structure

The repository is currently being organized into the following main areas:

```text
DocMind/
│
├── backend/       # Node.js backend
│
├── frontend/      # React frontend
│
├── RAG/           # RAG and document processing components
│
├── docs/          # Architecture and project documentation
│
├── .gitignore
└── README.md
```

The internal folder structures will be expanded as development progresses.

---

## Development Roadmap

Development will be carried out incrementally.

- [ ] **Phase 1 — Project Foundation**
  - Repository setup
  - System design and architecture
  - Frontend and backend initialization

- [ ] **Phase 2 — Frontend Development**
  - Landing page
  - Authentication pages
  - Dashboard
  - Document workspace

- [ ] **Phase 3 — Backend Development**
  - Express server setup
  - Modular backend structure
  - Database integration
  - Authentication APIs

- [ ] **Phase 4 — Document Management**
  - File upload
  - File validation
  - Document storage
  - Processing status

- [ ] **Phase 5 — RAG Implementation**
  - Text extraction
  - Text chunking
  - Embeddings
  - Vector storage
  - Semantic retrieval

- [ ] **Phase 6 — AI Features**
  - Document summarization
  - Question answering
  - AI chatbot
  - Source-based responses
  - Notes and quiz generation

- [ ] **Phase 7 — Advanced System Design**
  - Background job processing
  - Redis integration
  - Caching
  - Rate limiting
  - Error handling and retries
  - Response streaming

- [ ] **Phase 8 — Testing and Deployment**
  - API testing
  - Frontend and backend integration
  - Security checks
  - Deployment

---

## Learning Objectives

This project is also a practical learning experience focused on:

- Building a full-stack application from scratch.
- Understanding modular monolith architecture.
- Implementing layered backend architecture.
- Learning REST API design and database relationships.
- Understanding Retrieval-Augmented Generation.
- Working with embeddings and vector similarity search.
- Integrating Python AI services with a Node.js backend.
- Applying real-world system design concepts.
- Managing a project using Git and GitHub.

---

## Development Status

<sub>WORK IN PROGRESS</sub>

DocMind is currently in its initial setup and architecture-planning stage. Features, implementation details, and system design decisions will be updated as development continues.

**The goal is to build, understand, and improve—not just complete the application.**

---

*Built as a learning-driven full-stack and RAG-based project.*
