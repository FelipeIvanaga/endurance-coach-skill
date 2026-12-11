# Endurance Coach

A Codex skill for triathlon training based on Joe Friel’s published methodology. It guides an initial coaching interview, builds swim, bike, and run plans, and adjusts the next week using workout feedback, recovery, and scheduling constraints. It also supports standalone running and cycling coaching.

## Use it

Clone this repository and open it as your Codex workspace. Start with:

> Use $endurance-coach to take me through the first coaching interview.

For a follow-up, share your recent completed sessions, how they felt, and what has changed in your schedule. You can opt in to coaching state across conversations using the host's existing memory or your coaching record. Local records live under `.endurance-coach/`, which this repository ignores. The default [coaching autonomy](references/autonomy.md) is Advisory. Reminders and changes in connected tools require host support and the appropriate approval.

The main instructions are in [SKILL.md](SKILL.md). The [references](references/) cover the training framework, planning, decisions, athlete learning, and coaching workflows. The [evaluation scenarios](evaluations/) exercise continuity and judgment using synthetic athlete histories.

This is an independent project based on Friel’s public writing. Arrange in-person support for hands-on technique assessment, swim supervision, and medical clearance.
