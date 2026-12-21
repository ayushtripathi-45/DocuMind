# DOCUMIND — System Diagrams

This document contains the four main diagrams explaining DOCUMIND's architecture and working.

## 1. High-Level Design (HLD)

Overall system architecture and communication between major components.

```mermaid
flowchart TD
    U[User] --> FE[React Frontend]
    FE --> BE[Node.js / Express Backend]

    BE --> AUTH[Authentication]
    BE --> USER[User Management]
    BE --> DOC[Document Management]
    BE --> RAG[RAG Engine]
    BE --> CHAT[Support Chatbot]
    BE --> HISTORY[History Management]
    BE --> FEEDBACK[Feedback]

    AUTH --> DB[(PostgreSQL)]
    USER --> DB
    DOC --> DB
    RAG --> DB
    CHAT --> DB
    HISTORY --> DB
    FEEDBACK --> DB

    DOC --> FS[File Storage]
    RAG --> AI[External AI APIs]
    CHAT --> AI
```

## 2. Low-Level Design (LLD)

Internal backend modules and their interactions.

```mermaid
flowchart TD
    API[Express API Layer]
    API --> MW[Middleware]
    MW --> ROUTES[Routes]
    ROUTES --> CTRL[Controllers]

    CTRL --> AUTH[Auth Service]
    CTRL --> USER[User Service]
    CTRL --> DOC[Document Service]
    CTRL --> RAG[RAG Service]
    CTRL --> CHAT[Chatbot Service]
    CTRL --> HISTORY[History Service]
    CTRL --> FEEDBACK[Feedback Service]

    DOC --> PARSER[Document Parser]
    PARSER --> CLEAN[Text Cleaning]
    CLEAN --> CHUNK[Text Chunking]
    CHUNK --> EMBED[Embedding Service]

    RAG --> RETRIEVE[Retrieval Service]
    RETRIEVE --> VECTOR[(pgvector)]

    AUTH --> DB[(PostgreSQL)]
    USER --> DB
    DOC --> DB
    EMBED --> DB
    CHAT --> DB
    HISTORY --> DB
    FEEDBACK --> DB
```

## 3. RAG Workflow

How DOCUMIND processes documents and generates answers using retrieved information.

```mermaid
flowchart TD
    A[Upload Document] --> B[File Validation]
    B --> C[Text Extraction]
    C --> D[Text Cleaning]
    D --> E[Chunking]
    E --> F[Generate Embeddings]
    F --> G[Store Chunks and Vectors]
    G --> H[Document Ready]

    H --> I[User Asks Question]
    I --> J[Generate Query Embedding]
    J --> K[Vector Similarity Search]
    K --> L[Retrieve Relevant Chunks]
    L --> M[Build Context]
    M --> N[Send Context to LLM]
    N --> O[Generate Answer]
    O --> P[Display Answer]
```

## 4. Complete Application Workflow

End-to-end journey from visiting DOCUMIND to using its features.

```mermaid
flowchart TD
    A[Visit DOCUMIND] --> B[Landing Page]
    B --> C[Login / Signup]
    C --> D[Authentication]
    D --> E[Profile Setup]
    E --> F[User Dashboard]

    F --> G{Choose Feature}

    G -->|Documents| H[Upload Document]
    H --> I[Document Processing]
    I --> J[Document Ready]
    J --> K[Ask Questions]
    K --> L[RAG Engine]
    L --> M[AI Generated Answers]

    G -->|Support| N[Support Chatbot]
    N --> O[AI Support Response]

    G -->|History| P[View Conversations]
    G -->|Settings| Q[Manage Profile and Preferences]
    G -->|Feedback| R[Submit Feedback]

    M --> S[Save History if Enabled]
    O --> S
    S --> F

    P --> F
    Q --> F
    R --> F
```