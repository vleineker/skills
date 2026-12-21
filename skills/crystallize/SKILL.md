---
name: crystallize
description: Use para fechar uma discussão longa com uma decisão registrada antes de executar — quando há 3 ou mais opções em aberto sem escolha clara, quando a conversa passou de uns 15 minutos sem convergir, ou logo depois de um brainstorm, antes de entrar em implementação. Acionar quando alguém diz "fecha isso", "cristaliza", "o que a gente decidiu afinal?", "vamos decidir", "estamos andando em círculo", ou quando o time está prestes a executar sem uma decisão explícita.
argument-hint: "[contexto da decisão — opcional]"
metadata:
  version: "1.0.0"
---

# Crystallize — Fechar a discussão numa decisão

Transforma uma discussão aberta em um bloco curto com o que foi decidido, por quê, o que
ficou de fora, os próximos passos, quem é responsável e até quando.

## Quando usar

- Discussão com 3 ou mais opções em aberto sem escolha clara
- Mais de uns 15 minutos de conversa sem convergência
- Usuário prestes a executar sem uma decisão explícita
- Fim de um brainstorm, antes da implementação

Não usar quando a decisão já foi tomada (nesse caso, só registrar) ou quando há apenas 2
opções simples com uma claramente melhor. Mais casos em
`references/when-not-to-crystallize.md`.

## Protocolo

Produzir um bloco estruturado com os 6 campos obrigatórios:

```text
DECISÃO: [uma frase imperativa — o que foi decidido]

JUSTIFICATIVA: [2-3 linhas — por que essa opção vence as outras]

FORA DO ESCOPO: [o que foi descartado de forma explícita, e por quê]

PRÓXIMOS PASSOS:
  1. [ação concreta, com responsável]
  2. [ação concreta, com responsável]
  (máximo 4 itens)

OWNER: [pessoa ou time responsável pela execução]

DEADLINE: [data ou marco — se não estiver claro, perguntar antes de preencher]
```

## Regras

1. **Não adicionar opções novas** durante o crystallize. A janela de brainstorm está fechada.
2. **Perguntar se o owner não estiver claro.** Nunca assumir quem é responsável.
3. **Perguntar se o deadline não foi mencionado.** Não inventar data.
4. **Manter FORA DO ESCOPO explícito.** Uma decisão sem descarte registrado deixa as opções perdedoras voltando para a mesa depois.
5. **O output cabe em uma tela.** Se não couber, a decisão ainda não está fechada.

## Exemplo de output

```text
DECISÃO: Lançar a régua de carrinho abandonado só por e-mail neste mês e
deixar push e WhatsApp para o mês seguinte.

JUSTIFICATIVA: O e-mail já tem template, gatilho e acompanhamento prontos,
então sai em 1 semana. Push depende de uma integração de evento que o time
de app só entrega no fim do mês. WhatsApp tem custo por mensagem que ainda
não está no orçamento aprovado.

FORA DO ESCOPO: WhatsApp neste trimestre (sem orçamento aprovado); cupom no
primeiro lembrete (vai para um teste separado depois de medir a régua sem
incentivo).

PRÓXIMOS PASSOS:
  1. CRM monta os 3 e-mails e o gatilho de 1h, 24h e 72h
  2. Dados define o holdout de 10% e o acompanhamento de conversão
  3. Time de app confirma a data da integração de evento para push
  4. Líder de growth revisa e aprova antes de ligar

OWNER: Analista de CRM (execução) / líder de growth (aprovação)

DEADLINE: régua no ar na segunda-feira da próxima semana
```

## Aprofundamento (carregar sob demanda)

- `examples/` — 3 cenários completos, da discussão aberta à decisão fechada
  - `01-sprint-prioritization.md` — priorizar 4 iniciativas de CRM numa sprint de 2 semanas
  - `02-segmentation-architecture.md` — decidir onde fica a lógica de segmentação da base
  - `03-campaign-targeting.md` — escolher segmento, canal e frequência de uma campanha de recompra
- `references/when-not-to-crystallize.md` — quando crystallize atrapalha e o que fazer no lugar
- `references/integration.md` — como crystallize se encaixa com brainstorm, triangulate, premortem e experiment-design
