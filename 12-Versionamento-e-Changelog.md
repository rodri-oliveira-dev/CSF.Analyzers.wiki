# Versionamento e Changelog

O projeto usa VersionPrefix em src/Swa.Analyzers.Core/Swa.Analyzers.Core.csproj como fonte de verdade da versao.

## SemVer

A partir de 1.0.0, docs/release.md declara Semantic Versioning:

- MAJOR: mudancas incompativeis para consumidores.
- MINOR: novas regras ARCH, opcoes publicas ou capacidades compativeis.
- PATCH: correcoes compativeis de bugs, falsos positivos, falsos negativos, documentacao, exemplos, build ou empacotamento.

CHANGELOG.md existe e contem secoes Added, Changed, Fixed e Breaking Changes.

scripts/Validate-Release.ps1 verifica consistencia entre regras, documentacao, testes, SampleApp, changelog e versao.
