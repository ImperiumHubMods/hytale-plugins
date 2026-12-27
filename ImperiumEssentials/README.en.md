![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumEssentials-1.9.1)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumessentials)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumEssentials — economy, chat, teleports, kits, Realm Menu and staff panel

> Version 1.9.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
ImperiumEssentials bundles in one plugin what a server uses every day: **money**, **chat with channels**, **teleports** (homes, warps,
`/tpa`, `/back`), **private messages and mail**, **kits** (with an in-game editor), **punishments**, a **player list** on a key and a
**staff panel**.

Everything lives in one menu, the **Realm Menu** (`/painel` or the **F9** key). It is also open to other mods: ImperiumHub plugins and
several well-known mods show up in it on their own, and any server owner can add commands without coding.

The economy is its own and safe: every transaction is written to disk before it happens, nothing duplicates or disappears, and with
VaultUnlocked installed it becomes the whole server's economy (shops and other mods share the same balance). Without VaultUnlocked it
works the same way, through the plugin's own commands and screens.

It coexists with **EssentialsPlus**: it only takes over a command EssentialsPlus left free (`disabledCommands`) and accepts the same
`essentialsplus.*` nodes, so nothing becomes more open than before.

## Features
- **Realm Menu:** player card (rank, balance, session time and whatever other mods add), favorites (up to 6), recently used, category
  cards with notice badges ("2 requests", "1 ready"), search by name or command.
- **Open to other mods:** Java API (`br.com.imperiumhub.essentials.api.MenuReino`, optional dependency), JSON compatibility profiles
  (`compat/` folder) and `menu-extras.json` (add a command with no code). A locked option shows greyed out with the reason; staff
  options are invisible to non-staff.
- **Economy** in cents, with a daily ledger, account snapshot every 30 s, crash recovery and a lock if the files are unreadable.
  `/pagar` with confirmation above a value, daily limit per level and a "block incoming payments" switch. Ranking.
- **Realm Chat:** General, Local (by distance), Trade (`$msg`) and Staff (`#msg`) channels, names colored by rank/VIP, clan tag,
  mentions with sound and color, anti-repeat, anti-caps, `/ignorar` and a daily log. Player messages are never interpreted (no
  injected colors, links or placeholders).
- **Player list** on a hold key (F6 by default), `/lista` on screen, away/busy/free status and name color in the native list (P key).
- **Players on the map:** option to hide (default) or show other players' positions on the map and compass; staff with the permission
  always see everyone. Changes instantly by command or panel. Also works with the BetterMap radar.
- **Teleports:** homes, warps (permission per warp), `/back` (last teleport or death), `/tpa` and `/tpahere` with a stand-still delay
  and cooldown; closed worlds and "portal-only" worlds.
- Private messages, quick reply, social spy and player mail.
- Mute, temporary ban, kick and punishment history (only administrators can punish staff).
- **Kits** in the EssentialsPlus format (all or nothing), first-join kit and preview; **in-game kit editor** (`/kitadm`): items taken
  from your inventory, cooldown, minimum rank, permission, money and crate keys.
- Nickname (always with `~`), real name, last seen, `/whois`, `/near`, `/heal` with cooldown, `/god`, `/fly`, `/clearchat`, `/afk`.
- **Perks per level and VIP** (`vantagens.json`): daily `/pagar` limit, chat cooldown, message and name color.
- PlaceholderAPI placeholders: `%imperiumessentials_saldo%`, `_saldo_formatado`, `_saldo_inteiro`, `_canal`, `_status`.
- Full Portuguese (default) and English; each player sees their game language.
- Every `config.json` and `vantagens.json` option editable in game with ImperiumCore 1.4+.

## Screens
Entry: `/painel` (alias `/essmenu`; `/ess` and `/essentials` only without EssentialsPlus) or the **F9** key (change it in Settings ›
Controls). **Realm Menu** categories: Teleport · Kits and rewards · Money and trade · Land and homes · Adventure and events · Character
and progression · Mail and messages · Players · My profile · Other mods · Staff. A category with no visible option is hidden; Staff
only shows for players with some staff permission.

Essentials' own screens:
- **Teleport › Teleport** (`/home`, `/warp` or `/tpa` with no argument): homes (go, delete, set here), warps, tpa requests
  (accept/deny), go to someone or call them here, return to the last place.
- **Kits and rewards › Kits** (`/kit` with no argument): what each kit gives, cooldown and a Claim button.
- **Money and trade › Wallet** (`/dinheiro`): balance, recent transactions, ranking and Pay.
- **Mail and messages › Mail** (`/mail` with no argument) and **Private message**.
- **Players › Who is online** (`/lista`).
- **My profile:** status, nickname, block payments and teleport requests.
- **Staff › Panel** (`/essadm`): Economy, Chat, Players (includes the players-on-map option), Perks and Health tabs.
- **Staff › Punishments** (mute, temp ban, kick, undo, history), **Tools** (spy, god mode, fly, clear chat, call everyone,
  whois/seen), **Kit editor** (`/kitadm`: Kits · Edit · New kit · Log tabs), **Warps** (create/delete) and **Status** (with reload).

Every screen follows the same layout: breadcrumb at the top (Home › Category › Screen), tabs, **Back**, **Home**, pages and a footer
confirmation before any dangerous action. A screen runs the **same** code as the command: permissions are identical and every click is
checked again. A command still owned by EssentialsPlus is hidden from the screen.

## Commands
Commands marked with * are only registered if EssentialsPlus is not installed or has the command in `disabledCommands`. `/msg`, `/r`,
`/mail`, `/mute` and `/unmute` go together: either all five belong to this plugin or none does. Economy commands only exist with the
economy on (see Configuration). `essentialsplus.*` nodes are also granted by `imperiumessentials.admin`.

### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /painel (`/essmenu`; `/ess`, `/essentials` without EssentialsPlus) | `/painel` | Opens the Realm Menu (also on F9) | free | Screen |
| /money (`/saldo`) | `/money` | Shows your balance | free | Chat |
| /money top | `/money top` | Richest players | free | Chat |
| /dinheiro (`/carteira`) | `/dinheiro` | Wallet: balance, transactions, ranking and pay | free | Screen |
| /pagar (`/pay`) | `/pagar <nick> <amount>` | Pays another player | free | Chat |
| /pagar confirmar | `/pagar confirmar` | Confirms a large payment | free | Chat |
| /pagar bloquear | `/pagar bloquear` | Toggles receiving payments | free | Chat |
| /canal | `/canal <geral\|local\|comercio\|equipe>` | Sets your default chat channel | free (staff: `imperiumessentials.chat.equipe`) | Chat |
| /g, /l, /cm | `/g <message>` | Speaks once in General, Local or Trade | free | Chat |
| /eu | `/eu <message>` | Action message in General | free | Chat |
| /ignorar (`/ignore`¹) | `/ignorar <nick\|lista>` | Ignores/unignores someone or shows the list (requires LuckPerms) | free | Chat |
| /chamarequipe | `/chamarequipe <message>` | Calls staff | free | Chat |
| /lista (`/quem`; `/list`, `/online`, `/who`, `/playerlist`¹) | `/lista` | Online players | free | Screen (console: Chat) |
| /status | `/status <ausente\|ocupado\|livre>` | Your status in the list | free | Chat |
| /msg* (`/tell`, `/w`, `/pm`, `/whisper`, `/mensagem`) | `/msg <nick> <message>` | Private message | `essentialsplus.msg` | Chat |
| /r* (`/reply`, `/responder`) | `/r <message>` | Replies to the last message | `essentialsplus.msg` | Chat |
| /mail* (`/correio`) | `/mail` · `/mail ler` · `/mail enviar <nick> <message>` (`send`) · `/mail limpar` (`clear`) | Player mail; no argument opens the screen | `essentialsplus.mail` (send: `essentialsplus.mail.send`) | Screen or Chat |
| /home* (`/casa`) | `/home [name]` | Goes to a home; no name opens the screen | `essentialsplus.home.self` | Screen or Chat |
| /homes* (`/casas`) | `/homes` | Lists your homes | `essentialsplus.homes` | Chat |
| /sethome* (`/definircasa`) | `/sethome [name]` | Sets a home | `essentialsplus.sethome` | Chat |
| /delhome* (`/apagarcasa`) | `/delhome <name>` | Deletes a home | `essentialsplus.delhome` | Chat |
| /warp* | `/warp [name]` | Goes to a warp; no name opens the screen | `essentialsplus.warp.self` + access to the warp | Screen or Chat |
| /warps* | `/warps` | Lists warps | `essentialsplus.warps` | Chat |
| /back* (`/voltar`, `/return`) | `/back` | Returns to the last teleport or death | `essentialsplus.back.self` + `essentialsplus.back.self.<type>` | Chat |
| /tpa* (`/tpask`, `/teleportask`) | `/tpa [nick]` | Asks to go to someone; no nick opens the screen | `essentialsplus.tpa` | Screen or Chat |
| /tpahere* (`/tpaqui`) | `/tpahere <nick>` | Asks someone to come to you | `essentialsplus.tpahere` | Chat |
| /tpaaccept* (`/tpaccept`, `/tpyes`, `/tpaceitar`) | `/tpaaccept [nick]` | Accepts a request | `essentialsplus.tpaaccept` | Chat |
| /tpadeny* (`/tpdeny`, `/tpno`, `/tprecusar`) | `/tpadeny [nick]` | Denies a request | `essentialsplus.tpadeny` | Chat |
| /tpatoggle* (`/tpabloquear`) | `/tpatoggle` | Toggles receiving requests | `essentialsplus.tpa` | Chat |
| /kit* | `/kit [kit]` | Claims a kit; no name opens the screen | kit access (see Permissions) | Screen or Chat |
| /kitlist* (`/kits`) | `/kitlist` | Lists kits and the state of each | `essentialsplus.kit.self` | Chat |
| /kitver* (`/kitprevia`) | `/kitver <kit>` | Shows a kit's contents | `essentialsplus.kit.self` | Chat |
| /nick* (`/apelido`) | `/nick <nickname>` | Sets a nickname (always with `~`) | `essentialsplus.nick.self` or `imperiumessentials.nick` | Chat |
| /realname* (`/nomereal`) | `/realname <nickname>` | Shows the real name | `essentialsplus.realname` | Chat |
| /seen* (`/visto`) | `/seen <nick>` | When the player was last seen | `essentialsplus.seen` | Chat |
| /near* (`/perto`, `/nearby`) | `/near` | Nearby players | `essentialsplus.near` | Chat |
| /heal* (`/curar`) | `/heal` | Heals (with cooldown; not in combat) | `essentialsplus.heal.self` | Chat |
| /afk* (`/ausente`) | `/afk` | Marks you as away | `essentialsplus.afk.self` | Chat |

¹ The alias is only added if EssentialsPlus freed the command that owns it.

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /essadm | `/essadm` | Staff panel (Economy, Chat, Players, Perks, Health) | `imperiumessentials.admin` | Screen (console: Chat) |
| status | `/essadm status` | Plugin summary (economy only for console or `eco.ver`/`eco.admin`) | `imperiumessentials.admin` | Chat |
| recarregar | `/essadm recarregar` | Reloads config, perks, texts, groups, menu and database | `imperiumessentials.admin` | Chat |
| jogadoresnomapa (`playersonmap`) | `/essadm jogadoresnomapa <ligar\|desligar\|status>` | Shows or hides other players' positions on the map and compass, for everyone, instantly (saved) | `imperiumessentials.admin` | Chat |
| teste | `/essadm teste <args>` | Test tools (only with `permitirTestes = true`) | `imperiumessentials.admin` | Chat |
| /money ver | `/money ver <nick>` | Another player's balance | `imperiumessentials.eco.ver` | Chat |
| /money add / remove / set | `/money add <nick> <amount> [reason\|op=<ref>]` | Changes a balance | `imperiumessentials.eco.admin` | Chat |
| /money razao | `/money razao <nick\|*> [day]` | Ledger for the day (default: today) | `imperiumessentials.eco.admin` | Chat |
| /eq (`/adminchat`, `/a`¹) | `/eq <message>` | Speaks in the Staff channel | `imperiumessentials.chat.equipe` | Chat |
| /anunciar (`/broadcast`, `/bc`, `/alert`¹) | `/anunciar <message>` | Broadcast to everyone | `imperiumessentials.chat.anunciar` | Chat |
| /socialspy* (`/espiao`, `/sspy`) | `/socialspy` | Sees private messages | `imperiumessentials.espiao` | Chat |
| /mute* (`/silenciar`, `/silence`) | `/mute <nick> <time> [reason]` | Mutes | `imperiumessentials.silenciar` | Chat |
| /unmute* (`/dessilenciar`) | `/unmute <nick>` | Unmutes | `imperiumessentials.silenciar` | Chat |
| /tempban* (`/banirtempo`) | `/tempban <nick> <time> <reason>` | Temporary ban | `imperiumessentials.punir` | Chat |
| /untempban* (`/desbanir`) | `/untempban <nick>` | Lifts the ban | `imperiumessentials.punir` | Chat |
| /expulsar | `/expulsar <nick> <reason>` | Kicks from the server | `imperiumessentials.punir` | Chat |
| /historico (`/punicoes`) | `/historico <nick>` | Punishment history | `imperiumessentials.punir` | Chat |
| /setwarp* (`/definirwarp`) | `/setwarp <name>` | Creates or moves a warp | `imperiumessentials.warp.admin` | Chat |
| /delwarp* (`/apagarwarp`) | `/delwarp <name>` | Deletes a warp | `imperiumessentials.warp.admin` | Chat |
| /tpahereall* | `/tpahereall` | Asks everyone to come to you | `imperiumessentials.tpa.todos` | Chat |
| /kit* (to another) | `/kit <kit> <nick>` | Gives a kit to another player, no cooldown | `imperiumessentials.admin` | Chat |
| /kitadm (`/editorkits`, `/kitsadm`) | `/kitadm` or `/kitadm <action> <kit> [value]` | Kit editor (screen; same actions from the console) | `imperiumessentials.kits.admin` | Screen or Chat |
| /whois* | `/whois <nick>` | Player details (balance only with `eco.ver`) | `imperiumessentials.admin` | Chat |
| /god* (`/deus`, `/godmode`) | `/god` | Invulnerability | `imperiumessentials.admin` | Chat |
| /fly* (`/voar`) | `/fly` | Flight | `imperiumessentials.admin` | Chat |
| /clearchat* (`/limparchat`, `/cc`) | `/clearchat` | Clears chat (except for staff) | `imperiumessentials.admin` | Chat |

`/kitadm` console actions: `lista`, `ver`, `criar`, `item`, `limpar`, `espera`, `rank`, `permissao`, `titulo`, `dinheiro`, `chave`,
`apagar` (`/kitadm apagar <kit> confirmar`).

### Teleport, Server and Staff (1.7.0)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /spawn | `/spawn` or `/spawn <name>` | Go to spawn (group → world → main); with a name, send another player | open · other: `imperiumessentials.spawn.outro` | Chat |
| /setspawn | `/setspawn <principal\|primeira\|mundo\|grupo> [name]` | Set a spawn here | `imperiumessentials.spawn.admin` | Chat |
| /delspawn | `/delspawn <type> [name]` | Delete a spawn | `imperiumessentials.spawn.admin` | Chat |
| /spawns | `/spawns` | List spawns | `imperiumessentials.spawn.admin` | Chat |
| /tp | `/tp <name>`, `/tp <name> <name>`, `/tp <x> <y> <z>` | Staff teleport (always logged) | `imperiumessentials.tp` | Chat |
| /tphere (`/trazer`) | `/tphere <name>` | Bring a player | `imperiumessentials.tp` | Chat |
| /tpall (`/trazertodos`) | `/tpall` and `/tpall confirmar` | Bring everyone (asks for confirmation) | `imperiumessentials.tp.todos` | Chat |
| /back <type> | `/back death\|home\|spawn\|teleport\|tpa\|warp\|world` | Return to the last place of that type | per type (see Permissions) | Chat |
| /essmigrar | `/essmigrar detectar\|simular\|aplicar\|forcar` | Migrate EssentialsPlus and AdminUI | `imperiumessentials.admin` or console | Chat |
| /regras (`/rules`) | `/regras` | Server rules | open | Chat |
| /discord | `/discord` | Server Discord text | open | Chat |
| /motd | `/motd` | Welcome message | open | Chat |
| /modlist (`/mods`) | `/modlist` · `/modlist esconder\|mostrar <name>` | Server mods; admins hide items | open · admin: `imperiumessentials.modlist.admin` | Screen or Chat |
| /admin | `/admin` or `/admin <alias>` | Staff screens index (AdminUI aliases work) | `imperiumessentials.equipe` | Screen or Chat |

## Permissions
| Node | Who should have it | What it grants | Package |
|---|---|---|---|
| `imperiumessentials.admin` | Administrators | Panel, `/god`, `/fly`, `/clearchat`, `/whois`, kit to others, no teleport/heal delay, bypasses limits and every `essentialsplus.*` node | admin |
| `imperiumessentials.mapa.vertodos` | Staff | Sees every player on the map and compass even when the option is off | moderador |
| `imperiumessentials.eco.admin` | Administrators | `/money add/remove/set/razao` | admin |
| `imperiumessentials.eco.ver` | Staff | `/money ver` and balance in `/whois` | moderador |
| `imperiumessentials.chat.equipe` | Staff | Staff channel (`/eq`, `#msg`) and seeing vanished players in the list | moderador |
| `imperiumessentials.chat.anunciar` | Staff | `/anunciar` | moderador |
| `imperiumessentials.espiao` | Moderators | `/socialspy` and seeing vanished players in `/msg` | moderador |
| `imperiumessentials.silenciar` | Moderators | `/mute`, `/unmute` | moderador |
| `imperiumessentials.punir` | Moderators | `/tempban`, `/untempban`, `/expulsar`, `/historico` | moderador |
| `imperiumessentials.warp.admin` | Administrators | `/setwarp`, `/delwarp` | admin |
| `imperiumessentials.warp.usar.<nome>` | Players | Use the warp (if `warpsAbertos = false`) | jogador |
| `imperiumessentials.warp.usar.*` | Players | Use every warp (if `warpsAbertos = false`) | jogador |
| `imperiumessentials.tpa.todos` | Staff | `/tpahereall` | moderador |
| `imperiumessentials.spawn.admin` | Admins | `/setspawn`, `/delspawn`, `/spawns` | admin |
| `imperiumessentials.spawn.outro` | Staff | `/spawn <name>` | moderador |
| `imperiumessentials.tp` | Staff | `/tp`, `/tphere` | moderador |
| `imperiumessentials.tp.todos` | Admins | `/tpall` | admin |
| `imperiumessentials.voltar.morte` | VIP | `/back death` (return to death location) | jogador |
| `imperiumessentials.voltar.<type>` | Players | `/back <type>` (home, spawn, teleport, tpa, warp, world; the EP node `essentialsplus.back.self.<type>` also works) | jogador |
| `imperiumessentials.teleporte.gratis` | VIP/Staff | No teleport cost when charging (Core `teleporte.cobrar`) is on | jogador |
| `imperiumessentials.migrar` | Admins | `/essmigrar` (also requires `imperiumessentials.admin`) | admin |
| `imperiumessentials.equipe` | Staff | `/admin` (each screen checks its own permission) | moderador |
| `imperiumessentials.modlist.admin` | Admins | `/modlist esconder\|mostrar` | admin |
| `imperiumessentials.afk.isento` | Staff/VIP | Never auto-marked "away" (there is no AFK kick) | jogador |
| `imperiumessentials.equipe.ban` | Moderator | `/equipe ban|tempban|unban|bans` — NATIVE ban by name (account, never IP); undo only own bans or by non-staff authors | moderador |
| `imperiumessentials.equipe.whitelist` | Moderator | `/equipe whitelist add|remover|lista` (on/off admin only) | moderador |
| `imperiumessentials.equipe.backup` | Admin | `/equipe backup` and `criar` (delete, frequency and retention admin only) | admin |
| `imperiumessentials.equipe.estatisticas` | Staff | `/equipe tps` — CPU, memory, uptime, TPS/MSPT per world | moderador |
| `imperiumessentials.equipe.matar` · `.matartodos` | Moderator · Admin | Kill a player · kill all (with confirmation) | moderador · admin |
| `imperiumessentials.equipe.modo` · `.modelo` | Admin | Game mode · model/skin of a player | admin |
| `imperiumessentials.equipe.inventario` · `.inventario.mexer` | Moderator · Admin | See the inventory (read only) · edit it | moderador · admin |
| `imperiumessentials.equipe.invisivel` · `.invisivel.outro` | Staff · Admin | Vanish (Core P22) self · others | moderador · admin |
| `imperiumessentials.equipe.bastao` | Staff | `/bastao` and the Admin Staff clicks (checked on every click) | moderador |
| `imperiumessentials.botao.<nome>` · `.botoes.admin` · `.botoes.servidor` | Owner's choice · Admin · owner | Press an admin button · all · the "as server" part (if the owner enabled it) | jogador · admin · admin |
| `imperiumessentials.kit.<kit>` | Players | Claim the kit | jogador |
| `imperiumessentials.kits.admin` | Administrators | `/kitadm` kit editor (every click on the screen is checked again) | admin |
| `imperiumessentials.rank.<id>` | Per rank | Kits with a minimum rank (each rank's group gets its own; higher ranks inherit) | jogador |
| `imperiumessentials.nick` | Players/VIP | `/nick` | jogador |
| `imperiumessentials.fora` | Staff | Hidden from `/money top` | moderador |
| `imperiumessentials.vip` | VIP | VIP perks (`vantagens.json`) | jogador |
| `imperiumessentials.nivel.<level>` | Per rank | Level perks (`vantagens.json`) | jogador |
| `essentialsplus.msg` | Players | `/msg` and `/r` (same node as EssentialsPlus) | jogador |
| `essentialsplus.mail` | Players | `/mail` | jogador |
| `essentialsplus.mail.send` | Players | `/mail enviar` | jogador |
| `essentialsplus.home.self` | Players | `/home` | jogador |
| `essentialsplus.homes` | Players | `/homes` | jogador |
| `essentialsplus.sethome` | Players | `/sethome` | jogador |
| `essentialsplus.sethome.limit.<N>` | Players/VIP | Number of homes (`.infinite` = no limit) | jogador |
| `essentialsplus.delhome` | Players | `/delhome` | jogador |
| `essentialsplus.warps` | Players | `/warps` | jogador |
| `essentialsplus.warp.self` | Players | `/warp` | jogador |
| `essentialsplus.warp.<nome>` | Players | Use the warp (same as `imperiumessentials.warp.usar.<nome>`) | jogador |
| `essentialsplus.back.self` | Players | `/back` | jogador |
| `essentialsplus.back.self.<type>` | Players | `/back` per type: `home`, `warp`, `tpa`, `teleport`, `death` | jogador |
| `essentialsplus.tpa` | Players | `/tpa`, `/tpatoggle` | jogador |
| `essentialsplus.tpahere` | Players | `/tpahere` | jogador |
| `essentialsplus.tpaaccept` | Players | `/tpaaccept` | jogador |
| `essentialsplus.tpadeny` | Players | `/tpadeny` | jogador |
| `essentialsplus.kit.self` | Players | `/kitlist`, `/kitver` | jogador |
| `essentialsplus.kit.<kit>` | Players | Claim the kit (same as `imperiumessentials.kit.<kit>`) | jogador |
| `essentialsplus.nick.self` | Players | `/nick` | jogador |
| `essentialsplus.realname` | Players | `/realname` | jogador |
| `essentialsplus.seen` | Players | `/seen` | jogador |
| `essentialsplus.near` | Players | `/near` | jogador |
| `essentialsplus.heal.self` | Players | `/heal` | jogador |
| `essentialsplus.afk.self` | Players | `/afk` | jogador |

**Kit access:** `essentialsplus.kit.<kit>` or `imperiumessentials.kit.<kit>`, **or** the kit's minimum rank
(`imperiumessentials.rank.<id>`), **or** the extra permission set in the editor. A new kit is staff-only until it gets a rank or a
permission.

## Configuration
Folder: `mods/ImperiumHub_ImperiumEssentials/`. Reload: `/essadm recarregar`.

**config.json — general**

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Language for the console and players with an unrecognized language |
| `idiomaDoJogador` | `true` | Each player sees their game language (`false` = everyone uses `idioma`) |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for ledger days and dates |
| `prefixo` | `&6[Servidor] &r` | Message prefix |
| `permitirTestes` | `false` | Enables `/essadm teste` (keep `false`) |
| `banco.ligado` | `false` | Turns on the database copy (see Database) |
| `curaMinutos` | `20` | `/heal` cooldown (staff: none) |
| `kitPrimeiroLogin` | `inicial` | Kit given once on first join (if a kit with that name exists) |
| `mapa.mostrarJogadores` | `false` | Shows other players' positions on the map and compass (admins change it in game; saved) |
| `gruposEquipe` | `dono`, `admin`, `moderador`, `staff` | Groups treated as staff in the list and name |

**economy**

| Key | Default | What it does |
|---|---|---|
| `economia.ligada` | `true` | Turns the economy on (only active if EssentialsPlus has its own economy off) |
| `economia.nomeMoeda` / `nomeMoedaPlural` | `Moeda` / `Moedas` | Currency name |
| `economia.simbolo` | `$` | Symbol |
| `economia.saldoInicial` | `0.0` | Balance given once on first join (0 to 1 billion) |
| `economia.minimoPagar` | `1.0` | Smallest `/pagar` amount |
| `economia.confirmarAcima` | `10000.0` | Above this `/pagar` asks for confirmation (30 s) |
| `economia.segundosEntrePagamentos` | `3` | Delay between two `/pagar` (0–60) |
| `economia.segundosFoto` | `30` | Account snapshot interval (5–600) |
| `economia.espelho` | `true` | Copies accounts and transactions to the database (only with `banco.ligado = true`) |
| `economia.segundosEspelho` | `10` | Database copy interval (3–600) |
| `economia.tamanhoTop` | `10` | `/money top` size (3–50) |
| `economia.ultimosPorConta` | `30` | Transactions kept per account for the screen (5–200) |

**chat**

| Key | Default | What it does |
|---|---|---|
| `chat.ligado` | `true` | Turns Realm Chat on |
| `chat.formato` | `{canal}{cla}{vip}{titulo} &f{nick}&7: ` | Line format (accepts PlaceholderAPI; only the format is interpreted) |
| `chat.raioLocal` | `100` | Local channel radius (5–1000) |
| `chat.maxCaracteres` | `256` | Maximum message length (20–512) |
| `chat.segundosRepeticao` | `30` | Anti-repeat window |
| `chat.maxMaiusculas` | `0.7` | Maximum uppercase fraction (messages with 8+ letters) |
| `chat.maxMencoes` | `3` | Mentions per message (0–10) |
| `chat.somMencao` | `SFX_Sleep_Notification` | Mention sound |
| `chat.corMencao` | `#FFD84A` | Mention color |
| `chat.registrar` | `true` | Daily log in `logs/chat-AAAA-MM-DD.log` |
| `chat.canais.geral` / `local` / `comercio` / `equipe` | `""` / `&a[L] ` / `&e[$] ` / `&d[Equipe] ` | Tag of each channel |
| `chat.canais.corComercio` / `corEquipe` / `corLocal` | `#FFE9A6` / `#F5B8FF` / `#C8F5C8` | Message color of each channel |

**list, teleport, mail**

| Key | Default | What it does |
|---|---|---|
| `lista.ligada` | `true` | Turns the key list on |
| `lista.acaoTecla` | `ImperiumEssentials_Lista` | Input action used by the key |
| `lista.corNaListaNativa` | `true` | Name color in the native list (P key) |
| `lista.maxLinhasHud` | `24` | Lines of the on-screen list (5–40) |
| `discord.nomeCompleto` | `false` | Reserved (does nothing in this version) |
| `teleporte.esperaSegundos` | `3` | Stand-still time before teleporting (0–30; staff: 0) |
| `teleporte.intervaloSegundos` | `10` | Cooldown between teleports (0–600) |
| `teleporte.tpaSegundos` | `60` | `/tpa` request lifetime (10–600) |
| `teleporte.casasPadrao` | `1` | Homes for players without `essentialsplus.sethome.limit.<N>` (0–50) |
| `teleporte.voltarNaMorte` | `true` | `/back` goes to the death spot |
| `teleporte.warpsAbertos` | `false` | Warps open to everyone (otherwise each warp needs a permission) |
| `teleporte.mundosSoPortal` | *(empty)* | Worlds you can only leave through a portal (example; replace with yours or leave empty) |
| `teleporte.mundosFechados` | `instance`, `tempo`, `masmorra`, `espacos` | Name prefixes of worlds with no teleport, homes or `/back` |
| `correio.maxPorJogador` | `50` | Letters kept per player (1–200) |
| `correio.segundosEntreCartas` | `60` | Delay between letters (0–3600) |

**vantagens.json:** a `padrao` level + a `niveis[]` list (each with `id`, `nome`, `permissao`, `pagarPorDia`, `esperaChat`,
`corMensagem`, `corNome`), a `vip` block (`permissao` = `imperiumessentials.vip`, `bonusPagar` 0.5, `esperaChat` 1.0, `corMensagem`,
`corNome`) and an `equipe` block (`permissao` = `imperiumessentials.admin`: no limit and no cooldown). The best value among the
player's levels applies; VIP stacks on top. The factory levels (`iniciante`, `aprendiz`, `veterano`, `elite`, `mestre`,
`heroi`, `lenda`, `prestigio`, node `imperiumessentials.nivel.<id>`) are an example: rename them or replace them with your
server's ranks. `corNome` accepts: `Red`, `Ember`, `LegendaryGold`, `Sunlit`, `KweebecGreen`, `Teal`, `Sky`, `Orchid`, `Rose`, `Violet`,
`Azure` or empty.

**Menu:** `menu-extras.json` (add commands to the menu; `desligar` hides options or profiles) and `compat/*.json` (community
compatibility profiles). **Kits:** `kits/*.json` (EssentialsPlus format plus the editor fields `titulo`, `rank`, `permissao`); deleted
kits go to `kits/apagados/`. **Data:** `dados/contas.json`, `dados/razao/*.jsonl`, homes, warps, mail, punishments, kit usage,
nicknames, ignore lists and `menu-jogadores/` (favorites). **Texts:** `idiomas/`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` and `vantagens.json` option is editable in game on the **Realm Menu › Staff ›
Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar` or `imperiumcore.config.editar.imperiumessentials`):
current value, default, range and description; the value is validated by the plugin's own config class, the previous file becomes
`.bak`, the plugin reloads instantly and every change goes to the audit log. The database connection (which has a password) never
appears on screen.

This plugin's permissions show up in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumessentials`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Since this version requires ImperiumCore 1.4.3+, the panel is always available; editing `config.json` by hand and using
`/essadm recarregar` also works.

## Database (optional)
The plugin works in two modes, chosen by `banco.ligado` in `config.json`:
- **No database — `false` (factory default):** everything stays in the plugin folder's files. Economy, ledger, kits, screens,
  ranking, single-use operations and auditing (ImperiumCore's local journal) work normally. Nothing tries to connect.
- **With a database — `true` (MariaDB/MySQL):** besides the files, the plugin copies accounts and every economy transaction
  (`ess_conta`, `ess_movimento`) and kits (`ess_kit`, `ess_kit_uso`, `ess_kit_log`) to the database — useful for a website, panel or
  backup. The **file remains the source of truth**: a database outage does not stop the game, the queue waits and is resent when it
  comes back, and resending never duplicates.

To turn it on: fill in the `banco` block in `config.json` (`host`, `porta`, `base`, `usuario`, `senha`), set `"ligado": true` and use
`/essadm recarregar` (or restart). The plugin does not create the tables: the SQL schema comes in the download package. To turn it
off: `"ligado": false`. The startup log says whether the database is on.

**Upgrading from an older version:** without the `ligado` key, the plugin decides once at startup — on if a connection was already
filled in, otherwise off — and writes the value to the file. Nothing changes for those already using a database.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.

**Integrates with (optional — works without)**
- **VaultUnlocked** — the economy becomes the whole server's (shops and other mods share the same balance). Without it, only
  Essentials' commands and screens move money.
- **LuckPerms** — groups, ranks, per-rank/VIP perks and `/ignorar` (without LuckPerms, `/ignorar` refuses).
- **PlaceholderAPI** — placeholders in the chat format and the `%imperiumessentials_…%` expansion.
- **EssentialsPlus** — coexistence: only takes over the commands it frees in `disabledCommands`; imports kit usage times.
- **ImperiumHub plugins** — each shows up in the Realm Menu in the right category when installed: Banco, Armazém, Espaço, Terreno,
  Rankup, Missões, Tempo, Reino, Mercador, Relíquias, Frascos, História, Competição, Aventura, Clãs, Invasão, Portal (also blocks
  teleport and heal in combat), Túmulo, Geradores, Forja, Sorte, Tesouros, Votos, Vip, Guarda, Discord. None of them is required.
- **Third-party mods with a ready menu profile** (detected by their command; without the mod, the option does not appear):

| Mod | What shows up in the menu |
|---|---|
| MMOSkillTree | Character: skill tree, levels, abilities, class, mastery · Adventure: quests, achievements |
| ZiggfreedCommon | Adventure: adventure journal, event almanac · Social: party |
| RPGLeveling | Character: classes, level, points and attributes |
| SimpleClaims · WorldProtect | Land: chunk protection · automatic claim |
| Votifier | Kits and rewards: vote, claim votes, ranking |
| BetterShopAuction · Better Crates/LootBox | Money: auction · Kits: crate keys |
| BetterMap · SimpleEnchantments | Teleport: map waypoints · Adventure: enchantments |
| AdminUI · BetterModlist | Staff: admin panels · Other: mod list |

**Recommended**
- LuckPerms + VaultUnlocked + PlaceholderAPI (the base of any server) · **ImperiumVip** (VIP Pass in the menu and player card) ·
  **ImperiumGuarda** (Guard panel in the Staff category) · a character progression mod (MMOSkillTree or RPGLeveling) to fill the
  Character category.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| EssentialsPlus | Coexists (automatic) | Essentials reads EssentialsPlus' `disabledCommands` and only registers the commands it freed (`/msg`, `/r`, `/mail`, `/mute` and `/unmute` only all five together). The Essentials economy stays off while the EssentialsPlus economy is on (never two economies). `/spawn` and `/tp` always belong to Essentials. | You can keep it. To switch for good: `/essmigrar simular` and `/essmigrar aplicar` (homes, warps, spawns, kits, balances, mutes, temporary bans and more), then remove EssentialsPlus. |
| AdminUI | Replaces | Essentials has the staff index at `/admin` (with AdminUI's shortcuts), ban, whitelist, mute, backup and the admin stick. Both use the `/admin` command, and each has its own mute list that does not talk to the other. | Run `/essmigrar aplicar` (brings mutes and admin stick choices) and remove AdminUI. |
| BetterModlist | Replaces | Essentials has `/modlist` (`/mods`) with search and filters; both use the `/modlist` command. | Remove BetterModlist (there is no data to migrate). |

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.4.3+) and `ImperiumEssentials-1.4.6.jar` in `mods/`.
3. Install VaultUnlocked, LuckPerms and PlaceholderAPI (recommended).
4. If you use EssentialsPlus: turn its economy off (`economy.enabled = false`) and put in `disabledCommands` the commands this plugin
   should take over.
5. Start the server; `config.json` and `vantagens.json` are created in `mods/ImperiumHub_ImperiumEssentials/`.
6. Give the `essentialsplus.*` nodes to players and give staff the `imperiumessentials.<node>` nodes one by one (table above) — **no
   wildcard** (`*` or `imperiumessentials.*`). The OWNER level comes only from the groups in `gruposDono` (empty = nobody above admins).
7. Adjust `vantagens.json`, `teleporte.mundosSoPortal` and `teleporte.mundosFechados` to your server, through the Settings screen or
   in the file + `/essadm recarregar`.

Undo: remove the jar. Balances, ledger, homes and kits stay on disk in the plugin folder; EssentialsPlus data stays where it was.

## How to translate
Texts ship in the jar (`pt-BR` default, `en-US` complete). Each player sees their game language: pt → pt-BR, en → en-US, another code
with a community file → that file, otherwise `idioma` from `config.json`. For a new language, without recompiling:
1. `/imperiumcore idioma exportar ImperiumEssentials` → writes `mods/ImperiumHub_ImperiumEssentials/idiomas/_modelo.lang` (every
   key).
2. Copy it to `idiomas/<code>.lang` (e.g. `es-ES.lang`) and translate after the `=`, keeping the `{{markers}}`, `&` codes and `\n`.
3. `/imperiumcore idioma conferir ImperiumEssentials es-ES` → shows missing/extra keys and different markers.
4. Restart the server. A missing key falls back to the default. `/help` descriptions come from the jar (pt-BR and en-US only).

## Auditing and logs
The plugin writes to **ImperiumCore's central audit log** (browse with `/auditoria`, Realm Menu › Staff):
- `teleporte.home` / `warp` / `back` / `tpa` / `tpahere` with origin and destination; tpa requests (`.pedido`, `.aceite`, `.recusa`,
  `.bloqueio`), refused ones included.
- `casa.definir` / `mover` / `apagar` and `warp.definir` / `mover` / `apagar`, with the old and new position.
- `dinheiro.<type>` — **every** ledger transaction (pay, admin, VaultUnlocked from other plugins, starting balance) with balance before
  and after.
- `kit.entregar` (who asked, who received, items) and `admin.kit.*` (kit edits).
- `punicao.mute` / `unmute` / `tempban` / `untempban` / `expulsar`, with who applied it, duration and reason.
- `admin.god`, `admin.fly`, `admin.limparchat`, `jogador.curar`, `perfil.apelido`, `config.jogadores-mapa` (who changed it,
  before/after), `menu.acao`.
- `mensagem.privada` and `correio.enviar` / `correio.limpar`: only from whom, to whom and the **length** — never the text.

**Nothing delivered twice (single-use operations):** kits, `/pagar`, `money add/remove/set` and panel adjustments are reserved
**before** delivery and completed afterwards. A double click, two admins at once or a server crash never deliver twice. On startup,
whatever was left pending is checked against the ledger (money) or the saved usage (kit) and completed or undone — never repeated; the
rest goes to `/auditoria › Operações` for staff to decide.

**For other plugins (rewards):** `money add <nick> <amount> op=<ref>` — the same `ref` (up to 40 characters `[A-Za-z0-9_.:@-]`) never
credits twice. The command's future ends with `CreditoRecusadoException` (`money: RECUSADO…`) when nothing was credited; any other
failure, such as `CreditoIncertoException` (`money: INCERTO…`), must be treated as pending and retried only with the same `op=`. In
VaultUnlocked, every failure starts with `RECUSADO:<reason>` (nothing moved) or `INCERTO:` (may have moved; do not retry).

**Safe mode:** if the audit log stops writing, admin money and staff-given kits are blocked (with a notice). Console punishments always
apply; staff punishments are only refused if the journal is down.

**Technical log:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumEssentials/AAAA-MM-DD.jsonl`. **Panel › Health tab:** audit log state,
database, pending operations and latest warnings/errors (details only with `imperiumcore.auditoria`). The ledger
(`dados/razao/*.jsonl`), the chat log and `logs/kits-AAAA-MM-DD.log` remain.

## FAQ
- **How do I open the menu?** `/painel` or the F9 key (change it in Settings › Controls).
- **How do I hide players from the map?** They are hidden by default (`mapa.mostrarJogadores = false`). To show them: `/essadm
  jogadoresnomapa ligar` or Panel › Players tab. It applies instantly to everyone. Players with `imperiumessentials.mapa.vertodos`
  always see. Nearby players remain visible in the world — the option only covers the map and compass.
- **How do I create a kit?** `/kitadm` › New kit: name it, use "Take from inventory" (nothing leaves your inventory), choose the
  cooldown and unlock it by rank or permission. Up to 36 items; the kit gives brand-new items. An empty kit is never given.
- **Why can't a player see the kit?** New kits are staff-only. Give it a minimum rank, an extra permission or the
  `imperiumessentials.kit.<kit>` node. For `/kitlist` and `/kitver`, the player needs `essentialsplus.kit.self`.
- **How do I add my mod to the menu?** No code: a JSON in `compat/` or a line in `menu-extras.json`. With code: the `MenuReino` API
  (optional dependency).
- **The economy did not turn on. Why?** It only turns on with `economia.ligada = true` and, if EssentialsPlus is installed, with its
  economy off — two economies at once are not allowed. The reason shows in the log and in `/essadm status`.
- **Do I need VaultUnlocked?** No. Without it the economy works through Essentials' commands and screens; with it, shops and other mods
  use the same balance.
- **The server crashed during a payment. Did I lose money?** No. The transaction goes to the ledger before the balance changes; on
  startup the snapshot is completed from the ledger. If the files are unreadable, the economy stays locked until staff fix it.
- **My players can't use /home.** They need `essentialsplus.home.self` (the same nodes as EssentialsPlus).
- **A command is still owned by EssentialsPlus.** The plugin only takes over a name EssentialsPlus put in `disabledCommands`. The
  startup log lists the commands taken over and the ones left with it.
- **How do I change the list key?** In the game's control settings; the default is F6.

## Version history
- **1.9.1** (2026-12-27) — OWNER only from the `gruposDono` groups (never from a permission/wildcard); vanish does not leak in `/tphere`, `/spawn <nick>` and `/tp a b`; safe mode also when turning the whitelist off; a ban swap that fails without restoring blocks the account from joining.
- **1.9.0** (2026-12-27) — OWNER > ADMIN > moderation hierarchy (`imperiumessentials.dono`); ban swaps never leave the player unbanned; staff teleport respects closed worlds, portals, combat and vanish; `/tp x y z` with safe ground; safe mode on admin actions; mute lookup error = blocked; migrator credits only when confirmed (`--forcar` redoes) and backs up kits; chat uses the Core filter's cleaned text.
- **1.8.0** (2026-12-27) — `/equipe` (native ban/whitelist by name, backup, TPS per world, player actions, vanish, buttons) and `/bastao`.
- **1.7.0** (2026-12-26) — Essentials owns `/spawn` and `/tp` (layered and first-join spawn); `/back <type>` (death VIP-only; never into a closed world); optional teleport cost (shown = charged); EssentialsPlus and AdminUI migrator (`/essmigrar`); MOTD, rules, announcements with an audience, AFK without kicks; `/modlist`; `/admin` index; bans and mutes keep applying even if a module fails.
- **1.6.0** (2026-12-26) — isolated modules (a failing module turns off alone; the economy never goes down); whole values only, shown = debited; chat channel for other plugins (`ApiEssentials.canalDoChat`); per-kit/warp/rank permissions in autocomplete.
- **1.5.0** (2026-12-26) — balance on the scoreboard and in texts without PlaceholderAPI (ImperiumCore engine + BetterScoreBoard registry); single Filter antispam on all chat, by account; permissions in LuckPerms autocomplete. Requires ImperiumCore 1.5.2+.
- **1.4.7** (23/12/2026) — configurable currency: amounts use the config `economia.simbolo` (factory `$`, name `Moeda`/`Moedas`) and the ImperiumCore 1.4.4+ separators; `/essadm status` and `reload` in the requester's language; generic factory levels, prefix and `mundosSoPortal`.
- **1.4.6** (2026-12-23) — truly optional database: `banco.ligado` (default `false`; an old config decides on its own and keeps what it
  used); requires ImperiumCore 1.4.3+; works on a server without VaultUnlocked.
- **1.4.5** — first version of `banco.ligado` and texts without the origin server's names.
- **1.4.4** — `config.json` and `vantagens.json` options editable in the ImperiumCore 1.4+ settings panel; permissions in the catalog
  and in LuckPerms.
- **1.4.3** — option to hide other players' positions on the map and compass (`/essadm jogadoresnomapa`, panel, permission
  `imperiumessentials.mapa.vertodos`); stable `RECUSADO:`/`INCERTO:` codes in VaultUnlocked.
- **1.4.1–1.4.2** — economy security review: a write failure becomes uncertain (never undone without proof); `/money` contract fails
  closed.
- **1.4.0** — ImperiumCore central audit, single-use operations for kits/pay/admin money, safe mode, community languages, technical log
  and Health tab.
- **1.3.0** — Realm Menu (`/painel`, F9) open to other mods; teleport, kits, wallet, mail, profile, punishments, tools and status
  screens; two languages; autocomplete.
- **1.2.0** — in-game kit editor (`/kitadm`).
- **1.0.0–1.1.x** — economy, Realm Chat, key list, teleports, punishments and staff panel.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.en.md) | Player bank with statement and daily interest. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.en.md) | Chest that sells its contents at shop price. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.en.md) | Ranks and prestiges with configurable requirements. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.en.md) | Live-data holograms and server guide. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.en.md) | Timed VIP ranks (LuckPerms). |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.en.md) | Rewards for server list votes. |
