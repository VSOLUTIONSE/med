# MedAesthetics Bristol

Marketing website for MedAesthetics Bristol — a medical-led facial aesthetics clinic — with an AI assistant (RAG chatbot) that answers questions about treatments and pricing from a searchable knowledge base and direct clients with booking info and links. Staff can upload PDF documents to train the assistant.

Built on Next.js 16 (App Router, Turbopack), React 19, and the Vercel AI SDK v7.

## Tech Stack

- **Framework:** Next.js 16 (App Router, Turbopack), React 19, TypeScript 5
- **Styling:** Tailwind CSS v4 (CSS-first config), shadcn/ui components on Radix primitives, lucide-react icons
- **AI:** AI SDK v7 (`ai`, `@ai-sdk/react`), Google models via `@ai-sdk/google` — `gemini-3.6-flash` for chat, `gemini-embedding-2` for embeddings
- **Auth:** Clerk (`@clerk/nextjs`) — admin-only PDF upload via session role claim
- **Database:** Neon serverless Postgres + Drizzle ORM, pgvector for similarity search (HNSW index)
- **PDF processing:** `pdf-parse` + `@langchain/textsplitters`
- **Linting/formatting:** Biome

## Getting Started

Requires Node 20+ and a Neon Postgres database with the `pgvector` extension.

```bash
npm install
npm run dev      # start dev server (Turbopack)
```

Open [http://localhost:3000](http://localhost:3000) to see the result.

Other scripts:

```bash
npm run build    # production build (Turbopack)
npm run start    # serve the production build
npm run lint     # Biome check
npm run format   # Biome format --write
```

## Environment Variables

Create `.env.local` in the project root (never commit it):

```bash
NEON_DATABASE_URL=postgres://...          # Neon connection string
GOOGLE_GENERATIVE_AI_API_KEY=...          # Google AI Studio key
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=...     # Clerk publishable key
CLERK_SECRET_KEY=...                      # Clerk secret key
```

## The AI Assistant (RAG Pipeline)

**Knowledge base upload** (`/upload`, admin only):

1. Server action (`src/app/upload/actions.ts`) verifies the Clerk session has `metadata.role === "admin"`.
2. PDF text is extracted with `pdf-parse`, split into chunks with `@langchain/textsplitters`.
3. Chunks are embedded in batch (with an in-memory cache) and stored in the `documents` table (`content` + `embedding vector(768)`, HNSW cosine index).

**Chat** (`/chat` and the floating assistant widget):

1. `POST /api/chat` filters out greetings/small talk, then builds a conversation-aware search query from recent user messages.
2. `src/lib/search.ts` embeds the query and runs cosine-similarity search over `documents` (top 8, similarity threshold 0.35).
3. Retrieved chunks are injected into the system prompt and the response is streamed via `streamText` using the AI SDK UI message stream.

The assistant answers only from the knowledge base and falls back to a phone/booking prompt when it has nothing on file.

## Database

Schema lives in `src/lib/db-schema.ts`; migrations are generated into `migrations/` via drizzle-kit (reads `NEON_DATABASE_URL` from `.env.local`):

```bash
npx drizzle-kit generate   # generate migration SQL from schema changes
npx drizzle-kit push       # apply schema directly to the database
```

## Project Structure

```
src/
  app/
    page.tsx             # Landing page
    chat/                # Full-page chatbot
    treatments/, contact/, privacy/, terms/, cookies/
    upload/              # Admin PDF knowledge-base upload (+ server actions)
    sign-in/             # Clerk sign-in
    api/chat/            # RAG chat API route
    MedspaAssistant.tsx  # Floating AI chat widget
    Navbar.tsx, Footer.tsx, TreatmentCard.tsx
    DevToolbar.tsx       # Dev-only toolbar (development env)
  components/
    ai-elements/         # Conversation, Message, Response, PromptInput, ...
    ui/                  # shadcn/ui primitives
  lib/
    chunking.ts          # Text splitting for PDF content
    db-config.ts         # Neon + Drizzle client
    db-schema.ts         # documents table (content, embedding)
    embeddings.ts        # Gemini embeddings + caching
    search.ts            # Vector similarity search
  hooks/                 # Shared hooks
  types/                 # Shared types
  proxy.ts               # Clerk middleware
migrations/              # drizzle-kit output (SQL + snapshots)
design.md                # Locked design system (source of truth)
tokens.css               # Design tokens (--color-*, --font-*, --space-*, ...)
```

## Design System

The design system is locked — read `design.md` before touching any UI:

- Palette: paper `oklch(97% 0.008 35)`, accent dusty rose `oklch(62% 0.14 5)`, dark ink `oklch(18% 0.010 30)`
- Typography: Manrope 700 display, Geist 400 body, Geist Mono mono
- All colors/fonts/spacing come from `tokens.css` custom properties used as Tailwind arbitrary values: `bg-[var(--color-paper)]`, `font-[var(--font-display)]`, etc.
- Do **not** use hardcoded hex colors or raw Tailwind palette classes (`bg-slate-500`) in app pages/components — use tokens. shadcn/ui variables are mapped to these tokens in `globals.css`.

## Deployment

The easiest way to deploy is on the [Vercel Platform](https://vercel.com/new). Set the environment variables above in the project settings, and point `NEON_DATABASE_URL` at your production Neon database.
