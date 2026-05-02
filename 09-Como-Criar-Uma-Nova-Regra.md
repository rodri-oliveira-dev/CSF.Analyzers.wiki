# Como Criar Uma Nova Regra

## Checklist

- [ ] Definir ID da regra
- [ ] Definir titulo
- [ ] Definir mensagem
- [ ] Definir categoria
- [ ] Definir severidade padrao
- [ ] Implementar analyzer
- [ ] Considerar codigo gerado
- [ ] Considerar cancelamento
- [ ] Adicionar testes invalidos
- [ ] Adicionar testes validos
- [ ] Adicionar testes de borda
- [ ] Adicionar testes de falso positivo
- [ ] Criar code fix, se fizer sentido
- [ ] Atualizar catalogo de regras
- [ ] Criar pagina Regra-<ID>.md
- [ ] Atualizar _Sidebar.md

## Padroes

IDs ficam em RuleIdentifiers.cs; regras ficam em src/Swa.Analyzers.Core/Rules/Arch###NomeAnalyzer.cs; cada regra declara DiagnosticDescriptor com RuleHelpLinks.ForRule(...).

Use EnableConcurrentExecution(), configure codigo gerado explicitamente e use CancellationToken em chamadas semanticas. Prefira analise sintatica quando suficiente e semantica quando reduzir falso positivo.

## Testes e documentacao

Crie testes em 	ests/Swa.Analyzers.Tests/Rules, exemplos em src/Swa.Analyzers.SampleApp/Arch###, documentacao em docs/rules/ARCH###.md e atualize README quando houver impacto publico.
