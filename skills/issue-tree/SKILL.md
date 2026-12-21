---
name: issue-tree
description: Use quando uma métrica piorou ou não cresce ("a retenção caiu", "o LTV não cresce", "o CAC subiu"), num diagnóstico de growth ou lifecycle, ou quando alguém pede para "quebrar", "destrinchar" ou "abrir em MECE" um problema. Quebra o problema numa árvore de hipóteses MECE, depois em opções de solução por alavanca (CRM, CRO, mídia paga), priorizadas com critério explícito (WSJF, RICE ou, sem causa confirmada, as medições). Para avaliar uma decisão já enquadrada, use triangulate; para fechar a escolha entre opções prontas, crystallize; para estressar um plano escolhido, premortem; para desenhar o teste de uma hipótese já escolhida, experiment-design.
argument-hint: "<problema, ex.: a retenção de 30 dias caiu de 40% para 32%>"
metadata:
  version: "1.0.0"
---

# Issue tree — Do "por quê?" ao "o que fazer primeiro"

Monta a **árvore de hipóteses** de um problema: primeiro a árvore do "por quê?" (causas), depois a do "como?" (soluções) só para as causas que sobrevivem, e por fim a priorização. Procedência do método e o que é escolha de desenho: [references/sources.md](references/sources.md).

## Vocabulário

- **Quebra pela conta**: os ramos saem da fórmula da métrica (retenção agregada = média das coortes ponderada pelo tamanho; LTV = receita por mês × margem × meses de vida). É a única quebra cuja exaustividade se prova.
- **Quebra por categoria**: os ramos são áreas, canais ou etapas (produto, preço, marketing). Serve quando não há conta, e é onde mora a sobreposição.
- **Sobreposição**: uma mesma causa cabe em dois ramos (uma promoção de entrada é "preço" e "marketing").
- **Buraco**: uma causa plausível não cabe em ramo nenhum (mudança no mix das coortes numa árvore por área).
- **Ramo aproximado**: ramo de quebra por categoria cuja exaustividade não dá para provar. Leva o rótulo `[aproximado]` e uma frase dizendo o que pode ter ficado de fora.

## Passos

1. **Pergunta-chave.** Reescrever o problema como uma pergunta com métrica, magnitude, período e quem decide ("Por que a retenção de 30 dias caiu de 40% para 32% entre agosto e outubro, e o que o time de CRM deve fazer nos próximos 3 meses?"). Dado que muda o primeiro nível e não veio (qual métrica, qual período) → perguntar numa rodada só; o resto vira premissa declarada. Pronto quando a pergunta tem os quatro elementos, ditos ou assumidos às claras.

2. **Primeiro nível.** Procurar a conta da métrica e quebrar por ela; para métrica agregada, testar sempre os três ramos de qualquer média: mudou quem entra (mix), mudou o que acontece com quem entra (taxa dentro do segmento), mudou como se mede (instrumentação, definição). Quebra por categoria só quando não existe conta, com cada ramo `[aproximado]`. Abaixo do ramo do mix, a dimensão de segmentação (canal, oferta, plataforma) é escolha e leva `[aproximado]`; dimensões que andam juntas (canal pago que traz promoção) viram uma medição cruzada, canal × oferta, em vez de ramos irmãos. Pronto quando cada ramo tem rótulo `[conta]` ou `[aproximado]` e passou pelo teste do passo 3.

3. **Teste de sobreposição e buraco, em cada nível.** Para cada par de ramos irmãos: existe uma causa concreta que cabe nos dois? Para o nível inteiro: existe uma causa plausível do contexto do negócio que não cabe em nenhum? Sobreposição → reescrever a fronteira entre os ramos. Buraco → novo ramo ou ramo `[aproximado]` com o que falta. Pronto quando cada nível tem os dois testes escritos, com o exemplo de causa usado em cada um.

4. **Descer até hipóteses testáveis.** Abrir os ramos até cada folha ser uma hipótese que um dado confirma ou derruba, escrita como "se for isto, veremos aquilo em tal dado". Ramo que não dá para testar com dado disponível fica marcado `[sem dado]` com o dado que faltaria. Pronto quando toda folha tem o dado que a decide e ele está nomeado.

5. **Podar.** Com o que já se sabe (dados que o usuário trouxe, contexto do negócio), marcar cada folha como sustentada, derrubada ou em aberto, com a evidência numa linha. Pronto quando nenhuma folha está sem status.

6. **Árvore de soluções.** Com nenhuma folha sustentada, as soluções esperam o dado: pular para o passo 7 e priorizar as medições, não as opções. Com ao menos uma sustentada, para cada folha sustentada ou em aberto, abrir o "como?" com a mesma quebra e os mesmos testes dos passos 2 e 3. Cada opção leva a alavanca que a executa: CRM, CRO, mídia paga, ou "outra" (produto, preço, operação) nomeada. Pronto quando toda causa viva tem ao menos uma opção e toda opção tem alavanca.

7. **Priorizar com critério explícito.** Escolher um critério e dizer por quê:
   - **WSJF** (custo do atraso ÷ duração) quando dá para estimar quanto dinheiro a causa custa por mês (receita perdida pela queda, por exemplo).
   - **RICE** (alcance × impacto × confiança ÷ esforço) quando o alcance em pessoas é a unidade natural e o custo do atraso em dinheiro não se estima.
   - **Medições** (custo de obter o dado × ramos que ele confirma ou derruba) quando o passo 6 pulou as soluções.

   Para cada item, mostrar cada entrada da conta com a origem do número (dado do usuário, benchmark com fonte, ou estimativa do Claude). Pronto quando todo item tem nota, toda entrada tem origem e a ordem final está escrita.

## Saída

Em PT-BR, nesta ordem:

1. A pergunta-chave e as premissas.
2. A árvore em lista indentada, com rótulos (`[conta]`, `[aproximado]`, `[sem dado]`) e o status de cada folha.
3. Os testes de sobreposição e buraco, um por nível.
4. A tabela de priorização: opção e alavanca (ou medição e ramos que ela decide), entradas do critério com origem, nota.
5. O que medir primeiro: os dados das folhas em aberto, na ordem em que mudam a priorização.

Quebra que não vem de fonte é do Claude e diz isso. A próxima etapa natural é desenhar o teste das primeiras opções com a skill `experiment-design`.
