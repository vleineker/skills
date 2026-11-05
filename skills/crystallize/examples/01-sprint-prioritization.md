# Exemplo — Priorizar 4 iniciativas de CRM numa sprint

Caso ilustrativo de um e-commerce de artigos esportivos. Os números servem para mostrar
o método.

**Contexto:** 30 minutos de discussão sobre qual de 4 iniciativas entra na próxima
sprint. Dados defende uma, CRM defende outra, engenharia aponta risco de implementação
em uma terceira.

---

## Input (discussão aberta)

**Opções em disputa:**

1. **Régua de segunda compra** — 3 e-mails para quem fez a primeira compra, com recomendação por categoria. Hoje não existe nenhuma comunicação específica para esse público. Montagem estimada em 1 semana.
2. **Limite de frequência entre canais** — regra que impede o mesmo cliente de receber mais de 2 mensagens por dia somando e-mail e push. Reduziria o opt-out, mas exige uma camada nova de orquestração entre as duas ferramentas de envio.
3. **WhatsApp para carrinho abandonado** — lembrete por WhatsApp em vez de e-mail. Taxa de resposta esperada maior, mas cada mensagem tem custo e o orçamento do canal não foi aprovado.
4. **Higiene de base** — remover endereços inativos há mais de 12 meses e revisar a lista de supressão. Melhora a entregabilidade, sem efeito direto em receita no curto prazo.

**Restrições mencionadas:**

- Sprint de 2 semanas
- Time: 1 analista de dados, 1 analista de CRM, 1 engenheira de marketing
- Orçamento de WhatsApp: não aprovado para este trimestre
- Fim da sprint: dia 22

---

## Aplicando o protocolo

```text
DECISÃO: Colocar a régua de segunda compra nesta sprint, o limite de
frequência na próxima e a higiene de base na sprint de manutenção do mês.

JUSTIFICATIVA: A régua de segunda compra cabe em 2 semanas, não mexe em
nenhum fluxo existente e ataca um público sem comunicação nenhuma hoje.
O limite de frequência precisa de uma camada nova de orquestração que não
cabe nesta sprint. A higiene de base é importante para entregabilidade,
mas não muda receita no curto prazo e pode rodar na sprint de manutenção.

FORA DO ESCOPO: WhatsApp para carrinho abandonado neste trimestre (sem
orçamento aprovado; volta à pauta se o orçamento sair); juntar a higiene
de base com o lançamento da régua (são mudanças independentes e misturar
dificulta ler o efeito de cada uma).

PRÓXIMOS PASSOS:
  1. Analista de dados extrai o público de primeira compra das últimas
     8 semanas e o baseline de segunda compra em 30 dias
  2. Analista de CRM monta os 3 e-mails e define o holdout de 10%
  3. Engenheira de marketing configura o gatilho na primeira compra
  4. Líder de growth aprova antes de ligar

OWNER: Analista de CRM (régua) / engenheira de marketing (gatilho)

DEADLINE: dia 22, fim da sprint. Régua no ar com holdout.
```

---

## O que o exemplo mostra

- O WhatsApp foi descartado com o motivo e a condição para voltar ("se o orçamento sair"). Isso evita que a opção volte à discussão na semana seguinte sem fato novo.
- A higiene de base saiu da sprint com data marcada (sprint de manutenção). FORA DO ESCOPO registra o que não entra *nesta* decisão.
- Cada próximo passo tem uma pessoa. O OWNER responde pelo conjunto.
