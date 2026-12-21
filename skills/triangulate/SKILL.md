---
name: triangulate
description: Use antes de uma decisão estratégica de growth ou lifecycle em que a primeira resposta parece óbvia demais — mudança de frequência, ativação de canal, escolha de segmento, alocação de orçamento de incentivo, priorização de roadmap, ou um experimento com hipóteses concorrentes. Acionar quando alguém pede "triangula isso", "olha por outros ângulos", "qual o risco e qual o upside", "tô vendo só um lado", "vale a pena arriscar?" ou quando uma análise chega a uma recomendação sem ter considerado o pior cenário e a alternativa ousada.
argument-hint: "[decisão ou análise a triangular]"
metadata:
  version: "1.0.0"
---

# Triangulate — Três lentes antes de decidir

Força a análise a passar por três perspectivas que puxam em direções diferentes e
depois sintetiza uma recomendação que usa elementos das três. A lente vencedora define
a maior parte da ação; as outras duas entram como proteção e como aposta controlada.

## Quando usar

Decisão estratégica (campanha, canal, segmento, frequência, orçamento), design de
experimento com hipóteses concorrentes, priorização de roadmap. Qualquer análise que
precise sair do ponto óbvio.

Não usar para decisão tática pequena que cabe num A/B simples de poucos dias e sem
risco (ver `references/anti-patterns.md`).

## As 3 lentes

### Lente 1 — Conservador (risco e downside)

> Pergunta central: *"O que pode dar errado e qual o custo mínimo de se proteger?"*

- Qual o pior cenário realista (não catastrófico)?
- Quais métricas seriam afetadas negativamente?
- O que precisamos manter para não regredir?
- Qual o custo de reverter se errarmos?

### Lente 2 — Otimizador (eficiência e ROI)

> Pergunta central: *"Como extrair o máximo do que já temos?"*

- Qual a alavanca com maior impacto e menor esforço?
- O que os dados já mostram que funciona e não está sendo escalado?
- Existe desperdício no funil atual (público, canal, frequência)?
- Qual o ROI incremental da mudança proposta?

### Lente 3 — Radical (upside e inovação)

> Pergunta central: *"Se não houvesse restrição de risco, o que faríamos?"*

- O que o mercado faz que ainda não testamos?
- Qual hipótese mudaria o patamar de resultado se confirmada?
- Que experimento quebraria o teto atual de performance?
- O que estamos evitando por inércia, e não por causa de dados?

As três lentes sempre aparecem na análise. Uma lente pode concluir que não há nada a
fazer (ex.: Otimizador sem alavanca), mas precisa ter sido considerada.

## Protocolo de síntese

Depois das 3 lentes, produzir:

```text
LENTE VENCEDORA: [Conservador / Otimizador / Radical]

POR QUE VENCE: [1-2 linhas — o que no contexto atual favorece essa lente]

ELEMENTOS DAS OUTRAS LENTES A INCORPORAR:
- [Do Conservador: proteção X — ex.: holdout, guardrail, condição de parada]
- [Do Radical: hipótese Y como experimento controlado — ex.: célula pequena]

RECOMENDAÇÃO FINAL: [ação concreta, com tamanhos de grupo e datas de revisão]
```

A recomendação final tem três partes: a ação da lente vencedora na maior parte do
público, uma proteção do Conservador (controle e métrica de parada) e uma célula do
Radical para testar o upside. Sem essas três partes, a síntese está incompleta.

Rotular os números da análise como **dado** (medido, com fonte), **premissa** (assumido)
ou **inferência** (calculado a partir dos dois). Se a lente Otimizador depende de um
número que ninguém mediu, isso precisa estar visível.

## Exemplo — frequência de push num app de e-commerce

| Lente | Achado-chave |
|-------|--------------|
| Conservador | Opt-out semanal acima de 0,6% anula o ganho de cliques → holdout de 10% em 2/semana e parada se o opt-out passar do limite por 2 semanas |
| Otimizador | CTR estável em 2,4% e opt-out baixo indicam espaço para um terceiro push semanal |
| Radical | Frequência que se ajusta ao engajamento recente de cada usuário nunca foi testada |

**Síntese:** Otimizador vence. O limite de opt-out do Conservador vira guardrail. O
Radical vira uma célula de 5%.

---

## Aprofundamento (carregar sob demanda)

- `examples/` — 3 análises completas com as 3 lentes, todas com números ilustrativos
  - `01-push-frequency-ecommerce-app.md` — subir a frequência de push de 2 para 3 por semana
  - `02-winback-email-flow.md` — ativar uma régua de e-mail para clientes inativos
  - `03-repurchase-segment-prioritization.md` — dividir um orçamento de cupom entre segmentos numa campanha de recompra
- `references/lens-metrics.md` — métricas sugeridas por lente e thresholds de alerta
- `references/anti-patterns.md` — quando as lentes falham ou são mal aplicadas
- `references/integration.md` — como triangulate se conecta com crystallize, premortem e experiment-design
