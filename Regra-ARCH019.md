# ARCH019 - Avoid Authorize with AllowAnonymous

## Resumo

Detecta metadados conflitantes de Authorize e AllowAnonymous no mesmo endpoint ASP.NET. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch019AvoidAuthorizeWithAllowAnonymousAnalyzer.cs e documentada em docs/rules/ARCH019.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH019.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch019/AuthorizationMetadata_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch019/AuthorizationMetadata_Valid.cs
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
dotnet_diagnostic.ARCH019.severity = warning
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH019.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch019AvoidAuthorizeWithAllowAnonymousAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch019AvoidAuthorizeWithAllowAnonymousAnalyzerTests.cs
- docs/rules/ARCH019.md
- src/Swa.Analyzers.SampleApp/Arch019

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
