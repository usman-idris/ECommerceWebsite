# ECommerceWebsite

Despite the repository name, the current code is an ASP.NET Core MVC and Identity starter scaffold. It includes the default welcome/privacy pages and identity configuration, but does not currently implement a product catalogue, shopping cart, checkout, or order management.

## Current contents

- ASP.NET Core MVC home, privacy, and error pages.
- ASP.NET Core Identity UI and Entity Framework Core persistence.
- SQL Server provider and an initial Identity schema migration.
- Account configuration requires confirmed accounts.

## Technology and prerequisites

- .NET 6 SDK
- SQL Server
- Git
- The EF Core CLI tool (`dotnet-ef`) to apply migrations

The project targets .NET 6 and uses ASP.NET Core Identity and Entity Framework Core 6.

## Configure and run

From the repository root:

```bash
dotnet restore ECommerceWebsite.sln
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your-local-sql-server-connection-string>" --project ECommerceWebsite/ECommerceWebsite.csproj
dotnet ef database update --project ECommerceWebsite/ECommerceWebsite.csproj --startup-project ECommerceWebsite/ECommerceWebsite.csproj
dotnet run --project ECommerceWebsite/ECommerceWebsite.csproj
```

Set the connection string for a local SQL Server instance before applying the migration. Keep database credentials in User Secrets or an environment variable; do not commit them to the repository. The database migration creates the Identity schema.

## Project structure

- `ECommerceWebsite/Controllers` — MVC controllers
- `ECommerceWebsite/Views` — MVC views
- `ECommerceWebsite/Areas/Identity` — Identity UI area
- `ECommerceWebsite/Data` — EF Core context and migrations
- `ECommerceWebsite/ECommerceWebsite.csproj` — project target and dependencies

## Project status and testing

This is an early web application scaffold. Commerce features are not present in the current source. No automated test project is included in the solution. Build and test commands were not run during this README review.

## License

See [LICENSE](LICENSE) for the repository's license terms.
