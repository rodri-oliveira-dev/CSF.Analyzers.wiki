# ARCH011 - Prohibit asynchronous or blocking logic in constructors

## Resumo

Detecta logica assincrona ou bloqueante em construtores. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch011ProhibitAsyncOrBlockingInConstructorsAnalyzer.cs e documentada em docs/rules/ARCH011.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH011.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch011/BlockingInConstructor_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch011/AsyncFactory_Valid.cs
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
dotnet_diagnostic.ARCH011.severity = warning
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH011.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch011ProhibitAsyncOrBlockingInConstructorsAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch011ProhibitAsyncOrBlockingInConstructorsAnalyzerTests.cs
- docs/rules/ARCH011.md
- src/Swa.Analyzers.SampleApp/Arch011

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
