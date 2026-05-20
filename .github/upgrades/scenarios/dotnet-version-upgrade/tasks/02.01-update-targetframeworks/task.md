# 02.01-update-targetframeworks: Update TargetFrameworks to net10.0 variants

## Objective
Update project TargetFrameworks from net8.0-* to net10.0-* and add net10.0-windows where applicable.

## Done when
1. Project file TargetFrameworks updated to net10.0-android;net10.0-ios;net10.0-maccatalyst and conditional windows net10.0-windows10.0.19041.0.
2. Solution builds with zero errors.
3. All warnings in modified projects fixed.

## Steps
1. Update RaceDayCompanion.csproj TargetFrameworks entries.
2. Update any platform-specific SupportedOSPlatformVersion if recommended.
3. Build solution and fix any compilation issues.

