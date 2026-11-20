# Rapport de critique — étape 7

- **Cible** : `openspec/changes/egm-artifact-bridge-v1/design.md` (145 lignes)
- **Preset** : `feature_spec`
- **Standard** : `feature-spec-standard.md` (`egm-design`, `egm-structural`) ; aucun (`egm-style`)
- **Relecteurs** : `egm-design`, `egm-structural`, `egm-style`
- **Statut** : complet — 3/3.

## 1. Verdict

**Non prêt.** Le pont par artefacts reste le bon choix, mais les trois preuves qu'il revendique ne
sont pas au même niveau : l'empreinte est objective, la complétude est une auto-attestation
circulaire, et l'effet d'un Blocker est neutralisé par le gate. Quatre bloquants.

| Gravité | Nombre consolidé |
|---|---|
| Bloquant | 4 |
| Majeur | 12 |
| Mineur | 7 |

## 2. Bloquants

### C7-01 — La complétude est non falsifiable

**Sources** : design B1, structural 9, style M2. **Portée** : « Complétude », « Interface EGM ».

- « les lectures requises sont les chemins du `GoldfishContext` effectivement lus » est circulaire :
  un chemin non lu n'est pas « effectivement lu », donc n'était pas requis.
- La confirmation est confiée à « l'orchestrateur », qui n'a aucun accès à la session EGM native.
- Aucune trace de l'attestation n'est conservée.
- Un `GoldfishContext` omis rend l'ensemble des lectures vide : `complet` est atteint trivialement.

**Correction** : lectures requises = tous les chemins fournis ; attestataire = la personne qui a
lancé la session EGM ; trace minimale `review/egm-run.md` (preset, cible, empreinte, horodatage,
relecteurs terminés, lectures confirmées, sha256 des rapports), sans nouveau schéma JSON.

### C7-02 — L'effet d'un Blocker est neutralisé

**Source** : design B2, structural 8. **Portée** : « Constat bloquant », « Gate ».

« Corrigé **ou** consigné » rend la correction facultative ; « un état `incomplet` ne bloque pas le
gate » supprime la seule conséquence. Le delta ne retient que l'obligation de citer. Un Blocker non
traité produit donc l'état le moins contraignant.

**Correction** : soit renommer en « constat critique » et supprimer l'impératif ; soit rendre l'effet
réel : `spec_freeze` exige, pour chaque Blocker, une ligne {rapport, identifiant, traitement, date,
acceptation du responsable du gate}, confirmée par le responsable lui-même, et l'écrire dans le delta.

### C7-03 — `Step` et `Preset` : deux sources de vérité

**Sources** : style B1, structural 6, design M4. **Portée** : Termes, Invocation, Presets.

Le même paramètre porte deux noms et deux origines : `Step` saisi par l'utilisateur, preset déduit du
titre. Aucune précédence ; le cas « `Step: feature_spec` sur un document avec plan » n'est pas traité.

**Correction** : `Step` est la seule source de vérité ; la détection du titre n'est qu'un diagnostic.
Le nom du champ doit être unique et identique dans `spec-review/SKILL.md`.

### C7-04 — Aucune évaluation des alternatives

**Source** : structural 1. **Portée** : document entier.

Le standard exige des alternatives évaluées et rejetées pour des raisons documentées. Le design n'en
a aucune — et impose pourtant une section « Alternatives considérées » aux documents futurs.

**Correction** : ajouter 3 à 5 alternatives motivées : rapports dans `review/` vs `reports/egm/<id>/` ;
revue consolidée unique vs 4–6 fichiers ; vérification d'empreinte manuelle vs CI ; un seul preset en
V1.

## 3. Majeurs

| ID | Constat | Source |
|---|---|---|
| C7-M1 | Le gabarit a une cardinalité contradictoire : six sections « plus » des sections OpenSpec non définies, avec doublons | structural 2, style M4 |
| C7-M2 | L'exception du titre anglais n'a pas d'autorité durable hors du change ; `AGENTS.md` absent du périmètre | structural 3 |
| C7-M3 | Le design n'obéit pas au gabarit qu'il impose (titres anglais, pas d'alternatives) | structural 4 |
| C7-M4 | « la table ci-dessus » ne désigne aucune table de relecteurs ; les huit noms ne sont pas cités | structural 5, style M1 |
| C7-M5 | `review.md` : structure imposée par le delta, absente du design ; renvoi cassé dans `tasks.md` | structural 7 |
| C7-M6 | Trois sources d'état pour les Blocker (design, delta, workflow) sans précédence | structural 8 |
| C7-M7 | Double autorité normative design/delta, et `tasks.md` écrit la règle dans le document qui prime | structural 10, design M8 |
| C7-M8 | Écart de périmètre : empreinte, registre Blocker, structure du gabarit et règle de preset ne sont pas dans « What Changes » | structural 11 |
| C7-M9 | Aucune analyse de sécurité/confidentialité, alors que le design part vers des modèles | structural 11 |
| C7-M10 | Propriété de `review.md` non définie ; agents de revue en lecture seule | design M1 |
| C7-M11 | Fraîcheur : aucun rapport ne porte l'empreinte qu'il a relue ; seule `design.md` est couverte | design M2 |
| C7-M12 | Cycle de vie OpenSpec (`validate --strict`, `archive`) des nouveaux artefacts non traité | design M5 |

## 4. Mineurs

Date sans format ; garde-fou « non vide + un titre » accepte un rapport tronqué ; placeholders
`<…>`/`NNN` non couverts par l'interdiction ; `egm-pilot.md` hors rapports canoniques ; liste
positionnelle « les quatre premiers » ; pas de H1 ; liste numérotée dans le gabarit ; `paths.templates`
à rappeler ; hiérarchie du scénario Blocker dans le delta.

## 5. Points conformes

- Noms de rapports exacts (6 / 4) conformes à la source EGM.
- Target Scope identique à `proposal.md`.
- `review/` et `review.md` constamment distingués.
- `paths.templates` respecté dans la décision de gabarit.
- Gate humain et neuf rubriques conservés.

## 6. Suite

Les quatre bloquants sont corrigeables sans architecture nouvelle : deux phrases pour la complétude
et le Blocker, un renommage de paramètre, une section d'alternatives. Une re-audit unique de l'étape 7
reste disponible après correction.
