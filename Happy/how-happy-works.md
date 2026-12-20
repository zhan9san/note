# How Happy works

How the Happy Android app, Happy Desktop and Happy Agent fit together on the
network, how a conversation picks its harness, where the Claude Code CLI comes
in, and how the sandbox works. The setup itself is in
[happy-agent-claude-code.md](happy-agent-claude-code.md).

## The pieces

- **Happy Android app**: renders conversations and sends messages, permission
  answers and model changes. It holds no agent logic.
- **Happy Desktop**: an Electron app on the Mac. It starts Happy Agent and is
  another client of it.
- **Happy Agent daemon** (`happy-agent run`): the runtime. It owns sessions,
  the agent loop, tool execution, the sandbox and the SQLite stores under
  `~/.happy/agent`. Conversations keep running when every client disconnects.
- **Happy relay** (hosted): stores and routes end-to-end encrypted blobs and
  push notifications. It only sees ciphertext and never runs commands.

## Network level

```mermaid
flowchart LR
  phone["Android app"]
  relay["Happy relay<br/>hosted, ciphertext only"]
  desk["Happy Desktop"]
  subgraph mac["Mac"]
    sock["server.sock<br/>Unix socket + token"]
    daemon["Happy Agent daemon"]
    tail["Tailcat<br/>mobile connector"]
    proxy["managed proxy<br/>allowlist only"]
  end
  anth["Anthropic API"]
  net["Internet and<br/>internal sites"]

  phone -- "E2E encrypted" --> relay
  relay --> daemon
  phone -- "direct, WireGuard,<br/>QR-paired" --> tail
  tail --> sock
  desk -- "HTTP, SSE,<br/>WebSocket" --> sock
  sock --> daemon
  daemon -- "model calls" --> anth
  daemon -- "sandboxed commands" --> proxy
  proxy --> net
  daemon -- "Claude Code harness<br/>and Full access" --> net
```

- **Phone to daemon**, two paths:
  - Through the **Happy relay**. The daemon registers the Mac as a machine,
    encrypts everything before it leaves, and the relay passes ciphertext.
  - **Directly** through Tailcat, an encrypted NAT-traversing tunnel bundled
    with Happy Agent. The phone pairs by scanning a QR code on the desktop and
    matching four emoji. The tunnel binds no local port. This Mac's log shows
    the connector open on its fixed port 24781, which means a phone is paired
    directly.
- **Desktop to daemon**: HTTP, server-sent events and WebSocket over the Unix
  socket `~/.happy/agent/server.sock` (mode 600). Every request carries the
  bearer token from `~/.happy/agent/token`.
- **Daemon to Anthropic**: model calls use the Claude Code login on the Mac, or
  the `oauth_token` in `happy.toml`.
- **Commands to the network**:
  - A sandboxed command has no direct network. Allowed domains are reached
    through a per-command HTTP CONNECT and SOCKS5 proxy that the daemon owns.
  - A Claude Code harness command, or any command in Full access, uses the
    Mac's network directly, including VPN and proxy settings.

## Processes on the Mac

```mermaid
flowchart TD
  desk["Happy Desktop"] -- "starts" --> sup["supervisor<br/>happy-agent run"]
  sup -- "restarts on crash" --> daemon["daemon<br/>happy-agent run"]
  daemon --> tail["tailcat"]
  daemon --> menu["happy-menu-bar"]
  daemon --> cc["bundled Claude Code<br/>one per Claude session"]
  daemon --> sh["sandbox-exec<br/>wrapped commands"]
```

- Happy Desktop starts a supervisor, which runs the daemon and restarts it if
  it crashes. Quitting the desktop leaves both running.
- The binary lives under `~/.happy/dist/version/<version>/happy-agent`, and
  `happy.toml` is read only when the daemon starts.

## Harness level

A **provider** is an account, such as the `claude` account. A **harness** is
who runs the agent loop on it. The model picked in a chat selects both.

```mermaid
flowchart TD
  msg["message from the phone"] --> pick{"model in the chat"}
  pick -- "anthropic/*" --> own["Happy's own loop"]
  pick -- "claude-code/*" --> harn["Claude Code harness"]

  own --> ownp["Happy's prompt and tools,<br/>Claude-shaped: Bash, Read"]
  ownp --> ownx["Happy runs each tool<br/>inside its sandbox"]
  own --> owni["bundled Claude Code<br/>as transport only"]

  harn --> cc["bundled Claude Code, full:<br/>settings, CLAUDE.md, plugins"]
  cc --> cct["Claude Code's own tools<br/>run on the Mac directly"]
  cc --> mcp["Happy's tools over MCP<br/>mcp__happy__*"]
  cc --> ask["permission asks go to<br/>Happy's Auto reviewer"]

  owni --> api["Anthropic API"]
  cc --> api
```

| Model           | Loop        | Tools run by | `~/.claude` | Happy sandbox |
| --------------- | ----------- | ------------ | ----------- | ------------- |
| `anthropic/*`   | Happy       | Happy        | ignored     | yes, in Auto  |
| `claude-code/*` | Claude Code | Claude Code  | loaded      | no            |

Happy can also run Codex CLI, Antigravity, OpenCode or any ACP agent as a
harness. Each is turned on with a `[harnesses.<id>]` table in `happy.toml`.

## How it uses the Claude Code CLI

Happy ships its own Claude Code build (`~/.happy/dist/assets/claude-*`) and
drives it through the Claude Agent SDK. It does not run the `claude` binary on
`PATH`. It uses that build in two very different ways.

- **On Happy's own loop**, Claude Code is only the network transport: it makes
  the model calls, streams, retries and compacts. Happy strips everything else.
  - No native tools (`tools: []`).
  - No settings, `CLAUDE.md`, skills, hooks or slash commands
    (`settingSources: []`).
  - No native permissions (`permissionMode: "dontAsk"`).

  The model sees Happy's own Claude-shaped tools, and Happy runs them in its
  sandbox.
- **On the Claude Code harness**, it is the whole agent.
  - Its own prompt (`claude_code` preset), tools, subagents and compaction.
  - The user, project and local settings, so `~/.claude/settings.json`,
    `CLAUDE.md`, skills and enabled plugins all load.
  - Happy's tools are added over MCP.
  - Happy's mode sets Claude Code's: Auto becomes `auto`, Full access becomes
    `bypassPermissions`.
  - Transcripts are written to `~/.claude/projects/` as usual.

Both read the Claude Code sign-in the same way: the `oauth_token` of the
account in `happy.toml`, else the Claude Code login stored on the Mac.

The older `happy` CLI from the `slopus/happy` repository is a different path.
It is run in place of `claude` and wraps the real `claude` binary, syncing it
through the relay. It is not part of the setup above.

What is lost compared with running `claude` in a terminal is in
[claude-code-happy-vs-terminal.md](claude-code-happy-vs-terminal.md).

## How the sandbox works

The sandbox belongs to Happy's own loop. Each conversation has one of two
permission modes:

- **Auto** (default): every shell command runs in the sandbox, and actions
  that would cross it are reviewed automatically.
- **Full access**: no sandbox and no review.

```mermaid
flowchart TD
  call["tool call from the model"] --> mode{"permission mode"}
  mode -- "Full access" --> raw["run as is"]
  mode -- "Auto" --> esc{"asks to leave<br/>the sandbox?"}
  esc -- "no" --> box["run under sandbox-exec<br/>Seatbelt policy"]
  esc -- "yes" --> rev{"Auto reviewer"}
  rev -- "allow" --> once["run once with<br/>full access"]
  rev -- "deny" --> refused["refused, with the reason"]
  box --> netq{"network?"}
  netq -- "allowed domain" --> prox["per-command proxy"]
  netq -- "anything else" --> blocked["blocked"]
```

What the macOS Seatbelt policy enforces in Auto:

- **Reads**: allowed, except sensitive paths such as `~/.claude`, `~/.ssh`,
  `~/.aws`, `~/.kube`, `~/.docker`, `~/.npmrc` and `~/.config/gh`.
- **Writes**: only the working folder and temp folders. Protected paths such as
  `.agents`, `.codex` and `happy.toml` stay read-only.
- **Network**: none by default. Domains listed under `[network]` in
  `happy.toml` go through the managed proxy on port 443 unless other ports are
  listed. A destination that resolves to a private address is refused even when
  it is listed, so internal sites need Full access or the Claude Code harness.
- **Local services**: binding a local port needs `allow_local_binding`.
  Reaching a local listener needs `allowed_loopback_ports`.
- **Keychain**: unavailable, so `security` returns nothing.

Escalation is one command at a time. Claude's `Bash` asks with
`dangerouslyDisableSandbox: true`. The reviewer decides for that command only,
and Auto comes back as soon as it finishes. Review never turns into a question
to the user unless the reviewer cannot decide.

On the Claude Code harness none of this applies. Claude Code keeps its own
permission system. Happy's reviewer answers its permission asks in Auto, and
they are allowed without asking in Full access. Happy still adds its usual
instructions, including the sandbox description, to Claude Code's prompt, so
the model may say it is sandboxed when it is not.

## Sources

- [Happy Agent architecture](https://github.com/slopus/happy-agent/blob/main/docs/architecture.md)
- [Permissions and sandbox](https://github.com/slopus/happy-agent/blob/main/docs/permissions-and-sandbox.md)
- [Harnesses](https://github.com/slopus/happy-agent/blob/main/docs/recipe/harnesses.md)
- [Tailcat and direct phone connections](https://github.com/slopus/happy-agent/blob/main/docs/tailcat.md)
- [The Happy family](https://github.com/slopus/happy-agent/blob/main/docs/happy.md)
- [Claude Agent SDK transport](https://github.com/slopus/happy-agent/blob/main/packages/happy-providers/VENDOR_CLAUDE.md)
