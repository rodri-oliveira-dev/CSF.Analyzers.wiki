# Configuracao via EditorConfig

As regras podem ter severidade ajustada pelo padrao Roslyn `dotnet_diagnostic.<ID>.severity`.

```editorconfig
[*.cs]
dotnet_diagnostic.ARCH001.severity = warning
dotnet_diagnostic.ARCH020.severity = error
dotnet_diagnostic.ARCH003.severity = none
```

## Severidades

- `error`: falha o build quando o diagnostico e reportado.
- `warning`: aparece como aviso.
- `suggestion`: aparece como sugestao no IDE.
- `silent`: mantem a regra ativa com baixo destaque visual.
- `none`: desabilita a regra naquele escopo.

## Escopo

```editorconfig
[*.cs]
dotnet_diagnostic.ARCH015.severity = warning

[tests/**/*.cs]
dotnet_diagnostic.ARCH003.severity = none

[*.csproj]
dotnet_diagnostic.ARCH030.severity = warning
```

## Opcoes customizadas identificadas

```editorconfig
[*.cs]
dotnet_diagnostic.ARCH015.route_language = pt-BR
dotnet_diagnostic.ARCH015.additional_verbs = ["ativar", "inativar", "recalcular"]
dotnet_diagnostic.ARCH020.allowed_routes = ["/internal/status", "/diagnostics/*"]
dotnet_diagnostic.ARCH020.allowed_methods = ["Ping"]
dotnet_diagnostic.ARCH020.ignored_namespaces = ["Sample.PublicEndpoints"]
dotnet_diagnostic.ARCH023.allowed_namespaces = ["MyApp.Infrastructure.Time"]
dotnet_diagnostic.ARCH023.allowed_types = ["MachineTimeSource"]
dotnet_diagnostic.ARCH023.ignore_simple_logging = true
dotnet_diagnostic.ARCH026.disallow_any_origin = true
dotnet_diagnostic.ARCH027.core_namespace_patterns = "*.Domain;*.Application"
dotnet_diagnostic.ARCH027.forbidden_namespace_patterns = "Microsoft.EntityFrameworkCore;Microsoft.AspNetCore;StackExchange.Redis;Npgsql"
dotnet_diagnostic.ARCH027.allowed_namespace_patterns =
dotnet_diagnostic.ARCH027.ignore_tests = true
dotnet_diagnostic.ARCH028.allow_non_public_setters = true
dotnet_diagnostic.ARCH029.entity_namespaces = ["MyApp.Domain.Entities", "MyApp.Domain.Aggregates"]
dotnet_diagnostic.ARCH029.entity_base_types = ["Entity", "AggregateRoot"]
dotnet_diagnostic.ARCH029.allow_internal_setters = false
dotnet_diagnostic.ARCH031.minimum_target_framework = net9.0
dotnet_diagnostic.ARCH031.report_local_variables = true
```

```editorconfig
[*.csproj]
dotnet_diagnostic.ARCH030.allowed_packages = ["Microsoft.NET.Test.Sdk", "xunit", "coverlet.collector"]
dotnet_diagnostic.ARCH030.allowed_project_patterns = ["*.Tests.csproj", "*.Benchmarks.csproj"]
dotnet_diagnostic.ARCH032.ignored_properties = ["TargetFramework", "TargetFrameworks", "AssemblyName", "RootNamespace"]
dotnet_diagnostic.ARCH032.compare_values = true
```

Arrays JSON malformados sao ignorados conforme a regra; booleanos invalidos voltam ao default documentado nas paginas de regra em `docs/rules`.
