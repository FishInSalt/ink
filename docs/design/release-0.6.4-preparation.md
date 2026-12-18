# Ink 0.6.4 release preparation

Date: 2026-12-18 (UTC)
Status: independent adversarial design review approved before implementation;
local verification complete. Publication pending.
Branch: `release/0.6.4` from local `main` `1ab8ca1`.

## Scope

The previous release is `ink-agent@0.6.3` (`e970626`). Read-only checks on
2026-12-18 found that npm `latest` and the formal GitHub Latest release both
select it, and that its annotated tag peels to the registry `gitHead`. No
remote tag, GitHub release or npm version for `0.6.4` was found. Recheck
before each external action; a preflight does not reserve a version.

After design approval, the local merge `7561a44` integrated the verified
remote `main` `77b78d4` with `--no-ff`. It adds bilingual README installation
and agent-loop links and the corresponding docs check. The local side fixes the default
stdin for non-interactive Bash, documents the empty argument-list risk and
preserves explicit input. It also updates the bundled web-search example:
both `web_search` and `url_read` remove the external-content warning from
tool descriptions and new results sent to the model; old envelopes are
accepted on replay. Web content remains untrusted. No dependency, workflow,
authentication, timeout or session format changes are planned.

Bump `package.json`, both root versions in `package-lock.json`, the CLI
`VERSION` and the package-metadata test together. Preserve all other package
and lock fields. Add the dated notes under an empty Unreleased heading without
rewriting prior notes. Correct the previous release's status in RELEASING and
PROJECT_PLAN, distinguishing observed metadata from cryptographic verification.
If publication moves to a different UTC date, reconcile the date and revalidate
before tagging.

## Local verification

Use a dedicated worktree with no inherited `dist` (the everyday checkout has
stale `continuation` outputs), an owned copy of matching dependencies, private
HOME, XDG, temp and cache roots, empty npm configs, no production credentials
and the offline test environment. Follow [RELEASING](../../RELEASING.md):
require `rg` and `fd`, run typechecks, lint, build, full tests, identity,
npm version, docs-site generation, `git diff --check` and the offline package
smoke using a read-only cache source. Never fetch missing dependencies as a
fallback. Check Bash search and explicit input using the isolated installation.
Retain a complete path/mode/content-digest manifest and the tarball. Compare
all packaged files to the source/fresh build and installation; account for
differences from the integrity-checked `0.6.3` registry archive. Require an
independent review of changes, release notes and artifact evidence before the
local `--no-ff` merge to main. Check exact tree equality and ancestry.

### Candidate results

- macOS arm64, Node 25.5.0, npm 11.8.0, ripgrep 15.2.0 and fd 10.4.2.
  Typechecks, lint, clean build, identity, npm version and diff checks passed.
  The documentation build produced 24 pages, robots.txt and sitemap.xml.
  With search tools required, 191 files / 6,287 tests passed, none skipped.
  Test teardown retained a nonempty temporary fixture directory as designed.
- Offline package smoke passed: isolated install, version, help and npm-exec.
  All 457 packaged file bodies and modes matched both the fresh build/source
  and installation. The previous registry tarball had the same paths. The 13
  changed entries are Bash JS/map, format JS/declaration, package metadata,
  CHANGELOG, two READMEs, two search docs and three web-search example files.
  All 12 installed dependencies matched the lock, including cached integrity.
- Installed Bash returned the matching file and line with no search path;
  nonempty and empty pipes, file redirection, a here-document and default EOF
  also passed. These are local checks, not hosted CI or registry publication.
- Candidate SHA-512 integrity:
  `sha512-0TjTeIh5FE9Qw8gLlQTfJYJ5mUTO9cZToZUyZI7+EVWVE7X4txoLGHELB4Bi90U8FRa+Jifo8dIF3qcph+jzBg==`.
  Manifest SHA-256: `a3243532bb64bdf5f4540fa1eb0b36a688cd953919d0d653c4d9778ca8313712`.
  The local manifest and tarball are retained in private scratch, not in Git.

## External actions require separate confirmations

1. Ask to push only the exact reviewed main commit to `FishInSalt/ink`, with
   no force and no automatic tags. Require successful Linux Node 22.19.0 and
   24 CI and Pages for the pushed SHA. Local results do not replace CI.
   If the UTC date changes before tagging, re-review and revalidate the new
   candidate, request a new main push and require CI for the new SHA. If a
   date-only update does not trigger Pages, verify that all Pages inputs match
   the prior successful deployment instead of dispatching a workflow.
2. Verify the remote head, date, release identity, absent tag/version and both
   publishing variables. Ask separately before creating and pushing the
   annotated `v0.6.4` tag on that SHA: the tag push can publish the public npm
   package through the existing OIDC workflow. Do not republish after an
   uncertain or accepted run; check its actual outcome and registry visibility.
3. Verify registry version, `latest`, peeled commit, archive integrity, all
   files/modes against the reviewed manifest, signatures and provenance for
   the exact repository, workflow, tag and run. Test the registry package in
   isolation. Investigate discrepancies before proceeding.
4. Ask before creating the formal GitHub Release on the verified tag with the
   exact dated CHANGELOG body. Verify the published release. Record evidence;
   any later documentation push requires separate review and approval.
5. Treat the requested global upgrade as a separate, independently reviewed
   operation following the [terminal handoff](release-0.6.1-preparation.md#5-post-publication-local-upgrade-separately-confirmed).
   Ask separately for the exact command and its effects. Never replace a live
   installation: the user must exit relevant Ink sessions and run the reviewed
   procedure from an independent terminal. Do not kill sessions. Stop if process
   state, prefix, ownership, current files, prior dependency inventory or launcher
   resolution is uncertain. Only upgrade if the verified version is still
   `latest`. Use the verified registry tarball and the tested, lock-pinned
   offline cache without lifecycle scripts or live dependency resolution. Limit
   the change to `ink-agent` and its `ink` launcher under `/opt/homebrew`; no
   sudo, settings or credential changes. Recheck installed files, dependencies,
   executable resolution, version, help and non-interactive Bash behavior.

## Hosted CI follow-up: login footer test

Status: independent adversarial review approved the design before test changes.
Branch: `fix/ci-login-footer-0.6.4` from `6d676fb`.

The approved main push `77b78d4` → `6d676fb` completed. [Pages](https://github.com/FishInSalt/ink/actions/runs/50250326505)
passed. [CI attempt 1](https://github.com/FishInSalt/ink/actions/runs/50250326985)
passed on Linux Node 22.19.0 (6,285 passed, two skipped, packaging passed).
On Node 24.24.0, 6,284 passed, two skipped and only the login footer test
failed: `test/login-dialog.test.ts:548` read null instead of the fixture key.
No rerun or tag push. This blocks publication.

Case 11 relies on two fixed waits. The real key save requires a lock and an
asynchronous write; a 30 ms delay plus four event-loop turns is no guarantee.
Wait for the rendered Z.AI prompt with `frameEventually` as in case 10b.
Mark the terminal output before submission. Use one bounded `expect.poll`
for the saved status followed by the model segment in the subsequent output,
including when both occur in the same terminal write. Both waits use the
existing `OAUTH_BUDGET`. The status follows storage and dialog teardown.
Keep the exact persisted-key assertion. Describe visible behavior, not an
unobserved call to `refreshFooter`. Do not change production code, timeout
settings, helpers, other cases, CI, dependencies, notes or packaged files.

Use an isolated temporary test fixture with the real auth-store lock held
past the fixed wait to check the old failure and the new success after release.
Check that output with the model only before the saved status fails. Keep
probes outside the repository; case 10b already covers lock contention.
Run the login tests, full offline suite, typechecks, lint, clean build, package
smoke and identity checks. Compare all 457 application files and modes to the
reviewed manifest. Require independent implementation review before merging
with `--no-ff`. Request a new exact-commit push and require both Linux jobs
on that SHA. Reuse the successful Pages deployment only if every Pages input
is unchanged. The separate release approvals above still apply.

### Follow-up verification

Only case 11 changed. In isolated probes a real lock held for 350 ms reproduced
null at the old assertion; the revised case passed after the lock was released.
A synthetic trace with the model only before the saved status failed as required.
This demonstrates the race, not the exact cause of the hosted runner's delay.

On macOS arm64 with Node 25.5.0, all 30 login tests and the full suite (191
files, 6,287 tests, none skipped) passed. Typechecks, lint, clean build,
identity, npm version, docs build and offline package smoke passed. The local
archive has the same SHA-512 as above; all 457 file bodies and modes match
the reviewed manifest, fresh build and isolated installation. Pages inputs
are unchanged and all 26 generated site files are identical. A new main push
and successful exact-commit Linux CI are still required.

## Hosted CI follow-up: Codex cancellation tests

Status: independent adversarial review approved the design before test changes.
Branch: `fix/ci-codex-cancel-0.6.4` from `139a0a3`.

After independent review and owner approval, the footer correction was pushed
to main. [CI attempt 1](https://github.com/FishInSalt/ink/actions/runs/50253913423)
passed all 30 login-dialog tests on both runners. Node 24.24.0 passed 6,285
with two skips and packaging passed. Node 22.19.0 passed 6,284 with two skips
and one failure: `test/repl-commands.test.ts:2157` expected the browser-wait
notice but got empty output. Pages was not triggered. No rerun or publication.

Two adjacent fallback `/login` tests schedule cancellation 150 ms after the
controller is registered. Storage, discovery and starting the callback listener
all precede the browser notice. A slow start can cause cancellation before
that notice, or let the mid-fetch test pass without a token request.

Change only those two cases and their file-local fake setup. Remove the
unused hang and token-delay options. Use the actual registered controller,
never sleeps: abort in the fake opener after the browser notice without sending
a callback, or in the fake token handler after receiving the request and before
sending a normal response. Verify that the intended cancellation point ran
with a live controller. Assert zero and one token exchanges respectively.
Keep all checks for the waiting notice, silent cancellation, absent credentials
and visible independent server failure. Assert outside hooks because opener
errors can be swallowed. Keep the default local callback for other cases.
Do not change production code, the shared fake, test timeouts, CI or packaging.

In isolated scratch, delay discovery beyond 150 ms to check the old failure,
the old mid-fetch false positive and both corrected cases. Use loopback and
temporary stores only. Run targeted and full offline tests, local release gates,
verify the original 457-file manifest and check unchanged Pages inputs. Require
independent implementation review, `--no-ff` and a new exact main push approval.
Both Linux jobs must pass on the new SHA before requesting separate tag approval.

### Cancellation test results

A 350 ms delay in the isolated discovery fixture reproduced the missing notice
with the old timer. The old mid-fetch case passed despite zero exchanges.
With the same delay, both revised cases passed: zero exchanges at the browser
prompt, one during the token request. This verifies the race without claiming
to identify the exact source of the delay on the hosted runner.

On macOS arm64 with Node 25.5.0, all 151 targeted tests and the full suite
(191 files, 6,287 passed, none skipped) passed. Typechecks, lint, clean build,
identity, npm version, docs build and offline package smoke passed. The archive
is byte-identical to the original candidate. All 457 file contents and modes
matched the manifest, fresh build and isolated installation. Pages inputs and
all 26 site files were unchanged. New exact-commit Linux CI is pending.
