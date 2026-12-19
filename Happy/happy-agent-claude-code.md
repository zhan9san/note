# Happy Agent with Claude Code

How to drive Claude Code on the Mac from the Happy Android app, with my own
plugins, settings, `CLAUDE.md`, OAuth token and network access, and why each
setting in [happy.toml](happy.toml) is there.

## How Happy runs an agent

- Happy Desktop starts the Happy Agent daemon (`happy-agent run`) on the Mac.
  The phone talks to that daemon. The Happy server only relays messages and
  never runs commands.
- Happy Agent can run a Claude conversation in two ways, picked by the model:

| Model            | Runs on          | `~/.claude` setup | Happy sandbox |
| ---------------- | ---------------- | ----------------- | ------------- |
| `anthropic/*`    | Happy's own loop | ignored           | yes, in Auto  |
| `claude-code/*`  | Claude Code      | loaded            | no            |

- Happy's own loop uses Claude models with Happy's own prompt and tools. It
  loads no Claude Code settings, `CLAUDE.md`, skills or plugins.
- The Claude Code harness runs Claude Code itself through the Claude Agent SDK.
  It loads the user, project and local settings, so installed plugins work.
  It uses the Claude Code build bundled with Happy, not the `claude` binary.

## The sandbox

On Happy's own loop, Auto mode wraps every shell command in macOS Seatbelt:

- Writes are limited to the working folder and temp folders.
- Outbound network is blocked except for domains allowed under `[network]` in
  `happy.toml`. Destinations that resolve to private addresses are refused
  even when allowed, so internal websites are unreachable.
- Sensitive paths cannot be read: `~/.claude`, `~/.ssh`, `~/.aws`, `~/.kube`,
  `~/.docker`, `~/.npmrc`, `~/.config/gh` and others.
- Full access mode removes all of it for that conversation.

The Claude Code harness does not run inside Happy's sandbox. Claude Code keeps
its own permission system: Auto maps to Claude Code's `auto` mode, with Happy's
reviewer answering its permission asks, and Full access maps to
`bypassPermissions`.

Happy still adds its usual instructions to Claude Code's prompt, including a
description of the sandbox, so the model may say it is sandboxed when it is
not. Test with a real command, such as reading `~/.claude` or `curl` to an
internal site.

## Configuration

The file is `~/Happy/Config/happy.toml` on macOS. The daemon reads it only at
startup. See [happy.toml](happy.toml) for the active settings.

- `[harnesses.claude_code]` turns on the Claude Code harness. Its models show
  up as `Claude Code · Opus`, `Sonnet` and `Haiku` in the model picker.
- `[providers.claude] oauth_token` gives Happy the Claude Code OAuth token.
  The token was exported in `~/.zshrc`, but Happy Desktop is a GUI app and
  starts the daemon without it, which failed with "Claude Code isn't signed
  in". The file is readable only by me (mode 600). Never commit the token.
- `[defaults]` makes `claude-code/opus` the default for new conversations,
  unless the app has saved a default model of its own. See the next section.
- `[providers.bedrock] enabled = false` turns off the built-in Bedrock account.
  Happy enables it by itself when `~/.aws` exists. See the troubleshooting
  section below.

## App settings

Happy Desktop and the Android app keep their own default model, and it
overrides `[defaults]`. Here Happy Desktop had saved `anthropic/opus-5-5`, so
every new chat ran on Happy's own loop and loaded no plugin, although
`happy.toml` asked for `claude-code/opus`. The daemon keeps the saved default
in its database:

```sh
sqlite3 -readonly ~/.happy/agent/agent.sqlite \
  "SELECT setting_key, value_json FROM happy_agent_user_settings
   WHERE setting_key LIKE '%model%';"
```

`happy-desktop.model.default` held `{"modelId":"anthropic/opus-5-5"}`. After
the settings below it holds `{"modelId":"claude-code/opus"}`, and
`happy-desktop.model.start` holds `"default"`.

- Settings → Agents → **New Sessions Start On** → **Default Model**.
- Settings → Agents → **Default Model** → **Claude Code · Opus**.
- Settings → Agents → **Default Access Mode** → Auto or Full access.
- In a chat, the model chip switches that chat's model, and tapping the chat
  title opens its page with the **Permission mode** row.
- A chat keeps its model when the default changes. Start a new chat, or switch
  the old one with the model chip.

## Restarting Happy Agent

Quitting Happy Desktop does not stop the daemon, so a desktop restart does not
apply `happy.toml` changes. Let the desktop own the daemon:

1. Quit Happy Desktop (⌘Q).
2. Stop the daemon:

   ```sh
   ~/.happy/dist/version/<version>/happy-agent stop
   ```

3. Open Happy Desktop. It starts a new daemon when none is running.

`happy-agent` is not on `PATH`. Its binary lives under
`~/.happy/dist/version/`.

Avoid `happy-agent reload` from a terminal:

- The new daemon inherits that shell's environment. From inside a Claude Code
  session, that includes `CLAUDECODE` and `CLAUDE_CODE_*` variables.
- Happy Desktop loses track of a daemon it did not start and reports "Happy
  Agent did not come back within a minute of stopping".

## Troubleshooting

### Happy is in a broken state

Happy Desktop shows "The local Happy Agent is not responding" when its calls to
the daemon stall, even if the daemon is alive. Compare a fast route with
`/v0/config`, which the desktop needs:

```sh
tok=$(tr -d '\n' < ~/.happy/agent/token)
for ep in /v0/health /v0/config; do
  curl -s -o /dev/null -w "$ep %{http_code} %{time_total}s\n" \
    --max-time 10 --unix-socket ~/.happy/agent/server.sock \
    -H "Authorization: Bearer $tok" "http://localhost$ep"
done
```

Here `/v0/health` answered in milliseconds, while about one `/v0/config` call
in three to fifteen never returned. The daemon had stuck connections to
`169.254.169.254:80`:

```sh
lsof -nP -a -p "$(cat ~/.happy/agent/daemon.pid)" -iTCP | grep 169.254
```

`/v0/config` looks up credentials for every enabled account. For Bedrock, the
AWS credential chain ends at the EC2 instance metadata address. Nothing answers
there on a Mac, and the local network setup drops those packets, so the lookup
hangs instead of failing fast. Disabling Bedrock fixed it.

### Claude Code isn't signed in

The daemon cannot see the Claude Code login. Put the token in
`[providers.claude] oauth_token`, or sign in with `claude auth login`, then
restart Happy Agent.

### Plugins are missing

Happy gives no warning when a chat runs on its own loop: the model only says it
has no such tool. First check which model the chat used (see below). An
`anthropic/*` model is Happy's own loop, which loads no plugins. Then check
the plugin is enabled:

```sh
claude plugin list
claude plugin enable <plugin>@<marketplace>
```

### Which model did a conversation use

Each chat is an agent in the daemon's database, with the model it last ran:

```sh
sqlite3 -readonly ~/.happy/agent/agent.sqlite \
  "SELECT datetime(updated_at/1000,'unixepoch','localtime'), agent_id,
   json_extract(context_json,'\$.model') FROM happy_agent_usage_contexts
   ORDER BY updated_at DESC LIMIT 10;"
```

A Claude Code chat shows `claude-code/opus`, and Claude Code writes its
transcript with the entrypoint `happy`:

```sh
grep -rl '"entrypoint":"happy"' ~/.claude/projects --include='*.jsonl'
```

### Jira calls fail with "MCP server returned an invalid tool result"

On Happy's own loop I had added Atlassian's MCP server
(`https://mcp.atlassian.com/v1/mcp`) to Happy itself. It signed in and
answered simple calls such as `getAccessibleAtlassianResources` and
`atlassianUserInfo`, but `getJiraIssue` and `searchJiraIssuesUsingJql` always
failed with "MCP server returned an invalid tool result". Happy checks every
MCP result against strict limits, such as a JSON nesting depth of 12
(`packages/happy-agent-modules/sources/mcp/Mcp.ts` in the happy-agent source),
and rejects results that break them. Which limit the Jira results break is not
confirmed.

Use a `claude-code/*` model instead: Claude Code then reaches Atlassian through
its own Atlassian plugin, and the Jira calls work. If the server is still
added in Happy, remove it so the two do not overlap.

### Logs

- `~/.happy/agent/observation/agent.log`: daemon start, stop and agent runs.
- `~/.happy/agent/daemon.log`: daemon warnings.
- Claude Code harness transcripts:
  `~/.claude/projects/<encoded task folder>/<session>.jsonl`.
