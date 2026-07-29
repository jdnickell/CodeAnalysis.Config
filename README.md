# CodeAnalysis.Config
Shared code analysis rules distributed as a NuGet package via a global AnalyzerConfig file.

## Why

Defining and enforcing code analysis rules helps your teams maintain consistency across code bases and removes the feedback loop for fixing code style problems.

This is especially relevant when Gen AI code introduces inconsistencies, often using older conventions that break latest .NET framework guidance or your team's opinions even when you've supplied the necessary context.

Enforcing these rules at build time helps prevent these mistakes from getting into source control or wasting time in reviews.

This repo gives teams a single place to define, discuss, and evolve those rules together. Changes are versioned, reviewed via PR, and distributed automatically through the package.

## How It Works

This project is used to produce a NuGet package containing shared analyzer rules. Once published, consuming projects reference the package and the rules are applied automatically at build time.

For more details on global AnalyzerConfig files, see [Configuration files for code analysis rules - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files#global-analyzerconfig).


### Package structure

When packed, the NuGet package contains:
- `/build/CodeAnalysis.Config.props` - auto-imported by MSBuild (convention: files in `/build` matching the package ID)
- `/content/CodeAnalysis.Config.globalconfig` - the analyzer rules

### In consuming projects

1. Install the `CodeAnalysis.Config` NuGet package
2. The `.props` file is automatically imported, which registers the `.globalconfig` via `GlobalAnalyzerConfigFiles` and enables `EnforceCodeStyleInBuild` and `EnableNETAnalyzers`
3. The rules apply at build time. No files are copied into the consuming repo.

## Getting Started

1. Clone or fork this repo
2. Define your team's rules in `CodeAnalysis.Config.globalconfig`
3. Pack the project: `dotnet pack -c Release`
4. Publish to your NuGet feed
5. Install the package in consuming projects

## Consumer Configuration

By default, all analyzer diagnostics are set to `warning` severity via `dotnet_analyzer_diagnostic.severity = warning`. This means consuming projects will see warnings for every rule that hasn't been explicitly configured to a different severity. This can be noisy for projects that haven't been cleaned up yet. Consider adjusting the default to `suggestion` if that's too aggressive for your team.

### Overriding rules in consuming projects

This package does not set a `global_level` in the `.globalconfig`, which means it defaults to `0`. If a consuming project defines its own `.globalconfig` with a higher `global_level`, those rules will take precedence. This is by design so that consumers can override any rule from this package in their own config.

### Set rule severity to `error` in the globalconfig

For rules that should always break the build, set their severity to `error` directly. This applies to all consumers regardless of their project settings.

```ini
dotnet_diagnostic.CA2007.severity = error
```

### Enable `TreatWarningsAsErrors` at the project level

Consumers can promote all warnings (including these analyzer rules) to build errors in their `.csproj`:

```xml
<PropertyGroup>
  <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
</PropertyGroup>
```

This is a project-level decision and doesn't require changes to this package.

### Enforce in a deploy pipeline

For teams that want to allow warnings locally but block them from reaching production, configure your CI/CD pipeline to build with `-warnaserror` or the equivalent MSBuild property:

```bash
dotnet build -p:TreatWarningsAsErrors=true
```

This ensures code with analyzer violations cannot pass through the pipeline, even if developers haven't enabled the setting locally.

## AI Tool Integration

You're probably already using a harness to guide your Gen AI code to follow conventions. This project is meant to be a back-stop when that guidance isn't followed.

Optionally, you could generate your AI guidance from this ruleset. The `.globalconfig` is plain text key-value pairs that any tool can parse. The intention is that teams collaborate on these rules, making them the single source of truth for both build-time enforcement and AI-assisted development.
