# Pokémon Fusion Lab engineering instructions

## Atlas documentation impact

<!-- MHControl Atlas impact protocol v1 -->

Every Codex development task must assess Atlas documentation impact during the audit and record the outcome in its append-only task checkpoint. Assess each affected app and environment, including cross-app workflows.

- For an added, removed or materially changed feature, identify existing Atlas diagram IDs affected by the implementation. Update those diagrams and add diagrams for new meaningful workflows.
- Pin revised source references and record the verification date and actual evidence. Preserve stable IDs and history. Retire obsolete diagrams with a date and reason.
- Recalculate active and retired application workflow coverage from the registry. Record a reason for no impact, or keep an explicit pending assessment if verification or the Atlas update is outstanding.
- Commit a new assessment record using the [Atlas engineering standard](https://github.com/mbh0003-ctrl/mhcontrol/blob/main/docs/ENGINEERING_CONTINUITY.md#atlas-documentation-impact). Link the companion MHControl change for cross-repository work.

Atlas scope: `pokemon-fusion-lab`.
