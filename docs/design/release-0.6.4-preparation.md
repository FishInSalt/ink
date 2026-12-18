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
