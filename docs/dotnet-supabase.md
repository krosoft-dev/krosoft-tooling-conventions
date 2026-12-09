# Conventions .NET + Supabase

> Complément de `dotnet.md` pour les backends .NET adossés à une base **Supabase** partagée avec des fronts.

## Schéma et migrations
- Le schéma appartient à Supabase : **jamais de migrations EF Core** dans le backend (pas de `Migrations/`, pas de
  `dotnet ef migrations add`, pas de `Database.Migrate()`).
- Les migrations sont des fichiers SQL Supabase (`supabase/migrations/{yyyyMMddHHmmss}_{slug}.sql`), écrites dans un
  seul repo désigné (indiqué dans le CLAUDE.md du projet). Les autres repos qui partagent la base n'en écrivent pas :
  ils recopient l'historique pour rester alignés.
- Un changement de schéma suit l'ordre : migration SQL, puis alignement des entités et des configurations EF Core
  dans le backend, dans la même livraison.

## Mapping EF Core
- Entités et configurations alignées sur le schéma réel, à la main ou par scaffold (`dotnet ef dbcontext scaffold`
  sur les seules tables concernées, dans un dossier temporaire, puis report de ce qui est utile).
- Noms SQL en `snake_case` déclarés explicitement : table dans le constructeur de `EntityTypeConfiguration<T>("lots")`,
  colonnes via `HasColumnName`, clés et index avec leur nom Postgres (`HasName("lots_pkey")`, `HasIndex(..., "idx_...")`).
- Valeurs par défaut générées par la base déclarées avec `HasDefaultValueSql` (`gen_random_uuid()`, `now()`).
- Fabrique design-time : `PostgreSqlDesignTimeDbContextFactory<TContext>` de `Krosoft.Extensions.Data.EntityFramework.PostgreSql`.
- Les règles d'accès (RLS, policies, triggers) vivent dans les migrations SQL ; le backend se connecte avec un rôle
  qui les contourne et applique lui-même le filtrage métier (tenant, droits).

## Authentification
- Les API appelées par les fronts valident le JWT émis par Supabase Auth : `AddJwtAuthorityAuthentication`, avec
  `JwtAuthoritySettings:Authority` = `https://{project-ref}.supabase.co/auth/v1`.

## Secrets
- Chaîne de connexion et secrets partagés avec les fronts (clés de chiffrement...) hors du code versionné : user
  secrets en local, variables d'environnement en déploiement. Jamais dans `appsettings.json` ni dans un script.

## Tests
- Toujours EF Core in-memory (cf. `dotnet.md`) : les tests ne touchent jamais la base Supabase.
