# AGENTS.md

`@reportportal/agent-js-vitest`: a **Vitest reporter** (Vitest 4 `Reporter` interface, `TestModule` / `TestSuite` / `TestCase`) that reports runs to ReportPortal via `@reportportal/client-javascript`. TypeScript → CommonJS; Node >= 16; Vitest 4.x (agent 5.3+); Jest for its own tests.

See `DEV_GUIDE.md` for event flow, item tree, and code patterns.

## Commands

| Task       | Command                                                                                              |
| ---------- | ---------------------------------------------------------------------------------------------------- |
| Install    | `npm install`                                                                                        |
| Build      | `npm run build` (cleans `build/`, runs `tsc`; `postbuild` copies `src/scripts/` to `build/`)         |
| Lint       | `npm run lint` (ESLint + Prettier over `src/**/*.ts`); fix with `npm run format`                     |
| Test       | `npm test` (`@swc/jest`); one file `npx jest src/__tests__/reporter.spec.ts`; one test `-t "<name>"` |
| Coverage   | `npm run test:coverage` (global 80% threshold: branches, functions, lines, statements)               |
| Code graph | `npm run codegraph` (sync), `-- --force` (rebuild)                                                   |

CI (`.github/workflows/CI-pipeline.yml`, Node 24): `npm install` → `npm audit --audit-level=high --omit=dev` → build → lint → test:coverage.

## Rules & gotchas

**Event handlers**

- Route every client call through `addRequestToPromisesQueue(promise, failMessage)`; `onTestRunEnd` awaits the queue. Never `await` a client call inline.
- Never throw from a handler; `promiseErrorHandler` logs failures.
- Pair every `startTestItem` with a `finishTestItem` under the right parent `tempId`.

**State & lifecycle**

- The whole tree of a module starts in `onTestModuleCollected` (recursive `startReportedEntity`); results then finish entities one by one.
- `testItems` maps a Vitest entity id to `{ id: tempId, finishSend }`; `finishSend` stops double finishes. Skipped / `todo` entities are started and finished at once and are never stored.
- `RP_LAUNCH_ID` (or `launchId`) joins an existing launch, which is then never finished here.
- `onTestRunEnd` resets `launchId` and `testItems`, so the reporter can run again in watch mode.

**Known traps**

- `ReportingApi` runs in the test worker. It writes to `task.meta.rpMeta`, and the reporter reads it at finish (`applyReportingApiMeta`). It only works when users add `@reportportal/agent-js-vitest/setup` to `setupFiles`.
- `src/scripts/setup.js` is plain JS copied as-is by `postbuild`; keep the `./setup` export path working.
- `onUserConsoleLog` maps stdout → INFO and stderr → WARN, or ERROR when the content looks like an error. Logs with no matching test go to the launch.
- Vitest 1.x – 3.x are served by agent 5.2.x; don't add code for the old task API.
- HTTP, retries, auth, proxy and config validation belong to `@reportportal/client-javascript`, not here.

## Public contract

Users depend on these. Ask before changing any, and update `README.md` in the same change.

- `src/index.ts`: default export `RPReporter`; named exports `RPReporter`, `ReportingApi`, `LOG_LEVELS`, `PREDEFINED_LOG_LEVELS`; the global `ReportingApi` type.
- `package.json` `exports`: `.` → `build/index.js`, `./setup` → `build/scripts/setup.js`.
- Options come from the constructor config; `extendTestDescriptionWithLastError` defaults to `true`; only `RP_LAUNCH_ID` is read from the environment.
- Public API: `ReportingApi.attachment`, `attributes`, `testCaseId`, `description`, `log` (global after setup, or imported with the task as first argument).
- `package.json`: `main: build/index.js`, `types: build/index.d.ts`, `files: ["/build"]`, `engines.node >=16.x`, scripts.

## Tests

- Jest with `@swc/jest`; specs live in `src/__tests__/` (`*.spec.ts`). Every `src/` change comes with a test.
- Reuse `src/__tests__/mocks/` (`RPClientMock`, `configMock`, `data`) instead of new mocks.
- Never hit a real ReportPortal.

## Code graph

When `codegraph` MCP tools are available (`.codegraph/`, gitignored), prefer `codegraph_explore` before reading or editing symbols and check dependents. If results don't match disk, resync with `npm run codegraph` (`-- --force` to rebuild).

## Boundaries

**Always**

- Run `npm run lint`, `npm run build`, and `npm test` before calling a change done.
- Update `README.md` when a user-facing option, env var, or default changes.

**Ask first**

- Any [public contract](#public-contract) change.
- Adding, removing, or upgrading a dependency, or changing the supported Vitest range (runtime deps must pass `npm audit`).
- Editing `CHANGELOG.md` ([keepachangelog](https://keepachangelog.com/en/1.1.0/); version and date headings are added at release time) or `VERSION` / `version_fragment`.

**Never**

- Read, print, or commit `.env*` files (ReportPortal credentials).
- Commit `build/`, `coverage/`, `*.tgz`, or `.codegraph/` data.
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
- Branch from or target `master`: `develop` is the working branch, `master` the release branch.
