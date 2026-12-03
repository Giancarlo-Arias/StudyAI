<div align="center">

# StudyAI

**Turn your study material into interactive learning.**

An AI-powered learning platform for Web and Mobile that generates quizzes from PDF documents and helps students track their progress.

[Web](studyai-web/README.md) · [Mobile](studyai-mobile/README.md) · [API](studyai-api/README.md) · [Español](README.es.md)

</div>

## Product preview

<p align="center">
  <a href="studyai-media/DashboardWeb1.png"><img src="studyai-media/DashboardWeb1.png" width="68%" alt="StudyAI web dashboard"></a>
  <a href="studyai-media/mobile/dashboard.jpeg"><img src="studyai-media/mobile/dashboard.jpeg" width="20%" alt="StudyAI mobile dashboard"></a>
</p>

| Platform | Product demo | AI quiz generation |
| --- | --- | --- |
| Web | [Watch demo](studyai-media/WebStudyAI-VersionNuevamasvisible.mp4) | [Watch generation](studyai-media/GenerandoQuizWebconAI.mp4) |
| Mobile | [Watch demo](studyai-media/Movil-VersionMejorada.mp4) | [Watch generation](studyai-media/Movil-GenerandoQuizz.mp4) |

**[Explore the full product showcase →](studyai-media/README.md)**

## Overview

StudyAI combines a web client, a mobile client and a shared REST API. Students upload PDF study material, generate multiple-choice questions grounded in their documents, practise, take exams and review their performance.

- **Document library:** upload, process and manage PDF study material.
- **AI quizzes:** configure difficulty and question count using retrieval-augmented generation (RAG).
- **Practice and exam modes:** answer questions, review results and receive explanations.
- **Learning analytics:** track attempts, document progress, topic performance and achievements.
- **Cross-platform access:** Web and Mobile connected to the same backend.

## Architecture

```mermaid
flowchart TB
    WEB["StudyAI Web · Next.js"] --> API["REST API · FastAPI"]
    MOBILE["StudyAI Mobile · React Native / Expo"] --> API
    API --> DOC["PDF extraction and chunking"]
    DOC --> EMB["Embeddings · multilingual-e5-small"]
    EMB --> PG[("PostgreSQL + pgvector")]
    PG --> SEARCH["Context retrieval"]
    SEARCH --> GEMINI["Gemini · Question generation"]
    GEMINI --> API
    API --> RESULTS["Quizzes · Attempts · Progress"]
    RESULTS --> PG
```

RAG retrieves relevant document chunks through semantic search and provides that context to Gemini for question generation.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Web | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Mobile | React Native, Expo, Expo Router, TypeScript |
| Backend | Python, FastAPI, Pydantic, REST API |
| AI | Google Gemini, RAG, Sentence Transformers, multilingual-e5-small |
| Data | PostgreSQL, pgvector, parameterized SQL, Alembic |
| Tooling | Docker, Pytest, pnpm |

## Repository structure

```text
StudyAI/
├── studyai-api/       # API, AI pipeline and persistence
├── studyai-web/       # Web client
├── studyai-mobile/    # Mobile client
└── studyai-media/     # Screenshots and product demos
```

## Getting started

1. [Configure the API and PostgreSQL](studyai-api/README.md).
2. [Run the web application](studyai-web/README.md).
3. [Run the mobile application](studyai-mobile/README.md).

## Project status

StudyAI is an ongoing personal project. Core document and quiz workflows are implemented. Automated topic-based reinforcement exercises and written-answer self-assessment remain future work.

