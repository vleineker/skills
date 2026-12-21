# triangulate — Três lentes antes de decidir

Passa uma decisão de growth por três lentes que puxam para lados diferentes (conservador, otimizador, radical) e sintetiza uma recomendação: a lente vencedora define a ação, as outras entram como proteção e como célula de teste.

## Instalar

```bash
npx skills add vleineker/skills --skill triangulate -a claude-code -g
```

No Codex, troque `-a claude-code` por `-a codex`. Ou copie esta pasta para `~/.claude/skills/triangulate/` (Claude Code) ou `~/.agents/skills/triangulate/` (Codex). Funciona sozinha, sem depender de outra skill nem de configuração.

## Usar

Descreva o que precisa e o agente carrega a skill, por exemplo: *"Vale subir o push de 2 para 3 por semana? Olha risco e upside"*. Também dá para chamar com `/triangulate` no Claude Code ou `$triangulate` no Codex.

## O que tem dentro

| Caminho | O quê |
|---------|-------|
| `SKILL.md` | as três lentes, protocolo de síntese e um exemplo curto |
| `agents/openai.yaml` | nome, descrição curta e pedido padrão que o Codex mostra na lista de skills |
| `references/lens-metrics.md` | métricas sugeridas por lente e thresholds de alerta |
| `references/anti-patterns.md` | quando as lentes falham ou são mal aplicadas |
| `references/integration.md` | como se conecta com crystallize, premortem e experiment-design |
| `examples/` | três análises completas com as três lentes |

Os números dos exemplos são ilustrativos.
