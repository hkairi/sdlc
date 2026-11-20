# Rapport critique — `egm-pilot-test/design.md`

| Champ | Valeur |
|---|---|
| Preset | `feature_spec` |
| Stage | 7 — Critic Review |
| Cible | `openspec/changes/egm-pilot-test/design.md` |
| Portée | lignes 1 à 65 |
| Relecteurs | `egm-design`, `egm-structural`, `egm-style` |
| Standard | `feature-spec-standard.md` (design et structural) |
| Date | 2026-11-19 |

> **Note d'orchestrateur.** Les relecteurs ont lu une copie aplatie
> (`/Users/hkairi/work/HMConsulting/aiapps/egm-pilot-test/`). Les constats sur la racine
> `openspec/changes/<id>/` absente portent sur la copie, pas sur le change réel. Ils sont
> signalés « artefact de copie » et non retenus bloquants. Les autres constats portent sur le
> texte.

## Bloquants

### CR-1 — §6 ne traite ni les mitigations ni la sécurité

- **Severity**: Blocker
- **Affected Scope**: §6 l. 61-65 ; §2.1 l. 15
- **Discrepancy**: le standard exige des modes de défaillance **et** leur mitigation, les
  implications de sécurité et les limites d'échelle. La section ne donne qu'une conséquence
  (« le raccordement serait alors abandonné »), sans décideur ni critère, et ne dit rien des
  chemins absolus, des coûts ou des secrets recopiés dans des rapports versionnés, ni du coût des
  appels de modèle.
- **Proposal**: tableau `Risque | Impact | Mitigation | Vérification` avec au minimum le plafond
  d'appels, la règle de rédaction des rapports, le critère de validité et l'arrêt sur défaillance
  de l'hôte ; une phrase « scalabilité : non applicable, exécution unique ».

### CR-2 — Le déroulé du pilote n'est pas reproductible

- **Severity**: Blocker
- **Affected Scope**: §3.2 l. 35-39, §2.1 l. 13-14, §6 l. 64
- **Discrepancy**: ni la session EGM, ni le preset, ni l'hôte, ni l'ordre des opérations ne sont
  décrits. Un ingénieur neuf ne peut pas rejouer le pilote : qui lance quoi, sur quel hôte et
  quelle version, avec quel agent, où sont écrits les rapports, qui rédige l'attestation.
- **Proposal**: sous-section « Déroulé du pilote » numérotée, de la préparation aux empreintes
  après, avec les paramètres d'exécution et les quatre noms de rapports.

### CR-3 — Le périmètre autorisé contredit les livrables exigés

- **Severity**: Blocker
- **Affected Scope**: §3.1 l. 27-33 contre §4 l. 50-51
- **Discrepancy**: la table n'autorise que le répertoire `review/r1/`, alors que §4 exige deux
  fichiers dans ce répertoire. Un exécutant qui applique la table comme frontière ne peut pas
  produire ce que §4 déclare obligatoire. S'y ajoute une double base de chemins (`openspec/...`
  contre `review/r1/...`), dont une seule relève de la copie.
- **Proposal**: une racine unique écrite une fois, puis une ligne par fichier, y compris
  `egm-run.md` et `egm-pilot.md` ; supprimer la ligne de répertoire ambiguë.

> **Artefact de copie** : « aucun répertoire `openspec/` observable », « les fichiers sont à la
> racine » (structural n°5, design critic, style B1) — la copie est plate ; le change réel a bien
> `openspec/changes/egm-pilot-test/`.

## Majeurs

### CR-4 — Les quatre rapports attendus ne sont jamais nommés

- **Severity**: Major
- **Affected Scope**: §2.1 l. 14 ; §4 l. 50-51 ; `spec.md` l. 12
- **Discrepancy**: objectif central et critère d'incomplétude reposent sur un ensemble indéfini.
- **Proposal**: nommer les quatre chemins dans §3.1 ou §4.

### CR-5 — Le critère d'acceptation est plus faible que la spec

- **Severity**: Major
- **Affected Scope**: §2.1 l. 14 contre `spec.md` l. 12-14
- **Discrepancy**: le design demande de « constater la présence » ; la spec exige non vides **et**
  un titre Markdown ou un libellé en gras. Un pilote conforme ici peut être `incomplet` selon la
  spec.
- **Proposal**: reprendre le critère complet ou renvoyer au scénario « Pilote complet ».

### CR-6 — Le contenu de `egm-pilot.md` diverge du delta

- **Severity**: Major
- **Affected Scope**: §3.2 l. 37-39 contre `spec.md` l. 5-8
- **Discrepancy**: §3.2 omet l'état et le repli `non mesuré` que le delta impose.
- **Proposal**: aligner §3.2 mot pour mot sur le delta et renvoyer au scénario.

### CR-7 — Deux fichiers porteurs des empreintes, sans hiérarchie

- **Severity**: Major
- **Affected Scope**: §2.1 l. 15 contre §3.2 l. 39, §4 l. 51
- **Discrepancy**: l'objectif place les empreintes dans `egm-run.md`, §3.2 et §4 dans
  `egm-pilot.md`. Aucune source de vérité.
- **Proposal**: trancher : `egm-run.md` = preuve d'exécution, `egm-pilot.md` = verdict qui y renvoie.

### CR-8 — L'état `non exécuté` n'a ni condition ni scénario

- **Severity**: Major
- **Affected Scope**: §3.3 l. 46 ; `spec.md` l. 10-19
- **Discrepancy**: trois états définis, deux scénarios seulement.
- **Proposal**: ajouter le scénario ou retirer l'état.

### CR-9 — La question ouverte est la propriété à démontrer

- **Severity**: Major
- **Affected Scope**: §6 l. 64-65
- **Discrepancy**: « l'hôte touche-t-il la cible ? » reste une question sans protocole, alors que
  les empreintes avant/après sont l'instrument de preuve et qu'aucune condition de `complet` ne
  les compare.
- **Proposal**: en faire un risque testé, avec comparaison obligatoire et échec explicite.

### CR-10 — Les alternatives n'explorent qu'un axe

- **Severity**: Major
- **Affected Scope**: §5 l. 54-59
- **Discrepancy**: deux options sur le choix de la cible ; aucune sur le coût de la manœuvre, ni
  sur l'option « valider sans session réelle ». « Gelé » est affirmé sans référence.
- **Proposal**: ajouter l'option « validation hors ligne » et son motif de rejet ; lier la source
  du gel.

### CR-11 — Le glossaire omet les termes structurants

- **Severity**: Major
- **Affected Scope**: §3.3 l. 41-46
- **Discrepancy**: « attestation », « empreinte », « preset », « rapport attendu », « hôte
  candidat », « raccordement » ne sont pas définis ; « Pilote = exécution complète » réutilise
  `complet`, qui est une valeur d'état.
- **Proposal**: compléter, ou renvoyer en une ligne aux définitions du pont.

## Mineurs

### CR-12 — « Trois sections utiles » contredit six sections

- **Severity**: Nit
- **Affected Scope**: §1 l. 6 ; structure l. 3-61
- **Discrepancy**: décompte faux ou non rattaché.
- **Proposal**: supprimer le décompte.

### CR-13 — Vocabulaire non calibré

- **Severity**: Nit
- **Affected Scope**: §1 l. 5-6 ; §6 l. 63-64
- **Discrepancy**: « livré », « sans enjeu », « réel », « toucher au document cible » ne sont pas
  définis ; « avant d'être considéré comme livré » n'a ni acteur ni point de décision.
- **Proposal**: rattacher chaque affirmation à un fait vérifiable et à un décideur.

### CR-14 — Le document n'assume pas son statut de fixture

- **Severity**: Nit
- **Affected Scope**: §1 l. 5-7, §2.2 l. 19-21
- **Discrepancy**: l'avertissement « ne servira à rien » permet d'écarter tout constat comme hors
  périmètre ; il appartient au proposal, pas à la cible.
- **Proposal**: une ligne de renvoi en tête, le reste se lit comme une conception ordinaire.

### CR-15 — Aucun en-tête de statut ni référence au gabarit

- **Severity**: Nit
- **Affected Scope**: document entier
- **Discrepancy**: pas de statut, propriétaire, date ; conformité au gabarit
  `templates/docs/design.md` revendiquée dans `proposal.md` mais non vérifiable.
- **Proposal**: ajouter l'en-tête et la ligne de conformité.

### CR-16 — `exigences-nf.md` ni cité ni écarté

- **Severity**: Nit
- **Affected Scope**: §2.2
- **Discrepancy**: le silence laisse croire à un oubli alors que ces exigences visent la Console.
- **Proposal**: une ligne d'exclusion explicite.

## Synthèse du Stage 7

| Gravité | Constats |
|---|---|
| Blocker | CR-1, CR-2, CR-3 |
| Major | CR-4, CR-5, CR-6, CR-7, CR-8, CR-9, CR-10, CR-11 |
| Nit | CR-12, CR-13, CR-14, CR-15, CR-16 |

Recoupements : CR-1 reprend le bloquant du structural et le premier bloquant du design ;
CR-2 reprend CO-1 et CO-2 ; CR-3 recoupe ZO-5 et CO-8 ; CR-4 recoupe ZO-4, IC-2, CO-1.
