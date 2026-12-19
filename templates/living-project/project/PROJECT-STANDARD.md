# Project standard
Version: 1.0.0

## Adopt and maintain
- **Greenfield:** Copy the templates into an empty repo. Record intended scope, design and validation; mark unbuilt features and unrun tests as planned.
- **Adoption:** Inventory documentation first. Map equivalent roles, keep accurate content and history, and merge only gaps. Do not replace an existing file or introduce a second source of truth just to normalize a name. Update the project map if paths differ.
- **Maintenance:** Keep docs current as part of the change. Review impacted roles, edit only where facts changed, and record real verification.

## Resolve disagreements
User authorization and applicable policies define what may be done. Requirements define intended behavior, architecture defines approved design, and validation describes the evidence needed. Source and actual test output show current behavior. Raise discrepancies rather than silently overriding an approved decision or treating an assessment or upgrade idea as authorization.

## Upgrade lifecycle
1. **Propose:** Add a stable ID, rationale, smallest useful scope and acceptance checks to [FUTURE-UPGRADES.md](FUTURE-UPGRADES.md).
2. **Approve:** Record the approval and exact scope. An idea is not permission to implement it.
3. **Implement and validate:** Make the scoped change and run the relevant checks in [VALIDATION.md](VALIDATION.md). If any required check fails or is blocked, keep the entry in Future with the result and blocker.
4. **Move:** After implementation and required validation succeed, move the same entry to [COMPLETED-UPGRADES.md](COMPLETED-UPGRADES.md). Keep the ID and original intent; add completion date, commit or PR, checks and limitations. Complete does not mean deployed. Update [CHANGELOG.md](CHANGELOG.md) for user-visible changes.
5. **Reassess:** Refresh the affected portions of [ASSESSMENT.md](ASSESSMENT.md) based on observed results. Reassess the whole project only for a broad change. Add the next evidence-based candidate to Future, as a proposal only. If there is no credible candidate, say so rather than invent one.

## Usage discipline
Start with the agent instructions and one-page map, then load only relevant sections. Prefer focused tests where the scope permits; run broad tests when required. Log measured usage only if the host supplies it. Otherwise report: Token usage unavailable for this run.
