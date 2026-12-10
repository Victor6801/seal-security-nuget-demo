# .NET Version Upgrade

## Confirmed Parameters

- Target framework: `net10.0`
- Flow mode: automatic
- Source branch: `main`
- Working branch: `upgrade/net10`
- Commit strategy: single commit at end, after successful validation
- Scope: `C:\Seal-Demo\seal-security-nuget-demo\seal-security-nuget-demo.sln`

## Source Control

- Repository uses git; work on `upgrade/net10`, based on `main`.
- Do not synchronize `main`; it is five commits behind `origin/main`.
- Preserve the pre-existing modified `.gitignore` and untracked solution file.
- Commit only the upgrade changes after successful validation; do not include unrelated pre-existing changes.

## Upgrade Options

### Strategy
- Upgrade Strategy: All-at-Once

### Modernization
- Logging Framework: Keep Existing Logging Framework

## Strategy

**Selected**: All-At-Once
**Rationale**: The solution contains one SDK-style ASP.NET Core project moving from net9.0 to net10.0, with no incompatible packages or API-breaking changes reported.

### Execution Constraints
- Verify the installed .NET 10 SDK and retarget the single project in one atomic change.
- Preserve the existing package versions, log4net integration, and vulnerability-demo behavior as explicitly requested.
- Build the solution and run its applicable tests before completing the upgrade.
- Create one commit at the end containing only the upgrade changes.

## User Preferences

- Preserve the vulnerable package versions and the corresponding demo code/documentation; do not remediate package vulnerabilities as part of this framework-only upgrade.
- `dotnet list package --vulnerable` reported advisories for log4net 2.0.5, Newtonsoft.Json 12.0.2, and System.Net.Http 4.3.0. These known vulnerabilities remain intentionally present per the user's direction.
