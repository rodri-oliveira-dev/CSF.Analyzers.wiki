# ARCH031 - Prefer System.Threading.Lock over object locks

## Resumo

Detecta locks baseados em object quando System.Threading.Lock e preferivel. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch031PreferSystemThreadingLockAnalyzer.cs e documentada em docs/rules/ARCH031.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH031.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch031/ObjectLock_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch031/SystemThreadingLock_Valid.cs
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
dotnet_diagnostic.ARCH031.severity = warning
~~~

## Opcoes customizadas

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH031.minimum_target_framework = net9.0
dotnet_diagnostic.ARCH031.report_local_variables = true
~~~

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH031.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch031PreferSystemThreadingLockAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch031PreferSystemThreadingLockAnalyzerTests.cs
- docs/rules/ARCH031.md
- src/Swa.Analyzers.SampleApp/Arch031

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
