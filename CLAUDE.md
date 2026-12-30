# CLAUDE.md

Constitution of the Test_CAP project. The first part is the project's own. The block between the `capline` markers is written by `capline init` and holds the invariants, the documentation map, the commands and the skills of the pipeline; it is never edited by hand.

## What this is

Product Catalog: SAP CAP (Node.js 22, `@sap/cds` 10, OData V4, SQLite in-memory in development) plus Fiori Elements V4 (List Report + Object Page). Main entity `my.catalog.Products`, service `CatalogService` at `/odata/v4/catalog`; every name is in `docs/registry/`.

The project is the first user of the `capline` plugin: the agentic pipeline grew here and moved into the plugin repository `daiedy/capline` (issue #65, CHANGELOG 2026-12-30). The agents, the skills, the hooks and the pipeline commands are the plugin's; this repository keeps the application, its tests and the documents the pipeline maintains. The history of the pipeline is in `docs/ai-pipeline-plan.md` and the ADRs up to ADR-0033.

## The plugin in this project

| What | Where |
|---|---|
| Marketplace and plugin, pinned to a tag | `.claude/settings.json`: `extraKnownMarketplaces.capline` (`ref`), `enabledPlugins` |
| Switches of the pipeline for this project | `.claude/pipeline.json` |
| Files `capline init` wrote, with their hashes | `.claude/capline.lock.json` |
| Path rules and reference files, copies the command owns | `.claude/rules/`, `templates/` |
| Memory of the role agents | `.claude/agent-memory/capline-<role>/` |
| The same tag in CI | `CAPLINE_REF` in `.github/workflows/*.yml` |

A new plugin version: raise the tag in `.claude/settings.json` and in the workflows, run `capline init`, review the diff. Outside Claude Code the command is called by path, `node <checkout of daiedy/capline>/plugins/capline/bin/capline <command>`. Setup on a new machine: `docs/architecture/STACK.md`.

## Project specifics the block leaves open

- **Annotation layers** (invariant 5): semantics in `srv/annotations/<Entity>.cds`; presentation in `app/<app>/annotations/<Entity>.cds`.
- **Languages** (invariants 7 and 10): `en` and `ru` in the same change. Russian lives only in i18n `ru` bundles, `.texts.csv`, asserted test values and rendered UI quoted as evidence in `VERIFICATION.md`. Chat replies, the session briefing and the `/capline:backlog` output follow `PIPELINE_LANG` (`env` in `.claude/settings.local.json`).
- **Backlog** (invariant 2): GitHub Issues with the `feature` label (ADR-0019); a wish is never a folder.
- **Tests**: `npm test` runs the application's tests only (`test/`, five files). The tests of the pipeline run in the plugin repository.
- **More documents**: pipeline cost per feature in `docs/metrics/history.jsonl` and SUMMARY.md "Cost" (definitions in `docs/metrics/definitions.md`, `docs/metrics/data-flow.md`); upstream digests in `docs/upstream/UPDATES.md`; a finished feature keeps `SUMMARY.md` with a permalink.
- **MCP pins** in `.mcp.json`: `cds-mcp` 0.0.5, `fiori-mcp` 1.12.2, `chrome-devtools` 1.8.0, `ui5-mcp-server` 0.3.2. The `ui5` plugin stays for its skills; its bundled server `plugin:ui5:ui5-mcp-server` is toggled off in `/mcp` on each machine.

## Style in two lines

CDS: PascalCase plural entities, camelCase elements, `cuid, managed`, lengths on strings, CodeList instead of enum. JS: ESM, `extends cds.ApplicationService`, `cds.log`, `req.reject(code, 'KEY')`, `cds.ql`, Prettier. UI: XML only, `sap.ui.define`, no global `sap.*`, JavaScript, Fiori Elements by default, manifest only via Fiori MCP.

## Commands of the application

```bash
npm run watch                    # CAP on :4004, UI http://localhost:4004/products/webapp/test/flpSandbox.html
npm test                         # Vitest + @cap-js/cds-test, $metadata snapshot in test/__snapshots__
npm run lint                     # cds lint
npm run lint:js                  # ESLint with the JSDoc gate
cd app/products && npm start     # UI5 dev server with proxy to :4004
cd app/products && npm run start-mock   # UI without backend (sap-fe-mockserver)
cd app/products && npm run lint  # ui5lint
cds compile '*' --to edmx-v4 -s CatalogService -l en > app/products/webapp/localService/metadata.xml   # snapshot after a model change
```

PATH in GUI sessions may lack Node: `export PATH="/opt/homebrew/opt/node@22/bin:$PATH"`.

## Do not do without an explicit user request, in addition to the block

- Edit `docs/ai-pipeline-plan.md` (protected through `.claude/pipeline.json`).
- Change the keyboard hack in `app/products/webapp/Component.js`.
- `cds add sample`; TypeScript in the UI (ADR-0005).
- Raise the plugin tag. Dependency bumps go through `/capline:upstream-check` and `/capline:upgrade-cds` with a user decision.
- Bypass a gate: `PIPELINE_SKIP_GATE=1` and `PIPELINE_ALLOW_PROTECTED=1` are set only by the user, in the environment of the session.

## Known debt

See `docs/STATE.md`, section "Open debt". Key items today: legacy FLP sandbox bootstrap (`createRenderer`, New Sandbox migration via the `modernize-flp-sandbox` skill), deployment not configured.

<!-- capline:start -->
## Pipeline: capline

This project is built with the capline pipeline for SAP CAP and Fiori. The block is short by design: invariants and pointers. Details live in `docs/`, per-file-type rules in `.claude/rules/` (loaded automatically), workflows in the skills of the `capline` plugin. `capline init` wrote this block and rewrites it on an update; the project's own instructions go outside it.

### Documentation map

| Question | File |
|---|---|
| Where we are, open debt | `docs/STATE.md` |
| How it is built and why | `docs/architecture/ARCHITECTURE.md` |
| How to name things, where things live, style | `docs/architecture/CONVENTIONS.md` |
| The single way to solve a typical task | `docs/architecture/PATTERNS.md` |
| Versions and tools | `docs/architecture/STACK.md` |
| How to test | `docs/architecture/TESTING.md` |
| What already exists in the code, and the names of the services and applications (generated) | `docs/registry/*.md` |
| Business rules in plain language | `docs/wiki/`, `capline wiki for-path <file>` |
| Why it was decided this way | `docs/decisions/ADR-*.md` |
| What is planned and in which order | the backlog, `/capline:backlog` |
| Feature specifications (while in work; `SUMMARY.md` after) | `docs/features/<name>/` |
| Lessons learned, typical mistakes | `docs/LESSONS.md` |
| What changed | `docs/CHANGELOG.md` |
| Reference files for new code and for the feature documents | `templates/` |
| The switches of the pipeline for this project | `.claude/pipeline.json` |

### Invariants

1. **MCP-first.** Before creating or changing any SAP artifact, query the relevant MCP server. If MCP contradicts your knowledge, MCP is right. The routing table is section 3 of the `project-protocol` skill, which every subagent preloads. Version questions are not MCP: `cds version`, `npm view`.
2. **Specification before code.** A wish enters the backlog through `/capline:backlog`. A code change starts with `docs/features/<name>/PLAN.md` approved by the user. Orchestrator: `/capline:feature`, plan only: `/capline:spec`.
3. **Registry before implementation.** Before a new function, handler, fragment, type: `docs/registry/` and `search_model`. A duplicate of something existing is a blocking review error.
4. **One task, one way.** The way is taken from `PATTERNS.md`. No row means an ADR is needed, not a second way.
5. **Annotation layers.** Semantics (`@title`, `@mandatory`, `@assert.*`, `@readonly`) and presentation (`@UI.*`, `@Common.ValueList`, `@Common.Text`) live where `CONVENTIONS.md` puts them; no annotations in `db/`.
6. **Declarative before imperative.** A handler is written when an annotation is not enough.
7. **Texts through i18n.** Every language of the project in the same change. No user-facing strings in code.
8. **Gates, not trust.** Hooks run linters after edits, and tests and the documentation check before finishing. "Tests pass" without fresh output is not accepted. A gate is switched off only in `.claude/pipeline.json`, by the user.
9. **Documentation in the same change.** `capline registry`, a line in `docs/CHANGELOG.md`, an up-to-date `docs/STATE.md` in its template shape.
10. **English in the files the pipeline reads.** Code comments, commit messages, `docs/`, feature specs, ADRs and agent reports. Chat replies and the session briefing follow `PIPELINE_LANG`, unset: the user's language.

### Commands

```bash
capline registry                 # regenerate docs/registry, the API documents and the wiki indexes
capline check-docs               # are the generated documents fresh
capline wiki for-path <file>     # the business rules to read before editing a file
capline wiki audit               # stale rule pages, fields and messages without a rule page
capline backlog list             # the backlog queue
capline metrics feature <name>   # cost, time and rework of a feature
capline init                     # write or update the pipeline files of this project
```

The project's own commands (start, test, lint) are the scripts of its `package.json`.

### Which skill for which request

The main agent does not write code itself. Map the request to a skill first; skills delegate to the role agents of the plugin. Skills marked "user" run only when the user types the command: when a request needs one, say so and wait instead of starting the work.

| User asks for | Skill | Who starts it |
|---|---|---|
| Record a wish, see the queue, change a priority or a blocker | `/capline:backlog` | user |
| A new feature, screen, action, model change | `/capline:feature <description or #N>` | user |
| Only a plan or estimate | `/capline:spec <description or #N>` | user |
| A simple new entity without logic | `/capline:add-entity <Name and fields>` | user |
| Code review of current changes | `/capline:review` | user |
| "Is everything green", before a commit | `/capline:test-all` | user or Claude |
| Run or show the app | `/capline:run-app [full\|proxy\|mock]` | user or Claude |
| Registry or docs stale, after code changes | `/capline:gen-docs` | user or Claude |
| What is new upstream | `/capline:upstream-check` | user, Claude or schedule |
| Something broke after a dependency bump | `/capline:debug-after-upgrade` | user or Claude |
| Major CAP upgrade | `/capline:upgrade-cds <major>` | user |
| End of a session, what to improve | `/capline:retro` | user or Claude |
| Set the pipeline up in the project, or update its files | `/capline:init` | user |
| A question about the code or the project | no skill: read `docs/STATE.md`, `docs/registry/`, `docs/architecture/` | Claude |

Direct delegation without a skill is allowed only for read-only work: `architect` to research a question, `reviewer` to review, `ui-verifier` to check the running app. Writing to `db/`, `srv/`, `app/`, `test/` always goes through `/capline:feature` or `/capline:add-entity`.

### Do not do without an explicit user request

- Edit `.claude/**`, `.mcp.json`, lock files, deployment descriptors (`mta.yaml`, `xs-security.json`, `ui5-deploy.yaml`), `docs/registry/**`.
- Bump versions of `@sap/cds`, `@sap/cds-dk` or the MCP servers.
- Create a Fiori application or `manifest.json` by hand.
- Commit and push. Commits are made by the `/capline:feature` orchestrator per phase or by the user.
- Create, edit or close backlog items outside `/capline:backlog`, `/capline:spec` and `/capline:feature`.
<!-- capline:end -->
