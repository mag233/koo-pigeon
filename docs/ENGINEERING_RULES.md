# Engineering Rules

## Purpose
Define mandatory engineering standards for this repository so implementation remains consistent, reviewable, and safe.

## Source of Truth
- Product scope: `docs/PRD.md`
- Delivery plan: `docs/TASKS.md`
- Quality bar: `docs/QA.md`
- Architecture baseline: `docs/ARCHITECTURE.md`
- Agent behavior rules: `AGENTS.md`

## Coding Standards
- Use one primary language and framework per app surface unless an exception is documented.
- Prefer small, composable modules over large files with mixed responsibilities.
- Keep public interfaces explicit and stable.
- Write code that is deterministic and testable.
- Remove dead code and commented-out blocks before merge.

## Naming and Structure
- Use clear domain-driven names for files, functions, and types.
- Avoid abbreviations unless they are standard and unambiguous.
- Keep directories shallow and grouped by feature or domain.

## Dependency Rules
- Prefer stable, widely adopted dependencies.
- Add a dependency only with a documented reason.
- Avoid duplicate libraries that solve the same problem.
- Pin versions according to project package manager best practices.

## Testing Rules
- Every user-facing change must include tests or an explicit testing note in the PR.
- New logic requires unit or integration coverage.
- Critical user flows require end-to-end smoke coverage.
- Bug fixes should include a regression test when feasible.

## Code Review Rules
- No direct commit to protected branches.
- Every PR must include scope, risk, and test evidence.
- Reviewers block merge for failing CI, missing tests, or unclear requirements.
- Keep PR size small enough for focused review.

## Git and Release Rules
- Use short-lived feature branches.
- Write commit messages with clear intent and impact.
- Keep `main` releasable at all times.
- Tag releases with version and summary notes.

## Security and Secrets
- Never commit secrets, credentials, or private keys.
- Validate all external input at trust boundaries.
- Use least privilege for service credentials.
- Patch critical vulnerabilities before release.

## Documentation Rules
- Any scope or behavior change must update relevant docs in `docs/`.
- PRD changes must be reflected in TASKS and QA when applicable.
- Keep documents minimal, current, and actionable.

## Definition of Done
- Requirements implemented.
- Tests added and passing.
- CI green.
- Docs updated.
- Reviewer approval completed.

## Change Summary
- **Section:** Initial document | **What changed:** Added repository-wide coding, testing, review, and release rules | **Why:** Establish enforceable engineering standards before app implementation
