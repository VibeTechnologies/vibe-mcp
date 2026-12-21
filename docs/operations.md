# Operations

Commands and checks for working in this repository. User-facing setup is [`README.md`](../README.md). The component model is [`docs/architecture.md`](architecture.md). Pass criteria and the latest measured matrix are [`docs/eval.md`](eval.md). Production debugging rules are [`AGENTS.md`](../AGENTS.md).

## Common Commands

- Install dependencies: `npm install`
- Build: `npm run build`
- TypeScript watch: `npm run dev`
- Start local stdio MCP server from built output: `npm start`
- Start HTTP MCP endpoint: `npm run build && node dist/cli.js start --transport http`
- Print OpenClaw bridge config. Prefer the connector URL from extension Settings: `npx -y @vibebrowser/mcp@latest openclaw --remote <connector-url>`. A bare UUID or a `wss://` relay URL still works.
- Standalone CLI status: `npx -y @vibebrowser/cli@latest --remote <connector-url> --json status`
- Prefer `--page-id <id>` for browser actions to avoid disrupting the user's active tab.

## Test And Eval Commands

- Full local test script: `npm test`
- CI gate (hermetic suite): `npm run test:ci` — this is what `.github/workflows/ci.yml` runs after build + `tsc --noEmit`.
- Docs contract (hosted URL, no setup instructions for the retired connector flow, relative links): `npm run test:e2e:docs-contract`
- Relay race regression: `npm run test:e2e:relay-race`
- Relay roundtrip: `npm run test:e2e:relay-roundtrip`
- CLI relay: `npm run test:e2e:cli-relay`
- Streamable HTTP MCP: `npm run test:e2e:http`
- `tools/list` startup-budget regression (#14): `npm run test:e2e:tools-list-budget`
- Browser CLI fake-extension harness: `npm run test:e2e:browser-cli` (in `test:ci`)
- Agent harness with real extension (3 MiniWoB++ tasks via Codex + OpenCode): `npm run test:e2e:agents`
- Debug agent harness: `E2E_DEBUG=1 npm run test:e2e:agents`
- Live browser CLI regression: `npm run test:e2e:browser-cli-live`
- DevTools (chrome-use gateway) hermetic harness: `npm run test:e2e:devtools-flag`

Pass signals from [`docs/eval.md`](eval.md) and [`AGENTS.md`](../AGENTS.md):

- `npm test` should exit `0` and include `e2e ok`, `http e2e ok`, and `browser cli e2e ok`.
- Meaningful MCP e2e is not just `list_tools`. It must prove this chain: the agent sends `call_tool`, the extension receives it, the extension returns `tool_result`, and the MCP client reads the expected payload.
- Real-extension tests require an active Vibe extension session with MCP External enabled. Failures waiting for extension connection can be environment-only.
- Before claiming a relay fix in `src/relay.ts` or `dist/relay.js` is live, run `npm run doctor -- --require-daemon` and record the `RUNNING_VERSION=` line. A source read is not evidence. Only the live `pong` handshake shows what is bound to port 19889.
- Full behavioral eval lives in sibling repo `../vibe`, not here: `cd ../vibe && node tests/mcp-eval.test.js --skip-build --model github-copilot/gpt-4.1`.
- Full scenario sweep in sibling repo: `cd ../vibe && node tests/eval.test.js --headless --model github-copilot/gpt-4.1`.

## Source Selectors

- Browser CLI harness supports `E2E_BROWSER_CLI_SOURCE=local|pack|npm` and optional `E2E_BROWSER_CLI_PACKAGE=<tgz>`.
- MCP agent harness supports `E2E_MCP_SOURCE=local|pack|npm` and optional `E2E_MCP_PACKAGE=<tgz>`.
- Cross-repo `../vibe/tests/mcp-eval.test.js` supports `--mcp-source auto|local|pack|npm` and `--mcp-package <tarball-or-package-spec>`.
- Use `pack` mode for release candidates before publishing.

## Publishing And Packaged Files

- `prepublishOnly` runs `npm run build`.
- Published npm package includes `dist`, `openclaw`, `README.md`, `LICENSE`, `server.json`, and the user-facing docs listed in `package.json` `files` (`docs/README.md`, `docs/architecture.md`, `docs/openclaw-local-browser.md`). Eval notes, operations notes, and `docs/archive/` stay in the git repo.
- Current MCP package binaries are `mcp`, `vibebrowser-mcp`, `vibe-mcp`, and `vibebrowser-cli`. Normal direct browser CLI docs use the separate `@vibebrowser/cli` package.
- Package smoke check pattern: create a tarball with `npm pack --json --pack-destination <tmp>` and verify `vibebrowser-mcp --help` plus browser CLI help via the relevant package under test.
- [`docs/eval.md`](eval.md) records npm/publish verification history and should be updated when evaluation scope or pass criteria changes.
- Publishing runs via `.github/workflows/publish.yml` (push to `main` when `src/`, `docs/`, `openclaw/`, `packages/cli/`, `package.json`, or the workflow itself changes, plus `release` and `workflow_dispatch`): it upgrades npm to >= 11.5.1, then tries OIDC trusted publishing first and falls back to a token (`NODE_AUTH_TOKEN`/`NPM_TOKEN`). npm 404-on-PUT masks an auth failure — it means the token secret is expired, not a missing package. A monthly `npm-token-healthcheck.yml` runs `npm whoami` and opens/updates a `npm-token`-labelled issue when the fallback token dies, so expiry is caught before a release needs it.

## Docs And Skill Locations

- Documentation index: [`docs/README.md`](README.md).
- User docs: [`README.md`](../README.md).
- Architecture: [`docs/architecture.md`](architecture.md).
- Eval runbook: [`docs/eval.md`](eval.md).
- OpenClaw/local browser article: [`docs/openclaw-local-browser.md`](openclaw-local-browser.md).
- Shipped OpenClaw skill: [`openclaw/vibebrowser/SKILL.md`](../openclaw/vibebrowser/SKILL.md).
- Claude Code plugin: [`plugins/vibe-browser/README.md`](../plugins/vibe-browser/README.md) and its setup skill [`plugins/vibe-browser/skills/setup/SKILL.md`](../plugins/vibe-browser/skills/setup/SKILL.md).
- CLI package readme: [`packages/cli/README.md`](../packages/cli/README.md).
- The OpenClaw skill is installed by copying `openclaw/vibebrowser/SKILL.md` to an OpenClaw skills directory, typically `~/.openclaw/skills/` or a project `openclaw/skills/` folder.
- Historical designs and scratch notes: [`docs/archive/README.md`](archive/README.md).

## Debugging Notes

- Use `E2E_DEBUG=1` to start the relay daemon with debug logging in relevant harnesses.
- Inspect relay logs around `call_tool` before changing agent prompts.
- If the failure says `No extension connected`, check relay state transitions first.
- Fake extension harnesses should register message handlers before waiting on socket `open`, periodically announce `tools_list`, reconnect on socket close, and never treat stale `No connection` payloads as final success.
- A `pong` frame with no `version` field is an install older than the handshake that added it. `npm view @vibebrowser/mcp version` does not prove which binary is bound to port 19889.
- `chrome.storage.local` with `mcp_external_enabled: true` and `mcp_external_mode` absent resolves to local mode. The extension can look healthy locally while the hosted connector has no session. Confirm Settings → AI Agent Control → Remote before treating that as a relay bug. Do not flip the mode automatically.

## DevTools Gateway (`--devtools`)

- Requires Chrome 144+ running with remote debugging allowed once at `chrome://inspect/#remote-debugging` (native trust dialog — only the user can click Allow; the approval persists for the Chrome session and the proxy lifetime).
- Env: `VIBE_CHROME_CHANNEL` (`stable`/`canary`/`beta`/`dev`), `VIBE_CHROME_USER_DATA_DIR` (target a specific profile), `VIBE_CHROME_USE_SOCKET` (override the gateway socket path; tests use this to isolate). Non-default channel/profile get their own per-profile socket.
- The proxy is a detached daemon; it survives across CLI invocations. To force a fresh approval, stop it: `node dist/cli.js` has no stop verb, so send `__stop` to the socket or `pkill -f dist/chrome-use/proxy.js` and remove `/tmp/vibe-chrome-use-*.sock`.
- Symptoms: `CDP connect timed out after 300000ms` / `DevToolsActivePort not found` mean Chrome isn't running or remote debugging wasn't approved — the error text now points at `chrome://inspect/#remote-debugging`. Do not use `--remote-debugging-port` or `curl http://localhost:<port>/json/version`; autoConnect mode has no HTTP endpoint.
- Hermetic coverage: `npm run test:e2e:devtools-flag` drives the browser-cli verb -> tool dispatch and the connection against a fake CDP (no real Chrome).
- If default `vibebrowser-cli snapshot` returns little content, retry with `snapshot --format aria --interactive`.
