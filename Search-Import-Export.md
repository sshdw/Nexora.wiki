# Search, Import, Export

## Local search (offline, FTS5)

- Scope: conversation titles, message content, prompt titles and contents.
- Search runs entirely offline against FTS5 virtual tables kept in sync by triggers; results open the associated item.
- Targets: startup under ~3 seconds and searches without noticeable delay on typical datasets.

## Export

- Export individual conversations to JSON, preserving message order (role, content, provider reference, model name) via a read transaction for snapshot consistency.
- Export never modifies stored data.

## Import

- Import supported JSON conversation files; imported rows receive new surrogate IDs (imports are inserted as new rows, never merged).
- All inserts run in one transaction: invalid files produce an error and roll back entirely, leaving the database untouched.

See also: [[Database]], [[Product-Overview]], [[FAQ]].
