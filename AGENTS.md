# Pokémon Fusion Lab engineering instructions

## Atlas documentation impact

<!-- MHControl Atlas impact protocol v1 -->

Every Codex development task must assess Atlas documentation impact during the audit and record the outcome in its append-only task checkpoint. Assess each affected app and environment, including cross-app workflows.

- For an added, removed or materially changed feature, identify existing Atlas diagram IDs affected by the implementation. Update those diagrams and add diagrams for new meaningful workflows.
- Pin revised source references and record the verification date and actual evidence. Preserve stable IDs and history. Retire obsolete diagrams with a date and reason.
- Recalculate active and retired application workflow coverage from the registry. Record a reason for no impact, or keep an explicit pending assessment if verification or the Atlas update is outstanding.
- Commit a new assessment record using the [Atlas engineering standard](https://github.com/mbh0003-ctrl/mhcontrol/blob/main/docs/ENGINEERING_CONTINUITY.md#atlas-documentation-impact). Link the companion MHControl change for cross-repository work.

Atlas scope: `pokemon-fusion-lab`.

## Production-first standing authorization

**Shared policy version 1.1.0** · [Canonical MHControl policy](https://github.com/mbh0003-ctrl/mhcontrol/blob/main/docs/standards/codex-operating-protocol.md)

- The owner's implementation, feature and bug-fix requests authorize routine Production release. Production is the default; do not require repeated permission to proceed, merge, deploy or promote.
- Carry through required checks and reviews, protected merge, deployment, READY confirmation and live smoke testing in the same task whenever possible. A pending build is not a handoff point if further verification is possible.
- Do not require Preview owner approval unless specifically requested or technically mandated. Preserve repository-specific security, testing and workflow safeguards.
- Separately obtain scoped authorization for destructive changes, Production database migrations, authentication, access-control or credential changes, and significant infrastructure changes.
- Report completed results, verified Production behavior and genuine blockers rather than intentions. Do not misrepresent an unverified deployment as live.

## MHControl operating standards

**Shared policy version 1.1.0** · [Canonical MHControl policy and synchronization procedure](https://github.com/mbh0003-ctrl/mhcontrol/blob/main/docs/standards/codex-operating-protocol.md)

- Complete explicitly authorized development, verification, PR management, deployment and live smoke tests in one task when practical. Reuse approvals already granted for the same scope. Visual or design approval covers the design only.
- Avoid duplicate investigations, unnecessary subagents, repeated deployments and excessive documentation. Use targeted checks during development and reuse passing CI against the same tested commit when its evidence still applies. Satisfy all required checks before merging. Skip optional application builds for documentation-only changes.
- With standing Production authorization for routine implementation requests (or separate scoped authorization where required), verify the approved PR and required checks, merge under GitHub branch protections and use the existing Vercel Git integration where configured. Follow any approved repository-specific release path. Confirm the merged commit is Ready in Production, verify the intended hostname, smoke-test affected live workflows and report the live URL, deployed commit and outcome. Preview success only verifies Preview.
- Obtain separate explicit scoped owner approval for Production database migrations, destructive changes, authentication or authorization changes, credential transfers or rotations, Production access-control changes and significant infrastructure modifications. Never bypass required security checks.
- Report completed work, PR and commit, verification, actual deployment status and blockers. Preserve repository-specific safeguards. Synchronize the shared section and version through reviewed PRs.

## Project workflow

Use `npm run build` for application changes. Use `vercel dev` to exercise `/api/generate` and keep Venice credentials server-side.
