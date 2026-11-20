# Revue consolidée — change egm-artifact-bridge-v1

- **Cible** : `openspec/changes/egm-artifact-bridge-v1/design.md` (212 lignes)
- **Preset** : `feature_spec` — étapes 5, 6, 7, 8 ; arrêt avant l'étape 9
- **Relecteurs** : `egm-zoom-out`, `egm-inventive-catalyst`, `egm-comprehension`, `egm-design`, `egm-structural`, `egm-style`
- **Statut** : **revue conclue**. Aucune exécution EGM supplémentaire n'est lancée.

## 1. Verdict

Le change retient la bonne architecture : un pont par artefacts, sans fusion des agents, avec
`spec-review` et le gate humain conservés. Les quatre passes de revue ont corrigé les défauts
structurels (Target Scope, glossaire, alternatives, `Step` unique, runs séparés).

La revue se conclut toutefois avec des réserves non levées : **1 bloquant et 7 majeurs** à
l'étape 8. Le design n'est pas déclaré prêt pour `spec_freeze` ; la décision reste au responsable
humain du gate.

## 2. Parcours de revue

| Étape | Constat initial | Résolution | Résiduel |
|---|---|---|---|
| 5 | 2 bloquants : Target Scope absent, pas de lien révision/gel | corrigés et re-vérifiés | 3 majeurs reportés |
| 6 | 6 bloquants d'auto-contenance | glossaire, exemple, liste des rapports | 4 majeurs reportés |
| 7 | 4 bloquants : complétude circulaire, Blocker neutralisé, `Step`/preset, alternatives | corrigés (attestation, effet Blocker, `Step`, alternatives) | 3 bloquants de contrat relevés en re-audit, corrigés ensuite |
| 8 | — | — | **1 bloquant + 7 majeurs** |

## 3. Constats résiduels (étape 8)

### Bloquant — ZI-B1 résolu

**Résolu le 2026-11-18.** La fraîcheur repose désormais uniquement sur l'égalité des sha256 :
`review/<run>/egm-run.md` consigne le sha256 de la cible, des fichiers du `GoldfishContext` et des
rapports ; la comparaison utilise l'attestation du run de rang le plus élevé ; aucune comparaison de
dates, donc un fichier recopié sans changement de contenu reste frais. `review.md` ne recopie plus
l'empreinte : il renvoie à l'attestation qui fait foi.

### Majeurs

**Résolus le 2026-11-18 :**

1. Run de référence : la fraîcheur utilise le run de rang le plus élevé (`r2` sinon `r1`).
2. Blocker : détection sur la valeur de sévérité des personas ; identifiants `ZO/CO/CR/IZ/IR/CS-NN`.
3. Lectures : attestées et déclarées `non mesuré` ; elles ne conditionnent plus `complet`.
4. Contexte vide : `GoldfishContext` exige au moins une entrée, sinon la session ne démarre pas.

**Résolus le 2026-11-18 (suite) :**

5. Attestation simplifiée : un seul tableau `Chemin | Rôle | sha256` et une ligne de provenance.
6. Design aligné sur les six sections du gabarit ; le périmètre est une sous-section de Conception.
7. Pré-contrôle `Step`/split rétabli ; delta aligné (`<run>`, lectures `non mesuré`, arbitrage par
   l'orchestrateur).

Aucun majeur de l'étape 8 ne reste ouvert.

## 4. Ce qui est solide

- Séparation des agents et échange par rapports Markdown.
- Cinq fichiers source bornés ; sorties du change distinguées.
- Noms de rapports et relecteurs conformes au bundle EGM.
- `Step` comme source unique du preset.
- Runs séparés (`r1`, `r2`) préservant l'historique.
- Gate `spec_freeze` humain, `spec-review` en lecture seule.

## 5. Recommandation

ZI-B1 et les sept majeurs de l'étape 8 sont résolus dans le design et le delta. Le change est prêt à
être soumis au gate `spec_freeze` : la décision reste au responsable humain, qui peut demander une
relecture du diff ou une exécution pilote avant de geler.

Aucun fichier source du framework n'a été modifié. Les rapports de revue sont conservés dans
`review/` avec le change.

## 6. Traçabilité

`zoom_out_report.md` (5), `comprehension_report.md` (6), `critic_report.md` (7),
`intermediate_zoom_out_report.md` (8), avec leurs versions antérieures `*.v1.md`. Le présent
document clôt la revue.
