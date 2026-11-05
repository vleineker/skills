# Exemplo — Premortem do lançamento de uma régua de recompra

Caso ilustrativo de um e-commerce de cosméticos. Os números servem para mostrar o
método e não vêm de empresa real.

---

## Input do usuário

> "Vamos lançar na segunda uma régua de recompra: quem comprou um produto de reposição
> (shampoo, hidratante) recebe e-mail e push no dia previsto de acabar, com cupom de
> 15% no segundo lembrete. Meta: subir a recompra em 90 dias de 22% para 28%. Faz um
> premortem."

---

## Output

```text
Premortem: Régua de recompra por ciclo de reposição

Plano em 1 frase: Lançar uma régua de e-mail + push disparada no dia previsto de
reposição, com cupom de 15% no segundo lembrete, para subir a recompra em 90 dias
de 22% para 28% em até 6 meses.

Histórias de falha (5):

1. O dia previsto de reposição estava errado para metade dos produtos
   - Cronologia: semana 1, cliques bons nos itens de 30 dias. Semana 4, quem
     comprou embalagem grande recebe o lembrete com o produto ainda pela metade.
     Mês 3, descadastro do segmento sobe e o time culpa a frequência. Mês 6, a
     régua é desligada sem ninguém olhar o ciclo por produto.
   - Causa raiz: um ciclo médio único para todos os produtos de reposição, sem
     considerar tamanho da embalagem nem o intervalo real entre pedidos.
   - Sinal precoce: clique alto e conversão baixa concentrados em produtos de
     embalagem grande nas duas primeiras semanas.

2. O cupom pagou a recompra que já ia acontecer
   - Cronologia: semana 1, recompra sobe. Mês 3, a meta de 28% é batida e o
     resultado é celebrado. Mês 6, o financeiro mostra a margem do segmento em
     queda e nenhum ganho de receita líquida.
   - Causa raiz: sem holdout, toda recompra entrou na conta da régua, inclusive
     a de clientes fiéis que comprariam no mesmo dia sem desconto.
   - Sinal precoce: alta proporção de pedidos com cupom entre clientes com 3+
     compras anteriores.

3. Push e e-mail chegaram juntos e somaram à newsletter
   - Cronologia: semana 1, o mesmo cliente recebe push, e-mail da régua e
     newsletter no mesmo dia. Semana 4, o opt-out de push dobra. Mês 3, a base
     com push ativo encolhe e a régua perde o canal mais barato.
   - Causa raiz: nenhuma regra de prioridade ou limite de frequência entre a
     régua e as campanhas de calendário.
   - Sinal precoce: contagem de mensagens por cliente por dia acima de 2 na
     primeira semana.

4. A métrica de 90 dias escondeu o resultado até ser tarde
   - Cronologia: mês 1, nada a ler. Mês 3, primeira leitura possível, e o
     resultado vem misturado com a Black Friday. Mês 6, ninguém sabe separar o
     efeito da régua do efeito da sazonalidade.
   - Causa raiz: métrica primária com janela longa e sem controle, lida num
     período atípico.
   - Sinal precoce: calendário mostrando que a primeira leitura cai em novembro.

5. A pessoa que mantinha o mapa de ciclos saiu
   - Cronologia: mês 2, a analista que montou a tabela de ciclos por produto
     muda de área. Mês 4, produtos novos entram no catálogo sem ciclo
     cadastrado e caem num padrão de 30 dias. Mês 6, a régua manda lembrete
     errado para um terço dos itens.
   - Causa raiz: a tabela de ciclos era manual e tinha uma única pessoa
     responsável.
   - Sinal precoce: produtos novos sem ciclo cadastrado no primeiro mês.

Síntese:
- Mais provável: história 2 — régua com cupom e sem holdout quase sempre
  superestima o efeito, e a meta foi definida sobre recompra total.
- Mais perigosa: história 3 — perder opt-in de push afeta todas as campanhas
  futuras, não só esta régua, e leva meses para recuperar.
- Hipótese oculta: o plano assume que o cliente recompra porque esquece. Se o
  motivo principal for preço ou troca de marca, o lembrete no dia certo não
  resolve.

Variáveis de revisão:
1. Qual parte da base fica sem a régua para medir o incremental, e por quanto tempo?
2. O ciclo de reposição é calculado por produto e tamanho de embalagem, ou é uma média?
3. Qual a regra quando a régua e uma campanha de calendário caem no mesmo dia?
4. Existe uma leitura antes de 90 dias que permita parar a régua se der errado?
5. Quem mantém a tabela de ciclos quando entrar produto novo no catálogo?
```

---

## O que este exemplo mostra

- A história 2 é uma falha de medição que parece sucesso. Esse tipo é o que mais aparece em régua de lifecycle com incentivo.
- A hipótese oculta questiona o motivo pelo qual o cliente recompraria, que o plano dava como certo.
- Nenhuma variável de revisão diz o que fazer. Cada uma pede uma resposta que o time ainda não tem.
