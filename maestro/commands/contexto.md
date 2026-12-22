---
description: Cria ou atualiza o seu contexto pessoal, guardado num repositório privado da sua conta do GitHub
argument-hint: [o que lembrar]
---

Pedido: $ARGUMENTS

O contexto pessoal fica em `~/.claude/memoria/contexto/`: `sobre-mim.md`, `preferencias.md` e `regras.md`. O app do Maestro usa a mesma pasta. Nada de senhas, chaves ou dados financeiros; se a pessoa mandar algo assim, explique e não grave.

**Se a pasta já existe:** se `~/.claude/memoria` for um repositório git com remoto, faça `git pull`. Grave o pedido no arquivo certo (reescreva o que mudou, não empilhe versões), mostre o que ficou e faça commit e push só da pasta `contexto/`. Sem pedido, mostre um resumo do que está salvo.

**Se não existe:**
1. Faça até 5 perguntas numa mensagem: o que a pessoa faz, para que usa o Claude, como prefere as respostas, regras que valem sempre e onde guardar: repositório privado no GitHub (recomendado, vale em vários computadores) ou só neste computador.
2. Escreva os três arquivos com as respostas, curtos.
3. Se ela escolheu o GitHub, confira `git --version` e `gh auth status`. Se faltar algo, diga o comando (`gh auth login`) e pare aí: quem entra na conta é ela. Depois de confirmar com ela o nome `maestro-contexto`:
   - se o repositório não existe: em `~/.claude/memoria`, `git init -b main`, um `.gitignore` com `hooks.log`, commit e `gh repo create maestro-contexto --private --source=. --remote=origin --push`;
   - se já existe na conta dela: ligue como remoto e junte com `git pull --allow-unrelated-histories`, sem apagar nada.
   Confirme que ficou privado: `gh repo view maestro-contexto --json visibility`.
4. Ofereça importar o contexto em todas as sessões, acrescentando no fim do `~/.claude/CLAUDE.md` (só com o "sim" dela):
   ```
   ## Contexto pessoal
   @memoria/contexto/sobre-mim.md
   @memoria/contexto/preferencias.md
   @memoria/contexto/regras.md
   ```
