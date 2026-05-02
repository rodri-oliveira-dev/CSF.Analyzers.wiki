# ARCH017 - Prohibit fire-and-forget in request flow

## Resumo

Detecta tasks descartadas ou nao aguardadas em fluxo de request ASP.NET. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch017ProhibitFireAndForgetInRequestFlowAnalyzer.cs e documentada em docs/rules/ARCH017.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH017.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch017/FireAndForgetInRequestFlow_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch017/FireAndForgetInRequestFlow_Valid.cs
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
dotnet_diagnostic.ARCH017.severity = warning
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH017.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch017ProhibitFireAndForgetInRequestFlowAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch017ProhibitFireAndForgetInRequestFlowAnalyzerTests.cs
- docs/rules/ARCH017.md
- src/Swa.Analyzers.SampleApp/Arch017

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
