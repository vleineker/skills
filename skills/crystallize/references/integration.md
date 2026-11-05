# Integração — Crystallize com as outras skills

Como crystallize se conecta com brainstorm e com as outras skills deste repositório
(triangulate, premortem, experiment-design). Cada skill roda sozinha; esta página mostra
a ordem em que elas se alimentam quando estão todas instaladas.

---

## Fluxo de ideia → decisão → execução

```text
[Brainstorm]
   ↓
   (gera 3-5 opções brutas, sem escolha)
   ↓
[Triangulate]  ← opcional, para decisões estratégicas
   ↓
   (3 lentes sobre as opções, recomendação com proteção e célula de teste)
   ↓
[Crystallize]  ← AQUI
   ↓
   (escolhe 1, descarta as outras, registra trade-offs, owner e prazo)
   ↓
[Execução]
```

**Regra:** crystallize fecha a janela de brainstorm. Opções novas não entram depois.

---

## Relação com brainstorm

**Brainstorm:** abre possibilidades, sem julgamento. Saída: lista de opções com
trade-offs aproximados.

**Crystallize:** fecha a decisão, com julgamento explícito. Saída: 1 opção escolhida,
justificativa e próximos passos.

**Sequência:**

1. Fazer brainstorm quando o problema é amplo, tem vários ângulos e pouca clareza.
2. Deixar rodar até ter 3 ou mais opções claras.
3. Cristalizar para fechar, sem gerar ideias novas.

**Evitar:** brainstorm sem crystallize deixa a conversa sem fim. Crystallize sem
brainstorm escolhe entre poucas opções e perde alternativas melhores.

---

## Relação com triangulate

**Triangulate:** passa as opções por 3 lentes (Conservador, Otimizador, Radical) e
produz uma recomendação com a ação principal, uma proteção e uma célula de teste.

**Crystallize:** pega essa recomendação e a transforma numa decisão executável, com
owner e prazo.

**Fluxo:**

```text
[Opções do brainstorm: "aumentar a recompra"]
    ↓
Triangulate:
    Conservador: risco de margem com cupom → holdout e pedido mínimo
    Otimizador: ex-recorrentes têm a melhor resposta medida
    Radical: mensagem por motivo de saída para o churn precoce
    ↓
Crystallize:
    DECISÃO: cupom para ex-recorrentes com holdout de 20%, célula de
    churn precoce por motivo de saída
```

**Padrão:** triangulate produz e filtra candidatos; crystallize escolhe e registra.

---

## Relação com premortem

Premortem entra entre a escolha e o registro final, quando a opção vencedora é cara de
reverter ou atinge uma parte grande da base. Se o premortem levantar uma pergunta que
muda a decisão, responder antes de cristalizar. Se só levantar riscos que cabem na
execução, eles viram próximos passos.

---

## Relação com experiment-design

Se a decisão cristalizada for "testar X", o primeiro próximo passo é desenhar o teste.
Experiment-design recebe a decisão e devolve hipótese, métricas, amostra e critério de
decisão. O DEADLINE do crystallize precisa caber na duração que o experiment-design
calcular; se não couber, ajustar um dos dois.

---

## Momento de cada etapa

| Etapa | Momento | Output |
|-------|---------|--------|
| **Brainstorm** | "Temos um problema com vários ângulos" | 3-5 opções brutas com trade-offs aproximados |
| **Triangulate** | "Qual caminho, olhando risco e upside?" | Recomendação com proteção e célula de teste |
| **Premortem** | "Como essa escolha pode dar errado?" | Histórias de falha e perguntas a responder |
| **Crystallize** | "Ok, decidam. O brainstorm fecha aqui." | 1 opção, justificativa, próximos passos, owner, prazo |
| **Experiment-design** | "A decisão é testar; como?" | Documento de experimento |

---

## Exemplo de ponta a ponta: campanha de recompra

```text
1. Brainstorm (time de growth)
   "Como subir a recompra no trimestre?"
   → opções: cupom para ex-recorrentes, régua de reposição, push semanal
     de novidades

2. Triangulate
   Conservador: cupom pode subsidiar quem compraria igual → holdout
   Otimizador: ex-recorrentes respondem melhor; régua de reposição exige
     mapear ciclo por produto
   Radical: régua de reposição com ciclo calculado por produto
   → recomendação: cupom para ex-recorrentes agora, régua de reposição
     como célula

3. Premortem
   → risco principal: cupom sem holdout infla o resultado
   → vira próximo passo: definir holdout antes de enviar

4. Crystallize
   DECISÃO: cupom para ex-recorrentes com holdout de 20%
   FORA DO ESCOPO: push semanal de novidades (outra decisão)
   PRÓXIMOS PASSOS: dados define o holdout → CRM monta a campanha →
     experiment-design para a célula de reposição
   OWNER: líder de CRM
   DEADLINE: campanha no ar dia 10

5. Execução
```

---

## O que evitar

- **Cristalizar no meio do brainstorm.** Interrompe a geração de opções antes de ter o suficiente para escolher.
- **Cristalizar decisão estratégica sem olhar risco e upside.** Para decisões grandes, passar por triangulate ou premortem antes.
- **Executar antes de cristalizar.** O time começa sem saber qual opção venceu e cada um segue uma.
- **Voltar para o brainstorm depois de cristalizar.** Vira um ciclo sem fim. Uma opção nova só reabre a decisão se mudar um fato que sustentava a escolha.

---

## Checklist rápido

Numa conversa desorganizada:

1. Há 3 ou mais opções claras? → Sim: cristalizar
2. Falta informação para escolher? → Buscar dados ou rodar triangulate
3. As opções ainda estão vagas? → Voltar para o brainstorm
4. Está pronto para executar? → Cristalizar e executar
