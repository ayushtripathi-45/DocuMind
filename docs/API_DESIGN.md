# DOCUMIND — API Design & Integration

## 1. Overview

DOCUMIND uses APIs to connect the React frontend with the Node.js backend and external AI services.

The application will primarily follow **REST API architecture** for communication between frontend and backend.

## 2. API Types and Technologies

| API / Technology | Purpose | Usage in DOCUMIND |
|---|---|---|
| REST API | Client-server communication | Main frontend and backend communication |
| HTTP / HTTPS | Request and response protocol | Transfers data securely |
| JSON | Data exchange format | Sends and receives structured data |
| Multipart Form Data | File uploads | Upload PDF, DOCX, PPTX and TXT |
| Streaming API | Incremental response delivery | Display AI answers as they are generated |
| WebSocket | Real-time, two-way communication | Optional future real-time features |
| External LLM API | AI integration | Summarization, analysis and RAG answers |
| Embedding API | Text-to-vector conversion | Generate document embeddings |

**Initial decision:** Use REST APIs, JSON, multipart uploads, and an external LLM/embedding API. Add streaming when the basic RAG workflow works. WebSockets are not required initially.

## 3. REST API Architecture

REST (Representational State Transfer) is an architectural style used for communication between clients and servers.

DOCUMIND will use a single backend base URL:

`/api/v1`

### HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve information | Get user documents |
| POST | Create or submit data | Upload a document |
| PUT | Update existing data | Update user profile |
| PATCH | Partially update data | Change theme |
| DELETE | Remove data | Delete a document |

## 4. Main API Modules

### 4.1 Authentication API

Handles user registration, login, logout, and authentication.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /auth/signup | Register |
| POST | /auth/login | Login |
| POST | /auth/logout | Logout |
| GET | /auth/me | Current user details |

### 4.2 User API

Manages user profiles and preferences.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /users/profile | Fetch profile |
| PUT | /users/profile | Update profile |
| GET | /users/settings | Fetch settings |
| PATCH | /users/settings | Update preferences |

### 4.3 Document API

Manages document uploads and operations.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /documents/upload | Upload document |
| GET | /documents | List documents |
| GET | /documents/:id | Document details |
| GET | /documents/:id/status | Processing status |
| DELETE | /documents/:id | Delete document |

Document uploads will use `multipart/form-data`.

### 4.4 RAG API

Handles document-based questions and analysis.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /rag/ask | Ask document questions |
| POST | /rag/analyze/:id | Analyze document |
| GET | /rag/suggestions/:id | Suggested questions |

### 4.5 Chatbot API

Handles general DOCUMIND support queries.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /chatbot/message | Send support query |
| GET | /chatbot/history | Retrieve saved history |

### 4.6 Feedback API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /feedback | Submit feedback |
| GET | /feedback | Retrieve user's feedback |

---

## 5. Frontend to Backend Workflow

The frontend communicates with the backend using REST APIs.

```mermaid
flowchart TD
    A[React Frontend] --> B[API Request]
    B --> C[Express Backend]
    C --> D[Authentication Middleware]
    D --> E[Route and Controller]
    E --> F[Business Logic / Service]
    F --> G[PostgreSQL / File Storage]
    G --> H[API Response]
    H --> I[React UI Update]
```

Example:

A user opens the dashboard.

1. React sends a GET request to `/api/v1/documents`.
2. Backend verifies the user's authentication.
3. Backend fetches documents belonging to that user.
4. Backend returns JSON data.
5. React displays the documents.

## 6. RAG API Workflow

DOCUMIND will use external APIs for embedding generation and LLM responses.

```mermaid
flowchart TD
    A[Document Upload] --> B[Backend]
    B --> C[Text Extraction]
    C --> D[Chunking]
    D --> E[Embedding API]
    E --> F[Store Vectors in pgvector]

    G[User Question] --> H[RAG API]
    H --> I[Generate Query Embedding]
    I --> J[Vector Search]
    J --> K[Retrieve Relevant Chunks]
    K --> L[LLM API]
    L --> M[Answer to Frontend]
```

### APIs Required

- **Document Parser:** Extract text from supported document formats using backend libraries.
- **Embedding API:** Convert text chunks and questions into vector embeddings.
- **LLM API:** Generate summaries, analysis, and context-based answers.
- **Vector Search:** Retrieve relevant chunks using PostgreSQL and pgvector.

## 7. Support Chatbot Workflow

The support chatbot is independent of the document RAG system.

```mermaid
flowchart TD
    A[User Message] --> B[Chatbot API]
    B --> C[Backend]
    C --> D[Support Context / Instructions]
    D --> E[LLM API]
    E --> F[Generated Response]
    F --> G[Frontend Chat UI]
```

It will help users with:
- Upload-related problems.
- Account and dashboard navigation.
- General DOCUMIND functionality.
- Basic troubleshooting.

## 8. Streaming API

Normal REST requests generally return a response after processing is complete.

For AI responses, DOCUMIND can use **Server-Sent Events (SSE)** to stream generated text progressively.

```mermaid
flowchart TD
    A[User Question] --> B[Frontend REST Request]
    B --> C[Backend RAG Processing]
    C --> D[LLM Streaming Response]
    D --> E[SSE Stream]
    E --> F[Frontend Displays Tokens]
```

**Recommendation:** Start with normal REST responses. Introduce SSE when implementing the AI chat interface.

## 9. Caching API Workflow

Caching will reduce repeated AI processing for suitable questions.

```mermaid
flowchart TD
    A[User Question] --> B[Backend]
    B --> C[Check Response Cache]
    C --> D{Cache Hit?}
    D -->|Yes| E[Return Cached Response]
    D -->|No| F[Call RAG / LLM]
    F --> G[Save Response in Cache]
    G --> H[Return Response]
```

Cached answers must be scoped to the relevant user and document. They should be invalidated when document content changes.

## 10. API Security

- Use HTTPS in production.
- Authenticate protected requests using secure sessions or JWT.
- Validate request bodies and uploaded files.
- Apply rate limits to authentication and AI endpoints.
- Keep external API keys in backend environment variables.
- Verify user ownership before accessing documents.
- Never expose database credentials or private API keys in React.

## 11. Recommended API Stack

| Requirement | Recommended Choice |
|---|---|
| API Architecture | REST |
| Backend Framework | Express.js |
| Request Protocol | HTTPS |
| Data Format | JSON |
| File Upload | Multer + multipart/form-data |
| AI Integration | External LLM API |
| Embeddings | Embedding API |
| Vector Search | pgvector |
| AI Streaming | Server-Sent Events (SSE) |
| Caching | PostgreSQL initially |
| API Testing | Postman |

## 12. Final Decision

DOCUMIND will initially use:

1. REST APIs for frontend-backend communication.
2. JSON for normal data exchange.
3. Multipart Form Data for document uploads.
4. External embedding and LLM APIs for RAG.
5. SSE for future streaming AI responses.
6. PostgreSQL and pgvector for persistent data and vector search.
7. Backend caching for frequently repeated questions.

The API architecture will remain inside the modular monolith. Separate API endpoints will serve individual modules without requiring separate backend servers.