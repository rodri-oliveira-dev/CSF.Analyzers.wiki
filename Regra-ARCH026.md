# ARCH026 - Avoid insecure CORS configuration

## Resumo

Detecta configuracao CORS insegura, especialmente wildcard origin combinado com credenciais. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch026AvoidInsecureCorsConfigurationAnalyzer.cs e documentada em docs/rules/ARCH026.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH026.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch026/CorsConfiguration_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch026/CorsConfiguration_Valid.cs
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
dotnet_diagnostic.ARCH026.severity = warning
~~~

## Opcoes customizadas

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH026.disallow_any_origin = true
~~~

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH026.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch026AvoidInsecureCorsConfigurationAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch026AvoidInsecureCorsConfigurationAnalyzerTests.cs
- docs/rules/ARCH026.md
- src/Swa.Analyzers.SampleApp/Arch026

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
