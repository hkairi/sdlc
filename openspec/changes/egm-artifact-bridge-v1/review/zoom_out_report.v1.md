# Rapport Zoom Out — étape 5

- **Cible** : `openspec/changes/egm-artifact-bridge-v1/design.md` (71 lignes)
- **Preset** : `feature_spec` — `FeatureRange` = 1..71, `DetailedRange` = N/A
- **Standard** : `zoom-out-standard.md`
- **Relecteurs** : `egm-zoom-out`, `egm-inventive-catalyst` — sessions neuves
- **Statut** : complet — 2/2. Les deux relecteurs n'ont pas pu lire le dépôt source (external_directory) ; ils l'ont signalé, et leurs constats sur les fichiers du change restent valides.

---

## 1. Verdict

**2 bloquants, 7 majeurs, 4 mineurs.** Le pont par artefacts reste le bon transport : trois composants, aucun état dupliqué, `spec-review` et le gate humain conservés. Mais la conception n'est pas encore une **preuve** : elle ne dit ni ce qui est gelé, ni qui atteste la complétude, ni ce qu'un constat bloquant provoque.

## 2. Constats bloquants

### ZO-01 — Bloquant — Portée et contrat du gabarit absents ; renvoi à un « plan V1 » inexistant

**Sources** : zoom-out M3 ; inventive B1. **Portée** : `design.md` l.52-54 ; `tasks.md` l.5, 9, 13 ; `proposal.md` l.37-40.

`tasks.md` impose « le Target Scope du plan V1 » et « les assertions documentaires du plan V1 », alors
que `design.md` ne contient ni plan ni Target Scope. Le seul verrou de périmètre du change est donc
inapplicable. Le gabarit est décrit comme « six sections en français » sans être énuméré, et
`tasks.md` renvoie aux « consignes du design » (circulaire). Le seul exemple disponible — ce
`design.md` — a cinq titres, tous en anglais, et contredit la prescription.

**Correction** : ajouter au design un tableau `Target Scope` (cinq fichiers + le répertoire de sortie)
et l'énumération des six sections avec leur contenu obligatoire ; dire si le gabarit remplace ou étend
la structure OpenSpec.

### ZO-02 — Bloquant — Aucun lien entre la révision relue et la révision gelée

**Source** : inventive B2. **Portée** : `design.md` l.44-46 et 47-51 ; delta l.34-47.

`complet` ne dépend que du preset, de la présence des rapports et d'une confirmation d'interface.
Aucune empreinte ni date du `design.md` relu n'est exigée. Or EGM peut éditer la cible pendant la
revue (checkpoints « Resolve findings » / « I will update doc »). Un rapport peut donc être `complet`
sur une version antérieure à celle présentée au gate.

**Correction** : exiger dans `review.md` l'empreinte SHA-256 du `design.md` relu, revérifiée avant
`spec_freeze` ; statuer sur la remédiation EGM pendant le gel (autorisée avec re-revue, ou interdite).

## 3. Constats majeurs

| ID | Constat | Source |
|---|---|---|
| ZO-03 | Emplacement `review/` non arbitré : `reports/` et `docs/` concurrents ; archive, tableau de bord et confidentialité non analysés | inventive M1 |
| ZO-04 | Aucune section « alternatives écartées » ; `opencode run --agent egm` (CLI existant) ignoré ; objectif circulaire | inventive M2 |
| ZO-05 | `complet` s'appuie sur une preuve que `docs/opencode.md` déclare insuffisante ; aucun ensemble de preuves minimal | zoom-out M5 ; inventive M3 |
| ZO-06 | Le mapping « plan → `uninterrupted` » confond split et interactivité ; `interactive` et `implementation` exclus sans analyse | inventive M4 |
| ZO-07 | Pilote après `spec_freeze`, avec un critère d'acceptation qui ne peut pas échouer (« complet ou incomplet ») | inventive M5 ; zoom-out M6 |
| ZO-08 | Aucun effet prescrit pour un Blocker EGM avant le gate | inventive M6 |
| ZO-09 | Les chemins du gabarit sont écrits en dur, contre `workflow-sdlc.md` l.261 (`paths.templates`) | inventive M7 ; zoom-out N9 |

## 4. Constats mineurs

1. `review/egm-pilot.md` n'est pas un nom canonique ; préciser que la complétude porte sur une liste fermée.
2. La couture de capacité (`egm-review-bridge` vs `spec-review`) et les deux capacités « aucune modification » ne sont pas justifiées.
3. Les rôles aux checkpoints EGM (auteur vs responsable du gate) ne sont pas reliés.
4. L'exception du titre anglais n'est documentée que dans le design, pas dans le gabarit ni la skill.
5. L'acronyme EGM et le vocabulaire `preset`/`split`/`checkpoints`/`GoldfishContext` ne sont pas définis à la première occurrence.
6. Les objectifs mélangent le but du change et les contraintes de non-régression.

## 5. Points conformes à préserver

- Séparation des agents et échange par rapports Markdown : bon niveau d'altitude.
- Flux minimal : rapports → `review/` → références dans `review.md` → gate humain.
- Liste normative des rapports renvoyée au delta, pas recopiée.
- Non-goals disciplinés (pas de config, journal, schéma, Console, automatisation).
- `spec-review` et ses neuf rubriques conservées ; `spec_freeze` humain.

## 6. Synthèse

Les deux bloquants portent sur la même question : **qu'est-ce qui est opposable au gate ?** Une portée
de fichiers et un contrat de gabarit d'un côté, une empreinte de la révision relue de l'autre. Les
corriger ne demande aucune architecture nouvelle : un tableau de périmètre, six sections nommées, un
hash et une règle de remédiation.
