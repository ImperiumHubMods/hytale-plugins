![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumDiscord-1.3.3)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumdiscord)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumDiscord — a complete bridge between your server and Discord

> Version 1.3.3 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
ImperiumDiscord connects your server to a Discord server through **your own bot**, with no heavy library (Discord REST API and Gateway
straight from Java).

**Chat** goes both ways: what is said in game shows up in a Discord channel and what is said in that channel shows up in game — only for
linked accounts, and never for muted or banned players. Mass mentions, formatting and color codes are neutralized.

The bot also posts **notices**: join, leave, first join, death, server started/stopped and achievements (rank, votes, bosses, dungeons).
It keeps an **online player counter** in a channel name and a "Playing…" status.

A **console channel** mirrors the server log (hiding lines with passwords, tokens and IP addresses) and lets authorized roles or users
run server commands from Discord.

**Account linking** uses a code: the player runs `/discord vincular`, gets a single-use code, DMs it to the bot and confirms in game with
`/discord confirmar`. Once linked, they get their rank role and a nickname equal to their in-game name.

Without a token, the plugin stays off and quiet (one log line, nothing else).

## Features
- Game ↔ Discord chat protected against mentions, markdown and color codes; the bot's messages never ping anyone.
- Only linked accounts talk from Discord to the game; muted or banned players are blocked (if the check fails, the message is dropped).
- 14 notice types, each one on/off, as a colored embed or plain text.
- Online counter in a channel name (within Discord's rename limit) and bot status.
- Console channel with log mirror, sensitive lines hidden, IPs replaced by `[ip]`, lines-per-minute limit and commands only for allowed
  roles/users.
- Code linking with 8 to 12 characters, single use, short validity, per-person and global limits against guessing, and mandatory in-game
  confirmation.
- Synced roles: one role per rank, permission groups → roles, a "linked" role and nickname = in-game name.
- Optional link gift, once per game account **and** per Discord account, never twice.
- Every text editable in the language files, including the ones sent to Discord.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/discord` — **My account**: link status, **Generate code**, **Confirm link**, **Unlink from Discord** (with confirmation) and
  **Invite in chat**. Each button only shows for players with that subcommand's permission.
- `/discordadm` — **Admin** (with `imperiumdiscord.admin`): status, reload, test notices, who is / check roles / link / unlink a player
  (picked from a list of online players) and announce in a channel (with confirmation).

Path in the **Realm Menu** (with ImperiumEssentials): **Mail and messages › Discord** and **Staff › Discord (admin)**.

Screens follow the standard Imperium layout: path at the top, tabs, **Back**, **Home**, **Back to menu** (only with ImperiumEssentials)
and **Close**; dangerous actions ask **Confirm/Cancel**. A screen uses the same permissions as the commands — it never allows more — and
the game language of whoever is looking.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /discord | `/discord` | Opens the My account screen | free | Screen |
| vincular | `/discord vincular` | Generates the code to send to the bot | `imperiumdiscord.vincular` | Chat |
| confirmar | `/discord confirmar` | Confirms the link requested from Discord | `imperiumdiscord.confirmar` | Chat |
| desvincular | `/discord desvincular` | Removes the link (if `vinculo.permitirDesvincular`) | `imperiumdiscord.desvincular` | Chat |
| convite | `/discord convite` | Shows the Discord invite | `imperiumdiscord.convite` | Chat |

### Administration (`imperiumdiscord.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /discordadm | `/discordadm` | Opens the admin panel | `imperiumdiscord.admin` | Screen |
| status | `/discordadm status` | Connection, missing channels and code-linking state | `imperiumdiscord.admin` | Chat |
| recarregar | `/discordadm recarregar` | Reloads config, token, languages and data | `imperiumdiscord.admin` | Chat |
| testar | `/discordadm testar <tudo\|entrada\|saida\|primeira\|morte\|pvp\|chat\|rankup\|voto\|chefe\|conquista\|masmorra\|vinculo\|ligou\|desligou>` | Sends a test notice | `imperiumdiscord.admin` | Chat |
| anunciar | `/discordadm anunciar <conquistas\|chat\|status\|registro\|console> <text>` | Sends a text to a channel (other plugins use it from the console) | `imperiumdiscord.admin` | Chat |
| vincular | `/discordadm vincular <player> <discordId>` | Links manually | `imperiumdiscord.admin` | Chat |
| desvincular | `/discordadm desvincular <player>` | Removes a link | `imperiumdiscord.admin` | Chat |
| quem | `/discordadm quem <player\|discordId>` | Shows the link of a player or of a Discord account | `imperiumdiscord.admin` | Chat |
| sincronizar | `/discordadm sincronizar <player\|*>` | Syncs roles now | `imperiumdiscord.admin` | Chat |
| testepresente | `/discordadm testepresente <player> <discordId>` | Tests the link gift without the bot (only with `permitirTestes`) | `imperiumdiscord.admin` | Chat |

The console can use every administration command. Tab completes each part (test types, channels and online names).

## Permissions
| Node | Who should have it | What it allows |
|---|---|---|
| `imperiumdiscord.vincular` | All players | `/discord vincular` |
| `imperiumdiscord.confirmar` | All players | `/discord confirmar` |
| `imperiumdiscord.desvincular` | All players | `/discord desvincular` |
| `imperiumdiscord.convite` | All players | `/discord convite` |
| `imperiumdiscord.admin` | Administrators | `/discordadm` and the admin panel; unlinking even with `permitirDesvincular` off |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus /vanish) in lists and name suggestions (node shared by the Imperium plugins) |

## Configuration
File: `mods/ImperiumHub_ImperiumDiscord/config.json`. The **bot token** lives in a separate file in the same folder (`arquivoToken`,
default `token.txt`), never in `config.json`: protect it and never publish it. Reload: `/discordadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language (and of the Discord messages) |
| `prefixo` | `&8[&9Discord&8] &r` | Prefix of in-game chat messages |
| `arquivoToken` | `token.txt` | File with the bot token (one line, no "Bot ") |
| `apiBase` | official Discord API v10 | API address (only changes in tests) |
| `servidor` | empty | Discord server (guild) ID |
| `convite` | empty | Invite link shown by `/discord convite` |
| `permitirTestes` | `false` | Enables `/discordadm testepresente` (keep `false` in production) |
| `canais.chat` / `conquistas` / `status` / `console` / `online` / `registro` | empty | Channel IDs (empty = feature off) |
| `canais.alertas` | empty | Staff alert channel (moderation, anticheat, permission watcher, translation off). Notice only, never a ban, no IP. Empty = alerts only in the log. Stays quiet if ImperiumCore already uses the `alertaDiscordWebhook` webhook |
| `modulos.live.ligado` | `true` | Turns on the Live module (live camera) inside this jar; applies on the next restart |
| `cargos.vinculado` | empty | Role for linked players |
| `cargos.ranks` / `cargos.grupos` | `{}` | Rank → role and permission group → role |
| `cargos.apelidoIgualAoNick` | `true` | Sets the Discord nickname to the in-game name |
| `cargos.minutosSincronia` | `5` | Interval of the role check for online players (minimum 1) |
| `chat.jogoParaDiscord` / `discordParaJogo` | `true` / `true` | Chat directions |
| `chat.soVinculadoFala` | `true` | Only linked accounts talk from Discord to the game (keep it on) |
| `chat.maxCaracteres` | `256` | Maximum length of a Discord message in game (16–1000) |
| `chat.aceitarCanceladoPeloEssentials` | `true` | No effect since 1.3.2: a cancelled message (clan, party, /mute) never goes to Discord |
| `avisos.entrada` / `saida` / `primeiraVez` / `morte` | `true` | Presence notices |
| `avisos.ligou` / `desligou` / `statusNoChat` | `true` | Server started/stopped (also in the chat channel) |
| `avisos.rankup` | `false` | Own rank announcement (off so it doesn't double up with the Rankup commands) |
| `avisos.votos` / `chefes` / `masmorras` / `conquistasEndgame` / `vinculos` | `true` | Achievement and link notices |
| `avisos.embeds` | `true` | Notices as colored embeds (`false` = plain text) |
| `vinculo.caracteresCodigo` | `8` | Code length (8–12) |
| `vinculo.minutosValidade` | `5` | Code validity (1–10 min) |
| `vinculo.tentativasPor10Min` | `5` | Wrong codes per Discord account every 10 min (1–20) |
| `vinculo.falhasGlobaisPor10Min` | `20` | Wrong codes across all accounts before the global pause (5–200) |
| `vinculo.minutosPausaGlobal` | `10` | Global pause length (1–60 min) |
| `vinculo.minutosConfirmacao` | `2` | Time limit for `/discord confirmar` (1–10 min) |
| `vinculo.comandosPresente` | empty | Console commands of the link gift (e.g. `money add {uuid} 500`; placeholders `{uuid}`, `{discord}`, `{jogador}`) |
| `vinculo.permitirDesvincular` | `true` | Players may unlink themselves |
| `online.ativo` / `online.minutos` | `true` / `10` | Online counter in the channel name and interval (minimum 5) |
| `online.formato` / `formatoDesligado` | `👥┃Online: {n}` / `🔴┃Servidor desligado` | Channel name when on/off |
| `online.statusRobo` | `{n} jogadores online 👑` | Bot "Playing…" status (empty = no status) |
| `console.espelharLog` | `true` | Mirrors the log to the console channel |
| `console.ignorar` | list of patterns | Log lines that don't go to the channel (regular expressions) |
| `console.ocultar` | senha/password/token/secret/segredo/jdbc | Lines shown as `[linha oculta]` |
| `console.cargosPermitidos` / `usuariosPermitidos` | empty | Role and user IDs allowed to run commands from the channel |
| `console.segundosComando` | `10` | Wait for a command's reply (1–60 s) |
| `console.maxLinhasPorMinuto` | `120` | Log lines per minute (the excess becomes "N lines omitted") |
| `gateway.conteudoMensagens` | `true` | Requests the "Message Content Intent" |
| `gateway.endereco` | empty | Gateway address (empty = whatever Discord says; only changes in tests) |

Discord IDs accept digits only; invalid values become empty. For the gift, prefer `{uuid}` (ImperiumEssentials accepts a UUID in
`money`); use `{jogador}` only for commands that require a name — then the gift waits for the player to be online. Old configs with
`money … {jogador}` are read as `{uuid}` (with a log warning).

The default texts of `online.formato`, `formatoDesligado` and `statusRobo` are in Portuguese: change them to your language.

Data: `dados/vinculos.json` (links, gifts already given and who has joined; atomic write with `.bak`). Texts: `idiomas/pt-BR.lang` and
`idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
config class itself, the previous file becomes `.bak`, the plugin reloads right away and every change goes to the audit. The token file
never shows on screen; options that run commands or grant access (gift commands, console roles/users, groups → roles) can only be changed
with `imperiumcore.config.comandos`.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumdiscord`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/discordadm recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes:
- **No database (factory default):** everything stays in files (`dados/vinculos.json`). Chat, notices, console, linking, roles, gift,
  screens and audit work normally. Nothing is connected.
- **With a MariaDB/MySQL database:** ImperiumCore copies (mirrors) the data to the `discord_espelho` table, for a website, panel or
  backup: `vinculo` (each player's Discord account), `presentes` and `conhecidos` (who has joined). The **file remains the source of
  truth**: the game never depends on the database. Only changes are written; if the database goes down, the backlog is resent on its own
  when it comes back.

To turn it on: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `"ligado": true`, `"segundos"` and the `"banco"` block (`host`,
`porta`, `base`, `usuario`, `senha`) and create the table in your database (the plugin does not create it by itself):

```sql
CREATE TABLE IF NOT EXISTS discord_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

The database user needs `SELECT, INSERT, UPDATE, DELETE` on that table. To turn it off: `"ligado": false` in `espelho.json` (or delete
the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.5.5`.
- Your own Discord bot, with the **Message Content Intent** enabled in the developer portal. Without it, Discord → game chat and console
  commands are off; everything else (notices, counter, roles, DM linking) works.

**Integrates with (optional — works without)**
- **ImperiumEssentials** (1.4.2+) — shows up in the **Realm Menu** (Mail and messages › Discord; admin under Staff) and screens get
  **Back to menu**; `money … op=` pays the link gift without ever paying twice.
- **ImperiumRankup** — player rank → Discord role and rank announcement.
- **EssentialsPlus** — muted/banned players blocked in Discord chat, invisible players hidden, formatted chat.
- **Votifier** (vote notices), **Endgame & QoL** (bosses and achievements), **MajorDungeons** (dungeons).
- **LuckPerms** — permission groups → roles and node autocomplete.

**Recommended**
- **ImperiumVotos** · **ImperiumRankup** · **ImperiumClas** (announces wars in the achievements channel).

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| EssentialsPlus | Conflict | Both register `/discord`; ImperiumDiscord does not turn off EssentialsPlus' one by itself. | Add `discord` to EssentialsPlus' `disabledCommands`. |
| ImperiumLive (old) | Replaces | It became ImperiumDiscord's Live module; the separate jar gets no more updates. | Replaces — remove the old jar (same folder and config). |

## Installation
1. Create an application and a bot in the Discord developer portal, enable the **Message Content Intent** (Bot › Privileged Gateway
   Intents) and invite the bot to your Discord server.
2. Stop the game server.
3. Put `ImperiumCore` (1.5.5+) and `ImperiumDiscord-1.3.3.jar` in `mods/`. If you used `ImperiumLive` separately, remove its jar: Live is already inside (same folder and config).
4. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumDiscord/`.
5. Save the bot token in `mods/ImperiumHub_ImperiumDiscord/token.txt` (restricted access) and fill in `servidor`, `convite`, the channel
   IDs and the role IDs, from the Settings screen (Core 1.4+) or in `config.json`.
6. Give `imperiumdiscord.vincular`, `.confirmar`, `.desvincular` and `.convite` to everyone and `imperiumdiscord.admin` to staff.
7. Run `/discordadm recarregar`, then `/discordadm status` (should say connected) and `/discordadm testar tudo`.

Undo: remove the jar. Links stay in `dados/`. If other plugins call `discordadm anunciar` from the console, those commands start failing
with no effect in game.

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` ships complete. On first start the plugin copies both to `mods/ImperiumHub_ImperiumDiscord/idiomas/`; edit the copy and use
`/discordadm recarregar`. A missing key falls back to the original file. Screens and replies follow the game language of whoever sees
them (pt → pt-BR, en → en-US); Discord messages use the server `idioma`. Other languages without recompiling (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumDiscord` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` →
`/imperiumcore idioma conferir ImperiumDiscord <code>` → restart.

## Audit and logs
The bridge writes to the **ImperiumCore central audit** (append-only journal with a hash chain; browse with `/auditoria`, Realm Menu ›
Staff):
- `vinculo.codigo.gerar` (the code is **never** stored), `vinculo.codigo.usar` (rejected attempts, with the Discord ID that tried),
  `vinculo.codigo.pausa`, `vinculo.codigo.aceito`, `vinculo.codigo.expirou`, `vinculo.confirmacao.expirou`, `vinculo.confirmar`.
- `vinculo.vincular` / `vinculo.desvincular` (player ↔ Discord ID, how and who did it).
- `cargo.dar` / `cargo.tirar` / `discord.apelido` (with the reason and Discord's response).
- `discord.mensagem` — only the **type**, channel and result, **never the text**. Chat and the console mirror are not recorded.
- `presente.vinculo` / `presente.vinculo.retomada`.
- Staff: `admin.*` (panel, reload, test, announce, link, unlink, who, sync, commands from the console channel), from the screen, chat or
  Discord.

**Nothing delivered twice:** the link gift is a single-use Core operation, reserved per game account **and** per Discord account before
anything is delivered. After a crash, whatever the file cannot prove stays **pending for staff** in `/auditoria` › Operações — never
repeated or undone on its own.

**Safe mode:** if the audit journal stops writing, the gift is postponed (retried later); linking, roles and notices keep working.

**Unreadable data:** if `vinculos.json` can't be read at startup, linking, unlinking and gifts are refused and the file is never
overwritten, until you fix it and run `/discordadm recarregar`.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumDiscord/YYYY-MM-DD.jsonl`.

## FAQ
- **Does it error without a token?** No. It writes one log line and opens no connection.
- **Can someone link my account by guessing codes?** The code has at least 8 characters, is single use, lasts a few minutes, there are
  per-person and global limits, and even with the right code the link only happens after **you** confirm in game.
- **Can a muted player talk through Discord?** No. Muted or banned players are blocked; if the check fails, the message is dropped.
- **Does the console channel show passwords or IPs?** Lines with passwords, tokens or secrets are hidden, and IP addresses become `[ip]`.
- **Discord chat doesn't reach the game.** Enable the Message Content Intent in the bot portal and check that the person has linked.
- **The online counter doesn't update right away.** Discord only allows renaming a channel twice every 10 minutes; the plugin respects that.
- **Can someone get the link gift twice?** No: it's unique per game account and per Discord account.

## Version history
- **1.3.3** (2026-12-27) — a vote from an unknown player is announced without the name while any vanished player is still unknown by nick; staff alerts also limited per alert (3/min), so a player in a loop does not silence another; a log line when the Kingdom chat is off; no disk work on the game thread.
- **1.3.2** (2026-12-27) — vanished players also left out of death notices (a vanished killer is not named), rank-ups (roles keep syncing) and votes (online or offline). A cancelled message (clan/party chat, /mute) never goes to Discord. Requires ImperiumCore 1.5.5+.
- **1.3.1** (2026-12-26) — only **General chat** goes to Discord, by the channel ImperiumEssentials 1.6.0+ marks (Trade does not leak; one player's /ignore does not silence another; without Essentials game chat does not go). Vanished players left out of notices; group dungeon = one notice. No IP ever reaches Discord (not with a color code inside, not typed in chat). Limit of 5 public notices and 20 alerts per minute. Alert channel follows the Core webhook without reloading. Live 1.1.1: `/live` answers "module off" when the module is down.
- **1.3.0** (2026-12-26) — **Live is now a module of this jar** (one jar less; Live folder, commands, permissions and texts unchanged; `modulos.live.ligado` turns it on/off; with the old Live jar installed the module stays off until you remove it). Only the **general chat** goes to Discord (party, clan, staff or trade chat never). **Staff alert channel** (`canais.alertas`): moderation, anticheat, permission watcher and translation turned off — notice only, never a ban, no IP; if ImperiumCore already sends alerts through its webhook this channel stays quiet (no double alert). **Boss and dungeon announcements from ImperiumCore events**, with the world. Network down: the wait grows up to 15 min (no hammering Discord or the log). Vanish read from ImperiumCore. All permissions show in the LuckPerms autocomplete from boot. Public API `AvisosDiscord.publico` for other plugins to send a notice (e.g. Realm Rift). Requires ImperiumCore 1.5.2+.
- **1.2.3** (2026-12-23) — admin status (reason the bot is off) and `/discordadm testar` samples in both languages.
- **1.2.2** (23/12/2026) — neutral default texts and values, without the original server's name (yours goes in the config and `idiomas/`).
- **1.2.1** — options editable in the ImperiumCore 1.4+ settings panel.
- **1.2.0** — ImperiumCore central audit; link gift as a single-use operation (per game and Discord account); safe mode; technical log;
  neutralized values on Discord; per-player language; complete en-US.
- **1.1.0** — My account and Admin screens, Realm Menu entry, name suggestions, pt-BR and en-US texts.
- **1.0.2–1.0.6** — independent security review (global pause no longer blocks everyone's linking, IPs hidden in the console) and
  optional database mirror (MariaDB/MySQL).
- **1.0.1** — secure linking (8-character code, global limit, in-game confirmation) and muted/banned blocking.
- **1.0.0** — first version.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.en.md) | Endless dungeon and elite creature hunts. |
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.en.md) | Clan wars. |
| <img src="../ImperiumLive/icone.png" alt="" width="32"> | [ImperiumLive](../ImperiumLive/README.en.md) | Migrated: now ships inside ImperiumDiscord. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.en.md) | Ranks and prestiges with configurable requirements. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.en.md) | Migrated: now ships inside ImperiumRegistro. |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.en.md) | Rewards for server list votes. |
