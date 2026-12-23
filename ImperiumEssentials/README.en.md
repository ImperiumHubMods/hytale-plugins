<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumEssentials — economy, chat, teleports, kits and staff panel

> Version 1.3.0 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Author: ImperiumHub

## What it does

ImperiumEssentials bundles in one plugin what a server needs every day: **money**, **chat with channels**, **teleports** (homes, warps, /tpa, /back), **private messages and mail**, **kits**, **punishments** and an in-game **staff panel**.

The economy is its own and safe: every transaction is written to disk before it happens, nothing duplicates or disappears, and it registers as a VaultUnlocked provider so shops and other plugins share the same balance. Players see balance, transactions and ranking on a screen (`/dinheiro`).

The Kingdom Chat has General, Local (by distance), Trade and Staff channels, with names colored by rank/VIP, clan tag, mentions with sound, and spam and caps protection. Player messages are never interpreted (no injected colors, links or placeholders).

It coexists with EssentialsPlus: it only takes over a command when EssentialsPlus leaves it free (`disabledCommands`), and it uses the same `essentialsplus.*` permission nodes so nothing becomes more open than before.

## Realm Menu (1.3.0)

**One menu** for everything in Essentials and in other mods: `/painel` (or the **F9** key; also `/ess` and `/essentials` when EssentialsPlus is not installed). The home page shows the **player card** (rank, balance, session time and anything other mods add), a first-time tip, **favorites** (up to 6, "Pin" button) and **recently used**, and the **categories as cards** with icon, description and notice badges ("2 requests", "1 ready", "3 new"). Every page uses the same layout: breadcrumb at the top (Home › Category › Page), **Back** (one level) and **Home**, search by name or command, pagination, and a confirmation button before any dangerous action.

- **New pages:** Teleport (homes: go, delete, set here · warps · tpa requests: accept/deny · go to someone/bring here · back to last location), Kits (what each gives, cooldown, "Claim"), Wallet with "Pay", Mail and private message, My profile (status, nickname, block payments/requests) and, for staff, Punishments (mute, temp-ban, kick, undo, history), Tools (social spy, god mode, fly, clear chat, bring everyone, whois/seen), staff Warps and Status.
- **Commands still work:** `/home home1`, `/kit starter`, `/tpa Nick`… stay as shortcuts; without arguments, `/home`, `/warp`, `/tpa`, `/mail` and `/kit` open the right page. Pages run the **same** code as the command: permissions are identical (a page never allows more).
- **Open to other mods:** Java API (optional dependency), JSON compatibility profiles (one per mod; the community can send new ones) and `menu-extras.json` (server owners add a command without code). Entries locked by rank/level show greyed out with the reason; staff entries stay invisible to non-staff. Full contract: `API-MENU.md`.
- **Two languages:** complete Portuguese (default) and English; each player sees their client's language.

## Features

- Economy in cents, with a daily ledger (`.jsonl`), account snapshot every 30 s, crash recovery and a safety lock if files are corrupted.
- `ImperiumEssentials` provider on VaultUnlocked; `/pagar` with confirmation above a value, daily limit per level and option to block incoming payments.
- `/money top` ranking, `/dinheiro` screen with balance, latest transactions and ranking.
- Chat channels (`$msg` trade, `#msg` staff), configurable format, mention with sound and color, mention limit, anti-repeat, anti-caps, `/ignorar`, daily chat log.
- Hold-to-show player list key (F6 by default, rebindable in control settings), `/lista` screen and name color in the native list (P key).
- Away/busy/available status.
- Homes, warps (per-warp permission), `/back` (last teleport or death), `/tpa` and `/tpahere` with stand-still delay and cooldown; closed worlds and "portal-only" worlds.
- Private messages, quick reply, social spy, player mail.
- Temporary mute and ban, kick and punishment history (only admins can punish staff).
- Kits in the same format as EssentialsPlus (all-or-nothing delivery), first-login kit, kit preview.
- **In-game kit editor** (`/kitadm`, 1.2.0): create and edit kits on screen — items taken from the inventory, cooldown, minimum rank, permission, money and keys — logged to file and database.
- Nickname (always prefixed with `~`), real name, last seen, `/whois`, `/near`, `/heal` with cooldown, `/god`, `/fly`, `/clearchat`, `/afk`.
- Perks per level and VIP (`vantagens.json`): daily `/pagar` limit, chat cooldown, message and name color.
- `/essadm` staff panel screen (Economy, Chat, Players, Perks tabs).
- Placeholders `%imperiumessentials_saldo%`, `_saldo_formatado`, `_saldo_inteiro`, `_canal`, `_status`.

## Commands

Teleport, messaging, kit and utility commands (marked *) are only registered if EssentialsPlus is not installed or lists the command in `disabledCommands`. `/msg`, `/r`, `/mail`, `/mute` and `/unmute` go together: either all five belong to this plugin or none. Economy commands only exist when the economy is on (see Configuration). Most command names are in Portuguese.

### Players

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/money` (`/saldo`) | `/money` | Shows your balance | free | Chat |
| `/money top` | `/money top` | Richest players ranking | free | Chat |
| `/dinheiro` (`/carteira`) | `/dinheiro` | Balance, transactions and ranking | free | Screen |
| `/pagar` (`/pay`) | `/pagar <nick> <amount>` | Pays another player | free | Chat |
| `/pagar confirmar` | `/pagar confirmar` | Confirms a large payment | free | Chat |
| `/pagar bloquear` | `/pagar bloquear` | Toggles receiving payments | free | Chat |
| `/canal` | `/canal <geral\|local\|comercio\|equipe>` | Sets your chat channel | free (staff channel needs `imperiumessentials.chat.equipe`) | Chat |
| `/g`, `/l`, `/cm` | `/g <message>` | Speaks once in General, Local or Trade | free | Chat |
| `/eu` | `/eu <message>` | Action message in General | free | Chat |
| `/ignorar` (`/ignore`¹) | `/ignorar <nick\|lista>` | Ignores/unignores someone or shows the list | free | Chat |
| `/chamarequipe` | `/chamarequipe <message>` | Calls staff | free | Chat |
| `/lista` (`/quem`; `/list`, `/online`, `/who`, `/playerlist`¹) | `/lista` | Online player list | free | Screen (console: Chat) |
| `/status` | `/status <ausente\|ocupado\|livre>` | Sets your list status (away/busy/available) | free | Chat |
| `/msg`* (`/tell`, `/w`, `/pm`, `/whisper`, `/mensagem`) | `/msg <nick> <message>` | Private message | `essentialsplus.msg` | Chat |
| `/r`* (`/reply`, `/responder`) | `/r <message>` | Replies to the last message | `essentialsplus.msg` | Chat |
| `/mail`* (`/correio`) | `/mail` · `/mail ler` · `/mail enviar <nick> <message>` (`send`) · `/mail limpar` (`clear`) | Player mail | `essentialsplus.mail` (send: `essentialsplus.mail.send`) | Chat |
| `/home`* (`/casa`) | `/home [name]` | Goes to a home | `essentialsplus.home.self` | Chat |
| `/homes`* (`/casas`) | `/homes` | Lists your homes | `essentialsplus.homes` | Chat |
| `/sethome`* (`/definircasa`) | `/sethome [name]` | Sets a home | `essentialsplus.sethome` | Chat |
| `/delhome`* (`/apagarcasa`) | `/delhome <name>` | Deletes a home | `essentialsplus.delhome` | Chat |
| `/warp`* | `/warp [name]` | Lists or goes to a warp | `essentialsplus.warps` / `essentialsplus.warp.self` + warp permission | Chat |
| `/warps`* | `/warps` | Lists warps | `essentialsplus.warps` | Chat |
| `/back`* (`/voltar`, `/return`) | `/back` | Returns to last teleport or death | `essentialsplus.back.self` + `essentialsplus.back.self.<type>` | Chat |
| `/tpa`* (`/tpask`, `/teleportask`) | `/tpa <nick>` | Asks to go to someone | `essentialsplus.tpa` | Chat |
| `/tpahere`* (`/tpaqui`) | `/tpahere <nick>` | Asks someone to come to you | `essentialsplus.tpahere` | Chat |
| `/tpaaccept`* (`/tpaccept`, `/tpyes`, `/tpaceitar`) | `/tpaaccept [nick]` | Accepts a request | `essentialsplus.tpaaccept` | Chat |
| `/tpadeny`* (`/tpdeny`, `/tpno`, `/tprecusar`) | `/tpadeny [nick]` | Denies a request | `essentialsplus.tpadeny` | Chat |
| `/tpatoggle`* (`/tpabloquear`) | `/tpatoggle` | Toggles receiving requests | `essentialsplus.tpa` | Chat |
| `/kit`* | `/kit <kit>` | Claims a kit | `essentialsplus.kit.<kit>` or `imperiumessentials.kit.<kit>` | Chat |
| `/kitlist`* (`/kits`) | `/kitlist` | Lists kits | free | Chat |
| `/kitver`* (`/kitprevia`) | `/kitver <kit>` | Shows the contents of one of your kits | free | Chat |
| `/nick`* (`/apelido`) | `/nick <nickname>` | Sets a nickname (always with `~`) | `essentialsplus.nick.self` or `imperiumessentials.nick` | Chat |
| `/realname`* (`/nomereal`) | `/realname <nickname>` | Shows the real name | free | Chat |
| `/seen`* (`/visto`) | `/seen <nick>` | When the player was last seen | free | Chat |
| `/near`* (`/perto`, `/nearby`) | `/near` | Nearby players | `essentialsplus.near` | Chat |
| `/heal`* (`/curar`) | `/heal` | Heals (with cooldown; not in combat) | `essentialsplus.heal.self` | Chat |
| `/afk`* (`/ausente`) | `/afk` | Marks you as away | free | Chat |

¹ Alias only added if EssentialsPlus freed the command that owns it.

### Administration

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/essadm` | `/essadm` | Staff panel (Economy, Chat, Players, Perks tabs) | `imperiumessentials.admin` | Screen (console: Chat) |
| `/essadm status` | `/essadm status` | Plugin summary | `imperiumessentials.admin` | Chat |
| `/essadm jogadoresnomapa` | `/essadm jogadoresnomapa <on\|off\|status>` (alias `playersonmap`) | Shows or hides other players' positions on the map and compass, for everyone, immediately (also in the panel, Players tab) | `imperiumessentials.admin` | Chat |
| `/essadm recarregar` | `/essadm recarregar` | Reloads config, perks and languages | `imperiumessentials.admin` | Chat |
| `/essadm teste` | `/essadm teste <args>` | Test accounts (only with `permitirTestes = true`) | `imperiumessentials.admin` | Chat |
| `/money ver` | `/money ver <nick>` | Another player's balance | `imperiumessentials.eco.ver` | Chat |
| `/money add` / `remove` / `set` | `/money add <nick> <amount>` | Changes a balance | `imperiumessentials.eco.admin` | Chat |
| `/money razao` | `/money razao <nick\|*> [day]` | Ledger for the day (default today) | `imperiumessentials.eco.admin` | Chat |
| `/eq` (`/adminchat`, `/a`¹) | `/eq <message>` | Speaks in the Staff channel | `imperiumessentials.chat.equipe` | Chat |
| `/anunciar` (`/broadcast`, `/bc`, `/alert`¹) | `/anunciar <message>` | Announcement to everyone | `imperiumessentials.chat.anunciar` | Chat |
| `/socialspy`* (`/espiao`, `/sspy`) | `/socialspy` | Sees private messages | `imperiumessentials.espiao` | Chat |
| `/mute`* (`/silenciar`, `/silence`) | `/mute <nick> <time> [reason]` | Mutes | `imperiumessentials.silenciar` | Chat |
| `/unmute`* (`/dessilenciar`) | `/unmute <nick>` | Unmutes | `imperiumessentials.silenciar` | Chat |
| `/tempban`* (`/banirtempo`) | `/tempban <nick> <time> <reason>` | Temporary ban | `imperiumessentials.punir` | Chat |
| `/untempban`* (`/desbanir`) | `/untempban <nick>` | Lifts the ban | `imperiumessentials.punir` | Chat |
| `/expulsar`* | `/expulsar <nick> <reason>` | Kicks from the server | `imperiumessentials.punir` | Chat |
| `/historico`* (`/punicoes`) | `/historico <nick>` | Punishment history | `imperiumessentials.punir` | Chat |
| `/setwarp`* (`/definirwarp`) | `/setwarp <name>` | Creates a warp | `imperiumessentials.warp.admin` | Chat |
| `/delwarp`* (`/apagarwarp`) | `/delwarp <name>` | Deletes a warp | `imperiumessentials.warp.admin` | Chat |
| `/tpahereall`* | `/tpahereall` | Asks everyone to come to you | `imperiumessentials.tpa.todos` | Chat |
| `/kit`* (other player) | `/kit <kit> <nick>` | Gives a kit to someone, no cooldown | `imperiumessentials.admin` | Chat |
| `/kitadm` (`/editorkits`, `/kitsadm`) | `/kitadm` or `/kitadm <action> <kit> [value]` | Kit editor (screen; same actions from the console) | `imperiumessentials.kits.admin` | Screen |
| `/whois`* | `/whois <nick>` | Player details | `imperiumessentials.admin` (balance only with `.eco.ver`) | Chat |
| `/god`* (`/deus`, `/godmode`) | `/god` | Invulnerability | `imperiumessentials.admin` | Chat |
| `/fly`* (`/voar`) | `/fly` | Flight | `imperiumessentials.admin` | Chat |
| `/clearchat`* (`/limparchat`, `/cc`) | `/clearchat` | Clears chat (except for staff) | `imperiumessentials.admin` | Chat |

## Permissions

| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumessentials.admin` | Administrators | Panel, `/god`, `/fly`, `/clearchat`, `/whois`, kit to others, no teleport/heal delay, bypasses limits and every `essentialsplus.*` node |
| `imperiumessentials.mapa.vertodos` | Staff | Sees every player on the map and compass even when the option is off |
| `imperiumessentials.eco.admin` | Administrators | `/money add/remove/set/razao` |
| `imperiumessentials.eco.ver` | Staff | `/money ver` and balance in `/whois` |
| `imperiumessentials.chat.equipe` | Staff | Staff channel (`/eq`, `#msg`) and seeing vanished players in the list |
| `imperiumessentials.chat.anunciar` | Staff | `/anunciar` |
| `imperiumessentials.espiao` | Moderators | `/socialspy` and seeing vanished players in `/msg` |
| `imperiumessentials.silenciar` | Moderators | `/mute`, `/unmute` |
| `imperiumessentials.punir` | Moderators | `/tempban`, `/untempban`, `/expulsar`, `/historico` |
| `imperiumessentials.warp.admin` | Administrators | `/setwarp`, `/delwarp` |
| `imperiumessentials.warp.usar.<name>` / `imperiumessentials.warp.usar.*` | Players | Use the warp (if `warpsAbertos = false`) |
| `imperiumessentials.tpa.todos` | Staff | `/tpahereall` |
| `imperiumessentials.kit.<kit>` | Players | Claim the kit |
| `imperiumessentials.kits.admin` | Administrators | `/kitadm` kit editor (every click on the screen is checked again) |
| `imperiumessentials.rank.<id>` | Per rank | Kits with a minimum rank (each rank's group gets its own; higher ranks inherit) |
| `imperiumessentials.nick` | Players/VIP | `/nick` |
| `imperiumessentials.fora` | Staff | Hidden from `/money top` |
| `imperiumessentials.vip` | VIP | VIP perks (`vantagens.json`) |
| `imperiumessentials.nivel.<level>` | Per rank | Level perks (`plebeu`, `militar`, `baixanobreza`, `clero`, `medianobreza`, `altanobreza`, `soberano`, `prestigio`) |
| `essentialsplus.msg`, `.mail`, `.mail.send`, `.home.self`, `.homes`, `.sethome`, `.delhome`, `.warps`, `.warp.self`, `.warp.<name>`, `.back.self`, `.back.self.<type>` (`home`, `warp`, `tpa`, `teleport`, `death`), `.tpa`, `.tpahere`, `.tpaaccept`, `.tpadeny`, `.kit.<kit>`, `.nick.self`, `.near`, `.heal.self`, `.sethome.limit.<N>`, `.sethome.limit.infinite` | Players | Same nodes as EssentialsPlus, accepted for compatibility |

## Configuration

> **On screen (since 1.4.4, with ImperiumCore 1.4.0):** Kingdom Menu › Staff › **Settings** (or `/imperiumconfig`) shows and edits config.json and vantagens.json without opening folders — full mode: every value is checked by the plugin's own config class (range), saved with `.bak`, the plugin reloads by itself and the change goes to the audit log. Passwords/database connection never show. Permission: `imperiumcore.config.editar` (all) or `imperiumcore.config.editar.imperiumessentials`.

Folder: `mods/ImperiumHub_ImperiumEssentials/`. Reload: `/essadm recarregar`.

**config.json — general**

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Message language |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for ledger days and dates |
| `prefixo` | `&6[Reino] &r` | Message prefix |
| `permitirTestes` | `false` | Enables `/essadm teste` (lab only) |
| `banco` | empty | MariaDB connection for the mirror (ImperiumCore format) |
| `usarBancoDaPonte` | `true` | Empty `banco` = use ImperiumPonte's database |
| `curaMinutos` | `20` | `/heal` cooldown |
| `kitPrimeiroLogin` | `inicial` | Kit given once on first login |
| `mapa.mostrarJogadores` | `false` | Show other players' positions on the map and compass (admins change it in-game; it is saved) |
| `gruposEquipe` | `dono, admin, moderador, staff` | Groups treated as staff in the list and name |

**economia** (economy)

| Key | Default | What it does |
|---|---|---|
| `economia.ligada` | `true` | Enables the economy (only active if EssentialsPlus has its economy off) |
| `economia.nomeMoeda` / `nomeMoedaPlural` | `Real` / `Reais` | Currency name |
| `economia.simbolo` | `R$` | Symbol |
| `economia.saldoInicial` | `0.0` | Balance given once on first login (default: everyone starts from zero; 0 to 1 billion) |
| `economia.minimoPagar` | `1.0` | Minimum `/pagar` amount |
| `economia.confirmarAcima` | `10000.0` | Above this `/pagar` asks for confirmation (30 s) |
| `economia.segundosEntrePagamentos` | `3` | Delay between two `/pagar` |
| `economia.segundosFoto` | `30` | Account snapshot interval |
| `economia.espelho` | `true` | Mirrors accounts and transactions to MariaDB |
| `economia.segundosEspelho` | `10` | Mirror interval |
| `economia.tamanhoTop` | `10` | `/money top` size |
| `economia.ultimosPorConta` | `30` | Transactions kept per account for the screen |

**chat**

| Key | Default | What it does |
|---|---|---|
| `chat.ligado` | `true` | Enables Kingdom Chat |
| `chat.formato` | `{canal}{cla}{vip}{titulo} &f{nick}&7: ` | Line format (accepts PlaceholderAPI) |
| `chat.raioLocal` | `100` | Local channel radius |
| `chat.maxCaracteres` | `256` | Maximum length |
| `chat.segundosRepeticao` | `30` | Anti-repeat window |
| `chat.maxMaiusculas` | `0.7` | Maximum fraction of capitals |
| `chat.maxMencoes` | `3` | Mentions per message |
| `chat.somMencao` | `SFX_Sleep_Notification` | Mention sound |
| `chat.corMencao` | `#FFD84A` | Mention color |
| `chat.registrar` | `true` | Daily log in `logs/chat-YYYY-MM-DD.log` |
| `chat.canais.geral` / `local` / `comercio` / `equipe` | `""` / `&a[L] ` / `&e[$] ` / `&d[Equipe] ` | Channel tags |
| `chat.canais.corComercio` / `corEquipe` / `corLocal` | `#FFE9A6` / `#F5B8FF` / `#C8F5C8` | Message colors |

**lista, discord, teleporte, correio** (list, discord, teleport, mail)

| Key | Default | What it does |
|---|---|---|
| `lista.ligada` | `true` | Enables the key list |
| `lista.acaoTecla` | `ImperiumEssentials_Lista` | Input action used |
| `lista.corNaListaNativa` | `true` | Name color in the native list (P) |
| `lista.maxLinhasHud` | `24` | Lines on the list screen |
| `discord.nomeCompleto` | `false` | Reserved (chat-to-Discord mirroring is done by another plugin) |
| `teleporte.esperaSegundos` | `3` | Stand-still time before teleporting (staff: 0) |
| `teleporte.intervaloSegundos` | `10` | Cooldown between teleports |
| `teleporte.tpaSegundos` | `60` | `/tpa` request lifetime |
| `teleporte.casasPadrao` | `1` | Homes for players without `essentialsplus.sethome.limit.<N>` |
| `teleporte.voltarNaMorte` | `true` | `/back` goes to the death location |
| `teleporte.warpsAbertos` | `false` | Warps open to everyone |
| `teleporte.mundosSoPortal` | `reino` | Worlds that can only be left through a portal |
| `teleporte.mundosFechados` | `instance, tempo, masmorra, espacos` | World name prefixes with no teleport |
| `correio.maxPorJogador` | `50` | Letters kept per player |
| `correio.segundosEntreCartas` | `60` | Delay between letters |

**vantagens.json** (perks): `padrao` level + `niveis[]` list (each with `id`, `nome`, `permissao`, `pagarPorDia`, `esperaChat`, `corMensagem`, `corNome`), `vip` block (`permissao` = `imperiumessentials.vip`, `bonusPagar` 0.5, `esperaChat` 1.0, `corMensagem`, `corNome`) and `equipe` block (`permissao` = `imperiumessentials.admin`). The best value among the player's levels applies; VIP stacks on top.

**Kits:** `kits/*.json` files (same format as EssentialsPlus, plus the editor fields: `titulo`, `rank`, `permissao`, `imperiumOrigem`). **Data:** `dados/contas.json`, `dados/razao/*.jsonl`, `dados/casas.json`, `warps.json`, `voltar.json`, `correio.json`, `silenciados.json`, `kits-uso.json`, `apelidos.json`, `ignorados.json`. Texts: `idiomas/` (pt-BR and en-US).

**Kit editor (`/kitadm`, since 1.2.0):** with no argument it opens the screen (tabs Kits · Edit · New kit · Log); with arguments it does the same from the console: `/kitadm lista|ver|criar|item|limpar|espera|rank|permissao|titulo|dinheiro|chave|apagar <kit> [value]`.
- **Items:** "Take from inventory" copies the editor's hotbar, backpack and pouch (nothing leaves the inventory); the kit hands out **new** items (no wear or enchantments from whoever built it). Up to 36 items; quantity up to the item's stack size; the id is checked in game.
- **Cooldown:** none, 1 h, 1 day, 7 days, once only, or text (`30m`, `12h`, `3d`, `1w`; 1 min to 365 days). A new kit starts with 1 day and **staff only** until it gets a rank or a permission.
- **Access:** the usual nodes (`essentialsplus.kit.<kit>` / `imperiumessentials.kit.<kit>`) **or** a minimum rank (node `imperiumessentials.rank.<id>`, given to each rank's group) **or** an extra permission.
- **Money and keys:** up to 1 million and 10 keys of each crate per claim (they become `money add` / `lootbox givekey` in the kit).
- **Delete** asks for confirmation (console: `/kitadm apagar <kit> confirmar`); the file goes to `kits/apagados/` and whoever already claimed it keeps the cooldown. An empty kit is never handed out.
- **Log:** `logs/kits-YYYY-MM-DD.log` + optional MariaDB mirror (`sql/essentials-kits.sql`: `ess_kit`, `ess_kit_uso`, `ess_kit_log`). Database down = the queue waits (up to 20 thousand); resending never duplicates. A kit edited in game is marked `"imperiumOrigem": "jogo"` so external tools don't overwrite it.

## Dependencies

- **Required:** `ImperiumHub:ImperiumCore` 1.3.1 or newer.
- **Optional:**
  - `TheNewEconomy:VaultUnlocked` — registers the economy for other plugins.
  - `fof1092:EssentialsPlus` — coexistence: only takes over commands it frees; imports kit usage times.
  - `LuckPerms:LuckPerms` — groups and permissions.
  - `HelpChat:PlaceholderAPI` — placeholders in the chat format and `%imperiumessentials_…%` expansion.
  - `ImperiumHub:ImperiumPortal` — not declared in the manifest (avoids a dependency cycle: other mods declare Essentials, never the other way around); when present, it blocks teleport and heal during PvP combat.
  - `ImperiumHub:ImperiumVip` — not declared (same reason); VIP perks come from the `imperiumessentials.vip` node.
- **Database:** JSON files (source of truth) + optional MariaDB mirror (`ess_conta`, `ess_movimento` tables; kits: `ess_kit`, `ess_kit_uso`, `ess_kit_log`).
- **Other Imperium plugins:** ImperiumCore (required); ImperiumPonte (mirror database, optional).

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), tested on 0.8.3 · Java 25.
- `ImperiumHub:ImperiumCore` (shared library).

**Integrates with (optional — works without them)**
- **VaultUnlocked** — the economy becomes the server-wide one (shops and other mods use the same balance).
- **LuckPerms** — groups, ranks and per-rank/VIP perks; **PlaceholderAPI** — chat placeholders and the `%imperiumessentials_…%` expansion.
- **EssentialsPlus** — coexistence: only takes over the commands it leaves free.
- **Our mods (ImperiumHub)** — each one shows up in the Realm Menu, in the right category, when installed: Banco, Armazem, Espaco, Terreno, Rankup, Missoes, Tempo, Reino, Mercador, Reliquias, Frascos, Historia, Competicao, Aventura, Clas, Invasao, Portal (also blocks teleport in combat), Tumulo, Geradores, Forja, Sorte, Tesouros, Votos, Vip, Guarda, Discord.
- **Third-party mods with a ready-made menu profile** (detected by their command; without the mod, the entry doesn't show):

| Mod | What shows up in the menu |
|---|---|
| MMOSkillTree (Ziggfreed) | Character: skill tree, skill levels, active abilities, class, mastery, XP boosts, leaderboards · Adventure: quests, achievements |
| ZiggfreedCommon | Adventure: adventure journal, event almanac · Social: party |
| RPGLeveling (Zuxaw) | Character: classes, level, points and stats |
| SimpleClaims (Buuz135) · WorldProtect | Land: chunk claims · auto claim |
| Votifier (JHS) | Kits & rewards: vote, claim votes, top voters |
| BetterShopAuction · Better Crates/LootBox | Money: auction house · Kits: crate keys |
| BetterMap · SimpleEnchantments | Teleport: map waypoints · Adventure: enchantments |
| AdminUI · BetterModlist (Buuz135) | Staff: admin panels · Other: mod list |

**Recommended:** LuckPerms + VaultUnlocked + PlaceholderAPI (the base of any server), ImperiumVip (VIP Pass in the menu and on the player card), ImperiumGuarda (Guard panel in the Staff category) and a character-progression mod (MMOSkillTree or RPGLeveling) to fill the Character category.

## Installation

1. Stop the server.
2. Copy `ImperiumCore` and `ImperiumEssentials-1.3.0.jar` into `mods/`.
3. Install VaultUnlocked, LuckPerms and PlaceholderAPI (recommended).
4. If you use EssentialsPlus: turn its economy off (`economy.enabled = false`) and add to `disabledCommands` the commands this plugin should take over.
5. Start the server and adjust `config.json` and `vantagens.json`.
6. Give the `essentialsplus.*` nodes to players and the `imperiumessentials.*` nodes to staff; run `/essadm recarregar`.

## FAQ

**How do I open the menu?** `/painel` or the F9 key (change it in Settings → Controls). Chat commands keep working.

**How do I add my mod to the menu?** No code: a JSON file in `mods/ImperiumHub_ImperiumEssentials/compat/` or a line in `menu-extras.json`. With code: the `MenuReino` API (optional dependency). See `API-MENU.md`.

**The economy didn't turn on. Why?** It only turns on if `economia.ligada = true` and EssentialsPlus (when installed) has its economy off — two economies at once are not allowed. The reason shows in the log and in `/essadm status`.

**The server crashed in the middle of a payment. Did I lose money?** No. The transaction is written to the ledger before the balance changes; on boot the snapshot is completed from the ledger. If the files are unreadable, the economy locks until staff fix it.

**My players can't use /home.** They need the `essentialsplus.home.self` node (same nodes as EssentialsPlus).

**A command still belongs to EssentialsPlus.** This plugin only takes a name that EssentialsPlus put in `disabledCommands`. The log lists the commands taken and skipped.

**How do I change the list key?** In the game's control settings; the default is F6.

## How to translate

Texts live in `Server/Languages/<language>/imperiumessentials.lang` inside the jar (pt-BR default, full en-US). Each player sees
their game language, chosen by ImperiumCore: pt* → pt-BR, en* → en-US, another code with a community file → that one, otherwise
`idioma` in config.json. **Adding a new language (no recompiling):**
1. `/imperiumcore idioma exportar ImperiumEssentials` → writes `mods/ImperiumHub_ImperiumEssentials/idiomas/_modelo.lang` (every key).
2. Copy it to `idiomas/<code>.lang` (e.g. `es-ES.lang`) and translate after `=`, keeping `{{placeholders}}`, `&` codes and `\n`.
3. `/imperiumcore idioma conferir ImperiumEssentials es-ES` → missing/extra keys and mismatched placeholders.
4. Restart the server. Missing keys fall back to the default. Limit: `/help` descriptions come from the jar (pt-BR and en-US only).

## Logs and audit

Since 1.4.0 the plugin is wired to **ImperiumCore's central audit log** (`/auditoria`): every teleport (home, warp, /back, tpa:
request, accept and deny) with origin and destination; homes and warps set, moved and deleted (with the old position); **every
money movement** (pay, admin add/remove/set, panel, VaultUnlocked from other plugins, starting balance) with balance before and
after; kits delivered (who asked, who received, items); kit editing; punishments (mute, tempban, kick and undo, with who applied
them); god/fly/heal/nickname; menu actions. Private messages and mail: only sender, recipient and **length** (never the text).

**Nothing delivered twice (single-use operation):** kits, `/pagar`, `money add/remove/set` and panel adjustments are reserved in
the audit log (on disk and in the database) BEFORE delivery and completed afterwards. Double clicks, two admins at once or a crash
mid-way never deliver twice: the same admin request within 30 s (or the same payment within 15 s) answers "repeated request".
At startup, anything left pending by a crash is checked against the ledger (money) or the recorded use (kit) and completed or
undone — never repeated; the rest waits in `/auditoria › Operations` for staff.

**For other plugins (rewards):** `money add <nick> <amount> op=<ref>` — the same `ref` (up to 40 chars `[A-Za-z0-9_.:@-]`) never credits twice; without `op=`, from the console, every call is new; from staff in chat/panel, the same request within 30 s is a repeat. The command future completes with an error when nothing was credited (keep the reward pending and retry with the same `op=`).

If the future ends with `CreditoIncertoException` (message `money: INCERTO…`), the credit may have happened: treat it as pending and retry only with the same `op=`.

**Safe mode:** if the audit log stops recording, admin money and staff-given kits are blocked (the player and online staff are
told). Enforcement does not stop: console punishments always apply; staff punishments are refused only if the journal is down.

**Technical log:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumEssentials/YYYY-MM-DD.jsonl` (level, event, correlation id =
operation, cause). **Staff panel (`/essadm`) › Health tab:** audit state, database, pending operations and the latest
warnings/errors (details only with `imperiumcore.auditoria`). The economy ledger (`dados/razao/*.jsonl`) and the kit log remain.

## Version history

- **1.4.3** — option to hide other players' positions on the map and compass (default: hidden; staff with `imperiumessentials.mapa.vertodos` see everyone). Admins toggle it with `/essadm jogadoresnomapa` or in the panel; it applies immediately, is saved and is audited. Also works with BetterMap's radar. Nearby players remain visible in the world. VaultUnlocked: every failure now starts with a stable code (`RECUSADO:<reason>` = nothing moved; `INCERTO:` = it may have moved, do not retry), including withdrawals.
- **1.4.2** — fail-closed `/money` contract: only `CreditoRecusadoException` (`money: RECUSADO…`) means "nothing credited"; any other exception is uncertain (keep pending, retry only with the same `op=`); a repeated `op=` whose operation is still pending ends uncertain.
- **1.4.1** — adversarial review: ledger write failure becomes UNCERTAIN (pending, never undone), undo only with proof, recovery by ledger seq, kits only delivered after the use is on disk, VaultUnlocked honors safe mode.
- **1.4.0** — wired to ImperiumCore 1.3.1 central audit log (teleports, homes, warps, money with before/after balance, kits, punishments, staff actions), single-use operations for kits/pay/admin money, safe mode, community languages (es-ES, fr-FR… without recompiling), technical log with correlation and a Health tab in the staff panel.
- **1.3.0** — Realm Menu (`/painel`, F9): unified menu open to other mods (API, compatibility profiles, menu-extras.json), pages for teleport, kits, wallet with pay, mail, profile, staff punishments, tools and status; two languages; nick/kit/home/warp autocomplete; security review.
- **1.2.0** — in-game kit editor (`/kitadm`).
- **1.1.x / 1.0.0** — economy, Realm Chat, hold-key player list, staff panel.

## License

To be defined (All rights reserved until defined).
