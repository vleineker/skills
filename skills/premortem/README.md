# premortem — Stress-test por falha imaginada

Imagina que o plano já falhou e reconstrói como, para achar os riscos antes da execução. Segue o método de Gary Klein: em vez de defender o plano, procurar a explicação da falha.

## Instalar

```bash
npx skills add vleineker/skills --skill premortem -a claude-code -g
```

No Codex, troque `-a claude-code` por `-a codex`. Ou copie esta pasta para `~/.claude/skills/premortem/` (Claude Code) ou `~/.agents/skills/premortem/` (Codex). Funciona sozinha, sem depender de outra skill nem de configuração.

## Usar

Descreva o que precisa e o agente carrega a skill, por exemplo: *"Vamos lançar essa campanha de recompra na segunda. Faz um premortem"*. Também dá para chamar com `/premortem` no Claude Code ou `$premortem` no Codex.

## O que tem dentro

| Caminho | O quê |
|---------|-------|
| `SKILL.md` | protocolo, formato do output, regras e como saber se ficou bem-feito |
| `agents/openai.yaml` | nome, descrição curta e pedido padrão que o Codex mostra na lista de skills |
| `examples/` | premortem completo do lançamento de uma régua de recompra com cupom |

Os números dos exemplos são ilustrativos.
