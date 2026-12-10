# .NET 10 Upgrade Plan

## Upgrade Options

| Option | Selected | Why |
|--------|----------|-----|
| Upgrade Strategy | All-at-Once | The solution contains one SDK-style ASP.NET Core project moving from net9.0 to net10.0, with no incompatible packages or API-breaking changes reported. |
| Logging Framework | Keep Existing Logging Framework | The user requested preserving the demo's existing packages, logger, and vulnerability-focused behavior. |

### Selected Strategy
**All-At-Once** — All projects upgraded simultaneously in a single operation.
**Rationale**: 1 project, currently on .NET 9, with a clear dependency structure.

## Projects

- **seal-security-nuget-demo.csproj** — ASP.NET Core, SDK-style; net9.0 → net10.0.

## Tasks

### 01-upgrade-net10: Retarget the demo to .NET 10

Update the single ASP.NET Core project, `seal-security-nuget-demo.csproj`, from `net9.0` to `net10.0`. The assessment reports 54 compatible packages and no API-breaking changes. The README files also identify the .NET 9 SDK as a prerequisite and should be updated to .NET 10.

Preserve the existing NuGet package versions, log4net integration, and vulnerability demonstration as requested. `dotnet list package --vulnerable` reports known advisories for log4net 2.0.5 (critical and moderate), Newtonsoft.Json 12.0.2 (high), and System.Net.Http 4.3.0 (high); these are intentionally retained for this demo. Check the existing project configuration and package feed behavior without changing unrelated security-demo content.

**Done when**: The project targets `net10.0`; user-facing SDK prerequisites refer to .NET 10; the solution restores and builds successfully; applicable tests pass; existing vulnerability-demo package references and behavior remain unchanged.
