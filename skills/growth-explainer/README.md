# growth-explainer — Explicar growth com visuais

Explica funil, jornada, teste A/B, leitura de resultado, ciclo de vida, régua de CRM ou árvore de métricas com visuais leves em vez de texto corrido, prontos para levar a um cliente, à diretoria ou a um time não técnico. É uma adaptação da skill `show-me`, da HumanLayer (MIT).

## Instalar

```bash
npx skills add vleineker/skills --skill growth-explainer -a claude-code -g
```

No Codex, troque `-a claude-code` por `-a codex`. Ou copie esta pasta para `~/.claude/skills/growth-explainer/` (Claude Code) ou `~/.agents/skills/growth-explainer/` (Codex). Funciona sozinha, sem depender de outra skill nem de configuração.

## Usar

Descreva o que precisa e o agente carrega a skill, por exemplo: *"Como eu explico esse teste A/B pro cliente, que não é técnico? Me mostra"*. Também dá para chamar com `/growth-explainer` no Claude Code ou `$growth-explainer` no Codex.

## O que tem dentro

| Caminho | O quê |
|---------|-------|
| `SKILL.md` | contrato da resposta, cardápio de formatos, como escolher e erros comuns |
| `agents/openai.yaml` | nome, descrição curta e pedido padrão que o Codex mostra na lista de skills |
| `examples/` | explicação completa de um teste A/B de carrinho abandonado |

Os números dos exemplos são ilustrativos.
