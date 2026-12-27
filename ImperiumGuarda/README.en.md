![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumGuarda-1.6.2)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumguarda)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumGuarda — anticheat punishment ladder, no-fly zones and combat tag

> Version 1.6.2 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
ImperiumGuarda is a companion to HyAntiCheat. The anticheat detects and corrects cheating; the guard decides **what to do with the
player**, with a sensible punishment ladder: first a warning, then a kick, then a temporary ban. **There is never an automatic permanent
ban.** Everything is logged with history, pardon and staff alerts.

It also creates **no-fly zones** (spawn, minigame world, event arena, dungeons). A player with server-granted flight who enters one of these
zones has flight turned off the same way the game does it, and falling is protected for a few seconds.

Finally, the **combat tag**: a valid player-on-player hit tags both for 15 seconds. Logging out while tagged alerts staff and writes a journal
line — no automatic punishment, because connections drop and staff decide.

## Features
- Editable punishment ladder (`aviso`, `expulsar`, `ban:<minutes>`), with 7-day memory and bursts grouped within 60 s.
- Native Hytale ban with an end date (the game itself refuses entry and shows the time left); 7-day cap (absolute maximum 30).
- Staff exempt: only logging and a "check whether it's a false positive" alert. Hierarchy: punishing a staff member needs its own
  permission.
- Per-player history, pardon of the ban the guard gave and pardon of any ban.
- Chat alerts for those with permission and, optionally, on Discord.
- Several kinds of no-fly zones: whole world, world prefix, box, cylinder and Invasion arena; marking in game.
- Fall protection after flight is cut; staff, creative and spectator stay free.
- PvP combat tag with logout alerts.
- ImperiumCore central audit, safe mode, technical log and a **Health** tab; its own monthly journal.
- pt-BR and en-US texts, in each player's client language.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/guarda` — **staff screen** with five tabs: **Players** (pick online or by nick → history, punish via the ladder — warning, kick,
  temporary ban; also needs `imperiumguarda.punir` — and pardon/pardon ban), **No-fly zones** (list, mark here with name and radius
  10/25/50/100, remove), **Combat** (who is tagged now), **Status** (summary and reload) and **Health** (ImperiumCore audit state — safe
  mode, queue, database, pending operations — and the plugin's latest technical-log warnings/errors, paged; details only for those with
  `imperiumcore.auditoria`).

Path in the **Realm Menu** (with ImperiumEssentials): **Staff › Guarda**.

Every action asks for confirmation in the footer; the screen gets "Back" and "Realm Menu" with ImperiumEssentials. The screen calls the same
service as the command and never allows more than it.

## Commands
### Players
None. The guard is a staff tool.

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /guarda | `/guarda` | Opens the staff screen | `imperiumguarda.admin` | Screen |
| status | `/guarda status` | Plugin summary | `imperiumguarda.admin` | Chat |
| recarregar | `/guarda recarregar` | Reloads config, languages and the Invasion arena | `imperiumguarda.admin` | Chat |
| areas | `/guarda areas` | Lists the no-fly zones | `imperiumguarda.admin` | Chat |
| combate | `/guarda combate` | Who is combat-tagged now | `imperiumguarda.admin` | Chat |
| anticheat | `/guarda anticheat` | Our anticheat status (tracked players, violations, requests, dropped packets) | `imperiumguarda.admin` | Chat |
| historico | `/guarda historico <nick>` | The player's infraction history | `imperiumguarda.admin` | Chat |
| perdoar | `/guarda perdoar <nick>` | Lifts the still-active ban the guard gave | `imperiumguarda.admin` | Chat |
| perdoarban | `/guarda perdoarban <nick>` | Lifts any ban on the player | `imperiumguarda.admin` | Chat |
| punir | `/guarda punir <nick> <aviso\|kick\|ban> [reason]` | Records an infraction and applies the next step (the command HyAntiCheat calls from the console) | `imperiumguarda.admin` + `imperiumguarda.punir` | Chat |
| area marcar | `/guarda area marcar <name> <radius>` | Creates a circular no-fly zone where you stand (height ±64) | `imperiumguarda.admin` | Chat |
| area remover | `/guarda area remover <name>` | Removes a zone | `imperiumguarda.admin` | Chat |
| teste | `/guarda teste <nick>` | Creates test history for a nick (only with `permitirTestes`) | `imperiumguarda.admin` | Chat |

The console can use every command. Nick suggestions while typing (Tab).

## Permissions
| Node | Who should have it | What it unlocks | Package |
|---|---|---|---|
| `imperiumguarda.admin` | Staff | The `/guarda` command, the screen and all subcommands | moderador |
| `imperiumguarda.punir` | Administration (and console) | `/guarda punir` and punishing from the screen | admin |
| `imperiumguarda.punir.equipe` | Administration | Also punish staff members (without it, `/guarda punir` refuses a staff target; console and anticheat always can) | admin |
| `imperiumguarda.avisos` (configurable in `permissaoAvisos`) | Staff | Receives the guard's chat alerts | moderador |
| `imperiumguarda.isento` (configurable in `punicao.permissaoIsento`) | Staff | Never punished automatically | moderador |
| `imperiumguarda.voo.liberar` (configurable in `voo.permissaoLiberar`) | Staff | Flies inside no-fly zones | moderador |
| `imperiumguarda.anticheat.isento` (configurable in `anticheat.permissaoIsento`) | Staff | Not checked by the anticheat | moderador |
| `imperiumguarda.anticheat.alertas` (configurable in `anticheat.permissaoAlertas`) | Staff | Receives the detailed line of every anticheat violation | moderador |
| `imperium.ver-invisiveis` | Staff | See invisible players in pick lists and nick suggestions (node shared by Imperium plugins) | moderador |

## Configuration
File: `mods/ImperiumHub_ImperiumGuarda/config.json`. Reload: `/guarda recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Default message language |
| `idiomaDoJogador` | `true` | Each player sees their client language (`false` = everyone in `idioma`) |
| `prefixo` | `&8[&cGuarda&8] &r` | Chat prefix |
| `gruposEquipe` | `dono`, `admin`, `moderador`, `staff` | LuckPerms groups that count as staff (punish hierarchy) |
| `permissaoAvisos` | `imperiumguarda.avisos` | Who receives chat alerts |
| `avisarDiscord` | `true` | Sends alerts to Discord (needs ImperiumDiscord) |
| `canalDiscord` | `registro` | Logical Discord channel: `registro`, `console` or `status` |
| `permitirTestes` | `false` | Enables `/guarda teste` (development tests). Keep `false` |
| `punicao.ligada` | `true` | Turns the punishment ladder on |
| `punicao.degraus` | `["aviso","expulsar","ban:60","ban:1440"]` | Ladder steps (a ban without minutes is refused) |
| `punicao.diasMemoria` | `7` | Older infractions drop out of the count (1–90) |
| `punicao.segundosAgrupar` | `60` | Requests within this window count as one infraction (0–3600) |
| `punicao.maxMinutosBan` | `10080` | Automatic ban cap (absolute maximum 43200 = 30 days) |
| `punicao.permissaoIsento` | `imperiumguarda.isento` | Permission of who is never punished |
| `punicao.motivo` | default text | Reason shown to the player |
| `punicao.rodapeBan` | default text | Ban message footer (adjust to your contact channel) |
| `voo.ligado` | `true` | Turns no-fly zones on |
| `voo.msChecagem` | `1000` | Check interval (250–10000 ms) |
| `voo.segundosQuedaSegura` | `10` | Seconds without fall damage after flight is cut |
| `voo.permissaoLiberar` | `imperiumguarda.voo.liberar` | Permission to fly inside zones |
| `voo.areas` | `masmorras` | Zone list (see below) |
| `combate.ligado` | `true` | Turns the combat tag on |
| `combate.segundosMarca` | `15` | Tag duration (3–120) |
| `combate.avisarFuga` | `true` | Alerts staff when a tagged player logs out |
| `anticheat.ligado` | `false` | Turns our anticheat on (ships off) |
| `anticheat.soRegistrar` | `false` | Only logs, never asks for punishment (for tuning) |
| `anticheat.velocidade` / `voo` / `puloAlto` / `limiteMovimento` / `timer` / `pacoteRuim` | see config | Each check: `ligada`, `limiar` (violations before a request) and `parametro` (blocks/s, ms airborne, blocks, packets/s) |
| `anticheat.isentarMontaria` / `isentarPlanador` / `isentarNadando` / `isentarEscalando` | `true` | Exemptions from the SERVER state (never from what the client says) |
| `anticheat.pulosExtrasMaximos` | `0` | Extra air jumps allowed (double-jump mod: raise it) |
| `anticheat.msAposTeleporte` / `msAposImpulso` | `3000` / `2000` | Exemption after a native teleport/impulse |
| `anticheat.decaimentoPorSegundo` / `decaimentoLentoPorSegundo` | `0.5` / `0.02` | How fast violations decay per second |
| `anticheat.segundosEntrePedidos` | `60` | Between two requests of the same check for the same player |

Each zone has `nome`, `tipo`, `mundo`, `x`, `y`, `z`, `x2`, `y2`, `z2`, `raio`, `altura` and `nota`. Types: `mundo` (whole world), `prefixo`
(every world whose name starts with `mundo`, e.g. `instance-`), `caixa` (from x,y,z to x2,y2,z2), `cilindro` (centre, radius and height) and
`invasao` (reads the ImperiumInvasao arena; without it, uses the zone's own values). The default zones are examples (coordinates and world
names from a sample map): adjust them to your map or mark your own with `/guarda area marcar`.

Data: `dados/historico.json` and `dados/diario/guarda-YYYY-MM.log`. Texts: `idiomas/<language>.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is validated by
the config class itself, the previous file becomes `.bak`, the plugin reloads on the spot and every change goes to the audit.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumguarda`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/guarda recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes:
- **No database (factory default):** everything stays in files (`dados/`). Punishment ladder, history, pardons, no-fly zones, combat tag,
  screens and audit work normally.
- **With MariaDB/MySQL:** ImperiumCore copies (mirrors) the per-player punishment history (`historico`) to the `guarda_espelho` table, for a
  website, dashboard or backup. The **file remains the source of truth**: the game never depends on the database. Only changes are written;
  if the database goes down, pending items are resent on their own when it's back.

To turn it on: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `"ligado": true`, `"segundos"` and the `"banco"` block (`host`,
`porta`, `base`, `usuario`, `senha`) and create the table in your database:

```sql
CREATE TABLE IF NOT EXISTS guarda_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To turn it off: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on. A database outage
blocks nothing.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.1` (1.4+ for the settings panel).

**Integrates with (optional — works without)**
- **HyAntiCheat** — detects cheating and calls the punishment ladder (`/guarda punir`).
- **ImperiumDiscord** — Guard alerts on Discord.
- **ImperiumInvasao** — the Invasion arena becomes a no-fly zone.
- **LuckPerms** — staff groups (hierarchy) and permissions.
- **ImperiumEssentials** — Guard in the Realm Menu (Staff) and Back/Menu navigation.

**Recommended**
- HyAntiCheat + LuckPerms; ImperiumEssentials for a unified staff panel.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| HyAntiCheat | Replaces | Since 1.5.0 Guarda has its own anticheat, written from scratch (off by default in `anticheat.ligado`). Use a single anticheat: with both on, the same thing is watched twice. With Guarda's anticheat off, HyAntiCheat keeps calling the ladder (`/guarda punir`) as usual. | Use only one: turn on `anticheat.ligado` and remove HyAntiCheat, or keep HyAntiCheat with `anticheat.ligado = false` (default). |

## Installation
1. Stop the server.
2. Put ImperiumCore (1.3.1+), `ImperiumGuarda-1.2.1.jar` and HyAntiCheat in `mods/`.
3. In HyAntiCheat's punishment file, replace the kick/ban/report actions with `guarda punir %playername% kick`,
   `guarda punir %playername% ban` and `guarda punir %playername% aviso`.
4. Start the server and adjust `voo.areas`, `gruposEquipe` and `punicao.rodapeBan` to your map and community.
5. Give `imperiumguarda.admin`, `.punir`, `.avisos`, `.isento` and `.voo.liberar` to staff.
6. Run `/guarda recarregar`.

Uninstall: remove the jar **and** restore HyAntiCheat's original actions — without the guard, the anticheat would call a command that doesn't
exist.

## How to translate
Texts live in `.lang` files inside the jar (pt-BR default, en-US complete) and are copied to `mods/ImperiumHub_ImperiumGuarda/idiomas/`,
where the owner can edit them (`key = text`, `&` codes and `{{…}}` placeholders — keep the placeholders; a missing key comes from the jar).
New language, without recompiling (ImperiumCore 1.3.1+):
1. `/imperiumcore idioma exportar imperiumguarda` — writes `idiomas/_modelo.lang` with every key.
2. Copy it to `idiomas/<code>.lang` (e.g. `es-ES.lang`) and translate after the `=`.
3. `/imperiumcore idioma conferir imperiumguarda es-ES` — shows missing/extra keys and mismatched placeholders.
4. Restart the server (or `/guarda recarregar`).

Each player sees their game language: pt* → pt-BR, en* → en-US, another code with a file in the folder → that one; otherwise the config
`idioma`. Command descriptions in `/help` only exist in pt-BR and en-US.

## Audit and logs
Every Guard effect goes to the **ImperiumCore central audit** (hash-chained journal; look up in `/auditoria`), with who did it (player,
console/anticheat or the plugin itself), the target (uuid + nick), position, reason, duration and history before/after:
`punicao.aviso` · `punicao.expulsar` · `punicao.tempban` (with minutes and end) · `punicao.agrupada` · `punicao.pedido` (every refusal: safe
mode, invalid type/nick, offline without history, ladder off, exempt, hierarchy) · `punicao.perdoar` · `punicao.perdoarban` ·
`punicao.expirou` · `voo.cortado` (position and zone) · `combate.fuga` · `area.marcar` / `area.mover` / `area.remover` · `admin.recarregar` ·
`admin.tela.abrir` · `admin.tela` · `teste.semear`.

**Safe mode:** if the audit journal stops writing, only **staff** requests (punish/pardon) are refused, with a warning to online staff.
Enforcement **doesn't stop**: HyAntiCheat and console requests keep applying warnings, kicks and temporary bans, and the record carries the
`modo_seguro` flag. A console command without a timely answer is marked uncertain, never repeated.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumGuarda/YYYY-MM-DD.jsonl` (rotation and retention by
ImperiumCore); the latest show up on the **Health** tab and in `/auditoria` › Health. No passwords or tokens in the log. The Guard doesn't
deliver items or money. Each punishment also stays in the Guard's history and monthly journal.

## FAQ
- **Can the guard ban someone forever?** No. A `ban` step without minutes is refused and the cap is 7 days (30 at most, even when edited).
- **Several checks fired at once. Did the player climb the whole ladder?** No. Requests within 60 seconds count as one infraction.
- **Is staff with `/fly` punished?** No. HyAntiCheat recognises server-granted flight, and those with `imperiumguarda.isento` are never
  punished.
- **Can a moderator punish another through the guard?** Only with `imperiumguarda.punir.equipe`. Console and anticheat always can.
- **Is teleporting in combat blocked?** No. Hytale 0.8.3 has no command event, and blocking teleports would break minigames and events that
  teleport at the end of a fight.
- **Does a claim with flight allowed inside a no-fly zone work?** The two fight each other (the claim turns it on, the guard turns it off).
  Avoid overlapping them.

## Version history
- **1.6.2** (2026-12-27) — `rede.ipsDaPonte` ships with `127.0.0.1` only; each server adds its own relay IPs in `config.json`.
- **1.6.1** (2026-12-27) — pardoning a ladder ban given by staff needs authority over who applied it; Essentials authority rechecked every 60 s; a ban swap that fails without restoring blocks the account from joining.
- **1.6.0** (2026-12-27) — the ladder ban never replaces another staff member's ban; `perdoarban` with Essentials authority (OWNER > ADMIN > moderation); nick checked against the official profile service (duplicates refused); anticheat never bans on its own (locked in code); a failed ban swap restores the previous one; setback never goes back to before a teleport.
- **1.5.0** (2026-12-27) — full anticheat (the rest of HyAntiCheat), never bans on its own.
- **1.4.1** (2026-12-26) — "in water"/"on a ladder" from the block read by the server; glider only with a real glider in hand while descending (faked glides are flagged; real ones aren't).
- **1.4.0** (2026-12-26) — our own anticheat (replaces HyAntiCheat; ships off; exemptions only from server state; nothing by IP; violations become alerts, never a ban on their own); a staff kick/ban right after an automatic alert is no longer grouped.
- **1.3.0** (2026-12-26) — automatic (anticheat/console) kick or ban request becomes a staff alert, nothing applied on its own (`punicao.automaticoSoAlerta`); nothing by IP behind a bridge (`rede.atrasDePonte`); permissions in LuckPerms autocomplete.
- **1.2.2** (2026-12-23) — ImperiumCore 1.4.4 currency; admin status and no-fly zone descriptions in both languages; factory default only
  the `masmorras` zone and neutral ban reason/footer.
- **1.2.1** (2026-12-23) — options editable in the ImperiumCore 1.4+ settings panel; permissions in the `/permissoes` catalogue and in
  LuckPerms.
- **1.2.0** — ImperiumCore 1.3.1 central audit on every punishment, pardon, ban expiry, flight cut, combat logout, zone and reload (with
  refusals); safe mode that doesn't stop enforcement; technical log; **Health** tab; alerts in each person's language; community languages.
- **1.1.0** — staff screen (`/guarda`), punish hierarchy (`imperiumguarda.punir.equipe`), two languages, nick autocomplete.
- **1.0.x** — anticheat punishment ladder, no-fly zones, combat tag, database mirror.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.en.md) | Clan wars. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.en.md) | Scheduled cooperative boss fight. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.en.md) | Block and chest logging with rollback. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.en.md) | Migrated: now ships inside ImperiumRegistro. |
