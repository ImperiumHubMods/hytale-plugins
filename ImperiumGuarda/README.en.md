<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumGuarda — anticheat punishment ladder, no-fly zones and combat tag
> Version 1.1.0 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Author: ImperiumHub

## What it does
ImperiumGuarda is a companion to HyAntiCheat. The anticheat detects and corrects cheating; the guard decides **what to do with the player**, using a reasonable punishment ladder: first a warning, then a kick, then a temporary ban. **There is never an automatic permanent ban.** Everything is logged with history, pardon and staff alerts.

It also creates **no-fly zones** (spawn, minigames world, event arena, dungeons). Players with server-granted flight who enter one of these zones have flight turned off the same way the game does it, and fall damage is prevented for a few seconds.

Finally, the **combat tag**: a valid player-on-player hit tags both for 15 seconds. Anyone who logs out while tagged triggers a staff alert and a log line — no automatic punishment, because connection drops happen and staff decides.

## Staff page (1.1.0)

**`/guarda`** (no arguments, `imperiumguarda.admin`) opens the Guard page with five tabs: **Players** (pick online or by nickname → history, punish via the ladder — warning, kick, temp-ban; also needs `imperiumguarda.punir` — and pardon/pardon ban), **No-fly areas** (list, mark here with name and radius 10/25/50/100, remove), **Combat** (who is tagged now), **Status** (summary and reload) and **Health** (1.2.0: ImperiumCore audit status — safe mode, queue, database, pending operations — and the latest warnings/errors of the plugin's technical log, paginated). Every action asks for confirmation. Chat and console subcommands (HyAntiCheat calls `/guarda punir`) are unchanged. With **ImperiumEssentials**, the Guard shows up in the Realm Menu (Staff category) and the page gets "Back" and "Realm Menu". Texts in Portuguese (default) and English, following the client language.

## Features
- Editable punishment ladder (`aviso`, `expulsar`, `ban:<minutes>`), with 7-day memory and 60 s burst grouping.
- Native Hytale ban with an end date (the game itself refuses the login and shows the remaining time); 7-day cap (absolute maximum 30).
- Staff exempt: only logging and a "check for false positive" alert.
- Per-player history, pardon of guard-issued bans and pardon of any ban.
- Chat alerts for permission holders and, optionally, on Discord.
- Several no-fly zone types: whole world, world prefix, box, cylinder and Invasion arena; in-game marking.
- Protected fall after flight is cut; staff, creative and spectator are free.
- PvP combat tag with logout alert.
- Monthly log of punishments, pardons, cut flights and combat logouts.

## Commands
### Players
None. The guard is a staff tool.

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/guarda status` | `/guarda status` | Plugin summary | `imperiumguarda.admin` | Chat |
| `/guarda recarregar` | `/guarda recarregar` | Reloads config, languages and the Invasion arena | `imperiumguarda.admin` | Chat |
| `/guarda areas` | `/guarda areas` | Lists no-fly zones | `imperiumguarda.admin` | Chat |
| `/guarda combate` | `/guarda combate` | Who is combat-tagged right now | `imperiumguarda.admin` | Chat |
| `/guarda historico` | `/guarda historico <nick>` | Player's infraction history | `imperiumguarda.admin` | Chat |
| `/guarda perdoar` | `/guarda perdoar <nick>` | Removes an active ban issued by the guard | `imperiumguarda.admin` | Chat |
| `/guarda perdoarban` | `/guarda perdoarban <nick>` | Removes any ban from the player | `imperiumguarda.admin` | Chat |
| `/guarda punir` | `/guarda punir <nick> <aviso\|kick\|ban> [reason]` | Records an infraction and applies the next step (this is what HyAntiCheat calls from the console) | `imperiumguarda.admin` + `imperiumguarda.punir` | Chat |
| `/guarda area marcar` | `/guarda area marcar <name> <radius>` | Creates a circular no-fly zone where you stand (height ±64) | `imperiumguarda.admin` | Chat |
| `/guarda area remover` | `/guarda area remover <name>` | Removes a zone | `imperiumguarda.admin` | Chat |
| `/guarda teste` | `/guarda teste <nick>` | Creates test history for a nick (only with `permitirTestes`) | `imperiumguarda.admin` | Chat |

The console can use every command.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumguarda.admin` | Staff | The `/guarda` command and all subcommands |
| `imperiumguarda.punir` | Administration (and console) | `/guarda punir` |
| `imperiumguarda.punir.equipe` | Administration | Also punish staff members (hierarchy: without it `/guarda punir` refuses a staff target; console and anticheat always can) |
| `imperiumguarda.avisos` (configurable in `permissaoAvisos`) | Staff | Receives guard alerts in chat |
| `imperiumguarda.isento` (configurable in `punicao.permissaoIsento`) | Staff | Never punished automatically |
| `imperiumguarda.voo.liberar` (configurable in `voo.permissaoLiberar`) | Staff | Can fly inside no-fly zones |

## Configuration

> **On screen (since 1.2.1, with ImperiumCore 1.4.0):** Kingdom Menu › Staff › **Settings** (or `/imperiumconfig`) shows and edits config.json without opening folders — full mode: every value is checked by the plugin's own config class (range), saved with `.bak`, the plugin reloads by itself and the change goes to the audit log. Passwords/database connection never show. Permission: `imperiumcore.config.editar` (all) or `imperiumcore.config.editar.imperiumguarda`.
File: `mods/ImperiumHub_ImperiumGuarda/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Message language |
| `prefixo` | `&8[&cGuarda&8] &r` | Chat prefix |
| `permissaoAvisos` | `imperiumguarda.avisos` | Who receives chat alerts |
| `avisarDiscord` | `true` | Sends alerts to Discord (requires ImperiumDiscord) |
| `canalDiscord` | `registro` | Logical Discord channel: `registro`, `console` or `status` |
| `permitirTestes` | `false` | Enables `/guarda teste` (testing only) |
| `punicao.ligada` | `true` | Enables the punishment ladder |
| `punicao.degraus` | `["aviso","expulsar","ban:60","ban:1440"]` | Ladder steps |
| `punicao.diasMemoria` | `7` | Older infractions are dropped (1–90) |
| `punicao.segundosAgrupar` | `60` | Requests within this window count as one infraction |
| `punicao.maxMinutosBan` | `10080` | Automatic ban cap (absolute maximum 43200 = 30 days) |
| `punicao.permissaoIsento` | `imperiumguarda.isento` | Permission of players never punished |
| `punicao.motivo` | default text | Reason shown to the player |
| `punicao.rodapeBan` | default text | Ban message footer (set it to your own contact channel) |
| `voo.ligado` | `true` | Enables no-fly zones |
| `voo.msChecagem` | `1000` | Check interval (250–10000 ms) |
| `voo.segundosQuedaSegura` | `10` | Seconds without fall damage after flight is cut |
| `voo.permissaoLiberar` | `imperiumguarda.voo.liberar` | Permission to fly inside zones |
| `voo.areas` | spawn, minijogos, invasao, masmorras | Zone list (see below) |
| `combate.ligado` | `true` | Enables the combat tag |
| `combate.segundosMarca` | `15` | Tag duration (3–120) |
| `combate.avisarFuga` | `true` | Alerts staff when a tagged player logs out |

Each zone has `nome`, `tipo`, `mundo`, `x`, `y`, `z`, `x2`, `y2`, `z2`, `raio`, `altura` and `nota`. Types: `mundo` (whole world), `prefixo` (every world whose name starts with `mundo`, e.g. `instance-`), `caixa` (box from x,y,z to x2,y2,z2), `cilindro` (center, radius and height) and `invasao` (reads the ImperiumInvasao arena; without it, uses the zone's own values). The default spawn coordinates are from our map — adjust them to yours.

Data: `mods/ImperiumHub_ImperiumGuarda/dados/historico.json` and `dados/diario/guarda-YYYY-MM.log`.
Texts: `mods/ImperiumHub_ImperiumGuarda/idiomas/<language>.lang`.
Reload: `/guarda recarregar`.

## Database mirror (optional)
Since 1.0.1, with **ImperiumCore 1.2.1+**, the plugin copies its data to a **MariaDB/MySQL** database — for websites, dashboards and backups. The **file is still the source of truth**: the game never depends on the database.
- Table `guarda_espelho` (`tipo`, `chave`, `uuid`, `nick`, `dados` JSON, `hash`, `atualizado_em`): create it with `sql/espelho.sql` (adjust the database name and user to your server; undo: `sql/espelho-rollback.sql`).
- What goes there: `historico` — the guard's punishments per player.
- Only what changed is written (SHA-1 comparison), on its own thread; whatever disappears from the file is deleted from the database.
- Database down or table missing: the game keeps going, the pending change is kept and resent automatically when the database is back (one warning in the log).
- Connection: `mods/ImperiumHub_ImperiumCore/espelho.json` (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Without that file (and without ImperiumPonte) it stays disk-only; `"ligado": false` turns it off. The boot log says whether the mirror started.

## Dependencies
- **Required:** ImperiumHub:ImperiumCore (>=1.3.1).
- **Optional:** de.smile:HyAntiCheat (detects cheating and calls `/guarda punir`) · ImperiumHub:ImperiumDiscord (Discord alerts) · ImperiumHub:ImperiumInvasao (no-fly zone on the event arena) · LuckPerms:LuckPerms (load order only).
- **Database:** none — JSON and log files.
- **Other Imperium plugins:** ImperiumDiscord and ImperiumInvasao, optional.

## Compatibility and recommendations

**Requirements (mandatory):** Hytale 0.8.x (>=0.8.0 <0.9.0, tested on 0.8.3) · `ImperiumHub:ImperiumCore` 1.3.1+.

**Integrates with (optional):**
- **HyAntiCheat** — it calls the punishment ladder (`/guarda punir`).
- **ImperiumDiscord** — Guard notices on Discord. **ImperiumInvasao** — the Invasion arena becomes a no-fly area.
- **LuckPerms** — staff permissions. **ImperiumEssentials** — Guard in the Realm Menu (Staff) and Back/Menu navigation.

**Recommended:** HyAntiCheat + LuckPerms; ImperiumEssentials for the unified staff panel.

## Installation
1. Stop the server.
2. Put the ImperiumCore (1.3.1+) and ImperiumGuarda jars (and HyAntiCheat) in `mods/`.
3. In HyAntiCheat's punishment file, replace the kick/ban/report actions with `guarda punir %playername% kick`, `guarda punir %playername% ban` and `guarda punir %playername% aviso`.
4. Start the server and adjust `voo.areas` and `punicao.rodapeBan` for your map and community.
5. Give `imperiumguarda.admin`, `.punir`, `.avisos`, `.isento` and `.voo.liberar` to staff.
6. Run `/guarda recarregar`.

To uninstall, remove the jar **and** restore HyAntiCheat's original actions — without the guard, the anticheat would call a command that does not exist.

## FAQ
**Can the guard ban someone forever?** No. A `ban` step without minutes is refused and the cap is 7 days (30 at most, even when edited).

**Several checks fired at once. Did the player climb the whole ladder?** No. Requests within 60 seconds count as a single infraction.

**Is staff using `/fly` punished?** No. HyAntiCheat recognizes server-granted flight, and holders of `imperiumguarda.isento` are never punished.

**Is teleporting during combat blocked?** No. Hytale 0.8.3 has no command event, and blocking teleports would break minigames and events that teleport at the end of a fight.

**What is "safe mode"?** If ImperiumCore's audit journal stops writing (full disk, error), punishments and pardons requested by **staff** are refused until it is back, and online staff are alerted. Enforcement **does not stop**: HyAntiCheat/console requests keep applying warnings, kicks and temporary bans, and the record carries a `modo_seguro` mark (the journal keeps it in memory until the disk is back). A database outage blocks nothing.

**Does a claim with flight enabled inside a no-fly zone work?** The two will fight (the claim turns flight on, the guard turns it off). Avoid overlapping them.

## How to translate

Texts live in `Server/Languages/<language>/imperiumguarda.lang` inside the jar (pt-BR default, full en-US) and are copied to
`mods/ImperiumHub_ImperiumGuarda/idiomas/pt-BR.lang` and `en-US.lang`, where the server owner can edit them (missing keys come from the jar).
**New community language, no recompiling (1.2.0, through ImperiumCore 1.3.1+):**
1. `/imperiumcore idioma exportar imperiumguarda` — writes `idiomas/_modelo.lang` with every key (pt as value, en as a comment).
2. Copy it to `mods/ImperiumHub_ImperiumGuarda/idiomas/<code>.lang` (e.g. `es-ES.lang`) and translate after the `=`, keeping `{{…}}`, the `&` codes and `\n`.
3. `/imperiumcore idioma conferir imperiumguarda es-ES` — lists missing/extra keys and mismatched placeholders.
4. Restart the server (or `/guarda recarregar`).
Each player sees their game language: pt* → pt-BR, en* → en-US, any other code with a file in the folder → that one; otherwise `idioma` in config.json. Missing keys fall back to the default. Limit: command descriptions in `/help` only exist in pt-BR and en-US (they live in the jar).

## Logs and audit

**Audit (1.2.0):** every effect of the Guard goes to ImperiumCore's central audit log (hash-chained journal, optional database copy, `/auditoria` search), with who did it (player, console/anticheat or the plugin itself), the target (uuid + nick), position, reason, duration and the history before/after. Recorded types:
`punicao.aviso` (warning) · `punicao.expulsar` (kick) · `punicao.tempban` (with minutes and end) · `punicao.agrupada` (grouped) · `punicao.pedido` (every refusal: safe mode, invalid type/nick, offline without history, ladder off, exempt, hierarchy) · `punicao.perdoar` · `punicao.perdoarban` (pardons) · `punicao.expirou` (ban expired, system actor) · `voo.cortado` (flight cut, position and area) · `combate.fuga` (combat logout) · `area.marcar` / `area.mover` / `area.remover` (with the old position) · `admin.recarregar` · `admin.tela.abrir` · `admin.tela` (action confirmed on the page) · `teste.semear`.

**Safe mode:** while the journal is stopped, only staff requests (punish/pardon) are refused — with an alert to online staff; the anticheat and console keep punishing and the event carries `modo_seguro`. The Health tab shows details only to holders of `imperiumcore.auditoria`; without it, just "healthy" or "has a problem".

**Technical log:** warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumGuarda/YYYY-MM-DD.jsonl` (time, level, event, correlation with the audit id, cause; daily rotation and retention by ImperiumCore). Handled errors are never swallowed (one line per place per run). The latest ones show in the **Health** tab of `/guarda` and in `/auditoria` › Health. No passwords or tokens in the log. The Guard never hands out items or money (so it does not use single-use operations).

Every punishment also stays in the Guard's history and monthly journal.

## Version history

- **1.2.0** — ImperiumCore 1.3.1 central audit on every punishment, pardon, ban expiry, flight cut, combat logout, area and reload (refusals included); safe mode; structured technical log; **Health** tab; staff and punished-player messages in each one's language; community languages (`idiomas/<code>.lang`).
- **1.1.0** — staff page (`/guarda`), punish hierarchy (`imperiumguarda.punir.equipe`, strict groups from ImperiumCore 1.2.2+), two languages, nick autocomplete.
- **1.0.x** — anticheat punishment ladder, no-fly areas, combat tag, database mirror.

## License
To be defined (All rights reserved until defined).
