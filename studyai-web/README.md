# StudyAI Web

The **Next.js** frontend for StudyAI, an AI-powered learning platform that turns PDF study material into quizzes.

[Main project](../README.md) · [Backend](../studyai-api/README.md) · [Español](README.es.md)

## Product preview

[![StudyAI Web dashboard](../studyai-media/DashboardWeb1.png)](../studyai-media/DashboardWeb1.png)

[Watch web demo](../studyai-media/WebStudyAI-VersionNuevamasvisible.mp4) · [Watch AI quiz generation](../studyai-media/GenerandoQuizWebconAI.mp4) · [Full showcase](../studyai-media/README.md#web)

## Features

- **Account:** registration, email verification, sign-in, sign-out, password recovery and profile.
- **Documents:** PDF upload and management, content and associated quizzes.
- **Quizzes:** document-based generation with title, difficulty and question count.
- **Assessment:** quiz completion, results, attempt history and answer review.
- **Dashboard:** activity, results, document progress and achievements.
- **Adaptive interface:** responsive design, light and dark themes, system preferences and reduced motion support.

## Tech stack

| Category | Technology |
| --- | --- |
| Framework | Next.js 16 with App Router |
| UI | React 19 and TypeScript |
| Styling | Tailwind CSS 4 and CSS |
| Charts | Recharts |
| Fonts | Geist, Geist Mono and Poppins |
| Package manager | pnpm |
| Backend | FastAPI, PostgreSQL and pgvector |

The project uses Server Components, Route Handlers, Cache Components, Partial Prefetching and React Compiler. Client components handle interactive controls and animations where required.

## Requirements

- Node.js 20.9 or later.
- pnpm 12.16.1. If Corepack is available, enable it with `corepack enable`.
- A configured, running [StudyAI API](../studyai-api/README.md).

## Installation

From the repository root:

```bash
cd studyai-web
pnpm install
```

Create `.env.local` inside `studyai-web`:

```dotenv
API_BASE_URL=http://127.0.0.1:8000/api/v1
```

The API address must be reachable from the Next.js server. Adjust the host or port as necessary. This is a server-side variable and does not require the `NEXT_PUBLIC_` prefix.

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). See the [backend guide](../studyai-api/README.md) for PostgreSQL, email and AI configuration.

## Commands

```bash
pnpm dev                # Development
pnpm exec tsc --noEmit  # Type checking
pnpm lint               # ESLint
pnpm build              # Production build
pnpm start              # Production server after building
```

## Structure

```text
studyai-web/
├── src/
│   ├── app/          # Next.js routes, layouts and Route Handlers
│   ├── assets/       # Icons, fonts and visual assets
│   ├── components/   # UI components
│   ├── lib/          # API access, sessions and validation
│   └── types/        # Shared data types
├── public/           # Static files
├── next.config.ts
├── package.json
└── pnpm-lock.yaml
```

## Authentication and API communication

The browser uses Next.js routes for backend operations. The session token is stored in an HttpOnly cookie, and authenticated API calls are made on the server. Modules marked `server-only` keep private configuration out of client code.

Environment files are excluded from Git. Never commit secrets, credentials or tokens.

## Status

In development. Authentication, documents, quizzes and progress views are implemented; full functionality requires configured backend services.
