# Swa.Analyzers

Analyzers Roslyn reutilizaveis para .NET, focados em convencoes de arquitetura, confiabilidade, seguranca, performance, observabilidade, design, testabilidade e qualidade de testes.

## Comece por aqui

1. [Instalacao](02-Instalacao)
2. [Configuracao via EditorConfig](03-Configuracao-via-EditorConfig)
3. [Catalogo de Regras](04-Catalogo-de-Regras)
4. [Como Testar o Analyzer](10-Como-Testar-o-Analyzer)

## Uso rapido

```bash
dotnet add package Swa.Analyzers
```

```editorconfig
[*.cs]
dotnet_diagnostic.ARCH001.severity = warning
dotnet_diagnostic.ARCH020.severity = error
```

## Publico-alvo

- Consumidores: times que instalam o pacote para aplicar convencoes no build/IDE.
- Mantenedores: pessoas que evoluem regras, testes, documentacao, empacotamento e release.

## Principais beneficios

- Diagnosticos `ARCH###` documentados e configuraveis por `.editorconfig`.
- Regras com exemplos manuais em `src/Swa.Analyzers.SampleApp`.
- Testes automatizados por regra em `tests/Swa.Analyzers.Tests`.
- Pacote NuGet `Swa.Analyzers` empacotado como analyzer C# em `analyzers/dotnet/cs`.

## Regras disponiveis

| ID | Titulo | Categoria | Severidade padrao | Code fix |
|----|--------|-----------|-------------------|----------|
| ARCH001 | Avoid async void outside event handlers | Reliability | Warning | Nao identificado |
| ARCH002 | Avoid Task.ContinueWith | Reliability | Warning | Nao identificado |
| ARCH003 | Prohibit NotBeNull() in tests | TestQuality | Info | Nao identificado |
| ARCH004 | Enforce _sut naming in unit tests | TestQuality | Info | Nao identificado |
| ARCH005 | Restrict usage of NSubstitute Arg.Any() | TestQuality | Info | Nao identificado |
| ARCH006 | Warn on exclusions in BeEquivalentTo() | TestQuality | Info | Nao identificado |
| ARCH007 | Detect string concatenation inside loops | Performance | Info | Nao identificado |
| ARCH008 | Prohibit manual path composition | Reliability | Info | Nao identificado |
| ARCH009 | Prohibit synchronous blocking of asynchronous operations | Reliability | Warning | Nao identificado |
| ARCH010 | Enforce CancellationToken propagation | Reliability | Warning | Nao identificado |
| ARCH011 | Prohibit asynchronous or blocking logic in constructors | Reliability | Warning | Nao identificado |
| ARCH012 | Prefer DateTimeOffset over DateTime | Reliability | Info | Nao identificado |
| ARCH013 | Restrict mocking frameworks to NSubstitute | TestQuality | Info | Nao identificado |
| ARCH014 | Prefer Is.Equivalent over Arg.Is | TestQuality | Info | Nao identificado |
| ARCH015 | Prohibit verbs in HTTP routes | Design | Warning | Nao identificado |
| ARCH016 | Avoid Task.Run in ASP.NET request flow | Performance | Warning | Nao identificado |
| ARCH017 | Prohibit fire-and-forget in request flow | Reliability | Warning | Nao identificado |
| ARCH018 | Avoid direct HttpClient instantiation | Reliability | Warning | Nao identificado |
| ARCH019 | Avoid Authorize with AllowAnonymous | Security | Warning | Nao identificado |
| ARCH020 | Require explicit endpoint authorization | Security | Warning | Nao identificado |
| ARCH021 | Prefer AsNoTracking for read-only EF queries | Performance | Warning | Nao identificado |
| ARCH022 | Avoid premature query materialization | Performance | Warning | Nao identificado |
| ARCH023 | Prefer TimeProvider for current time | Testability | Warning | Nao identificado |
| ARCH024 | Avoid interpolated strings in ILogger calls | Observability | Warning | Nao identificado |
| ARCH025 | Enforce matching ILogger category | Observability | Warning | Nao identificado |
| ARCH026 | Avoid insecure CORS configuration | Security | Warning | Nao identificado |
| ARCH027 | Prevent infrastructure dependencies in core layers | Architecture | Warning | Nao identificado |
| ARCH028 | Prohibit mutable properties in records | Design | Warning | Nao identificado |
| ARCH029 | Prohibit public setters in domain entities | Design | Warning | Nao identificado |
| ARCH030 | Detect duplicated PackageReference across projects | Maintainability | Info | Nao identificado |
| ARCH031 | Prefer System.Threading.Lock over object locks | Performance | Warning | Nao identificado |
| ARCH032 | Avoid duplicated MSBuild properties | Maintainability | Info | Nao identificado |

## Status da documentacao

- [x] Estrutura inicial criada
- [x] Catalogo de regras mapeado a partir do codigo e README
- [x] Paginas individuais criadas para ARCH001 a ARCH032
- [ ] Revisao tecnica pendente

## Pontos A confirmar

> A confirmar: nao foi identificado projeto de CodeFixProvider ou code fixes publicados no repositorio atual.
> A confirmar: URL final da GitHub Wiki depois de copiar estes arquivos para o repositorio `.wiki.git`.
