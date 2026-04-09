# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **Recall** project — a local-first web application with:
- **Go** backend
- **TypeScript** frontend

The overall architecture remains the same as the earlier prototype, but the product is **no longer a rewrite of memos / MoeMemos**.
Keep the local-first design, offline support, sync-friendly architecture, and clean separation between backend and frontend, while treating **Recall as its own product**.

## Common commands

- Build backend: `go build ./...`
- Run backend: `go run ./cmd/server`
- Build frontend: `npm run build` (or `pnpm build`)
- Run frontend dev server: `npm run dev` (or `pnpm dev`)
- Run all tests: `go test ./... && npm test`
- Run lint: `go vet ./... && npm run lint`
- Run a single test: `go test ./... -run TestFunctionName`

## High-level architecture

This is a local-first web app.

### Backend (Go)

- `cmd/server/` — application entry point
- `internal/` — core business logic (handlers, services, repositories)
- `pkg/` — shared libraries (DB models, API types, utilities)
- `data/local/` — local persistence layer, typically SQLite
- `data/api/` — sync / remote API clients when external services are involved
- Prefer standard library `net/http` or a lightweight router such as `github.com/go-chi/chi`

### Frontend (TypeScript)

- Framework: **React** with Vite
- `src/` — React components, pages, hooks
- `src/api/` — calls to the Go backend
- `src/stores/` — state management
- `src/components/` — reusable UI pieces
- Markdown rendering can use libraries like `react-markdown` or `remark`
- Offline-first storage should use **IndexedDB** or an equivalent browser-local persistence layer

### Data flow and sync model

1. User actions are written locally first.
2. Local persistence should remain the source of truth for responsive UX and offline capability.
3. Any remote synchronization should be best-effort and designed so local usage still works when offline.
4. The Go backend may serve as a standalone local backend, a sync coordinator, or a proxy for external services.

### API design

- Prefer a clean REST-style API exposed by the Go backend.
- Design endpoints around Recall's own domain model rather than mirroring memos compatibility.
- Keep contracts stable, explicit, and easy for the TypeScript frontend to consume.

## Implementation notes

- The earlier MoeMemos-based exploration can still be used as architectural inspiration, but **do not treat memos compatibility as a product requirement**.
- Reuse useful ideas such as local-first data flow, sync queuing, conflict handling, and lightweight APIs.
- Define Recall's own domain language, data models, and UX instead of inheriting memos naming or endpoint shapes by default.
- Offline-first means local writes should succeed whenever possible; remote sync is secondary.
- Favor simple, maintainable boundaries between storage, sync, and UI.
