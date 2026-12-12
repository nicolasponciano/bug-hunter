# Bug Hunter

Agente de revisão de código para encontrar falhas funcionais, verificar hipóteses e relatar bugs com evidências. O relatório identifica o arquivo, o comportamento esperado, o resultado observado e a correção sugerida.

## Instalação

| Ferramenta | Arquivo deste repositório | Destino pessoal |
|---|---|---|
| Codex | [codex/bug-hunter.toml](codex/bug-hunter.toml) | `~/.codex/agents/bug-hunter.toml` |
| OpenCode | [opencode/bug-hunter.md](opencode/bug-hunter.md) | `~/.config/opencode/agents/bug-hunter.md` |
| Claude Code | [claude/bug-hunter.md](claude/bug-hunter.md) | `~/.claude/agents/bug-hunter.md` (ou `.claude/agents/` no projeto) |

Copie o arquivo da sua ferramenta para o destino indicado e abra uma nova sessão no projeto. A versão do Codex herda o modelo da sessão. A do OpenCode declara um modelo no frontmatter; ajuste o campo `model` se o seu provedor usar outro identificador. A do Claude Code usa `model: inherit` e herda o modelo da sessão.

## Exemplo de uso

> Use o agente bug-hunter para revisar as alterações desta branch. Para cada bug confirmado, indique arquivo, linha e evidência. Separe as hipóteses pendentes.

### Claude Code

No Claude Code, um subagente não pode chamar outros subagentes. Por isso o agente tem dois modos:

- **Caça**: faz as fases de leitura e prova sozinho e termina o relatório com uma lista de alegações no formato `VERIFICAR: ...`.
- **Verificação**: quando o prompt começa com `VERIFICAR:`, recebe uma única alegação, sem o raciocínio de quem a levantou, e tenta prová-la ou rejeitá-la.

A sessão principal faz o papel do segundo agente, lançando uma nova instância para cada alegação:

> Use o agente bug-hunter para revisar as alterações desta branch e depois verifique cada bug que ele encontrar com outra instância.

A validação independente depende da disponibilidade de subagentes no ambiente. Experimentos e correções sugeridas devem ser feitos em cópias do código.
