# Design — change de test du pilote EGM

## 1. Problème et contexte

Le pont d'artefacts EGM doit être éprouvé sur un change réel, non gelé, avant d'être considéré
comme livré. Ce change fournit une cible courte et sans enjeu : une conception de trois sections
utiles, un delta minimal, aucune implémentation.

## 2. Objectifs et non-objectifs

### 2.1 Objectifs

- Produire une cible `design.md` lisible en une session EGM `feature_spec`.
- Permettre de constater la présence des quatre rapports attendus.
- Permettre de remplir `egm-run.md` avec des empreintes recalculables.

### 2.2 Non-objectifs

- Modifier le framework, la Console ou les adaptateurs.
- Servir de base à une implémentation.
- Tester le preset `uninterrupted`.

## 3. Conception proposée

### 3.1 Périmètre des fichiers autorisés

| Chemin | Action |
|---|---|
| `openspec/changes/egm-pilot-test/proposal.md` | create |
| `openspec/changes/egm-pilot-test/design.md` | create |
| `openspec/changes/egm-pilot-test/specs/egm-pilot-test/spec.md` | create |
| `openspec/changes/egm-pilot-test/tasks.md` | create |
| `openspec/changes/egm-pilot-test/review/r1/` | create |

### 3.2 Description

Le change ne contient que de la documentation. La conception décrit une capacité fictive
« journal de pilote » : un fichier `review/r1/egm-pilot.md` qui consigne le preset, la durée, le
coût et les empreintes avant et après la session.

### 3.3 Termes

| Terme | Définition |
|---|---|
| Pilote | Une exécution EGM complète sur ce change, avec attestation. |
| État | `complet`, `incomplet` ou `non exécuté`. |

## 4. Interfaces et exigences

- `review/r1/egm-run.md` : attestation écrite par la personne qui lance la session.
- `review/r1/egm-pilot.md` : résultat du pilote, empreintes avant et après.
- Aucune interface réseau, aucun schéma de données.

## 5. Alternatives considérées

1. **Piloter sur `egm-artifact-bridge-v1`** — écarté : le change est gelé, le pilote exige un
   change non gelé.
2. **Piloter sur un change existant du dépôt** — écarté : la cible doit rester sans enjeu et
   supprimable.

## 6. Risques, limites et questions ouvertes

- Un rapport manquant rend le pilote `incomplet` ; le raccordement serait alors abandonné.
- Question ouverte : l'hôte candidat écrit-il les rapports dans le répertoire demandé sans
  toucher au document cible ?
