# Changelog

## 0.7.1 (2026-12-30)

- `project-factory` now hands software builds to the workflow skills: new products and next features to `platform-pipeline`, external services across repos to `feature-forge`. Their approval gates apply; decks, documents, research and branding stay in the factory.
- Widened the `project-factory` description so requests for decks, project documents and "which skill" questions load it.
- Added the missing `frontend`, `ui-ux`, `mobile` and `devops` rows to `ROUTING.template.md`. An existing `~/.project-factory/ROUTING.md` is not updated.
- `platform-pipeline` now sends non-software work to `project-factory`.
- Documented that a version bump is complete only once it is tagged and published.

## 0.7.0 (2026-12-05)

- `ui-ux`: added Impeccable, pinned at `63469aa`, for critique, audits and targeted design refinement. Preserved its Apache-2.0 license and upstream notice. Its launcher downloads a checksum-verified engine when needed; the binary is not bundled here.
- New optional `frontend` pack with Hallmark, pinned at `04977e1`, for themed or custom website creation and browser checks. Browser dependencies, optional Together AI image generation and hook installation are documented separately.
- Added a design and motion guide to route tasks between these workflows and the existing component and motion skills. Taste and Awwwards remain optional upstream alternatives.

## 0.6.2 (2026-12-02)

- `flutter-ci-debugging` now also covers pipelines that are too slow, not only failing: a new `references/ci-speed.md` to measure each step with `gh`, rank test files, fix slow test patterns, cut setup cost, test only affected packages and bundle test files with care. The order of payoff follows the benchmarks in [Rahiche/flutter_ci_talk](https://github.com/Rahiche/flutter_ci_talk), summarised and linked, not copied.

## 0.6.1 (2026-11-22)

- `devops`: added `flutter-ci-debugging`, an original skill for Flutter builds that fail, stall or are killed on GitHub-hosted runners: evidence with `gh`, failure signatures, Gradle sizing for the runner, Jetifier, per-app caches and local measurement.

## 0.6.0 (2026-11-22)

- New `devops` pack with its first skill, `gcp-cloud-run-ops`, written for this repository. It deploys, verifies, rolls back and diagnoses Google Cloud Run services: images by digest, revisions created with `--no-traffic`, traffic shifted with `--to-latest --clear-tags` only after they start, and an explicit yes before any production change. It ships two read-only scripts (`verify_deploy.py`, `cloudrun_snapshot.py`), an optional `.cloud-run-ops.json` project profile, a billing SKU map, log recipes and a troubleshooting table. Install with `devops@skillsmith`.
- The reserved `skills/devops/.gitkeep` is replaced by the pack.

## 0.5.2 (2026-11-22)

- `ui-ux-pro-max` refreshed to upstream `6ec2bb5`: 11 new form error-handling UX guidelines (141 total), Arabic query synonyms and RTL-safe HTML preview. Script changes read before taking them.

## 0.5.1 (2026-11-22)

- `mobile`: added `flutter-testing` and `flutter-error-handling` from hoangnguyen0403/agent-skills-standard (MIT), vendored unmodified at `c679e00`. Both assume BLoC and project helpers; the notices list what is missing upstream.
- Reserved an empty `skills/devops/` folder for the future devops pack. It has no plugin and is not installable.

## 0.5.0 (2026-11-22)

- New `mobile` pack, the first stack pack, with `flutter-performance` and `flutter-security` from hoangnguyen0403/agent-skills-standard (MIT), vendored unmodified and pinned at `c679e00`. Install with `mobile@skillsmith`.

## 0.4.1 (2026-11-20)

- Logo and icon: every pack now ships a square `icon.png`, the README has a header logo, and `assets/brand/` holds the logo, icon and social preview image.
- Validator requires a 512 to 2048 px square PNG icon per pack; `scaffold.py pack` copies it.
- Pack groups for stack skills defined in `SCOPE.md`: `frontend`, `backend`, `mobile`, `infra`, `devops` (each created with its first skill).

## 0.4.0 (2026-11-20)

- New `platform-pipeline` in the `workflows` pack: PRD, artboards, a hard approval gate, visual research, then a build verified in the running app; Platform init once, then a Feature cycle per feature. Generalized from a personal version: dependency table with sources and fallbacks, project state in `docs/platform-pipeline.md`, no self-invoking build-discipline skill, the post-approval autonomy rule defined in the skill (still stops for destructive or outward-facing actions), and a routing note between it and `feature-forge`.
- CI runs only when checked files change; SkillSpector only when `vendor.json` changes or by hand.

## 0.3.0 (2026-11-20)

**Breaking for plugin users:** the single `skillsmith` plugin is now three packs. `skillsmith@skillsmith` contains only the meta skills; install `ui-ux@skillsmith` and `workflows@skillsmith` for the rest.

- One plugin per pack, so each user loads only the skills they install. Works with Claude Code and Codex plugin installs.
- New `skill-update-check` (meta): reports which CLI-installed or vendored skills changed upstream, with the commits, and proves vendored copies are byte-identical to their pins.
- New `workflows` pack with `feature-forge`, generalized: dependency table with sources and fallbacks, no self-invoking build-discipline skill, an invented worked example.
- `ui-ux` refreshed from upstream; `better-motion` added, because upstream moved motion guidance out of `better-ui`.
- `project-factory` is agent-neutral and routes through a user-owned `~/.project-factory/ROUTING.md` (template included) instead of a hard-coded table of skills the repo does not ship.
- Validator enforces the pack layout, plugin and marketplace consistency, vendored licenses and notices, hidden dev-only skills, and rejects unfinished template skills.
- `scripts/scaffold.py` creates packs and skills with manifests in sync.
- CI checks the skills CLI route, the audit fixture and vendored copies; a weekly job opens an issue when upstream skills change; a report-only SkillSpector scan runs on skill changes.
- `CONTRIBUTING.md`, this changelog.

## 0.2.2 (2026-11-17)

- Fixed `skill-sync` frontmatter: an unquoted `: ` made it invisible to the skills CLI.
- Strict YAML frontmatter validation; dev-only `verify-skillsmith` verification skill.

## 0.2.1 (2026-11-17)

- `skill-vetter`: optional SkillSpector static scan stage.

## 0.2.0 (2026-11-17)

- `skill-sync`; CI validation workflow.

## 0.1.0 (2026-11-17)

- Initial meta skills (`project-factory`, `skill-pack-installer`, `skill-vetter`, `skill-audit`) and the UI/UX bundle.
