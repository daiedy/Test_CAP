# Testing strategy

## Levels

| Level | Tool | Where | When it runs |
|---|---|---|---|
| Static | `cds lint`, ESLint for JavaScript (root `npm run lint:js`, incl. JSDoc; `app/products` `npm run lint:js`), `ui5lint`, `prettier --check` | root, `app/products` | PostToolUse hook on every changed file, SubagentStop (errors block), CI, `/capline:test-all` |
| Generated docs freshness | `capline check-docs` (registry hash, OpenAPI stamp), `test/api-docs.test.js` (byte comparison of `docs/api/CatalogService.openapi3.json` with a fresh compile, Swagger UI in development) | the plugin, `test/` | Stop hook, `npm test`, CI step "Registry freshness" |
| Wiki | `capline wiki audit` (ids, `messages` and `elements` joins, links, stamps; must print `wiki audit: clean`), `wikiStatus` in `capline check-docs`; the generator, the lookup CLI and the export are tested in the plugin repository | `docs/wiki/`, the plugin | `/capline:feature` phase 6 gate, `/capline:test-all`, CI step "Wiki audit" |
| The pipeline itself (hooks, gates, briefs, generators, commands) | Vitest in the plugin repository `daiedy/capline` (`npm test` there, against a pinned checkout of this project); nothing of it runs in this project's `npm test` | plugin repository | CI of the plugin |
| OData contract | Vitest snapshot of `cds compile '*' --to edmx-v4 -s CatalogService -l en` | `test/metadata.test.js` | `npm test`, Stop hook, CI |
| Service | `@cap-js/cds-test` + Vitest, SQLite in-memory | `test/<service>.test.js` | `npm test`, Stop hook, CI |
| UI unit | QUnit | `app/products/webapp/test/unit/` | `ui5-test-runner`, CI (phase 3) |
| UI scenarios | OPA5 journeys on `sap.fe.test`, run with `npm run test:ui` in `app/products` while `npx cds serve --in-memory --port 4004` runs in the root | `app/products/webapp/test/integration/` | `ui5-test-runner`, CI (phase 3) |
| End-to-end | wdi5 against `cds watch` | `app/products/webapp/test/e2e/` | on schedule and before a release (phase 3) |

## Rules

1. Every change in `db/` or `srv/` is accompanied by a service test or an update of an existing one. Every contract change is recorded by updating the snapshot with `npx vitest -u` and a line in `docs/CHANGELOG.md`.
2. Tests use data from `db/data/*.csv`. A test does not create data it can take from CSV.
3. `cds.test()` is called first, before any imports of cds submodules. The project folder is passed explicitly: `cds.test(import.meta.dirname + '/..')`.
4. Behavior is checked, not the full response: `expect(data.value).to.containSubset([...])` instead of `deep.equal` of the whole response.
5. Authorization: `defaults.auth = { username: 'alice' }` in every test file **that starts a server with `cds.test`** (including the contract test in `test/metadata.test.js`, because `@requires` on a service also protects `$metadata`) - a file that only spawns a script (e.g. `test/hooks-protect-bash.test.js`) needs no auth. Anonymous requests use `{ auth: null }` and assert `status` 401 (a **numeric** `code`); denied roles use `rejectedWith(/403/)` and assert `code: '403'` (a **string**); the access-denied test is a separate `it`. Mock users without a `password` accept any password, and `"*": true` authenticates an unknown user name without roles (403 on a `@restrict`ed entity, not 401).
6. A test does not count as done until it has been run: the agent attaches the `npm test` output to the report.
7. Claiming "tests pass" without a fresh run is forbidden by the protocol.

## Commands

```bash
npm test                  # all backend tests, quiet output
npm run test:watch        # during development
npm run test:coverage     # v8 coverage in coverage/
npm run lint              # cds lint
npm run lint:js           # ESLint for JavaScript, incl. JSDoc
cd app/products && npm run lint   # ui5lint
cd app/products && npm run lint:js   # ESLint for the app, incl. JSDoc of ext/
```

## Tests of the pipeline

Since the switch to the `capline` plugin (CHANGELOG 2026-12-30) the hooks, the gates, the generators and the commands are tested in the plugin repository, not here: the hook lint gates of ADR-0029 amendments D-F, the context-hygiene hooks of ADR-0031, the turn budget of ADR-0032, the wiki tooling, the metrics and the backlog. `test/` of this project holds the application's tests only: `catalog-service`, `metadata`, `products-import`, `api-docs` (model descriptions, the committed OpenAPI document against a fresh export, Swagger UI, the JSDoc gate of the ESLint configs) and `lockfile`. A defect of a gate is reported to the plugin repository; this project pins the plugin version in `.claude/settings.json`.

## cds 10 specifics

- Decimal and Int64 from SQLite arrive as strings: `expect(product.price).to.equal('1299.99')`.
- A value beyond a Decimal's declared precision fails together with `@assert.range`: the 400 reads `Multiple errors occurred` and carries no top-level `code`. A range test proves `ASSERT_RANGE` only with a value the precision holds (`Products.price` is `Decimal(15, 2)`, so `100000000.00` gives one `ASSERT_RANGE`; on the former `Decimal(10, 2)` it gave "Multiple errors occurred").
- Write operations return `{ affected }`, not the changed rows.
- `srv.entities` is a getter, not a function.
- UI tests (`ui5-test-runner`) run only against the live stack on :4004, started as `npx cds serve --in-memory --port 4004` exactly as `.github/workflows/ci.yml` does: `fiori run` (`npm start`, :8080) does not serve `/products/webapp` from the FLP sandbox, and the mock server ignores `Accept-Language`, so the `ru` journey cannot pass there. `cds watch` is for development, not for a test run: measured 2026-09-10, the runner found no test page against one `cds watch` instance and timed out the probe navigation against a second, concurrent one.
- Measured durations (2026-09-09/10), the basis for `--page-timeout`: the whole suite of 23 tests on a single page takes 85 s in CI (job "OPA5 journeys", step "Run OPA5 journeys with ui5-test-runner") and 68 s locally; with `--split-opa` the slowest single journey page is 22 s. `--page-timeout` is per page and wall-clock, it covers browser launch and the UI5 CDN bootstrap, and there is no retry on expiry: `pageTimedOut()` marks every test of the page that has not reported yet as failed.
- `cds compile ... --to edmx-v4` pretty-prints `$edmJson` expressions across several lines (e.g. `UI.CreateHidden` renders as `<Annotation Term="UI.CreateHidden">`, newline, `<Not>`, newline, `<Path>...</Path>`, newline, `</Not>`), so a contract assertion written as a single-line string never matches. Compare with the whitespace between tags removed (`data.replace(/>\s+</g, '><')`) and keep the term and its whole expression in one comparison, otherwise the test only proves the term exists somewhere (`test/metadata.test.js`, ADR-0013).
- On a draft-enabled entity (ADR-0012), `POST` without `IsActiveEntity: true` creates a draft and skips `@mandatory`; address active data explicitly with `IsActiveEntity=true` in payloads and keys.
- On `draftActivate`, the `ASSERT_MANDATORY`/`ASSERT_RANGE` targets are prefixed `in/<field>` (for example `in/name`), while `ASSERT_TARGET` on a new draft is the plain field path (for example `category_code`); match `target` by a suffix regex (`/category_code$/`) and assert `code` exactly instead. A field that became `@mandatory` reports only `ASSERT_MANDATORY` when it is empty: the empty value produces no `ASSERT_TARGET`, so after a reset (ADR-0024 decision 3) empties `subcategory`, activation names `in/subcategory_code` with `ASSERT_MANDATORY` alone; a test of a second rule on such a field asserts the message an empty value can still produce.
- `DraftMessages` is `[]` on a clean draft `PATCH`. A violated `@assert.target`/`@assert.range` rule is already in the PATCH response (HTTP 200) and only turns into a 400 on `draftActivate`; the message of an `@assert: (case ...)` constraint (PATTERNS "Cross-field consistency check") is written at commit, so the PATCH response still carries `DraftMessages: []` and the message shows on the next `GET` (measured for `PRODUCTS_SUBCATEGORY_MISMATCH`). Read `DraftMessages` with a `GET` after the PATCH. A message written on a draft stays until the same field is PATCHed again.
- Constraint timing (feature `products-validations`, measured on cds 10.1.1 and re-checked on 10.2.2): `@assert.format`, `@assert.range` and `@assert.target` are input validation: on a draft they appear in the `DraftMessages` of the `PATCH` response itself, on an active write they are a 400 `ASSERT_*` (a custom `.message` keeps the code). An `@assert: (case ...)` constraint runs at commit: on an active write a 400 with the key as `code`, on a draft the message is written for touched elements and for the elements named as `additionalTargets` of `error()`, so it shows on the next `GET`, never in the `PATCH` response; several rules at once answer `MULTIPLE_ERRORS` with `details[]`. At `draftActivate` input validation rejects first and the constraints only after the input errors are fixed, so a test of a constraint must not leave an input error on the draft. A constraint message with a path argument keeps the locale of the request that wrote it. A message on a draft detail row carries the full row path (`in/details(ID=<row>,IsActiveEntity=false)/numberValue`) and is on the row's and the root's `DraftMessages`.
- A constraint on a draft child compares against a draft sibling only when the expression starts at the draft row (`product.details[...]`); an association that starts at an entity outside the draft tree (a backlink from `DetailAttributes`) reads the active rows (lean draft), so a test that edits a draft row and expects the rule to see the sibling edit gets no message (research section 10.3 of `products-validations`).
- Fiori Elements V4 (UI5 1.154) ignores `Validation.Exclusive` (it reads `Validation.Minimum` and `Validation.Maximum` only), so an OPA5 or browser check of a lower bound uses the closed bound's text ("Enter a number with a minimum value of 0.01"). The amount-and-currency field sends its `PATCH` on leaving the composite (the second Tab from the amount input), not on leaving the amount input, so a journey that expects the server message after typing the amount waits for the composite blur.
- `draftActivate` answers 201 for a draft created by `POST` and 200 for a draft made by `draftEdit` of an active row.
- `DELETE` of a draft that does not exist answers 404.
- `DELETE /Entity(<id>)` (addressed as active, no `IsActiveEntity`) of a record that has an open draft answers 403 `DRAFT_ACTIVE_DELETE_FORBIDDEN_DRAFT_EXISTS`; discard the draft with `DELETE /Entity(ID=<id>,IsActiveEntity=false)` instead.
- Composition children on a draft root (ADR-0026, ADR-0027): lean draft answers a top-level child `POST` or `PATCH` with 422 `DRAFT_MODIFICATION_ONLY_VIA_ROOT` on both levels, but not a top-level `DELETE`, which is authorized like one through the root (the child grant, 403 `DRAFT_ACTIVE_DELETE_FORBIDDEN_DRAFT_EXISTS` while the root has a draft). Activation targets of the second level are `in/details(ID=...,IsActiveEntity=false)/selections(ID=...,IsActiveEntity=false)/value_code`. A child row created through the API has a `null` `position`, which SQLite sorts first.
- `ASSERT_DATA_TYPE` rejects a non-number (and more than the column's decimals) even on a draft `PATCH`, unlike `@assert.range` and `@assert.target`, which wait for `draftActivate`. `@assert.unique` violations are 500 `ERR_SQLITE_ERROR` with `@cap-js/sqlite`; use an `exists` constraint.
- `req.warn` of a `before('PATCH', ...)` handler lives only in the `sap-messages` response header of the PATCH. FE shows it as the Warning state of the targeted field, readable right after the change, and clears it at the next `DraftMessages` read; the footer message button counts errors only. Assert it from the header, not from `DraftMessages`.
- A custom handler's `SELECT` is not localized: use `SELECT.localized` for names that go into a message.
- QUnit bundled with UI5 1.153 has no `assert.true` or `assert.false`; assert booleans with `strictEqual`.
- chrome-devtools MCP `navigate_page` with `ignoreCache` does not bypass the HTTP cache for UI5 module loads: verify a fix to a UI5 module in a new isolated browser context and prove the fresh code with a DOM check (a rendered difference), not by the absence of the old symptom.
- OPA5 on `sap.fe.test`: `onForm().iCheckField(field, '')` passes for any value (`MdcFieldBuilder` turns `''` into an empty list), so an "is empty" check uses `pages/ObjectPageForm.js` `iSeeFormFieldEmpty`; `iCheckRows` matches the values of a column that is hidden behind Show Details (pop-in), so a green row check does not prove the column is visible.
- OPA5 on `sap.fe.test`: a dynamic `Common.FieldControl` (ADR-0025) is asserted with `onForm().iCheckField(field, undefined, { editMode, required })`; the state keys are `sap.ui.mdc.Field` properties (`editMode` `Disabled` or `Editable`, `required`), so no page-object method is needed. Proved by mutation: a wrong `editMode` or `required` in each state turns the case red.
- OPA5 runs need a fresh `npm run watch` before every run: a leftover draft from a previous run changes the List Report row count and breaks `iCheckRows(15)`.

## Known gaps

- The OPA5 suite for `catalog-authorization` authenticates as one user (`alice`) per run, so the hidden state for a `CatalogViewer` has no automated regression guard. Today it is covered by the backend tests (`@restrict`) and by the blocking viewer criterion of `ui-verifier`. Add a second runner config `ui5-test-runner-viewer.json` and a `test:ui:viewer` script only if the hidden state ever regresses (user decision 2026-09-10, PLAN "Open questions" of `catalog-authorization`).
- UI tests and UI verification run only against the live stack: OPA5 against `npx cds serve --in-memory --port 4004` (never `cds watch`), verification against `npm run watch`. The mock (`npm run start-mock`) does not serve `ru`; this is a known limitation of `sap-fe-mockserver`, no alternative found.
