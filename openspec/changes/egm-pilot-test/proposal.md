# Proposition — change de test du pilote EGM

> Change de test, non destiné à l'implémentation. Il sert de cible au pilote de la tâche 2.4 du
> change `egm-artifact-bridge-v1`.

## Pourquoi

Vérifier qu'une session EGM lancée hors du framework produit les rapports attendus pour le preset
`feature_spec`, que l'attestation `egm-run.md` peut être remplie sans donnée inventée, et que
l'état `complet` est atteignable.

## Ce qui change

- Un document de conception court, conforme au gabarit `templates/docs/design.md`.
- Un delta de spec minimal, pour que le change soit valide en `--strict`.
- Aucun code, aucune configuration, aucune dépendance.

## Impact

- Fichiers touchés : uniquement ce répertoire de change.
- Aucun impact sur le framework, la Console ou les adaptateurs.
