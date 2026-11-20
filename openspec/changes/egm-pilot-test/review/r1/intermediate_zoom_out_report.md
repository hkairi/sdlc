# Zoom-Out intermédiaire — Stage 8

| Champ | Valeur |
|---|---|
| Preset | `feature_spec` |
| Stage | 8 — Intermediate Zoom Out |
| Cible | `openspec/changes/egm-pilot-test/design.md` |
| Portée | lignes 1 à 65 |
| Relecteur | `egm-zoom-out` |
| Rapports antérieurs | `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md` |
| Date | 2026-11-19 |

**Limite de lecture.** La cible relue est la copie de travail plate
(`/Users/hkairi/work/HMConsulting/aiapps/egm-pilot-test/`) : aucun arbre `openspec/` n'y est
visible. Les vérifications de conformité au gabarit, de validité `--strict` et du format
d'attestation n'ont donc pas pu être faites sur disque ; le relecteur les signale comme
invérifiables, ce qui est exact pour la copie.

**Verdict.** La cible est identique à celle du Stage 5 : aucun des constats antérieurs n'a été
traité. Le problème n'est plus « quelle ligne corriger » mais **la cible fait deux métiers** —
document à lire par la session évaluée et mode opératoire du pilote — et c'est de cette confusion
que naissent la plupart des constats répétés.

## A. Delta Stage 5 → Stage 8

| Constat | Gravité | Statut |
|---|---|---|
| ZO-2 / CR-9 — le prédicat `complet` ne peut pas échouer sur le risque testé | Blocker | ouvert |
| IC-1 / ZO-6 / CO-3 — « recalculables » sans procédure | Blocker | ouvert |
| CR-1 / ZO-12 — §6 sans mitigation | Blocker | ouvert |
| CR-3 / ZO-5 / CO-8 — périmètre contre livrables | Blocker | ouvert |
| ZO-3 / IC-8 / CR-6 — double définition de `egm-pilot.md` | Major | ouvert |
| ZO-4 / IC-2 / CO-1 / CR-4 — quatre rapports non nommés | Major | ouvert |
| ZO-7 / CO-4 / CR-7 — deux porteurs d'empreintes | Major | ouvert |
| ZO-8 — `tasks.md` non justifié | Major | ouvert |
| CO-2 / CR-2 — déroulé du pilote absent | Blocker | ouvert |
| IC-4 / CR-8 / CO-11 — `non exécuté` sans scénario | Major | ouvert |
| CR-5 — critère plus faible que la spec | Major | ouvert |
| ZO-9 / CO-10 / CR-12 — objectifs non mesurés | Nit | ouvert |

ZO-2 et CR-9 sont désormais signalés par trois stages : le risque n'est plus l'oubli mais la
décision implicite de ne pas les traiter.

## B. Constats Stage 8

### E8-1 — Trois stages, zéro correction : l'artefact n'est pas dans un état déployable comme cible

- **Severity**: Blocker
- **Affected Scope**: document entier ; ancres l. 6, 13-15, 27-33, 50-52, 64-65
- **Rationale**: quatre bloqueurs restent ouverts alors que la cible va être lue par la session
  mesurée. Soit la cible est gelée en l'état et assumée comme défectueuse, soit elle est réécrite
  une fois. L'état « en cours de correction sans correction » n'est pas défendable.
- **Proposal**: trancher dans `proposal.md` entre cible gelée assumée et correction en une passe.

### E8-2 — « Les quatre rapports » code en dur une cardinalité dont le preset est la source

- **Severity**: Major
- **Affected Scope**: l. 14 ; delta l. 12
- **Rationale**: trois stages ont demandé de nommer les quatre rapports ; c'est le symptôme. Le
  nombre est une copie du preset ; toute évolution du preset invalide la cible sans signal.
- **Proposal**: remplacer par « l'ensemble des rapports déclarés par le preset `feature_spec` »,
  résolu par le runbook.

### E8-3 — La cible porte du mode opératoire

- **Severity**: Blocker
- **Affected Scope**: l. 5-7, 13-15, 37-39, 50-52
- **Rationale**: `design.md` est l'entrée lue par la session sous test. Y ajouter le déroulé et les
  noms de rapports rend la cible auto-réalisatrice : le pilote mesurerait le suivi d'instructions,
  pas le comportement du pont. Le mode opératoire appartient à `tasks.md`.
- **Proposal**: répartir — cible (six sections, capacité fictive) ; runbook (`tasks.md` : déroulé,
  preset, hôte, paramètres, noms et chemins) ; preuve (`egm-run.md`).

### E8-4 — Le prédicat est aveugle aux ajouts de fichiers

- **Severity**: Blocker
- **Affected Scope**: l. 63-65, 50-52 ; delta l. 10-14
- **Rationale**: ZO-2 couvre « l'hôte modifie la cible » ; personne ne couvre « l'hôte crée
  ailleurs ». Une session qui écrit correctement `review/r1/` et dépose trois fichiers à la racine
  obtient `complet`. C'est le mode de défaillance le plus probable, et le test ne peut pas échouer
  dessus.
- **Proposal**: prédicat sur l'ensemble des chemins (`P_avant`, `P_après` triés) : rapports
  présents et valides ; `P_après \ P_avant ⊆ review/r1/**` ; `P_avant \ P_après = ∅` ; digest
  identique pour tout chemin antérieur.

### E8-5 — Vocabulaire et garde-fous réinventés alors qu'ADR-005 les impose

- **Severity**: Major
- **Affected Scope**: l. 15, 43-46, 50, 61-65
- **Rationale**: ADR-005 fixe préflight, plafond euros/tokens, timeout, concurrence et six statuts
  fermés. La cible définit trois états et consigne le coût après coup, sans plafond avant.
- **Proposal**: mapper `done` → `complet`/`incomplet`, `failed`/`timeout` → `incomplet`,
  `cancelled`/`queued` → `non exécuté` ; recopier le préflight dans le runbook.

### E8-6 — Un run, deux attestations : fusionner

- **Severity**: Major
- **Affected Scope**: l. 50-51, 15, 37-39
- **Rationale**: `egm-run.md` et `egm-pilot.md` ont mêmes champs, auteur, moment, répertoire et
  cycle de vie. La fusion ferme cinq constats sans coût.
- **Proposal**: un seul `review/r1/egm-run.md` (en-tête, empreintes, verdict, motif).

### E8-7 — Vérifier que le delta doit exister

- **Severity**: Major
- **Affected Scope**: l. 29-33 ; delta entier
- **Rationale**: le delta n'existe que pour valider `--strict`, et concentre huit constats. Le
  minimum acceptable n'a pas été mesuré.
- **Proposal**: tester `openspec validate --strict` sans `specs/`, puis avec une exigence unique.

### E8-8 — Aucune référence normative

- **Severity**: Major
- **Affected Scope**: document entier
- **Rationale**: la cible redéfinit en 65 lignes ce que trois sources définissent déjà, sans citer
  aucune ; d'où les définitions divergentes et les affirmations invérifiables.
- **Proposal**: section « Références » de trois lignes, suppression de §3.3, §4 réduit à un renvoi.

### E8-9 — La preuve est stockée dans l'objet jetable

- **Severity**: Major
- **Affected Scope**: l. 56-59, 50-51
- **Rationale**: l'alternative 2 justifie la cible par sa supprimabilité, et la preuve du pilote
  vit dedans. Supprimer le change détruit la preuve qui conditionne la livraison.
- **Proposal**: copier `review/r1/` avant suppression, ou conserver le change comme fixture
  rejouable.

## C. Mitigations toujours absentes

| Risque | Mitigation | Vérification |
|---|---|---|
| L'hôte écrit hors `review/r1/` | prédicat sur l'ensemble des chemins | comparaison avant/après consignée |
| Coût non borné | préflight ADR-005 | valeurs recopiées |
| Secrets et chemins absolus recopiés | règle de rédaction, chemins relatifs, aucun jeton | relecture + recherche de motifs |
| Un rapport manquant suffit à abandonner | dégradation graduée, un seul re-run, `r1/` conservé | verdict motivé par étape |
| go/no-go sans responsable | « décision attendue par : <personne>, avant <date> » | ligne signée |

## D. Ce qui a régressé

- La chaîne de revue contredit la cible : six recommandations demandent d'écrire dans `design.md`
  ce qui fausse la mesure.
- 34 constats sur 65 lignes : la cible est sous-spécifiée par construction.
- Rien n'est corrompu : aucun constat ne porte sur du code, un schéma ou une abstraction. Le
  problème est un découpage, pas une complexité ajoutée.

## E. Plus petit chemin de sortie

1. Décider la branche de E8-1.
2. Découper cible / runbook / preuve.
3. Fusionner les attestations et mapper les états sur ADR-005.
4. Réécrire le prédicat en trois clauses.
5. Tester le delta avant de le rédiger.
6. Ajouter trois références, supprimer §3.3 et le tableau d'interfaces redondant.

Résultat attendu : ~50 lignes de cible, un runbook séparé, un prédicat falsifiable.

## Synthèse du Stage 8

| Gravité | Constats |
|---|---|
| Blocker | E8-1, E8-3, E8-4 |
| Major | E8-2, E8-5, E8-6, E8-7, E8-8, E8-9 |
| Nit | — |
