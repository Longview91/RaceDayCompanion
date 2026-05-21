What changed
- Updated RaceDayCompanion.csproj TargetFrameworks from net8.0-* -> net10.0-*
- Updated PackageReference Microsoft.Extensions.Logging.Debug 8.0.1 -> 10.0.8

Build & validation
- Ran dotnet build. Build failed due to environment/tooling issues (see errors below).

Errors encountered
1. Android SDK not found (XA5300). Recommendation: install Android SDK or set AndroidSdkDirectory MSBuild property for CLI builds.
2. Missing MAUI package versions: PackageReference items Microsoft.AspNetCore.Components.WebView.Maui, Microsoft.Maui.Controls, Microsoft.Maui.Controls.Compatibility have no explicit versions because they rely on a $(MauiVersion) property not defined in this environment. Recommendation: ensure Maui SDK/workloads are installed or define MauiVersion in Directory.Build.props or the project.
3. Missing workload: maui-android (NETSDK1147). Recommendation: run 'dotnet workload restore' after installing required SDKs/workloads.

Next steps (recommended)
1. On your machine, install .NET 10 SDK workloads for MAUI and Android, and the Android SDK. See: https://aka.ms/dotnet-maui-install and https://aka.ms/dotnet-android-install-sdk
2. Run: dotnet workload restore
3. Run: dotnet restore && dotnet build
4. If build still reports missing $(MauiVersion), set a MauiVersion MSBuild property or ensure Directory.Build.props from MAUI templates is present.
5. After successful build, proceed to 02.02-update-packages to update remaining NuGet packages and finalize the upgrade.

Notes
- I did not commit changes (git not available in this environment). Please commit the changes locally or let me know how you want commits handled.

Timestamp: 2026-05-19
