# Integração — Triangulate com as outras skills

Como triangulate se conecta com as outras skills deste repositório (crystallize,
premortem, experiment-design) e com etapas comuns de um processo de decisão. Cada skill
roda sozinha; esta página só mostra onde uma alimenta a outra quando estão todas
instaladas.

---

## Geração de opções → Triangulate

**Fluxo:**

1. **Brainstorm** (do time ou com o Claude) produz N opções de campanha, mensagem, segmento ou momento
2. **Triangulate** aplica as 3 lentes sobre esse conjunto de opções

**Exemplo:**

```text
Saída do brainstorm:
- Opção A: subir a frequência de push de 2 para 3 por semana
- Opção B: frequência que varia com o engajamento de cada usuário
- Opção C: nova régua de e-mail para inativos

Triangulate:
- Opção A cai no Otimizador (os dados atuais sustentam)
- Opção B cai no Radical (upside alto, precisa de célula)
- Opção C é outra decisão e fica fora desta síntese
- Síntese: rodar A com uma célula de B em paralelo
```

**Quando usar:** sempre que houver mais de 2 opções estratégicas em jogo. Brainstorm abre
o espaço de opções e triangulate estrutura a escolha entre elas.

---

## Triangulate → Validação com dados

**Fluxo (nos dois sentidos):**

- **Triangulate pede:** "O Otimizador afirma que o CTR está 1,8× acima da média. Isso se sustenta?"
- **Dados respondem:** "O push com título personalizado tem CTR de 2,4% contra 1,3% do padrão. O Otimizador pode usar esse número."

**Exemplo de validação:**

```sql
-- Afirmação do Otimizador: "CTR 1,8× acima da média indica espaço para escalar"
-- Ajustar nomes de tabela e coluna ao seu modelo de dados
SELECT
  SUM(clicks) * 1.0 / SUM(delivered) AS ctr
FROM push_sends
WHERE campaign_type = 'recorrente'
  AND send_date >= CURRENT_DATE - INTERVAL '30' DAY;

-- Resultado: 2,4% em 160 mil entregas
-- Média dos outros pushes no período: 1,3%
-- Razão: 1,85× → afirmação do Otimizador confirmada
```

**Quando usar:** sempre que uma lente disser "os dados mostram X". Se ninguém puder
rodar a query, o número entra na análise como premissa, marcado como tal.

---

## Triangulate → Experiment-design

**Fluxo:**

1. **Triangulate produz** a célula Radical: uma hipótese de upside e o tamanho proposto da célula
2. **Experiment-design** transforma essa célula num experimento formal: hipótese, métricas, amostra, duração e critério de decisão

**Exemplo:**

```text
Célula do triangulate:
- Hipótese: frequência que acompanha o engajamento recente aumenta pedidos
  por usuário sem subir o opt-out

Experiment-design:
- Público: 5% da base com push ativo
- Duração: 4 semanas (dois ciclos de compra típicos)
- Teste: frequência variável (1 a 4 por semana) contra 3 por semana fixo
- Métrica primária: pedidos por usuário em 28 dias
- Guardrail: opt-out semanal
- Amostra: calculada com o baseline real antes de abrir a célula
```

**Quando usar:** sempre que a célula Radical tiver custo relevante ou precisar de leitura
estatística para ser escalada. Triangulate propõe a célula; experiment-design verifica se
ela tem amostra para dar uma resposta.

---

## Triangulate → Premortem

**Fluxo:**

1. **Triangulate produz** a recomendação final (lente vencedora + proteção + célula)
2. **Premortem** imagina que essa recomendação foi executada e falhou, e procura como

**Quando usar:** quando a recomendação vai mexer em muita gente da base ou é difícil de
reverter. A lente Conservador já olha riscos, mas a partir do plano; o premortem olha a
partir da falha, e costuma achar riscos de medição e de execução que o Conservador não
pega.

---

## Triangulate → Crystallize

**Fluxo:**

1. **Triangulate produz** 3 lentes, síntese e recomendação
2. **Crystallize** transforma a recomendação numa decisão executável: o que foi decidido, o que ficou de fora, próximos passos, responsável e prazo

**Exemplo:**

```text
Saída do triangulate:
- Lente vencedora: Otimizador
- Recomendação: 3 pushes por semana em 85% da base, holdout de 10%,
  célula Radical de 5%

Crystallize:
- DECISÃO: lançar 3 pushes por semana em 85% da base na próxima segunda
- FORA DO ESCOPO: frequência variável para toda a base (fica na célula)
- PRÓXIMOS PASSOS: configurar os grupos, montar o acompanhamento de opt-out
- OWNER: líder de CRM
- DEADLINE: leitura de opt-out em 2 semanas, leitura da célula em 4
```

**Quando usar:** qualquer decisão saída do triangulate que mexa em orçamento relevante
ou dependa de mais de um time.

---

## Restrições de calendário e de time

Antes de fechar a síntese, checar o que o contexto operacional permite: quem está
disponível, que outros projetos competem pelo mesmo time, que datas do calendário
comercial afetam a leitura.

**Exemplo:**

```text
Restrição: o time de dados está fechando o planejamento anual até o fim do mês
e só consegue montar o pipeline de frequência variável depois disso.

Ajuste na síntese:
- Lançar o Otimizador (3 por semana fixo) na semana 1; o acompanhamento de
  opt-out já existe
- Abrir a célula Radical no mês seguinte, quando o time de dados estiver livre
```

---

## Fluxo completo

```text
              Brainstorm (N opções)
                      ↓
               Triangulate (3 lentes)
              /        |         \
      Otimizador   Conservador   Radical
          |                         |
   validação com dados      experiment-design
          \                         /
                      ↓
                  Premortem
                      ↓
        Crystallize (decisão executável)
```

---

## Qual skill usar

| Pergunta | Skill |
|----------|-------|
| "Qual caminho seguir, olhando risco e upside?" | triangulate |
| "Esses números se sustentam?" | query nos dados (fora deste repositório) |
| "Como desenhar o teste dessa hipótese?" | experiment-design |
| "Como isso pode dar errado?" | premortem |
| "Quais opções a gente tem?" | brainstorm (fora deste repositório) |
| "O que exatamente foi decidido e quem faz?" | crystallize |

Triangulate gera e estrutura uma recomendação. A geração de opções, o desenho formal do
teste e o registro da decisão ficam com as outras etapas.
