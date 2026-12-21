---
name: premortem
description: Use antes de executar um plano, campanha, lançamento ou experimento para encontrar os riscos que o otimismo do time esconde. Acionar quando alguém pede "premortem", "o que pode dar errado", "fura esse plano", "qual o pior cenário", "stress test", "tem algum buraco aqui?", ou quando um plano está prestes a ser aprovado sem que ninguém tenha listado como ele pode falhar.
argument-hint: "<plano ou decisão a stress-testar>"
metadata:
  version: "1.0.0"
---

# Premortem — Stress-test por falha imaginada

Método de Gary Klein (1999). Em vez de perguntar "como isso vai funcionar?", forçar a
pergunta: "Imagine que 6 meses se passaram e isso falhou de forma grave. Conte como
morreu."

Assumir que a falha já aconteceu muda o tipo de resposta. As pessoas deixam de defender
o plano e passam a procurar explicações, e aparecem riscos que ninguém diria numa
reunião de aprovação.

---

## Protocolo

### Passo 1 — Capturar o plano em 1 frase

Resumir: "O plano é [X] para [resultado esperado] em [horizonte]."

Se o usuário não articulou o plano com clareza, perguntar antes de continuar. Não fazer
premortem de algo vago: a vagueza já é o primeiro risco.

### Passo 2 — Saltar para o futuro

Adotar o frame: "Estamos em [data + 6 meses]. O plano FALHOU de forma grave. Você é a
pessoa chamada para investigar o que aconteceu."

Ajustar o horizonte ao plano. Uma campanha de 4 semanas pede "2 meses depois"; uma
mudança de régua permanente pede 6 meses.

### Passo 3 — Gerar 3 a 5 histórias de falha distintas

Cada história tem:

- **Título** — 1 linha de "como morreu" (ex.: "Base queimada por sobreposição silenciosa de campanhas")
- **Cronologia** — marcos na semana 1, semana 4, mês 3, mês 6 (ou equivalentes ao horizonte)
- **Causa raiz** — o que estava errado desde o início e ninguém viu
- **Sinal de alerta precoce** — o que teria detectado o problema se alguém estivesse olhando

Cobrir categorias distintas, adaptando ao plano:

1. **Falha de execução** — algo na entrega quebrou (segmento errado, gatilho que não disparou, envio duplicado)
2. **Falha de premissa** — a hipótese estava errada (o público não tinha a dor, o incentivo não movia o comportamento)
3. **Falha de contexto** — mudança externa não prevista (concorrente, sazonalidade, mudança de regra de plataforma)
4. **Falha de stakeholder** — alguém crítico saiu, mudou de prioridade ou vetou
5. **Falha de medição** — resultado confundido com sucesso ou fracasso por causa da métrica errada, da janela errada ou de controle contaminado

### Passo 4 — Síntese crítica

Depois das histórias, voltar ao presente:

- **Mais provável** — qual cenário é mais realista, e por quê
- **Mais perigosa** — qual é menos provável, mas grave se acontecer
- **Hipótese oculta** — qual premissa nunca dita o plano assume como verdadeira

### Passo 5 — Variáveis de revisão

Não propor um plano revisado. A decisão volta para o usuário. Listar 3 a 5 perguntas que
o plano precisa responder antes de executar, por exemplo:

- "O que acontece se [premissa X] for falsa?"
- "Qual seria o sinal mínimo de falha que você detectaria na semana 2?"
- "Quem precisa concordar para isso funcionar e ainda não foi consultado?"

---

## Formato do output

```text
Premortem: [nome do plano]

Plano em 1 frase: [X]

Histórias de falha (N):

1. [título]
   - Cronologia: ...
   - Causa raiz: ...
   - Sinal precoce: ...

[repetir]

Síntese:
- Mais provável: [cenário N] — [por quê]
- Mais perigosa: [cenário N] — [por quê]
- Hipótese oculta: [premissa]

Variáveis de revisão:
1. [pergunta 1]
2. ...
```

---

## Regras

- Gate de entrada: ter o plano em 1 frase antes de começar
- Mínimo de 3 histórias. Com menos, a análise fica presa a um único ponto de falha
- Máximo de 5 histórias. Com mais, a lista paralisa a decisão
- Cobrir as 5 categorias quando se aplicarem ao plano
- Não propor solução dentro do premortem. O output são variáveis de revisão, não respostas

## Como saber se o premortem foi bem-feito

- Pelo menos 1 história revelou um risco que o usuário não tinha considerado de forma explícita
- A "hipótese oculta" nomeou algo assumido e nunca dito
- As variáveis de revisão são perguntas que o usuário consegue responder (ou decide que não precisa)

Se todas as histórias eram óbvias e o usuário já sabia de tudo, há duas leituras: o
plano estava bem mapeado, ou o premortem foi superficial. Nesse caso, aprofundar pelo
menos uma categoria antes de encerrar.

## Aprofundamento (carregar sob demanda)

- `examples/01-repurchase-flow-launch.md` — premortem completo do lançamento de uma régua de recompra com cupom
