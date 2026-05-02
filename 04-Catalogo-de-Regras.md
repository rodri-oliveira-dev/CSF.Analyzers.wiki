# Catalogo de Regras

Foram identificadas 32 regras publicas no projeto, todas com prefixo `ARCH` e descriptors em `src/Swa.Analyzers.Core/Rules`.

| ID | Titulo | Categoria | Severidade padrao | Code fix | Pagina |
|----|--------|-----------|-------------------|----------|--------|
| ARCH001 | Avoid async void outside event handlers | Reliability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH001) |
| ARCH002 | Avoid Task.ContinueWith | Reliability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH002) |
| ARCH003 | Prohibit NotBeNull() in tests | TestQuality | Info | Nao identificado | [Ver detalhes](Regra-ARCH003) |
| ARCH004 | Enforce _sut naming in unit tests | TestQuality | Info | Nao identificado | [Ver detalhes](Regra-ARCH004) |
| ARCH005 | Restrict usage of NSubstitute Arg.Any() | TestQuality | Info | Nao identificado | [Ver detalhes](Regra-ARCH005) |
| ARCH006 | Warn on exclusions in BeEquivalentTo() | TestQuality | Info | Nao identificado | [Ver detalhes](Regra-ARCH006) |
| ARCH007 | Detect string concatenation inside loops | Performance | Info | Nao identificado | [Ver detalhes](Regra-ARCH007) |
| ARCH008 | Prohibit manual path composition | Reliability | Info | Nao identificado | [Ver detalhes](Regra-ARCH008) |
| ARCH009 | Prohibit synchronous blocking of asynchronous operations | Reliability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH009) |
| ARCH010 | Enforce CancellationToken propagation | Reliability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH010) |
| ARCH011 | Prohibit asynchronous or blocking logic in constructors | Reliability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH011) |
| ARCH012 | Prefer DateTimeOffset over DateTime | Reliability | Info | Nao identificado | [Ver detalhes](Regra-ARCH012) |
| ARCH013 | Restrict mocking frameworks to NSubstitute | TestQuality | Info | Nao identificado | [Ver detalhes](Regra-ARCH013) |
| ARCH014 | Prefer Is.Equivalent over Arg.Is | TestQuality | Info | Nao identificado | [Ver detalhes](Regra-ARCH014) |
| ARCH015 | Prohibit verbs in HTTP routes | Design | Warning | Nao identificado | [Ver detalhes](Regra-ARCH015) |
| ARCH016 | Avoid Task.Run in ASP.NET request flow | Performance | Warning | Nao identificado | [Ver detalhes](Regra-ARCH016) |
| ARCH017 | Prohibit fire-and-forget in request flow | Reliability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH017) |
| ARCH018 | Avoid direct HttpClient instantiation | Reliability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH018) |
| ARCH019 | Avoid Authorize with AllowAnonymous | Security | Warning | Nao identificado | [Ver detalhes](Regra-ARCH019) |
| ARCH020 | Require explicit endpoint authorization | Security | Warning | Nao identificado | [Ver detalhes](Regra-ARCH020) |
| ARCH021 | Prefer AsNoTracking for read-only EF queries | Performance | Warning | Nao identificado | [Ver detalhes](Regra-ARCH021) |
| ARCH022 | Avoid premature query materialization | Performance | Warning | Nao identificado | [Ver detalhes](Regra-ARCH022) |
| ARCH023 | Prefer TimeProvider for current time | Testability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH023) |
| ARCH024 | Avoid interpolated strings in ILogger calls | Observability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH024) |
| ARCH025 | Enforce matching ILogger category | Observability | Warning | Nao identificado | [Ver detalhes](Regra-ARCH025) |
| ARCH026 | Avoid insecure CORS configuration | Security | Warning | Nao identificado | [Ver detalhes](Regra-ARCH026) |
| ARCH027 | Prevent infrastructure dependencies in core layers | Architecture | Warning | Nao identificado | [Ver detalhes](Regra-ARCH027) |
| ARCH028 | Prohibit mutable properties in records | Design | Warning | Nao identificado | [Ver detalhes](Regra-ARCH028) |
| ARCH029 | Prohibit public setters in domain entities | Design | Warning | Nao identificado | [Ver detalhes](Regra-ARCH029) |
| ARCH030 | Detect duplicated PackageReference across projects | Maintainability | Info | Nao identificado | [Ver detalhes](Regra-ARCH030) |
| ARCH031 | Prefer System.Threading.Lock over object locks | Performance | Warning | Nao identificado | [Ver detalhes](Regra-ARCH031) |
| ARCH032 | Avoid duplicated MSBuild properties | Maintainability | Info | Nao identificado | [Ver detalhes](Regra-ARCH032) |

## Observacoes

- Todas possuem `DiagnosticAnalyzer`, testes, documentacao em `docs/rules` e exemplos no SampleApp.
- Code fixes nao foram identificados.
