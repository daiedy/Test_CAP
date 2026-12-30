---
paths:
  - ".claude/**"
  - ".mcp.json"
---
# Agentic pipeline configuration (protected)

`.claude/settings.json`, `.claude/pipeline.json`, `.claude/rules/`, `.mcp.json` and the `capline` plugin they enable (agents, skills, hooks) are executed automatically and carry the same risk as CI scripts (ADR-0009). The hooks named below are scripts of the plugin, not files of this project.

## Rules
- Agents do not edit these files as part of features. Changes are made by a human or by a separate task on an explicit request from the user, with a diff review. A change to an agent, a skill or a hook is a change to the plugin repository: propose it through `/capline:retro`.
- Write route (ADR-0016): the checks do not trust the tool that wrote a file. The hand-over checks (PreToolUse `SubagentHandback` and, for a plain-text end, `subagent-stop`, ADR-0031 decision 8) diff the changed files against the ADR-0014 `edit` records and deny on lint errors and on a protected path the report does not name. `subagent-stop` also runs the per-file-type checks over whatever was written outside Edit/Write; `stop-gate` repeats the protected-path audit for the main thread. The PreToolUse hook `protect-files-bash` (matcher `Bash`) catches the ordinary case earlier: it denies a subagent and returns `ask` for the main thread, so the user approves a deliberate maintenance edit in the moment.
- The only sanction the gates honour is `PIPELINE_ALLOW_PROTECTED=1` in the Claude Code process environment, which an agent cannot set for itself (`VAR=1 <command>` reaches that command, not the hook). For a pipeline chore the user starts the session with it, or approves the `ask` prompt. A branch name is deliberately not a sanction. A file `capline init` wrote is accepted while nobody changed it (`.claude/capline.lock.json`).
- A gate is switched off only in `.claude/pipeline.json` (`gates`), by the user. The protected list is the plugin's, plus `protected.add`, minus `protected.remove`.
- Versions in `.mcp.json` and in `npx` commands are pinned exactly; they are raised only by the `upstream-check` skill after reading the changelog. The plugin version is the `ref` of its marketplace in `settings.json`, raised by the user together with `capline init`.
- A plugin's bundled MCP server starts with the version its own `.mcp.json` names and moves with the plugin release, not the project pin. It registers as `plugin:<plugin>:<server>` (`plugin:ui5:ui5-mcp-server`), so a project `.mcp.json` entry does not replace it: both run until the plugin server is toggled off in `/mcp` (per machine and project, `disabledMcpServers` in `~/.claude.json`, not a `settings.json` key). The pin lives in the project `.mcp.json`; agents reference only `mcp__ui5-mcp-server__*` tools.
- MCP audit (ADR-0014): the PostToolUse hook `mcp-audit` (matcher `^mcp__|^Skill$`, also on PostToolUseFailure) logs every MCP and skill attempt per agent into `.pipeline/mcp-audit-<session>.jsonl` (gitignored, pruned after 14 days); `post-edit` logs Edit/Write per agent. The hand-over checks compare the agent's edits with the rule table `MCP_RULES` of the plugin and deny once when a required query is missing, unless the report has a `## MCP not used` section; the reason (or the unexplained skip) is logged for `/capline:retro`. Failed attempts count as attempts. Edits made through Bash carry no `edit` record, which is exactly how the write-route check of ADR-0016 finds them.
- Context (ADR-0031): `subagent-start` hands the role brief; `read-gate` (PreToolUse `Read`) denies once a repeated whole read of an unchanged file and a briefed agent's whole read of `PLAN.md` or `CONTEXT.md`; `resume-gate` (PreToolUse `SendMessage`) denies the resume of an agent that already reported. A relay prints output whole up to its limit, else a summary with the log path, never cut by lines or characters.
- Turn budget (ADR-0032): `turn-budget` (PostToolBatch, subagents only) hands a turn note as `additionalContext` from turn `maxTurns - reserve(maxTurns)` on and logs a `turn-note` record; it never blocks.
- Generated files (`docs/registry/**`) are protected against a direct Edit/Write and against a Bash command that names them, but the git-based gates do not audit them as protected writes: their only legal writer is `capline registry`, which leaves no `edit` record by definition, and their gate is freshness (`capline check-docs --fix` in `stop-gate`), which rewrites a hand edit instead of deadlocking on the generator's own output. A registry file without the generator header still blocks. `docs/registry/.stale` is a pipeline marker and exempt everywhere (ADR-0017).
- `app/**/webapp/manifest.json` is denied for Edit/Write by `protect-files`: Fiori MCP `execute_functionality` only; `PIPELINE_ALLOW_PROTECTED=1` for deliberate maintenance.
- Hooks do not read or send out `~/.claude.json`, `.env`, service keys. Network calls only to the domains from `docs/upstream/versions.json`.
- `settings.local.json` is personal and in `.gitignore`; shared settings only in `settings.json`.
- External skills and plugins are installed from official SAP sources, `claude-plugins-official` and the marketplace of `capline`.

## Forbidden
- `@latest` in the commands that start MCP servers and tools.
- A hook with `bypassPermissions` or with checks disabled.
