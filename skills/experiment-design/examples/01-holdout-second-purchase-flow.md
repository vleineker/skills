# Exemplo — Holdout para uma régua de segunda compra

Todos os números deste exemplo são ilustrativos, escolhidos para mostrar o método.
Num caso real, cada um viria de uma query com fonte declarada.

---

## Input do usuário

> "A gente montou uma régua de 3 e-mails pra quem fez a primeira compra, com cupom no
> terceiro. Quero provar que ela gera segunda compra e não só pega quem ia comprar de
> qualquer jeito. E-commerce de casa e decoração."

Perguntas feitas antes de desenhar:

1. Quantas pessoas fazem a primeira compra por mês? → ~25 mil
2. Qual a taxa de segunda compra em 30 dias hoje, sem régua? → ~12% (relatório dos últimos 6 meses)
3. Tem outra comunicação para esse público no período? → newsletter semanal para toda a base com opt-in

---

## Experimento: Régua de segunda compra — holdout 80/20

**Status:** rascunho
**Responsável:** time de CRM

### 1. Hipótese

Se novos compradores receberem a régua de 3 e-mails (dia 3: conteúdo de uso do
produto; dia 10: recomendação por categoria; dia 21: cupom de 10% com validade de 7
dias), então a taxa de segunda compra em 30 dias sobe pelo menos 1,5 pp em relação a
quem não recebe, porque a régua lembra a marca na janela em que a intenção de recompra
ainda está alta e reduz o atrito da segunda decisão com recomendação e incentivo.

- **O que invalidaria:** lift abaixo de 1,5 pp, ou lift que some quando se desconta o custo do cupom.

### 2. Métricas

| Tipo | Métrica | Definição | Janela |
|------|---------|-----------|--------|
| Primária | Taxa de segunda compra | clientes com 2º pedido ÷ clientes no grupo | 30 dias após a 1ª compra |
| Secundária | Receita por cliente | receita total ÷ clientes no grupo | 30 dias |
| Secundária | Clique por e-mail | cliques únicos ÷ entregues | por envio |
| Guardrail | Descadastro por envio | descadastros ÷ entregues | por envio |
| Guardrail | Reclamação de spam | reclamações ÷ entregues | por envio |
| Guardrail | Margem por pedido | margem do 2º pedido, com cupom descontado | 30 dias |

A primária conta todo segundo pedido, inclusive o que viria sem a régua. O holdout é o
que permite separar o incremental do orgânico.

### 3. Design

| Campo | Valor |
|-------|-------|
| Canal | E-mail |
| Público elegível | primeira compra concluída e entregue, opt-in de e-mail ativo, sem pedido cancelado |
| Tratamento | régua de 3 e-mails + newsletter normal |
| Controle (holdout) | só a newsletter normal |
| Split | 80/20 |
| Unidade de aleatorização | cliente, no momento da primeira compra |
| Amostra | ~4.710 no controle e ~18.810 no tratamento (~23.520 no total) |
| Duração | 5 semanas de entrada + 30 dias de observação ≈ 9 a 10 semanas |

**Por que 80/20 e não 90/10:** com 90/10 o total sobe para ~41.370 e a entrada leva
~7,2 semanas. Com 80/20, ~4,1 semanas. O custo de 80/20 é deixar mais gente sem a
régua durante o teste. **[inferência]**

**Cálculo** (de `references/sizing.md`): p1 = 12%, p2 = 13,5%, α = 0,05 bicaudal,
poder 80%, k = 4.

### 4. Baseline

- Segunda compra em 30 dias: 12% **[dado do usuário — relatório dos últimos 6 meses]**
- Entrada: ~25 mil por mês ≈ 5.750 por semana **[dado do usuário, arredondado]**
- Os últimos 6 meses incluem novembro? Se sim, o baseline pode estar inflado pela Black Friday. **[premissa a verificar]**

### 5. Riscos

1. **Contaminação pela newsletter.** Os dois grupos recebem a newsletter, então o teste mede a régua em cima dela, que é a pergunta certa. Se a newsletter tiver cupom no mesmo período, o efeito do cupom da régua fica diluído. **Sinal:** calendário de newsletter. **Mitigação:** registrar as datas de cupom da newsletter e ler o resultado com e sem esses dias.
2. **Cupom subsidiando quem compraria de qualquer jeito.** A taxa sobe, mas a margem cai. **Sinal:** proporção de segundos pedidos com cupom no tratamento contra a taxa do holdout. **Mitigação:** guardrail de margem e leitura de receita por cliente além da taxa.
3. **Entrada menor que o esperado.** Sazonalidade baixa pode reduzir as 5.750 por semana. **Sinal:** contagem semanal de entrada. **Mitigação:** estender a entrada até atingir a amostra; não ler o resultado antes.
4. **Janela que corta o efeito do cupom.** O cupom sai no dia 21 e vale 7 dias, então parte do efeito cai entre os dias 21 e 28, perto do fim da janela de 30 dias. **Sinal:** distribuição dos segundos pedidos por dia. **Mitigação:** medir também em 45 dias como métrica secundária.

### 6. Critério de decisão

| Resultado | Condição | Ação |
|-----------|----------|------|
| Sucesso | lift ≥ 1,5 pp, p < 0,05, guardrails dentro do limite e margem incremental positiva | manter a régua para 100% e criar holdout permanente de 5% para monitorar |
| Empate | lift entre 0 e 1,5 pp ou sem significância | testar a régua sem cupom contra a régua com cupom |
| Fracasso | lift negativo significativo ou guardrail rompido | desligar a régua e revisar conteúdo e momento dos envios |

**Parada antecipada:** descadastro acima de 0,5% ou reclamação de spam acima de 0,1%
em dois envios seguidos.

### 7. Próximos passos

- [ ] Rodar o baseline excluindo novembro e comparar com os 12%
- [ ] Confirmar a contagem semanal de primeiras compras das últimas 8 semanas
- [ ] Configurar a aleatorização no momento da primeira compra e salvar o grupo de cada cliente
- [ ] Montar o acompanhamento diário dos guardrails
- [ ] Marcar a leitura para 30 dias depois da entrada do último cliente

---

### Resumo

- Se novos compradores recebem a régua de 3 e-mails, a segunda compra em 30 dias sobe ≥ 1,5 pp
- Métrica primária: taxa de segunda compra em 30 dias, sucesso com lift ≥ 1,5 pp e margem incremental positiva
- Amostra: ~4.710 no holdout e ~18.810 no tratamento

### Pontos de atenção

- Baseline pode incluir a Black Friday
- Efeito do cupom fica perto do fim da janela de 30 dias
