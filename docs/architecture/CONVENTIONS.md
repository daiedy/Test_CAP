# Code and file conventions

The single source of rules about how files in this repository look. Path rules in `.claude/rules/` refer here and must not contradict this document. A deviation is allowed only through a new ADR in `docs/decisions/`.

## 1. Languages

| What | Language |
|---|---|
| Identifiers in CDS, JS, XML, i18n keys | English |
| Comments in code, commit messages | English |
| Documentation in `docs/`, CLAUDE.md, rules, skills and agents | English |
| GitHub issue bodies, comments posted by the pipeline | English (the original wording may sit in a collapsed `Original` block) |
| Chat replies, session briefing, `/capline:backlog` output | `PIPELINE_LANG` from `.claude/settings.local.json` `env` (texts in the plugin); unset: the user's language (ADR-0019) |
| Texts for the user | only through i18n: `en` by default, `ru` translation |

## 2. Repository structure

```
db/schema.cds                     domain model, namespace my.catalog
db/common.cds                     shared project types and aspects (created when first needed)
db/data/<namespace>-<Entity>.csv  test data, generated with `cds add data --records N`
srv/<name>-service.cds            service: projections, actions, functions, @requires/@restrict
srv/<name>-service.js             handlers of the same service, class extends cds.ApplicationService
srv/annotations/<Entity>.cds      semantic annotations of the entity: @title, @mandatory, @assert.*, @readonly
srv/lib/<topic>.js                reusable logic without dependency on req/res
_i18n/i18n.properties             backend texts (labels), _i18n/i18n_ru.properties translation
_i18n/messages.properties         req.reject error messages, _i18n/messages_ru.properties
app/<app>/annotations.cds         entry point of the application UI annotations, only `using from`
app/<app>/annotations/<Entity>.cds  UI annotations: @UI.*, @Common.ValueList, @Common.Text
app/<app>/webapp/manifest.json    only through Fiori MCP or Fiori tools
app/<app>/webapp/ext/controller/<Page>Ext.js   FE controller extensions, no .controller. in the name
app/<app>/webapp/ext/fragment/<Name>.fragment.xml
app/<app>/webapp/ext/fragment/<Name>.js       named pure functions the fragment's core:require binds to
app/<app>/webapp/ext/fragment/<Name>Rules.js  sibling module of a section that edits data: pure row rules, re-exported by <Name>.js for QUnit (example DetailsRules.js)
app/<app>/webapp/model/formatter.js
app/<app>/webapp/i18n/i18n.properties, i18n_ru.properties
app/<app>/webapp/test/            testsuite.qunit.*, unit/, integration/ (OPA5)
app/<app>/webapp/localService/    metadata.xml (snapshot), mockdata/<EntitySet>.json (array)
test/<service>.test.js            backend tests on @cap-js/cds-test and Vitest
test/__snapshots__/               $metadata snapshots
templates/                        reference files of every type, written by `capline init`
.claude/                          pipeline.json (switches), rules/ (path rules from `capline init`), agent-memory/, settings.json (the plugin, pinned)
scripts/                          project scripts only (build-plan-page.py); the pipeline scripts are in the capline plugin
docs/                             documentation, see ARCHITECTURE.md
docs/api/                         generated OpenAPI document of the service (`CatalogService.openapi3.json`), never edited by hand
docs/wiki/                        business rules and decisions in plain language (ADR-0030): rules/, domain/, how-to/, decisions/, generated indexes and api/; mirrored to the GitHub Wiki
```

Annotation split rule: everything that describes the meaning of data and validation (labels, mandatory, assert, readonly) lives in `srv/annotations/`. `@requires` and `@restrict` are service annotations and live inline in `srv/<name>-service.cds` next to the projection they govern (ADR-0013), not in `srv/annotations/`. Everything that describes presentation (LineItem, Facets, FieldGroups, HeaderInfo, SelectionFields, ValueList, Text) lives in `app/<app>/annotations/`. Service files and `db/schema.cds` contain no UI annotations.

A read-only permission singleton (e.g. `CatalogService.Permissions`, ADR-0013) is service API and lives in `srv/<name>-service.cds` next to the projections it signals for; the `UI.*Hidden` annotations that consume it live in `app/<app>/annotations/<Entity>.cds`, the same split as any other presentation annotation.

## 3. CDS

- Indent 2 spaces, one element per line, annotations aligned by `@`.
- `namespace my.catalog;` in `db/schema.cds`. New domain modules get a sub-namespace `my.catalog.<module>` in a separate file `db/<module>.cds`.
- Entities: PascalCase, plural (`Products`, `Categories`). Types and aspects: PascalCase singular. Elements: camelCase.
- Key: `cuid` (`key ID : UUID`). Composite keys only for text and code tables.
- Audit: the `managed` aspect. Time intervals: `temporal`.
- Associations: `Association to Target` with a singular name (`category`), the foreign key is automatically `category_ID`. Compositions: `Composition of many Items` with a plural name.
- User-facing code lists: an entity based on `sap.common.CodeList` with key `code`, not `enum`. `enum` only for internal statuses the user does not edit.
- Money: `Decimal(15, 2)` plus `currency : Currency` and `@Measures.ISOCurrency: currency_code` in the annotations.
- Strings always with a length: `String(100)`. Localizable texts: `localized String(255)`.
- Every element has `@title: '{i18n>Entity.element}'` in `srv/annotations/<Entity>.cds`, not in the schema.
- A description is a doc comment (`/** ... */`), one English sentence for the API consumer, never `@description`, `@Core.Description` or `@Core.LongDescription` (ADR-0029). A projection and its elements: in `srv/annotations/<Entity>.cds`, above `annotate <Service>.<Entity> with {` and above each element next to its `@title`. The service, an action and its parameters, a service-level type and its elements, a singleton: at their definition in `srv/<name>-service.cds`. A `db/` entity may carry a developer-note doc comment, its elements none. A developer note in `srv/*.cds` that is not an API description is a `//` comment.
- The service header carries `@protocol: 'odata-v4'`, `@title` and `@Core.SchemaVersion` (the same value as `package.json` `version`, bumped together).
- Service: `service CatalogService @(path: '/catalog')` is not set, the default path is `/odata/v4/<service>`. One projection per entity; expose only the needed fields via `excluding` or an explicit list.
- No `cds add sample`. Data only via `cds add data --records <N>` followed by editing the values.

## 4. Backend JavaScript

- ESM (`"type": "module"` in package.json). Import: `import cds from '@sap/cds'`.
- Handlers in a class: `export default class CatalogService extends cds.ApplicationService { async init() { ...; return super.init() } }`.
- Order in `init()`: `before` validations, then `on` actions, then `after` side effects. One handler per event and entity.
- Errors: `req.reject(400, 'PRODUCT_STOCK_NEGATIVE', [args])` for a single error; when a handler collects several messages into one response, use the object form `req.error({ status, code: 'KEY', args })` per message instead (cds 10 leaves the status in `details[].code` for the positional form once more than one message is collected, PATTERNS "Business logic error"). The message key is in `_i18n/messages.properties`. No strings in code.
- Logging: `const LOG = cds.log('catalog')` at module level. `console.*` is forbidden.
- Database queries through `cds.ql` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`), no raw SQL and no manual transactions.
- Shared code in `srv/lib/<topic>.js` with named exports and JSDoc on every exported function. "JSDoc on every exported function" is defined by the `eslint-plugin-jsdoc` rule set in the root `eslint.config.mjs` (`srv/**/*.js`): `require-jsdoc` with `publicOnly: true` (also exported classes and methods), `require-param`, `require-returns` and their descriptions, `check-param-names`, all errors; `npm run lint:js` runs it (ADR-0029).
- Formatting: Prettier, config `.prettierrc` in the root. Style: 2 spaces, single quotes, semicolons, width 100.

## 5. UI

- Fiori Elements V4 by default. Freestyle UI5 only when a screen cannot be expressed with floorplans; the decision is recorded in the feature specification.
- A new application is created only through Fiori MCP `generate_fiori_app_cap`. `manifest.json` edits only through `list_functionality` → `execute_functionality`; a manual edit is allowed only when no suitable function exists, and `run_manifest_validation` is mandatory afterwards.
- JavaScript, not TypeScript (ADR-0005). Revisit with the first freestyle UI5 application.
- XML views only. Modules via `sap.ui.define`, no global access (`sap.ui.getCore()`, `jQuery.sap.*` are forbidden). Asynchronous loading.
- FE controller extension: file `ext/controller/<Page>Ext.js`, without the `.controller.` infix, otherwise the module does not load.
- Formatters in `model/formatter.js`, wired in XML via `core:require`.
- JSDoc on every function of `webapp/ext/**` (the rule set of `app/products/eslint.config.mjs`, `npm run lint:js` in `app/products`); `Component.js` and tests are out of scope.
- All texts through `i18n`. Keys: `<page>.<element>.<property>` for the UI, `<Entity>.<element>` for model labels.
- `ui5lint` without errors for every changed file. Known debt (CSP inline scripts in the test html files) is recorded in `docs/STATE.md`.
- Recorded exception: the keyboard handler for the Explore button in `app/products/webapp/Component.js` (a `setTimeout` and an internal ushell id) stays by the author's decision. Nobody touches it without an explicit request; the operational rule is in `.claude/rules/ui5-webapp.md`.
- UI5 version in manifest `minUI5Version` 1.136.0; the CDN uses the current version without pinning (ADR-0006).

## 6. Tests

- Backend: `test/<service>.test.js`, Vitest, `const { GET, POST, expect, defaults } = cds.test(import.meta.dirname + '/..')` as the first line after the cds import. One `describe` per entity or action. Test data from `db/data`.
- Contract snapshot: `test/metadata.test.js` compares `cds compile '*' --to edmx-v4 -s CatalogService -l en` with the snapshot. Changed deliberately via `vitest -u` with a CHANGELOG entry.
- UI: QUnit for formatters and extensions in `webapp/test/unit/`, OPA5 journeys in `webapp/test/integration/`, Test Starter is mandatory.
- The test name describes behavior: `rejects negative stock`, not `test1`.

## 7. Git

- Branch `feature/<kebab-name>`, one feature. Commits in conventional commits style: `feat(srv): add Categories code list`. Scopes: `db`, `srv`, `app`, `test`, `docs`, `pipeline`, `deps`.
- One commit per phase of the feature workflow. No `git add -A` over the project; only the files of the phase. Exception: `.claude/agent-memory/**` (shared agent memory, versioned on purpose) is committed together with the phase in which the agent wrote it.
- Not committed: `node_modules/`, `gen/`, `dist/`, `*.sqlite*`, `.claude/settings.local.json`, `.env`.

## 8. Documentation

- Every code change is accompanied by: an updated registry (`capline registry`), an entry in `docs/CHANGELOG.md`, an up-to-date `docs/STATE.md`.
- A new pattern or a deviation from an existing one: an ADR by the template `docs/decisions/ADR-0000-template.md`.
- Generated API documentation: `docs/api/CatalogService.openapi3.json` and `docs/registry/JSDOC.md` come from `capline registry` (`capline api-docs` writes the OpenAPI file alone); never edited by hand (ADR-0029).
- Business rules and decisions: pages in `docs/wiki/` (ADR-0030). The page shape, the rule id `BR-<AREA>-NNN`, the file name from the title, relative Markdown links, an append-only History and the generated files that are never edited are in `.claude/rules/docs-wiki.md`; a changed rule updates its page in the same change.
- Feature documents carry markers so each agent gets its slice (ADR-0031): every `PLAN.md` criterion sits under `### Phase <N>: <label>` or `### Every phase` and a Steps `Phase` cell starts with `<N>: `; a `CONTEXT.md` section is for every reader or split into `### <All|Backend|UI>: <title>` subsections. `capline check-feature <name>` and the PostToolUse hook check the shape; a new section in a brief-included part counts against the ceiling in `test/context-budget.json`.
- A script or hook that relays output (lint, tests, checks) prints it whole when it fits `HOOK_OUTPUT_MAX`, else a summary by structure plus the path of a log under `.pipeline/logs/` that holds it all (`relay()` of the plugin); a report cites the verdict and the log path, not the last lines.
- A lesson learned (an agent mistake or non-obvious framework behavior): an entry in `docs/LESSONS.md` with a date and a link to the source.
