# B2B vs B2C — quand le droit de la consommation s'applique

> Source : C. conso **art. L221-3** (LEGIARTI000032226882) ; **art. liminaire** (définitions
> consommateur / professionnel / non-professionnel) ; loi Hamon n°2014-344.

## Principe
Le droit de la consommation (information précontractuelle renforcée, **droit de rétractation 14 jours**,
clauses abusives, médiation) protège le **consommateur** (personne physique agissant à des fins non
professionnelles). **Entre deux professionnels, il ne s'applique pas** — sauf exceptions ci-dessous.

## L'exception L221-3 (petit professionnel)
Certaines règles des contrats **hors établissement** (et, par extension discutée, à distance) bénéficient
à un professionnel-acheteur si **les deux conditions cumulatives** sont réunies :
1. l'**objet du contrat n'entre pas dans le champ de l'activité principale** du professionnel sollicité ;
2. il emploie **≤ 5 salariés**.

→ Concrètement, une micro-entreprise qui achète un service hors de son cœur de métier peut, dans ce
cas précis, invoquer l'information précontractuelle et la rétractation comme un consommateur.
`[interprétation — l'application aux contrats purement à distance (vs hors établissement) est débattue ;
à confirmer par un juriste]`.

## Conséquences pratiques pour les templates
| Cible | CGV | Rétractation | Médiation conso | Mentions précontractuelles renforcées |
|---|---|---|---|---|
| **B2C** (consommateurs) | obligatoires, régime conso complet | **14 j** (+ bouton L221-21) sauf exceptions L221-28 | **obligatoire** | oui |
| **B2B pur** (pro ↔ pro) | CGV régies par le Code de commerce (L441-1) ; pas de droit conso | **non** (sauf L221-3) | non | non (régime B2B) |
| **B2B « petit pro » (L221-3)** | prudence : appliquer les protections conso pertinentes | possible (L221-3) | selon le cas | oui |

## Recommandation de packaging
- Site **B2C** : utiliser tous les templates tels quels.
- Site **mixte B2C + B2B** (cas SaaS courant) : CGV B2C complètes + une **clause B2B** précisant que,
  pour un acheteur professionnel agissant dans le cadre de son activité, le droit de rétractation et les
  dispositions conso ne s'appliquent pas (hors L221-3). Le template `cgv.md` contient un emplacement
  `{{CLAUSE_B2B}}` pour cela.
- Site **B2B pur** : basculer vers des CGV Code de commerce (hors périmètre de ce template conso) —
  signaler au client que ce skill cible le B2C/mixte ; les CGV B2B pures relèvent d'un autre régime.
