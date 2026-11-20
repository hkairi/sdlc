# Revue — egm-artifact-bridge-v1

| Champ | Valeur |
|---|---|
| Moteur | egm + spec-review |
| Preset | feature_spec |
| Revue initiale | 2026-11-18 |
| Corrections | 2026-11-19 |
| Verdict de revue | **prêt pour `spec_freeze`** |
| Gate `spec_freeze` | **prononcé le 2026-11-19 par `hkairi`** |

## Base du verdict

Revue bornée du 2026-11-19, puis micro-vérification ciblée. Règle appliquée : seules comptent une
correction qui ne tient pas ou une régression introduite ; tout autre constat est de la dette
tracée.

| ID | Constat | Correction | Statut |
|---|---|---|---|
| BL-1 | Le scénario « Rapport absent ou invalide » exigeait un titre Markdown, alors que `comprehension_report.md` commence par des libellés en gras ; le pilote `complet` était impossible. | WHEN : « ni titre Markdown ni ligne de libellé en gras (`**…**`) ». Tâche 2.1 : rapport de compréhension réel valide, fichier blanc invalide. | **résolu** |
| BL-2 | Périmètre « cinq fichiers source » contre tâche 1.9 (version, `.sdlc/VERSION`, manifeste, CHANGELOG). | Table de release : `VERSION`, `.sdlc/manifest.json`, `CHANGELOG.md` (créé si absent) ; `.sdlc/VERSION` recopié à l'installation. Tâches 1.5 et 1.9 alignées. | **résolu** |
| BL-3 | « Le modèle appartient à `providers_allowed` » était insatisfiable : la liste contient des fournisseurs. | `provider(model_id) ∈ providers_allowed` ; `confidentiality: restreint` refusé en V1. Design, corps de l'exigence et scénario alignés. | **résolu** après correction du corps normatif |

Aucune régression retenue.

## Dette — majeurs

Ouverts, non bloquants par décision explicite. À traiter avant ou pendant l'implémentation.

1. Le parcours documenté de l'étape 3 n'a pas de scénario complet (seule l'exception §2.9 en a un).
2. `egm-resolve` peut modifier `design.md` en cours de run ; l'attestation finale ne garantit pas la
   révision relue.
3. Le gabarit statique ne peut pas contenir et omettre conditionnellement
   `## Detailed Implementation Plan` ; « aucun titre supplémentaire » interdirait le titre de plan.
4. La trace du consentement modèle manque dans le gabarit et la spec.
5. Les liens ajoutés automatiquement par EGM échappent au refus des secrets.
6. La fraîcheur n'a pas de scénario pour un fichier de contexte ou un rapport modifié.
7. La responsabilité d'écriture de `review.md` (orchestrateur vs skill) n'est pas tranchée.
8. L'impact de mise à jour n'a pas d'exigence propre dans le delta.
9. Les chemins `docs/` sont codés en dur au lieu de `paths.docs`.
10. `proposal.md` n'énumère pas les fichiers de release dans son impact.
11. Le critère de validité d'un rapport n'a pas de plancher de contenu : un placeholder `**…**`
    passerait `complet`.

## Dette — mineurs

18 constats, dont : `review/` vs `review/<run>/`, `uninterrupted` sans titre, faux positifs de
détection (`Severity: Major — no Blocker`), reprise après run incomplet, concordance
`Reviewer Status`, identifiants inter-runs, « copier » vs registre, capacités vides du proposal,
pilote sans preset ni chemin complet, rollback après pilote, rétention ADR-006, taille embarquée du
tableau de bord, format du rapport consolidé sans H1, « titre Markdown » non défini dans le delta,
action `modify` sur `.sdlc/manifest.json`.

## Références complémentaires EGM

- État : `non exécuté` pour ce change.
- Contrats EGM relus : `agents/comprehension.md` (libellés en gras, sans H1), `agents/synthesizer.md`
  (`Severity`), `skills/egm-review/SKILL.md` (presets, liens automatiques, remédiation en session,
  rapport consolidé).
- Aucun rapport EGM n'est requis : la revue porte sur la conception.

## Journal

| Date | Événement |
|---|---|
| 2026-11-18 | Revue complète : 3 bloquants, 9 majeurs, 12 mineurs. |
| 2026-11-19 | Correction BL-1, BL-2, BL-3 ; décision de traiter le reste en dette. |
| 2026-11-19 | Revue bornée : BL-1 et BL-2 résolus, BL-3 partiel (corps normatif). |
| 2026-11-19 | Corps de l'exigence corrigé ; micro-vérification : **prêt pour `spec_freeze`**. |
| 2026-11-20 | Alignement de la section « Gate » du design sur le refus de `confidentiality: restreint` (correction de cohérence, sans changement de périmètre). |

## Décision de gate

| Champ | Valeur |
|---|---|
| Décision | **`spec_freeze` prononcé** |
| Responsable | `hkairi` |
| Date | 2026-11-19 |
| Base | Revue du 2026-11-18, corrections du 2026-11-19, revue bornée et micro-vérification du 2026-11-19 |
| Bloquants | 3, tous corrigés et vérifiés |
| Dette acceptée | 11 majeurs et 18 mineurs, listés ci-dessus |

Décision : la spécification est gelée. L'implémentation des tâches P1 puis P2 peut démarrer. La dette
acceptée ne dispense pas de la traiter ; elle ne bloque plus le démarrage. Toute modification du
design, du delta ou des tâches après cette date exige un nouveau passage de revue et une nouvelle
décision de gate.

## Verdict

**Prêt pour `spec_freeze`** au sens de la revue ; gate prononcé par `hkairi` le 2026-11-19.
