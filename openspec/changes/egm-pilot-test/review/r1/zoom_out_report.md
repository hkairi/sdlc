# Rapport Zoom-Out — `egm-pilot-test/design.md`

| Champ | Valeur |
|---|---|
| Preset | `feature_spec` |
| Stage | 5 — Initial Zoom Out |
| Cible | `openspec/changes/egm-pilot-test/design.md` |
| Portée | fichier entier, lignes 1 à 65 |
| Relecteurs | `egm-zoom-out`, `egm-inventive-catalyst` |
| Date | 2026-11-19 |

> **Note d'orchestrateur.** Les relecteurs ont lu une copie de travail
> (`/Users/hkairi/work/HMConsulting/aiapps/egm-pilot-test/`), identique octet pour octet aux
> originaux (sha256 vérifiés). La copie est aplatie : `spec.md` y est à la racine et `tasks.md`
> n'y a pas été copié. Le constat ZO-1 porte donc sur l'artefact de copie, pas sur le design.
> Il est conservé ci-dessous, non retenu dans la synthèse.

---

## egm-zoom-out

**Verdict :** le document est court, honnête, et son altitude est juste — aucune ligne de code,
aucun schéma, aucune abstraction spéculative. Il est structurellement conforme au gabarit à six
sections du pont. Mais deux défauts l'empêchent de tenir sa promesse de « cible sans enjeu » : son
périmètre de fichiers ne correspond pas au change réellement livré, et sa règle d'acceptation ne
peut pas échouer sur l'hypothèse qu'il prétend tester.

### ZO-1 — Le périmètre déclaré ne correspond pas au change livré

- **Severity**: Blocker
- **Affected Scope**: §3.1, l. 27-33
- **Simplicity Rationale**: le tableau déclare `openspec/changes/egm-pilot-test/{proposal,design}.md`,
  `specs/egm-pilot-test/spec.md`, `tasks.md` et `review/r1/`. Dans le matériau fourni, le
  répertoire est plat : `proposal.md`, `design.md`, `spec.md` à la racine, pas de `tasks.md`.
  Un design qui décrit un arbre inexistant rend le pilote inexécutable tel quel.
- **Correction concrète**: aligner le tableau sur la réalité ou corriger les chemins, et ajouter
  l'invariant « le change vit sous `openspec/changes/<id>/` ; le pont résout tous ses chemins
  depuis cette racine ».

### ZO-2 — La règle d'acceptation ne peut pas échouer sur le risque testé

- **Severity**: Blocker
- **Affected Scope**: §2.1 l. 15, §6 l. 64-65, et `spec.md` l. 10-19
- **Simplicity Rationale**: le seul risque identifié est « l'hôte écrit-il sans toucher au
  document cible ? ». Mais `complet` n'exige que l'existence des rapports et des empreintes ;
  aucune condition ne dit « l'empreinte de `design.md` après session égale celle d'avant ». Un
  hôte qui réécrit la cible et produit ses rapports donne `complet` : le pilote valide ce qu'il
  devait invalider.
- **Correction concrète**: ajouter un scénario « **WHEN** l'empreinte après session d'un fichier
  suivi diffère de l'empreinte avant **THEN** l'état vaut `incomplet`, avec le chemin et les deux
  empreintes ».

### ZO-3 — Deux définitions normatives du même artefact dans deux changes

- **Severity**: Major
- **Affected Scope**: §3.2 l. 37-39, `spec.md` l. 5-8
- **Simplicity Rationale**: `review/r1/egm-pilot.md` et ses champs sont déjà un livrable de
  `egm-artifact-bridge-v1`. Le delta en crée une seconde définition en `SHALL`, sans dire laquelle
  fait foi.
- **Correction concrète**: déclarer la capacité fictive non implémentable, renvoyer à la
  définition du pont, et préciser la sortie de cycle de vie du change.

### ZO-4 — Les quatre rapports attendus ne sont jamais nommés

- **Severity**: Major
- **Affected Scope**: §2.1 l. 14, `spec.md` l. 12
- **Simplicity Rationale**: l'objectif 2 et le scénario `complet` reposent sur un ensemble non
  défini. Un relecteur à contexte neuf doit aller le chercher ailleurs.
- **Correction concrète**: nommer `zoom_out_report.md`, `comprehension_report.md`,
  `critic_report.md`, `intermediate_zoom_out_report.md`.

### ZO-5 — `review.md` absent du périmètre et des interfaces

- **Severity**: Major
- **Affected Scope**: §3.1 l. 27-33, §4 l. 50-52
- **Simplicity Rationale**: la complétude du pont exige une ligne par Blocker dans `review.md` ;
  ce fichier n'apparaît ni au périmètre ni aux interfaces.
- **Correction concrète**: l'ajouter au tableau, ou écrire que ce change ne produit pas de
  `review.md`.

### ZO-6 — L'interface des empreintes est niée par la section qui la déclare

- **Severity**: Major
- **Affected Scope**: §4 l. 50-52, §2.1 l. 15
- **Simplicity Rationale**: l'objectif 3 exige des empreintes recalculables ; la section 4 affirme
  « aucun schéma de données ». Aucun algorithme, aucun périmètre, aucune règle de comparaison.
- **Correction concrète**: renvoyer au format de l'attestation du pont (sha256, cible + contexte +
  rapports), sans en définir un nouveau.

### ZO-7 — Deux artefacts d'attestation, un seul spécifié

- **Severity**: Major
- **Affected Scope**: §4 l. 50-51, §2.1 l. 15, `spec.md` (absence)
- **Simplicity Rationale**: `egm-run.md` et `egm-pilot.md` portent les mêmes champs sans relation
  déclarée ; le delta ne spécifie que le second.
- **Correction concrète**: fusionner, ou déclarer `egm-run.md` = preuve d'exécution et
  `egm-pilot.md` = verdict, le second référençant le premier.

### ZO-8 — `tasks.md` entre dans le périmètre sans justification

- **Severity**: Major
- **Affected Scope**: §3.1 l. 32 ; à comparer à `proposal.md` l. 12-16
- **Simplicity Rationale**: la proposition énumère un design et un delta ; le design ajoute un
  `tasks.md` sans explication.
- **Correction concrète**: retirer `tasks.md` du tableau, ou l'annoncer dans la proposition.

### ZO-9 — Objectif non mesurable

- **Severity**: Nit
- **Affected Scope**: §2.1 l. 13
- **Simplicity Rationale**: « lisible en une session EGM `feature_spec` » n'a pas de critère.
- **Correction concrète**: « tient en une page (≤ ~60 lignes) et couvre les six sections ».

### ZO-10 — Le glossaire omet les termes qui décident du succès

- **Severity**: Nit
- **Affected Scope**: §3.3 l. 43-46
- **Simplicity Rationale**: `preset`, « rapport attendu » et « empreinte » ne sont pas définis.
- **Correction concrète**: trois lignes, ou renvoi aux définitions du pont.

### ZO-11 — Alternatives : le choix le plus simple n'est pas examiné

- **Severity**: Nit
- **Affected Scope**: §5 l. 56-59
- **Simplicity Rationale**: aucune alternative sur la quantité de matière inventée (delta no-op).
- **Correction concrète**: une ligne sur l'option « delta no-op d'une ligne ».

### ZO-12 — Risques incomplets, propriétaire absent

- **Severity**: Nit
- **Affected Scope**: §6 l. 63-65
- **Simplicity Rationale**: coût de session et confusion fixture/change réel non traités ; aucune
  question ouverte n'a de responsable ni de date.
- **Correction concrète**: deux puces et « décision attendue par : <personne>, avant <date> ».

### Ce qui est solide

- Aucune abstraction, aucun schéma, aucun code : le change documentaire est un bon banc d'essai.
- La structure suit exactement le gabarit à six sections, « Périmètre » en sous-section.
- Les alternatives 1 et 2 sont honnêtes et motivées.
- Le risque 6 pose la bonne question, à la bonne altitude.

---

## egm-inventive-catalyst

**Verdict : un compromis non examiné et plusieurs contradictions réelles.** Le document porte une
contradiction structurelle : son objectif annoncé (des empreintes recalculables, une complétude
constatable) n'est pas soutenu par ses propres règles. « Recalculable » y reste un adjectif, pas
une procédure.

Bornes non contestées : un change de test ne contient aucun code ; l'attestation humaine
`egm-run.md` reste nécessaire ; les fichiers autorisés sont limités au répertoire du change.

### IC-1 — Empreintes « recalculables » sans procédure de recalcul

- **Severity**: Blocker
- **Affected Scope**: §2.1 l. 15, §3.2 l. 38-39, §4 l. 51, §6 l. 64-65 ; `spec.md` l. 7-8
- **False Compromise**: *Rigueur de la preuve* contre *légèreté du change*. Rien n'est fixé : ni
  l'algorithme, ni la liste des fichiers couverts, ni l'ordre, ni la normalisation, ni le format.
  Deux exécutants obtiennent deux tables différentes et aucun ne peut trancher.
- **Proposed Resolution**: trois lignes dans §4 — SHA-256 ; liste fermée triée par chemin en
  locale C ; format `chemin<TAB>digest` ; commande exacte recopiée dans `egm-pilot.md`.

### IC-2 — « Les quatre rapports attendus » ne sont jamais nommés

- **Severity**: Major
- **Affected Scope**: §2.1 l. 14, §6 l. 63 ; `spec.md` l. 12
- **False Compromise**: *Brièveté* contre *énumérabilité*. Le design s'appuie deux fois sur un
  ensemble qu'il ne liste pas.
- **Proposed Resolution**: nommer les quatre livrables et fixer `review/r1/` comme répertoire.

### IC-3 — Le relevé est auto-attesté alors que la complétude est un prédicat calculable

- **Severity**: Major
- **Affected Scope**: §4 l. 50-51 ; `spec.md` l. 7-8 et 12-14
- **False Compromise**: *Indépendance de la preuve* contre *absence d'outillage*. `egm-pilot.md`
  est écrit par la partie évaluée, alors que `complet` est observable.
- **Proposed Resolution**: dériver `complet` d'une passe mécanique (existence, taille, titre, table
  d'empreintes) dont la commande est consignée ; l'humain signe le constat.

### IC-4 — « Pilote » défini comme complet rend `incomplet` contradictoire

- **Severity**: Major
- **Affected Scope**: §3.3 l. 45-46 ; `spec.md` l. 16-19
- **False Compromise**: *Vocabulaire court* contre *cohérence logique*. Si « Pilote » est une
  exécution complète, le scénario « Pilote incomplet » décrit un objet qui n'est pas un pilote ;
  `non exécuté` n'a aucun scénario.
- **Proposed Resolution**: renommer le sujet « Exécution de pilote », puis ajouter ou retirer
  l'état `non exécuté`.

### IC-5 — La question ouverte centrale n'a ni réponse prédite ni règle de clôture

- **Severity**: Major
- **Affected Scope**: §6 l. 64-65, §4 l. 50
- **False Compromise**: *Neutralité de l'observation* contre *capacité de conclure*. Sans attente
  prédite, tout résultat devient « intéressant ».
- **Proposed Resolution**: énoncer la prédiction (répertoire respecté, cible inchangée) et
  l'observation qui la réfute.

### IC-6 — L'échec est terminal et non conservé ; `r1` présuppose des rounds jamais définis

- **Severity**: Major
- **Affected Scope**: §6 l. 63, §3.1 l. 33
- **False Compromise**: *Effort minimal* contre *valeur diagnostique d'un run raté*.
- **Proposed Resolution**: traiter le relevé incomplet comme livrable de premier ordre et fixer la
  règle « un seul re-run sous `r2/`, `r1/` conservé ».

### IC-7 — Le design désamorce sa propre revue par son non-objectif

- **Severity**: Major
- **Affected Scope**: §2.2 l. 19-21, §1 l. 5-7
- **False Compromise**: *Réalisme de la cible* contre *absence d'enjeu*. Le document déclare qu'il
  ne modifiera rien, ce qui permet d'écarter tout constat comme hors périmètre.
- **Proposed Resolution**: garder l'avertissement dans `proposal.md` et le remplacer par une ligne
  de renvoi en tête de `design.md`.

### IC-8 — « Aucun schéma de données » contredit les champs prescrits

- **Severity**: Nit
- **Affected Scope**: §4 l. 52 contre §3.2 l. 37-39 ; `spec.md` l. 7-8
- **False Compromise**: *Nier la structure* contre *prescrire des champs*.
- **Proposed Resolution**: choisir une branche et aligner §3.2 sur « coût observé ou `non mesuré` ».

### IC-9 — Le périmètre autorisé ne nomme pas les deux livrables qu'il couvre

- **Severity**: Nit
- **Affected Scope**: §3.1 l. 27-33 contre §4 l. 50-51
- **False Compromise**: *Table compacte* contre *périmètre lisible*.
- **Proposed Resolution**: deux lignes explicites pour `egm-run.md` et `egm-pilot.md`.

**Contradiction dominante** : IC-1. Tant que la procédure d'empreinte n'est pas fixée, IC-3, IC-5
et IC-6 n'ont pas de support mesurable.

---

## Synthèse du Stage 5

| Gravité | Constats retenus |
|---|---|
| Blocker | ZO-2, IC-1 |
| Major | ZO-3, ZO-4, ZO-5, ZO-6, ZO-7, ZO-8, IC-2, IC-3, IC-4, IC-5, IC-6, IC-7 |
| Nit | ZO-9, ZO-10, ZO-11, ZO-12, IC-8, IC-9 |

ZO-1 est écarté : artefact de la copie de travail (arborescence aplatie).
