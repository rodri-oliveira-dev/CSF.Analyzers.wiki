# Dúvidas Frequentes

## Qual é a diferença entre este analyzer e uma regra de StyleCop ou .NET Analyzers?

Este projeto possui regras específicas para validar padrões arquiteturais e convenções definidas para o contexto do projeto. Ele não substitui analyzers gerais como StyleCop ou Microsoft.CodeAnalysis.NetAnalyzers, mas complementa essas ferramentas com regras mais direcionadas.

## O analyzer roda apenas no Visual Studio?

Não necessariamente. Analyzers Roslyn podem ser executados pela IDE e também durante o build, dependendo de como o pacote foi instalado e configurado no projeto consumidor.

## Como habilito ou altero a severidade de uma regra?

Use o `.editorconfig` com a chave `dotnet_diagnostic.<ID_DA_REGRA>.severity`. Exemplo:

```editorconfig
[*.cs]
dotnet_diagnostic.ARCH015.severity = warning
```

A Microsoft documenta esse padrão para configurar severidade de regras individualmente via EditorConfig. ([Microsoft Learn][3])

## Como desabilito uma regra?

Configure a severidade como `none`:

```editorconfig
[*.cs]
dotnet_diagnostic.ARCH015.severity = none
```

## Posso transformar uma regra em erro de build?

Sim. Configure a severidade como `error`:

```editorconfig
[*.cs]
dotnet_diagnostic.ARCH015.severity = error
```

Nesse caso, violações da regra podem falhar o build, dependendo da configuração do projeto e do pipeline.

## Por que o diagnóstico aparece na IDE, mas não no CI?

As causas mais comuns são:

* o pacote do analyzer não está instalado no projeto analisado;
* o `.editorconfig` não está sendo aplicado no caminho correto;
* a regra está configurada como `none` ou `silent`;
* o CI está usando SDK diferente do ambiente local;
* o build do CI não está executando análise da mesma forma que a IDE.

## Por que o diagnóstico não aparece em todos os arquivos?

Algumas IDEs podem analisar apenas arquivos abertos ou parte da solução, dependendo da configuração de análise em tempo real. Para validação mais confiável, rode também o build ou os testes do analyzer.

## O analyzer corrige o código automaticamente?

Somente regras que possuem `CodeFixProvider` associado oferecem correção automática. Nem todo diagnóstico precisa ou deve ter code fix.

## Como reportar falso positivo?

Abra uma issue informando:

* ID da regra;
* versão do pacote;
* trecho mínimo de código que reproduz o problema;
* comportamento esperado;
* comportamento atual;
* configuração relevante do `.editorconfig`.

## Como sugerir uma nova regra?

Abra uma issue descrevendo:

* problema que a regra deve evitar;
* exemplos de código inválido;
* exemplos de código válido;
* impacto esperado;
* risco de falso positivo;
* sugestão de severidade padrão.
* 