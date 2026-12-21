---
name: growth-explainer
description: Use quando alguém precisa entender ou explicar visualmente um tema de growth ou lifecycle (funil, jornada, teste A/B, leitura de resultado, ciclo de vida, régua de CRM, árvore de métricas), para si ou para levar a um cliente, à diretoria ou a um time não técnico. Acionar em pedidos como "me mostra", "desenha isso", "como eu explico isso pro cliente", "tem muito texto, mostra visualmente", "explica esse teste pra quem não é técnico". Para o documento completo de um experimento, use experiment-design.
argument-hint: "[tema, ou vazio para o tema da conversa]"
metadata:
  version: "1.0.0"
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: HumanLayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

# Growth explainer

Adaptação da [`show-me`](https://github.com/humanlayer/skills) (HumanLayer, MIT) para growth e lifecycle: em vez de call stacks e árvores de componentes, funis, jornadas, testes A/B, ciclos de vida e réguas. O público final costuma ser um cliente, a diretoria ou um time não técnico, então o visual carrega a explicação e o texto só legenda.

## Contrato da resposta

A resposta tem estas partes, nesta ordem, e nada além delas:

1. **Uma frase** com o ponto principal, que o usuário possa repetir a quem vai ouvir.
2. **De 1 a 3 visuais** do cardápio abaixo, cada um com no máximo 2 linhas de legenda logo acima. Escolher o menor conjunto que responde à pergunta.
3. **Para você** (só para o usuário, nunca para o cliente): até 3 bullets de uma ou duas linhas, sem sub-bullets, com os dados a puxar, a premissa mais frágil ou a pegadinha estatística. Conta de amostra entra como resultado e premissas numa linha só.

Quando o pedido é para levar a outra pessoa, as partes 1 e 2 já saem prontas para colar: português simples, sem jargão sem explicação na mesma linha ("conversão, ou seja, quantos de cada 100 compraram").

## Números

- Número do cliente: usar e dizer a fonte na legenda ("dados de out/26 que você mandou").
- Sem dado do cliente: escrever o lugar do número (`__%`, `N`) ou um número redondo marcado como `ilustrativo` no próprio visual. Número ilustrativo explica o mecanismo; nunca é apresentado como "comum no mercado" ou benchmark sem fonte lida na sessão.
- Tamanho de amostra, duração e intervalo de confiança: calcular com python (proporção, alfa 5%, poder 80%) e mostrar as premissas; nunca estimar de cabeça.

## Cardápio

**Funil**: onde as pessoas caem. Barras proporcionais, taxa entre etapas e a maior queda marcada.

```text
Visitou o produto   ████████████████████  100%
Pôs no carrinho     ████████░░░░░░░░░░░░   40%   ↓ 60%
Iniciou checkout    █████░░░░░░░░░░░░░░░   25%   ↓ 38%
Comprou             ██░░░░░░░░░░░░░░░░░░   10%   ↓ 60%  ← maior queda
```

**Jornada ou fluxo**: caminhos e decisões do cliente, como árvore de texto ou Mermaid `flowchart LR`.

```text
Abandonou o carrinho
├── tem app com push ativo → push em 1h
└── sem push              → só e-mail em 24h
```

**Ciclo de vida**: estados do cliente e o que o move entre eles. Mermaid `stateDiagram-v2`, com o canal ou gatilho nas setas.

```mermaid
stateDiagram-v2
    Novo --> Ativo: 2º pedido em 30 dias
    Ativo --> EmRisco: passou 2 ciclos sem pedir
    EmRisco --> Ativo: régua de reativação
    EmRisco --> Perdido: 90 dias sem pedir
```

**Régua (cadência)**: o que sai, quando e por qual canal, numa linha do tempo.

```text
D+0 ──── D+1h ──────── D+1 ──────────── D+3
gatilho   push          e-mail           e-mail com cupom
          "esqueceu?"   lembrete + foto  só se não comprou
```

**Teste A/B, desenho**: o sorteio, o que muda entre os grupos, a métrica que decide e as métricas de proteção.

```text
Quem entra: todo carrinho abandonado    Sorteio: 50/50
┌─ A (controle) ─────────┐  ┌─ B (variante) ─────────┐
│ e-mail em 24h          │  │ push em 1h             │
│                        │  │ e-mail em 24h          │
└────────────────────────┘  └────────────────────────┘
Decide: compras em 7 dias por carrinho abandonado (o grupo todo, não só quem clicou)
Proteção: descadastro de e-mail · push desativado · ticket médio
Duração: __ semanas cheias (pela amostra calculada)
```

**Teste A/B, leitura do resultado**: a diferença e a incerteza no mesmo desenho, com a decisão escrita.

```text
Diferença de B sobre A, em compras por 100 carrinhos (intervalo de 95%), 3 mil carrinhos por grupo, ilustrativo
           −1         0        +1        +2        +3
            |---------|---------|---------|---------|
B − A               [==========●==========]               +0,9 (de −0,2 a +2,0)
Leitura: o intervalo passa pelo zero → ainda não dá para dizer que o push ajuda.
```

**Árvore de métricas**: da métrica que importa até as alavancas que o time mexe.

```text
Receita mensal
├── clientes ativos
│   ├── novos (aquisição)
│   └── que voltaram (retenção ← régua mexe aqui)
└── receita por cliente
    ├── pedidos por mês
    └── ticket médio
```

**Coorte**: retenção por mês de entrada, tabela pequena (até 6 linhas e 4 colunas), com a célula que conta a história em negrito.

**Antes e depois**: `diff` quando a forma já existe e só uma parte muda (uma régua, uma jornada, uma árvore).

```diff
 Abandonou o carrinho
+  1h:  push "esqueceu algo?"
   24h: e-mail lembrete
-  72h: e-mail com cupom de 10%
+  72h: e-mail com cupom, só para carrinho acima de R$ 150
```

**HTML focado**: quando a pessoa vai ficar com o material, ou o conceito não cabe nos formatos acima. Um arquivo só (diagrama, one-pager ou 3 a 5 slides), na identidade visual de quem vai apresentar, com título que diz o insight ("A maior queda é no checkout", não "Funil de compra"). Usar os rótulos e números reais, funcionar no celular e abrir o arquivo no navegador para o usuário.

## Escolher o formato

| A pergunta é... | Formato |
|---|---|
| onde perdemos gente? | Funil, ou coorte se for ao longo do tempo |
| o que acontece com o cliente depois de X? | Jornada ou ciclo de vida |
| o que a régua manda e quando? | Régua |
| como vai funcionar o teste? | Teste A/B, desenho |
| ganhou ou não ganhou? | Teste A/B, leitura |
| qual número importa e o que mexe nele? | Árvore de métricas |
| o que muda na proposta? | Antes e depois |

## Erros comuns

| Erro | Correção |
|---|---|
| Visual vira enfeite no meio de seções de prosa | O contrato manda: frase, visuais, "Para você". Legenda de até 2 linhas |
| Número de mercado sem fonte para preencher o desenho | `__%` ou número redondo marcado `ilustrativo` |
| Aproveitar para redesenhar a proposta ou oferecer slides | Responder só ao que foi perguntado; sugestão nova vai em um bullet do "Para você" |
| Mermaid na resposta do terminal, onde não renderiza | No terminal, formatos em texto; Mermaid quando vai para doc, HTML ou chat que renderiza |
| Leitura de teste só com "ganhou" ou "não ganhou" | Sempre a diferença com o intervalo e a decisão em uma linha |
| "Para você" vira um relatório com sub-bullets | Três bullets curtos; o resto o usuário pergunta |

Exemplo completo: [examples/01-ab-test-cart-abandonment.md](examples/01-ab-test-cart-abandonment.md). Os números dos exemplos são ilustrativos.
