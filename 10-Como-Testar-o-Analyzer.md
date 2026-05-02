# Como Testar o Analyzer

## Frameworks identificados

- `xunit`
- `Microsoft.CodeAnalysis.CSharp.Analyzer.Testing`
- `Microsoft.CodeAnalysis.CSharp.Workspaces`
- `coverlet.collector`

## Comandos

```bash
dotnet restore ./Swa.Analyzers.slnx
dotnet build ./Swa.Analyzers.slnx --configuration Release --no-restore
dotnet test ./Swa.Analyzers.slnx --configuration Release -m:1
```

Validacao rapida apos build:

```bash
dotnet test ./Swa.Analyzers.slnx --configuration Release --no-build -m:1
```

## Casos

Teste diagnostico esperado, ausencia de diagnostico, bordas e falsos positivos. Para regras configuraveis, cubra valor ausente, valido, invalido e escopo por arquivo quando relevante.

## Code fixes

Nao ha code fixes identificados. Quando forem adicionados, devem ter testes de antes/depois.

> A confirmar: comando oficial de cobertura nao identificado no repositorio atual.
