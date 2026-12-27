![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumRegistro-1.2.3)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumregistro)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumRegistro — block, container and item logging with inspector, lookup, previewed rollback and inventory backups

> Version 1.2.3 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Find out who broke, placed, took from a chest or killed — and undo it with a preview. ImperiumRegistro logs what happens on the server
in a **local append-only journal** (hash-chained) and, if you want, also in a MariaDB/MySQL database. Staff look everything up through
screens or chat: inspector (hit a block and see its history), filtered lookup and undo/redo with preview and confirmation.

It also keeps **inventory backups** (the item data, with durability and metadata — not a picture) on death, on quit, on teleport, on
world change and every N minutes, and returns them without duplication. It works alone: no other plugin is required.

**Rollback and returns ship turned off** (`rollbackAtivo` and `devolucaoAtiva` = `false`). Logging, inspector, lookup and backups work
from install; the server owner turns the rest on on purpose, in `config.json` or on the Configuration screen.

## Features
- Logs: block place/break (player, creature, explosion), fire and liquids that destroy, items going in and out of chests and benches
  (with a player looking), items dropped and picked up with the key, doors/levers/buttons/benches, deaths (cause and killer), creatures
  killed by players, join/quit/world change, chat and commands (arguments of sensitive commands are never stored).
- **No trail lost:** journal flushed to disk every 250 ms, with a sequence number and hash chain; any altered, deleted or inserted line
  shows up in `/registroadm conferir`. A full queue writes directly (never drops).
- **Undo/redo with preview:** the plan is shown first (nothing changes), is valid for `validadePrevia` minutes, is rebuilt and compared
  when executed (refused if the world changed) and runs only with `/registro confirmar <id>`. A block someone changed later is skipped
  (conflict) — it never erases another player's build.
- **Safe rollback by default:** it only makes block changes that don't create items. Blocks broken by players, by fire/creatures/
  explosions and chest theft go to **staff**, fully listed (the game saves player and world at different moments, so moving items
  between them can duplicate on a crash). Options for owners who accept the risk: `rollback.moverItens`, `rollback.quebraDeJogador` and
  `rollback.quebraSemDono`.
- **Inventory backups** per player and reason, item by item: return everything, return only some slots, or deliver into a chest.
- **No duplication:** every return/rollback is a single-use operation recorded before delivery; repeating, double-clicking, two admins or
  a restart midway never deliver twice. Backups are consumed per slot; after a backup is returned, the player's earlier backups are
  blocked (lineage). A returned slot never becomes free again. The origin of every delivered item is logged.
- **Safe mode:** if the disk fails or a state file is damaged, rollback and returns are blocked (logging continues) and online staff are
  warned.
- **Built-in Vigia (since 1.2.0):** ImperiumVigia now comes inside this jar as a module (`/vigia`, same folder and same keys). Remove the old `ImperiumVigia-*.jar`; if it stays, the module doesn't start, so there are never two open ports.
- **Trash:** what a trash plugin deletes is kept. The player undoes the last 10 items for 10 minutes; staff recover for 30 days. Each item comes out only once.
- **Permission sentinel:** logs who gained or lost a permission and where it came from (plugin, command or a change made outside the game) and warns staff when it is a critical permission (`*`, staff groups, `.admin`). It only watches: it never grants or removes permissions.
- **The missing CoreProtect functions**, each with its own switch: fluids in marked sections, creature life, items gone from the ground (expired ones go to the thrower's Trash), movement, sign text, `#contar`, `#somar`, `#silencioso`, `#detalhado`, area selection and a manual purge with double confirmation.
- **Large undo without freezing the world:** it runs in batches; 10,000 blocks were undone in 53 s with the world running normally.
- Coexists with CoreProtect (uses `/registro`, not `/co`).
- Imperium-style screens in pt-BR and en-US, and every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/registro` (alias `/reg`) — tabs **Inspector** · **Lookup** (button filters, paged results, details and "go there") · **Undo/Redo**
  (wizard: what → where → when → who → preview → confirm) · **Inventories** (backups per player and reason, item by item, return all,
  return selected, deliver to the nearest chest) · **Statistics** (health, volume per day, top authors, pending operations, latest
  warnings) · **Configuration** (what to log, periodic backup, rollback/returns on or off).
- `/registroadm` — opens straight on **Statistics**.

Path in the **Realm Menu** (with ImperiumEssentials): **Staff › Registro**.

Screens follow the standard Imperium layout (path at the top, tabs, Back, Home, Back to menu with ImperiumEssentials, Close; dangerous
actions ask Confirm/Cancel). Every tab and every click checks the permission and calls the same service as the command. Only the
inspector's block touch and delivering into a chest chosen by coordinates stay outside the screen.

## Commands
### Staff
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /registro (alias `/reg`) | `/registro` | Opens the screen | `imperiumregistro.usar` | Screen |
| ajuda | `/registro ajuda` | Lists the commands and the filter format | free | Chat |
| inspetor (`i`) | `/registro inspetor` | Toggles the inspector: hitting/using a block doesn't change it and shows its history | `imperiumregistro.inspetor` | Chat |
| pesquisar (`p`, `lookup`) | `/registro pesquisar <filter>` | Looks up the history | `imperiumregistro.pesquisar` | Chat |
| pagina | `/registro pagina [n]` | Next page (or page n) of the last lookup | `imperiumregistro.pesquisar` | Chat |
| perto | `/registro perto [radius]` | What happened near you (default: radius 5, 3 days) | `imperiumregistro.pesquisar` | Chat |
| desfazer (`rollback`, `rb`) | `/registro desfazer <filter>` | Rollback preview (nothing changes) | `imperiumregistro.desfazer` | Chat |
| refazer (`restore`, `rs`) | `/registro refazer <filter>` | Restore preview (nothing changes) | `imperiumregistro.desfazer` | Chat |
| confirmar | `/registro confirmar <id>` | Runs exactly the previewed plan | `imperiumregistro.desfazer` (+ `.global` with `r:#global`) | Chat |
| inventario (`inv`) | `/registro inventario <nick>` · `ver <id>` | A player's backups · items in a backup | `imperiumregistro.inventario` | Chat |
| inventario backup | `/registro inventario backup <nick>` | Makes a backup now | `imperiumregistro.inventario.devolver` | Chat |
| inventario devolver | `/registro inventario devolver <id> [slots]` | Returns the backup (all or just the slots) | `imperiumregistro.inventario.devolver` | Chat |
| inventario bau | `/registro inventario bau <id> <world x y z> [slots]` | Delivers the backup into a chest for checking | `imperiumregistro.inventario.devolver` | Chat |
| … forcar | `… devolver/bau <id> [slots] forcar <reason>` | Returns a backup the rule blocks (live player, death, grave), once per slot; logged as a possible duplication | `imperiumregistro.inventario.redevolver` | Chat |
| lixeira | `/registro lixeira <nick>` · `ver <id>` · `recuperar <id> [slots]` · `bau <id> <world x y z> [slots]` | What the trash deleted · recover (each item only once) | `imperiumregistro.lixeira.ver` (recover: `.lixeira.recuperar`) | Chat and Trash tab |
| area | `/registro area 1\|2\|ver\|limpar` | Marks the corners of an area (use `#area` in the filter) | `imperiumregistro.pesquisar` | Chat |

**Filter:** `u:player t:10m|2h|3d r:radius|#global a:colocar,quebrar,ambiente,bau,tirar,por,item,usar,morte,sessao,chat,comando
b:block/item m:world x: y: z:`. In game, the radius centre is your position. A radius without a centre or above `rollback.raioMaximo`
is refused (it never becomes "whole server"); rollback without an area only with `r:#global` and the `imperiumregistro.desfazer.global`
permission.

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /registroadm | `/registroadm` | Opens the Statistics tab | `imperiumregistro.admin` | Screen |
| estado (`status`) | `/registroadm estado` | Journal, database, queue, pending items, latest warnings, rollback/returns on or off | `imperiumregistro.admin` | Chat |
| conferir (`verify`) | `/registroadm conferir` | Verifies the journal hash chain and gaps in the database | `imperiumregistro.admin` | Chat |
| operacoes | `/registroadm operacoes` | Pending and recent operations | `imperiumregistro.admin` | Chat |
| operacao | `/registroadm operacao <id> concluida\|desfeita <reason>` | Decides an inconclusive operation | `imperiumregistro.admin.decidir` | Chat |
| idioma | `/registroadm idioma exportar\|conferir <code>` | Translations | `imperiumregistro.admin` | Chat |
| recarregar | `/registroadm recarregar` | Reloads `config.json` and languages | `imperiumregistro.admin` | Chat |
| sentinela | `/registroadm sentinela` · `sentinela conferir` | Permission sentinel state · check now | `imperiumregistro.admin` | Chat |
| fluidos | `/registroadm fluidos marcar\|desmarcar [radius]\|limpar\|lista\|estado` | Sections where fluids are logged | `imperiumregistro.admin` | Chat |
| expurgar | `/registroadm expurgar <YYYY-MM-DD\|90d> [#otimizar]` → `expurgar confirmar <code>` (twice) | Deletes the old journal before the date, with preview and two codes | `imperiumregistro.admin.decidir` | Chat |
| /vigia | `/vigia status` · `/vigia conectar` | Vigia module: state and how to connect an external program | Vigia permissions | Chat |

The server console can use every command.

## Permissions
| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumregistro.usar` | Staff | Open the `/registro` screen (Realm Menu › Staff) |
| `imperiumregistro.inspetor` | Staff | Inspector mode: click a block or chest and see who touched it |
| `imperiumregistro.pesquisar` | Staff | Look up the history (player, area, period, action type) |
| `imperiumregistro.desfazer` | Moderation | Roll back changes in an area limited by the maximum radius |
| `imperiumregistro.desfazer.global` | Administration | Roll back on the whole server (no radius) |
| `imperiumregistro.inventario` | Moderation | View players' inventory backups |
| `imperiumregistro.inventario.devolver` | Moderation | Return an inventory backup to the player |
| `imperiumregistro.inventario.redevolver` | Administration | "Forced" return of a backup the rule blocks (once per slot; a used slot never comes back) |
| `imperiumregistro.admin` | Administration | Status, verification, reload and the plugin's Configuration screen |
| `imperiumregistro.admin.decidir` | Administration | Decide an operation left inconclusive (finish or undo) |
| `imperiumregistro.lixeira.ver` | Moderation | See what the trash can deleted (Trash tab and `/registro lixeira`) |
| `imperiumregistro.lixeira.recuperar` | Administration | Recover an item from the trash (up to 30 days; each item only once) |

## Configuration
File: `mods/ImperiumHub_ImperiumRegistro/config.json`. Reload: `/registroadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `servidor` | `principal` | This server's name in the log and database — change it to yours |
| `prefixo` | `&8[&6Registro&8] &r` | Chat message prefix |
| `rollbackAtivo` | `false` | Turns undo/redo on |
| `devolucaoAtiva` | `false` | Turns backup returns on (backups are recorded either way) |
| `porPagina` | `8` | Lines per page in lookups (3–20) |
| `retencaoDias` | `365` | Days events are kept in the database (0 = forever) |
| `retencaoLogDias` | `30` | Days of technical log |
| `registrar.blocos` / `ambiente` / `recipientes` / `itens` / `interacoes` / `mortes` / `sessao` / `chat` / `comandos` | `true` | Turns each log type on/off |
| `registrar.mundosIgnorados` | empty | Worlds that aren't logged (e.g. temporary arenas) |
| `registrar.blocosIgnorados` | empty | Block ids that are never logged |
| `backup.ligado` | `true` | Turns inventory backups on |
| `backup.minutos` | `10` | Periodic backup every N minutes (0 = off) |
| `backup.morte` / `saida` / `teleporte` / `trocaMundo` | `true` | When backups are taken |
| `backup.maximoPorJogador` | `60` | Backups kept per player (minimum 5; oldest unused go first) |
| `backup.diasMorte` | `30` | Days death backups are kept |
| `backup.marcarItens` | `true` | Invisible origin mark on returned items |
| `rollback.maximoMudancas` | `20000` | Limit of changes in a single rollback |
| `rollback.raioMaximo` | `200` | Maximum accepted radius, in blocks |
| `rollback.validadePrevia` | `10` | Minutes a preview is valid (1–60) |
| `rollback.moverItens` | `false` | `true` = chest steps and "take back from the author" run automatically (duplication risk on a crash, accepted by the owner) |
| `rollback.quebraDeJogador` | `recuperar` | Block broken by a player: `recuperar` (takes 1 item from the online author's inventory; no item → staff) or `restaurar` (recreates the block, flagged in the audit) |
| `rollback.quebraSemDono` | `equipe` | Block broken by fire/creature/explosion: `equipe` (not recreated) or `restaurar` (recreated and flagged) |
| `devolucao.morteSemForcar` | `false` | Return death backups without "forcing" (only applies without ImperiumTumulo installed) |
| `diario.loteMs` | `250` | Disk write interval, in ms (50–1000) |
| `diario.fila` | `50000` | In-memory queue size (full = written directly) |
| `diario.conferirMinutos` | `30` | Periodic journal × database check, in minutes |
| `banco.*` | off | See "Database (optional)" |
| `laboratorio` | `false` | Development test commands (`/registroadm teste`, console only). Leave `false` |

**Which backup can be returned without forcing:** only the "before return" backup of a return whose delivery was proven, with "return
all". Death backups (with ImperiumTumulo the items are in the grave; without it, they dropped on the ground) and live-player backups
(periodic, quit, teleport, manual) only by **forcing**, with the `imperiumregistro.inventario.redevolver` permission and a reason.

Files in `mods/ImperiumHub_ImperiumRegistro/`: `diario/` (the source of truth; never deleted automatically), `operacoes.jsonl`,
`desfeitos.jsonl`, `rollback-estados.jsonl`, `backups/<uuid>/<id>.json`, `logs/` and `idiomas/`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is validated by
the config class itself, the previous file becomes `.bak`, the plugin reloads on the spot and every change goes to the audit.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumregistro`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` (or use ImperiumRegistro's own Configuration tab) and `/registroadm recarregar` — everything works
the same.

## Database (optional)
The plugin works in two modes, chosen by `banco.ligado`:
- **No database (`false`, factory default):** everything stays in the local journal. Logging, inspector, lookup, rollback, backups,
  returns, single-use operations and screens work normally. Lookups scan the journal (slower on large servers) and the Statistics tab
  doesn't show volume per day or top authors.
- **With MariaDB/MySQL (`true`):** every event goes **to the journal first** and then to the database (the database is never the only
  copy). Lookups get fast, full statistics appear and single-use operations get a second lock in the database. If the database goes
  down, events stay pending in the journal and are resent on their own when it's back; a periodic check looks for gaps.

To turn it on, fill in `config.json`: `banco.ligado: true`, `host`, `porta` (3306), `base`, `usuario`, `senha` and, optionally,
`parametros` (extra JDBC URL options), `lote` (500 events per batch) and `prefixoTabelas` (`registro_`; only a-z, 0-9 and `_`; change it
if two servers share the same database with separate data). The plugin **creates its tables by itself** on the first connection. The
driver comes with ImperiumCore: without the Core, ImperiumRegistro stays in no-database mode and says so in the log. The password stays
only in the server's `config.json` — never in the log or on screen.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25. No other plugin.

**Integrates with (optional — works without)**
- **ImperiumCore** 1.3+ — database driver and central audit: every operation is also reserved and audited in the Core (shows up in
  `/auditoria` › Operations), and session and commands are left to the Core's audit (no duplicates). 1.4+ for the settings panel.
- **ImperiumEssentials** 1.3+ — entry in the **Realm Menu** (Staff) and a **Back to menu** button on the screens.
- **ImperiumTumulo** — the death backup is taken before the grave stores the items, and returning that backup requires "forcing" (the
  items are already in the grave).
- **LuckPerms** — grant permissions per group and node autocomplete.

**Recommended**
- MariaDB/MySQL on large servers (fast lookups and statistics).
- Can run alongside **CoreProtect** during a switch (different commands).

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| CoreProtect | Replaces | Registro does block logging, lookup, rollback and the CoreProtect features that were missing. Both can run together during a switch (Registro uses `/registro`, not `/co`), and each one keeps its own history. | Run both only during the switch, then remove CoreProtect. There is no importer for its history. |
| ImperiumVigia (old) | Replaces | It ships inside Registro since 1.2.0. If the old jar stays, the module does not start (never two open ports). | Replaces — remove the old jar (same folder and same keys). |

## Installation
1. Stop the server.
2. Put `ImperiumRegistro-1.2.3.jar` in `mods/` (and, if you want, ImperiumCore and ImperiumEssentials). If you had `ImperiumVigia-*.jar`, remove it: Vigia already comes inside this jar.
3. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumRegistro/` and logging starts right away.
4. Change `servidor` to your server's name.
5. Give staff the permissions (see the table).
6. When you want, turn on `rollbackAtivo` and `devolucaoAtiva` (Configuration tab, Core 1.4+ panel or `config.json` +
   `/registroadm recarregar`).

Uninstall: remove the jar. The journal, backups and operations stay in the plugin folder.

## How to translate
Texts live in `.lang` files (`key = text`, `&` colour codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` ships complete. For another language: `/registroadm idioma exportar es-ES` → translate `idiomas/modelo-es-ES.lang` after the
`=` → rename it to `es-ES.lang` → `/registroadm recarregar` → `/registroadm idioma conferir es-ES`. Each player sees their own client
language (pt → pt-BR, en → en-US, another loaded language → that one, otherwise → the server `idioma`).

## Audit and logs
- **Journal** (`diario/YYYY-MM-DD.jsonl`): append-only, with sequence number and chained hash; `/registroadm conferir` (and the check at
  startup) reports gaps and altered, deleted or inserted lines. A line cut by a crash goes to `diario/incompletas.txt` (never deleted)
  and the chain continues.
- **Operations** (`operacoes.jsonl`, `rollback-estados.jsonl`): every return and every rollback step is recorded before anything moves.
  After a crash, startup reconciles: no proof it started → undone; delivered with the mark found → finished; in doubt → **inconclusive**,
  kept reserved until staff decide (`/registroadm operacao`). It never delivers again on its own.
- With ImperiumCore 1.3+, operations also go to the **central audit** (`/auditoria`).
- **Technical log** per day in `logs/` (date/time, level, event, correlation id); latest warnings on the Statistics tab and in
  `/registroadm estado`.

**What Hytale 0.8.3 doesn't let us log yet:** liquid placed with a bucket, plant growth, pistons, hoppers moving chest items with no
player looking, automatic item pickup from the ground (only pickup with the key) and sign text. The game also doesn't say who lit a fire
or threw a bomb.

## FAQ
- **Can a rollback erase another player's build?** No: each block only goes back if it's still as the log left it; if someone changed it
  later, it's skipped and counted as a conflict.
- **The rollback didn't return the stolen chest items.** By default, chest theft and broken blocks go to staff with the exact list (avoids
  duplication on a crash). For automatic handling, turn on `rollback.moverItens` (risk accepted by the owner).
- **Commands say "turned off in the configuration".** Turn on `rollbackAtivo` / `devolucaoAtiva`.
- **What if the server crashes in the middle of a return?** On startup, ImperiumRegistro checks the item mark: delivered → finished; never
  started → undone; in doubt → kept reserved for staff to decide. It never delivers again on its own.
- **Why can't I return the death backup?** With ImperiumTumulo, the items are in the grave; without it, they dropped on the ground.
  Return only by forcing, with a reason.
- **Does it work without a database?** Yes (file mode). The database makes lookups faster and shows full statistics.
- **Can I use it together with CoreProtect?** Yes: ImperiumRegistro uses `/registro`, not `/co`.

## Version history
- **1.2.3** (2026-12-26) — if hooking into the ImperiumCore event bus fails halfway, nothing stays half-hooked (no double logging after a reload); text arriving through the bus is cut to 200 characters; Vigia warns in the log when the alerts permission node in the config is invalid.
- **1.2.2** (2026-12-26) — with ImperiumCore, boss, dungeon, wave, quest, purchase and staff-alert events go into the log (`tipo:core`); "only with the mod" license.
- **1.2.1** (2026-12-26) — every Registro and Vigia permission shows in LuckPerms tab completion from boot, with or without ImperiumCore.
- **1.2.0** (2026-12-26) — Vigia built in as a module; Trash; permission sentinel; the missing CoreProtect functions; batched undo; `/registroadm reabrir` and `forcar ignorar-linhagem` no longer exist (each slot comes out only once); `/vigia conectar` and the Vigia port only on the internal network.
- **1.1.1** (2026-12-23) — reload and database alerts in `/registroadm estado` in both languages; `servidor` = `principal` by default.
- **1.1.0** (2026-12-23) — undo/redo and inventory returns with the anti-duplication guarantees: preview rebuilt and compared before
  running (`rollback.validadePrevia`), rollback that only touches blocks without creating items (chests and broken blocks go to staff;
  options `moverItens`, `quebraDeJogador`, `quebraSemDono`), backup lineage, death returns only by forcing, staff decisions outside
  execution. Still shipped turned off. Options editable in the ImperiumCore 1.4+ panel.
- **1.0.1** — logging, inspector, lookup and statistics; rollback and returns off; sturdier journal (broken line, invalid UTF-8, partial
  write) and database lookup matching the journal.
- **1.0.0** — first version: logging, inspector, lookup, previewed undo/redo, inventory backups, screens, pt-BR and en-US.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumCompeticao/icone.png" alt="" width="32"> | [ImperiumCompeticao](../ImperiumCompeticao/README.en.md) | 1v1 PvP colosseum, seasons and events. |
| <img src="../ImperiumFiltro/icone.png" alt="" width="32"> | [ImperiumFiltro](../ImperiumFiltro/README.en.md) | Migrated: now ships inside ImperiumCore. |
| <img src="../ImperiumGuarda/icone.png" alt="" width="32"> | [ImperiumGuarda](../ImperiumGuarda/README.en.md) | Escalating punishments, no-fly zones and combat tag. |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.en.md) | Grave that keeps your items on death. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.en.md) | Migrated: now ships inside ImperiumRegistro. |
