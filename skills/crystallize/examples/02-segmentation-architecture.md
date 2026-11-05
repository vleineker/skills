# Exemplo — Decidir onde fica a lógica de segmentação da base

Caso ilustrativo de um app de assinatura de refeições.

**Contexto:** dados, CRM e engenharia discutem há 20 minutos onde devem ficar as regras
de segmentação ("clientes em risco de cancelar", "assinantes com 3+ meses", "pausaram e
não voltaram"). Três propostas bem diferentes.

---

## Input (discussão aberta)

**Opções em disputa:**

1. **Na ferramenta de envio (ESP/CRM)** — cada segmento é montado com os filtros da própria ferramenta. Prós: o time de CRM cria e ajusta sozinho. Contras: a ferramenta só enxerga os eventos que recebe, as regras ficam espalhadas em dezenas de listas e não batem com os números dos relatórios.
2. **No data warehouse, com sincronização para a ferramenta** — os segmentos são definidos em SQL no warehouse e enviados para a ferramenta por uma sincronização periódica (reverse ETL). Prós: uma definição única, que bate com os relatórios. Contras: CRM depende de dados para criar segmento novo; a sincronização tem atraso.
3. **Num CDP novo** — contratar uma plataforma de dados de cliente para centralizar eventos e segmentos. Prós: segmentos em tempo real e interface para CRM. Contras: contrato novo, integração de 2 a 3 meses, e o problema de definição divergente continua se o CDP não for a fonte única.

**Restrições mencionadas:**

- O warehouse já tem as tabelas de assinatura e de pedidos, atualizadas a cada hora
- A ferramenta de envio aceita importação de lista por API
- Não há orçamento aprovado para ferramenta nova neste semestre
- O relatório mensal de cancelamento usa a definição do warehouse

---

## Aplicando o protocolo

```text
DECISÃO: Definir os segmentos de lifecycle em SQL no warehouse e
sincronizar para a ferramenta de envio a cada hora.

JUSTIFICATIVA: É a única opção em que o segmento usado no envio é o mesmo
do relatório de cancelamento, o que permite medir o efeito de uma régua
sem discutir de onde veio o número. As tabelas e a API já existem. O
atraso de até 1 hora é aceitável para réguas de retenção, que não são
disparadas em tempo real.

FORA DO ESCOPO: CDP neste semestre (sem orçamento e não resolve a
definição única sozinho); gatilhos em tempo real, como carrinho
abandonado, que continuam na ferramenta de envio por evento; migrar os
segmentos antigos de uma vez (migram conforme cada régua for revisada).

PRÓXIMOS PASSOS:
  1. Dados escreve os 5 segmentos de lifecycle prioritários em SQL, com
     a mesma definição do relatório
  2. Engenharia configura a sincronização horária para a ferramenta
  3. CRM troca a régua de risco de cancelamento para o segmento novo e
     compara contagens com o antigo por 1 semana
  4. CRM e dados combinam como pedir segmento novo (prazo e formato)

OWNER: Analista de dados (definições) / analista de CRM (adoção nas réguas)

DEADLINE: primeira régua usando o segmento novo até o fim do mês
```

---

## O que o exemplo mostra

- A justificativa amarra a escolha ao problema que motivou a discussão: números de envio que não batem com os relatórios.
- FORA DO ESCOPO separa o que fica de fora por agora (CDP), o que tem outra solução (tempo real) e o que vai acontecer aos poucos (migração).
- O passo 4 trata a principal desvantagem da opção escolhida, a dependência de CRM em relação a dados.
