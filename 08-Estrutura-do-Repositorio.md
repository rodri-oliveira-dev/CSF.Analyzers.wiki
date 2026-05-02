# Estrutura do Repositorio

`	ext
src/
  Swa.Analyzers.Core/
  Swa.Analyzers.SampleApp/
tests/
  Swa.Analyzers.Tests/
docs/
  rules/
.github/
  workflows/
scripts/
`

## Solucao

A solucao principal e Swa.Analyzers.slnx.

## Projetos

| Projeto | Target | Responsabilidade |
|---------|--------|------------------|
| src/Swa.Analyzers.Core/Swa.Analyzers.Core.csproj | 
etstandard2.0 | Contem os DiagnosticAnalyzer e empacotamento NuGet. |
| 	ests/Swa.Analyzers.Tests/Swa.Analyzers.Tests.csproj | 
et10.0 | Contem testes automatizados das regras. |
| src/Swa.Analyzers.SampleApp/Swa.Analyzers.SampleApp.csproj | 
et10.0 | Console app para validacao manual. |

## Arquivos relevantes

- Directory.Packages.props: Central Package Management e lock file.
- .editorconfig: severidades e estilo.
- global.json: SDK 10.0.203.
- CHANGELOG.md: changelog e versoes.
- docs/release.md: validacoes e processo de release.
- scripts/Validate-Release.ps1: consistencia de release.
