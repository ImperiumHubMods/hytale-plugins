![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumCore-1.5.8)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumcore)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumCore — base of the ImperiumHub plugins, with admin panel and central audit log

> Version 1.5.8 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does

ImperiumCore is the common base of every ImperiumHub plugin — **install it before or together with any other Imperium plugin**.
On its own it does not change gameplay, but it gives the administrator useful tools:

- **Settings on screen** (`/imperiumconfig`): every option of every Imperium plugin, with current value, default and
  explanation — change, review and confirm without opening any folder.
- **Permissions on screen** (`/permissoes`): the catalog of every permission of every plugin, with search, an explanation of
  each one and "grant/remove" to a group or player through LuckPerms.
- **Central audit log** (`/auditoria`): who did what, where and when, across all plugins, in a tamper-evident journal.
- **Nothing delivered twice**: item and money deliveries of the plugins become "single-use operations" (double clicks, two
  admins at once or a restart in the middle never duplicate anything).
- **Post-boot commands**: console commands that run once, automatically, right after the server starts.
- **Community languages**: any Imperium plugin can be translated into another language without touching the jar.

For the other plugins it provides the pieces they all use: multi-language texts, JSON config, **optional** MariaDB/MySQL
database, database copy of plugin data, chat colors, scheduler and optional access to LuckPerms and VaultUnlocked.

## Features

- Admin panel: Settings and Permissions of every plugin, on screen and from the console.
- Safe saving of settings: only the changed option changes, `.bak` copy, automatic reload and automatic rollback on error.
- Secrets never show on screen (password, token, database connection, webhook, keys, addresses).
- Dangerous options (that run a console command or grant access) need a separate, owner-only permission.
- Permission catalog registered in Hytale and LuckPerms (shown in `/lp tree` and `/lp editor`), without granting it to anyone.
- Central audit log with a hash-chained local journal, search, export, plugin health and verification.
- Automatic logging of join/leave, world change, death, respawn and every command (sensitive arguments hidden).
- Technical log per plugin (`logs/<plugin>/`), without secrets.
- **Optional** database (MariaDB/MySQL) with automatic reconnection; MariaDB Connector/J 3.5.2 driver (LGPL-2.1) bundled.
- Complete pt-BR and en-US; community translations in `idiomas/<code>.lang`.
- `&a`, `&l`, `&#RRGGBB` chat colors.

## Screens

| Screen | How to open | Who sees it |
|---|---|---|
| Settings | Realm Menu › Staff › Settings, or `/imperiumconfig` | `imperiumcore.config` |
| Permissions | Realm Menu › Staff › Permissions, or `/permissoes` | `imperiumcore.permissoes` |
| Audit log | Realm Menu › Staff › Audit log, or `/auditoria` | `imperiumcore.auditoria` |

The Realm Menu comes from ImperiumEssentials (optional). Without it, the screens open by command.

### Settings
Plugin → file → options (current value, default, description, type) → edit → **review** → confirm. Yes/no becomes an
On/Off button; choices become buttons; numbers, text and lists (comma separated) use a text field.
- An out-of-range value is refused, showing the value the plugin would accept.
- **[R]** mark: the option only takes effect after a server restart (warning on screen and in the review).
- **[C]** mark: the option runs a console command or grants access — only `imperiumcore.config.comandos` can change it.
- Lists of objects (ranks, kits, shops…) are read-only here: edit them on the plugin's own screen.
- Every change and every refusal goes to the audit log (who, plugin, option, before and after).

### Permissions
Every permission of every plugin, by plugin and with search; each with who should have it, what it unlocks and the LuckPerms
command. "Grant/remove to group/player" runs `lp` **as you** (LuckPerms checks whether you are allowed).

### Audit log
- **Search** by player, plugin, type, world, period and radius, with details and export (.jsonl + .csv).
- **Health**: events, queue, failures, database, pending items and the latest warnings/errors of each plugin.
- **Operations**: deliveries left pending by a crash — finish or undo, with confirmation and a reason.
- **Verify**: hash chain per day (any edit to the journal shows up) and journal × database.

## Commands

### Players
None.

### Administration

| Command | What it does | Permission |
|---|---|---|
| `/imperiumcore status` | Version, detected economy and groups, and the post-boot list | `imperiumcore.admin` |
| `/imperiumcore recarregar` | Reloads `config.json` | `imperiumcore.admin` |
| `/imperiumcore posboot` | Runs the post-boot list now | `imperiumcore.admin` |
| `/imperiumcore grupos <uuid>` | Diagnoses a player's groups (LuckPerms or Hytale) | `imperiumcore.admin` |
| `/imperiumcore idioma lista` | Available plugins and languages | `imperiumcore.admin` |
| `/imperiumcore idioma exportar <plugin>` | Creates the translation template for that plugin | `imperiumcore.admin` |
| `/imperiumcore idioma conferir <plugin> <code>` | Checks a translation (missing, extra, wrong placeholders) | `imperiumcore.admin` |
| `/imperiumcore interacoes` | Who owns each `CI_*` and `Imperium*` interaction (warns when another mod took one of our names) | `imperiumcore.admin` |
| `/imperium placeholders` · `list` · `parse <me\|nick> <text>` · `reload` · `version` | Our placeholders (no argument opens the screen). `/papi` does the same when PlaceholderAPI is not installed | `imperiumcore.placeholders.admin` |
| `/imperium desempenho [status\|zerar]` | TPS and tick time per world and the cost of plugin tasks | `imperiumcore.desempenho` |
| `/imperium pacotes [status\|entradas\|medir <s>\|parar\|zerar]` | Measures packets and joins (only measures) | `imperiumcore.pacotes` |
| `/imperium modulos status\|ligar\|desligar <module>` | Core modules (Filtro, Idioma, Interações, Pacotes) | `imperiumcore.admin` |
| `/imperium migrador status\|previa\|aplicar <migrator>` | Data migration from old plugins: preview first, apply after | `imperiumcore.migrador` |
| `/imperium licenca status\|recarregar` | State of the offline license for premium features | `imperiumcore.licenca.admin` |
| `/imperium preferencias` | Your preferences | every player |
| `/imperiumconfig` | Opens the Settings screen | `imperiumcore.config` |
| `/imperiumconfig lista` · `ver <Plugin[/file.json]>` | Lists plugins / shows options | `imperiumcore.config` |
| `/imperiumconfig definir <Plugin> <option> <value>` | Changes an option | `imperiumcore.config.editar` (or `.editar.<plugin>`) |
| `/imperiumconfig simular <plugin> <option> <perm1+perm2\|-> <value>` | (console) Tests the locks as someone with those permissions, without saving | console |
| `/permissoes` · `buscar <text>` | Opens the screen / searches permissions | `imperiumcore.permissoes` |
| `/permissoes dar\|tirar <grupo\|jogador> <name> <permission>` | Grants/removes through LuckPerms, with Tab completion of permissions | `imperiumcore.permissoes` + the LuckPerms one |
| `/permissoes luckperms` | Diagnostic: how LuckPerms and Hytale's Tab see the catalog | `imperiumcore.permissoes` |
| `/permissoes exportar` | Writes the catalog to `catalogo/` (pt-BR, en-US and JSON) | `imperiumcore.admin` |
| `/auditoria` | Opens the Audit log screen | `imperiumcore.auditoria` |
| `/auditoria saude` · `buscar <filter>` · `exportar <filter>` · `detalhe <nº>` · `conferir [day\|tudo]` | Health, search, export, details and verification | `imperiumcore.auditoria` |
| `/auditoria operacoes` · `concluir <id> <reason>` · `desfazer <id> <reason>` · `liberar <reason>` | Pending operations | `imperiumcore.auditoria.operacoes` |

Search filters: `player:`, `plugin:`, `type:`, `world:`, `text:`, `x:`, `z:`, `radius:`, `period:`, `limit:` (Portuguese names also work).
The console can use every command.

## Permissions

| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumcore.admin` | Administrators | All `/imperiumcore` subcommands and `/permissoes exportar` |
| `imperiumcore.config` | Staff | View the Settings screen |
| `imperiumcore.config.editar` | Administrators | Change options of ALL plugins |
| `imperiumcore.config.editar.<plugin>` | Administrators | Change options of that plugin only (e.g. `imperiumcore.config.editar.imperiumvip`), together with `imperiumcore.config` |
| `imperiumcore.config.comandos` | Server owner | Change options that run a console command or grant access (rewards, groups, permissions, allow lists). Separate on purpose: `config.editar` is not enough |
| `imperiumcore.permissoes` | Staff | Permissions screen and command (grant/remove also needs the LuckPerms permission) |
| `imperiumcore.auditoria` | Administrators | `/auditoria` screen and command, and health details on the other plugins' screens |
| `imperiumcore.auditoria.operacoes` | Administrators | Finish, undo and release pending operations |
| `imperiumcore.placeholders.admin` | Admins | `/imperium placeholders` (and `/papi` without PlaceholderAPI) |
| `imperiumcore.desempenho` | Admins | `/imperium desempenho` and the Performance screen |
| `imperiumcore.pacotes` | Admins | `/imperium pacotes` and the Packets/Join screen |
| `imperiumcore.migrador` | Admins | `/imperium migrador` |
| `imperiumcore.licenca.admin` | Server owner | `/imperium licenca` |
| `imperiumcore.spawn.construir` | Build team | Building inside the protected spawn area |

## Configuration

Folder: `mods/ImperiumHub_ImperiumCore/` (created on first boot). Almost everything can also be changed on the Settings screen.

**`config.json`**

| Key | Default | What it does |
|---|---|---|
| `posBoot.ativo` | `true` | Turns the post-boot list on/off |
| `posBoot.atrasoSegundos` | `10` | Wait after the server starts (0 to 600) |
| `posBoot.limiteSegundosPorComando` | `30` | Maximum time per command (1 to 300) |
| `posBoot.comandos[].comando` | `economyprovider reload` | Console command, without the slash |
| `posBoot.comandos[].somenteSePlugin` | `GilloDaby:BetterShopAuction` | `Group:Name` of a plugin that must be loaded (empty = always) |
| `posBoot.comandos[].nota` | (text) | Free note |
| `luckPermsObrigatorio` | `false` | `true` = plugins' security decisions refuse when LuckPerms is not present |
| `moeda.simbolo` | empty | Money symbol in every Imperium plugin. Empty = automatic: ImperiumEssentials' `economia.simbolo`, else the VaultUnlocked provider's, else `$` |
| `moeda.separadorMilhar` · `moeda.separadorDecimal` | empty | Empty = automatic (`.` and `,` with `R$`; `,` and `.` otherwise) |
| `teleporte.cobrar` | `false` | Turns teleport charging on. Off means no teleport costs anything |
| `teleporte.custos` | 0 everywhere | Whole-number cost per type (`spawn`, `home`, `tpa`, `warp`, `rtp`, `back`); 0 or negative = free |

The default post-boot entry fixes a known problem: shops that look for the economy before it is registered.

**`auditoria.json`** (main keys)

| Key | Default | What it does |
|---|---|---|
| `servidor` | `principal` | Name of this server in the records |
| `fuso` | `America/Sao_Paulo` | Time zone |
| `retencaoDias` | `365` | Days the journal is kept |
| `compactarAposDias` | `7` | Days until old files are compressed |
| `sessao.entradaSaida` · `trocaDeMundo` · `morte` · `reaparecer` | `true` | What is logged automatically |
| `comandos.registrar` | `true` | Logs the commands used |
| `comandos.sempreOcultos` | `login`, `senha`, `password`… | Commands whose arguments are never stored |
| `comandos.ignorar` | `[]` | Commands that are not logged |
| `logs.retencaoDias` · `logs.tamanhoMaxMb` | `30` · `10` | Technical log |
| `banco.ligado` | `true` | Database copy of the audit log, when there is a database |
| `banco.conexao` | empty | Own connection (empty = uses the one in `espelho.json`) |
| `operacaoExigeBanco` | `false` | `true` = deliveries only happen with the database online |

`auditoria.json` and the `luckPermsObrigatorio` lock are left out of the Settings screen on purpose.

**Connection block** (used by the plugins that have a database, in each plugin's `banco`, and in `espelho.json`):

| Key | Default | What it does |
|---|---|---|
| `ligado` | `false` on a new install | `true` = uses the database; `false` = nothing connects |
| `host` · `porta` · `base` | `""` · `3306` · `""` | MariaDB/MySQL server |
| `usuario` · `senha` | `""` | Login (stays only in the server config; never shown on screen) |
| `parametros` | `""` | Extra JDBC URL parameters (e.g. `sslMode=disable`) |
| `tamanhoPool` | `3` | Maximum simultaneous connections |
| `segundosConectar` · `segundosConsulta` | `5` · `15` | Timeout to connect / for a stuck query |

## Settings panel (ImperiumCore 1.4+)

The Core itself provides the Settings screen used by every Imperium plugin. Plugins that register their config class
(**full** mode) have each change checked by the plugin's own rules; the others show in **basic** mode (type kept, no sign
flips, no zeroed times or limits). Saving is atomic, keeps a `.bak`, reloads the plugin and restores the previous file if
the reload fails.

**For plugin developers:** `Catalogo.plugin("MyPlugin").config("config.json", path, MyConfig.class, this::reload)`;
optional `@Opcao(min, max, reiniciar, privilegiado, sensivel, oculto, escolhas)` annotation on fields; descriptions in the
`cfg.<path>` and `perm.<node>` keys of the plugin's language file, or an `imperium-catalogo.json` inside the jar.

## Database (optional)

The Core works in both modes, and so do all Imperium plugins.

**Without a database (factory default):** everything stays in local files. Audit log (local journal), single-use
operations, search, screens, rankings and plugin data all work normally. Nothing to configure.

**With a database (MariaDB/MySQL):** besides the files, the Core keeps a copy — of the audit log (`auditoria` and
`auditoria_operacao` tables) and, through the mirror, of each plugin's data (`<plugin>_espelho` table), useful for websites
and dashboards. The file is still the source of truth: the game never depends on the database.
- Turn it on: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `{"ligado": true, "segundos": 10, "banco": {…}}`
  (connection block above). `"ligado": false` turns the mirror off for every plugin.
- In each plugin, `banco.ligado` picks that plugin's mode. `false` = that plugin never connects. Since 1.4.4 this switch shows on the Settings screen (host, user and password stay in the file only).
- Only changes are sent; database down = the game goes on, pending changes are kept and resent automatically when it comes
  back (one log warning when it drops and one when it returns). Reconnection with growing waits (5 s, 10 s, 20 s… up to 60 s).
- Tables are created by the administrator with the SQL script included in each plugin's download package.

## Compatibility and recommendations

- **Requirements:** none. Hytale 0.8.x, Java 25.
- **Integrates with (optional):** LuckPerms (groups and permission catalog; without it, Hytale groups are used) ·
  VaultUnlocked (balance for the other plugins) · ImperiumEssentials (Realm Menu with the Staff screens).
- **Recommended:** LuckPerms, to use the Permissions screen with "grant/remove".
- It is a dependency of almost every Imperium plugin; each one states the minimum Core version in its own page.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| PlaceholderAPI | Coexists (automatic) | The Core has its own placeholders and publishes them to PlaceholderAPI. With PlaceholderAPI installed, `/papi` stays with it and the Core's move to `/imperium placeholders`. | Nothing: you can keep both. |
| CheeInteracts | Replaces | The Core's Interactions module registers the same three interactions (`CI_PlaceBlockBypass`, `CI_PlaceFluidBypass`, `CI_ExactStatsCondition`) under the same names. With both, one overwrites the other; the Core registers again to keep them and warns in the log. | Remove CheeInteracts; blocks that use these interactions keep working through the Core. First check that no pack lists CheeInteracts as a dependency in its manifest. |
| ImperiumFiltro (old) | Replaces | It became a Core module; the separate jar gets no more updates. | Replaces — remove the old jar (the configuration still applies). |
| ImperiumIdioma (old) | Replaces | It became a Core module; the separate jar gets no more updates. | Replaces — remove the old jar (the configuration still applies). |

## Installation

1. Stop the server.
2. Copy `ImperiumCore-1.5.8.jar` into the `mods/` folder. If you had `ImperiumFiltro` or `ImperiumIdioma` installed separately, remove their jars: they now come inside the Core (folder, config and permissions stay the same). If you forget, nothing breaks: the module waits, turned off, until you remove the old jar.
3. (Optional) Install LuckPerms and VaultUnlocked.
4. Install the Imperium plugins you want.
5. Start the server; the `mods/ImperiumHub_ImperiumCore/` folder is created.
6. Give `imperiumcore.config`, `imperiumcore.permissoes` and `imperiumcore.auditoria` to your staff and use `/imperiumconfig`.

## How to translate

1. `/imperiumcore idioma exportar <plugin>` creates `idiomas/_modelo.lang` in the plugin folder.
2. Copy it to `idiomas/<code>.lang` (e.g. `es-ES.lang`) and translate the text after `=`, keeping the `{{placeholders}}`.
3. `/imperiumcore idioma conferir <plugin> <code>` shows what is missing, extra or has wrong placeholders.
4. Restart. Missing keys fall back to the default language.

This works for the Core and for every Imperium plugin.

## Audit log and logs

- Append-only local journal, numbered and hash-chained, written in batches with fsync; **safe mode** if logging fails.
- Optional database copy (INSERT only), with automatic resend and hash verification.
- Operations left pending by a crash show in the Operations tab; finishing/undoing requires a reason, stored in the audit log.
- Structured technical log per plugin in `logs/<plugin>/`, without secrets, with a correlation id.
- Changes and refusals on the Settings screen also go to the audit log.
- Other mods can record events in the same audit log through the Core API.

## FAQ

**Do I need a database?** No. Without a database everything works with local files, including the audit log.

**Do I need to install the MariaDB driver?** No. MariaDB Connector/J 3.5.2 is bundled in the jar.

**Does the Core connect to a database by itself?** No. It only connects if you create `espelho.json` or fill in and turn on a plugin's `banco`.

**I changed an option on screen and nothing happened.** Check whether it has the **[R]** mark: it only applies after a restart.

**An admin cannot change a reward command.** Options with the **[C]** mark need `imperiumcore.config.comandos`, kept separate
on purpose: nobody with `config.editar` can grant themselves access by hiding a command inside a reward.

**Tab in `/lp ... permission set` does not suggest permissions.** That is a LuckPerms limit on Hytale. Use
`/permissoes dar <grupo|jogador> <name>` and press Tab; the permissions also show in `/lp tree` and `/lp editor`.

**I edited the post-boot list and nothing happened.** The list runs by itself on the next boot. To run it now: `/imperiumcore posboot`.

**Does it work without VaultUnlocked and LuckPerms?** Yes. Without them the economy shows as missing and Hytale's own groups are used.

## Version history
- **1.5.8** — chat filter: letters from other alphabets that imitate ours, fake dots and invisible spaces no longer hide an address; every official domain recognized; fewer false positives on "word.Word"; the area mark with ore never expires and a forward date jump does not erase marks.
- **1.5.7** — chat filter: disguised addresses (glued underscore, full-width letters, fake dots like 。, .de/.us and other domains) become [link]; the placed-block record no longer marks areas forever (the mark expires after 30 days without activity, configurable) and does not grow past the chosen limit.
- **1.5.6** — chat filter: an address hidden behind colour codes or glued to punctuation no longer slips through; number-by-permission accepts wide ranges (e.g. chunk limits up to 100 000) without flooding the permission plugin.
- **1.5.5** — saved placed blocks no longer turn natural after a restart with a full record; deliberately filling the record only pushes out your own filler; chat filter in the Core (no colours, links or invisible characters, one anti-spam for every channel); protection tells rule from failure; the player bond lists each tie separately.
- **1.5.4** — placed blocks no longer turn natural when the record is full (the area that leaves keeps a marker; ore leaves last; compact record of up to 5 million blocks, cleaned in the background without stalling the world); machine owner marks expire and are cleaned, with a warning near the limit; long names no longer break the file; each plugin can host its own modules.
- **1.5.3** — placed blocks are still recognised after a restart (record saved to disk, with a memory limit that drops only the least used areas); protection knows who owns a machine that changes a block with no player (with no known owner, it stays blocked).
- **1.5.2** — the amount shown is always the amount charged: whole values show ",00" and, if a charge has cents, the cents are shown (before, the display dropped them).
- **1.5.1** — money always whole with ",00"; warning for a numbered permission out of range; teleport charging in the config (off); anti-spam in the Filtro module; "only with the mod" license.
- **1.5.0** — Filtro and Idioma become Core modules (one jar less each, with a switch per module); protection in one single place (block, fluid, fire); our own placeholders with `/papi` as a fallback; `/imperium desempenho`, `/imperium pacotes`, offline license and player preferences; safer saving (`.bak`, quarantine); `CI_*` interactions replacing CheeInteracts; pt-PT clients get pt-BR.

- **1.4.4** — single currency (`moeda.*`, `Moeda.formatar`) for every plugin, no fixed "R$"; each plugin's `banco.ligado` switch on the Settings screen; `/imperiumcore status`, `recarregar` and `grupos` in both languages.

- **1.4.3** — centralized optional database: `banco.ligado` (true/false) in each plugin; turned off never connects. License notice (`LICENSE.txt`) inside the jar.
- **1.4.2** — `imperiumconfig simular` accepts several permissions separated by `+`.
- **1.4.1** — options that run commands or grant access need `imperiumcore.config.comandos`; [C] and [R] marks; refusals audited; `imperiumconfig simular`.
- **1.4.0** — admin panel: Settings (`/imperiumconfig`) and Permissions (`/permissoes`) of every plugin; catalog handed to LuckPerms.
- **1.3.0–1.3.4** — central audit log (`/auditoria`), single-use operations, community languages, technical log; durable config saving.
- **1.2.0–1.2.2** — optional database mirror of plugin data; strict groups for security decisions.
- **1.1.x** — post-boot commands.
- **1.0.0** — first version.

## License

Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.en.md) | Virtual clan storage on claimed land. |
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.en.md) | Endless dungeon and elite creature hunts. |
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.en.md) | Player bank with statement and daily interest. |
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.en.md) | Clan wars. |
| <img src="../ImperiumCompeticao/icone.png" alt="" width="32"> | [ImperiumCompeticao](../ImperiumCompeticao/README.en.md) | 1v1 PvP colosseum, seasons and events. |
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.en.md) | Chat and announcements between server and Discord. |
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.en.md) | Migrated: now ships inside ImperiumPortal. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.en.md) | Essential commands: economy, homes, warps, kits, punishments. |
| <img src="../ImperiumFiltro/icone.png" alt="" width="32"> | [ImperiumFiltro](../ImperiumFiltro/README.en.md) | Migrated: now ships inside ImperiumCore. |
| <img src="../ImperiumForja/icone.png" alt="" width="32"> | [ImperiumForja](../ImperiumForja/README.en.md) | Tools and weapons that level up with use. |
| <img src="../ImperiumFrascos/icone.png" alt="" width="32"> | [ImperiumFrascos](../ImperiumFrascos/README.en.md) | Store and transfer XP between skills (MMOSkillTree). |
| <img src="../ImperiumGeradores/icone.png" alt="" width="32"> | [ImperiumGeradores](../ImperiumGeradores/README.en.md) | Creature drop generators, lag-free. |
| <img src="../ImperiumGuarda/icone.png" alt="" width="32"> | [ImperiumGuarda](../ImperiumGuarda/README.en.md) | Escalating punishments, no-fly zones and combat tag. |
| <img src="../ImperiumHistoria/icone.png" alt="" width="32"> | [ImperiumHistoria](../ImperiumHistoria/README.en.md) | Story with NPCs, guild and professions. |
| <img src="../ImperiumIdioma/icone.png" alt="" width="32"> | [ImperiumIdioma](../ImperiumIdioma/README.en.md) | Migrated: now ships inside ImperiumCore. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.en.md) | Scheduled cooperative boss fight. |
| <img src="../ImperiumLive/icone.png" alt="" width="32"> | [ImperiumLive](../ImperiumLive/README.en.md) | Migrated: now ships inside ImperiumDiscord. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.en.md) | Chest that sells its contents at shop price. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.en.md) | Daily reward, quests and season pass. |
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.en.md) | Safe random teleport by level. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.en.md) | Ranks and prestiges with configurable requirements. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.en.md) | Block and chest logging with rollback. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.en.md) | Live-data holograms and server guide. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.en.md) | Special owner-bound VIP items. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.en.md) | Lucky blocks. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.en.md) | Playtime ranking with rewards. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.en.md) | Extra options for claims (SimpleClaims). |
| <img src="../ImperiumTesouros/icone.png" alt="" width="32"> | [ImperiumTesouros](../ImperiumTesouros/README.en.md) | Extra treasure in world chests. |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.en.md) | Grave that keeps your items on death. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.en.md) | Migrated: now ships inside ImperiumRegistro. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.en.md) | Timed VIP ranks (LuckPerms). |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.en.md) | Rewards for server list votes. |
