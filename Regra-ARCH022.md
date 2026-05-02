# ARCH022 - Avoid premature query materialization

## Resumo

Detecta materializacao de query antes de filtros, projecoes ou paginacao. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch022AvoidPrematureQueryMaterializationAnalyzer.cs e documentada em docs/rules/ARCH022.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH022.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch022/PrematureQueryMaterialization_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch022/PrematureQueryMaterialization_Valid.cs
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
dotnet_diagnostic.ARCH022.severity = warning
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH022.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch022AvoidPrematureQueryMaterializationAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch022AvoidPrematureQueryMaterializationAnalyzerTests.cs
- docs/rules/ARCH022.md
- src/Swa.Analyzers.SampleApp/Arch022

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
