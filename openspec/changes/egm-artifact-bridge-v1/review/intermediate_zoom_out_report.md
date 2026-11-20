# Rapport Zoom Out intermédiaire — étape 8

- **Cible** : `openspec/changes/egm-artifact-bridge-v1/design.md` (212 lignes)
- **Preset** : `feature_spec`
- **Relecteur** : `egm-zoom-out`, rapports des étapes 5, 6 et 7 en contexte
- **Statut** : complet (la vérification de réutilisation est partielle : le dépôt source est hors du périmètre de lecture).

## 1. Verdict

Le problème racine reste traité : revue facultative et séparée, rapports conservés avec le change,
gate humain. Les durcissements demandés (runs séparés, `Step` obligatoire, titres français,
alternatives) sont justifiés.

En revanche, l'attestation et la fraîcheur ont été empilées couche par couche et forment désormais
le cœur du document : 4 tableaux, une vingtaine de champs, trois énoncés de la règle Blocker. Le
design passe de 94 à 212 lignes en quatre étapes. Plusieurs champs ne sont lus par aucune règle.

## 2. Bloquant

### ZI-B1 — La fraîcheur s'appuie sur une date qui n'est pas consignée

La clause « un rapport dont la date de capture précède celle d'un fichier de contexte est périmé »
exige une date de capture par rapport ; le tableau des rapports ne porte que `Rapport | sha256`.
La donnée nécessaire n'existe pas. **Correction** : ajouter la colonne de date, ou supprimer la
clause et ne garder que l'égalité des hash.

## 3. Majeurs

| ID | Constat | Correction |
|---|---|---|
| ZI-M1 | « le dernier run » n'est jamais défini : `r1` et `r2` coexistent, le gate peut valider `r1` | nommer « le run de rang le plus élevé » dans les conditions 2 et 5 et la fraîcheur |
| ZI-M2 | le format `Severity: Blocker` n'est pas celui des personas ; aucun identifiant n'est produit | détecter la valeur de sévérité, définir la convention d'identifiant, ou supprimer la colonne |
| ZI-M3 | les « chemins lus » restent invérifiables ; l'interface ne montre pas les lectures | citer une source (trace), ou déclarer `non mesuré` et retirer la condition |
| ZI-M4 | contexte vide ⇒ `incomplet` contredit « entrées facultatives » | exiger au moins une entrée, ou autoriser `GoldfishContext: aucun` attesté |
| ZI-M5 | attestation surdimensionnée : 4 tableaux, dates par fichier, provenance | réduire à un tableau `chemin \| rôle \| sha256` + une ligne de provenance |
| ZI-M6 | le design a sept sections, le gabarit en impose six | intégrer le périmètre en sous-section ou corriger le décompte |
| ZI-M7 | résidus delta : `egm-run.md` sans `<run>` ; l'arrêt sur désaccord `Step`/split a disparu | aligner le delta et rétablir l'arbitrage |

## 4. Mineurs

Condition 1 morte ; double empreinte de la cible ; « liste effective » non reportée ; règle Blocker
énoncée trois fois ; format d'horodatage UTC vs décalage ; `egm-pilot.md` non défini.

## 5. Réponse à la question

Les correctifs ont introduit un bloquant et quatre contrats incohérents, dont trois sont des effets
de bord du durcissement de l'attestation. Le problème racine est visé, mais la solution a dérivé
d'une trace vers un protocole de preuve. Version minimale défendable : preset, cible avec hash et
date, liste effective des fichiers lus avec hash, rapports avec hash, relecteurs lancés/terminés, et
**un seul** critère de fraîcheur (égalité de hash).

## 6. Suite

Plafond de re-audit de l'étape 8 disponible. Le bloquant et les majeurs de simplification sont à
trancher avant le gate.
