<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumTempo — active playtime ranking by day, week and month, with rewards and a Champions Wall

> Version 1.2.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Counts how long each player really plays — only **active** time. Moving the camera, walking, breaking or placing blocks, crafting and chatting count as activity; standing still for more than 5 minutes (configurable) makes that whole interval not count.

There are three rankings that roll over by themselves: **today** (rolls at midnight), **week** (Saturday to Friday by default) and **month**, plus the all-time total. `/tempo` opens a screen with tabs: your position, your time, how long until the period closes, the reward and the distance to 1st place.

When each period closes, the podium (top 3) is announced and rewarded with money, keys and extra commands, respecting a minimum time to win and reward caps. The reward is stored and delivered when the player joins, even if they were offline. The **Champions Wall** keeps the podium history and a win counter that never resets. The month's champion doesn't compete for 1st place the next month (configurable).

## Features
- Counts only active time, with a configurable AFK rule.
- Day, week (configurable start) and month periods; if the server was off at rollover, the period closes on the next start.
- Own screen with tabs and equivalent chat commands.
- Podium with minimum minutes, staff excluded by permission and a "no repeat" rule.
- Rewards per position (money, keys, commands) with caps per reward and per period.
- Rewards paid even offline (stored and delivered on login).
- **Never paid twice:** each podium spot is an ImperiumCore single operation, safe against double clicks and restarts midway.
- Champions Wall and win counter.
- Public API (`br.com.imperiumhub.tempo.api.ApiTempo`) for other plugins (e.g. ImperiumReino holograms).
- Optional MariaDB/MySQL copy to show on a website.

## Screens
`/tempo` opens the tabbed screen: **Today · Week · Month · All time** (ranking, your position, time left and reward), **Champions**, **View player** and, with `imperiumtempo.admin`, **Admin**: status, reload, view with stored rewards, adjust minutes (player picked from an online list) and pay stored rewards (with confirmation). `simular` and `fechar` stay in chat.

Every screen follows the standard Imperium screen template: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu** (only with ImperiumEssentials) and **Close**. Dangerous actions ask for **confirmation** on the screen itself, which runs exactly what it showed. The screen uses the viewer's game language (pt-BR or en-US; anything else = the server default). Permissions are the same as the commands — the screen never grants more.

**With ImperiumEssentials:** Realm Menu (`/painel`) › **My profile › Playtime**; staff see **Staff › Playtime (admin)**; the player card in the menu shows "Played today".

## Commands
### Players (free)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /tempo | `/tempo` | Opens the screen on the Today tab (on the console shows today's top) | none | Screen |
| /tempo top | `/tempo top <dia\|semana\|mes\|total>` | Period top in chat | none | Chat |
| /tempo ver | `/tempo ver <nick>` | A player's time and position in each period, and wins | none | Chat |
| /tempo campeoes | `/tempo campeoes` | Latest champions and who won the most | none | Chat |

### Administration (`imperiumtempo.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| tempoadm | `/tempoadm` | Opens the screen's Admin tab | imperiumtempo.admin | Screen |
| status | `/tempoadm status` | Plugin summary | imperiumtempo.admin | Chat |
| recarregar | `/tempoadm recarregar` | Reloads config and languages | imperiumtempo.admin | Chat |
| ver | `/tempoadm ver <nick>` | Player details (including stored rewards) | imperiumtempo.admin | Chat |
| ajustar | `/tempoadm ajustar <dia\|semana\|mes\|total\|todos> <nick> <minutes>` | Adds (or removes, with a negative) minutes | imperiumtempo.admin | Chat |
| pagar | `/tempoadm pagar <nick>` | Tries to pay stored rewards now (player online) | imperiumtempo.admin | Chat |
| simular | `/tempoadm simular <dia\|semana\|mes\|total\|todos> <nick> <minutes>` | Adds time without playing (only with `permitirTestes`) | imperiumtempo.admin | Chat |
| fechar | `/tempoadm fechar <dia\|semana\|mes>` | Closes the period early and pays (only with `permitirTestes`) | imperiumtempo.admin | Chat |
| testepremio / testeparcial | `/tempoadm testepremio <nick> <value>` | Test reward through the real path (only with `permitirTestes`) | imperiumtempo.admin | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumtempo.admin` | Administrators | All of `/tempoadm` and the screen's Admin tab |
| `imperiumtempo.fora` | Staff, camera/test accounts | Excluded from the ranking (node configurable in `permissaoFora`) |

## Configuration
File: `mods/ImperiumHub_ImperiumTempo/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&6Tempo&8] &r` | Message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for the day rollover — **set your server's time zone** |
| `inicioSemana` | `SATURDAY` | Day the week starts (English day name) |
| `banco` | empty | Optional MariaDB/MySQL connection (host, port, database, user, password…) — see "Database" |
| `usarBancoDaPonte` | `true` | With `banco` empty, uses the connection from ImperiumPonte's config, if it exists |
| `afk.minutos` | `5` | Minutes standing still to become AFK (1–60) |
| `afk.andarConta` | `true` | Walking counts as activity |
| `afk.distanciaMinima` | `1.5` | Horizontal blocks needed to count as walking |
| `mostrar` | `10` | How many show in the top (3–50) |
| `permissaoFora` | `imperiumtempo.fora` | Node that excludes from the ranking |
| `minutosMinimos` | day 60, week 300, month 1200 | Minimum to win a reward |
| `semRepetir` | day false, week false, month true | Previous champion doesn't compete for 1st place |
| `premios` | day 2000+1 common / 1000 / 500; week 15000+1 rare / 10000+2 common / 5000+1 common; month 40000+1 legendary+1 epic / 25000+1 epic / 15000+1 rare | Rewards per position (money, keys, commands) — tune to your economy |
| `tetos.dinheiroPorPremio` | `50000` | Money cap per reward |
| `tetos.chavesPorPremio` | `3` | Key cap per reward |
| `tetos.dinheiroPorPeriodo` | `80000` | Money cap per period |
| `comandoDinheiro` | `money add {uuid} {valor}` | Console command that pays |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Console command that gives keys (Better LootBox) |
| `nomesChaves` | comum, rara, epica, lendaria | Name of each crate |
| `avisos.anunciarFechamento` | `true` | Announces the podium |
| `avisos.lembrarSemana` | `true` | Reminder on login (Fridays and Saturdays) |
| `avisos.segundosAposEntrar` | `10` | Reminder delay after joining |
| `espelho.ligado` | `true` | Database copy (only acts when there is a connection) |
| `espelho.segundos` | `120` | Copy interval |
| `espelho.diasHistorico` | `40` | Days of history kept in the database |
| `espelho.eventos` | `true` | Champion event for the website feed |
| `permitirTestes` | `false` | Enables `simular`, `fechar` and `testepremio` (lab only) |
| `segundosAmostra` | `15` | Activity sampling interval (5–60) |
| `segundosSalvar` | `60` | Save interval |
| `segundosPorComando` | `10` | Max wait for each reward command |

Data: `dados/estado.json`, `dados/mural.json`, `dados/pendentes.json` (with `.bak`; an unreadable file is never overwritten). Reload: `/tempoadm recarregar`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every option in `config.json` can be edited from the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`), checked by the plugin's own config class, with a `.bak` copy, automatic reload and an audit entry. The database connection never shows on screen; reward commands only change with `imperiumcore.config.comandos`. The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree`, web editor), with autocomplete through `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/tempoadm recarregar`.

## Database (optional)
- **No database (files only):** everything works — counting, rankings, screens, rewards, wall and audit. The files in `dados/` are always the source of truth.
- **With a MariaDB/MySQL database:** on top of that, the plugin keeps a **copy** (ranking, periods, champions and wins) for a website to show, plus a champion event for the feed. The game never depends on the database: if it is down, the copy waits and is rewritten when it comes back.
- **Factory default in this version:** `banco` empty and `usarBancoDaPonte: true`. On a server without ImperiumPonte there is **no database** (files only). **If ImperiumPonte is installed with a filled connection, Tempo starts using that connection by itself.** To never use a database: `espelho.ligado: false` (or `usarBancoDaPonte: false` with `banco` empty).
- The tables (`tempo_ranking`, `tempo_periodo`, `tempo_campeao`, `tempo_vitorias`) must be created first with the author's `tempo.sql` script; without them the plugin warns once and just skips the copy.

## Without a database / with a database (`banco.ligado`)
- **No database — `"banco": { "ligado": false }` (factory default):** everything works with the plugin folder files only: data, screens, rankings, single operations and audit (ImperiumCore local journal). Nothing tries to connect.
- **With a database — `"ligado": true`:** periods, the board and champions also go to a MariaDB/MySQL database (for a website or panel). Use this plugin's own `banco` connection or leave it empty with `usarBancoDaPonte = true` to use ImperiumPonte's (if that one says `ligado: false`, it is not used). The file stays the source of truth; database down = the game goes on and pending writes are resent.
- **Upgrading from an older version:** without the key in `config.json`, the plugin decides once at startup — on if there was already a connection (here or in Ponte), off otherwise — and writes the value to the file. Nothing changes for existing users.
- The key lives only in the file (the panel's Settings screen hides the whole connection, which has a password).

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the Settings screen).

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — pays money rewards with operation proof (`money add … op=`); with it, Tempo shows up in the Realm Menu (My profile › Playtime) and the screen gets **Back to menu**. Without it, money rewards stay stored/refused — never paid twice.
- **Better LootBox** — key rewards (`comandoChave`).
- **LuckPerms** — give `imperiumtempo.fora` to staff.
- **ImperiumPonte** — reuses its database connection (website copy).
- **ImperiumReino** — holograms with the playtime ranking (`{tempo_*}`).
- **EssentialsPlus** — coexists (load-order dependency only).

**Recommended**
- ImperiumEssentials (economy and menu), Better LootBox (keys), ImperiumReino (holograms), ImperiumRankup and ImperiumMissoes.

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.3.3+) and `ImperiumTempo-1.2.1.jar` in `mods/`.
3. (Optional) Install ImperiumEssentials 1.4.2+ and Better LootBox for rewards.
4. Give `imperiumtempo.fora` to staff and `imperiumtempo.admin` to administrators.
5. Start the server, set `fusoHorario` and tune `premios` to your economy, then run `/tempoadm recarregar`.

## How to translate
Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` ships **complete**. To change a text, edit the copy in `mods/ImperiumHub_ImperiumTempo/idiomas/` and run `/tempoadm recarregar`. Each player sees screens and messages in their own game language (pt → pt-BR, en → en-US; anything else → the server default). A missing key falls back to the default. New languages (e.g. `es-ES.lang`) go through ImperiumCore's central language scheme.

## Audit and logs
Tempo writes to the **ImperiumCore central audit** (append-only journal with a hash chain; view with `/auditoria`, Realm Menu › Staff):
- `tempo.periodo.fechar` (each close) and `tempo.meta.podio` (each podium spot, with the reward's operation id).
- `recompensa.tempo.premio` (each payment and outcome), `dinheiro.tempo.premio` (amount and balance **before and after**), `item.tempo.chave`, `comando.tempo.extra`; refusals with the reason.
- `tempo.ajustar` / `tempo.simular` (who, target, period, minutes before and after), `tempo.fora.entrar` / `tempo.fora.sair`, admin actions (`admin.tempo.*`) and `operacao.retomar`.

**Never paid twice.** Each podium spot is a single operation with a deterministic id (`tempo:<period>:<key>:<position>`). If the server crashes midway, on restart only what is saved on disk decides: paid → done; no proof → **pending for staff** in `/auditoria` › Operations (never repeated or undone automatically). A partially paid reward tells the player and the refused part stays with staff.

**Safe mode.** If the audit journal stops writing, no reward is paid and adjustments that add time are refused; the reward stays stored and is paid when logging resumes. Counting, ranking and screens keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumTempo/YYYY-MM-DD.jsonl`, with the operation id.

**What is not logged:** second-by-second counting (only closes and adjustments); delivery of keys and extra commands means "the command finished without error" (Hytale doesn't return console output).

## FAQ
- **I was online for an hour and it counted little.** Only active time counts; standing still longer than `afk.minutos` makes that whole interval not count.
- **I won but was offline.** The reward is stored and delivered when you join.
- **Why isn't last month's champion in 1st place?** With `semRepetir.mes: true`, they don't compete for 1st place the following month.
- **When does the week roll over?** By default, at midnight from Friday to Saturday (`inicioSemana`), in the configured `fusoHorario`.
- **Does staff show up in the ranking?** No, if they have `imperiumtempo.fora`.
- **Does it work without a database?** Yes. The database is just a copy for a website.

## Version history
- **1.2.3** (23/12/2026) — truly OPTIONAL database, centralized in ImperiumCore 1.4.3 (requires Core 1.4.3+): `banco.ligado` key (factory default `false`; an old config migrates by itself keeping what it used) and nothing from the original server in texts/defaults.
- **1.2.1** (2026-12-23) — `config.json` editable from the ImperiumCore 1.4+ Settings screen.
- **1.2.0** (2026-12-23) — ImperiumCore 1.3.3 central audit, rewards as single operations (never twice), safe mode, per-player language, complete en-US.
- **1.1.0** (2026-12-23) — screens on the standard template, admin panel on screen, Realm Menu entry, nick suggestions (Tab).
- **1.0.1** (2026-12-22) — fixed text keys of `/tempo top`.
- **1.0.0** (2026-12-22) — first version: active playtime ranking, rewards, wall and optional database copy.

## License
All rights reserved. Free to use on any server (including monetized servers); reselling, re-uploading or redistributing the plugin, modified or not, is not allowed. See LICENSE in LICENCA.md.
