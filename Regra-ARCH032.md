# ARCH032 - Avoid duplicated MSBuild properties

## Resumo

Detecta propriedades MSBuild duplicadas entre .csproj e Directory.Build.props recebidos como AdditionalFiles. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch032AvoidDuplicatedMsBuildPropertiesAnalyzer.cs e documentada em docs/rules/ARCH032.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH032.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch032/DuplicatedMsBuildProperties_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch032/DuplicatedMsBuildProperties_Valid.cs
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
dotnet_diagnostic.ARCH032.severity = info
~~~

## Opcoes customizadas

~~~editorconfig
[*.csproj]
dotnet_diagnostic.ARCH032.ignored_properties = ["TargetFramework"]
dotnet_diagnostic.ARCH032.compare_values = true
~~~

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH032.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch032AvoidDuplicatedMsBuildPropertiesAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch032AvoidDuplicatedMsBuildPropertiesAnalyzerTests.cs
- docs/rules/ARCH032.md
- src/Swa.Analyzers.SampleApp/Arch032

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
