<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumInvasao — scheduled co-op boss with hordes, a fair scoreboard and rewards

> Version 1.2.2 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
The Realm Invasion is a co-op boss event that runs by itself at scheduled times (default: Friday and Saturday at 21:00). The server warns in advance in chat and with an on-screen title, opens a portal at spawn and players go to the arena with `/invasao ir`.

First come the **hordes** (3 waves that grow with the number of players, with elites in the last one). Then the **boss** spawns, with its own health in **3 bars** (Carapace, Fury, Heart), armor, a shield when a bar breaks, regeneration if nobody fights and abilities that get stronger each phase. If time runs out, the boss **flees** and the reward is halved.

The **contribution scoreboard** adds boss damage, horde damage, kills, elites, the final blow and active presence in the arena. Damage dealt while flying, in creative, AFK, far away or standing on a pillar **doesn't count**, and the player is told when a hit doesn't count.

**Rewards** have caps per player and per invasion: money, crate keys, a participation reward, top 3, a relic and a temporary title for the winning MVP, and a permanent veteran title. Offline players receive on join, never paid twice.

## Features
- Weekly schedule by day and time, with time zone; doesn't repeat after a restart; postponed if too few players are online.
- Warnings at 30/10/5/1 min with an on-screen title and countdown.
- Particle portal at spawn and in the arena; the arena is loaded and pinned in memory before any creature spawns.
- Hordes with a cap of living creatures (never above `maximoVivas`).
- Boss rotation, health scaled per player, per-hit cap, armor per bar, shield, regeneration and leash.
- Abilities: Roar (slow), Seismic Strike (area damage), Reinforcements and Fury.
- Damage anti-abuse: AFK, flying, creative, distance, height above the boss and non-player damage.
- **Never paid twice:** each reward is an ImperiumCore single operation, with safe recovery after a crash.
- Heroes and history of the latest invasions.
- Optional integrations: missions, Discord and a MariaDB/MySQL copy.

## Screens
Every screen follows the standard Imperium screen template: path at the top, **Back**, **Home**, tabs, dangerous actions with **Confirm/Cancel** and, with ImperiumEssentials, **Back to menu**. The screen calls the same service as the command — it never grants more than the command.

- `/invasao` — **Realm Invasion**: Now tab (next invasion and schedule, or the current phase with a **Go to the arena** button), Scoreboard (your line highlighted), Heroes, History and Rules.
- `/invasaoadm` — **staff panel**: status, **Start now**, **Stop** and **Skip phase** (with confirmation), reload, **Stored rewards** tab (Pay with confirmation) and an **Arena diagnostics** button.
- Kept in chat: `arena`, `pagar <nick>` and `testar …` (lab). Long lists are paged; nick suggestions in arguments.
- **With ImperiumEssentials:** Realm Menu (`/painel`) › **Adventure and events › Invasion** (with a notice badge) and **Staff › Invasion (staff)**.

## Commands
### Players (free)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /invasao | `/invasao` | Opens the invasion screen (now/next, scoreboard, heroes, Go button) | none | Screen |
| /invasao info | `/invasao info` | Status in chat | none | Chat |
| /invasao proxima | `/invasao proxima` | When the next invasion is | none | Chat |
| /invasao placar | `/invasao placar` | Invasion scoreboard | none | Chat |
| /invasao regras | `/invasao regras` | Scoreboard and reward rules | none | Chat |
| /invasao herois | `/invasao herois` | Heroes (who won the most) | none | Chat |
| /invasao historico | `/invasao historico` | Latest invasions | none | Chat |
| /invasao ir | `/invasao ir` | Teleports to the arena while the portal is open | none | Chat |

### Administration (`imperiuminvasao.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| invasaoadm | `/invasaoadm` | Opens the staff panel | imperiuminvasao.admin | Screen |
| status | `/invasaoadm status` | Summary (schedule, arena, valid NPC roles) | imperiuminvasao.admin | Chat |
| recarregar | `/invasaoadm recarregar` | Reloads config and languages | imperiuminvasao.admin | Chat |
| iniciar | `/invasaoadm iniciar` | Starts an invasion now | imperiuminvasao.admin | Chat |
| parar | `/invasaoadm parar` | Ends the running invasion | imperiuminvasao.admin | Chat |
| pular | `/invasaoadm pular` | Skips to the next stage | imperiuminvasao.admin | Chat |
| arena | `/invasaoadm arena` | Sets the arena where you stand | imperiuminvasao.admin | Chat |
| diagnostico | `/invasaoadm diagnostico` | Tests whether creatures can spawn in the arena | imperiuminvasao.admin | Chat |
| pagar | `/invasaoadm pagar <nick>` | Delivers the player's stored rewards | imperiuminvasao.admin | Chat |
| testar | `/invasaoadm testar <golpe\|abate\|elite\|entrar\|fuga> …` | Simulates a hit, kill, elite, presence or flight (only with `permitirTestes`) | imperiuminvasao.admin | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiuminvasao.admin` | Administrators | `/invasaoadm` and all its subcommands |
| `imperiuminvasao.fora` | Staff, camera accounts | Excluded from the scoreboard and rewards (node configurable in `permissaoFora`) |

## Configuration
File: `mods/ImperiumHub_ImperiumInvasao/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&4Invasão&8] &r` | Message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Schedule time zone — **set your server's time zone** |
| `banco` | empty | Optional MariaDB/MySQL connection — see "Database" |
| `usarBancoDaPonte` | `true` | With `banco` empty, uses the connection from ImperiumPonte's config, if it exists |
| `permissaoFora` | `imperiuminvasao.fora` | Who is excluded from the scoreboard |
| `mostrar` | `10` | Scoreboard lines (3–50) |
| `permitirTestes` | `false` | Enables `/invasaoadm testar` (lab only) |
| `calendario.ligado` | `true` | Turns the schedule on |
| `calendario.horarios` | `FRIDAY 21:00`, `SATURDAY 21:00` | List of `dia` (English day) and `hora` |
| `calendario.avisosMinutos` | `[30, 10, 5, 1]` | Warning minutes |
| `calendario.minimoOnline` | `1` | Minimum online; fewer postpones |
| `arena.mundo` | `default` | Arena world |
| `arena.x` / `arena.y` / `arena.z` | `797` / `108` / `478` | Arena center — **adjust to your map** (or use `/invasaoadm arena`) |
| `arena.definida` | `false` | Whether the arena was set in game |
| `arena.raio` / `arena.altura` | `40` / `18` | Arena size |
| `arena.portalNoSpawn` | `true` | Opens a portal at spawn |
| `arena.spawnX` / `arena.spawnY` / `arena.spawnZ` | `757` / `108` / `478` | Spawn portal position — **adjust to your map** |
| `arena.segundosAbertura` | `90` | Time the portal stays open |
| `arena.irLiberado` | `true` | Enables `/invasao ir` |
| `arena.chunksCarregados` | `2` | Radius of map sections kept loaded |
| `arena.particulaPortal` | `Dungeon_Goblin_Void_Cinematic_Portal` | Portal particle |
| `hordas.ondas` / `base` / `porJogador` / `extraPorOnda` / `maximoPorOnda` | `3` / `4` / `2` / `2` / `18` | Wave size |
| `hordas.maximoVivas` | `30` | Cap of living creatures |
| `hordas.segundosOnda` / `segundosEntreOndas` | `120` / `12` | Wave timing |
| `hordas.raioNascer` | `14` | Spawn radius |
| `hordas.criaturas` | 5 NPC roles (`papel`, `peso`) | Horde creatures — from third-party mods (see Compatibility) |
| `hordas.elites` | 2 NPC roles | Last-wave elites |
| `chefe.rodizio` | 4 bosses (`papel`, `nome`, `peso`) | Boss rotation |
| `chefe.vidaBase` / `porJogador` / `tetoGolpe` | `8000` / `0.60` / `150` | Health and per-hit cap |
| `chefe.armadura` / `chefe.barras` | `[0.35, 0.25, 0.15]` / `Couraça, Fúria, Coração` | Armor and name of each bar |
| `chefe.segundosEscudo` / `segundosSemGolpeRegen` / `regenPorSegundo` | `5` / `10` / `0.004` | Shield and regeneration |
| `chefe.minutosLimite` | `20` | Fight time before fleeing |
| `chefe.multiplicadorDano` | `[1.0, 1.2, 1.5]` | Damage per phase |
| `chefe.rugidoSegundos` / `rugidoRaio` / `rugidoEfeito` | `30` / `18` / `Ability_Frost_Slow` | Roar |
| `chefe.golpeSismicoSegundos` / `golpeSismicoRaio` / `golpeSismicoDano` | `22` / `7` / `18` | Seismic Strike |
| `chefe.reforcosSegundos` / `reforcosQuantidade` | `40` / `3` | Reinforcements |
| `chefe.efeitoFuria` | `Ability_Enrage_Buff` | Fury effect |
| `chefe.coleira` | `30` | Max distance from the center |
| `antiAbuso.segundosAfk` / `segundosAmostra` | `60` / `5` | AFK detection |
| `antiAbuso.distanciaMaxima` / `alturaAcimaMaxima` | `40` / `6` | Max distance and height |
| `antiAbuso.bloquearVoo` / `bloquearCriativo` / `soDanoDeJogador` | `true` / `true` / `true` | What doesn't count for damage |
| `pontos.porDanoChefe` / `porDanoHorda` / `porAbateHorda` / `porAbateElite` / `golpeFinal` | `1.0` / `0.5` / `25` / `120` / `300` | Scoring |
| `premios.minimoPontos` / `minimoSegundosAtivo` / `minimoPontosCombate` | `100` / `120` / `40` | Minimum to earn a reward |
| `premios.participacao` | 3000 + 1 common key | Participation reward (`dinheiro`, `chaves`, `comandos`) |
| `premios.reaisPorPonto` | `2.0` | Money per point |
| `premios.top` | 20000+legendary / 12000+epic / 8000+rare | Top 3 rewards |
| `premios.fatorFuga` | `0.5` | Reward multiplier when the boss flees |
| `premios.tetoDinheiroPorJogador` / `tetoChavesPorJogador` / `tetoDinheiroPorInvasao` | `40000` / `4` / `250000` | Caps |
| `premios.reliquiaComandos` / `reliquiaNome` | `give {nick} Endgame_Void_Dragon_Heart --quantity=1` / `Coração do Dragão do Vazio` | MVP relic (Endgame&QoL item) |
| `premios.tituloMvpGrupo` / `tituloMvpNome` / `tituloMvpDias` | `titulo_defensor_reino` / `Defensor do Reino` / `7` | Temporary MVP title (LuckPerms group) |
| `premios.tituloVeteranoGrupo` / `tituloVeteranoNome` / `tituloVeteranoVitorias` | `titulo_veterano_invasoes` / `Veterano das Invasões` / `10` | Permanent title |
| `premios.comandoTituloTemporario` / `comandoTitulo` | `lp user {nick} parent addtemp {grupo} {dias}d` / `lp user {nick} parent add {grupo}` | Title commands |
| `premios.comandoDinheiro` / `comandoChave` | `money add {nick} {valor}` / `lootbox givekey {nick} {caixa} {qtd}` | Money and key commands |
| `premios.nomesChaves` | rarity → crate name | Crate names |
| `premios.segundosAposEntrar` / `segundosPorComando` | `10` / `10` | Delivery for offline players |
| `integracoes.missoes` / `idMissao` | `true` / `invasao_reino` | Mission progress on victory (ImperiumMissoes) |
| `integracoes.discord` / `canalDiscord` | `true` / `conquistas` | Discord notices (ImperiumDiscord) |
| `integracoes.site` / `segundosSite` / `eventos` | `true` / `10` / `true` | Database copy and events (only act with a connection) |

**Before opening your server, change these defaults (they came from the author's server):**
- `arena.x/y/z` and `arena.spawnX/Y/Z` — coordinates of the author's map. Use `/invasaoadm arena` on flat open ground and adjust the spawn portal.
- `hordas.criaturas`, `hordas.elites` and `chefe.rodizio` — NPC roles from third-party mods. A role missing on your server is ignored; if no boss exists, the invasion doesn't start and `/invasaoadm status` tells you.
- Reward values and the `comum/rara/epica/lendaria` crates — tune them to your economy.
- Texts: the Discord message (`discord.aviso`) names the author's server, and schedule texts say "Brasília time". Edit them in `mods/ImperiumHub_ImperiumInvasao/idiomas/pt-BR.lang` and run `/invasaoadm recarregar`.

Data: `mods/ImperiumHub_ImperiumInvasao/dados.json` (heroes, history, stored rewards, schedule). Reload: `/invasaoadm recarregar`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every option in `config.json` can be edited from the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`), checked by the plugin's own config class, with a `.bak` copy, automatic reload and an audit entry. Lists of objects (creatures, bosses, schedule, top rewards) are read-only there; the database connection never shows; reward commands and title groups only change with `imperiumcore.config.comandos`. The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree`, web editor), with autocomplete through `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/invasaoadm recarregar`.

## Database (optional)
- **No database (files only):** everything works — event, scoreboard, rewards, screens, heroes, history and audit. `dados.json` is the source of truth.
- **With a MariaDB/MySQL database:** on top of that, the live state and invasion history (tables `invasao_estado`, `invasao_evento`, `invasao_participante`) and feed events go to the database for a website or panel to show. If the database is down, the game continues and pending data is resent.
- **Factory default in this version:** `banco` empty, `usarBancoDaPonte: true`, `integracoes.site: true`. On a server without ImperiumPonte there is **no database** (files only). **If ImperiumPonte is installed with a filled connection, the Invasion starts using it by itself.** To never use a database: `integracoes.site: false` (or `usarBancoDaPonte: false` with `banco` empty).
- The tables must be created first with the author's `invasao.sql` script; without them the plugin warns once and just skips the copy.

## Without a database / with a database (`banco.ligado`)
> (Applies from the upcoming version listed first in the Version history.)
- **No database — `"banco": { "ligado": false }` (factory default):** everything works with the plugin folder files only: data, screens, rankings, single operations and audit (ImperiumCore local journal). Nothing tries to connect.
- **With a database — `"ligado": true`:** the live state and the invasion history also go to a MariaDB/MySQL database (for a website or panel). Use this plugin's own `banco` connection or leave it empty with `usarBancoDaPonte = true` to use ImperiumPonte's (if that one says `ligado: false`, it is not used). The file stays the source of truth; database down = the game goes on and pending writes are resent.
- **Upgrading from an older version:** without the key in `config.json`, the plugin decides once at startup — on if there was already a connection (here or in Ponte), off otherwise — and writes the value to the file. Nothing changes for existing users.
- The key lives only in the file (the panel's Settings screen hides the whole connection, which has a password).

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the Settings screen).
- **Mods that provide the creatures and bosses.** Defaults use roles from **Endgame&QoL** (`Endgame_*`) and other creature mods (`BME_Elite_Skeleton`, `ArcanePower_Skeleton_Fire_Wraith`, `Cult_Knight`, `Azaroth`, `Construct_Ancient_Dark_Titan`). Without them, replace them with NPC roles your server has (base-game ones included).

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — pays money rewards with operation proof (`money add … op=`); with it, the Invasion shows up in the Realm Menu (Adventure and events, with a notice badge; panel under Staff) and screens get **Back to menu**. Without it, `/money` doesn't run and the money stays with staff — never paid twice.
- **LuckPerms** — MVP and veteran titles through `lp` commands.
- **Better LootBox** — keys as rewards.
- **ImperiumMissoes** — counts participation in missions.
- **ImperiumDiscord** — invasion notices on Discord.
- **ImperiumPonte** — reuses its database connection (heroes and history on a website).
- **EssentialsPlus** — coexists (load-order dependency only).

**Recommended**
- An area protection plugin for the arena (without blocking creatures or damage) and ImperiumClas (invasion points in clan prestige).

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.3.3+) and `ImperiumInvasao-1.2.2.jar` in `mods/` (plus the mods that provide the creatures).
3. Start the server.
4. In game, on flat open ground, run `/invasaoadm arena`; protect the area without blocking creatures or damage.
5. Run `/invasaoadm diagnostico` (it must say the creature spawned) and adjust schedule, creatures, bosses and reward commands in `config.json`.
6. Give `imperiuminvasao.admin` to administrators and run `/invasaoadm recarregar`.
7. **Do a rehearsal with players** (`/invasaoadm iniciar`) before announcing it: the author's automated tests ran from the console, and the server only creates creatures with players nearby.

## How to translate
Texts live in `.lang` files (`key = text`, with `&` codes and `{{name}}` placeholders — keep the placeholders), copied to `mods/ImperiumHub_ImperiumInvasao/idiomas/` on first start. `pt-BR` is the default. **The `en-US` of this version is partial** (96 of 185 texts; the rest shows in Portuguese, such as the staff panel and some notices) — translate the missing keys in `en-US.lang` and run `/invasaoadm recarregar`. On screens and announcements, text follows the viewer's game language (pt → pt-BR, en → en-US and community languages through ImperiumCore's central scheme). Staff chat replies are in Portuguese.

## Audit and logs
The invasion writes to the **ImperiumCore central audit** (append-only journal with a hash chain; view with `/auditoria`, Realm Menu › Staff):
- **Event:** `invasao.iniciar`, `invasao.arena.carregar`, `invasao.onda`, `invasao.onda.fim`, `invasao.chefe.nascer`, `invasao.chefe.barra`, `invasao.chefe.golpe-final`, `invasao.chefe.sismo`, `invasao.chefe.reforcos`, `invasao.terminar`, `invasao.fim` (result, players, money paid, MVP, outcome of each reward) and `invasao.cancelar`.
- **Teleports with origin and destination:** `teleporte.invasao.ir` and `teleporte.invasao.chefe` (leash).
- **Rewards:** `premio.invasao.participacao`, `premio.invasao.ranking`, `premio.invasao.chefe` and `premio.invasao.veterano`; `missao.invasao.progresso`.
- **Staff:** `admin.invasao.*` (panel, start, stop, skip, reload, arena with before/after position, diagnostics, pay, test).

**Never paid twice.** Each reward is a single operation with a deterministic id (`invasao:<no.>:<uuid>:<type>`), saved to `dados.json` before any delivery. Double clicks, two admins or a restart → "already recorded". Partial payment, a command with no answer or an error → **pending for staff** in `/auditoria` › Operations. After a crash, only what is on disk decides (never the clock); an unreadable `dados.json` → locked mode (numbering never restarts).

**Economy checked.** The money credit only runs with ImperiumEssentials 1.4.2+, with an `op=` derived from the operation; an unclear answer stays pending for staff. Keys and titles are never repeated automatically.

**Safe mode.** If the audit journal stops writing, no reward is delivered (it stays stored) and `pagar`/`testar` are refused; the invasion, queries and screens keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumInvasao/YYYY-MM-DD.jsonl`, with the operation id.

**What is not logged:** each hit and each point (the final scoreboard goes into `invasao.fim`); wallet balance before/after; each creature's position; the relic created by `give` carries no origin mark.

## FAQ
- **Does someone standing still in the arena get a reward?** No. Besides 100 points and 120 s active, they need at least 40 combat points.
- **Why didn't my hit count?** You were flying, in creative, AFK, far from the target or on a pillar. The game tells you (at most every 15 s).
- **What about killing creatures while flying?** In this version horde **kills** count points even while flying or on a pillar; only **damage** is filtered. The minimum combat points limit the abuse.
- **What if I'm offline at payout?** The reward is stored and delivered when you join.
- **Can I change the day and time?** Yes, in `calendario.horarios` (English days: `FRIDAY`, `SATURDAY`…) and `fusoHorario`.
- **The invasion didn't start.** Check `/invasaoadm status`: too few players online (`minimoOnline`) postpones; no valid boss in `chefe.rodizio` prevents the start.
- **Can another mod kill the boss?** No. Only the "Realm health", with the event rules, brings the boss down.

## Version history
- **1.2.4** (23/12/2026) — truly OPTIONAL database, centralized in ImperiumCore 1.4.3 (requires Core 1.4.3+): `banco.ligado` key (factory default `false`; an old config migrates by itself keeping what it used) and nothing from the original server in texts/defaults. Full English texts (89 strings were missing).
- **1.2.2** (2026-12-23) — `config.json` editable from the ImperiumCore 1.4+ Settings screen; three-state economy answer (only an explicit refusal undoes).
- **1.2.1** (2026-12-23) — security review: unreadable `dados.json` = locked mode, economy checked, unclear answers pending for staff, current name in commands.
- **1.2.0** (2026-12-23) — ImperiumCore central audit, rewards as single operations, safe mode, per-player language.
- **1.1.0** (2026-12-22/23) — player screens and staff panel, Realm Menu entry, argument suggestions.
- **1.0.2** (2026-12-22) — optional database copy and security review.
- **1.0.1** (2026-12-22) — resource pack (texts and screens) bundled in the jar.
- **1.0.0** (2026-12-22) — first version.

## License
All rights reserved. Free to use on any server (including monetized servers); reselling, re-uploading or redistributing the plugin, modified or not, is not allowed. See LICENSE in LICENCA.md.
