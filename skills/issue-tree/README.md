# issue-tree — Do "por quê?" ao "o que fazer primeiro"

Quebra uma métrica que piorou numa árvore de hipóteses MECE: primeiro as causas, depois as soluções por alavanca (CRM, CRO, mídia paga) só para as causas que sobrevivem, e por fim a priorização com critério explícito (WSJF, RICE ou, sem causa confirmada, as medições).

## Instalar

```bash
npx skills add vleineker/skills --skill issue-tree -a claude-code -g
```

Ou copie esta pasta para `~/.claude/skills/issue-tree/`. Funciona sozinha, sem depender de outra skill nem de configuração.

## Usar

Descreva o que precisa e o Claude Code carrega a skill, por exemplo: *"A retenção de 30 dias caiu de 40% para 32%. Abre isso em MECE e me diz por onde começar"*. Também dá para chamar com `/issue-tree`.

## O que tem dentro

| Caminho | O quê |
|---------|-------|
| `SKILL.md` | vocabulário, passos e formato da saída |
| `references/sources.md` | de onde vem o método e o que é escolha de desenho |
