# Roadmap

`docs/ROADMAP.md` is a historical record: MVP phases 0–9 shipped in 0.1.0;
agent-era phases were planned and tracked separately in the agent design docs
and the changelog.

## Shipped MVP phases (0–9)

- Phase 0 foundation (project, Tauri/React/Rust/SQLite setup, migrations, logging).
- Phase 1 database and persistence; Phase 2 settings (FR-012).
- Phase 3 providers and credentials (FR-004, FR-014).
- Phase 4 conversations and message exchange (FR-002, FR-003, FR-005, FR-006).
- Phase 5 prompt library (FR-007); Phase 6 document attachments (FR-008).
- Phase 7 offline search (FR-009); Phase 8 import/export (FR-010, FR-011); Phase 9 data management (FR-013); Phase 10 testing and polish.
- Critical path: foundation → database → providers → conversations → prompts/documents → search → import/export → data management → polish.

## Shipped agent stack (after MVP)

Run lifecycle with budgets, task manager (bounded plan → act → verify → report),
approval gates, spend guards, git engine, terminal, and updated UI — released as
Nexora 2.0.0 per the project status; details in [[Agent-Runs]] and
[[Autonomy-and-Approvals]].

## Out of scope (not planned)

Cloud sync, user accounts, collaboration/shared workspaces, mobile/web apps,
plugin marketplace, voice interaction, unattended scheduled/daemon automation,
background sync, remote storage, third-party extensions.

## Planned next

Terminal companion CLI 2.1 — see [[CLI-2.1]] (NOT YET SHIPPED).

See also: [[Product-Overview]], [[FAQ]].
