# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (with Turbopack)
npm run dev

# Production build and start
npm run build
npm start

# Lint
npm run lint

# Tests (Vitest)
npm test

# Run a single test file
npx vitest src/components/chat/__tests__/ChatInterface.test.tsx

# Database reset
npm run db:reset
```

The dev server requires `NODE_OPTIONS='--require ./node-compat.cjs'` (already in the npm scripts) due to Node.js compatibility shims for certain dependencies.

## Environment

Set `ANTHROPIC_API_KEY` to enable AI features. Without it, the app falls back to `MockLanguageModel` (`src/lib/provider.ts`), which generates deterministic component code without making API calls.

## Architecture

UIGen is an AI-powered React component IDE with a virtual file system — no component files are ever written to disk.

### Layout

The UI (`src/app/main-content.tsx`) is a two-panel resizable layout:
- **Left (35%):** Chat interface
- **Right (65%):** Tabs for live Preview (iframe) or Code view (FileTree + Monaco editor)

### State Management

Two React contexts power the app:
- **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`): Manages the in-memory `VirtualFileSystem` (`src/lib/file-system.ts`) — a serializable tree structure supporting CRUD and rename operations.
- **ChatContext** (`src/lib/contexts/chat-context.tsx`): Manages chat messages and submission via Vercel AI SDK. On each submission, it sends messages + serialized file system state to `/api/chat`.

### AI Integration (`src/app/api/chat/route.ts`)

- Uses Vercel AI SDK `streamText()` with Claude (model configured in `src/lib/provider.ts`)
- Claude is given two tools:
  - `str_replace_editor`: create, view, replace text, or insert at line in virtual files
  - `file_manager`: rename or delete files/directories
- System prompt (`src/lib/prompts/generation.tsx`) instructs Claude to always produce `/App.jsx` as the entry point and use Tailwind CSS exclusively
- `maxSteps: 40`, `maxTokens: 10000`, 120s timeout, ephemeral prompt caching enabled

### Live Preview Pipeline (`src/components/preview/PreviewFrame.tsx`)

1. Detects file system changes via `refreshTrigger`
2. `jsx-transformer.ts` uses `@babel/standalone` to transpile JSX/TS to runnable JS
3. Creates blob URLs per file and an import map pointing to `esm.sh` CDN for npm packages
4. Injects Tailwind CSS via CDN `<style>` tag
5. Renders the result in a sandboxed `<iframe>`

### Auth & Persistence

- JWT sessions via `jose` library, stored in HTTP-only cookies (7-day expiry) — see `src/lib/auth.ts`
- Server actions in `src/actions/` handle sign-up, sign-in, sign-out, and project CRUD
- Prisma + SQLite (`prisma/schema.prisma`): two models — `User` (email/password) and `Project` (name, messages JSON, data JSON for serialized file system)
- Anonymous users can generate components in-session; registered users get persistence
- Middleware (`src/middleware.ts`) protects `/api/projects` and `/api/filesystem` routes

### Key Conventions

- `@/*` path alias maps to `src/*`
- UI primitives live in `src/components/ui/` (shadcn/ui, new-york style, Tailwind v4)
- Feature components are grouped by domain: `chat/`, `editor/`, `preview/`, `auth/`
- Tests live in `__tests__/` subdirectories next to source files, using Vitest + jsdom + React Testing Library
