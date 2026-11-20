# Pilote EGM — résultat

| Champ | Valeur |
|---|---|
| Change cible | `egm-pilot-test` |
| Run | `r1` |
| Preset | `feature_spec` |
| Date | 2026-11-19 |
| État | **complet** |

## Objectif

Constater qu'une revue EGM du preset `feature_spec` produit les quatre rapports attendus, que
l'attestation peut être remplie sans donnée inventée, et que l'état `complet` est atteignable.

## Déroulé

1. Change de test créé et validé : `proposal.md`, `design.md` à six sections, delta minimal,
   `tasks.md`.
2. Cible et quatre sources copiées dans `aiapps/egm-pilot-test/`, empreintes comparées aux
   originaux avant la session.
3. Stages 5 à 8 exécutés dans l'ordre, chaque rapport écrit avant le stage suivant.
4. Stage 5 : `egm-zoom-out` et `egm-inventive-catalyst` en parallèle.
5. Stage 6 : `egm-comprehension`, sans standard.
6. Stage 7 : `egm-design`, `egm-structural`, `egm-style`, standard `feature-spec-standard`.
7. Stage 8 : `egm-zoom-out`, avec les trois rapports antérieurs.
8. Empreintes recalculées et consignées dans `egm-run.md`.

## Résultat

| Rapport | Présent | Non vide | Titre ou libellé | Constats |
|---|---|---|---|---|
| `zoom_out_report.md` | oui | oui | oui (`#`) | 2 bloquants, 6 majeurs, 4 mineurs |
| `comprehension_report.md` | oui | oui | oui (`#` + libellés) | 2 bloquants, 7 majeurs, 4 mineurs |
| `critic_report.md` | oui | oui | oui (`#`) | 3 bloquants, 8 majeurs, 5 mineurs |
| `intermediate_zoom_out_report.md` | oui | oui | oui (`#`) | 3 bloquants, 6 majeurs |

Total : 10 constats bloquants distincts, tous consignés dans `review.md` avec le statut `ouvert`.

## Écarts constatés

1. **Lectures hors répertoire refusées.** Les relecteurs ne peuvent pas lire hors du répertoire de
   travail de la session. Deux sessions du stage 5 se sont terminées sans lecture ; elles ont été
   écartées et rejouées sur une copie. C'est une contrainte d'exploitation, pas un défaut du pont :
   la session EGM doit être lancée depuis le projet qui contient le change.
2. **Paliers non présentés.** Les checkpoints des stages 5 à 7 n'ont pas été ouverts, le pilote
   ayant été lancé en une passe. Le palier terminal est présenté après coup.
3. **Divergence design / spec sur la condition 5.** Le scénario normatif déclare `complet` sur les
   seuls rapports et relecteurs ; le design ajoute « aucun Blocker sans ligne complète ». La cible
   de test produit des bloquants non corrigés : état `complet` selon la spec, `incomplet` selon le
   design. Le pilote a tranché pour la spec, qui est normative.

## Ce que le pilote prouve

- Les quatre rapports du preset sont produits, nommés et non vides, sans intervention sur la cible.
- L'attestation peut être remplie avec des empreintes recalculables.
- L'état `complet` est atteignable sur une cible réelle.

## Ce que le pilote ne prouve pas

- Qu'une session OpenCode **séparée**, lancée avec `OPENCODE_CONFIG` sur le bundle EGM et l'agent
  `egm`, produit les mêmes fichiers. Les relecteurs ont été dispatchés par l'agent primaire de la
  session courante ; le lancement natif reste à vérifier.
- Le respect du répertoire d'artefacts par l'hôte, puisque la cible était une copie.
- Le traitement des Blockers : aucun n'a été corrigé ni accepté.

## Recommandation

Le raccordement produit ses artefacts. Il reste à rejouer le pilote dans une session native `egm`
lancée depuis le projet, pour couvrir les deux points non prouvés. Les constats du change de test
ne doivent pas être corrigés : cette cible est volontairement imparfaite et sera supprimée.
