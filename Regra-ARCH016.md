# ARCH016 - Avoid Task.Run in ASP.NET request flow

## Resumo

Detecta Task.Run ou Task.Factory.StartNew dentro de fluxo de request ASP.NET. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch016AvoidTaskRunInAspNetRequestFlowAnalyzer.cs e documentada em docs/rules/ARCH016.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH016.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch016/TaskRunInRequestFlow_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch016/TaskRunOutsideRequestFlow_Valid.cs
~~~

## Severidade padrao

| Propriedade | Valor |
|-------------|-------|
| Categoria | Performance |
| Severidade padrao | Warning |
| Habilitada por padrao | true |

## Configuracao via EditorConfig

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH016.severity = warning
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH016.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch016AvoidTaskRunInAspNetRequestFlowAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch016AvoidTaskRunInAspNetRequestFlowAnalyzerTests.cs
- docs/rules/ARCH016.md
- src/Swa.Analyzers.SampleApp/Arch016

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
