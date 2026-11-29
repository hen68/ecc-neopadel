# Changelog

## 2.2.26 - 2026-11-29

### Changed

- tdd-guide: a new or extended guard, lint-in-test or check test counts only after a negative control on a real existing file it covers (inject the violation, watch the test go red, restore).
- santa-method: Neopadel slot B is an Opus reviewer by default; DeepSeek via opencode only when the user asks.

### Fixed

- GateGuard: `rm -rf` whose every target is a literal path inside the current session's Claude Code scratchpad no longer trips the destructive-command gate. The exemption needs a lone `rm` command, a real (symlink-free) scratchpad of this user and session, and targets strictly below it; `..`, globs, variables, symlink hops, other sessions' scratchpads and mixed targets still trip it.

Also ships the three OpenCode-surface commits merged after 2.2.25 (trim keep-lists, per-project memory MCP launcher, rules-core install).

## 2.2.25 - 2026-10-17

### Changed

- Every agent definition ends with a "Tooling feedback" section: report a `FEEDBACK-CANDIDATE:` block when a tool, skill, rule, hook or instruction misled the agent. It no longer depends on each dispatch prompt carrying the line (445 of 800 dispatches did in the week of 2026-10-11).

## 2.2.24 - 2026-10-17

### Fixed

- Continuous-learning observer: `--allowedTools` now includes `Edit`. The model edited existing instincts with `Edit`, got denied (3,228 denials in one week), and often withheld the completion record because "a required write is blocked", so many cycles logged as incomplete and retained their observations.

### Changed

- `tdd-guide`: test through the outer entry point (bulk/series: assert the target and a sibling); never delete or weaken assertions outside the change or edit tests with file-wide pattern deletes; a required Report section (`git diff --stat`, removed-assertion count per file, red/green runs, optional `FEEDBACK-CANDIDATE:` block).

## 2.2.23 - 2026-10-11

### Added

- `rules/common/testing.md`: Test Quality Gates — name the production change that would break a test before writing it, watch it fail, no mirror assertions, mocks earn no assertions, no change detectors, and the full affected suite must be green before claiming success.

## 2.2.22 - 2026-10-11

### Fixed

- Secret scan and `redact-secrets`: the 2.2.21 URL/path skip let real secrets through. Secret-named values that are credentialed URIs (`DB_PASSWORD="postgres://user:pw@host"`) or base64 starting with `/` (AWS secret keys) are flagged again; only credential-free URLs and `./`/`../` paths are skipped.

## 2.2.21 - 2026-10-11

### Fixed

- Codex pre-commit secret scan failed open: the private-key pattern started with `-` (rg read it as a flag) and never matched `BEGIN RSA PRIVATE KEY`, and any rg error exited silently as "clean". Patterns now go through `rg -e`, and a non-0/1 rg exit blocks the commit.
- Secret scan and `redact-secrets`: URI passwords can no longer swallow `host:port/...@path` (Vite `/@vite`, npm `/@scope` URLs); Mongo placeholders are matched exactly (`Passw0rd2024` is no longer skipped); URL/path-named keys and URL/path values (`TOKEN_URL`, `resetPasswordUrl`, `tokenizer`) are not flagged.
- `redact-secrets`: also redacts empty-user Redis URIs (`redis://:pw@host`) and `Bearer` tokens.

## 2.2.20 - 2026-10-11

### Fixed

- Codex pre-commit secret scan: detects Stripe secret/restricted keys, Stripe webhook secrets and Mongo URIs with embedded credentials; the generic credential rule now matches prefixed/camelCase key names (`STRIPE_SECRET_KEY`, `clientSecret`) and only random-looking values, so test fixtures and UI copy stay quiet.
- `session-end` hook: redacts secrets (API keys, tokens, JWTs, URI passwords, private keys) from persisted user-message prefixes and LLM summaries via the new `scripts/lib/redact-secrets.js`.

### Changed

- `save-session` / `resume-session`: user-invoked only (`disable-model-invocation: true`); `save-session` adds redact, reference-don't-copy and suggested-skills rules.

## 2.2.19 - 2026-10-11

### Fixed

- `tdd-guide` agent: the "don't mock what you own" rule is scoped to integration tests (unit tests may isolate a function), and local services such as Redis or an MQTT broker run for real instead of being listed as unmockable externals.

## 2.2.18 - 2026-10-11

### Changed

- `tdd-guide` agent: outside-in TDD for cross-layer features (failing integration/E2E test first, unit Red-Green inside, outer test green last); mock only true externals and keep the database real in integration tests (was "mock external dependencies such as Redis"); 80% coverage is a floor, not the goal; removed the dead `skill: tdd-workflow` pointer (pruned from this fork).

## 2.2.17 - 2026-10-11

### Fixed

- `code-reviewer` agent: computes the range against the PR's base branch (`gh pr view --json baseRefName`, default `main`) so hotfixes cut from `prod` don't pull in prod-only commits, and stops to ask for a range when `BASE` is empty or equals `HEAD` instead of approving an empty diff.

## 2.2.16 - 2026-10-11

### Fixed

- `code-reviewer` agent: reviews a pinned `merge-base..HEAD` range (or the BASE/HEAD the caller passes) plus uncommitted changes, instead of only `git diff` / `git diff --staged`, which missed already-committed work on multi-commit branches. Guarded by `tests/ci/code-reviewer-false-positive-guard.test.js`.
- `rules/common/development-workflow.md`, `rules/common/code-review.md`: verify each finding and its suggested remedy against the code, fix every real issue whatever its severity, reject false positives and wrong remedies with evidence (was "address CRITICAL and HIGH issues").

## 2.2.15 - 2026-10-11

### Fixed

- `santa-method` Neopadel reviewer reference: `opencode run -f` truncates attachments at ~50 KB (an 82 KB payload reached DeepSeek cut off), so the payload now goes to DeepSeek on stdin; every payload ends with a random `END OF PAYLOAD` token that each reviewer must echo as `end_marker` (mismatch = failed slot, never NICE); BSD-safe `mktemp`; fresh `origin/main` fetch before the merge-base; a docs-integrity rubric row plus a note that payload-only reviewers cannot treat absent link targets as broken; a ready validator snippet.

## 2.2.14 - 2026-10-11

### Added

- `exa` MCP re-added to `.mcp.json` (reverses the 2.2.13 drop) as the web-research fallback.
- Rules (`rules/`): agent roster trimmed to shipped agents, docs updates point at the `docs-update` skill, dead skill/command pointers removed, Exa tier reworded to built-in web search first with Exa as a fallback. `~/.claude/rules/ecc` is synced from here.
- Restored agents `planner`, `architect`, `build-error-resolver`, `refactor-cleaner` (from upstream v2.2.3) so our rules reference versioned copies rather than native behaviour; added to the `trim.sh` keep-list.

## 2.2.13 - 2026-10-11

### Removed

- `workflows/` (the `orch-review` native workflow); native `/code-review` is the local-diff fallback.
- `exa` MCP server from `.mcp.json` (no kept agent or skill uses it; built-in WebSearch/WebFetch cover it).

## 2.2.12 - 2026-10-11

### Changed

- Merged upstream v2.2.3 (hook hardening: gateguard, block-no-verify, config-protection, bounded hook stdin, hooks.json schema sidecar, cost-tracker snapshots, repo-scoped session summaries, observer completion sentinel). Kept our observer defaults (240s timeout, max_turns floor 30). Upstream-added skills, commands, agents and `pi/core` were trimmed. `chrome-devtools-mcp` pinned to 1.10.1.
- Pruned `skill-triggers@1.json` and the `full`/`lean` context profiles to the kept skills; quoted the `react-performance` description (invalid YAML). Removed orphan locale agent docs and the video-skill tests.

## 2.2.3 - 2026-10-01

### Changed

#### Naming

- `pi/core` refers to the project as ECC only. The generated README and the bundled `blueprint` skill no longer expand the name; profile contents, package name (`ecc-pi-core`) and paths are unchanged.

### Fixed

#### Release workflow

- Poll the npm registry for up to five minutes after `npm publish` before verifying the published artifact, so a slow registry no longer fails the run before `latest` is promoted and the GitHub Release is created.

## 2.2.2 - 2026-09-15

### Added

#### Pi core profile

- Add `pi/core/`, a curated Pi-native skills+prompts-only profile for downstream packagers that mirror GitHub Releases: 123 portable engineering skills and 24 pure prompt-workflow commands, no extensions, no hooks, no runtime downloads, and no network or SaaS dependencies. The profile is generated deterministically from the explicit include/exclude lists in `manifests/pi-core.json` by `scripts/build-pi-core.js` and committed so release tarballs contain it verbatim; `pi/core/CURATION.md` lists every excluded skill and command with its reason.
- The build fails on safety violations: non-allowlisted URL hosts, pipe-to-shell or fetch-and-run download forms, secrets or tokens, absolute per-user home paths, symlinks, invalid SKILL.md frontmatter, and duplicate skill names. The `council` skill ships as `ecc-council` inside pi/core to avoid catalog name clashes.
- CI rebuilds pi/core and verifies it is committed up to date, then installs the Pi coding agent CLI and proves the profile loads fully offline (`PI_OFFLINE=1`), asserting every curated command is actually registered. The release workflow verifies VERSION matches the tag and that pi/core is current.

### Fixed

#### Packaging

- Explicitly include the compiled OpenCode payload in the npm package and verify that packing builds it from a clean state with lifecycle scripts enabled.

#### Memory and MCP

- Distinguish incomplete memory reads from missing records and classify directory traversal failures (`90ef62cb`, `8321021c`).
- Accept the reserved `_meta` parameter on memory MCP ping requests (`380f4b35`).

#### Hooks and Windows compatibility

- Keep `hooks.json` within Claude Code's schema by moving stable hook metadata into a validated sidecar (`1ac07903`).
- Handle stuck optional values and long-option prefixes in the no-verify guard (`4f373874`).
- Support Windows linter paths and ESLint 9 (`2083c983`).
- Tolerate missing Windows device IDs in settings updates while retaining full-precision inode checks and strict matching when both device IDs are available (`d3af582b`).

#### Workflow guidance and catalog

- Filter epic sync issues by label (`3033436d`).
- Remove instructions to auto-merge dependency bumps and synchronize localized merge authority (`22d7ed51`, `678c6dea`).
- Keep common naming and Boolean guidance language-neutral (`072e4684`, `a0ecb793`, `013ed0a8`).
- Distinguish the `prp-pr` command alias (`cc91c24f`).
- Correct Rails skill discovery, invoice tax calculation order, and framework documentation (`b6ddd13a`).
- Remove Serply and Squish catalog entries (`c4904e3f`).

#### Dependency security

- Update `lru` to 0.18.2 for RUSTSEC-2026-0253 (`4fc950c4`).
- Update `js-yaml` to 4.3.2 for GHSA-2883-xcg3-v3hh (`549c1469`).

## 2.2.11 - 2026-10-11

### Removed

- `memory` and `sequential-thinking` MCP servers from `.mcp.json`.

## 2.2.10 - 2026-10-10

### Removed

- Skills `e2e-testing`, `seo`, `tdd-workflow`, `security-review` (the `security-reviewer` agent covers it); commands `santa-loop`, `orch-review`, `auto-update`, `setup-pm`. `continuous-learning-v2` stays on disk (the observe hooks and `resolve-ecc-root` need it) but is `disable-model-invocation` so it no longer costs listing context.

### Changed

- `santa-loop` is replaced by `skills/santa-method/references/neopadel-external-reviewers.md` (Codex + DeepSeek via opencode, secret guard, typed verdicts, fail-closed). `opencode run` needs `< /dev/null` or it hangs without a TTY.

### Added

- Restored `tdd-guide`, `blueprint`, `deployment-patterns`, `verification-loop`; added upstream `harness-optimizer` and its `eval-harness` dependency.

## 2.2.9 - 2026-10-10

### Changed

- `/save-session` records Branch / Worktree in the header; `/resume-session` warns when they differ from the current ones.

## 2.2.8 - 2026-10-10

### Removed

- Pruned skills, commands and agents unused in Neopadel (planning/orch-*, gan-*, generic pr/review/build/security commands, framework pattern skills, unused agents incl. planner) to cut `/context` cost. Kept: orch-review, santa-loop, santa-method, session and evolve commands, react-performance, seo, motion-foundations, tdd-workflow, e2e-testing, continuous-learning-v2 and the reviewer, e2e-runner, pr-test-analyzer, silent-failure-hunter, performance-optimizer and code-simplifier agents. Install-manifest paths, catalog counts and the command registry were updated to match.

### Changed

- Scoped the descriptions of `react-performance`, `seo` and `motion-foundations` to the apps that use them.

## 2.2.7 - 2026-10-10

### Changed

- `/santa-loop` Reviewers are now Codex (A) and DeepSeek via `opencode run` (B); Claude Opus is only the
  fallback for a failed slot (or a third reviewer with `--opus`; `--no-deepseek` keeps the diff away from a
  third party). Scope is the whole branch (`git merge-base origin/main HEAD`), an outbound secret guard runs
  before any external send, the verdict is recomputed from the typed checks and an unparsable reviewer output
  fails closed (never NICE). `agy` is kept as an optional fallback. Verified live: `opencode run` needs the
  message before `-f`, an absolute `-f` path, an empty `--dir` (no sandbox flag exists) and the reply is the
  `.type=="text"` events of `--format json`.

## 2.2.6 - 2026-09-13

### Fixed

- `/santa-loop` Reviewer B: Gemini CLI access was revoked for individual accounts, so it's replaced
  with Antigravity (`agy`). Verified live: correct invocation is `agy --print="$PROMPT" --output-format
  json --model gemini-3.1-pro-high --sandbox` with a 3-attempt retry loop (the account eligibility
  gate is flaky, not binary — ~2/3 failure rate observed across identical back-to-back calls,
  confirmed independently by two accounts), an explicit no-tools instruction appended to the prompt
  (without it, `agy` sometimes tries `ListDir`/`read_file` on its own and headless mode silently
  denies the call, returning `status: SUCCESS` with an empty `response`), and `printf '%s\n' "$RESULT"`
  instead of `echo` before piping through `jq` (zsh mangles the JSON's embedded backslash escapes via
  `echo`, causing intermittent parse failures independent of `agy` itself).

## 2.2.5 - 2026-09-13

### Fixed

- `continuous-learning-v2` observer analysis was failing ~95% of cycles: `ECC_OBSERVER_TIMEOUT_SECONDS`
  defaulted to 120s, but the watchdog killed the majority of cycles outright (SIGTERM, ~66% of ~1000
  failed cycles in production, always at the 500-line-capped batch, with zero log progress before the
  kill). Raised the default to 240s. Separately, `max_turns`'s auto-scale floor of 20 was still too low
  for small batches with several 3+-occurrence patterns (~33% of failures, "Reached max turns (20)" the
  single most common failure value) — raised the floor to 30, including the `ECC_OBSERVER_MAX_TURNS`
  sanitize/fallback path which still hardcoded the old floor.

## 2.2.4 - 2026-09-12

### Changed

- `/santa-loop` reviewer verdicts are now typed disagreement (`AGREE` / `DISAGREE_EVIDENCE` /
  `DISAGREE_CONCERN`) instead of plain PASS/FAIL per criterion, per recommendation #3 of
  `docs/ai-agent-verification-tooling-research-2026-09-12.md` (neopadel repo) — independently
  reinforced by three unrelated projects' convergence on typed verdicts. Only `DISAGREE_EVIDENCE`
  (a stated concrete failure) blocks the loop; `DISAGREE_CONCERN` (a subjective/stylistic worry with
  no concrete evidence) is surfaced in the final report as advisory and never gates NICE/NAUGHTY.

## 2.2.3 - 2026-09-12

### Fixed

- `/santa-loop` Reviewer B's Codex invocation hardcoded `-m gpt-5.4`, which fails outright
  (`the 'gpt-5.4' model is not supported when using Codex with a ChatGPT account`, HTTP 400) on a
  ChatGPT-account-authenticated Codex CLI — confirmed live by actually running Reviewer B end-to-end
  against a real file. Now omits `-m` and lets Codex use its own default model, which returns a valid
  structured verdict; documented that API-key auth may support an explicit `-m` if desired.

## 2.2.2 - 2026-09-12

### Fixed

- `/santa-loop` no longer auto-pushes on a NICE verdict (`git push -u origin HEAD` ran unconditionally in Step 6) — it now presents the verdict and requires explicit user confirmation before pushing, matching the "never push without fresh confirmation" convention the rest of the toolkit already follows elsewhere.

## 2.2.0 - 2026-08-25

### Added

- Guided, manifest-driven setup across supported harnesses, with exact install-state ownership, health checks, repair, and uninstall workflows.
- Native Antigravity 2.0 installation under `.agents/`, including rules, workflows, skills, and adapted agents, plus a cross-platform installation guide.
- New workflow and operator capabilities including the Itô skill family, an experimental Nasiko CLI lifecycle bridge, multi-model council review, dev-team collaboration, agent evaluation, living-docs governance, secure terminal opening, and TasteForge multimodal workflows.
- A thin Pi adapter and expanded cross-harness support, release artifact lifecycle testing, Docker-based CLI testing, and stronger Python validation.

### Changed

- Default MCP connector set reduced to a single connector (`chrome-devtools`) per the new connector policy (`docs/MCP-CONNECTOR-POLICY.md`). The six previous defaults (`github`, `context7`, `exa`, `memory`, `playwright`, `sequential-thinking`) were retired after the June 2026 audit: their jobs are covered by skills wrapping CLIs/REST APIs (`github-ops`, `documentation-lookup`, `exa-search`, e2e skills) or by harness-native features (memory, extended thinking, web search). All six remain opt-in via `mcp-configs/mcp-servers.json`.
- OpenCode home installs now use its canonical `~/.config/opencode` location, safely discover and migrate unchanged ECC-managed files from legacy `~/.opencode` installs, and preserve modified legacy files for review. Bundled agents inherit the model selected by the user instead of pinning an Anthropic provider.
- `skill-comply` is now part of the install manifest and npm distribution, with generated Python caches excluded from both install and package surfaces.
- Release automation now verifies the tag is exactly on `origin/main`, fails closed on npm registry errors, tests the exact packed artifact across Linux, macOS, and Windows, publishes stable versions to a staging dist-tag, verifies registry bytes before promoting `latest`, creates the GitHub Release after promotion, and uses reviewed release notes.

### Fixed

- `ecc memory` writes and `--body-file` reads failed on Windows under Node 22.12-22.16 and 24.0-24.1. libuv resolved path-based `stat()`/`lstat()` through `GetFileInformationByName` without setting the volume serial, while `fstat()` reported it, so the memory vault's TOCTOU guard rejected every operation. Fixed upstream in libuv 1.51.0; the guard no longer depends on the runtime's patch level. The guard's stat calls now request `BigInt` values, so Windows file IDs past `Number.MAX_SAFE_INTEGER` can no longer collapse two distinct files into one identity.
- Selective reinstall now merges the prior ownership ledger, so later module additions do not orphan files from earlier installs and uninstall removes the complete managed surface.
- Legacy Codex sync uninstall now uses ownership evidence, preserves user files, and requires an explicit opt-in for weaker marker-only cleanup.
- The experimental Nasiko CLI lifecycle bridge now recovers locks only after confirming the recorded owner is dead, preserves replacement locks, strictly rejects malformed tar sizes, padding, terminators, and trailing data, and fails uninstall when staged files remain.
- Hook, plan-canvas, session, memory, observer, skill-evolution, Discord delivery, and Windows compatibility regressions fixed across the runtime.

### Release audit

- Audited the complete delta from `v2.1.0`: 108 commits across 530 files, with 40,299 insertions and 4,679 deletions on the pre-release baseline.
- The release gate installs and exercises the exact npm archive, including cumulative ownership, doctor, drift detection, repair, uninstall, and user-file preservation.

## 2.0.0 - 2026-06-09

### Added

- Discord community launch: server + GitHub PR/issue/release feed, `release-announce.yml` workflow (announce + pin + Discussions cross-post), and a dependency-free community bot (`scripts/discord/ecc-bot.mjs`) with `/ecc`, `/help`, `/skill`, `/docs`, `/release`.
- `orch-*` orchestrator skill family and dynamic workflow team orchestration.
- `kubernetes-patterns` skill, worktree-lifecycle service, MCP inventory (`ecc.mcp.v1`), codex-worktree and opencode session adapters.

### Fixed

- Plugin hooks silently no-oped on Node 21+ (`require.main` undefined under `node -e`).
- Windows reliability: `CLAUDE_PLUGIN_ROOT` normalization, stdin prompt passing, symlink/chmod test guards.
- Session-end `$`-sequence corruption, project-detect boundary matching, install manifest gaps, corrupted legacy shim truncation.

### Changed

- Version graduated to 2.0.0 stable across package, plugin, marketplace, OpenCode, and agent metadata.
- Smaller default OpenCode install surface; `rules/zh` removed from the always-loaded default install.

## 2.0.0-rc.1 - 2026-04-28

### Highlights

- Adds the public ECC 2.0 release-candidate surface for the Hermes operator story.
- Documents ECC as the reusable cross-harness substrate across Claude Code, Codex, Cursor, OpenCode, and Gemini.
- Adds a sanitized Hermes import skill surface instead of publishing private operator state.

### Release Surface

- Updated package, plugin, marketplace, OpenCode, agent, and README metadata to `2.0.0-rc.1`.
- Added `docs/releases/2.0.0-rc.1/` with release notes, social drafts, launch checklist, handoff notes, and demo prompts.
- Added `docs/architecture/cross-harness.md` and regression coverage for the ECC/Hermes boundary.
- Kept `ecc2/` versioning independent for now; it remains an alpha control-plane scaffold unless release engineering decides otherwise.

### Notes

- This is a release candidate, not a GA claim for the full ECC 2.0 control-plane roadmap.
- Prerelease npm publishing should use the `next` dist-tag unless release engineering explicitly chooses otherwise.

## 1.10.0 - 2026-04-05

### Highlights

- Public release surface synced to the live repo after multiple weeks of OSS growth and backlog merges.
- Operator workflow lane expanded with voice, graph-ranking, billing, workspace, and outbound skills.
- Media generation lane expanded with Manim and Remotion-first launch tooling.
- ECC 2.0 alpha control-plane binary now builds locally from `ecc2/` and exposes the first usable CLI/TUI surface.

### Release Surface

- Updated plugin, marketplace, Codex, OpenCode, and agent metadata to `1.10.0`.
- Synced published counts to the live OSS surface: 38 agents, 156 skills, 72 commands.
- Refreshed top-level install-facing docs and marketplace descriptions to match current repo state.

### New Workflow Lanes

- `brand-voice` — canonical source-derived writing-style system.
- `social-graph-ranker` — weighted warm-intro graph ranking primitive.
- `connections-optimizer` — network pruning/addition workflow on top of graph ranking.
- `customer-billing-ops`, `google-workspace-ops`, `project-flow-ops`, `workspace-surface-audit`.
- `manim-video`, `remotion-video-creation`, `nestjs-patterns`.

### ECC 2.0 Alpha

- `cargo build --manifest-path ecc2/Cargo.toml` passes on the repository baseline.
- `ecc-tui` currently exposes `dashboard`, `start`, `sessions`, `status`, `stop`, `resume`, and `daemon`.
- The alpha is real and usable for local experimentation, but the broader control-plane roadmap remains incomplete and should not be treated as GA.

### Notes

- The Claude plugin remains limited by platform-level rules distribution constraints; the selective install / OSS path is still the most reliable full install.
- This release is a repo-surface correction and ecosystem sync, not a claim that the full ECC 2.0 roadmap is complete.

## 1.9.0 - 2026-03-20

### Highlights

- Selective install architecture with manifest-driven pipeline and SQLite state store.
- Language coverage expanded to 10+ ecosystems with 6 new agents and language-specific rules.
- Observer reliability hardened with memory throttling, sandbox fixes, and 5-layer loop guard.
- Self-improving skills foundation with skill evolution and session adapters.

### New Agents

- `typescript-reviewer` — TypeScript/JavaScript code review specialist (#647)
- `pytorch-build-resolver` — PyTorch runtime, CUDA, and training error resolution (#549)
- `java-build-resolver` — Maven/Gradle build error resolution (#538)
- `java-reviewer` — Java and Spring Boot code review (#528)
- `kotlin-reviewer` — Kotlin/Android/KMP code review (#309)
- `kotlin-build-resolver` — Kotlin/Gradle build errors (#309)
- `rust-reviewer` — Rust code review (#523)
- `rust-build-resolver` — Rust build error resolution (#523)
- `docs-lookup` — Documentation and API reference research (#529)

### New Skills

- `pytorch-patterns` — PyTorch deep learning workflows (#550)
- `documentation-lookup` — API reference and library doc research (#529)
- `bun-runtime` — Bun runtime patterns (#529)
- `nextjs-turbopack` — Next.js Turbopack workflows (#529)
- `mcp-server-patterns` — MCP server design patterns (#531)
- `data-scraper-agent` — AI-powered public data collection (#503)
- `team-builder` — Team composition skill (#501)
- `ai-regression-testing` — AI regression test workflows (#433)
- `claude-devfleet` — Multi-agent orchestration (#505)
- `blueprint` — Multi-session construction planning
- `everything-claude-code` — Self-referential ECC skill (#335)
- `prompt-optimizer` — Prompt optimization skill (#418)
- 8 Evos operational domain skills (#290)
- 3 Laravel skills (#420)
- VideoDB skills (#301)

### New Commands

- `/docs` — Documentation lookup (#530)
- `/aside` — Side conversation (#407)
- `/prompt-optimize` — Prompt optimization (#418)
- `/resume-session`, `/save-session` — Session management
- `learn-eval` improvements with checklist-based holistic verdict

### New Rules

- Java language rules (#645)
- PHP rule pack (#389)
- Perl language rules and skills (patterns, security, testing)
- Kotlin/Android/KMP rules (#309)
- C++ language support (#539)
- Rust language support (#523)

### Infrastructure

- Selective install architecture with manifest resolution (`install-plan.js`, `install-apply.js`) (#509, #512)
- SQLite state store with query CLI for tracking installed components (#510)
- Session adapters for structured session recording (#511)
- Skill evolution foundation for self-improving skills (#514)
- Orchestration harness with deterministic scoring (#524)
- Catalog count enforcement in CI (#525)
- Install manifest validation for all 109 skills (#537)
- PowerShell installer wrapper (#532)
- Antigravity IDE support via `--target antigravity` flag (#332)
- Codex CLI customization scripts (#336)

### Bug Fixes

- Resolved 19 CI test failures across 6 files (#519)
- Fixed 8 test failures in install pipeline, orchestrator, and repair (#564)
- Observer memory explosion with throttling, re-entrancy guard, and tail sampling (#536)
- Observer sandbox access fix for Haiku invocation (#661)
- Worktree project ID mismatch fix (#665)
- Observer lazy-start logic (#508)
- Observer 5-layer loop prevention guard (#399)
- Hook portability and Windows .cmd support
- Biome hook optimization — eliminated npx overhead (#359)
- InsAIts security hook made opt-in (#370)
- Windows spawnSync export fix (#431)
- UTF-8 encoding fix for instinct CLI (#353)
- Secret scrubbing in hooks (#348)

### Translations

- Korean (ko-KR) translation — README, agents, commands, skills, rules (#392)
- Chinese (zh-CN) documentation sync (#428)

### Credits

- @ymdvsymd — observer sandbox and worktree fixes
- @pythonstrup — biome hook optimization
- @Nomadu27 — InsAIts security hook
- @hahmee — Korean translation
- @zdocapp — Chinese translation sync
- @cookiee339 — Kotlin ecosystem
- @pangerlkr — CI workflow fixes
- @0xrohitgarg — VideoDB skills
- @nocodemf — Evos operational skills
- @swarnika-cmd — community contributions

## 1.8.0 - 2026-03-04

### Highlights

- Harness-first release focused on reliability, eval discipline, and autonomous loop operations.
- Hook runtime now supports profile-based control and targeted hook disabling.
- NanoClaw v2 adds model routing, skill hot-load, branching, search, compaction, export, and metrics.

### Core

- Added new commands: `/harness-audit`, `/loop-start`, `/loop-status`, `/quality-gate`, `/model-route`.
- Added new skills:
  - `agent-harness-construction`
  - `agentic-engineering`
  - `ralphinho-rfc-pipeline`
  - `ai-first-engineering`
  - `enterprise-agent-ops`
  - `nanoclaw-repl`
  - `continuous-agent-loop`
- Added new agents:
  - `harness-optimizer`
  - `loop-operator`

### Hook Reliability

- Fixed SessionStart root resolution with robust fallback search.
- Moved session summary persistence to `Stop` where transcript payload is available.
- Added quality-gate and cost-tracker hooks.
- Replaced fragile inline hook one-liners with dedicated script files.
- Added `ECC_HOOK_PROFILE` and `ECC_DISABLED_HOOKS` controls.

### Cross-Platform

- Improved Windows-safe path handling in doc warning logic.
- Hardened observer loop behavior to avoid non-interactive hangs.

### Notes

- `autonomous-loops` is kept as a compatibility alias for one release; `continuous-agent-loop` is the canonical name.

### Credits

- inspired by [zarazhangrui](https://github.com/zarazhangrui)
- homunculus-inspired by [humanplane](https://github.com/humanplane)
