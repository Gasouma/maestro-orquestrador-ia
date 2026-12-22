---
description: Abre um projeto com escopo, plano, chats especializados, permissões e previsões
argument-hint: <Nome>: <escopo>
---

Projeto: $ARGUMENTS

Se vazio, peça "Nome: escopo" e pare. Esta sessão é o **chat principal** do projeto.

Siga as etapas 1 e 2 do `/maestro:orquestrar` (contexto, até 5 perguntas, `planejador`) e responda com a abertura:

1. **Escopo**: o que entra, o que fica de fora, critério de pronto.
2. **Plano**: a tabela de tarefas, com a linha "Por que esta forma".
3. **Chats especializados**: um por frente de trabalho, com a responsabilidade. Só crie uma frente se ela tiver trabalho para mais de uma tarefa.
4. **Skills**: as que serão usadas, adaptadas ou que faltam.
5. **Permissões previstas**: o que o "aprovado" libera e o que ainda será perguntado.
6. **Previsões**: tokens e tempo, em faixa, com as premissas.

Termine pedindo aprovação. Depois de aprovado, repasse cada tarefa ao chat da frente ou, sem chat disponível, pela ferramenta Agent.
