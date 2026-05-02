# ARCH030 - Detect duplicated PackageReference across projects

## Resumo

Detecta PackageReference duplicado em multiplos .csproj recebidos como AdditionalFiles. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch030AvoidDuplicatedPackageReferencesAcrossProjectsAnalyzer.cs e documentada em docs/rules/ARCH030.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH030.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch030/DuplicatedPackages_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch030/DuplicatedPackages_Valid.cs
~~~

## Severidade padrao

| Propriedade | Valor |
|-------------|-------|
| Categoria | Maintainability |
| Severidade padrao | Info |
| Habilitada por padrao | true |

## Configuracao via EditorConfig

~~~editorconfig
[*.csproj]
dotnet_diagnostic.ARCH030.severity = info
~~~

## Opcoes customizadas

~~~editorconfig
[*.csproj]
dotnet_diagnostic.ARCH030.allowed_packages = ["xunit"]
dotnet_diagnostic.ARCH030.allowed_project_patterns = ["*.Tests.csproj"]
~~~

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH030.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch030AvoidDuplicatedPackageReferencesAcrossProjectsAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch030AvoidDuplicatedPackageReferencesAcrossProjectsAnalyzerTests.cs
- docs/rules/ARCH030.md
- src/Swa.Analyzers.SampleApp/Arch030

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
