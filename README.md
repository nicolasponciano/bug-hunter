# Bug Hunter

Agente de revisão de código para encontrar falhas funcionais, verificar hipóteses e relatar bugs com evidências. O relatório identifica o arquivo, o comportamento esperado, o resultado observado e a correção sugerida.

## Instalação

| Ferramenta | Arquivo deste repositório | Destino pessoal |
|---|---|---|
| Codex | [codex/bug-hunter.toml](codex/bug-hunter.toml) | `~/.codex/agents/bug-hunter.toml` |
| OpenCode | [opencode/bug-hunter.md](opencode/bug-hunter.md) | `~/.config/opencode/agents/bug-hunter.md` |

Copie o arquivo da sua ferramenta para o destino indicado e abra uma nova sessão no projeto. A versão do Codex herda o modelo da sessão. A do OpenCode declara um modelo no frontmatter; ajuste o campo `model` se o seu provedor usar outro identificador.

## Exemplo de uso

> Use o agente bug-hunter para revisar as alterações desta branch. Para cada bug confirmado, indique arquivo, linha e evidência. Separe as hipóteses pendentes.

A validação independente depende da disponibilidade de subagentes no ambiente. Experimentos e correções sugeridas devem ser feitos em cópias do código.
