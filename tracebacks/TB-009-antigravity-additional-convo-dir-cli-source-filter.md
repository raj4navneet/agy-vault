---
id: TB-009
type: traceback
role: orchestrator
tags: ["role/orchestrator", "antigravity", "sqlite", "ui"]
status: resolved
role_router: "[[roles/orchestrator]]"
related_ticket: "[#78](http://127.0.0.1:3000/agy/nixos-config/issues/78)"
affected_files: ["scripts/agy_app_sync/sqlite_bridge.py", "scripts/agy_app_sync/summary_sync.py", "scripts/agy_app_sync/live_rpc.py", "scripts/agy-app-sync.py"]
error_signature: "Project folders appear in Antigravity Desktop App v2.35.2 sidebar with zero conversations inside despite 258 rows in conversation_summaries.db"
---
# TB-009: Hardcoded `AdditionalConvoDir` Forces `CORTEX_TRAJECTORY_SOURCE_CLI` and Hides Conversations from Antigravity Project Folders

**Role:** [[roles/orchestrator]]

## Error Snippet
```js
// Antigravity v2.35.2 Hub bundle (main.js):
function dm(a) {
  return a === K.CortexTrajectorySource.UNSPECIFIED // 0
      || a === K.CortexTrajectorySource.JETBOX      // 18
      || a === K.CortexTrajectorySource.CIDER       // 20
}
// applyStreamBatch routes !dm(h.source) into externalSummaries,
// whereas sidebar projects selector (dsa -> esa) reads ONLY summaries ("local").
```
```text
# Live JetboxSubscribeToSummaries stream for same-UUID CLI+App DB:
"source": "CORTEX_TRAJECTORY_SOURCE_CLI"   # 17 -> dm(source) == false -> externalSummaries!
```

## Root Cause
1. In `antigravity v2.35.2` `language_server`, `jetbox_summaries_store.New` (`0x803e868`) hardcodes `~/.gemini/antigravity-cli/conversations` as an `AdditionalConvoDir` with forced source override `0x11` (`17 = CORTEX_TRAJECTORY_SOURCE_CLI`) whenever `--app_data_dir` is not `antigravity-cli`.
2. In `jetbox_summaries_store.(*Store).recomputeAndStore` (`0x8044fd8`), any `.db` sharing the same `<UUID>` in `antigravity-cli/conversations/` overwrites the App's summary entry with `source = CORTEX_TRAJECTORY_SOURCE_CLI` and omits `annotations/*.pbtxt`.
3. Antigravity Desktop App's Redux reducer routes `source === CLI (17)` into `externalSummaries` (`dm(source) === false`), while the sidebar project grouping selector (`dsa` -> `esa`) reads strictly `state.trajectorySummaries.summaries`. Thus project folders render cleanly from `ListProjects`/`ReadProjects`, but show 0 conversations inside.

## Resolution
Use deterministic UUIDv5 aliasing (`uuid5(CLI_TO_APP_NAMESPACE, cli_uuid)`) for synced App copies in [[scripts/agy_app_sync/sqlite_bridge.py]] (`derive_app_conversation_id`), updating `trajectory_meta.cascade_id`, `trajectory_meta.source = 18` (`JETBOX`), and `trajectory_metadata_blob` field 6 (`rootConversationId`) on the App `.db` copy while keeping `~/.gemini/antigravity-cli/` completely untouched for `agy` CLI sessions (`--resume`, `--continue`, transcripts). Also prune legacy same-UUID copies (`remove_legacy_unaliased_app_copies` in [[scripts/agy_app_sync/summary_sync.py]]) and detect untitled App conversations directly from `JetboxSubscribeToSummaries` frames in [[scripts/agy_app_sync/live_rpc.py]].
