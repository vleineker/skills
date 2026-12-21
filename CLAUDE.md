# vleineker-skills

Repo público (MIT) com seis skills do Claude Code (também rodam no Codex) para decisões de growth e lifecycle: `issue-tree`, `experiment-design`, `premortem`, `triangulate`, `crystallize` e `growth-explainer`. Instala com `npx skills add vleineker/skills`.

## Como roda e testa

Não há build nem testes automáticos. Cada skill é `skills/<nome>/SKILL.md`, com um `README.md`, um `agents/openai.yaml` e `examples/` ou `references/` ao lado. O Markdown é checado pelo `.markdownlint.json` (regras padrão, sem MD013 e MD060). Para testar uma mudança, instalar a skill e rodar um pedido real (os exemplos do README servem de roteiro).

## Notas no vault

Sem nota no vault ainda. O assunto aparece só de passagem em `~/vault/Consulting - presence.md`.

## Regras deste repo

- Cada skill funciona sozinha, sem depender de outra nem de configuração: quem instala só uma não pode ficar com instrução quebrada.
- Os números dos exemplos são ilustrativos e têm de continuar avisando isso: ninguém deve tomar um caso fictício por benchmark.
- Conteúdo em PT-BR, voltado a growth e CRM de empresa B2C digital (é o público declarado no README).
- Skill nova ou renomeada entra também na tabela do README, com link para a pasta, porque ele é a vitrine da instalação.
- Cada skill tem um `README.md` na pasta (o que faz, instalar só ela, um pedido de exemplo, o que tem dentro). Arquivo novo ou removido na skill atualiza a tabela desse README.
- Cada skill tem `agents/openai.yaml` (nome, descrição curta e pedido padrão que o Codex mostra). Skill nova ganha o seu; mudança de propósito atualiza os textos dele.
- Cada `SKILL.md` declara `metadata.version` (semver). Mudança de comportamento sobe o minor, correção ou ajuste de texto sobe o patch, para quem instalou saber se vale atualizar.
- Commits em inglês, conventional commits.
