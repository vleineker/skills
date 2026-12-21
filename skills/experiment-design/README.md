# experiment-design — Da hipótese ao documento de experimento

Transforma uma hipótese em texto livre num documento de experimento pronto para alinhar com o time: hipótese formal, métricas, desenho, amostra calculada, riscos e critério de decisão definido antes de o teste começar.

## Instalar

```bash
npx skills add vleineker/skills --skill experiment-design -a claude-code -g
```

No Codex, troque `-a claude-code` por `-a codex`. Ou copie esta pasta para `~/.claude/skills/experiment-design/` (Claude Code) ou `~/.agents/skills/experiment-design/` (Codex). Funciona sozinha, sem depender de outra skill nem de configuração.

## Usar

Descreva o que precisa e o agente carrega a skill, por exemplo: *"Quero testar uma régua de segunda compra com holdout. Quanto de amostra eu preciso?"*. Também dá para chamar com `/experiment-design` no Claude Code ou `$experiment-design` no Codex.

## O que tem dentro

| Caminho | O quê |
|---------|-------|
| `SKILL.md` | input, output, regras de bolso para amostra e o stress-test antes de entregar |
| `agents/openai.yaml` | nome, descrição curta e pedido padrão que o Codex mostra na lista de skills |
| `references/experiment-doc-template.md` | template do documento, seção por seção |
| `references/sizing.md` | fórmula de amostra para proporções, grupos desiguais (holdout), duração e erros comuns |
| `examples/` | documento completo de um holdout numa régua de segunda compra |

Os números dos exemplos são ilustrativos.
