<p align="center"><img src="imagens/icone.png" width="112" alt="Ícone do Maestro: um M dourado desenhado por uma batuta"></p>

<h1 align="center">Maestro - Orquestrador de IA by Gasouma</h1>

<p align="center">Um coordenador e 11 especialistas trabalhando dentro do seu Claude Code, em português.</p>

O Maestro transforma um pedido grande num plano que você aprova antes de gastar. Ele junta o contexto, tira as dúvidas, escolhe quem faz cada parte, mostra o custo estimado em tokens e avisa de antemão as permissões que vai precisar.

> Projeto independente, sem vínculo com a Anthropic. Ele funciona dentro do Claude Code que você já tem, com a sua conta.

## Instalar

Você precisa do [Claude Code](https://code.claude.com/docs/en/setup) instalado e logado. Dentro dele, rode:

```
/plugin marketplace add Gasouma/maestro-orquestrador-ia
```

```
/plugin install maestro@maestro-marketplace
```

Abra uma sessão nova e teste com um pedido de verdade:

```
/maestro:orquestrar pesquise 3 ferramentas de controle financeiro e escreva um comparativo de uma página
```

## Como funciona

1. **Você pede.** O orquestrador procura só o contexto que falta.
2. **Ele pergunta**, se algo mudar o plano: no máximo 5 perguntas, cada uma com uma sugestão de resposta.
3. **O planejador planeja.** É um agente separado, que recebe só o contexto necessário e por isso gasta pouco.
4. **Você aprova.** O plano traz tarefas, agente, modelo, tokens estimados, riscos e as permissões previstas.
5. **Os agentes executam**, em paralelo quando dá, e o orquestrador confere antes de entregar.

Pedidos simples não passam por nada disso: o Claude responde direto.

## Comandos

| Comando | Para que serve |
|---|---|
| `/maestro:orquestrar <pedido>` | Planejar, aprovar e executar um pedido com várias partes |
| `/maestro:projeto <Nome>: <escopo>` | Abrir um projeto com escopo, frentes de trabalho e previsões |
| `/maestro:contexto` | Criar o seu contexto pessoal: quem você é, preferências e regras |
| `/maestro:painel` | Abrir o app do Maestro, se estiver instalado |

## Exemplo de plano

| # | Tarefa | Agente | Modelo | Esforço | Tokens (est.) | Depende de | Por quê |
|---|---|---|---|---|---|---|---|
| 1 | Levantar preços e recursos | pesquisador | Sonnet | high | 40 a 60 mil | – | Várias fontes |
| 2 | Escrever o comparativo | redator | Sonnet | high | 10 a 15 mil | 1 | Texto para publicar |
| 3 | Revisar | revisor-texto | Haiku | low | 3 a 5 mil | 2 | Mecânico e barato |

**Permissões previstas.** Liberado com a aprovação: pesquisar na web e criar `comparativo.md`. Será perguntado na hora: publicar ou enviar para alguém.

## A equipe

| Agente | Faz |
|---|---|
| planejador | Plano, custo, riscos e permissões |
| pesquisador, buscador | Pesquisa ampla e buscas pontuais |
| redator, revisor-texto | Textos e revisão |
| programador-python, automacao-windows | Código e automação |
| analista-dados | Planilhas e gráficos |
| documentador, gerente-projetos | Manuais, cronogramas, status |
| especialista | Problemas difíceis, com o modelo mais forte |

Se você já tiver um agente com o mesmo nome, o seu continua valendo.

## Seu contexto é seu

`/maestro:contexto` guarda quem você é, suas preferências e suas regras em `~/.claude/memoria/contexto`. Se você quiser, ele cria um repositório **privado** `maestro-contexto` na sua conta do GitHub para usar em mais de um computador. Este projeto não recebe nenhum dado seu.

## O app para Windows

O app abre vários chats lado a lado, mostra quanto do seu plano já foi usado, transcreve áudio no próprio computador e tem 10 temas. É opcional: o plugin funciona sem ele.

1. Baixe o `Maestro-Setup.exe` na [página da versão mais nova](https://github.com/Gasouma/maestro-orquestrador-ia/releases/latest).
2. O Windows pode avisar que o editor é desconhecido, porque o app ainda não tem assinatura digital. Só continue se o arquivo veio desta página.
3. Escolha onde guardar seus projetos: só no computador ou em repositórios privados na sua conta do GitHub.
4. Abra o Maestro e siga a Configuração, que mostra o que falta instalar.

Você precisa de Windows 10 ou 11 e de uma conta do Claude com acesso ao Claude Code. O app roda o Claude Code do seu computador, com a sua conta e os limites do seu plano. É uma versão de teste: em computador da empresa, fale antes com a equipe de TI.

<p align="center"><img src="imagens/app.png" alt="App do Maestro com o tema Padrão: projetos à esquerda, conversa no centro e agentes à direita"></p>

## Atualizar

**Plugin:**

```
/plugin marketplace update maestro-marketplace
```

**App:** quando sai uma versão nova, o botão **Atualizar** aparece no topo. Ele baixa o instalador desta página, confere o arquivo, troca a versão e abre o Maestro de novo. Seus chats e projetos continuam lá.

## Dúvidas comuns

**Gasta mais do meu plano?** Um pedido orquestrado usa mais tokens que uma resposta direta, porque cada agente carrega o próprio contexto. Por isso o plano mostra a estimativa e compara alternativas antes.

**Ele faz algo sem eu aprovar?** O plano espera o seu "aprovado", e as permissões do Claude Code continuam valendo. O plugin não desliga nenhuma proteção.

**Funciona no Mac e no Linux?** O plugin, sim. O agente `automacao-windows` e o app são só para Windows.

**Como desinstalo?** `/plugin uninstall maestro@maestro-marketplace`. O seu contexto continua na sua pasta.

Achou um problema? Abra uma [issue](https://github.com/Gasouma/maestro-orquestrador-ia/issues) com o que você pediu e o que aconteceu. Não cole senhas nem dados pessoais.

## Licença

Uso livre, inclusive no trabalho. Você pode adaptar e compartilhar, mas não vender: [MIT com Commons Clause](LICENSE). Os agentes derivam de [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents), da VoltAgent (MIT).
