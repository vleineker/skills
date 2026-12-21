# crystallize — Fechar a discussão numa decisão

Fecha uma discussão longa num bloco curto com o que foi decidido, por quê, o que ficou de fora, os próximos passos, quem é responsável e até quando.

## Instalar

```bash
npx skills add vleineker/skills --skill crystallize -a claude-code -g
```

No Codex, troque `-a claude-code` por `-a codex`. Ou copie esta pasta para `~/.claude/skills/crystallize/` (Claude Code) ou `~/.agents/skills/crystallize/` (Codex). Funciona sozinha, sem depender de outra skill nem de configuração.

## Usar

Descreva o que precisa e o agente carrega a skill, por exemplo: *"A gente está há meia hora discutindo isso. Fecha a decisão"*. Também dá para chamar com `/crystallize` no Claude Code ou `$crystallize` no Codex.

## O que tem dentro

| Caminho | O quê |
|---------|-------|
| `SKILL.md` | quando usar, protocolo, regras e um exemplo de output |
| `agents/openai.yaml` | nome, descrição curta e pedido padrão que o Codex mostra na lista de skills |
| `references/when-not-to-crystallize.md` | quando crystallize atrapalha e o que fazer no lugar |
| `references/integration.md` | como se encaixa com brainstorm, triangulate, premortem e experiment-design |
| `examples/` | três cenários completos, da discussão aberta à decisão fechada |

Os números dos exemplos são ilustrativos.
