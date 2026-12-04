# Behavioural spec: EmergentMatter/actions v1

The contract between the reusable workflows in this repo and the repos that call them:
script CLIs, `workflow_call` inputs, and the exact sequence `version.yml` performs.

**If you are onboarding a repo, you want [`docs/onboarding.md`](docs/onboarding.md) instead.**
This file is for people changing how release control itself behaves. It records not just
what the system does but why, so a future change doesn't quietly break a guarantee.

Requirement IDs (A1, V4, C2 …) refer to §09 of the "Release Control" proposal, which is the
source of truth for intent. Changes here are changes to the contract every consuming repo
depends on: they need review from the owners in `CODEOWNERS`, and anything that alters the
inputs or the behaviour of a shared workflow is a breaking change for every repo pinned to
`@v1`.

## Non-negotiables

- **Python only.** No Node/npm backend anywhere in v1.
- **No long-lived tokens.** The bot uses `secrets.GITHUB_TOKEN`. No PATs, no GitHub App in v1.
- **The shared repo is passive.** It holds no secrets and reaches nothing; consumers run the
  workflows in their own context.
- **Zero third-party runtime deps in `scripts/`.** stdlib only (`tomllib` is stdlib on 3.11+).
- Target Python **3.13**.

## Script CLIs (scripts/)

### compute_bump.py

    compute_bump.py [--notes-dir changelog.d] [--pyproject pyproject.toml]
                    [--format github|json]

Reads pending note files, returns the release that should be cut.

- Note filename grammar: `+<hex>.<level>.md` where level ∈ {major, minor, patch}.
  The leading `+` is towncrier's orphan-fragment marker (no issue number). Other towncrier
  fragment names (`123.minor.md`) must also parse: take the part after the last `.` before `.md`.
- `level` is the **maximum** across all pending notes: one major among twenty patches → major. (V1)
- Standard semver, with **no special handling below 1.0**: a major bump on `0.4.2` produces
  `1.0.0`. (V2)
- Unknown/unparseable fragment type → **exit 1 with a loud message**. Never guess. (V3)
- `+<hex>.upgrade.md` is a note, not a level: it goes into the changelog like any fragment, never
  moves the version and is not counted. A directory holding only `upgrade` notes is **exit 1**
  (nothing sets a level), except with `--allow-notes-only`, which the PR changelog check passes.
- No notes at all → `level=none`, exit 0. The caller stops; this is not an error.
- Current version is read from `[project] version` in pyproject via `tomllib`. When `--pyproject`
  does not exist but `--package-json` (default `package.json`) does, it is read from that file's
  `version` instead; `pyproject.toml` wins whenever it exists. See "A repo with only a
  `package.json`".
- `--format json` → one JSON object on stdout.
  `--format github` → `key=value` lines appended to `$GITHUB_OUTPUT`.
- Keys emitted: `level`, `current`, `next`, `count`.

### sync_version.py

    sync_version.py --version X.Y.Z [--pyproject pyproject.toml] [--check]

Writes the version into every location the repo declares, and nothing else.

- Reads `[tool.em-release] version_files = ["path:symbol", ...]`.
  A `path:symbol` entry means "in that file, the assignment `symbol = "..."` gets the version".
- **Every declared location is written.** Partial updates are the exact failure mode that makes
  `importlib.metadata.version()` disagree with the module. (V4)
- **Nothing not on the list is ever touched**, because some repos deliberately keep independent
  data or schema versions. (V5)
- Missing declared file, or a declared symbol not found in it → exit 1. Silent no-ops are the bug.
- `--check` writes nothing and exits nonzero if any declared location disagrees with `--version`.
  This makes it usable as a standalone CI check in consuming repos.
- `[project] version` in pyproject is handled by `uv version --bump` in the workflow, NOT by this
  script. Do not write pyproject's own version here.

### sync.py

    sync.py --repo-path ../repo [--dry-run] [--ours|--theirs] [--only DEST] [--json]

Brings an already-onboarded repo's `managed` templates forward. `onboard.py`'s copy is a
snapshot taken once; nothing else keeps it current until this runs. See "templates/manifest.toml"
below for what `managed` means and where the entries it reads come from.

Three-way compare per entry, not two-way:

- **base** = the `templates_version` recorded in the target repo's `[tool.em-release]` block
  (written by `onboard.py`, updated here on every run that changes something).
- **ours** = the file currently in the target repo.
- **theirs** = the file currently in this repo's `templates/`.

| ours vs. base | theirs vs. base | What it means | What happens |
|---|---|---|---|
| equal | equal (so ours == theirs) | Nothing has moved | Nothing to do |
| equal | different | The repo's copy hasn't moved since its last sync; the template has. That's staleness, not a choice someone made | **Updated silently** |
| different | equal | The repo's copy has moved and the template hasn't: a **deliberate local edit** | **Left alone, and reported.** Never silently overwritten |
| different | different (and ours != theirs) | Both sides moved since the last sync: a genuine **conflict** | Prompts, unless `--ours` or `--theirs` says which side wins outright |

**Why base matters**: comparing only ours vs. theirs can't tell "stale" from "deliberately
customized," because both just look like "differs from the template." A repo with no
`templates_version` stamp at all (onboarded before this existed) has no base to compare against,
so every diff there is treated as a possible edit and reported, never overwritten.

The decision and the constraint it puts on the stamp (it must name an immutable ref, never the
moving `v1`) are recorded in [ADR 0005](docs/adr/0005-sync-uses-a-three-way-compare.md).

- `--dry-run` reports what would change and writes nothing.
- `--ours` / `--theirs` resolve every conflict for this run without prompting; mutually
  exclusive.
- `--only DEST` restricts the run to the entries whose `dest` matches; repeatable, for pulling in
  one or a few files' changes without touching the rest.
- `--json` for scripted/CI use, same semantics as the interactive run.
- Never touches `seed-once` entries. Those are the repo's own from the moment `onboard.py` seeds
  them; this script has no opinion about them at all, not even to report drift.

## templates/manifest.toml

One `[[template]]` entry per file `templates/` ships, read by both `sync.py` and
`fleet_status.py`. It is not itself something a consuming repo copies:

```toml
[[template]]
source = "SECURITY.md"      # path relative to templates/
dest = "SECURITY.md"        # path relative to the target repo root
policy = "managed"          # required on every entry; no default

[[template]]
source = "ci.yml"
dest = ".github/workflows/ci.yml"
policy = "seed-once"
```

The policies mean opposite things:

- **`managed`.** The target repo's copy should always equal this repo's `templates/` copy. A
  difference is either staleness or a local edit, distinguished the way `sync.py` above
  describes. `policy` has no default: every entry in `manifest.toml` sets it explicitly, and
  `load_manifest()` raises on an unrecognised value rather than guessing.
- **`seed-once`.** Written once, at onboarding, only if the target file doesn't already exist.
  Nothing in this repo ever touches it again. It is the policy for a file a repo is entitled to
  shape for itself, a repo's own CI being the case that drove it: neither `sync.py` nor
  `fleet_status.py`'s drift check treats a difference there as a finding. `manifest.toml` is where
  each entry's policy is declared, and the only place that says which are which.

An entry may also carry `tier = "open"` or `tier = "closed"`, optional and with no default: absent
(the common case) means the entry applies to every repo regardless of licence tier; present scopes
it to repos declaring that same tier. `LICENSE` and `NOTICE` are the only destinations that
currently use it, two entries apiece sharing one `dest`, one per tier
(`LICENSE-open`/`LICENSE-closed`, `NOTICE-open`/`NOTICE-closed`). `onboard.entries_for_tier()` is
the one place that resolves a manifest against a repo's declared tier, shared by `onboard.py` and
`sync.py` so the two can never disagree about which entry a given tier resolves to.

## Licence tier

`[tool.em-release] tier` in a consuming repo's own `pyproject.toml` is `"open"` (Apache-2.0) or
`"closed"` (a proprietary notice). It has no default: `onboard.py --tier` is required, with no
fallback value, because which licence a repo ships under is a decision only a human makes.

- **`onboard.py`** requires `--tier`, writes it into `[tool.em-release]` alongside
  `templates_version`, and resolves the manifest against it before copying anything -- so a fresh
  onboarding installs exactly one of `LICENSE-open`/`LICENSE-closed` (and the matching `NOTICE-*`),
  never both, never neither.
- **`sync.py`** resolves the SAME manifest against the target repo's own declared tier (read fresh
  from that repo's `pyproject.toml`, not passed in). A repo with **no** declared tier gets neither
  the `LICENSE` nor the `NOTICE` entry synced at all -- reported as `no-tier`, not silently skipped
  and not silently defaulted to either licence -- while every other managed entry in the same run
  syncs normally. There is no correct default between the two licences to guess on a repo's behalf.
- **Switching a repo's tier** (open to closed, or back) is not special-cased anywhere. The next
  `sync.py` run simply resolves a DIFFERENT source for the same `dest`, and the existing three-way
  compare handles the rest on its own: the file currently on disk was installed under the OLD tier,
  so it was never synced from the NEW tier's template, and the comparison surfaces as an ordinary
  difference (with no trustworthy base, or as a reported local edit) rather than an automatic swap.
  See `onboard.entries_for_tier()`'s docstring for the full reasoning -- this is a deliberate
  choice, not an unhandled case.
- **`fleet_status.py`**'s `tier` check reports a repo that has been onboarded (has an
  `[tool.em-release]` block at all) but never declared a tier, and separately flags a tier value
  that is neither `"open"` nor `"closed"` as broken.
- **The publish job** refuses a `publish-target` the tier disallows, before any credentials are
  assumed or anything uploads -- see "Publishing to more than one index" above.

## Workflow `workflow_call` inputs (.github/workflows/)

| Workflow | Inputs (all optional unless noted, with defaults) |
|---|---|
| `version.yml` | `release-branch`=`release/next`, `notes-dir`=`changelog.d`, `python-version`=`3.13`, `uv-version`=pinned explicit version (NOT `latest`), `skip-label`=`skip-changelog`, `actions-ref`=`v1`, `publish`=`false` (bool), `environment`=non-empty name, `codeartifact-read-role-arn`=`""`, `codeartifact-read-index-name`=`em-codeartifact`, `all-packages`=`false` (bool), plus the publish-target inputs below |
| `build-release.yml` | `python-version`=`3.13`, `uv-version`=pinned, `publish`=`false` (bool), `environment`=non-empty name, `actions-ref`=`v1`, `all-packages`=`false` (bool), plus the publish-target inputs below |

Both workflows take the SAME publish-target inputs, kept in step for the same reason their
build/release steps are (ADR 0002): `publish-target`=`pypi`, `aws-role-arn`=`""`,
`aws-region`=`us-east-2`, `static-index-bucket`=`""`, `static-index-distribution-id`=`""`,
`codeartifact-domain`=`em`, `codeartifact-domain-owner`=`967228661072`,
`codeartifact-repository`=`em-platform`, `npm-packages`=`""`. See "Publishing to more than one index" below for what
each does and the licence-tier guard that gates them.

**`build-release.yml` now takes `actions-ref` too**, as of the publish-target inputs above. It
previously took none, because it never checked out this repo's `scripts/` (CONTRACT.md used to say
so, and the reasoning -- that a reusable `workflow_call` workflow cannot discover its own ref -- is
unchanged; see "version.yml behaviour" below). Its publish job now needs
`check_publish_tier.py` and `publish_static_index.py` for every `publish-target`, PyPI included (a
closed-tier repo must be refused there too), so it resolves and checks itself out exactly the way
`version.yml` does. The changelog check is not in this table: it is a composite action, not a
`workflow_call` workflow. See "Composite action inputs" below.

`version.yml`'s `environment` must be **non-empty**, whether or not that repo publishes. The
publish job's own comment in `.github/workflows/version.yml` says why an empty name is not merely
ignored.

Consumers pin `@v1`, never a branch (P1). `version.yml` additionally passes `actions-ref`
matching that pin.

No context field gives a reusable workflow its own ref: `github.workflow_ref` resolves to the
*caller's* ref, and `github.job_workflow_sha` does not exist. The workflow prefers
`job.workflow_sha` (the commit of the reusable workflow file itself, which cannot drift from the
pin), falling back to `actions-ref` and logging which path it took.

The shared checkout is moved to `${RUNNER_TEMP}/em-actions` right after it is made, and every
script runs from there: only the consumer's own files may be in the workspace when `uv build` runs,
because an sdist contains every file git does not ignore. A build step that finds a `.em-actions`
path in any sdist in `dist/` fails the run.

An unresolvable ref is refused outright. An empty checkout ref silently means "the default
branch," and that is exactly how two earlier attempts passed while ignoring the pin entirely.

## Composite action inputs (changelog-check/)

| Action | Inputs (all optional, with defaults) |
|---|---|
| `changelog-check/action.yml` | `notes-dir`=`changelog.d`, `skip-label`=`skip-changelog`, `bot-actors`=`dependabot[bot],github-actions[bot]`, `python-version`=`3.13` |

Same input names and defaults as the reusable-workflow version of this check, deliberately: the
contract this table describes didn't change, only the mechanism.

**No `actions-ref` input.** A composite action isn't loaded through a `uses:` reference to a
`workflow_call` workflow. The consumer's own `uses: EmergentMatter/actions/changelog-check@v1`
step causes the runner to check out this repo at that ref directly and set `github.action_path`
to point at it, so `scripts/compute_bump.py` is reached at
`${{ github.action_path }}/../scripts/compute_bump.py` with no second checkout, no ref to
resolve, and no fallback to reason about.

That's why the whole `actions-ref` / `job.workflow_sha`-fallback apparatus above (the one where
an empty checkout ref silently means the default branch) exists only for `version.yml`. A
reusable `workflow_call` workflow genuinely has no way to discover its own ref; a composite
action does, automatically. The decision to move this check to the composite-action shape, and
what it bought, are recorded in
[ADR 0004](docs/adr/0004-changelog-check-is-a-composite-action.md).

Composite actions also cannot declare `permissions:`: there is no `runs.permissions` key. The
`contents: read` (to check out the PR head commit) and `pull-requests: read` (to list PR files via
`gh api`) this action needs come from the **calling job's** own `permissions:` block instead; see
`templates/stub-changelog-check.yml`.

## version.yml behaviour

On push to `main` in the consuming repo:

1. Is HEAD the release commit (i.e. the release PR just merged)?
   - **Yes:** push tag `vX.Y.Z`. Done. (S1)
   - **No:** continue.
2. Run `compute_bump.py`. If `level=none`, stop.
3. `uv version --bump <level>` writes `[project] version` **and refreshes `uv.lock`** in the same
   step, so the bump commit is self-consistent.
4. `sync_version.py --version <next>` writes every other declared location.
5. `towncrier build --yes --version <next>` writes `CHANGELOG.md` and **deletes the consumed note
   files in the same commit**. (A7)
6. `peter-evans/create-pull-request@v8` force-updates the fixed branch `release/next` and opens
   **or updates** the single release PR. Title states the version. (R2/R4)
   - The PR body must contain only: version bumps, changelog update, note deletions, lockfile
     refresh. Nothing else. (R3)
   - The `skip-label` value is auto-applied at creation, so the release PR exempts its own note
     check. (E6)
   - **`version.yml`'s `skip-label` input must be set to the same value passed to the changelog
     check's `skip-label` input** (`changelog-check/action.yml`'s): a repo that overrides one and
     not the other breaks E6 silently. Defense in depth: the release PR is authored by
     `github-actions[bot]`, which the changelog check's default `bot-actors` already exempts
     independently.
7. **Same run:** `uv build` produces a GitHub Release with wheel and sdist attached, plus an
   optional index publish over OIDC, opt-in and off by default. (S2/S3/S4)

### `has-wheel: false` for a repo with nothing to build

Both `version.yml` (step 7 above) and `build-release.yml` default to `has-wheel: true`: the
common case, a repo whose `pyproject.toml` declares a real package. A "virtual" project
(`[tool.uv] package = false`, no `[project.scripts]`) has nothing for `uv build` to build, and
without this input both workflows failed on the resulting empty wheel/sdist glob rather than
producing a tag-only GitHub Release. `publish: true` combined with `has-wheel: false` is refused
outright (there is nothing to publish) unless `npm-packages` is set; both workflows validate this
before ever reaching `uv build`.

### Releasing several packages together (`all-packages`)

A repo whose root `pyproject.toml` has a `[tool.uv.workspace]` table can release every member from
one tag at one version. `all-packages: true`, on both `version.yml` and `build-release.yml` (kept
in step, ADR 0002), changes three things and nothing else; with it off, none of them applies:

- **Build:** `uv build --all-packages` in place of `uv build`, so `dist/` holds a wheel and an
  sdist per package. The GitHub Release globs and `uv publish dist/*` already take them all.
- **Bump (`version.yml` only):** `uv version --bump <level> --package <name>` for the root project
  and every member, then one `uv lock`, then `scripts/workspace_packages.py check` fails the run
  unless every package carries the version `compute_bump.py` computed. A member that starts out of
  step fails the release; it is not silently corrected. An exact (`==`) pin from one workspace
  package to another is rewritten to the new version first (`uv add --package <dependent>
  "<member>==<new>" --no-sync`, so comments beside it survive), because `uv version` does not move
  it and the built wheel would otherwise require the sibling's old version; the check fails
  naming any pin that is not `==` the new version. A range (`>=1.2,<2`) is never touched.
  Pins in `[project].dependencies` and `[project.optional-dependencies]` are covered; dependency
  groups are not. The members are those
  `[tool.uv.workspace] members` matches minus `exclude`. A package with a dynamic version is
  refused.
- **Static index:** `all-packages` with `publish-target: static-index` or `both` is refused in the
  publish job's input validation, before any credential is assumed, and `publish_static_index.py`
  independently refuses any `dist/` holding more than one distribution name. The index serves one
  package per publish. `codeartifact` takes the whole `dist/`.

`check_publish_tier.py` and the major-version ceiling read the root `[project]` and
`[tool.em-release]` only, so one tier and one version line apply to every package.

The `verify-wheel` action takes the same input. With `all-packages: "true"` it installs every wheel
in `dist/` into one clean environment, verifies each under the name its own METADATA gives, and
fails unless they share one version. Without it, exactly one wheel is expected, as before.

### CodeArtifact read role for relocking (optional)

Step 3 above (`uv version --bump <level>` refreshing `uv.lock`) fails with a 401 for any
consumer whose `[tool.uv.sources]`/`[[tool.uv.index]]` resolve a package from a
CodeArtifact-hosted index rather than the public one -- `uv` has no credentials for that
index in the bare runner environment. `codeartifact-read-role-arn` (default `""`, off) names
a role the `version` job assumes over OIDC, right after "Set up uv" and before any of the
release-detection or bump steps, to authenticate `uv` to that index for the rest of the job.

- Unset (the default): the sign-in steps no-op via their own `if:`, and behaviour is
  unchanged for every existing consumer.
- Set: the job assumes `codeartifact-read-role-arn`, reusing the existing
  `codeartifact-domain` / `codeartifact-domain-owner` / `aws-region` inputs (the same
  CodeArtifact domain the publish job already talks to, just a different, read-only role),
  masks the resulting token, and exports it as `UV_INDEX_<NAME>_USERNAME=aws` /
  `UV_INDEX_<NAME>_PASSWORD=<token>` -- `uv`'s own per-index credential env vars, `<NAME>`
  being `codeartifact-read-index-name` (default `em-codeartifact`) uppercased with `-` -> `_`
  to match the consumer's own `[[tool.uv.index]] name` for that index.
- The caller's job must grant `id-token: write` for the assume-role call to succeed, exactly
  as for `publish: true` below -- and for the same reason, the `version` job declares no
  `permissions:` block of its own, so this doesn't require a wider grant than a caller who
  never sets the input already has. See [ADR 0003](docs/adr/0003-the-publish-job-declares-no-permissions.md),
  now extended to the `version` job.
- No GitHub Environment is required for this sign-in, unlike publishing: the role trusts the
  calling repository directly, the same read-only role every repository's own CI already
  assumes to install a closed-tier package.

### `publish: true` requires the consumer to grant `id-token: write`

**`permissions:` on a `workflow_call` is a ceiling for every job in the called workflow**, not a
per-job grant. So a repo setting `publish: true` must **also** add `id-token: write` to its
stub's `permissions:` block, or OIDC yields an empty token and publishing fails. It is not granted
by default, because publishing is opt-in (S3) and an unused elevated permission is worth avoiding.

Why the shared workflow's publish job declares no `permissions:` of its own, and why `version.yml`
itself declares no top-level `permissions:` key either, is a comment on that job in
`.github/workflows/version.yml` and
[ADR 0003](docs/adr/0003-the-publish-job-declares-no-permissions.md).

The same `id-token: write` grant covers both kinds of OIDC token the publish job can mint: PyPI's
trusted-publishing token and AWS's `AssumeRoleWithWebIdentity` token (see the next section). They
are unrelated trust relationships, but the GitHub Actions permission that lets a job request
either is the one permission, so switching `publish-target` never requires touching a stub's
`permissions:` block.

### Publishing to more than one index

`publish-target` picks where `publish: true` sends a release, and defaults to `pypi` -- exactly
what `publish: true` did before this input existed, so an existing consumer with no
`publish-target` set is unaffected:

| `publish-target` | Where it goes |
|---|---|
| `pypi` (default) | PyPI, over OIDC trusted publishing, unchanged from before this input existed |
| `static-index` | This org's own PEP 503 index, an S3 bucket behind CloudFront |
| `codeartifact` | AWS CodeArtifact -- reachable only with AWS credentials |
| `both` | `static-index` AND `codeartifact` in the same run. Never combined with `pypi` |

`static-index` and `codeartifact` (and so `both`) need `aws-role-arn`: the per-repo IAM role the
publish job assumes over OIDC via `aws-actions/configure-aws-credentials`, using the SAME
`id-token: write` grant `pypi` needs. One role covers both S3 and CodeArtifact for a given repo,
because both live behind the one publish job. `static-index` (and `both`) additionally need
`static-index-bucket`; both are validated before anything uploads, and an empty one is refused
rather than silently skipped.

**The licence-tier guard runs first, before AWS credentials are ever assumed and before PyPI is
ever reached.** `scripts/check_publish_tier.py` reads `[tool.em-release] tier` from the consumer's
own `pyproject.toml` (see "Licence tier" below) and refuses:

- Every `publish-target` reaching a PUBLIC index (`pypi`, `static-index`, `both`) for a `closed`-tier
  repo. Only `codeartifact` (sign-in required to even read it) is allowed.
- Every AWS-backed `publish-target` (`static-index`, `codeartifact`, `both`) for a repo with NO
  declared tier at all, because those need a role scoped to a specific tier and there is no correct
  default to assume. A repo with no tier keeps `pypi`, unaffected -- the one publish path that
  existed before licence tiers did.

**Static index.** `scripts/publish_static_index.py` uploads the release's wheel/sdist to
`downloads/<normalized-package-name>/` in `static-index-bucket`, refusing (never silently
overwriting, and never trusting an unverified match) a filename already there with different
content, or with no recorded sha256 metadata at all -- a published wheel/sdist is immutable, and
an object this script never uploaded is not a safe retry just because a key with that name exists.
It then regenerates `simple/<package>/index.html` from that prefix's own listing merged with this
release's new files, using `scripts/generate_index_page.py` for the actual PEP 503 page (one
`<a href>` per file, each a RELATIVE path back to `../../downloads/<package>/<filename>` -- a bare
filename resolves against the page's own directory, `simple/<package>/`, and 404s -- normalized per
PEP 503, a `#sha256=` fragment on every link, and `data-requires-python` when a wheel declares one). Only wheels and sdists are linked; a version's `metadata.json` and `notes.md` never are. If `static-index-distribution-id` is set, the
publish job invalidates `/simple/<package>/*` on CloudFront afterward; if it's empty, the page
still uploads and nothing is invalidated. **The root `simple/index.html` is never written by this
job**, by design: a per-repo role's `ListBucket` grant is scoped to its own
`downloads/<package>/*` AND `simple/<package>/*` prefixes, never the bucket root or any other
package's prefixes, and the root index aggregates across every package's prefix, which no single
per-repo role can list. See "Rebuilding the root index" below for how that page is maintained
instead.

**Before that index-page write**, the same job writes
`downloads/<package>/<version>/metadata.json` -- see "metadata.json" below.

**CodeArtifact.** The publish job calls `aws codeartifact get-repository-endpoint` (`--format
pypi`) and `aws codeartifact get-authorization-token` for `codeartifact-domain` /
`codeartifact-domain-owner` / `codeartifact-repository`, masks the token with `::add-mask::` before
it can appear in any log line, and runs `uv publish --publish-url <endpoint>` with the token in
`UV_PUBLISH_PASSWORD`. No long-lived token, no secret: the authorization token is minted fresh,
per run, from the OIDC-assumed role.

### metadata.json

Every static-index publish writes `downloads/<package>/<version>/metadata.json`, read straight
from the release's own wheel (`scripts/generate_index_page.py`'s `wheel_metadata_json()`), never
from a filename parse:

```json
{ "name": "emergent-matter-sdm-core", "version": "2.0.0", "summary": "...", "license": "Apache-2.0",
  "requires_python": ">=3.13", "project_urls": {} }
```

`summary`, `license` and `requires_python` are `null` when the wheel's METADATA has no such field;
`project_urls` is `{}` when it declares none -- never omitted, so a reader can rely on every key
being present. `license` prefers the PEP 639 `License-Expression` field (`Metadata-Version: 2.4`+,
what every package in this org's fleet emits) over the classic `License` field, which only an older
wheel would carry.

This upload happens BEFORE `simple/<package>/index.html` is written, in the same job, because that
write is what triggers the downstream root-index Lambda in the org's infrastructure repo that reads this file --
the metadata has to already exist by the time that fires.

Same immutability rule as the wheel/sdist themselves: a key already there with different content is
refused, never silently overwritten; identical content (a retried run) uploads nothing again.

**Versions published before this file existed** get theirs from a one-off backfill, admin-run like
`--root`:

```bash
publish_static_index.py --backfill-metadata [--dry-run] --bucket <the downloads bucket name>
```

For every package the bucket's static index already serves, this downloads each existing wheel
under `downloads/<package>/` and writes its `metadata.json` if it's missing, reusing the exact same
immutability rule -- a version whose file is already there with matching content is reported
`skipped-identical`, not re-uploaded; one with DIFFERENT content still raises, since that is a real
anomaly a backfill must surface, not paper over. `--dry-run` downloads and parses every wheel (a
read, so this is safe) but writes nothing, reporting `would-upload` in place of `uploaded`. Like
`--root`, this needs to list every package's `downloads/` prefix, which no per-repo publish role
can do -- never invoked from a publish job. Each line reports the DESTINATION `metadata.json` key,
not the source wheel it read -- the file this run actually wrote or would write.

### notes.md

Every static-index publish also writes `downloads/<package>/<version>/notes.md`, extracted from
`CHANGELOG.md` at the release tag (never `main`) via `scripts/generate_index_page.py`'s
`release_notes_for_version()` -- the one pure function shared by the ordinary publish flow (given
the tag checkout's own file) and `--backfill-notes` below (given one fetched from GitHub). Content
type `text/markdown; charset=utf-8`.

**Extraction (deterministic).** A section is every line after the heading line matching
`^## <version>(\s|\(|$)` (version regex-escaped), up to the next line starting `## ` or the end of
the file. Normalised to LF line endings, trailing whitespace stripped from every line, leading and
trailing blank lines dropped, and the result ends with exactly one newline -- so identical input
(CRLF or LF, an extra blank line here or there) produces byte-identical output. The trailing
alternation is what keeps a version from matching a longer one it's a prefix of: `## 2.0.0` must
not match a `## 2.0.01 (...)` or `## 2.0.0rc1 (...)` heading. **No matching heading means no
file** -- not an error, and true whether `CHANGELOG.md` is entirely absent (an optional file) or
just has no section for this version yet.

This upload happens BEFORE `simple/<package>/index.html` is written, for the same reason
`metadata.json` does. Same immutability rule as the wheel/sdist and `metadata.json`: a key already
there with different content is refused; identical content (a retried run) uploads nothing again.

**Versions published before this file existed** get theirs from a one-off backfill, admin-run like
`--backfill-metadata` (which must run first for a version with no `metadata.json` yet -- this
backfill is keyed off that file, not a second, independent wheel download):

```bash
publish_static_index.py --backfill-notes [--dry-run] --bucket <the downloads bucket name>
```

For every version already carrying a `metadata.json`, this reads its `project_urls.Repository`,
fetches `CHANGELOG.md` at tag `v<version>` from that GitHub repository over `gh api` (using
whatever `gh auth login`, or the `GH_TOKEN`/`GITHUB_TOKEN` environment variable `gh` already
honors, the operator running this has -- never a token this script reads or handles itself, the
same as every other maintenance script's own use of `gh`), and writes `notes.md` if it's missing.
A version with no `metadata.json` yet, no `Repository` URL, an unparseable one, a missing tag, or
no `CHANGELOG.md` there is reported and skipped, never a hard failure for the whole run -- one bad
version must not block every other one. `--dry-run` fetches and extracts (a read, so this is safe)
but writes nothing, reporting `would-upload` in place of `uploaded`. Each line reports the
destination `notes.md` key.

### Rebuilding the root index

`simple/index.html` (the index of indexes PEP 503 expects at the root) is never written by the
publish job: it aggregates across every package's prefix, and every per-repo role's `ListBucket`
grant is scoped to its own package's prefixes, never the bucket root or another package's. The
downloads infrastructure (the org's infrastructure repo) rebuilds this page automatically whenever a package's
`simple/<package>/index.html` is written, so no repo or workflow here needs to do it.

`publish_static_index.py --root` is the manual fallback, for an empty bucket or after a failed
automatic rebuild:

```bash
publish_static_index.py --root --bucket <the downloads bucket name> \
  --distribution-id <the CloudFront distribution id>
```

`--root` lists every `simple/<package>/` prefix in the bucket (`list_package_prefixes()`), rebuilds
`simple/index.html` from that listing (`generate_index_page.py`'s `render_root_index()`, a plain
list of package links with no hashes -- those live one level down, on each package's own page), and
invalidates `/simple/*` on the given distribution. `--distribution-id` is optional: omit it to
write the page without invalidating anything. Never invoked from a publish job; this is an
operator-run command, the same category as `onboard.py`/`sync.py`/`fleet_status.py`.

### Re-publishing a release means re-running the failed publish job, not `workflow_dispatch`

A publish-enabled consumer's `environment` (`production` by convention) has a deployment branch
policy restricting it to `main`. `build-release.yml`'s `workflow_dispatch` trigger and its
human-pushed-tag trigger both run against a tag, not `main`, so a dispatched or tag-triggered run
cannot pass that environment's branch policy when `publish: true` -- the job never starts, gated by
the environment itself, regardless of anything this repo's workflows do. Re-publishing a release
whose publish job failed means re-running that same, original `version.yml` run's failed job (from
the Actions UI or `gh run rerun --failed`), which keeps the run's original `main` ref and so still
satisfies the branch policy. `build-release.yml`'s non-automatic triggers remain useful for a
tag-only rebuild with `publish: false`, which never touches the environment gate.

### Outputs, and a job that runs after a release

`version.yml` declares two `workflow_call` outputs, mapped from its `version` job:

| Output | Value |
|---|---|
| `is-release-commit` | `"true"` when this run tagged a release, otherwise `"false"` |
| `tag` | the tag pushed (`v1.2.3`); empty on a run that made no release |

A caller runs something only after a release with a job in its own stub:

```yaml
  release-manifest:
    needs: version
    if: needs.version.outputs.is-release-commit == 'true'
    runs-on: ubuntu-latest
    permissions: { contents: read }
    steps:
      - run: echo "released ${{ needs.version.outputs.tag }}"
```

Notes:

- The workflow declares no `permissions:` and the outputs add none; the downstream job asks for
  its own.
- The release PR must be merged by a person. A PR merged with `GITHUB_TOKEN` creates no push
  event, so no run exists to carry these outputs (see the known limitation below).
- If the downstream job fails, recover it with `gh run rerun --failed <run-id>` on the same run.
  The release is already tagged, so the `version` job is not repeated and the outputs stay the
  same; a new run would see a non-release commit.

## Why the release is not tag-triggered

**An event created with `GITHUB_TOKEN` does not trigger further workflow runs.** GitHub suppresses
that to prevent recursion. It is platform behaviour, not a permission anything can grant, and it
is the same rule behind the known limitation below.

The behaviour that follows: `version.yml` pushes the tag and builds, releases, and optionally
publishes **in the same run**. `build-release.yml` is kept for a human-pushed tag (which does
trigger workflows) and for `workflow_dispatch` rebuilds. It is deliberately not the automatic
path.

The decision, the design that was rejected, and why the resulting duplication is deliberate are
recorded in [ADR 0002](docs/adr/0002-build-and-release-run-inline-not-on-tag-push.md).

## The known limitation: document it, don't work around it

Stated here once. Everywhere else points at this section.

A pull request opened with `GITHUB_TOKEN` does **not** trigger further workflow runs, by the same
platform rule as the section above, so the release PR `version.yml` opens shows its own checks as
never run. This is accepted rather than worked around, matching the precedent set by an earlier
internal repo that hit the same platform rule:

1. The bot stays on plain `GITHUB_TOKEN`. Every workaround needs a PAT or a GitHub App, and no
   long-lived token is a non-negotiable above.
2. The code being released was already verified: the consuming repo's stub runs its **own CI on
   `main` first**, via a `needs:` edge, before `version.yml` drafts anything.
3. The escape hatch, for a human who wants those checks to run: **close the release PR and
   immediately reopen it.** Reopening it under your own account is not a `GITHUB_TOKEN` event, so
   the checks run.

`templates/CONTRIBUTING.md` states #3 for consumers, because a contributor in an onboarded repo
reads that file and does not have this one.

## Consumer stub

`templates/stub-version.yml` is the file `onboard.py` actually installs into a consuming repo,
so it is the authoritative source for what a repo's stub looks like. The block below is
illustrative, not a copy: it shows the pieces this contract makes guarantees about. Diff against
the real file for the exact text a repo should have.

```yaml
# .github/workflows/version.yml
name: Version
on:
  push:
    branches: [main]
jobs:
  ci:
    uses: ./.github/workflows/ci.yml      # the repo's OWN checks (C4)
    # `secrets: inherit` belongs HERE, and only if your own ci.yml needs a repo
    # secret. A local reusable-workflow call does not inherit secrets implicitly
    # either. Example: example-lib's CI fetches the private sibling
    # example-base with EXAMPLE_BASE_REPO_TOKEN, so its ci job needs it.
    # A repo whose CI needs no secrets should omit this line.
    secrets: inherit
  version:
    needs: ci
    uses: EmergentMatter/actions/.github/workflows/version.yml@v1
    with:
      actions-ref: v1   # must match the @ref above (P1)
    permissions: { contents: write, pull-requests: write }
    # NO `secrets: inherit` here, deliberately. The shared workflows read
    # exactly ONE optional secret between them: version.yml's
    # `sibling-token`, for a private-sibling checkout (see below). It is
    # mapped by name when needed. Everything else uses the auto-injected
    # `github.token`. Granting org secrets to a workflow hosted in a public
    # repo and pinned by a movable `v1` tag would make that tag equivalent to
    # secret access across every consuming repo. Map the one secret you need;
    # never inherit the whole store.
```

### Private sibling checkout (optional)

For a repo whose `pyproject.toml` pins a dependency as a **local path
source** because that dependency isn't on an index yet:

```toml
[tool.uv.sources]
foo = { path = "../foo" }
```

Your own `ci.yml` can check that sibling out itself, but the shared
`version.yml` is called **by reference**, so you cannot inject steps into
it. Its bump step runs `uv version --bump` and `uv lock`, both of
which resolve `[tool.uv.sources]` and fail outright when the path is
missing (`error: Distribution not found at: file:///.../foo`). Without
this, the release PR is never opened and the run goes red on every merge
to `main` that has pending notes.

Pass the sibling in, and map the one secret explicitly:

```yaml
  version:
    needs: ci
    uses: EmergentMatter/actions/.github/workflows/version.yml@v1
    with:
      actions-ref: v1
      sibling-repo: EmergentMatter/foo
      sibling-ref: <SHA>          # required; a float breaks `uv sync --locked`
      sibling-path: foo           # must match the `../foo` above
    secrets:
      sibling-token: ${{ secrets.FOO_REPO_TOKEN }}   # NOT `secrets: inherit`
    permissions: { contents: write, pull-requests: write }
```

`sibling-ref` must be a pinned SHA, not a branch: your `uv.lock` embeds
the sibling's resolved version, and `uv sync --locked` fails the moment
that disagrees with what's checked out. A floating ref turns any
merge into the sibling into a red run in **your** repo, on a change
nobody made there. Bump the SHA and `uv.lock` in one commit.

Omit the sibling inputs and those steps skip entirely. The whole
block comes out when the dependency ships to an index.

### Second (nested) private sibling checkout (optional)

For the one hop further out: `foo`'s **own** `pyproject.toml` pins a
private path dependency too (`consumer -> foo -> bar`). `uv version
--bump` / `uv lock` resolve `foo`'s `[tool.uv.sources]` as part of
resolving the consumer, so `bar` has to land on disk as well, at whatever
path `foo`'s own source entry names -- the identical failure mode as the
single-sibling case, one link further down the chain.

`sibling2-repo` / `sibling2-ref` / `sibling2-path` / `sibling2-token` are
the same shape as the `sibling-*` inputs, purely additive, and
**require `sibling-repo` to also be set** -- a nested sibling with no
direct sibling is refused as a misconfigured stub:

```yaml
  version:
    needs: ci
    uses: EmergentMatter/actions/.github/workflows/version.yml@v1
    with:
      actions-ref: v1
      sibling-repo: EmergentMatter/foo
      sibling-ref: <SHA>
      sibling-path: foo
      sibling2-repo: EmergentMatter/bar
      sibling2-ref: <SHA>          # required; a float breaks `uv sync --locked`
      sibling2-path: bar           # must differ from sibling-path; must match
                                    # foo's OWN `[tool.uv.sources]` entry for bar
    secrets:
      sibling-token: ${{ secrets.FOO_REPO_TOKEN }}
      sibling2-token: ${{ secrets.BAR_REPO_TOKEN }}
    permissions: { contents: write, pull-requests: write }
```

Both siblings land at the **same** staging level -- as siblings of each
other and of the consumer, one directory above `$GITHUB_WORKSPACE`, not
nested inside one another on disk, because `uv` resolves each repo's
`[tool.uv.sources]` relative to **that repo's own** checkout. `sibling-path`
and `sibling2-path` must therefore differ: a collision would silently
overwrite one checkout with the other, so it's refused before either
checkout runs, not discovered afterward.

Omit `sibling2-repo` and this whole block skips, exactly like the
single-sibling case, and every existing single-sibling consumer is
unaffected.

### Third (doubly nested) private sibling checkout (optional)

For the one hop further out again: `bar`'s **own** `pyproject.toml` pins
a private path dependency too (`consumer -> foo -> bar -> baz`). The
identical failure mode as the second-sibling case, one link further down
the chain.

`sibling3-repo` / `sibling3-ref` / `sibling3-path` / `sibling3-token` are
the same shape as the `sibling2-*` inputs, purely additive, and
**require `sibling2-repo` to also be set** -- a doubly nested sibling
with no direct nested sibling is refused as a misconfigured stub:

```yaml
  version:
    needs: ci
    uses: EmergentMatter/actions/.github/workflows/version.yml@v1
    with:
      actions-ref: v1
      sibling-repo: EmergentMatter/foo
      sibling-ref: <SHA>
      sibling-path: foo
      sibling2-repo: EmergentMatter/bar
      sibling2-ref: <SHA>
      sibling2-path: bar
      sibling3-repo: EmergentMatter/baz
      sibling3-ref: <SHA>          # required; a float breaks `uv sync --locked`
      sibling3-path: baz           # must differ from sibling-path and sibling2-path;
                                    # must match bar's OWN `[tool.uv.sources]` entry for baz
    secrets:
      sibling-token: ${{ secrets.FOO_REPO_TOKEN }}
      sibling2-token: ${{ secrets.BAR_REPO_TOKEN }}
      sibling3-token: ${{ secrets.BAZ_REPO_TOKEN }}
    permissions: { contents: write, pull-requests: write }
```

All three siblings land at the same staging level -- as siblings of each
other and of the consumer, for the same "each repo's `[tool.uv.sources]`
resolves relative to its own checkout" reason the second sibling does.
`sibling3-path` must differ from both `sibling-path` and `sibling2-path`.

Omit `sibling3-repo` and this whole block skips, exactly like the
second-sibling case, and every existing consumer (with zero, one, or two
siblings) is unaffected. The deepest chain in the fleet today is a
direct private sibling that itself pins a private sibling that itself
pins a private sibling (`example-app -> example-service
-> example-lib -> example-base`); there is no
`sibling4` input set.

**`build-release.yml` has no sibling support at all, single or nested.**
That's a pre-existing gap, not something this section's inputs cover; see
that workflow's own header comment. It only matters for that workflow's
non-automatic triggers (a human-pushed tag, or `workflow_dispatch`), since
`version.yml` is the automated release path and builds inline once it
detects the release commit.

### Publishing npm packages

`npm-packages` is a whitespace-separated list of directories, each holding a `package.json`, and is
empty by default (no npm package, behaviour unchanged). Set, it needs `publish-target:
codeartifact` and is refused with any other target before any credential is assumed. `node-version`
(an exact version, default `24.18.0`) is installed with `actions/setup-node` for it. The work is
split in two so that everything that can be wrong with a package is found before anything is
uploaded.

**Before any upload** (`scripts/publish_npm.py prepare`, no network, no credential), for each directory:

- The name must be scoped (`@scope/name`), not private, with a `publishConfig` of only `access: restricted` and a plain `tag` (npm applies every other key it holds, proxies and certificate checks included) and no
  `preinstall`, `install`, `postinstall` or `prepare` script. A `prepack` script is allowed and is
  how a package copies in files that live elsewhere in its repo; it is not run by a consumer.
- The version in `package.json` is overwritten with the release's version (the tag without its
  `v`), which must be plain `MAJOR.MINOR.PATCH`. The committed value is a placeholder.
- `npm pack` makes the tarball that will be published, and every plain path in `files` (no glob)
  must be in it. A build output that was never built is a package with nothing in it, and a
  published version cannot be taken back.
- If `package.json` declares `"em-release": {"mirrors-wheel-dir": "<dir in the wheel>"}`, every file
  in the tarball other than `package.json` must exist, byte-identical, under that directory in a
  built wheel in `dist/`. A package that republishes files a wheel carries is held to that here.

**Then, before the wheels are uploaded** (`publish`, the only networked npm step): the repository's
`npm` endpoint comes from `get-repository-endpoint`, and the authorization token goes in
`CODEARTIFACT_AUTH_TOKEN` and nowhere else. The `.npmrc` is written to a fresh directory under
`RUNNER_TEMP`, holds only `@scope:registry=` and the auth line for that endpoint (the token as a
`${CODEARTIFACT_AUTH_TOKEN}` reference), and is removed afterwards; none is written into the
repository. npm runs in that directory, never in the caller's checkout, with `--prefix`,
`--userconfig` and an empty `--globalconfig` all inside it, and with only `PATH`, a `HOME` that is
that directory, and the token in its environment (no `AWS_*`). A `.npmrc` committed to the
checkout, or written there by a package script, therefore cannot name another registry or be sent
the token.

**Re-running.** `publish` is safe to run again: a version already in CodeArtifact with the same
content (the tarball's integrity matches) is skipped, and the same version with different content
fails the job. It runs before the wheel upload on purpose. A failure to reach CodeArtifact then
publishes nothing, and a failed wheel upload after it leaves only an npm package whose wheels are
missing; either way the fix is to re-run the publish job for the same version, which skips the npm
package already there and uploads the wheels. The wheel upload is not safe to run again, as before:
a wheel already in CodeArtifact fails the job.

### A tarball built by the caller

A package whose tarball is built output (a component library's `dist/`) cannot be packed from a
fresh checkout, and the publish job must not run the caller's install or build: it holds the
OIDC token that assumes the publish role. So the caller builds in its own job, with
`permissions: contents: read` and no credential, packs the tarball, and uploads it as an
artifact in the same run. The `version` (or release) job's caller job `needs` that job.

`npm-tarballs-artifact` names the artifact. Set, the publish job downloads it and runs
`publish_npm.py verify` for each directory in `npm-packages` instead of `prepare`. `verify` never
runs `npm`, `bun` or a package script; it only reads the tarball. For each package it finds the one
tarball whose `package.json` names the package the checkout's directory holds (none or several is
a failure) and refuses it unless:

- the manifest rules of `prepare` hold (scoped, not private, `publishConfig` limited to `access` and `tag`, no
  install-time script);
- its version is exactly the release's, so the caller builds at the release commit, whose
  `package.json` already carries the bumped version;
- every plain path in `files` is in it;
- every member is a plain file or directory under `package/`, each named once, in normal form
  (no `.` or empty part, no `..`, no backslash, no trailing slash on a file, no absolute path),
  with every segment ASCII letters, digits and `. _ @ + -`, not ending in a dot, and not starting (before
  the first dot) with a Windows device name such as `con`, `aux` or `lpt1`, no two names equal after NFC and case
  folding (a case-folding filesystem would extract them to one file), and never `.npmrc`. A tarball can otherwise hold `package/package.json` and
  `package/./package.json`, which npm treats as one file (the last wins) and a reader that
  keys on the written name treats as two, so the manifest that was checked would not be the one
  npm publishes.

What is published is not the artifact: `verify` rebuilds a canonical tarball (sorted members, no
owner, no time, mode 644 or 755) from exactly the bytes it checked, and `publish` does the same
again from the tarball it is given, so npm reads the manifest that was checked and a re-run's
integrity matches the first run's.

The checks are on the shape of what was built, not on what the build did; the build is the caller's
own code at a commit that passed review. `npm-tarballs-artifact` needs `npm-packages`, and is
empty by default, which packs from the checkout as before. The artifact is read only after the
earlier validation steps and before any credential is assumed.

The steps are in `version.yml` and `build-release.yml`, kept in step like the rest of the publish job.

### A repo with only a `package.json`

A repository with no `pyproject.toml` and a `package.json` at its root is an npm-only repo. It
passes `has-wheel: false` (the detection step refuses `true`, and refuses `all-packages`), a
non-empty `npm-packages`, and `publish-target: codeartifact`. Nothing changes for a repo that has
a `pyproject.toml`, whether or not it also has a `package.json`: `pyproject.toml` wins.

- **Version source.** `compute_bump.py` reads `version` from `package.json` (so the `changelog-check`
  action works too). The release PR runs `scripts/set_package_version.py`, which rewrites the one
  top-level `"version"` line and re-reads it; there is no `uv version`, no `uv lock` and no
  `sync_version.py` step, because there is no `[project]` table, lockfile entry or
  `[tool.em-release] version_files` to keep in step. A lockfile that records the root package's
  own version is the repo's to handle.
- **Changelog.** Still `towncrier build`, run with `uvx`; the repo carries a `towncrier.toml`
  instead of `[tool.towncrier]`.
- **Release.** The GitHub Release is created with no build artifacts (the `has-wheel: false` step).
  The publish job skips the wheel download and the wheel upload, and runs `publish_npm.py` for
  each package in `npm-packages` exactly as before.
- **Tier.** `check_publish_tier.py` reads the tier from `package.json` as
  `"em-release": {"tier": "closed"}`, and the same table applies: a closed repo may only use
  `codeartifact`, and a repo with no tier is refused every AWS target. The publish job refuses an
  npm-only repo with any other target, or with an empty `npm-packages`, before any credential is
  assumed.
- **Manifest rules are unchanged.** `publish_npm.py` still refuses `"private": true` and
  any other `publishConfig` key, so an npm-only repo carries neither. The endpoint stays the workflow's
  to pick.

## Where each guarantee lives

| Path | What it owns |
|---|---|
| `scripts/compute_bump.py` | Notes → bump level → next version (V1, V2, V3) |
| `scripts/sync_version.py` | Writing the version to every declared location, and nothing else (V4, V5) |
| `scripts/set_package_version.py` | The same for a repo whose only version is `package.json`'s |
| `.github/workflows/version.yml` | The release-PR loop and tagging (R1–R5, S1) |
| `changelog-check/action.yml` | The PR gate (E2, E4, E5, E6) |
| `.github/workflows/build-release.yml` | Build, GitHub Release, opt-in publish (S2, S3, S4) |
| `templates/` | What gets copied into consuming repos at onboarding, and (for `managed` entries) pulled forward later by `scripts/sync.py` |

Changing `templates/` is still the expensive one relative to the reusable workflows: a fix here
does not reach an onboarded repo the moment it merges, the way a change to `version.yml` does
just by every repo pinning `@v1`. `sync.py` closes most of that gap for `managed` entries, but
someone still has to run it (or `fleet_status.py`'s `templates`/`stamp` checks have to flag that
they should); it is not automatic. A `seed-once` entry never propagates after onboarding,
deliberately. Prefer putting behaviour in the reusable workflows when the choice
exists; reach for `templates/` when the repo genuinely needs its own copy.
