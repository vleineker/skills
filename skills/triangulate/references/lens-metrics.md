# Métricas por lente

Métricas recomendadas para acompanhar cada lente. Definir os thresholds de alerta ANTES
de o teste começar.

Os thresholds abaixo são pontos de partida. Onde houver baseline próprio, usar o
baseline: um alerta em "2× o normal da sua base" vale mais do que um número de mercado.

---

## Lente 1 — Conservador (risco e downside)

**Objetivo:** proteger contra regressão e manter um piso de segurança.

| Métrica | Threshold de alerta | Ação | Nota |
|---------|---------------------|------|------|
| **Descadastro de e-mail** | acima de 0,5% por envio, ou 2× o baseline | Pausar envios e revisar | Não tem volta: a pessoa só volta a receber com novo consentimento (LGPD). |
| **Opt-out de push** | 2× o baseline semanal | Segurar volume novo e revisar | Reversível só se o usuário reativar nas configurações, o que é raro. |
| **Reclamação de spam** | acima de 0,1% por envio | Revisão manual e pausa | Gmail e Yahoo exigem de remetentes em volume ficar abaixo de 0,3%; 0,1% é a meta recomendada. |
| **Bounce** | acima de 2% | Auditar e limpar a lista | Indica qualidade da base e afeta a reputação do domínio. |
| **Churn ou cancelamento** | aumento relevante contra o holdout | Investigar causa e pausar | Cliente sai da plataforma. Impacto alto. |
| **CTR** | queda de 10% relativa contra o baseline | Revisar mensagem e horário | Pode indicar saturação. |
| **Receita** | queda contra o esperado ou contra o holdout | Reverter e investigar | Último recurso. Se cair, o problema é grave. |

**Protocolo:** acompanhar diariamente nas semanas 1 e 2. Se 2 ou mais métricas
dispararem, reverter imediatamente, sem esperar a síntese.

---

## Lente 2 — Otimizador (eficiência e ROI)

**Objetivo:** extrair o máximo da base atual e validar alavancas incrementais.

| Métrica | Meta | Ação | Nota |
|---------|------|------|------|
| **ROI incremental** | acima de 1,5× o custo | Escalar se validado | Margem incremental ÷ custo da ação. Usar margem, não receita, quando há desconto. |
| **Clique (CTR)** | estável, ±5% do baseline | Alarme se cair mais de 5% | Métrica de engajamento; não decide sozinha. |
| **Conversão** | ≥ 95% do baseline por envio | Escalar se acima do baseline | É a métrica que importa: a pessoa comprou? |
| **Custo por conversão** | abaixo do teto definido pela margem | Ajustar se passar do teto | Calcular o teto a partir da margem média do pedido. |
| **Saturação de frequência** | queda de CTR a cada envio a mais | Limitar se cair mais de 10% por envio adicional | Cada mensagem extra rende menos que a anterior. |
| **Volume** | rampa de 80% na semana 1, 100% na semana 2 | Subir aos poucos | Evita surpresa de entregabilidade. |

**Protocolo:** acompanhar semanalmente. Decidir em 2 a 3 semanas. Se o ROI ficar abaixo
de 1,5×, não escalar por inércia; revisar o desenho.

---

## Lente 3 — Radical (upside e inovação)

**Objetivo:** validar hipóteses que mudariam o patamar de resultado.

| Métrica | Meta | Ação | Nota |
|---------|------|------|------|
| **Lift incremental contra o controle** | grande o bastante para justificar o custo de escalar | Ampliar a célula para 20-30% | Precisa de significância estatística; ver o cálculo de amostra antes. |
| **Métrica nova de engajamento** | comparação da célula com a base | Definir um novo normal | Ex.: engajamento recente usado para ajustar frequência. |
| **Penetração em público novo** | parcela relevante de quem nunca respondia | Aproveitar se testável | O Radical alcança gente que a operação atual não alcança? |
| **Validação da hipótese** | validada ou refutada em ~4 semanas | Documentar o aprendizado | Refutar rápido também gera informação útil. |
| **Margem** | ≥ baseline | Escalar com cuidado se cair | O Radical pode trazer volume e corroer margem. Olhar os dois juntos. |
| **Reativação** | acima do retorno orgânico do holdout | Escalar se validado | Específico de win-back. |
| **Expansão de categoria** | clientes comprando numa categoria nova | Registrar como descoberta | Ex.: quem compra só moda passa a comprar casa. |

**Protocolo:** acompanhar semanalmente por 4 semanas. Decidir em 4 a 5 semanas. A célula
precisa ter tamanho suficiente para o efeito esperado; calcular antes de abrir.

---

## Síntese entre lentes

Na hora de decidir:

1. **Conservador com 2 ou mais thresholds disparados?** → Reverter. Segurança não entra na negociação.
2. **Otimizador com ROI acima de 1,5×?** → Escalar, mantendo os guardrails do Conservador.
3. **Célula Radical validada?** → Manter a célula e preparar a segunda fase de rollout.

O critério final de vitória é o menos contestável: margem ou receita incremental medida
contra um controle.
