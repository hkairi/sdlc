# Design — revue EGM par pont d’artefacts

## Problème et contexte

Le framework SDLC possède une revue de conception (`spec-review`) et un gate humain
(`spec_freeze`). EGM apporte des relecteurs isolés à contexte neuf. La première intégration
fusionnait les agents ; elle rendait le dispatch et les permissions difficiles à vérifier. Ce change
retient un raccord plus limité : les deux workflows restent séparés et échangent des rapports
Markdown dans le change OpenSpec.

**EGM (Elephant-Goldfish Model)** est un plugin de revue : un agent principal lit un document, puis
lance des relecteurs isolés qui produisent des rapports. **OpenSpec** est l’outil de spécification
par changes : `openspec/changes/<id>/` contient `proposal.md`, `design.md`, des deltas et
`tasks.md`. **SDLC** désigne le framework de `workflow-sdlc.md`. **OpenCode** est l’hôte ; une
session se lance avec
`OPENCODE_CONFIG=<chemin absolu du opencode.json> opencode --agent <nom>`. L’adaptateur EGM est
expérimental et attache ses instructions de dispatch au seul agent `egm` ; un agent combiné n’en
hériterait pas. D’où trois temps : l’orchestrateur prépare le change, l’utilisateur lance EGM dans sa
session, `spec-review` poursuit la revue SDLC et le gate humain décide.

## Objectifs et non-objectifs

**Objectifs :** permettre une revue EGM facultative dans une session séparée ; conserver les rapports
avec le change ; rendre la complétude, la fraîcheur et le traitement des constats vérifiables par une
trace écrite ; préserver les neuf rubriques SDLC et le gate humain.

**Non-objectifs :** fusionner les agents ; utiliser `egm-draft`, `egm-bootstrap`, `egm-drift-report`
ou `egm-brainstorm` ; ajouter clé de configuration, champ de journal, schéma JSON, intégration Console
ou automatisation d’installation ; importer automatiquement les constats EGM dans le verdict SDLC.

## Conception proposée

### Périmètre des fichiers autorisés

Fichiers **source du framework** modifiables :

| Chemin | Action |
|---|---|
| `templates/docs/design.md` | create |
| `.agents/skills/spec-review/SKILL.md` | modify |
| `.agents/skills/spec-review/references/grille-contestation.md` | modify |
| `docs/conception/workflow-sdlc.md` | modify |
| `tests/e2e/test_e2e.py` | modify |

Fichiers de **release** modifiables, pour que la tâche 1.9 soit réalisable :

| Chemin | Action |
|---|---|
| `VERSION` | modify |
| `.sdlc/manifest.json` | modify |
| `CHANGELOG.md` | create, s’il n’existe pas |

`.sdlc/VERSION` est recopié depuis `VERSION` à l’installation : il n’est pas édité à la main.

Sorties autorisées du change consommateur, hors périmètre source :
`openspec/changes/<id>/review/<run>/` (rapports EGM, `egm-run.md`, `egm-pilot.md`) et
`openspec/changes/<id>/review.md`. `<run>` vaut `r1`, `r2`… Aucun autre fichier source ne peut être
modifié sans un nouveau change.


### Termes

| Terme | Définition |
|---|---|
| Hôte EGM candidat | Installation OpenCode portant l’adaptateur EGM expérimental. |
| Preset | Jeu d’étapes et de rapports EGM : `uninterrupted` ou `feature_spec`. |
| `Step` | Paramètre d’`egm-review` qui fixe le preset. **Obligatoire.** Seule source du preset. |
| Split EGM | Découpage en conception et plan, reconnu par `## Detailed Implementation Plan`, `## Implementation Plan`, `## Work Breakdown`, `## Implementation Steps`. Pour `uninterrupted`, il fixe `FeatureRange` et `DetailedRange` ; il ne choisit jamais le preset. |
| `TargetFile` | Chemin absolu du document relu. |
| `GoldfishContext` | Liste fournie à l’invocation. Champ obligatoire, au moins une entrée. Les liens internes que `egm-review` peut ajouter ne sont ni attestés ni hachés : ils restent `non mesuré`. |
| `review/<run>/` | Répertoire d’une exécution (`r1`, `r2`…), sous le change. |
| `review.md` | Avis de revue SDLC, à la racine du change. |
| `egm-run.md` | Attestation d’une exécution EGM (voir ci-dessous). |
| Interface EGM | Session `egm` et affichage de l’hôte montrant les relecteurs lancés et terminés. |
| Gate | `spec_freeze` : décision humaine d’accepter le change. |

### Invocation

Message ordinaire, jamais une commande slash. `TargetFile` est la seule occurrence du chemin cible.

```text
Use the egm-review skill to review the target file.
Step: feature_spec
TargetFile: /abs/openspec/changes/<id>/design.md
GoldfishContext:
- /abs/openspec/changes/<id>/proposal.md
- /abs/openspec/changes/<id>/specs/<capacite>/spec.md
- /abs/docs/architecture/adr/ADR-NNN.md
- /abs/docs/00-cadrage/exigences-nf.md
EGM artifact directory: /abs/openspec/changes/<id>/review/r1/
```

Remplacer `<id>`, `<capacite>` et `NNN` par des valeurs réelles. `GoldfishContext` exige au moins
une entrée. La skill EGM accepterait une liste vide ; le pont l’interdit : l’orchestrateur n’envoie
pas l’invocation et l’état reste `incomplet`. `Step` absent ou inconnu : l’orchestrateur n’envoie pas l’invocation, l’état reste `incomplet` et le
motif est consigné. Pour `uninterrupted`, la skill calcule
`FeatureRange`/`DetailedRange` ; l’invocation ne les transmet pas.

### Pré-contrôles avant invocation

Avant d’envoyer le message EGM, l’orchestrateur vérifie :

- **Preset** : `Step` vaut `uninterrupted` ou `feature_spec`. S’il est absent ou inconnu, il n’envoie
  pas l’invocation, l’état reste `incomplet` et le motif est consigné. Si `Step` vaut `feature_spec`
  alors qu’un titre de split est présent, ou `uninterrupted` sans titre, il demande à l’utilisateur
  de trancher. Le split ne choisit jamais le preset.
- **Cible** : la revue porte toujours sur `design.md`. Un run sur un autre document n’est pas couvert
  par ce pont.
- **Chemins** : chaque entrée de la liste fournie est un fichier absolu existant, sous le change ou
  sous `docs/`. Les motifs `.env*`, `*.pem`, `*.key` et `secrets/` sont refusés ; un chemin invalide
  arrête l’invocation, l’état est `incomplet` avec le chemin et le motif.
- **Fournisseurs et consentement** : le fournisseur du modèle courant appartient à
  `providers_allowed` (`provider(model_id) ∈ providers_allowed`). `confidentiality: restreint` n’est
  pas pris en charge en V1 : l’invocation est refusée. L’utilisateur autorise explicitement les
  appels de modèle, et `egm-run.md` consigne qui a autorisé et quand.

### Rapports et relecteurs attendus

| Preset | Étapes EGM | Relecteurs | Rapports |
|---|---|---|---|
| `uninterrupted` | 5 à 9 | `egm-zoom-out`, `egm-inventive-catalyst`, `egm-comprehension`, `egm-design`, `egm-structural`, `egm-style`, `egm-implementation-readiness`, `egm-codebase-details` | `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md`, `intermediate_zoom_out_report.md`, `implementation_readiness_report.md`, `consolidated_review_report.md` |
| `feature_spec` | 5 à 8 | `egm-zoom-out`, `egm-inventive-catalyst`, `egm-comprehension`, `egm-design`, `egm-structural`, `egm-style` | `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md`, `intermediate_zoom_out_report.md` |

### Complétude

`complet` exige toutes les conditions suivantes :

1. un preset connu ;
2. `review/<run>/egm-run.md` existe ;
3. chaque rapport attendu existe, contient au moins un caractère autre qu’un blanc, et comporte
   soit un titre Markdown (`#` suivi d’une espace), soit une ligne de libellé en gras (`**…**`) —
   ce qui couvre le rapport de compréhension, écrit sans titre H1 ;
4. chaque relecteur attendu du preset a terminé ; les lectures sont consignées `non mesuré`,
   sans effet sur `complet` ;
5. aucun constat dont la sévérité vaut `Blocker` n’est sans ligne complète dans `review.md`.

Sinon `incomplet`, avec motif et, le cas échéant, chemins manquants ou invalides. Si EGM n’est pas
demandé : aucun bloc EGM dans `review.md`, neuf rubriques et verdict inchangés.

### Attestation `egm-run.md`

Écrite par la personne qui a lancé la session, avant de rendre la main. Contenu minimal :

```markdown
# Exécution EGM — <run>

- Preset : <uninterrupted|feature_spec>
- Lancée par : <nom>
- Provenance : OpenCode <version>, adaptateur <chemin ou version>, modèles <ids>
- Session : <AAAA-MM-JJTHH:MM:SSZ>
- Cible : <TargetFile>
- Date de calcul des empreintes : <AAAA-MM-JJTHH:MM:SSZ>
- Relecteurs terminés : <liste>
- Lectures du GoldfishContext : non mesuré (l’interface ne les expose pas)
- Liens ajoutés automatiquement : <liste> — non mesuré

| Chemin | Rôle | sha256 |
|---|---|---|
| <TargetFile> | cible | <hex> |
| <chemin de la liste fournie> | contexte | <hex> |
| <nom du rapport> | rapport | <hex> |
```

### Fraîcheur

Avant `spec_freeze`, l’orchestrateur recalcule le sha256 de `design.md`, de chaque fichier de la
liste fournie du `GoldfishContext` et de chaque rapport, et les compare à l’attestation du **run de
rang le plus élevé** (`r2` si `r2` existe, sinon `r1`). Toute différence d’empreinte repasse l’état EGM à
`incomplet` jusqu’à une nouvelle exécution (`rN+1`). La fraîcheur repose uniquement sur l’égalité
des sha256 : aucune comparaison de dates, et un fichier recopié sans changement de contenu reste
frais. Les liens ajoutés automatiquement au contexte ne sont pas couverts par cette vérification.

### Constats bloquants

Un Blocker est un constat dont une ligne contient à la fois `Severity` et `Blocker`, ou la mention
`🔴 Blocker`. Cette règle couvre les formats des personas, du synthétiseur et du rapport consolidé,
sans dépendre d’une décoration Markdown particulière. L’orchestrateur attribue un identifiant stable
`<préfixe>-<NN>` : `ZO` pour `zoom_out_report.md`, `CO` pour `comprehension_report.md`, `CR` pour
`critic_report.md`, `IZ` pour `intermediate_zoom_out_report.md`, `IR` pour
`implementation_readiness_report.md`, `CS` pour `consolidated_review_report.md` ; `NN` commence à
`01`, dans l’ordre d’apparition. `review.md` porte, pour chaque constat de **tous les runs conservés** : rapport et run d’origine,
identifiant, traitement (`corrigé` ou `compromis accepté`), date et acceptation du responsable du
gate. Un Blocker signalé en `r1` et non réémis en `r2` reste dans le registre. Le gate ne peut pas être prononcé si une ligne manque. Le responsable du gate
relit lui-même les lignes `Severity: Blocker` de chaque rapport. Les runs sont conservés : une
correction produit `r2`, sans écraser `r1`.

### Revue SDLC et rédaction

`spec-review` s’exécute en lecture seule (agent `spec-challenger`) et rend son avis. L’orchestrateur
écrit `review.md` : avis SDLC, neuf rubriques de `grille-contestation.md`, puis bloc EGM (run de
référence, preset, état, rapports attendus/présents/manquants, renvoi à
`review/<run>/egm-run.md` qui fait foi pour les empreintes), puis verdict. Il ne recopie pas les
constats EGM pour les requalifier ; il tient uniquement le registre des Blockers exigé par le gate,
et ne change pas le verdict.

### Gate

Le responsable de `gates.spec_freeze` décide. Un état `incomplet` doit être mentionné ; un Blocker
sans ligne complète interdit le gel. Avant l’invocation, l’utilisateur autorise explicitement les
appels de modèle ; `confidentiality: restreint` n’est pas pris en charge en V1 : l’invocation est
refusée.

### Gabarit

`templates/docs/design.md` définit six sections françaises qui **remplacent** leurs équivalents
OpenSpec : Problème et contexte ; Objectifs et non-objectifs ; Conception proposée ; Interfaces et
exigences ; Alternatives considérées ; Risques, limites et questions ouvertes. Le périmètre des
fichiers est une sous-section de Conception proposée, pas une septième section. La section
`## Detailed Implementation Plan` est ajoutée seulement si un plan existe. L’exception aux titres
français est inscrite dans `workflow-sdlc.md` §2 principe 9. `spec-review` référence le gabarit via
`paths.templates` (défini en `workflow-sdlc.md` §13.3).

### Cycle de vie OpenSpec

Vérifié le 2026-11-18 avec OpenSpec 0.18.0 : un change contenant `review/` et `review.md` valide en
`--strict`. `openspec archive` conserve le répertoire du change. Une
revue d’un change archivé est interdite : l’archive est immuable.

## Interfaces et exigences

- **Invocation** : les champs `Step`, `TargetFile`, `GoldfishContext`, `EGM artifact directory` sont
  obligatoires ; `GoldfishContext` exige au moins une entrée.
- **`review.md`** : bloc EGM inséré après les neuf rubriques et avant le verdict ; champs listés en
  « Revue SDLC et rédaction ».
- **`egm-run.md`** : tableau de preuve ci-dessus ; aucune donnée inventée, valeurs inconnues à
  `non mesuré`.
- **Exigences** : `AGENTS.md` §2 (git, secrets, rien d’inventé), `workflow-sdlc.md` §2.9 (langue) et
  §13.3 (`paths`).

## Alternatives considérées

1. **Agent primaire fusionné** — écarté : les instructions de dispatch sont attachées à `egm`.
2. **Rapports hors du change (`reports/egm/<id>/`)** — écarté : ils ne suivraient pas l’archivage.
   Contrepartie : les rapports sont visibles par le tableau de bord.
3. **Rapport consolidé unique** — écarté : les noms canoniques EGM existent déjà.
4. **Vérification d’empreinte en CI** — écarté en V1 : pas de script supplémentaire. Le vérificateur
   de trace `opencode export` est documenté mais non requis par ce change.
5. **Un seul preset (`uninterrupted`)** — écarté : une conception sans plan (ce change) n’a pas de
   partie détaillée.

## Risques, limites et questions ouvertes

- La vérification reste manuelle ; `egm-run.md` est une attestation, pas une preuve d’isolation.
  Contrôle : recalcul des empreintes et relecture des Blockers par le responsable du gate. Les
  lectures du `GoldfishContext` ne sont pas mesurées : elles ne conditionnent pas `complet`.
- Coût asymétrique : corriger un Blocker impose `r2` ; consigner un compromis coûte une ligne.
  Réévaluation si plus de deux runs sur un change.
- Le contexte part vers des modèles : la confidentialité et les fournisseurs autorisés s’appliquent.
- Le tableau de bord lit `openspec/` : les rapports peuvent y apparaître ; aucun secret dans les
  documents.
- Mise à jour : le gabarit et la skill modifiés sont distribués par `bin/sdlc-install`. `VERSION`,
  `.sdlc/manifest.json` et `CHANGELOG.md` doivent être mis à jour ; `.sdlc/VERSION` est recopié à
  l’installation. Dans un projet installé, `--upgrade` remplace les fichiers non modifiés et signale
  les autres.
- La boucle de re-revue n’est pas bornée par ce change ; le plafond EGM d’une re-audit par étape
  s’applique, et `max_review_iterations` sert de référence SDLC.
- Question ouverte : l’hôte candidat produit-il les rapports attendus sans écrire de fichier source
  du framework ? Sinon, le pilote est marqué `incomplet` et le raccordement est abandonné.
