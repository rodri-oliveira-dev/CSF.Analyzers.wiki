# ARCH029 - Prohibit public setters in domain entities

## Resumo

Detecta setters publicos em entidades de dominio. A regra esta implementada em src/Swa.Analyzers.Core/Rules/Arch029ProhibitPublicSettersInDomainEntitiesAnalyzer.cs e documentada em docs/rules/ARCH029.md.

## Quando o diagnostico e reportado

O diagnostico e reportado quando o analyzer encontra o padrao descrito no resumo e confirmado pelos testes automatizados da regra. Consulte a heuristica em docs/rules/ARCH029.md para detalhes e limitacoes especificas.

## Exemplo invalido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch029/DomainEntitySetters_Invalid.cs
~~~

## Exemplo valido

Exemplo manual identificado em:

~~~text
src/Swa.Analyzers.SampleApp/Arch029/DomainEntitySetters_Valid.cs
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
dotnet_diagnostic.ARCH029.severity = warning
~~~

## Opcoes customizadas

~~~editorconfig
[*.cs]
dotnet_diagnostic.ARCH029.entity_namespaces = ["MyApp.Domain.Entities"]
dotnet_diagnostic.ARCH029.entity_base_types = ["Entity"]
dotnet_diagnostic.ARCH029.allow_internal_setters = false
~~~

## Code fix

> Code fix nao identificado para esta regra.

## Falsos positivos conhecidos

Consulte docs/rules/ARCH029.md, secao de limitacoes conhecidas. Quando uma limitacao especifica nao estiver documentada ali:

> A confirmar: falsos positivos conhecidos nao foram identificados.

## Arquivos relacionados

- src/Swa.Analyzers.Core/Rules/Arch029ProhibitPublicSettersInDomainEntitiesAnalyzer.cs
- tests/Swa.Analyzers.Tests/Rules/Arch029ProhibitPublicSettersInDomainEntitiesAnalyzerTests.cs
- docs/rules/ARCH029.md
- src/Swa.Analyzers.SampleApp/Arch029

## Observacoes para manutencao

Ao alterar esta regra, mantenha coerentes descriptor, testes, exemplos do SampleApp, documentacao em docs/rules, README quando houver impacto publico e AnalyzerReleases.Unshipped.md quando aplicavel.
