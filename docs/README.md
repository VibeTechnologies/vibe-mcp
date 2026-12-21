# Documentation

Index of the markdown in this repository. Setup for someone installing Vibe MCP starts at the root README. Everything else is either how the system is built, how to run it, or a historical note.

## User setup

[README.md](../README.md) — install the Vibe extension, configure MCP clients (Claude, Cursor, VS Code, Codex, and others), the hosted Streamable HTTP connector, the CLI, and troubleshooting.

The relay URL or extension UUID is a live credential. The README states how to handle it. Examples use a non-routable placeholder.

## Architecture

[Architecture](architecture.md) — processes, ports, local and remote relay paths, the credential model, the OpenClaw HTTP bridge, `--devtools`, and the relay's optional fallback. Extension-socket rules that have bitten production debugging are summarized there and spelled out in [AGENTS.md](../AGENTS.md).

## Operations

[Operations](operations.md) — install, build, test, publish, where each doc lives, and the debugging commands used while developing this repo.

## Evals

[Evaluation process](eval.md) — the validation matrix for local, packed, and published builds, source selectors, pass criteria, and the latest verification snapshot. Update it when MCP evaluation scope or pass criteria change.

The behavioral eval that drives a real browser task lives in the sibling `vibe` repo. Commands and the required `gpt-4.1` model are in `docs/eval.md` and in [AGENTS.md](../AGENTS.md).

## OpenClaw and plugins

| Doc | What it is |
|---|---|
| [Cloud OpenClaw → local browser](openclaw-local-browser.md) | Walkthrough: extension in Remote mode, local HTTP bridge, cloud OpenClaw MCP URL |
| [OpenClaw skill](../openclaw/vibebrowser/SKILL.md) | Skill shipped in the npm package. Install into the agent's skills directory |
| [Claude Code plugin](../plugins/vibe-browser/README.md) | `vibe-browser` plugin install and tool list |
| [Plugin setup skill](../plugins/vibe-browser/skills/setup/SKILL.md) | `/vibe-browser:setup` steps when tools are missing |
| [CLI package](../packages/cli/README.md) | `@vibebrowser/cli` remote forms |

## Debugging rules

[AGENTS.md](../AGENTS.md) is the production memory for this repo. Read it before changing relay connection handling or claiming an end-to-end result. It covers:

- One active extension socket and many agent sockets, and why a stale `close` must not clear the current socket
- The two faults that surface as `Extension reconnecting` (unanswered extension heartbeats, and a stale global or `npx` install)
- What counts as a real MCP e2e (`call_tool` round trip, not `list_tools` alone)
- Fake-extension harness rules
- `npm run doctor -- --require-daemon` before asserting a relay fix is live
- Fixed local ports: extension `19889`, agent `19888`
- Minimum commands: `npm run test:e2e:agents` must exit `0` and print `e2e ok`

## Archive

[docs/archive](archive/README.md) holds the old relay design, finished scratch notes, and the May 2026 publish task pack. Those files are not current guidance.

`worklog/` at the repository root is point-in-time directory-submission research. Each file already carries a historical banner. Use the README for setup.
