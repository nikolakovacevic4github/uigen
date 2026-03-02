# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps + DB setup)
npm run setup

# Development server (Turbopack)
npm run dev

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Lint
npm run lint

# Build
npm run build

# Reset database
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Run new migrations
npx prisma migrate dev
```

## Architecture

UIGen is a Next.js 15 (App Router) application that lets users describe React components via AI chat and see live previews. There are no files written to disk for generated components — everything uses an in-memory virtual file system.

### Core Data Flow

1. **User types a prompt** → `ChatProvider` (chat-context) sends the current virtual FS state serialized as JSON to `/api/chat`
2. **API route** (`src/app/api/chat/route.ts`) reconstructs a `VirtualFileSystem`, calls Claude via Vercel AI SDK with two tools: `str_replace_editor` and `file_manager`
3. **AI tool calls stream back** → `FileSystemContext.handleToolCall` applies mutations to the in-memory VFS
4. **Preview renders** in `PreviewFrame` by transforming VFS files through Babel (client-side) → blob URLs → `<script type="importmap">` in a sandboxed iframe

### Virtual File System

`VirtualFileSystem` (`src/lib/file-system.ts`) is an in-memory tree of `FileNode` objects. It is instantiated on both server (per-request in the API route) and client (in `FileSystemProvider`). The client instance is the source of truth for the UI; the server reconstructs from serialized state on each request.

Serialization/deserialization: `serialize()` → `Record<string, FileNode>` (JSON-safe, no Maps) ↔ `deserializeFromNodes()`.

### Preview Pipeline

`src/lib/transform/jsx-transformer.ts`:
- `transformJSX`: Babel-transforms JSX/TSX files client-side, strips CSS imports
- `createImportMap`: Builds a browser import map, resolves `@/` aliases, maps third-party packages to `esm.sh`, and creates blob URLs for local files
- `createPreviewHTML`: Generates the full iframe HTML including Tailwind CDN, import map, error display, and a React error boundary

Entry point detection order: `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx` → `/src/App.jsx` → first `.jsx/.tsx` file found.

### AI Tools

- `str_replace_editor` (`src/lib/tools/str-replace.ts`): `create`, `str_replace`, `insert`, `view` commands on the VFS
- `file_manager` (`src/lib/tools/file-manager.ts`): `rename` and `delete` commands

### Authentication

Custom JWT auth (`src/lib/auth.ts`) using `jose`. Sessions stored in HTTP-only cookies (7-day expiry). `src/middleware.ts` protects routes. No NextAuth.

### Database

Prisma with SQLite (`prisma/dev.db`). Two models: `User` and `Project`. Projects store `messages` and `data` (serialized VFS) as JSON strings. Prisma client is generated to `src/generated/prisma`.

### Context Providers

The main layout wraps everything in `FileSystemProvider` then `ChatProvider` (order matters — `ChatProvider` depends on `FileSystemProvider`). Both are defined in `src/lib/contexts/`.

### Generation Prompt Rules (AI instructions)

Defined in `src/lib/prompts/generation.tsx`. Key constraints the AI follows:
- Root entry must be `/App.jsx` with a default export
- Style exclusively with Tailwind CSS, no inline styles
- Use `@/` import alias for all non-library local imports
- No HTML files — `/App.jsx` is the only entry point

### Mock Mode

Without `ANTHROPIC_API_KEY`, `src/lib/provider.ts` returns a mock language model. The API route caps `maxSteps` at 4 (vs 40) for the mock provider.
