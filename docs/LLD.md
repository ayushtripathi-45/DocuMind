# DOCUMIND — Low-Level Design (LLD)

## 1. Architecture Overview

DOCUMIND follows a Modular Monolith Architecture.

The application will contain separate modules for authentication, user management, document processing, RAG, chatbot, history, and feedback.

All backend modules will run inside one Node.js application.

### Architecture

```mermaid
flowchart TD
    U[User] --> FE[React Frontend]
    FE --> API[Express Backend API]

    API --> AUTH[Authentication]
    API --> USER[User Management]
    API --> DOC[Document Management]
    API --> RAG[RAG Engine]
    API --> CHAT[Chatbot]
    API --> HISTORY[History Management]

    AUTH --> DB[(PostgreSQL)]
    USER --> DB
    DOC --> DB
    RAG --> DB
    CHAT --> DB
    HISTORY --> DB

    DOC --> FS[File Storage]
    RAG --> AI[LLM API]
    CHAT --> AI
```

---

## 2. Database Design

Database: PostgreSQL

### 2.1 Users Table

Stores user account information.

| Column | Type | Description |
|---|---|---|
| user_id | UUID | Unique user ID (Primary Key) |
| name | VARCHAR | User's full name |
| email | VARCHAR | Unique email address |
| password_hash | VARCHAR | Hashed password |
| role | ENUM | guest, student, normal |
| created_at | TIMESTAMP | Account creation date |

**Roles:**
- Guest: Temporary access with limited functionality.
- Student: Student account.
- Normal: General individual user account.

Guest sessions can be temporary and need not create permanent registered accounts.

### 2.2 User Settings Table

Stores individual user preferences.

| Column | Type | Description |
|---|---|---|
| setting_id | UUID | Primary Key |
| user_id | UUID | Foreign Key |
| history_mode | ENUM | on, off, temporary |
| theme | VARCHAR | light, dark, system |
| timezone | VARCHAR | User timezone |
| storage_limit_mb | INTEGER | Default 50 MB |

### 2.3 Documents Table

Stores uploaded document information.

| Column | Type | Description |
|---|---|---|
| document_id | UUID | Primary Key |
| user_id | UUID | Document owner |
| file_name | VARCHAR | Original file name |
| file_type | VARCHAR | PDF, DOCX, PPTX, TXT |
| file_size | BIGINT | File size in bytes |
| file_path | TEXT | Stored file location |
| status | ENUM | uploaded, processing, completed, failed |
| summary | TEXT | Generated summary |
| created_at | TIMESTAMP | Upload date |

### 2.4 Document Chunks Table

Stores extracted document text in smaller chunks.

| Column | Type | Description |
|---|---|---|
| chunk_id | UUID | Primary Key |
| document_id | UUID | Related document |
| chunk_text | TEXT | Extracted text |
| chunk_index | INTEGER | Chunk sequence |
| embedding | VECTOR | Vector representation |

The embedding column will use the pgvector extension.

### 2.5 Conversations Table

Stores user conversations.

| Column | Type | Description |
|---|---|---|
| conversation_id | UUID | Primary Key |
| user_id | UUID | Conversation owner |
| document_id | UUID | Related document (nullable) |
| title | VARCHAR | Conversation title |
| created_at | TIMESTAMP | Creation date |

### 2.6 Messages Table

Stores messages exchanged between the user and AI.

| Column | Type | Description |
|---|---|---|
| message_id | UUID | Primary Key |
| conversation_id | UUID | Related conversation |
| sender | ENUM | user, assistant |
| message_text | TEXT | Message content |
| created_at | TIMESTAMP | Message timestamp |

### 2.7 Feedback Table

Stores user feedback and bug reports.

| Column | Type | Description |
|---|---|---|
| feedback_id | UUID | Primary Key |
| user_id | UUID | User submitting feedback |
| category | VARCHAR | Bug, suggestion, general |
| description | TEXT | Feedback details |
| status | VARCHAR | pending, reviewed, resolved |
| created_at | TIMESTAMP | Submission date |

---

## 3. User Storage Management

Each registered user will have a maximum application storage quota of **50 MB** initially.

The quota will cover uploaded documents and other application-managed stored data according to the storage policy.

### Storage workflow

1. User uploads a document.
2. Backend checks the user's available storage.
3. If sufficient space exists, the document is accepted.
4. Document is saved in file storage.
5. Metadata is saved in PostgreSQL.
6. Storage usage is updated.

If the user exceeds the limit, the upload is rejected with a suitable message.

**Note:** The 50 MB limit is an application storage quota, not an AI model's memory or context-window limit.

---

## 4. History Management

DOCUMIND will provide three history modes.

| Mode | Behaviour |
|---|---|
| ON | Conversations are permanently saved. |
| OFF | New conversations are not saved permanently. |
| TEMPORARY | Conversations remain available only during the temporary session. |

The backend will check the user's history preference before saving messages.

Disabling history will not automatically delete previously saved conversations.

---

## 5. Document Processing and RAG Engine

The RAG engine is the main functionality of DOCUMIND.

It processes uploaded documents and allows users to ask questions based on their content.

### 5.1 Document Processing Workflow

```mermaid
flowchart TD
    A[Upload Document] --> B[Validate File]
    B --> C[Extract Text]
    C --> D[Clean and Normalize Text]
    D --> E[Split Text into Chunks]
    E --> F[Generate Embeddings]
    F --> G[Store Chunks and Embeddings]
    G --> H[Generate Document Summary]
    H --> I[Document Ready]
```

### 5.2 Processing Components

| Component | Responsibility |
|---|---|
| Extraction | Extract text from PDF, DOCX, PPTX and TXT. |
| Cleaning | Remove unnecessary characters and formatting. |
| Chunking | Divide extracted text into smaller sections. |
| Embedding | Convert text chunks into vector representations. |
| Vector Storage | Store embeddings using pgvector. |
| Analysis | Identify key points and important information. |
| Summarization | Generate a document summary. |

### 5.3 Question Answering Workflow

```mermaid
flowchart TD
    A[User Question] --> B[Generate Query Embedding]
    B --> C[Vector Similarity Search]
    C --> D[Retrieve Relevant Chunks]
    D --> E[Build Context]
    E --> F[Send Context and Question to LLM]
    F --> G[Generate Answer]
    G --> H[Display Answer]
```

The RAG engine should retrieve information only from documents the user is authorized to access.

---

## 6. AI Support Chatbot

The support chatbot will be separate from the document-based RAG assistant.

**Document Assistant:**
- Answers questions using uploaded documents.
- Retrieves relevant document chunks.
- Generates context-based responses.

**Support Chatbot:**
- Explains how to use DOCUMIND.
- Helps with upload-related issues.
- Answers general platform-related questions.
- Provides basic troubleshooting assistance.

Both will use the backend AI integration module but have separate workflows.

---

## 7. API Design

The frontend and backend will communicate through a single Express backend API.

There will be one base URL with multiple endpoints for different modules.

Example:

`/api/v1`

### 7.1 Authentication APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /auth/signup | Register user |
| POST | /auth/login | Login user |
| POST | /auth/logout | Logout user |
| GET | /auth/me | Get current user |

### 7.2 User APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /users/profile | Get profile |
| PUT | /users/profile | Update profile |
| GET | /users/settings | Get settings |
| PUT | /users/settings | Update settings |

### 7.3 Document APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /documents/upload | Upload document |
| GET | /documents | Get user's documents |
| GET | /documents/:id | Get document details |
| DELETE | /documents/:id | Delete document |
| GET | /documents/:id/status | Check processing status |

### 7.4 RAG APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /rag/ask | Ask questions about documents |
| GET | /rag/suggestions/:id | Get suggested questions |
| POST | /rag/analyze/:id | Analyze document |

### 7.5 Chatbot APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /chatbot/message | Send chatbot message |
| GET | /chatbot/history | Get chatbot history |

### 7.6 Feedback APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /feedback | Submit feedback |
| GET | /feedback | Get user's feedback |

---

## 8. Caching Mechanism

DOCUMIND will use caching to reduce repeated processing and improve response time.

### Frequently Asked Questions Cache

When a user asks a frequently repeated question, the system can check whether a suitable cached answer already exists.

```mermaid
flowchart TD
    A[User Question] --> B[Check Cache]
    B --> C{Cached Result Available?}
    C -->|Yes| D[Return Cached Answer]
    C -->|No| E[Process Question]
    E --> F[Generate Answer]
    F --> G[Save Cache Result]
    G --> H[Return Answer]
```

Cache entries should be scoped by user, document, and relevant document version to prevent one user's information from being returned to another user.

Cached answers should be invalidated when the related document changes or is deleted.

---

## 9. Server and Deployment Design

DOCUMIND will initially use a small deployment setup.

### Initial Setup

| Component | Deployment |
|---|---|
| Frontend | Static hosting |
| Backend | One Node.js server |
| Database | PostgreSQL |
| Vector Search | pgvector |
| File Storage | Local storage during development |
| AI Processing | External LLM API |

### Optional Second Server

If processing documents and handling user requests on the same server becomes a performance issue, document-processing tasks can be moved to a second worker server.

```mermaid
flowchart TD
    U[Users] --> FE[Frontend Hosting]
    FE --> S1[Backend Server]
    S1 --> DB[(PostgreSQL)]
    S1 --> AI[LLM API]
    S1 --> S2[Optional Processing Worker]
    S2 --> FS[File Storage]
```

A second server is optional, not required for the initial version.

---

## 10. Security

- Store passwords using a secure password-hashing algorithm such as Argon2id or bcrypt.
- Validate uploaded files and restrict allowed formats and file sizes.
- Authenticate protected API requests.
- Verify document ownership before accessing or deleting documents.
- Keep API keys and secrets on the backend.
- Apply user-specific access controls to documents, conversations, and cached data.
- Use HTTPS in production.

---

## 11. Final Design Decision

DOCUMIND will use:

- One React frontend.
- One Node.js/Express backend.
- One PostgreSQL database with pgvector.
- One RAG processing pipeline.
- One separate support chatbot.
- One shared backend API with module-specific endpoints.
- A 50 MB initial storage quota per user.
- An optional second worker server if processing demands increase.
- Caching for suitable frequently repeated questions.

The goal is to build a small, functional, secure, and maintainable application without unnecessary infrastructure complexity.