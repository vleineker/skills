# Exemplo — Subir a frequência de push num app de e-commerce

Números ilustrativos, escolhidos para mostrar o método.

**Cenário:** o app de um e-commerce de moda manda 2 pushes por semana (terça e sábado,
com novidades e ofertas) para 200 mil usuários com push ativo. A proposta é ir para 3
por semana, adicionando uma quinta-feira. Os dados atuais mostram CTR estável em 2,4%
e opt-out semanal de 0,3%.

---

## Lente 1 — Conservador (risco)

**Pergunta:** O que pode dar errado e qual o custo de se proteger?

- **Pior cenário realista:** o opt-out semanal sobe de 0,3% para 0,9%. A diferença de 0,6 pp sobre 200 mil usuários são cerca de 1.200 pessoas por semana que deixam de receber push. **[inferência]** Quem desativa push raramente reativa, então essa perda se acumula.
- **Métrica crítica:** opt-out semanal. Acima de 0,6% por 2 semanas seguidas, reverter.
- **Proteção:** holdout de 10% (20 mil usuários) que continua com 2 por semana, para comparar opt-out e pedidos.
- **Reversão:** voltar para 2 por semana leva um ciclo de envio. O que não volta é o opt-out acumulado.
- **Guardrail de engajamento:** CTR pode cair até 10% relativo (de 2,4% para 2,16%). Abaixo disso, revisar conteúdo e horário do push extra.

---

## Lente 2 — Otimizador (eficiência)

**Pergunta:** Como extrair o máximo do que já temos?

- **Alavanca:** o CTR está estável e o opt-out está baixo há meses, o que sugere que a base tolera mais contato. **[dado: série histórica do app]**
- **O que os dados mostram:** os pushes de sábado têm CTR maior que os de terça, o que indica interesse em conteúdo perto do fim de semana. Uma quinta-feira pode capturar parte desse interesse. **[inferência]**
- **Desperdício no funil:** a base com push ativo recebe hoje só 2 contatos por semana pelo canal mais barato do app, enquanto o e-mail manda 4.
- **ROI incremental:** 1 push a mais por semana × 170 mil usuários (85% da base no tratamento) × 2,4% de CTR = ~4.080 cliques extras por semana. **[premissa: o push extra tem o mesmo CTR dos atuais, o que provavelmente superestima]** Com 5% dos cliques virando pedido, ~204 pedidos extras por semana. **[premissa: taxa clique→pedido do histórico]**
- **Custo:** o envio de push tem custo marginal perto de zero. O custo real é o risco de opt-out, que fica com o Conservador.

---

## Lente 3 — Radical (upside)

**Pergunta:** Se não houvesse risco, o que faríamos?

- **Hipótese:** frequência que acompanha o engajamento de cada usuário. Quem abriu push em 3 dos últimos 7 dias recebe até 4 por semana; quem não abre há 14 dias cai para 1 por semana.
- **Referência de mercado:** apps de hábito e de conteúdo ajustam a frequência ao uso recente (lembretes adaptativos, sequências). A lógica é concentrar contato em quem responde e poupar quem está saturado.
- **Experimento:** um pipeline que recalcula o engajamento diariamente e define a frequência do envio seguinte. Exige trabalho de dados, estimado em 2 a 3 sprints.
- **O que estamos evitando:** a regra fixa de "2 por semana" nunca foi questionada porque sempre funcionou razoavelmente.
- **Teto a quebrar:** hoje todos recebem o mesmo volume. Se a hipótese se confirmar, o mesmo número total de pushes rende mais pedidos e menos opt-out.

---

## Síntese e recomendação

```text
LENTE VENCEDORA: Otimizador

POR QUE VENCE:
CTR estável e opt-out baixo indicam espaço para um contato a mais. O risco
é contido com holdout e uma condição de parada clara. O teste é curto e
reversível em um ciclo.

ELEMENTOS DAS OUTRAS LENTES A INCORPORAR:
- Do Conservador: holdout de 10% (20 mil usuários em 2 por semana). Parada
  se o opt-out semanal passar de 0,6% por 2 semanas seguidas.
- Do Radical: célula de 5% (10 mil usuários) com frequência variável por
  engajamento, por 4 semanas. Decisão pelo número de pedidos por usuário
  e pelo opt-out, comparados com o tratamento fixo.

RECOMENDAÇÃO FINAL:
Lançar 3 pushes por semana para 85% da base (170 mil usuários). Manter 10%
em 2 por semana como controle. Abrir a célula de 5% com frequência variável
assim que o pipeline estiver pronto. Ler opt-out em 2 semanas e a célula
Radical em 4.
```

---

**Duração esperada:** 6 semanas (2 de leitura do Otimizador, 4 da célula Radical, com
sobreposição).
**Responsável:** time de CRM do app, com apoio de dados para a célula Radical.
