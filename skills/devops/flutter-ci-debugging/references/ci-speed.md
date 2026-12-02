# Slow Flutter CI: measure, then cut the biggest cost

How to make a Flutter CI pipeline faster without guessing. Measure per step first; the slowest step is often not the tests.

## 1. Measure per step before changing anything

Take the last few successful runs, not one:

```bash
gh run list --workflow <workflow.yml> --status success --limit 4 --json databaseId --jq '.[].databaseId'
gh run view <run-id> --json jobs --jq '.jobs[] | .name as $j | .steps[] | "\($j) | \(.name) | \(.startedAt) -> \(.completedAt)"'
```

Put the step durations in a table per job (setup, `pub get`, analyze, test, build). Sum one kind of step across every job of a run: a step that takes 75 s in each of four matrix jobs costs 5 minutes of runner time per run.

For the test step, find the slow files instead of guessing:

```bash
flutter test --file-reporter json:test-report.json
```

The JSON has a `testStart` and `testDone` event per test with a `time` field in milliseconds; group by suite to rank files.

## 2. Work in order of payoff

Measured on a synthetic monorepo with about 340 deliberately slow test files on 2-CPU GitHub-hosted runners ([Rahiche/flutter_ci_talk](https://github.com/Rahiche/flutter_ci_talk), `BENCHMARKS.md`), total CI time per step:

| Change | Time |
|---|---:|
| Starting point | 17m 15s |
| Fix slow tests | 5m 38s |
| + run packages in parallel | 4m 29s |
| + bundle tests into one file per package | 4m 37s (no gain on CI) |
| + test only affected packages (one small change) | 1m 16s |
| All combined | 2m 15s |

With coverage on, a separate run found bundling alone 47% faster, parallel alone 44%, both together 82%. The tests there are slow on purpose, so read these as an order of payoff, not as numbers to expect. Apply in this order and re-measure after each:

1. **Fix slow tests** (section 3). The biggest single gain.
2. **Cut fixed setup cost** (section 4). Often the biggest gain on a real project whose tests are already fast.
3. **Test only affected packages** in a monorepo (section 5).
4. **Run packages in parallel**: a matrix job per package, or background jobs in one step so the total is the slowest package, not the sum.
5. **Bundle test files** only when there are hundreds of files or coverage is on (section 6).

## 3. Slow test patterns

| Pattern | Why it is slow | Fix |
|---|---|---|
| Real `Future.delayed` / `sleep` in a test | Waits wall-clock time | `fakeAsync` and `async.elapse(...)`, or `tester.pump(duration)` in widget tests |
| Delay or heavy setup in `setUp` | Runs before every test | Move shared, read-only setup to `setUpAll` |
| Real disk I/O (`Directory.systemTemp`, `File.writeAsString`) | Real file system per test | In-memory fake, or create once in `setUpAll` |
| `pump()` in a long loop | Many frames for nothing | `pumpAndSettle`, or one `pump(duration)` |
| Very large test files | One isolate does all the work, no parallelism | Split by feature; one file per unit under test |

Grep for them before fixing: `grep -rnE "Future\.delayed|sleep\(|Directory\.systemTemp|for \(.*pump\(" test/`.

## 4. Fixed setup cost

- **Flutter SDK install.** On GitHub-hosted runners, `subosito/flutter-action` with `cache: true` restores the SDK from cache; check the step log for a cache hit. On self-hosted runners, install the pinned Flutter version once on the machine (for example from `.flutter-version` or FVM) and put it on `PATH`, instead of downloading it in every job.
- **`pub get` once.** Cache `~/.pub-cache` keyed on the hash of every `pubspec.lock`; in a melos or pub workspace, resolve once at the root.
- **Analyze once.** `dart analyze .` at the workspace root replaces one analyze per package, when all packages share one analyzer setup.
- **Fewer jobs.** Each extra job pays checkout and setup again. Merge small jobs whose setup costs more than their work.

## 5. Test only affected packages

Build a reverse dependency graph from each package's `pubspec.yaml` (path dependencies), then test the changed packages plus everything that depends on them, transitively.

- Follow dependents all the way down: a change to a shared design-system package must test every app that uses it.
- Match package names exactly; a substring check (`grep -q app`) also matches `app_shell`.
- Run everything on the main branch, on release branches, and when root files change (`pubspec.yaml` at the root, `analysis_options.yaml`, the workflow itself).
- If the checks are required for merge, skip inside the job (an early `exit 0` step, or `if:` on steps) rather than skipping the job, or GitHub waits forever for a check that never reports.

## 6. Bundle test files (with care)

Each test file starts its own isolate and compiles separately. A generated `test/all_tests.dart` that imports every `*_test.dart` and calls each file's `main()` inside a `group` pays that cost once.

- Reset shared state between files: call `TestWidgetsFlutterBinding.instance.platformDispatcher.clearAllTestValues()` in a `setUp`, and reset service locators (GetIt, singletons, static caches) the tests rely on. Files that passed alone can fail together.
- Generate the file in CI and gitignore it.
- Failure locations point at the bundle; keep the per-file run for local work.
- Validate once: run the bundle and the normal run on the same commit and compare the pass counts.
- To split across jobs instead, `flutter test --total-shards N --shard-index i` is built in.

## 7. Other cuts

- **Leave `--concurrency` at its default** (the CPU count). `--concurrency=4` on a 2-CPU runner oversubscribes it.
- **Skip native builds when only Dart changed.** Gate Android and iOS builds on changes under `android/`, `ios/`, `pubspec.*` and native plugin files; `flutter build bundle` checks the Dart side cheaply.
- **Diff coverage.** Gate on coverage of the changed files (filter `lcov.info` by the PR's changed paths) instead of the whole project, so old code doesn't block a PR.
- **Dependency guard.** A small script that fails on dependency cycles between packages, and can warn when one change would retest more than N packages, keeps the affected-package run fast as the repo grows.
- **macOS runners cost about 10 times Linux minutes** on GitHub-hosted billing. Before adding any job, estimate the billed minutes per run and per month.

## 8. Verify

Compare the same per-step table before and after, from at least two runs each, and check that the test count did not drop. A faster run that runs fewer tests is not faster.
