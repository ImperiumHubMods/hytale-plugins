<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumCore — base library for the ImperiumHub plugins

> Version 1.2.2 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Author: ImperiumHub

## What it does

ImperiumCore is the shared foundation of every ImperiumHub plugin. On its own it changes nothing for players: it gives the other plugins the pieces they all use — multi-language texts, JSON configuration files, a MariaDB/MySQL connection, a **database mirror of their data**, chat colors and scheduled tasks.

It also detects, without requiring them, the economy (VaultUnlocked) and groups (LuckPerms). If those mods are not installed, the Imperium plugins keep working with Hytale's native features.

For the administrator, the Core has one useful feature of its own: a list of **console commands that run once, automatically, right after the server finishes starting** (post-boot). The default entry already fixes a known issue: shops that look for the economy before it has been registered.

## Features

- **1.2.2:** `Integracoes.gruposEstrito(uuid)` — groups for security decisions: with LuckPerms installed, only LuckPerms counts; includes inherited groups; a failure, an unloaded player or LuckPerms installed but disabled returns null (Hytale groups only when LuckPerms is not installed). If LuckPerms was seen and then disappears, it also returns null; `luckPermsObrigatorio` in config.json (default false; true on ImperiumTale) returns null whenever LuckPerms is missing. Diagnostic: `/imperiumcore grupos <uuid>`.
- MariaDB/MySQL with a simple connection pool, queries off the world thread, automatic reconnection with growing back-off (5 s, 10 s, 20 s… up to 60 s) and a single log warning when it drops and when it comes back.
- MariaDB Connector/J 3.5.2 driver (LGPL-2.1) bundled in the jar — nothing extra to install.
- JSON configuration with defaults: a new file is created with default values; new keys are added automatically (keeping a `.bak` copy); broken JSON is never overwritten.
- Languages: `.lang` files (pt-BR and en-US) copied to the plugin folder, editable.
- Colors in the `&a`, `&l`, `&#RRGGBB` style converted to Hytale formatting.
- Task scheduler with error protection (each error becomes one log line).
- Optional integration: balance via VaultUnlocked; groups via LuckPerms (or Hytale's native groups).
- Configurable post-boot command list, with an "only if plugin X is loaded" condition.
- **Database mirror** (1.2.0+): optional copy of each plugin's data in MariaDB/MySQL, only what changed, never blocking the game.

## Commands

### Players
None.

### Administration

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/imperiumcore status` | `/imperiumcore status` | Shows version, detected economy and groups, and the post-boot list | `imperiumcore.admin` | Chat |
| `/imperiumcore recarregar` | `/imperiumcore recarregar` | Reloads `config.json` (the new list applies on the next boot) | `imperiumcore.admin` | Chat |
| `/imperiumcore posboot` | `/imperiumcore posboot` | Runs the post-boot command list now | `imperiumcore.admin` | Chat |

The console can use every command. Subcommand names are in Portuguese (`recarregar` = reload).

## Permissions

| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumcore.admin` | Administrators | All `/imperiumcore` subcommands |
| `imperiumcore.config` | Staff | View the Settings screen (Kingdom Menu › Staff › Settings, or `/imperiumconfig`) |
| `imperiumcore.config.editar` | Administrators | Change options of ALL plugins on the screen or with `/imperiumconfig definir` |
| `imperiumcore.config.editar.<plugin>` | Administrators | Change options of that plugin only (e.g. `imperiumcore.config.editar.imperiumvip`), together with `imperiumcore.config` |
| `imperiumcore.permissoes` | Staff | Permissions screen/command (grant/remove also needs the LuckPerms permission) |
| `imperiumcore.config.comandos` | Server owner | (1.4.1) Change, on the screen or by command, options that RUN A CONSOLE COMMAND or GRANT ACCESS (reward command templates, groups, permissions, allow lists). Separate on purpose: `imperiumcore.config.editar` and `editar.<plugin>` are not enough |
| `imperiumcore.auditoria` | Administrators | `/auditoria` screen and command (search, health, verify, export) and health details on the other plugins' screens |
| `imperiumcore.auditoria.operacoes` | Administrators | Operations tab of `/auditoria`: finish or undo pending operations (with confirmation) |

## Configuration

File: `mods/ImperiumHub_ImperiumCore/config.json` (created on first boot).

| Key | Default | What it does |
|---|---|---|
| `posBoot.ativo` | `true` | Turns the whole post-boot list on/off |
| `posBoot.atrasoSegundos` | `10` | Delay after the server starts before running the list (0 to 600) |
| `posBoot.limiteSegundosPorComando` | `30` | Maximum time per command (1 to 300) |
| `posBoot.comandos[].comando` | `economyprovider reload` | Console command, without the slash |
| `posBoot.comandos[].somenteSePlugin` | `GilloDaby:BetterShopAuction` | `Group:Name` of the plugin that must be loaded (empty = always run) |
| `posBoot.comandos[].nota` | (explanatory text) | Free note, not used by the code |

Each run becomes a `Pós-boot: …` line in the log, with the command's reply.

**Database mirror:** `mods/ImperiumHub_ImperiumCore/espelho.json` (optional, created by hand) — `{"ligado": true, "segundos": 10, "banco": {…}}` with the same connection block as the table below. `segundos` = send interval (2 to 300, default 10); `"ligado": false` turns the mirror off for every plugin. Without that file the mirror uses the ImperiumPonte database (if present); with neither, everything stays on disk only (one log line).

**Database connection (used by other plugins):** Imperium plugins that use a database have, in their own `config.json`, a block with the keys below (format defined by the Core). It starts empty: without `host`, `base` and `usuario` the plugin does not try to connect.

| Key | Default | What it does |
|---|---|---|
| `host` | `""` | MariaDB/MySQL server address |
| `porta` | `3306` | Port |
| `base` | `""` | Database name |
| `usuario` | `""` | User |
| `senha` | `""` | Password (stays only in the server config) |
| `parametros` | `""` | Extra JDBC URL parameters (e.g. `sslMode=disable`) |
| `tamanhoPool` | `3` | Maximum simultaneous connections |
| `segundosConectar` | `5` | Timeout to open a connection |
| `segundosConsulta` | `15` | Timeout for a stuck query |

Texts: `Server/Languages/<language>/imperiumcore.lang` inside the jar (pt-BR and en-US). Reload: `/imperiumcore recarregar`.

## Admin panel: Settings and Permissions (since 1.4.0)
**Settings** (Kingdom Menu › Staff › Settings, or `/imperiumconfig`): every plugin → file → options (current value, default,
description, type) → edit → **review** → confirm. Yes/no becomes On/Off buttons; choices become buttons; numbers, text and lists
(comma separated) use a text field. Nobody needs to open folders.
- **Secrets never show:** passwords, tokens, database connections, webhooks, keys, URLs, ports and lab switches (`permitirTestes`) are hidden
  by name — not on the screen, not in `/imperiumconfig ver`/`definir` (checked again when saving).
- **Nothing breaks silently:** the value is converted by type; in **full** mode (plugin registered its config class) the new file is read
  by the plugin's own class and goes through its `normalizar()` — if the plugin would adjust the value (out of range) the change is refused,
  showing what it would become. In **basic** mode: type kept, no sign flip, no zero for times/limits.
- **Safe write:** only the changed key changes, `.bak` copy, atomic swap, symbolic links refused; then the plugin reloads (its method or its
  reload command) — if the reload reports an error, the previous file is restored. Every change (and refusal) goes to the audit log.
- Structures (object lists, maps: ranks, kits, shops…) are read only — edit them in the plugin's own screen.
- `auditoria.json` and the `luckPermsObrigatorio` switch stay out of the screen on purpose.
- **(1.4.1) Commands and access are separate:** an option that RUNS A CONSOLE COMMAND or GRANTS ACCESS — name with command/cmd,
  permission, group, admin, allowed, op, owner, console, template…, value starting with `/` or `http(s)://`, containing `lp `/`op `/
  `give `, `{nick}`/`{uuid}` or `comando:` — can only be changed by holders of **`imperiumcore.config.comandos`** (on top of the plugin
  edit permission). Someone with only `imperiumcore.config.editar.<plugin>` cannot put `lp user X permission set *` into a reward.
  Checked when saving (screen and console); refusals go to the audit log. Marked **[C]**. API address, IPs and `laboratorio` never show.
- **(1.4.1) Restart only:** options read only at startup (task intervals, journal queue…) are marked **[R]** with a warning on the
  screen, in the review and in the console reply.
- **(1.4.1) Refusals before saving are audited too** (no permission, protected option, invalid value), limited to 6 per minute per
  person — the excess becomes one summary with the count.
- **(1.4.1) Console proof:** `imperiumconfig simular <plugin> <option> <perm1+perm2|-> <value>` runs every check as someone with exactly
  those permissions, without saving anything.

**Permissions** (Kingdom Menu › Staff › Permissions, or `/permissoes`): every permission of every plugin, per plugin and searchable, with
who should have it, what it grants and the LuckPerms command. "Grant/remove" runs `lp` **as you** (LuckPerms checks you may).
`/permissoes exportar` writes `catalogo/PERMISSOES.pt-BR.md`, `PERMISSOES.en-US.md` and `permissoes.json`.

Commands: `/imperiumconfig` (`imperiumcore.config` to view, `imperiumcore.config.editar` or `imperiumcore.config.editar.<plugin>` to change),
`/permissoes` (`imperiumcore.permissoes`; `exportar` needs `imperiumcore.admin`).

**LuckPerms:** Hytale's LuckPerms (5.5.x) learns permissions from commands and from those registered in Hytale
(`PermissionsModule.registerPermission`) at boot. The Core registers every catalog permission (granting nothing) and pushes late ones after
boot; they show in `/lp tree <prefix>` and the web editor (`/lp editor`). Tab on `/lp … permission set` itself suggests **nothing** on
Hytale (the LuckPerms command declares no arguments to Hytale) — use `/permissoes dar <grupo|jogador> <name> <Tab>` instead.

**For plugin authors (API):** `Catalogo.plugin("MyPlugin").config("config.json", path, MyConfig.class, this::reload)`; optional
`@Opcao(min, max, reiniciar, privilegiado, sensivel, oculto, escolhas)` on fields; `.reiniciar(...)` and `.privilegiadas(...)` when registering (or `reiniciar[]`/`privilegiadas[]` in the catalog, by prefix); descriptions in the plugin language keys `cfg.<path>` and
`perm.<node>`, or an `imperium-catalogo.json` inside the jar (`recarregar`, `permissoes[]`, `opcoes{}`).

## Central audit log (since 1.3.0)

> 1.3.2: nothing reopened without proof — only `OperacaoUnica.desfazerComProva` (or an explicit staff decision, with an on-screen
> warning) lets a plugin redo the same request with a derived id; an unreadable line in the MIDDLE of `operacoes.jsonl` blocks
> operations until staff run `/auditoria liberar <reason>`; a database line refused permanently is isolated after 5 tries (stays in
> the local journal, shown in Health) instead of stalling the copy; events offered during shutdown are written; pre-start overflow
> is counted and alerted; a batch cut before midnight is not duplicated after it.

> 1.3.1: database copy without `INSERT IGNORE` (duplicate = already stored and checked by hash; data that does not fit = error in the log, never silent truncation) and a required reason to complete/undo a pending operation, recorded in the audit log.
- **/auditoria** (screen; Realm Menu › Staff when ImperiumEssentials is installed): **Search** by player, plugin, type, period
  and radius, with details and export (.jsonl + .csv); **Health** (events, queue, failures, database, backlog and the latest
  warnings/errors of every plugin); **Operations** (deliveries left pending by a crash: complete or undo with confirmation);
  **Verify** (hash chain per day and journal × database). Permissions `imperiumcore.auditoria` and
  `imperiumcore.auditoria.operacoes`. Console: `/auditoria saude | buscar <filter> | exportar <filter> | detalhe <no.> |
  conferir [day|tudo] | operacoes | concluir <id> | desfazer <id> <reason>`.
- Append-only local journal, numbered and hash-chained (any edit shows up in verification), written in batches of up to 200 ms
  with fsync; optional database copy (INSERT only) with automatic resend; **safe mode** when recording fails.
- **Single-use operations**: plugin deliveries of items/money never happen twice (double click, two admins, restart midway).
- Records by itself: join/leave, world change, death, respawn and every command (sensitive arguments hidden).
- **Community languages** for every plugin using the Core: `idiomas/<code>.lang`, `/imperiumcore idioma exportar|conferir`.
- Structured **technical log** per plugin (`logs/<plugin>/`), no secrets, with correlation id.
- API for other mods: see AUDITORIA-API.md.

### How to translate
`/imperiumcore idioma exportar <plugin>` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` (e.g. `es-ES.lang`) → translate
after `=` keeping `{{placeholders}}` → `/imperiumcore idioma conferir <plugin> <code>` → restart. Missing keys fall back to the
default language.

## Database mirror (since 1.2.0)
`EspelhoBanco` lets the other plugins keep a **copy** of their data in a MariaDB/MySQL database (websites, dashboards, backups). **Each plugin's file is still the source of truth**: the game never depends on the database.
- Each plugin has its own `<prefix>_espelho` table (`tipo`, `chave`, `uuid`, `nick`, `dados` JSON, `hash`, `atualizado_em`), created by that plugin's `sql/espelho.sql`.
- On its own thread per plugin, the file text is split into rows and compared by SHA-1: only what changed is sent; whatever disappeared from the file is deleted. The first time each type is seen in a session, the database is reconciled with the file (initial import and repair after an outage).
- Database down or table missing: the game keeps going, the pending change is kept (one per key, the newest wins) and resent automatically when the database is back; one warning in the log. Restarted with pending changes: the file is re-read on boot.
- `PreparedStatement` only; table names validated (`[a-z][a-z0-9_]*`).
- 1.2.1 adds `arquivoEmDisco` (the mirror reads the file after it is written, for plugins that save through `ConfigJson`).
- Plugins using the mirror today: ImperiumTerreno, ImperiumTumulo, ImperiumReliquias, ImperiumArmazem, ImperiumEspaco, ImperiumGeradores and ImperiumRankup (1.2.0+); ImperiumFrascos, ImperiumVip, ImperiumVotos, ImperiumDiscord, ImperiumGuarda, ImperiumForja, ImperiumSorte, ImperiumTesouros, ImperiumPortal and ImperiumLive (1.2.1+).

## Dependencies

- **Required:** none.
- **Optional:** `TheNewEconomy:VaultUnlocked` (balance lookup for other plugins) · `LuckPerms:LuckPerms` (groups; without it Hytale's native groups are used).
- **Database:** the Core stores no data of its own besides `config.json`. It provides the MariaDB/MySQL connection and the database mirror to the plugins that need them.
- **Other Imperium plugins:** required by almost all of them (ImperiumEssentials, ImperiumBanco, ImperiumClas, ImperiumAventura, ImperiumArmazem, ImperiumEspaco, ImperiumFiltro, ImperiumForja and others). Optional for ImperiumRankup. Plugins with the mirror require Core **1.2.0+** or **1.2.1+** (see "Database mirror").

## Compatibility

Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), tested on 0.8.3. Compiled for Java 25 (`--release 25`).

## Installation

1. Stop the server.
2. Copy `ImperiumCore-1.3.1.jar` into the `mods/` folder.
3. (Optional) Install VaultUnlocked and LuckPerms.
4. Install the Imperium plugins that depend on the Core.
5. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumCore/`.
6. Adjust the post-boot list if needed and run `/imperiumcore recarregar`.

## FAQ

**Do I need to install the MariaDB driver?** No. MariaDB Connector/J 3.5.2 is already inside the jar.

**Does the Core connect to a database by itself?** No. A connection only exists when some plugin configures it (or when you create `espelho.json`), and it starts empty.

**Is the database mirror required?** No. Without `espelho.json` (and without ImperiumPonte) everything stays in the files, as before.

**I edited the post-boot list and nothing happened.** `/imperiumcore recarregar` reloads the file, but the list only runs automatically on the next boot. To run it now, use `/imperiumcore posboot`.

**What if the database goes down?** Plugins get an immediate failure (without freezing the server) and the Core retries with growing back-off up to 60 s. The log shows one warning when it drops and one line when it returns.

**Does it work without VaultUnlocked and LuckPerms?** Yes. Without them the economy shows as absent and Hytale's native groups are used.

## License

To be defined (All rights reserved until defined).
