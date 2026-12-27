![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumRankup-1.5.2)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumrankup)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumRankup — ranks, rankup and prestiges with a promotion ceremony and an in-game visual editor

> Version 1.5.2 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
ImperiumRankup creates a **rank ladder** for your server. Players gather what the next rank asks for (money, level, playtime, items,
permissions) and use `/rankup` to climb. Each rankup can change the permission group, run commands and become a **promotion
ceremony**: a big title, sound and particle for the player and an announcement for everyone. When the player changes **category**
(for example, from "Commoner" to "Military"), the announcement is special: sound and title on every online player's screen.

After the top, the server can enable **prestiges**: the player restarts the ladder (optional) and earns a prestige title.

Everything is configured **in game** through the visual editor (`/rankup3 editor`), with tabs for ranks, costs, rewards, messages,
prestiges and general. `config.json` remains the source of truth; the editor writes to it immediately, without a restart.

It was inspired by Rankup 3 for Minecraft: the placeholder names are the same, which makes migrating easier.

## Features
- `/rankup` with confirmation by **screen**, by **text** (type it again) or no confirmation.
- `/ranks`: screen with the whole ladder (done / you / next / locked), progress bar, requirements with ✔/✖ and what the next rank
  unlocks. Without the screen: a list in chat.
- `/maxrankup`: screen showing how far you can climb and how much it will cost; confirm and climb as many ranks as possible at once,
  never spending more than the screen showed.
- Prestiges (`/prestige`, `/prestiges`) after the top, with optional return to the starting rank.
- Requirements: `dinheiro` (money), `nivel-rpg` (RPGLeveling), `nivel-mmo` (MMOSkillTree), `tempo-jogo` (playtime, counted by the plugin
  itself in **online** or **active** mode), `permissao`, `grupo`, `item`, `placeholder` (PlaceholderAPI).
- **Promotion ceremony:** title, sound and particle on every rank; optional `categoria` field on each rank and a special announcement
  (sound and title for everyone) on category change. `/maxrankup` makes a single announcement at the end.
- Rankup rewards with the prefixes `[console]`, `[jogador]`, `[mensagem]`, `[anuncio]`, `[discord]`, `[titulo] title | subtitle`.
- Safe group switching: only rank groups are swapped; protected groups (VIP, staff…) are never removed.
- `%rankup_...%` placeholders (same names as Rankup 3).
- Discord announcements by webhook or through DiscordBridge.
- Per-player data in JSON (default) or MySQL/MariaDB.
- Rankup and prestige charged **only once**, even with a double click, two admins at the same time or a server crash.
- Full pt-BR and en-US languages; each player sees their own game language.
- Generic example ladder with 7 ranks in 3 categories (from Novato to Lenda) and 3 prestiges (disabled) — configure your whole
  ladder (as many ranks as you want, names, costs, groups and rewards) in `/rankup3 editor` or in `config.json`.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- **Rank ladder** — `/ranks` (or `/escada`): the ladder, your progress, the requirements and the playtime mode in effect.
- **Rankup/prestige confirmation** — `/rankup` and `/prestige` (with `geral.confirmacao = "tela"`): shows the destination, cost and
  requirements; confirming runs exactly what it showed.
- **Climb the maximum** — `/maxrankup`.
- **Prestiges** — `/prestiges`.
- **Rankup (admin)** — `/rankup3` (permission `imperiumrankup.admin`): view a player, force rankup/prestige, set a rank (picking it from
  a list), add playtime, reset — with confirmation, picking the player from a list of who is online.
- **Ladder editor** — `/rankup3 editor`: ranks (with the Category field), costs, rewards, messages, prestiges and general (with the
  ceremony switches).

Path in the **Realm Menu** (with ImperiumEssentials): **Character and progression › Climb the maximum** and **Character and progression
› Prestiges**; **Staff › Rankup (admin)**. The player card in the Realm Menu shows the **Realm Rank**.

Screens follow the standard Imperium screen template: path at the top, tabs, **Back**, **Home**, **Back to menu** (only with
ImperiumEssentials) and **Close**; dangerous actions ask **Confirm/Cancel**. A screen calls the same service as the command, never
allows more than it, and uses the viewer's game language.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /rankup | `/rankup` | Climbs to the next rank (with confirmation as configured) | free | Screen (if `geral.confirmacao = "tela"`); otherwise chat |
| /ranks (alias `/escada`) | `/ranks` | Shows the rank ladder and your progress | free | Screen (if `geral.ranksEmTela = true`); otherwise chat |
| /maxrankup (alias `/rankupmax`) | `/maxrankup` | Opens the screen to climb as many ranks as possible at once | free | Screen |
| agora | `/maxrankup agora` | Climbs every rank you can right now, no screen | free | Chat |
| /prestige (alias `/prestigio`) | `/prestige` | Climbs a prestige (you must be at the top) | free | Screen (confirmation, if `geral.confirmacao = "tela"`); otherwise chat |
| /prestiges (alias `/prestigios`) | `/prestiges` | Lists the prestiges and what each one gives | free | Screen |
| chat | `/prestiges chat` | Lists the prestiges in chat | free | Chat |

### Administration (`imperiumrankup.admin`)
Main command `/rankup3` (alias `/irankup`). With no subcommand it opens the admin screen.

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /rankup3 | `/rankup3` | Opens the admin screen | `imperiumrankup.admin` | Screen |
| reload | `/rankup3 reload` | Reloads `config.json`, languages and integrations (waits for rankups in progress) | `imperiumrankup.admin` | Chat |
| editor | `/rankup3 editor` | Opens the visual ladder editor | `imperiumrankup.admin` | Screen |
| forcerankup | `/rankup3 forcerankup <player>` | Moves the player up one rank with no requirements and no charge | `imperiumrankup.admin` | Chat |
| forceprestige | `/rankup3 forceprestige <player>` | Moves the player up one prestige with no requirements | `imperiumrankup.admin` | Chat |
| setrank | `/rankup3 setrank <player> <rank>` | Puts the player in a rank | `imperiumrankup.admin` | Chat |
| info | `/rankup3 info <player>` | Shows rank, next, prestige, playtime and requirements | `imperiumrankup.admin` | Chat |
| tempo | `/rankup3 tempo <player> <minutes>` | Adds (or subtracts, with a negative number) playtime minutes | `imperiumrankup.admin` | Chat |
| resetar | `/rankup3 resetar <player>` | Sends the player back to the starting rank, clears prestige and removes prestige groups | `imperiumrankup.admin` | Chat |
| teste | `/rankup3 teste <nick> <value> <ref>` | Proves single delivery of the reward credit (only with `permitirTestes`) | `imperiumrankup.admin` | Chat |

Extra aliases can be set in `geral.apelidos` (they apply after a server restart).

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumrankup.admin` | Administrators | All `/rankup3` subcommands, including the editor, and the "Rankup (admin)" entry in the Realm Menu |

Player commands need no permission. `permissao` requirements use the node you write in `alvo`.

## Configuration
File: `mods/ImperiumHub_ImperiumRankup/config.json` (created on first start from the example ladder). Reload: `/rankup3 reload` (the
editor already saves and applies on its own).

| Key | Default | What it does |
|---|---|---|
| `permitirTestes` | `false` | Enables `/rankup3 teste` (testing only; keep it `false`) |
| `geral.idioma` | `pt-BR` | Default message language (`pt-BR` or `en-US`) |
| `geral.idiomaPorJogador` | `true` | Each player sees their own game language |
| `geral.prefixo` | empty | Prefix before the plugin's messages |
| `geral.confirmacao` | `tela` | Confirmation for `/rankup` and `/prestige`: `tela` (screen), `texto` (text) or `nenhuma` (none) |
| `geral.segundosConfirmacao` | `15` | Time to repeat the command in `texto` mode |
| `geral.cooldownSegundos` | `0` | Minimum wait between two rankups (0 = none) |
| `geral.anunciarPublico` | `true` | Master switch for public rankup announcements |
| `geral.tituloAoSubir` | `true` | Big title on the screen of the player who ranked up |
| `geral.ranksEmTela` | `true` | `/ranks` opens the screen (false = chat only) |
| `geral.requisitosSemIntegracao` | `ignorar` | Requirement from a missing mod (RPG, MMO, PlaceholderAPI): `ignorar` (counts as met) or `bloquear` (block) |
| `geral.rankInicial` | `default` | Rank id for players with no rank yet (empty = first rank of the ladder) |
| `geral.autosaveMinutos` | `5` | Interval of the automatic player save |
| `geral.apelidos` | `ranks: escada`, `prestige: prestigio`, `prestiges: prestigios`, `maxrankup: rankupmax`, `rankup3: irankup` | Extra command aliases (read at server start) |
| `anuncios.cadaRank` | `true` | Announce every rankup to everyone (also needs `geral.anunciarPublico`) |
| `anuncios.trocaCategoria` | `true` | Special announcement (chat, sound and title for everyone) when the player changes category |
| `anuncios.tituloParaTodosNaCategoria` | `true` | On category change, big title on every online player's screen too (false = chat only) |
| `anuncios.somSubida` | `SFX_Discovery_Z1_Short` | Sound for the player who ranked up (game sound id; empty = none) |
| `anuncios.somCategoria` | `SFX_Event_Chapter_1_Complete_Sting` | Sound for everyone on category change (empty = none) |
| `anuncios.particulaSubida` | `Upgrade_Celebration` | Particle around the player who ranked up (game particle id; empty = none) |
| `anuncios.particulaCategoria` | `Effect_Crown_Gold` | Particle around the player who changed category |
| `grupos.trocarGrupo` | `true` | Switches the permission group on rankup |
| `grupos.provedor` | `auto` | `auto` (LuckPerms if present, otherwise Hytale groups), `luckperms`, `hytale` or `nenhum` (none) |
| `grupos.protegidos` | `vip, vip+, mvp, admin, moderador, staff, OP` | Groups the plugin never removes (adjust to your group names) |
| `economia.simbolo` | empty | Symbol before amounts (empty = server currency from ImperiumCore 1.4.4+; then `formato` and `casasDecimais` come from there) |
| `economia.formato` | `pt-BR` | `pt-BR` (1.000,50) or `en-US` (1,000.50) |
| `economia.casasDecimais` | `0` | Decimal places shown |
| `economia.usarFormatoDaEconomia` | `false` | Use the economy's own formatting (VaultUnlocked) |
| `discord.modo` | `auto` | `auto` (webhook if filled in, otherwise DiscordBridge), `webhook`, `discordbridge` or `desligado` (off) |
| `discord.webhookUrl` | empty | Channel webhook URL (it is a secret: never publish it) |
| `discord.nomeWebhook` | `ImperiumRankup` | Name shown on Discord when using the webhook |
| `discord.anunciarRankup` | `false` | Announce every rankup on Discord (besides `[discord]` commands) |
| `discord.anunciarPrestigio` | `false` | Announce every prestige on Discord |
| `discord.mensagemRankup` | `🎉 **{{player}}** subiu para **{{next.name}}**!` | Rankup announcement text |
| `discord.mensagemPrestigio` | `🌟 **{{player}}** alcançou o prestígio **{{next.name}}**!` | Prestige announcement text |
| `armazenamento.tipo` | `json` | `json` (one file per player in `dados/jogadores/`) or `mysql` |
| `armazenamento.mysqlUrl` | `jdbc:mariadb://127.0.0.1:3306/hytale` | Database JDBC address (example; use yours) |
| `armazenamento.mysqlUsuario` | `hytale` | Database user (example) |
| `armazenamento.mysqlSenha` | empty | Database password |
| `armazenamento.mysqlTabela` | `imperiumrankup_jogadores` | Table used in `mysql` mode |
| `tempoDeJogo.modo` | `online` | `online` (all connected time, AFK included) or `ativo` (active: only counts while the player moves the camera or walks) |
| `tempoDeJogo.minutosParaInativo` | `5` | Active mode: idle for this many minutes, the following minutes don't count (1 to 60) |
| `tempoDeJogo.andarConta` | `true` | Active mode: walking also counts as activity |
| `tempoDeJogo.distanciaMinima` | `1.5` | Active mode: horizontal blocks needed to count as walking |
| `prestigios.ativado` | `false` | Enables prestiges |
| `prestigios.resetarRank` | `true` | On prestige, go back to the starting rank |
| `prestigios.lista` | 3 examples (Prestígio I to III) | Each with `id`, `nome`, `grupo`, `requisitos`, `comandos`, `mensagens` |
| `ranks` | 7 examples (Novato to Lenda, categories Iniciante/Aventureiro/Lenda) | Each with `id`, `nome`, `grupo` (empty = uses the id), `categoria` (optional), `proximo` (empty = top), `requisitos` (`tipo`, `valor`, `alvo`, `cobrar`), `comandos`, `desbloqueia`, `mensagens` |

**Categories:** each rank's `categoria` field is optional and empty in the example ladder, so out of the box there is only the per-rank
announcement. Fill in the ranks' category (in the editor, Ranks tab, or in `config.json`) to get the special announcement: when the
destination rank has a different category from the current one, the public message is the rank's own (or the default category-change
one), the player sees "NEW CATEGORY", everyone hears `anuncios.somCategoria` and, with `tituloParaTodosNaCategoria`, sees the title.
Sound, particle and title never block a rankup: if they fail, they only go to the log.

**The example ladder is a starting point.** The 7 ranks come with money-only costs (1,000 to 250,000, no other mods needed) and
the `desbloqueia` lists are empty so each server can describe its own perks. Before opening the server, review with `/rankup3 editor` (or in
`config.json`) the names, costs, groups, rewards and texts of each rank, or delete the list and build your own ladder.

Texts: `mods/ImperiumHub_ImperiumRankup/idiomas/pt-BR.lang` and `en-US.lang` (created on first start; the editable copy wins over the
one in the jar).

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, the `config.json` options above are editable in game through **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
config class itself, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit. The database
password and the webhook are masked and can't be edited on screen. The ladder (`ranks`, `prestigios.lista`) is edited in `/rankup3 editor`.

The `imperiumrankup.admin` permission shows up in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms**
(`/lp tree imperiumrankup`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` (or use the editor) and run `/rankup3 reload`: everything works the same.

## Database (optional)
The plugin works in two modes, chosen in `armazenamento.tipo`:
- **No database (factory default, `json`):** one file per player in `dados/jogadores/`. Ranks, prestiges, playtime, ceremony, screens
  and audit all work normally.
- **With a MariaDB/MySQL database (`mysql`):** fill in `mysqlUrl`, `mysqlUsuario`, `mysqlSenha` and `mysqlTabela` with **your**
  database's details. Player data then lives in the database, and the plugin creates the table on its own on the first connection. The
  JDBC driver is looked up first in the server and then in the `lib/` folder inside the plugin folder (put `mariadb-java-client` there if
  the log says it wasn't found). Everything else (screens, ceremony, audit) stays the same.

**Copy (mirror) for a website or panel:** in `json` mode, ImperiumCore can copy the data to the `rankup_espelho` table (each player's
rank, prestige, minutes played and rankups). The file remains the source of truth: only what changed is written and, if the database
goes down, the backlog is resent on its own when it comes back. To enable: create `mods/ImperiumHub_ImperiumCore/espelho.json` with
`"ligado": true`, `"segundos"` and the `"banco"` block (`host`, `porta`, `base`, `usuario`, `senha`) and create the table in your database:

```sql
CREATE TABLE IF NOT EXISTS rankup_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To disable: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.3` (1.4+ for the settings panel).

**Integrates with (optional — works without)**
- **ImperiumEssentials** (1.4.2+) — Realm Rank on the player card, Prestiges and Climb the maximum in the **Realm Menu** (Character and
  progression category) and Rankup (admin) under Staff; screens get **Back to menu**. It is also the `/money` with `op=` that pays money
  rewards only once.
- **VaultUnlocked** — `dinheiro` requirement and rank charging.
- **LuckPerms** — rank group switching (without it, native Hytale groups) and node autocomplete.
- **PlaceholderAPI** — `%rankup_...%` placeholders in other plugins and the `placeholder` requirement.
- **RPGLeveling** — `nivel-rpg` requirement.
- **MMOSkillTree** — `nivel-mmo` requirement.
- **DiscordBridge** — Discord announcements without a webhook.

**Recommended**
- **ImperiumDiscord** (rank role on Discord) · **ImperiumBanco** (per-rank limit) · a VaultUnlocked-compatible economy and LuckPerms, to
  use the full ladder.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| EssentialsPlus (economy) or any other mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: a rank-up whose rewards include a `money` command is refused (nothing is charged). Nothing is ever paid twice. | For money rewards, let ImperiumEssentials 1.4.2+ own `/money`; otherwise prefer item or key rewards. |

## Installation
1. Stop the server.
2. Put `ImperiumCore` and `ImperiumRankup-1.5.1.jar` in `mods/`.
3. (Optional) Install the integrations you want: ImperiumEssentials, VaultUnlocked, LuckPerms, PlaceholderAPI, RPGLeveling,
   MMOSkillTree, DiscordBridge.
4. Start the server; the `mods/ImperiumHub_ImperiumRankup/` folder is created with `config.json`, `idiomas/` and `dados/jogadores/`.
5. Give `imperiumrankup.admin` to staff and adjust the ladder with `/rankup3 editor` (or edit the file and run `/rankup3 reload`).
   Review the example rank texts and, if you want the special announcement, fill in the categories.

Undo: remove the jar. Player data stays in `dados/jogadores/` (or in your database).

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` is complete. On first start the plugin copies both to `mods/ImperiumHub_ImperiumRankup/idiomas/`; edit the copy and run
`/rankup3 reload`. A missing key falls back to the original file. Screens, replies and announcements (including the category-change
title) follow the recipient's game language (pt → pt-BR, en → en-US). Other languages without recompiling (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumRankup` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` →
`/imperiumcore idioma conferir ImperiumRankup <code>` → restart. Each rank's names, categories, messages and `desbloqueia` come from
`config.json` and don't change per player.

## Audit and logs
Rankup writes to the **ImperiumCore central audit** (append-only journal with a hash chain; view it in `/auditoria`, Realm Menu › Staff):
- `rank.rankup` / `rank.prestigio` — who, rank and prestige before and after, requirements checked (each ok/MISSING), charge (amount,
  balance before/after, items taken) and the reason for each refusal.
- `rank.adm.*` — forced rankup and prestige, setrank, reset and playtime (minutes before/after); `admin.*` — reload, info, panel and
  every editor save.
- `permissao.rank.grupo` — groups removed and given on each rankup, prestige or setrank.
- `rank.recompensa` / `dinheiro.rank.recompensa` — each reward command and its result.
- `dados.bloqueado` — a player's file is unreadable (the player is locked; nothing is written over it).

**Never charged twice, never two ranks for one click:** each rankup is a Core **single-use operation**. Double click, two admins or a
restart → "request already done", no charge. If the economy doesn't answer, items are only partly removed or the server crashes midway,
the operation is left **pending for staff** in `/auditoria` › Operations, never repeated or undone on its own.

**Safe mode:** if the audit journal stops writing, paid or rewarded rankups are refused (with a notice); lookups and screens keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumRankup/YYYY-MM-DD.jsonl`, with the operation id
to link the error to what the player did.

## FAQ
- **Will the plugin remove a player's VIP on rankup?** No. It only swaps groups that belong to ladder ranks and never removes the groups
  listed in `grupos.protegidos`.
- **I don't have RPGLeveling/MMOSkillTree. Does the level requirement block everything?** Not by default: with
  `geral.requisitosSemIntegracao = "ignorar"` the requirement counts as met. Use `bloquear` to block the rankup.
- **Online time or active time?** You choose in `tempoDeJogo.modo`: `online` (default, all connected time) or `ativo` (only counts while
  the player moves the camera or walks). It is a single counter: switching modes never resets or duplicates it. The `/ranks` screen shows
  the mode in effect.
- **Is the playtime Hytale's?** No, it is counted by the plugin itself (minute by minute) and can be adjusted with `/rankup3 tempo`.
- **The special category announcement doesn't show.** The example ranks have no `categoria`. Fill in the field on the ranks and check
  `anuncios.trocaCategoria`.
- **I want quiet rankups.** Leave `anuncios.somSubida`/`particulaSubida` empty, or turn off `anuncios.cadaRank` (public announcement
  only) or `geral.tituloAoSubir`.
- **I changed the aliases and they don't work.** Aliases are read at server start; restart.
- **How do I migrate from Rankup 3?** The placeholders have the same names; the ladder is built in `/rankup3 editor` or in `config.json`
  (same concepts: requirements, commands, messages and prestiges).

## Version history
- **1.5.2** (2026-12-23) — generic example ladder (7 ranks in 3 categories: Iniciante, Aventureiro, Lenda; money only); empty factory `economia.simbolo` = server currency (ImperiumCore 1.4.4+); `/rankup3 reload` integrations summary in the language of whoever asks.
- **1.5.1** (23/12/2026) — example ranks without ready-made perks (`desbloqueia` empty so each server describes its own) and a neutral
  webhook name (`ImperiumRankup`).
- **1.5.0** — promotion ceremony: title, sound and particle on every rank; `categoria` field and a special announcement (sound and title
  for everyone) on category change; `anuncios.*` options in the panel and the editor.
- **1.4.4** — the admin panel picks the rank from a list (setrank without typing).
- **1.4.3** — options editable through the ImperiumCore 1.4+ settings panel; permissions in the catalog and in LuckPerms.
- **1.4.2** — 36-rank example ladder (Imperador is the top); playtime mode `online` or `ativo`.
- **1.4.1** — playtime requirement in the example ladder; `resetar` removes prestige groups; uncertain charges are left pending for staff.
- **1.4.0** — central audit, rankup/prestige as a single-use operation safe against double clicks and restarts, safe mode and
  ImperiumCore required.
- **1.3.0** — standard-template screens (ladder, prestiges, climb the maximum, admin panel), Realm Menu entries and nick suggestions.
- **1.2.0** — optional copy of the data to a MariaDB/MySQL database (ImperiumCore mirror).
- **1.0.1** — tasks on their own thread (or on the ImperiumCore scheduler) and pt-BR translation review.
- **1.0.0** — first version: rankup, ranks, maxrankup, prestiges, visual editor, placeholders and optional integrations.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.en.md) | Chat and announcements between server and Discord. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.en.md) | Essential commands: economy, homes, warps, kits, punishments. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.en.md) | Daily reward, quests and season pass. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.en.md) | Live-data holograms and server guide. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.en.md) | Playtime ranking with rewards. |
