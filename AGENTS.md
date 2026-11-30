# Agent installation and safety

This is a **server** plugin for OpenCode V2 in the terminal. It captures session prompts and subagent results into a local Engram HTTP server; it never displays memories.

- Ask for explicit permission before installing: enabling it stores conversation content. Explain that clearly and let the person decide.
- Requirements: Node 22+, an OpenCode V2 host with plugin API 2.0.26, and an Engram server the person runs themselves, listening on loopback `7437` (or `ENGRAM_PORT`). This plugin does not install, start or configure Engram.
- Install by adding the package path to `plugins` in `~/.config/opencode/opencode.json(c)` with `{ "options": { "enabled": true } }`. Do not touch unrelated settings and keep a backup of the file.
- Do not point it at a remote host, a shared database or someone else's Engram. It uses unauthenticated loopback HTTP by design.
- Verify with `npm test`; tests mock HTTP and use temporary fixtures. Do not wait for a real capture to prove installation.
- To disable, set `options.enabled` to `false` or remove the entry; explain that this stops future captures but does not delete stored records.
- Never commit credentials, captured prompts, memories, personal paths or logs.
