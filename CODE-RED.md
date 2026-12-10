# Portfolio readiness - CODE RED

Status: CODE RED portfolio-wide, authorized by the maintainer on 2026-12-10. This supersedes the 2026-12-08 CODE YELLOW policy. Scope: all repositories under HoneyBadgerUniverseLLC and James-HoneyBadger and their local worktrees.

## Stabilization only

Suspend new features, discretionary releases, new repositories and broad refactoring. Prioritize reproducible defect repair, data integrity, security remediation, build/test reliability, documentation corrections, dependency compatibility and previously approved consolidation or recovery. Apply the same refinement standard to every active product; review usability and remove misleading success states without adding feature bloat.

## Initial priority

| Project | Outstanding focus |
| --- | --- |
| HB Continuum | Final candidate CI, review fixes, interactive qualification and installer checksums |
| Honey Ledger / HB SunRise | Reconcile decoder implementations and verify financial data integrity |
| HB Citadel | Investigate failed container fuzz soak |
| Pico/OS and Mellivora/OS | Firmware size, filesystem integrity, CI and hardware qualification |
| Remaining active repositories | Inventory failed checks, review findings, dependencies, usability and packaging; repair in risk order |

## Standing safeguards

- Start from the current canonical default branch; preserve local work and use one authoritative integration branch per fix. Never force-push, discard uncommitted changes, or delete source history to resolve conflicts.
- Reproduce a failure, determine whether it also affects the default branch, repair the root cause, and run the applicable local checks before opening or updating a PR.
- Review the remote CI result after pushing. A failed, cancelled, missing, or pending required check is not a pass. Do not bypass branch protection, weaken security checks, loosen resource budgets, or skip real tests just to obtain a green status.
- Close a duplicate or obsolete PR only after preserving unique work and documenting why. Keep archived repositories read-only; maintain upstream forks without unnecessary divergence.
- Prefer small compatible dependency updates and security fixes; defer nonessential breaking upgrades until qualified. Do not suppress security advisories.
- Record every unresolved failure, its evidence, and the next repair step. Do not claim a release or portfolio is qualified without evidence.

Exit criteria: outstanding defects investigated and repaired or explicitly dispositioned; applicable local and remote checks pass; maintainer explicitly lifts the restriction. A readiness level is a development policy, not a certification or technical access restriction.
