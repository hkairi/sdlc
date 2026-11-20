# Rapport de compréhension — étape 6

- **Cible** : `openspec/changes/egm-artifact-bridge-v1/design.md` (94 lignes)
- **Preset** : `feature_spec`
- **Relecteur** : `egm-comprehension` — session neuve, document lu seul
- **Statut** : complet

## Paraphrase

Le design rend disponible une revue EGM facultative sans fusionner les agents EGM et SDLC. L'auteur
lance le profil EGM candidat, sélectionne l'agent `egm`, et lui envoie un message ordinaire avec
`Step`, `TargetFile`, `GoldfishContext` et un répertoire d'artefacts, sans historique. Deux presets :
`uninterrupted` si le `design.md` contient un plan reconnu par le split EGM, sinon `feature_spec`
(checkpoints interactifs). Les rapports Markdown vont dans `openspec/changes/<id>/review/`. `complet`
exige le preset connu, les rapports attendus non vides et titrés, et la confirmation d'interface des
relecteurs et lectures. `review.md` consigne l'empreinte SHA-256 et la date du design relu, revérifiée
avant `spec_freeze` ; un écart repasse à `incomplet` jusqu'à re-revue. Un Blocker doit être corrigé ou
consigné comme compromis daté et attribué. `spec-review` garde ses neuf rubriques, reçoit les chemins
et le preset, et ne recopie ni ne requalifie les constats EGM. Le périmètre est de cinq fichiers plus
les sorties du change.

## Lacunes d'auto-contenance

### Bloquantes

1. **« EGM » n'est jamais défini** — le sigle porte tout le document ; on ne sait pas s'il désigne un
   modèle, un protocole, un harnais ou une méthode, ni comment il se distingue de « l'adaptateur EGM
   OpenCode » et de « l'hôte EGM ».
2. **L'argument du Context ne se reconstruit pas** — « l'adaptateur attache ses règles à `egm` donc
   pas d'agent combiné donc trois temps séparés » : l'étape de raisonnement manque.
3. **La liste normative des rapports est renvoyée hors du document** — « définie dans le delta de
   spec », sans chemin ni nom ; le critère central de `complet` devient inapplicable.
4. **« split EGM » est indéfini** — il détermine pourtant le choix du preset.
5. **`Step` et `TargetFile` n'ont ni valeurs admissibles ni format** — l'invocation centrale n'est
   pas reproductible.
6. **Les notions de complétude ne sont pas observables** — « interface EGM », « relecteurs requis »,
   « lectures requises » ne sont pas définies.

### Majeures (sélection)

- Rôles humains et agents jamais mis en correspondance (orchestrateur, utilisateur, auteur, gate,
  relecteurs).
- `review.md` jamais introduit ; collision avec le répertoire `review/`.
- `egm-pilot.md` apparaît dans le périmètre sans description.
- « preset » non défini comme objet ; « preset connu » circulaire.
- Checkpoints de `feature_spec` non énumérés.
- `spec-review` utilisé comme acteur sans rôle ni forme de verdict.
- « change » et « change consommateur » non définis.
- « OpenSpec » et « étendre la structure OpenSpec » non définis.
- Les neuf rubriques de la grille ne sont ni listées ni localisées ; rapport avec les six sections du
  gabarit non expliqué.
- `spec_freeze` / `gates.spec_freeze` : nature, moment et conséquence d'un état `incomplet` non posés.
- « nouvelle version du document » : mécanisme de versionnage absent.
- « ne pas importer les constats EGM » non motivé.
- « profil », « adaptateur », « hôte », « candidat », « V1 » non stabilisés.
- `OPENCODE_CONFIG` sans valeur ni emplacement.
- `GoldfishContext` : contenu, ordre et validité non spécifiés.
- « un titre Markdown » trop imprécis pour valider un rapport.
- « la section EGM est omise » : de quel document ?
- « le pilote » non défini.
- Titre anglais du gabarit : septième section, sous-section ou remplacement ?

### Mineures

Vocabulaire d'outillage non rattaché (Console, champs de journal, niveau de support) ; colonne
`Action` sans base de comparaison ; lien entre `review/` et l'allowlist non explicité ; absence de
glossaire alors que le document repose sur des termes propres.

## Conclusion

Le design est compréhensible pour un lecteur qui connaît déjà EGM, OpenSpec et le framework. Pour un
lecteur neuf, la moitié des décisions repose sur des termes non définis. Un glossaire, un exemple
d'invocation complet et la liste des rapports dans le document lèveraient l'essentiel.
