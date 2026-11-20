# Rapport de critique — étape 7 (re-audit)

- **Cible** : `openspec/changes/egm-artifact-bridge-v1/design.md` (172 lignes au moment de la re-audit)
- **Preset** : `feature_spec`
- **Relecteurs** : `egm-design`, `egm-structural`, `egm-style`
- **Statut** : complet — re-audit unique consommée.

## 1. Verdict

**Aucun conflit d'architecture.** Les quatre bloquants de la première passe sont formellement traités :
complétude avec attestation, effet Blocker au gate, `Step` unique, section d'alternatives. La re-audit
relève trois incohérences résiduelles, toutes de contrat.

## 2. Bloquants résiduels (corrigés après la re-audit, non re-vérifiés)

| ID | Constat | Correction appliquée |
|---|---|---|
| R7-B1 | `egm-run.md` ne consigne pas les empreintes du `GoldfishContext`, alors que la fraîcheur prétend les comparer ; « précède l'empreinte » compare une date à un hash | Tableau `chemin \| sha256 \| date de capture` par fichier de contexte ; comparaison de dates, pas de hash |
| R7-B2 | `Step` seule source contredit la skill canonique (`Step` optionnel ; `feature_spec` ignore le split ; `uninterrupted` l'utilise pour les plages) | `Step` déclaré obligatoire ; split = plages pour `uninterrupted`, jamais sélection du preset ; arrêt si `Step` absent |
| R7-B3 | La machine à états Blocker diverge du delta : le design n'ajoute pas `incomplet` | Condition 5 de la complétude : un Blocker sans ligne complète ⇒ `incomplet` |

## 3. Majeurs résiduels (corrigés après la re-audit)

- Attestataire contradictoire design/delta → un seul : la personne qui a lancé la session ; le gate
  relit les Blockers.
- `review.md` sous-spécifié et branche sans EGM absente → champs énumérés, branche explicite.
- Rapports écrasés à chaque re-revue → `review/<run>/` (`r1`, `r2`…).
- Empreintes des rapports jamais vérifiées → recalcul avant le gate.
- Exception de titre ancrée en §7 → §2 principe 9 ; `paths.templates` en §13.3.
- `egm-pilot.md` hors périmètre → ajouté à `review/<run>/`.
- Provenance hôte/modèle absente → ajoutée à `egm-run.md`.
- Consentement modèle absent → décision ajoutée.
- Liens ajoutés automatiquement au contexte non hachés → « liste effective ».
- Cycle de vie OpenSpec en question ouverte → vérifié le 2026-11-18 (OpenSpec 0.18.0).

## 4. Mineurs

Titres du design non conformes au gabarit ; tableaux longs ; `max_review_iterations` par analogie ;
formats d'horodatage ; « ATX » non défini.

## 5. Limite

Les corrections ci-dessus ont été appliquées **après** la re-audit, sans troisième examen. Leur
conformité reste à vérifier à l'étape 8 et à l'exécution.
