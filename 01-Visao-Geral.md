# Visao Geral

`Swa.Analyzers` e um pacote de analyzers Roslyn para C#/.NET. Ele reporta diagnosticos `ARCH###` durante edicao no IDE e durante build, conforme suporte do SDK/IDE do consumidor.

## Proposito

O projeto codifica convencoes recorrentes de arquitetura, confiabilidade, seguranca, performance, observabilidade, design, testabilidade e qualidade de testes. As regras procuram problemas como `async void`, bloqueio sync-over-async, endpoints HTTP sem autorizacao explicita, CORS inseguro, rotas com verbos, uso direto de `HttpClient`, queries EF Core sem `AsNoTracking`, logging nao estruturado e duplicidades MSBuild.

## Tecnologia

- Roslyn `DiagnosticAnalyzer` para C# (`LanguageNames.CSharp`).
- Projeto principal: `src/Swa.Analyzers.Core`, target `netstandard2.0`.
- Testes: `xunit` e `Microsoft.CodeAnalysis.CSharp.Analyzer.Testing`.
- Exemplos manuais: `src/Swa.Analyzers.SampleApp`, target `net10.0`.

## Quando usar

Use em repositorios .NET que querem tornar convencoes verificaveis no build e no IDE.

## Quando nao usar

Nao use como substituto para revisao de design, testes automatizados, threat modeling ou validacao de runtime.

## Limitacoes conhecidas

- Regras baseadas em literais nao inferem valores calculados em runtime.
- Regras MSBuild (`ARCH030`, `ARCH032`) dependem de `AdditionalFiles`.
- Nao foi identificado projeto de code fixes nesta versao.
- O pacote analisa C#; outras linguagens nao foram identificadas.
