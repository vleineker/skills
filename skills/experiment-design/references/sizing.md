# Sizing — Quanto de amostra o teste precisa

Cálculo para métricas de proporção (conversão, clique, recompra, reativação), que é o
caso da maioria dos testes de lifecycle.

---

## Entradas

- **p1**: taxa do controle (baseline) — ex.: 12% de segunda compra em 30 dias
- **p2**: taxa esperada no tratamento — p1 + efeito mínimo detectável (MDE)
- **α (alfa)**: chance aceita de falso positivo. Padrão 0,05, teste bicaudal → z = 1,96
- **Poder**: chance de detectar o efeito se ele existir. Padrão 80% → z = 0,84

(1,96 + 0,84)² ≈ 7,85. Esse fator aparece em todas as contas abaixo.

## Grupos do mesmo tamanho (A/B 50/50)

```text
n por grupo = 7,85 × [p1(1 − p1) + p2(1 − p2)] / (p2 − p1)²
```

Exemplo: p1 = 3%, p2 = 3,5% (MDE de 0,5 pp)

```text
n = 7,85 × (0,0291 + 0,0338) / 0,000025 ≈ 19.740 por grupo
```

## Grupos de tamanhos diferentes (holdout)

Com holdout pequeno, o controle é o gargalo. Sendo k = tamanho do tratamento ÷ tamanho
do controle:

```text
n controle   = 7,85 × [p1(1 − p1) + p2(1 − p2) / k] / (p2 − p1)²
n tratamento = k × n controle
```

Exemplo: p1 = 12%, p2 = 13,5% (MDE de 1,5 pp)

| Split | k | Controle | Tratamento | Total |
|-------|---|----------|------------|-------|
| 50/50 | 1 | ~7.760 | ~7.760 | ~15.520 |
| 80/20 | 4 | ~4.710 | ~18.810 | ~23.520 |
| 90/10 | 9 | ~4.140 | ~37.230 | ~41.370 |

Quanto menor o holdout, maior o total necessário. A escolha do split é uma troca entre
quanto da base deixa de receber a ação (custo de oportunidade) e quanto tempo o teste
leva para juntar amostra.

## Duração

```text
duração = (total necessário ÷ volume de entrada por semana) + janela de medição
```

Exemplo: 23.520 pessoas, entrada de 5.750 por semana, janela de 30 dias
→ ~4,1 semanas de entrada + 30 dias de observação para o último a entrar.

Arredondar a entrada para semanas cheias, para que todo dia da semana apareça o mesmo
número de vezes nos dois grupos.

## Erros comuns

- **Usar o MDE que se espera em vez do menor que importa.** O MDE é o menor efeito que mudaria a decisão. Se +0,5 pp não paga o custo da ação, desenhar para detectar o efeito que paga.
- **Confundir pp com %.** 12% → 13,5% é +1,5 pp e +12,5% relativo. Declarar qual dos dois está sendo usado.
- **Calcular sobre envios quando a unidade é usuário.** Se o mesmo usuário recebe 4 e-mails, a amostra efetiva é de usuários, não de envios.
- **Olhar o resultado todo dia e parar quando ficar significativo.** Inflaciona falso positivo. Ler na data marcada ou usar um método de leitura sequencial definido antes.
- **Baseline de um período atípico.** Black Friday, campanha grande ou mudança de produto distorcem p1.

## Métricas contínuas (receita por usuário, ticket)

A fórmula acima não vale. Usar a variante para médias, que depende do desvio padrão:

```text
n por grupo = 2 × 7,85 × σ² / δ²
```

σ é o desvio padrão da métrica no baseline e δ é a diferença mínima de média que
importa. Receita por usuário costuma ter cauda longa (poucos compram muito), o que
aumenta σ e a amostra; considerar limitar outliers (ex.: truncar no percentil 99)
e declarar isso no documento.
