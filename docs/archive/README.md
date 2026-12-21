# Archive

These files are kept so older links and task notes can still be found. They are not current setup, architecture, or operations guidance.

Current docs: [documentation index](../README.md).

| Path | What it was | Where to look now |
|---|---|---|
| [status.md](status.md) | Scratch checklist for the direct HTTP connector docs pass (PR #142) | [README.md](../../README.md) |
| [MEMORY.md](MEMORY.md) | Short agent note, including the 2026-03-19 HTTP `onclose` stack overflow | The guard is in `src/server.ts` (`transport.onclose` must not call `server.close()`). Operations: [docs/operations.md](../operations.md) |
| [memory-2026-03-19.md](memory-2026-03-19.md) | Same-day note of that fix and the retest | `src/server.ts` |
| [tasks-67/](tasks-67/STATE.md) | Task pack for the May 2026 publish recovery (issue #67, PRs #68–#70, merged) | Git history |
| [chrome-devtools-relay.md](chrome-devtools-relay.md) | Unimplemented design: `relay.vibebrowser.com`, a separate access token, Fly.io or AKS, a forked DevTools client, and the AnomalyBrowser repo | [docs/architecture.md](../architecture.md) |

The three packs under `worklog/` stay at the repository root. Each already carries a historical banner. Their banners still name `status.md`; that note now lives at `docs/archive/status.md`.
