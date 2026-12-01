# Toolkit handoff

## Current resume card — 2026-12-01

- Read the [testing workflow](skills/evidence-based-acceptance/references/testing/WORKFLOW.md) and select the current verification step. Whole-product launch decisions use the [release gate](skills/evidence-based-acceptance/references/testing/release-acceptance.md).
- Check the installed lookup for 软件开发能力/上线验收, then try a concrete release-acceptance request. The workflow starts from evidence for the requested release and reports any unverified target.
- Portable testing references and route definitions cover this change. Actual product acceptance requires the project and target environment.

## Previous resume card — 2026-11-13

- Read `presets/shared-library-model-routing-20261113.md`, `README.md` model setup and `skills/skill-library-router/references/model-profiles.json` first. The older sections below are historical.
- Current scope: common-library repairs plus exact-id, next-prompt model-context selection; 10 active + 292 on-demand Skills. No MCP credentials, raw client config, sessions, knowledge stores or private recovery files are included.
- Check: run the local model-context tests with an isolated `MODEL_CONTEXT_TEST_ROOT`, then inspect `hooks/list` for enabled/trusted definitions on the target client. Neither check proves real model task quality.
- Implemented and deterministic checks passed; on the maintainer's client both new hooks are trusted. No inference-based switch test was run. Next ordinary user message is the remaining real delivery check; do not generate a paid test turn merely to close this item.
- Recovery baseline for this change is Git revision `a9911e07cd2eb2981825d5a7effeb995595714e6`; exact local files/config have separate protected recovery coverage. Existing dirty checkout was left untouched; publication uses an isolated checkout.

- Scope: portable personal Skills, on-demand routing, sanitized MCP/plugin/global presets; no knowledge-base data.
- Evidence cutoff: 2026-10-11. Current change-set baseline revision: `8c0bc551b2ea2fbc32b9b0b103e6e88a5078cc99`.

## Resume card

- Read first: `README.md`, `presets/context-efficiency-20261011.md`, `presets/sync-manifest.json`; the earlier seven-capability report remains historical evidence.
- First check: compare `git rev-parse HEAD` with `git ls-remote origin refs/heads/main`; matching revisions verify publication, not Skill task quality.
- Next safe action: observe selection and outcomes on a real authorized task; correct only demonstrated gaps.

## Current state

- Implemented: seven common capability boundaries, one new code-quality review Skill, application-performance diagnosis using the existing benchmark owner, short global phase-selection reminder.
- Verified locally: 21/21 targeted retrieval fixtures and six boundary checks; original search and lexical routing checks remain passing. Skill structure and isolated installation results are recorded in the dated upgrade report when available.
- Implemented this phase: conservatively shortened global rules; bounded Windows UIA route; a small Windows E2E entry with reconstructable conditional guides; a pinned, licensed offline HTML renderer and no-open/no-update wrapper; structural cost auditing. No Windows-MCP server was installed or activated.
- Verified on the final scope: 86 original search checks, 98 lexical checks, four activity tests, three Node CLI checks and two catalogue invariants passed. New context checks (17) and renderer/guard checks (16) pass; isolated installation contains 9 active + 292 on-demand Skills, and rule/Hook reinstallation made no further writes.
- Local HTML was rendered and visually inspected at three widths in an isolated headless browser without account sessions; this is not native desktop or all-future-page acceptance. Comparable tokenizer-specific global size fell 3,169 to 2,727; real API cost was not measured.
- Publication scope (user-authorized, 2026-10-11): synchronize this complete portable change set to `wilderjett250-art/025-codex-skills-collection`, `origin/main`. Credentials, sessions, knowledge data and machine-local recovery files remain excluded.
- Published optimization package (verified-current, 2026-10-11): `9b9717484dca0f09d1cbc2c0b9e0cec89568aa21`. Git transport and the GitHub API independently matched that revision and all 36 approved changed files; later documentation commits do not change this package's validation boundary.
- Publication is distinct from local validation; verify the current remote revision before treating an update as published.

## Recovery / open items

- Repository recovery point is the accessible baseline above. Machine-local pre-change files have a separate verified protected backup; its path and manifest stay local rather than becoming public machine details.
- Automatic model selection, real product quality/performance and account-specific MCP runtime remain unverified by retrieval tests. No source instructions authorize release, production load generation or new account permissions.
- Keep private data/credentials outside this repository; inspect exported differences before publication. Reuse portable adapters instead of replacing them with machine-local paths.
