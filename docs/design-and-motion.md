# Design and motion

Install `ui-ux@skillsmith` for interface review and component craft. Add `frontend@skillsmith` when you also build websites from scratch. Both packs contain third-party skills copied without edits; their sources and pins are in [the notices](../THIRD_PARTY_NOTICES.md).

## Pick the lead skill

| Task | Lead skill | Example request |
|---|---|---|
| Choose a style, palette or type pairing across stacks | `ui-ux-pro-max` | "Find a direction for this scheduling app." |
| Review an existing interface and rank the fixes | `impeccable` | "$impeccable critique the onboarding flow" |
| Fix hierarchy, layout or typography in one target | `impeccable` | "$impeccable typeset the pricing section" |
| Refine radius, alignment, icons, depth or hit areas | `better-ui` | "Use better-ui on the account menu." |
| Decide whether to animate, then choose timings and easing | `better-motion` | "Use better-motion on this drawer and tab indicator." |
| Work through a component's broader interaction behavior | `emil-design-eng` | "Review the feel of this command menu." |
| Build a new website from a theme or a custom direction | `hallmark` | "$hallmark build a site for a ceramics studio" |
| Redesign an existing site with Hallmark | `hallmark`, explicitly named | "$hallmark redesign ./src/app" |

The `$` examples are for Codex. Claude Code plugin commands are namespaced, for example `/ui-ux:impeccable critique the onboarding flow` and `/frontend:hallmark build a site for a ceramics studio`. Other install routes may expose unprefixed commands. Check the agent's skill menu.

Choose one lead workflow for the task. Its decisions should follow the user's brief and the project's established system. Bring in a narrower skill when it answers a specific unresolved question. Loading every design workflow for one page introduces competing rules for layout, typography and motion.

For motion in ordinary product UI, start with `better-motion`; use `emil-design-eng` when the question spans interaction behavior. Hallmark owns the whole new-site build when selected. Impeccable can review the finished result in a separate pass, keeping the accepted visual direction.

## Impeccable requirements

The complete skill folder includes shell and Windows launchers, references, browser-side JavaScript, font metadata, the engine version and its checksum manifest. The engine binary itself is not tracked upstream and is not bundled here. On first use the launcher downloads the pinned platform binary from `github.com/pbakaus/impeccable/releases/download`, verifies it against the bundled SHA-256 manifest, and caches it under `~/.impeccable/bin/<version>/`. Alternatively, supply a trusted preinstalled engine with `IMPECCABLE_BIN`.

The vendored skill is the upstream agent-neutral Codex build. Copying the skill does not register Impeccable's companion agent definitions or detector hooks with an agent host. Follow the upstream setup instructions if those integrations are wanted; the skill includes degraded-mode references when delegation is unavailable. Its own setup specifies a fallback when the engine cannot run. Do not describe an unavailable detector or browser check as passed.

Live mode is for a local checkout and development server. It exchanges selected DOM, screenshots and staged edits with a local server. Applying edits can invoke an installed coding CLI and the project's optional `impeccable:manual-edit-validate` command. Review that command in an unfamiliar project, retain the CLI's normal permissions, and keep any CSP allowance limited to development. The downloaded engine and its dependencies were not audited as part of Skillsmith's source read-through.

## Hallmark requirements

Static helpers need Node 18 or later. Browser rendering also needs Chrome or Chromium and `puppeteer-core` or `puppeteer`, discoverable from the project, globally, or through `HALLMARK_PUPPETEER`; `CHROME_PATH` can select the browser executable. Installing the pack does not install these dependencies.

The 50 theme descriptions ship with their preview images. The photo catalog contains URLs and attribution data, not a bundled photo collection. Fetching photos, fonts or other remote page assets contacts their hosts. Retain the license and attribution requirements of each selected photograph.

No API key is needed for the ordinary workflow. If `TOGETHER_API_KEY` is present, upstream activates its optional comp workflow. `scripts/imagegen.mjs` sends the generated prompt, model, dimensions and generation parameters to `https://api.together.xyz/v1/images/generations`, authenticates with that key, and stores images and provenance locally. This can incur charges. Leave the key unset when image generation is not intended.

The upstream `install.mjs` can replace an installed Hallmark folder, and `install-hook.mjs` writes Claude settings. Neither is needed to install this marketplace pack, and neither is run by Skillsmith's installation verification. Browser checks execute the target page's scripts and can contact the assets that page references. Run them only on a page appropriate for review.

## Optional alternatives

- [Taste Skill](https://github.com/Leonxlnx/taste-skill) is an alternative lead workflow for company sites. Its current rules prescribe screen-height sections and specific imagery and motion behavior. Select it deliberately rather than combining its rules with Hallmark.
- [Awwwards and Jury](https://github.com/juliobsz/skills) are optional upstream skills for expressive websites and evidence-based site scoring. Consider them for portfolios or launches that need GSAP, scroll choreography or WebGL. They are not included in these packs or vetted by this addition.

## Before shipping a design

Inspect the rendered result at desktop and phone sizes, exercise keyboard focus and the primary action, and check reduced motion. Use the selected skill's verification workflow and report any unavailable checks. Automated style findings and a self-assigned score do not establish that visitors can complete the task.
