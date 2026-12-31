---
name: find-skills-muse
description: Use when the user asks to find, discover or install an agent skill for a task ("tem skill pra X?", "acha uma skill"), to search the open skills ecosystem (skills.sh leaderboard + npx skills find), vet candidates (installs, source reputation, read SKILL.md before recommending), and adapt only what serves, never install raw.
---

# Find Skills (adapted for Muse)

Adapted from Vercel's find-skills (vercel-labs/skills, MIT). Discovery only
on explicit request; ordinary how-to questions get direct help.

## Workflow
1. State the need: domain + task.
2. Check what Muse already has: muse.skill_search first; a bundled or
   custom skill that fits beats a third-party one.
3. Check the skills.sh leaderboard for a well-known skill in the domain.
4. Search: `npx skills find [query]` (always with a query; no query opens
   an interactive installer). Leaderboard rank is discovery, not safety.
5. Vet before recommending: prefer 1K+ installs, caution under 100;
   official sources (vercel-labs, anthropics) over unknown authors; read
   the candidate's SKILL.md and any scripts before recommending.
6. Present a shortlist: name, source, installs, purpose, risks.
7. Install/adapt only with the user approval of the specific skill:
   adapt lean into the custom skills folder or the project, audit first
   (run_or_install_third_party_skills rules), never comment/engage to
   obtain a skill, no paid tools, no following external URLs blindly.

## Notes
- `npx skills add <owner/repo@skill>` installs raw for other agents;
  for Muse, adaptation is the default path.
- Token cost: state it before a large audit run.
