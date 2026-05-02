# Diagnosticos e Severidades

Um diagnostico Roslyn e o resultado reportado por uma regra quando o analyzer encontra um padrao de codigo que merece acao. Neste projeto, cada diagnostico usa um ID `ARCH###`.

## Prefixo

```text
ARCHxxx
```

Os IDs atuais vao de `ARCH001` a `ARCH032`.

## Como sao reportados

As regras usam `DiagnosticDescriptor` e `Diagnostic.Create(...)`. A maior parte analisa syntax nodes, simbolos ou operations de C#; `ARCH030` e `ARCH032` dependem de `AdditionalFiles`.

## Sobrescrever severidade

```editorconfig
[*.cs]
dotnet_diagnostic.ARCH020.severity = error
```

## Quando usar cada severidade

- `warning`: problema real sem bloquear todo fluxo local.
- `error`: contrato obrigatorio do time ou CI.
- `suggestion`: recomendacao de adocao gradual.
- `silent`: diagnostico disponivel para ferramentas com baixo ruido.
- `none`: desabilitacao no menor escopo possivel.

## Relacao com build e IDE

No IDE, os diagnosticos aparecem durante edicao se o ambiente carregar analyzers NuGet/MSBuild. No build, aparecem conforme severidade e configuracao do SDK. Severidade `error` falha o build.
