# Instalacao

## Pacote NuGet

O pacote identificado no `src/Swa.Analyzers.Core/Swa.Analyzers.Core.csproj` e `Swa.Analyzers`.

```bash
dotnet add package Swa.Analyzers
```

## PackageReference

```xml
<ItemGroup>
  <PackageReference Include="Swa.Analyzers" PrivateAssets="all" />
</ItemGroup>
```

## Central Package Management

O repositorio usa `Directory.Packages.props` com `ManagePackageVersionsCentrally=true`. Em consumidores com CPM, declare a versao centralizada:

```xml
<Project>
  <ItemGroup>
    <PackageVersion Include="Swa.Analyzers" Version="1.0.0" />
  </ItemGroup>
</Project>
```

## Compatibilidade

- Analyzer empacotado a partir de `netstandard2.0`.
- Desenvolvimento local com SDK `10.0.203` em `global.json`.
- Testes e SampleApp usam `net10.0`.

## Validar execucao

Configure uma regra e rode:

```bash
dotnet build
```

```editorconfig
[*.cs]
dotnet_diagnostic.ARCH001.severity = warning
```
