# 02.02-update-packages: Update NuGet packages to supported 10.x versions

## Objective
Update NuGet packages (Microsoft.Extensions.Logging.Debug) to versions that support .NET 10.0.

## Done when
1. PackageReference for Microsoft.Extensions.Logging.Debug updated to 10.0.8.
2. Solution builds with zero errors and warnings fixed.

## Steps
1. Modify RaceDayCompanion.csproj package version.
2. Run dotnet restore and build.
3. Fix any API or compile issues introduced by package updates.

