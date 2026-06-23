---
name: legal-compliance-fr-eu
description: Use when a French or EU website, SaaS, e-commerce or mobile app (B2C or B2B) needs its legally-required legal documents — mentions légales, CGV, CGU, politique de confidentialité RGPD, cookie/consent banner, droit de rétractation — or when auditing a site's legal compliance for France and the EU. Triggers include "mentions légales", "CGV", "RGPD/GDPR", "politique de confidentialité", "cookies CNIL", "droit de rétractation", "conformité légale", "page légale manquante", payments/subscriptions on a French site, or a Merchant-of-Record (Lemon Squeezy, Paddle) setup.
license: MIT
---

# Conformité légale France / UE — générateur de documents sourcés

## Overview
Generate (or audit) the legal documents a French/EU site must publish, from **official sources only**
(Légifrance, CNIL, service-public.fr, economie.gouv.fr). Every legal requirement is anchored to its
text (URL + article). Output = parameterized, ready-to-fill templates — **not** legal advice.

> **Iron rule of this skill:** never assert a legal obligation from memory. Each requirement cites an
> official source, or it is labelled `[interprétation — à confirmer]`. Final docs must be **validated
> by a qualified lawyer before going live** (the law evolves — e.g. the online-withdrawal button became
> mandatory on **19 June 2026**, art. L221-21).

## When to use
- A French/EU site/SaaS/e-commerce is missing or has incomplete: **mentions légales, CGV, CGU,
  politique de confidentialité (RGPD), bandeau cookies, clause/formulaire de rétractation**.
- The site **sells** (subscriptions, one-off) — especially via a **Merchant of Record** (Lemon Squeezy,
  Paddle, Gumroad): the seller-vs-editor obligation split must be handled (see `references/merchant-of-record.md`).
- You need a **compliance audit** of an existing French site → use `checklist.md`.
- Target is **B2B** (not only B2C) → consumer protections usually do NOT apply between professionals,
  except the narrow L221-3 case → see `references/b2b-vs-b2c.md`.

Not for: contract review/redlining/NDA (use a contract-analysis skill); non-FR/EU jurisdictions;
binding legal advice (this produces sourced drafts a lawyer validates).

## Workflow
1. **Scope.** Determine: B2C / B2B / both? Sells anything? Merchant-of-Record used? Data processors
   (auth, analytics, error tracking, payment)? Hosting providers? Editor = individual or company?
2. **Read the requirements** for each needed document in `references/requirements.md` (the legally
   mandatory elements + their source). For payments, read `references/merchant-of-record.md`. For B2B,
   read `references/b2b-vs-b2c.md`.
3. **Fill a template** from `templates/` — replace every `{{PLACEHOLDER}}`. Keep the source header block.
   Provide the EN version (`privacy-policy.md`, `terms.md`) if the site is bilingual.
4. **Run `checklist.md`** to confirm nothing required is missing and to list what only the owner can
   provide (identity/SIRET, médiateur, Merchant-of-Record checkout config).
5. **Hand off with the lawyer-validation notice.** Surface every `[interprétation — à confirmer]` point.

## Documents & templates

| Need | Template | Primary source |
|---|---|---|
| Identification éditeur/hébergeur | `templates/mentions-legales.md` | LCEN art. 1-1 (loi SREN 2024-449) ; C. conso L111-1 |
| Conditions de **vente** (paiement, abo, rétractation) | `templates/cgv.md` (+ `terms.md` EN) | C. conso L111-1, L221-5/18/21/28, L612-1/616-1 |
| Conditions d'**utilisation** | `templates/cgu.md` | contractuel (pas d'obligation légale unique) |
| Vie privée / données | `templates/politique-confidentialite.md` (+ `privacy-policy.md` EN) | RGPD art. 13-14 ; CNIL |
| Cookies & traceurs | `templates/cookies-consentement.md` | art. 82 LIL ; lignes directrices CNIL |
| Renoncement + formulaire rétractation | `templates/clause-retractation.md` | C. conso L221-28 ; annexe R221-1 |

## References (load as needed)
- `references/requirements.md` — required elements per document, each cited to its source.
- `references/merchant-of-record.md` — Lemon Squeezy/Paddle: who carries which obligation (seller vs editor).
- `references/b2b-vs-b2c.md` — when consumer law applies between professionals (L221-3).
- `references/sources.md` — index of every official text used (Légifrance/CNIL/service-public).

## Common mistakes
- Asserting an obligation without a source → forbidden. Cite or label `[interprétation]`.
- Forgetting the **19/06/2026 online-withdrawal button** (L221-21) for any online seller.
- Claiming "aucune collecte de données" while running auth/analytics → false & non-RGPD; describe real
  processing + legal basis instead.
- Treating a Merchant-of-Record setup as if the editor is the seller (or vice-versa) without analysis.
- Letting a **professional** editor stay pseudonymous under LCEN art. 1-1 (II) (that exemption is for
  **non-professionals** only).
