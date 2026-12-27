![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumEssentials-1.9.1)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumessentials)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumEssentials — economia, chat, teleportes, kits, Menu do Reino e painel da equipe

> Versão 1.9.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O ImperiumEssentials reúne num só plugin o que um servidor usa todo dia: **dinheiro**, **chat com canais**, **teleportes** (casas,
warps, `/tpa`, `/back`), **mensagens privadas e correio**, **kits** (com editor dentro do jogo), **punições**, a **lista de
jogadores** numa tecla e um **painel da equipe**.

Tudo fica num menu único, o **Menu do Reino** (`/painel` ou tecla **F9**). Ele também é aberto aos outros mods: os plugins
ImperiumHub e vários mods conhecidos aparecem nele sozinhos, e qualquer dono de servidor pode cadastrar comandos sem programar.

A economia é própria e segura: cada movimento é gravado em disco antes de acontecer, nada duplica nem some, e com o VaultUnlocked
instalado ela vira a economia de todo o servidor (lojas e outros mods usam o mesmo saldo). Sem o VaultUnlocked ela funciona do mesmo
jeito, só pelos comandos e telas do plugin.

Ele convive com o **EssentialsPlus**: só assume um comando que o EssentialsPlus deixou livre (`disabledCommands`) e aceita os mesmos
nós `essentialsplus.*`, então nada fica mais aberto do que antes.

## Recursos
- **Menu do Reino:** cartão do jogador (rank, saldo, tempo na sessão e o que outros mods acrescentarem), favoritos (até 6), usados
  há pouco, categorias em cartões com selos de aviso ("2 pedidos", "1 pronto"), busca por nome ou comando.
- **Aberto a outros mods:** API Java (`br.com.imperiumhub.essentials.api.MenuReino`, dependência opcional), perfis de compatibilidade
  em JSON (pasta `compat/`) e `menu-extras.json` (cadastrar um comando sem código). Opção bloqueada aparece apagada com o motivo;
  opção de equipe fica invisível para quem não é da equipe.
- **Economia** em centavos, com razão diária, foto das contas a cada 30 s, recuperação depois de queda e trava se os arquivos
  estiverem ilegíveis. `/pagar` com confirmação acima de um valor, limite diário por nível e bloqueio de recebimento. Ranking.
- **Chat do Reino:** canais Geral, Local (por distância), Comércio (`$msg`) e Equipe (`#msg`), nome colorido por rank/VIP, tag de clã,
  menção com som e cor, anti-repetição, anti-caixa-alta, `/ignorar` e log diário. A mensagem do jogador nunca é interpretada (sem
  cores, links ou placeholders injetados).
- **Lista de jogadores** numa tecla de segurar (F6 de fábrica), `/lista` em tela, status ausente/ocupado/livre e cor do nome na lista
  nativa (tecla P).
- **Jogadores no mapa:** opção para esconder (padrão) ou mostrar a posição dos outros jogadores no mapa e na bússola; a equipe com
  permissão sempre vê todos. Muda na hora pelo comando ou pelo painel. Funciona também com o radar do BetterMap.
- **Teleportes:** casas, warps (permissão por warp), `/back` (último teleporte ou morte), `/tpa` e `/tpahere` com espera parado e
  intervalo; mundos fechados e mundos "só portal".
- Mensagens privadas, resposta rápida, espião social e correio entre jogadores.
- Silenciar, banir por tempo, expulsar e histórico de punições (só administrador pune a equipe).
- **Kits** no mesmo formato do EssentialsPlus (entrega tudo ou nada), kit do primeiro login e prévia; **editor de kits no jogo**
  (`/kitadm`): itens tirados do inventário, espera, rank mínimo, permissão, dinheiro e chaves de caixa.
- Apelido (sempre com `~`), nome real, visto por último, `/whois`, `/near`, `/heal` com espera, `/god`, `/fly`, `/clearchat`, `/afk`.
- **Vantagens por nível e VIP** (`vantagens.json`): limite do `/pagar` por dia, espera do chat, cor da mensagem e do nome.
- Placeholders do PlaceholderAPI: `%imperiumessentials_saldo%`, `_saldo_formatado`, `_saldo_inteiro`, `_canal`, `_status`.
- Português (padrão) e inglês completos; cada jogador vê no idioma do jogo dele.
- Todas as opções do `config.json` e do `vantagens.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
Entrada: `/painel` (apelido `/essmenu`; `/ess` e `/essentials` só sem o EssentialsPlus) ou a tecla **F9** (troca em Configurações ›
Controles). Categorias do **Menu do Reino**: Teleporte · Kits e recompensas · Dinheiro e comércio · Terrenos e casas · Aventura e
eventos · Personagem e evolução · Correio e mensagens · Jogadores · Meu perfil · Outros mods · Equipe. Categoria sem nenhuma opção
visível some; Equipe só aparece para quem tem alguma permissão de equipe.

Telas do próprio Essentials:
- **Teleporte › Teleporte** (`/home`, `/warp` ou `/tpa` sem argumento): casas (ir, apagar, definir aqui), warps, pedidos de tpa
  (aceitar/recusar), ir até alguém ou chamar aqui, voltar ao último lugar.
- **Kits e recompensas › Kits** (`/kit` sem argumento): o que cada kit dá, espera e botão Pegar.
- **Dinheiro e comércio › Carteira** (`/dinheiro`): saldo, últimos movimentos, ranking e Pagar.
- **Correio e mensagens › Correio** (`/mail` sem argumento) e **Mensagem privada**.
- **Jogadores › Quem está online** (`/lista`).
- **Meu perfil:** status, apelido, bloquear pagamentos e pedidos de teleporte.
- **Equipe › Painel** (`/essadm`): abas Economia, Chat, Jogadores (inclui a opção dos jogadores no mapa), Vantagens e Saúde.
- **Equipe › Punições** (silenciar, banir por tempo, expulsar, desfazer, histórico), **Ferramentas** (espião, modo deus, voo, limpar
  chat, chamar todos, whois/visto), **Editor de kits** (`/kitadm`: abas Kits · Editar · Novo kit · Registro), **Warps** (criar/apagar)
  e **Status** (com recarregar).

Todas as telas seguem o mesmo molde: caminho no topo (Início › Categoria › Tela), abas, **Voltar**, **Início**, páginas e confirmação
no rodapé antes de qualquer ação perigosa. A tela roda o **mesmo** código do comando: as permissões são idênticas e cada clique confere
de novo. Comando que ficou com o EssentialsPlus some da tela.

## Comandos
Os comandos marcados com * só são registrados se o EssentialsPlus não estiver instalado ou se ele tiver o comando em
`disabledCommands`. `/msg`, `/r`, `/mail`, `/mute` e `/unmute` andam juntos: ou os cinco são deste plugin ou nenhum. Os comandos de
economia só existem com a economia ligada (veja Configuração). Os nós `essentialsplus.*` também são liberados por
`imperiumessentials.admin`.

### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /painel (`/essmenu`; `/ess`, `/essentials` sem o EssentialsPlus) | `/painel` | Abre o Menu do Reino (também na tecla F9) | livre | Tela |
| /money (`/saldo`) | `/money` | Mostra seu saldo | livre | Chat |
| /money top | `/money top` | Ranking dos mais ricos | livre | Chat |
| /dinheiro (`/carteira`) | `/dinheiro` | Carteira: saldo, movimentos, ranking e pagar | livre | Tela |
| /pagar (`/pay`) | `/pagar <nick> <valor>` | Paga outro jogador | livre | Chat |
| /pagar confirmar | `/pagar confirmar` | Confirma um pagamento alto | livre | Chat |
| /pagar bloquear | `/pagar bloquear` | Liga/desliga receber pagamentos | livre | Chat |
| /canal | `/canal <geral\|local\|comercio\|equipe>` | Troca o canal fixo do chat | livre (equipe: `imperiumessentials.chat.equipe`) | Chat |
| /g, /l, /cm | `/g <mensagem>` | Fala uma vez no Geral, Local ou Comércio | livre | Chat |
| /eu | `/eu <mensagem>` | Mensagem de ação no Geral | livre | Chat |
| /ignorar (`/ignore`¹) | `/ignorar <nick\|lista>` | Ignora/deixa de ignorar alguém ou mostra a lista (precisa do LuckPerms) | livre | Chat |
| /chamarequipe | `/chamarequipe <mensagem>` | Chama a equipe | livre | Chat |
| /lista (`/quem`; `/list`, `/online`, `/who`, `/playerlist`¹) | `/lista` | Jogadores online | livre | Tela (no console: Chat) |
| /status | `/status <ausente\|ocupado\|livre>` | Seu status na lista | livre | Chat |
| /msg* (`/tell`, `/w`, `/pm`, `/whisper`, `/mensagem`) | `/msg <nick> <mensagem>` | Mensagem privada | `essentialsplus.msg` | Chat |
| /r* (`/reply`, `/responder`) | `/r <mensagem>` | Responde à última mensagem | `essentialsplus.msg` | Chat |
| /mail* (`/correio`) | `/mail` · `/mail ler` · `/mail enviar <nick> <mensagem>` (`send`) · `/mail limpar` (`clear`) | Correio entre jogadores; sem argumento abre a tela | `essentialsplus.mail` (enviar: `essentialsplus.mail.send`) | Tela ou Chat |
| /home* (`/casa`) | `/home [nome]` | Vai para uma casa; sem nome abre a tela | `essentialsplus.home.self` | Tela ou Chat |
| /homes* (`/casas`) | `/homes` | Lista suas casas | `essentialsplus.homes` | Chat |
| /sethome* (`/definircasa`) | `/sethome [nome]` | Marca uma casa | `essentialsplus.sethome` | Chat |
| /delhome* (`/apagarcasa`) | `/delhome <nome>` | Apaga uma casa | `essentialsplus.delhome` | Chat |
| /warp* | `/warp [nome]` | Vai para uma warp; sem nome abre a tela | `essentialsplus.warp.self` + acesso à warp | Tela ou Chat |
| /warps* | `/warps` | Lista as warps | `essentialsplus.warps` | Chat |
| /back* (`/voltar`, `/return`) | `/back` | Volta ao último teleporte ou à morte | `essentialsplus.back.self` + `essentialsplus.back.self.<tipo>` | Chat |
| /tpa* (`/tpask`, `/teleportask`) | `/tpa [nick]` | Pede para ir até alguém; sem nick abre a tela | `essentialsplus.tpa` | Tela ou Chat |
| /tpahere* (`/tpaqui`) | `/tpahere <nick>` | Pede para alguém vir até você | `essentialsplus.tpahere` | Chat |
| /tpaaccept* (`/tpaccept`, `/tpyes`, `/tpaceitar`) | `/tpaaccept [nick]` | Aceita um pedido | `essentialsplus.tpaaccept` | Chat |
| /tpadeny* (`/tpdeny`, `/tpno`, `/tprecusar`) | `/tpadeny [nick]` | Recusa um pedido | `essentialsplus.tpadeny` | Chat |
| /tpatoggle* (`/tpabloquear`) | `/tpatoggle` | Liga/desliga receber pedidos | `essentialsplus.tpa` | Chat |
| /kit* | `/kit [kit]` | Pega um kit; sem nome abre a tela | acesso ao kit (veja Permissões) | Tela ou Chat |
| /kitlist* (`/kits`) | `/kitlist` | Lista os kits e o estado de cada um | `essentialsplus.kit.self` | Chat |
| /kitver* (`/kitprevia`) | `/kitver <kit>` | Mostra o conteúdo de um kit | `essentialsplus.kit.self` | Chat |
| /nick* (`/apelido`) | `/nick <apelido>` | Define apelido (sempre com `~`) | `essentialsplus.nick.self` ou `imperiumessentials.nick` | Chat |
| /realname* (`/nomereal`) | `/realname <apelido>` | Mostra o nome real | `essentialsplus.realname` | Chat |
| /seen* (`/visto`) | `/seen <nick>` | Quando o jogador foi visto | `essentialsplus.seen` | Chat |
| /near* (`/perto`, `/nearby`) | `/near` | Jogadores por perto | `essentialsplus.near` | Chat |
| /heal* (`/curar`) | `/heal` | Cura (com espera; não vale em combate) | `essentialsplus.heal.self` | Chat |
| /afk* (`/ausente`) | `/afk` | Marca como ausente | `essentialsplus.afk.self` | Chat |

¹ Apelido só entra se o EssentialsPlus tiver liberado o comando dono dele.

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /essadm | `/essadm` | Painel da equipe (Economia, Chat, Jogadores, Vantagens, Saúde) | `imperiumessentials.admin` | Tela (no console: Chat) |
| status | `/essadm status` | Resumo do plugin (a economia só para o console ou quem tem `eco.ver`/`eco.admin`) | `imperiumessentials.admin` | Chat |
| recarregar | `/essadm recarregar` | Relê config, vantagens, textos, grupos, menu e banco | `imperiumessentials.admin` | Chat |
| jogadoresnomapa (`playersonmap`) | `/essadm jogadoresnomapa <ligar\|desligar\|status>` | Mostra ou esconde a posição dos outros jogadores no mapa e na bússola, para todos, na hora (fica gravado) | `imperiumessentials.admin` | Chat |
| teste | `/essadm teste <args>` | Ferramentas de teste (só com `permitirTestes = true`) | `imperiumessentials.admin` | Chat |
| /money ver | `/money ver <nick>` | Saldo de outro jogador | `imperiumessentials.eco.ver` | Chat |
| /money add / remove / set | `/money add <nick> <valor> [motivo\|op=<ref>]` | Mexe no saldo | `imperiumessentials.eco.admin` | Chat |
| /money razao | `/money razao <nick\|*> [dia]` | Movimentos do dia (padrão: hoje) | `imperiumessentials.eco.admin` | Chat |
| /eq (`/adminchat`, `/a`¹) | `/eq <mensagem>` | Fala no canal Equipe | `imperiumessentials.chat.equipe` | Chat |
| /anunciar (`/broadcast`, `/bc`, `/alert`¹) | `/anunciar <mensagem>` | Anúncio para todos | `imperiumessentials.chat.anunciar` | Chat |
| /socialspy* (`/espiao`, `/sspy`) | `/socialspy` | Vê as mensagens privadas | `imperiumessentials.espiao` | Chat |
| /mute* (`/silenciar`, `/silence`) | `/mute <nick> <tempo> [motivo]` | Silencia | `imperiumessentials.silenciar` | Chat |
| /unmute* (`/dessilenciar`) | `/unmute <nick>` | Tira o silêncio | `imperiumessentials.silenciar` | Chat |
| /tempban* (`/banirtempo`) | `/tempban <nick> <tempo> <motivo>` | Banimento por tempo | `imperiumessentials.punir` | Chat |
| /untempban* (`/desbanir`) | `/untempban <nick>` | Tira o banimento | `imperiumessentials.punir` | Chat |
| /expulsar | `/expulsar <nick> <motivo>` | Expulsa do servidor | `imperiumessentials.punir` | Chat |
| /historico (`/punicoes`) | `/historico <nick>` | Histórico de punições | `imperiumessentials.punir` | Chat |
| /setwarp* (`/definirwarp`) | `/setwarp <nome>` | Cria ou move uma warp | `imperiumessentials.warp.admin` | Chat |
| /delwarp* (`/apagarwarp`) | `/delwarp <nome>` | Apaga uma warp | `imperiumessentials.warp.admin` | Chat |
| /tpahereall* | `/tpahereall` | Pede a todos que venham até você | `imperiumessentials.tpa.todos` | Chat |
| /kit* (para outro) | `/kit <kit> <nick>` | Entrega um kit a outro jogador, sem espera | `imperiumessentials.admin` | Chat |
| /kitadm (`/editorkits`, `/kitsadm`) | `/kitadm` ou `/kitadm <ação> <kit> [valor]` | Editor de kits (tela; pelo console, as mesmas ações) | `imperiumessentials.kits.admin` | Tela ou Chat |
| /whois* | `/whois <nick>` | Dados do jogador (saldo só com `eco.ver`) | `imperiumessentials.admin` | Chat |
| /god* (`/deus`, `/godmode`) | `/god` | Invulnerável | `imperiumessentials.admin` | Chat |
| /fly* (`/voar`) | `/fly` | Voo | `imperiumessentials.admin` | Chat |
| /clearchat* (`/limparchat`, `/cc`) | `/clearchat` | Limpa o chat (menos para a equipe) | `imperiumessentials.admin` | Chat |

Ações do `/kitadm` pelo console: `lista`, `ver`, `criar`, `item`, `limpar`, `espera`, `rank`, `permissao`, `titulo`, `dinheiro`,
`chave`, `apagar` (`/kitadm apagar <kit> confirmar`).

### Teleporte, Servidor e Equipe (1.7.0)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /spawn | `/spawn` ou `/spawn <nick>` | Vai ao spawn (grupo → mundo → principal); com nick, manda outro jogador | aberto · outro: `imperiumessentials.spawn.outro` | Chat |
| /setspawn | `/setspawn <principal\|primeira\|mundo\|grupo> [nome]` | Marca um spawn aqui | `imperiumessentials.spawn.admin` | Chat |
| /delspawn | `/delspawn <tipo> [nome]` | Apaga um spawn | `imperiumessentials.spawn.admin` | Chat |
| /spawns | `/spawns` | Lista os spawns | `imperiumessentials.spawn.admin` | Chat |
| /tp | `/tp <nick>`, `/tp <nick> <nick>`, `/tp <x> <y> <z>` | Teleporte da equipe (sempre registrado) | `imperiumessentials.tp` | Chat |
| /tphere (`/trazer`) | `/tphere <nick>` | Traz um jogador | `imperiumessentials.tp` | Chat |
| /tpall (`/trazertodos`) | `/tpall` e `/tpall confirmar` | Traz todos (pede confirmação) | `imperiumessentials.tp.todos` | Chat |
| /back <tipo> | `/back death\|home\|spawn\|teleport\|tpa\|warp\|world` | Volta ao último lugar daquele tipo | por tipo (veja Permissões) | Chat |
| /essmigrar | `/essmigrar detectar\|simular\|aplicar\|forcar` | Migra o EssentialsPlus e o AdminUI | `imperiumessentials.admin` ou console | Chat |
| /regras (`/rules`) | `/regras` | Regras do servidor | aberto | Chat |
| /discord | `/discord` | Texto do Discord do servidor | aberto | Chat |
| /motd | `/motd` | Mensagem de boas-vindas | aberto | Chat |
| /modlist (`/mods`) | `/modlist` · `/modlist esconder\|mostrar <nome>` | Mods do servidor; o ADM esconde itens | aberto · ADM: `imperiumessentials.modlist.admin` | Tela ou Chat |
| /admin | `/admin` ou `/admin <apelido>` | Índice das telas da equipe (apelidos do AdminUI valem) | `imperiumessentials.equipe` | Tela ou Chat |

## Permissões
| Nó | Quem deve ter | O que libera | Pacote |
|---|---|---|---|
| `imperiumessentials.admin` | Administradores | Painel, `/god`, `/fly`, `/clearchat`, `/whois`, kit para outro, sem espera de teleporte/cura, ignora limites e todos os nós `essentialsplus.*` | admin |
| `imperiumessentials.mapa.vertodos` | Equipe | Vê todos os jogadores no mapa e na bússola mesmo com a opção desligada | moderador |
| `imperiumessentials.eco.admin` | Administradores | `/money add/remove/set/razao` | admin |
| `imperiumessentials.eco.ver` | Equipe | `/money ver` e saldo no `/whois` | moderador |
| `imperiumessentials.chat.equipe` | Equipe | Canal Equipe (`/eq`, `#msg`) e ver invisíveis na lista | moderador |
| `imperiumessentials.chat.anunciar` | Equipe | `/anunciar` | moderador |
| `imperiumessentials.espiao` | Moderação | `/socialspy` e ver invisíveis no `/msg` | moderador |
| `imperiumessentials.silenciar` | Moderação | `/mute`, `/unmute` | moderador |
| `imperiumessentials.punir` | Moderação | `/tempban`, `/untempban`, `/expulsar`, `/historico` | moderador |
| `imperiumessentials.warp.admin` | Administradores | `/setwarp`, `/delwarp` | admin |
| `imperiumessentials.warp.usar.<nome>` | Jogadores | Usar a warp (se `warpsAbertos = false`) | jogador |
| `imperiumessentials.warp.usar.*` | Jogadores | Usar todas as warps (se `warpsAbertos = false`) | jogador |
| `imperiumessentials.tpa.todos` | Equipe | `/tpahereall` | moderador |
| `imperiumessentials.spawn.admin` | Administradores | `/setspawn`, `/delspawn`, `/spawns` | admin |
| `imperiumessentials.spawn.outro` | Equipe | `/spawn <nick>` | moderador |
| `imperiumessentials.tp` | Equipe | `/tp`, `/tphere` | moderador |
| `imperiumessentials.tp.todos` | Administradores | `/tpall` | admin |
| `imperiumessentials.voltar.morte` | VIP | `/back death` (voltar ao lugar da morte) | jogador |
| `imperiumessentials.voltar.<tipo>` | Jogadores | `/back <tipo>` (home, spawn, teleport, tpa, warp, world; o nó do EP `essentialsplus.back.self.<tipo>` também vale) | jogador |
| `imperiumessentials.teleporte.gratis` | VIP/Equipe | Não paga teleporte quando a cobrança (`teleporte.cobrar` do Core) está ligada | jogador |
| `imperiumessentials.migrar` | Administradores | `/essmigrar` (também exige `imperiumessentials.admin`) | admin |
| `imperiumessentials.equipe` | Equipe | `/admin` (cada tela confere a sua própria permissão) | moderador |
| `imperiumessentials.modlist.admin` | Administradores | `/modlist esconder\|mostrar` | admin |
| `imperiumessentials.afk.isento` | Equipe/VIP | Não vira "ausente" sozinho (não existe expulsão por AFK) | jogador |
| `imperiumessentials.equipe.ban` | Moderador | `/equipe ban|tempban|unban|bans` — ban NATIVO pelo nome (conta, nunca IP); desfazer só o próprio ou de autor fora da equipe | moderador |
| `imperiumessentials.equipe.whitelist` | Moderador | `/equipe whitelist add|remover|lista` (ligar/desligar só ADM) | moderador |
| `imperiumessentials.equipe.backup` | ADM | `/equipe backup` e `criar` (apagar, frequência e retenção só ADM) | admin |
| `imperiumessentials.equipe.estatisticas` | Equipe | `/equipe tps` — CPU, memória, tempo ligado, TPS/MSPT por mundo | moderador |
| `imperiumessentials.equipe.matar` · `.matartodos` | Moderador · ADM | Matar um jogador · matar todos (com confirmação) | moderador · admin |
| `imperiumessentials.equipe.modo` · `.modelo` | ADM | Modo de jogo · modelo/skin de um jogador | admin |
| `imperiumessentials.equipe.inventario` · `.inventario.mexer` | Moderador · ADM | Ver o inventário (só leitura) · mexer nele | moderador · admin |
| `imperiumessentials.equipe.invisivel` · `.invisivel.outro` | Equipe · ADM | Invisível (P22 do Core) em si · em outro | moderador · admin |
| `imperiumessentials.equipe.bastao` | Equipe | `/bastao` e os cliques do Bastão do ADM (conferido a cada clique) | moderador |
| `imperiumessentials.botao.<nome>` · `.botoes.admin` · `.botoes.servidor` | Quem o dono escolher · ADM · dono | Apertar um botão do ADM · todos · a parte "como servidor" (se o dono liberou) | jogador · admin · admin |
| `imperiumessentials.kit.<kit>` | Jogadores | Pegar o kit | jogador |
| `imperiumessentials.kits.admin` | Administradores | Editor de kits `/kitadm` (cada clique da tela confere de novo) | admin |
| `imperiumessentials.rank.<id>` | Por rank | Kits com rank mínimo (o grupo de cada rank recebe o seu; os de cima herdam) | jogador |
| `imperiumessentials.nick` | Jogadores/VIP | `/nick` | jogador |
| `imperiumessentials.fora` | Equipe | Fica fora do `/money top` | moderador |
| `imperiumessentials.vip` | VIP | Vantagens do VIP (`vantagens.json`) | jogador |
| `imperiumessentials.nivel.<nível>` | Por rank | Vantagens do nível (`vantagens.json`) | jogador |
| `essentialsplus.msg` | Jogadores | `/msg` e `/r` (mesmo nó do EssentialsPlus) | jogador |
| `essentialsplus.mail` | Jogadores | `/mail` | jogador |
| `essentialsplus.mail.send` | Jogadores | `/mail enviar` | jogador |
| `essentialsplus.home.self` | Jogadores | `/home` | jogador |
| `essentialsplus.homes` | Jogadores | `/homes` | jogador |
| `essentialsplus.sethome` | Jogadores | `/sethome` | jogador |
| `essentialsplus.sethome.limit.<N>` | Jogadores/VIP | Número de casas (`.infinite` = sem limite) | jogador |
| `essentialsplus.delhome` | Jogadores | `/delhome` | jogador |
| `essentialsplus.warps` | Jogadores | `/warps` | jogador |
| `essentialsplus.warp.self` | Jogadores | `/warp` | jogador |
| `essentialsplus.warp.<nome>` | Jogadores | Usar a warp (igual a `imperiumessentials.warp.usar.<nome>`) | jogador |
| `essentialsplus.back.self` | Jogadores | `/back` | jogador |
| `essentialsplus.back.self.<tipo>` | Jogadores | `/back` por tipo: `home`, `warp`, `tpa`, `teleport`, `death` | jogador |
| `essentialsplus.tpa` | Jogadores | `/tpa`, `/tpatoggle` | jogador |
| `essentialsplus.tpahere` | Jogadores | `/tpahere` | jogador |
| `essentialsplus.tpaaccept` | Jogadores | `/tpaaccept` | jogador |
| `essentialsplus.tpadeny` | Jogadores | `/tpadeny` | jogador |
| `essentialsplus.kit.self` | Jogadores | `/kitlist`, `/kitver` | jogador |
| `essentialsplus.kit.<kit>` | Jogadores | Pegar o kit (igual a `imperiumessentials.kit.<kit>`) | jogador |
| `essentialsplus.nick.self` | Jogadores | `/nick` | jogador |
| `essentialsplus.realname` | Jogadores | `/realname` | jogador |
| `essentialsplus.seen` | Jogadores | `/seen` | jogador |
| `essentialsplus.near` | Jogadores | `/near` | jogador |
| `essentialsplus.heal.self` | Jogadores | `/heal` | jogador |
| `essentialsplus.afk.self` | Jogadores | `/afk` | jogador |

**Acesso a um kit:** `essentialsplus.kit.<kit>` ou `imperiumessentials.kit.<kit>`, **ou** o rank mínimo do kit
(`imperiumessentials.rank.<id>`), **ou** a permissão extra definida no editor. Kit novo nasce só para a equipe até ganhar rank ou
permissão.

## Configuração
Pasta: `mods/ImperiumHub_ImperiumEssentials/`. Recarregar: `/essadm recarregar`.

**config.json — geral**

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma do console e de quem não tem idioma reconhecido |
| `idiomaDoJogador` | `true` | Cada jogador vê no idioma do jogo dele (`false` = todos no `idioma`) |
| `fusoHorario` | `America/Sao_Paulo` | Fuso para os dias da razão e as datas |
| `prefixo` | `&6[Servidor] &r` | Prefixo das mensagens |
| `permitirTestes` | `false` | Libera `/essadm teste` (deixe `false`) |
| `banco.ligado` | `false` | Liga a cópia no banco de dados (veja Banco de dados) |
| `curaMinutos` | `20` | Espera do `/heal` (equipe sem espera) |
| `kitPrimeiroLogin` | `inicial` | Kit entregue uma vez no primeiro login (se existir um kit com esse nome) |
| `mapa.mostrarJogadores` | `false` | Mostra a posição dos outros jogadores no mapa e na bússola (o ADM muda no jogo; fica gravado) |
| `gruposEquipe` | `dono`, `admin`, `moderador`, `staff` | Grupos tratados como equipe na lista e no nome |

**economia**

| Chave | Padrão | O que faz |
|---|---|---|
| `economia.ligada` | `true` | Liga a economia (só ativa se o EssentialsPlus estiver com a economia dele desligada) |
| `economia.nomeMoeda` / `nomeMoedaPlural` | `Moeda` / `Moedas` | Nome da moeda |
| `economia.simbolo` | `$` | Símbolo |
| `economia.saldoInicial` | `0.0` | Saldo dado uma vez no primeiro login (0 a 1 bilhão) |
| `economia.minimoPagar` | `1.0` | Menor valor do `/pagar` |
| `economia.confirmarAcima` | `10000.0` | Acima disso o `/pagar` pede confirmação (30 s) |
| `economia.segundosEntrePagamentos` | `3` | Espera entre dois `/pagar` (0–60) |
| `economia.segundosFoto` | `30` | Intervalo da foto das contas (5–600) |
| `economia.espelho` | `true` | Copia contas e movimentos no banco (só vale com `banco.ligado = true`) |
| `economia.segundosEspelho` | `10` | Intervalo da cópia no banco (3–600) |
| `economia.tamanhoTop` | `10` | Tamanho do `/money top` (3–50) |
| `economia.ultimosPorConta` | `30` | Movimentos guardados por conta para a tela (5–200) |

**chat**

| Chave | Padrão | O que faz |
|---|---|---|
| `chat.ligado` | `true` | Liga o Chat do Reino |
| `chat.formato` | `{canal}{cla}{vip}{titulo} &f{nick}&7: ` | Formato da linha (aceita PlaceholderAPI; só o formato é interpretado) |
| `chat.raioLocal` | `100` | Raio do canal Local (5–1000) |
| `chat.maxCaracteres` | `256` | Tamanho máximo da mensagem (20–512) |
| `chat.segundosRepeticao` | `30` | Janela anti-repetição |
| `chat.maxMaiusculas` | `0.7` | Fração máxima de maiúsculas (mensagens com 8+ letras) |
| `chat.maxMencoes` | `3` | Menções por mensagem (0–10) |
| `chat.somMencao` | `SFX_Sleep_Notification` | Som da menção |
| `chat.corMencao` | `#FFD84A` | Cor da menção |
| `chat.registrar` | `true` | Log diário em `logs/chat-AAAA-MM-DD.log` |
| `chat.canais.geral` / `local` / `comercio` / `equipe` | `""` / `&a[L] ` / `&e[$] ` / `&d[Equipe] ` | Tag de cada canal |
| `chat.canais.corComercio` / `corEquipe` / `corLocal` | `#FFE9A6` / `#F5B8FF` / `#C8F5C8` | Cor das mensagens de cada canal |

**lista, teleporte, correio**

| Chave | Padrão | O que faz |
|---|---|---|
| `lista.ligada` | `true` | Liga a lista na tecla |
| `lista.acaoTecla` | `ImperiumEssentials_Lista` | Ação de entrada usada pela tecla |
| `lista.corNaListaNativa` | `true` | Cor do nome na lista nativa (tecla P) |
| `lista.maxLinhasHud` | `24` | Linhas da lista na tela (5–40) |
| `discord.nomeCompleto` | `false` | Reservado (não muda nada nesta versão) |
| `teleporte.esperaSegundos` | `3` | Tempo parado antes de teleportar (0–30; equipe: 0) |
| `teleporte.intervaloSegundos` | `10` | Intervalo entre teleportes (0–600) |
| `teleporte.tpaSegundos` | `60` | Validade do pedido de `/tpa` (10–600) |
| `teleporte.casasPadrao` | `1` | Casas de quem não tem `essentialsplus.sethome.limit.<N>` (0–50) |
| `teleporte.voltarNaMorte` | `true` | `/back` leva ao lugar da morte |
| `teleporte.warpsAbertos` | `false` | Warps abertas a todos (senão, cada warp exige permissão) |
| `teleporte.mundosSoPortal` | *(vazio)* | Mundos de onde só se sai por portal (exemplo; troque pelos seus ou deixe vazio) |
| `teleporte.mundosFechados` | `instance`, `tempo`, `masmorra`, `espacos` | Começo do nome de mundos sem teleporte, casa nem `/back` |
| `correio.maxPorJogador` | `50` | Cartas guardadas por jogador (1–200) |
| `correio.segundosEntreCartas` | `60` | Espera entre cartas (0–3600) |

**vantagens.json:** nível `padrao` + lista `niveis[]` (cada um com `id`, `nome`, `permissao`, `pagarPorDia`, `esperaChat`,
`corMensagem`, `corNome`), bloco `vip` (`permissao` = `imperiumessentials.vip`, `bonusPagar` 0.5, `esperaChat` 1.0, `corMensagem`,
`corNome`) e bloco `equipe` (`permissao` = `imperiumessentials.admin`: sem limite e sem espera). Vale o melhor valor entre os níveis do
jogador; o VIP soma por cima. Os níveis de fábrica (`iniciante`, `aprendiz`, `veterano`, `elite`, `mestre`, `heroi`,
`lenda`, `prestigio`, nó `imperiumessentials.nivel.<id>`) são um exemplo: renomeie ou troque pelos ranks do seu servidor.
`corNome` aceita: `Red`, `Ember`, `LegendaryGold`, `Sunlit`, `KweebecGreen`, `Teal`, `Sky`, `Orchid`, `Rose`, `Violet`, `Azure` ou vazio.

**Menu:** `menu-extras.json` (cadastrar comandos no menu; `desligar` esconde opções ou perfis) e `compat/*.json` (perfis de
compatibilidade da comunidade). **Kits:** `kits/*.json` (formato do EssentialsPlus, mais os campos do editor `titulo`, `rank`,
`permissao`); kits apagados vão para `kits/apagados/`. **Dados:** `dados/contas.json`, `dados/razao/*.jsonl`, casas, warps, correio,
punições, uso de kits, apelidos, ignorados e `menu-jogadores/` (favoritos). **Textos:** `idiomas/`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` e do `vantagens.json` são editáveis dentro do jogo pela tela **Menu do
Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar` ou
`imperiumcore.config.editar.imperiumessentials`): valor atual, padrão, faixa e descrição; o valor é conferido pela própria classe de
config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. A conexão do banco (que tem
senha) nunca aparece na tela.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumessentials`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Como esta versão exige o ImperiumCore 1.4.3+, o painel está sempre disponível; editar o `config.json` à mão e usar
`/essadm recarregar` também funciona.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos por `banco.ligado` no `config.json`:
- **Sem banco — `false` (padrão de fábrica):** tudo fica nos arquivos da pasta do plugin. Economia, razão, kits, telas, ranking,
  operação única e auditoria (diário local do ImperiumCore) funcionam normalmente. Nada tenta conectar.
- **Com banco — `true` (MariaDB/MySQL):** além dos arquivos, o plugin copia para o banco as contas e cada movimento da economia
  (`ess_conta`, `ess_movimento`) e os kits (`ess_kit`, `ess_kit_uso`, `ess_kit_log`) — útil para um site, painel ou backup. O
  **arquivo continua sendo a fonte da verdade**: banco fora do ar não para o jogo, a fila espera e é reenviada quando ele volta, e
  reenviar não duplica.

Para ligar: preencha o bloco `banco` do `config.json` (`host`, `porta`, `base`, `usuario`, `senha`), ponha `"ligado": true` e use
`/essadm recarregar` (ou reinicie). O plugin não cria as tabelas: o esquema SQL vem no pacote de download. Para desligar:
`"ligado": false`. O log da partida diz se o banco ligou.

**Atualizando de uma versão anterior:** sem a chave `ligado`, o plugin decide uma vez na partida — liga se já havia conexão
preenchida, senão desliga — e grava o valor no arquivo. Nada muda para quem já usava banco.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.

**Integra com (opcional — funciona sem)**
- **VaultUnlocked** — a economia vira a de todo o servidor (lojas e outros mods usam o mesmo saldo). Sem ele, só os comandos e telas
  do Essentials mexem no dinheiro.
- **LuckPerms** — grupos, ranks, vantagens por rank/VIP e o `/ignorar` (sem o LuckPerms, o `/ignorar` recusa).
- **PlaceholderAPI** — placeholders no formato do chat e a expansão `%imperiumessentials_…%`.
- **EssentialsPlus** — convivência: só assume os comandos que ele libera em `disabledCommands`; importa os horários de uso de kits.
- **Plugins ImperiumHub** — cada um aparece no Menu do Reino na categoria certa quando instalado: Banco, Armazém, Espaço, Terreno,
  Rankup, Missões, Tempo, Reino, Mercador, Relíquias, Frascos, História, Competição, Aventura, Clãs, Invasão, Portal (também bloqueia
  teleporte e cura em combate), Túmulo, Geradores, Forja, Sorte, Tesouros, Votos, Vip, Guarda, Discord. Nenhum deles é obrigatório.
- **Mods de terceiros com perfil pronto no menu** (detectados pelo comando; sem o mod, a opção não aparece):

| Mod | O que aparece no menu |
|---|---|
| MMOSkillTree | Personagem: árvore de habilidades, níveis, habilidades, classe, maestria · Aventura: missões, conquistas |
| ZiggfreedCommon | Aventura: diário de aventura, almanaque de eventos · Social: grupo |
| RPGLeveling | Personagem: classes, nível, pontos e atributos |
| SimpleClaims · WorldProtect | Terrenos: proteção de chunks · terreno automático |
| Votifier | Kits e recompensas: votar, resgatar votos, ranking |
| BetterShopAuction · Better Crates/LootBox | Dinheiro: leilão · Kits: chaves de caixa |
| BetterMap · SimpleEnchantments | Teleporte: pontos no mapa · Aventura: encantamentos |
| AdminUI · BetterModlist | Equipe: painéis de administração · Outros: lista de mods |

**Recomendados**
- LuckPerms + VaultUnlocked + PlaceholderAPI (base de qualquer servidor) · **ImperiumVip** (Passe VIP no menu e no cartão do jogador)
  · **ImperiumGuarda** (painel da Guarda na categoria Equipe) · um mod de evolução do personagem (MMOSkillTree ou RPGLeveling) para
  preencher a categoria Personagem.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus | Convive (automático) | O Essentials lê o `disabledCommands` do EssentialsPlus e só registra os comandos que ele liberou (`/msg`, `/r`, `/mail`, `/mute` e `/unmute` só os cinco juntos). A economia do Essentials não liga enquanto a do EssentialsPlus estiver ligada (nunca duas economias). `/spawn` e `/tp` são sempre do Essentials. | Pode manter. Para trocar de vez: `/essmigrar simular` e `/essmigrar aplicar` (casas, warps, spawns, kits, saldos, silêncios, bans temporários e mais) e depois remova o EssentialsPlus. |
| AdminUI | Substitui | O Essentials tem o índice da equipe em `/admin` (com os apelidos do AdminUI), ban, whitelist, silêncio, backup e o bastão do ADM. Os dois usam o comando `/admin`, e cada um tem o próprio silêncio, que não conversam. | Rode `/essmigrar aplicar` (traz os silêncios e as escolhas do bastão) e remova o AdminUI. |
| BetterModlist | Substitui | O Essentials tem `/modlist` (`/mods`) com busca e filtro; os dois usam o comando `/modlist`. | Remova o BetterModlist (não há dados a migrar). |

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.4.3+) e `ImperiumEssentials-1.4.6.jar` em `mods/`.
3. Instale VaultUnlocked, LuckPerms e PlaceholderAPI (recomendados).
4. Se usar o EssentialsPlus: desligue a economia dele (`economy.enabled = false`) e ponha em `disabledCommands` os comandos que este
   plugin deve assumir.
5. Suba o servidor; `config.json` e `vantagens.json` são criados em `mods/ImperiumHub_ImperiumEssentials/`.
6. Dê os nós `essentialsplus.*` aos jogadores e à equipe os nós `imperiumessentials.<nó>` um a um (tabela acima) — **sem curinga**
   (`*` ou `imperiumessentials.*`). O nível DONO vem só dos grupos em `gruposDono` (vazio = ninguém acima dos ADMs).
7. Ajuste `vantagens.json`, `teleporte.mundosSoPortal` e `teleporte.mundosFechados` ao seu servidor, pela tela de Configurações ou no
   arquivo + `/essadm recarregar`.

Desfazer: tirar o jar. Saldos, razão, casas e kits ficam em disco na pasta do plugin; os dados do EssentialsPlus continuam onde
estavam.

## Como traduzir
Os textos vêm no jar (`pt-BR` padrão, `en-US` completo). Cada jogador vê no idioma do jogo dele: pt → pt-BR, en → en-US, outro código
com arquivo da comunidade → ele, senão o `idioma` do `config.json`. Para um idioma novo, sem recompilar:
1. `/imperiumcore idioma exportar ImperiumEssentials` → grava `mods/ImperiumHub_ImperiumEssentials/idiomas/_modelo.lang` (todas as
   chaves).
2. Copie para `idiomas/<codigo>.lang` (ex.: `es-ES.lang`) e traduza depois do `=`, mantendo os `{{marcadores}}`, os códigos `&` e `\n`.
3. `/imperiumcore idioma conferir ImperiumEssentials es-ES` → mostra chaves faltando/sobrando e marcadores diferentes.
4. Reinicie o servidor. Chave que faltar cai no padrão. As descrições do `/help` vêm do jar (só pt-BR e en-US).

## Auditoria e logs
O plugin grava na **auditoria central do ImperiumCore** (consulta em `/auditoria`, Menu do Reino › Equipe):
- `teleporte.home` / `warp` / `back` / `tpa` / `tpahere` com origem e destino; pedidos de tpa (`.pedido`, `.aceite`, `.recusa`,
  `.bloqueio`), inclusive os recusados.
- `casa.definir` / `mover` / `apagar` e `warp.definir` / `mover` / `apagar`, com a posição antiga e a nova.
- `dinheiro.<tipo>` — **todo** movimento da razão (pagar, admin, VaultUnlocked de outros plugins, saldo inicial) com saldo antes e
  depois.
- `kit.entregar` (quem pediu, quem recebeu, itens) e `admin.kit.*` (edição de kits).
- `punicao.mute` / `unmute` / `tempban` / `untempban` / `expulsar`, com quem aplicou, tempo e motivo.
- `admin.god`, `admin.fly`, `admin.limparchat`, `jogador.curar`, `perfil.apelido`, `config.jogadores-mapa` (quem mudou, antes/depois),
  `menu.acao`.
- `mensagem.privada` e `correio.enviar` / `correio.limpar`: só de quem, para quem e o **tamanho** — nunca o texto.

**Nada entregue em dobro (operação única):** kit, `/pagar`, `money add/remove/set` e o ajuste do painel são reservados **antes** de
entregar e concluídos depois. Clique duplo, dois administradores ao mesmo tempo ou queda do servidor nunca entregam duas vezes. Na
partida, o que ficou pendente é conferido na razão (dinheiro) ou no uso gravado (kit) e concluído ou desfeito — nunca repetido; o resto
fica em `/auditoria › Operações` para a equipe decidir.

**Para outros plugins (prêmios):** `money add <nick> <valor> op=<ref>` — o mesmo `ref` (até 40 caracteres `[A-Za-z0-9_.:@-]`) nunca
credita duas vezes. O futuro do comando termina com `CreditoRecusadoException` (`money: RECUSADO…`) quando nada foi creditado; qualquer
outra falha, como `CreditoIncertoException` (`money: INCERTO…`), deve ser tratada como pendente e repetida só com o mesmo `op=`. No
VaultUnlocked, toda falha começa com `RECUSADO:<motivo>` (nada movido) ou `INCERTO:` (pode ter movido; não repita).

**Modo seguro:** se o registro de auditoria parar de gravar, dinheiro de administrador e kit dado pela equipe ficam bloqueados (com
aviso). Punição pelo console sempre vale; pela equipe, só é recusada se o diário estiver parado.

**Log técnico:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumEssentials/AAAA-MM-DD.jsonl`. **Painel › aba Saúde:** estado do
registro, banco, operações pendentes e últimos avisos/erros (detalhes só com `imperiumcore.auditoria`). A razão
(`dados/razao/*.jsonl`), o log do chat e `logs/kits-AAAA-MM-DD.log` continuam.

## Perguntas frequentes
- **Como abro o menu?** `/painel` ou a tecla F9 (muda em Configurações › Controles).
- **Como escondo os jogadores do mapa?** Já vem escondido (`mapa.mostrarJogadores = false`). Para mostrar: `/essadm jogadoresnomapa
  ligar` ou Painel › aba Jogadores. Vale na hora para todos. Quem tem `imperiumessentials.mapa.vertodos` sempre vê. Jogador perto
  continua visível no mundo — a opção só vale para o mapa e a bússola.
- **Como crio um kit?** `/kitadm` › Novo kit: dê um nome, use "Pegar do inventário" (nada sai do seu inventário), escolha a espera e
  libere por rank ou permissão. Até 36 itens; o kit entrega itens novos. Kit vazio não é entregue.
- **Por que o jogador não vê o kit?** Kit novo nasce só para a equipe. Dê um rank mínimo, uma permissão extra ou o nó
  `imperiumessentials.kit.<kit>`. Para `/kitlist` e `/kitver`, o jogador precisa de `essentialsplus.kit.self`.
- **Como ponho o meu mod no menu?** Sem código: um JSON em `compat/` ou uma linha no `menu-extras.json`. Com código: a API
  `MenuReino` (dependência opcional).
- **A economia não ligou. Por quê?** Ela só liga com `economia.ligada = true` e, se o EssentialsPlus estiver instalado, com a economia
  dele desligada — duas economias ao mesmo tempo não são permitidas. O motivo aparece no log e em `/essadm status`.
- **Preciso do VaultUnlocked?** Não. Sem ele a economia funciona pelos comandos e telas do Essentials; com ele, as lojas e outros mods
  passam a usar o mesmo saldo.
- **O servidor caiu no meio de um pagamento. Perdi dinheiro?** Não. O movimento vai para a razão antes de mudar o saldo; na partida a
  foto é completada com a razão. Se os arquivos estiverem ilegíveis, a economia fica travada até a equipe consertar.
- **Meus jogadores não conseguem usar /home.** Eles precisam de `essentialsplus.home.self` (os mesmos nós do EssentialsPlus).
- **Um comando continua sendo do EssentialsPlus.** O plugin só assume um nome que o EssentialsPlus pôs em `disabledCommands`. O log da
  partida lista os comandos assumidos e os que ficaram com ele.
- **Como mudo a tecla da lista?** Nas configurações de controle do jogo; o padrão é F6.

## Histórico de versões
- **1.9.1** (27/12/2026) — DONO só pelos grupos de `gruposDono` (nunca por permissão/curinga); invisível não vaza no `/tphere`, `/spawn <nick>` e `/tp a b`; modo seguro também ao desligar a whitelist; troca de ban que falha sem restaurar barra a conta na entrada.
- **1.9.0** (27/12/2026) — hierarquia DONO > ADM > moderação (`imperiumessentials.dono`); troca de ban nunca deixa sem ban; teleporte da equipe respeita mundo fechado, portal, combate e invisível; `/tp x y z` com chão seguro; modo seguro nas ações de ADM; silêncio com erro = barrado; migrador credita só confirmado (o `--forcar` refaz) e copia os kits; chat com o texto limpo do filtro do Core.
- **1.8.0** (27/12/2026) — `/equipe` (ban/whitelist nativos pelo nome, backup, TPS por mundo, ações sobre jogador, invisível, botões) e `/bastao`.
- **1.7.0** (26/12/2026) — `/spawn` e `/tp` do Essentials (spawn em camadas, primeira entrada); `/back <tipo>` (morte só VIP; nunca para mundo fechado); cobrança de teleporte opcional (mostrado = cobrado); migrador do EssentialsPlus e do AdminUI (`/essmigrar`); MOTD, regras, anúncios com público, AFK sem expulsão; `/modlist`; índice `/admin`; bans e silêncios continuam valendo mesmo se um módulo cair.
- **1.6.0** (26/12/2026) — módulos isolados (erro num módulo desliga só ele; a economia nunca cai); só valores inteiros, mostrado = debitado; canal do chat para outros plugins (`ApiEssentials.canalDoChat`); permissões por kit/warp/rank no autocompletar.
- **1.5.0** (26/12/2026) — saldo no placar e nos textos sem o PlaceholderAPI (motor do ImperiumCore + registro do BetterScoreBoard); antispam único do Filtro em todo o chat, pela conta; permissões no autocompletar do LuckPerms. Exige ImperiumCore 1.5.2+.
- **1.4.7** (23/12/2026) — moeda configurável: valores com o `economia.simbolo` do config (fábrica `$`, nome `Moeda`/`Moedas`) e os separadores do ImperiumCore 1.4.4+; `/essadm status` e `recarregar` no idioma de quem pede; níveis, prefixo e `mundosSoPortal` de fábrica genéricos.
- **1.4.6** (23/12/2026) — banco de dados opcional de verdade: `banco.ligado` (padrão `false`; config antigo decide sozinho e mantém o
  que já usava); exige ImperiumCore 1.4.3+; funciona num servidor sem o VaultUnlocked.
- **1.4.5** — primeira versão de `banco.ligado` e textos sem nomes do servidor de origem.
- **1.4.4** — opções do `config.json` e do `vantagens.json` editáveis no painel de configurações do ImperiumCore 1.4+; permissões no
  catálogo e no LuckPerms.
- **1.4.3** — opção para esconder a posição dos outros jogadores no mapa e na bússola (`/essadm jogadoresnomapa`, painel, permissão
  `imperiumessentials.mapa.vertodos`); códigos estáveis `RECUSADO:`/`INCERTO:` no VaultUnlocked.
- **1.4.1–1.4.2** — revisão de segurança da economia: falha de gravação vira incerto (nunca desfeita sem prova); contrato do `/money`
  com falha fechada.
- **1.4.0** — auditoria central do ImperiumCore, operação única em kit/pagar/dinheiro de administrador, modo seguro, idiomas da
  comunidade, log técnico e aba Saúde.
- **1.3.0** — Menu do Reino (`/painel`, F9) aberto a outros mods; telas de teleporte, kits, carteira, correio, perfil, punições,
  ferramentas e status; dois idiomas; autocompletar.
- **1.2.0** — editor de kits no jogo (`/kitadm`).
- **1.0.0–1.1.x** — economia, Chat do Reino, lista na tecla, teleportes, punições e painel da equipe.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.md) | Banco do jogador, com extrato e rendimento diário. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.md) | Baú que vende sozinho pelo preço da loja. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.md) | Ranks e prestígios com requisitos configuráveis. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.md) | Hologramas com dados ao vivo e guia do servidor. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.md) | VIP com prazo (LuckPerms). |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.md) | Recompensas por voto em listas de servidores. |
