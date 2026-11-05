# Exemplo — Ativar uma régua de e-mail para clientes inativos

Números ilustrativos, escolhidos para mostrar o método.

**Cenário:** um e-commerce de pet shop tem 120 mil clientes com opt-in de e-mail que
não compram há 90 a 180 dias. Hoje eles só recebem a newsletter geral. A proposta é uma
régua de win-back de 4 e-mails em 14 dias: novidades da categoria, mais vendidos,
frete grátis e última chamada. Hipótese: levar a taxa de retorno em 30 dias de ~2% para
~4%.

---

## Lente 1 — Conservador (risco)

**Pergunta:** O que pode dar errado e qual o custo de se proteger?

- **Pior cenário realista:** a régua gera descadastros e reclamações de spam acima do normal. Base inativa tem mais endereços abandonados, o que eleva bounce e o risco de spam traps. Se a reputação do domínio cair, todos os e-mails da empresa entregam pior, inclusive os transacionais se saírem do mesmo domínio.
- **Métrica crítica:** reclamação de spam. Acima de 0,1% por envio, pausar a régua.
- **Proteção:** holdout de 20% (24 mil clientes) sem a régua. Higienizar a lista antes do primeiro envio (remover hard bounces e endereços sem nenhuma abertura ou clique em 12 meses).
- **Reversão:** pausar a régua é imediato. Recuperar reputação de domínio pode levar semanas.
- **Guardrails:** descadastro abaixo de 0,5% por envio, reclamação de spam abaixo de 0,1%, bounce abaixo de 2%. Se o clique do e-mail 2 ficar abaixo de 1%, pausar antes do e-mail 3.

---

## Lente 2 — Otimizador (eficiência)

**Pergunta:** Como extrair o máximo do que já temos?

- **Alavanca:** a base está parada, mas tem opt-in ativo e histórico de compra. Um envio pontual anterior para esse público teve clique de 2,1%. **[dado ilustrativo: campanha anterior]**
- **O que os dados mostram:** clientes de pet shop compram por reposição (ração, areia, petisco). Parte dos inativos pode estar comprando de outro lugar por conveniência, e uma oferta de frete grátis ataca esse motivo. **[inferência]**
- **Desperdício no funil:** reconquistar esse cliente por mídia paga custa bem mais do que um e-mail para quem já tem opt-in.
- **ROI incremental:** 84 mil clientes no tratamento (70% da base) × 2 pp de diferença contra o holdout = ~1.680 pedidos incrementais. Com ticket médio de R$ 150, ~R$ 252 mil de receita incremental. **[inferência sobre premissas: retorno orgânico de 2% e efeito de +2 pp]**
- **Custo:** envio de e-mail tem custo baixo por mensagem. O custo que pesa é o frete grátis do e-mail 3, que precisa entrar na conta de margem.

---

## Lente 3 — Radical (upside)

**Pergunta:** Se não houvesse risco, o que faríamos?

- **Hipótese:** em vez de uma régua igual para todos, conteúdo montado pela categoria da última compra (quem comprou ração de gato recebe ração de gato) e envio no horário em que cada cliente costumava abrir e-mail.
- **Referência de mercado:** réguas personalizadas por histórico costumam ter clique e conversão maiores que envios genéricos; a magnitude varia muito por base, então precisa ser medida.
- **Experimento:** célula de 10% (12 mil clientes) com a régua personalizada. Exige um feed de produto por categoria e o dado de horário de abertura, que já existe na ferramenta de e-mail.
- **O que estamos evitando:** a régua genérica é mais rápida de montar, e "personalizar depois" virou o padrão.
- **Teto a quebrar:** se a personalização dobrar o efeito, a mesma base inativa rende o dobro de pedidos sem aumentar o volume de envios.

---

## Síntese e recomendação

```text
LENTE VENCEDORA: Otimizador

POR QUE VENCE:
A base tem opt-in, histórico de compra e um sinal anterior de resposta. O
custo de envio é baixo e o risco de reputação é contido com higiene de
lista, holdout e guardrails de spam e descadastro.

ELEMENTOS DAS OUTRAS LENTES A INCORPORAR:
- Do Conservador: higiene de lista antes do envio. Holdout de 20% (24 mil).
  Pausa se reclamação de spam passar de 0,1% ou se o clique do e-mail 2
  ficar abaixo de 1%.
- Do Radical: célula de 10% (12 mil) com conteúdo pela categoria da última
  compra e envio no horário de abertura de cada cliente.

RECOMENDAÇÃO FINAL:
Lançar a régua de 4 e-mails para 70% da base inativa (84 mil). Manter 20%
sem a régua como controle e 10% na versão personalizada. Ler spam e
descadastro a cada envio, e taxa de retorno e margem em 30 dias contra o
holdout. Sucesso: retorno pelo menos 2 pp acima do holdout com margem
incremental positiva depois do frete grátis.
```

---

**Duração esperada:** ~6 semanas (2 semanas de envio, 30 dias de janela de medição para
o último e-mail).
**Responsável:** time de CRM, com apoio de dados para a célula personalizada.
