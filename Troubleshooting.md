# Troubleshooting

## Environment

| Variable | Effect |
|----------|--------|
| `HOME` / `USERPROFILE` | Base for all default agent homes |
| `CLAUDE_CONFIG_DIR` | Claude home (default `~/.claude`) |
| `CODEX_HOME` | Codex home (default `~/.codex`) |
| `GROK_HOME` | Grok home (default `~/.grok`) |
| `CURSOR_HOME` | Cursor home (default `~/.cursor`) |
| `OPENCODE_DB` | OpenCode DB path (or `XDG_DATA_HOME`) |
| `PI_DB` | Pi DB path |
| `RESUME_DATA_DIR` | Search-index root (default `~/.local/share/resume`) |
| `RESUME_OLLAMA_HOST` | Embedding host (default `http://localhost:11434`) |
| `RESUME_EMBED_MODEL` | Embedding model (default `snowflake-arctic-embed2`) |
| `XDG_DATA_HOME` | Respected for resume + OpenCode data dirs |

Overrides replace the whole home/DB path.

## Errors

- **`zstd` missing** — Codex `.zst` decode fails with "is zstd on PATH?". `brew install zstd`.
- **Node too old** — needs Node 22.13+ / 23.4+ (`node:sqlite` is flag-free only from there). `engines` enforces it.
- **`unknown session id`** (OpenCode/Pi) — the id isn't in the DB. `list` shows what exists.
- **`DecodeFailed … outDir unusable`** — `transplant` won't create missing parents; create them first.
- **Ambiguous ref** — the CLI prints the candidates; use a longer prefix or a path.
- **`subagent_decode_failed` / `persisted_output_missing`** — warnings, not errors; the rest of the session still decodes.
- **Large `unsafe_records_skipped` on Codex** — likely a new wire item type. Please file an issue with the count and your Codex version; the fix is usually a small addition to `src/adapters/codex/decode.ts`.

## Behavior notes

- **`show --json` truncated by your wrapper?** Expected for long sessions — use `outline`/`page`/`read`/`find` instead. The bound is on stdout.
- **Codex `latest` looks stale** — check the session is actually uncompressed and recent; `.zst` entries show `(untitled)` because titles need decompression.
- **`search` says the index is empty** — run `resume index <format> latest` first. `search` never decodes live sessions.
- **Cursor transcripts incomplete** — protobuf blobs can't be decoded yet (`cursor_limited_blob_parse`); JSON blobs are complete.
- **Grok/Cursor timestamps** come from file mtime; Pi has no cwd column; Cursor `--cwd` barely filters (hashed workspace dirs).
- **Scripting** — use the built binary (`node dist/cli/main.js …`); `pnpm resume` prefixes pnpm banner lines that break `jq`.
