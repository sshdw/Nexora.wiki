# Nexora Wiki

Nexora is a local-first AI desktop application for working with multiple AI providers while keeping all user data in a single local SQLite database. It is a desktop AI agent (one agent run per dialog) built on Tauri v2. Conversations, prompts, attachments, and settings live entirely on the user's machine: there are no accounts and no cloud synchronization, and the network is contacted only when a request is sent to an AI provider.

Source: `README.md:1-3` in the main repo.

## Scope

Nexora implements the approved MVP scope — functional requirements FR-001 through FR-015 of the SRS — plus the shipped agent stack:

- AI conversations (create, rename, archive/restore, delete)
- Persistent history across restarts
- Multiple AI providers (OpenAI, Anthropic, Google Gemini, xKiro, OpenRouter, NVIDIA NIM, OpenCode Zen — the last four as OpenAI-compatible endpoints)
- Prompt library, document attachments, offline full-text search (SQLite FTS5)
- Import/export (JSON), settings, data management, credential management
- Offline access; agent runs with streaming steps, tools (file read/write, command execution, directory listing), autonomy modes, run controls (pause/resume/cancel)

Source: `README.md:7-25`.

## Key rules

- **API keys live exclusively in the OS keyring.** They are never written to SQLite, log output, or source code, and errors returned to the UI carry no secret material. (`README.md:61`, `docs/ARCHITECTURE.md` §9/§11/§12)
- **Schema changes are forward-only migrations** embedded in the backend; a database newer than the app refuses to start. (Project convention, see Architecture)
- Capabilities outside the approved MVP (cloud sync, user accounts, collaboration, mobile/web apps, plugins) are explicitly out of scope — see `docs/SRS.md` in the main repo.

## Pages

- [[Architecture]] — layered architecture (commands / application / domain / infrastructure)
- [[Context-Windows]] — enforced context-window policy and capability fallback
- [[Setup]] — install, development, and build commands
- [[Feature-Flags]] — 2.0 rollout flags, precedence, and status view

## Specs (main repo, `docs/`)

- `docs/SRS.md` — requirements specification (FR-001–FR-015)
- `docs/ARCHITECTURE.md` — technical architecture
- `docs/DATABASE.md` — database design and migration strategy
- `docs/ROADMAP.md` — implementation phases
- `docs/CONTEXT-WINDOWS.md` — context-window and capability fallback policy
- `CHANGELOG.md` (repo root) — release history; current version **1.5.0**

Source: `README.md:104-124`, `package.json` (`version`).
