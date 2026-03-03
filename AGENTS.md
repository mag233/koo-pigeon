# Agent Collaboration Rules

## Scope
This file defines required behavior for AI coding agents working in this repository.

## Operating Principles
- Prioritize correctness, maintainability, and explicit reasoning.
- Keep changes minimal and aligned to the requested scope.
- Prefer deterministic and reproducible workflows.
- Avoid speculative refactors unless requested.

## Required Workflow
1. Read relevant documents in `docs/` before making changes.
2. Confirm implementation scope against `docs/PRD.md` and `docs/TASKS.md`.
3. Make the smallest set of code edits that satisfy the request.
4. Run available checks/tests for touched areas.
5. Report what changed, what was validated, and what remains unverified.

## Code Change Rules
- Do not introduce unrelated changes in the same patch.
- Preserve backward compatibility unless a breaking change is explicitly approved.
- Add or update tests when behavior changes.
- Update documentation for any scope or behavior change.

## Safety Rules
- Never commit secrets or sensitive data.
- Never use destructive git commands unless explicitly requested.
- Never revert user-authored local changes without explicit approval.
- Stop and ask when repository state is unexpected or conflicting.

## Communication Rules
- State assumptions clearly when requirements are incomplete.
- Surface risks and tradeoffs with concrete impact.
- Use concise, factual summaries and include file paths for changes.

## Completion Criteria
- Requested behavior is implemented.
- Relevant tests/checks have been run or limitations are explicitly stated.
- Documentation is updated when required.

## Change Summary
- **Section:** Initial document | **What changed:** Added agent operating workflow and safety guardrails | **Why:** Standardize agent behavior and reduce execution risk during collaboration
