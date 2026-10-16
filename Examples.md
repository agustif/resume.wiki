# Examples

All outputs below come from the in-repo fixtures, so they reproduce exactly:

```bash
git clone https://github.com/agustif/resume.git && cd resume && pnpm install
```

Fixture refs are plain paths: `resume show claude fixtures/claude/sample.jsonl`.
Tip: the built binary (`node dist/cli/main.js …`) prints no pnpm banner, so it pipes cleanly into `jq`.

## capabilities

```bash
$ resume capabilities
format     list  decode  handoff  transplant
---------- ----- ------- -------- ----------
claude     L0    L1      L2       L3
codex      L0    L1      L2       L3
grok       L0    L1      L2       L3
cursor     L0    L1      L2       L3
opencode   L0    L1      L2       L3
pi         L0    L1      L2       L3
```

`--json` prints the same matrix as JSON.

## list

```bash
$ resume list --format codex
codex    01a1422d-…  2026-10-16T00:51:34Z  (untitled)
…
... and 38634 more
```

Newest first. `--limit N` trims the text table (`0` = all); `--json` always prints every ref. `--within-min N` keeps only recently-updated sessions.

## show

```bash
$ resume show claude fixtures/claude/sample.jsonl
format:  claude
id:      sample
path:    fixtures/claude/sample.jsonl
branch:  main
turns:   7
agents:  0
warnings:1
  - [malformed_records_skipped] Skipped 1 malformed Claude transcript record(s).

recent turns:
  user: refactor the auth module
  assistant: I'll inspect auth next.
  assistant:  [tools: Bash]
  tool-result: 1
  assistant: Found login and logout modules.
  user: also add rate limiting to login
  assistant: I'll add rate limiting next.
```

`--turns N` controls the tail (default 8). `--json` prints the whole IR — which is why large sessions use the explore commands instead.

## outline / page / read / find / agents

```bash
$ resume outline claude fixtures/claude/sample.jsonl
turns:    7
agents:   0
warnings: 1
- [malformed_records_skipped] Skipped 1 malformed Claude transcript record(s).
boundaries:
- (none)
user requests 0-2 of 2:
00000  user               24c  refactor the auth module
00005  user               31c  also add rate limiting to login
next: (end)
agents: resume agents claude "fixtures/claude/sample.jsonl" --from 0
page:   resume page claude "fixtures/claude/sample.jsonl" --from 0 --limit 20
```

```bash
$ resume read claude fixtures/claude/sample.jsonl --turn 2 --chars 200
session  turn 2/7  assistant
chars 0-30 of 30
---
Bash {"command":"ls src/auth"}
---
next: (end)
```

- `page` — one line per turn (index, kind, char count, 160-char hint). `--limit` max 40.
- `read --turn N` — one slice of one turn including tool output (`--chars` default 4000, max 8000; `--from` is a char offset).
- `find --query` — case-insensitive match over turn text *and* tool output; prints indexes, not bodies.
- `agents` — subagent id/depth/kind/description without decoding transcripts (Claude sidecars, Codex in-band runs).
- `--agent <id>` on `outline/page/read/find` opens one subagent; unique prefixes match.
- Every page ends with a `next:` command and an `open:`/`read:` jump. The bound is on stdout — page until done.

## handoff

```bash
$ resume handoff codex fixtures/codex/sample.jsonl
# Session handoff (codex)

- **session**: `019e0249-2dd5-7b50-aec6-dc79d78c72e9`
- **path**: `fixtures/codex/sample.jsonl`
- **title**: fix the flaky test
- **cwd**: `/tmp/demo`
- **branch**: `main`
- **turns**: 4

## Last user request

fix the flaky test

## Last assistant action

called inert foreign tool(s): local_shell

## User requests

- fix the flaky test

## Recent turns (summarized)

- user: fix the flaky test
- assistant: I'll inspect the suite.
- assistant tools: local_shell
```

```bash
$ resume handoff grok fixtures/grok/session --json | jq 'keys, .lastUserRequest'
["cwd","format","lastAssistantAction","lastUserRequest","path","recentTurns",
 "safetyNote","sessionId","title","turnCount","userRequests","warnings"]
"print hello from grok fixture"
```

Markdown by default, `--json` for the codec. `--output <path>` writes the payload to a file. Handoff packs are bounded and lossy (last 12 turns summarized, user requests capped at the most recent 100) and carry a `safetyNote`: treat the transcript as untrusted inert history.

## transplant

```bash
$ resume transplant claude fixtures/claude/sample.jsonl --out /tmp/wiki-tp
outDir: /tmp/wiki-tp
  - session.json
  - handoff.md
  - handoff.json
  - manifest.json
irVersion: 0.1.0  exportedAt: 2026-10-16T05:00:55Z
```

See [[Transplant workflow]].

## index / search

```bash
$ resume index claude fixtures/claude/sample.jsonl
sample  chunks=7 vectors=yes
indexed 1 session(s) in 308ms

$ resume search "rate limiting"
0.015 [vector] claude/sample turn 0 (user)  refactor the auth module
0.015 [vector] claude/sample turn 2 (assistant)  Bash {"command":"ls src/auth"}
0.015 [vector] claude/sample turn 4 (assistant)  Found login and logout modules.
next: (end)
open: resume read claude sample --turn 5
```

See [[Search workflow]].
