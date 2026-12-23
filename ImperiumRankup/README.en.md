<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumRankup — ranks, rankup and prestiges with an in-game visual editor

> Version 1.4.3 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does

ImperiumRankup creates a **rank ladder** for your server. Players gather what the next rank asks for — money, level, playtime, items, permissions — and use `/rankup` to climb. Each rankup can change the permission group, run commands, show a big title on screen and announce it to everyone.

After the top, the server can enable **prestiges**: the player restarts the ladder (optional) and earns a prestige title.

Everything is configured **in-game** through the visual editor (`/rankup3 editor`), with tabs for ranks, costs, rewards, messages, prestiges and general. `config.json` remains the source of truth, and the editor writes to it immediately, without a restart.

It was inspired by Rankup 3 for Minecraft: the placeholder names are the same, which makes migrating easier.

## Features

- `/rankup` with confirmation by **screen**, by **text** (type it again) or no confirmation.
- `/ranks`: screen with the whole ladder (done / you / next / locked), progress bar, requirements with ✔/✖ and what the next rank unlocks. Without the screen: a list in chat.
- `/maxrankup`: screen showing how far you can climb and how much it will cost; confirm and climb as many ranks as possible at once.
- Prestiges (`/prestige`, `/prestiges`) after the top, with optional return to the starting rank.
- Requirements: `dinheiro` (money), `nivel-rpg` (RPGLeveling), `nivel-mmo` (MMOSkillTree), `tempo-jogo` (playtime counted by the plugin itself, in online or active mode), `permissao` (permission), `grupo` (group), `item`, `placeholder` (PlaceholderAPI).
- Rankup rewards with prefixes `[console]`, `[jogador]`, `[mensagem]`, `[anuncio]`, `[discord]`, `[titulo] title | subtitle`.
- Safe group switching: only the rank group is changed; protected groups (VIP, staff…) are never removed.
- `%rankup_...%` placeholders (same names as Rankup 3).
- Discord announcements via webhook or DiscordBridge.
- Per-player data in JSON (default) or MySQL/MariaDB.
- Rankup and prestige charged **only once**, even with a double click, two admins at the same time or a server crash.
- Complete pt-BR and en-US languages; each player sees them in their own game language.
- Example config with 36 ready-made ranks (from Aldeão to Imperador) and 3 prestiges (disabled).

## Screens

- **Rank ladder** — `/ranks` (or `/escada`): the ladder, your progress and the requirements.
- **Rankup/prestige confirmation** — `/rankup` and `/prestige` (with `geral.confirmacao = "tela"`): shows the destination, cost and requirements; the confirmation runs exactly what it showed.
- **Max rankup** — `/maxrankup`; in the Realm Menu: **Character and progression › Max rankup**.
- **Prestiges** — `/prestiges`; in the Realm Menu: **Character and progression › Prestiges**.
- **Rankup (admin)** — `/rankup3`; in the Realm Menu: **Staff › Rankup (admin)** (permission `imperiumrankup.admin`): view a player, force rankup/prestige, set rank, add playtime, reset — with confirmation, picking the player from a list of those online.
- **Ladder editor** — `/rankup3 editor`: ranks, costs, rewards, messages, prestiges and general.

With ImperiumEssentials, the player card in the Realm Menu shows the **Realm rank**. The screens follow the standard Imperium screen template: path at the top, tabs, **Back**, **Home**, **Back to menu** (only with ImperiumEssentials) and **Close**. A screen never grants more than the command.

## Commands

### Players

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/rankup` | `/rankup` | Ranks up to the next rank (with confirmation per config) | open | Screen (if `geral.confirmacao = "tela"`); otherwise chat |
| `/ranks` (alias `/escada`) | `/ranks` | Shows the rank ladder and your progress | open | Screen (if `geral.ranksEmTela = true`); otherwise chat |
| `/maxrankup` (alias `/rankupmax`) | `/maxrankup` | Opens the screen to climb as many ranks as possible at once | open | Screen |
| `/maxrankup agora` | `/maxrankup agora` | Climbs every rank you can right now, without the screen | open | Chat |
| `/prestige` (alias `/prestigio`) | `/prestige` | Prestiges up (must be at the top) | open | Screen (confirmation, if `geral.confirmacao = "tela"`); otherwise chat |
| `/prestiges` (alias `/prestigios`) | `/prestiges` | Lists the prestiges and what each one gives | open | Screen |
| `/prestiges chat` | `/prestiges chat` | Lists the prestiges in chat | open | Chat |

### Administration

Main command `/rankup3` (alias `/irankup`). Without a subcommand, it opens the admin screen.

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/rankup3` | `/rankup3` | Opens the admin screen | `imperiumrankup.admin` | Screen |
| `/rankup3 reload` | `/rankup3 reload` | Reloads `config.json`, languages and integrations (waits for rankups in progress) | `imperiumrankup.admin` | Chat |
| `/rankup3 editor` | `/rankup3 editor` | Opens the ladder visual editor | `imperiumrankup.admin` | Screen |
| `/rankup3 forcerankup` | `/rankup3 forcerankup <player>` | Ranks the player up one rank without requirements or charges | `imperiumrankup.admin` | Chat |
| `/rankup3 forceprestige` | `/rankup3 forceprestige <player>` | Prestiges the player up without requirements | `imperiumrankup.admin` | Chat |
| `/rankup3 setrank` | `/rankup3 setrank <player> <rank>` | Puts the player in a rank | `imperiumrankup.admin` | Chat |
| `/rankup3 info` | `/rankup3 info <player>` | Shows rank, next rank, prestige, playtime and requirements | `imperiumrankup.admin` | Chat |
| `/rankup3 tempo` | `/rankup3 tempo <player> <minutes>` | Adds (or subtracts, with a negative number) playtime minutes | `imperiumrankup.admin` | Chat |
| `/rankup3 resetar` | `/rankup3 resetar <player>` | Returns the player to the starting rank, clears the prestige and removes prestige groups | `imperiumrankup.admin` | Chat |
| `/rankup3 teste` | `/rankup3 teste <nick> <value> <ref>` | Testing only (requires `permitirTestes: true`): proves the single delivery of a reward credit | `imperiumrankup.admin` | Chat |

Extra aliases can be set in `geral.apelidos` (they apply after a server restart).

## Permissions

| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumrankup.admin` | Administrators | All `/rankup3` subcommands, including the editor, and the "Rankup (admin)" entry in the Realm Menu |

Player commands require no permission. `permissao`-type requirements use whatever node you write in `alvo`.

## Configuration

File: `mods/ImperiumHub_ImperiumRankup/config.json` (created on first start from the example config). Reload: `/rankup3 reload` (the editor saves and applies on its own).

| Key | Default | What it does |
|---|---|---|
| `permitirTestes` | `false` | Testing only: enables `/rankup3 teste` |
| `geral.idioma` | `pt-BR` | Default message language (`pt-BR` or `en-US`) |
| `geral.idiomaPorJogador` | `true` | Each player sees messages in their own game language |
| `geral.prefixo` | `""` | Prefix before the plugin messages |
| `geral.confirmacao` | `tela` | Confirmation for `/rankup` and `/prestige`: `tela` (screen), `texto` (text) or `nenhuma` (none) |
| `geral.segundosConfirmacao` | `15` | Time to repeat the command in `texto` mode |
| `geral.cooldownSegundos` | `0` | Minimum wait between two rankups (0 = no wait) |
| `geral.anunciarPublico` | `true` | Announce to everyone when someone ranks up |
| `geral.tituloAoSubir` | `true` | Big title on the screen of whoever ranked up |
| `geral.ranksEmTela` | `true` | `/ranks` opens the screen (false = chat only) |
| `geral.requisitosSemIntegracao` | `ignorar` | Requirement of a missing mod (RPG, MMO, PlaceholderAPI): `ignorar` (counts as met) or `bloquear` (blocks) |
| `geral.rankInicial` | `default` | Rank id for players without a rank (empty = first in the ladder) |
| `geral.autosaveMinutos` | `5` | Player autosave interval |
| `geral.apelidos` | `ranks: escada`, `prestige: prestigio`, `prestiges: prestigios`, `maxrankup: rankupmax`, `rankup3: irankup` | Extra command aliases (read at server start) |
| `grupos.trocarGrupo` | `true` | Changes the permission group on rankup |
| `grupos.provedor` | `auto` | `auto` (LuckPerms if present, otherwise Hytale groups), `luckperms`, `hytale` or `nenhum` (none) |
| `grupos.protegidos` | `vip, vip+, mvp, admin, moderador, staff, OP` | Groups the plugin never removes — adjust to your group names |
| `economia.simbolo` | `R$ ` | Symbol before amounts (use `$ ` for dollars) |
| `economia.formato` | `pt-BR` | `pt-BR` (1.000,50) or `en-US` (1,000.50) |
| `economia.casasDecimais` | `0` | Decimal places shown |
| `economia.usarFormatoDaEconomia` | `false` | Use the economy's own formatting (VaultUnlocked) |
| `discord.modo` | `auto` | `auto` (webhook if filled in, otherwise DiscordBridge), `webhook`, `discordbridge` or `desligado` (off) |
| `discord.webhookUrl` | `""` | Channel webhook URL (never publish it; hidden from the settings screen) |
| `discord.nomeWebhook` | `ImperiumTale` | Name shown in Discord when using the webhook — change it to your server's name |
| `discord.anunciarRankup` | `false` | Announce every rankup in Discord (besides `[discord]` commands) |
| `discord.anunciarPrestigio` | `false` | Announce every prestige in Discord |
| `discord.mensagemRankup` | `🎉 **{{player}}** subiu para **{{next.name}}**!` | Rankup announcement text |
| `discord.mensagemPrestigio` | `🌟 **{{player}}** alcançou o prestígio **{{next.name}}**!` | Prestige announcement text |
| `armazenamento.tipo` | `json` | `json` (one file per player in `dados/jogadores/`) or `mysql` |
| `armazenamento.mysqlUrl` | `jdbc:mariadb://127.0.0.1:3306/hytale` | Database JDBC address (example; replace with yours) |
| `armazenamento.mysqlUsuario` | `hytale` | Database user (example) |
| `armazenamento.mysqlSenha` | `""` | Database password (hidden from the settings screen) |
| `armazenamento.mysqlTabela` | `imperiumrankup_jogadores` | Table used in `mysql` mode |
| `tempoDeJogo.modo` | `online` | `online` (all connected time, AFK included) or `ativo` (only counts while the player moves the camera or walks) |
| `tempoDeJogo.minutosParaInativo` | `5` | Active mode: idle for this many minutes, the following minutes don't count (1 to 60) |
| `tempoDeJogo.andarConta` | `true` | Active mode: walking also counts as activity |
| `tempoDeJogo.distanciaMinima` | `1.5` | Active mode: horizontal blocks needed to count as walking |
| `prestigios.ativado` | `false` | Turns prestiges on |
| `prestigios.resetarRank` | `true` | On prestige, return to the starting rank |
| `prestigios.lista` | 3 examples (Prestígio I to III) | Each with `id`, `nome`, `grupo`, `requisitos`, `comandos`, `mensagens` |
| `ranks` | 36 examples (Aldeão to Imperador) | Each with `id`, `nome`, `grupo` (empty = uses the id), `proximo` (empty = top), `requisitos` (`tipo`, `valor`, `alvo`, `cobrar`), `comandos`, `desbloqueia`, `mensagens` |

**The example ladder is a starting point, not ready for your server.** The 36 ranks come with money, RPG level (RPGLeveling) and playtime costs, and their `desbloqueia` lists and messages (in Portuguese) mention example perks (land blocks, homes, kits, shops, commands like `/worth` and `/feed`, crate keys) that depend on other plugins and on your rules. Before opening the server, review each rank's names, costs, groups, rewards and texts with `/rankup3 editor` (or in `config.json`) — or clear the list and build your own ladder.

Texts: `mods/ImperiumHub_ImperiumRankup/idiomas/pt-BR.lang` and `en-US.lang` (created on first start; the editable copy takes precedence over the one in the jar).

## Settings panel (ImperiumCore 1.4+)

With ImperiumCore 1.4 or newer, every `config.json` option can be edited through the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the config class range, the previous file becomes `.bak`, the plugin reloads right away and the change goes to the audit log. The database password and address and the Discord webhook never show. The ladder (`ranks`, `prestigios.lista`) is shown read-only — edit it in `/rankup3 editor`.

The `imperiumrankup.admin` permission shows in the `/permissoes` catalog and in LuckPerms (`/lp tree`, web editor), with autocomplete via `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` (or use the editor) and `/rankup3 reload`.

## Database (optional)

Rankup works without a database and offers two ways to use a MariaDB/MySQL database:

- **No database (factory default):** `armazenamento.tipo = "json"` — one file per player in `dados/jogadores/`. Everything works: ranks, prestiges, playtime, screens and audit.
- **Database as main storage:** `armazenamento.tipo = "mysql"` with `mysqlUrl`, `mysqlUsuario`, `mysqlSenha` and `mysqlTabela` of **your** database. Player data then lives in the database. The JDBC driver is looked up first on the server and then in the `lib/` folder inside the plugin folder (put the `mariadb-java-client` there if the log says it wasn't found).
- **Copy (mirror) for a website:** in `json` mode, ImperiumCore can copy the data into the `rankup_espelho` table — each player's rank, prestige, minutes played and rankups. The file remains the source of truth; only what changed is written, on its own thread, and anything pending while the database is down is resent automatically. The mirror only turns on if `mods/ImperiumHub_ImperiumCore/espelho.json` exists with `"ligado": true` and the `banco` block of your server; without that file, everything stays on disk. The table has the columns `tipo`, `chave`, `uuid`, `nick`, `dados` (JSON), `hash` and `atualizado_em`, with primary key (`tipo`, `chave`).

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), tested on 0.8.3 · Java 25.
- **ImperiumCore 1.3.3+** (audit, single operation, languages, scheduler and technical log; 1.4+ for the settings panel).

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — with it, the Realm Menu shows the Realm rank on the player card, Prestiges and Max rankup (Character and progression category) and Rankup (admin) under Staff; screens get **Back to menu**. It is also the `/money` with `op=` that pays money rewards only once.
- **VaultUnlocked** — `dinheiro` requirement and rank charges.
- **LuckPerms** — rank group switching (without it, native Hytale groups).
- **PlaceholderAPI** — `%rankup_...%` placeholders in other plugins and the `placeholder` requirement.
- **RPGLeveling** — `nivel-rpg` requirement.
- **MMOSkillTree** — `nivel-mmo` requirement.
- **DiscordBridge** — Discord announcements without a webhook.

**Recommended**
- **ImperiumDiscord** (rank role in Discord) and **ImperiumBanco** (limit per rank).
- A VaultUnlocked-compatible economy and LuckPerms, to use the full ladder.

## Installation

1. Stop the server.
2. Copy `ImperiumCore` (1.3.3+) and `ImperiumRankup-1.4.3.jar` into the `mods/` folder.
3. (Optional) Install the integrations you want: ImperiumEssentials, VaultUnlocked, LuckPerms, PlaceholderAPI, RPGLeveling, MMOSkillTree, DiscordBridge.
4. Start the server; the `mods/ImperiumHub_ImperiumRankup/` folder is created with `config.json`, `idiomas/` and `dados/jogadores/`.
5. Give `imperiumrankup.admin` to staff and adjust the ladder with `/rankup3 editor` (or edit the file and use `/rankup3 reload`). Change `discord.nomeWebhook` and review the example rank texts.

## How to translate

Texts live in `mods/ImperiumHub_ImperiumRankup/idiomas/` (`pt-BR.lang` default, `en-US.lang` complete). Each player sees screens and messages in their own game language (pt → pt-BR, en → en-US; other → the server default). For another language, create `idiomas/<code>.lang` (e.g. `es-ES.lang`) with the same keys — no recompiling; missing keys fall back to the default. With ImperiumCore, `/imperiumcore idioma exportar` generates the template file and `/imperiumcore idioma conferir` lists missing or extra keys. Then run `/rankup3 reload`. Each rank's names, messages and `desbloqueia` come from `config.json` and don't change per player.

## Audit and logs

Rankup writes to the **ImperiumCore central audit** (browse with `/auditoria` or Realm Menu › Staff):
- `rank.rankup` / `rank.prestigio` — who, rank and prestige before and after, requirements checked (each with ok/MISSING), charge (amount, balance before/after, items taken) and the reason for every refusal.
- `rank.adm.*` — forced rankup and prestige, setrank, reset and playtime (minutes before/after); `admin.*` — reload, info, panel and every editor save.
- `permissao.rank.grupo` — groups removed and given on each rankup, prestige or setrank.
- `rank.recompensa` / `dinheiro.rank.recompensa` — each reward command and its result.
- `dados.bloqueado` — unreadable player file (the player is locked; nothing is written over it).

**Never charged twice, never two ranks from one click:** each rankup is a Core **single operation**. A double click, two admins or a restart → "request already done", no charge. If the economy doesn't answer, items are taken only in part or the server crashes midway, the operation stays **pending for staff** under `/auditoria` › Operações — never repeated or undone on its own. With the audit journal stopped (safe mode), paid or rewarded rankups are refused; queries and screens keep working.

**Technical log:** warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumRankup/YYYY-MM-DD.jsonl`, with the operation id to link the error to what the player did.

## FAQ

**Will the plugin remove a player's VIP on rankup?** No. It only switches groups that belong to ladder ranks and never removes the groups listed in `grupos.protegidos`.

**I don't have RPGLeveling/MMOSkillTree. Does the level requirement block everything?** Not by default: with `geral.requisitosSemIntegracao = "ignorar"` the requirement counts as met. Use `bloquear` to prevent the rankup.

**I changed the aliases and they don't work.** Aliases are read at server start; restart.

**How do I migrate from Rankup 3?** Placeholders have the same names; the ladder is built in `/rankup3 editor` or in `config.json` (same concepts: requirements, commands, messages and prestiges).

**Is playtime Hytale's own?** No, it is counted by the plugin itself (minute by minute) and can be adjusted with `/rankup3 tempo`.

**Online time or active time?** You choose in `tempoDeJogo.modo`: `online` (default — all connected time) or `ativo` (only counts while the player moves the camera or walks). It's a single counter: switching modes neither resets nor duplicates it. The `/ranks` screen shows the active mode.

## Version history

- **1.5.1** (23/12/2026) — factory ranks without another server's perks (each server lists its own in `desbloqueia`), neutral webhook name and the author's site in the manifest.
- **1.4.3** — options editable through the ImperiumCore 1.4+ settings panel; permissions in the catalog and in LuckPerms.
- **1.4.2** — example ladder with 36 ranks (Imperador is the top); playtime mode `online` or `ativo`.
- **1.4.1** — playtime requirement in the example ladder; `resetar` removes prestige groups; uncertain charges stay pending for staff.
- **1.4.0** — central audit, rankup/prestige as a single operation safe against double clicks and restarts, safe mode, three-state economy and ImperiumCore required.
- **1.3.0** — screens on the standard template (ladder, prestiges, max rankup, admin panel), Realm Menu entries and nick suggestions.
- **1.2.0** — optional copy of the data into a MariaDB/MySQL database (ImperiumCore mirror).
- **1.0.1** — tasks on their own thread (or on the ImperiumCore scheduler) and pt-BR translation review.
- **1.0.0** — first version: rankup, ranks, maxrankup, prestiges, visual editor, placeholders and optional integrations.

## License

All rights reserved. Free to use on any server (including monetized servers); reselling, re-uploading or redistributing the plugin, modified or not, is not allowed. See LICENSE in LICENCA.md.
