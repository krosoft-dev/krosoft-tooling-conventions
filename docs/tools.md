# Conventions `tools/` et `.github/` — CI/CD et scripts

> Outillage hors code applicatif, tous repos et toutes stacks.

```
tools/
├── devops/
│   ├── build-pipeline.yml           # repos Azure DevOps : build + tests à chaque push sur main (sur GitHub : `.github/workflows/build.yml`)
│   ├── publish-pipeline.yml         # build des images et déploiement, environnements au choix
│   └── vars/
│       ├── vars.yml                 # variables communes à tous les environnements
│       └── vars-{projet}-{environnement}.yml
└── scripts/                         # scripts PowerShell lancés depuis la racine du repo
```
Un outil annexe qui a son propre code (petit serveur Node, agent...) va dans `tools/{nom-outil}/`, jamais dans `src/`.

## CI GitHub (`.github/`)
Pour les repos hébergés sur GitHub (organisation `krosoft-dev`) :
```
.github/
└── workflows/
    ├── build.yml                    # build (+ lint, type-check, tests) sur push et PR vers main
    └── publish.yml                  # packages uniquement : publication sur push vers main
CODEOWNERS                           # packages uniquement : `* @krosoft-dev`
```
- Les workflows n'ont pas de logique propre : un seul job qui `uses` un workflow réutilisable de
  `krosoft-dev/Krosoft.DevOps.GitHub` (`npm-build.yml`, `npm-publish.yml`...) `@main`, avec ses seuls paramètres
  `with:` (`run-lint`, `run-type-check`, `run-tests`). Une étape commune à plusieurs repos va dans ce repo, pas en local.
- `build.yml` est le contrôle des PR ; une option désactivée (`run-tests: false`...) reflète l'état réel du repo
  (pas de tests, lint pas encore propre), pas un contournement.
- Publication d'un package : `publish.yml` avec `permissions: id-token: write` (provenance npm), jamais de token
  en dur.
- Le déploiement d'une application reste dans `tools/devops/publish-pipeline.yml` (Azure DevOps) : GitHub fait
  le build et la CI, Azure DevOps déploie. Ce pipeline exclut de son déclencheur ce qui ne se livre pas
  (`**/*.md`, `docs/**`, `.github/**`, `.claude/**`, `tools/scripts/**`, `renovate.json`...).

## Pipelines Azure DevOps (`devops/`)
- Les pipelines n'ont pas de logique propre : ils `extends` un template partagé :
  `Infrastructure.DevOps` (repos Azure DevOps) ou `krosoft-dev/Krosoft.DevOps.AzureDevOps` (repos GitHub, via
  l'endpoint `github.com_krosoft-dev`), et ne passent que des paramètres (projets, images, environnements).
- Nom : `{Projet} - Build|Publish - $(Date:yyyy.MM.dd).$(BuildID)`.
- Variables chargées dans l'ordre : variables partagées du repo d'infra, puis `vars/vars.yml` du repo, puis
  `vars-{projet}-{environnement}.yml` par environnement déployé (`prefixEnvVariablesFile`).
- Une image par service déployé, nommée `{projet}.{service}` en minuscules (`projet.worker`), avec un check
  d'URL de santé après déploiement (`checkUrl` dans les vars d'environnement).
- Pas de secret dans les fichiers de variables : ils viennent des variable groups / service connections.

## Scripts (`scripts/`)
- PowerShell, nommés `{outil}_{action}.ps1` en minuscules, action en kebab-case (`ef_add-migration.ps1`).
  Exécutés depuis la racine du repo (chemins relatifs `./src/...`).
- Les paramètres propres au repo (contexte EF, projet, tables...) sont des variables en tête de script.
  Jamais de secret ni de chaîne de connexion en dur : les lire dans les user secrets ou une variable d'environnement.
- Bandeau `Write-Host` vert en entrée (titre de l'action) puis les paramètres utilisés, comme les scripts existants.
- Familles standard, à reprendre telles quelles quand elles s'appliquent :

| Famille | Scripts |
|---------|---------|
| Docker | `docker_up.ps1`, `docker_down.ps1` (compose de `src/docker-compose`, `--env-file .env`) |
| Tests .NET | `dotnet_test.ps1` (tests + rapport de couverture dans `TestResults/`) |
| EF Core (migrations dans le repo) | `ef_add-migration.ps1`, `ef_remove-migration.ps1`, `ef_update-database.ps1`, `ef_sql.ps1` |
| EF Core (schéma Supabase) | `ef_scaffold.ps1` (cf. `dotnet-supabase.md`) |
| Supabase | `supa_migration_{action}.ps1`, `supa_functions_{action}.ps1`, `supa_types_gen.ps1` |
| Renovate | `renovate.ps1` |

- Un script propre à un service tiers suit le même schéma (`cli_test_send.ps1`).
