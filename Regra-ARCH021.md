# ARCH021 - Prefer AsNoTracking for read-only EF queries

## Resumo

Detecta consultas EF Core somente leitura materializadas sem AsNoTracking(). A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch021PreferAsNoTrackingForReadOnlyQueriesAnalyzer.cs e documentada em docs/rules/ARCH021.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH021.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch021/PreferAsNoTracking_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch021/PreferAsNoTracking_Valid.cs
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
dotnet_diagnostic.ARCH021.severity = warning
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH021.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch021PreferAsNoTrackingForReadOnlyQueriesAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch021PreferAsNoTrackingForReadOnlyQueriesAnalyzerTests.cs
- docs/rules/ARCH021.md
- src/Swa.Analyzers.SampleApp/Arch021

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
