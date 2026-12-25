# skills

![Gralha-azul em cima de um notebook, de olho num bug laranja na tela, ao lado do nome skills](./assets/banner.png)

Skills do Claude Code e do Codex para decisões de growth e lifecycle: desenhar experimentos,
testar planos contra falha, comparar caminhos por risco e upside, e fechar discussões
numa decisão registrada.

Foram escritas para quem toca growth ou CRM numa empresa B2C digital e usa o Claude Code
ou o Codex no dia a dia. Cada skill funciona sozinha, sem configuração extra.

> Se alguma skill te poupou trabalho, deixe uma estrela no repo. É de graça e ajuda
> outras pessoas de growth a encontrarem estas skills.

## As skills

| Skill | O que faz |
|-------|-----------|
| [`issue-tree`](./skills/issue-tree) | Quebra uma métrica que piorou numa árvore de hipóteses MECE, abre soluções por alavanca (CRM, CRO, mídia paga) e prioriza com critério explícito. |
| [`experiment-design`](./skills/experiment-design) | Transforma uma hipótese em texto livre num documento de experimento com métricas, amostra calculada, riscos e critério de decisão. |
| [`premortem`](./skills/premortem) | Imagina que o plano já falhou e reconstrói como, para achar os riscos antes da execução. |
| [`triangulate`](./skills/triangulate) | Passa uma decisão por três lentes (conservador, otimizador, radical) e sintetiza uma recomendação com proteção e célula de teste. |
| [`crystallize`](./skills/crystallize) | Fecha uma discussão longa num bloco com decisão, justificativa, o que ficou de fora, próximos passos, responsável e prazo. |
| [`growth-explainer`](./skills/growth-explainer) | Explica funil, jornada, teste A/B, ciclo de vida, régua de CRM ou árvore de métricas com visuais leves em vez de texto corrido, prontos para levar a um cliente ou time não técnico. |

## Instalação

Requer Node.js 22.20 ou mais recente.

```bash
npx skills add vleineker/skills
```

O comando pergunta quais skills instalar e para qual agente. Para instalar todas no
Claude Code, em todos os seus projetos:

```bash
npx skills add vleineker/skills --skill '*' -a claude-code -g -y
```

Sem `-g`, as skills ficam só no projeto atual. Para ver a lista antes de instalar:

```bash
npx skills add vleineker/skills --list
```

Para instalar uma skill só, passe o nome dela:

```bash
npx skills add vleineker/skills --skill premortem -a claude-code -g
```

Sem Node, dá para copiar a pasta da skill direto para o Claude Code:

```bash
git clone https://github.com/vleineker/skills.git
cp -r skills/skills/premortem ~/.claude/skills/
```

No Codex, use `-a codex` no `npx skills add` ou copie a pasta para `~/.agents/skills/`.
Cada skill traz um `agents/openai.yaml` com o nome e o pedido padrão que o Codex mostra.

O README de cada skill traz o comando dela e o que tem dentro da pasta.

## Como usar

O Claude Code carrega uma skill quando o pedido combina com a descrição dela. Na prática,
basta descrever o que você precisa:

- "Quero testar uma régua de segunda compra com holdout. Quanto de amostra eu preciso?" → `experiment-design`
- "Vamos lançar essa campanha de recompra na segunda. Faz um premortem." → `premortem`
- "Vale subir o push de 2 para 3 por semana? Olha risco e upside." → `triangulate`
- "A gente está há meia hora discutindo isso. Fecha a decisão." → `crystallize`
- "Como eu explico esse teste A/B pro cliente, que não é técnico? Me mostra." → `growth-explainer`

Também dá para chamar pelo nome no Claude Code, com `/experiment-design`, `/premortem`, `/triangulate`,
`/crystallize` ou `/growth-explainer`, seguido do contexto. No Codex, o mesmo nome com `$`
na frente (`$premortem`).

As skills se complementam. Uma sequência comum numa decisão grande: `triangulate` para
escolher o caminho, `premortem` para testar a escolha, `crystallize` para registrar a
decisão e `experiment-design` para desenhar o teste que ela pede.

Cada skill tem uma pasta `examples/` com casos completos de B2C (régua de e-mail,
recompra, holdout na base, frequência de push). Os números dos exemplos são
ilustrativos.

## Licença

As skills estão sob a licença MIT. Ver [LICENSE](LICENSE).

O nome vleineker e a gralha-azul, inclusive a imagem `assets/banner.png`, ficam fora dessa
licença. Para usar, veja os Termos de uso em [vleineker.com/termos](https://vleineker.com/termos).

## Autor

Vitor Leineker — [vleineker.com](https://vleineker.com)

Quem quiser esse método aplicado à própria base pode pedir o diagnóstico gratuito em
<https://vleineker.com/#diagnostico>.
