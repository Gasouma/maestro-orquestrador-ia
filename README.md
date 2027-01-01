<p align="center"><img src="imagens/icone.png" width="112" alt="Ícone do Maestro: um M dourado desenhado por uma batuta"></p>

<h1 align="center">Maestro - Orquestrador de IA by Gasouma</h1>

<p align="center">Um app para Windows com um coordenador e 11 agentes especialistas trabalhando nos seus projetos, em português.</p>

O Maestro transforma um pedido grande num plano que você aprova antes de gastar. Ele junta o contexto, tira as dúvidas, escolhe quem faz cada parte, mostra o custo estimado em tokens e avisa de antemão as permissões que vai precisar.

> Projeto independente, sem vínculo com a Anthropic. Ele usa o Claude Code instalado no seu computador, com a sua conta.

<p align="center"><a href="https://github.com/Gasouma/maestro-orquestrador-ia/releases/latest/download/Maestro-Setup.exe"><b>Baixar o Maestro para Windows</b></a></p>

<p align="center"><img src="imagens/app.png" alt="App do Maestro com o tema Padrão: projetos à esquerda, conversa no centro e agentes à direita"></p>

## Instalar o app

Você precisa de Windows 10 ou 11 e de uma conta do Claude com acesso ao Claude Code.

1. [Baixe o Maestro-Setup.exe](https://github.com/Gasouma/maestro-orquestrador-ia/releases/latest/download/Maestro-Setup.exe) e abra o arquivo.
2. O Windows pode avisar que o editor é desconhecido, porque o app ainda não tem assinatura digital. Só continue se o arquivo veio desta página.
3. Escolha onde guardar seus projetos. **Só neste PC** é o mais simples e não pede conta no GitHub. A opção **GitHub** usa repositórios privados na sua conta e permite acompanhar pelo celular.
4. Abra o Maestro e siga a Configuração, que mostra o que falta e ajuda a instalar.

É uma versão de teste. Em computador da empresa, fale antes com a equipe de TI.

## Usar o app

1. Clique no botão verde **Orquestrar**, à esquerda.
2. Dê um nome ao projeto e descreva o que você quer. Exemplo: "Comparar 3 ferramentas de controle financeiro e escrever um resumo de uma página".
3. Leia o plano. Se gostar, responda "aprovado"; se não, diga o que mudar.
4. Acompanhe os agentes no painel da direita.
5. Se quiser, clique na roda de tokens: o Maestro vira um widget na tela, onde você vê os chats, responde e aprova pedidos.

Ao fechar a janela, o Maestro continua nos ícones ocultos do Windows, ao lado do relógio. Para encerrar, clique no ícone com o botão direito.

Para uma pergunta rápida, clique em **Conversa leve**, que gasta menos tokens; para conversar com tudo do projeto, clique em **Novo**. O app também aceita mensagens por voz (pelo ditado do Windows, que usa o serviço da Microsoft, ou só no seu computador, mesmo sem placa de vídeo), mostra quanto do seu plano do Claude já foi usado e tem 10 temas.

## Como funciona

1. **Você pede.** O orquestrador procura só o contexto que falta.
2. **Ele pergunta**, se algo mudar o plano: no máximo 5 perguntas, cada uma com uma sugestão de resposta.
3. **O planejador planeja.** É um agente separado, que recebe só o contexto necessário e por isso gasta pouco.
4. **Você aprova.** O plano traz tarefas, agente, modelo, tokens estimados, riscos e as permissões previstas.
5. **Os agentes executam**, em paralelo quando dá, e o orquestrador confere antes de entregar.

Pedidos simples não passam por nada disso: o Claude responde direto.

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

## Skills: você escolhe

Uma skill é um conjunto de instruções que ensina um jeito de trabalhar a um agente. O app começa sem nenhuma e, no primeiro uso, oferece 8 perfis: programador sênior, segurança, design de páginas, marketing, gestão de projetos, análise de dados, documentação e idiomas.

Em **Configuração, Agentes e skills** você muda a escolha e avalia outras: cole um link do GitHub e o Maestro mostra prós, contras, licença e sinais de risco. A avaliação ajuda, mas não garante que a skill seja segura; inclua só o que vier de quem você confia.

## Seu contexto é seu

Quem você é, suas preferências e suas regras ficam em `~/.claude/memoria/contexto`, no seu computador. Se você escolher o GitHub, o Maestro cria um repositório **privado** `maestro-contexto` na sua conta para usar em mais de um computador. No app, isso faz parte da Configuração; no plugin, use `/maestro:contexto`. Este projeto não recebe nenhum dado seu.

## Segunda opção: usar pelo chat do Claude Code

Não usa Windows ou prefere continuar no Claude Code? Instale só o plugin. Ele traz os mesmos agentes e o mesmo fluxo de plano e aprovação, sem o painel. Com o [Claude Code](https://code.claude.com/docs/en/setup) instalado e logado, rode dentro dele:

```
/plugin marketplace add Gasouma/maestro-orquestrador-ia
```

```
/plugin install maestro@maestro-marketplace
```

Abra uma sessão nova e faça um pedido:

```
/maestro:orquestrar compare 3 ferramentas de controle financeiro
```

### Comandos do plugin

| Comando | Para que serve |
|---|---|
| `/maestro:orquestrar <pedido>` | Planejar, aprovar e executar um pedido com várias partes |
| `/maestro:projeto <Nome>: <escopo>` | Abrir um projeto com escopo, frentes de trabalho e previsões |
| `/maestro:contexto` | Criar o seu contexto pessoal: quem você é, preferências e regras |
| `/maestro:painel` | Abrir o app do Maestro, se estiver instalado |

## Atualizar

**App:** quando sai uma versão nova, o botão **Atualizar** aparece no topo. Ele baixa o instalador desta página, confere o arquivo, troca a versão e abre o Maestro de novo. Seus chats e projetos continuam lá.

**Plugin:**

```
/plugin marketplace update maestro-marketplace
```

## Dúvidas comuns

**Gasta mais do meu plano?** Um pedido orquestrado usa mais tokens que uma resposta direta, porque cada agente carrega o próprio contexto. Por isso o plano mostra a estimativa e compara alternativas antes.

**Ele faz algo sem eu aprovar?** O plano espera o seu "aprovado". No app, o Claude mostra num bloco as permissões da tarefa, e só o que você marcar deixa de ser perguntado. O app reconhece os comandos pelo texto, então um comando incomum pode passar sem aviso: marque só o que fizer sentido para a tarefa. A aprovação automática só liga se você escolher. O plugin não desliga nenhuma proteção.

**Funciona no Mac e no Linux?** O plugin, sim. O agente `automacao-windows` e o app são só para Windows.

**Como desinstalo?** O app, pelos Aplicativos do Windows; o plugin, com `/plugin uninstall maestro@maestro-marketplace`. Seus projetos e o seu contexto continuam nas suas pastas.

Achou um problema? Abra uma [issue](https://github.com/Gasouma/maestro-orquestrador-ia/issues) com o que você pediu e o que aconteceu. Não cole senhas nem dados pessoais.

## Licença

Uso livre, inclusive no trabalho. Você pode adaptar e compartilhar, mas não vender: [MIT com Commons Clause](LICENSE). Os agentes derivam de [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents), da VoltAgent (MIT). As skills dos perfis vêm de [agent-skills](https://github.com/addyosmani/agent-skills), [marketingskills](https://github.com/coreyhaines31/marketingskills) e [agents](https://github.com/wshobson/agents) (MIT) e de [skills](https://github.com/anthropics/skills), da Anthropic (Apache 2.0); a licença de cada uma vai junto. A de idiomas é do próprio Maestro.
