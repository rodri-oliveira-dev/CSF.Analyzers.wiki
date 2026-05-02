# ARCH002 - Avoid Task.ContinueWith

## Resumo

Detecta Task.ContinueWith e recomenda await. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch002AvoidTaskContinueWithAnalyzer.cs e documentada em docs/rules/ARCH002.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH002.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch002/ContinueWith_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch002/Await_Valid.cs
~~~

## Severidade padrao

| Propriedade | Valor |
|-------------|-------|
| Categoria | Reliability |
| Severidade padrao | Warning |
| Habilitada por padrao | true |

## Configuracao via EditorConfig

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH002.severity = warning
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH002.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch002AvoidTaskContinueWithAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch002AvoidTaskContinueWithAnalyzerTests.cs
- docs/rules/ARCH002.md
- src/Swa.Analyzers.SampleApp/Arch002

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
