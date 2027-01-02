# Log de updates

Os itens marcados com **(app)** valem para o app do Windows; **(celular)**, para o Maestro de bolso; **(plugin)**, para o plugin.

## 0.3.10 (02/01/2027)

### Corrigido
- O chat do widget aceita digitação sempre que está aberto. Antes, depois de ir a outra janela e voltar, ele podia parar de receber o que você digitava. **(app)**
- A roda aparece ao ser solta mesmo com o computador ocupado. Antes, o widget podia ficar preso fora da tela. **(app)**

## 0.3.9 (02/01/2027)

### Corrigido
- As animações voltaram a ser fluidas em todo o app. A 0.3.8 limitava os quadros por segundo para poupar o processador, e o movimento ficava travado. Com a janela visível, o Maestro volta a usar mais processador do que na 0.3.8. **(app)**
- Cada projeto mostra a conversa guardada mesmo sem chat aberto. Antes, conversas feitas no app do Claude sumiam da lista quando ele era fechado. **(app)**
- Clicar num projeto continua a conversa guardada dele, em vez de abrir um chat vazio. Se ela foi feita no app do Claude, continua numa cópia, e a original não muda. **(app)**

## 0.3.8 (01/01/2027)

**Instalou o Maestro numa pasta diferente da sugerida?** O botão Atualizar das versões até a 0.3.7 não funciona nesse caso. Baixe o `Maestro-Setup.exe` desta versão e instale na mesma pasta, uma única vez. Seus chats, projetos e agentes continuam como estão. **(app)**

### Novo
- Voz leve: transcreve a sua fala no próprio PC, sem placa de vídeo. É um download de 35 MB, feito só se você escolher a opção em Configuração, Áudio no chat. Nos nossos testes em português, errou tanto quanto o modelo Preciso e foi cerca de 8 vezes mais rápida sem placa de vídeo. Usa o TinyASR, do Telegram, que é baixado da página oficial e tem licença própria (GPL-3.0). **(app)**
- Microfone no Maestro de bolso, para pedir algo ou descrever um projeto novo. O áudio não sai do celular. Para receber, publique de novo o Maestro de bolso em Configuração. **(celular)**
- Escolha dos agentes no primeiro uso: manter os 11 agentes padrão, escolher quais ficam ativos ou não usar nenhum por enquanto. Depois, dá para ligar e desligar cada um em Configuração, Agentes e skills. **(app)**
- Puxe o canto da roda ou do painel do widget para mudar o tamanho. **(app)**

### Mudou
- O Maestro abre mais rápido, e a janela aparece logo, com um aviso enquanto o resto carrega. **(app)**
- As animações gastam bem menos processador. No tema mais pesado, o uso caiu para cerca de um oitavo. **(app)**
- Soltar a roda na tela e guardá-la de volta ficou quase imediato. **(app)**

### Corrigido
- O botão Atualizar funciona em qualquer pasta escolhida na instalação. **(app)**
- No widget, o painel não anda nem estica mais enquanto você muda o tamanho da roda, e a roda não sai do lugar. **(app)**
- Em telas baixas, a roda grande não espreme mais o painel do widget. **(app)**
- Abrir um chat, a Orquestra ou os Tokens em outra janela abre uma janela do próprio Maestro, com o seu tema, e não mais o navegador. **(app)**
- Conversas de um projeto abertas fora da pasta dele, como tarefas agendadas, aparecem dentro do projeto, e não mais em "Sem pasta". **(app)**

## 0.3.7 (27/12/2026)

### Novo
- Skills por escolha: instruções prontas que ensinam um jeito de trabalhar aos agentes. São 8 perfis, como programador sênior, marketing, análise de dados e idiomas, e cada um só gasta tokens quando é usado. No primeiro uso o Maestro pergunta quais você quer; depois, fica em Configuração, Agentes e skills. **(app)**
- Avaliar uma skill por link: cole um endereço do GitHub e veja prós, contras, licença e sinais de risco. Nada é instalado antes de você clicar em Incluir. **(app)**
- Conversa leve: um chat para perguntas rápidas, sem a memória, as regras nem os agentes do projeto. Gasta menos tokens. **(app)**
- Escolha perto do limite de contexto: compactar assim que possível ou ultrapassar o limite só naquele chat, com o aviso de que o gasto aumenta. Aparece também no widget. **(app)**
- Roda de tokens no celular, na lista de projetos e em cada projeto. Para receber, publique de novo o Maestro de bolso em Configuração. **(celular)**

### Mudou
- As skills da pasta pessoal do Claude Code agora começam desligadas nos chats do Maestro, para gastar menos. Ligue as que usa em Configuração, Agentes e skills. As de cada projeto continuam valendo. **(app)**
- Compactar com agentes trabalhando não os interrompe mais: a compactação espera eles terminarem. **(app)**

### Corrigido
- O que você manda pelo celular aparece no PC durante a resposta, e o fim da resposta é avisado sem demora. **(app)**
- Uma janela parada em segundo plano não atrasa mais os outros chats. **(app)**
- Trocar de tema ou de opção não mostra mais um aviso falso de conexão encerrada. **(app)**

## 0.3.6 (27/12/2026)

### Novo
- Roda de tokens com um mascote em cada tema: mostra o uso do Claude Code em tempo real, com os limites de 5 horas e da semana. **(app)**
- Roda solta na tela: clique nela e o Maestro vira um widget. Dá para ver o que cada chat está fazendo, abrir o chat principal de cada projeto, responder por texto ou voz e aprovar pedidos. **(app)**
- Maestro em segundo plano: ao fechar a janela, ele fica nos ícones ocultos do Windows e os chats seguem trabalhando. Para encerrar, clique no ícone com o botão direito. Dá para mudar em Configuração, Ao fechar a janela. **(app)**
- Chats do PC no celular: leia, responda e aprove pelo app do Claude. Ligue em Configuração, Chats no celular. **(app)**
- Novidades da versão: esta janela aparece uma vez depois de cada atualização. **(app)**
- Termômetro do contexto com duas marcas: dourada em 75% (sobrecarga) e vermelha em cerca de 92% (compactação automática). **(app)**
- Transcrição de voz no PC com modelos maiores, que erram menos. **(app)**
- Aviso de versão nova e botão Atualizar. **(celular)**

### Mudou
- O Maestro abre sem criar um chat novo. **(app)**

### Corrigido
- Os botões de instalar o kit e de publicar o Maestro de bolso voltaram a funcionar. **(app)**
- A resposta final não some mais da tela depois da compactação automática. **(app)**
- Se a conexão com o Claude cair, a mensagem é reenviada sozinha. **(app)**
- O termômetro mostra o contexto ao reabrir um chat e durante o trabalho. **(app)**

## 0.3.5 (23/12/2026)

### Novo
- Aprovações num bloco só: antes de agir, o Claude lista tudo de que a tarefa vai precisar, e você libera de uma vez. Apagar, instalar, mexer no Windows e publicar vêm desmarcados e valem só até o fim da resposta. **(app)**
- Aprovação automática, opcional: o Claude Code avalia cada ação e barra ou pergunta as arriscadas. Fica em Configuração, Aprovações. **(app)**
- Chat sem código na tela: as ações viram uma linha, como "Leu 2 arquivos e rodou 1 comando". Para ver tudo, marque "Mostrar detalhes do raciocínio" na engrenagem do chat. **(app)**
- Mensagem com o Claude trabalhando: ele lê na etapa seguinte, sem parar o trabalho. **(app)**
- Cartão com a pergunta e os botões de resposta quando o Claude precisa de uma decisão. **(app)**
- Sugestão do que escrever quando fica uma pendência, com o botão "Usar no chat". **(app)**

### Corrigido
- Imagens grandes não derrubam mais a conversa. **(app)**
- Quando a conexão cai, o chat não fica mais preso em "trabalhando". **(app)**
- O aviso de contexto cheio mostra a mesma porcentagem do termômetro. **(app)**
- O título do chat não mistura mais a lista de anexos. **(app)**
- Voz: não corta em pausas curtas, não repete texto e usa a transcrição do PC mais cedo se o Windows não responder. **(app)**

## 0.3.4 (22/12/2026)

- Voz: o Maestro percebe o fim da fala pelo volume, mesmo quando o ditado do Windows não responde. **(app)**
- Voz: se o Windows não devolver texto e a transcrição neste PC estiver instalada, o app usa ela no lugar. **(app)**
- Voz: avisa quando não chega som e mostra qual microfone está em uso. **(app)**

## 0.3.3 (22/12/2026)

- Voz pelo ditado do Windows: o texto aparece enquanto você fala, sem baixar nada. O áudio vai para o serviço de fala da Microsoft, e o Maestro avisa isso no primeiro uso. **(app)**
- O microfone para sozinho quando você termina de falar. `Ctrl+Espaço` liga e desliga; segurando, grava até soltar. **(app)**
- A transcrição só no seu PC continua disponível na Configuração, agora mais rápida e com menos erros. **(app)**

## 0.3.2 (22/12/2026)

- A tela inicial e o painel da direita agora indicam o botão Orquestrar para começar um trabalho, sem precisar digitar comandos. **(app)**
- Ícones do topo com mais contraste no Maestro de bolso. **(celular)**

## 0.3.1 (22/12/2026)

- O app para Windows agora está disponível para baixar, e o botão Atualizar encontra as versões novas. **(app)**
- Botões redondos com ícone escuro e maior, fáceis de enxergar em todos os temas. **(app)**

## 0.3.0 (22/12/2026)

### Novo
- Fluxo orquestrador e planejador: o orquestrador junta o contexto e faz até 5 perguntas; o planejador recebe só o necessário e devolve o plano. **(plugin, app)**
- O plano traz as permissões previstas: o que a aprovação libera e o que ainda será perguntado. **(plugin, app)**
- `/maestro:contexto`: contexto pessoal num repositório privado da sua conta. **(plugin, app)**
- Uso real do plano no topo, com a janela mais apertada entre 5 horas e semana; um clique mostra as duas. **(app)**
- Limite de contexto baixo, médio ou alto, com o impacto de cada escolha. **(app)**
- Áudio no chat, transcrito no próprio computador com o whisper.cpp. **(app)**
- Botão Atualizar, que baixa a versão nova e confere o arquivo antes de instalar. **(app)**
- Anatomia do chat: modelo, memória, conexões, skills e ferramentas em uso. **(app)**
- Tema Padrão novo, com as cores do Maestro, e tema Reator, que acende uma bobina para cada agente. **(app, celular)**

### Mudou
- Opus 5.6 no orquestrador e no planejador, Sonnet 5.6 na execução.
- As regras carregadas em cada chat ficaram bem menores, o que economiza tokens.
- As respostas aparecem formatadas enquanto são escritas. **(app)**
- O antigo tema Padrão agora se chama Programador. **(app, celular)**
- Ícone novo.

## 0.2.0 (17 e 18/12/2026)

### Novo
- Instalador para Windows, com a escolha entre guardar tudo no computador ou no GitHub. **(app)**
- Configuração guiada: requisitos, login no GitHub sem terminal e manual na primeira vez. **(app)**
- Retomada automática quando o limite de uso do plano é liberado. **(app)**
- Maestro de bolso: acompanhar projetos, chats e agentes pelo celular. **(celular)**
- Projetos no computador e na nuvem com a mesma memória, por repositórios privados.
- Projetos novos começados pelo celular ganham repositório próprio sozinhos. **(celular)**
- Chat principal que só coordena, chats especializados por frente e renovação do chat quando o contexto enche.
- Comparação de custo entre formas de fazer antes de cada plano.
- Primeira versão do plugin. **(plugin)**

### Corrigido
- Erro ao abrir o primeiro chat num computador novo (WinError 267). **(app)**
- Código de login do GitHub que não aparecia. **(app)**
- Roda de agentes parada em celulares com economia de energia. **(celular)**

## 0.1.0 (15 e 16/12/2026)

- Orquestrador por linha de comando: plano, execução em paralelo e revisão entre agentes.
- App com vários chats, aprovações na tela, pausar e retomar, termômetro de contexto e aba de tokens. **(app)**
- Terminal por chat, janelas separadas e 8 temas. **(app)**
