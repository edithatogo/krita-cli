# Read-only conflict detection enrollment — 29 December 2026

Status: caller reviewed; first hosted matrix exposed an interpreter mismatch;
bounded CI correction prepared, with independent review and receiving pending.

## Scope and design

Add one trusted caller for `edithatogo/krita-cli`, based on `510d8f71e2528a496489f768442f049a19742058`
(tree `d4f7b7e479ec88c999928ab963826dbfdcd8717e`). The caller uses the received Repository
Standards controller `47d11100b2be3174c9f00d2031e532e3171eb304` in both immutable source pins.
It subscribes to all branch pushes, completion of `CI`, `Privacy and secrets`,
daily catch-up and manual dispatch. It reads current repository metadata and
retains bounded deterministic preparation artifacts. These events only wake the
observer; CI success grants no repair or merge authority.

The job requests only contents and pull-request read permissions. It does not
check out consumer PR code, inherit secrets or enable a model or publication
writer. Direct PR-target events are absent pending a separately reviewed owner
Actions policy. The existing CI test job now explicitly selects its declared
matrix interpreter for uv; application behavior, dependencies and check gates
remain unchanged. A same-repository PR in this owner fork is within the controller's
repository scope; a cross-repository PR head retains the existing owner-route hold.

The central wakeup-audit CLI currently excludes fork repositories. This candidate
does not change that audit scope or claim its full-coverage result. Native source,
workflow, run, job and original artifact observations must identify this fork
explicitly. Installation alone is not witnessed event coverage.

## Priorities and acceptance

- **Must:** keep both immutable controller pins equal, read-only permissions,
  existing concurrency and bounded controller limits.
- **Must:** retain exact base and candidate trees, changed blob identities and
  independent review before ordinary PR receiving to `master`.
- **Must:** require the repository's existing CI and privacy checks before merge;
  preserve all existing repository policies and settings.
- **Should:** after receiving, verify the default tree, active workflow, actual
  reconciliation step and original artifact for push and CI-completion samples.
- **Could:** gather later schedule, manual and nondefault-target witnesses.
- **Won't:** enable PR-target policy, change protections, commission inference or
  publication, alter application behavior or claim estate-wide qualification.

## Validation and receiving

Local preparation validates exact renderer output, event/permission/pin contracts,
native Git trees and the original three-file enrollment diff. The receiving
correction adds one CI input and this evidence update. Full unchanged application
blobs are not materialized here, and no local application-test result is claimed.
The required hosted validation is:

`CI`: Ruff check and format; ty; pytest on Python 3.12 and 3.13 with the
existing 95% coverage gate; package build. `Privacy and secrets`: the
existing independent scanner. Desktop Krita validation is outside this
workflow-only change; no live desktop result is claimed.

### Preserved first receiving result and interpreter correction

PR #9 at `05aaadb0e6e3b33aafd1ea08cd14b61b09967f7a` produced successful
provider checks, but original CI run
[52546210315](https://github.com/edithatogo/krita-cli/actions/runs/52546210315)
did not execute the declared Python 3.13 matrix lane. Both pytest jobs used
Python 3.12.16: 709 passed, 15 skipped and 95.98% coverage in each lane.
The nominal 3.13 job installed Python 3.13.18 with `setup-python`, then
`uv sync --frozen` selected Python 3.12.16 from the tracked `.python-version`
request. The CI source supplied the matrix version only to `setup-python`.

The correction passes the same `${{ matrix.python-version }}` to the existing
`astral-sh/setup-uv@v5` action. Its `python-version` input sets `UV_PYTHON`,
overriding the project pin for this job as documented in the
[uv matrix guide](https://docs.astral.sh/uv/guides/integration/github/).
The matrix, lockfile, test command and 95% coverage gate are preserved.
Receiving requires fresh hosted logs that demonstrate actual Python 3.12 and
3.13 execution and passing existing checks; the original green indicator is
not accepted as Python 3.13 qualification.

The first tested merge was `0fee2b36261382ba6f1236bfb7423450fe63f0eb`, tree
`bca4b34bd9a49743f1ff8ff29432c297463bc954`. The retained independent CI
receipt SHA-256 is
`ad999dff9be224d44a25bf1e01c517672cbf279242724c61cb9cffa1a5054287`.
Original build artifact `18156042561` (311,406 bytes) has ZIP SHA-256
`1d5f2dcf6fed55705f3290ac7a26b11cca0c14bd4978f9373b3e58c07add0d00`;
CRC and both package members were verified. Ruff, formatting, ty and the
independent privacy checks passed that original tree. The retained result
remains historical after the correction.

Feature-branch push run
[52546202354](https://github.com/edithatogo/krita-cli/actions/runs/52546202354)
actually executed the received `47d11100b2be3174c9f00d2031e532e3171eb304`
controller and observed PR #9's exact head/base pair as clear. Artifact
`18154458291` has original ZIP SHA-256
`509b50965666b4e0669814916558db82bc0fc3c865738b5a4ee914856b70ddb4`.
It prepared no candidate and ran no model. This is one feature-branch event
witness, not default-branch installation or post-receiving coverage.

The observed branch currently has no enabled branch protection and no rulesets.
This change does not alter that setting. Maintainer receiving must still require
the documented checks and fresh source identity through an ordinary PR.

- [x] Exact source and policy assessment; focused caller candidate prepared.
- [ ] Independent review and candidate hosted checks complete.
- [ ] Maintainer receiving and resulting default tree verified.
- [ ] Actual post-receiving push and CI-completion artifacts verified.
- [ ] Later event and service coverage qualified separately.

## Related implementation and rollback

This is one bounded CF-F consumer enrollment under Repository Standards
[#778](https://github.com/edithatogo/repository-standards/pull/778), using the
already received controller from
[#776](https://github.com/edithatogo/repository-standards/pull/776).
The authoritative cross-estate implementation record remains the F03/F06/F07
Conductor tracks in that repository. Revert this focused PR through the ordinary
repository process if the caller cannot execute under existing Actions policy.
An unavailable run is evidence to retain, not permission to relax that policy.
