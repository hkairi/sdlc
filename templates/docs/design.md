# Design — {{nom-du-change}}

<!-- Gabarit du design d'un change OpenSpec. Copier dans
     openspec/changes/<id>/design.md et remplacer les {{placeholders}}.
     Six sections, en français avec accents. Le périmètre des fichiers est une
     sous-section de la conception, pas une section de plus. -->

## 1. Problème et contexte

<!-- Décrire le problème, l'existant et ce qui motive le change. Nommer les
     documents, composants ou workflows concernés. Ne pas proposer de solution ici. -->

{{problème-et-contexte}}

## 2. Objectifs et non-objectifs

### 2.1 Objectifs

<!-- Lister des objectifs vérifiables. Chacun doit pouvoir se rattacher à un
     scénario du delta de spec. -->

- {{objectif-1}}
- {{objectif-2}}

### 2.2 Non-objectifs

<!-- Lister ce que le change ne fait pas, pour borner la revue et l'implémentation. -->

- {{non-objectif-1}}
- {{non-objectif-2}}

## 3. Conception proposée

### 3.1 Périmètre des fichiers autorisés

<!-- Table fermée : tout fichier non listé exige un nouveau change. Distinguer
     les fichiers source, les fichiers de release et les sorties du change. -->

| Chemin | Action |
|---|---|
| {{chemin-1}} | {{create\|modify\|delete}} |
| {{chemin-2}} | {{create\|modify\|delete}} |

{{sorties-autorisées}}

### 3.2 Description

<!-- Décrire la solution retenue : flux, responsabilités, structure des données,
     ordre des opérations. Rester au niveau du quoi et du pourquoi. -->

{{description}}

### 3.3 Termes

<!-- Définir les termes ambigus ou propres au change, en une ligne chacun. -->

| Terme | Définition |
|---|---|
| {{terme-1}} | {{définition-1}} |

## 4. Interfaces et exigences

<!-- Lister les contrats observables : entrées, sorties, formats, états, messages
     d'erreur. Renvoyer aux exigences et documents de référence (AGENTS.md,
     exigences non fonctionnelles, ADR, workflow). -->

- {{interface-1}}
- {{exigence-1}}

## 5. Alternatives considérées

<!-- Pour chaque alternative sérieuse : l'option, la raison de l'écarter et, le
     cas échéant, sa contrepartie acceptée. -->

1. **{{alternative-1}}** — {{raison-du-rejet}}.
2. **{{alternative-2}}** — {{raison-du-rejet}}.

## 6. Risques, limites et questions ouvertes

- {{risque-1}} — {{limite-ou-mitigation}}.
- Question ouverte : {{question-1}}.

<!-- Plan d'implémentation : si le design comporte un plan détaillé, ajouter à la
     fin une section de niveau 2 intitulée « Detailed Implementation Plan ». C'est
     le seul titre de section en anglais autorisé (§ 2 principe 9 de
     workflow-sdlc.md). Sinon, ne pas l'ajouter : le design reste à six sections. -->
