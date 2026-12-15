# vleineker-skills

Repo público (MIT) com seis skills do Claude Code para decisões de growth e lifecycle: `issue-tree`, `experiment-design`, `premortem`, `triangulate`, `crystallize` e `growth-explainer`. Instala com `npx skills add vleineker/skills`.

## Como roda e testa

Não há build nem testes automáticos. Cada skill é `skills/<nome>/SKILL.md`, com `examples/` ou `references/` ao lado. O Markdown é checado pelo `.markdownlint.json` (regras padrão, sem MD013 e MD060). Para testar uma mudança, instalar a skill e rodar um pedido real (os exemplos do README servem de roteiro).

## Notas no vault

Sem nota no vault ainda. O assunto aparece só de passagem em `~/vault/Consulting - presence.md`.

## Regras deste repo

- Cada skill funciona sozinha, sem depender de outra nem de configuração: quem instala só uma não pode ficar com instrução quebrada.
- Os números dos exemplos são ilustrativos e têm de continuar avisando isso: ninguém deve tomar um caso fictício por benchmark.
- Conteúdo em PT-BR, voltado a growth e CRM de empresa B2C digital (é o público declarado no README).
- Skill nova ou renomeada entra também na tabela do README, porque ele é a vitrine da instalação.
- Commits em inglês, conventional commits.
