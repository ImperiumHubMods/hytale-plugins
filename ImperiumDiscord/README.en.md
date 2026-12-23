<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumDiscord — a complete bridge between your server and Discord

> Version 1.2.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does

ImperiumDiscord connects your server to a Discord server through **your own bot**, with no heavy library (Discord REST API and Gateway straight from Java).

**Chat** goes both ways: what is said in game shows up in a Discord channel and what is said in that channel shows up in game — only for linked accounts, and never for muted or banned players. Mass mentions and formatting are neutralized.

The bot also posts **notices**: join, leave, first join, death, server started/stopped, achievements (rank, votes, bosses, dungeons), keeps an **online player counter** in a channel name and a "Playing…" status.

A **console channel** mirrors the server log (hiding lines with passwords, tokens and IP addresses) and lets authorized roles or users run server commands from Discord.

**Account linking** uses a code: the player runs `/discord vincular`, gets a single-use code, DMs it to the bot and confirms in game with `/discord confirmar`. Once linked, they get their rank role and a nickname equal to their in-game name.

Without a token configured, the plugin stays off and quiet (one log line, nothing else).

## Features

- Game ↔ Discord chat protected against mentions, markdown and color codes.
- Only linked users speak from Discord to the game; muted/banned are blocked (when in doubt, blocked).
- 14 notice types, each one on/off, with optional embeds.
- Online counter in a channel name (respecting Discord's rename limit) and bot status.
- Console channel with log mirror, sensitive-line filter, lines-per-minute limit and command execution by allowed role/user.
- 8-character single-use link code, short validity, per-person and global brute-force limits, and mandatory in-game confirmation.
- Synced roles: one role per rank, permission groups → roles, a "linked" role and nickname = in-game name.
- Optional link gift, once per game account **and** per Discord account, never twice.
- Everything editable in the `.lang` files, including texts sent to Discord.
- Every option editable from the in-game admin panel (with ImperiumCore 1.4+).

## Screens

- **My account** — `/discord` or **Realm Menu › Mail and messages › Discord**: link status, **Generate code**, **Confirm link**, **Unlink from Discord** (with confirmation) and **Invite in chat** — each button only shows with the same permission as the subcommand.
- **Admin** — `/discordadm` or **Realm Menu › Staff › Discord (admin)** (with `imperiumdiscord.admin`): status, reload, test notices, who is / check roles / link / unlink a player (picked from an online list) and announce to a channel (with confirmation).

All screens follow the standard Imperium screen template: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu** (ImperiumEssentials only) and **Close**. Dangerous actions ask for **confirmation** on the screen. The screen uses the viewer's game language (pt-BR or en-US; anything else = server default). Permissions are the same as the commands — a screen never allows more.

## Commands

### Players

| Command | Syntax | What it does | Permission |
|---|---|---|---|
| `/discord` | `/discord` | Opens the My account screen | free |
| `/discord vincular` | `/discord vincular` | Generates the code to send to the bot | `imperiumdiscord.vincular` |
| `/discord confirmar` | `/discord confirmar` | Confirms the link requested from Discord | `imperiumdiscord.confirmar` |
| `/discord desvincular` | `/discord desvincular` | Removes the link (if `vinculo.permitirDesvincular`) | `imperiumdiscord.desvincular` |
| `/discord convite` | `/discord convite` | Shows the Discord invite | `imperiumdiscord.convite` |

### Administration

| Command | Syntax | What it does | Permission |
|---|---|---|---|
| `/discordadm` | `/discordadm` | Opens the admin panel | `imperiumdiscord.admin` |
| `/discordadm status` | `/discordadm status` | Connection, channels and link state | `imperiumdiscord.admin` |
| `/discordadm recarregar` | `/discordadm recarregar` | Reloads config, token and languages | `imperiumdiscord.admin` |
| `/discordadm testar` | `/discordadm testar <tudo\|entrada\|saida\|primeira\|morte\|pvp\|chat\|rankup\|voto\|chefe\|conquista\|masmorra\|vinculo\|ligou\|desligou>` | Sends a test notice | `imperiumdiscord.admin` |
| `/discordadm anunciar` | `/discordadm anunciar <conquistas\|chat\|status\|registro\|console> <text>` | Sends a text to a channel (used by other plugins through the console) | `imperiumdiscord.admin` |
| `/discordadm vincular` | `/discordadm vincular <player> <discordId>` | Links manually | `imperiumdiscord.admin` |
| `/discordadm desvincular` | `/discordadm desvincular <player>` | Removes a link | `imperiumdiscord.admin` |
| `/discordadm quem` | `/discordadm quem <player>` | Shows a player's link (nick or id) | `imperiumdiscord.admin` |
| `/discordadm sincronizar` | `/discordadm sincronizar <player\|*>` | Syncs roles now | `imperiumdiscord.admin` |
| `/discordadm testepresente` | `/discordadm testepresente <nick> <discordId>` | Tests the link gift without a bot (only with `permitirTestes = true`) | `imperiumdiscord.admin` |

The console can use every administration command.

## Permissions

| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumdiscord.vincular` | All players | `/discord vincular` |
| `imperiumdiscord.confirmar` | All players | `/discord confirmar` |
| `imperiumdiscord.desvincular` | All players | `/discord desvincular` |
| `imperiumdiscord.convite` | All players | `/discord convite` |
| `imperiumdiscord.admin` | Administration | `/discordadm` and the admin panel; unlinking even when `permitirDesvincular` is off |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus /vanish) in lists and nick suggestions (node shared by all Imperium plugins) |

## Configuration

File: `mods/ImperiumHub_ImperiumDiscord/config.json`. The **bot token** lives in a separate file in the same folder (`arquivoToken`, default `token.txt`) — never inside `config.json`; protect it and never publish it. Reload: `/discordadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Default language (messages on Discord) |
| `prefixo` | `&8[&9Discord&8] &r` | In-game prefix |
| `arquivoToken` | `token.txt` | File holding the bot token |
| `apiBase` | official Discord API v10 | API address (only changes in tests) |
| `servidor` | empty | Discord server (guild) ID |
| `convite` | empty | Invite link shown by `/discord convite` |
| `permitirTestes` | `false` | Enables `/discordadm testepresente` (lab) |
| `canais.chat` / `conquistas` / `status` / `console` / `online` / `registro` | empty | Channel IDs (empty = feature off) |
| `cargos.vinculado` | empty | Role for linked players |
| `cargos.ranks` / `cargos.grupos` | `{}` | Rank → role and permission group → role |
| `cargos.apelidoIgualAoNick` / `minutosSincronia` | `true` / `5` | Nickname and sync interval |
| `chat.jogoParaDiscord` / `discordParaJogo` / `soVinculadoFala` | `true` / `true` / `true` | Chat directions (keep `soVinculadoFala` on) |
| `chat.maxCaracteres` | `256` | Maximum message length |
| `chat.aceitarCanceladoPeloEssentials` | `true` | Accepts messages reformatted by EssentialsPlus (except muted players) |
| `avisos.entrada` / `saida` / `primeiraVez` / `morte` / `ligou` / `desligou` / `statusNoChat` | `true` | Presence and server notices |
| `avisos.rankup` | `false` | Own rank-up notice (off to avoid duplicates) |
| `avisos.votos` / `chefes` / `masmorras` / `conquistasEndgame` / `vinculos` | `true` | Achievement notices |
| `avisos.embeds` | `true` | Colored embeds |
| `vinculo.caracteresCodigo` / `minutosValidade` | `8` / `5` | Code length (8–12) and validity (1–10 min) |
| `vinculo.tentativasPor10Min` / `falhasGlobaisPor10Min` / `minutosPausaGlobal` | `5` / `20` / `10` | Code brute-force limits |
| `vinculo.minutosConfirmacao` | `2` | Time limit for `/discord confirmar` |
| `vinculo.comandosPresente` | `[]` | Link gift commands (e.g. `money add {uuid} 500`) |
| `vinculo.permitirDesvincular` | `true` | Players may unlink themselves |
| `online.ativo` / `minutos` | `true` / `10` | Online counter in the channel name |
| `online.formato` / `formatoDesligado` | `👥┃Online: {n}` / `🔴┃Servidor desligado` | Channel name when on/off (Portuguese by default) |
| `online.statusRobo` | `ImperiumTale · {n} súditos no Reino 👑` | Bot "Playing…" status — **replace with your server name** |
| `console.espelharLog` | `true` | Mirrors the log to the console channel |
| `console.ignorar` | list of patterns | Log lines not sent to the channel |
| `console.ocultar` | password/token/secret pattern | Lines hidden as `[linha oculta]` |
| `console.cargosPermitidos` / `usuariosPermitidos` | `[]` | Who may run commands from the channel |
| `console.segundosComando` / `maxLinhasPorMinuto` | `10` / `120` | Reply time and line limit |
| `gateway.conteudoMensagens` | `true` | Requests the "Message Content Intent" |
| `gateway.endereco` | empty | Gateway address (only changes in tests) |

**Server name in default texts:** in this version, the bot status (`online.statusRobo`) and some default `.lang` texts (`cmd.discord`, `cmd.discord.convite`, `jogo.convite`, `jogo.sem-convite`, `discord.ligou`, `discord.voto`, `discord.dm-ok`) mention the name of the server the plugin was created for. Replace them: `online.statusRobo` through the settings panel or `config.json`, and the texts in the copy `mods/ImperiumHub_ImperiumDiscord/idiomas/<language>.lang` (then `/discordadm recarregar`). Until the bot connects, the name shown in the panel falls back to a default name.

Data: `mods/ImperiumHub_ImperiumDiscord/dados/vinculos.json` (links, gifts, known players; atomic write with `.bak`).

## Settings panel (ImperiumCore 1.4+)

With **ImperiumCore 1.4+**, every option in `config.json` can be edited in game on the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the plugin's ranges, the previous file becomes `.bak`, the plugin reloads immediately and the change is audited. The token, API addresses and token file never appear on screen; options that grant access (roles/users allowed to run commands, gift commands) only change with `imperiumcore.config.comandos`.

The plugin's permissions appear in the **`/permissoes`** catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/discordadm recarregar`.

## Database (optional)

- **No database (factory default):** everything works with files only (`dados/vinculos.json`). Nothing connects.
- **With a MariaDB/MySQL database:** ImperiumCore keeps a **copy** (mirror) of links, gifts and known players in the `discord_espelho` table — handy for a website or dashboard. The file stays the source of truth; a database outage never affects the game (pending changes are resent when it comes back).
- How to enable: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `ligado`, `segundos` and `banco` (`host`, `porta`, `base`, `usuario`, `senha`), and the table with `sql/espelho.sql` from the source (adjust database and user). Without that file, Core uses ImperiumPonte's database if installed; with neither, data stays on disk only.
- To turn it off even with ImperiumPonte installed: `"ligado": false` in Core's `espelho.json`. The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the settings panel).
- Your own Discord bot with the **Message Content Intent** enabled in the developer portal (without it, Discord → game chat and the console are off; everything else works).

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — appears in the **Realm Menu** (Mail and messages › Discord; admin under Staff) and screens get **Back to menu**; `money add … op=` pays the link gift never twice (without it, a gift with `money` is postponed).
- **ImperiumRankup** — player rank → Discord role and rank-up notice.
- **EssentialsPlus** — muted/banned blocked, invisible players hidden, formatted chat.
- **Votifier** (vote notices), **Endgame & QoL** (bosses and achievements), **MajorDungeons** (dungeons).
- **LuckPerms** — permission groups → roles.

**Recommended**
- ImperiumVotos · ImperiumRankup · ImperiumClas (announces wars in the achievements channel).

## Installation

1. Create an application and a bot in the Discord developer portal, enable the Message Content Intent and invite the bot to your server.
2. Stop the game server and put `ImperiumCore` (1.3.3+) and `ImperiumDiscord-1.2.1.jar` in `mods/`.
3. Start once to create `mods/ImperiumHub_ImperiumDiscord/config.json`.
4. Save the bot token in `token.txt` in the plugin folder (restricted permissions) and fill in the server, channel and role IDs in `config.json`.
5. Replace `online.statusRobo` and the texts that carry a server name (see Configuration).
6. Give `imperiumdiscord.vincular`, `.confirmar`, `.desvincular` and `.convite` to everyone and `imperiumdiscord.admin` to administrators.
7. Run `/discordadm recarregar`, then `/discordadm status` and `/discordadm testar tudo`.

## How to translate

- Texts live in `Server/Languages/pt-BR/imperiumdiscord.lang` (default) and `en-US/imperiumdiscord.lang` (full English), as `key = text` with `{{name}}` markers — keep the markers.
- On first start the plugin copies them to `mods/ImperiumHub_ImperiumDiscord/idiomas/`; edit the copy and run `/discordadm recarregar`. Missing keys fall back to the default.
- Screens and replies follow the viewer's game language (pt → pt-BR, en → en-US); Discord messages use the server `idioma`.
- New languages (e.g. `es-ES.lang`) without recompiling, through ImperiumCore: `/imperiumcore idioma exportar ImperiumDiscord`.

## Audit and logs

The bridge writes to the **ImperiumCore central audit** (append-only journal with a hash chain; browse with `/auditoria`, Realm Menu › Staff):
- **Link codes:** generated (the code is **never** stored), refused attempts (unknown, expired, limit, global pause, with the Discord ID that tried), accepted, expired.
- **Link/unlink:** player ↔ Discord ID, how (code + confirmation, admin, screen) and who did it.
- **Roles:** given/removed with the reason (linked, rank, group, unlink) and Discord's response; nickname.
- **System messages to Discord:** only the **type**, channel and result — **never the text**. Chat and the console mirror are not events (privacy and volume).
- **Admin:** panel opened, reload, test, announce, who, sync, console-channel commands (who, command name only).
- **Link gift:** ImperiumCore single-use operation (per game account and per Discord account); delivered, postponed, partial or uncertain — uncertain stays **pending for staff** in `/auditoria` › Operations, never retried by itself.

**Safe mode:** with the audit journal down, the gift is postponed; linking, roles and notices keep working.
**Unreadable data:** a `vinculos.json` that cannot be read → **BLOCKED** mode (link/unlink/gifts refused, file never overwritten) until you fix it and reload.
**Technical log:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumDiscord/YYYY-MM-DD.jsonl`.
**Values on Discord:** nicks validated and free values stripped of `&`, `§`, mentions and line breaks; messages sent with empty `allowed_mentions` (nobody is pinged).

## FAQ

**Does it error without a token?** No. It writes one log line and opens no connection.

**Can someone link my account by guessing codes?** The code has 8 characters, is single-use, lasts a few minutes, has per-person and global limits, and even with the right code the link only happens after **you** confirm in game.

**Can a muted player talk through Discord?** No. Muted or banned players are blocked; if the check fails, the message is dropped.

**Does the console channel show passwords or IPs?** Lines with passwords, tokens or secrets are hidden, and IP addresses become `[ip]`.

**The online counter does not update right away.** Discord only allows renaming a channel twice every 10 minutes; the plugin respects that.

**Can the link gift be earned twice?** No: it is unique per game account and per Discord account.

## Version history

- **1.2.2** (23/12/2026) — neutral texts and defaults (no name, website or store of the original server — yours goes in the config and in `idiomas/`).
- **1.2.1** (2026-12-23) — config editable in the ImperiumCore 1.4+ admin panel (Realm Menu › Staff › Settings), with range checks, `.bak` and reload.
- **1.2.0** (2026-12-23) — central audit; link gift as a single-use operation (per game and Discord account); safe mode and BLOCKED mode; technical log; neutralized values on Discord; per-player language; full en-US.
- **1.1.0** (2026-12-23) — screens (My account and Admin), Realm Menu, nick suggestions, pt-BR and en-US.
- **1.0.2–1.0.6** (2026-12-20/22) — independent security review, muted/banned blocking and optional database mirror (1.0.6).
- **1.0.1** (2026-12-20) — secure linking (8-character code, global limit, in-game confirmation).
- **1.0.0** — first version.

## License

All rights reserved. Free to use on any server (including monetized servers); reselling, re-uploading or redistributing the plugin, modified or not, is not allowed. See LICENSE in LICENCA.md.
