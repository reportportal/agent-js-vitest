# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Event flow

| Vitest event            | Handler                           | ReportPortal effect                                                                               |
| ----------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------- |
| constructor             | `RPReporter`                      | resolve config (`RP_LAUNCH_ID`), create `RPClient`                                                |
| `onInit`                | `onInit`                          | keep `root`; `startLaunch` (system attribute, `id` when joining)                                  |
| `onTestModuleCollected` | `startReportedEntity` (recursive) | `startTestItem` for the module and every suite / test; skip / todo finished at once               |
| `onUserConsoleLog`      | `onUserConsoleLog`                | `sendLog` to the test (or the launch): stdout INFO, stderr WARN / ERROR                           |
| `onTestCaseResult`      | `finishReportedEntity`            | status, duration-based `endTime`, `ReportingApi` meta, error logs + description, `finishTestItem` |
| `onTestSuiteResult`     | `finishReportedEntity`            | `finishTestItem` with the suite state and errors                                                  |
| `onTestModuleEnd`       | `finishReportedEntity`            | `finishTestItem` for the module                                                                   |
| `onTestRunEnd`          | `onTestRunEnd`                    | `finishLaunch` unless `launchId`; await `this.promises`; reset state                              |

### Item tree

```text
Launch  "launch name"                       startLaunch, or joined via launchId / RP_LAUNCH_ID
└─ Suite "src/sum.test.ts"                  SUITE; test module, name = relativeModuleId
   └─ Suite "describe A"                    SUITE
      ├─ Step "adds numbers"                STEP; status from result().state
      └─ Step "todo thing"                  STEP; SKIPPED at once, attribute "todo"
```

### `ReportingApi` → reporter

```text
test worker                                   main process (reporter)
setup.js beforeEach → global.ReportingApi     onTestCaseResult → finishReportedEntity
  = bindReportingApi(ctx.task)                  applyReportingApiMeta(testCase)
ReportingApi.attributes(…) → task.meta.rpMeta ─▶  attributes / description / testCaseId / logs
```

### Patterns in the code

- **Promise queue.** `addRequestToPromisesQueue` wraps every client promise with `promiseErrorHandler` and pushes it onto `this.promises`.
- **Start the tree up front.** `startReportedEntity` walks `entity.children` at collection time, so parents always exist before results arrive.
- **Meta channel.** `src/reportingApi.ts` writes into `task.meta.rpMeta` (`isRPTaskMeta` guards the shape); Vitest serializes task meta to the main process.
- **Code refs.** `getBasePath(moduleId, root)` + `getCodeRef(basePath, name)` (`src/utils.ts`).
- **Files.** `src/reporter.ts` (`RPReporter`, `getFinishTestItemObj`, `mapStateToStatus`, `applyReportingApiMeta`, `reportErrors`), `src/reportingApi.ts`, `src/scripts/setup.js`, `src/utils.ts`, `src/constants/`, `src/models/`, `src/index.ts`.

### Where to look

| Symptom                                 | Look here first                                                                    |
| --------------------------------------- | ---------------------------------------------------------------------------------- |
| Nested `describe` loses hierarchy       | `startReportedEntity` recursion, `getModuleBasePath`                               |
| Wrong status                            | `getFinishTestItemObj` / `mapStateToStatus`                                        |
| Console output missing or on the launch | `onUserConsoleLog`, `testItems.get(taskId)`                                        |
| `ReportingApi` data ignored             | `applyReportingApiMeta`; is `@reportportal/agent-js-vitest/setup` in `setupFiles`? |
| Item finished twice or never            | `testItems` + `finishSend`                                                         |
| Error not in the description            | `reportErrors`, `extendTestDescriptionWithLastError`                               |

## Code knowledge graph

This repo carries a local **code knowledge graph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph))
that the ReportPortal AI agents (and your own tooling) use to resolve symbols and
references without scanning raw files.

```bash
npm run codegraph             # build it the first time, fast incremental sync after
npm run codegraph -- --force  # rebuild from scratch
```

The graph lives in `.codegraph/codegraph.db` — it is **gitignored and local to your
machine** (only `.codegraph/.gitignore` is committed). It is a pure derivative of the
source, so regenerate it any time. The engine is fetched on demand via `npx`, so there
is no added project dependency.
