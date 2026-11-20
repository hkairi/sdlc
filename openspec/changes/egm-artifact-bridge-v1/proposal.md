## Why

Le workflow SDLC possède déjà un gate humain `spec_freeze` et une contestation de change avec
`spec-review`. EGM apporte une revue complémentaire par des relecteurs à contexte neuf. La première
intégration proposée fusionnait les agents et leurs permissions, ce qui rendait le dispatch et la
maintenance difficiles à vérifier. La V1 retient un raccord plus limité : les deux workflows restent
séparés et échangent leurs résultats par des rapports Markdown dans le change OpenSpec.

Cette proposition n’autorise pas l’implémentation avant acceptation humaine du change. La revue EGM
est facultative ; elle ne remplace pas `spec-review` et ne prend aucune décision de gate.

## What Changes

- Ajouter un gabarit `templates/docs/design.md` conforme au workflow SDLC, avec une section de plan
  détaillé reconnue par EGM lorsqu’un plan existe.
- Étendre la documentation de `spec-review` pour permettre à l’orchestrateur de fournir
  explicitement les rapports EGM comme références complémentaires et d’indiquer leur état de
  complétude.
- Documenter le parcours facultatif dans `docs/conception/workflow-sdlc.md`.
- Ajouter des tests documentaires pour la grille, le gabarit et les deux parcours (avec EGM et sans
  EGM).

## Capabilities

### New Capabilities

- `egm-review-bridge`: échange facultatif de rapports de revue EGM via les artefacts du change
  OpenSpec, sans fusionner les agents ni les grilles.

### Modified Capabilities

- `agent-handoff`: aucune modification.
- `sdlc-tracking`: aucune modification.

## Impact

- **Fichiers source prévus** : `templates/docs/design.md`,
  `.agents/skills/spec-review/SKILL.md`,
  `.agents/skills/spec-review/references/grille-contestation.md`,
  `docs/conception/workflow-sdlc.md`, `tests/e2e/test_e2e.py`.
- **Artefacts du change consommateur** : rapports EGM sous
  `openspec/changes/<id>/review/`. Ils ne sont pas des changements source du framework.
- **Hôtes** : le lancement EGM reste manuel dans le profil EGM natif ; aucun adaptateur ou agent
  OpenCode supplémentaire n’est créé.
- **Gates** : `spec-review` conserve ses neuf rubriques ; `spec_freeze` demeure une décision
  humaine.
- **Sécurité et confidentialité** : réutiliser les portes de consentement et restrictions du
  profil EGM installé. Ne transmettre aucun historique de conversation.
