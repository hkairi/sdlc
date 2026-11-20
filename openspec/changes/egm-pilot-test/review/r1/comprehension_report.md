# Rapport de compréhension — `egm-pilot-test/design.md`

| Champ | Valeur |
|---|---|
| Preset | `feature_spec` |
| Stage | 6 — Comprehension Test |
| Cible | `openspec/changes/egm-pilot-test/design.md` |
| Portée | fichier entier, lignes 1 à 65 |
| Relecteur | `egm-comprehension` |
| Date | 2026-11-19 |

## Paraphrase

**What this proposes**

Ce change est une cible de test jetable, sans implémentation : il fournit un `design.md` court
destiné à être lu par une session EGM `feature_spec`, un delta de spec minimal pour que le change
soit valide, et un répertoire `review/r1/` où doivent apparaître quatre rapports ainsi que deux
pièces écrites, `egm-run.md` (attestation du lanceur) et `egm-pilot.md` (résultat du pilote avec
empreintes avant/après). Le contenu décrit une capacité fictive, le « journal de pilote », qui
consigne preset, durée, coût et empreintes, avec trois états possibles (`complet`, `incomplet`,
`non exécuté`). Les non-objectifs excluent toute modification du framework, de la Console ou des
adaptateurs, tout usage comme base d'implémentation, et tout test du preset `uninterrupted`.

**How the existing system works, per this document**

Le « pont d'artefacts EGM » doit être éprouvé sur un change réel et non gelé avant d'être considéré
comme livré ; c'est ce que le document appelle aussi « le raccordement », dont l'abandon est la
conséquence d'un rapport manquant. Une session EGM est lancée « hors du framework » avec un preset
(`feature_spec`), sur un « hôte candidat », et l'on attend d'elle qu'elle écrive quatre rapports
dans un répertoire demandé sans modifier le document cible — ce dernier point restant une question
ouverte. L'attestation `egm-run.md` est remplie par la personne qui lance la session, et des
empreintes sont calculées avant et après. Un change « gelé » (`egm-artifact-bridge-v1`) est exclu
comme cible, et un change existant du dépôt est exclu parce que la cible doit rester sans enjeu et
supprimable.

## Findings

### CO-1 — Les « quatre rapports attendus » ne sont jamais nommés

- **Severity**: Blocker
- **Affected Scope**: §2.1 l. 14 ; §3.1 l. 33 ; §4 l. 50-51 ; §6 l. 63
- **Discrepancy**: l'objectif central est de constater la présence des quatre rapports, et l'état
  `incomplet` dépend d'un rapport manquant, mais aucun nom, chemin ni producteur n'est donné. Un
  lecteur neuf ne peut ni vérifier l'objectif, ni remplir `egm-pilot.md`, ni distinguer ces quatre
  rapports des deux fichiers cités en §4.
- **Proposal**: tableau nominatif des quatre rapports avec l'étape EGM qui les produit, et deux
  lignes explicites pour `egm-run.md` et `egm-pilot.md`.

### CO-2 — Le mécanisme de session EGM est supposé connu

- **Severity**: Blocker
- **Affected Scope**: §2.1 l. 13 ; §2.2 l. 21 ; §4 l. 50 ; §6 l. 64
- **Discrepancy**: « session EGM », « preset » et « hôte candidat » ne sont jamais définis, ni le
  mode de lancement. Le lecteur ne peut pas reconstituer le mode opératoire, qui est l'objet même
  du pilote.
- **Proposal**: sous-section « Déroulé du pilote » en quatre ou cinq étapes, et définitions en §3.3
  ou renvoi à la documentation du pont.

### CO-3 — « Empreinte » n'est défini ni dans son objet ni dans son mode de recalcul

- **Severity**: Major
- **Affected Scope**: §2.1 l. 15 ; §3.2 l. 39 ; §4 l. 51
- **Discrepancy**: l'objectif est mesurable, mais ni les fichiers couverts, ni l'algorithme, ni la
  commande de recalcul ne sont donnés. L'objectif est invérifiable.
- **Proposal**: définir SHA-256 et les fichiers couverts, ou renvoyer au format du pont.

### CO-4 — Contradiction sur le fichier qui porte les empreintes

- **Severity**: Major
- **Affected Scope**: §2.1 l. 15 contre §3.2 l. 39 et §4 l. 51
- **Discrepancy**: l'objectif demande des empreintes dans `egm-run.md`, alors que §3.2 et §4 les
  placent dans `egm-pilot.md`. Le lecteur ne sait pas lequel fait foi.
- **Proposal**: trancher explicitement le rôle de chaque fichier et corriger l'objectif.

### CO-5 — « Attestation » non défini ; contenu de `egm-run.md` absent

- **Severity**: Major
- **Affected Scope**: §3.3 l. 43-46 ; §4 l. 50 ; §2.1 l. 15
- **Discrepancy**: le terme sert à définir « Pilote » sans être défini lui-même — définition
  circulaire — et aucun champ de `egm-run.md` n'est listé.
- **Proposal**: ajouter la définition au glossaire et lister les champs attendus.

### CO-6 — « Pont d'artefacts EGM » et « raccordement » non définis

- **Severity**: Major
- **Affected Scope**: §1 l. 5-7 ; §6 l. 63
- **Discrepancy**: le problème est posé par référence au pont, et l'échec par « le raccordement
  serait abandonné », sans définition ni lien entre les deux expressions.
- **Proposal**: une phrase de définition en §1 et la décision précise en §6.

### CO-7 — « Capacité fictive » : statut du « journal de pilote » ambigu

- **Severity**: Major
- **Affected Scope**: §3.2 l. 37-39
- **Discrepancy**: le texte décrit une capacité « fictive » tout en faisant de `egm-pilot.md` un
  livrable réel ; l'auteur du journal et le moment d'écriture ne sont pas indiqués.
- **Proposal**: reformuler en capacité non implémentée, nommer l'auteur et le moment.

### CO-8 — Le périmètre (§3.1) n'inclut pas les livrables décrits en §4

- **Severity**: Major
- **Affected Scope**: §3.1 l. 27-33 contre §3.2 l. 38 et §4 l. 50-51
- **Discrepancy**: `egm-run.md`, `egm-pilot.md` et les quatre rapports ne figurent pas au tableau,
  qui s'annonce pourtant comme un périmètre fermé.
- **Proposal**: ajouter les deux fichiers et un renvoi aux quatre rapports, ou déclarer
  `review/r1/**` en une ligne.

### CO-9 — Alternative 1 : `egm-artifact-bridge-v1` et « gelé » sans référence

- **Severity**: Major
- **Affected Scope**: §5 l. 56-57 ; §1 l. 5
- **Discrepancy**: le change nommé et la propriété « gelé » ne sont ni localisés ni définis ; le
  motif d'exclusion n'est pas vérifiable.
- **Proposal**: lien vers le répertoire du change et glose de « gelé ».

### CO-10 — « Trois sections utiles » ne correspond pas à la structure

- **Severity**: Nit
- **Affected Scope**: §1 l. 6
- **Discrepancy**: le cadrage annonce trois sections, le document en comporte six.
- **Proposal**: préciser ou supprimer le décompte.

### CO-11 — État `non exécuté` défini mais jamais déclenché

- **Severity**: Nit
- **Affected Scope**: §3.3 l. 46 ; §6 l. 63 ; delta l. 10-19
- **Discrepancy**: seuls `complet` et `incomplet` ont une condition d'attribution.
- **Proposal**: ajouter la condition d'attribution et l'aligner dans le delta.

### CO-12 — Coût et durée annoncés sans unité ni cas `non mesuré`

- **Severity**: Nit
- **Affected Scope**: §3.2 l. 39 ; §4 l. 51 ; delta l. 7-8
- **Discrepancy**: ni unité, ni mention du repli `non mesuré` autorisé par le delta.
- **Proposal**: préciser les unités et le repli.

### CO-13 — `review/r1/` : le suffixe `r1` n'est pas expliqué

- **Severity**: Nit
- **Affected Scope**: §3.1 l. 33 ; §3.2 l. 38 ; §4 l. 50-51
- **Discrepancy**: `r1` est utilisé sans indiquer s'il s'agit du premier tour, d'un run ou d'une
  convention du pont.
- **Proposal**: une glose ou un renvoi à la convention.

## Synthèse du Stage 6

| Gravité | Constats |
|---|---|
| Blocker | CO-1, CO-2 |
| Major | CO-3, CO-4, CO-5, CO-6, CO-7, CO-8, CO-9 |
| Nit | CO-10, CO-11, CO-12, CO-13 |
