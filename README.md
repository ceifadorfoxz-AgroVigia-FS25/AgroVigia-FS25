AGROVIGIA FS25 - COMO INSTALAR E CONFIGURAR

Você precisa de um computador com Windows, internet e ficar com ele ligado.

1) INSTALAR O PYTHON
- Abra https://www.python.org/downloads/ no navegador.
- Baixe o instalador mais recente para Windows e abra o arquivo baixado.
- Se aparecer a opção "Add python.exe to PATH", marque antes de instalar.
- Clique em "Install Now" e espere terminar.
- Se o site baixar o "Python install manager", instale e siga as perguntas da tela.
- Para conferir: abra o menu Iniciar, digite cmd, abra o Prompt de Comando,
  escreva  py --version  e aperte Enter. Deve aparecer um número de versão.

2) CRIAR O BOT DE PERGUNTAS
- Entre em https://discord.com/developers/applications
- Clique em "New Application", dê um nome e abra a aba "Bot".
- Ligue "Message Content Intent" e salve.
- Clique em "Reset Token" e copie o token. Não mostre para ninguém.
- Em "OAuth2" > "URL Generator", marque "bot" e as permissões
  View Channels, Send Messages e Read Message History.
- Abra o link gerado e adicione o bot ao seu servidor do Discord.

3) CRIAR OS CANAIS E WEBHOOKS
- Crie os canais que quiser.
- Em cada um: Editar canal > Integrações > Webhooks > Novo webhook > Copiar URL.
- Abra o webhooks.json no Bloco de Notas e cole cada URL entre as aspas do nome:

  principal        = tempo total do servidor e status (preencha este)
  jogadores        = quem está online
  fazendas         = dinheiro das fazendas
  historico        = ganho ou perda e resumo do dia
  ranking          = ranking de tempo
  negativo         = fazendas no vermelho
  emprestimos      = empréstimos
  frota            = veículos e terrenos
  campos           = lista de campos
  perguntas        = onde fazer perguntas com ?
  ajuda            = lista do ?ajuda
  alerta_colheita  = aviso de campo pronto
  alerta_servidor  = aviso de servidor caiu ou voltou
  compras          = compras e vendas
  clima            = hora e clima do jogo
  contratos        = contratos disponíveis
  manutencao       = dano e diesel dos veículos
  animais          = comida e água dos animais
  silos            = produtos nos silos

- Deixe as aspas e as vírgulas como estão. O que ficar vazio vai para o canal principal.

4) PRIMEIRA VEZ
- Extraia a pasta e abra o Abrir_AgroVigia.bat.
- Na primeira vez ele baixa o que falta sozinho. Pode demorar alguns minutos.
- Responda na janela preta:
  Endereço da interface web: o do SEU servidor, terminando em ?lang=en
    (exemplo: http://IP:PORTA/index.html?lang=en)
  Usuário e senha do painel
  IP, porta, usuário e senha do FTP (estão no painel da hospedagem)
  Número do save: o slot que está ativo no servidor
  Token do bot: o do passo 2
- Deixe a janela e o navegador abertos. O computador precisa ficar ligado.

O QUE O BOT FAZ SOZINHO
- Se o servidor ficar uns 2 minutos desligado, o bot clica em Start.
  Feche o bot antes de desligar o servidor de propósito.

SE DER ERRO
- Errou algum dado do servidor: apague o config_fs25.json e abra de novo.
- Errou o token: apague o token_bot.txt e abra de novo.
- Bot não responde: abra o terminal na pasta e rode  python teste_bot.py
- "HTTP 401" ou "404": a URL daquele webhook está errada.

CUIDADO
- Depois de configurar, a pasta guarda senhas, token e webhooks.
  Não envie essa pasta já configurada para ninguém.
