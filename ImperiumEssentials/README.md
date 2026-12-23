<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumEssentials — economia, chat, teleportes, kits e painel da equipe

> Versão 1.3.0 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Autor: ImperiumHub

## O que faz

O ImperiumEssentials reúne num só plugin o que um servidor precisa no dia a dia: **dinheiro**, **chat com canais**, **teleportes** (casas, warps, /tpa, /back), **mensagens privadas e correio**, **kits**, **punições** e um **painel da equipe** dentro do jogo.

A economia é própria e segura: cada movimento é gravado em disco antes de acontecer, nada duplica nem some, e ela se registra como provedor do VaultUnlocked para que lojas e outros plugins usem o mesmo saldo. O jogador vê saldo, movimentos e ranking numa tela (`/dinheiro`).

O Chat do Reino tem canais Geral, Local (por distância), Comércio e Equipe, com nome colorido por rank/VIP, tag de clã, menções com som e proteção contra spam e caixa-alta. As mensagens dos jogadores nunca são interpretadas (sem cores, links ou placeholders injetados).

Ele convive com o EssentialsPlus: só assume um comando quando o EssentialsPlus o deixa livre (`disabledCommands`), e usa os mesmos nós de permissão `essentialsplus.*` para que nada fique mais aberto do que antes.

## Menu do Reino (1.3.0)

Um **menu único** para tudo do Essentials e dos outros mods: `/painel` (ou a tecla **F9**; `/ess` e `/essentials` quando o EssentialsPlus não está instalado). A tela inicial mostra o **cartão do jogador** (rank, saldo, tempo na sessão e o que outros mods acrescentarem), uma dica na primeira vez, **favoritos** (até 6, botão "Fixar") e **usados há pouco**, e as **categorias em cartões** com ícone, descrição e selos de aviso ("2 pedidos", "1 pronto", "3 novas"). Todas as telas usam o mesmo molde: caminho no topo (Início › Categoria › Tela), **Voltar** (um nível) e **Início**, busca por nome ou comando, páginas, e confirmação no rodapé antes de qualquer ação perigosa.

- **Telas novas:** Teleporte (casas: ir, apagar, definir aqui · warps · pedidos de tpa: aceitar/recusar · ir até alguém/chamar aqui · voltar ao último lugar), Kits (o que cada um dá, espera, "Pegar"), Carteira com "Pagar", Correio e mensagem privada, Meu perfil (status, apelido, bloquear pagamentos/pedidos) e, para a equipe, Punições (silenciar, banir por tempo, expulsar, desfazer, histórico), Ferramentas (espião, modo deus, voo, limpar chat, chamar todos, whois/seen), Warps da equipe e Status.
- **Os comandos continuam:** `/home casa1`, `/kit inicial`, `/tpa Nick`… seguem como atalho; sem argumento, `/home`, `/warp`, `/tpa`, `/mail` e `/kit` abrem a tela certa. A tela roda o **mesmo** código do comando: as permissões são idênticas (a tela nunca libera mais).
- **Aberto a outros mods:** API em Java (dependência opcional), perfis de compatibilidade em JSON (um por mod, dá para a comunidade mandar) e `menu-extras.json` (o dono cadastra um comando sem programar). Opção bloqueada por rank/nível aparece apagada com o motivo; opção de equipe fica invisível para quem não é da equipe. Contrato completo: `API-MENU.md`.
- **Dois idiomas:** português (padrão) e inglês completos; cada jogador vê no idioma do cliente dele.

## Recursos

- Economia em centavos, com razão diária (`.jsonl`), foto das contas a cada 30 s, recuperação após queda e trava de segurança se os arquivos estiverem corrompidos.
- Provedor `ImperiumEssentials` no VaultUnlocked; `/pagar` com confirmação acima de um valor, limite diário por nível e bloqueio de recebimento.
- Ranking `/money top`, tela `/dinheiro` com saldo, últimos movimentos e ranking.
- Chat com canais (`$msg` comércio, `#msg` equipe), formato configurável, menção com som e cor, limite de menções, anti-repetição, anti-caixa-alta, `/ignorar`, log diário do chat.
- Lista de jogadores numa tecla de segurar (F6 de fábrica, troca nas configurações de controle), `/lista` em tela e cor do nome na lista nativa (tecla P).
- Status ausente/ocupado/livre.
- Casas, warps (permissão por warp), `/back` (último teleporte ou morte), `/tpa` e `/tpahere` com espera parado e intervalo; mundos fechados e mundos "só portal".
- Mensagens privadas, resposta rápida, espião social, correio entre jogadores.
- Silenciar e banir por tempo, expulsar e histórico de punições (só admin pune a equipe).
- Kits no mesmo formato do EssentialsPlus (entrega tudo ou nada), kit do primeiro login, prévia de kit.
- **Editor de kits no jogo** (`/kitadm`, 1.2.0): criar e editar kits em tela — itens tirados do inventário, espera, rank mínimo, permissão, dinheiro e chaves — com registro em arquivo e no banco.
- Apelido (sempre com `~`), nome real, visto por último, `/whois`, `/near`, `/heal` com espera, `/god`, `/fly`, `/clearchat`, `/afk`.
- Vantagens por nível e VIP (`vantagens.json`): limite de `/pagar` por dia, espera do chat, cor da mensagem e do nome.
- Painel da equipe `/essadm` em tela (abas Economia, Chat, Jogadores, Vantagens).
- Placeholders `%imperiumessentials_saldo%`, `_saldo_formatado`, `_saldo_inteiro`, `_canal`, `_status`.

## Comandos

Os comandos de teleporte, conversa, kits e utilidades (marcados com *) só são registrados se o EssentialsPlus não estiver instalado ou se ele tiver o comando em `disabledCommands`. `/msg`, `/r`, `/mail`, `/mute` e `/unmute` andam juntos: ou os cinco são deste plugin ou nenhum. Os comandos de economia só existem se a economia estiver ligada (ver Configuração).

### Jogadores

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/money` (`/saldo`) | `/money` | Mostra seu saldo | livre | Chat |
| `/money top` | `/money top` | Ranking dos mais ricos | livre | Chat |
| `/dinheiro` (`/carteira`) | `/dinheiro` | Saldo, movimentos e ranking | livre | Tela |
| `/pagar` (`/pay`) | `/pagar <nick> <valor>` | Paga outro jogador | livre | Chat |
| `/pagar confirmar` | `/pagar confirmar` | Confirma um pagamento alto | livre | Chat |
| `/pagar bloquear` | `/pagar bloquear` | Liga/desliga receber pagamentos | livre | Chat |
| `/canal` | `/canal <geral\|local\|comercio\|equipe>` | Troca o canal fixo do chat | livre (equipe exige `imperiumessentials.chat.equipe`) | Chat |
| `/g`, `/l`, `/cm` | `/g <mensagem>` | Fala uma vez no Geral, Local ou Comércio | livre | Chat |
| `/eu` | `/eu <mensagem>` | Mensagem de ação no Geral | livre | Chat |
| `/ignorar` (`/ignore`¹) | `/ignorar <nick\|lista>` | Ignora/deixa de ignorar alguém ou mostra a lista | livre | Chat |
| `/chamarequipe` | `/chamarequipe <mensagem>` | Chama a equipe | livre | Chat |
| `/lista` (`/quem`; `/list`, `/online`, `/who`, `/playerlist`¹) | `/lista` | Lista de jogadores online | livre | Tela (no console: Chat) |
| `/status` | `/status <ausente\|ocupado\|livre>` | Define seu status na lista | livre | Chat |
| `/msg`* (`/tell`, `/w`, `/pm`, `/whisper`, `/mensagem`) | `/msg <nick> <mensagem>` | Mensagem privada | `essentialsplus.msg` | Chat |
| `/r`* (`/reply`, `/responder`) | `/r <mensagem>` | Responde à última mensagem | `essentialsplus.msg` | Chat |
| `/mail`* (`/correio`) | `/mail` · `/mail ler` · `/mail enviar <nick> <mensagem>` (`send`) · `/mail limpar` (`clear`) | Correio entre jogadores | `essentialsplus.mail` (enviar: `essentialsplus.mail.send`) | Chat |
| `/home`* (`/casa`) | `/home [nome]` | Vai para uma casa | `essentialsplus.home.self` | Chat |
| `/homes`* (`/casas`) | `/homes` | Lista suas casas | `essentialsplus.homes` | Chat |
| `/sethome`* (`/definircasa`) | `/sethome [nome]` | Marca uma casa | `essentialsplus.sethome` | Chat |
| `/delhome`* (`/apagarcasa`) | `/delhome <nome>` | Apaga uma casa | `essentialsplus.delhome` | Chat |
| `/warp`* | `/warp [nome]` | Lista ou vai para uma warp | `essentialsplus.warps` / `essentialsplus.warp.self` + permissão da warp | Chat |
| `/warps`* | `/warps` | Lista as warps | `essentialsplus.warps` | Chat |
| `/back`* (`/voltar`, `/return`) | `/back` | Volta ao último teleporte ou à morte | `essentialsplus.back.self` + `essentialsplus.back.self.<tipo>` | Chat |
| `/tpa`* (`/tpask`, `/teleportask`) | `/tpa <nick>` | Pede para ir até alguém | `essentialsplus.tpa` | Chat |
| `/tpahere`* (`/tpaqui`) | `/tpahere <nick>` | Pede para alguém vir até você | `essentialsplus.tpahere` | Chat |
| `/tpaaccept`* (`/tpaccept`, `/tpyes`, `/tpaceitar`) | `/tpaaccept [nick]` | Aceita um pedido | `essentialsplus.tpaaccept` | Chat |
| `/tpadeny`* (`/tpdeny`, `/tpno`, `/tprecusar`) | `/tpadeny [nick]` | Recusa um pedido | `essentialsplus.tpadeny` | Chat |
| `/tpatoggle`* (`/tpabloquear`) | `/tpatoggle` | Liga/desliga receber pedidos | `essentialsplus.tpa` | Chat |
| `/kit`* | `/kit <kit>` | Pega um kit | `essentialsplus.kit.<kit>` ou `imperiumessentials.kit.<kit>` | Chat |
| `/kitlist`* (`/kits`) | `/kitlist` | Lista os kits | livre | Chat |
| `/kitver`* (`/kitprevia`) | `/kitver <kit>` | Mostra o conteúdo de um kit seu | livre | Chat |
| `/nick`* (`/apelido`) | `/nick <apelido>` | Define apelido (sempre com `~`) | `essentialsplus.nick.self` ou `imperiumessentials.nick` | Chat |
| `/realname`* (`/nomereal`) | `/realname <apelido>` | Mostra o nome real | livre | Chat |
| `/seen`* (`/visto`) | `/seen <nick>` | Quando o jogador foi visto | livre | Chat |
| `/near`* (`/perto`, `/nearby`) | `/near` | Jogadores por perto | `essentialsplus.near` | Chat |
| `/heal`* (`/curar`) | `/heal` | Cura (com espera; não vale em combate) | `essentialsplus.heal.self` | Chat |
| `/afk`* (`/ausente`) | `/afk` | Marca como ausente | livre | Chat |

¹ Apelido só entra se o EssentialsPlus tiver liberado o comando dono dele.

### Administração

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/essadm` | `/essadm` | Painel da equipe (abas Economia, Chat, Jogadores, Vantagens) | `imperiumessentials.admin` | Tela (no console: Chat) |
| `/essadm status` | `/essadm status` | Resumo do plugin | `imperiumessentials.admin` | Chat |
| `/essadm jogadoresnomapa` | `/essadm jogadoresnomapa <ligar\|desligar\|status>` | Mostra ou esconde a posição dos outros jogadores no mapa e na bússola, para todos, na hora (também no painel, aba Jogadores) | `imperiumessentials.admin` | Chat |
| `/essadm recarregar` | `/essadm recarregar` | Relê config, vantagens e idiomas | `imperiumessentials.admin` | Chat |
| `/essadm teste` | `/essadm teste <args>` | Contas de teste (só com `permitirTestes = true`) | `imperiumessentials.admin` | Chat |
| `/money ver` | `/money ver <nick>` | Saldo de outro jogador | `imperiumessentials.eco.ver` | Chat |
| `/money add` / `remove` / `set` | `/money add <nick> <valor>` | Mexe no saldo | `imperiumessentials.eco.admin` | Chat |
| `/money razao` | `/money razao <nick\|*> [dia]` | Movimentos do dia (padrão hoje) | `imperiumessentials.eco.admin` | Chat |
| `/eq` (`/adminchat`, `/a`¹) | `/eq <mensagem>` | Fala no canal Equipe | `imperiumessentials.chat.equipe` | Chat |
| `/anunciar` (`/broadcast`, `/bc`, `/alert`¹) | `/anunciar <mensagem>` | Anúncio para todos | `imperiumessentials.chat.anunciar` | Chat |
| `/socialspy`* (`/espiao`, `/sspy`) | `/socialspy` | Vê mensagens privadas | `imperiumessentials.espiao` | Chat |
| `/mute`* (`/silenciar`, `/silence`) | `/mute <nick> <tempo> [motivo]` | Silencia | `imperiumessentials.silenciar` | Chat |
| `/unmute`* (`/dessilenciar`) | `/unmute <nick>` | Tira o silêncio | `imperiumessentials.silenciar` | Chat |
| `/tempban`* (`/banirtempo`) | `/tempban <nick> <tempo> <motivo>` | Banimento por tempo | `imperiumessentials.punir` | Chat |
| `/untempban`* (`/desbanir`) | `/untempban <nick>` | Tira o banimento | `imperiumessentials.punir` | Chat |
| `/expulsar`* | `/expulsar <nick> <motivo>` | Expulsa do servidor | `imperiumessentials.punir` | Chat |
| `/historico`* (`/punicoes`) | `/historico <nick>` | Histórico de punições | `imperiumessentials.punir` | Chat |
| `/setwarp`* (`/definirwarp`) | `/setwarp <nome>` | Cria warp | `imperiumessentials.warp.admin` | Chat |
| `/delwarp`* (`/apagarwarp`) | `/delwarp <nome>` | Apaga warp | `imperiumessentials.warp.admin` | Chat |
| `/tpahereall`* | `/tpahereall` | Pede a todos que venham até você | `imperiumessentials.tpa.todos` | Chat |
| `/kit`* (outro jogador) | `/kit <kit> <nick>` | Entrega kit a outro, sem espera | `imperiumessentials.admin` | Chat |
| `/kitadm` (`/editorkits`, `/kitsadm`) | `/kitadm` ou `/kitadm <ação> <kit> [valor]` | Editor de kits (tela; pelo console, as mesmas ações) | `imperiumessentials.kits.admin` | Tela |
| `/whois`* | `/whois <nick>` | Dados do jogador | `imperiumessentials.admin` (saldo só com `.eco.ver`) | Chat |
| `/god`* (`/deus`, `/godmode`) | `/god` | Invulnerável | `imperiumessentials.admin` | Chat |
| `/fly`* (`/voar`) | `/fly` | Voo | `imperiumessentials.admin` | Chat |
| `/clearchat`* (`/limparchat`, `/cc`) | `/clearchat` | Limpa o chat (menos para a equipe) | `imperiumessentials.admin` | Chat |

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumessentials.admin` | Administradores | Painel, `/god`, `/fly`, `/clearchat`, `/whois`, kit para outro, sem espera de teleporte/cura, ignora limites e todos os nós `essentialsplus.*` |
| `imperiumessentials.mapa.vertodos` | Equipe | Vê todos os jogadores no mapa e na bússola mesmo com a opção desligada |
| `imperiumessentials.eco.admin` | Administradores | `/money add/remove/set/razao` |
| `imperiumessentials.eco.ver` | Equipe | `/money ver` e saldo no `/whois` |
| `imperiumessentials.chat.equipe` | Equipe | Canal Equipe (`/eq`, `#msg`) e ver invisíveis na lista |
| `imperiumessentials.chat.anunciar` | Equipe | `/anunciar` |
| `imperiumessentials.espiao` | Moderação | `/socialspy` e ver invisíveis no `/msg` |
| `imperiumessentials.silenciar` | Moderação | `/mute`, `/unmute` |
| `imperiumessentials.punir` | Moderação | `/tempban`, `/untempban`, `/expulsar`, `/historico` |
| `imperiumessentials.warp.admin` | Administradores | `/setwarp`, `/delwarp` |
| `imperiumessentials.warp.usar.<nome>` / `imperiumessentials.warp.usar.*` | Jogadores | Usar a warp (se `warpsAbertos = false`) |
| `imperiumessentials.tpa.todos` | Equipe | `/tpahereall` |
| `imperiumessentials.kit.<kit>` | Jogadores | Pegar o kit |
| `imperiumessentials.kits.admin` | Administradores | Editor de kits `/kitadm` (cada clique da tela confere de novo) |
| `imperiumessentials.rank.<id>` | Por rank | Kits com rank mínimo (o grupo de cada rank recebe o seu; os de cima herdam) |
| `imperiumessentials.nick` | Jogadores/VIP | `/nick` |
| `imperiumessentials.fora` | Equipe | Fica fora do `/money top` |
| `imperiumessentials.vip` | VIP | Vantagens do VIP (`vantagens.json`) |
| `imperiumessentials.nivel.<nível>` | Por rank | Vantagens do nível (`plebeu`, `militar`, `baixanobreza`, `clero`, `medianobreza`, `altanobreza`, `soberano`, `prestigio`) |
| `essentialsplus.msg`, `.mail`, `.mail.send`, `.home.self`, `.homes`, `.sethome`, `.delhome`, `.warps`, `.warp.self`, `.warp.<nome>`, `.back.self`, `.back.self.<tipo>` (`home`, `warp`, `tpa`, `teleport`, `death`), `.tpa`, `.tpahere`, `.tpaaccept`, `.tpadeny`, `.kit.<kit>`, `.nick.self`, `.near`, `.heal.self`, `.sethome.limit.<N>`, `.sethome.limit.infinite` | Jogadores | Mesmos nós do EssentialsPlus, aceitos para compatibilidade |

## Configuração

> **Pela tela (desde a 1.4.4, com ImperiumCore 1.4.0):** Menu do Reino › Equipe › **Configurações** (ou `/imperiumconfig`) mostra e edita config.json e vantagens.json sem abrir pasta — modo completo: cada valor é conferido pela própria classe de config do plugin (faixa), gravado com `.bak`, o plugin recarrega sozinho e a mudança vai para a auditoria. Senhas/conexão do banco nunca aparecem. Permissão: `imperiumcore.config.editar` (todos) ou `imperiumcore.config.editar.imperiumessentials`.

Pasta: `mods/ImperiumHub_ImperiumEssentials/`. Recarregar: `/essadm recarregar`.

**config.json — geral**

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma das mensagens |
| `fusoHorario` | `America/Sao_Paulo` | Fuso para dias da razão e datas |
| `prefixo` | `&6[Reino] &r` | Prefixo das mensagens |
| `permitirTestes` | `false` | Libera `/essadm teste` (só laboratório) |
| `banco` | vazio | Conexão MariaDB do espelho (formato do ImperiumCore) |
| `usarBancoDaPonte` | `true` | Banco vazio = usa o banco do ImperiumPonte |
| `curaMinutos` | `20` | Espera do `/heal` |
| `kitPrimeiroLogin` | `inicial` | Kit entregue uma vez no primeiro login |
| `mapa.mostrarJogadores` | `false` | Mostrar a posição dos outros jogadores no mapa e na bússola (o ADM muda no jogo; fica gravado) |
| `gruposEquipe` | `dono, admin, moderador, staff` | Grupos tratados como equipe na lista e no nome |

**economia**

| Chave | Padrão | O que faz |
|---|---|---|
| `economia.ligada` | `true` | Liga a economia (só ativa se o EssentialsPlus estiver com a economia desligada) |
| `economia.nomeMoeda` / `nomeMoedaPlural` | `Real` / `Reais` | Nome da moeda |
| `economia.simbolo` | `R$` | Símbolo |
| `economia.saldoInicial` | `0.0` | Saldo dado uma vez no primeiro login (padrão: todo mundo começa do zero; de 0 a 1 bilhão) |
| `economia.minimoPagar` | `1.0` | Menor valor do `/pagar` |
| `economia.confirmarAcima` | `10000.0` | Acima disso o `/pagar` pede confirmação (30 s) |
| `economia.segundosEntrePagamentos` | `3` | Espera entre dois `/pagar` |
| `economia.segundosFoto` | `30` | Intervalo da foto das contas |
| `economia.espelho` | `true` | Espelha contas e movimentos no MariaDB |
| `economia.segundosEspelho` | `10` | Intervalo do espelho |
| `economia.tamanhoTop` | `10` | Tamanho do `/money top` |
| `economia.ultimosPorConta` | `30` | Movimentos guardados por conta para a tela |

**chat**

| Chave | Padrão | O que faz |
|---|---|---|
| `chat.ligado` | `true` | Liga o Chat do Reino |
| `chat.formato` | `{canal}{cla}{vip}{titulo} &f{nick}&7: ` | Formato da linha (aceita PlaceholderAPI) |
| `chat.raioLocal` | `100` | Raio do canal Local |
| `chat.maxCaracteres` | `256` | Tamanho máximo |
| `chat.segundosRepeticao` | `30` | Janela anti-repetição |
| `chat.maxMaiusculas` | `0.7` | Fração máxima de maiúsculas |
| `chat.maxMencoes` | `3` | Menções por mensagem |
| `chat.somMencao` | `SFX_Sleep_Notification` | Som da menção |
| `chat.corMencao` | `#FFD84A` | Cor da menção |
| `chat.registrar` | `true` | Log diário em `logs/chat-AAAA-MM-DD.log` |
| `chat.canais.geral` / `local` / `comercio` / `equipe` | `""` / `&a[L] ` / `&e[$] ` / `&d[Equipe] ` | Tag de cada canal |
| `chat.canais.corComercio` / `corEquipe` / `corLocal` | `#FFE9A6` / `#F5B8FF` / `#C8F5C8` | Cor das mensagens |

**lista, discord, teleporte, correio**

| Chave | Padrão | O que faz |
|---|---|---|
| `lista.ligada` | `true` | Liga a lista na tecla |
| `lista.acaoTecla` | `ImperiumEssentials_Lista` | Ação de entrada usada |
| `lista.corNaListaNativa` | `true` | Cor do nome na lista nativa (P) |
| `lista.maxLinhasHud` | `24` | Linhas da lista na tela |
| `discord.nomeCompleto` | `false` | Reservado (o espelho do chat no Discord é feito por outro plugin) |
| `teleporte.esperaSegundos` | `3` | Tempo parado antes de teleportar (equipe: 0) |
| `teleporte.intervaloSegundos` | `10` | Intervalo entre teleportes |
| `teleporte.tpaSegundos` | `60` | Validade do pedido de `/tpa` |
| `teleporte.casasPadrao` | `1` | Casas de quem não tem `essentialsplus.sethome.limit.<N>` |
| `teleporte.voltarNaMorte` | `true` | `/back` leva ao lugar da morte |
| `teleporte.warpsAbertos` | `false` | Warps abertas a todos |
| `teleporte.mundosSoPortal` | `reino` | Mundos de onde só se sai por portal |
| `teleporte.mundosFechados` | `instance, tempo, masmorra, espacos` | Começo do nome de mundos sem teleporte |
| `correio.maxPorJogador` | `50` | Cartas guardadas por jogador |
| `correio.segundosEntreCartas` | `60` | Espera entre cartas |

**vantagens.json**: nível `padrao` + lista `niveis[]` (cada um com `id`, `nome`, `permissao`, `pagarPorDia`, `esperaChat`, `corMensagem`, `corNome`), bloco `vip` (`permissao` = `imperiumessentials.vip`, `bonusPagar` 0.5, `esperaChat` 1.0, `corMensagem`, `corNome`) e bloco `equipe` (`permissao` = `imperiumessentials.admin`). Vale o melhor valor entre os níveis do jogador; o VIP soma por cima.

**Kits:** arquivos `kits/*.json` (mesmo formato do EssentialsPlus, mais os campos do editor: `titulo`, `rank`, `permissao`, `imperiumOrigem`). **Dados:** `dados/contas.json`, `dados/razao/*.jsonl`, `dados/casas.json`, `warps.json`, `voltar.json`, `correio.json`, `silenciados.json`, `kits-uso.json`, `apelidos.json`, `ignorados.json`. Textos: `idiomas/` (pt-BR e en-US).

**Editor de kits (`/kitadm`, desde a 1.2.0):** sem argumento abre a tela (abas Kits · Editar · Novo kit · Registro); com argumento faz o mesmo pelo console: `/kitadm lista|ver|criar|item|limpar|espera|rank|permissao|titulo|dinheiro|chave|apagar <kit> [valor]`.
- **Itens:** "Pegar do inventário" copia barra, mochila e bolsa de quem edita (nada sai do inventário); o kit entrega itens **novos** (sem desgaste nem encantamento de quem montou). Até 36 itens; quantidade até a pilha do item; o id é conferido no jogo.
- **Espera:** sem espera, 1 h, 1 dia, 7 dias, uma vez só, ou texto (`30m`, `12h`, `3d`, `1w`; de 1 min a 365 dias). Kit novo nasce com 1 dia e **só para a equipe** até ganhar rank ou permissão.
- **Acesso:** os nós de sempre (`essentialsplus.kit.<kit>` / `imperiumessentials.kit.<kit>`) **ou** rank mínimo (nó `imperiumessentials.rank.<id>`, que o grupo de cada rank recebe) **ou** uma permissão extra.
- **Dinheiro e chaves:** até 1 milhão e 10 chaves de cada caixa por entrega (viram `money add` / `lootbox givekey` no kit).
- **Apagar** pede confirmação (console: `/kitadm apagar <kit> confirmar`); o arquivo vai para `kits/apagados/` e quem já pegou continua com a espera. Kit vazio não é entregue.
- **Registro:** `logs/kits-AAAA-MM-DD.log` + espelho opcional no MariaDB (`sql/essentials-kits.sql`: `ess_kit`, `ess_kit_uso`, `ess_kit_log`). Banco fora = a fila espera (até 20 mil); reenviar não duplica. Kit editado no jogo é marcado `"imperiumOrigem": "jogo"` para ferramentas externas não sobrescreverem.

## Dependências

- **Obrigatórias:** `ImperiumHub:ImperiumCore` 1.3.1 ou mais novo.
- **Opcionais:**
  - `TheNewEconomy:VaultUnlocked` — registra a economia para outros plugins.
  - `fof1092:EssentialsPlus` — convivência: só assume os comandos que ele libera; importa horários de uso de kits.
  - `LuckPerms:LuckPerms` — grupos e permissões.
  - `HelpChat:PlaceholderAPI` — placeholders no formato do chat e expansão `%imperiumessentials_…%`.
  - `ImperiumHub:ImperiumPortal` — não é declarado no manifesto (evita dependência circular: os outros mods declaram o Essentials, nunca o contrário); quando está instalado, bloqueia teleporte e cura durante combate PvP.
  - `ImperiumHub:ImperiumVip` — não é declarado (evita dependência circular: os outros mods é que declaram o Essentials); as vantagens VIP vêm do nó `imperiumessentials.vip`.
- **Banco de dados:** JSON em arquivo (fonte da verdade) + espelho opcional em MariaDB (tabelas `ess_conta`, `ess_movimento`; kits: `ess_kit`, `ess_kit_uso`, `ess_kit_log`).
- **Outros plugins Imperium:** ImperiumCore (obrigatório); ImperiumPonte (banco do espelho, opcional).

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), testado na 0.8.3 · Java 25.
- `ImperiumHub:ImperiumCore` (biblioteca comum).

**Integra com (opcional — funciona sem)**
- **VaultUnlocked** — a economia vira a de todo o servidor (lojas e outros mods usam o mesmo saldo).
- **LuckPerms** — grupos, ranks e as vantagens por rank/VIP; **PlaceholderAPI** — placeholders no chat e expansão `%imperiumessentials_…%`.
- **EssentialsPlus** — convivência: só assume os comandos que ele libera.
- **Nossos mods (ImperiumHub)** — cada um aparece no Menu do Reino na categoria certa quando instalado: Banco, Armazém, Espaço, Terreno, Rankup, Missões, Tempo, Reino, Mercador, Relíquias, Frascos, História, Competição, Aventura, Clãs, Invasão, Portal (também bloqueia teleporte em combate), Túmulo, Geradores, Forja, Sorte, Tesouros, Votos, Vip, Guarda, Discord.
- **Mods de terceiros com perfil pronto no menu** (detectados pelo comando; sem o mod, a opção não aparece):

| Mod | O que aparece no menu |
|---|---|
| MMOSkillTree (Ziggfreed) | Personagem: árvore de habilidades, níveis, habilidades ativas, classe, maestria, bônus de XP, recordes · Aventura: missões, conquistas |
| ZiggfreedCommon | Aventura: diário de aventura, almanaque de eventos · Social: grupo |
| RPGLeveling (Zuxaw) | Personagem: classes, nível, pontos e atributos |
| SimpleClaims (Buuz135) · WorldProtect | Terrenos: proteção de chunks · terreno automático |
| Votifier (JHS) | Kits e recompensas: votar, resgatar votos, ranking |
| BetterShopAuction · Better Crates/LootBox | Dinheiro: leilão · Kits: chaves de caixa |
| BetterMap · SimpleEnchantments | Teleporte: pontos no mapa · Aventura: encantamentos |
| AdminUI · BetterModlist (Buuz135) | Equipe: painéis de administração · Outros: lista de mods |

**Recomendados:** LuckPerms + VaultUnlocked + PlaceholderAPI (base de qualquer servidor), ImperiumVip (Passe VIP no menu e no cartão do jogador), ImperiumGuarda (painel da Guarda na categoria Equipe) e um mod de evolução do personagem (MMOSkillTree ou RPGLeveling) para preencher a categoria Personagem.

## Instalação

1. Pare o servidor.
2. Copie `ImperiumCore` e `ImperiumEssentials-1.3.0.jar` para `mods/`.
3. Instale VaultUnlocked, LuckPerms e PlaceholderAPI (recomendados).
4. Se usar o EssentialsPlus: desligue a economia dele (`economy.enabled = false`) e coloque em `disabledCommands` os comandos que este plugin deve assumir.
5. Suba o servidor e ajuste `config.json` e `vantagens.json`.
6. Dê os nós `essentialsplus.*` aos jogadores e os nós `imperiumessentials.*` à equipe; use `/essadm recarregar`.

## Perguntas frequentes

**Como abro o menu?** `/painel` ou a tecla F9 (muda em Configurações → Controles). Os comandos de chat continuam valendo.

**Como ponho o meu mod no menu?** Sem código: um JSON em `mods/ImperiumHub_ImperiumEssentials/compat/` ou uma linha no `menu-extras.json`. Com código: a API `MenuReino` (dependência opcional). Veja `API-MENU.md`.

**A economia não ligou. Por quê?** Ela só liga se `economia.ligada = true` e se o EssentialsPlus (quando instalado) estiver com a economia desligada — duas economias ao mesmo tempo não são permitidas. O motivo aparece no log e em `/essadm status`.

**O servidor caiu no meio de um pagamento. Perdi dinheiro?** Não. O movimento é gravado na razão antes de mudar o saldo; no boot a foto é completada com a razão. Se os arquivos estiverem ilegíveis, a economia fica travada até a equipe consertar.

**Meus jogadores não conseguem usar /home.** Eles precisam do nó `essentialsplus.home.self` (os mesmos nós do EssentialsPlus).

**Um comando continua sendo do EssentialsPlus.** O plugin só assume um nome que o EssentialsPlus colocou em `disabledCommands`. O log lista os comandos assumidos e os pulados.

**Como mudo a tecla da lista?** Nas configurações de controle do jogo; o padrão é F6.

## Como traduzir

Os textos ficam em `Server/Languages/<idioma>/imperiumessentials.lang` dentro do jar (pt-BR padrão, en-US completo). Cada jogador
vê no idioma do jogo dele, escolhido pelo ImperiumCore: pt* → pt-BR, en* → en-US, outro código com arquivo da comunidade → ele,
senão o `idioma` do config.json. **Traduzir para um idioma novo (sem recompilar):**
1. `/imperiumcore idioma exportar ImperiumEssentials` → grava `mods/ImperiumHub_ImperiumEssentials/idiomas/_modelo.lang` (todas as chaves).
2. Copie para `idiomas/<codigo>.lang` (ex.: `es-ES.lang`) e traduza depois do `=`, mantendo `{{marcadores}}`, os códigos `&` e `\n`.
3. `/imperiumcore idioma conferir ImperiumEssentials es-ES` → chaves faltando/sobrando e marcadores diferentes.
4. Reinicie o servidor. Chave que faltar cai no padrão. Limite: as descrições do `/help` vêm do jar (só pt-BR e en-US).

## Logs e auditoria

Desde a 1.4.0 o plugin está ligado à **auditoria central do ImperiumCore** (`/auditoria`): cada teleporte (casa, warp, /back,
tpa: pedido, aceite e recusa) com origem e destino; casas e warps definidas, movidas e apagadas (com a posição antiga); **todo
movimento de dinheiro** (pagar, admin add/remove/set, painel, VaultUnlocked de outros plugins, saldo inicial) com saldo antes e
depois; kits entregues (quem pediu, quem recebeu, itens); edição de kits; punições (mute, tempban, expulsar e o desfazer, com quem
aplicou); god/fly/cura/apelido; ações do menu. Mensagem privada e carta: só de quem, para quem e o **tamanho** (nunca o texto).

**Nada entregue em dobro (operação única):** kit, `/pagar`, `money add/remove/set` e o ajuste do painel são reservados no
registro (gravado em disco e no banco) ANTES de entregar e concluídos depois. Clique duplo, dois admins ao mesmo tempo ou
servidor caindo no meio nunca entregam duas vezes: o mesmo pedido de admin em menos de 30 s (ou o mesmo pagamento em menos de
15 s) responde "pedido repetido". Na partida, o que ficou pendente numa queda é conferido na razão (dinheiro) ou no uso gravado
(kit) e concluído ou desfeito — nunca repetido; o resto fica em `/auditoria › Operações` para a equipe decidir.

**Para outros plugins (prêmios):** `money add <nick> <valor> op=<ref>` — o mesmo `ref` (até 40 caracteres `[A-Za-z0-9_.:@-]`) nunca credita duas vezes; sem `op=`, pelo console, cada chamada é nova; pela equipe no chat/painel, o mesmo pedido em menos de 30 s é repetido. O futuro do comando completa com erro quando nada foi creditado (o prêmio deve ficar pendente e ser tentado de novo com o mesmo `op=`).

Se o futuro terminar com `CreditoIncertoException` (mensagem `money: INCERTO…`), o crédito pode ter acontecido: trate como pendente e repita só com o mesmo `op=`.

**Modo seguro:** se o registro de auditoria parar de gravar, ficam bloqueados dinheiro de admin e kit dado pela equipe (o
jogador e a equipe online são avisados). A fiscalização não para: punição pelo console sempre vale; punição pela equipe só é
recusada se o diário estiver parado.

**Log técnico:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumEssentials/AAAA-MM-DD.jsonl` (nível, evento, id de correlação =
operação, causa). **Painel da equipe (`/essadm`) › aba Saúde:** estado do registro, banco, operações pendentes e os últimos
avisos/erros (detalhes só com `imperiumcore.auditoria`). A razão da economia (`dados/razao/*.jsonl`) e o log de kits continuam.

## Histórico de versões

- **1.4.3** — opção para esconder a posição dos outros jogadores no mapa e na bússola (padrão: escondido; equipe com `imperiumessentials.mapa.vertodos` vê todos). O ADM liga/desliga por `/essadm jogadoresnomapa` ou no painel, vale na hora, fica gravada e vai para a auditoria. Funciona também com o radar do BetterMap. Jogador perto continua visível no mundo. VaultUnlocked: toda falha agora começa com um código estável (`RECUSADO:<motivo>` = nada movido; `INCERTO:` = pode ter movido, não repita), inclusive no saque.
- **1.4.2** — contrato do `/money` com falha fechada: só `CreditoRecusadoException` (`money: RECUSADO…`) é "nada creditado"; qualquer outra exceção é incerta (pendente, repetir só com o mesmo `op=`); `op=` repetido com operação pendente termina incerto.
- **1.4.1** — revisão adversarial: falha de gravação da razão vira INCERTO (pendente, nunca desfeita), só desfaz com prova, retomada pelo seq da razão, kit só entrega com o uso gravado, VaultUnlocked respeita o modo seguro.
- **1.4.0** — ligado à auditoria central do ImperiumCore 1.3.1 (teleportes, casas, warps, dinheiro com saldo antes/depois, kits, punições, ações de ADM), operação única em kit/pagar/dinheiro de admin, modo seguro, idiomas da comunidade (es-ES, fr-FR… sem recompilar), log técnico com correlação e aba Saúde no painel da equipe.
- **1.3.0** — Menu do Reino (`/painel`, F9): menu unificado aberto a outros mods (API, perfis de compatibilidade, menu-extras.json), telas de teleporte, kits, carteira com pagar, correio, perfil, punições, ferramentas e status da equipe; dois idiomas; autocompletar de nick/kit/casa/warp; revisão de segurança.
- **1.2.0** — editor de kits no jogo (`/kitadm`).
- **1.1.x / 1.0.0** — economia, Chat do Reino, lista na tecla, painel da equipe.

## Licença

A definir (Todos os direitos reservados até a definição).
