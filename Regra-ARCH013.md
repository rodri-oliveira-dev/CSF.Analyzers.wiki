# ARCH013 - Restrict mocking frameworks to NSubstitute

## Resumo

Detecta uso de frameworks de mock alternativos quando a politica do time e NSubstitute. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch013RestrictMockingFrameworksToNSubstituteAnalyzer.cs e documentada em docs/rules/ARCH013.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH013.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch013/OtherMockFramework_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch013/NSubstitute_Valid.cs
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
dotnet_diagnostic.ARCH013.severity = info
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH013.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch013RestrictMockingFrameworksToNSubstituteAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch013RestrictMockingFrameworksToNSubstituteAnalyzerTests.cs
- docs/rules/ARCH013.md
- src/Swa.Analyzers.SampleApp/Arch013

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
