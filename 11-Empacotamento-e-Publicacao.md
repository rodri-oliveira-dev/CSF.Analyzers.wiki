# Empacotamento e Publicacao

O projeto empacotavel e `src/Swa.Analyzers.Core/Swa.Analyzers.Core.csproj`.

| Campo | Valor |
|-------|-------|
| PackageId | `Swa.Analyzers` |
| VersionPrefix | `1.0.0` |
| TargetFramework | `netstandard2.0` |
| PackageReadmeFile | `README.md` |
| Tags | `roslyn;analyzers;architecture;reliability;performance;testing` |
| RepositoryUrl | `https://github.com/rodri-oliveira-dev/Swa.Analyzers` |

## Gerar pacote local

```bash
dotnet restore ./Swa.Analyzers.slnx --locked-mode
dotnet build ./Swa.Analyzers.slnx --configuration Release --no-restore
dotnet pack ./src/Swa.Analyzers.Core/Swa.Analyzers.Core.csproj --configuration Release --no-build --output ./artifacts/packages /p:PackageVersion=1.0.0
```

`.github/workflows/release.yml` executa restore, build, teste, pack, attest, upload de artefatos e cria GitHub Release na branch `main`. A publicacao no NuGet.org esta comentada e depende de governanca explicita.
