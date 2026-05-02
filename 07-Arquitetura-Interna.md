# Arquitetura Interna

## Projetos

- src/Swa.Analyzers.Core: assembly de analyzers, descriptors, helpers e regras.
- 	ests/Swa.Analyzers.Tests: testes automatizados das regras.
- src/Swa.Analyzers.SampleApp: exemplos manuais validos e invalidos por regra.

Nao foi identificado projeto separado de code fix ou VSIX.

## Componentes principais

- RuleIdentifiers.cs: IDs publicos ARCH###.
- RuleHelpLinks.cs: help links absolutos para documentacao de regras.
- Rules/Arch###*.cs: implementacoes DiagnosticAnalyzer.
- Common/AnalyzerConfigOptionReader.cs: leitura defensiva de opcoes.
- Common/JsonStringArrayOptionParser.cs: parser de arrays JSON de strings.
- Common/WildcardPatternMatcher.cs: matching para padroes com *.
- Rules/MsBuildXmlDocumentReader.cs: leitura XML defensiva para regras MSBuild.

## Fluxo

`mermaid
flowchart TD
    A[Codigo-fonte ou AdditionalFiles do consumidor] --> B[Roslyn Compilation]
    B --> C[DiagnosticAnalyzer ARCH###]
    C --> D[Heuristica da regra]
    D --> E[Diagnostic]
    E --> F[IDE]
    E --> G[Build]
`

## Performance

As regras usam EnableConcurrentExecution(), configuram codigo gerado explicitamente e usam CancellationToken onde aplicavel. Regras configuraveis cacheiam opcoes por arquivo quando necessario.
