# Search workflow

`find` is per-session substring search. `index` + `search` is cross-session hybrid search: BM25 always, plus local-embedding vectors when Ollama answers.

## Index

```bash
resume index <format> <ref>            # one session (ref defaults to latest)
resume index codex latest --recent 20  # twenty most recent
resume index grok latest --rebuild     # re-embed even when fresh
resume index pi latest --skip-vectors  # BM25 text only
```

- Only **sanitized** text is stored (the same `sanitizeSession` pass as `show`/`handoff`), chunked per turn: 4000 chars indexed, 1500 per embedding. The index cannot resurrect stripped wrappers.
- Storage lives outside repos at `~/.local/share/resume/index/v1/` (`$XDG_DATA_HOME/resume`, overridable with `RESUME_DATA_DIR`): one JSON file per session.
- Refresh is keyed on the source file's mtime — re-running `index` skips fresh sessions (`(cached)`); `--rebuild` forces it. DB-backed sessions (`db#id` refs) stat the DB file.

## Search

```bash
resume search "mac mini setup ssh" --format grok
0.015 [vector] grok/01a13db7 turn 64 (assistant)  run_terminal_command ...
next: resume search "mac mini setup ssh" --from 10 --limit 10
open: resume read grok 01a13db7-… --turn 13
```

- Rankings fuse with reciprocal-rank fusion over BM25 and cosine similarity. Hits print score, sources (`bm25`/`vector`), session, turn, kind, and a 160-char snippet, plus an `open:` jump straight to `read`.
- `--format` restricts to one format (default all), `--from`/`--limit` page (max 40), `--json` prints the machine ranking.
- Ollama down or chunks vectorless → BM25-only with a warning, never a failure.

## Embeddings

Localhost only — session text never leaves the machine. Defaults: host `http://localhost:11434` (`RESUME_OLLAMA_HOST`), model `snowflake-arctic-embed2` (`RESUME_EMBED_MODEL`). Any Ollama embedding model works; change the model and `--rebuild` once.

```bash
ollama serve &
ollama pull snowflake-arctic-embed2
resume index codex latest --recent 20
```
