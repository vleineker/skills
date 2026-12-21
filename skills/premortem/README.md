# premortem — Stress-test por falha imaginada

Imagina que o plano já falhou e reconstrói como, para achar os riscos antes da execução. Segue o método de Gary Klein: em vez de defender o plano, procurar a explicação da falha.

## Instalar

```bash
npx skills add vleineker/skills --skill premortem -a claude-code -g
```

Ou copie esta pasta para `~/.claude/skills/premortem/`. Funciona sozinha, sem depender de outra skill nem de configuração.

## Usar

Descreva o que precisa e o Claude Code carrega a skill, por exemplo: *"Vamos lançar essa campanha de recompra na segunda. Faz um premortem"*. Também dá para chamar com `/premortem`.

## O que tem dentro

| Caminho | O quê |
|---------|-------|
| `SKILL.md` | protocolo, formato do output, regras e como saber se ficou bem-feito |
| `examples/` | premortem completo do lançamento de uma régua de recompra com cupom |

Os números dos exemplos são ilustrativos.
