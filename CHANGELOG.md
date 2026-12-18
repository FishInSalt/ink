# Changelog

All notable changes to Ink (formerly imp) are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). While Ink is at
0.x, minor releases may include behavior changes. Historical entries retain
their original release identity.

## [Unreleased]

## [0.6.4] - 2026-12-18

### Fixed

- **Bash commands waiting for input.** The non-interactive Bash tool now
  defaults to `/dev/null` instead of leaving an unused input pipe open.
  Without paths or explicit input, `rg pattern` searches the working directory.
  Pipes, redirections and here-documents still work, including empty pipes.

### Changed

- **Bundled web search example.** Remove the repeated external-content warning
  from the `web_search` and `url_read` tool descriptions and new results. Saved
  results with the old prefix still display correctly on replay. Web content
  remains untrusted. Separately copied extensions are not updated automatically.

### Documentation

- Link to installation and agent-loop guides from both READMEs. Explain how
  to avoid searching the entire working directory when a file list is empty.

## [0.6.3] - 2026-11-18

### Fixed

- **Codex conversation history across models.** Replay assistant text without
  a compatible message ID as plain assistant content, fixing the `input_text`
  HTTP 400 when switching a ChatGPT subscription session to another model or
  continuing legacy history. Preserve exact-model native replay, tool-call
  order and existing session files. No migration or re-login is needed.

## [0.6.2] - 2026-11-12

### Fixed

- **Interrupted main-session resume.** At `-r`, `-c` and `/resume`, preserve real
  results and append explicit unknown-outcome errors only for missing results
  in the final assistant tool batch. Do not replay tools or inspect older
  batches. Reject malformed non-string/empty call or result identities and
  ambiguous pairing before changing the file. Failed interactive resumes keep
  the previous conversation; write-requiring active-file resumes refuse before
  repair. Successful recovery is idempotent, with a visible notice after replay.
- **Fast error guidance.** Add the normal-mode retry hint only for explicit
  structured service-tier rejections, not unrelated auth, quota, network,
  context or protocol failures. Preserve original errors, request speed,
  credential routing and existing retry behavior; no silent normal fallback.
- **Stream-interruption diagnostics.** Publish only fixed connection-closed
  wording and recognized socket codes, not arbitrary transport/cause messages
  that may contain credentials or URLs. Preserve the raw cause for local
  debugging, without copying it into public messages or run-error logs.
- **Context-recovery classification.** Specific structured error codes take
  precedence over reasons and message text, preventing tier and other
  non-context rejections from triggering an unnecessary summary and retry.
  Keep generic-error and missing-incomplete-reason fallback for genuine
  overflows, and require stronger evidence than a bare `context length` mention.
- **Release documentation.** Correct the stale `0.6.1` publication status,
  distinguishing historical evidence from read-only metadata observations.
  Global installation remains a separate operator action.

## [0.6.1] - 2026-11-12

### Fixed

- **Startup model after trust.** Resolve project/global model defaults after the
  current session trust decision, so first `--trust`, interactive approval and
  session-only approval apply the project's default immediately. Parsing and
  help/version no longer read project settings or trust records. Preserve
  explicit/env selections, saved/model-less restore rules and Fast identity.
  Print now resolves trust before credential preflight, but still loads no
  extensions or Runner/session/log/MCP on preflight failure and keeps stdout
  empty; pending trust notes go to stderr. Explicit trust flags may therefore
  record or repair trust before a later credential failure.
- **Model-list fallback ownership.** On default API-key endpoint discovery
  failure, consistently try the cached public catalog before shared static
  choices. Preserve all four bundled Moonshot choices on both platforms,
  authoritative subscription empty lists and custom-endpoint boundaries.
- **CI search prerequisites.** Use isolated, signed official Ubuntu sources
  with explicit amd64 filtering and bounded acquisition instead of the hosted
  image's mirror list. Installation failures and required-tool checks remain
  fatal; this does not claim to repair every hosted DNS failure. Keep public
  metadata outside private runner-home ancestors and require actual `_apt`
  access before acquisition, without widening existing directory permissions.
- **FIFO watchdog readiness.** Start the short fixture fault countdown only after
  externally verifying worker/holder ownership. Keep the independent ten-second
  startup/scenario cap, cleanup budget and test deadline unchanged.
- **Login test readiness.** Observe saved-key UI completion instead of assuming
  durable credential writes finish in one render interval. A gated real-save
  regression covers delayed persistence without changing production auth.
- **Post-publish registry verification.** Separate successful publication from
  pending metadata verification. Future workflows use bounded exact-version,
  source-commit and tarball checks for up to ten minutes, report setup/summary
  failures accurately, and never automatically publish again. Artifact integrity
  and provenance still require separate verification.

### Changed

- **Project trust consistency.** Share project resource paths between trust
  detection and loaders. Pass one captured `projectTrusted` decision from both
  CLI modes to Runner and MCP; MCP no longer infers general trust from a
  settings-only permission. Keep legacy per-resource options/defaults and
  explicit denials, global/explicit resources, session-only approvals without
  persistence, source ordering and each loader's existing file-kind checks.
- **Implementation simplification.** Remove the unreachable private legacy tool
  fold path, redundant activity-label/layout work and the Runner's duplicate
  child-tool factory. Separate pure model references from provider construction,
  use one catalog store, and read settings values/sources from one snapshot per
  refresh. Keep exported Fold APIs, activity label string compatibility and
  existing child presentation-hook timing. The undocumented internal
  `modelMaxTokensFor` export moves from `provider/catalog` to
  `provider/model-limits`; direct imports of the old internal location must change.
- **Conservative old lease handling.** Refuse non-directory child lease artifacts
  without reading, deleting or automatically migrating them. Inspect old
  single-file leases manually; current candidate-directory mutual exclusion
  and recovery rules are unchanged.
- **Owned test runtime.** Confine fixtures to private per-invocation temporary
  roots, including watch cancellation/reruns, and replace nested Vitest lease
  roles with plain Node+tsx workers and bounded parent cleanup. Retire OS-temp
  prefix scanning and automatic 24-hour deletion; nonempty roots and diagnostics
  are retained for manual inspection. Design-only edits no longer deploy Pages.

## [0.6.0] - 2026-11-11

### Added

- **Codex Fast requests.** Offer `·fast` selections for all account-listed Codex
  models with positive capability evidence, using account tier hints before a
  pinned official catalog fallback. Send the base model with
  `service_tier: "priority"`, independently of thinking. Preserve speed across
  sessions, children and summaries; never silently select normal processing or
  API-key billing. Fast may consume more allowance. A separately authorized
  42-request experiment observed improved delivery/latency for its workload,
  with all terminal tiers reporting `default`; it does not confirm internal
  tier, entitlement, billing, or general acceleration.

### Fixed

- **Fast recovery hints.** Preserve the original exception and typed diagnostics
  when an injected adapter supplies a read-only or immutable error. Best-effort
  recovery hints cannot replace the failure with an annotation error; request,
  retry and cancellation behavior are unchanged.
- **FIFO fixture supervisor loss.** Contain the worker's own process group when
  its supervisor IPC disconnects unexpectedly, including already-disconnected
  startup and blocked native reads. Regression probes observe containment before
  supervisor fallback cleanup. This is test-only, not a production read fix.
- **FIFO concurrency test isolation.** Run real FIFO fixtures in owned process
  groups, replace fixed-delay writer shutdown with readiness handshakes, and
  drain actual reads and holders before success. Bound failure cleanup and
  audit the whole group so blocked native I/O cannot contaminate later tests.
  Production read, scheduling and cancellation behavior are unchanged.
- **Task parent ownership during session switches.** Keep task records, child
  parent links and child-continuation lookups with the issuing run's captured
  session across `/new` or `/resume`, including automatic/overflow summaries.
  Preserve live child model/speed/thinking selection, no-parent behavior and
  independent ownership for overlapping runs; later direct calls do not inherit
  a completed run's parent.
- **Child results after compaction.** Keep task output scoped to the current
  attempt, including persisted child continuations and overflow recovery.
  Silent or immediately-failed attempts no longer return a previous answer
  after retained messages are copied. Preserve genuine current-attempt partial
  text even when compaction removes it from replay history; summaries never
  become task output. Usage accounting and failure classification are unchanged.
- **Codex Fast completion.** Accept valid terminal responses regardless of their
  reported service tier, including the existing `max_output_tokens` incomplete
  path; keep actual stream/tool/replay failures and retry policies unchanged.
  Persist bounded request/terminal `serviceTier` observations without rewriting
  reports. `/status` shows only the last matching base-model response, never
  substitutes an older observation or confirms the current selection. Stream
  errors over successful HTTP retain typed status without `API error 200` text.
  Completion/request behavior is unchanged by the per-call reference-pricing
  update below.
- **Task-result accounting snapshots.** Capture task identity, raw usage and
  pricing observations before tool-result observers can mutate, replace or
  delete them, including later edits through retained references. Independently
  copy task metadata at session append/read and compaction-tail boundaries,
  preserving existing tool content/status behavior. Missing or invalid records
  stay unknown; invalid pricing never discards valid raw usage. Reference
  estimates, not actual billing, are protected; requests and token arithmetic
  are unchanged.
- **Rejected summary accounting.** Preserve already-captured parent compaction
  and branch-summary usage in accounting-only `summaryUsage` receipts when the
  summary is rejected, including earlier reports before a retry failure. Keep
  rejected summary text out of receipts and context; do not move the active tree
  position or count usage twice. Receipts stay with the original session file,
  including same-file reopen. Never-started summaries add no invented charge;
  unreported work remains unknown. Old session files remain readable without
  rewriting; files with this new entry kind may not work with older binaries.

### Changed

- **Codex per-call reference estimates.** Apply rules pinned to
  [Pi revision 2cac4f1a9](https://github.com/earendil-works/pi/blob/2cac4f1a934cdc4a80b05a7d8ff2543cf5ee623c/packages/ai/src/api/openai-codex-responses.ts#L623-L660):
  priority (`fast` alias) uses 2.5× for exact base ID `gpt-5.5`, otherwise a
  Pi-compatible 2× assumption; flex uses 0.5×. Reported `default`/missing uses
  the captured request only for estimation, never rewriting the raw report.
  Preserve each call's attribution across mixed modes, history/reopen, children
  and summary retries. Raw token counters are unchanged. Legacy/unknown-tier
  Codex usage keeps a base-only estimate with `~` for incomplete reference
  pricing; `!` still means missing usage, and unknown rates remain unpriced.
  These current-catalog estimates are not actual allowance or billing evidence;
  other providers, model identity, requests and error behavior are unchanged.
- **Codex pre-stream retries.** Retry pre-stream connection failures up to five
  attempts with 1/2/4/8 s pauses under a 95 s opening budget (was three attempts
  with 600/1500 ms). Temporary admission errors keep their three-attempt
  policy. A final network error now appends the attempt count and a closed
  allowlist cause (`timeout`, `deadline`, `ECONNRESET`, …) without exposing raw
  network messages. Mid-stream interruptions are still not replayed.

## [0.5.1] - 2026-11-10

### Fixed

- **Apple Terminal Shift+Enter.** Upgrade `@earendil-works/pi-tui` from 0.82.0
  to 1.5.1 so ESC+Return with native Shift held inserts a newline, while genuine
  Alt+Enter retains its submit/follow-up behavior. Ctrl+J remains available.
- **Terminal exit restoration.** Use the upstream synchronous exit handler
  once, including Ink's window-title reset, instead of popping the Kitty
  keyboard protocol stack twice on direct process exit. Upstream-initiated
  renderer stops also clear Ink's window title.

### Changed

- Adapt the TUI boundary to the regular-screen renderer, preserving native
  scrollback and hardware-cursor input-method positioning. The editor no longer
  draws a duplicate inverse-video cursor; pickers and completion menus gain
  PageUp/PageDown navigation.
- Keep renderer crash diagnostics in a lazy private process-local temporary
  directory rather than a shared fixed temporary file. Detect missing or unsafe
  default directories before logging and exclude them from fixture cleanup;
  external filesystem changes are not atomically prevented. Upstream explicit debug
  and write-log destinations remain separate. Document the upstream incomplete
  terminal-response limitation; status negotiation remains enabled by default.

## [0.5.0] - 2026-10-30

### Upgrade

- **Existing ChatGPT device-code users must run `ink login` once after
  upgrading.** No prior logout is required; other providers' API keys and
  existing sessions are preserved.

### Added

- **Tool argument preparation.** Extensions may provide a synchronous
  `prepareArguments` hook before schema validation. The gate and execution
  receive the prepared object; model history retains the raw arguments.

### Changed

- **Direct ChatGPT subscription access.** Replace the Codex device-code/backend
  connection with browser Sign in with ChatGPT and the public Responses API.
  Commands and the `openai-codex` provider identity remain supported; no token
  conversion, migration framework or API-key billing fallback is used.
- **Complete Responses history.** Stream reasoning summaries and retain finalized
  encrypted reasoning, item IDs, content parts and phases for exact-model replay.
  Preserve strict tool identity/argument finalization, reject incomplete protocol
  responses and keep native data out of other providers and summarizer prompts.
- **Account-scoped subscription models.** Discover selectable models with the
  authorized account. Empty listings remain empty; offline snapshots are labeled
  stale/unverified. Deliberate subscription selections survive missing credentials
  and resume without silently switching to another billing provider.
- **Subscription model metadata.** Keep context windows, output limits,
  estimated costs, thinking maps and vision scoped to pi.dev's `openai-codex`
  catalog. Ignore ordinary-OpenAI-derived subscription caches and their ETags;
  metadata alone is not evidence of account access.
- **grep behavior.** Include hidden working-tree files while excluding recursive
  VCS metadata searches, ignore ambient ripgrep configuration, and include the
  filename for single-file results.
- **find behavior.** Default to 1000 results, support path-shaped globs, stop fd
  at the requested result limit and report the cap. Probe fd capabilities:
  `--max-results` is required; non-Git `.gitignore` handling additionally needs
  `--no-require-git` (fd 8.7+). Both search tools normalize path variants.
- **Task timeout guidance.** Describe `timeoutMs` as a hard abort cap to omit
  unless deliberately needed; runtime timeout defaults are unchanged.

### Fixed

- **Responses completion checks.** Apply the same per-item finalization check
  when terminal output is omitted or empty. Reject unfinished text, refusal and
  reasoning before assistant-history admission or tool execution, while retaining
  finalized output and explicit output-token-limit truncation behavior.
- **Large edit receipts.** Avoid an argument-count overflow while rendering
  large insertion/deletion diffs, so an edit that already wrote the file is
  not incorrectly reported as failed.
- **ChatGPT login cancellation.** The final credential write now observes
  cancellation until the atomic file replacement is submitted, preserving
  previously stored credentials. Refresh and logout behavior are unchanged.
- **Search paths through symlinks.** `grep` and `find` preflight now follows
  the same filesystem navigation as the search for `symlink/..`, including
  home-expanded paths, and preserves trailing path separators.

- **Edit/write path and argument robustness.** `edit` and `write` now
  normalize `~`, one leading `@`, and Unicode-space path variants like
  `read`. `edit` also accepts stringified `edits`, a single edit object, and
  legacy top-level `oldText`/`newText` before schema validation; the gate
  sees the prepared arguments while history keeps the raw model arguments.
  The edit top-level schema is now closed, so unknown fields and partial
  legacy pairs fail validation instead of being silently ignored. Edit diff
  folds now show old-file line numbers for removed lines and use a per-block
  old/new start header, including after preceding insertions.

- **Login preserves usable models.** Signing in to another provider no longer
  replaces a working builtin or automatically selected model. Automatic login
  selection requires both an unusable current model and no deliberate choice.
- **Target-aware Responses context estimates.** Count encrypted reasoning only
  when it can replay to the active provider/model. Model switches, restored
  compaction boundaries, retained tails and in-flight child/runner estimates
  no longer reuse incompatible hidden-content usage measurements.

- **ChatGPT stream media type.** Accept valid Responses SSE content when the
  service omits or mislabels Content-Type. Still require valid framing, a
  terminal event and complete tool-call finalization; JSON/HTML is not a
  successful response stream. Preserve normally finalized items when the
  terminal response's aggregate output array is empty, without accepting
  unfinished calls or incomplete nonempty snapshots.

- **Codex conversation affinity.** Forward a stable, hashed conversation ID
  to the Codex cache key and session headers. Resume and retries retain it;
  `/new` and child conversations remain separate. Session files, history
  conversion and usage accounting are unchanged; cache hits are not guaranteed.

- **English CLI/TUI recovery hints.** Stream-interruption errors and
  interactive recovery notes now use "continue" as the example message.
  Model responses, tool output, and upstream error details remain unchanged.
- **Bundled URL reading.** Accept `text/*` and XHTML responses and report the
  received unsupported media type. Distinguish redirect loops, DNS, TLS,
  timeout and connection failures with tool-local recovery hints.

### Security

- Verify ChatGPT ID-token signatures and OAuth state/nonce/permissions. Coordinate
  rotating token refreshes, logout and API-key writes with a shared process lock
  and atomic 0600 storage. Reject redirects on credential-bearing requests and
  prevent cancelled login prompts from saving credentials later.

- Update the development-only Vitest toolchain from `4.1.11` to `4.1.12`
  (including `@vitest/mocker`) and Vite from `8.3.0` to `8.3.5`. These
  versions fix eight advisories covering editor command injection, file
  access restrictions, and development-server script injection. Raise the
  declared Vitest minimum to `^4.1.12`; these development-toolchain updates
  leave production runtime dependencies and the supported Node minimum unchanged.

### Documentation

- Add the grep/find reference and its Chinese mirror to the published docs
  and self-documentation routing. Give documentation pages explicit titles
  and summaries for site discovery.

## [0.4.4] - 2026-10-26

### Fixed

- **Compaction failures on split surrogate pairs.** The summarizer transcript
  was truncated with a UTF-16 code-unit cut, which could split an emoji's
  surrogate pair in a long tool result. The lone surrogate was escaped as
  `\udXXX`, and strict JSON parsers rejected the `/compact` request with HTTP
  400 `unexpected end of hex escape`. Truncation now backs off to a code-point
  boundary, and the final prompt replaces any remaining unpaired surrogate
  with `U+FFFD`. Branch summaries and custom summarization instructions use
  the same guarded path.

## [0.4.3] - 2026-10-21

### Fixed

- **Codex stream interruptions.** A mid-stream socket close from the
  ChatGPT-plan backend now reports `Codex stream interrupted — ...` instead
  of a bare `terminated`, and a transport error after `response.completed`
  no longer discards a completed response. Completed tool results remain
  resumable with "继续".

### Documentation

- **Docs site discovery.** The published documentation site now exposes a
  sitemap and structured data, carries Google Search Console verification,
  and links to the Chinese technical blog series. The Pages workflow also
  rebuilds when the docs-site configuration changes.

## [0.4.2] - 2026-10-17

### Fixed

- **Codex tool-call arguments.** The ChatGPT-plan provider (`openai-codex`)
  now reconciles initial arguments, streamed fragments, and completion-event
  snapshots instead of losing arguments supplied outside delta events.
  Parallel calls retain their own arguments and output order. Completed
  responses with missing finalization, missing argument data, invalid JSON,
  or conflicting call identities fail before any tool in that response is
  executed; explicit `{}` still goes through tool-schema validation.
  Cancellation and output-truncation protections are preserved.

- **Session-cumulative cache hit rate.** The interactive footer's `CH` now
  uses the same recorded whole-session totals as its adjacent usage counters:
  `100 × R / (↑ + R + W)`, rather than the last cache-reporting response.
  The input-token-weighted rate includes all branches, subagent attempts,
  and summarization; compaction and model/branch changes do not reset it.
  Resuming restores the totals and `/new` starts fresh. Missing cache
  counters still contribute zero; no usage is reconstructed.

### Security

- Update the locked development-only transitive dependency `source-map-js`
  from `1.2.1` to `1.2.2` for `GHSA-68fv-2mgg-jv7q` (`CVE-2026-93749`),
  which addresses event-loop denial of service from indexed source-map
  section offsets. This dependency belongs to the Vitest/Vite/PostCSS
  toolchain; production runtime dependencies are unchanged.

## [0.4.1] - 2026-10-16

### Fixed

- **Provider-aware context window status.** The status bar and `/status`
  now look up the selected provider and model together. Previously the
  provider was lost, so catalog-only models such as
  `openai-codex/gpt-6.1-sol` could show the 131k fallback instead of their
  catalog window, inflating usage percentages and triggering premature
  low-context warnings. Cached catalog data now works without first opening
  `/model`; model routing and automatic-compaction policy are unchanged.

## [0.4.0] - 2026-10-11

### Added

- **`run_error` extension event.** A top-level run that dies to a provider
  throw (or a failed overflow-recovery/compaction) now fires `run_error`
  — exactly once per crashed run, mutually exclusive with `run_end`,
  never on aborts, never from subagent crashes (a child crash stays a tool
  result). The payload is the crash `message` (first line, capped). The
  shipped `task-timer` extension stops its footer timer and paints
  `failed after M:SS` instead of ticking forever — previously a crashed
  run left `running …` on screen until the next run started (the
  documented `run_end` asymmetry; that contract is unchanged).

### Changed

- **Clipboard pastes real file paths.** Pasting a Finder/Explorer file
  copy (Ctrl+V) now inserts the real file paths — read per-platform
  (macOS `public.file-url` + `NSFilenamesPboardType`, Linux
  `text/uri-list` via `wl-paste`/`xclip`, Windows FileDropList) and
  joined with newlines; a bang draft shell-quotes and space-joins them.
  Paste order becomes file paths → image → text, and a path containing
  control characters drops the whole paste. A pasted absolute path at
  line start now submits to the model instead of being mistaken for a
  command (a candidate name containing `/` is never a command, except
  the `skill:` prefix scheme).

### Fixed

- **Finder file copies no longer paste their icon.** The defect behind
  the change above: a Finder **file** copy used to insert a tmp path
  whose bytes were the file's *icon* image — the path reader now runs
  before the image leg, and a garbage-reading platform reader aborts the
  paste instead of falling through to the icon image.

## [0.3.0] - 2026-10-10

### Added

- **Parallel read-only tools.** `read`, `grep`, `find` and `ls` are
  concurrency-safe now: a run of consecutive independent calls issued in
  one message runs in parallel behind the same five-slot window as `task`
  calls. The system
  prompt's tool catalog gains a derived line telling the model this roster
  can run concurrently (roster names in parentheses while the roster has
  at most six entries).

- **Queued-call visibility.** A concurrency-safe call's row shows as soon
  as the call is issued — `└─ queued` for read-only tools, `└─ queued #N`
  for task calls — with no timer until a slot admits it (the task row then
  continues as `└─ pending #N`). Queue time never counts toward the call's
  duration.

- `/sessions prune`: sweep orphaned child sessions (subagent transcripts
  whose parent session file no longer exists) after an interactive
  confirm — header.id matching (never filename), live-lease exemption
  via child-lease semantics.

- Chinese README (`README.zh-CN.md`): full translation of the root README
  with a language switch on both; npm packs it automatically (README* rule),
  so it ships with the package and the smoke allowlist admits it.
- GitHub Pages documentation site: `scripts/build-docs-site.mjs` builds
  `_site/` from the README and the ten docs pages (link rewrites, heading
  anchors, sitemap); `.github/workflows/pages.yml` deploys it to
  https://fishinsalt.github.io/ink/, and the npm `homepage` now points there.
- Full Simplified-Chinese mirror of the docs site: `docs/zh-CN/` (ten
  pages) builds to `/zh/` with a per-page language switcher, `hreflang`
  alternates, a translated sitemap, and a translations-may-lag footer
  note; the npm package ships the mirror. `scripts/check-docs.mjs` now
  enforces mirror completeness, en↔zh structural parity (heading level
  sequences, byte-identical code fences, link-target multisets), and
  anchor mappability; `test/docs-site.test.ts` exercises the built site.
- Promotion assets: `assets/demo.tape` + `assets/demo-setup.sh` record the
  README demo GIF, and `assets/social-preview.html` →
  `assets/social-preview.png` is the repository social preview card.

### Changed

- **Concurrent tool scheduling: sliding window.** Consecutive
  concurrency-safe calls now run behind a sliding window of five slots — a
  freed slot immediately admits the next call in issue order — instead of
  fixed chunks in which every call waited for the slowest member of its
  chunk. Results still settle in call order.

- **Abort grace.** After an interrupt, tool calls that ignore the abort
  signal get a bounded ten-second wait; when it lapses the host synthesizes
  the call's result (`did not respond to the interrupt within 10s — result
  abandoned`) and the run concludes — Ctrl+C no longer hangs on a
  signal-ignoring tool. Only the post-abort wait is bounded, not tool
  runtime in general.

- **Login docs.** README (both languages) leads with `/login` — environment
  variables second, the npx caveat block retired to `docs/cli.md` — and the
  `/login` listing now states where keys are stored (six API-key rows →
  `~/.ink/auth.json`, stored key beats the environment variable) with OAuth
  scoped to the ChatGPT-plan row.

- **Legacy `impVersion` arm retired.** Child-launch records must carry
  `inkVersion`; a record still carrying the legacy `impVersion` key is
  rejected outright (cross-version resume was already refused; no
  migration is performed).

- Docs site: the wordmark cursor now blinks like a terminal cursor; the
  animation is turned off under `prefers-reduced-motion: reduce`.
- `README.zh-CN.md`: the site link now points at the Chinese home
  (`.../ink/zh/`), and its two shell blocks carry the English comments
  byte-identical to README.md (the code-fence parity rule).

## [0.2.3] - 2026-10-06

### Added

- **Self-documentation.** The npm package now ships `docs/` (ten
  user-facing pages), `examples/`, and `CHANGELOG.md`; the default system
  prompt carries a docs routing section (absolute install paths plus a
  topic table) so the model can look up Ink's own documentation on demand.
  `ink --version` / `ink --help` verify an install non-interactively, and
  this page is the published changelog.
- `examples/README.md`: an index of everything the examples directory
  ships (six extensions, the `scout` subagent, the `ledger` skill).

### Changed

- README restructured: getting-started first, the rename-from-imp section
  retired (its facts live in `docs/cli.md`, this changelog, and the design
  archive), npm/license/release badges, the full provider family list, and
  an agent-friendly install path (verify, one-shot `-p`, uninstall,
  no-lifecycle-scripts declaration, EACCES and trust-gate guidance).
- `package.json` files now publish `docs` (with `!docs/design`),
  `examples`, `CHANGELOG.md`; the package smoke allowlist admits them.
- Design archive moved to `docs/design/` — historical design documents
  and review records no longer ship in the package.
- web-search example README: reference sections compressed to summaries;
  full contracts remain in the design document.
## [0.2.2] - 2026-10-06

### Changed

- **Identifier follow-through (rename design Amendment A1, D1/D2).** New
  child launch records write `inkVersion` (legacy `impVersion` records stay
  readable through a normalization arm; cross-version resume refusals are
  unchanged), and the child lease machine-id file is `.ink-machine-id`
  (orphaned `.imp-machine-id` files are never read, rewritten or deleted).
  No migration is needed or performed.
- **Codex originator (Amendment A1, D3).** Codex (ChatGPT plan) requests now
  carry `originator: "ink"` instead of `"imp"`.

## [0.2.1] - 2026-10-06

### Changed

- **Repository renamed to `FishInSalt/ink`.** The GitHub repository moved from
  `FishInSalt/imp` (old URLs redirect). Package metadata (`repository`,
  `homepage`, `bugs`), the README and `RELEASING.md` now point at the new name,
  and the README install commands use `ink-agent@latest`. No runtime, CLI, or
  extension behaviour changed other than the version string; this is a
  metadata-only release, published from the reviewed tagged commit.

## [0.2.0] - 2026-10-06

### Added

- **guardian — the config-driven permission gate (#guardian).** The
  shipped gate example is `examples/extensions/guardian.mjs` now: rules are
  plain text with `*` wildcards that span anything including newlines (or
  `regex` for full regular expressions), split into ordered `deny` / `ask`
  lists (`deny` wins), with an optional `reason` shown to the human and
  optional `tool` scoping — `write` / `edit` rules match the resolved file
  path, bash rules match the command. Anything unmatched runs; there is no
  `allow` action. A broken config keeps the last good rules (footer hint,
  `/guardian reload`); every deny/ask outcome is audited to
  `~/.ink/guardian.log`. The ask picker red-highlights the span the rule
  matched (`preview.warnSpans`). An ask question left unanswered can now
  time out (`askTimeoutMs`, a new optional host-side deadline on
  `api.confirm`; the shipped template uses 10 minutes): the timeout counts
  as declined, is audited as `timeout`, grants no session memory, and
  reaches the model with its own wording, distinct from a manual decline.
  While a deadline is set, the picker's question line carries the dim
  countdown in parentheses right next to it (e.g. `allow this bash
  command? (9:59)`, ticking down).
  The template was rebuilt around portable, catastrophe-only rules
  (whole-home and filesystem-root wipes, disk tools, the `.ssh` folder,
  remote-destroying git / gh operations). Start from
  `examples/extensions/guardian.template.json`; design and review log:
  `docs/guardian-design.md`.

- **Tool-name colors via extensions (#tool-name-colors).** Tool names in the
  TUI call header can carry a color now, through a new load-gated extension
  registration `api.registerToolColor(names, color)` — one name, several, or
  `"*"`, with any of the 16 standard-16 tokens, `"none"` (bold-only), or an
  absolute token: `#rrggbb` (truecolor) or `ansi256:N` (0–255). Named
  tokens follow the terminal theme; absolute tokens do not, by design.
  `api.suggestToolColor(names, color)` is the author tier: a tool's own
  extension suggests its default look, and any user registration outranks
  any suggestion (resolution: user exact > user `"*"` > suggested exact >
  suggested `"*"`). Nothing is colored by default; opt-in themes ship as
  extensions (the owner's palette lives in
  `examples/extensions/tool-colors.mjs`, which also doubles as the API
  example). Exact names beat the wildcard, the first registration of a key
  wins within its tier, hex is stored lowercased, and print/replay/legacy
  surfaces are untouched. Colors never affect layout — spans are applied
  after the row plan, so visible widths are unchanged; a colors-only theme
  counts in the startup banner (`— 8 colors`), suggestions as their own
  count (`— 2 tools, 2 suggested colors`). Design + three adversarial
  review rounds + three amendments: `docs/tool-name-colors-design.md`.

### Changed

- **Node support and CI coverage.** The minimum Node version is now 22.19.0,
  matching the pinned TUI dependency. CI checks that exact minimum and Node 24;
  CI and release gates require `rg`/`fd` instead of silently skipping search tests.

- **Ink rename (`ink-agent@0.2.0`).** The product is now Ink, an
  open-source AI assistant and agent harness for the terminal. The sole
  executable is `ink`; there is no `imp` alias. Active configuration uses
  `~/.ink`, project `.ink`, and `INK_*`, without automatic migration or
  old-name fallback. `ImpSettings` becomes `InkSettings` for source consumers.
  Ordinary session history can be preserved by a separately approved cutover;
  historical child sessions remain inspectable but are not resumable. Saved
  `impVersion` fields, `.imp-machine-id` leases, historical release records,
  and actual `FishInSalt/imp` URLs are retained. Publication uses new
  `INK_NPM_PUBLISH_ENABLED` / `INK_NPM_PACKAGE` gates; dispatch is always
  dry-run. Historical publishing capability needs separately approved
  retirement, and the first Ink publication needs its own reviewed design.

- **Task live view in its own header (#task-inline-live-rows).** A running
  `task` call's live overview (the `└─ pending #N …` line with the agent and
  the elapsed time, plus its `N tool starts · last: …` row) moved out of the
  bottom activity region and into the transcript, directly under that call's
  own `● task` header. Concurrent subagents therefore read top to bottom in launch order —
  header, its own live line, its own result — instead of all headers stacked
  above all overview rows.

- **Confirm prompt surface, Phase 1 (#confirm-prompt).** The guardian-style
  approval ask is legible now: the transcript keeps one `▪ confirm:` record line
  (the dim detail note is written only where no picker exists — readline,
  no-host and print paths are byte-identical), the picker numbers its rows
  (`→ 1. Yes`) on non-filterable pickers, digits `1`–`9` answer directly, and a
  dim affordance line sits under the items
  (`(↑/↓ move · enter select · esc cancel · 1-3 quick pick)`). Filterable
  pickers are untouched: digits stay query characters and no hint row is added.
  Design + five adversarial review rounds: `docs/confirm-prompt-design.md`.

- **Confirm prompt surface, Phase 2 (#confirm-prompt).** Extensions can now say
  it in two structured fields instead of prose: `preview` renders the request in
  the transcript's own call-header idiom (`● bash  rm -rf …`, the risky fragment
  alert-highlighted, never a completion suffix — the call has not run), and
  `rememberLabel` names what "don't ask again this session" will cover
  (`Yes, don't ask again this session (this command pattern)`). The host
  sanitizes both, so an extension can never inject terminal control sequences,
  and shows the command exactly once on every surface — in the picker where one
  exists, as one plain note line otherwise. Guardian passes both at its bash
  gate and a memory label at its write gate, dropping the `command: ` prefix
  from its detail. Malformed values render nothing; hosts without a picker
  ignore the styling and stay byte-stable.

- **Confirm prompt surface, Phase 3 (#confirm-prompt).** The approval moment now
  says who is asking and reads as one piece. The host names the caller —
  `▪ confirm: guardian — allow this bash command?` in the transcript, a faint
  `· guardian` after the picker title, and `blocked by extension guardian:` in
  the block result — so extensions stop naming themselves (guardian drops its
  `[guardian] ` prefixes) without any new API surface: the label is host-derived
  and cannot be spoofed. While a picker is open the activity region paints no
  tool rows: `tool_start` precedes the gate, so those rows used to claim
  `running Ns` although nothing was executing, and repeated the gated command a
  third time. Every picker now opens one blank row below the transcript, and the
  line you decide on (the extension's reason) renders at normal weight instead of
  faint — the `(↑/↓ move …)` affordance and the `▪` record lines stay faint.
  Design + three adversarial review rounds + a mutation-verified implementation
  check: `docs/confirm-prompt-design.md` §15.

- **Confirm prompt surface, Phase 4 (#confirm-prompt).** The picker title no
  longer repeats the caller's name (`allow this bash command?` — the transcript's
  `▪ confirm: guardian — …` record line already says who asks), and every picker
  box now opens with a horizontal rule carrying that name in the middle:
  `──────────────── guardian ────────────────`. The rule is host-drawn from the
  same host-held name, so an extension cannot write a different one; the dashes
  are faint and the label sits at normal weight. Unattributed pickers get plain
  dashes, and the login dialog keeps its own frame. Design + two adversarial
  review rounds + a mutation-verified implementation check:
  `docs/confirm-prompt-design.md` §16.

- **TUI tool-call duration (#tui-tool-elapsed).** Completed tool calls in the
  TUI transcript carry a marker — green `✓` for successes, red `✗` for
  failures — with a dim wall-time suffix when the call took ≥1s
  (`● bash  npm test ✓ 2.3s`; `1m03s` minute form); sub-second calls show
  the bare marker (amendments 2-3). Interruptions and replayed history carry
  none; legacy and print rendering are unchanged. Design + adversarial
  review: `docs/tui-tool-elapsed-design.md`.

- **Loop health monitoring + uncapped children (#loop-health).** Subagents no
  longer stop at a 60-turn wall (`CHILD_MAX_TURNS` removed; owner decisions
  2026-09-29: no numeric valve, no prompt injection). A shared,
  observation-only loop-health monitor now runs in both the subagent engine
  and the main loop and detects three conditions from the existing event
  stream: repeated identical tool-call turns, repeated failed `edit`/`write`
  attempts, and the child's
  compaction-failure backstop. Child facts surface honestly (task-result
  lines + a `health` field on the TaskRecord); first fires render one dim
  REPL note (`▪ health: …`; `INK_HEALTH=0` disables; thresholds overridable
  via `INK_HEALTH_*` env). Nothing is injected into any model context; print
  mode gains no health output of its own (a fired signal's task-result text
  change shows there only in the tool row's line count). Design + two-track
  adversarial review (plus two folded post-merge review rounds):
  `docs/loop-health-design.md`.

- **Startup model resolution (#startup-model-resolution).** A machine whose
  only credential belongs to a non-anthropic family no longer demands a
  manual `/model` in every new session:
  - when the builtin startup default is unusable and exactly ONE credential
    source exists (the shared-`MOONSHOT_API_KEY` pair counts once), Ink
    resolves that family's curated `switchHint` (`zai/glm-5.3`, …) — one
    `▪` note, never written to settings, seeded as a non-explicit session
    model, print mode resolves silently;
  - `/login` auto-selects the family's switchHint when no usable model
    exists (a usable model is never replaced);
  - an explicit `/model` switch prints a one-time pointer:
    `/settings defaultModel <id>` keeps it for new sessions;
  - `ink -c`/`-r` re-resolves a stale restored model the same way (the
    recorded `session_model` row is intentionally left as-is);
  - copy: with a configured provider present, `no model available — run
    /login` becomes `no model selected — /model` on the banner/footer/title,
    the runner note lists the configured families, and print-mode failure
    text names `-m <hint>` / the env-var family instead of the dead default.

- **Fresh-install model honesty (#fresh-install-hint).** On a machine
  with no credentials anywhere, imp 0.1.0 displayed the hardcoded startup
  default (`claude-sonnet-4-5`) as if it were in use — banner, footer, and
  session seed — and only failed on the first message. Now:
  - the banner identity line, footer, and resumed-session lines render
    `no model available — run /login to connect one` / `no model — /login`
    instead of the unusable model id (the think segment is dropped while
    unusable);
  - one startup `▪` note teaches `/login` (all seven families listed) or
    the env var — a configured-elsewhere machine gets the targeted
    `run /login <family>` form;
  - print mode (`ink -p …`) fails fast BEFORE any session/log write with a
    family-targeted error (`@file` argument errors still win the exit);
  - the dead default is never persisted: all three `seedModel` sites
    (startup, `/new`, resume restore) are gated on live usability, so
    `ink -c` can no longer resurrect it; sessions written by 0.1.0 resume
    unchanged (no migration, nothing rewritten);
  - `/login` and `/logout` repaint the footer, so the model segment flips
    immediately after a credential change;
  - the anthropic "No API key found" error now also teaches
    `/login anthropic`.

- **Tool live view under its own call line (#tool-inline-live-rows).** A
  running top-level tool call's live state (`└─ running 3s`) now renders in
  the transcript, directly under that call's own `● …` row, instead of in the
  bottom activity region — the command no longer appears twice while a call
  runs. The activity region keeps only turn-level rows (`⠋ working…`,
  `compacting context…`) and the existing picker suppression (no `running`
  claim while a gate is pending). A provider-synthesized tool_call id reused
  within one run can no longer paint a running row onto the previous call's
  settled entry. Display-only: the settled transcript, print mode, the legacy
  shell, history, sessions, extensions, and replay are unchanged. Known
  tradeoff (accepted, same as `task`): a long-running call's live row scrolls
  with its header. Superseded before release by #call-closing-status
  (below): the timer now closes the call's info row — `task` calls included —
  and reads as a bare `Ns`.

- **Call closing status: one slot for the running timer and the completion
  marker (#call-closing-status).** A running call's timer (a bare dim `Ns`)
  — including a `task` call's, whose `└─ pending` row no longer carries
  seconds — now renders at the end of the call info, closing the last row of
  wrapped commands, multi-line commands, and long `task` prompts, and turns
  into the completion marker (`✓`/`✗`, plus the time when ≥1s) in that same
  place
  when the call settles; the
  separate non-task live row is gone, so a multi-line command is no longer
  split by a status row and the marker no longer cuts words. Interrupted
  calls and rows below the 8-column slot floor render no status. Display-only:
  a call that settles on a single un-split row renders byte-identical to
  before; print mode, the legacy shell, history, sessions, extensions, and
  replay are unchanged.

### Removed

- **guardian v1 and the host classify seam.** The rule-based example gate
  (`examples/extensions/guardian.mjs`, configurable via `IMP_GUARDIAN_BLOCK`,
  audited to `~/.imp/guardian.log`), its tests (`test/guardian.test.ts`,
  `test/guardian-auto.test.ts`, `test/guardian-auto-host.test.ts`,
  `test/classify-seam.test.ts`, `test/user-input-log.test.ts`), and the
  `#guardian-auto-mode` host machinery (`api.classify` and its types, the
  classify host `src/repl/classify.ts`, the call-context and
  user-input/gate-decision logs, the `verifiedUserContext` event field,
  `LLMRequest.temperature`) are gone; the `ExtensionApi` is back to eleven
  members. guardian needs none of it (`on` + `confirm` + `setStatus` +
  `registerCommand`). The v1 design record stays at
  `docs/guardian-auto-mode-design.md` with a superseded banner.

### Fixed

- **A tool's result stays under its own call (#tool-result-follows-call).** A
  concurrency-safe chunk emits every `tool_start` before any `tool_end` (for
  deterministic result ordering), so a result block used to be appended after
  all headers — five parallel `task` calls rendered as five headers followed by
  five detached `⎿` blocks. Each result fold is now placed directly after its
  own call's header, while the loop's emission order is untouched. Print mode
  and the legacy shell are byte-identical.

- **Per-call settle: real durations, live completion (#tool-settle).** Every
  call in a concurrent chunk used to report the batch's wall time (five tasks
  all showing `✓ 8.9s`) and nothing updated until the slowest finished. Each
  call is now measured at its own settle point, so its row shows its own
  runtime, and its activity row, `✓`/`✗` marker and `⎿` result land as soon as
  that call finishes — not when the chunk drains. The emitted
  `tool_settled` event is display-only: history, the session file, extension
  hooks, print output and replay are unchanged.

## [0.1.0] - 2026-09-27

Initial public release: imp is a small coding agent that runs in your
terminal.

- Interactive TUI (streaming, one-line tool status, queued steering and
  follow-up runs) plus print mode (`imp -p "..."`) and piped stdin
- Agent loop with tool execution: abort, validation, error feedback,
  steering hooks, and a compaction hook
- Sessions: append-only JSONL message trees (`~/.imp/sessions/`),
  `--continue` / `--resume <id>` / `imp sessions`, the `/tree` navigator,
  `/fork`
- Auto-compaction: older turns are summarized into a checkpoint near the
  context limit; the full history on disk is preserved
- Tools: `bash`, `read` (offset/limit, images), `edit`, `write`, `grep`,
  `find`, `ls`, `task` (subagents); the search tools respect .gitignore
- Providers: Anthropic, Z.AI (GLM), DeepSeek, Moonshot/Kimi, and OpenAI
  (API key or ChatGPT-plan OAuth); credentials from environment variables
  or `/login`
- Extensions, skills, named subagents, MCP servers, markdown quick commands,
  and custom system prompts (SYSTEM.md)

See the README's Status section for the full current capability list.
