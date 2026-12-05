# Rapport d'analyse — dépôt AI-DRIVEN-SDLC

> Analyse de l'état du dépôt, réalisée le **2026‑11‑20**.
> Toutes les valeurs sont mesurées sur le dépôt ; aucune estimation non sourcée.
> Sources : `sdlc.config.yaml`, `VERSION`, `docs/features.md`, `docs/architecture/architecture.md`,
> `docs/00-cadrage/brief.md`, `docs/suivi/state.json`, `openspec/`, `reports/summary.json`,
> `docs/journal/*.jsonl`, `docs/metrics/history.jsonl`, `docs/ops/runbook.md`, `git log/status`,
> `tools.sdlc.doctor()`, `tools.sdlc.check(all:true)`, `scripts/check_sync.py --all`.

## 1. Synthèse exécutive

**Verdict global : sain et fonctionnel — tracker vert.** Le dépôt est le framework SDLC
augmenté par agents IA (v0.1.0), accompagné d'une application de démonstration (Console SDLC)
et d'un plugin OpenCode (`ai-sdlc-tracker`). Il est en état opérationnel : tous les contrôles
CI sont verts (8/8 — `reports/summary.json` généré le 2026‑11‑20T13:52Z), la synchronisation
OpenSpec ↔ suivi est cohérente (63 tâches, exit 0) et la santé du SDLC indique « prêt »
(hook git installé).

Points clés :

- **Framework complet** : 13 étapes du SDLC couvertes, 18 skills, 8 profils de déploiement,
  5 outils de CI, 3 adaptateurs (Claude/Codex/OpenCode), 14 gabarits documentaires, installateur
  `bin/sdlc-install` (idempotent, `--dry-run`, `--upgrade`, `--uninstall`).
- **Avancement** : 46 tâches du chantier framework (lots L1–L11) + 17 tâches des 2 changes EGM
  (`egm-artifact-bridge-v1` 15, `egm-pilot-test` 2) — toutes `done` dans `state.json`.
- **Santé CI** : 8/8 verts — lint, typecheck, tests, couverture, sast, deps, secrets, build.
- **Qualité** : couverture globale 87 % (9 011 stmts / 1 201 miss) ; bandit 0 HIGH, 5 MEDIUM,
  20 LOW ; gitleaks clean ; build OK.
- **Dépendances** : `opentelemetry-api` 1.45.2 (CVE‑2026‑126360 corrigée).
- **Journal / métriques** : `runs.jsonl`, `deploys.jsonl`, `history.jsonl` vides → « non mesuré »,
  conforme au cadre (le framework ne « tourne » pas encore via la Console sur lui-même).
- **Travaux en cours** : 2 changes OpenSpec ouverts (`egm-artifact-bridge-v1` — spec gelée le
  2026‑11‑19 par `hkairi` ; `egm-pilot-test` — change de test, pilote EGM complet).

## 2. Structure du dépôt

```
AI-DRIVEN-SDLC/
├── AGENTS.md, CLAUDE.md, README.md, sdlc.config.yaml, sdlc.config.example.yaml, VERSION (0.1.0)
├── .sdlc/                 # espace de noms du framework (manifest.json, templates/, workflow-sdlc.md)
├── .agents/skills/<skill>/ # SOURCE UNIQUE des 18 skills (Codex/OpenCode ; Claude via lien)
├── .claude/skills -> ../.agents/skills
├── .opencode/, .github/    # adaptateurs / workflows CI
├── apps/console/           # Console SDLC (FastAPI + React/Vitest, migrations Alembic)
├── bin/                    # sdlc-install, sdlc_install_lib.py, plugin-sync-check
├── data/                   # données locales (sqlite)
├── docs/                   # documentation (voir § 2.1)
├── openspec/               # changes (ouverts + archivés) + specs + learnings
├── reports/                # sorties de ci.sh (non versionné)
├── scripts/                # ci.sh, check_*.py, generate_recette.py, handoff_check.py, ...
├── templates/              # docs/, ci/, deploy/, adapters/, handoff/, scripts/
└── tests/                  # e2e/, install/
```

### 2.1 Arborescence documentaire (`docs/`)

| Dossier | Contenu |
|---|---|
| `00-cadrage/` | `brief.md`, `exigences-nf.md`, `etat-des-lieux` (cahier des charges web + revues) |
| `architecture/` | `architecture.md`, `menaces.md`, `adr/` |
| `conception/` | `workflow-sdlc.md` (spec de référence), `tasks.md`, `workflow-sequence.md` |
| `ops/` | `runbook.md` (8 fiches) |
| `recette/` | `console-sdlc.md`, `accessibilite.md` |
| `incidents/`, `retro/`, `client/` | vides à l'exception de `2026-10-27.md` (retro, client) |
| `journal/` | `runs.jsonl`, `deploys.jsonl` (0 octet), `reports/` |
| `metrics/` | `indicateurs.md`, `history.jsonl` (0 octet) |
| `suivi/` | `state.json` (état de référence), `console.json`, `traceability.yaml` |
| (racine) | `features.md`, `mockup-*.html`, `rapport-*.html/.md`, `suivi-*.html`, `workflow-sdlc.png` |

## 3. Composants

### 3.1 Framework (cœur)

- **Spécification de référence** : `.sdlc/workflow-sdlc.md` (314 lignes, 13 sections, v0.1.0).
- **Configuration** : `sdlc.config.yaml` (v1, workflow 0.1.0) — projet `AI-DRIVEN-SDLC`, `kind: existing`,
  stack `[python, fastapi, react, typescript, sqlite]`, orchestrateur `opencode`, exécutants `[opencode]`,
  `confidentiality: client`, `providers_allowed: [opencode-go]`, CI `github-actions` (`integrate`), couverture ≥ 80 %.
- **Rôles & modes** : agents `implementer` / `reviewer` / `doc-writer` / `spec-challenger` par outil
  (Claude/Codex/OpenCode), contraints par listes d'outils (pas par les skills).
- **Installateur** : `bin/sdlc-install` (Python 3.9+, standard library) — espace `.sdlc/`, manifeste sha256,
  `--dry-run`, idempotence, `--upgrade`, `--uninstall`, fusion non destructive (`AGENTS.md`, `CLAUDE.md`,
  `.gitignore`), détection de conflits de skills.

### 3.2 Skills (18)

`.agents/skills/<nom>/SKILL.md` : `adr`, `cadrage`, `change-request`, `changelog`, `ci-setup`,
`client-report`, `deploy-procedure`, `etat-des-lieux`, `hotfix`, `metrics`, `recette`, `retro`,
`runbook`, `sdlc-init`, `spec-review`, `suivi-projet`, `suivi-taches`, `tdd`.

### 3.3 Gabarits et CI

- `templates/docs/` — 14 gabarits documentaires (brief, ADR, runbook, recette, change-request, incident,
  retro, client-report, release-notes, menaces, etc.).
- `templates/ci/` — 5 outils (`github-actions`, `gitlab-ci`, `forgejo-actions`, `jenkins`, `none`).
- `templates/deploy/` — 8 profils (`vps-compose`, `kubernetes`, `paas`, `static`, `serverless`, `mobile`,
  `package`, `on-prem`).
- `templates/adapters/` — 3 adaptateurs (Claude/OpenCode/Codex) + plugin OpenCode (`ai-sdlc-tracker`).
- `templates/handoff/` — contrat de passation (input.md, report.schema.json).
- `scripts/ci.sh` — seul définition des contrôles ; contrat de sortie dans `reports/`.

### 3.4 Console SDLC (application de démonstration dogfooding)

- `apps/console/` — FastAPI + React/Vitest, migrations Alembic (0013 → 0020), schéma Pydantic,
  services (gates, qualité, sécurité, équipe, processus, revue, suivi, traceability, etc.).
- `docs/00-cadrage/brief.md` — « Console SDLC » : application web locale qui rassemble les sources
  (`state.json`, `openspec/`, `reports/`, `journal/`, ADR, runbook) et calcule les gates.

### 3.5 Plugin OpenCode `ai-sdlc-tracker`

- 7 outils (lecture `state.json`, règle « relecteur ≠ auteur »), version 0.2.1, copie distribuée dans
  `templates/adapters/opencode/plugins/ai-sdlc-tracker/` (25 fichiers).
- `bin/plugin-sync-check` (24 fichiers) — contrôle de dérive gabarit → installation.

## 4. État d'avancement

### 4.1 Chantier framework (`docs/suivi/state.json`)

- Feature `framework` — 46 tâches, 11 lots (L1–L11), toutes `done` ; phases cadrage, plan, impl,
  validation, déploiement, clôture à `done`.
- Validation : 162 tests OK sur 7 suites (audit 2026‑10‑27), critères des 37 tâches vérifiés,
  revue croisée par lot (3 lots renvoyés en correction).
- Publication : commit et push par l'utilisateur le 2026‑10‑27 ; pilote validé
  (28 install + 26 e2e + 87 skills + 81 plugin verts).

### 4.2 Changes OpenSpec

| Change | Statut | Remarque |
|---|---|---|
| `egm-artifact-bridge-v1` | ouvert (spec gelée 2026‑11‑19 par `hkairi`) | 15 tâches `done` ; verdict « prêt pour spec_freeze » ; 11 majeurs + 18 mineurs de dette acceptée |
| `egm-pilot-test` | ouvert (change de test) | 2 tâches `done` ; état EGM `complet` (run `r1`, 4 rapports, 7 relecteurs) |
| `2026-10-26-ai-sdlc-tracker-state-json` | archivé | — |
| `2026-10-26-check-sync-state-json` | archivé | — |
| `2026-10-27-console-sdlc` | archivé | « Complete » |
| `2026-10-27-tracker-ui-reports` | archivé | — |

- Specs OpenSpec : 9 (`agent-handoff`, `console-core`, `console-ops`, `console-quality`,
  `console-review`, `console-team-process`, `sdlc-learnings`, `sdlc-tracking`,
  `sdlc-verification-environment`).
- Learnings : 6 (L‑0001 … L‑0006) + README.

### 4.3 Corrections appliquées (suite du rapport d'analyse SDLC)

| Correction | État | Résultat |
|---|---|---|
| A — désynchronisation `state.json` ↔ tasks.md (2 changes) | ✅ | Features ajoutées ; `check_sync --all` → exit 0 (63 tâches) |
| B — échec traceability/tests (console-sdlc tasks.md manquant) | ✅ | Chemins de `test_traceability.py` → archive `2026-10-27-console-sdlc` ; `Ran 5 tests — OK` |
| C — CVE opentelemetry-api (1.45.1 → 1.45.2) | ✅ | `deps pass` |
| D — hook git (`git config core.hooksPath .gghooks`) | ✅ (humain) | doctor : « prêt » |
| E — contradiction `egm-artifact-bridge-v1/tasks.md` (2.4/2.5) | ✅ (humain) | tranché ; `check_sync --all` toujours OK |
| Restyle des trackers vers `mockup-framework.html` | ✅ | gabarits + `docs/suivi-console.html` + `docs/suivi-framework.html` régénérés |

## 5. Santé du dépôt

### 5.1 Contrôles (rapport `docs/rapport-sdlc-analyse.html`)

- `tools.sdlc.doctor()` : **prêt** (v0.2.1, config active, 2 changes ouverts, baseline absente,
  hook git `.gghooks`).
- `tools.sdlc.check({all: true})` : **OK** — sync OK, 63 tâches.
- `scripts/check_sync.py --all` : exit 0.

### 5.2 CI (`reports/summary.json` — généré 2026‑11‑20T13:52Z)

| Contrôle | Résultat |
|---|---|
| lint | pass |
| typecheck | pass |
| tests | pass |
| coverage | pass |
| sast | pass |
| deps | pass |
| secrets | pass |
| build | pass |

- `failed: []`, `passed: true`, `CI_EXIT=0` — « tous les contrôles sont verts ».
- Couverture : 87 % (9 011 stmts / 1 201 miss) — `reports/coverage/report.txt` (TOTAL).
- SAST : bandit 0 HIGH, 5 MEDIUM, 20 LOW (`reports/security/bandit.json`).
- Secrets : gitleaks clean (`reports/security/gitleaks.json`).
- Dépendances : `opentelemetry-api` 1.45.2 (CVE‑2026‑126360 corrigée).

### 5.3 Tests

- suivi-taches : 35 tests OK (`Ran 35 tests — OK`).
- e2e (racine) : 34 tests OK (`Ran 34 tests — OK`).
- suivi-projet : 33 tests OK (`Ran 33 tests — OK`).
- Plugin OpenCode `ai-sdlc-tracker` : 81 tests + typecheck (`tsc --noEmit`) OK (audit 2026‑10‑27).

### 5.4 Journal / métriques

- `docs/journal/runs.jsonl`, `deploys.jsonl`, `docs/metrics/history.jsonl` : 0 octet → « non mesuré »,
  conforme au cadre (le framework ne « tourne » pas encore via la Console sur lui-même).
- `docs/metrics/indicateurs.md` : indicateurs d'avancement/qualité mesurés ; coûts/délais non mesurés.

## 6. Activité récente (git)

- 13 commits au total ; les 2 derniers (2026‑11‑20) portent sur l'EGM (« Adding support to EGM »,
  « aligner la documentation sur le pont d'artefacts »), puis 2026‑10‑27 (« Better filtering of phases »,
  « Add template + reporting », « Hardening the workflow CI », « Hardening the workflow »).
- État du working tree (lecture seule) :
  - `M .agents/skills/suivi-taches/assets/template.html`
  - `M .agents/skills/suivi-taches/assets/template-multi.html`
  - `M apps/console/tests/test_traceability.py`
  - `M docs/suivi-console.html`
  - `M docs/suivi-framework.html`
  - `M docs/suivi/state.json`
  - `?? docs/rapport-sdlc-analyse.html` (nouveau — à committer par l'humain)

## 7. Points d'attention / recommandations

1. **Commits** : les modifications ci-dessus sont non committées — gestion par l'humain
   (`AGENTS.md` : Git réservé à l'humain).
2. **Dossier hook git** : `ls -d .githooks` renvoie « No such file or directory » — doctor signale « prêt »
   (config `core.hooksPath = .gghooks`) — si le hook doit être effectivement actif, création du dossier
   par l'humain.
3. **Archivage des changes EGM** : `egm-artifact-bridge-v1` et `egm-pilot-test` sont ouverts ;
   archiver (`openspec archive`) en fin de chantier (conforme audit §4.6 pour `console-sdlc`).
4. **Version** : framework 0.1.0 (`VERSION`), plugin 0.2.1 — les 2 changes EGM (gelés le 2026‑11‑19)
   pourront être archivés une fois les tâches 2.4/2.5 de `egm-artifact-bridge-v1` réellement exécutées
   (le tasks.md dit « restent à exécuter » alors qu'elles sont cochées — contradiction tranchée par
   l'humain).
5. **Journal / métriques** : restent vides (« non mesuré ») — attendu tant qu'aucun run réel n'est
   journalisé ; à ne pas remplir artificiellement.
6. **Rapport d'analyse** : `docs/rapport-sdlc-analyse.html` (généré le 2026‑11‑20) — état final
   A‑E, à mettre à jour si de nouvelles évolutions sont apportées.

## 8. Annexes — sources lues

| Source | Contenu repris |
|---|---|
| `sdlc.config.yaml` | Projet, agents, CI, qualité, chemins |
| `VERSION` (racine), `.sdlc/VERSION` | 0.1.0 (racine) ; plugin 0.2.1 (doctor) |
| `docs/features.md` | 18 skills, 13 étapes, 3 outils d'agents |
| `docs/architecture/architecture.md`, `menaces.md`, `adr/` | Structure, flux, menaces STRIDE |
| `docs/00-cadrage/brief.md` | Console SDLC — problème, objectifs |
| `docs/suivi/state.json` | 3 features, 63 tâches, lots L1–L11 |
| `openspec/changes/*`, `openspec/specs/*`, `openspec/learnings/*` | 2 changes ouverts, 4 archivés, 9 specs, 6 learnings |
| `reports/summary.json` (2026‑11‑20T13:52Z) | 8/8 pass |
| `reports/coverage/report.txt`, `reports/junit/unittest.xml`, `reports/security/pip-audit.json`, `bandit.json`, `gitleaks.json` | Couverture 87 %, CVE corrigée, SAST, secrets |
| `docs/journal/runs.jsonl`, `deploys.jsonl`, `docs/metrics/history.jsonl` | 0 octet |
| `docs/ops/runbook.md`, `docs/recette/*`, `docs/metrics/indicateurs.md` | Runbook (8 fiches), recette, indicateurs |
| `git log --oneline -15`, `git status --short` | Activité, working tree |
| `tools.sdlc.doctor()`, `tools.sdlc.check(all:true)`, `scripts/check_sync.py --all` | Santé, synchronisation |

---

*Markdown est la source ; ce rapport est rédigé en Markdown (conforme au principe « Markdown = source, HTML = rendu »).*
