# Architecture

Source: `docs/ARCHITECTURE.md` and `README.md:38-55` in the main repo. This page is an overview with pointers back to code paths, not a copy of the full spec.

## Stack

| Layer | Technology |
|---|---|
| Desktop framework | Tauri v2 |
| Frontend | React 19, TypeScript (strict), Vite |
| Backend | Rust |
| Database | SQLite via `rusqlite` (bundled, with FTS5) |

## Data flow

```
React UI (src/)
      ↓
Tauri IPC commands (thin translation layer)
      ↓
Application services (business rules)
      ↓
Infrastructure: SQLite repositories · AI provider clients · OS keyring
```

Source: `README.md:42-50`.

## Layers (`src-tauri/src/`)

- **`commands/` — thin IPC translation only.** No business logic, no repository access. Errors become secret-free `CommandError` (`commands/error.rs`) — no credentials, SQL, or message content in error text. Adding a Tauri command always takes three steps:
  1. `#[tauri::command]` fn in `src-tauri/src/commands/<area>.rs`
  2. Registration in the `generate_handler![...]` list in `src-tauri/src/lib.rs` (a missed registration compiles fine but fails at invoke time)
  3. A typed wrapper in `src/lib/tauri.ts`
- **`application/` — services / business rules.** Includes `application/execution.rs` (provider-independent boundary: `AiMessage`, native tool round-trip fields, classified `ExecutorError`) and `application/flags.rs`, `application/routing.rs`.
- **`domain/` — entities** (business rules, independent from UI).
- **`infrastructure/repository/` — SQLite repos**; SQLite is the single source of truth (transactional consistency, migration support — schema details in `docs/DATABASE.md`).
- **`infrastructure/providers/` — AI provider clients.** Supported provider/model lists are hardcoded `SUPPORTED_MODELS` consts per provider file; OpenAI-compatible providers (xKiro, OpenRouter, NVIDIA NIM, OpenCode Zen) reuse `OpenAiExecutor` with a distinct endpoint.

IPC casing rule (`src/lib/tauri.ts`): `invoke` args are camelCase (`{ conversationId }`) mapping to snake_case Rust params (`conversation_id`); returned structs stay snake_case. Timestamps are Unix seconds.

## Design principles

Separation of Concerns, Single Responsibility, composition over inheritance, explicit dependencies, low coupling, high cohesion, predictable behavior (`docs/ARCHITECTURE.md` §14). Constraints: no distributed systems, no cloud sync, no unjustified background services, no unnecessary abstractions (§15). Future capabilities land as new modules; architecture changes require explicit review (§16).

## Security invariants

- Local-first, least privilege, secure secret storage, input validation, output sanitization (§12).
- API keys: OS keyring only — never in source, SQLite, or logs (§9, §11, §12).
- Errors are classified, logged (secret-free), recoverable when possible, and shown to users in clear form; unexpected failures must not corrupt user data (§10).
