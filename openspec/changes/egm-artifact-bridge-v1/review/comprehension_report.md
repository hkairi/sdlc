# Rapport de compréhension — étape 6 (re-audit)

- **Cible** : `openspec/changes/egm-artifact-bridge-v1/design.md` (145 lignes)
- **Preset** : `feature_spec`
- **Relecteur** : `egm-comprehension`
- **Statut** : complet — re-audit unique consommée.

## Paraphrase

Le change ajoute une revue EGM facultative dans une session séparée. `Step` fixe le preset,
`TargetFile` la cible, `GoldfishContext` les sources. Les rapports vont dans `review/<run>/` ;
`review.md` porte l'avis SDLC, l'état EGM, l'empreinte et le registre des Blockers. `egm-run.md`
atteste la session. `spec-review` garde ses neuf rubriques ; le gate reste humain.

## Lacunes résolues

EGM, OpenSpec, preset, split, `Step`, `TargetFile`, `GoldfishContext`, `review.md`/`review/`, pilote :
définis. Liste des rapports présente. Le raisonnement du contexte est reconstituable.

## Lacunes restantes

1. « la table ci-dessus » ne désigne aucune table de relecteurs ; les huit noms ne sont pas cités.
2. Les lectures requises ne sont pas observables avec l'interface définie ; la définition est
   circulaire.
3. Les neuf rubriques SDLC ne sont pas énumérées.
4. Le vocabulaire OpenCode (`opencode.json`, `OPENCODE_CONFIG`, session native, premier plan) n'est
   pas défini, et le « donc » du contexte repose sur une règle d'hôte non référencée.

## Mineures

`egm-pilot.md` non défini ; « V1 » sans antécédent ; « le delta » sans chemin ; syntaxe obligatoire
vs convention ; `egm-review`/`spec-review` non définis ; date ambiguë ; contenu de `review.md` à
recomposer ; « canoniques » non défini.

## Suite

Plafond atteint. Les majeurs sont reportés à l'étape 7 et à la résolution.
