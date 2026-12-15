# Exemplo: teste A/B da régua de carrinho abandonado

## Pedido

> Preciso explicar para meu cliente, dono de um e-commerce de cosméticos e não técnico, como vai funcionar o teste A/B que propusemos na régua de carrinho abandonado (hoje é 1 e-mail depois de 24h; a variante manda um push em 1h + e-mail em 24h), e como a gente vai ler o resultado.

Nenhum dado da loja na conversa. Duas perguntas ("como funciona" e "como ler"), então dois visuais: o desenho do teste e a leitura do resultado.

## Resposta

Vamos sortear metade dos carrinhos abandonados para receber também um push 1 hora depois e comparar quantos compram em cada metade.

Como o teste funciona: o sorteio deixa os dois grupos parecidos em tudo, então a única diferença entre eles é o push.

```text
Quem entra: todo carrinho abandonado    Sorteio: 50/50
┌─ A (como hoje) ────────┐  ┌─ B (novo) ─────────────┐
│ e-mail em 24h          │  │ push em 1h             │
│                        │  │ e-mail em 24h          │
└────────────────────────┘  └────────────────────────┘
Decide: de cada 100 carrinhos, quantos viram compra em 7 dias (o grupo todo, não só quem clicou)
Proteção: descadastro de e-mail · push desativado · ticket médio
Duração: __ semanas cheias
```

Como vamos ler: o resultado vem como uma faixa, não como um número só. Se a faixa inteira fica acima do zero, o push traz venda que não viria sozinha.

```text
Diferença de B sobre A, em compras por 100 carrinhos (intervalo de 95%), ilustrativo
           −1         0        +1        +2        +3
            |---------|---------|---------|---------|
Caso 1              [==========●==========]               passa pelo zero → ainda não dá para dizer
Caso 2                  [======●======]                   toda acima do zero → liga o push para todos
```

### Para você

- Puxar antes da conversa: carrinhos abandonados por semana, taxa de recuperação atual do e-mail e quantos clientes têm push ativo.
- Com recuperação de 5% e meta de 6%, seriam cerca de 8,2 mil carrinhos por grupo (alfa 5%, poder 80%); refazer a conta com a taxa real, que define as semanas.
- Só quem tem push ativo pode ser afetado; se for pouca gente, o efeito no total fica diluído e vale ler também esse recorte.

## Por que essa forma

- A frase de abertura é a que o usuário repete ao cliente.
- O "ganhou ou não ganhou" vira dois casos desenhados, para o cliente ver o que é incerteza antes de existir resultado.
- Nenhum número de mercado: a duração fica `__`, a leitura é marcada `ilustrativo` e a amostra é uma conta com premissas, só para o usuário.
