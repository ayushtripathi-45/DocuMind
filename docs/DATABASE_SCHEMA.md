# DOCUMIND — Database Schema

**Database:** PostgreSQL  
**Vector Extension:** pgvector  
**Architecture:** Modular Monolith

## 1. Database Structure

The database contains these main tables:

| Table | Purpose |
|---|---|
| users | User accounts and roles |
| user_settings | User preferences and storage quota |
| documents | Uploaded document information |
| document_chunks | Extracted text and embeddings |
| conversations | Document and support conversations |
| messages | User and AI messages |
| feedback | Feedback and bug reports |
| response_cache | Cached frequently asked questions |

## 2. PostgreSQL Schema

```sql
-- ==========================================
-- DOCUMIND DATABASE SCHEMA
-- ==========================================

-- Extensions
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS vector;

-- ==========================================
-- 1. ENUM TYPES
-- ==========================================

CREATE TYPE user_role AS ENUM (
    'guest',
    'student',
    'normal'
);

CREATE TYPE history_mode AS ENUM (
    'on',
    'off',
    'temporary'
);

CREATE TYPE document_status AS ENUM (
    'uploaded',
    'processing',
    'completed',
    'failed'
);

CREATE TYPE message_sender AS ENUM (
    'user',
    'assistant'
);

CREATE TYPE conversation_type AS ENUM (
    'document',
    'support'
);

CREATE TYPE feedback_status AS ENUM (
    'pending',
    'reviewed',
    'resolved'
);

-- ==========================================
-- 2. USERS TABLE
-- ==========================================

CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    name VARCHAR(100) NOT NULL,

    email VARCHAR(255) UNIQUE,

    password_hash TEXT,

    role user_role NOT NULL DEFAULT 'normal',

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    expires_at TIMESTAMPTZ,

    CONSTRAINT valid_user_account CHECK (
        (role = 'guest'
            AND email IS NULL
            AND password_hash IS NULL)
        OR
        (role IN ('student', 'normal')
            AND email IS NOT NULL
            AND password_hash IS NOT NULL)
    )
);

-- ==========================================
-- 3. USER SETTINGS TABLE
-- ==========================================

CREATE TABLE user_settings (
    setting_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID NOT NULL UNIQUE
        REFERENCES users(user_id) ON DELETE CASCADE,

    history_preference history_mode
        NOT NULL DEFAULT 'on',

    theme VARCHAR(10) DEFAULT 'system'
        CHECK (theme IN ('light', 'dark', 'system')),

    timezone VARCHAR(100) DEFAULT 'Asia/Kolkata',

    storage_limit_bytes BIGINT
        NOT NULL DEFAULT 52428800,

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- ==========================================
-- 4. DOCUMENTS TABLE
-- ==========================================

CREATE TABLE documents (
    document_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID NOT NULL
        REFERENCES users(user_id) ON DELETE CASCADE,

    file_name VARCHAR(255) NOT NULL,

    file_type VARCHAR(20) NOT NULL
        CHECK (file_type IN ('pdf', 'docx', 'pptx', 'txt')),

    file_size_bytes BIGINT NOT NULL
        CHECK (file_size_bytes > 0),

    file_path TEXT NOT NULL,

    status document_status DEFAULT 'uploaded',

    summary TEXT,

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- ==========================================
-- 5. DOCUMENT CHUNKS TABLE
-- ==========================================

CREATE TABLE document_chunks (
    chunk_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    document_id UUID NOT NULL
        REFERENCES documents(document_id) ON DELETE CASCADE,

    chunk_text TEXT NOT NULL,

    chunk_index INTEGER NOT NULL,

    -- Example dimension: 1536.
    -- Change this to match the selected embedding model.
    embedding VECTOR(1536),

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    UNIQUE(document_id, chunk_index)
);

-- ==========================================
-- 6. CONVERSATIONS TABLE
-- ==========================================

CREATE TABLE conversations (
    conversation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID NOT NULL
        REFERENCES users(user_id) ON DELETE CASCADE,

    document_id UUID
        REFERENCES documents(document_id) ON DELETE SET NULL,

    conversation_type conversation_type
        NOT NULL DEFAULT 'document',

    title VARCHAR(255),

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- ==========================================
-- 7. MESSAGES TABLE
-- ==========================================

CREATE TABLE messages (
    message_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    conversation_id UUID NOT NULL
        REFERENCES conversations(conversation_id) ON DELETE CASCADE,

    sender message_sender NOT NULL,

    message_text TEXT NOT NULL,

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- ==========================================
-- 8. FEEDBACK TABLE
-- ==========================================

CREATE TABLE feedback (
    feedback_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID
        REFERENCES users(user_id) ON DELETE SET NULL,

    category VARCHAR(50) NOT NULL
        CHECK (category IN ('bug', 'suggestion', 'general')),

    description TEXT NOT NULL,

    status feedback_status DEFAULT 'pending',

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- ==========================================
-- 9. RESPONSE CACHE TABLE
-- ==========================================

CREATE TABLE response_cache (
    cache_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id UUID NOT NULL
        REFERENCES users(user_id) ON DELETE CASCADE,

    document_id UUID NOT NULL
        REFERENCES documents(document_id) ON DELETE CASCADE,

    question_hash VARCHAR(64) NOT NULL,

    cached_answer TEXT NOT NULL,

    document_version VARCHAR(100),

    expires_at TIMESTAMPTZ,

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    UNIQUE(user_id, document_id, question_hash)
);

-- ==========================================
-- 10. INDEXES
-- ==========================================

CREATE INDEX idx_documents_user
ON documents(user_id);

CREATE INDEX idx_chunks_document
ON document_chunks(document_id);

CREATE INDEX idx_conversations_user
ON conversations(user_id);

CREATE INDEX idx_messages_conversation
ON messages(conversation_id);

CREATE INDEX idx_feedback_status
ON feedback(status);

CREATE INDEX idx_cache_lookup
ON response_cache(user_id, document_id, question_hash);

-- Vector similarity search index.
CREATE INDEX idx_chunks_embedding
ON document_chunks
USING hnsw (embedding vector_cosine_ops);

-- ==========================================
-- END OF DOCUMIND SCHEMA
-- ==========================================
```

## 3. Important Relationships

```mermaid
erDiagram
    USERS ||--|| USER_SETTINGS : has
    USERS ||--o{ DOCUMENTS : uploads
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : contains
    USERS ||--o{ CONVERSATIONS : creates
    DOCUMENTS o|--o{ CONVERSATIONS : relates_to
    CONVERSATIONS ||--o{ MESSAGES : contains
    USERS o|--o{ FEEDBACK : submits
    USERS ||--o{ RESPONSE_CACHE : owns
    DOCUMENTS ||--o{ RESPONSE_CACHE : caches
```

## 4. Important Implementation Notes

1. **Guest accounts:** Temporary guest accounts have no email or password and should have an expiry time. They should be cleaned up after expiry.
2. **Password security:** Store only password hashes, never plain-text passwords.
3. **Storage:** The default quota is 50 MB (52,428,800 bytes). Enforce actual usage checks in the backend.
4. **History:** When history is OFF, do not persist new messages. TEMPORARY conversations should exist only for the active session.
5. **Embeddings:** `VECTOR(1536)` is an example dimension. It must match the embedding model selected for DOCUMIND.
6. **Caching:** Cache keys must be scoped to the user and document. Invalidate cached answers when document content changes.
7. **Document ownership:** Backend queries must verify that the authenticated user owns the requested document.

## 5. Initial Database Setup

```sql
-- Create database (run separately)
CREATE DATABASE documind;

-- Connect to documind, then execute the schema above.
```

**Note:** The database must have the pgvector extension installed before enabling vector storage.