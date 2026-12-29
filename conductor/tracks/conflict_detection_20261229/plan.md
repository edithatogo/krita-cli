# Read-only conflict detection enrollment — 29 December 2026

Status: candidate prepared; independent review, hosted checks and receiving pending.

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
Actions policy. Existing application workflows, dependencies and checks remain
unchanged. A same-repository PR in this owner fork is within the controller's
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
native Git trees and the complete three-file diff. Full unchanged application
blobs are not materialized here, and no local application-test result is claimed.
The required hosted validation is:

`CI`: Ruff check and format; ty; pytest on Python 3.12 and 3.13 with the
existing 95% coverage gate; package build. `Privacy and secrets`: the
existing independent scanner. Desktop Krita validation is outside this
workflow-only change; no live desktop result is claimed.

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
