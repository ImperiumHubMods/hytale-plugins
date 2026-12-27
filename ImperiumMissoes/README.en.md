![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumMissoes-1.2.6)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiummissoes)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumMissoes — daily rewards, quests and a seasonal Pass

> Version 1.2.6 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does

Gives players a reason to come back every day. With `/recompensas` they claim the daily prize and build a streak of consecutive days: the cycle has 7 prizes (the 7th is the biggest) and there are streak milestones with bonuses and titles. One missed day can be forgiven: every 7 days in a row the player saves 1 pardon.

With `/missoes` they get daily and weekly quests drawn just for them (no repeated category), such as defeating creatures, breaking blocks, harvesting, fishing, crafting, voting or staying online. Once completed, the prize arrives immediately. One daily quest can be swapped per day.

The **seasonal Pass** (`/passe`) adds points from daily rewards and quests: levels with a free track and a VIP track. A new season resets the Pass, but titles stay. **Titles** (`/titulos`) appear in chat in place of the rank.

## Features

- Daily reward with streak, 7-day cycle, milestones and a "pardon" for a missed day.
- Daily quests (renew at midnight) and weekly quests (renew on Monday), weighted draw, per player.
- 11 trigger types: MATAR (kill), CHEFE (boss), MASMORRA (dungeon), QUEBRAR (break), COLHER (harvest), PESCAR (fish), CRAFTAR (craft), VOTAR (vote), ONLINE, MUNDO (world), CONQUISTA (achievement). Types whose mod is not installed leave the draw automatically.
- Anti-abuse: player-placed blocks do not count when broken; idle (AFK) time does not count as online.
- Seasonal Pass (default 50 levels × 60 points) with free and VIP tracks (by permission).
- Exclusive titles tied to LuckPerms groups.
- Daily and weekly safety caps on money and keys (the excess is cut, announced and recorded).
- Catalog (quests, prizes, Pass, titles) editable in `catalogo.json`, reloaded without restarting.
- Every prize is a single-use operation: nothing is ever given twice.
- Every `config.json` option editable from the in-game admin panel (with ImperiumCore 1.4+).

## Screens

- **Player screen** with 4 tabs — Daily reward, Quests, Realm Pass and Titles. Opens with `/recompensas`, `/missoes`, `/passe` or `/titulos` (each on its tab) or from the **Realm Menu**: Daily reward under **Kits and rewards**, Quests and Realm Pass under **Adventure and events**, Titles under **My profile**. Standard Imperium layout (path, tabs, Back, Home, Back to menu, Close): Pass and Titles are paged and swapping a daily quest asks for confirmation. Buttons do the same as the subcommands.
- **Admin panel** — `/missoesadm` or **Realm Menu › Staff › Quests (admin)**, following the standard Imperium screen template (path, tabs, Back, Home, Back to menu, Close): status, reload, view a player (picked from an online list), add Pass points, give/remove a title, reset (dailies, weeklies, pass, streak, all) and claim on the player's behalf — all with confirmation. `simular` stays in chat.

The screen uses the viewer's game language (pt-BR or en-US). Permissions are the same as the commands — a screen never allows more.

## Commands

### Players (free)

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/recompensas` | `/recompensas` | Opens the screen on the daily reward tab | free | Screen |
| `/recompensas resgatar` | `/recompensas resgatar` | Claims today's prize | free | Chat |
| `/missoes` | `/missoes` | Opens the screen on the quests tab | free | Screen |
| `/missoes lista` | `/missoes lista` | Lists daily and weekly quests with progress | free | Chat |
| `/missoes trocar` | `/missoes trocar <number>` | Swaps daily quest no. 1, 2 or 3 (daily limit) | free | Chat |
| `/passe` | `/passe` | Opens the screen on the Pass tab | free | Screen |
| `/passe resgatar` | `/passe resgatar` | Claims reached Pass levels (free and, if owned, VIP) | free | Chat |
| `/titulos` | `/titulos` | Opens the screen on the titles tab | free | Screen |
| `/titulos usar` | `/titulos usar <title>` | Uses an unlocked title | free | Chat |
| `/titulos tirar` | `/titulos tirar` | Removes the current title | free | Chat |

### Administration (the console can do everything)

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/missoesadm` | `/missoesadm` | Opens the admin panel | `imperiummissoes.admin` | Screen |
| `/missoesadm status` | `/missoesadm status` | Summary: active triggers, catalog, Pass, database | `imperiummissoes.admin` | Chat |
| `/missoesadm recarregar` | `/missoesadm recarregar` | Reloads config, languages and catalog; reopens the database | `imperiummissoes.admin` | Chat |
| `/missoesadm ver` | `/missoesadm ver <nick>` | Shows everything about a player (streak, Pass, quests, titles, caps) | `imperiummissoes.admin` | Chat |
| `/missoesadm pontos` | `/missoesadm pontos <nick> <points>` | Adds (or removes, if negative) Pass points | `imperiummissoes.admin` | Chat |
| `/missoesadm dartitulo` | `/missoesadm dartitulo <nick> <title>` | Unlocks a title | `imperiummissoes.admin` | Chat |
| `/missoesadm tirartitulo` | `/missoesadm tirartitulo <nick> <title>` | Removes a title | `imperiummissoes.admin` | Chat |
| `/missoesadm resetar` | `/missoesadm resetar <diarias\|semanais\|passe\|sequencia\|tudo> <nick>` | Resets the chosen part (an already paid prize is never reopened) | `imperiummissoes.admin` | Chat |
| `/missoesadm resgatar` | `/missoesadm resgatar <diaria\|passe> <nick> [--vip=sim]` | Delivers as if the player had claimed (support) | `imperiummissoes.admin` | Chat |
| `/missoesadm simular` | `/missoesadm simular <type> <nick> <value> [--qtd=N]` | Simulates a trigger (matar, chefe, masmorra, quebrar, colher, pescar, craftar, votar, online, mundo, conquista) | `imperiummissoes.admin` | Chat |

## Permissions

| Node | Who should have it | What it grants |
|---|---|---|
| `imperiummissoes.admin` | Administrators | All of `/missoesadm` and the admin panel |
| `imperiummissoes.passe.vip` | Players who bought/earned the VIP Pass | VIP track of the Pass (node configurable in `catalogo.json` → `passe.permissaoVip`) |
| `imperiummissoes.trocas.extra` | VIP (optional) | +1 daily quest swap per day (node configurable in `missoes.permissaoTrocaExtra`) |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus /vanish) in lists and nick suggestions (node shared by all Imperium plugins) |

## Configuration

Folder: `mods/ImperiumHub_ImperiumMissoes/` — `config.json` (below) and `catalogo.json` (quests and prizes). Reload: `/missoesadm recarregar` (save intervals only change on restart).

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Default text language |
| `prefixo` | `&8[&6Reino&8] &r` | Chat message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone of the day/week reset (set yours) |
| `banco.*` | empty | See "Database (optional)" |
| `servidor` | `principal` | Server name stored in the database (for networks with several servers) |
| `tetos.dinheiroDia` / `dinheiroSemana` / `chavesDia` | `6000` / `60000` / `6` | Anti-abuse caps |
| `missoes.diarias` / `semanais` | `3` / `3` | Number of quests (0–5) |
| `missoes.trocasPorDia` | `1` | Free swaps per day (0–5) |
| `missoes.permissaoTrocaExtra` | `imperiummissoes.trocas.extra` | Node granting +1 swap |
| `missoes.categoriasDiferentes` | `true` | No repeated category in the draw |
| `gatilhos.minutosParadoAfk` | `5` | Idle minutes to count as AFK |
| `gatilhos.posicoesColocadas` | `200000` | How many placed-block positions to remember |
| `gatilhos.segundosMesmaPosicao` | `120` | Same position broken again within this time does not count |
| `gatilhos.segundosVotos` | `30` | Vote reading interval (ImperiumVotos) |
| `avisos.lembreteLogin` / `segundosAposEntrar` | `true` / `8` | Reward reminder on join |
| `avisos.tituloNaTela` | `true` | Big on-screen title when completing a quest/levelling up |
| `avisos.anunciarMarcos` | `true` | Announces Pass and streak milestones to everyone |
| `titulos.ativo` | `true` | Enables chat titles |
| `titulos.comandoPor` / `comandoTirar` | `lp user {nick} parent add {grupo}` / `lp user {nick} parent remove {grupo}` | Console commands for titles |
| `espelho.segundos` / `eventos` / `niveisPublicos` | `60` / `true` / `[10,20,30,40,50]` | Database copy and public events (database only) |
| `nomesChaves` | comum, rara, epica, lendaria | Display name of each crate |
| `comandoDinheiro` | `money add {nick} {valor}` | Console command that pays (`op=` is added automatically) |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Console command that gives keys |
| `permitirJogadorTeste` | `false` | Development tests only (test player in `/missoesadm`). Keep `false` |
| `segundosSalvar` | `30` | Data save interval |
| `segundosPorComando` | `10` | Maximum wait for each prize command |

**`catalogo.json`** — quests, daily reward (7-day cycle and milestones), Pass (season, levels, points per level, free/VIP prizes, `permissaoVip`), titles (id, name, color, LuckPerms group) and milestones. Created from the default catalog in the jar; an invalid catalog keeps the previous one. The factory season is an example **with no deadline** (`"passe": {"temporada": {"id": "t1", "nome": "Temporada 1", "inicio": "", "fim": ""}}`): the Pass stays open until you set your own dates (`YYYY-MM-DD`); changing the `id` starts a new season. Default prizes use the `comum`, `rara`, `epica` and `lendaria` Better LootBox crates and `titulo_<id>` LuckPerms groups — create them on your server or change the catalog. Default texts are in Portuguese; translate them in the catalog. It does not appear in the settings panel (edit the file and run `/missoesadm recarregar`).

Data: `dados/jogadores/<uuid>.json` (with `.bak`) and `dados/nicks.json`. Texts: `Server/Languages/<language>/imperiummissoes.lang` (pt-BR and en-US).

## Settings panel (ImperiumCore 1.4+)

With **ImperiumCore 1.4+**, every option in `config.json` can be edited in game on the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the plugin's ranges, the previous file becomes `.bak`, the plugin reloads immediately and the change is audited. Database details and passwords never appear; options that run commands (`comandoDinheiro`, `comandoChave`, `titulos.comandoPor`…) only change with `imperiumcore.config.comandos`. `catalogo.json` stays in the file.

The plugin's permissions appear in the **`/permissoes`** catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/missoesadm recarregar`.

## Database (optional)

- **No database (factory default — `banco` empty):** everything works with the plugin folder files only — data, screens, single-use operations and audit (ImperiumCore local journal). Nothing connects.
- **With MariaDB/MySQL:** progress, active quests, history and season also go to the plugin's own tables (`missao_*`) for a website or dashboard, and the levels in `espelho.niveisPublicos` become public events. The file stays the source of truth; a database outage never stops the game and pending changes are resent.
- **How to enable:** fill in the `banco` block in `config.json` (`host`, `porta` 3306, `base`, `usuario`, `senha` and, optionally, `parametros`, `tamanhoPool`, `segundosConectar`, `segundosConsulta`). With ImperiumCore 1.4.3+, `banco.ligado: false` turns it off for good, even with the details filled in — and, since 1.2.5, it doesn't use a connection shared by another ImperiumHub plugin either (`usarBancoDaPonte`). The tables **are not created by the plugin**: the SQL schema comes in the download package — apply it to your database. Without the tables, the plugin warns in the log and just doesn't mirror.
- The connection (which has a password) stays only in the file: the Settings screen never shows it.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the settings panel).

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — appears in the **Realm Menu** (Daily reward, Quests, Realm Pass and Titles open their tab directly; admin under Staff) and pays money prizes with `money add … op=`, never twice. Without it (or with another plugin's `/money`), money prizes stay pending for staff — never retried by themselves.
- **Better LootBox** — crate key prizes.
- **LuckPerms** — title groups and the VIP Pass permission.
- **ImperiumVotos** — VOTAR quests.
- **Endgame & QoL** (CHEFE and CONQUISTA) · **MajorDungeons** (CHEFE and MASMORRA) · **GoneFishing** (PESCAR).
- **EssentialsPlus** — chat format showing the title.
- **VaultUnlocked** — declared only for load order and reading the economy's answer; payment goes through the console command.

**Recommended**
- ImperiumTempo · ImperiumSorte · ImperiumRankup.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| EssentialsPlus (economy) or any other mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: the money prize stays pending for staff and is never retried on its own. Nothing is ever paid twice. | For money rewards, let ImperiumEssentials 1.4.2+ own `/money`; otherwise prefer item or key rewards. |

## Installation

1. Stop the server.
2. Put `ImperiumCore` and `ImperiumMissoes-1.2.2.jar` in `mods/`.
3. Install the optional mods you want (ImperiumEssentials for money, Better LootBox, LuckPerms etc.).
4. Start the server; `mods/ImperiumHub_ImperiumMissoes/` is created with `config.json` and `catalogo.json`.
5. Adjust the catalog and config (Better LootBox crates and `titulo_*` LuckPerms groups — create them or change the catalog) and `fusoHorario`.
6. `/missoesadm recarregar`.

## How to translate

- Texts live in `Server/Languages/pt-BR/imperiummissoes.lang` (default) and `en-US/imperiummissoes.lang`, as `key = text` with `{{name}}` markers and `&` colors — keep the markers.
- On first start the plugin copies them to `mods/ImperiumHub_ImperiumMissoes/idiomas/`; edit the copy and run `/missoesadm recarregar`. Missing keys fall back to the default.
- Each player sees screens and notices in their own game language (pt → pt-BR, en → en-US); broadcasts and the console use the server `idioma`. Quest, prize and title names come from `catalogo.json` (translate them there).
- New languages (e.g. `es-ES.lang`) without recompiling, through ImperiumCore: `/imperiumcore idioma exportar ImperiumMissoes` → copy to `idiomas/<code>.lang`, translate and check with `/imperiumcore idioma conferir ImperiumMissoes <code>`.

## Audit and logs

Quests write to the **ImperiumCore central audit** (append-only journal with a hash chain; browse with `/auditoria`, Realm Menu › Staff):
- **Prizes** (daily, quest, Pass): player, operation id, money, keys, titles, points, cap cut and the outcome (delivered / repeated / refused / pending for staff).
- **Progress:** quest completed, quest swapped, Pass level, title earned/equipped/removed, milestone announcements.
- **Staff:** panel opened, reload, view, points (before/after), give/remove title, reset (state before), claim, simulate.

**Never given twice.** Each prize is an ImperiumCore **single-use operation** with a deterministic id (day, quest + period, season + level + track). Double click, two admins or a restart midway → "already recorded". Money goes through `money add … op=<ref>` (ImperiumEssentials 1.4.2+). After a crash, only what is proven in the player's file is completed; the rest stays **pending for staff** in `/auditoria` › Operations.

**Safe mode.** If the audit journal stops writing, claims are refused with a notice and quests that reach their goal wait; progress, screens and queries keep working.

**Technical log:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumMissoes/YYYY-MM-DD.jsonl`.

**Not recorded here:** the wallet balance belongs to the economy provider (ImperiumEssentials records its own `money add`); key delivery belongs to Better LootBox.

## FAQ

**I missed a day — did I lose my streak?** Not necessarily: every 7 days in a row you save 1 pardon that covers one missed day.

**Why don't blocks I placed myself count?** Anti-abuse: player-placed blocks are ignored.

**No fishing/dungeon quests show up.** The mod for that type is not installed; those quests leave the draw until it is.

**I got less money than the quest said.** You hit the daily or weekly cap; the excess is cut and announced.

**How do I unlock the VIP Pass track?** Give the `imperiummissoes.passe.vip` permission to the group.

**Does it work without a database?** Yes. The database is only a copy for a website; data lives in files.

**The money prize did not arrive.** Without ImperiumEssentials 1.4.2+ it stays pending for staff in `/auditoria` › Operations.

## Version history
- **1.2.6** (2026-12-24) — neutral factory Pass: sample season "Temporada 1" with no dates (= no deadline, no warning), default catalog titles and texts without "Temporada I"; an existing `catalogo.json` stays the same.
- **1.2.5** (2026-12-23) — `banco.ligado: false` also applies to the shared connection; `/missoesadm status` and `recarregar` in both languages; money shown with the server's currency symbol (ImperiumCore 1.4.4+; was a fixed "R$").
- **1.2.2** (2026-12-23) — config editable in the ImperiumCore 1.4+ admin panel (Realm Menu › Staff › Settings), with range checks, `.bak` and reload; player screen in the new layout (paged Pass and Titles, swap confirmation) and full en-US.
- **1.2.1** (2026-12-23) — security review: economy check (ImperiumEssentials 1.4.2+), uncertain answers pending for staff, staff requests never duplicated, current name in commands.
- **1.2.0** (2026-12-23) — central audit, single-use operation for every prize, proof in the player file with safe recovery, safe mode, per-player language, technical log.
- **1.1.0** (2026-12-23) — admin panel screen, Realm Menu, nick suggestions, pt-BR and en-US.
- **1.0.0** — first version: daily reward, daily/weekly quests, Realm Pass and titles.

## License

Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.en.md) | Endless dungeon and elite creature hunts. |
| <img src="../ImperiumCompeticao/icone.png" alt="" width="32"> | [ImperiumCompeticao](../ImperiumCompeticao/README.en.md) | 1v1 PvP colosseum, seasons and events. |
| <img src="../ImperiumHistoria/icone.png" alt="" width="32"> | [ImperiumHistoria](../ImperiumHistoria/README.en.md) | Story with NPCs, guild and professions. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.en.md) | Scheduled cooperative boss fight. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.en.md) | Ranks and prestiges with configurable requirements. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.en.md) | Playtime ranking with rewards. |
