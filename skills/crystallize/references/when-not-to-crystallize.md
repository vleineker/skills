# Quando NÃO usar crystallize

Cenários em que crystallize não é a ferramenta certa, ou em que usar cedo demais causa
mais dano que benefício.

---

## 1. Decisão já tomada — só registrar

**Anti-pattern:** "Vamos cristalizar aqui..." quando a decisão já foi tomada numa reunião
anterior e a pessoa só está comunicando ao time.

**Sintoma:** as opções listadas são "A (decidido)", "B (por que não)", "C (por que não)".

**O que fazer:** pular o crystallize e ir direto para um comunicado estruturado:

```text
COMUNICADO: [o que foi decidido e quando]
JUSTIFICATIVA: [contexto da decisão original]
PRÓXIMOS PASSOS: [ações de implementação]
```

**Exemplo:** "A diretoria decidiu na semana passada que a campanha de aniversário vai
por e-mail e push, sem WhatsApp." Não há o que cristalizar. Comunicar e executar.

---

## 2. Problema mal definido — fazer brainstorm primeiro

**Anti-pattern:** usar crystallize quando o problema ainda está nebuloso e as opções são
vagas ("talvez isso", "ou quem sabe aquilo").

**Sintoma:** a discussão gira em torno de "o que exatamente estamos tentando resolver?".

**O que fazer:** voltar para o brainstorm. Refinar o problema até ter 3 ou mais opções
claras, com trade-offs explícitos. Depois cristalizar.

**Exemplo:** "Precisamos melhorar a retenção. Talvez cupom, talvez um push, talvez mudar
a frequência..." Isso ainda é brainstorm. Voltar quando cada opção tiver um esboço claro.

---

## 3. Só 2 opções e uma é claramente melhor

**Anti-pattern:** usar crystallize para uma escolha óbvia: opção A (melhor) contra opção
B (pior em tudo).

**Sintoma:** uma opção ganha em todas as dimensões (custo, risco, tempo, retorno). Não
há trade-off real.

**O que fazer:** decidir em 1 minuto e comunicar. Crystallize nesse caso só gasta tempo.

**Exemplo:** "Testar a régua com uma amostra pequena primeiro, ou ligar para a base
inteira sem teste?" A resposta é óbvia. Testar com amostra pequena.

---

## 4. Owner indefinido e sem como confirmar

**Anti-pattern:** cristalizar quando quem vai executar não está na conversa e não dá para
confirmar rápido quem assume.

**Sintoma:** "Acho que seria o pessoal de CRM... ou talvez dados... não sei quem tem
espaço."

**O que fazer:** pausar o crystallize e confirmar o owner primeiro. Mandar uma mensagem
para os candidatos ("quem consegue pegar isso nesta sprint?"), esperar a resposta e
depois cristalizar com o owner confirmado.

**Exemplo:** a discussão é sobre mudar a ferramenta de envio de e-mail, e a pessoa que
administra a ferramenta não está presente. Não cristalizar sem confirmar com ela.

---

## 5. Meio da execução — quebra o fluxo

**Anti-pattern:** usar crystallize durante a implementação, quando já havia uma decisão
clara e o time estava andando.

**Sintoma:** "Espera, vamos cristalizar essa mudança de escopo..." com a pessoa de CRM no
meio da montagem da régua.

**O que fazer:** conversar rápido (2 minutos), decidir e voltar ao trabalho. Crystallize
é para antes da execução. Durante a execução, as decisões já deveriam estar tomadas.

**Exemplo:** a régua de push está sendo montada e alguém sugere mudar a frequência. Se
isso muda o escopo, cristalizar antes de continuar a montagem. Se não muda, deixar a
montagem seguir.

---

## 6. Sem deadline e sem como derivar um

**Anti-pattern:** tirar uma data do nada porque ninguém mencionou prazo. O crystallize
acontece, mas o DEADLINE fica inventado.

**Sintoma:** "Bom, acho que seria... terça? Ou quarta?" Isso é chute, não pergunta.

**O que fazer:** perguntar antes de cristalizar: "Quando isso precisa sair? Qual é o
marco?" Se a resposta for "não sei", talvez o problema ainda não esteja maduro para
decisão.

**Exemplo:** ninguém disse quando a campanha vai ao ar. Perguntar se o alvo é o dia 25
ou o dia 28 e só depois cristalizar com o prazo real.

---

## Checklist antes de cristalizar

- [ ] Há 3 ou mais opções **claras** (não vagas)?
- [ ] Estamos antes da execução, e não no meio dela?
- [ ] O owner está na conversa ou pode confirmar?
- [ ] O deadline foi mencionado ou dá para derivar?
- [ ] Existe trade-off real entre as opções (sem vencedora óbvia)?

**Se a resposta for não para qualquer item:** esperar, refinar ou perguntar. Depois
cristalizar.
