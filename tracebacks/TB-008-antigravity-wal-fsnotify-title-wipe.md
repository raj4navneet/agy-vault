---
id: TB-008
type: traceback
role: orchestrator
tags: ["role/orchestrator", "sqlite", "antigravity"]
status: resolved
role_router: "[[roles/orchestrator]]"
related_ticket: "[#78](http://127.0.0.1:3000/agy/nixos-config/issues/78)"
affected_files: ["scripts/agy_app_sync/sqlite_bridge.py", "scripts/agy-app-sync.py", "system/services/agy-app-sync.nix"]
error_signature: "Antigravity v2.35.2 resets conversation_summaries.db titles to empty string after SQLite mode=ro reads"
---
# TB-008: SQLite WAL `mode=ro` Reads Trigger `fsnotify` Title Wipe in Antigravity v2.35.2

**Role:** [[roles/orchestrator]]

## Error Snippet
```text
# After UpdateConversationAnnotations RPC returned HTTP 200 for 222 conversations:
proto cache: total=258 f1_summary=246 f15_ann_title=0 f2_min=1796175812 f2_max=1796175815
summary db: (258, 0)  # all titles reset to '' 3.4s after RPC push
APP: dbs=258 wals=40 shms=40 (1a2476d7-...db-shm mtime=1796175812.822)
```

## Root Cause
Opening SQLite WAL-mode trajectory `.db` files with `sqlite3.connect("file:...?mode=ro", uri=True)` still creates, mmaps, and unlinks `<UUID>.db-shm` (and `-wal`) sidecar files on disk. When [[scripts/agy-app-sync.py]] scanned all 258 `.db` files alphabetically in `~/.gemini/antigravity/conversations/` and `~/.gemini/antigravity-cli/conversations/` while Antigravity Desktop App `v2.35.2` was running, those transient `-shm` sidecar events fired `fsnotify` (`jetbox_summaries_store.(*Store).handleFileEvent` -> `recomputeAndStore`) across all 258 conversations. `recomputeAndStore` recomputes trajectory summaries without merging `annotations/*.pbtxt`, wiping `field 15` (`annotations.title`) and `conversation_summaries.db.title` back to `''` seconds after live RPC hydration.

## Resolution
1. In [[scripts/agy_app_sync/sqlite_bridge.py]], inspect idle `.db` files (no non-empty `-wal` sidecar) using `sqlite3.connect(f"file:{db_path}?immutable=1", uri=True)` so zero `-wal`/`-shm` sidecars are created (`sidecars=(0, 0)`).
2. Track WAL-aware effective mtimes (`get_effective_db_mtime`) so active WAL-backed CLI sessions are detected accurately without touching idle `.db` files.
3. In [[scripts/agy-app-sync.py]], pause `3.5s` after any live DB copy/retag before calling `UpdateConversationAnnotations` RPC so `v2.35.2`'s `fsnotify` debounce settles for newly updated conversations first.
