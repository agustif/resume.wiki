# Codex deep dive

Codex rollouts interleave conversation with execution records. `resume` reads both halves.

## Compaction and rollback leave markers

- `compacted` replacement history becomes the base chain, followed by a `compact` **Boundary** turn noting how many pre-compaction turns were recovered.
- `thread_rolled_back` drops the rolled-back turns and leaves a `rollback` **Boundary** turn with the count.

`outline` lists them under `boundaries:`; no other format emits boundaries.

## Execution records become tool turns

- `CommandExecution` items → inert `shell` tool calls with stdout as the tool result (`isError` from the exit code).
- `Extension` items (e.g. `web.search`) → inert tool calls named by kind, with result snippets.
- `task_complete` final answers become assistant turns, deduped against identical assistant text already decoded.

## Agent traffic groups into subagents

`agent_message` routing envelopes and `AgentMessage` hand-backs accumulate into `SubagentRun` entries keyed by agent path, so `agents` and `read --agent <id>` work for Codex — the only non-Claude format with subagent support.

## What stays out

Encrypted payloads, reasoning blocks, and system/developer messages are dropped. Token accounts, context snapshots, and task lifecycle events (`task_started`, `thread_settings_applied`, `token_count`) are skipped silently. Genuinely unknown record types are counted in `unsafe_records_skipped` — if that number is large on a new rollout, the wire format likely grew (see Troubleshooting).

## Discovery: sessions roots and `.zst`

`list` reads only `sessions/`, `archived_sessions/`, and `backup-sessions/` under `$CODEX_HOME`, plus depth-1 top-level rollouts. A populated `workspaces/` tree (1M+ files on a busy host) is never walked — full-home walk is a last resort for unknown layouts.

Both `rollout-*.jsonl` and `rollout-*.jsonl.zst` are listed (newest first by mtime), so `latest` resolves compressed sessions. `.zst` entries are stat-only: no title peek, because titles would cost a decompress per file. They decode fully when opened — decompression shells to `zstd -dc`, so `zstd` must be on `PATH`.

Observed on a live home: 38,639 rollouts listed in ~8s; `show codex latest` decoded a 563-turn session with 8 subagent runs in ~6s.

When filtering with `--cwd`, rollouts whose cwd is unknown (all `.zst`) are retained; only known-different cwds are excluded.
