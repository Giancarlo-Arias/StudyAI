# StudyAI API

The backend of StudyAI, an AI-powered learning platform that uses retrieval-augmented generation (RAG) to turn PDF documents into personalized quizzes.

[Main project](../README.md) · [Español](README.es.md)

## Features

- JWT authentication, registration and email verification.
- PDF upload, processing, retrieval and deletion.
- Text extraction, page-level chunking and embeddings.
- Semantic search with PostgreSQL and pgvector, scoped to the user's documents.
- Quiz generation with Gemini, configurable difficulty and question count.
- Multiple-choice assessment, automatic grading and explanations.
- Attempt history, document progress, achievements and dashboard statistics.

## Tech stack

| Category | Technology |
| --- | --- |
| Language | Python 3.12 |
| Framework | FastAPI |
| Validation | Pydantic |
| Database | PostgreSQL 17 |
| Vector search | pgvector |
| Data access | SQLAlchemy Core and direct SQL |
| Migrations | Alembic |
| AI | Google Gemini |
| Embeddings | multilingual-e5-small |
| Machine learning | Sentence Transformers and PyTorch |
| Documents | PyPDF |
| Authentication | JWT and Argon2id |
| Infrastructure | Docker |
| Testing | Pytest |

## Architecture

```text
studyai-api/
├── app/
│   ├── api/v1/routers/   # REST endpoints
│   ├── core/             # Configuration and security
│   ├── db/               # PostgreSQL connection
│   ├── repositories/     # SQL queries
│   ├── schemas/          # Pydantic models
│   ├── services/         # Business logic and AI
│   └── main.py
├── migrations/           # Alembic migrations
├── test/                 # Automated tests
├── alembic.ini
├── .env.example
└── requirements.txt
```

Data access uses parameterized SQL queries and transactions without an ORM.

## RAG workflow

`multilingual-e5-small` produces 384-dimensional embeddings; Google Gemini generates questions, choices and explanations from retrieved document context.

1. Upload a PDF.
2. Extract text and split it into chunks.
3. Generate embeddings and store them in PostgreSQL.
4. Retrieve relevant chunks with pgvector.
5. Generate questions using Gemini and the retrieved context.
6. Validate the question structure with Pydantic and persist the quiz.
7. Submit answers, receive a grade and update history, progress and achievements.

## Getting started

Requirements: Python 3.12, Docker Desktop, PostgreSQL with pgvector, Git.

### 1. Start PostgreSQL

From the repository root:

```powershell
docker compose up -d
```

### 2. Create a virtual environment

From `studyai-api/`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### 3. Configure environment variables

```powershell
Copy-Item .env.example .env
```

Configure PostgreSQL, JWT secrets, email and `GEMINI_API_KEY`. Never commit environment secrets.

### 4. Apply migrations

```powershell
python -m alembic upgrade head
```

The project uses `studyai_db` for development and `studyai_test_db` for automated tests.

### 5. Start FastAPI

```powershell
python -m uvicorn app.main:app --reload
```

[Swagger UI](http://127.0.0.1:8000/docs) · [ReDoc](http://127.0.0.1:8000/redoc)

## REST API

Endpoints use the `/api/v1` prefix.

| Module | Endpoints |
| --- | --- |
| Authentication | `/auth/register`, `/auth/login`, `/auth/me`, `/auth/verify-email` |
| Documents | `/documents`, `/documents/upload`, `/documents/{document_id}` |
| Semantic search | `/search` |
| Quizzes | `/quizzes`, `/quizzes/generate`, `/quizzes/{quiz_id}` |
| Assessment | `/quizzes/{quiz_id}/submit` |
| Attempts | `/quizzes/{quiz_id}/attempts` |
| Review | `/quizzes/{quiz_id}/attempts/{attempt_id}` |
| Progress | `/progress`, `/progress/documents` |
| Achievements | `/achievements` |
| Dashboard | `/dashboard` |

See the interactive FastAPI documentation for methods, parameters, schemas and responses.

## Security

JWT authentication, Argon2id password hashing, email verification and owner-based authorization. Document, quiz and result queries are scoped to the authenticated user. Correct answers are not exposed before assessment submission.

## Testing

Pytest covers functional checks, PostgreSQL integration, authentication and authorization.

```powershell
python -m pytest -v
```

## Project status

Core backend functionality is implemented. The Web and Mobile clients use the shared API. Production configuration and deployment remain future work.
