# Glossario

| Termo | Definicao |
|------|-----------|
| Analyzer | Componente Roslyn que inspeciona codigo e reporta diagnosticos. |
| Diagnostic | Resultado reportado por uma regra, com ID, mensagem, severidade e localizacao. |
| Diagnostic ID | Identificador publico do diagnostico, como ARCH001. |
| DiagnosticDescriptor | Objeto que define metadados do diagnostico. |
| DiagnosticAnalyzer | Classe Roslyn que registra analises e reporta diagnosticos. |
| CodeFixProvider | Classe Roslyn que oferece correcao automatica. Nao identificada neste repo. |
| Severity | Severidade do diagnostico: error, warning, suggestion, silent, none. |
| Category | Categoria usada pelo descriptor. |
| EditorConfig | Arquivo que ajusta severidades e opcoes por escopo. |
| Global AnalyzerConfig | Configuracao global de analyzer aplicada pelo MSBuild/Roslyn. |
| SyntaxNode | No sintatico da arvore C# analisada pelo Roslyn. |
| Symbol | Representacao semantica de tipos, metodos e membros. |
| Operation | Modelo semantico Roslyn para operacoes de codigo. |
| Compilation | Conjunto compilavel de syntax trees, referencias e opcoes. |
| AdditionalFiles | Arquivos extras entregues ao analyzer, usados por regras MSBuild. |
| False positive | Diagnostico reportado em codigo que deveria ser aceito. |
| False negative | Problema real que a regra nao reportou. |
| Suppression | Desabilitacao ou reducao de severidade por .editorconfig ou mecanismo equivalente. |
| ARCH### | Prefixo e numeracao das regras publicas deste projeto. |
