---
name: pipeline-is-capline-plugin
description: Since 2026-12-30 the pipeline is the capline plugin, not files of this repository; how to read older notes that name scripts/hooks, scripts/lib, templates/ or the pipeline tests
metadata:
  type: project
---

On 2026-12-30 (issue #65, step 9) this project switched to the `capline` plugin. The agents, the skills, the hook scripts and their libraries (`scripts/hooks/`, `scripts/lib/`), the pipeline commands, `templates/` and the tests of the pipeline left this repository and live in the plugin repository `daiedy/capline`. This folder was renamed from `.claude/agent-memory/<role>/` to `.claude/agent-memory/capline-<role>/` because the role is now the plugin agent `capline:<role>`.

**How to apply:** a note written before that date that names `scripts/hooks/*.mjs`, `scripts/lib/*.mjs`, `templates/*`, `test/hooks-*.test.js`, `test/fixtures/hook-sandbox.mjs` or `test/prompt-budget.json` describes a file of the plugin, not of this project: do not look for it here and do not try to edit it. The commands are `capline <command>` (`capline registry`, `capline check-docs`, `capline wiki ...`, `capline metrics ...`); the templates are read from the plugin folder the session brief names. `test/` holds only the application's tests. A lesson about the pipeline itself goes to the plugin repository through `/capline:retro`, not into this project's files.
