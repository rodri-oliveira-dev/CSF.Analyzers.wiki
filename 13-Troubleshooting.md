# Troubleshooting

## O analyzer nao aparece na IDE

Verifique se o pacote foi restaurado, se o projeto referencia Swa.Analyzers e se a severidade nao esta como 
one.

## Regra aparece na IDE, mas nao no CI

Confirme se o CI roda restore/build no mesmo projeto e se o .editorconfig esta incluido.

## .editorconfig nao e respeitado

Verifique o glob ([*.cs], [tests/**/*.cs], [*.csproj]) e a chave dotnet_diagnostic.<ID>.severity.

## Code fix nao aparece

Nao ha code fixes identificados neste repositorio.

## ARCH030/ARCH032 nao reportam

Essas regras dependem de AdditionalFiles.

`xml
<ItemGroup>
  <AdditionalFiles Include="**\*.csproj" />
  <AdditionalFiles Include="Directory.Build.props" />
</ItemGroup>
`

## Testes falham por orquestracao da .slnx

Use -m:1 em dotnet test, conforme o padrao do repositorio.
