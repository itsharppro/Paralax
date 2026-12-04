# Contributing to Paralax

Thank you for helping improve the **Paralax Framework**. Paralax was founded and is developed and maintained by the **[IT#Pro Software Development](https://itsharppro.com)** team, led by its author **Andrii Voznesenskyi ([SaintAngeLs](https://github.com/SaintAngeLs))**. Contributions from the community are welcome.

On GitHub: [itsharppro](https://github.com/itsharppro) and [DevITSharpPRO](https://github.com/DevITSharpPRO) (IT#Pro), [SaintAngeLs](https://github.com/SaintAngeLs) (Andrii Voznesenskyi).

## Before you start

- **Bugs and feature requests:** open an issue on [GitHub Issues](https://github.com/itsharppro/Paralax/issues) first, so the change can be discussed.
- **Questions, larger changes or partnerships:** write to [info@itsharppro.com](mailto:info@itsharppro.com) or [voznesenskijandrej5@gmail.com](mailto:voznesenskijandrej5@gmail.com) (Andrii Voznesenskyi).
- **Security issues:** please do not open a public issue. Send the details to [info@itsharppro.com](mailto:info@itsharppro.com).

## Repository layout

Each package lives in its own folder under `src/`:

```
src/Paralax.<Name>/
  src/Paralax.<Name>/        the library (one NuGet package)
  tests/Paralax.<Name>.Tests the tests
  scripts/                   build-and-pack.sh, test-and-collect-coverage.sh
```

## Development

Requirements: the .NET 9.0 SDK (see `global.json`).

```bash
dotnet restore Paralax.sln
dotnet build Paralax.sln
dotnet test Paralax.sln
```

CI (`.github/workflows/build-test-pack.yml`) builds and tests the libraries changed in a push or pull request. Pushes to the `dev` branch publish the changed packages to [NuGet](https://www.nuget.org/profiles/itsharppro).

## Pull requests

1. Fork the repository and create a branch from the default branch.
2. Keep one change per pull request, with tests for new behaviour.
3. Make sure `dotnet build` and `dotnet test` pass.
4. Describe what changed and why, and link the issue.

By contributing, you agree that your contribution is licensed under the [Apache-2.0 License](LICENSE).
