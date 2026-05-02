# ARCH005 - Restrict usage of NSubstitute Arg.Any()

## Resumo

Detecta Arg.Any() fora das convencoes aceitas de assertions negativas com NSubstitute. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch005RestrictArgAnyUsageAnalyzer.cs e documentada em docs/rules/ARCH005.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH005.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch005/ArgAnyOutsideConvention_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch005/ArgAnyAllowedConvention_Valid.cs
~~~

## Severidade padrao

| Propriedade | Valor |
|-------------|-------|
| Categoria | TestQuality |
| Severidade padrao | Info |
| Habilitada por padrao | true |

## Configuracao via EditorConfig

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH005.severity = info
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH005.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch005RestrictArgAnyUsageAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch005RestrictArgAnyUsageAnalyzerTests.cs
- docs/rules/ARCH005.md
- src/Swa.Analyzers.SampleApp/Arch005

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
