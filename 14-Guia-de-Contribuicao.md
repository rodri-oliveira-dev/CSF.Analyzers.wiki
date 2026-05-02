# Guia de Contribuicao

## Preparar ambiente

Use o SDK definido em `global.json`: `10.0.203` com roll-forward `latestFeature`.

```bash
dotnet restore ./Swa.Analyzers.slnx
dotnet build ./Swa.Analyzers.slnx --configuration Release --no-restore
dotnet test ./Swa.Analyzers.slnx --configuration Release -m:1
```

## Commits

O `AGENTS.md` recomenda Conventional Commits quando commits forem solicitados: `feat:`, `fix:`, `refactor:`, `test:`, `docs:` e `chore:`.

## Checklist de Pull Request

- [ ] Mudanca pequena e focada.
- [ ] Testes adicionados ou atualizados quando comportamento muda.
- [ ] Documentacao de regra atualizada quando regra muda.
- [ ] SampleApp atualizado quando nova regra ou exemplo publico muda.
- [ ] README atualizado quando lista publica/configuracao muda.
- [ ] `AnalyzerReleases.Unshipped.md` atualizado quando aplicavel.
- [ ] `CHANGELOG.md` atualizado quando versao ou release exige.
- [ ] Restore, build e testes relevantes executados.
