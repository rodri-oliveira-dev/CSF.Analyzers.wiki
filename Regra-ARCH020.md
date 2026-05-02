# ARCH020 - Require explicit endpoint authorization

## Resumo

Detecta endpoints HTTP sem decisao explicita de autorizacao ou anonimato. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch020RequireExplicitAuthorizationOnHttpEndpointsAnalyzer.cs e documentada em docs/rules/ARCH020.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH020.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch020/ExplicitAuthorization_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch020/ExplicitAuthorization_Valid.cs
~~~

## Severidade padrao

| Propriedade | Valor |
|-------------|-------|
| Categoria | Security |
| Severidade padrao | Warning |
| Habilitada por padrao | true |

## Configuracao via EditorConfig

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH020.severity = warning
~~~

## Opcoes customizadas

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH020.allowed_routes = ["/internal/status"]
dotnet_diagnostic.ARCH020.allowed_methods = ["Ping"]
dotnet_diagnostic.ARCH020.ignored_namespaces = ["Sample.Public"]
~~~

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH020.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch020RequireExplicitAuthorizationOnHttpEndpointsAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch020RequireExplicitAuthorizationOnHttpEndpointsAnalyzerTests.cs
- docs/rules/ARCH020.md
- src/Swa.Analyzers.SampleApp/Arch020

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
