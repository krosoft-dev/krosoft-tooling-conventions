# Conventions `tools/` — pipelines et scripts

> Outillage hors code applicatif, tous repos et toutes stacks.

```
tools/
├── devops/
│   ├── build-pipeline.yml           # .NET : build + tests à chaque push sur main
│   ├── publish-pipeline.yml         # build des images et déploiement, environnements au choix
│   └── vars/
│       ├── vars.yml                 # variables communes à tous les environnements
│       └── vars-{projet}-{environnement}.yml
└── scripts/                         # scripts PowerShell lancés depuis la racine du repo
```
Un outil annexe qui a son propre code (petit serveur Node, agent...) va dans `tools/{nom-outil}/`, jamais dans `src/`.

## Pipelines (`devops/`)
- Azure DevOps. Les pipelines n'ont pas de logique propre : ils `extends` un template du repo d'infrastructure
  partagé et ne passent que des paramètres (projets, images, environnements).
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
