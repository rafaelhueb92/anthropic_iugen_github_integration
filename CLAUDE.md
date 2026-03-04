# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server (Turbopack)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run Vitest unit tests
npm run db:reset     # Reset database (destructive)
```

To run a single test file: `npx vitest run src/path/to/test.ts`

## Environment

Create a `.env` file with:
```
ANTHROPIC_API_KEY=your_key   # Optional — falls back to MockLanguageModel without it
JWT_SECRET=your_secret       # Optional — defaults to "development-secret-key"
```

## Architecture

UIGen is a Next.js 15 app (App Router) where users describe React components in a chat interface and Claude generates the code. Components are rendered live in an iframe using a virtual (in-memory) file system — nothing is written to disk.

### Request Flow

1. User sends a message → `ChatProvider` calls Vercel AI SDK's `useChat`
2. POST to `/api/chat` with `{ messages, files, projectId }`
3. `streamText()` calls Claude (`claude-haiku-4-5` by default) with two tools:
   - `str_replace_editor` — creates/edits files in the virtual FS
   - `file_manager` — deletes/renames files in the virtual FS
4. Tool calls are intercepted client-side via `onToolCall` → `FileSystemContext.handleToolCall()`
5. Virtual FS updates trigger a `refreshTrigger` state change
6. `PreviewFrame` transforms JSX via `@babel/standalone` and renders it in an iframe
7. On stream finish, if authenticated, the project (messages + serialized FS) is saved to SQLite via Prisma

### Key Abstractions

**Virtual File System** (`src/lib/file-system.ts`): In-memory Map-based FS. `VirtualFileSystem` is instantiated fresh on each API call, populated from serialized client-side state, then re-serialized and saved back to the DB on finish.

**AI Provider** (`src/lib/provider.ts`): `getLanguageModel()` returns the Anthropic model when `ANTHROPIC_API_KEY` is set, otherwise a `MockLanguageModel` that returns canned component examples.

**JSX Transformer** (`src/lib/transform/jsx-transformer.ts`): Runs in the browser; uses Babel standalone to transpile React/JSX to executable code, builds an import map for module resolution, and injects it into the preview iframe.

**Authentication** (`src/lib/auth.ts`): JWT (HS256, 7-day expiry) stored in HTTP-only cookies. Anonymous users are tracked via browser storage (`anon-work-tracker`). Server actions in `src/actions/` handle auth and project operations.

**Contexts** (`src/lib/contexts/`):
- `FileSystemContext` — owns the virtual FS state, exposes `handleToolCall` for Claude tool responses
- `ChatProvider` — wraps Vercel AI SDK `useChat`, syncs FS with chat, tracks anonymous work

### Component Layout

```
MainContent
├── Left panel: ChatInterface (MessageList + MessageInput)
└── Right panel (tabs):
    ├── Preview: PreviewFrame (iframe with Babel-transformed JSX)
    └── Code: FileTree + CodeEditor (Monaco)
```

### Database (Prisma + SQLite)

Two models: `User` (auth) and `Project` (stores `messages` and `data` as JSON strings).

Path alias `@/*` maps to `src/*`.
