# ARCH027 - Prevent infrastructure dependencies in core layers

## Resumo

Detecta dependencias diretas de namespaces de infraestrutura em camadas de dominio/aplicacao. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch027PreventInfrastructureDependenciesInCoreLayersAnalyzer.cs e documentada em docs/rules/ARCH027.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH027.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch027/InfrastructureDependency_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch027/InfrastructureDependency_Valid.cs
~~~

## Severidade padrao

| Propriedade | Valor |
|-------------|-------|
| Categoria | Architecture |
| Severidade padrao | Warning |
| Habilitada por padrao | true |

## Configuracao via EditorConfig

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH027.severity = warning
~~~

## Opcoes customizadas

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH027.core_namespace_patterns = "*.Domain;*.Application"
dotnet_diagnostic.ARCH027.forbidden_namespace_patterns = "Microsoft.EntityFrameworkCore;Microsoft.AspNetCore"
dotnet_diagnostic.ARCH027.ignore_tests = true
~~~

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH027.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch027PreventInfrastructureDependenciesInCoreLayersAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch027PreventInfrastructureDependenciesInCoreLayersAnalyzerTests.cs
- docs/rules/ARCH027.md
- src/Swa.Analyzers.SampleApp/Arch027

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
