# Revue — egm-pilot-test

> Change de test. Ce fichier ne porte pas de revue SDLC : il consigne l'état EGM et le registre
> des constats bloquants produits par le pilote de la tâche 2.4 de `egm-artifact-bridge-v1`.
> Aucun gate n'est demandé pour ce change.

## Références complémentaires EGM

| Élément | Valeur |
|---|---|
| État EGM | **complet** |
| Preset | `feature_spec` |
| Run de référence | `r1` |
| Rapports attendus | `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md`, `intermediate_zoom_out_report.md` |
| Rapports présents | les quatre |
| Rapports manquants ou invalides | aucun |
| Attestation | `review/r1/egm-run.md` — fait foi pour les empreintes |
| Fraîcheur | vérifiée le 2026-11-19 par l'orchestrateur, résultat `complet` |
| Relecteurs terminés | 7 sessions, dont 2 écartées puis rejouées |

L'état `complet` suit le scénario normatif de `egm-artifact-bridge-v1` : preset connu, quatre
rapports présents, non vides, portant un titre ou un libellé en gras, relecteurs requis terminés.

La condition 5 du design du pont — « aucun Blocker sans ligne complète » — n'est **pas** satisfaite :
la cible de test est volontairement imparfaite et ses constats n'ont pas été corrigés. C'est une
divergence entre le design et le scénario normatif, relevée par le pilote.

## Registre des constats bloquants

| Rapport | Run | Identifiant | Constat | Traitement | Date | Acceptation du responsable du gate |
|---|---|---|---|---|---|---|
| `zoom_out_report.md` | r1 | ZO-02 | Le prédicat `complet` ne peut pas échouer sur le risque testé | ouvert | 2026-11-19 | aucune |
| `zoom_out_report.md` | r1 | ZO-13 | Empreintes « recalculables » sans procédure | ouvert | 2026-11-19 | aucune |
| `comprehension_report.md` | r1 | CO-01 | Les quatre rapports attendus ne sont jamais nommés | ouvert | 2026-11-19 | aucune |
| `comprehension_report.md` | r1 | CO-02 | Le mécanisme de session EGM est supposé connu | ouvert | 2026-11-19 | aucune |
| `critic_report.md` | r1 | CR-01 | §6 ne traite ni les mitigations ni la sécurité | ouvert | 2026-11-19 | aucune |
| `critic_report.md` | r1 | CR-02 | Le déroulé du pilote n'est pas reproductible | ouvert | 2026-11-19 | aucune |
| `critic_report.md` | r1 | CR-03 | Le périmètre autorisé contredit les livrables exigés | ouvert | 2026-11-19 | aucune |
| `intermediate_zoom_out_report.md` | r1 | IZ-01 | Trois stages, zéro correction : la cible n'est pas déployable | ouvert | 2026-11-19 | aucune |
| `intermediate_zoom_out_report.md` | r1 | IZ-02 | La cible porte du mode opératoire | ouvert | 2026-11-19 | aucune |
| `intermediate_zoom_out_report.md` | r1 | IZ-03 | Le prédicat est aveugle aux ajouts de fichiers | ouvert | 2026-11-19 | aucune |

Ces constats portent sur le change de test, pas sur le pont. Ils ne conditionnent pas la clôture du
pilote ; ils expliquent pourquoi la cible ne doit pas servir de modèle.
