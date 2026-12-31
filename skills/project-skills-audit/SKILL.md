---
name: project-skills-audit
description: Audit a list of third-party skills/plugins for a project and distill your own lean skills instead of installing whole packages — a verdict per item with source, license and reason. Use when the user brings a list of skills to install.
---
# Project skills audit (Muse adaptation)

Adaptations shared for the Muse community. Adapted method, with no personal, channel or business data.

## Method
1. Extract the list from the source without engaging to obtain it (no commenting/following/paying).
2. Verify each item's official upstream and license; stars are not a criterion.
3. Verdict per item: **Adapted** (principles in your own lean skill, with
   attribution) or **Not installed** (reason). Installed in full: ideally 0.
4. Decline: hooks that run without approval, telemetry, parallel memory,
   auto-update, a proxy intercepting credentials, search in personal email/chat,
   context bloat that duplicates what the agent already does.
5. Result: a complete auditable table + your own Markdown skills, with no script,
   hook, MCP or new dependency without a specific order.

## Distilled example — 15 lean skills from a list of 30
| Own skill | Principle | Source (license) |
|---|---|---|
| diagnosing-bugs | reproduce before fixing | mattpocock/skills (MIT) |
| code-review | severity, focus on auth/payment/data | mattpocock/skills + addyosmani/agent-skills (MIT) |
| verification-before-completion | prove it is done before declaring it | obra/superpowers (MIT) |
| minimal-code-ponytail | minimum code, no new dependency | DietrichGebert/ponytail (MIT) |
| karpathy-guidelines | do not assume, do not inflate scope | multica-ai/andrej-karpathy-skills (MIT) |
| planning-large-features | verifiable slices, no ceremony | BMAD (MIT) + GSD (MIT) + agent-skills (MIT) |
| security-hardening | auth, payment, personal data, secrets | addyosmani/agent-skills (MIT) |
| context7-docs | docs for the installed version before coding an API | context7 (MIT MCP; proprietary backend) |
| ui-ux-checklist | UI/UX + accessibility per screen | nextlevelbuilder/ui-ux-pro-max-skill (MIT) |
| design-taste-public-pages | a public page with no AI look | Leonxlnx/taste-skill (MIT) |
| impeccable-ui-audit | UI audit P0–P3 | pbakaus/impeccable (Apache-2.0) |
| diagram-design | a diagram when it explains better than text | cathrynlavery/diagram-design (MIT) |
| humanizer | remove the AI look without inventing facts | blader/humanizer (MIT) |
| product-marketing | honest copy/SEO/pricing/launch | coreyhaines31/marketingskills (MIT) |
| direct-answers | direct, action first, no preamble | affaan-m/ECC ideas (MIT), i-have-adhd (MIT), caveman (Apache-2.0) |

Typical declines (13/30 in the example): parallel memory with hooks, a proxy with
telemetry, search in corporate/personal email, heavy generators outside the
repository's scope, AGPL in a closed product, duplication of the existing agent.
