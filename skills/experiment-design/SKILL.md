---
name: experiment-design
description: Use quando alguém quer testar uma ideia de growth ou lifecycle e precisa de um desenho de experimento antes de rodar — A/B, holdout na base, piloto, teste de régua, de frequência, de oferta ou de canal. Acionar em pedidos como "quero testar X", "monta um A/B", "desenha um holdout", "como eu provo que essa régua funciona", "quanto de amostra preciso", "esse teste faz sentido?" ou quando uma hipótese aparece em texto livre sem métrica, amostra ou critério de decisão definidos.
argument-hint: "<hipótese em texto livre: o que muda, em qual canal, para qual público>"
metadata:
  version: "1.0.0"
---

# Experiment Design

Transforma uma hipótese escrita em linguagem natural em um documento de experimento
pronto para alinhar com o time: hipótese formal, métricas, desenho, amostra, riscos e
critério de decisão definido antes de o teste começar.

O documento sai como texto na conversa. Se o usuário quiser, salvar em arquivo no
caminho que ele indicar.

## Input

O usuário fornece, em qualquer formato:

- **Hipótese em texto livre**: "Quero testar [X] em [canal] para [público]"
- **Contexto**: produto, base ou área a que o teste pertence
- **Canal**: e-mail, push, SMS, WhatsApp, in-app ou outro
- **Objetivo** (opcional): qual métrica quer mover

Se o input for vago, fazer estas perguntas antes de desenhar (não preencher por suposição):

1. Qual é a intervenção? O que muda em relação ao que existe hoje?
2. Qual métrica define sucesso?
3. Qual é o público-alvo? (estágio de lifecycle, segmento, filtros de elegibilidade)

Perguntas úteis quando a resposta não estiver no contexto:

- Qual o volume de entrada no público por semana ou por mês?
- Existe baseline histórico da métrica primária para esse público?
- Algum outro teste ou campanha atinge o mesmo público no mesmo período?

## Responsabilidades

- Formalizar a hipótese a partir do input em linguagem natural
- Definir métricas: primária, secundárias e guardrails
- Calcular a amostra com a fórmula de `references/sizing.md` e conferir contra as regras de bolso abaixo
- Buscar baseline: pedir ao usuário ou procurar nos dados e arquivos disponíveis na sessão
- Listar riscos específicos do contexto
- Definir critério de decisão com thresholds explícitos
- Seguir o template de `references/experiment-doc-template.md`

## Output

Documento markdown com todas as seções do template preenchidas:

1. **Hipótese** formalizada (Se X, então Y, porque Z)
2. **Métricas** (primária, secundárias, guardrails)
3. **Design** (canal, público, tratamento, controle, split, amostra, duração)
4. **Baseline** (histórico do público ou benchmark de mercado, com a fonte declarada)
5. **Riscos** (2 a 4 riscos específicos)
6. **Critério de decisão** (sucesso, empate, fracasso, com thresholds)
7. **Próximos passos** (checklist de ações)

Depois do documento, um bloco curto:

- **Resumo**: hipótese em uma linha, métrica primária com threshold, amostra necessária por grupo
- **Pontos de atenção**: lista de problemas do desenho, como "baseline não disponível, usando benchmark de mercado" ou "amostra no limite mínimo, risco de teste sem poder"

## Regras de bolso para amostra

Pontos de partida para bases grandes (centenas de milhares de envios ou mais). Servem
para checar se o número calculado está na ordem de grandeza certa. O número que vai
para o documento vem do cálculo em `references/sizing.md`, com o baseline real do
público.

| Canal | Métrica | Efeito mínimo detectável | Amostra mínima por grupo |
| ------- | --------- | -------------------------- | -------------------------- |
| E-mail | Taxa de abertura | 2 a 3 pp | 20 mil envios |
| E-mail | CTR | 0,5 a 1 pp | 50 mil envios |
| Push | CTR | 0,3 a 0,5 pp | 50 mil envios |
| WhatsApp / SMS | Resposta ou clique | 1 a 2 pp | 20 mil envios |
| Qualquer | Lift incremental (vs. holdout) | 0,5 pp | 50 mil envios |
| Qualquer | Conversão em janela curta | 0,2 pp | 100 mil envios |

Taxa de abertura de e-mail perdeu confiabilidade com a proteção de privacidade de
clientes de e-mail que pré-carregam imagens. Preferir clique ou conversão como métrica
primária e usar abertura só como sinal secundário.

Depois de uns 5 experimentos com resultado real, recalibrar esta tabela com os números
da própria base.

## Stress-test antes de entregar

Com o desenho montado, rodar um premortem sobre ele: imaginar que o teste terminou e
o resultado não serviu para decidir nada, e perguntar por quê. Se a skill `premortem`
estiver instalada, usar o protocolo dela. Se não estiver, cobrir pelo menos:

- **Amostra sem poder**: o volume real de entrada é menor do que o assumido?
- **Sobreposição de público**: outra campanha ou teste atinge os mesmos usuários no período?
- **Janela de atribuição errada**: a métrica é medida numa janela que captura o efeito (ou que captura ruído demais)?
- **Contaminação do controle**: o holdout recebe a mesma mensagem por outro canal ou fluxo?
- **Métrica que engana**: a primária pode subir enquanto o resultado de negócio cai (ex.: clique sobe, margem cai por causa do cupom)?

Incorporar os riscos encontrados na seção de Riscos do documento.

## Restrições

- Nunca propor experimento sem hipótese formalizada
- Nunca inventar baseline. Sem dado, escrever "não disponível" e usar benchmark de mercado declarado como tal
- Nunca omitir guardrails. Todo experimento tem métrica de proteção
- Nunca dizer "vai funcionar". Calibrar a confiança em vez de vender certeza
- Sempre explicitar premissas e o que não se sabe
- Sempre calcular a amostra em vez de chutar
- Sempre rotular cada afirmação relevante como **dado**, **premissa** ou **inferência**
- Definir o critério de decisão antes do teste rodar; não ajustar threshold depois de ver o resultado

## Aprofundamento (carregar sob demanda)

- `references/experiment-doc-template.md` — template completo do documento, seção por seção
- `references/sizing.md` — fórmula de amostra para proporções, grupos desiguais (holdout), duração e erros comuns
- `examples/01-holdout-second-purchase-flow.md` — documento completo para testar uma régua de segunda compra com holdout na base
