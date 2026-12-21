# Architecture

## Purpose

`@vibebrowser/mcp` is a Node/TypeScript MCP server package that lets AI agents control a user's Vibe-connected Chrome/Chromium browser. Direct browser CLI docs use the separate `@vibebrowser/cli` package. It supports multiple agents by routing through a shared relay instead of each agent owning a browser connection.

The browser stays on the user's machine, including when the agent runs in a cloud pod. The machine is often behind NAT, so nothing on it accepts an inbound connection. The Vibe extension dials **out** to the relay. There is no reverse tunnel and no publicly exposed Chrome DevTools port.

## Main Entry Points

- Package binaries from `package.json`: `mcp` (direct package-exec entry), `vibebrowser-mcp`, legacy alias `vibe-mcp`, and standalone `vibebrowser-cli`.
- `src/cli.ts`: MCP server CLI. Default command is `start`; supports stdio and streamable HTTP transports, local relay mode, remote relay mode, `--devtools`, and `openclaw` config printing.
- `src/server.ts`: MCP protocol server. Exposes tool listing/calling over stdio or HTTP and delegates to either an extension/relay connection or, with `--devtools`, the chrome-use CDP gateway (`src/chrome-use-connection.ts`).
- `src/browser-main.ts` and `src/browser-cli.ts`: OpenClaw-compatible browser CLI surface for status, sessions, tabs, open/navigate, snapshots, clicks, typing, upload/drop, network, and evaluation helpers.
- `src/relay-daemon.ts` starts the local relay daemon; `src/relay.ts` implements relay multiplexing.
- `src/connection.ts` normalizes `--remote` values and opens the relay WebSocket.

## Local Relay Model

Default local flow:

```text
MCP client -> vibebrowser-mcp stdio -> local relay agent WS :19888 -> local relay extension WS :19889 -> Vibe extension -> user's browser
```

Key facts:

- Agent WebSocket port defaults to `19888`; extension WebSocket port defaults to `19889`.
- Ports can be overridden with `VIBE_MCP_AGENT_PORT` and `VIBE_MCP_EXTENSION_PORT`.
- Relay state/log files live under `~/.vibe-mcp` by default, overridable with `VIBE_MCP_STATE_DIR`.
- One local relay daemon can serve many agent connections.
- The relay can track extension sessions and lets CLIs target a session with `--session <id>`.
- The relay owns a single shared `chrome-devtools-mcp` fallback backend so concurrent clients do not spawn competing fallback processes.
- In local mode, tool calls and page content stay on `127.0.0.1`.

## Extension Socket Invariants

- The relay has many agent sockets and one active extension socket per session. Sessions are keyed by session id.
- When an extension socket is replaced, stale `close` events from the old socket must not clear the current session. If a stale `close` sets the active socket to null, agents fail `call_tool` with `No extension connected` even while tools are still being broadcast.
- Pending requests must be rejected for the disconnected session rather than allowed to hang or be attributed to a later reconnect.
- If failures say `No extension connected`, inspect relay state transitions and logs before changing prompts or agent behavior.

Production debugging rules for these races, including the "Extension reconnecting" heartbeat fault, live in [`AGENTS.md`](../AGENTS.md). The socket-ownership fix is in [`src/relay.ts`](../src/relay.ts).

## Remote Relay Model

Remote mode reaches the same extension when the MCP client is not on the browser's machine:

```text
MCP client or @vibebrowser/cli
        |
        v
wss://relay.api.vibebrowser.app/<extension-uuid>
        |
        v
Vibe extension (Remote mode, outbound WebSocket)
        |
        v
user's browser
```

Hosted assistants that cannot spawn a process skip the local MCP server and call the relay's Streamable HTTP endpoint directly:

```text
Claude / ChatGPT connector
        |  POST https://relay.api.vibebrowser.app/mcp/<extension-uuid>
        v
hosted relay
        |  outbound WebSocket from the browser
        v
Vibe extension -> user's browser
```

### Accepted `--remote` values

`--remote` (and the MCP `set_remote` tool) accept three forms. All of them normalize to the same relay WebSocket:

| Form | Example | Status |
|---|---|---|
| Connector URL | `https://relay.api.vibebrowser.app/mcp/<uuid>` | Preferred. Same string the extension shows under Settings → AI Agent Control → Remote (internet) → Relay access |
| Bare extension UUID | `<uuid>` | Compatibility. Uses the default public relay `wss://relay.api.vibebrowser.app` |
| ws(s) relay URL | `wss://relay.api.vibebrowser.app/<uuid>` | Compatibility. Targets an explicit relay endpoint |

Self-hosted or local relays derive the same way: `https://your-host/vibe/mcp/<uuid>` maps to relay `wss://your-host/vibe`. A loopback connector such as `http://127.0.0.1:19889/mcp/<uuid>` maps to `ws://127.0.0.1:19889`. Non-loopback hosts must use `https://` or `wss://`.

Rejected: an invalid UUID; a URL with embedded credentials, a query string, or a fragment; plaintext `http://` or `ws://` for a non-loopback host; any HTTP(S) URL that does not end in the exact `/mcp/<uuid>` suffix.

### Credential

The extension UUID is the **sole bearer credential** for the relay session. There is no second token. A connector URL, a bare UUID, or a `wss://` relay URL each grant live control of that browser (tabs, screenshots, page content). Treat the value like a password. If it leaks, revoke it in the extension and generate a new one.

On the hosted Streamable HTTP endpoint the same UUID may travel in the URL path or, for clients that can set headers, in `X-Remote-Session` or `Authorization: Bearer` on `POST /mcp`. The header form is the same UUID, not a separate access token. It keeps the credential out of URLs, logs, and browser history. Hosted connector UIs that cannot send a header use the path form.

`@vibebrowser/cli` also reads the remote value from `VIBE_REMOTE_URL`.

### What the relay does not do

- It does not listen on the user's machine. The extension opens the WebSocket.
- It does not expose Chrome's DevTools port. A raw CDP endpoint (including one forwarded with a tunnel) assumes localhost trust: no per-tool allowlist, and the debugging port can drive the whole browser. That is why remote control goes through the extension and the relay rather than an inbound `--remote-debugging-port`.
- The extension's `chrome.debugger` session is a subset of CDP. Domains such as `Browser.*`, `HeapProfiler`, `Memory`, and full network interception are not the extension tool surface, and opening Chrome DevTools can detach that debugger. Driving the real local profile over full CDP is the separate `--devtools` path below, not a cloud REST wrapper.

An earlier design (separate access token, `relay.vibebrowser.com`, Fly.io or AKS, a forked `chrome-devtools-mcp` client, and the AnomalyBrowser repo) was not what shipped. It is kept in [`docs/archive/chrome-devtools-relay.md`](archive/chrome-devtools-relay.md).

## HTTP Bridge And OpenClaw

`vibebrowser-mcp start --transport http` exposes streamable HTTP MCP on `http://127.0.0.1:8788/mcp` by default (`--host`, `--http-port`, `--http-path`, repeatable `--allow-host`). `vibebrowser-mcp openclaw --remote <connector-url>` prints OpenClaw-friendly commands and MCP JSON snippets. The running MCP server also exposes `set_remote` so a changed connector URL can hot-reconnect without a restart. `set_remote` accepts the same three forms as `--remote`.

Two browser problems stay separate (see [`docs/openclaw-local-browser.md`](openclaw-local-browser.md)):

- Tenant browser in the cloud: use the tenant `/browser` stack.
- User's real local browser: Vibe extension + relay + `vibebrowser-mcp` HTTP bridge, or `@vibebrowser/cli`.

The loopback HTTP URL is only reachable from the same machine. A cloud OpenClaw runtime needs a reachable `--public-url`. Page content on the remote path crosses `relay.api.vibebrowser.app`. On-device-only setups use a desktop client and the local server.

## `--devtools` Mode: chrome-use CDP Gateway

`--devtools` bypasses the extension/relay entirely and drives the user's **real running Chrome** directly over the Chrome DevTools Protocol. Source lives under `src/chrome-use/` plus `src/chrome-use-connection.ts` (a fixed catalog of tools: navigate, snapshot, click, fill, type, press_key, hover, scroll, screenshot, eval, get_text/url/title, list/new/select/close tab). It connects via Chrome 144+ autoConnect (the `DevToolsActivePort` file), **not** `--remote-debugging-port`.

Gateway model:

```text
Chrome (real profile) <-CDP/WS- proxy daemon (holds the ONE approved connection)
                                    ^ Unix socket /tmp/vibe-chrome-use-<uid>.sock
            --devtools MCP server + every `browser --devtools` one-shot CLI
```

- A background proxy (`src/chrome-use/proxy.ts`, auto-started via `proxy-launcher.ts`) holds a single approved CDP connection; `ProxyClient` relays raw frames over the socket. Chrome's "Allow remote debugging?" dialog therefore fires **once per proxy lifetime**, shared by the server and all CLI one-shots — never once per request.
- The socket is `0600` and per-profile (non-default channel/`VIBE_CHROME_USER_DATA_DIR` get their own socket, so one profile's proxy is never reused for another).
- `tools/list` never blocks past `STARTUP_TOOLS_LIST_BUDGET_MS` (3s); late tools arrive via `notifications/tools/list_changed`.
- This replaced the old path that proxied the external `chrome-devtools-mcp` package for `--devtools` (issue #47 / PR #75).

Operator notes for the gateway (env vars, stopping the proxy, hermetic coverage) are in [`docs/operations.md`](operations.md).

## Relay Internal Fallback (separate from `--devtools`)

- `chrome-devtools-mcp` remains an optional dependency, used only by the **relay's** shared `DevtoolsFallbackConnection` (`src/relay.ts`) — see "Local Relay Model".
- In local relay mode, fallback tools are used only when the extension is unavailable or disconnected. Extension tools are authoritative when the extension is connected.
- This is independent of the `--devtools` flag above.
