# Changelog

Notable user-visible changes to core (formerly bopen-tools) are documented here. This project
uses patch releases for normal development work; Claude Code and Codex plugin
manifests share the same release version.

## Unreleased

### Fixed

- chrome-cdp `click` works with selectors that contain a single quote, such
  as `input[name='email']`. The selector was pasted raw into a single-quoted
  string in the page script, so the script failed to parse and nothing was
  clicked, even when the element existed.

## [1.1.183] - 2026-12-21

Core 1.1.183, orchestra 0.1.39, creative 0.1.18. Claude Opus 5.6 and Claude
Sonnet 5.6 replace Opus 5.5 and Sonnet 5.5 everywhere a model is chosen.
Haiku 5.5 is still the current Haiku and stays.

### Changed

- `scripts/check-model-drift.py` approves `claude-opus-5-6` and
  `claude-sonnet-5-6` in place of the 5.5 ids, and every line it reported now
  names the 5.6 id: the Coordinator tier map, the default `models.worker` in
  `settings.json`, `detect-harness.sh`, `workflow-schema.ts`, the advisor,
  software-factory, wave-coordinator and visual-coordinator skills, the agent
  roster, the benchmark scripts and the promo-video gate logger.
- Opus 5.6 takes the same thinking and tool-choice settings as Opus 5.5.
  Sonnet 5.6 refuses `between_tools` and disabled thinking and defaults to
  `medium` effort; nothing here sends either, and the Sonnet tier already
  names its effort.
- `agent-builder` 1.7.22 and its Codex adapter are regenerated.

## [1.1.182] - 2026-12-03

Core 1.1.182, brand-rep 0.1.12. bopen.ai accepts up to 20 images per item,
so the carousel guidance drops the 4-image cap (OPL-6959).

### Changed

- `brand-rep:schedule-social-post` 1.0.2: `SKILL.md`,
  `references/x-carousel.md`, and `references/bopen-social-api.md` say
  bopen.ai accepts up to 20 images per item (`media_count` above 20) and that
  every image on one item must share one pixel size (`media_dimensions`). The
  reference says 1024×2048 is the proven size for 2–3 slices, not required,
  and that 4 or more slices need a preview first. The preview section says the
  review page renders any 2 or more images as one swipe strip.
- `social-media-manager` (Alex) 1.0.9 carries the 20-image limit and the
  swipe-strip preview. The Codex adapter is regenerated.
- README: the Alex note says bopen.ai accepts up to 20 images per item.

## [1.1.181] - 2026-11-25

Core 1.1.181, brand-rep 0.1.11. The X carousel guidance now matches how X
lays out organic multi-image posts as of 2026-11-25 (OPL-6848).

### Changed

- `brand-rep:schedule-social-post` 1.0.1: `references/x-carousel.md` states
  that organic posts allow up to 20 photos or videos since 2026-11-12, and
  that any post with 2 or more images renders as a horizontal swipe strip
  since August 2026, with source links. It drops the 3-slice ceiling, the 2×2
  quad, the tall-left triple, and "two formats are verified". 1024×2048 stays
  the proven size for 2–3 slices; 4 or more tall slices are unverified, so the
  reference says to preview first and notes that web may crop past 4:5. It
  separates X Ads Carousels (2–6 cards, one aspect ratio, 5 MB images) from
  split panoramas. `SKILL.md` and `references/bopen-social-api.md` say that
  bopen.ai still rejects more than 4 images per item even though X allows 20.
- `social-media-manager` (Alex) 1.0.8 carries the same carousel rules and
  the bopen.ai 4-image cap. The Codex adapter is regenerated.

## [1.1.180] - 2026-11-11

Core 1.1.180, orchestra 0.1.38, plugin-kit 0.1.11, research 0.1.6, creative
0.1.17, web-dev 0.1.8. This release removes retired model ids from active
files and adds a CI guard so new drift fails the build.

### Changed

- The Martha and account-manager bots call `anthropic/claude-sonnet-5.5` and
  `anthropic/claude-haiku-5.5` through the AI Gateway (were Sonnet 4.6 and
  Haiku 4.5).
- Claudex, the README, and `docs/plugin-context-harness.md` use
  `gpt-6.1-sol`. The claudex setup uses `gpt-6-sol` only when the proxy lists
  no 6.1, tells the user, and switches the alias once 6.1 is listed.
- gemskills references move to 0.0.72: `gpt-image-2.6-sunburst` is the
  default for finals and `gpt-image-2.6-flare` is for drafts. This changes the
  front desk, designer, audio-specialist, promo-video-pipeline, the setup pack
  catalog, and the README.
- The benchmark-skills skill and `benchmarks/NOTES.md` stop advising
  `temperature=0`, because current Claude models reject sampling parameters.
  They name `claude-haiku-5-5` as the default model. The humanize sales
  reference says its sampling settings apply only to models that accept them.
- x-research no longer names `grok-4.5`. Its pin example is `grok-4.7`.

### Fixed

- The `tierEffort` JSDoc now states that the fallback picks a lower effort
  only when the lane lists one.
- The `mainNodeId` JSDoc said a legacy `grok-4.6` main session skips the
  credit gate. The code applies the gate to every Grok main.
- x-research could still send Grok 4.6: automatic selection took the newest
  dated catalog entry, and a pin took any available id. The selector now has a
  `grok-4.7` floor on both paths and fails instead of sending an older model.
  The persona scan passed `XAI_RESEARCH_MODEL` to xAI unchecked; it now uses
  the same selector, which also picks the newest model when the variable is
  unset. Selection runs after the four-hour cache check, so a catalog outage
  still returns a fresh cached scan.
- On Linux the persona scan never used its cache: GNU `stat -f` printed
  filesystem details before failing, and that text broke the cache-age
  arithmetic. The scan now tries the GNU and BSD `stat` forms separately and
  treats unreadable output as a stale cache.

### Added

- `scripts/check-model-drift.py` runs in CI. Claude ids must match the tier
  map, and GPT, Grok, GPT Image, and Gemini ids below the current versions
  fail. Deliberate mentions (bans, legacy acceptance, upstream defaults) are
  pinned in `scripts/model-drift-baseline.json` by id and a hash of the whole
  line. Rewriting a ban into an instruction fails even when the number of
  mentions stays the same. The GPT Image, Grok, and Gemini patterns also catch
  an id that ends a sentence (`grok-4.6.`).
- CI runs the x-research selector and persona scan tests, including their Grok
  4.6 rejection cases.

### Not checked live

- No live request ran against the new gateway slugs or a CLIProxyAPI account
  that lists `gpt-6.1-sol`. The slugs match the AI Gateway catalog.

## [1.1.179] - 2026-11-11

Core 1.1.179, orchestra 0.1.37, review 0.1.27. This release reverses the
Fable ban from #101 on the owner's instruction: Claude Fable 5.2 is now the
planning and advisory tier.

### Changed

- Model tier map, stated once in `coordinator` ("Select a lane") and mirrored
  in agent-builder, the agent roster, `cli-dispatch.md`, software-factory, the
  Visual Coordinator canvas, and the README: `claude-fable-5-2` (high) plans and advises,
  `claude-opus-5-5` (high) is the default implementation worker,
  `claude-sonnet-5-5` (medium) and `claude-haiku-5-5` (low) are explicit
  per-unit step-downs, and `gpt-6.1-sol` (xhigh) gives the read-only review
  verdict. Every dispatch names its model and effort; `claude -p` examples
  now pass `--effort`. Any Fable id other than `claude-fable-5-2` (Fable 5.1
  and earlier), GPT-5.5/5.6, and Grok 4.6 stay out of policy; the bare `fable`
  alias is refused wherever a full id can be written. Grok 4.7 stays a last
  resort. `claude-fable-5-2` is not dispatched as a coding worker.
- The Visual Coordinator now staffs steps from the tier map: "New step", the
  seeded Build step, restaffed workers, and seeded steps without an effort
  start at `high` (was `medium`); reviewers stay at `xhigh`. Changing a step's
  lane now sets the step to its tier effort instead of the lane's first listed
  effort (which could be `low`). For a new step or a lane change, a lane that
  does not list the tier effort gets its highest listed effort below it, or
  its lowest listed effort if none is below. The canvas guides' Opus
  shell-out examples pass `--effort high`.
- Review default moves from `gpt-6-sol` to `gpt-6.1-sol` across Coordinator,
  wave-coordinator, software-factory, the Visual Coordinator canvas,
  `run-opencode-review.sh`, Codex Security, code-auditor, security-ops, and
  hunter-skeptic-referee. `gpt-6-sol` is still accepted where a lane or
  account does not list 6.1 yet, and the canvas prefers 6.1 regardless of
  list order.
- Advisor default is `claude-fable-5-2` at high effort (`BOPEN_ADVISOR_MODEL`
  in `settings.json`, the Claude CLI channel, native advisor, and the canvas
  guide); `claude-opus-5-5` is the approved cheaper alternative. The Codex
  advisor channel accepts `gpt-6.1-sol` or `gpt-6-sol`.
- The shared shell policy (`model-policy.sh`) and the Visual Coordinator
  admit exactly `claude-fable-5-2`. The canvas accepts it as the main session
  or a dispatched coordinator, rejects it as a builder with a "plans and
  advises" message, and accepts explicit Sonnet 5.5 or Haiku 5.5 builders
  without ever defaulting to them. A Grok alias named for one Sol id that runs
  the other is flagged as a substitution.
- `review:architecture-reviewer` runs on `claude-fable-5-2` at `effort: high`
  and reads small areas directly instead of always delegating. It is the
  Skeptic stage of `/bug-hunt` and hunter-skeptic-referee, so that stage now
  runs on Fable 5.2 instead of Opus, which changes its cost; Sol still gives
  the review verdict.
- Advisor: when `claude-fable-5-2` is unavailable or rejected, the consult
  runs on `claude-opus-5-5` and the report names the downgrade. A Claude main
  whose subagent tool accepts only aliases uses the Claude CLI channel, which
  pins the full id. The Codex channel is offered for a different model's view
  and runs only after the user selects it.
- `cli-dispatch.md` gives the read-only form of a Fable plan or advice run
  (`--permission-mode plan --tools "Read,Grep,Glob"`); its only `claude -p`
  template is the write form for implementation units.
- Coordinator states that every model is chosen by name: no host Auto or
  default-picker model and no Composer or other Cursor flagship model, while
  Claude's `inherit` (the main session's own chosen model) stays allowed.
- agent-builder and the agent roster restate the hard model rule as the tier
  list; the roster lists architecture-reviewer on Fable 5.2.

### Fixed

- HammerTime's verifier defaulted to the retired `claude-haiku-4-5-20251001`.
  It now uses `claude-haiku-5-5` at low effort with room for a thinking block,
  and reads the first text block instead of `content[0]`, which failed open
  whenever a reply led with thinking.
- The skill benchmark judge defaulted to the retired Haiku 4.5 and sent
  `temperature: 0`, which current Claude models reject. It now defaults to
  `claude-haiku-5-5` and sends no sampling, thinking, or forced tool params.
- A drift test ties the advisor fallbacks in the Claude CLI channel and the
  canvas guide to the `settings.json` default.
- Synchronized the Claude and Codex core manifests at 1.1.179.
- The shell policy and the canvas applied the Fable 5.2 exception to the whole
  id, so `claude-fable-5-1/claude-fable-5-2` passed both. Every path segment
  that names Fable must now be exactly `claude-fable-5-2`. The shell policy
  splits segments with parameter expansion, so the check needs no temporary
  file on Bash 3.2.
- Both policies matched GPT-5.5, GPT-5.6, and Grok 4.6 only before `-` or the
  end of the id, so `gpt-5.5:free` and `openrouter/openai/gpt-5.6:free`
  passed. Any non-alphanumeric delimiter now counts.
- An OpenCode `provider.<id>.models.<key>.id` override could make
  `openai/gpt-6.1-sol` call `gpt-5.5` or the legacy `gpt-6-sol` while
  `run-opencode-review.sh` and the canvas accepted it. The wrapper now refuses
  any override that sends a different API id; the detector reports overrides
  as `opencode_model_ids`, and the canvas refuses those models.
- The canvas checked only Sol-named Grok aliases for substitution, so a Grok
  alias named `claude-fable-5-2` that ran Opus exported work labeled Fable.
  An alias named for any pinned id (Fable, Opus, Sonnet, Haiku, either Sol
  id) must now run that id.
- Skill benchmark arms and the `claude -p` judge fallback ran without
  `--effort`. Every dispatch now pins one: `--effort` or `BENCHMARK_EFFORT`,
  else the tier default (Haiku low, Sonnet medium, others high). The effort is
  part of the cache key and the report, and preflight requires the CLI flag.
- A `--skill` benchmark run merged into `benchmarks/latest.json` kept other
  skills' results but labeled the aggregate with the latest run's model. The
  aggregate `model` and `effort` are now each `mixed` unless every merged
  skill records the run's value; per-skill entries are unchanged. Results
  published before this release record no effort, so the aggregate effort
  reads `mixed` until those skills are rerun.
- `model-policy.sh` read an id it could not lowercase as in policy. It now
  refuses it.

## [1.1.178] - 2026-11-04

### Added

- Added `customer-support` agent (display **Rhaja (Mike)**) for Slack
  customer support triage/drafts; updated front-desk Team Directory +
  COMPANY.org graph + agent-roster.
- Synchronized the Claude and Codex core manifests at 1.1.178.

## [1.1.177] - 2026-09-30

### Fixed

Pre-promotion fixes from the Sol review of the dev to master promote. Core
1.1.177, creative 0.1.16.

- `promo-video-pipeline` 0.0.9: `hf-api --body-file` refuses a symlink and
  resolves the file's real directory, so a planted link cannot send a file
  from outside the working directory to Higgsfield. The launcher drops the
  `Write(./**)` allow rule, which Claude Code ignores; `Edit(./**)` already
  covers the editing tools and `run.jsonl` stays denied.
- README and the `hf-api` header describe the single-shot per-second rule
  instead of "any numeric duration".
- CHANGELOG: entries 1.1.163 to 1.1.176 carry release dates. Promo
  0.0.1/0.0.2 and the factory-worker fix move to 1.1.170, the duplicate jev
  lines are dropped (they live in 1.1.166), and the older unversioned block
  that already reached master is labelled as such.

## [1.1.176] - 2026-09-30

### Fixed

Sixth round of Sol review fixes. Core 1.1.176, creative 0.1.15.

- `promo-video-pipeline` 0.0.8: `hf-api` prices a request per second only
  when the body has a single top-level `duration` and no multi-shot fields.
  Kling 3.0 multi-shot requests (`multi_prompt`, `multi_shots`) bill the sum
  of shot durations, so they now book the model's ceiling.
- A 4xx on a retry that follows a timeout or 5xx now keeps the reservation
  booked, since the first attempt may already have billed.
- Budget checks in `hf-api` and `gate-logger.sh` allow an exact fit
  (for example 0.1 x 3 against 0.3) instead of refusing on float rounding.
- The detach helper treats a failed Perl `POSIX::setsid()` (which returns
  -1) as an error. The `prices.json` docs say `usd_per_second` must be the
  most expensive variant's rate.

## [1.1.175] - 2026-09-30

### Fixed

Fifth round of Sol review fixes. Core 1.1.175, creative 0.1.14, orchestra
0.1.36, review 0.1.26.

- `promo-video-pipeline` 0.0.7: `hf-api` calls `https://api.higgsfield.ai`,
  the host in Higgsfield's authentication docs. Each `prices.json` entry
  needs a positive `usd_ceiling` (the model's most expensive variant) and
  may add a positive `usd_per_second`, which prices a request by its
  `duration` up to the ceiling. Any other price is refused. A generate
  reserves its cost in the ledger before the call and sends the reservation
  as the `Idempotency-Key`. A 2xx with a request id books the spend, a 4xx
  releases the reservation, and a timeout or 5xx is retried with the same
  key; if it stays ambiguous the reservation stays booked, since Higgsfield
  may have charged it. The launcher starts its session with `setsid`, or
  with `perl` or `python3` where `setsid` is missing (stock macOS).
  `gate-logger.sh` trips on a Claude Code `model_refusal_fallback` event and
  on any assistant message whose model is not `claude-opus-5-5`.
- `coordinator` 0.0.25: `run-opencode-review.sh` refuses any allow or ask
  rule after the reviewer's deny-all rule other than read, grep, glob, and
  list, so a wildcard grant such as `"evil_*": "allow"` is caught although
  MCP tools never appear in `opencode debug agent`. It runs only
  `openai/gpt-6-sol` or `openai/gpt-6-astra` (or their `openrouter/openai/`
  ids) at `--variant xhigh`. OpenCode's built-in default plugins stay on and
  are documented: they are provider sign-in loaders, and turning them off
  removes ChatGPT sign-in for OpenAI.
- `visual-coordinator` 0.1.17: the detector reads OpenCode's managed
  settings, `OPENCODE_CONFIG_CONTENT`, `OPENCODE_CONFIG_DIR`, and
  `OPENCODE_CONFIG` when it reports provider hosts for the main session.
  The canvas exports an OpenCode review only for an approved review model
  at xhigh.
- `code-auditor` 1.4.26: the Sol review summarizes only benchmark data (JSON
  or JSONL that parses, under `benchmarks/` or a `GENERATED` directory
  glob). JSON under `fixtures/`, `results/`, or `baselines/` is reviewed.

## [1.1.174] - 2026-09-30

### Fixed

Fourth round of Sol review fixes. Core 1.1.174, creative 0.1.13, orchestra
0.1.35, review 0.1.25.

- `visual-coordinator` 0.1.16 / `coordinator` 0.0.24: an OpenCode read-only
  review exports only through the shipped `run-opencode-review.sh`. At
  dispatch it turns off project config and plugins in the task worktree,
  pins a primary `bopen-review` agent inline, and runs `opencode debug agent`
  there. The run starts only when the resolved agent denies every edit,
  shell, task, and web permission, enables no tool beyond read, grep, glob,
  and list (so no MCP or custom tool), and the model's provider uses its
  official host and package. The detector parses JSONC configs, including
  the default `opencode.jsonc`, and reports each provider's host. An
  OpenCode main session on Sol or Opus is accepted only on the official
  host.
- `run-grok-worker.sh` shares the model policy check with the coordinator,
  so an id or config alias that resolves to GPT-5.5, GPT-5.6, Grok 4.6, or
  Fable is refused.
- `promo-video-pipeline` 0.0.6: `gate-logger.sh` snapshots the sha256 of
  `hf-api`, `prices.json`, and `budget` at start and keeps read-only copies.
  `hf-api` checks its own sha256 and both files against that snapshot on
  every generate and prices only from the gate's copies. The launcher runs
  the model in the Claude Code OS sandbox with no network and no access to
  `~/.hf-api`, loads no settings besides its own, and refuses to start when
  the key is visibly exposed. The tripwire matches names with shell quotes
  removed. `gate-logger.sh` starts on macOS (no `head -c 0` or
  `realpath -m`).
- `code-auditor` 1.4.25: the lockfile key-lines tier keeps Yarn Berry
  `resolution` lines, Composer `shasum`, flake `rev` and `narHash`, npm
  `hasInstallScript`, Gemfile version lines, and added dependency entries.
- `codex-security`: the pre-commit recipe removes its hook on any failed
  step before the pin is verified. The workspace-write `codex exec` example
  in `harness-capabilities.md` pins its model.

## [1.1.173] - 2026-09-30

### Fixed

Third round of Sol review fixes. Core 1.1.173, creative 0.1.12, orchestra
0.1.34, review 0.1.24.

- `code-auditor` 1.4.24: the Sol review recipe never summarizes lockfiles or
  source maps. A lockfile diff is reviewed in full when it fits; otherwise
  its changed lines are sent with exact `@@` headers, then only the changed
  lines that carry a name, version, resolved, integrity, or source key. If
  even that does not fit, the run stops with no verdict. Only JSONL and JSON
  under data directories are summarized.
- `promo-video-pipeline` 0.0.5 ships the `hf-api` wrapper. It checks the
  armed gate and the budget ledger under a lock before every paid generate,
  books each accepted request, and refunds failed, NSFW, and cancelled ones.
  `gate-logger.sh` arms only when the wrapper on PATH has the same sha256 as
  the shipped one, and any tool call that names `higgsfield.ai` trips the gate.
- `visual-coordinator` 0.1.15: the observed main session is held to the same
  model policy as dispatched steps. Fable ids, GPT-5.5, GPT-5.6, Grok 4.6
  (including `xai/grok-4.7` aliases that resolve to it), `grok-4.7` without
  credit pressure, and Sol or Opus aliases on a look-alike host are rejected,
  and the card shows the resolved model. The legacy Grok 4.6 main exemption
  is removed. An OpenCode reviewer exports only when the detector reads every
  definition of `BOPEN_OPENCODE_READONLY_AGENT` and each denies edit, bash,
  and task with no write-capable tool allowed; otherwise the detector reports
  `opencode_read_only_problem` and the reviewer is omitted with that reason.
- `codex-security`: the pre-commit hook recipe pins the installed hook to
  `--model gpt-6-sol --effort xhigh` and verifies the result, removing the
  hook when the pin does not apply.
- Tests: the Grok wrapper test runs under the test interpreter and skips
  without `tomllib`/`tomli`.

## [1.1.172] - 2026-09-30

### Fixed

Second round of Sol review fixes. Core 1.1.172, creative 0.1.11, orchestra
0.1.33, review 0.1.23.

- `code-auditor` 1.4.23: the Sol review recipe summarizes only data files
  that pass a content check (JSONL rows that parse, known lockfiles with
  their generator marker, source maps, and parseable JSON under data
  directories or a `GENERATED` glob). Code, scripts, prose, and config JSON
  are always reviewed, whatever `GENERATED` says; an oversized one stops the
  run. Each piece of a split hunk now carries its own exact `@@` range.
- `promo-video-pipeline` 0.0.4: the launcher checks `hf-api capabilities`
  against the documented contract and requires `hf-api generate --probe` to
  refuse while no gate is armed; its exit and signal traps kill the run and
  the gate. `gate-logger.sh` runs under `set -e`, disarms and kills the run
  on any unexpected exit or INT/TERM/HUP, and matches protected names only as
  whole path tokens (a key named `key` no longer trips on `keyframes/`). The
  delivery export fits portrait masters inside 1080x1920 so no frame exceeds
  H.264 level 4.1.
- `security-ops` 1.0.13 and the `codex-security` references pin
  `gpt-6-sol` at `xhigh` for scans, CI, the SDK (`codexOverrides`),
  `bulk-scan`, `validate`, and `patch`; `cli-reference` states the real
  `gpt-5.6-sol` default.
- `advisor` 0.0.13: the Claude CLI channel checks `BOPEN_ADVISOR_MODEL`
  against an allowlist (`claude-opus-5-5`) and rejects any Fable ID; the
  Codex channel accepts only `gpt-6-sol` and pins `xhigh`.
- `visual-coordinator` 0.1.14: Codex exports put `--ask-for-approval never`
  before `exec`; `~/` worktree paths expand through `$HOME`; Grok exports
  bind the approved provider and target, and `run-grok-worker.sh`
  (`coordinator` 0.0.23) refuses when `config.toml` has moved the id. Sol and
  Opus match only the bare id on Claude and Codex, owner-qualified ids on
  OpenCode, and Grok aliases whose provider and target match. Extra
  coordinators are held to the Opus pin, qualified Grok ids must resolve
  through `config.toml`, and OpenCode reviews are staffed only with a
  detected read-only agent (`BOPEN_OPENCODE_READONLY_AGENT`).

## [1.1.171] - 2026-09-30

### Fixed

Sol review fixes. Core 1.1.171, creative 0.1.10, orchestra 0.1.32, review
0.1.22.

- `creative:promo-video-pipeline` 0.0.3 ships `scripts/gate-logger.sh` and
  makes it a hard precondition. The launcher stops unless the gate reports
  `ready`; the gate arms `hf-api generate` only after the `init` event shows
  `claude-opus-5-5` with 0 MCP servers and 0 skills, and kills the run on
  early tool calls, a changed wrapper, a rewritten ledger, Higgsfield spend
  over the `~/.hf-api/budget` cap, or tool calls naming the key, ledger,
  wrapper, or API host. File tools are scoped to the working directory with
  the wrapper state denied.
- `visual-coordinator` 0.1.13: changing lane, execution provider, or model
  provider (OpenCode prefix, Grok `base_url` host) clears the disclosure
  approval; the Coordinate card takes only the detector's selected
  `<lane>_default` (or Claude's `inherit`), never a Sol catalog entry; a lane
  missing from `lane_access` is unverified, and `detect-harness.sh` now
  reports every lane; the Grok export removes its prompt temp file on every
  exit.
- `advisor` 0.0.12 / `agent-builder` 1.7.20: removed the Fable advisor
  route; the Claude CLI channel guide is now `claude-cli.md`.
- `prompt-router` keys fire counters by kind and id, so a skill and an agent
  that share an id (`core:front-desk`) no longer exhaust each other.
- `code-auditor` 1.4.22: the Sol review recipe caps each prompt at `CAP`
  bytes (default 800000, at most 900000), summarizes generated fixtures
  instead of slicing them, and splits on file and hunk boundaries with the
  file and `@@` headers repeated in every piece.
- `codex-security` pins `gpt-6-sol` explicitly (`--model` for `scan`,
  `--codex 'model="gpt-6-sol"'` for `validate`); `scan` otherwise defaults
  to `gpt-5.6-sol`.
- The isolated install check pins codex 0.156.1, the minimum the Sol review
  recipe needs.

## [1.1.170] - 2026-09-30

### Added

- `creative:promo-video-pipeline` 0.0.1: motion-graphics promo and showreel
  pipeline. gpt-image-2.5-flare keyframes via `gemskills:generate-image`, an
  approval gate before video spend, a budget-capped headless Claude Opus 5.5
  (`claude-opus-5-5`) edit through the Higgsfield REST API, Suno scoring, beat
  alignment, -14 LUFS loudness, and QuickTime/Discord-safe H.264 exports.
  Creative plugin 0.1.8.

### Fixed

- `creative:promo-video-pipeline` 0.0.2: include the original dynamic
  15-second showreel direction as a reusable base prompt, with the subject
  supplied per request. Preserve a user's full prompt when one exists.
  Creative plugin 0.1.9.
- `scripts/prompts-factory-worker.sh` accepts a git worktree as `repoDir`.
  It tested `[[ -d "$repo_dir/.git" ]]`, but a worktree's `.git` is a file, so
  every run stopped with `BAD_REPO_DIR`. It now requires `.git` to exist as a
  file or directory and asks git (`rev-parse --is-inside-work-tree`, then
  `--show-toplevel` compared with symlinks resolved). A normal checkout, a
  worktree, a submodule, a nested repo, and a symlink to any of them pass. A
  plain or missing directory, a subdirectory of a checkout, a `.git`
  directory, or a bare repo still exits 2 with `BAD_REPO_DIR`. The worker
  unsets inherited `GIT_DIR`, `GIT_WORK_TREE`, and the other git location
  variables at startup, so neither the check nor later git and gh commands
  can be pointed at a different repo. Paths are resolved with `CDPATH=''`,
  so a relative `repoDir` is not redirected or rejected when `CDPATH` is set.
  Covered by `scripts/tests/test_factory_worker_repo_dir.py`, which runs with
  the user's git config isolated, including inherited `GIT_CONFIG_COUNT` /
  `GIT_CONFIG_KEY_n` / `GIT_CONFIG_VALUE_n` overrides.

### Changed

- Orchestra 0.1.31 / Review 0.1.21: `claude-opus-5-5` replaces `gpt-6-sol`
  as the preferred coding worker (Luke's Sep 26 rule supersedes the Sep 23
  one). Code review stays on `gpt-6-sol` or `gpt-6-astra` at `xhigh`, never at
  default reasoning. Coordinator, its host and worker guides, agent-builder,
  the roster policy, software-factory, wave-coordinator, the
  visual-coordinator docs, `BOPEN_WORKER_MODEL`, and the settings docs
  follow the new split. A CloudAgent catalog gap now routes Claude Opus 5.5
  through the Claude Code CLI or Luke's Claude Code desktop harness instead
  of substituting Sol, GPT-5.6, or Grok. The CLI dispatch guide gains a
  `claude -p --model claude-opus-5-5` recipe. Advisor defaults are unchanged.
- Visual coordinator: Build, new, and lane-less worker steps default to
  `claude-opus-5-5` on the first lane that runs it (host, then Claude Code,
  OpenCode, Grok CLI). Review steps default to `gpt-6-sol` at `xhigh` on the
  first lane that runs it (host, then Codex, OpenCode, Grok CLI). Validation
  now rejects any other worker model, Sol included, and accepts Claude Opus
  5.5 builders. The detector ranks OpenCode `claude-opus-5-5` ids with Sol.
- `run-grok-worker.sh` and visual-coordinator messages now describe GPT-5.6
  as out of policy and point credit-gated Grok work at `claude-opus-5-5`.
- Codex Security examples (`scan`, `bulk-scan`, `validate`, `--codex` effort
  override) run at `xhigh`. The cost guidance no longer suggests lowering
  review effort: narrow scope instead (fewer files, a focused diff, fewer
  passes), and under usage-credit pressure narrow further or queue it.
- The Grok worker guide splits read-only research (worker model) from code
  review, which gets its own `gpt-6-sol --effort xhigh` recipe instead of
  inheriting `BOPEN_WORKER_MODEL` at default effort.
- Visual coordinator: changing a step's role in the inspector re-staffs its
  lane, model, provider, effort, and execution from policy (`restaff`),
  clears its disclosure approval, and never gives a former review step write
  access. Changing a step's provider also clears its approval. The detector
  reports `lane_access.claude: "unverified"` because the Claude CLI has no
  offline account check for `claude-opus-5-5`; the lane picker and inspector
  show that state.
- Review never switches models or lowers effort: every review, validate, and
  CI-scan recipe pins `--effort xhigh`, and credit pressure narrows scope or
  queues the review instead of moving it to Grok. The Grok persona guide gets
  a separate `gpt-6-sol --effort xhigh` review lane.
- Visual coordinator: any node with `read-only-review` execution, whatever its
  role, is restaffed onto the review target (`gpt-6-sol` at `xhigh`), must
  validate as a Sol `xhigh` reviewer, and exports as `actor: "reviewer"`.
- Review 0.1.21: `code-auditor` 1.4.21 drops its direct xAI review route
  (`XAI_REVIEW_MODEL`) and takes its verdict from read-only
  `codex exec -m gpt-6-sol` passes at `xhigh` on every review. Its recipe
  diffs against the PR merge-base, slices the whole diff (nothing is
  truncated), and runs one Sol pass per slice, each with the author claims
  and saved scan evidence. The recipe fails closed:
  - Missing or invalid input exits 2. That covers a missing `python3`, a
    `codex` older than 0.156.1 or with an unreadable `--version`, an unset or
    malformed `PR_NUMBER`, `REPO` or `SCAN_DIR`, an empty or invalid `MAX`,
    an unresolvable `BASE_REF` (fetched first when needed), a missing
    merge-base, an empty diff, an unfetchable PR body, and missing scan
    evidence.
  - File names stay NUL-delimited, and a trap removes the `mktemp` run
    directory on every exit, including interrupts.
  - Each pass uses `codex exec --output-schema` with a strict JSON Schema,
    `{"findings": [{severity, file, line, title, detail}]}`, where severity is
    one of `CRITICAL|HIGH|MED|LOW`. `-o`/`--output-last-message` writes the
    final message to a file.
  - One standard-library `python3` step parses that file, validates its
    shape and counts severities. Its `object_pairs_hook` rejects a repeated
    key at any depth, including one whose values are empty containers, so a
    duplicate `findings` key can no longer hide a HIGH. It also rejects
    `NaN`/`Infinity`, non-integer numbers and trailing data. The script
    computes the verdict from those counts, and no model prose or verdict
    wording is read.
  - A failed pass or missing, empty or invalid JSON exits 1 with no verdict.
  - Any CRITICAL, HIGH or MED finding exits 3 after every finding and a
    `SUMMARY:` line are printed. Otherwise the run exits 0, and the
    integration example stops on any non-zero exit.
  - The recipe has only run against a stub `codex`. The agent file says a
    live smoke pass on the reviewer machine is required before relying on it.
  - `scripts/tests/test_code_auditor_sol_review.py` has 25 tests that run the
    recipe against a temp repo with stub `codex` and `gh`.

  Plugin agent `model` fields accept only Claude models, so Coordinator and `hunter-skeptic-referee`
  1.1.4 route review verdicts through that explicit Sol reviewer rather than
  the agents' declared Claude tiers. `security-ops` 1.0.12 pins its scan and
  validate recipes to `xhigh`.

## [1.1.169] - 2026-09-30

### Changed

- Orchestra 0.1.30 / Review 0.1.20: make `gpt-6-sol` the preferred coding
  worker and `xhigh` code-review model, set `claude-opus-5-5` as the advisor
  default, and demote Fable to an explicit legacy channel. Grok is now a
  usage-credit-pressure fallback only and must use `grok-4.7`; active worker
  guides, roster policy, visual-workflow templates, claudex, settings
  injection, and Codex Security guidance no longer default to Grok 4.6 or
  GPT-5.6 Sol. CloudAgent is explicitly one coding lane: a catalog gap routes
  GPT-6 Sol through CLI-capable agent computers or desktop harnesses instead
  of substituting GPT-5.6 Sol or Opus as the coding worker.
- The visual coordinator no longer takes Build and Review from the host's first
  listed model. Both default to `gpt-6-sol` (Review at `xhigh`) on the first
  lane that offers it, and validation rejects GPT-5.6 Sol, Grok models other
  than `grok-4.7`, Grok workers without usage-credit pressure, Opus coding
  workers, and reviews that are not GPT-6 Sol at `xhigh`. The detector reports
  `credit_pressure` from `BOPEN_USAGE_CREDIT_PRESSURE`.
- `run-grok-worker.sh` rejects every Grok model except `grok-4.7`, requires
  `--credit-pressure` (or `BOPEN_USAGE_CREDIT_PRESSURE=1`) for it, and rejects
  `gpt-5.6-sol`. The Grok host guide no longer defaults native roster agents
  to Grok.
- Visual coordinator follow-up: a new canvas step is staffed like the default
  Build card instead of from the host's first listed model, a seeded reviewer
  without an effort defaults to `xhigh`, and a seeded node without a provider
  takes the lane's real boundary instead of always `native`.
- A seeded worker or reviewer with no `lane` is staffed on `gpt-6-sol` through
  the first lane that offers it instead of the host's model; with no such lane
  it stays on Codex and fails validation. Validation also rejects any Claude
  model or Claude lane as a coding worker.
- Claude and Grok detection now match provider-nested ids such as
  `openrouter/anthropic/claude-sonnet-4.5` and `openrouter/x-ai/grok-4.6`.
  OpenCode worker defaults never pick a Claude id, so a Claude-only OpenCode
  inventory leaves the worker unstaffed and fails validation.
- An omitted worker or reviewer model defaults only to `gpt-6-sol` (or
  `grok-4.7` for a builder under usage-credit pressure). When the lane lacks
  Sol, the model stays empty and validation names the missing lane instead of
  silently staffing Luna or another catalog entry.
- Coding uses GPT-6 models only. The visual coordinator drops every `gpt-5.6`
  model (Sol, Luna, Terra) from lane inventories and rejects it on any node,
  including explicit choices; `run-grok-worker.sh` rejects bare and
  provider-qualified `gpt-5.6` ids. Coordinator, Codex worker, CLI dispatch,
  and roster guidance no longer offer Luna as a lane.
- The Coordinate card picks only an allowed main model (Claude `inherit`,
  `grok-4.7` on a Grok host, otherwise `gpt-6-sol`) and stays empty rather than
  drifting to the next catalog entry. `grok-4.7` is auto-staffed only for
  builders pinned to the Grok lane under credit pressure, never from an
  OpenCode, Codex, or Claude catalog. The Grok wrapper applies the 4.7 pin and
  credit gate to provider-qualified ids such as `xai/grok-4.6`. OpenCode
  commands pass `--variant xhigh` when the node's effort is `xhigh`.
- Validation rejects an explicit Grok-family worker on any lane other than
  Grok, with or without credit pressure, so it cannot be exported. The Grok
  worker guide now requires the wrapper for every Grok model; its raw command
  shapes serve only non-Grok ids such as `gpt-6-sol` and run the wrapper's
  model gate before dispatch.
- Coordinator nodes get the same Grok rules: Grok only on the Grok lane, and
  only under credit pressure unless the node is the Grok host's own native main
  session. The export serializer runs validation and withholds every invalid
  node (and all nodes when the workflow itself is invalid), and Grok-lane
  exports call `run-grok-worker.sh`, which gains `--effort`, instead of raw
  `grok -m`.
- Only the first native coordinator on the host lane counts as the main
  session; a second Grok coordinator needs credit pressure and exports as a
  dispatch, not `main-controller`. Validation issues carry a `graph`/`node`
  scope, so a graph-wide error withholds every node even when its id matches a
  node id. The Coordinate card shows the detector's configured main model
  (`models.<lane>_default`, now also reported for Codex), and Build/Review
  prefer a lane whose Sol was actually detected over a fallback-only lane. The
  detector reports the installed `grok_worker` path; Grok-lane exports call it
  directly and are not executable when it is unresolved.
- The Grok main session stays native `main-controller` through export: a
  custom-model Grok coordinator ahead of it is a converted dispatch, and a Grok
  host main on its configured default is never converted. The detector reports
  `models.grok_default`, lists Grok models under the same auth lane the wrapper
  uses (reported as `grok_auth` and passed as `--auth`), and no longer adds
  `config.toml`-only ids the wrapper's preflight would reject.
- The main session is bound to the observed host main model: when the detector
  reports `models.<lane>_default`, only a coordinator on that model is the
  pressure-free native main, so editing Coordinate to `grok-4.7` on a Grok host
  whose default differs makes it a dispatch that needs credit pressure. The
  canvas's Ready/Copy gate now uses the serializer's own dispatch plan, so a
  converted Grok node the export would drop (for example, with no confirmed
  `grok_auth`) blocks Copy.
- A Grok host has a pressure-free main only when the detector reported
  `models.grok_default`; bare `grok-4.7` is never assumed. Every other native
  Grok-lane node, `grok-4.7` included, exports as a disclosed wrapper
  shell-out, and the inspector and default staffing mark it external.
- Exported `provider` reflects the model's real destination: a custom
  `gpt-6-sol` on the Grok CLI reports the provider behind its `config.toml`
  `base_url` (new detector field `grok_model_providers`) or `unknown`, never
  `xai`. `run-grok-worker.sh` applies its GPT-6-only and Grok pin rules to any
  casing, so `GPT-5.6-LUNA` and `GROK-4.6` are rejected like lowercase ids.
- Every documented Grok-CLI dispatch (worker guide, persona passing, Grok host
  guide) now goes through `run-grok-worker.sh`; the raw `grok` recipes and their
  duplicate case-sensitive gate are gone. The observed native Grok main keeps a
  detected `grok-4.6` default instead of failing validation; any other use of
  4.6 is still rejected.
- Wave Coordinator and the visual-coordinator docs also route Grok-CLI Sol
  dispatch through `run-grok-worker.sh`; a docs test now fails on any
  non-negated raw `grok --single`/`-m`/`-p`/`--prompt-file` line across
  orchestra skills and agents. The inspector lists the observed main's model
  (such as `grok-4.6`) instead of warning that it was not detected.
- Every non-main native Grok-lane node converts to a wrapper shell-out even when
  its model is not in the inventory, and validation requires the detector's
  `grok models` listing to show a Grok dispatch's model, so an unlisted custom id
  on a Grok host can no longer export as a native-agent maker.
- Custom Grok-CLI aliases served by xAI (or pointing at a Grok model) get the
  Grok credit gate and `grok-4.7` pin, checked against the underlying model the
  detector now reports as `grok_model_targets`; aliases for `gpt-5.6` models are
  rejected. `run-grok-worker.sh` reads the same `config.toml` entry at run time
  and applies the same rules case-insensitively.
- The detector and wrapper parse Grok `config.toml` with a real TOML parser,
  so single-quoted entries get the same alias rules; an unparseable file or a
  listed custom id with no resolvable entry fails closed. The GPT-5.6 target
  ban now also applies to the observed Grok main; only its Grok pin exemption
  remains.
- A listed custom Grok id counts as resolved only when its `config.toml` entry
  has both a model and a `base_url` host; otherwise validation rejects it and
  the wrapper exits instead of dispatching to an unknown provider. The observed
  main's pin exemption now covers only `grok-4.6`; other off-pin versions such
  as `grok-4.5` or `grok-5.0` are rejected.
- A custom Grok id also needs an explicit `model` in its entry; the detector and
  wrapper no longer assume it serves its own id. Provider-qualified xAI ids
  (`xai/…`, `openrouter/x-ai/…`) are treated as Grok, so they cannot run on
  OpenCode or skip the credit gate and `grok-4.7` pin. The wrapper applies the
  detector's bar to `model` (a blank or padded value is no model) and holds a
  custom id whose target is a nested xAI id to the same gate.
- The canvas judges a Grok CLI `gpt-6-sol` alias by the model its entry really
  runs: one that resolves elsewhere, or through xAI, is never staffed or
  exported as Sol. The detector keeps slash-qualified Grok ids such as
  `xai/ox-alpha` whole, and environment maps ignore `Object.prototype` keys.
- Exports report a Grok CLI id's configured provider first, so an
  OpenRouter-backed `openrouter/x-ai/grok-4.7` exports as `openrouter`; `xai` is
  only the fallback for Grok models with none configured. The model picker no
  longer crashes on OpenCode provider names such as `__proto__`.
- An observed Grok host main needs usage-credit pressure like any other Grok
  use, so an on-pin `grok-4.7` main no longer validates or exports without it.
  Only a host already running the legacy `grok-4.6` main keeps that session
  without pressure. This supersedes the earlier pressure-free main notes above.

## [1.1.168] - 2026-09-30

### Fixed

- Jev accepts a skill and agent sharing a qualified id (such as
  `core:front-desk`) by classifying with resource kind and preserving that kind
  when selecting the hook hint. The previous validation rejected the installed
  228-entry catalog before evaluation.
- Add a reproducible live routing pilot with frozen cases and raw trials:
  corrected assisted-hook accuracy 94/96 versus keyword accuracy 69/96.
  Its 8/96 fallback rate exceeds the predeclared reliability gate; no production
  accuracy or cost improvement is claimed. See the benchmark report.

## [1.1.167] - 2026-09-30

### Fixed

- Jev helpers can load an explicitly installed AI SDK from `~/.cache/bopen-jev`
  after plugin extraction. Missing runtime, invalid responses, and timeouts
  retain the local fallback without exposing provider error text.
- Prompt routing respects Jev's `NONE` decision and handles malformed helper
  JSON without losing the keyword fallback.
- Visual proposal scores retain Jev attribution alongside roster judges.
  Review plugin 0.1.19; visual-proposal 0.0.18.
- Reconcile production's Codex display names and icons before promotion.

## [1.1.166] - 2026-09-30

### Changed

- Optional semantic skill/agent routing: when `AI_GATEWAY_API_KEY` is set, `prompt-router` may pick via Vercel AI Gateway `typesafe-ai/jev` (`experimental_evaluate` choice over `router-index` ids ≤255). Missing key or evaluate failure keeps the existing keyword/phrase scorer; SessionStart never depends on Gateway.
- `visual-proposal` 0.0.17: optional per-lens jev `score`/`choice` when `AI_GATEWAY_API_KEY` is set (attribution “scored by jev” for jev-only lenses). Advocates, diagrams, roster judges, and CEO call remain; missing key keeps the prior agent-only bench. Review plugin 0.1.18.

## [1.1.165] - 2026-09-10

### Changed

- Codex module `displayName`s drop the `bOpen` prefix: Orchestration, Plugin
  Dev, Review, Web, Creative, MCP, Ops, Research, Public Agents. `core` stays
  `core`.
- Codex plugins ship `./assets/logo.png` and `./assets/icon.png` (512×512
  catalog emblems from bopen.ai) so installed plugins stop showing placeholder
  icons. Module versions: orchestra 0.1.28, plugin-kit 0.1.10, review 0.1.17,
  web-dev 0.1.7, creative 0.1.7, mcp-dev 0.1.5, dev-ops 0.1.11, research 0.1.5,
  brand-rep 0.1.10.

## [1.1.164] - 2026-09-09

### Changed

- Moved `npm-publish` from plugin-kit to dev-ops (`dev-ops:npm-publish` 3.3.1).
  Auth is `npm login --auth-type=web` plus bun's publish confirm URL. No OTP,
  no `setup-token.sh`. Core 1.1.164, dev-ops 0.1.10, plugin-kit 0.1.9.

## [1.1.163] - 2026-09-05

### Fixed

- OpenCode preserves scoped Bash/Skill restrictions and source denies while honoring ordered native user overrides. Session context loads once per session; disposed message routing stops without disabling tool guards.
- Routing probes retain run identity and failures; scoring rejects duplicate cases and incomplete or forbidden routes.
- Benchmarks isolate tool-free text ablations, discover module skills, reject invalid eval contracts, report unknown usage honestly, and fail on provider or judge errors. Pinned runtime dependencies and deterministic CLI tests cover the executable entrypoint.
- Plugin-kit 0.1.8 moves prompt-engineer manuals into on-demand module references and corrects authoring permissions, publishing, and benchmark guidance. Component patches: prompt-engineer 2.3.21, agent-auditor 0.1.3, benchmark-skills 2.0.2, skill-publish 1.0.2.
- Setup 1.0.6 and runtime context distinguish the active host, installed CLIs, and unavailable capabilities. CI enforces core/suite metadata budgets and adapter, hook, benchmark, and extraction checks.

## [Unversioned] - Shipped to master by 2026-09-10

Changes that reached master before they were given a core version.

### Changed

- Companion copy: gemskills catalog is **0.0.70** (GPT Image 2.5 Flare
  `gpt-image-2.5-flare` default / Sunburst `gpt-image-2.5-sunburst` opt-in).
  Front-desk, setup pack catalog, Frames `gemskills:content` blurbs, and Ridd's
  visual-generation heading no longer advertise bare `gpt-image-2`. The
  2026-09-05 marketplace CSV stays a frozen snapshot; `CATALOG.md` notes the
  currency. `kris-mcp-research.md` footnotes that Flux159's DALL·E tool label
  is third-party MCP marketing.
- Leaf (`creative:cartographer` 1.0.6) loads Google's `google-maps-platform` skill
  for Maps JS, Places, Routes, and Street View. Missing skill:
  `npx skills add googlemaps/agent-skills`. Creative plugin 0.1.8.
- humanize 1.0.14 → **1.0.15**: never write "fail closed" / "fail open". Say
  reject, deny, stop, allow, or continue. Removed that slang from the rest of
  this repo.
- CLAUDE.md: mark **bsv-mcp** as shipped (npm `bsv-mcp`, https://bsvmcp.com/docs; wallet, explorer, ordinals via MCP Apps). `agent-master` and `gib` remain WIP.
- humanize 1.0.13 → **1.0.14**: rename check 5 heading to **Mannered prose**.
- humanize 1.0.12 → **1.0.13**: Core editorial check **Reject mannered prose** (Anthropic block seated verbatim; no separate mannered-prose skill).

### Removed

- Orchestra: removed the `orchestrator` skill. It had become a thin restatement
  of `coordinator` (topology diagram, routing-decision framing, composition
  pointers, and its two distinct failure rules — no silent CLI installs/global
  config changes, and reconciling rather than ignoring advisor disagreement)
  with no reference content of its own; every SKILL-MAP entry already routed
  worker dispatch to `coordinator`. That content is now folded into
  `coordinator/SKILL.md` and its eval suite, and `advisor/SKILL.md` no longer
  points at `orchestrator`. README, the plugin-context architecture doc, and
  the module inventory now point at `coordinator` instead.

### Changed

- Orchestra 0.1.27 / Advisor 0.0.10 / Coordinator 0.0.19: fold verified
  Muse-via-OpenCode dispatch lessons into
  `coordinator/references/workers/opencode.md` (message positional must
  precede `--file` or yargs swallows it as a path; non-interactive
  `auto-rejecting` permission prompts end a run silently with exit 0 and no
  FINAL REPORT; the verified `OPENCODE_CONFIG` permission block, including
  keeping `git branch*` read access open; config is read only at process
  start) and `coordinator/references/workers/muse.md` (OpenCode is the primary
  route, not a fallback, when `muse` is not on PATH). Claude host guide adds
  the auto-mode classifier's sensitivity to relaunch phrasing after a denied
  permission, the `worktree` isolation git-repository requirement, and
  `run_in_background` controller re-invocation. Dispatch contract adds
  sandbox path/command preflight and treats a clean exit code as inconclusive
  without a FINAL REPORT and a permission-rejection log check.

- Orchestra 0.1.26 / Advisor 0.0.9 / Coordinator 0.0.18: add Astra
  (`gpt-6-astra`) as the Codex creative implementation worker (3D / animation /
  gamification). Split raw `codex exec` recipes into
  `coordinator/references/workers/cli-dispatch.md`. Advisor cross-links build
  work to Coordinator and stays read-only. Claude host guide notes auto-mode
  classifier blocks on Workflow-embedded `codex exec`.

### Added

- New skill `restraint` 0.1.0: YAGNI with a governor for any coding task — write
  the least code that is still the right code. Ladder (required-or-speculative,
  reuse, stdlib/native, installed dep, smallest correct change with the UI and
  trust-boundary guard inside the rung), levels `off | lite | full (default) |
  ultra` via `/restraint`, no in-code marker comments. Triggers on "restraint",
  "don't over-build", "yagni", and bloat/boilerplate complaints.
- Ada (native-desktop) 1.1.0: wire `apple-xcode-build-loop`; document OpenAI `build-macos-apps` + twostraws Swift skill pointers for non–Native-SDK Swift work.
- Kira (mobile) 1.2.0: wire `apple-xcode-build-loop`; native Swift path points at OpenAI `build-ios-apps` + twostraws pros without abandoning Expo-first.
- New skill `apple-xcode-build-loop`: Makefile + xcodebuild + xcbeautify + warnings-as-errors + simulator/SPM gates (AppCreator-inspired; not a copy).
- front-desk Third-Party Skills: twostraws Swift* Pro, AvdLee alts, openai/plugins `build-ios-apps` / `build-macos-apps`, Zabłocki AGENTS.md/rule-loading pointer.
- creative plugin 0.1.4 → 0.1.5; web-dev plugin 0.1.5 → 0.1.6.

- `brand-rep:schedule-social-post` 1.0.0 teaches any agent harness without
  bopen.ai's native draft tools to use the bopen.ai social scheduler for X:
  the auth.md service-auth login with the `social:draft` scope, image upload,
  thread creation as a `planned` post, the private review URL where the user
  confirms, and the X split-carousel rules (two equal portrait tiles or three
  1024×2048 slices, uploaded left to right). `scripts/bopen-social.sh` wraps
  discovery, login, refresh, accounts, next-slot, upload, create, get, update,
  delete, review-url, and open. `references/bopen-social-api.md` records the
  endpoint contract and `references/x-carousel.md` the carousel brief for
  Lisa. The skill icon is briefed in bopen-ai
  (`docs/art-batches/2026-09-02-schedule-social-post.md`), Linear OPL-4363.

### Changed

- `social-media-manager` (Alex) 1.0.7 loads `brand-rep:schedule-social-post`
  for harnesses outside bopen.ai chat, states the agent ceiling (`draft`,
  `planned`) and the consent step before the login email, and points its
  carousel section at the skill's reference. Bumped `brand-rep` to 0.1.9.

### Changed

- Review plugin 0.1.16: updated `visual-proposal` to 0.0.16 with BitPlan's reading aesthetic, explicit
  Unsure choices and consequences, scripts-off response copying, decision-tree
  guidance, revision summaries, and implementation handoffs with done conditions.
- Preserved advocates, cross-examination, judging, and the CEO call. Kept option
  cards neutral and recommendations attributed to the panel.
- Removed the embedded proposals archive menu and its scanner and example;
  BitPlan handles plan organization. Responses use non-secret plan identifiers.

- Orchestra 0.1.25 / Advisor 0.0.8 recommends `gpt-6-astra` via Codex CLI across Claude Code,
  Codex, Grok Build, OpenCode, and other shell-capable hosts. The shared lane
  documents authentication preflight, an explicit read-only sandbox, model
  overrides, and saved runtime evidence and verdicts.

## [1.1.162] - 2026-09-04

### Fixed

- Setup plans direct users to enter API keys in their editor, preserving existing settings and keeping secrets out of chat and tool arguments.

## [1.1.161] - 2026-09-04

### Added

- Native OpenCode suite adapter over canonical agent, command and skill sources,
  with compatible MCP registration and a reviewed core hook bridge. Scoped or
  whole-suite installation owns one entrypoint, preserves user configuration,
  and supports additive updates and removal.
- Bounded HammerTime follow-up turns with cancellation/error checks, per-session
  caps and private transcript normalization. Native guard checks preserve source
  restrictions; unsupported confirmation requests block instead of granting access.
- Explicit per-module OpenCode compatibility declarations, real CLI discovery
  verification and regression coverage for installer ownership, credentials,
  source containment, permissions and continuation lifecycle.

### Fixed

- Setup no longer treats Claude plugin installation as OpenCode support. Native
  install/update/removal plans and hook configuration use OpenCode's actual paths.
- HammerTime commands now share the same resolved state directory on every host;
  pause/resume no longer assumes a legacy Claude directory or suggests bypassing guards.
  Host apps, arbitrary hook registries and headless Stop parity remain documented
  limitations rather than advertised capabilities.

## [1.1.160] - 2026-09-04

### Changed

- Orchestra now uses one execution contract for non-trivial changes: the main
  owns the plan and git, implementation workers use isolated worktrees, all
  makers stop at a hard barrier, an independent reviewer can return one shared
  corrective pass, and the main runs the final checks. A user-selected worker
  lane may include an expiry or stop condition; normal lane selection resumes
  afterward. `coordinator` 0.0.17, `orchestrator` 0.0.11,
  `software-factory` 0.0.11, `deploy-agent-team` 1.0.7, and
  `wave-coordinator` 1.0.9.
- `advisor` 0.0.7 is now a short router. Shared consult and reporting rules
  live in one reference, while Claude, Fable, Codex, and OpenCode mechanics
  load only when that channel is selected. Consults remain read-only and must
  report the provider, model, authentication path, context sent, and proof that
  the intended advisor ran.
- `visual-coordinator` 0.1.10 is now a real React + AI Elements workflow
  canvas with registry-installed shadcn controls, a focused inspector, typed
  handoffs, validation-gated versioned export, and a compact mobile review
  mode. Harness-aware selectors use the detected Codex, Claude, Grok, and
  OpenCode model inventories; OpenCode models are grouped by provider and put
  preferred worker choices such as Muse and Luna first. Its
  canonical source and schema tests live under `tools/visual-coordinator`; a
  deterministic build produces the self-contained plugin HTML and detects
  drift without a CDN or second workflow engine.

### Fixed

- Grok worker guidance now distinguishes API-key billing from the account
  signed in through grok.com. Signed-in runs remove both `XAI_API_KEY` and
  `GROK_API_KEY`, keep the same authentication lane for preflight and
  dispatch, and report managed plugins or child agents that still load despite
  a clean temporary Grok home. A new launcher verifies the exact model, Grok
  version, repository root, branch, base ancestry, and workspace sandbox;
  keeps only a redacted capability inventory; preserves subagents by default;
  and tells writable workers exactly which prepared worktree and branch they
  own. Temporary-home cleanup cannot target the user's real Grok home.
- OpenCode worker and advisor examples attach prepared prompt files instead of
  interpolating their contents into shell commands. Agent Builder 1.7.16 now
  routes gated multi-stage designs through Visual Coordinator and no longer
  documents a removed team-creation call.

Core 1.1.160, orchestra 0.1.22.

## [1.1.159] - 2026-09-04

### Added

- OpenCode is a supported orchestra harness. `coordinator` 0.0.13 dispatches
  `opencode run --model <provider/model>` workers (no `opencode exec` exists),
  `orchestrator` 0.0.7 adds an OpenCode main adapter, and `advisor` 0.0.5 adds
  an `opencode run` consult channel (including Muse Spark 1.3 via a custom
  provider block). `detect-harness.sh` detects `OPENCODE=1` / `OPENCODE_PID`,
  reports the `opencode` lane plus `opencode models` output and the configured
  default, and caps OpenCode mains as flat dispatch (no native workflow).
  `native-workflows.md` and `harness-capabilities.md` document the OpenCode
  dispatch shape, and `wave-coordinator` 1.0.7 adds an OpenCode host adapter.
  Skills are drop-in `SKILL.md` on OpenCode; hooks have no file
  equivalent there (plugin event handlers). orchestra 0.1.17.

### Changed

- BitPlan is now the first-class external provider for encrypted visual plans
  and reviews. Core no longer bundles the obsolete `postplan` skill; review,
  runtime, and orchestra guidance load BitPlan from its owning plugin instead.
  Existing BRC-100 wallets remain the supported path. The planned 1Sat CLI
  fallback is called out as not yet application-compatible, and PostPlan is
  available only as an explicitly approved unencrypted last resort. Core
  1.1.159, review 0.1.14, orchestra 0.1.21.

- `social-media-manager` (Alex) 1.0.6 now prefers runtime-provided first-party
  social tools and their native claim flow. On bOpen.ai, Alex creates or updates
  drafts through the site's social capability, returns the private review link,
  and distinguishes `planned` from confirmed scheduling or publishing. Chrome
  CDP, browser automation, and Typefully are no longer substitutes when the
  first-party workflow is available. brand-rep 0.1.7.
- Orchestra now loads harness guidance progressively. `coordinator` 0.0.15
  keeps only shared ownership and routing rules in its entrypoint, moves the
  implementation contract into one shared reference, and separates Claude,
  Codex, Grok, OpenCode, Sol/Luna, Muse, and external CLI details so a run reads
  only its current host and selected worker. `orchestrator` 0.0.9 now composes
  those references instead of repeating every harness manual. The former
  cross-harness `native-workflows.md` monolith was replaced by host-specific
  guides. orchestra 0.1.19.
- `coordinator` 0.0.12 / `orchestrator` 0.0.6: worker volume is a named menu.
  Grok 4.6 and GPT-5.6 Sol stay the quality default. GPT-5.6 Luna at extra-high
  reasoning is the unlimited-feeling Codex/OpenAI volume lane (not the default).
  Muse Spark 1.3 via Muse Code is cheap Meta volume (not the default). Luna
  without extra-high/max is the wrong recipe. orchestra 0.1.16.

### Fixed

- Orchestra no longer lets native-first specialist guidance absorb routine
  implementation into the premium lane. Invoking `orchestrator` now defaults
  bounded code volume to the cheapest authorized, preflighted capable worker,
  while native agents remain preferred for evidence, investigation, review,
  testing, and tool- or domain-bound judgment. The Codex, Claude, Grok, and
  OpenCode host guides carry the same boundary. When a host supports native
  children, each external worker now runs under a visible native controller so
  it participates in subagent panels and workflow lifecycle without moving the
  implementation back to the controller model. The OpenCode guide records the
  conditional `opencode/muse-spark-1.3-contributor-free` recipe. `coordinator`
  0.0.16, `orchestrator` 0.0.10, orchestra 0.1.20.
- The Orchestrator Codex UI prompt now names the correct
  `$orchestra:orchestrator` skill and asks for cheaper implementation workers.
- Corrected OpenCode subagent dispatch: `--agent <name>` selects a primary
  agent and falls back when given a subagent on OpenCode 1.18.20. The tested
  headless pattern now pins the parent model, invokes `@general`, and requires
  a child marker in the log before counting the run as delegated. Model ids
  remain discovery-driven. Read-only consults require a permission-constrained
  `@name` child or a read-only primary/all-mode agent; prompt-only restrictions
  are not treated as a boundary. `advisor` 0.0.6, `coordinator` 0.0.14,
  `orchestrator` 0.0.8, `wave-coordinator` 1.0.8, `visual-coordinator` 0.1.7.
  orchestra 0.1.18.
- Optional modules installed from the b-open-io marketplace no longer ship
  dangling skill symlinks. The marketplace sources each module with
  `git-subdir`, which ships only `modules/<name>`, so the sixteen vendored
  third-party skills that lived at the repo root `.agents/skills/` and were
  linked as `../../../.agents/skills/<name>` did not exist after install
  (mcp-dev: 13 skills, review: wayfinder, creative: macos-design and
  remotion-best-practices). Each vendored skill now lives inside the module that
  ships it at `modules/<name>/.agents/skills/`, the symlinks point at
  `../.agents/skills/<name>` inside the module, and provenance moved to a
  per-module `skills-lock.json` with the same content hashes. mcp-dev 0.1.3,
  review 0.1.13, creative 0.1.3.
- `scripts/check-plugin-extraction.py` extracts every locally sourced plugin on
  its own, exactly as git-subdir does, and fails on any dangling or escaping
  symlink, any skill directory without a readable `SKILL.md`, and any module
  directory missing from the marketplace. It runs first in
  `scripts/test-isolated-plugin-install.sh`, as its own step in
  `isolated-plugin-install.yml`, and in `scripts/run-plugin-harness.py`. The
  previous gate copied the whole repository with `rsync -aL`, which dereferenced
  the links against the full tree and could not see the failure.
  `plugin-module-split` 1.0.1 / plugin-kit 0.1.6 now says a vendored copy must
  live inside the module because git-subdir sourcing severs the parent
  directory.

## [1.1.158] - 2026-09-02

### Changed

- The factory worker configures itself. It reads its checkout from the LoopTop
  manifest that `/factory-init` writes (`~/.prompts-factory/loop/loop.json`),
  takes the reviewer from the signed-in `gh` user, and resolves the default
  branch from the repository, so nothing is hardcoded and no environment
  variables are required. It exits with `NOT_REGISTERED` and the registration
  command when the manifest is missing. `promote-dev.yml` accepts `/approve`
  from any repository owner, member, or collaborator and merges into the
  repository's default branch, whatever its name.
- `setup` 1.0.4 (Agent Master) hides Codex ChatGPT app connectors from the
  plugin inventory, carries each plugin's marketplace so install and update
  commands name the right one (`marketing-skills@coreyhaines31`, not
  `@b-open-io`), keeps **Build setup plan** disabled until a selection differs
  from the detected state, names the skills that use a missing CLI, keeps the
  runtime selector controlled from first render, and installs `looptop` and
  `agent-browser` with `bun add -g`.
- Inside the Agent Master shell the setup UI now fades in over the app's
  native splash: the root is marked before first paint and the body animates
  from transparent, so the window never flashes white between the splash and
  the configurator.
- The plugin list is now the bopen.ai marketplace lineup, with an
  installed-of-total count in the sidebar and overview. Plugins found in other
  caches (Codex bundled tools, third-party marketplaces) move to a collapsed
  "Other installed" group and stay out of the health counts. The harness state
  carries `inCatalog` per plugin.
- Plugins can be marked for removal. A plugin's detail view has a
  "remove from this machine" toggle for the plan runtime and a copy button
  with the exact command (`claude plugin uninstall <name>@<marketplace>` or
  `codex plugin remove <name>`). The setup plan gains a "Plugin removals"
  section whose Verify block passes only when the plugin is gone from that
  runtime's list. The UI still runs nothing itself.

## [1.1.157] - 2026-09-02

### Added

- Guarded `dev` → `master` promotion. `scripts/prompts-factory-worker.sh` keeps
  one standing promotion PR open, assigns the reviewer, and restates the review
  deadline on every `dev` change; it takes its checkout and reviewer from
  `BOPEN_PROMPTS_FACTORY_REPO_DIR` and `BOPEN_PROMPTS_FACTORY_REVIEWER` and
  refuses to run without them. `.github/workflows/promote-dev.yml` merges the
  PR with a merge commit only after a 24-hour cooling period and a fresh
  `/approve` comment from the reviewer. The `validate` and `isolated-install`
  gates now also run on pushes to `dev`.

## [1.1.156] - 2026-09-01

### Changed

- Clarified module ownership across `deploy-agent-team`, its roster reference,
  `wave-coordinator`, `hunter-skeptic-referee`, and `generative-ui`, so spawned
  agents and referenced skills resolve to the plugin that actually provides
  them. Bumped `orchestra` to 0.1.15, `review` to 0.1.12, and `web-dev` to
  0.1.4.
- Moved Kurt's deployment source into `brand-rep`, generalized the account
  manager for the deploying product or site, and removed the local Typefully
  wrapper in favor of Typefully's own skill. Corrected Resend references to
  Resend's own `resend` skill (`npx skills add resend/resend-skills`). Bumped
  `brand-rep` to 0.1.6 and `dev-ops` to 0.1.8.
- Kept the Vercel Security Dashboard guidance progressively disclosed in the
  owning agent boundaries; the detailed scan workflow remains out of the
  always-loaded agent bodies.
- Corrected `agent-auditor` to reference `web-dev:generative-ui` and bumped
  `plugin-kit` to 0.1.5.
- `npm-publish` 3.1.3 now requires a synced default branch, refuses to release
  from a feature branch, and clearly uses Bun's browser publish confirmation
  (`bun publish --access public`). The normal flow asks only for the browser
  checkbox and **Publish** action; it never asks for an OTP or one-time code.
- `social-media-manager` (Alex) 1.0.5 carries the X split-carousel rules in
  its body: one master scene cut into two side-by-side tiles or three
  1024×2048 swipe slices, uploaded left to right, never the tall-left grid.
  No separate skill; the rules are short enough to live with the agent.
- `humanize` 1.0.12 adds an attributed-source rule and a dedicated revision
  pass for outbound email, discovery questions, call openers, and sales
  scripts. It grounds each draft in a supplied account fact, removes canned
  sales tells, and does not invent commercial claims.
- `software-factory` 0.0.10 budgets at work-item boundaries so an admitted
  change reaches a gate or durable checkpoint before the worker stops, adds
  `references/shipping-and-isolation.md` for guarded branch promotion and
  disposable plugin-install tests, and keeps one rule for LoopTop wrappers:
  one named executable per mode, never a bare shell as the first
  `ProgramArguments` entry.
- Added the `isolated-install` GitHub Actions gate
  (`scripts/test-isolated-plugin-install.sh`): a disposable runner
  strict-validates every Claude plugin, installs every Codex plugin from the
  exact commit, and runs the cross-runtime harness. `master` requires this
  check alongside `validate`.

## [1.1.154] - 2026-08-31

### Changed

- `software-factory` 0.0.9 and `/factory-init` now treat factory bootstrap and
  policy changes as High-tier, require feature-branch PR delivery, verify live
  default-branch protection and the unattended worker identity, and keep loops
  paused when state, model pins, checkers, or executable breakers are missing.
  The Looptop contract now includes sanitized `events.jsonl` run/stage/worker/
  gate telemetry, runtime worktrees, machine-readable factory policy, and
  distinct exec/maintenance wrapper names for clear macOS background items.

## [1.1.153] - 2026-08-31

### Changed

- `visual-review` 0.0.5 and `visual-proposal` 0.0.14 now use plain language,
  name specifications before their identifiers, and turn every unresolved
  decision into a questionnaire that explains each option's consequences.
  Both require grounded diagrams when a visual materially improves
  comprehension and run `core:humanize` before delivery.
- The visual skills now distinguish Artifacts, PostPlan, local files, and
  BitPlan. Before a BitPlan upload, they explain that Bitcoin stores the public
  ciphertext and that access to an older shared version cannot be revoked.
  Bumped `review` to 0.1.11 and synchronized the Claude, Codex, and Grok core
  manifests at 1.1.153.

### Fixed

- Regenerated the Codex DevOps adapter so the already-released 1.3.14 DNS,
  domain, and project guidance reaches Codex.

## [1.1.152] - 2026-08-30

### Fixed

- `npm-publish` 3.1.2 now distinguishes an already-published version from an
  authentication failure, keeps normal npm approval in the system browser
  (including DIA), and only starts Chrome token recovery for explicit expired
  or missing credentials. Bumped `plugin-kit` to 0.1.4.

### Changed

- Grok Bot stand-up is ask-first (operator + roster). No skip-Satchmo or skip-Flow. Standing rules go in description, not memory.
- front-desk Third-Party Skills now lists `vercel-labs/is-agentic@is-agentic`.
- Root (`devops` 1.3.14) knows the Vercel CLI 59.6.2 DNS / domains / project commands (`dns inspect|update`, `domains renew|auto-renew`, `project pause|resume`, observability and member controls). Fetch live CLI `.md` docs for flags; confirm before billable or production-offline actions. Bumped `dev-ops` to 0.1.7.

## [1.1.151] - 2026-08-26

### Fixed

- Removed the unnecessary Vercel Security Dashboard skills, references, and
  tool-specific eval reports introduced in 1.1.150. This is a small CLI
  integration, not a new reusable capability surface. Paul, Jerry, and Root now
  carry only the few operational facts they need: scoped command usage,
  sensitive output, findings exiting 0, read-only scans, and ownership of
  remediation.
- Bumped `security-ops` to 1.0.11, `code-auditor` to 1.4.13, and `devops` to
  1.3.13. Bumped the `review` module to 0.1.10 and `dev-ops` to 0.1.6.

## [1.1.150] - 2026-08-26

### Changed

- Reworked the Vercel Security Dashboard release around progressive disclosure.
  The scan, schema, catalog, triage, remediation, and CI policy details now
  live in task-triggered `review:vercel-security-dashboard` and
  `dev-ops:vercel-security-dashboard-ci` skills with mode-specific references.
  The always-loaded Paul, Jerry, and Root agent bodies retain only routing,
  ownership, and safety boundaries, removing about 8.3 KB of duplicated prompt
  text from those agents while keeping each independently installable module
  self-contained.
- Bumped `security-ops` to 1.0.10, `code-auditor` to 1.4.12, and `devops` to
  1.3.12. Bumped the `review` module to 0.1.9 and `dev-ops` to 0.1.5.

## [1.1.149] - 2026-08-26

### Changed

- `security-ops` 1.0.9, `code-auditor` 1.4.11, and `devops` 1.3.11 now
  understand the generally available Vercel Security Dashboard and its
  `vercel security check` CLI. Paul owns scoped posture scans, finding triage,
  risk acceptance, and verified closure; Root owns authorized Vercel changes
  and JSON-based CI gates; Jerry owns code and repository-configuration review.
  The workflow treats reports as sensitive, unavailable checks as unknown
  coverage, muting as explicit risk acceptance, and exit code 0 as insufficient
  evidence because findings do not make the CLI fail. Live OPL-team validation
  also records the nine check slugs, the `.report[slug]` JSON shape, read-only
  command boundary, and truncated-count behavior so CI does not mistake `100+`
  for an exact count or assume absent risk/mute fields.

## [1.1.148] - 2026-08-25

### Fixed

- Four more references that named `core:` for something core does not own,
  missed by the previous sweep because it only checked skills that exist in this
  repo. `prompt-engineer` 2.3.20 pointed at `core:copywriting` and
  `core:copy-editing`, which are `marketing-skills:*`;
  `social-media-manager` 1.0.3 escalated security to `core:security-ops`, but
  that agent lives in `review`.
- Synchronized the Claude, Codex, and Grok core manifests at 1.1.148.

### Known

- `resend` is referenced as `core:resend` in `integration-expert` and the
  deploy-agent-team roster, and bare in `front-desk`, but no `resend` skill
  exists in this repo or the published catalog. Left as-is rather than guessing
  an owner — it needs either a home or removal.

## [1.1.147] - 2026-08-25

### Added

- `brand-rep:typefully` 1.0.0 — draft, schedule, and review posts through the
  Typefully v2 API across X, LinkedIn, Threads, Bluesky, Mastodon, and Substack.
  Alex referenced a `typefully` skill that did not exist anywhere in the
  ecosystem, so his scheduling and "Output" contract pointed at nothing. The
  skill creates plain drafts by default; `--at`, `--plan`, and `--publish-now`
  are the only paths to a live account, and it refuses a timestamp with no
  timezone offset.

### Fixed

- Thirty-eight `core:<skill>` references across fourteen agents pointed at
  skills that moved out of `core` in the module split and no longer resolve —
  `core:x-research`, `core:generative-ui`, `core:benchmark-skills`,
  `core:mcp-apps` and the rest. Every in-repo skill reference now names the
  plugin that actually owns it. Affects `agent-builder`, `creative-developer`,
  `designer`, `devops`, `executive-assistant`, `integration-expert`, `mcp`,
  `mobile`, `nextjs`, `optimizer`, `payments`, `researcher`, `tester`, and
  `trainer`.
- Alex's `marketing-skills` note named the wrong repository. It is Corey Haines'
  MIT `coreyhaines31/marketingskills`, which installs from its own marketplace;
  he now gives that install command instead of guessing at platform conventions.
  Third-party catalog sources stay read-only and are not added to the b-open-io
  marketplace.
- Synchronized the Claude, Codex, and Grok core manifests at 1.1.147.

## [1.1.146] - 2026-08-25

### Changed

- `social-media-manager` 1.0.2: cross-plugin skill references now resolve.
  `persona` and `x-research` were bare and would not load from `brand-rep`; they
  are `research:*` now, `copywriting`/`copy-editing` are `marketing-skills:*`,
  and the duplicate `copy-editing` entry is gone.
- Alex can find mentions again. He carried only `x-research`, which returns AI
  summaries rather than posts, so "reply to mentions" had no way to locate one.
  Adds `research:x-tweet-search`, `research:x-user-timeline`, and
  `research:x-user-lookup`.
- Alex now shows drafts and waits before anything reaches a live account,
  escalates legal, financial, security, and incident claims instead of drafting
  a public reply, and does not invent metrics. Routing gains Ordi for the OneSat
  Discord and Parker for cited reports.
- Social work is no longer claimed by two agents. `product-skills:marketer`
  (Caal) 1.0.9 drops `marketing-skills:social` and gains a brand-rep handoff
  table covering both Alex and Kurt.
- `documentation-writer` 1.2.7 and `community-manager` 1.0.8 route owned-account
  social posts to Alex.
- Synchronized the Claude, Codex, and Grok core manifests at 1.1.146.

## [1.1.145] - 2026-08-25

### Fixed

- `brand-rep` 0.1.2: the Codex module manifest was left at 0.1.1 while the
  Claude manifest moved to 0.1.2, so `check-plugin-manifests.py` failed. Both
  now read 0.1.2.
- `social-media-manager/AGENTS.md` was committed as a real file instead of a
  symlink to the agent, then went stale when Alex 1.0.1 landed — Grok and
  `skills add` installs were still getting the 1.0.0 "bOpen's owned accounts"
  persona that 1.0.1 deliberately replaced. It is now a symlink, matching every
  other agent in the repo.
- Generated the missing `bopen-social-media-manager.toml` Codex adapter. Alex
  shipped to Claude Code but was unreachable from Codex, and
  `codex-agents/generate.py --check` failed.

### Changed

- `front-desk` 1.1.14 lists Alex and adds a social routing rule: Alex runs the
  owned accounts, Caal owns the surrounding marketing, Ordi owns the OneSat
  Discord, Parker owns raw X data and cited reports.
- Synchronized the Claude, Codex, and Grok core manifests at 1.1.145.

## [1.1.144] - 2026-08-23

### Fixed

- `community-manager` 1.0.7 and `front-desk` 1.1.13 now route 1Sat
  collection work to `1sat:collections`, use the current `1sat` / `1sat-sdk`
  plugin identity, and no longer treat the stack API reference as a minting
  tool.
- Added a current collection boundary reference and archived the rejected
  AIP, root-signer matching, owner-authority, and BSV21-coupling design notes.
- Published the `collections` skill benchmark at 100% versus an 11.1%
  no-skill baseline, and taught the benchmark harness to run skills from other
  plugin repositories with `--skill-root`. Cache keys now include SKILL.md and
  the complete grading contract, so edited guidance cannot reuse stale scores.
- Synchronized the Claude, Codex, and Grok core manifests at 1.1.144.

## [1.1.143] - 2026-08-23

### Changed

- `software-factory` 0.0.8: loops that open GitHub PRs must scaffold a
  human-artifact contract — always-on AGENTS.md Pull requests section,
  `lint-pr.sh`, PR template, and CI. Auto-merge without a human rewrite is
  how process jargon lands on GitHub. `/factory-init` copies the templates.
  orchestra 0.1.12.

## [1.1.142] - 2026-08-22

### Changed

- `visual-coordinator` 0.1.6: the graph builder keeps the live chart and
  restores the load-bearing controls the old staffing canvas had —
  isolation, live children, cwd, per-lane effort, lane-availability
  warnings, roster initials, Grok native-to-shell conversion, omit of
  dead models, a Nodes staffing list in Copy spec, live spec preview,
  and undo. orchestra 0.1.11.

## [1.1.141] - 2026-08-22

### Changed

- `visual-coordinator` 0.1.5: the canvas is a live graph builder, not a
  staffing list or a poster of one job. Copy `examples/graph-builder.html`,
  seed `window.VC_SEED` with nodes and labeled edges for this job
  (`forward` / `reject` / `memory`). The user adds and rewires cards; the
  chart redraws; Copy spec emits the live graph. A gate is a node with
  reject-back, not a footer command. orchestra 0.1.10.

### Changed

- `coordinator` (0.0.11): added a "graph tax" framing to Delegation Economics.
  Names the real coordination overhead of LLM orchestration (Anthropic's ~4×
  agent / ~15× multi-agent token multipliers; LangChain's supervisor-translation
  cost) and makes explicit the discriminator that justifies dispatch anyway —
  a genuine price gap between a cheap executor and the premium main seat. Guards
  against paying the tax with no offset: same-tier orchestration and trivial
  units stay in the main seat.

### Fixed

- `repo-freshness` kept the checked-out branch and the default branch's ref in
  sync but never noticed you were parked on a **finished** branch — one whose
  commits are all already in the default branch. Every freshness glance
  reported clean-and-current because technically it was, while new work would
  branch off stale history. A real checkout sat on a months-merged feature
  branch through an entire release cycle and was caught only in the release
  preflight. The hook now reports it (report-only; switching branches stays the
  maintainer's call) and names the exact command to fix it.

### Changed

- `front-desk` 1.1.12 / skill 1.0.6: Martha knows Grok Bot ≠ Grok Build.
  Asked how to install the roster in Grok Bot, she gives the tiny prompt
  that fetches https://bopen.ai/install/grok-bot.md. She does not say the
  agents are Claude-only and she does not invent agent counts.

### Added

- `native-sdk-macos-release` 0.0.1: Ada-owned Vercel Native SDK macOS
  ship path — native check/build, Developer ID sign, DMG, notary,
  staple. TokenPass desktop is abandoned; do not run this skill
  against it.
- Grok Bot roster stand-up: long form in [docs/grok-bot.md](docs/grok-bot.md)
  (will be served at https://bopen.ai/install/grok-bot.md once the site PR
  lands). README Installation has a Grok Bot subsection next to Codex with
  the tiny paste-first prompt. Not Grok Build (`grok plugin install`). No
  marketplace install command.

### Changed

- Benchmark judge returns a schema-locked `{grades:[{id,passed,reasoning}]}`
  object instead of prompting for a free-text JSON array and scraping it.
  Prefers Anthropic Messages API constrained decoding
  (`output_config.format`); falls back to `claude -p --json-schema` and
  reads `structured_output` when `ANTHROPIC_API_KEY` is unset. The schema
  applies to the judge only. Refusals, empty replies, and max_tokens cuts
  that miss a valid object still throw `GradeParseError`.

## [1.1.140] - 2026-08-20

### Changed

- `visual-proposal` 0.0.13: the archive menu no longer uses dead
  `file://` links. A local or Artifact row copies instructions that ask
  the agent to open that proposal. The button then reads "Instructions
  copied" and shows a ? tooltip: paste the text into the agent. A
  PostPlan row is a real `https://` link after `data-vp-url` is stamped
  on the saved file. `list-proposals.sh` emits `url` only for https.
- review 0.1.6.

## [1.1.139] - 2026-08-19

### Added

- `visual-proposal` 0.0.12: each page includes an archive side menu of
  other files in `docs/proposals/`. `examples/archive-nav.html` is the
  drop-in. `scripts/list-proposals.sh` builds the JSON from the current
  project and extra workspace roots. The browser does not scan the disk.

### Changed

- review 0.1.5.

## [1.1.138] - 2026-08-19

### Added

- `postplan` skill: publish a self-contained HTML draft to
  https://postplan.dev so a human can open it when the host has no Claude
  Artifact pane (Grok Build, Codex).
- orchestra 0.1.8 / software-factory 0.0.7: "The staged multi-model pipeline —
  the verified recipe" — the concrete wiring the maker/checker doctrine was
  missing. Plan on the strongest model (premise verification before
  decomposition, per-item lane + roster-agent routing), implement on cheap
  workers (external CLI via the supervisor-agent pattern, or named roster
  agents), adversarial review by an independent cross-vendor checker that
  reviews the CLAIMS as well as the diff, gate + ship on a pinned main seat.
  Every invocation shape was live-verified headless (native Workflow inside
  `claude -p`, fable/grok-4.6/gpt-5.6-sol lanes) before being written down.
  Includes the field case that forced it: a single-context loop wrote an
  unverified "rotate the credential" diagnosis into a ticket and a second
  single-context agent flipped it to "stale" — no adversarial reviewer existed
  to demand evidence from either. Non-negotiables: pin every model (a loop
  inheriting a mutable CLI default silently ran weeks on a stale model),
  checker-or-propose-only, lane preflight with explicit degradation, and the
  vendor data boundary.
- `repo-freshness` SessionStart hook (claude/codex/grok): non-destructively
  keeps the active repo in sync with its remote so local checkouts don't
  silently drift behind — e.g. behind an autonomous loop that advances origin
  every cycle. Fast-forwards the checked-out branch when it is clean and
  strictly behind its upstream, advances the default branch's ref when you're
  working elsewhere, warns (never resets/rebases) on divergence, and reports
  without touching a dirty tree. Fetches are throttled per repo; it never
  blocks or prompts. Disable with `{"hooks": {"repo-freshness": false}}`.

### Changed

- orchestra 0.1.9: visual-coordinator delivers the canvas through
  `Skill(postplan)` on hosts without Artifacts.
- review 0.1.4: visual-review uses the same delivery path.
- `runtime-context` points HTML-for-humans at postplan.
- orchestra 0.1.8: Fable `--safe-mode` launches append
  `~/.claude/communication.md` into the system prompt. Safe-mode drops
  the STE output style. Missing file is a hard fail. Do not run Fable
  unsteered.
- orchestra 0.1.7: `/create-workflow` is a Grok Build bundled skill at
  `~/.grok/bundled/skills/create-workflow/SKILL.md`, not an orchestra
  command. Claude and Codex do not have it. Do not copy that file into
  this plugin. Coordinator and visual-coordinator now record the live
  1.0.3 CLI split: Sol implement uses `--permission-mode acceptEdits`;
  Sol review uses `--permission-mode plan` and `--prompt-file`.
  `validate_only` canned output is an empty object — seed `args.units`
  and skip `await_user` with `args.auto` so the smoke-check reaches later
  phases. Fable as a Grok-workflow planner is a Claude CLI shell-out.

### Fixed

- `session-context`: the plugin-cache mtime scan used BSD-only
  `stat -f '%m'`, which did not cleanly fail on Linux, so the GNU `-printf`
  fallback never ran and `printf '%.0f'` later choked on GNU stat's default
  output. Replaced with the per-entry BSD-then-GNU fallback already used for
  the index mtime. This was failing the `validate` CI job on every push.

## [1.1.137] - 2026-08-13

### Added

- Grok Build is a first-class hook runtime. `hooks/hooks.json` and
  `.grok-plugin/plugin.json` wire session-context, browser-intent, the
  bash/file guards, roster-guard, and HammerTime. Scripts emit Grok
  `{"decision":"deny"}` / camelCase payloads (`toolInput`,
  `lastAssistantMessage`, `stopHookActive`). Enable/disable configs are
  also read from `.grok/bopen-hooks.json` and `~/.grok/core/hooks-config.json`.

### Changed

- Stop dispatching `grok-4.5`. Grok-family work inherits `grok-4.6`. The
  coordinator default `BOPEN_WORKER_MODEL` is now `grok-4.6`.
- A Grok *session* can run another vendor via a quoted
  `[model."<id>"]` block (`grok --single -m gpt-5.6-sol` returned
  `native-sol-ok`). A Grok *workflow* `agent().model` cannot: Grok 1.0.3
  returns `Unknown Task.model slug` unless the slug is `grok-4.5` or
  `grok-4.6`. The accurate workflow shape is a `grok-4.6` supervisor that
  runs `grok --single -m gpt-5.6-sol`. Claude Code mixes vendors the same
  way (CLI shell-out or a whole-session LLM gateway), not
  `agent({ model: "gpt-5.6-sol" })`.

### Fixed

- Harness detection now merges quoted `[model."id"]` entries from
  `~/.grok/config.toml` into the Grok model list so a registered Sol id
  is offered as a native node.
- `orchestra:coordinator` treated Grok Build as an external CLI only and
  called native workflows Claude-only. Grok Build 1.0.3 hosts the session
  (`GROK_AGENT=1`), exposes a Rhai `workflow` tool, and runs installed plugin
  roster agents via `spawn_subagent`.
- `orchestra:visual-coordinator` detector reported `harness: unknown` on Grok
  (it looked for `GROK_HOME` / `GROK_SANDBOX`, not `GROK_AGENT`) and dropped
  every non-default `grok models` row. It also claimed the Grok workflow
  format was unpublished, hid per-node models, and capped concurrency at 6.
  Detector now keys off `GROK_AGENT`, parses `*` and `-` model lines, reports
  `native_workflow` plus live-child / budget caps, and merges
  `~/.grok/installed-plugins` into the roster. The canvas emits Rhai, refuses
  `pipeline()` and unlisted models on native Grok nodes, and uses the host cap
  of 32.

### Changed

- `review:visual-proposal` produced pages a reviewer had to read twice. Two
  causes, both now fixed in the skill. First, the skill said nothing about the
  register, so every voice on the page wrote in its own drifting style. A third
  make-or-break rule now sets it: one idea per sentence at 25 words, active voice
  with a named actor, one word for one meaning, a gloss on first use, outcome
  first, numbers instead of adjectives, no idioms or filler. Second, openings
  narrated the process ("four advocates argued each option") instead of stating
  the problem. The opening now leads with the root problem, who it hurts, the
  cost today, and the decision at hand; provenance moves to a method note. The
  test is mechanical: delete every opening sentence that would still be true for
  a different proposal.
- The advocates, judges, and CEO write most of the page's words, so the register
  is now set at dispatch instead of repaired afterwards.
  `references/plain-language.md` carries a drop-in brief to paste into every
  agent prompt, plus per-role return shapes and word budgets — a 25-word advocate
  thesis, a judge's testable deciding factor and observable flip-condition, a
  one-sentence CEO decision. Fixed shapes make the viewpoints comparable and keep
  the cards readable side by side.
- The same reference adds a rewrite gallery (hedged filler, metaphor, actorless
  passive, adjective-as-argument, synonym drift, process narration) and an
  eight-question read-through check that now runs before publishing.

### Fixed

- `visual-proposal` wrote "bOpen" with a Cyrillic `О` (U+041E) in two places,
  which breaks any search for the roster's name.

## [1.1.136] - 2026-07-30

### Fixed

- `visual-coordinator` disabled the reasoning-effort control on shell-out nodes.
  Codex takes `model_reasoning_effort` and Grok takes `--reasoning-effort`, so a
  subprocess carries effort as a command line flag and the control belongs live.
  Found by running the skill on a real job. Only `schema` and `agentType` are
  genuinely native-only: the roster palette holds this harness's agents, not the
  other tool's, and structured return is the host runtime's mechanism.
- A shell-out node with no author-written command emitted as
  `(compose at dispatch)`, which handed the decision back to the agent and threw
  away the model and effort chosen on the canvas. The runtime now composes the
  invocation, so the settings reach the tool:
  `codex exec ... -m "gpt-5.6-sol" -c model_reasoning_effort="xhigh" "..."`.
- Redrawing the whole canvas on every dropdown change dropped keyboard focus
  mid-edit and did not scale past a handful of nodes. `syncNode()` re-scopes only
  the dependent controls for the node that changed.

### Added

- `references/decomposition.md` — the judgement the canvas exists to expose and
  the one thing the skill gave no help with: finding the repeating unit, telling
  a phase from a node, the three cases that genuinely justify a barrier, sizing
  against dispatch floor cost, when worktree isolation is actually needed, and
  what makes a verification gate worth having. A confident diagram of the wrong
  shape is worse than no diagram, because it gets approved.

## [1.1.135] - 2026-07-30

### Fixed

- `orchestra` module manifests were out of sync — Claude at 0.1.4, Codex at
  0.1.3. The gap opened in 1.1.133, when `visual-coordinator` bumped only the
  Claude side, and 1.1.134 carried it forward one more notch. Codex caches
  installed plugin contents by version, so a Codex install could keep serving
  stale skills and hooks while the Claude side looked current.

- `check-plugin-manifests.py` now validates every module's manifest pair, not
  just the root's. That blind spot is why the divergence survived two releases
  with a green check each time: the rule was written down but only enforced in
  one place, so the answer was "in sync" about a file the check never opened.

## [1.1.134] - 2026-07-30

### Added

- `review:codex-security` (review 0.1.2) — drives OpenAI's agentic security
  scanner, `@openai/codex-security`, over a repository, PR, commit, branch diff,
  or working tree, then triages, exports, and gates on what it finds.

  It answers a question nothing cheaper can: not "does a known-bad pattern
  appear" but "is there a reachable vulnerability, and how would it be
  exploited". So it sits in the standard sweep rather than behind a gate — the
  scripted and rule-based passes run first because they finish first, not
  because the agentic one has to be earned. A clean pattern sweep on untrusted
  code is a reason to run it, not a reason to stop.

  It does spend model tokens, ship source to OpenAI, and run with the operator's
  own filesystem permissions under `approvalPolicy: "never"`. The skill states
  those once, keeps `--max-cost` on every command rather than treating it as
  optional, and moves on.

  Finding is half of it. The patch-and-verify loop — `validate` a single finding,
  `patch` it, re-scan, then `scans compare` by root cause — is what turns a
  finding into proven closure, and `compare` reporting **unknown** alongside
  resolved is why it works: an unreviewed location is a coverage gap, not a fix.

  The exit-code contract gets its own emphasis because collapsing it is the
  classic CI mistake: 0 is a pass, 1 is a policy breach, and 2 is incomplete
  coverage or a runtime error. A pipeline that only checks for 1 turns every
  infrastructure hiccup into a green build, which is worse than not scanning.
  Coverage is read before anything is called clear, and `scans compare` reports
  unknown alongside resolved, since an unreviewed location is a gap rather than
  a fix.

  `scripts/preflight.sh` reports harness, resolved CLI, interpreter versions,
  credential presence, and a repository-external output directory — offline and
  read-only. It never probes with `npx`, because that would download the package
  it claims to be checking for, and it reads credential presence without
  reading values.

  References split by intent: `cli-reference.md` for the command, flag, and
  environment surface, `sdk-and-automation.md` for the TypeScript SDK, CI
  gating, pre-commit hook, SARIF upload, and fleet `bulk-scan`.

### Changed

- `review:security-ops` 1.0.8 — Paul gains a Vulnerability Scanning Workflow
  alongside his dependency and secrets sweeps, and carries
  `Skill(codex-security)`. It covers the cost-ordered sweep, tight scoping, the
  patch-and-verify loop, and the three judgment calls that decide whether a
  result is trustworthy: read coverage before calling anything clear, report
  `scans compare` unknowns beside resolveds, and read every patch before it
  lands. Incident response step 4 now proves remediation by re-scan instead of
  asserting it, and the posture report carries coverage and occurrence IDs.

  His `tools:` list keeps its explicit `Skill(...)` grants — one of the four
  agents whose least-privilege scoping is load-bearing per the context-reduction
  work — so the new capability is an added grant, not a widened one.

  Also records where `semgrep`, `codeql`, `differential-review`, and
  `secure-workflow-guide` actually come from: Trail of Bits, across the
  `static-analysis`, `differential-review`, and `building-secure-contracts`
  plugins on the `trailofbits/skills` marketplace. All four resolve by bare name
  — a plugin skill's unprefixed name invokes it unless another command claims
  that name — so the references were right; what was missing was any way for
  Paul to know the plugins are an external dependency, or what to do when one
  isn't installed. He now names the pass he couldn't run and covers the gap with
  a scoped `codex-security` scan instead of skipping it silently, which is how a
  report ends up claiming a sweep it never performed.

- Same treatment for every other consumer of those four skills, because the
  silent-skip failure was never specific to Paul: `review:code-auditor` 1.4.10
  (full install block, plus a `Skill(codex-security)` grant so its stated
  fallback is one it can actually execute), `review:architecture-reviewer`
  1.1.18, `dev-ops:devops` 1.3.9, `orchestra:agent-builder` 1.7.13, and
  `web-dev:nextjs` 1.1.11.

  Each fallback is checked against what that agent can really do rather than
  copied. `architecture-reviewer` scopes `Bash` to `git`/`gh`/`open`, so it
  cannot run a scanner at all — telling it to substitute one would have been an
  instruction it silently fails; it hands the gap to code-auditor or security-ops
  instead, naming the trust boundary it wanted analyzed.

  `orchestra:deploy-agent-team` references get the inverse warning. They already
  taught that agents only invoke skills they are told about; they now also cover
  naming a skill the session lacks, which is quieter and worse, and ask every
  spawn prompt that names one to close with "if a skill isn't available, say
  which one and what you did instead."

  The standalone CLI builds its own isolated Codex runtime and `CODEX_HOME`, so
  it is a shell-out lane available from Claude Code, Codex, and Grok alike
  rather than a Codex-only feature. The two host-dependent differences are
  recorded where they matter: `[deep_scan]` config is read only inside an
  ordinary Codex host, and a Codex session with the bundled plugin loaded can
  invoke a scan phase directly where Claude Code cannot. Host detection reuses
  the markers from
  `orchestra:visual-coordinator/scripts/detect-harness.sh`; the `CODEX_SECURITY_*`
  variables are explicitly not host signals, because a running scan sets them
  itself.

## [1.1.133] - 2026-07-30

### Added

- `orchestra:visual-coordinator` (orchestra 0.1.3) — renders a large multi-agent
  job as an editable flow chart before it runs, then emits a spec the user
  pastes back to launch exactly what they approved. Per-node model, effort and
  agent assignment; concurrency and isolation dials bounded by the host's real
  caps; the agent roster as an avatar palette.

  The constraint that shapes it: no harness runs another vendor's model as a
  native step. Claude workflows run Claude agents, Codex subagents run OpenAI
  models, Grok runs Grok. Crossing providers is always a shell-out to another
  CLI, so those nodes are rendered and emitted as subprocesses rather than
  orchestrated peers. A control offering an impossible combination is worse than
  no control, because the user configures around it and the run fails later.

  `scripts/detect-harness.sh` reads the host harness, the reachable CLI lanes,
  the models each lane actually offers, and the installed roster, rather than
  assuming any of it -- Grok enumerates per account and Codex has no enumeration
  command at all. The runtime refuses over-cap concurrency, unavailable lanes,
  and foreign models on native nodes, reporting each rather than dropping it
  silently.

  References record what Claude Code, Codex and Grok genuinely support, including
  the five claims the canvas must never make and the non-obvious Claude replay
  rule: on resume, every agent that started after the first unfinished one reruns
  even if it had completed.

## [1.1.132] - 2026-07-25

### Fixed

- The prompt router only matched a quoted example question when the user's
  sentence ended at exactly that word. Descriptions write examples as whole
  questions, and the terminal `?` was kept in the trigger, so `is everything up
  to date with our plugins?` scored zero against its own skill's
  `"is everything up to date?"` trigger. Twenty-eight phrase triggers carried
  terminal punctuation, and they were the question-shaped ones -- the phrasings
  people actually type. Edge punctuation is now stripped when the index is
  built.
- The router indexed the pre-rename plugin caches alongside the live ones, so
  93 of 296 entries were duplicates carrying ids like `bopen-tools:check-version`
  that no longer resolve. Suggesting an unresolvable skill is worse than
  suggesting nothing. Those caches are skipped, as the SessionStart hook already
  does.
- `check-version` compared every plugin against the `prompts` repository
  manifest, so each of the eighteen non-core plugins reported the core version
  as its remote and every one read as outdated. The manifest path now comes from
  the marketplace entry, which covers the ten `git-subdir` plugins in one
  repository and the plugins owned by other publishers.

### Changed

- `check-version` describes itself in the words people use to ask for it --
  plugins, stale, current, up to date -- rather than only "skill and agent
  definitions". It also states that it checks any plugin, not only core.

## [1.1.131] - 2026-07-25

### Fixed

- The SessionStart hook resolved every declared setting twice. Uninstalling a
  plugin leaves its cached copy on disk with `settings.json` intact, and the hook
  walks that cache directory, so after `bopen-tools` became `core` each session
  read every setting once from the live plugin and once from its own former self.
  Caches for the ten pre-rename names are skipped, and the exclusion retires
  itself once those directories are gone.

## [1.1.130] - 2026-07-25

### Fixed

- Claude and Codex hook commands now recover when an in-session plugin update
  replaces the versioned cache directory they originally loaded. Each command
  tries its registered plugin root first, then resolves the newest installed
  core cache instead of invoking a deleted script.
- The session-context test fixture now supplies its own coordinator settings
  declarations after those declarations moved to the orchestra plugin. This
  restores coverage for configured workflow values and the 20-setting cap;
  the complete dual-runtime hook suite passes 342 checks.

## [1.1.129] - 2026-07-25

### Changed

- `humanize` 1.0.11 now treats factual fidelity as a hard boundary. Revisions
  preserve supplied numbers, names, attribution, uncertainty, citations, links,
  capabilities, and house style; specificity must come from the source, user
  brief, or verified evidence.
- AI-writing checks now cover unsupported significance and broader-trend claims,
  sentence-ending participial interpretation, vague authority, promotional
  drift, lexical synonym churn, and canned commit or release summaries. New
  evals exercise those patterns with explicit fabrication traps. The reviewed
  Haiku benchmark scores 93.8% with the skill and 57.1% without it.
- Structural signals are contextual rather than absolute bans. Genuine
  three-part facts remain intact, short paragraph endings no longer trigger
  word-count padding, and em-dash handling follows the document's house style.

### Fixed

- Removed examples and replacement advice that invented metrics, product
  behavior, meetings, deadlines, or customer outcomes while attempting to make
  prose sound more specific.
- Reconciled contradictory guidance for `This matters because`, triads,
  paragraph endings, and em-dash spacing.

## [1.1.128] - 2026-07-25

### Added

- `humanize`: a rule against claiming nobody knows a thing. Models reach
  constantly for "the part nobody budgets for", "what nobody is talking about",
  "as far as we can tell nobody has written about this", plus hidden /
  undocumented / underrated / overlooked. It is unverifiable, and it flatters the
  writer rather than informing the reader, who notices the self-congratulation
  before the finding. Where a specific absence is checkable, name that absence
  instead — "the public changelog never mentions it" carries the same weight and
  can be checked. Resisting the urge to impress reads as more confident than
  trying to convince.

## [1.1.127] - 2026-07-25

### Changed

- **Every distribution is renamed.** The marketplace already names the
  organization, so repeating it in each plugin name added nothing. Install
  commands and every `plugin:resource` reference change with them.

  | Was | Now |
  |---|---|
  | `bopen-tools` | `core` |
  | `bopen-orchestration` | `orchestra` |
  | `bopen-plugin-dev` | `plugin-kit` |
  | `bopen-review` | `review` |
  | `bopen-web` | `web-dev` |
  | `bopen-creative` | `creative` |
  | `bopen-mcp` | `mcp-dev` |
  | `bopen-ops` | `dev-ops` |
  | `bopen-research` | `research` |
  | `bopen-public-agents` | `brand-rep` |

  The plugin-authoring module is `plugin-kit` rather than `plugin-dev` because
  Anthropic's official plugin already owns that name; two plugins sharing it
  would make every `plugin-dev:<skill>` reference ambiguous.

  Reinstall under the new names — `claude plugin uninstall bopen-tools@b-open-io`
  then `claude plugin install core@b-open-io` — and run the same pair on Codex
  after `codex plugin marketplace upgrade`.
- User state moved from `~/.claude/bopen-tools/` to `~/.claude/core/`. The
  SessionStart hook carries hooks config, router state, and the skill-activity
  log across on first run, so nothing is lost and no manual step is needed.
- Generated Codex adapters keep their `bopen-` filename prefix and
  `.bopen-tools-agents.json` ownership registry. Those identify which files in
  the shared `~/.codex/agents/` directory belong to this plugin; renaming them
  would strand every already-installed adapter.
- The core description now names Grok Build alongside Claude Code and Codex,
  matching the runtime tier `setup` already detects and plans for. `orchestra`
  names Grok as a dispatch lane.

### Fixed

- `bunx skills add` pointed at `b-open-io/bopen-tools`, which is not a
  repository and returned 404. It now points at `b-open-io/prompts`, and
  `check-docs.py` validates against the real path.

## [1.1.126] - 2026-07-24

### Added

- `humanize`: modeling a named writer on long-form work. The skill's four rules
  are subtractive and supply no shape, so a clean draft can still read as true
  statements in the order they happened. The new section takes the structural
  moves that transfer — a named concept, headings that make claims, argument
  order over chronology, a stated stake for the reader — and rejects the
  sentence-level tics, which are largely the patterns rules 1, 2, and 4 remove.
  `references/style-modeling.md` carries the procedure, per-writer move tables,
  and the measurement behind it.
- `humanize` rule 1 gains its one exception: a measured correction, where the
  dismissed half is a belief the reader holds and the pivot is evidence. The test
  is whether the first half survives as a standalone claim someone would defend.

## [1.1.125] - 2026-07-24

### Added

- `setup`: the Agent Master desktop shell can now update itself. The broker
  checks `bopen.ai/api/releases/agent-master/latest` for the installed version's
  channel, downloads the release with the signed-in bopen.ai session, verifies
  the disk image against the advertised version plus `codesign` and Gatekeeper,
  and applies it by quitting the app, swapping the bundle, and reopening. The
  outgoing bundle is kept until the replacement is in place.
- `setup`: the update surface identifies its host from a shell handshake
  (version, bundle path, process id) rather than from `--agent-master` alone, so
  a standalone `playground_server.ts` session is told the host is unsupported
  and never offers to replace an application it is not part of.

## [1.1.124] - 2026-07-24

### Added

- `bopen-plugin-dev:plugin-module-split`: splitting a plugin into a core plus
  optional modules. Covers marketplace subdirectory sourcing on both hosts, the
  `dependencies` field's silent-load behaviour, host adapter regeneration,
  symlink depth for vendored skills, and drawing module boundaries from the
  reference graph.

### Changed

- `bopen-plugin-dev:agent-auditor` gains a startup-weight dimension that runs
  before every other check. It reports the agent-versus-skill split of always-on
  cost and gates on per-agent description size, example count, and an aggregate
  token ceiling.
- `bopen-plugin-dev:benchmark-skills` covers `claude plugin eval`: the
  environment override, all six grader types, `--ablation with-without`, `--runs`
  for variance, and the three setups whose failures are indistinguishable from a
  routing miss.

## [1.1.123] - 2026-07-24

### Fixed

- **Codex custom agents survive the module split.** The adapter generator only
  scanned `agents/` at the plugin root, so the 26 agents that moved into modules
  produced no adapter and would have vanished from Codex. It now scans every
  `modules/*/agents/` directory as well, and each adapter records its real
  source path. All 29 adapters regenerate clean, and a scratch install resolves
  the curated roster across core and modules.
- Adapters also carried pre-compression descriptions, since they had not been
  regenerated since the agent rewrite. They now match their sources.

### Removed

- `ezkl`. It covers EVM and Solidity zero-knowledge ML with no relationship to
  anything else here, no home in the sibling plugins, and no premium pack
  reference.

## [1.1.122] - 2026-07-24

### Changed

- Each module owns the routing cases that exercise it. Twelve cases covering
  relocated agents and skills moved out of the core suite into
  `modules/<name>/evals/`, leaving nine in core.

## [1.1.121] - 2026-07-24

### Changed

- **bopen-tools is now a small core.** The catalog splits into nine optional
  modules: orchestration, plugin-dev, review, web, creative, mcp, ops, research,
  and public-agents. Core keeps session context, setup and hook management,
  completion auditing, session recall, routing, identity work, and every hook.
- Core falls to 15 skills and 3 agents, roughly 1,932 estimated startup tokens
  against ~25,705 before this work began.
- Modules live in `modules/` in this repository, each with its own Claude and
  Codex manifests, and register in both marketplaces by relative source path.
  Nothing is duplicated between core and modules.
- Third-party symlinked skills moved with their module, with targets adjusted
  for the extra directory depth, so vendor ownership and `skills-lock.json`
  provenance are unchanged.

### Fixed

- Relocating agents broke 28 Codex adapter directories, whose `AGENTS.md`
  symlink pointed at an agent file that had moved. Each adapter moved with its
  agent; adapters for agents that left the repository were removed.
- Repointed every in-repo reference to a relocated resource, including the skill
  and agent maps in `CLAUDE.md`.

### Note

`setup` and `visual-wayfinder` stay in core because Agent Master bundles both
into the signed desktop app and resolves them at `skills/<name>`.

## [1.1.120] - 2026-07-24

### Fixed

- `bopen-orchestration` no longer declares `dependencies: ["bopen-tools"]`. A
  declared dependency makes the loader skip the plugin silently wherever that
  dependency is absent: the module's eval suite scored 0/5 against the module
  alone, with every case reporting that no skill applied, and 5/5 with the field
  removed and nothing else changed. The module's references to core skills are
  prose recommendations, so it functions alone.
- Moved the five orchestration routing cases into the module, so each
  distribution owns the cases that exercise it.

## [1.1.119] - 2026-07-24

### Changed

- Repointed every remaining reference to relocated resources: the skill and
  agent maps in `CLAUDE.md`, four agent bodies, `commands/factory-init.md`, the
  README, and the setup playground's pack catalog now name
  `bopen-orchestration`, `paperclip`, `product-skills`, or `clawnet` for the
  resources those plugins now own.

## [1.1.118] - 2026-07-24

### Removed

- The `ceo` and `cfo` personas and `paperclip-plugin-dev`, which are
  organization simulation and Paperclip tooling. They now ship as the
  `paperclip` plugin, so a coding session no longer pays startup context for
  them. The `ceo` body carried seven references to a `Skill(paperclip)` that
  exists in no published plugin; that gap is recorded in the new repository
  rather than silently carried over.

### Changed

- `visual-proposal` references Chief through `Agent(paperclip:ceo)`.
- Three agent-routing cases covering relocated agents are retired from the
  fixture, leaving 27.
- Authored skills fall to 58 and agents to 28.

## [1.1.117] - 2026-07-24

### Changed

- **bopen-tools is now the core.** Orchestration moves out to the first optional
  module, `bopen-orchestration`: coordinator, advisor, orchestrator,
  wave-coordinator, software-factory, deploy-agent-team, claudex, and the
  agent-builder persona. Those coordinator-family skills cite each other, which
  made them the cleanest first extraction.
- Modules live in `modules/` inside this repository, each with its own Claude
  and Codex manifests, and register in the marketplace through a relative source
  path. No second repository is involved, so nothing is duplicated and nothing
  can drift.
- `bopen-orchestration` declares `bopen-tools` as a dependency, so installing
  the module pulls the core.
- Core startup surface reaches roughly 12,160 estimated tokens, down from
  ~25,705 before this work began — a 53% reduction.

### Note on terminology

Plugin distributions are **modules**. `pack` stays reserved for the premium
prompt packs sold on bopen.ai, which Agent Master manages.

## [1.1.116] - 2026-07-24

### Removed

- `clawnet-cli`, which duplicated a skill of the same name in the clawnet
  plugin. That copy was a 2.6 KB stub against clawnet's 21 KB guide, but it
  carried three sections clawnet lacked — the v0.0.33 vault composition, ORDFS
  server-side directory traversal, and the agent `icon:` frontmatter field —
  so those were merged upstream before removal rather than dropped.
- `geo-optimizer` and `saas-launch-audit`, now shipped by product-skills where
  the rest of the go-to-market work lives. `geo-optimizer` overlapped
  `ai-seo-optimization` on AI-search optimisation, so both descriptions now name
  each other as boundaries.

### Changed

- Agent tool grants and the premium pack catalog reference the relocated skills
  through their new plugin prefixes.
- Authored skills fall from 69 to 66; the model-visible startup surface reaches
  roughly 13,050 estimated tokens, down from ~25,705 before this work began.

## [1.1.115] - 2026-07-24

### Changed

- Compressed 25 authored skill descriptions to routing metadata, 15,514 to
  8,149 characters across that set. Skill descriptions overall fall from 36,635
  to 29,618 bytes. Every coined term the model cannot infer — `claudex`,
  `CLIProxyAPI`, `SKILL-MAP`, `AGENT-MAP`, `service_auth`, `ID-JAG`, `cuelume`,
  `ADW`, `monkey test` — is preserved verbatim, because for those skills the
  description is the only discovery handle. The rewriter refuses to write into
  a symlinked directory, so the 16 vendored third-party skills are untouched.
- Model-visible startup surface falls from ~15,142 to ~13,388 estimated tokens,
  and from ~25,705 before the agent pass — a 48% cumulative reduction.

### Added

- An `evals/` suite of 26 cases in the native `claude plugin eval` format,
  covering agent selection and skill selection across direct, boundary,
  ambiguous, and negative routing.

### Fixed

- `skill-check-version` tested whether a publish succeeded; the skill compares
  the installed version against GitHub. The case now matches the skill.
- Replaced `skill-agent-browser`, which expected a skill belonging to a
  different plugin and was unreachable from this one, with `skill-chrome-cdp`.

### Validation

Skill routing over 16 cases at three runs each went from 83.3% to 91.7% with no
case regressing. The full 26-case suite scores 25/26 (98.7%), with agent cases
at 10/10. A `--ablation with-without` run reports mean delta 0.8: every positive
case passes at 100% with the plugin and 0% without it, while negative cases pass
in both arms.

## [1.1.114] - 2026-07-24

### Changed

- Compressed all 31 agent descriptions to routing metadata: trigger phrases and
  explicit "not for X, use Y" boundaries, with the worked `<example>` blocks
  removed. Agent descriptions fall from 44,016 to 12,053 bytes. No agent
  capability, persona, or system prompt changed.
- Replaced enumerated `Skill(...)` grants in agent `tools:` lists with a single
  bare `Skill` grant, which widens skill access rather than narrowing it, and
  cuts agent tool lists from 14,865 to 4,527 bytes. Base tool scoping is
  unchanged, including `Bash(git:*)`-style restrictions. The security- and
  publish-sensitive agents — code-auditor, security-ops, devops, payments —
  keep their explicit lists.
- Model-visible startup surface falls from ~25,705 to ~15,130 estimated tokens.

### Added

- `scripts/plugin-weight.py` now measures agent `tools:` bytes and description
  example counts, reports a combined model-visible startup total, and gates on
  `--max-agent-description-chars`, `--max-agent-examples`, and
  `--max-startup-tokens`. The report previously showed agents as a bare count,
  so a budget gate built on it would have guarded skills only.
- `scripts/run-agent-routing.py` records agent selection from fresh headless
  Claude sessions via `claude -p --plugin-dir` with an isolated
  `CLAUDE_CONFIG_DIR`, so a source tree can be validated before it is
  published. `--runs` samples each case and reports the majority, because
  single samples flip often enough to invent differences that are not real.
- 30 agent-routing cases in `benchmarks/fixtures/agent-routing-cases.json`
  covering direct, boundary, ambiguous, and negative selection, with recorded
  results in `benchmarks/results/`.

### Fixed

- `agent-builder` listed "deploy this as a ClawNet bot" as a trigger, which
  collided with `devops` and mis-routed deployment requests. It now defers
  deployment explicitly. The collision predated this release and was masked by
  the longer descriptions.

### Validation

Routing was measured before and after compression over the same 30 prompts.
Precision was 100% in both arms — neither ever selected a forbidden agent.
Recall went from 92.6% / 85.2% (two runs, verbose) to 96.3% (majority of three
runs, compressed), and the number of cases that flipped between identical runs
halved from 4/30 to 2/30. Identical prompts cost 29% fewer tokens.

## [1.1.113] - 2026-07-24

### Fixed

- Corrected the Codex context snapshot so a static `prompt-input` capture no
  longer misreports zero omitted skills when the runtime budget warning is
  unavailable. Optional `codex exec --json` events now provide the
  authoritative omission count and description-removal state, and the live
  harness accepts the recorded event stream without adding model calls to the
  deterministic tier.

## [1.1.112] - 2026-07-24

### Added

- Plugin context diagnostics: `plugin-weight.py` inventories skill, agent, and
  command routing/on-demand weight; exact Claude and Codex snapshot tools parse
  live or recorded host output; install-parity checks compare source, packaged,
  and installed inventories without modifying caches.
- Deterministic context-harness tests cover multiline frontmatter, symlinked
  third-party skills, host invocation policies, prompt/detail parsing, semantic
  version ordering, and inventory drift.
- A recorded-result skill-routing evaluator reports precision, recall,
  omissions, forbidden activations, and confusion data independently from the
  existing output-quality benchmark.
- `run-plugin-harness.py` provides deterministic, hook, and live-host release
  tiers, with architecture and operator guides under `docs/`.
- Refreshed five stale generated Codex agent adapters and their ownership
  manifest from the 1.1.111 authored agent sources.

### Changed

- Replaced the README's fixed-budget workaround with host-specific diagnostics,
  explicit-only policy guidance, and the planned small-core/optional-domain-pack
  architecture. This release does not change skill descriptions, routing,
  invocation policy, hooks, or public capabilities.
- Stabilized the session-context hook fixture by preventing its intentionally
  prepared router index from being treated as stale, eliminating a macOS
  cleanup race with the asynchronous index builder.

## [1.1.111] - 2026-07-24

### Added

- `shadscan` (1.0.0): new skill that drives the `@shadscan/cli` static analyzer
  through an audit → fix → re-score loop against shadcn/React apps, covering the
  six scored categories (foundation, interaction, states, accessibility, forms,
  production-polish), the AI-agent handoff modes (`--format prompt`,
  `--apply --agent claude`), and the CI score gate (`--fail-under`, GitHub
  Action, pre-commit). Deep flag reference, JSON notes, and a per-category fix
  playbook live in `references/reference.md`.

### Changed

- `designer` (Ridd, 1.0.22), `nextjs` (Theo, 1.1.10), and `tester` (Jason,
  1.3.17): wired the new `shadscan` skill into the shadcn-capable line with a
  maker/checker split — Ridd is the primary fixer (categories map onto his
  accessibility/states/forms patterns), Theo the secondary fixer for structural
  and composition findings, and Jason owns the CI `--fail-under` gate rather
  than applying UI fixes.

## [1.1.110] - 2026-07-21

### Added

- `hammertime` (1.0.2): rules can now declare `cwd_prefix` as a path string or
  array of path strings. Scoped content and timer rules run only when
  `CLAUDE_PROJECT_DIR` (or the process working directory when unset) starts
  with an expanded prefix; malformed scopes warn on stderr and are skipped.
  Rule authoring guidance and status/management tables now expose scope while
  preserving global behavior for rules without the field. Deterministic
  scoring now excludes complete quoted and inline-code spans, taking the
  project-owner corpus from F1 0.89 to 1.00 without losing true positives.

## [1.1.109] - 2026-07-17

### Changed

- `nextjs` (Theo, 1.1.9): react-doctor is now a completion gate on ALL nontrivial React/Next.js work, not just new projects — run `npx -y react-doctor@latest . --verbose --diff`, add zero findings, treat a regression like a failing test. New projects still must hit a full score of 100.

## [1.1.108] - 2026-07-17

### Changed

- Refreshed third-party vendored skills to latest via `skills update` (macos-design, wayfinder; skills-lock hashes updated). The ext-apps and json-render sources need a per-source `npx skills add <source> -y` refresh (flagged as follow-up).

## [1.1.107] - 2026-07-17

### Changed

- Context-efficiency pass on two heavy skills — detail relocated to `references/`
  via progressive disclosure, no information lost, triggers unchanged:
  - `create-next-project` (2.0.3): SKILL.md 3851 → 1967 words (663 → 266 lines);
    build-team, database-provisioning, and deployment-workflow detail moved to
    new reference files.
  - `hammertime` (1.0.1): SKILL.md 2460 → 1998 words; schema-field internals,
    extra examples, and skill-invocation/mode-inference tables moved to
    `references/rule-design.md`. Corpus-driven methodology preserved.
  - Core orchestration manuals (coordinator, software-factory, visual-proposal,
    advisor) were deliberately left full — they are meant to load when triggered.
  - The `convert-web-app` refactor was reverted: it is a third-party symlinked
    skill (skills-lock.json / modelcontextprotocol ext-apps) and belongs upstream.

### Changed

- shadcn accuracy pass across the design agents, aligning them to the official
  `Skill(shadcn)` (vercel plugin) and CLI v4:
  - `designer` (Ridd, 1.0.21) — fixed a wrong flag (`--base base` → `--base base-ui`),
    reframed `Skill(shadcn)` as the authority, corrected non-interactive init
    (`-d`/`-f`, not `--yes`), and added the CLI v4 additions most agents didn't know:
    project templates (`init --template`), `registry:base`, `registry:font`
    (typography as a first-class registry — the "type sets"), the full style-preset
    set (vega/nova/maia/lyra/mira/luma/sera), Base UI, and the new chat components
    (MessageScroller, Message, Bubble, Attachment, Marker). Deprecated flags noted.
  - `nextjs` (Theo, 1.1.8) — same authority framing + recent-additions summary.
  - `agent-builder` (1.7.12) — added the "AI Elements requires `--base radix`" caveat.
  - `references/design/shadcn.md` — prepended a staleness banner; the 1113-line doc
    predates CLI v4 (interactive init, removed `--style`/`--base-color`/`--css-variables`)
    and now defers to `Skill(shadcn)`. Full trim tracked for the skill-efficiency pass.

## [1.1.105] - 2026-07-17

### Changed

- `humanize` skill (1.0.8): added an "Assistant & Formatting Tells" section to
  `references/structures.md` covering the output-layer signatures our prose rules
  didn't already catch — sycophantic openers, collaborative closers, knowledge-
  cutoff disclaimers, curly quotes, emoji on headings, Title Case headings,
  mechanical boldface, and inline-header vertical lists. Adapted from the
  24-pattern checklist in the MIT [ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills)
  (our skill already covered the other ~20 patterns in more depth). Benchmarked
  core rules and scoring untouched.

## [1.1.104] - 2026-07-16

### Added

- `ui-audio-theme` skill (1.1.1): synthesized UI sound support, adopting lessons
  from the MIT [cuelume](https://github.com/Danilaa1/cuelume) library. Two new
  references and an asset:
  - `references/interaction-taxonomy.md` — a production-agnostic 14-moment
    vocabulary (chime, tick, press, release, toggle, success, error, page,
    loading, ready…) with the restraint rules that keep UI audio from becoming
    noise (a distinct sound per moment, hover throttle, paired press/release,
    silent fallback), mapped onto the skill's event-map coverage domains.
  - `references/cuelume-web-delivery.md` + `assets/cuelume-event-map.json` — a
    synthesized **web** micro-interaction delivery path via cuelume for crisp,
    deterministic clicks, chosen per event alongside the ElevenLabs sample
    pipeline (which stays for bespoke/branded/ambient/voice and any file target
    like game/TV/desktop). All 30 semantic events are mapped to cuelume's 14
    sounds with per-event coverage ratings and an `elevenlabs_recommended` flag.
  - SKILL.md gains a "Delivery paths" section and taxonomy pointers. cuelume is
    an external dependency the consuming app installs; it is not vendored into
    this repo. A native recipe synth that renders audio files (for game/desktop
    targets cuelume cannot serve) is a deliberate follow-up, gated on the first
    concrete file-export need.

### Added

- `claudex` skill (0.0.1): a standalone escape hatch for running the Claude Code
  harness on **GPT-5.6 Sol** via a local **CLIProxyAPI**, billed against a
  ChatGPT/Codex subscription — for when Anthropic usage runs out mid-session. The
  normal `claude` command is untouched; `claudex` is a separate zsh alias that
  reroutes one invocation through the proxy. Crisis-triggering description fires
  on "my usage ran out" / "run Claude Code on GPT-5.6 Sol"; the one-time macOS
  setup (Homebrew install, conf edit, launchd service, browser OAuth, alias) and
  the drift troubleshooting live in `references/`. Chosen over folding into
  `setup` or a docs-only note because only a live skill description can fire at
  the moment the wall hits.
- `setup` manifest: a `cliproxyapi` CLI row (used by `claudex`) so a general
  harness audit surfaces a missing or dead proxy and points at the skill —
  audit-only, no install logic added to `setup`.

### Added

- `visual-proposal` skill (0.0.10): a **CEO final-call** stage — after the
  advocates and judges, `Agent(bopen-tools:ceo)` (Chief) makes the last, decisive
  call, weighing the business and the user holistically (technical debt priced as
  interest, scope creep, reversibility, user benefit), with the single thing that
  would change his mind. Added a drop-in **interactive-choices** component
  (`references/interactive-choices.md`): selectable radio-style option cards for
  every decision plus a copy-response button that emits a clean, version- and
  link-stamped block for pasting back to the agent — including the required
  Agree / Agree-with-caveats / Disagree control on the CEO's call. Wired
  `Skill(bopen-tools:humanize)` into the flow: every advocate/judge/CEO humanizes
  its return, and the host humanizes the final page copy.
- `ceo` agent (Chief, 1.0.8): a **Decision Lens** section for making the final
  call on a technical proposal — speed-and-quality via staged release gates (not
  a binary), technical debt as a priced loan, scope guarded by "what do we stop?"
  and banking freed capacity into debt paydown, a checkable user-advocacy gate,
  tie-breaking authority, and engaging the architecture directly. Grounded in
  current (2026) engineering-leadership thinking.

## [1.1.101] - 2026-07-16

### Fixed

- `visual-proposal` skill (0.0.9): the judging bench now runs by DEFAULT as part
  of the standard flow (advocates → cross-examination → judges), instead of only
  when the user explicitly asked for a verdict. Fresh runs were producing three
  advocates and no judges because the bench was gated behind an explicit request.
  Clarified that this does not violate Rule 1: a bench is a panel of attributed,
  usually-split verdicts with flip-conditions — not the *author* handing down one
  foregone conclusion — so neutrality is preserved while the proposal stays
  decision-useful. Skip the bench only for a page with no real decision.

## [1.1.100] - 2026-07-16

### Changed

- `visual-proposal` skill (0.0.8): make the multi-agent advocacy panel the
  DEFAULT for any proposal with a real option-decision (no longer opt-in), and
  add a lean "Casting the panel" section — pick real named agents from the roster
  (Front Desk / the `agents/*.md` files), then run the new bundled
  `scripts/embed-avatars.sh` to source each avatar (local
  `~/code/bopen-ai/public/images/agents/{slug}.png` or the published
  `bopen.ai/...`), downscale, and emit an inline `window.AV` data-URI map (the
  Artifact CSP blocks external images). Moves the repetitive fetch/downscale/embed
  work out of prose and into a script, so agents reproduce the named roster
  advocates, avatars, and judging panel instead of a plain writeup.

## [1.1.99] - 2026-07-15

### Changed

- `visual-proposal` skill (0.0.7): document the reframe re-run. When the user
  changes which options are in play or the principle separating them (not just
  picks a winner), re-brief the advocates to re-propose and re-fire the judging
  bench on the new points of contention rather than only editing the conclusion
  text — grounding the re-run with the same rigor, and marking the prior round
  superseded rather than deleting it.

## [1.1.98] - 2026-07-15

### Documentation

- Synchronized the public `visual-proposal` inventory with 0.0.6: a concrete,
  buildable premise challenge becomes a first-class option in advocacy and
  judging.
- Hardened the OrdFS collection implementation plans after source-level review:
  exposed the item rarity type mismatch, required complete MAP fields and
  normalized collection IDs, separated MAP-byte invariance from AIP validation,
  gated authoritative membership on a collection-matching signer, and made the
  documented whole-output AIP mismatch an explicit stop condition. Also
  reconciled the docs plan's changed-file criteria and clarified token icon,
  parent, and application-level ownership semantics.

## [1.1.97] - 2026-07-15

### Changed

- `visual-proposal` skill (0.0.6): a premise-challenging voice that proposes a
  concrete, buildable alternative is now promoted to a first-class option —
  full cross-examination (advocates attack it by name, it attacks them) and the
  judging bench re-runs to include it — rather than being sidelined as a
  non-judged sidebar. Only a voice that questions the framing without offering a
  buildable option stays a marked premise-challenge. Added the buildability tell
  and a reminder to ground the fourth option with the same rigor as the rest.

## [1.1.96] - 2026-07-15

### Changed

- `visual-proposal` skill (0.0.5): added the premise-challenging voice — an
  advocate that disputes a proposal's load-bearing assumption ("does this even
  need to be a collection?") rather than picking among the presented options.
  It gets an equal-weight card marked as challenging the framing, is not scored
  against the option advocates or ruled on by the judging bench, and what it
  surfaces folds into the open questions as an upstream decision the reviewer
  settles first.

## [1.1.95] - 2026-07-15

### Fixed

- Bypassed environment HTTP proxies with a direct loopback socket for Agent
  Master's Portless readiness requests, preventing clean CI proxy settings
  from intercepting local tool health checks.

## [1.1.94] - 2026-07-15

### Changed

- `visual-proposal` skill (0.0.4): link out to browsable sources. Whenever a
  proposal names something with a URL — a repo, file, PR, issue, doc page, or
  deployed app — it must be a clickable `<a target="_blank">`, since the Artifact
  CSP blocks embedding external resources but not outbound navigation. The
  landscape section in particular links every repo/file/PR reference so the
  reviewer clicks straight through to the real code.

## [1.1.93] - 2026-07-15

### Documentation

- Documented Agent Master's loopback-plus-`Host` readiness strategy for local
  Portless tools so the public runtime contract matches the shipped broker.

## [1.1.92] - 2026-07-15

### Fixed

- Made Agent Master's HTTP Portless readiness probes connect through loopback
  while preserving each tool's public hostname, avoiding multi-label
  `.localhost` resolver failures on clean macOS release runners.

## [1.1.91] - 2026-07-15

### Changed

- `visual-proposal` skill (0.0.3): added a "landscape / what already exists"
  section to the proposal spine — an inventory of existing specs, code, and
  tools with where each lives and a status chip, framed explicitly as
  orientation and NOT a judging input. Documented the agent sign-off affordance
  (cluster the advocate avatars on a fact's card, straddling its top edge, to
  show a group verified it) and the requirement to show each advocate/judge's
  avatar, name, and role. The judging bench now keeps each judge's "would flip
  if" condition as the actionable tiebreaker.

## [1.1.90] - 2026-07-15

### Fixed

- Extended Agent Master's managed-interface readiness window to 90 seconds so
  cold standalone Deck Creator and Visual Planner starts do not fail on clean
  release machines under load.

## [1.1.89] - 2026-07-15

### Changed

- Documented `visual-proposal`'s optional advocate debates and user-requested
  judging panels in the public skill inventory, keeping release documentation
  synchronized with the expanded skill surface.

## [1.1.88] - 2026-07-15

### Changed

- Expanded `visual-proposal` with option-by-option cross-examination and an
  optional independent judging bench. Judges may rank or name a winner only
  when the user explicitly requests a recommendation or verdict; their fixed
  lenses, rationales, tally, and dissent remain separate from the neutral
  option cards and do not replace the human decision.

## [1.1.87] - 2026-07-15

### Added

- Added `visual-proposal`, a grounded, diagram-led workflow for presenting
  unbuilt designs, RFCs, roadmaps, and neutral option comparisons as a single
  self-contained, theme-aware HTML page.
- Added a five-plan OrdFS collection roadmap with explicit TODO gates,
  cross-repo dependencies, stop conditions, linked source material, and a
  dedicated findings section. Publishing these plans does not approve their
  implementation.

### Fixed

- Made Agent Master wait for a successful tool-specific readiness probe and
  expected product marker, preventing a wildcard broker 404 from being treated
  as a successfully launched Deck Creator, Visual Planner, or Visual Wayfinder.
- Restored setup-playground typechecking by keeping the pack-dependency test
  fixture synchronized with the required harness-state contract.
- Reconciled the OrdFS plan's shared-content draft with its compatibility
  invariant: collection and collectionItem MAP envelopes and AIP authorship
  remain unchanged while only item content becomes a reference.

## [1.1.86] - 2026-07-15

### Changed

- Added a production standalone build for the Agent Master broker so the
  signed desktop app can run the local configurator without a bOpen Tools
  checkout or a user-installed dependency tree.

## [1.1.85] - 2026-07-15

### Added

- Added an origin-restricted Agent Master broker that lets bopen.ai detect an
  explicitly enabled desktop session and launch only Deck Creator, Visual
  Planner, and Visual Wayfinder through fixed Portless namespaces.
- Added an isolated static server for Visual Wayfinder so its active HTML runs
  on `wayfinder.agent-master.localhost` instead of the privileged broker
  origin.

### Changed

- Made the setup playground honor Portless-provided host, port, and public URL
  values and require `--agent-master` before exposing the local broker API.
- Protected website-to-desktop launches with an exact origin allowlist,
  Private Network Access preflight support, and an ephemeral per-process
  connection capability.

## [1.1.84] - 2026-07-15

### Changed

- Made `x-research` resolve the newest canonical general-purpose Grok model
  from the live xAI catalog for every research task, while preserving verified
  versioned model pins for reproducible work.
- Routed Parker's Grok research through the skill-owned request wrapper instead
  of duplicating model selection and response parsing in the agent prompt.

### Fixed

- Prevented lagging aliases such as `grok-latest` and `grok-4-latest` from
  silently selecting Grok 4.3 when Grok 4.5 is available.
- Kept model selection and the Responses API request in one process so a shell
  tool boundary cannot discard the chosen model.

## [1.1.83] - 2026-07-15

### Changed

- Rebuilt the audio picker's main screen as a responsive event workbench with
  always-visible waveform cards, a clear selected-take state, direct
  waveform-to-editor interaction, compact icon actions, and contextual
  cross-event assignment controls.

### Fixed

- Kept generated takes inline after deletion instead of collapsing their
  containing list.
- Made accepted candidates and revisions visibly persistent after reopening
  the picker, including candidates selected for more than one event.

## [1.1.82] - 2026-07-15

### Added

- Added a visual waveform editor to `ui-audio-theme` with draggable and
  keyboard-adjustable trim handles, click-to-seek, selection playback, labeled
  fade/volume/reverb/delay sliders, reset, and non-destructive revision saves.
- Added an existing-product UI-audio audit workflow, event-map template, and
  validator covering routes, overlays, async work, authentication, payments,
  blockchain operations, keyboard navigation, gamepad input, visual
  alternatives, and repetition policy.
- Added first-class `item-hover`, `nav-item-hover`, `tx-pending`, and
  `tx-confirmed` theme slots, with transaction-boundary and tooltip-separation
  guidance for application integrations.

### Changed

- Expanded Frames, the audio specialist, to invoke `ui-audio-theme` for
  existing-site audits, semantic wiring reviews, theme generation, visual
  editing, and accepted-asset handoff.
- Made the picker compact around one shared editor and added cross-event
  assignment, candidate deletion, accepted-sound history, and legacy theme-file
  adoption without requiring regeneration.

### Fixed

- Preserved existing manifest entries during single-slot or category-limited
  regeneration instead of erasing previously accepted sounds.
- Removed the vague `soften edge` shortcut and exposed its underlying audio
  concepts as explicit fade-in and fade-out controls.

## [1.1.81] - 2026-07-15

### Added

- Added `auth-md`, a production-oriented guide to the experimental WorkOS
  auth.md v0.6.0 agent-registration proposal. It covers RFC 9728 discovery,
  agent and service flows, service-owned claim ceremonies, ID-JAG providers,
  Better Auth adaptation, consent, account linking, token separation,
  revocation, audit, and incident response, plus a GET/HEAD-only discovery
  probe and behavioral evals. Its reviewed cache-free sequential benchmark
  scores 67% with the skill versus 7% baseline across three adversarial cases
  (+60 percentage points).

### Changed

- Expanded Satchmo's agent-architecture routing to invoke `auth-md` for agent
  identity, delegated signup, ID-JAG, and agent-facing OAuth work while keeping
  WorkOS auth.md, Better Auth Agent Auth, OAuth Dynamic Client Registration,
  and RFC 8628 Device Authorization explicitly separate.

## [1.1.80] - 2026-07-14

### Added

- Added `visual-wayfinder`, a build-free visual decision workbench that wraps
  one active Wayfinder ticket with choice cards, ranges, rankings, toggles,
  tradeoff tables, consequence previews, a renderer-independent answer
  envelope, and an accessible text fallback. A polished self-contained demo
  documents the intended desktop and mobile experience.
- Added Agent Master `skillInterfaces` discovery and an **Open Visual
  Wayfinder** entry. The desktop configurator derives a trusted bopen.ai link
  from plugin and skill slugs; it does not run the skill, persist its answers,
  or add another build step.
- Added a current `plugin-settings` skill covering Claude Code `userConfig`,
  secure storage, settings boundaries, project-owned configuration, and the
  Agent Master discovery contract.
- Added pinned JSON Render 0.19 imports for MCP Apps, directives, and devtools,
  alongside refreshed core, React, and shadcn guidance.

### Changed

- Refreshed `generative-ui`, `mcp-apps`, and Orbit's MCP specialist guidance
  against JSON Render 0.19.0, MCP Apps SDK 1.7.4, the 2026-01-26 stable Apps
  specification, and current Claude Code plugin settings. The guidance now
  requires flat React specs, capability negotiation, exact resource CSP,
  app-only submission tools, bounded `structuredContent`, useful text
  fallbacks, and explicit production hardening around `@json-render/mcp`.

## [1.1.79] - 2026-07-14

### Changed

- Expanded `design-game-ui` with an explicit capability and ownership map for
  UI audio, generated visuals, diegetic 3D, application integration,
  constrained-device performance, and traversal testing. Ridd now invokes
  `ui-audio-theme` and Frames when actual sound assets are requested while
  retaining the semantic event, accessibility, repeat, and acceptance contract.
- Documented bounded handoffs to Lisa and Gemskills, Kris, Theo, Torque, and
  Jason, plus research escalation to Parker and `x-research`, so related
  capabilities are composed when triggered rather than dispatched for every
  game or television interface task. Narrowed Ridd's former generic audio-skill
  trigger to requested sound production or an approved feedback-event map.
- Clarified that `ui-audio-theme` is the single UI-sound production workflow
  and made its local visual picker the default feedback loop for game HUD and
  television navigation sounds. Generated baselines now require explicit
  per-slot user audition and acceptance before Frames hands assets to the
  runtime owner; `design-game-ui` retains only semantic event requirements.

## [1.1.78] - 2026-07-14

### Fixed

- Removed the unsupported top-level `_comment` field from the Codex hook
  manifest. Codex 0.144.1 rejects unknown hook-config fields and could skip the
  plugin's hooks on a fresh install; validation now locks the accepted schema.

## [1.1.77] - 2026-07-14

### Added

- Added `design-game-ui`, a Ridd-owned workflow for converting existing app
  content into controller- and remote-first game HUDs and television
  interfaces. It covers semantic action maps, deterministic focus navigation,
  Back-stack behavior, ten-foot safe areas, remapping, accessibility,
  performance, testing, and telemetry.
- Added Agent Master's **My Packs** library, device sign-in flow, local
  dependency checks, and setup-plan integration for purchased packs.
- Added declarative repository and skill settings with schema validation, plus
  bounded SessionStart context injection for explicitly opted-in, non-sensitive
  values.
- Added documentation integrity checks so release metadata, the changelog, and
  public README inventories cannot silently drift apart.

### Changed

- Expanded Ridd's routing contract to own two-dimensional game HUDs,
  controller/remote navigation, and ten-foot television shells, with explicit
  handoffs for diegetic 3D work and framework-heavy integration.
- Reconciled the README with the authored skills, complete agent roster, slash
  commands, hooks, Agent Master features, settings contract, benchmark coverage,
  repository structure, and current marketplace update flow.
- Tightened plugin publishing guidance so every user-visible change updates
  this changelog, public-surface changes update the README, and Claude/Codex
  manifests and caches are released together.

### Fixed

- Stopped prompt-router indexing from turning words inside quoted examples and
  negative routing clauses into broad positive triggers. This keeps generic
  keyboard-focus and gameplay-control work out of `design-game-ui`, while
  diegetic and world-space interface requests route to Kris.

## [1.1.76] - 2026-07-14

### Added

- Added Agent Master's `--pack` dependency pass. It reads a pack table of
  contents or `pack.json`, computes the required plugin closure, and shows
  required-versus-installed state with runtime-specific commands.

### Changed

- Allowed the Agent Master playground to install validated missing pack
  dependencies only after the user explicitly selects **Install missing**;
  the zero-install fallback remains read-only and emits a plan.

## [1.1.75] - 2026-07-14

`1.1.75` was the manifest version at the end of the reconstructed period below.
The repository did not keep contemporaneous notes for this individual patch;
this heading records the last documented manifest boundary, not a claim that
the full historical baseline shipped in one release.

## Historical baseline: 1.0.14–1.1.75 (reconstructed)

This baseline was reconstructed from repository history for changes made
between the `v1.0.13` tag on 2026-01-19 and plugin version `1.1.75` on
2026-07-14. The project did not maintain contemporaneous patch-by-patch release
notes during that period, so the grouped summary below records meaningful
product changes without assigning every commit to a release that was not
tagged.

### Added

- Added dual Claude Code and Codex plugin distribution, paired manifests,
  generated Codex agent adapters, a safe adapter installer, and cross-host hook
  manifests.
- Added the unified `setup` skill and Agent Master UI for live harness
  detection, plugin and dependency inventory, hook configuration planning,
  runtime-specific setup prompts, catalog browsing, and session status.
- Added orchestration workflows including `orchestrator`, `coordinator`,
  `advisor`, wave coordination, and explicit specialist/worker boundaries.
- Added software-factory planning, free-roam exploratory testing, visual diff
  reviews, UI audio themes, MCP Apps development, Chrome CDP automation,
  Paperclip plugin development, HTML-to-PDF templates, Persona tooling, cost
  tracking, and EZKL workflows.
- Added specialist personas for executive leadership, finance, security,
  training, cartography, creative 3D, community management, and native desktop
  development, alongside expanded roster and front-desk routing.
- Added HammerTime behavioral rules, prompt routing, roster and skill-activity
  hooks, hook setup controls, session contracts, and a local benchmark runner.
- Added skill provenance through `skills-lock.json`, ClawNet publication
  metadata, and on-chain attestation artifacts.

### Changed

- Consolidated agent personas as the canonical source for generated Codex
  adapters and clarified which app-specific agents stay in their owning
  repositories.
- Refined model routing and provider boundaries for Claude, Codex, Grok, and
  read-only advisor lanes; updated agent skills and descriptions to trigger on
  user intent rather than generic role labels.
- Reworked HammerTime with scored detection, full-turn evaluation, timer and
  pause controls, loop limits, clearer diagnostics, and safer fallbacks.
- Updated the setup playground with the bOpen visual system, plugin navigation,
  live plan state, sound feedback, runtime tiers, and catalog links.
- Moved statusline distribution to the standalone `claude-peacock` plugin and
  retired or consolidated obsolete and duplicate commands, agents, and skills.

### Fixed

- Fixed command and hook parsing edge cases, destructive-command false
  positives, structured deny behavior, apply-patch path handling, session
  deduplication, and friendlier safe-alternative messages.
- Fixed xAI response extraction and control-character handling for newer Grok
  reasoning responses.
- Fixed stale agent adapters, skill references, model names, plugin cache/update
  guidance, and numerous setup and playground state inconsistencies.

### Security

- Added `damage-control`, `bouncer`, and `publish-gate` protections across both
  supported hosts, including sensitive-path and destructive-operation checks.
- Isolated browser content from privileged hook context and added safer browser
  intent guidance.
- Removed `ccusage` integration after a supply-chain concern and strengthened
  secret scanning, token setup, and authenticated publishing workflows.
