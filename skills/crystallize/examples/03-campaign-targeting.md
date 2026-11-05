# Exemplo — Escolher segmento, canal e frequência de uma campanha de recompra

Caso ilustrativo de um e-commerce de suplementos. Os números servem para mostrar o
método.

**Contexto:** dados e CRM discutem há 25 minutos o público, o canal e a frequência da
campanha de recompra do mês. Os números estão na mesa, mas a decisão não sai.

---

## Input (discussão aberta)

**Opções em disputa:**

1. **Clientes de alta frequência + push 2 vezes por semana** — 8 mil clientes com 5 ou mais pedidos no ano. Clique histórico de push de 4% nesse grupo. Risco: o opt-out de push desse grupo subiu nas últimas campanhas mais intensas.
2. **Clientes de frequência média + e-mail 1 vez por semana** — 35 mil clientes com 2 a 4 pedidos no ano. Clique de e-mail de 2%. Menos retorno por pessoa, mas público maior e canal com risco menor de opt-out.
3. **Segmentação combinada** — alta frequência recebe push 2 vezes por semana, frequência média recebe e-mail semanal, e quem tem 1 pedido recebe 1 push por mês. Maior retorno potencial, mas depende de um limite de frequência entre canais que ainda não existe.

**Restrições mencionadas:**

- O limite de frequência entre canais está previsto para a próxima sprint
- A campanha precisa estar no ar no dia 25
- O time de CRM tem uma pessoa disponível para montar a campanha

---

## Aplicando o protocolo

```text
DECISÃO: Lançar no dia 25 a campanha para frequência média por e-mail,
1 vez por semana, e adiar push para alta frequência até o limite de
frequência entre canais estar no ar.

JUSTIFICATIVA: É a única opção que cabe no prazo sem depender de algo
que ainda não existe. O e-mail atinge o maior público com o menor risco
de opt-out. Push 2 vezes por semana para alta frequência sem limite entre
canais repete o padrão que já subiu o opt-out desse grupo. A segmentação
combinada depende do limite de frequência e não cabe até o dia 25.

FORA DO ESCOPO: push 2 vezes por semana sem limite de frequência (risco
de opt-out já observado); construir o limite de frequência agora (já
está na próxima sprint); segmentação combinada neste mês (volta quando o
limite estiver pronto).

PRÓXIMOS PASSOS:
  1. Dados extrai o segmento de frequência média e o baseline de recompra
     em 14 dias
  2. CRM monta 4 e-mails semanais e define um holdout de 10%
  3. CRM agenda a revisão da segmentação combinada para a semana em que
     o limite de frequência entrar no ar
  4. Líder de growth valida público e conteúdo até o dia 23

OWNER: Analista de CRM

DEADLINE: campanha no ar no dia 25; revisão da segmentação combinada na
primeira semana depois da entrega do limite de frequência
```

---

## O que o exemplo mostra

- A opção escolhida tem retorno potencial menor que a segmentação combinada. Entre as que cabiam no prazo e nas dependências reais, é a de maior retorno.
- A opção 3 ficou fora deste mês com uma data de revisão amarrada a um evento (a entrega do limite de frequência), o que evita que ela suma.
- O risco de opt-out entrou na justificativa como algo já observado nas últimas campanhas.
