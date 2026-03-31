# Contributing

This is a personal framework. External contributions are not expected, but suggestions and bug reports are welcome via [Issues](https://github.com/iMean-Projects/framework-dotnet/issues).

## Development Setup

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Git

### Clone and build

```bash
git clone https://github.com/iMean-Projects/framework-dotnet.git
cd iMean.Framework
dotnet restore
dotnet build
```

### Run tests

```bash
dotnet test
```

## Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Always stable. No direct push allowed. |
| `feat/*` | New feature |
| `fix/*` | Bug fix |
| `chore/*` | Maintenance, dependencies |
| `docs/*` | Documentation only |

## Commit Convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add ValueObject base class
fix: correct equality comparison in EntityId
chore: bump xunit to 2.9.3
docs: update README installation section
```

## Release Process

Releases are triggered by pushing a SemVer tag on `main`:

```bash
git tag v1.0.0
git push origin v1.0.0
```

MinVer derives the version from the tag automatically. The CI/CD pipeline handles packaging and publishing to GitHub Packages.
