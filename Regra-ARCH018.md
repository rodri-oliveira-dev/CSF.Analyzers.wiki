# ARCH018 - Avoid direct HttpClient instantiation

## Resumo

Detecta new HttpClient() em codigo de aplicacao. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch018AvoidDirectHttpClientInstantiationAnalyzer.cs e documentada em docs/rules/ARCH018.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH018.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch018/DirectHttpClientInstantiation_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch018/HttpClientFactory_Valid.cs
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
dotnet_diagnostic.ARCH018.severity = warning
~~~

## Opcoes customizadas

> Esta regra nao possui opcoes customizadas identificadas.

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH018.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch018AvoidDirectHttpClientInstantiationAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch018AvoidDirectHttpClientInstantiationAnalyzerTests.cs
- docs/rules/ARCH018.md
- src/Swa.Analyzers.SampleApp/Arch018

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
