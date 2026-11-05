# Exemplo — Dividir um orçamento de cupom entre segmentos numa campanha de recompra

Números ilustrativos, escolhidos para mostrar o método.

**Cenário:** um e-commerce de beleza tem R$ 120 mil de orçamento de cupom para o
trimestre. Três segmentos disputam o dinheiro:

- **Ex-recorrentes:** 40 mil clientes com 3 ou mais pedidos que não compram há 6 a 12 meses
- **Churn precoce:** 60 mil clientes com 1 pedido e sem segunda compra em 60 a 180 dias
- **Cadastrados sem compra:** 80 mil pessoas com cadastro, sem pedido, que visitaram o site nos últimos 30 dias

Ticket médio de R$ 180, margem de contribuição de 30%, cupom de R$ 25.

---

## Lente 1 — Conservador (risco)

**Pergunta:** O que pode dar errado e qual o custo de se proteger?

- **Pior cenário realista:** o cupom vai para quem compraria de qualquer jeito. A receita sobe na planilha, mas a margem cai, e a base aprende a esperar cupom para comprar.
- **Métrica crítica:** margem incremental contra o custo do cupom, medida contra um holdout. A receita sozinha engana quando há desconto.
- **Conta de margem para os ex-recorrentes:** receita incremental de R$ 288 mil (ver Otimizador) × 30% de margem = R$ 86,4 mil, contra R$ 64 mil de cupom. Sobram ~R$ 22 mil, ou 1,35× o custo. **[inferência]** É positivo, mas estreito: se a resposta for um pouco menor que a premissa, a campanha passa a perder dinheiro.
- **Proteção:** holdout de 20% em cada segmento que recebe cupom. Cupom com pedido mínimo acima do ticket médio, para que o desconto não caia em pedidos pequenos.
- **Guardrail:** se o lift dos ex-recorrentes contra o holdout ficar abaixo de 3 pp na primeira semana, parar o envio de cupom nesse segmento e realocar o orçamento.

---

## Lente 2 — Otimizador (eficiência)

**Pergunta:** Como extrair o máximo do que já temos?

- **Alavanca:** ex-recorrentes já compraram várias vezes; voltar exige menos convencimento do que conquistar alguém novo.
- **O que os dados mostram:** numa campanha anterior com cupom, ex-recorrentes responderam com 8% de compra, contra 3% de retorno orgânico no mesmo período. **[dado ilustrativo]**
- **Conta:** 32 mil no tratamento (40 mil menos o holdout de 8 mil) × 8% = 2.560 pedidos. Desses, 32 mil × 3% = 960 viriam sem cupom, então 1.600 são incrementais. 1.600 × R$ 180 = R$ 288 mil de receita incremental. O cupom vai para os 2.560 pedidos: 2.560 × R$ 25 = R$ 64 mil. **[inferência sobre os dados acima]**
- **Razão:** R$ 288 mil de receita incremental ÷ R$ 64 mil de custo = 4,5× em receita, 1,35× em margem.
- **Cadastrados sem compra:** visitaram o site recentemente, então têm intenção. Com holdout de 20%, ficam 64 mil no tratamento. Com 2% de conversão, 64 mil × 2% = 1.280 primeiros pedidos × R$ 25 = R$ 32 mil de cupom. **[premissa: 2% de conversão]**

---

## Lente 3 — Radical (upside)

**Pergunta:** Se não houvesse risco, o que faríamos?

- **Hipótese:** o churn precoce tem motivos diferentes, e um cupom genérico não responde a nenhum deles. Inferir o motivo provável pelo primeiro pedido (produto com avaliação ruim, entrega atrasada, compra que parece presente) e mandar uma mensagem para cada caso: troca facilitada, frete expresso, sugestão para uso próprio.
- **Referência de mercado:** campanhas de win-back segmentadas pelo motivo de saída costumam converter melhor que as genéricas; quanto melhor, depende da base e precisa ser medido.
- **Experimento:** célula de 10% do churn precoce (6 mil clientes), com mensagem por motivo e cupom de R$ 25. Os outros 54 mil do segmento ficam sem a campanha e servem de controle. Com 6% de resposta, 360 pedidos × R$ 25 = R$ 9 mil de cupom. **[premissa: 6% de resposta]**
- **O que estamos evitando:** classificar o motivo dá trabalho de dados, e o e-mail genérico sai mais rápido.
- **Teto a quebrar:** o churn precoce é o maior segmento (60 mil). Se a abordagem por motivo funcionar, é ele que tem mais volume para escalar no trimestre seguinte.

---

## Síntese e recomendação

```text
LENTE VENCEDORA: Otimizador

POR QUE VENCE:
Ex-recorrentes têm a melhor resposta medida e o maior lift contra o
retorno orgânico. A margem é positiva, mas estreita, o que exige os
guardrails do Conservador.

ELEMENTOS DAS OUTRAS LENTES A INCORPORAR:
- Do Conservador: holdout de 20% em cada segmento com cupom. Pedido mínimo
  acima do ticket médio. Parada no segmento se o lift ficar abaixo de 3 pp
  na primeira semana.
- Do Radical: célula de 6 mil clientes de churn precoce com mensagem por
  motivo provável de saída.

RECOMENDAÇÃO FINAL:
- R$ 66 mil para ex-recorrentes (R$ 64 mil de cupom estimado + folga)
- R$ 34 mil para cadastrados sem compra (R$ 32 mil estimado + folga)
- R$ 10 mil para a célula de churn precoce (R$ 9 mil estimado + folga)
- R$ 10 mil de reserva para o segmento com melhor margem na semana 1
Total: R$ 120 mil. Ler resposta em 1 semana, margem incremental contra o
holdout em 4 semanas, e decidir se a abordagem por motivo escala para todo
o churn precoce no trimestre seguinte.
```

---

**Duração esperada:** 5 semanas (1 de leitura inicial, 4 de janela de compra).
**Responsável:** time de CRM, com apoio de dados para classificar o motivo de saída.
