# Anti-patterns — Quando as 3 lentes falham

Sinais de que triangulate está sendo usado do jeito errado, ou de que o contexto não
pede essa ferramenta.

---

## Anti-pattern 1: Só o Radical, sem guardrail

**Sintoma:** "Não vamos perder a oportunidade por medo. Vamos com 100% da base no
experimento."

**Risco:** o opt-out de push vai de 0,8% para 3,5%, os descadastros de e-mail triplicam
e a reputação do canal fica comprometida por meses.

**Causa raiz:** a lente Conservador foi ignorada ou tratada como inércia. Ela é o que
garante que dá para voltar atrás.

**Correção:** rodar o Conservador primeiro. Definir guardrails antes de abrir a célula
Radical. Holdout e condição de parada são obrigatórios.

**Quando é aceitável ignorar o Conservador:** nunca. Mesmo num teste com 0,1% da base,
é preciso ter holdout e métrica de saída.

---

## Anti-pattern 2: Otimizador num platô

**Sintoma:** "A frequência está em 3 por semana, CTR de 1,2%, estável. Se formos para
3,5 por semana, ganhamos 2% de volume."

**Risco:** o ganho de volume não aparece. O CTR cai, o custo por conversão sobe, e o time
gasta esforço em ajustes incrementais que não mexem no resultado final.

**Causa raiz:** o Otimizador assume que existe uma alavanca a escalar. Num platô, não
existe, e o Radical precisa ser considerado com prioridade.

**Correção:** se o Otimizador não encontra alavanca com ROI incremental claro (acima de
1,5× o custo, por exemplo), passar direto para o Radical. Não forçar o Otimizador num
contexto que já foi otimizado.

**Quando funciona:** o Otimizador rende quando a operação ficou muito tempo sem mudanças
ou quando um público novo passou a ser elegível (ex.: um segmento que nunca recebeu
comunicação).

---

## Anti-pattern 3: Conservador como comportamento padrão

**Sintoma:** "Sempre mandamos 2 por semana porque é seguro. Nunca testamos 3, 4 ou
frequência variável."

**Risco:** a operação fica parada. Um concorrente testa, encontra ganho, e a distância
cresce por meses antes de alguém perceber.

**Causa raiz:** o Conservador é lido como "não mexer". Proteção vira imobilismo.

**Correção:** o Conservador anda junto com uma célula Radical contínua. O método funciona
porque as três lentes puxam em direções diferentes; sem o Radical, a análise só confirma
o que já se faz.

**Quando é aceitável ficar só no Conservador:** nunca. Mesmo num mercado maduro, dá para
testar um público novo, um momento novo da jornada ou um canal novo.

---

## Anti-pattern 4: Triangulate para decisão trivial

**Sintoma:** "Qual cor de botão a gente usa?" As 3 lentes são aplicadas e a decisão
trava por uma semana.

**Risco:** o custo de análise passa o valor da decisão. Um A/B simples resolveria em
poucos dias.

**Causa raiz:** triangulate é um método pesado, feito para decisões estratégicas, e foi
aplicado a uma decisão tática.

**Correção:** usar triangulate só para decisões que afetam:

- A receptividade de um canal (frequência, horário, segmento)
- O roadmap (upside potencial relevante para a meta do trimestre)
- Uma alocação de orçamento relevante para o time
- Uma hipótese com risco real de downside, que precisa de guardrail

**Critério:** se o teste cabe em poucos dias e o risco é praticamente zero, pular
triangulate e rodar o A/B.

---

## Anti-pattern 5: Pular uma lente porque "não serve aqui"

**Sintoma:** "Conservador não se aplica, somos uma startup, não temos compliance." O time
pula direto para o Radical.

**Risco:** queimar a reputação do canal ou perder uma nuance crítica. Numa empresa
pequena, uma base de e-mail com reputação ruim pode levar meses para voltar a entregar
na caixa de entrada.

**Causa raiz:** as lentes são tratadas como templates rígidos em vez de ângulos de
pensamento.

**Correção:** rodar as três sempre. Numa startup, o Conservador trata de reputação de
canal e de base, que pesa tanto quanto risco legal. O Otimizador pode concluir que não
há alavanca, e tudo bem. O Radical sempre tem algum experimento possível.

**Regra:** as 3 lentes aparecem na análise. Podem estar vazias, mas precisam ter sido
consideradas.

---

## Anti-pattern 6: Lente vencedora sem elementos das outras

**Sintoma:** a síntese diz "Otimizador vence" e não inclui nenhum guardrail do
Conservador nem célula do Radical. Roda 100% Otimizador.

**Risco:** sem o Conservador, não há como voltar atrás com segurança. Sem a célula
Radical, o time não aprende nada além do que já sabia.

**Causa raiz:** as lentes são tratadas como opções exclusivas, quando a síntese deveria
combinar as três.

**Correção:** a RECOMENDAÇÃO FINAL tem sempre 3 componentes:

1. Ação da lente vencedora (60 a 80% do público)
2. Proteção do Conservador (grupo de controle de 10 a 20% e métricas de parada)
3. Célula do Radical (5 a 10% testando a hipótese de upside)

As porcentagens somam 100%. Se a recomendação não tem os 3 componentes, está incompleta.

---

## Resumo

| Situação | Sinal de alerta | Ação |
|----------|-----------------|------|
| Decisão trivial | Teste cabe em poucos dias, sem risco | Rodar A/B direto, sem triangulate |
| Conservador ignorado | Plano sem guardrail | Adicionar holdout de 10-20% e condição de parada |
| Otimizador num platô | ROI incremental baixo ou incerto | Passar para o Radical |
| Conservador como inércia | Nada é testado há meses | Adicionar célula Radical obrigatória |
| Lente descartada | "Isso não se aplica" | Considerar as 3; podem ficar vazias |
| Síntese sem as outras lentes | 100% na lente vencedora | Refazer com os 3 componentes |

Se as três lentes chegaram à mesma conclusão sem nenhuma discordância, desconfiar: é
provável que a análise tenha sido superficial em pelo menos uma delas.
