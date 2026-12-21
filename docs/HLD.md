# DOCUMIND — High-Level Design (HLD)

## 1. Project Overview

DOCUMIND is a RAG-based document intelligence web application that allows users to upload documents, generate summaries, extract useful information, and ask questions about their documents using AI.

**Architecture:** Modular Monolith

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| Vector Search | pgvector |
| AI Integration | LLM API |
| Document Processing | PDF, DOCX, PPTX, TXT parsers |
| Authentication | JWT / Secure Sessions |
| File Storage | Local Storage (Development) |

## 3. High-Level Architecture

```mermaid
flowchart TD
    U[User] --> FE[React Frontend]

    FE --> BE[Node.js / Express Backend]

    BE --> AUTH[Authentication Module]
    BE --> DOC[Document Management Module]
    BE --> RAG[RAG Module]
    BE --> CHAT[Chat Module]
    BE --> FEED[Feedback Module]

    DOC --> PARSER[Document Processing]
    PARSER --> DB[(PostgreSQL)]
    PARSER --> VS[(Vector Store)]

    RAG --> VS
    RAG --> AI[LLM API]
    AI --> BE

    AUTH --> DB
    CHAT --> DB
    FEED --> DB
```

## 4. Main Modules

- **Authentication:** Handles user registration, login, and access control.
- **User Management:** Manages profiles, preferences, and account settings.
- **Document Management:** Handles document uploads, storage, and processing.
- **Document Processing:** Extracts text and divides it into smaller chunks.
- **RAG Engine:** Retrieves relevant document chunks and generates context-based answers.
- **Chat Management:** Stores and manages document-related conversations.
- **Support Chatbot:** Helps users with general platform-related queries.
- **Feedback Management:** Collects user feedback and bug reports.

## 5. Main Application Workflow

```mermaid
flowchart TD
    A[Visit DOCUMIND] --> B[Landing Page]
    B --> C[Login / Signup]
    C --> D[User Dashboard]
    D --> E[Upload Document]
    E --> F[Document Processing]
    F --> G[Text Extraction]
    G --> H[Chunking and Embeddings]
    H --> I[Store in Database and Vector Store]
    I --> J[Document Ready]
    J --> K[Ask Questions]
    K --> L[RAG Retrieval]
    L --> M[LLM Generates Answer]
    M --> N[Display Answer]
```

## 6. RAG Workflow

1. User uploads a document.
2. The system extracts its text.
3. Extracted text is divided into smaller chunks.
4. Embeddings are generated for the chunks.
5. Chunks and embeddings are stored.
6. User asks a question.
7. The RAG engine retrieves relevant chunks.
8. Retrieved context is sent to the LLM.
9. The generated answer is displayed to the user.

## 7. Data Storage

DOCUMIND uses PostgreSQL for storing:

- User accounts and profiles.
- Document metadata.
- Extracted document information.
- Conversations and messages.
- User settings and preferences.
- Feedback and bug reports.

pgvector is used for storing and searching document embeddings. Original uploaded files are stored separately.

## 8. Security and Access Control

- Secure user authentication.
- User-specific document and conversation access.
- Role-based permissions.
- Protected backend APIs.
- Secure document handling.

## 9. Future Enhancements

- Support for additional document formats.
- Advanced document analysis.
- Improved document search.
- Cloud-based file storage.
- More AI-powered features.

## 10. Architecture Decision

DOCUMIND will initially follow a **Modular Monolith Architecture**. All backend modules will exist within one application while maintaining separate responsibilities.

This approach keeps development simple, makes debugging easier, and allows the application to evolve without introducing unnecessary microservice complexity.