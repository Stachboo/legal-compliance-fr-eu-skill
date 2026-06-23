# legal-compliance-fr-eu

**Agent Skill** to generate (or audit) the legally-required legal documents of a **French / EU** website,
SaaS, e-commerce or app — **B2C and B2B** — from **official sources only** (Légifrance, CNIL,
service-public.fr, economie.gouv.fr).

Compatible with Claude Code and any agent runtime that loads [Agent Skills](https://agentskills.io).

> ⚠️ **Not legal advice.** These are sourced, parameterized **drafts**. Every legal requirement is
> anchored to its text (URL + article); points marked `[interprétation — à confirmer]` are readings to
> validate. **Have the final documents reviewed by a qualified lawyer before publishing.** The law
> moves — e.g. the mandatory **online-withdrawal button** (C. conso art. L221-21) took effect **19 June 2026**.

## Why this exists
Existing AI "legal" skills are **contract-review / NDA / redline** tools (US-oriented or generic). **None**
generate French/EU **B2C compliance** documents (mentions légales, CGV, RGPD privacy policy, cookies,
rétractation) anchored on French law. This skill fills that gap — with a strict **"cite or label"** rule.

## What it produces
| Document | Template | EN version |
|---|---|---|
| Mentions légales | `templates/mentions-legales.md` | — |
| Mentions légales — éditeur **non professionnel** | `templates/mentions-legales-non-pro.md` | — |
| CGV (vente, abo, rétractation) | `templates/cgv.md` | `templates/terms.md` |
| CGU | `templates/cgu.md` | — |
| Politique de confidentialité (RGPD) | `templates/politique-confidentialite.md` | `templates/privacy-policy.md` |
| Politique de confidentialité — site **sans compte** (audience seule / formulaire) | `templates/politique-confidentialite-minimale.md` | — |
| Cookies & consentement | `templates/cookies-consentement.md` | — |
| Clause de renoncement + formulaire R221-1 | `templates/clause-retractation.md` | — |

All templates use `{{PLACEHOLDERS}}` and carry a per-file **source header**.

## Structure
```
SKILL.md                 # entry point: when to use + workflow
references/
  requirements.md        # required elements per document (cited)
  merchant-of-record.md  # Lemon Squeezy/Paddle: seller-vs-editor obligation split
  b2b-vs-b2c.md          # when consumer law applies between professionals (L221-3)
  sources.md             # index of every official text used
templates/               # the parameterized documents (incl. non-pro & minimal-privacy variants)
checklist.md             # reusable compliance audit
```

## How to use (Claude Code)
1. Place this folder in your skills directory (e.g. `~/.claude/skills/legal-compliance-fr-eu/`).
2. Ask: *"Génère les pages légales conformes FR/UE pour mon SaaS B2C qui vend via Lemon Squeezy."*
3. The agent reads `SKILL.md`, scopes the case, fills templates, runs `checklist.md`, and surfaces the
   lawyer-validation points.

## Sources
See `references/sources.md`. Primary: LCEN art. 1-1 (loi SREN 2024-449) · C. conso L111-1, L221-5/18/21/28, L221-3, L612-1/616-1,
R221-1 · RGPD art. 13-14 · CNIL (cookies, transparence) · service-public.fr.

## License
MIT. Sourced from public official texts. Contributions welcome (keep the "cite or label" rule).
