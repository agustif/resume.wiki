# Transplant workflow

`transplant` moves a session between machines or into another tool as files. It is portable (L3), not native: no per-tool session files are written, and no target auto-resumes from the bundle (native resume is unclaimed L4).

## Bundle layout

```bash
resume transplant <format> <ref> --out <dir>
```

`<dir>` is created recursively and receives:

| File | Contents |
|------|----------|
| `session.json` | Full sanitized IR (2-space JSON) |
| `handoff.md` | Markdown handoff pack |
| `handoff.json` | Codec-JSON handoff pack |
| `manifest.json` | `irVersion`, `format`, `sessionId`, `exportedAt`, file list |

```json
{
  "irVersion": "0.1.0",
  "format": "claude",
  "sessionId": "f9ca0bcf-…",
  "exportedAt": "2026-10-16T04:38:19Z",
  "files": ["session.json", "handoff.md", "handoff.json"]
}
```

## Round-trip check

`session.json` validates against the `Session` schema:

```bash
node -e "import('./dist/cli/main.js')"  # not needed — any Schema.decodeUnknown(Session) consumer
```

In practice: decode the bundle's `session.json` with `Schema.decodeUnknown(Session)` and you get the exact sanitized IR back (covered by `test/transplant.test.ts`, including the outDir-unusable failure path).

## Typical flow

1. On the source machine: `resume transplant codex latest --out /tmp/handoff`.
2. Copy `/tmp/handoff` to the target (scp, sync, USB — your choice; the bundle is plain files).
3. On the target: paste `handoff.md` into the new session, or feed `handoff.json` to a tool that consumes the codec. Keep `session.json` for `read`-style forensics later.

All tool calls and results in the bundle are inert data (`inert: true`) with the handoff `safetyNote`: untrusted history, never re-execute foreign tools, verify repo state first.
