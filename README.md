# Product Catalog

Full-stack application on SAP CAP (Node.js 22, `@sap/cds` 10, OData V4, SQLite in-memory in development) with an SAP Fiori Elements V4 user interface (List Report and Object Page). One entity `my.catalog.Products`, one service `CatalogService` at `/odata/v4/catalog`. At the same time a testbed for an agentic pipeline that develops CAP applications with Claude Code: how the pipeline works is described in [How the pipeline works](#how-the-pipeline-works) below, the plan is in `docs/ai-pipeline-plan.md`, the working rules are in `CLAUDE.md`.

## Requirements

- Node.js 22 LTS, npm 10
- `@sap/cds-dk` 10 globally: `npm i -g @sap/cds-dk@10`
- For the pipeline only: Claude Code with the MCP servers pinned in `.mcp.json` (setup in `docs/architecture/STACK.md`). The application itself builds, runs and tests without them.

## Quick start

```bash
npm install
cd app/products && npm install && cd ../..
npm run watch
```

Open http://localhost:4004/products/webapp/test/flpSandbox.html#products-display. Service: http://localhost:4004/odata/v4/catalog/, metadata: `/odata/v4/catalog/$metadata`. Swagger UI of the service (development only): http://localhost:4004/$api-docs/odata/v4/catalog/ (login `alice`).

## UI run modes

| Mode | Command | Address |
|---|---|---|
| Through CAP | `npm run watch` in the root | http://localhost:4004/products/webapp/test/flpSandbox.html |
| UI5 tooling with proxy to CAP | `npm start` in `app/products` while `npm run watch` is running | http://localhost:8080/test/flpSandbox.html |
| Without backend (mock) | `npm run start-mock` in `app/products` | http://localhost:8080/test/flpSandbox.html |

Mock mode uses `@sap-ux/ui5-middleware-fe-mockserver` with `webapp/localService/metadata.xml` and `webapp/localService/mockdata/*.json`. After a model change update the snapshot: `cds compile '*' --to edmx-v4 -s CatalogService -l en > app/products/webapp/localService/metadata.xml`.

`CatalogService` requires an authenticated user (ADR-0013): through CAP or the UI5 proxy, the browser prompts with its Basic dialog on the first OData request. Log in as `alice` or `bob` for full access (`CatalogEditor`), `viewer` for read-only (`CatalogViewer`), with any password. Mock mode has no backend and no roles, so it needs no login and always shows the full action set.

## Import products from Excel

A `CatalogEditor` can create many products at once from the List Report table toolbar button "Import from Excel" (`CatalogService.importProducts`, ADR-0021). The workbook format (the only place besides the file field label "Excel File (.xlsx)" that documents it, by design):

- First sheet, first row is a header naming the columns `name`, `description`, `price`, `currency`, `stock`, `category`, `subcategory`, `rating`, `imageUrl` (case-insensitive, any order); each column may appear at most once. Mandatory columns: `name`, `price`, `currency`, `stock`, `category`, `subcategory`.
- `category`, `subcategory` and `currency` hold codes (`ELECTRONICS`, `LAPTOPS`, `USD`), never localized names; the subcategory must belong to the row's category.
- Each row follows the product rules (ADR-0028):
  - `name` has at least 3 characters after trimming and is new in the catalog and in the file, ignoring case and leading or trailing spaces.
  - `price` is above 0, and a whole amount in a currency without minor units such as `JPY` or `KRW`.
  - `description` is filled whenever `stock` is above 0.
  - `imageUrl`, when given, starts with `https://` and contains no spaces.
- At most 1,000 data rows per file; the workbook must not unzip to more than 10 MB.
- All-or-nothing: a file with any bad row writes nothing, and the response lists every bad row with its row number and column.
- Sample file: `test/fixtures/products-import-valid.xlsx` (3 rows, one per category and currency).

## Commands

Root:

| Command | What it does |
|---|---|
| `npm run watch` | CAP server with auto restart, SQLite in-memory |
| `npm test` | Backend tests (Vitest + @cap-js/cds-test), including the `$metadata` contract snapshot in `test/__snapshots__` |
| `npm run lint` | `cds lint` |
| `npm run lint:js` | ESLint for the JavaScript of the root project (`app/` has its own), including the JSDoc rules of `srv/` |
| `npm run format` / `npm run format:check` | Prettier for `srv/` and `test/` |
| `npm run build` | `cds build --production` |

`app/products`:

| Command | What it does |
|---|---|
| `npm start` | UI5 dev server with proxy to :4004 |
| `npm run start-mock` | UI5 dev server with mock server |
| `npm run lint` | `ui5lint` (`lint:fix` applies the autofixes) |
| `npm run lint:js` | ESLint with the SAP Fiori tools rules |
| `npm run test:ui` | QUnit and OPA5 journeys via `ui5-test-runner` against the live stack (needs `npm run watch` or `cds serve` in the root) |
| `npm run build` | Build into `dist/` |

Pipeline commands. `capline` is the command of the pipeline plugin (see "Pipeline plugin" below): inside Claude Code it is on the PATH of the Bash tool, from a terminal it is called by path, `node <checkout of daiedy/capline>/plugins/capline/bin/capline <command>`, in the project root:

| Command | What it does |
|---|---|
| `capline registry` | Regenerate `docs/registry/*.md`, `docs/api/CatalogService.openapi3.json` and the generated files of `docs/wiki/` from the model and sources |
| `capline api-docs` | Regenerate only the OpenAPI document `docs/api/CatalogService.openapi3.json` |
| `capline gen-wiki` | Regenerate the generated files of `docs/wiki/` (folder indexes, `_Sidebar.md`, the API page, `graph.json`) |
| `capline backlog list` | Backlog queue from GitHub Issues with priorities, blockers and the recommended next command |
| `capline check-docs` | Checks that `docs/registry` matches the model and sources (`--fix` regenerates) |
| `capline wiki <find\|related\|for-path\|next-id\|confirm\|audit\|export>` | Business-rules wiki CLI: look up rule pages, check the wiki (`audit` prints `wiki audit: clean`), export it for the mirror |
| `capline check-feature <name>` | Checks the shape of a feature's `PLAN.md` and `CONTEXT.md` |
| `capline metrics feature <name>` | Cost, time and rework of a feature |
| `capline init` | Update the files the plugin writes into the project (path rules, templates, the `CLAUDE.md` block) after a new plugin version |

## Tests

- Backend: Vitest with `@cap-js/cds-test` in `test/`: the service and its authorization, the Excel import, the `$metadata` contract snapshot, the API documentation (model descriptions, the OpenAPI document, Swagger UI, the JSDoc gate) and the lockfile check. The tests of the pipeline itself run in the plugin repository.
- UI: QUnit unit tests in `app/products/webapp/test/unit` and OPA5 journeys on `sap.fe.test` in `app/products/webapp/test/integration`, both run by `ui5-test-runner` against `cds serve` on :4004 (never against `cds watch`).
- How to test and what to cover: `docs/architecture/TESTING.md`.

## Continuous integration

- `.github/workflows/ci.yml` on every push to `main` and every pull request: `backend` (cds lint, Prettier check, Vitest, registry freshness, the wiki audit, the model with templates compiles), `ui` (ui5lint, ESLint with the Fiori rules) and `ui-tests` (OPA5 journeys against `cds serve`, the report is uploaded as a build artifact).
- The registry freshness check, the wiki audit, the wiki mirror and the release watcher are commands of the pipeline plugin: the workflows check `daiedy/capline` out into `.capline/` at the tag `.claude/settings.json` pins. While that repository is private they need the repository secret `CAPLINE_TOKEN` (a token that can read it); a Dependabot run without the secret skips the two pipeline checks with a warning.
- `.github/workflows/upstream-check.yml` on Mondays: runs the release watcher for SAP CAP, UI5 and the Fiori tools and opens or updates an issue when something changed; the assessment is written locally by the `/capline:upstream-check` skill into `docs/upstream/UPDATES.md`.
- Dependabot weekly, grouped (`sap-cap`, `sap-ui5-fiori`, `tooling`), CAP majors excluded.

## Backlog

Planned features live in GitHub Issues with the `feature` label, not in the repository (ADR-0019): priority labels `prio:P1` to `prio:P3`, a "Blocked by: #N" line in the body, `spec-ready` after a plan, `in-progress` after the feature branch starts. The queue and the recommended next command: `capline backlog list` or `/capline:backlog` in Claude Code. New wishes go in through `/capline:backlog <description>` or the issue form `.github/ISSUE_TEMPLATE/feature.yml`. A feature folder `docs/features/<name>/` exists only while the feature is in work and is pruned to `SUMMARY.md` afterwards.

## Structure

```
db/            data model (my.catalog) and CSV test data
srv/           CatalogService, semantic annotations, handlers (incl. the Excel import)
app/products/  Fiori Elements application, its UI annotations, QUnit and OPA5 tests
_i18n/         backend texts (en, ru)
test/          the application's backend tests, the $metadata snapshot, fixtures
docs/          architecture, patterns, registry, decisions (ADR), state, changelog, lessons, upstream digest
templates/     reference files for new artifacts, written by `capline init`
scripts/       build-plan-page.py (the pipeline scripts live in the capline plugin)
.claude/       the plugin and its pinned tag (settings.json), the pipeline switches (pipeline.json), path rules, agent memory
.github/       CI, the weekly upstream check, Dependabot, the feature issue form
```

Details in `docs/architecture/`, working rules in `CLAUDE.md`, the current state and open debt in `docs/STATE.md`.

## Documentation

Descriptions of the entities, elements, actions and types are CDS doc comments (`/** ... */`, English, ADR-0029). `capline registry` turns them into `docs/api/CatalogService.openapi3.json`, the OpenAPI document of the service, and writes `docs/registry/JSDOC.md`, the page with the JSDoc of `srv/**/*.js` and `app/products/webapp/ext/**/*.js`. Both are generated and never edited by hand; the Stop gate and CI check that they are fresh.

## Business rules wiki

Business rules and decisions are written in plain language in `docs/wiki/` (ADR-0030), and `.github/workflows/wiki.yml` mirrors the folder one-way to the GitHub Wiki at https://github.com/daiedy/Test_CAP/wiki. The wiki is read-only: a page edited there is overwritten at the next mirror run, so change the page in `docs/wiki/`. Look rules up with `capline wiki for-path <file>`; the page shape is in `.claude/rules/docs-wiki.md`.

## Deployment

`mta.yaml` and `xs-security.json` are drafts for Cloud Foundry and are not yet usable for deployment. See `docs/architecture/ARCHITECTURE.md`.

## Pipeline plugin

The agentic pipeline that builds this application is the Claude Code plugin `capline` (repository `daiedy/capline`, private until its first public version). It grew in this repository and moved out on 2026-12-30 (issue #65); the project is its first user.

| Lives in the plugin | Lives in this project |
|---|---|
| 11 role agents (`capline:architect`, ...), 14 skills (`/capline:feature`, `/capline:spec`, ...) | The application: `db/`, `srv/`, `app/`, `_i18n/`, `test/` |
| The hooks: briefing, file protection, checks after an edit, hand-over and Stop gates | The switches of the pipeline: `.claude/pipeline.json` |
| The `capline` command: registry, wiki, backlog, metrics, release watcher | What `capline init` writes: `.claude/rules/`, `templates/`, the `capline` block of `CLAUDE.md` (recorded in `.claude/capline.lock.json`) |
| The tests of the pipeline | The documents the pipeline maintains: `docs/`, and the agent memory `.claude/agent-memory/` |

`.claude/settings.json` names the marketplace at a pinned tag (`extraKnownMarketplaces.capline`) and enables the plugin (`enabledPlugins`). The entries do not download the plugin. On a new machine, with read access to the repository (an SSH key for GitHub, or `gh auth login` and `gh auth setup-git`): `claude plugin marketplace add daiedy/capline#capline--v0.1.0`, then `claude plugin install capline@capline --scope project` in the project folder; the full list is in `docs/architecture/STACK.md`, "Setup on a new machine". A new plugin version: raise the tag in `.claude/settings.json`, run `capline init`, review the diff.

## How the pipeline works

*A manual for those who see the system for the first time. It reads in fifteen minutes. The "In code" lines tie every concept to the files and names in the plugin and in the repository.*

Contents: [What this is](#what-this-is) · [Participants](#participants) · [How a task moves through the pipeline](#how-a-task-moves-through-the-pipeline) · [Automatic checks](#automatic-checks) · [How the worker agents work](#how-the-worker-agents-work) · [Documentation files](#documentation-files) · [How to give a task](#how-to-give-a-task) · [Backlog and briefing](#backlog-and-briefing) · [Glossary](#glossary)

### What this is

In this project Claude Code works not as a single chat but as a team. The team has a lead agent and worker agents with different roles. An agent here is Claude Code in a particular role: either the main chat the human writes to, or a separate run for one specific step of the work. The human gives the task and makes the decisions at checkpoints. A checkpoint is a pause between phases of the work: the pipeline stops and waits either for a decision by the human or for green checks, that is, checks that passed without errors. The agents do everything else. Automatic checks keep them from cutting corners: they hint, forbid, or hold the agent back until the error is fixed. One task that travels the whole way from a request to finished code and documentation is called a feature. The way itself is called the pipeline.

Technically these are the standard mechanisms of Claude Code, packaged as a plugin. A plugin is a folder with roles, command scripts and checks that Claude Code loads into every session of a project; this one is called `capline`, lives in its own repository and is installed once on each machine. The project names the plugin and its version in `.claude/settings.json`. The pipeline grew inside this project and moved into the plugin when it had to serve other projects too.

So the pipeline has two homes. The plugin holds what is the same for every project: the worker roles in `agents/*.md`, the command scripts in `skills/*/SKILL.md`, the automatic checks wired in `hooks/hooks.json` with their programs in `scripts/`, and the command line `capline`. The project repository holds what is its own: the application, the documentation files, the file-type rules, the switches of the pipeline in `.claude/pipeline.json` and the references connected as MCP servers in `.mcp.json`. The list of planned features lives in the project's GitHub Issues (section "Backlog and briefing").

In every section below, next to the plain name, there is an "In code" line with the names that occur in the files. A path that starts with `agents/`, `skills/`, `hooks/`, `scripts/` or `bin/` is a path inside the plugin; any other path is a path in the project repository. A command of the pipeline is typed with the plugin's name in front: `/capline:feature`.

### Participants

There are six participants: the human, two kinds of agents and three things around them: automatic checks, SAP references and documentation files.

#### Participant 1 · The human

- **Who it is.** The developer who gives the task and is responsible for the result.
- **What it does.** Writes a command in the chat, approves the plan, answers questions at checkpoints and decides whether to send the code to the shared repository.

> **In code.** Slash commands in the chat; the environment variables `PIPELINE_ALLOW_PROTECTED=1` and `PIPELINE_SKIP_GATE=1` are set when `claude` is started and are read by the hooks from the process environment; the language of the briefing and of the replies is set by the `PIPELINE_LANG` setting in the personal file `.claude/settings.local.json`.

#### Participant 2 · The lead agent

- **Who it is.** The main Claude Code chat, the very one the human writes to; this role is also called the orchestrator.
- **What it does.** On the `/capline:feature` command it drives the task through the phases: calls the workers one after another, checks their results and makes the commits, but does not write or fix code itself.

> **In code.** The main Claude Code session; the script `skills/feature/SKILL.md` with the flag `disable-model-invocation: true` (only the human starts it); it calls workers with the `Agent` tool and resumes through `SendMessage` only a worker stopped mid-step, never one that already delivered its report (ADR-0031).

#### Participant 3 · Worker agents

- **Who it is.** Eleven roles, called subagents; each one is started by the lead agent for one specific step with a clean memory, and sees only what it was given and what it reads itself.
- **What it does.** Does its part of the work by the plan, writes documents and code to disk as it goes, and hands the lead agent a report in a strict form.

> **In code.** Claude Code subagents that come from the plugin, agent type `capline:<role>`, one file per role in `agents/<role>.md`; frontmatter fields: `tools` (allowed tools), `skills: [project-protocol]` (the preloaded protocol), `memory: project` (the folder `.claude/agent-memory/capline-<role>/` of the project), `model`, `maxTurns`.

#### Participant 4 · Automatic checks

- **Who it is.** Nine checks that Claude Code runs by itself at specific moments, called hooks. Behind them are fourteen scripts on ten events.
- **What it does.** They hint to the agent, forbid a dangerous action, or hold the agent back until it fixes the errors.

> **In code.** Hooks; ten events `SessionStart`, `UserPromptSubmit`, `SubagentStart`, `PreToolUse`, `PostToolUse`, `PostToolBatch`, `PostToolUseFailure`, `SubagentStop`, `Stop`, `PreCompact` in `hooks/hooks.json`; fourteen scripts `scripts/hooks/*.mjs`, each started through `bin/capline-hook`, and the shared libraries `scripts/lib/*.mjs`.

#### Participant 5 · SAP references

- **Who it is.** Four external services that the Claude Code settings call MCP servers; the agent turns to them as to live SAP documentation.
- **What it does.** They answer questions about the project model and the CAP, Fiori Elements and UI5 documentation, change the manifest file in the only allowed way, and open the application in a real browser for verification.

> **In code.** MCP servers from `.mcp.json`: `cds-mcp`, `fiori-mcp`, `ui5-mcp-server`, `chrome-devtools`; the tools are named `mcp__<server>__<tool>`, for example `mcp__cds-mcp__search_model`.

#### Participant 6 · Documentation files

- **Who it is.** The memory of the system, that is, the files in the repository where the project rules, its current state, the list of code already written and the decisions taken live.
- **What it does.** They outlive the session and pass knowledge from one agent to another, because the model has no memory either between sessions or between agents.

> **In code.** `CLAUDE.md`, `docs/`, `templates/`, `.claude/rules/`; the registry is generated by `capline registry` (`scripts/gen-registry.mjs`), freshness is checked by `scripts/check-docs-fresh.mjs`.

#### Eleven worker roles

Three things in the table are worth knowing in advance. The feature context and the plan are the two documents every task starts with: the context describes what already exists and what will be touched, the plan describes the steps and the acceptance criteria. The catalog of approved ways is a document where exactly one way to solve each typical task is written down. The registry of existing code is an automatically collected list of what already exists in the code: entities, services, handlers, screens, reusable functions.

| Role | What it does | What it delivers | In code |
|---|---|---|---|
| `architect` (architect) | Studies what already exists in the project. Writes no code. If the catalog of approved ways has no way for the task, proposes a new architecture decision and stops. | Two feature documents: the context and the plan. | `agents/architect.md`; tools: read, write, Bash, `mcp__cds-mcp__*`, `mcp__fiori-mcp__search_docs`; maxTurns 60; writes `docs/features/<name>/CONTEXT.md`, `PLAN.md`, `research/*.md`, an ADR in `docs/decisions/`; the form is checked by `capline check-feature <name>`. |
| `ux-designer` (screen designer) | Designs screens by the SAP Fiori rules: which screen type, which fields, buttons, states, accessibility. | The "Screens" section in the feature context. | `agents/ux-designer.md`; no Bash; tools `mcp__fiori-mcp__search_docs`, `mcp__ui5-mcp-server__get_guidelines`, `get_api_reference`, `mcp__cds-mcp__search_model`; maxTurns 30; writes `SCREENS.md` by `templates/feature/SCREENS.md`. |
| `cap-backend-dev` (backend developer) | The data model, the service, field checks, translations, test data. Strictly by the plan. | Changed files of the model, the service, translations and data, plus a report. | `agents/cap-backend-dev.md`; `mcp__cds-mcp__*`; maxTurns 60; files `db/schema.cds`, `srv/*.cds`, `srv/annotations/`, `srv/*.js`, `_i18n/`, `db/data/*.csv`; templates from `templates/`. |
| `fiori-app-dev` (Fiori Elements screen developer) | UI annotations, pages, UI translations. Changes the manifest file only through the Fiori reference. | Changed application files, plus a report. | `agents/fiori-app-dev.md`; `mcp__fiori-mcp__*`, `mcp__ui5-mcp-server__run_manifest_validation`, `run_ui5_linter`, `get_api_reference`, `mcp__cds-mcp__search_model`; maxTurns 80; files `app/products/annotations/*.cds`, `webapp/ext/`, `webapp/i18n/`; `manifest.json` only through `execute_functionality`. |
| `ui5-freestyle-dev` (freestyle UI5 developer) | Screens on freestyle UI5. Works only if the plan explicitly chose freestyle UI5 instead of Fiori Elements. | Changed application files, plus a report. | `agents/ui5-freestyle-dev.md`; `mcp__ui5-mcp-server__*`, `mcp__fiori-mcp__search_docs`, `mcp__cds-mcp__search_model`; maxTurns 60; skills of the `ui5` plugin (`ui5-best-practices*`). |
| `test-backend` (backend tester) | Automated tests of the service and the OData contract snapshot, that is, the reference copy of the service metadata that new changes are compared against. | Tests and a report with command output. | `agents/test-backend.md`; `mcp__cds-mcp__*`; maxTurns 60; files `test/*.test.js` on Vitest and `@cap-js/cds-test`, the snapshot in `test/__snapshots__/` (`npx vitest -u`). |
| `test-ui` (UI tester) | Automated screen tests on QUnit and OPA5, the standard UI5 testing tools. | Tests and a report with command output. | `agents/test-ui.md`; `mcp__ui5-mcp-server__*`, `mcp__fiori-mcp__search_docs`; maxTurns 80; files `app/products/webapp/test/`; run with `npm run test:ui` against `npx cds serve --in-memory --port 4004`. |
| `ui-verifier` (browser verifier) | Opens the application in a real browser, walks through the user scenarios from the plan, takes screenshots, collects console and network errors. | A verification report and screenshots. | `agents/ui-verifier.md`; `mcp__chrome-devtools__*`; maxTurns 80; model sonnet; writes `VERIFICATION.md` and `screenshots/`. |
| `reviewer` (reviewer) | Reads the changes and checks them against the plan, the naming and style conventions and the registry of existing code. Looks for duplicates and violations. Fixes nothing. | A review report. | `agents/reviewer.md`; reads code only, `mcp__cds-mcp__search_model`, `search_docs`; maxTurns 70; writes `REVIEW.md`. |
| `docs-keeper` (documentation keeper) | Updates the registry, the project changelog, that is, the list of what changed and when, the project state, the feature summary. Moves lessons out of the worker reports. | Updated documentation files, plus a report. | `agents/docs-keeper.md`; no MCP; maxTurns 80; model sonnet; `capline registry`, `docs/CHANGELOG.md`, `docs/STATE.md` by `templates/STATE.md`, `SUMMARY.md`, `docs/LESSONS.md`. |
| `upstream-watcher` (upstream watcher) | Once a week checks new versions of SAP CAP, UI5 and the tools. Touches no code. | An updates digest. | `agents/upstream-watcher.md`; `WebFetch`; maxTurns 30; model sonnet; skills `project-protocol` and `upstream-check`; `scripts/watch-releases.mjs`, `docs/upstream/UPDATES.md`, `versions.json`. |

#### Four SAP references

- The CAP reference, MCP server `cds-mcp` (`@cap-js/mcp-server@0.0.5`): the tools `search_model` (search in the project model) and `search_docs` (CAP documentation).
- The Fiori reference, MCP server `fiori-mcp` (`@sap-ux/fiori-mcp-server@1.12.2`): `search_docs` over the Fiori Elements documentation; the only allowed way to change `manifest.json`, the main settings file of a Fiori application: `list_functionality` → `get_functionality_details` → `execute_functionality`; a new application through `generate_fiori_app_cap`.
- The UI5 reference, MCP server `ui5-mcp-server` (`@ui5/mcp-server@0.3.2`): `get_api_reference` and `get_guidelines` for controls, `run_ui5_linter` and `run_manifest_validation`; a linter is a program that looks for style and form errors in code.
- The browser, MCP server `chrome-devtools` (`chrome-devtools-mcp@1.8.0`): a real Chrome that the agent drives through `navigate_page`, `take_screenshot`, `list_console_messages`, `get_network_request`.

The reference versions are pinned exactly in `.mcp.json` and change only through the `/capline:upstream-check` script by the human's decision. Which file type needs which reference is written in the `MCP_RULES` table in `scripts/lib/mcp-audit.mjs`; that is the table the worker exit control checks. The "reference first" rule is explained in the section about the worker agents.

### How a task moves through the pipeline

The pipeline is started by the `/capline:feature` command. A slash command is a command script: an instruction written in advance that the main chat executes when the human types the command. Such a script is called a skill; the script file is `skills/feature/SKILL.md`, and the word before the colon is the name of the plugin the script comes from. The diagram below shows the whole path of a feature, and under it each phase is taken apart separately.

![Flow diagram: eight phases in rows; the lead agent on the left, worker agents and what they deliver in the middle, what is checked before the next phase, and the automatic checks in the right column, including the brief at a worker's start, the read gate, the hand-over gate, the turn note and the resume gate; a dashed loop sends defects and blocking findings to a fresh worker of phase 2 or 3](docs/images/pipeline-flow.svg)

*The feature's path through the pipeline: eight phases, the checkpoints between them and the automatic checks that fire along the way.*

#### Phase 0 · Preparation

The lead agent comes up with a short feature name and asks the human for the checkpoint mode. Then it checks that the repository has no foreign uncommitted changes, creates the branch `feature/<name>` and the feature folder. Usually a feature comes from the backlog: the command `/capline:feature #N` takes the name and the request from the issue with number N and puts the label `in-progress` on it (section "Backlog and briefing").

| Mode | Where it waits for the human | Checks at the end of a phase |
|---|---|---|
| Semi-autonomous, the default | After each phase it shows the result and waits for the word "next". | Runs them itself. |
| Autonomous | Only at plan approval and on red checks, that is, checks with errors. | Runs them itself. |
| Manual | After each phase. | Does not run them without the human's instruction. |

**Checkpoint.** The human confirmed the feature name and the checkpoint mode. The mode is chosen once, after that the lead agent does not ask again.

**Checks.** Session start already ran when the chat was opened, so the lead agent knows the state of the project. File protection watches every edit and every terminal command, here and in all following phases.

**Human.** Confirm the feature name and choose the mode or accept the default one.

> **In code.** branch `feature/<name>`, folder `docs/features/<name>/`, tree cleanliness `git status --porcelain`; the gate mode is remembered for the whole run; for an issue `gh issue view N --json title,body` and `capline backlog status N in-progress`.

#### Phase 1 · Research and plan

The architect studies the project and writes two feature documents: the context and the plan. The context says what already exists, what is affected and which rules apply. The plan holds the acceptance criteria and a table of steps: who does it, which files, in which way, which check confirms it. If the feature has screens, the screen designer writes a separate screens file. The context stays short; experiments and measurements go into a separate research folder, which only the architect and the reviewer read. A plan that the `/capline:spec` command has already written is re-read by the architect, not written again.

Both documents carry marks, so that later each worker can be handed only its own part, called its brief (section "How the worker agents work"). Every acceptance criterion sits under the phase it belongs to or under "every phase", every step row starts with its phase number, and every context section names its readers: all, backend or UI. The document shape check verifies the marks and that no role's brief has grown past its size ceiling.

**Checkpoint.** Before showing the plan, the lead agent runs the document shape check and returns a red result to the architect. The plan is approved with the word "approved". Without this word nothing goes further in any mode. If the architect answered "a new decision is needed" or "no approved way", the pipeline stops and the question goes to the human.

**Checks.** Every document edit is written to the log; the reference call log; exit control of the architect and the screen designer.

**Human.** Open the feature plan, the file `PLAN.md` in the feature folder, read the acceptance criteria and the open questions, answer the questions and write the word "approved" in the chat.

> **In code.** `CONTEXT.md`, `PLAN.md`, `SCREENS.md`, `research/*.md` from the templates in `templates/feature/`; marks `### Phase <N>: <label>` and `### Every phase` over the criteria, `<N>: ` at the start of the Phase cell of a step row, `### All: <title>`, `### Backend: <title>` and `### UI: <title>` in the context; shape check `capline check-feature <name>` with the brief ceilings of `test/context-budget.json`; an ADR in `docs/decisions/` gets the status accepted on approval.

#### Phase 2 · Backend

The backend developer does the plan steps for the data model, the service, translations and test data. The backend tester writes tests from the acceptance criteria. At the end of the phase the lead agent makes a commit, that is, records the changes in the repository history.

**Checkpoint.** Linter and tests green, command output attached to the reports.

**Checks.** At each worker's start its brief; before every file read the read gate; after every edit: compilation of the CDS model, linter and code formatting, check of translation pairs; the CAP reference call log; exit control when each of the two workers hands over its report.

**Human.** In semi-autonomous and manual mode look at the result and give the command to continue. In autonomous mode step in only if the checks are red.

> **In code.** `db/schema.cds`, `srv/*.cds`, `srv/annotations/`, `srv/*.js`, `_i18n/`, `db/data/*.csv`; tests `test/*.test.js`; gate `npm run lint` and `npm test`; contract snapshot `npx vitest -u` and `app/products/webapp/localService/metadata.xml`; briefs `.pipeline/brief/cap-backend-dev-2.md` and `.pipeline/brief/test-backend-2.md`; commit `feat(srv): <name> backend`.

#### Phase 3 · User interface

The phase is needed only if the plan has screens. First the screen developer works, then the UI tester. At the end of the phase the lead agent makes a commit.

**Checkpoint.** UI linter without errors, tests green.

**Checks.** At each worker's start its brief with the sections of the screens file it needs; after every edit the UI5 linter and the translation check; file protection does not let anyone edit the manifest directly, only the Fiori reference changes it; the reference call log; exit control when each worker hands over its report.

**Human.** As in phase 2.

> **In code.** `app/products/annotations/*.cds`, `webapp/ext/`, `webapp/i18n/`; `manifest.json` only through `mcp__fiori-mcp__execute_functionality`; tests `webapp/test/`; gate `npm run lint` in `app/products` (`ui5lint`) and `npm test`; commit `feat(app): <name> ui`.

#### Phase 4 · Browser verification

The browser verifier opens the application in a real browser, walks through the user scenarios from the plan and writes the verification report as it goes, not at the end. If defects are found, the lead agent returns the work to phase 2 or 3 with an exact list. The rework goes to a fresh worker of the type that owns the code, not to the worker that already reported: the fresh one gets its brief, the defect list and the path of the previous report. There are at most two such returns, then the question goes to the human.

**Checkpoint.** The verdict "ready for review".

**Checks.** The verifier's brief at its start; the browser call log; exit control when the verifier hands over its report; on a return, the resume gate on the lead agent's side.

**Human.** After two rounds of defects decide what to do next.

> **In code.** server `npx cds serve --in-memory --port 4004`, entry point `/products/webapp/test/flpSandbox.html`, tools `mcp__chrome-devtools__*`; result `VERIFICATION.md` and `screenshots/`; a rework is a new `Agent` launch of the owning type with the path `.pipeline/logs/report-<agent-type>-<agent-id>.md`, and `resume-gate.mjs` refuses a `SendMessage` to a worker that already reported.

#### Phase 5 · Review

The reviewer gets no brief: it reads the plan and the context whole, then the changes, checks them against the plan, the conventions and the registry and writes the review report: blocking, important and minor findings. Each finding goes to a fresh worker of the type whose code it is, together with the path of the previous report. After the fixes the reviewer looks again only at what was fixed.

**Checkpoint.** Zero blocking findings.

**Checks.** The CAP reference call log; exit control of the reviewer and of every worker who fixed something.

**Human.** In semi-autonomous and manual mode give the command to continue.

> **In code.** `git diff` against `PLAN.md`, `docs/architecture/CONVENTIONS.md`, `PATTERNS.md`, `docs/registry/*.md`; result `REVIEW.md` with the sections Blocking, Important, Minor, Verdict.

#### Phase 6 · Documentation

The documentation keeper updates the registry, the changelog, the project state, the feature summary and the lessons, that is, the conclusions from the mistakes of this feature. At the end of the phase the lead agent makes a commit. This phase is never skipped, even in autonomous mode.

**Checkpoint.** The documentation freshness check is green.

**Checks.** The keeper's brief with all acceptance criteria at its start; exit control when it hands over its report.

**Human.** In semi-autonomous and manual mode give the command to continue.

> **In code.** `capline registry`, `capline check-docs`, `docs/CHANGELOG.md`, `docs/STATE.md` from `templates/STATE.md`, `SUMMARY.md`, `docs/LESSONS.md`; commit `docs: <name> summary and registry`.

#### Phase 7 · Wrap-up

The lead agent shows the human the list of commits, which acceptance criteria are closed and what is left in the open debt, that is, the list of what is known but not yet done. Pushing the branch to the shared repository and a pull request, a request to merge the branch, are done only when the human says so.

If the feature came from an issue, before the report the lead agent posts the feature summary as a comment in that issue, closes it and prunes the feature folder down to a single file `SUMMARY.md`. A link to the full record in the git history is added to the file: the plan, the review, the verification report, the screenshots. This way the features folder does not grow and the history is not lost.

**Checkpoint.** The human's decision about the push.

**Checks.** The final gate: the registry is fresh, the project state and the changelog are updated, tests are green. It fires every time the main chat finishes a reply and waits for the human, that is, also at the pauses between phases, not only here.

**Human.** Decide whether to push the branch and whether to create a pull request.

> **In code.** `git log`, criteria from `PLAN.md`, the table `## Open debt` in `docs/STATE.md`; `capline backlog close N --summary docs/features/<name>/SUMMARY.md`, then `capline prune-feature <name>`, commit `docs: <name> close #N and prune`; `git push` and a pull request only on instruction.

#### Between phases

After every checkpoint the lead agent updates the lines Feature, Phase, Last commit and Next in the "Now" section of the project state file: the final gate fires at every pause of the main chat and will not let through a pause with changed code and a stale state. A worker that has handed over its report is not woken up again: further work on its part, even a one-line fix, goes to a fresh worker of the same type. A woken worker would carry its whole earlier history along, while a fresh one starts light and loses nothing, because workers write their documents to disk as they work, not at the end, and every delivered report is saved to a file. If the chat history has become too long and Claude Code compacts it into a summary, a note is written to the session log before the compaction.

> **In code.** the `## Now` section in `docs/STATE.md`; a rework is a new `Agent` launch whose message holds the defect list and the report path `.pipeline/logs/report-<agent-type>-<agent-id>.md`; `resume-gate.mjs` on PreToolUse `SendMessage` refuses a resume after a report; the compaction log `.pipeline/sessions.log`.

### Automatic checks

A hook is a program that Claude Code runs itself at a certain moment. The human does not call it. Claude Code passes it information about what is happening right now: which tool was called, which file, which agent. Claude Code understands a hook's answer in three ways: add text to the agent's memory as a hint; forbid the action with an explanation; not release the agent, return it a list of complaints, and it keeps working. The "before a file read", "before edit" and "after edit" checks fire in the main chat and inside the worker agents alike; a worker also has checks of its own at its start and when it hands over its report.

A hook may pass the agent at most 10,000 characters. When a check prints more, the hook passes a summary by structure, for example the number of findings per rule or the names of the failed tests, and the path of a log file that holds everything. It never cuts the text at the head or the tail, because the cut part may be the one that matters.

> **In code.** the file `hooks/hooks.json`: event → list of entries, an entry has a `matcher` (a regular expression on the tool name) and the command `bin/capline-hook <script>`, which finds Node.js and runs `scripts/hooks/<script>.mjs`, with a timeout in seconds. The script learns the project from the variable `CLAUDE_PROJECT_DIR` and reads the switches of the project from `.claude/pipeline.json`. The hook reads JSON from stdin: `tool_name`, `tool_input`, `session_id`, inside a worker also `agent_id` and `agent_type`, on a repeated stop `stop_hook_active`. It answers like this: stdout or the `additionalContext` field add text to the context; `permissionDecision: deny | ask` forbids or asks; exit code 2 with text in stderr does not release the agent. Shared functions in `scripts/lib/hook-utils.mjs`; the limit is `HOOK_OUTPUT_MAX` (10,000 characters), the summary and the log under `.pipeline/logs/` come from `relay()`. Thirteen of the fourteen scripts belong to the nine checks below; the fourteenth, `user-prompt.mjs` on `UserPromptSubmit`, only marks a `/capline:spec` or `/capline:feature` command in the metrics log `.pipeline/metrics-<session>.jsonl` and checks nothing.

Two checks can be switched off with an environment variable. An environment variable is a setting that is set in the terminal when Claude Code is started. That is why only the human can set it, and an agent inside the session cannot.

#### Check 1 · Session start

- **When it fires.** When a Claude Code session is opened, when it is resumed and after the chat clear command.
- **What problem it solves.** Without it every new session would start from zero and would not know where the project stopped.
- **What it does.** First it prints the briefing in the human's language: which language is chosen, what is in work or what state the branch is in, the backlog queue by priority from GitHub Issues, the "recommended now" line with a ready command and the number of open debt items. Then the current project state, the sections "where we are" and "open debt" in full, and one pointer line to the latest digest of SAP updates. If a section is larger than its budget, it cuts the section with a visible mark of how many bytes are not shown. It compares the versions of Node and the cds tool with the expected ones. Along the way it deletes logs older than 14 days.
- **What the human sees.** The briefing at the start of the session; the lead agent repeats it in its first reply in the human's language.
- **How to bypass it and who can.** No bypass needed, the check forbids nothing.

> **In code.** event `SessionStart` (field `source`: startup, resume, clear), script `scripts/hooks/session-start.mjs`. First `collectBriefing` and `renderBriefing` from `scripts/lib/backlog.mjs` (queue via `gh issue list`, cache `.pipeline/issues.json`, timeout 8 seconds, language `PIPELINE_LANG`, texts `scripts/i18n/pipeline*.properties`); then the sections `## Now` and `## Open debt` from `docs/STATE.md` with the `readSection` function and one line with the heading of the latest section of `docs/upstream/UPDATES.md`; when `STATE_PRINT_BUDGET` (4096 bytes) is exceeded it puts the mark `[truncated …]`; cleans `.pipeline/` (`pruneAudit`, 14 days).

#### Check 2 · File protection

- **When it fires.** Before every file edit and before every command in the terminal.
- **What problem it solves.** An agent may, by mistake or for convenience, change the settings of the pipeline itself, the application's manifest file, the generated registry or the deployment files, that is files for putting the application on a server, and nobody would notice.
- **What it does.** Compares the path with the list of protected files. An edit through the editing tool it forbids with an explanation. A terminal command that looks like a write to a protected file it forbids for a worker, and in the main chat it shows the human the question "allow?".
- **What the human sees.** A message from the agent that the file is protected and an explicit request from the human is needed. In the main chat a confirmation prompt pops up.
- **How to bypass it and who can.** Only the human: either start the session with the environment variable `PIPELINE_ALLOW_PROTECTED=1`, or confirm the prompt by hand. An agent cannot do it on its own.

> **In code.** event `PreToolUse`: matcher `Edit|Write|MultiEdit` → `protect-files.mjs`, matcher `Bash` → `protect-files-bash.mjs`. The `PROTECTED` list in `scripts/lib/protected-paths.mjs`: `.claude/**`, `.mcp.json`, `docs/registry/**`, `app/**/webapp/manifest.json`, `mta.yaml`, `xs-security.json`, `app/**/ui5-deploy.yaml`, `package-lock.json`; a project adds or removes paths in `.claude/pipeline.json` (`protected`), and this project adds `docs/ai-pipeline-plan.md`. The notes of the roles in `.claude/agent-memory/` are the exception. A file that `capline init` wrote and nobody changed since is accepted by the gates (`.claude/capline.lock.json`). Answer `permissionDecision: deny` or `ask`. Decision ADR-0016.

#### Check 3 · Post-edit check

- **When it fires.** After every file edit.
- **What problem it solves.** A mistake in the model, style or translations is cheaper to catch at once than in the tests an hour later.
- **What it does.** By file type: compiles the CDS model, runs formatting and the linter for JavaScript, the UI5 linter for the interface, checks that every translation has a pair in English and Russian, looks for Russian text where English should be, checks the shape of the test data, and for the project state file and the feature documents checks the template shape. In addition it marks the registry of existing code as stale and records in the pipeline service log which agent edited which file.
- **What the human sees.** The agent receives the remarks as a hint and usually fixes them right away.
- **How to bypass it and who can.** No bypass needed, the check only hints.

> **In code.** event `PostToolUse`, matcher `Edit|Write|MultiEdit`, script `post-edit.mjs`. Checks in `scripts/lib/file-checks.mjs`: `cds compile`, prettier and eslint, `ui5lint`, i18n pairing, Cyrillic, `checkMockdata`, the shape of `docs/STATE.md`, `PLAN.md` and `CONTEXT.md` from `doc-shapes.mjs`. Marker `docs/registry/.stale`. Record `{event: "edit", agent, file}` in `.pipeline/mcp-audit-<session>.jsonl`. Answer `additionalContext`.

#### Check 4 · Reference call log

- **When it fires.** After every call by an agent to an SAP reference or to a command script.
- **What problem it solves.** The "reference first" rule lived only in the instructions, and a skipped query was invisible.
- **What it does.** Records in the pipeline service log which agent called which reference and whether the attempt succeeded.
- **What the human sees.** Nothing. This log is read by the worker exit control and by the retrospective, that is the review after a task, run with the `/capline:retro` command.
- **How to bypass it and who can.** No bypass needed.

> **In code.** events `PostToolUse` and `PostToolUseFailure`, matcher `^mcp__|^Skill$`, script `mcp-audit.mjs`. Record `{event: "mcp" | "skill", agent, agentType, tool, ok, subject}` in the same `.pipeline/mcp-audit-<session>.jsonl`. Decision ADR-0014.

#### Check 5 · Worker exit control

- **When it fires.** When a worker hands over its report (its last call, `SubagentHandback`), or, if it ends with plain text instead, when it stops.
- **What problem it solves.** A worker could hand over work with linter errors, write a file past the checks through the terminal, or never ask the reference at all. The check has to fire before the report leaves: a complaint that comes after the report is delivered reaches nobody.
- **What it does.** Three checks over the list of changed files. First: linter errors; the root ESLint runs on changed CDS, `srv/`, `test/` and `scripts/` files, the app ESLint on changed `webapp/` JavaScript outside `test/` and `localService/` (including the JSDoc rules for `ext/`), and ui5lint on changed webapp JavaScript and HTML files and on view and fragment XML. A linter runs only when it is installed in the app; a missing one is a note advising `npm install`, not a block. A run that crashes without a report counts as a failure and blocks the handover like an error does. Second: files for which the service log has no record of an edit through the editor. That means they were written around the checks, through the terminal. Such files are checked here, and the protected ones among them are blocked. Third: a comparison of the edits with the reference call log; if the file type requires a reference query and there was none, the worker is sent back once with a request either to ask the reference or to write in the report the section "MCP not used", that is "reference not used", with the reason. On a repeated handover without the section it is let through, but recorded in the log for the retrospective. If the worker cannot fix a complaint, after three refusals the next attempt passes and is recorded, so a report never gets stuck. Every delivered report is saved to a file, which a fresh worker for a rework reads.
- **What the human sees.** The worker makes an extra round and fixes things. A section with the reason appears in the report. The delivered report lies in `.pipeline/logs/`.
- **How to bypass it and who can.** Only for protected files, with the same environment variable `PIPELINE_ALLOW_PROTECTED=1`. Only the human sets it.

> **In code.** event `PreToolUse`, matcher `SubagentHandback`, script `handback-gate.mjs` with `scripts/lib/handover-checks.mjs`; the report text is `tool_input.message`; a deny names what to fix, and after `HANDBACK_DENY_MAX` (3) denies the next attempt passes with a `handback-limit` record; `PostToolUse` `SubagentHandback` keeps the delivered report in `.pipeline/logs/report-<agent-type>-<agent-id>.md`. Event `SubagentStop`, script `subagent-stop.mjs`, runs the same checks for a plain-text end only (input has `last_assistant_message`). Changed files by `git status`; eslint (root and per-app pass) and ui5lint only at severity error, the ui5lint scope is `UI5_SCOPE` and the app ESLint scope `APP_ESLINT_SCOPE`/`APP_ESLINT_EXCLUDE` of `scripts/lib/file-checks.mjs`, a tool runs only when `<app>/node_modules/.bin/<tool>` exists and a non-zero exit without a parsable report is a blocking failure (ADR-0029 amendments D-F); files without an `edit` record go through `runFileChecks`, protected ones are blocked by `protectedWriteHit`; MCP gaps are counted by `mcpGaps` against the `MCP_RULES` table in `scripts/lib/mcp-audit.mjs`; the `## MCP not used` section is looked up in the report text. Answer: on `SubagentHandback` `permissionDecision: deny` with what to fix, on `SubagentStop` exit 2 and text in stderr; an MCP gap without the section is refused once, the next attempt passes with the record `skipped-unjustified`.

#### Check 6 · Final gate

- **When it fires.** Every time the main chat finishes a reply and waits for the human, including the pauses between phases.
- **What problem it solves.** Work could end with changed code but stale documentation and tests that were never run.
- **What it does.** First it checks that the project state file keeps the template shape. Then, if code was changed, it checks three things: the registry is fresh, and if not, it regenerates the registry itself; the project state file and the changelog have been updated; all tests are green. If tests are red, it names the failed tests and prints the path of the full test log. Along the way it warns if more than ten unsorted lessons have piled up. It remembers the result, so a repeated finish without new edits passes instantly.
- **What the human sees.** The chat does not finish its work but completes the documentation or fixes the tests.
- **How to bypass it and who can.** The environment variable `PIPELINE_SKIP_GATE=1`. Only the human sets it.

> **In code.** event `Stop`, script `stop-gate.mjs`. Order: protected files (`protectedWriteHit`) → shape of `docs/STATE.md` (`stateShapeErrors`, budget `STATE_PRINT_BUDGET`) → hash of `git status` over `db/ srv/ app/ test/ _i18n/` against `.claude/.gate-state.json` → `capline check-docs` (`--fix` when stale) → `docs/STATE.md` and `docs/CHANGELOG.md` in `git status` → `npm test` (limit 10 minutes; a red run is saved by `relay()` under `.pipeline/logs/` and its path is always printed) → counter of entries in `docs/LESSONS.md`. Bypass `PIPELINE_SKIP_GATE=1`, loop protection `stop_hook_active`.

#### Check 7 · Note before memory compaction

- **When it fires.** When the chat memory overflows and Claude Code compresses the history into a short retelling.
- **What problem it solves.** After compaction the chat remembers only the retelling.
- **What it does.** Appends to the session log a line with the date, the branch and the number of changed files. It also clears the main chat's record of files read whole, so that after the compaction the read gate lets them be read whole again.
- **What the human sees.** A line in the service log `.pipeline/sessions.log`; it does not get into the repository.
- **How to bypass it and who can.** No bypass needed.

> **In code.** event `PreCompact` (field `trigger`: auto or manual), script `pre-compact.mjs`. A line like `2026-09-24 19:07 UTC session <id>: branch main, changed files 3, compaction manual` in `.pipeline/sessions.log`; the folder is in `.gitignore`. The read gate reset is an entry `{event: "reset", agent}` in `.pipeline/read-ledger-<session>.jsonl`.

#### Check 8 · Brief, read gate and resume gate

- **When it fires.** When a worker starts, before any agent reads a file and before the lead agent sends a message to a worker.
- **What problem it solves.** Without it a worker reads the whole plan and the whole context of the feature, although most of them concern other roles, reads the same file again and again, and a worker woken up for a rework carries its whole earlier history along. Everything an agent has read stays in its context, costs tokens and makes its reasoning worse: on one large feature the results of the workers' reads and commands alone came to about 2.6 million characters.
- **What it does.** At the start it hands the worker a brief: only its steps, the criteria and the context sections for its role and its phase, plus a list of what was left out, with file and size. If an agent opens a whole file it has already read and that has not changed, or a worker with a brief opens the whole plan or the whole context, the first attempt is refused with the reason and the second passes; reading part of a file always passes. A message that would wake up a worker that has already delivered its report is refused: the rework goes to a fresh worker, which gets its brief, the defect list and the path of the previous report. A worker stopped at its turn limit without a report may still be continued.
- **What the human sees.** A refused call with an explanation in the agent's transcript; the briefs in `.pipeline/brief/`; the context figures of a feature with `capline metrics context <feature>`: per worker launch the context at the start and at its peak, the compactions, the size of the tool results by tool, the repeated reads, the size of the brief and the five largest results, and per role the launches, resumes and compactions.
- **How to bypass it and who can.** The read gate is soft: it refuses once, and the retry passes. The resume gate has no bypass, because a rework is always possible as a new worker. Any error inside a gate lets the call through.

> **In code.** event `SubagentStart`, script `subagent-start.mjs` with `briefFor()` and `briefPhase()` in `scripts/lib/feature-brief.mjs`; the brief is returned as `additionalContext` up to `HOOK_OUTPUT_MAX` (10,000 characters), else as a pointer to `.pipeline/brief/<agent-type>-<phase>.md`. Event `PreToolUse`, matcher `Read`, script `read-gate.mjs` (ledger `.pipeline/read-ledger-<session>.jsonl`, `scripts/lib/read-ledger.mjs`, reasons `reread` and `brief`); matcher `SendMessage`, script `resume-gate.mjs` (reason `resume`). Every deny appends a `gate` record to `.pipeline/metrics-<session>.jsonl`. The card is `capline metrics context <feature|#N|session>`; `resumesAfterReport` is pinned at 0 in `test/context-budget.json`, and `capline metrics record` refuses a feature above it. Decision ADR-0031.

#### Check 9 · Turn note

- **When it fires.** After every turn of a worker, once all the calls of that turn are done, and only when the worker is near its turn limit.
- **What problem it solves.** A worker has a fixed number of turns (`maxTurns` in its definition) and cannot count them. In one feature 5 of 25 launches stopped at the limit without a report, although the lead agent had asked for the report "by turn 72". The numbers the worker needs are on disk, not in its memory.
- **What it does.** Turn note: from 6 to 8 turns before the limit, a worker is told each turn how many are left, so it hands back its report in time. The note reads "Turn N of M (K left)", asks the worker to start no new item, to write its state into its document, to stop the processes it started and to hand back; with 3 turns or fewer left it asks for the hand-over in this turn. Before that the hook is silent, and on the lead agent's own thread it does nothing.
- **What the human sees.** The note in the worker's transcript, a `turn-note` line in the metrics log, and in the cost card the column "Turn notes / limit stops" per worker type. A limit stop is a run that reached its limit without a delivered report.
- **How to bypass it and who can.** There is none and none is needed: the note only adds text, and any error inside the hook lets the worker go on.

> **In code.** event `PostToolBatch` (no matcher), script `turn-budget.mjs` with `turnNote()` and `agentMaxTurns()` in `scripts/lib/turn-budget.mjs`; the turn is the count of distinct `requestId` values in the worker's file `<session>/subagents/agent-<id>.jsonl` since its launch or last resume (`runTurns()` in `scripts/lib/transcript-usage.mjs`), plus the batch's own request while its `tool_calls[].tool_use_id` values are not on disk yet; the limit is `maxTurns` of `agents/<role>.md`; reserve `max(6, ceil(0.1 x maxTurns))`. Each note appends `{event: "turn-note", agent, agentType, turn, maxTurns}` to `.pipeline/metrics-<session>.jsonl`. Decision ADR-0032.

### How the worker agents work

The diagram follows one worker from its launch to its report. The lead agent starts the worker, and a hook hands it its brief before it does anything else. While the worker reads, edits and asks the references, every call passes a hook first, and the read gate may refuse a repeated read once. Near its turn limit, a turn note after each turn tells the worker how many turns are left. The worker hands over its report with one last call, the hand-over gate refuses it until the errors are fixed, and after that the worker is never woken up again: further work goes to a fresh worker of the same type.

![Lifecycle of one worker in five columns: the lead agent launches it, the start hook hands the brief, the worker reads and edits through the read gate, file protection, the post-edit check, the reference log and the turn note, hands over its report through the hand-over gate, which saves the report; after the report the resume gate refuses to wake the worker, and a dashed path leads to a fresh worker for the rework](docs/images/worker-lifecycle.svg)

*The life of one worker: launch, brief, work under the hooks, hand-over and what happens after the report.*

#### What a worker knows at the start

At the start a worker knows five things:

- its role: the file that says what this role does and which tools it may use;
- the shared working protocol: the order of actions, the same for all workers;
- the project constitution: what this project is, the ten invariant rules and which command is for which request;
- its memory index: a short list of notes that this role has collected in past tasks;
- its brief: the part of the feature plan and context meant for its role and its phase.

Plus the text of the assignment from the lead agent: the feature name, the path to the feature folder, the plan step numbers, the checkpoint mode, its turn budget and what changed since the plan was approved. For a rework the assignment also holds the defect list and the path of the previous worker's report.

The brief solves a simple problem: the full plan and context of a large feature are long, and most of them concern other roles. A hook assembles the brief automatically at the worker's start from the marked feature documents. It holds the worker's own step rows and the acceptance criteria of its phase and of every phase; for the backend and interface roles also the context sections meant for all readers and for their side; for the interface roles the list of screens file sections to read; and finally a "Not included" list that names every section left out, with its file and size, so that nothing disappears silently. A brief of up to 10,000 characters arrives whole; a longer one is saved to a file and the worker gets its path.

Not every worker gets a brief. The architect, the screen designer and the reviewer read the documents whole, because their job is the whole picture. A worker launched for a rework in a phase where its role has no steps gets the brief of its last own phase. A worker that is continued after a stop gets no new brief: it still has the first one.

> **In code.** the role file `agents/<role>.md`, its body becomes the system prompt; the protocol `skills/project-protocol/SKILL.md`, preloaded by the `skills` field; the constitution `CLAUDE.md`; the memory index `.claude/agent-memory/capline-<role>/MEMORY.md`, Claude Code inserts the first 200 lines or 25 KB. The brief is built by `briefFor()` and `briefPhase()` in `scripts/lib/feature-brief.mjs` (roles with a brief: `BRIEF_ROLES`) and handed by `subagent-start.mjs` on `SubagentStart` as `additionalContext` up to `HOOK_OUTPUT_MAX` (10,000 characters), else as a pointer; the file is always `.pipeline/brief/<agent-type>-<phase>.md`, for example `cap-backend-dev-2.md`; `capline brief <name> <agent-type> <phase>` builds the same brief by hand. The assignment is passed by the `Agent` tool; what it holds is in the "Orchestrator rules" section of the `/capline:feature` script.

Everything the model sees at the moment of work is called the agent context. Every file read takes up space in it and costs tokens, that is billable units of text, and old or repeated material also makes the model's reasoning worse. That is why at the start a worker gets only its brief and the files listed above, and opens the rest only when it needs it.

#### What a worker does not know

A worker does not see the human's chat with the lead agent. If the human said something important in the chat, it must get into the plan or into the assignment. Otherwise the worker will not learn about it.

#### How a worker reads the rest

Next the worker reads on its own, in the order the protocol sets:

1. its brief, whole; a whole feature document only for a section the brief lists as not included. Without a brief (the architect, the screen designer, the reviewer) the plan and the context of the feature whole (`PLAN.md`, `CONTEXT.md`), the screens file `SCREENS.md` only for the interface roles, the `research/` folder only if a plan step names a file;
2. the "Now" and "Open debt" sections of the project state file (`docs/STATE.md`);
3. the registry of existing code (`docs/registry/*.md`) and the model through the CAP reference (`mcp__cds-mcp__search_model`), so as not to write a duplicate;
4. the catalog of approved ways (`docs/architecture/PATTERNS.md`), where every typical task has exactly one way;
5. the SAP reference on the topic of the edit, by the routing table in section 3 of the protocol.

Only then does it edit. File-type rules are loaded automatically at the moment the worker opens a file of that type: the data model has one set of rules, handlers another, tests a third. A file-type rule is a short instruction on how to write files of exactly this type.

> **In code.** `.claude/rules/<type>.md` with the `paths` field in the frontmatter, for example `srv/**/*.js` for handlers or `app/**/webapp/test/**` for UI tests; Claude Code loads the rule when an agent reads a file that matches the glob.

#### When a file read is refused

Two soft refusals keep the reading lean. If an agent opens a whole file it has already read and that has not changed since, the first attempt is refused with the reason: the content is still in its context. If a worker with a brief opens the whole plan or the whole context, the first attempt is refused with the path of its brief. In both cases the repeated attempt passes, so an agent that really needs the file gets it. Reading part of a file always passes. When the main chat's history is compacted, its record of read files starts over, because the earlier content is no longer in its memory.

> **In code.** `read-gate.mjs` on PreToolUse `Read`; the ledger `.pipeline/read-ledger-<session>.jsonl` per agent id, file and content hash (`scripts/lib/read-ledger.mjs`); a `Read` with `offset` or `limit` always passes; a deny appends a `gate` record with the reason `reread` or `brief`; `pre-compact.mjs` writes the `reset` entry.

#### What "reference first" means

Before changing anything in the SAP area, a worker must ask the reference. If the reference contradicts the model's memory, the reference is right. A skipped query is visible: the reference call log records every call, and when the worker hands over its report, the exit control compares the edits with the log and refuses the report if there was no query.

> **In code.** the `MCP_RULES` table in `scripts/lib/mcp-audit.mjs`: `db/**/*.cds` and `srv/**/*.cds` expect `mcp__cds-mcp__search_model` or `search_docs`; `srv/**/*.js` and `test/**/*.js` expect `cds-mcp`; `app/**/annotations/**/*.cds` expects `mcp__fiori-mcp__search_docs`; `app/**/webapp/**/*.js` and `*.xml` expect the UI5 MCP or `fiori-mcp`; `webapp/test/**` accepts the skills `ui5-best-practices-opa5` and `qunit`. A failed call also counts as an attempt.

#### How a worker reports

The report follows a strict form: done; files; what was reused; check results, each as the verdict the command printed and, for a long output, the path of its log, never the last lines; open questions; which business rules changed their behavior; when needed, the section "MCP not used" with the reason why the reference was not used; lessons. The claim "tests pass" without fresh command output is not accepted. The worker hands the report over with one last call; the exit control runs on that call, and the delivered report is saved to a file that a later fresh worker can read.

> **In code.** the report form in section 8 of the protocol: `## Done`, `## Files`, `## Reused`, `## Checks` (command → verdict, log path), `## Open questions`, `## Rules touched`, `## MCP not used`, `## For LESSONS`; handed over with the `SubagentHandback` tool and kept by the PostToolUse hook as `.pipeline/logs/report-<agent-type>-<agent-id>.md`.

#### What happens when a worker runs out of turns

A worker has a turn limit, that is the number of actions after which it must stop. A worker cannot count its own turns, so from 6 to 8 turns before the limit a hook note tells it after each turn how many are left, and it hands back its report in time (check 9, "Turn note"). It writes its document to disk as it works, and if the limit runs out anyway, it stops and names the last completed item. Usually the lead agent then starts a fresh worker of the same type, which picks up from the file on disk. Only when the stopped worker has done more than its file shows yet does the lead agent continue that same worker; this is allowed because the worker has not handed over a report.

> **In code.** `maxTurns` in the role frontmatter: 30 for `ux-designer` and `upstream-watcher`, 60 for `architect`, `cap-backend-dev`, `ui5-freestyle-dev` and `test-backend`, 70 for `reviewer`, 80 for `fiori-app-dev`, `test-ui`, `ui-verifier` and `docs-keeper`; the note comes from `turn-budget.mjs` on `PostToolBatch` with the reserve `max(6, ceil(0.1 x maxTurns))`, that is 6 turns for a limit up to 60, 7 for 70 and 8 for 80; continuation via `SendMessage` with the text "continue from …", which `resume-gate.mjs` lets through only when the worker's transcript holds no delivered `SubagentHandback` report.

#### What a worker never does on its own

A worker does not choose between two ways. If the catalog of ways is silent, it stops and asks a question. After the handover the worker is never woken up again. Only the files it wrote and its saved report remain.

### Documentation files

The model has no memory between sessions and between agents. Everything that must survive a session lives in files of the repository. So the memory of the system is not the model's head but the documents that the agents read at the start and append to at the end of their work.

| File or folder | Which question it answers | Who writes it | Who reads it and when |
|---|---|---|---|
| `CLAUDE.md` | The constitution: what this project is, ten invariable rules, which command for which request. | The human writes the project's part; the block of the pipeline inside the file is written by `capline init` and never edited by hand. | All agents, always, at the start. |
| `.claude/rules/` | How to write files of each type: model, services, handlers, annotations, tests, translations. Attached by the `paths` field in the frontmatter (glob patterns). These are copies of the plugin's rules: a plugin cannot attach rules by itself. | `capline init`; a rule the project changed stays the project's. | The agent at the moment it opens a file of that type. |
| `agents/` in the plugin | Worker roles: who does what, which tools are available. Frontmatter: `tools`, `skills`, `memory`, `model`, `maxTurns`. | Whoever maintains the plugin; a change arrives with a new plugin version. | The worker at the start, as its role. |
| `skills/` in the plugin | Command scripts: `/capline:backlog`, `/capline:feature`, `/capline:spec`, `/capline:review`, `/capline:test-all`, `/capline:run-app`, `/capline:gen-docs`, `/capline:retro`, `/capline:upstream-check` and the common worker protocol. Human-only commands are marked `disable-model-invocation: true`, the protocol `user-invocable: false`. | Whoever maintains the plugin. | The main chat when the command is typed; every worker reads the protocol. |
| `.claude/agent-memory/` | Notes of each role from past tasks, one folder `capline-<role>` per role. | The worker itself. | The same worker at the start: the index right away, topics by link. |
| `.claude/pipeline.json` | The switches of the pipeline for this project: the business areas of the rule numbers, the languages, the test command, the tracker of the backlog, checks switched off, additions to the list of protected files. A project that fits the defaults has no such file. | The human. | The automatic checks and the `capline` command, on every run. |
| `.claude/capline.lock.json` | What `capline init` wrote into the project, with the plugin version and a hash per file: the command updates a file only while it is still as recorded. | `capline init`. | `capline init` on the next run; the checks, to tell an untouched copy from an edit. |
| `docs/STATE.md` | Where we are now: the sections `Now` (Date, Branch, Feature, Phase, Last commit, Next), `Open debt`, `What works`, `Decisions` by the template `templates/STATE.md`; hooks check the shape. | The documentation keeper and the lead agent. | Session start prints it; every worker at the second reading step. |
| `docs/CHANGELOG.md` | What changed and when. | The documentation keeper. | The reviewer and the keeper. |
| `docs/LESSONS.md` | Lessons not yet turned into a rule or a check. | Workers through their reports; the retrospective moves them. | The architect, the reviewer. |
| `docs/architecture/` | How we build: the architecture, the naming and style conventions, the catalog of approved ways, tool versions, how we test. | The human and the architect. | The architect everything; the developers the catalog of ways and the conventions. |
| `docs/registry/` | What already exists in the code: entities, services, handlers, screens, reusable functions. Generator `scripts/gen-registry.mjs`, freshness `scripts/check-docs-fresh.mjs`, staleness marker `.stale`. | Generated by a command, never edited by hand. | All workers before a new function; the reviewer looks for duplicates. |
| `docs/decisions/` | Why it was decided this way: architecture decision records with context, alternatives and consequences. | The architect; the human accepts. | By link from the catalog of ways. |
| GitHub Issues, label `feature` | What is planned and in which order: the request in the human's words, priority `prio:P1..P3`, "Blocked by" dependencies, labels `spec-ready` and `in-progress`. Not in the repository (ADR-0019). | The human through `/capline:backlog` or the issue form; the lead agent sets labels and closes. | Session start prints the queue; `/capline:spec #N` and `/capline:feature #N` take the issue by number. |
| `docs/features/<name>/` | Working documents of one feature while it is in progress: the context `CONTEXT.md`, the plan `PLAN.md`, the screens file `SCREENS.md`, research `research/*.md`, the verification report `VERIFICATION.md`, the review report `REVIEW.md`, the summary `SUMMARY.md`, the folder `screenshots/`. The plan and the context carry marks by phase and by reader, from which the briefs are cut. After completion only `SUMMARY.md` remains, with a link to the full record in the git history. | The architect, the screen designer, the browser verifier, the reviewer, the documentation keeper. | The workers of this feature. |
| `templates/` | Reference templates of files of each type. These are copies of the plugin's templates, and the project may adapt them. | `capline init`; a template the project changed stays the project's. | The worker when creating a new file. |
| `.pipeline/` | The pipeline service files: `mcp-audit-<session>.jsonl` (who edited what and which reference was queried), `metrics-<session>.jsonl` (events for the cost and context figures, including every refusal of a gate), `read-ledger-<session>.jsonl` (which agent read which file whole), `brief/` (the briefs handed to the workers), `logs/` (the full output of long checks and the delivered worker reports), `sessions.log` (compactions), `issues.json` (a cache of the backlog queue for sessions without network). Never enter the repository; cleaned after 14 days, the metrics log after 30. | Hooks. | Worker exit control and the read gate; workers read their brief and, for a rework, the previous report; the retrospective `/capline:retro` and the metrics. |
| `test/prompt-budget.json` in the plugin repository | The size of each prompt, rule and script file of the plugin as a ceiling; growth fails a test of the plugin. | Whoever maintains the plugin, by a decision of a retrospective. | The tests of the plugin. |
| `test/context-budget.json` | The size ceiling of the largest brief per role group (backend, UI, browser verifier, documentation) and the allowed number of resumes after a report, zero. A larger brief fails the document shape check; a resume after a report makes the cost record refuse the feature. | `capline brief <name> --record` at the retrospective; it raises a ceiling, never lowers it. | `check-feature-docs.mjs` at the plan checkpoint; `metrics.mjs record` at the end of a feature. |
| `docs/upstream/UPDATES.md` | What is new in SAP CAP, UI5 and the tools. | The upstream watcher. | Session start prints a pointer line to the latest digest; the watcher and `/capline:upstream-check` read it. |

#### Layers of instructions

The instructions lie in layers, from the general to the specific. The constitution always applies. File-type rules are loaded when a file of that type is opened. Each worker has its own role. A command script switches on when the human types the command.

#### Feature documents

Feature documents are the working documents of one task. They live in the feature folder: the context, the plan, the verification report, the review report, the summary and screenshots. The architect, the screen designer, the browser verifier, the reviewer and the documentation keeper write them, and the workers of this feature read them, each its own part through its brief: the backend roles their steps, criteria and the backend sections of the context, the UI roles the UI sections and the parts of the screens file they need, while the architect, the screen designer and the reviewer read everything. The folder lives while the feature is in progress: after completion the lead agent prunes it to `SUMMARY.md`, and the full record stays in the git history by a link from that file.

#### What is generated automatically

The registry of existing code is generated by a command from the code, so it does not go stale and is not edited by hand. The post-edit check marks it stale, and the final gate requires it to be refreshed.

#### Repository map

Where things live, one line per folder or file. First the project repository.

```
CLAUDE.md                          constitution: the project's own part, then the block of the pipeline that capline init writes
.claude/
  settings.json                    the plugin and its version tag (extraKnownMarketplaces, enabledPlugins), permissions.deny
  pipeline.json                    switches of the pipeline for this project: rule areas, languages, test command, protected paths
  capline.lock.json                what capline init wrote: plugin version and a hash per file
  rules/<type>.md                  12 file-type rules (frontmatter paths: glob), copies written by capline init
  agent-memory/capline-<role>/     role memory: MEMORY.md (index) and topic files
  .gate-state.json                 hash of the last green pass of the final gate (not in git)
  settings.local.json              personal settings: env.PIPELINE_LANG, language of the briefing and chat (not in git)
.github/ISSUE_TEMPLATE/feature.yml issue form for a planned feature: the same structure /capline:backlog creates
.github/workflows/                 CI: fetches the plugin at the same tag, runs capline check-docs and capline wiki audit
.mcp.json                          4 MCP servers: cds-mcp, fiori-mcp, ui5-mcp-server, chrome-devtools
docs/
  STATE.md, CHANGELOG.md, LESSONS.md
  architecture/                    ARCHITECTURE, CONVENTIONS, PATTERNS, STACK, TESTING
  decisions/ADR-*.md               architecture decision records, template templates/adr.md
  registry/*.md                    generated; post-edit sets the .stale marker
  features/<name>/                 only features in progress: CONTEXT, PLAN, SCREENS, research/, VERIFICATION, REVIEW, SUMMARY, screenshots/; finished ones keep SUMMARY.md
  upstream/                        UPDATES.md (digest), versions.json
templates/                         reference templates, copies written by capline init: STATE.md, feature/*, adr.md, entity.cds, service.cds, handler.js, tests
test/*.test.js                     Vitest, the application only: service, $metadata contract, API documentation
test/context-budget.json           brief ceilings per role group; resumes after a report pinned at 0
.pipeline/                         service files (not in git)
  mcp-audit-<session>.jsonl        who edited what and which reference was queried
  metrics-<session>.jsonl          events for the cost and context cards, gate refusals
  read-ledger-<session>.jsonl      whole-file reads per agent, for the read gate
  brief/<agent-type>-<phase>.md    briefs handed at a worker's start
  logs/                            full output of long checks; report-<agent-type>-<agent-id>.md, delivered reports
  sessions.log, issues.json        compaction notes; backlog queue cache
db/  srv/  app/  _i18n/            the application itself: CAP model, service, Fiori Elements, translations
```

Then the plugin: the repository `daiedy/capline`, folder `plugins/capline/`. The tests of the pipeline itself (hooks, document shapes, briefs, backlog, metrics, the ceiling on prompt sizes) lie beside that folder, in `test/`.

```
.claude-plugin/plugin.json         name and version of the plugin
agents/<role>.md                   11 worker roles (frontmatter: tools, skills, memory, model, maxTurns)
skills/<name>/SKILL.md             13 command scripts (including backlog and init) and the common protocol project-protocol
hooks/hooks.json                   hooks: event → matcher → bin/capline-hook <script>
bin/
  capline                          the command line of the pipeline: capline <command>
  capline-hook                     starts one hook script with Node.js
scripts/
  hooks/*.mjs                      14 hook scripts: session-start, user-prompt, subagent-start, protect-files, protect-files-bash, read-gate, resume-gate, handback-gate, post-edit, mcp-audit, subagent-stop, stop-gate, pre-compact, turn-budget
  lib/*.mjs                        shared libraries: hook-utils (relay), protected-paths, file-checks, mcp-audit (MCP_RULES), doc-shapes, registry-sources, backlog (queue, recommendation, briefing), feature-brief (briefs), read-ledger (read gate), handover-checks (exit control)
  init.mjs                         capline init: writes the rules, the templates, the block of CLAUDE.md and the record into a project
  backlog.mjs                      backlog CLI: list, briefing, create, prio, blocked-by, status, close, setup-labels
  feature-brief.mjs                briefs by hand: one brief, --all, --record raises the ceilings in test/context-budget.json
  metrics.mjs                      cost and context cards: session, feature, context, record
  prune-feature.mjs                prunes a finished feature to SUMMARY.md with a permalink to the full record
  i18n/pipeline*.properties        briefing and queue texts per language (en base, ru)
  gen-registry.mjs                 docs/registry generator (capline registry)
  check-docs-fresh.mjs             registry freshness (capline check-docs); check-feature-docs.mjs: shape and marks of PLAN and CONTEXT, brief ceilings
  watch-releases.mjs               release collection for upstream-watcher
rules/<type>.md                    the file-type rules that capline init copies into a project
templates/                         the reference templates that capline init copies into a project
project/                           what else capline init writes: the block of CLAUDE.md, document skeletons, MCP servers
```

### How to give a task

A task is given by a command in the chat. Below are all the commands and what happens after each. The commands appear once the plugin is installed on the machine, which is done one time: the steps are in `docs/architecture/STACK.md`, section "Setup on a new machine". A session that starts without the briefing has no plugin.

- `/capline:backlog` The backlog queue by priority and the "recommended now" line. Without arguments it changes nothing.
- `/capline:backlog <description>` Record a wish as a GitHub issue: checks whether it already exists among the issues and in the code, translates the request into English and puts the original wording into a collapsed block, asks once for the priority P1, P2 or P3 and the blockers, creates the issue and shows its place in the queue. It creates no folder in the repository. Only the human types this command.
- `/capline:backlog #N prio P1`, `/capline:backlog #N blocked-by #M` Change the priority or a dependency of issue N.
- `/capline:feature <description or #N>` The full pipeline from the plan to the documentation, with checkpoints; with an issue number it takes the name and the request from the issue and closes the issue at the end. Only the human types this command.
- `/capline:spec <description or #N>` Only the plan and the context, no code. For an estimate. With an issue number it takes the request from the issue and, after the plan is approved, sets the label `spec-ready`.
- `/capline:add-entity <Name and fields>` A fast path for a simple entity without logic.
- `/capline:review` Review of the current changes.
- `/capline:test-all` All project checks: `npm run lint`, `npm test`, `ui5lint`, `capline check-docs`, `npm run format:check`, a server start, a search for Russian text in the code.
- `/capline:run-app` Start the application. Three modes: `full` brings up the CAP server (`npm run watch`, port 4004) and opens the application from it; `proxy` adds a separate UI server (`npm start` in `app/products`, port 8080) that talks to the CAP server; `mock` opens only the UI on test data (`npm run start-mock`), without a server.
- `/capline:gen-docs` Refresh the registry (`capline registry`) and check the documentation freshness.
- `/capline:retro` The retrospective: what went wrong and where to move the lesson so that it acts by itself.
- `/capline:upstream-check` What is new in SAP CAP, UI5 and the tools.
- `/capline:init` Set the pipeline up in a project, or update the files it wrote there after a new plugin version: the file-type rules, the templates, the block in `CLAUDE.md`. It shows what it would write first. Only the human types this command.

> **In code.** Each command is a folder `skills/<name>/SKILL.md` of the plugin and is typed as `/capline:<name>`. `/capline:backlog`, `/capline:feature`, `/capline:spec`, `/capline:add-entity`, `/capline:review`, `/capline:upgrade-cds`, `/capline:init` are marked `disable-model-invocation: true` and are started only by the human; `/capline:test-all`, `/capline:run-app`, `/capline:gen-docs`, `/capline:retro`, `/capline:upstream-check` can also be started by the lead agent. The `capline` plugin itself and the skills of the `cap-developer` and `ui5` plugins are enabled through `enabledPlugins` in `.claude/settings.json`; the entry `extraKnownMarketplaces` there names the repository and the version tag of `capline`.

#### Three things expected from the human

1. Answer "approved" to the plan. Without this word no code is written.
2. Answer open questions and the returns after two rounds of defects.
3. Decide whether to push the branch to the shared repository.

> **Note.** If the human describes a code change without a command, the lead agent suggests typing `/capline:feature` or `/capline:spec`, or recording the wish for later through `/capline:backlog`, and waits.

> **Warning.** Only the human can switch off the file protection and the final gate. To do so, the environment variables `PIPELINE_ALLOW_PROTECTED=1` and `PIPELINE_SKIP_GATE=1` are set when Claude Code is started. An agent inside the session cannot set them.

### Backlog and briefing

The backlog is the list of what we want to do but have not started yet. Before, there was no such list: the state file held one "what next" line, and the features folder suited only tasks in progress. If plans and finished features with screenshots are stored there too, the folder grows without end, it has no priorities, and a new session does not know what to take up. The decision ADR-0019: planned features live in GitHub Issues, a feature folder exists only while the feature is in progress, and a session opens with a short briefing.

#### A feature's life in three states

| State | Where it lives | Who moves it on |
|---|---|---|
| Planned | Only a GitHub issue with the label `feature`: the request in the human's words, dependencies, questions for the plan. Neither a folder nor a file in the repository. | The command `/capline:backlog <description>` in the chat or the issue form in the browser. |
| In progress | The same issue with the label `spec-ready` after the plan and `in-progress` after the branch starts, plus the folder `docs/features/<name>/` with all feature documents. | `/capline:spec #N` writes the plan, `/capline:feature #N` leads through the phases. |
| Done | The issue is closed, its last comment is the feature summary. Only `SUMMARY.md` remains in the folder, with a link to the full record in the git history: the plan, the review, the verification report, screenshots. | Phase 7 of the `/capline:feature` script: closes the issue and prunes the folder. |

> **In code.** Labels `feature`, `prio:P1`, `prio:P2`, `prio:P3`, `spec-ready`, `in-progress` (created by `capline backlog setup-labels`); the issue form `.github/ISSUE_TEMPLATE/feature.yml` with the fields Request, Original, Blocked by, Scope hints, Questions; closing `capline backlog close N --summary docs/features/<name>/SUMMARY.md`; pruning `capline prune-feature <name>` appends to `SUMMARY.md` the section `## Full record` with a permalink to the folder's last commit. The four features finished before ADR-0019 were pruned the same way.

#### Priorities and "what to do now"

A priority is a label on the issue: `prio:P1` next in the queue, `prio:P2` normal, the default, `prio:P3` later. A dependency is written in the issue body as the line "Blocked by: #N": the feature waits until issue N is closed. The queue builds itself: first by priority, within a priority by age. There is one recommendation. If there is a feature with the label `in-progress`, continue it. Otherwise the first in the queue whose blockers are all closed: without a plan it is `/capline:spec #N`, with the label `spec-ready` it is `/capline:feature #N`. A priority or a blocker can be changed with the mouse in GitHub or with the command `/capline:backlog #N prio P1`, `/capline:backlog #N blocked-by #M`.

The queue as of 29 September 2026: P1 #14 `pipeline-metrics` (per-agent and per-phase time, tokens and cost of the pipeline); P2 #8 `products-subcategories` (subcategories that depend on the category), #9 `products-details-section` (a "Details" section on the product page, after #8), #10 `products-validations` (validations through annotations), #11 `sandbox-flex-connector` (saved filter views keep their filters in the FLP sandbox). The first three features of the backlog, #5 `products-rating-column`, #6 `products-rating-filter` and #7 `products-excel-upload`, are done and closed.

> **In code.** `scripts/lib/backlog.mjs`: `gh issue list --label feature --state all --json …` → `parseIssue`, `buildQueue` (priority, then `createdAt`; `blocked` if the blocker is open), `recommend` (continue → feature → spec → none); cache `.pipeline/issues.json`, timeout 8 seconds, without network the queue comes from the cache with its date; the tests are in the plugin repository.

#### The briefing at session start

The first thing the "Session start" check prints is the briefing in the human's language: which language is selected, what is in progress or what state the branch is in, the queue by priority with the marks "after #N" and "in progress", the "recommended now" line with a ready command, and the number of open debt items. The lead agent repeats the briefing as its first reply. The SAP updates digest was removed from the start: instead there is one pointer line to the digest file.

```
## Briefing
Language: en (PIPELINE_LANG in .claude/settings.local.json, env)
Now: no feature in work, branch main, tree clean, last commit 0485310 Merge branch 'feature/products-excel-upload'.
Queue: P1 #14 pipeline-metrics; P2 #8 products-subcategories, #9 products-details-section (after #8), #10 products-validations, #11 sandbox-flex-connector
Recommended now: /capline:spec #14 (P1, unblocked, no plan yet).
Open debt: 13 item(s), docs/STATE.md.
```

> **In code.** `scripts/hooks/session-start.mjs` calls `collectBriefing` and `renderBriefing` from `scripts/lib/backlog.mjs`; `capline backlog briefing` and `/capline:backlog` without arguments print the same. If GitHub is unavailable: the line "queue from cache dated …" or "GitHub unavailable and no cache".

#### Language of the briefing and the chat

The human chooses the language, separately on each machine: the setting `PIPELINE_LANG` in the personal Claude Code settings file, which does not enter the repository. The scripts print the briefing and the queue in that language, the lead agent sees the value in the first line of the briefing and replies in it. If the setting is not set, the scripts write in English, and the chat goes in the human's language. Everything that is stored stays in English: issue bodies, documents, code; the original wording of the request in Russian lies in the issue in the collapsed "Original" block.

```
.claude/settings.local.json
{ "env": { "PIPELINE_LANG": "ru" } }
```

> **In code.** `pickLang`: the environment variable `PIPELINE_LANG`, otherwise `env.PIPELINE_LANG` from `.claude/settings.local.json`, otherwise `en`; texts in `scripts/i18n/pipeline.properties` and `pipeline_ru.properties` (Russian is allowed only in the bundles, invariant 10); the reply language rule is in CLAUDE.md and in the `/capline:spec`, `/capline:feature`, `/capline:backlog` scripts.

### Glossary

- **Plugin.** A package of roles, command scripts, checks and a command line that Claude Code loads into a session; the pipeline is the plugin `capline`, and a project switches it on. In code: plugin, the repository `daiedy/capline`, enabled by `enabledPlugins` in `.claude/settings.json`, installed with `claude plugin install capline@capline --scope project`.
- **Worker agent, subagent.** An agent with one role and a clean memory, which the lead agent starts for a specific step of the work. In code: subagent, the file `agents/<role>.md`, started with the `Agent` tool.
- **Lead agent, orchestrator.** The main Claude Code chat, which leads the task through the phases and calls the workers. In code: the main session and the script `skills/feature/SKILL.md`.
- **Hook, automatic check.** A program that Claude Code itself runs at a certain moment: it hints, forbids, or does not release the agent. In code: hook, the file `hooks/hooks.json` of the plugin, the scripts `scripts/hooks/*.mjs`.
- **SAP reference, MCP server.** An external service with live SAP documentation, which the agent queries before an edit. In code: an entry in `.mcp.json`, the tools `mcp__<server>__<tool>`.
- **Checkpoint, phase gate.** A pause between phases where the pipeline waits for the human's decision or for green checks. In code: gate in the `/capline:feature` script; the checks `npm run lint`, `npm test`, `ui5lint`, `check-feature-docs.mjs`, `check-docs-fresh.mjs`.
- **Command script, skill.** A pre-written instruction that the main chat executes on a slash command. In code: skill, `skills/<name>/SKILL.md`.
- **File-type rule.** An instruction on how to write files of one type; loaded when the agent opens such a file. In code: rule, `.claude/rules/<type>.md` with the `paths` field.
- **Registry of existing code.** An automatically assembled list of what already exists in the code; never edited by hand. In code: `docs/registry/*.md`, the generator `scripts/gen-registry.mjs`.
- **Architecture decision record, ADR.** A document on why it was decided this way: context, alternatives, consequences. In code: `docs/decisions/ADR-NNNN-*.md`, the template `templates/adr.md`.
- **Catalog of approved ways, PATTERNS.** A document where exactly one way to solve each typical task is written down. In code: `docs/architecture/PATTERNS.md`.
- **Agent context.** Everything the model sees while it works; every file in it costs tokens. In code: what the hooks add through `additionalContext`, plus the files read; the length of the work is limited by `maxTurns`; measured by `capline metrics context`.
- **Brief, role brief.** The part of the feature plan and context that one worker needs for its role and phase, handed automatically at its start, with a list of what was left out; not to be confused with the briefing at session start. In code: `.pipeline/brief/<agent-type>-<phase>.md`, built by `scripts/lib/feature-brief.mjs`, handed by `subagent-start.mjs`.
- **Read gate.** A soft check that refuses once a repeated whole read of an unchanged file, or a whole read of the plan or the context by a worker that has a brief; the second attempt passes. In code: `read-gate.mjs` on PreToolUse `Read`.
- **Hand-over gate, exit control.** The checks that run when a worker hands over its report: linter errors, files written around the checks, protected files, a missing reference query. It refuses the report until the worker fixes them, at most three times. In code: `handback-gate.mjs` on PreToolUse `SubagentHandback`, `scripts/lib/handover-checks.mjs`.
- **Turn note.** A hint a worker gets after each turn when it is within a few turns of its turn limit: which turn it is on and how many are left. In code: `turn-budget.mjs` on PostToolBatch.
- **Resume gate.** A check that stops the lead agent from waking up a worker that has already handed over its report; the rework goes to a fresh worker of the same type. In code: `resume-gate.mjs` on PreToolUse `SendMessage`.
- **Feature.** One task that goes through the pipeline from the request to finished code and documentation. In code: a GitHub issue, the branch `feature/<name>`, the folder `docs/features/<name>/` while the feature is in progress.
- **Backlog.** The list of planned features with priorities and dependencies; lives in GitHub Issues, not in the repository. In code: issues with the label `feature`, `prio:P1..P3`, the "Blocked by" line; `scripts/backlog.mjs`, ADR-0019.
- **Briefing.** A short summary at the start of a session: what is in progress, the backlog queue, what to do now, how much debt; not the same as a worker's brief. In code: `renderBriefing` in `scripts/lib/backlog.mjs`, printed by `session-start.mjs`.
- **Pipeline language, PIPELINE_LANG.** A personal setting for the language in which the human receives the briefing, the queue and the chat replies. In code: `env.PIPELINE_LANG` in `.claude/settings.local.json`, the texts `scripts/i18n/pipeline*.properties`.
