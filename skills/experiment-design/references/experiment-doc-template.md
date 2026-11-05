# Template — Documento de Experimento

Preencher todas as seções. Seção sem informação fica com "não disponível" e a
razão, nunca em branco nem com número inventado.

---

## Experimento: [nome curto]

**Status:** rascunho / em revisão / aprovado / rodando / encerrado
**Responsável:** [pessoa ou time]
**Data do documento:** [AAAA-MM-DD]

### 1. Hipótese

Se [intervenção], então [efeito esperado na métrica primária], porque [mecanismo].

- **Intervenção:** o que muda em relação ao que existe hoje
- **Mecanismo:** por que a intervenção deveria causar o efeito (comportamento do usuário que se espera mudar)
- **O que invalidaria a hipótese:** resultado que faria abandonar a ideia

### 2. Métricas

| Tipo | Métrica | Definição | Janela de medição |
|------|---------|-----------|-------------------|
| Primária | | numerador / denominador | |
| Secundária | | | |
| Guardrail | | | |

- **Primária**: uma só. É ela que decide o teste.
- **Secundárias**: ajudam a explicar o resultado, não decidem.
- **Guardrails**: métricas que não podem piorar além de um limite (descadastro, reclamação de spam, opt-out de push, margem, cancelamento, chamados de atendimento).

### 3. Design

| Campo | Valor |
|-------|-------|
| Canal | |
| Público elegível | critérios de entrada e de exclusão |
| Tratamento | o que o grupo de teste recebe |
| Controle | o que o grupo de controle recebe (nada, versão atual, holdout) |
| Split | ex.: 50/50, 90/10 |
| Unidade de aleatorização | usuário, conta, envio |
| Amostra por grupo | resultado de `sizing.md` |
| Duração | tempo de entrada + janela de medição |
| Data de início prevista | |

**Tipo de teste:** A/B (duas versões), holdout (parte da base não recebe nada), piloto
(rollout parcial sem controle formal, só para viabilidade operacional).

### 4. Baseline

- **Valor da métrica primária hoje:** [valor] — **fonte:** [query, relatório, período]
- **Volume de entrada no público:** [por semana ou mês] — **fonte:**
- Se não houver dado próprio: "não disponível; usando benchmark de mercado [fonte]". Marcar como premissa.

### 5. Riscos

2 a 4 riscos específicos deste teste, cada um com:

- **Risco:** o que pode dar errado
- **Sinal:** como perceber cedo
- **Mitigação:** o que já está no desenho para conter

### 6. Critério de decisão

Definido antes do teste. Não muda depois de ver o resultado.

| Resultado | Condição | Ação |
|-----------|----------|------|
| Sucesso | lift na primária ≥ [X] com significância [nível] e nenhum guardrail rompido | escalar para [público] |
| Empate | lift dentro de [faixa] ou sem significância | [manter atual / iterar a versão / encerrar] |
| Fracasso | lift negativo significativo ou guardrail rompido | reverter e documentar aprendizado |

**Regra de parada antecipada:** guardrail que, se rompido, encerra o teste antes do fim
(ex.: descadastro acima de [Y] por dois envios seguidos).

### 7. Próximos passos

- [ ] Validar baseline com dado do período mais recente
- [ ] Confirmar volume de entrada no público
- [ ] Checar sobreposição com outros testes e campanhas no período
- [ ] Configurar aleatorização e registrar quem está em cada grupo
- [ ] Montar o acompanhamento dos guardrails
- [ ] Marcar a data de leitura do resultado

---

### Rótulos de confiança

Em todo o documento, marcar afirmações relevantes com:

- **[dado]** — veio de medição, com fonte
- **[premissa]** — assumido para poder desenhar; precisa ser verificado
- **[inferência]** — conclusão tirada de dados ou premissas, com o raciocínio visível
