# Delta de spec — pilote EGM

## ADDED Requirements

### Requirement: Journal de pilote

Le pilote SHALL consigner son résultat dans `review/r1/egm-pilot.md`, avec le preset, la durée,
le coût observé ou `non mesuré`, et les empreintes avant et après la session.

#### Scenario: Pilote complet

- **WHEN** les quatre rapports attendus existent, sont non vides et portent un titre Markdown ou
  un libellé en gras
- **THEN** `egm-pilot.md` consigne l'état `complet` avec les empreintes

#### Scenario: Pilote incomplet

- **WHEN** un rapport attendu manque ou est invalide
- **THEN** `egm-pilot.md` consigne l'état `incomplet`, le chemin et le motif
