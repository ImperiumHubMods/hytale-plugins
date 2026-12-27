![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumTempo-1.3.1)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumtempo)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumTempo — active playtime ranking, weekly coronation (Kingdom Top), rewards and Champions Wall

> Version 1.3.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Counts how long each player really plays, only **active** time. Moving the camera, walking, breaking or placing blocks, crafting and
chatting count as activity; standing still for more than 5 minutes (configurable) makes that whole stretch not count.

There are three rankings that roll over on their own: **today** (resets at midnight), **week** (Saturday to Friday by default) and
**month**, plus the all-time total. When each period closes, the podium (top 3) is announced and rewarded with money, keys and extra
commands, respecting a minimum time and reward caps. The reward is kept and delivered when the player joins, even if they were offline.
The **Champions Wall** keeps the podium history and a win counter that never resets.

Every week there is the **Kingdom Coronation**: four weekly rankings (online time, active time, missions completed and creatures
defeated) give points per position, and the sum makes the **Kingdom Top**. At the set time (Sunday 20:00 by default), the 1st place is
**crowned**: chat announcement, "KINGDOM CORONATION" title on everyone's screen, sound and particle on the crowned player, and rewards
for the podium.

## Features
- Counts active time only, with a configurable AFK rule.
- Day, week (configurable start) and month periods; if the server is off at rollover, the period closes on the next start.
- **Weekly coronation / Kingdom Top:** `online`, `ativo` (active), `missoes` (missions, with ImperiumMissoes) and `mobs` (creatures
  defeated by the player) rankings, each one can be turned on/off; points per position, minimum online minutes in the week, tie-break by
  most 1st places then most online minutes; ceremony with announcement, title and sound for everyone.
- Podium with a minimum of minutes, staff excluded from the ranking by permission and a "no repeat" rule (by default the monthly
  champion can't take 1st place the following month).
- Rewards per position (money, keys, commands) with per-reward and per-period caps; separate cap for the coronation.
- Reward paid even offline (kept and delivered on login).
- **Nothing paid twice:** each podium and coronation place is an ImperiumCore single-use operation, safe against double clicks and
  restarts midway. For the coronation, the standings are saved before the rewards; after a crash, recovery uses that snapshot (same
  people in the same places).
- Its own tabbed screen and equivalent chat commands.
- Champions Wall and win counter.
- Public API (`br.com.imperiumhub.tempo.api.ApiTempo`), with the Kingdom Top and the last crowned player, for other plugins (e.g.
  ImperiumReino holograms).
- Optional MariaDB/MySQL database to show the ranking on a website.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/tempo` — tabbed screen: **Today · Week · Month · Total** (ranking, your position, time left to close, the reward and the gap to
  1st place), **Kingdom Top** (weekly points, each ranking's champions and the last crowned player; only with the coronation on),
  **Champions**, **View player** and, with `imperiumtempo.admin`, **Admin**: status, reload, view with stored rewards, adjust minutes
  (player picked from a list of who is online) and pay stored rewards (with confirmation).
- `/tempo reino` opens the Kingdom Top directly; `/tempoadm` opens the Admin tab. `simular`, `fechar` and `coroar` stay in chat.

Path in the **Realm Menu** (with ImperiumEssentials): **My profile › Time played**; staff see **Staff › Time (admin)**; the player card
in the menu shows "Played today".

Screens follow the standard Imperium screen template: path at the top, tabs, **Back**, **Home**, **Back to menu** (only with
ImperiumEssentials) and **Close**; dangerous actions ask **Confirm/Cancel**. A screen calls the same service as the command, never
allows more than it, and uses the viewer's game language.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /tempo | `/tempo` | Opens the screen on the Today tab (on the console, shows today's top) | free | Screen |
| top | `/tempo top <dia\|semana\|mes\|total>` | Top of the period (day, week, month, total) | free | Chat |
| reino | `/tempo reino` | Opens the Kingdom Top (as text on the console) | free | Screen |
| ver | `/tempo ver <nick>` | A player's time and position in each period, and wins | free | Chat |
| campeoes | `/tempo campeoes` | Latest champions and who won the most | free | Chat |

### Administration (`imperiumtempo.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /tempoadm | `/tempoadm` | Opens the screen's Admin tab | `imperiumtempo.admin` | Screen |
| status | `/tempoadm status` | Plugin summary, including the next coronation | `imperiumtempo.admin` | Chat |
| recarregar | `/tempoadm recarregar` | Reloads config and languages | `imperiumtempo.admin` | Chat |
| ver | `/tempoadm ver <nick>` | Player details (including stored rewards) | `imperiumtempo.admin` | Chat |
| ajustar | `/tempoadm ajustar <dia\|semana\|mes\|total\|todos> <nick> <minutes>` | Adds (or removes, with a negative number) minutes | `imperiumtempo.admin` | Chat |
| pagar | `/tempoadm pagar <nick>` | Tries to pay the stored rewards now (player online) | `imperiumtempo.admin` | Chat |
| simular | `/tempoadm simular <dia\|semana\|mes\|total\|todos> <nick> <minutes>` | Adds time without playing (only with `permitirTestes`) | `imperiumtempo.admin` | Chat |
| fechar | `/tempoadm fechar <dia\|semana\|mes>` | Closes the period early and pays (only with `permitirTestes`) | `imperiumtempo.admin` | Chat |
| coroar | `/tempoadm coroar` | Preview: shows who would be crowned now, without saving, paying or announcing (only with `permitirTestes`) | `imperiumtempo.admin` | Chat |
| testepremio / testeparcial | `/tempoadm testepremio <nick> <value>` | Test reward through the real path (only with `permitirTestes`) | `imperiumtempo.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumtempo.admin` | Administrators | All of `/tempoadm` and the screen's Admin tab |
| `imperiumtempo.fora` | Staff, camera/test accounts | Excluded from the rankings and the Kingdom Top (node configurable in `permissaoFora`) |

## Configuration
File: `mods/ImperiumHub_ImperiumTempo/config.json`. Reload: `/tempoadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&6Tempo&8] &r` | Message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for the day rollover and the coronation (set your server's time zone) |
| `inicioSemana` | `SATURDAY` | Day the ranking week starts (day name in English) |
| `banco` | `ligado: false` | Optional MariaDB/MySQL connection (`ligado`, `host`, `porta`, `base`, `usuario`, `senha`) — see "Database" |
| `usarBancoDaPonte` | `true` | Internal use within the ImperiumHub ecosystem; no effect on a regular server (use the `banco` block) |
| `afk.minutos` | `5` | Idle minutes before AFK (1–60) |
| `afk.andarConta` | `true` | Walking counts as activity |
| `afk.distanciaMinima` | `1.5` | Horizontal blocks needed to count as walking |
| `mostrar` | `10` | How many show in the top (3–50) |
| `permissaoFora` | `imperiumtempo.fora` | Node that removes a player from the ranking |
| `minutosMinimos` | day 60, week 300, month 1200 | Minimum to win a reward |
| `semRepetir` | day false, week false, month true | Previous champion can't take 1st place |
| `premios` | day 2000+1 common / 1000 / 500; week 15000+1 rare / 10000+2 common / 5000+1 common; month 40000+1 legendary+1 epic / 25000+1 epic / 15000+1 rare | Rewards per position (money, keys, commands); adjust to your economy |
| `tetos.dinheiroPorPremio` | `50000` | Money cap per reward |
| `tetos.chavesPorPremio` | `3` | Key cap per reward |
| `tetos.dinheiroPorPeriodo` | `80000` | Money cap per period |
| `comandoDinheiro` | `money add {uuid} {valor}` | Console command that pays |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Console command that gives a key (Better LootBox) |
| `nomesChaves` | comum, rara, epica, lendaria | Display name of each crate |
| `avisos.anunciarFechamento` | `true` | Announces the podium when each period closes |
| `avisos.lembrarSemana` | `true` | Login reminder (Fridays and Saturdays) |
| `avisos.segundosAposEntrar` | `10` | Delay of the reminder after joining |
| `coroacao.ligada` | `true` | Turns on the weekly coronation and the Kingdom Top tab |
| `coroacao.dia` / `hora` / `minuto` | `SUNDAY` / `20` / `0` | When the coronation happens (the coronation week runs from one coronation to the next) |
| `coroacao.rankings` | online, ativo, missoes, mobs = `true` | Rankings that count (false = not shown and no points) |
| `coroacao.pontos` | `10, 8, 6, 5, 4, 3, 2, 1` | Points per position in each ranking |
| `coroacao.minimoMinutosOnline` | `60` | Minimum online minutes in the week to enter the Kingdom Top |
| `coroacao.premios` | 1st 20000 + 1 legendary; 2nd 10000 + 1 epic; 3rd 5000 + 1 rare | Kingdom Top rewards per position (go through the `tetos`) |
| `coroacao.tetoDinheiro` | `40000` | Maximum money for one coronation |
| `coroacao.tituloParaTodos` | `true` | Big title on every online player's screen at the coronation |
| `coroacao.som` | `SFX_Event_Chapter_1_Complete_Sting` | Coronation sound for everyone (empty = none) |
| `coroacao.particula` | `Effect_Crown_Gold` | Particle around the crowned player, if online (empty = none) |
| `coroacao.pastaMissoes` | empty | ImperiumMissoes player folder (empty = its default folder) |
| `coroacao.mostrar` | `5` | How many show in each ranking on screen |
| `espelho.ligado` | `true` | Copy to the database (only acts with the database on) |
| `espelho.segundos` | `120` | Copy interval |
| `espelho.diasHistorico` | `40` | Days of daily ranking kept in the database |
| `espelho.eventos` | `true` | Champion event (week and month) for the website feed |
| `permitirTestes` | `false` | Enables `simular`, `fechar`, `coroar` and test rewards (keep it `false`) |
| `segundosAmostra` | `15` | Activity sampling interval (5–60) |
| `segundosSalvar` | `60` | Save interval |
| `segundosPorComando` | `10` | Maximum wait for each reward command |

Key rewards use Better LootBox; a reward can also have extra console `comandos` (`{nick}`), for example to give the crowned player a
temporary title through your permissions plugin.

Data: `dados/estado.json`, `dados/mural.json`, `dados/pendentes.json` and `dados/coroacao.json` (with `.bak`; an unreadable file is never
overwritten: with `coroacao.json` unreadable, the coronation stays paused). Texts: `idiomas/pt-BR.lang` and `idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above is editable in game through **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
config class itself, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit. The database
connection (which has a password) is not shown on screen; reward commands can only be changed with `imperiumcore.config.comandos`.

This plugin's permissions show up in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumtempo`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/tempoadm recarregar`: everything works the same.

## Database (optional)
The plugin works in two modes, chosen in `banco.ligado`:
- **No database — `"ligado": false` (factory default):** everything lives in files in the plugin folder. Counting, rankings,
  coronation, screens, rewards, wall, single-use operations and audit all work normally. Nothing tries to connect.
- **With a database — `"ligado": true`:** fill in `host`, `porta`, `base`, `usuario` and `senha` for **your** MariaDB/MySQL (the
  plugin's own connection). On top of everything above, the plugin keeps a **copy** (ranking, periods, champions and wins) for a website
  to show, and a champion event for the feed. The files remain the source of truth; database down = the game goes on and the copy is
  rewritten when it comes back. The tables (`tempo_ranking`, `tempo_periodo`, `tempo_campeao`, `tempo_vitorias`) are not created by the
  plugin: the schema comes in the download package. Without them, the plugin warns once and just doesn't write the copy.

**Upgrading from an older version:** with no `ligado` key in `config.json`, the plugin decides once at startup (on if there was already a
connection, otherwise off) and writes the value to the file. Nothing changes for those already using a database.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.

**Integrates with (optional — works without)**
- **ImperiumEssentials** (1.4.2+) — pays money rewards with operation proof (`money add … op=`); Tempo shows up in the **Realm Menu**
  (My profile › Time played; Staff › Time (admin)) and the screen gets **Back to menu**. Without it, money rewards stay stored, never paid
  twice.
- **ImperiumMissoes** — missions-completed ranking in the coronation (without it, that ranking stays empty).
- **ImperiumReino** — holograms with the time ranking, the Kingdom Top and the last crowned player.
- **Better LootBox** — key rewards (`comandoChave`).
- **LuckPerms** — give `imperiumtempo.fora` to staff and node autocomplete.
- **EssentialsPlus** — coexists (load order only).

**Recommended**
- **ImperiumRankup** (playtime requirement on the ladder) · **ImperiumAventura** and **ImperiumInvasao** (other weekly rankings).

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| EssentialsPlus (economy) or any other mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: money prizes from the podium and the crowning stay saved. Nothing is ever paid twice. | For money rewards, let ImperiumEssentials 1.4.2+ own `/money`; otherwise prefer item or key rewards. |

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.4.3+) and `ImperiumTempo-1.3.0.jar` in `mods/`.
3. (Optional) Install ImperiumEssentials 1.4.2+ and Better LootBox for rewards, and ImperiumMissoes for the missions ranking.
4. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumTempo/`.
5. Give `imperiumtempo.fora` to staff and `imperiumtempo.admin` to administrators.
6. Adjust `fusoHorario`, the coronation time and the rewards to your economy, through the Settings screen (Core 1.4+) or in
   `config.json` + `/tempoadm recarregar`.

Undo: remove the jar. Rankings, wall and stored rewards stay in `dados/`.

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` is complete. Edit the copy in `mods/ImperiumHub_ImperiumTempo/idiomas/` and run `/tempoadm recarregar`. A missing key falls
back to the original file. Screens, replies, podium and coronation announcements follow the recipient's game language (pt → pt-BR, en →
en-US). Other languages without recompiling (ImperiumCore 1.3.1+): `/imperiumcore idioma exportar ImperiumTempo` → copy
`idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` → `/imperiumcore idioma conferir ImperiumTempo <code>` →
restart.

## Audit and logs
Tempo writes to the **ImperiumCore central audit** (append-only journal with a hash chain; view it in `/auditoria`, Realm Menu › Staff):
- `tempo.periodo.fechar` (each closing) and `tempo.meta.podio` (each podium place, with the reward's operation id).
- `tempo.coroacao.fechar` and `tempo.meta.coroacao` (each coronation and each Kingdom Top place); `tempo.coroacao.previa` (staff
  previews).
- `recompensa.tempo.premio` / `recompensa.tempo.parcial` (each payment and outcome), `dinheiro.tempo.premio` (amount and balance before
  and after), `item.tempo.chave`, `comando.tempo.extra`; refusals with the reason.
- `tempo.ajustar` / `tempo.simular` (who, target, period, minutes before and after), `tempo.fora.entrar` / `tempo.fora.sair` and staff
  actions (`admin.tempo.*`).

**Nothing paid twice:** each podium place is a single-use operation with a fixed id (`tempo:<period>:<key>:<position>`; for the
coronation, `tempo:coroacao:<week>:<position>`). For the coronation, the order is: standings snapshot saved → rewards saved → only then
does the week advance. If the server crashes midway, on return only what is saved on disk decides: paid → done; no proof → **pending for
staff** in `/auditoria` › Operations, never repeated or undone on its own. A partly paid reward notifies the player and the refused part
goes to staff.

**Safe mode:** if the audit journal stops writing, no reward is paid and adjustments that add time are refused; the reward stays stored
and is delivered when the journal is back. Counting, rankings and screens keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumTempo/YYYY-MM-DD.jsonl`, with the operation id.

**Honest limits:** second-by-second counting is not audited (only closings and adjustments); delivery of keys and extra commands means
"the command finished without error" (Hytale doesn't return the console's reply).

## FAQ
- **I was online for an hour and little counted.** The regular ranking only counts active time; idle for more than `afk.minutos`, that
  whole stretch doesn't count. The coronation also has an online-time ranking.
- **I won, but I was offline.** The reward is kept and delivered when you join.
- **How does the Kingdom Top work?** Each weekly ranking gives points per position (`coroacao.pontos`); the sum decides. Tie: whoever has
  more 1st places, then more online minutes. You need at least `minimoMinutosOnline` in the week.
- **The missions ranking is empty.** It depends on ImperiumMissoes; without it, turn off `coroacao.rankings.missoes`.
- **I want to see who would be crowned ahead of time.** On a test server, turn on `permitirTestes` and use `/tempoadm coroar`: it is only
  a preview, nothing is saved or paid.
- **Why isn't last month's champion in 1st?** With `semRepetir.mes: true`, they can't take 1st place the following month.
- **When does the week roll over?** The weekly ranking rolls over at midnight from Friday to Saturday (`inicioSemana`); the coronation
  week runs from one coronation to the next. All in the configured `fusoHorario`.
- **Does staff appear in the ranking?** No, if they have `imperiumtempo.fora`.
- **Does it work without a database?** Yes. The database is only a copy for a website.

## Version history
- **1.3.1** (2026-12-23) — amounts in the server currency (symbol from ImperiumCore 1.4.4+; with an older Core, "$"); website line in `/tempoadm status` in the language of whoever asks.
- **1.3.0** (23/12/2026) — Weekly coronation / Kingdom Top: online, active, missions and creatures rankings, points per position,
  ceremony (announcement, title and sound for everyone) and rewards as single-use operations with the standings saved first; Kingdom Top
  tab and `/tempo reino`.
- **1.2.3** — truly optional database (`banco.ligado`, default `false`; old configs migrate on their own); requires ImperiumCore 1.4.3+.
- **1.2.1** — `config.json` editable through the ImperiumCore 1.4+ Settings screen.
- **1.2.0** — ImperiumCore central audit, reward as a single-use operation (never twice), safe mode, per-player language and complete
  en-US.
- **1.1.0** — standard-template screens, admin panel on screen, Realm Menu entry, nick suggestions.
- **1.0.1** — fix for the `/tempo top` text keys.
- **1.0.0** — first version: active playtime ranking, rewards, wall and optional database copy.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.en.md) | Daily reward, quests and season pass. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.en.md) | Ranks and prestiges with configurable requirements. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.en.md) | Live-data holograms and server guide. |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.en.md) | Rewards for server list votes. |
