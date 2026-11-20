## ADDED Requirements

### Requirement: Revue EGM facultative et séparée

Le workflow SDLC SHALL permettre à l’auteur d’un change OpenSpec de demander, ou de ne pas demander,
une revue EGM. Quand elle est demandée, elle MUST être lancée séparément dans l’agent primaire EGM
et sa configuration native. Le SDLC MUST NOT fusionner ses permissions ou ses règles de dispatch
avec l’agent EGM dans cette V1.

#### Scenario: L’auteur demande une revue EGM

- **WHEN** l’auteur fournit un `design.md` et choisit explicitement la revue EGM
- **THEN** les rapports EGM SHALL être écrits dans
  `openspec/changes/<id>/review/` avec leurs noms canoniques
- **AND** `spec-review` SHALL recevoir les chemins des rapports et le preset choisi
- **AND** le gate `spec_freeze` SHALL rester une décision du responsable humain

#### Scenario: L’auteur ne demande pas de revue EGM

- **WHEN** aucune revue EGM n’est demandée
- **THEN** le dossier `review/` et la section complémentaire EGM de `review.md` MUST NOT être
  requis
- **AND** le parcours actuel de `spec-review` SHALL rester inchangé

### Requirement: Rapports attendus selon le preset

Le parcours SHALL définir les rapports canoniques attendus pour chaque preset pris en charge.
Pour `uninterrupted`, les rapports attendus SHALL être `zoom_out_report.md`,
`comprehension_report.md`, `critic_report.md`, `intermediate_zoom_out_report.md`,
`implementation_readiness_report.md` et `consolidated_review_report.md`. Pour `feature_spec`, les
rapports attendus SHALL être `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md` et
`intermediate_zoom_out_report.md`.

#### Scenario: Revue EGM complète

- **WHEN** le preset est connu, tous les rapports attendus existent et ne sont pas vides, contiennent
  un titre Markdown ou une ligne de libellé en gras, et la personne qui a lancé la session EGM confirme la fin des relecteurs requis
  et consigne ces faits dans `review/<run>/egm-run.md`
- **THEN** l’état EGM inscrit dans `review.md` SHALL être `complet`
- **AND** les lectures du `GoldfishContext` sont consignées `non mesuré` et ne conditionnent pas
  cet état

#### Scenario: Rapport absent ou invalide

- **WHEN** un rapport attendu manque, est vide, ne contient ni titre Markdown ni ligne de libellé en
  gras (`**…**`), ou l’orchestrateur ne peut confirmer la fin d’un relecteur requis
- **THEN** l’état EGM inscrit dans `review.md` SHALL être `incomplet`
- **AND** le chemin et le motif SHALL être indiqués
- **AND** cette situation MUST NOT être interprétée comme « aucun constat »

### Requirement: Grille SDLC conservée

La revue EGM SHALL compléter, et ne SHALL NOT remplacer, la grille `spec-review`. `spec-review`
MUST continuer à examiner ses neuf rubriques et produire son verdict SDLC sans copier ni requalifier
automatiquement les constats EGM.

#### Scenario: Références EGM jointes à la revue SDLC

- **WHEN** `spec-review` reçoit l’état et les chemins des rapports EGM
- **THEN** `review.md` SHALL conserver ses neuf rubriques et ajouter les références complémentaires
  EGM après celles-ci et avant le verdict
- **AND** le preset, l’état, les rapports attendus/présents et les rapports manquants ou invalides
  SHALL être indiqués
- **AND** le verdict `spec-review` MUST NOT être déduit du verdict EGM

#### Scenario: EGM non exécuté

- **WHEN** l’auteur ne demande pas EGM
- **THEN** la section complémentaire EGM MUST NOT apparaître dans `review.md`
- **AND** le verdict et les neuf rubriques de `spec-review` SHALL rester inchangés

### Requirement: Gabarit de design du change

`templates/docs/design.md` SHALL définir six sections en français : « Problème et contexte »,
« Objectifs et non-objectifs », « Conception proposée », « Interfaces et exigences », « Alternatives
considérées », « Risques, limites et questions ouvertes ». Le périmètre des fichiers SHALL être une
sous-section de « Conception proposée », jamais une septième section. La section
`## Detailed Implementation Plan` SHALL être présente uniquement si le design comporte un plan
d’implémentation. `spec-review` SHALL référencer le gabarit via `paths.templates`.

#### Scenario: Gabarit avec plan d’implémentation

- **WHEN** un design comporte un plan d’implémentation
- **THEN** le gabarit contient les six sections françaises
- **AND** la section `## Detailed Implementation Plan` est présente
- **AND** aucun titre de section supplémentaire n’est ajouté au même niveau

#### Scenario: Gabarit sans plan d’implémentation

- **WHEN** un design ne comporte pas de plan d’implémentation
- **THEN** le gabarit contient les six sections françaises
- **AND** la section `## Detailed Implementation Plan` est absente

#### Scenario: Titre de plan non canonique

- **WHEN** un design utilise `## Implementation Plan`, `## Work Breakdown` ou `## Implementation Steps`
- **THEN** le titre est reconnu comme indice de split par le pré-contrôle
- **AND** l’absence du titre canonique est signalée à l’auteur

### Requirement: Parcours documenté

`docs/conception/workflow-sdlc.md` SHALL documenter à l’étape 3 : l’invocation EGM native séparée,
le message ordinaire, le consentement aux appels de modèle, la complétude et le gate humain. Il
SHALL inscrire l’exception au titre anglais en §2 principe 9 et le renvoi `paths.templates` en
§13.3.

#### Scenario: Un lecteur trouve l’exception et le renvoi

- **WHEN** un lecteur consulte `workflow-sdlc.md` §2 et §13.3
- **THEN** il trouve l’exception limitée à `## Detailed Implementation Plan`
- **AND** il trouve l’obligation de référencer le gabarit via `paths.templates`

### Requirement: Traçabilité de la révision relue

`review/<run>/egm-run.md` SHALL consigner le sha256 de la cible, de chaque fichier de la liste fournie du `GoldfishContext` et de chaque rapport. `review.md` SHALL renvoyer à l’attestation du run de rang le plus élevé ; cette attestation fait foi pour les empreintes. La fraîcheur SHALL être vérifiée par égalité de sha256, sans comparaison de dates : un fichier recopié sans changement de contenu reste frais. Avant
`spec_freeze`, l’orchestrateur MUST recalculer cette empreinte. Si elle diffère, l’état EGM SHALL
repasser à `incomplet` jusqu’à une nouvelle revue.

#### Scenario: Le document change après la revue

- **WHEN** l’empreinte du `design.md` recalculée avant `spec_freeze` diffère de celle consignée
- **THEN** l’état EGM est `incomplet`
- **AND** une nouvelle exécution (`r2`) est requise avant de considérer la revue EGM complète

#### Scenario: Un Blocker EGM avant le gate

- **WHEN** un rapport EGM contient un constat bloquant
- **THEN** `review.md` SHALL le citer comme corrigé ou comme compromis accepté, daté et attribué au
  responsable du gate, avant `spec_freeze`

### Requirement: Paramètre unique et attestation de session

La revue SHALL porter sur `design.md`. Le preset SHALL être fixé par `Step`. La détection d’un titre de split est un diagnostic : en cas de
désaccord avec `Step`, l’orchestrateur s’arrête avant l’invocation et l’utilisateur tranche. La
personne qui lance la session EGM SHALL écrire `review/<run>/egm-run.md` avant de rendre la main,
avec preset, cible, sha256 de la cible, de chaque fichier de la liste fournie du `GoldfishContext` et
de chaque rapport, horodatage de session et relecteurs terminés ; les lectures sont consignées
`non mesuré` et les liens ajoutés automatiquement ne sont pas attestés.

#### Scenario: Lien de contexte ajouté automatiquement

- **WHEN** `egm-review` ajoute un lien interne au `GoldfishContext`
- **THEN** ce lien n’est ni attesté ni haché
- **AND** il est consigné `non mesuré` et ne conditionne pas `complet`

#### Scenario: Contexte vide

- **WHEN** la liste fournie du `GoldfishContext` est vide
- **THEN** l’orchestrateur n’envoie pas l’invocation et l’état EGM est `incomplet`
- **AND** aucun rapport n’est produit

#### Scenario: Lectures

- **WHEN** une session EGM s’est terminée
- **THEN** les lectures du `GoldfishContext` sont consignées comme `non mesuré` dans `egm-run.md`
- **AND** elles ne conditionnent pas l’état `complet`

#### Scenario: `Step` contredit le titre du document

- **WHEN** `Step` vaut `feature_spec` et le document contient un titre de split reconnu
- **THEN** l’orchestrateur s’arrête avant l’invocation et demande à l’utilisateur de trancher
- **AND** aucun preset n’est déduit en silence

### Requirement: Préconditions d’invocation

Avant l’invocation, l’orchestrateur SHALL vérifier : `Step` vaut `uninterrupted` ou `feature_spec` ;
la liste fournie du `GoldfishContext` contient au moins une entrée, sous le change ou sous `docs/`,
sans `.env*`, `*.pem`, `*.key` ni `secrets/` ; le fournisseur extrait de `provider(model_id)`
appartient à `providers_allowed` ; `confidentiality` ne vaut pas `restreint` ; l’utilisateur a
autorisé explicitement les appels de modèle. Un échec SHALL empêcher l’invocation et laisser l’état
EGM `incomplet`, avec le motif consigné.

#### Scenario: `Step` absent ou inconnu

- **WHEN** `Step` est absent ou ne vaut pas `uninterrupted` ou `feature_spec`
- **THEN** l’orchestrateur n’envoie pas l’invocation
- **AND** l’état EGM est `incomplet` avec le motif

#### Scenario: Chemin interdit dans le contexte

- **WHEN** une entrée de la liste fournie correspond à `.env*`, `*.pem`, `*.key` ou `secrets/`
- **THEN** l’invocation est refusée
- **AND** l’état EGM est `incomplet` avec le chemin et le motif

#### Scenario: Fournisseur hors liste, mode restreint ou consentement absent

- **WHEN** `provider(model_id)` n’appartient pas à `providers_allowed`, ou `confidentiality` vaut
  `restreint`, ou l’utilisateur n’a pas autorisé les appels de modèle
- **THEN** l’invocation est refusée
- **AND** l’état EGM est `incomplet` avec le motif

### Requirement: Traitement des constats bloquants

Avant `spec_freeze`, `review.md` SHALL porter, pour chaque constat de **tous les runs conservés**
dont une ligne contient à la fois `Severity` et `Blocker`, ou la mention `🔴 Blocker`, le rapport
d’origine, le run, l’identifiant, le traitement (`corrigé` ou `compromis accepté`), la date et
l’acceptation du responsable du gate. Un Blocker signalé en `r1` et non réémis en `r2` SHALL rester
dans le registre. Le gate MUST NOT être prononcé si un Blocker n’a pas de ligne complète. Le
responsable du gate SHALL confirmer lui-même cette liste.

#### Scenario: Blocker sans traitement

- **WHEN** un rapport contient un constat dont la sévérité vaut `Blocker` et que `review.md` ne porte
  pas de ligne complète pour ce constat
- **THEN** le gate `spec_freeze` ne peut pas être prononcé
- **AND** l’état EGM est `incomplet`

#### Scenario: Blocker corrigé

- **WHEN** un Blocker est corrigé dans une nouvelle version du document
- **THEN** une re-revue est requise avant de considérer la revue EGM complète
- **AND** `review.md` porte la ligne correspondante, datée et acceptée par le responsable du gate
