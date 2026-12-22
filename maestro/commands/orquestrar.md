---
description: Orquestra um pedido - junta contexto, planeja com o planejador, pede aprovação, executa e confere
argument-hint: <pedido>
---

Pedido: $ARGUMENTS

Se o pedido estiver vazio, pergunte qual é e pare. Se for simples, diga que faz direto e pergunte se a pessoa prefere orquestrar.

1. **Contexto.** Junte só o necessário para definir a entrega, com buscas estreitas. Faltando algo que muda o plano, faça até 5 perguntas numa mensagem, com a sua sugestão em cada uma, e espere.
2. **Plano.** Chame o agente `planejador` com objetivo, fatos (caminhos e trechos curtos), restrições, recursos (agentes, skills, chats) e critério de pronto. Ele só conhece o que estiver no prompt.
3. **Aprovação.** Mostre o plano: a tabela `| # | Tarefa | Agente | Modelo | Esforço | Tokens (est.) | Depende de | Por quê |`, a linha "Por que esta forma" (as alternativas e os tokens de cada uma), os riscos e o bloco "Permissões previstas". Espere o "aprovado".
4. **Execução.** Dispare juntas as tarefas independentes. Cada uma leva objetivo, arquivos, restrições, formato e critério de pronto, e devolve até 300 palavras.
5. **Conferência.** Verifique o resultado contra o critério de pronto. O que falhar volta uma vez; se falhar de novo, vai para o `especialista`. Texto para publicar passa pelo `revisor-texto`.
6. **Entrega.** Uma resposta só: o resultado, os caminhos dos arquivos, o que não ficou pronto e um placar (tarefas, tempo e tokens aproximados).
