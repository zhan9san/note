# Claude Code in Happy versus the terminal

What changes when Claude Code runs through Happy Agent's Claude Code harness
instead of `claude` in a terminal. How the harness works is in
[how-happy-works.md](how-happy-works.md).

Checked on 2026-12-20 against Happy Agent 2026.12.4, which bundles Claude Code
2.1.321, and a terminal `claude` at 2.1.353. Recheck after either updates.

## What is kept

The harness runs the full Claude Code: its tools, the user `CLAUDE.md` and
settings, enabled plugins, skills, hooks, subagents and its own compaction.

## Turned off by Happy

The harness starts Claude Code with these flags:

- Auto memory (`CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`): no memory is kept across
  sessions.
- The advisor tool, Claude Code's built-in git commit and pull request
  instructions, and the away summary.
- Auto-updates for Claude Code and its plugins.
- Telemetry, OpenTelemetry export and error reporting, which matters when a
  team monitors Claude Code through OpenTelemetry. `/bug` and `/feedback` are
  off too.

## An older Claude Code

- Happy runs its bundled build, which lagged the terminal by 32 releases. It
  catches up only when Happy Agent itself updates.
- Newer models can be missing. The `claude-code/*` list stopped at
  `claude-fable-5-1[1m]` while Happy's own loop already offered Fable 5.2.

To compare versions:

```sh
claude --version
~/.happy/dist/assets/claude-*/claude --version
```

## A different starting context

- Chats run in Happy task folders such as `~/Happy/Tasks/task-7`, not in a
  repository. A repository's `CLAUDE.md`, `.claude/settings.json` and
  `.mcp.json` load only when the chat is started in that repository's folder.
- Happy adds about 5k tokens of its own instructions to the first message, so
  tone and what the model says about itself differ. See
  [The prompt](#the-prompt).

## No terminal interface

- In Auto, Happy's reviewer answers permission asks. The person is asked only
  when the reviewer cannot decide.
- Terminal-only features are unavailable: Esc-Esc rewind and checkpoints,
  `/resume`, the `/config`, `/plugin` and `/mcp` menus, `@` file autocomplete,
  `!` shell mode, the status line, vim mode and `/ide`. Which typed slash
  commands Happy passes through was not checked.
- The chat lives in Happy. Its transcript is written to `~/.claude/projects/`,
  but resuming it with `claude --resume` in a terminal creates a separate copy
  that does not sync back to the phone.

## The prompt

In the terminal, the model sees Claude Code's system prompt, then a
`<system-reminder>` with `CLAUDE.md` and context in the first message.

In Happy, the system prompt is still Claude Code's own: the harness asks the
Claude Agent SDK for `preset: "claude_code"` and appends nothing. The flags
above remove its git, auto memory and advisor parts. Happy then adds:

- **Its own instructions as the first user message**, wrapped in
  `<happy-instructions>`. The checked chat carried 20,872 characters, about
  3,300 words or 5k tokens.
- **Its tools over MCP**, dozens of them named `mcp__happy__*`.
- **Tagged messages later on**:
  - `<conversation-so-far>` when the chat started on another model.
  - `<conversation-elsewhere>` when another model answered in between.
  - `<system-reminder>` for Happy's notices.
  - `<agent-message>` for messages from other agents.

### What the instructions contain

The parts below are in the order the model reads them, with the heading each
appears under, its size in the checked chat, and the code that writes it.
Each module adds its text through an `instructions` hook, and the hooks are
joined in this order.

Paths are under `packages/happy-agent-modules/sources/` in
[slopus/happy-agent](https://github.com/slopus/happy-agent), as of commit
`04e254367`.

"The template" is one 24-line file,
[`systemPrompt/prompts/claude/claude_opus_5_system_prompt.ts`](https://github.com/slopus/happy-agent/blob/04e254367/packages/happy-agent-modules/sources/systemPrompt/prompts/claude/claude_opus_5_system_prompt.ts).
It holds the intro (lines 4-7), `# Harness` (lines 9-18) and
`# Context management` (lines 20-23). See below for how it is picked.

1. **No heading, 73 words.**
   - "You are Happy Agent, built by Happy" (7 words): the identity
     `DEFAULT_SYSTEM_PROMPT_IDENTITY` from `systemPrompt/SystemPromptIdentity.ts`,
     filling the template's `{{identity}}` marker on line 4.
   - The rest (66 words): the template's opening and safety rules, lines 5-7.
2. **# Harness, 211 words.** Claude Code-like rules for output and tools,
   copied from the template's lines 9-18.
3. **# Context management, 90 words.** Summarization and when to act, copied
   from the template's lines 20-23.
4. **# Environment, 206 words.** Working folder, platform, shell, scratch
   folder, rendering, workspaces and the model catalog. From
   `systemPrompt/impl/assembleEnvironmentPrompt.ts`.
5. **# AGENTS.md, 226 words.** How to obey `AGENTS.md` files. The first half
   of `AGENTS_MD_SPEC` in `systemPrompt/AgentsMd.ts`, followed by any
   `AGENTS.md` files that `systemPrompt/impl/agentsMdInstructions.ts` finds.
6. **# AGENTS_SECURITY.md, 528 words**, in two parts that only share a heading:
   - The spec (29 words): the second half of `AGENTS_MD_SPEC`.
   - "You are working in Auto mode… Shell commands run in a sandbox…" (499
     words): the permissions module's hook in `permissions/PermissionsModule.ts`,
     text from `permissions/impl/permissionModeGuidance.ts`. It has no heading
     of its own, so it lands under this one. This is the sandbox description.
7. **# Task identity, 1,076 words.** Task folder, and doing repository work in
   subtasks through `create_subtask`. The tasks module's hook in
   `tasks/TasksModule.ts`, text from `tasks/impl/formatTaskIdentityPrompt.ts`.
8. **# Skills, 876 words.** Skills shortlist, `read_skill` and `list_skills`.
   The skills module's hook in `skills/SkillsModule.ts`.

The template is picked in `systemPrompt/impl/systemPromptForModel.ts`. An exact
model ID wins, then the `anthropic/`, `openai/` or `xai/` prefix, then the
account type. `claude-code/opus` has neither, and its account type is `claude`,
so it gets the Claude family default, the template above. The file name says
Opus 5, but it is simply the default for every Claude model without a prompt of
its own, so `claude-code/sonnet` gets it too.

The template is an edited copy of the real Claude Code prompt, not something
Happy wrote from scratch:

- The commit that added it, `d1a914849` (2026-07-24), is titled "Give Opus 5
  its own system prompt matching the real CLI trace".
- `systemPrompt/LEARNINGS.md` says every prompt there is "the vendor's text
  minus what Happy Agent lacks", with only identity and environment parts
  replaced.
- Its security sentence, "Refuse requests for destructive techniques, DoS
  attacks, mass targeting…", is in both Claude Code binaries checked: the
  terminal 2.1.353 and Happy's bundled 2.1.321.

To confirm which template a chat got, render each file in
`systemPrompt/prompts/` (trim the indentation, fill `{{identity}}`) and compare
it with the chat's text before `# Environment`. Here only
`claude_opus_5_system_prompt.ts` matched, all 2,469 characters.

### How it reaches Claude Code

```text
SystemPromptModule: template + identity + Environment + AGENTS.md
  + permissions hook: mode and sandbox guidance
  + tasks hook: task identity
  + skills hook: skills shortlist
      = context.instructions
      |
      +-- Happy's own loop: used as the real system prompt
      |
      +-- Claude Code harness:
            AcpSession.ts passes it to acpReplayPrompt(),
            which wraps it in <happy-instructions>
            in front of the first user message.
            claudeAgentConnect.ts sends that message to Claude Code,
            whose system prompt stays preset "claude_code".
```

These paths are under `packages/` in the same repository.

- `happy-providers/sources/protocol/acp/AcpSession.ts`: a harness may take the
  instructions as a real system prompt through `systemPromptMeta`. Only
  Antigravity does, so Claude Code gets them as a message.
- `happy-providers/sources/protocol/acp/impl/acpPromptFromMessages.ts`: builds
  the `<happy-instructions>` preamble and the other tags.
- `happy-providers/sources/vendors/claudeAgent/claudeAgentConnect.ts`: sets the
  `claude_code` preset, setting sources and environment flags.

### Why Happy sends it again

Happy builds one instruction bundle for every conversation and hands it to
whichever harness runs the chat. Nothing removes the parts the Claude Code
harness already has.

1. **The bundle is built before the harness is known.** `SystemPromptModule`
   picks the template from the model ID and account type only. The
   permissions, tasks and skills hooks then append their text. The result,
   `context.instructions`, is the same on Happy's own loop and on Claude Code.
2. **The harness layer only decides how to deliver it.** Happy talks to
   harnesses over ACP, whose only input is a user prompt. A harness profile
   can take the bundle as a real system prompt through `systemPromptMeta`.
   The Claude Code profile does not, so `AcpSession.ts` puts it in front of
   the first message.
3. **Part of it is wanted.** The chat is still a Happy conversation, so the
   model needs the environment, `AGENTS.md` rules, task folder and
   `create_subtask`, and Happy's skills and tools.

Antigravity shows the deliberate design: Happy removes agy's own prompt
sections (`excludeDefaultComponents: true`) and appends its bundle to agy's
system prompt, so nothing is duplicated (`docs/recipe/harnesses.md`). Claude
Code got no such handling. Its own `claude_code` preset stays, and Happy's
bundle arrives on top, still carrying the Claude template and the Auto mode
sandbox text. Neither the docs nor the commit that added harnesses
(`61a3aeb48`) give a reason, so this looks like a case that was never handled
rather than a choice.

A cleaner design for the Claude Code harness would:

- skip the template, which Claude Code already provides;
- skip the sandbox text, or say that Claude Code's own permissions apply;
- append only the Happy-specific parts (environment, `AGENTS.md`, task
  identity, skills) to Claude Code's real system prompt, which the Agent SDK
  supports with `systemPrompt: { type: "preset", preset: "claude_code",
  append: … }`.

### Effects

- **Two identities.** The system prompt says Claude Code, and the first message
  says Happy Agent. The later, more specific text tends to win.
- **A false sandbox claim.** The permissions hook describes Happy's sandbox
  without checking the harness, so the model says it is sandboxed when it is
  not.
- **Different habits.** The task identity section pushes repository work into
  Happy subtasks through `create_subtask`.
- **Less context.** About 5k tokens of instructions and Happy's tool
  descriptions count against the context window in every chat.

To read it, open the first user entry of the chat's transcript in
`~/.claude/projects/<encoded task folder>/<session>.jsonl`.

## Which to use

Happy's Claude Code suits checking on and steering work from the phone. For
deep work at the desk, the terminal `claude` is still the full experience.

## Sources

- [Claude Code harness
  connection](https://github.com/slopus/happy-agent/blob/main/packages/happy-providers/sources/vendors/claudeAgent/claudeAgentConnect.ts)
- [Harnesses](https://github.com/slopus/happy-agent/blob/main/docs/recipe/harnesses.md)
