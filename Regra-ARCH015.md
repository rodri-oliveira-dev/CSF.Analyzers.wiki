# ARCH015 - Prohibit verbs in HTTP routes

## Resumo

Detecta verbos de comando em segmentos literais de rotas MVC/Web API e Minimal APIs. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch015ProhibitVerbsInHttpRoutesAnalyzer.cs e documentada em docs/rules/ARCH015.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH015.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch015/HttpRouteVerbs_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch015/HttpRouteVerbs_Valid.cs
~~~

## Severidade padrao

| Propriedade | Valor |
|-------------|-------|
| Categoria | Design |
| Severidade padrao | Warning |
| Habilitada por padrao | true |

## Configuracao via EditorConfig

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH015.severity = warning
~~~

## Opcoes customizadas

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH015.route_language = pt-BR
dotnet_diagnostic.ARCH015.additional_verbs = ["ativar", "inativar"]
~~~

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH015.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch015ProhibitVerbsInHttpRoutesAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch015ProhibitVerbsInHttpRoutesAnalyzerTests.cs
- docs/rules/ARCH015.md
- src/Swa.Analyzers.SampleApp/Arch015

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
