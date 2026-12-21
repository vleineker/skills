# crystallize — Fechar a discussão numa decisão

Fecha uma discussão longa num bloco curto com o que foi decidido, por quê, o que ficou de fora, os próximos passos, quem é responsável e até quando.

## Instalar

```bash
npx skills add vleineker/skills --skill crystallize -a claude-code -g
```

Ou copie esta pasta para `~/.claude/skills/crystallize/`. Funciona sozinha, sem depender de outra skill nem de configuração.

## Usar

Descreva o que precisa e o Claude Code carrega a skill, por exemplo: *"A gente está há meia hora discutindo isso. Fecha a decisão"*. Também dá para chamar com `/crystallize`.

## O que tem dentro

| Caminho | O quê |
|---------|-------|
| `SKILL.md` | quando usar, protocolo, regras e um exemplo de output |
| `references/when-not-to-crystallize.md` | quando crystallize atrapalha e o que fazer no lugar |
| `references/integration.md` | como se encaixa com brainstorm, triangulate, premortem e experiment-design |
| `examples/` | três cenários completos, da discussão aberta à decisão fechada |

Os números dos exemplos são ilustrativos.
