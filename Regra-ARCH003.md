# ARCH003 - Prohibit NotBeNull() in tests

## Resumo

Detecta FluentAssertions NotBeNull() em testes quando uma assercao mais especifica comunica melhor a intencao. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch003ProhibitNotBeNullInTestsAnalyzer.cs e documentada em docs/rules/ARCH003.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH003.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch003/NotBeNull_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch003/SpecificAssertion_Valid.cs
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
dotnet_diagnostic.ARCH003.severity = info
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH003.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch003ProhibitNotBeNullInTestsAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch003ProhibitNotBeNullInTestsAnalyzerTests.cs
- docs/rules/ARCH003.md
- src/Swa.Analyzers.SampleApp/Arch003

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
