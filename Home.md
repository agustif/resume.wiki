# resume wiki

`resume` reads coding-agent sessions (Claude, Codex, Grok, Cursor, OpenCode, Pi) into a shared IR, then hands off, transplants, or searches them. Effect v4, Schema codecs throughout.

## Status

L0 discover/list · L1 decode to IR · L2 handoff pack · L3 portable transplant bundle · L4 native resume (unclaimed).

| Format   | list | decode | handoff | transplant |
|----------|------|--------|---------|------------|
| claude   | L0   | L1     | L2      | L3         |
| codex    | L0   | L1     | L2      | L3         |
| grok     | L0   | L1     | L2      | L3         |
| cursor   | L0   | L1     | L2      | L3         |
| opencode | L0   | L1     | L2      | L3         |
| pi       | L0   | L1     | L2      | L3         |

## Install

Requires Node 22.13+ or 23.4+ (the SQLite adapters use built-in `node:sqlite`) and pnpm.
Codex `.zst` rollouts need `zstd` on `PATH`. Search vectors need Ollama on localhost (graceful BM25-only fallback without it).

```bash
pnpm install
pnpm build            # tsc → dist/cli/main.js
node dist/cli/main.js capabilities
```

`pnpm resume …` runs the same CLI from source via tsx.

## 60 seconds

```bash
resume capabilities
resume list --format codex
resume show codex latest
resume handoff codex latest --json | jq .lastUserRequest
resume outline claude latest --cwd /path/to/repo
resume search "flaky test"
```

## Pages

- [[Examples]] — every command with real output
- [[Codex deep dive]] — compaction, execution records, agent traffic, `.zst`, discovery
- [[Transplant workflow]] — portable L3 bundles
- [[Search workflow]] — hybrid BM25 + local embeddings
- [[Troubleshooting]] — env vars, errors, limits
