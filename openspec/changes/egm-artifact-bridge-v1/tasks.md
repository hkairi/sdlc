# Tâches — egm-artifact-bridge-v1

## P1 — Gabarit et parcours

- [x] 1.1 Créer `templates/docs/design.md` avec les six sections et les consignes du design ; plan détaillé et titre EGM conditionnels.
- [x] 1.2 Mettre à jour `.agents/skills/spec-review/SKILL.md` pour accepter un preset et une liste explicite de chemins EGM ; préciser les états et le cas sans EGM.
- [x] 1.3 Mettre à jour `.agents/skills/spec-review/references/grille-contestation.md` : conserver les neuf rubriques, ajouter le bloc de références EGM prévu au design.
- [x] 1.4 Mettre à jour `docs/conception/workflow-sdlc.md` (étape 3) : invocation native séparée, message ordinaire, consentement modèle, sorties, complétude et gate humain.
- [x] 1.5 Relire les fichiers source et de release listés dans le périmètre du design ; aucun fichier supplémentaire ne peut être modifié sans nouveau change.
- [x] 1.6 Documenter dans `spec-review/SKILL.md` et la grille l’empreinte SHA-256 du `design.md` et de la liste fournie du `GoldfishContext`, la re-vérification avant `spec_freeze`, `review/<run>/egm-run.md` et la règle de remédiation.
- [x] 1.7 Documenter le registre des constats `Severity: Blocker` exigé par le gate et la confirmation par le responsable du gate.
- [x] 1.8 Inscrire l’exception au titre anglais dans `workflow-sdlc.md` §2 principe 9 et le renvoi `paths.templates` en §13.3.
- [ ] 1.9 Mettre à jour `VERSION`, `.sdlc/manifest.json` et `CHANGELOG.md` (créé s’il n’existe pas). `.sdlc/VERSION` étant recopié à l’installation, ne pas l’éditer à la main. Documenter `--upgrade` et le sort des fichiers modifiés.
  - Partiel : `CHANGELOG.md` créé. Incrément de `VERSION` différé : `tests/install/test_sdlc_install.py` affirme `0.1.0` en dur et sort du périmètre ; à traiter dans le lot de release.

## P2 — Tests et pilote

- [x] 2.1 Ajouter à `tests/e2e/test_e2e.py` une fixture ordonnée des neuf rubriques et les assertions documentaires du design, dont : un rapport de compréhension réel (libellés en gras, sans `#`) vaut `complet`, un fichier blanc vaut `incomplet`.
- [x] 2.2 Exécuter `python3 -m unittest discover -s tests/e2e`.
- [x] 2.3 Exécuter `scripts/ci.sh` et corriger tout échec dans le périmètre.
  - Résultat : `tests/e2e` 34 OK, `tests/install` 28 OK. `ci.sh` échoue sur `tests`, `coverage`, `deps` : tous hors périmètre. `test_traceability` cherche `openspec/changes/console-sdlc/tasks.md`, absent ; `pip-audit` signale CVE-2026-126360 dans `opentelemetry-api` 1.45.1.
- [x] 2.4 Sur un change de test non gelé, lancer le pilote EGM avec le candidat OpenCode autorisé ; consigner le résultat et les empreintes avant/après dans `review/r1/egm-pilot.md`.
  - Résultat : état `complet`, quatre rapports produits, fraîcheur vérifiée. Réserve : relecteurs dispatchés par l’agent primaire de la session courante, pas par une session native `egm` séparée ; cible relue sur copie faute d’accès hors répertoire de travail.
- [x] 2.5 Exécuter `openspec validate egm-artifact-bridge-v1 --strict` et vérifier `openspec archive` sur un change de test.
  - Vérifié sur une copie temporaire : `openspec archive egm-pilot-test --yes --skip-specs` conserve `review/r1/` et ses six fichiers. L’archive réelle n’a pas été créée dans le dépôt.

### Critères d’acceptation

| Lot | Critères |
|---|---|
| P1 | Gabarit conforme à la structure décidée ; neuf rubriques conservées ; parcours sans EGM inchangé. |
| P2 | Tests e2e et `scripts/ci.sh` verts ; pilote **complet** observé ; un pilote incomplet vaut échec et abandon du raccordement ; OpenSpec valide. |

Le gate `spec_freeze` a été prononcé par `hkairi` le 2026-11-19. Les tâches 2.4 et 2.5 restent à exécuter.
