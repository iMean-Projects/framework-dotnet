# iMean.Framework

A personal .NET 10 framework providing a comprehensive toolkit for building robust applications. Distributed as NuGet packages.

## Packages

| Package | Description | Version |
|---|---|---|
| `iMean.Framework.Abstractions` | Core interfaces, contracts and base types | ![NuGet](https://img.shields.io/nuget/v/iMean.Framework.Abstractions) |
| `iMean.Framework.Domain` | Domain layer: Entities, ValueObjects, Ids | ![NuGet](https://img.shields.io/nuget/v/iMean.Framework.Domain) |
| `iMean.Framework.Patterns` | Common design patterns (Strategy, State, Factory...) | ![NuGet](https://img.shields.io/nuget/v/iMean.Framework.Patterns) |
| `iMean.Framework.Hosting` | Generic Host and IHostedService helpers | ![NuGet](https://img.shields.io/nuget/v/iMean.Framework.Hosting) |
| `iMean.Framework.Persistence` | Repository pattern and EF Core integration | ![NuGet](https://img.shields.io/nuget/v/iMean.Framework.Persistence) |

## Requirements

- .NET 10 SDK or later

## Installation

Packages are hosted on GitHub Packages. Add the source to your `NuGet.config`:

```xml
<packageSources>
  <add key="github" value="https://nuget.pkg.github.com/iMean-Projects/index.json" />
</packageSources>
```

Then install the desired package:

```bash
dotnet add package iMean.Framework.Domain
```

## Getting Started

> Documentation in progress.

## Contributing

This is a personal framework. See [CONTRIBUTING.md](CONTRIBUTING.md) if you want to suggest improvements.

## License

MIT — see [LICENSE](LICENSE) for details.
