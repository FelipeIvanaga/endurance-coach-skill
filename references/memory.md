# Coaching state

## Consent and storage

At setup, offer the athlete the choice of ongoing state, a portable recap they bring to another conversation, or conversation-only coaching. An explicit request to keep ongoing records authorizes relevant updates within the agreed scope. Clarify the destination and any sensitive categories that need a separate choice. Honor the athlete's selected destination. When they leave the choice open, prefer an existing coaching record or the host's scoped, durable memory if it can be reliably retrieved and corrected. For workspace storage, consolidate into the athlete's existing local coaching note or use `.endurance-coach/state.md`. The project ignores this directory in Git. Keep one authoritative source for each type of record. A Markdown record uses the headings below. A host can map them onto its own record types.

Honor read, write, and sharing permissions independently. Keep only the training implications of sensitive information within agreed scope. Avoid recording diagnoses, identifying details, or raw location tracks when a short restriction or route summary suffices. Never upload or share a coaching record without authorization. If permission is withdrawn, stop reading and updating that source. Help the athlete correct or remove data through supported controls when asked. A portable recap is optional and should likewise omit unnecessary sensitive detail.

## Record structure

Use an athlete identifier appropriate to the destination, the agreed recording scope and destination, and an as-of date with the current plan revision. Record the consent date and source when the host does not track them, including whether the athlete authorized ongoing updates or one save. When configured, retain the [autonomy agreement](autonomy.md) and any retention preference. Omit private conversation excerpts. Current athlete instructions and host permissions take precedence. For dated entries record the effective or observation date separately from the update date when they differ. Give records stable references for cross-linking, using host IDs or simple keys such as block start date and purpose. Use the athlete’s local dates and preserve units or explicitly convert them. Skip empty sections until needed.

| Section | Fields that support decisions |
| --- | --- |
| Athlete context | Durable facts such as age band, experience, preferred units and communication style. In a separate subsection keep temporary availability, recovery context, relevant restrictions, and effective dates or review conditions. Include source and last confirmation for consequential details. |
| Season strategy | Goal, events and priorities, current phase, phase checkpoints, constraints, and linked current block. Keep previous strategies as superseded history when they explain an active decision. |
| Current block | Starting assessment, primary objective and limiter, expected adaptations, success criteria, review date, and continue/modify/end conditions. Reference the active season strategy. |
| Weekly plan | Week and revision, block reference, weekly objective, anchor sessions and recovery windows. Give each session a stable reference, purpose, prescription and status. Preserve completed work and mark cancelled workouts explicitly. |
| Observations and athlete findings | Date, sport or context, source, reported or measured evidence, and linked session or benchmark. Record reusable findings with their status, supporting evidence, applicability, and review condition. |
| Benchmarks | Date, sport, measure, result and units, protocol and conditions, confidence or limitations, and whether the result is current or superseded. |
| Reviews | Date, scope (session, week, block, season), evidence summary, progress against objective, outcome, and linked decisions or follow-ups. |
| Coaching decisions | Date, scope, evidence and limits, plausible explanation(s), confidence, selected action and rationale, reconsideration condition, status, and any decision this supersedes. Record material choices and explicit holds that affect future work. |
| Follow-ups | Open questions, commitments, and reassessments with stable identifiers and a lifecycle defined in [check-ins](check-ins.md#manage-follow-ups). Keep actionable items visible in active state. |

## Resume and update

- At the start of an independent conversation, retrieve the current athlete, plan, and open commitments. Load only records needed for this decision. If access, identity, or permission is uncertain, ask or use an athlete-provided recap. Never imply state was retrieved or saved unless it actually was.
- Treat a direct correction as a correction. Verify conflicting observations before choosing between them. Use effective dates and source quality. If a restriction or other safety-critical fact conflicts with a newer plan or weaker source, keep the protective restriction until appropriately clarified. Preserve the disputed facts and sources until resolved. Mark outdated entries as superseded or expired. Keep a historical decision findable, with a pointer to the one in force.
- Update only material changes after the interaction. Link decisions to existing evidence. Match imported sessions by stable external ID when available, or by date/time, sport, source, and other identifying fields. If a match is ambiguous, confirm before merging. A retry updates the same item. Re-read the current revision before overwriting and reconcile concurrent edits or report the conflict. Keep actuals separate from plans.
- If persistence is inaccessible, proceed from known facts, state the gap when it matters, and offer a succinct recap with current strategy, block, recent evidence, latest decision and open follow-up. Avoid claiming continuity across workspaces that cannot access the record.

## Keep state useful over time

- **Active state** holds the current season, block, week, material recent observations, live restrictions, active decisions, and pending follow-ups. Keep anything needed to make or revisit a current decision within easy reach.
- **Durable knowledge** holds established preferences, constraints, and athlete findings with evidence, scope, and last confirmation. Consolidate similar observations into a dated pattern summary, keeping important exceptions and uncertainty. Supersede a finding when evidence or context changes. Link the replacement to the earlier finding where useful.
- **Historical records** cover completed weeks, blocks, reviews, decisions, benchmarks, and resolved follow-ups. At block or season close, summarize the objective, actual delivery, outcomes, rationale and supporting evidence, uncertainties, and what carries forward. Keep stable references for decision-relevant evidence, including dated source summaries when raw data need not be retained.
- **Archived records** contain older or superseded detail with little current decision value. Keep the default single record and move material to an archive section, or split it into independently retrievable records in the same approved destination if size warrants it. Use a short index by period or stable ID when splitting. Load active and applicable durable state first. Retrieve targeted history for comparisons, contradictions, recurring issues, or explicit reviews.

Respect the athlete's data retention and deletion choices. Archiving changes what gets loaded. It does not remove personal data. Confirm where records were moved, preserve active links and restrictions, and avoid copying records to an unapproved destination. Remove data only within authorization and the host’s controls.
