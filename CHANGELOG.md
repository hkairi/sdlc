# Journal des modifications

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/). Les versions suivent
`VERSION` à la racine du framework.

## Non publié

### Ajouté

- Gabarit de design `templates/docs/design.md` : six sections en français, périmètre des fichiers en
  sous-section de la conception, section `Detailed Implementation Plan` conditionnelle.
- Revue EGM facultative à l'étape 3 : pont d'artefacts par rapports Markdown dans
  `openspec/changes/<id>/review/<run>/`, attestation `egm-run.md`, états `complet`, `incomplet` et
  `non exécuté`, contrôle de fraîcheur par sha256, registre des Blockers sur tous les runs.
- Bloc « Références complémentaires EGM » dans la grille de contestation, avant le verdict.

### Modifié

- `spec-review` : entrées EGM, préconditions d'invocation, rapports attendus par preset, complétude
  et fraîcheur ; la skill rend l'avis et l'orchestrateur écrit `review.md`.
- `workflow-sdlc.md` : § 5 ligne 3 et nouvelle § 5.1 (revue EGM facultative) ; exception de titre
  anglais en § 2 principe 9 ; renvoi `paths.templates` en § 13.3.

### Note de version

`VERSION` reste à `0.1.0` pour ce lot. L'incrémentation touche
`tests/install/test_sdlc_install.py`, hors du périmètre du change `egm-artifact-bridge-v1` ; elle
relève du lot de release.
