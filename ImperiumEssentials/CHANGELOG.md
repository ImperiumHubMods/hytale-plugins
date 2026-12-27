# Changelog — ImperiumEssentials

## 1.9.1 — Português
- **DONO só por grupo:** o nível DONO vem só dos grupos listados em `gruposDono` (consulta estrita), nunca de permissão — um curinga
  (`*` ou `imperiumessentials.*`) não transforma mais todo ADM em DONO. Lista vazia (padrão) = ninguém acima dos ADMs (aviso no log);
  a permissão `imperiumessentials.dono` saiu. Dê à equipe os nós explícitos, sem curinga.
- **Invisível não vaza:** `/tphere`, `/spawn <nick>` e `/tp a b` respondem "não está on-line" para ADM invisível (antes diziam "é da equipe").
- **Whitelist:** o modo seguro barra ligar E desligar a whitelist (o console passa).
- **Ban que falhou na troca:** se o ban novo não entra e o anterior não volta, a conta fica barrada na entrada até a equipe banir de
  novo ou desbanir (com a mesma hierarquia de um ban em vigor), e a equipe é avisada.

## 1.9.0 — Português
- **Hierarquia de três níveis na equipe: DONO > ADM > moderação.** Ninguém pune, desfaz ou tira da whitelist o DONO; um ADM só age
  sobre outro ADM com a permissão nova `imperiumessentials.dono`; a moderação só age sobre quem não é da equipe. Grupos que contam
  como dono e como ADM no config (`gruposDono`, `gruposAdmin`).
- **Bans mais seguros:** trocar um ban por outro mais longo nunca deixa o jogador sem ban (se o novo falhar, o anterior volta).
- **Teleporte da equipe:** `/tp`, `/tphere`, `/spawn <nick>` e `/tpall` de quem não é ADM respeitam mundo fechado, saída só pelo portal
  e combate de quem é levado, e nunca levam alguém até um ADM invisível; `/tp x y z` procura chão seguro (nunca dentro de bloco).
- **Modo seguro:** modo de jogo, invisível, backup (criar, apagar, configurar), ligar a whitelist, mexer no inventário e os botões do
  ADM ficam travados para jogadores quando o registro de auditoria não está gravando (o console continua).
- **Silêncio:** se a consulta do silêncio falhar, a mensagem é barrada (antes passava).
- **Migração do EssentialsPlus:** saldo só conta como pago depois do crédito confirmado (o `--forcar` refaz quem não recebeu); cópia
  de segurança dos kits antes de sobrescrever; o relatório lista o que foi trocado.
- **Chat:** o texto que vai ao chat e ao Discord é o limpo pelo filtro do Core (cor, link e IP fora); o canal da mensagem é marcado
  depois de tudo pronto. Teleporte cobrado: estorno conferido e registrado. Um backup por vez.

## 1.8.0 — Português
- **Ferramentas da equipe (`/equipe`):** ban e whitelist do JOGO pelo nome — inclusive de quem nunca entrou (consulta oficial de
  perfil; nunca por IP); `/equipe tps` com CPU, memória e TPS/MSPT de cada mundo; backup do jogo (listar com tamanho, criar,
  apagar, frequência e quantos guardar); matar, matar todos (com confirmação), modo de jogo, modelo e voltar à skin, ver
  inventário; invisível único do Core; botões do ADM (os comandos personalizados do EssentialsPlus) rodando como o próprio jogador.
- **Bastão do ADM (`/bastao`):** cada clique (esquerdo, direito, meio, habilidades) abre a tela que o ADM escolheu.
- **Mods do servidor:** ícone próprio por mod (ou o padrão). **Sono:** a noite pode passar ignorando quem está AFK (vem desligado).
- **Mais seguro:** moderador não mexe em quem é da equipe nem desfaz ban de ADM; ban mais rígido nunca é rebaixado; o silêncio
  continua valendo mesmo se o chat cair; chat passa pelo filtro único do Core (um antispam só para todos os canais).

## 1.7.0 — Português
- **`/spawn` e `/tp` agora são do Essentials:** spawn em camadas (do seu grupo → do mundo → principal) e de primeira entrada;
  `/setspawn`, `/delspawn`, `/spawns`, `/spawn <nick>`. `/tp <nick>`, `/tp <nick> <nick>`, `/tp x y z`, `/tphere` e `/tpall`
  (com confirmação) — só a equipe, sempre registrados.
- **`/back <tipo>`:** volta ao último lugar de cada tipo (morte, casa, spawn, teleporte, tpa, warp, mundo). Voltar à morte só com
  `imperiumessentials.voltar.morte` (VIP). Nunca volta para dentro de mundo fechado (instância, masmorra).
- **Cobrança de teleporte (desligada de fábrica):** liga pela chave `teleporte.cobrar` do ImperiumCore; o valor mostrado é o valor
  cobrado; cobra só quando o teleporte acontece; equipe e `imperiumessentials.teleporte.gratis` não pagam.
- **Migrador do EssentialsPlus e do AdminUI:** `/essmigrar detectar|simular|aplicar|forcar` traz casas, warps, spawns, kits, saldos
  (centavos zerados a favor do servidor), silêncios, bans temporários, apelidos, ignorados, regras, anúncios, comandos personalizados
  e as escolhas do bastão. Simular não grava nada; nunca roda duas vezes sem `forcar`; arquivo cortado é lido até onde dá; nada por IP.
- **Servidor:** mensagem de boas-vindas (MOTD), `/regras`, `/discord`, `/motd`, mensagens de entrada/saída, boas-vindas da primeira
  entrada, anúncios agendados com público (ex.: só VIP) e AFK automático (aparece "ausente" na lista; **ninguém é expulso por AFK**).
- **Mods do servidor:** `/modlist` (`/mods`) para todos — plugins e pacotes, busca sem acento, filtro nossos/terceiros/bibliotecas; o ADM
  esconde itens com `/modlist esconder <nome>`.
- **Índice da equipe:** `/admin` e `/admin <apelido>` (os apelidos do AdminUI continuam valendo); outros mods registram telas pela API.
- **Segurança:** se a moderação ou a conversa caírem por erro, os bans e os silêncios continuam valendo (só a equipe entra / fala).

## 1.9.1 — English
- **OWNER only by group:** the OWNER level comes only from the groups in `gruposDono` (strict lookup), never from a permission — a
  wildcard (`*` or `imperiumessentials.*`) no longer turns every admin into an owner. Empty list (default) = nobody above the admins
  (warning in the log); the `imperiumessentials.dono` permission was removed. Give staff explicit nodes, no wildcard.
- **Vanish does not leak:** `/tphere`, `/spawn <nick>` and `/tp a b` answer "not online" for a vanished admin.
- **Whitelist:** safe mode blocks turning the whitelist on AND off (the console passes).
- **Failed ban swap:** if the new ban does not apply and the old one does not come back, the account is blocked from joining until staff
  bans again or unbans (same hierarchy as an active ban), and staff is warned.

## 1.9.0 — English
- **Three-level staff hierarchy: OWNER > ADMIN > moderation.** Nobody punishes, undoes or removes the OWNER from the whitelist; an
  admin acts on another admin only with the new `imperiumessentials.dono` permission; moderation acts only on non-staff. Owner and
  admin groups in the config (`gruposDono`, `gruposAdmin`).
- **Safer bans:** replacing a ban with a longer one never leaves the player unbanned (if the new one fails, the old one comes back).
- **Staff teleport:** `/tp`, `/tphere`, `/spawn <nick>` and `/tpall` from non-admins respect closed worlds, portal-only exits and
  combat of the moved player, and never take anyone to a vanished admin; `/tp x y z` looks for safe ground (never inside a block).
- **Safe mode:** game mode, vanish, backup (create, delete, configure), turning the whitelist on, editing inventories and admin
  buttons are locked for players while the audit log is not writing (the console still works).
- **Mute:** if the mute lookup fails, the message is blocked (it used to pass).
- **EssentialsPlus migration:** a balance only counts as paid after the credit is confirmed (`--forcar` redoes who did not get it);
  kits are backed up before being overwritten; the report lists what was replaced.
- **Chat:** the text sent to chat and Discord is the one cleaned by the Core filter (colors, links and IPs removed); the message
  channel is tagged after everything is ready. Paid teleport: refund checked and logged. One backup at a time.

## 1.8.0 — English
- **Staff tools (`/equipe`):** GAME ban and whitelist by name — even players who never joined (official profile lookup; never by
  IP); `/equipe tps` with CPU, memory and per-world TPS/MSPT; game backups (list with size, create, delete, frequency, retention);
  kill, kill all (with confirmation), game mode, model and skin reset, inventory view; the Core's single vanish; admin buttons
  (EssentialsPlus custom commands) running as the player.
- **Admin Staff (`/bastao`):** each click (left, right, middle, abilities) opens the screen the admin chose.
- **Server mods:** custom icon per mod (or the default). **Sleep:** night can pass ignoring AFK players (off by default).
- **Safer:** moderators can't touch staff or undo an admin's ban; a stricter ban is never downgraded; mute keeps working even if
  chat goes down; chat goes through the Core's single filter (one antispam for every channel).

## 1.7.0 — English
- **`/spawn` and `/tp` now belong to Essentials:** layered spawn (your group's → the world's → main) and first-join spawn; `/setspawn`,
  `/delspawn`, `/spawns`, `/spawn <name>`. `/tp <name>`, `/tp <name> <name>`, `/tp x y z`, `/tphere` and `/tpall` (with confirmation) —
  staff only, always logged.
- **`/back <type>`:** returns to the last place of each type (death, home, spawn, teleport, tpa, warp, world). Back to death only with
  `imperiumessentials.voltar.morte` (VIP). Never returns into a closed world (instance, dungeon).
- **Teleport cost (off by default):** turned on by ImperiumCore's `teleporte.cobrar`; the amount shown is the amount charged; charged only
  when the teleport happens; staff and `imperiumessentials.teleporte.gratis` don't pay.
- **EssentialsPlus and AdminUI migrator:** `/essmigrar detectar|simular|aplicar|forcar` brings homes, warps, spawns, kits, balances
  (cents dropped in the server's favor), mutes, temporary bans, nicknames, ignores, rules, announcements, custom commands and admin-stick
  choices. Simulate writes nothing; never runs twice without `forcar`; truncated files are read as far as possible; nothing by IP.
- **Server:** welcome message (MOTD), `/regras`, `/discord`, `/motd`, join/leave messages, first-join welcome, scheduled announcements with
  an audience (e.g. VIP only) and automatic AFK (shows "away" on the list; **nobody is kicked for AFK**).
- **Server mods:** `/modlist` (`/mods`) for everyone — plugins and packs, accent-insensitive search, ours/third-party/libraries filter; admins
  hide items with `/modlist esconder <name>`.
- **Staff index:** `/admin` and `/admin <alias>` (AdminUI aliases still work); other mods register screens through the API.
- **Security:** if moderation or chat-mute storage fail, bans and mutes keep applying (only staff can join / talk).

## 1.6.0 — Português
- **Módulos isolados:** cada parte do Essentials (moderação, conversa, teleporte, comandos, kits, chat, lista, equipe, mapa, menu) sobe
  sozinha; se uma der erro, só ela desliga e o resto segue. A **economia nunca cai** por erro de módulo. Interruptor por módulo em
  `modulos.<chave>` no config.json; estado no `/essadm status`.
- **Só valores inteiros:** valor digitado com centavos (ex.: `10,50`) é recusado; `10` e `10,00` valem 10. Cobrança vinda de outro
  plugin pelo VaultUnlocked arredonda o real **para cima** e crédito **para baixo** — o valor mostrado é sempre o valor debitado.
  Dinheiro aparece sempre com `,00`.
- **Canal do chat para outros plugins:** `ApiEssentials.canalDoChat(evento)` diz se a mensagem é GERAL, COMERCIO, LOCAL ou EQUIPE
  (o Discord passa a espelhar só o geral).
- Permissões de cada kit, warp e rank mínimo (`kit.<kit>`, `warp.usar.<nome>`, `rank.<id>`) entram no autocompletar do LuckPerms no
  boot e na hora em que o item é criado.

## 1.6.0 — English
- **Isolated modules:** each part of Essentials (moderation, conversation, teleport, commands, kits, chat, list, staff, map, menu)
  starts on its own; if one fails, only it turns off and the rest keeps running. The **economy never goes down** because of a module
  error. Per-module switch `modulos.<key>` in config.json; state in `/essadm status`.
- **Whole values only:** a typed value with cents (e.g. `10.50`) is refused; `10` and `10.00` mean 10. A charge from another plugin
  through VaultUnlocked rounds the unit **up** and a credit **down** — the value shown is always the value debited. Money always shows
  with `.00`.
- **Chat channel for other plugins:** `ApiEssentials.canalDoChat(event)` says whether the message is GERAL, COMERCIO, LOCAL or EQUIPE
  (Discord now mirrors only the global chat).
- Permissions of every kit, warp and minimum rank (`kit.<kit>`, `warp.usar.<name>`, `rank.<id>`) show in LuckPerms autocomplete at
  boot and as soon as the item is created.

## 1.5.0 — Português
- O saldo aparece no placar e em qualquer texto mesmo **sem o PlaceholderAPI**: os placeholders `%imperiumessentials_saldo%`,
  `_saldo_formatado`, `_saldo_inteiro`, `_canal` e `_status` agora entram no motor de placeholders do ImperiumCore 1.5.2+ e, se o
  BetterScoreBoard estiver instalado, também no registro próprio dele (antes o placar mostrava `%imperiumessentials_saldo%` cru).
  Os nomes antigos do EssentialsPlus (`%essentialsplus_player_balance%`) chegam ao mesmo saldo.
- Antispam único do servidor (módulo Filtro do ImperiumCore) em todos os canais do chat: ritmo e repetição parecida (letra, acento ou
  caixa trocados), sempre pela conta do jogador — nunca pelo IP.
- Todas as permissões aparecem no autocompletar do LuckPerms desde o boot (o plugin as registra sozinho).
- Exige ImperiumCore 1.5.2+.

## 1.5.0 — English
- The balance shows on the scoreboard and in any text even **without PlaceholderAPI**: the `%imperiumessentials_saldo%`,
  `_saldo_formatado`, `_saldo_inteiro`, `_canal` and `_status` placeholders now go into the ImperiumCore 1.5.2+ placeholder engine and,
  if BetterScoreBoard is installed, into its own registry too (before, the scoreboard showed the raw `%imperiumessentials_saldo%`).
  Old EssentialsPlus names (`%essentialsplus_player_balance%`) reach the same balance.
- The server's single antispam (ImperiumCore Filter module) on every chat channel: rate and near-duplicate messages (changed letters,
  accents or case), always by player account — never by IP.
- Every permission shows in LuckPerms autocomplete from boot (the plugin registers them itself).
- Requires ImperiumCore 1.5.2+.

## 1.4.7 — Português
- Banco de dados opcional de verdade: chave `banco.ligado` (padrão `false`, só arquivos); config de versão anterior decide sozinho
  na partida e mantém o que já usava.
- Exige ImperiumCore 1.4.3+.
- Funciona num servidor sem o VaultUnlocked (antes a conferência do provedor podia impedir a partida).
- Já incluído: Menu do Reino (`/painel`, F9) aberto a outros mods, economia segura com operação única, Chat do Reino, teleportes,
  kits com editor no jogo (`/kitadm`), punições, lista numa tecla, opção de esconder jogadores do mapa e da bússola, auditoria
  central, todas as opções editáveis no jogo pelo painel do ImperiumCore e textos em pt-BR e en-US.
- **1.4.7:** moeda configurável: valores com o `economia.simbolo` do config (fábrica `$`, nome `Moeda`/`Moedas`) e os separadores do ImperiumCore 1.4.4+; `/essadm status` e `recarregar` no idioma de quem pede; níveis, prefixo e `mundosSoPortal` de fábrica genéricos.

## 1.4.7 — English
- Truly optional database: `banco.ligado` key (default `false`, files only); a config from an older version decides on its own at
  startup and keeps what it used.
- Requires ImperiumCore 1.4.3+.
- Works on a server without VaultUnlocked (the provider check could previously stop the startup).
- Already included: Realm Menu (`/painel`, F9) open to other mods, safe economy with single-use operations, Realm Chat, teleports,
  kits with an in-game editor (`/kitadm`), punishments, player list on a key, option to hide players from the map and compass,
  central audit, every option editable in game through the ImperiumCore panel and pt-BR and en-US texts.
- **1.4.7:** configurable currency: amounts use the config `economia.simbolo` (factory `$`, name `Moeda`/`Moedas`) and the ImperiumCore 1.4.4+ separators; `/essadm status` and `reload` in the requester's language; generic factory levels, prefix and `mundosSoPortal`.

### Versões anteriores / Previous versions
- 1.4.5 — primeira versão de `banco.ligado` / first version of `banco.ligado`.
- 1.4.4 — opções no painel de configurações do ImperiumCore 1.4+ / options in the ImperiumCore 1.4+ settings panel.
- 1.4.3 — esconder jogadores do mapa e da bússola; códigos estáveis no VaultUnlocked / hide players from map and compass; stable VaultUnlocked codes.
- 1.4.1–1.4.2 — revisão de segurança da economia / economy security review.
- 1.4.0 — auditoria central, operação única, modo seguro / central audit, single-use operations, safe mode.
- 1.3.0 — Menu do Reino e telas / Realm Menu and screens.
- 1.2.0 — editor de kits no jogo / in-game kit editor.
- 1.0.0–1.1.x — economia, chat, lista, teleportes, punições / economy, chat, list, teleports, punishments.
