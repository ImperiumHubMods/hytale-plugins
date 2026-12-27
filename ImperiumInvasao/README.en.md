![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumInvasao-1.3.1)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiuminvasao)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumInvasao — scheduled co-op boss event with a war mood, hordes, a fair scoreboard and rewards

> Version 1.3.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
The Realm Invasion is a co-op boss event that runs on its own at scheduled times (default: Friday and Saturday at 21:00). The server
warns ahead of time in chat and with an on-screen title; in the last 10 minutes the **war mood** kicks in: the title becomes "THE HORDE
APPROACHES" and a war horn plays for everyone. At the set time, a portal opens at spawn and players go to the arena with `/invasao ir`.

First come the **hordes** (3 waves that grow with the number of players, with elites in the last one). Then the **boss** spawns, with
its own health in **3 bars** (Armor, Fury, Heart), armor, a shield when a bar falls, regeneration if nobody fights and abilities that
get stronger each phase. If time runs out, the boss **flees** and the reward is halved.

The **contribution scoreboard** adds up boss damage, horde damage, kills, elites, the final blow and active presence in the arena.
Damage dealt while flying, in creative, AFK, far away or on top of a pillar **doesn't count**, and the player is told when a hit
doesn't count.

**Rewards** have per-player and per-invasion caps: money, crate keys, a participation reward, top 3, a relic and a temporary title for
the MVP of a victory, and a permanent veteran title. Offline players receive them on join, never paid twice.

## Features
- Schedule by weekday and time, with time zone; doesn't repeat after a restart; postpones if too few players are online.
- Warnings at 30/10/5/1 min with an on-screen title and countdown; **war mood** in the last minutes' warnings ("THE HORDE APPROACHES"
  title and horn for everyone), configurable or switchable off.
- Particle portal at spawn and in the arena; the arena is loaded and pinned in memory before any creature spawns.
- Hordes with a cap on living creatures (never above `maximoVivas`).
- Boss rotation, health scaled per player, per-hit cap, armor per bar, shield, regeneration and leash.
- Abilities: Roar (slow), Seismic Strike (area damage), Reinforcements and Fury.
- Damage anti-abuse: AFK, flight, creative, distance, height above the boss and non-player damage.
- **Nothing paid twice:** each reward is an ImperiumCore single-use operation, with safe recovery after a crash.
- Heroes and history of the latest invasions.
- Optional integrations: missions, Discord and a MariaDB/MySQL database for a website.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/invasao` — **Realm Invasion**: Now tab (next invasion and schedule, or the current phase with a **Go to the arena** button),
  Scoreboard (your row highlighted), Heroes, History and Rules.
- `/invasaoadm` — **staff panel**: status, **Start now**, **Stop** and **Skip phase** (with confirmation), reload, **Stored rewards** tab
  (Pay with confirmation) and an **Arena diagnosis** button.
- Kept in chat: `arena`, `pagar <nick>` and `testar …`. Long lists are paged; nick suggestions in arguments.

Path in the **Realm Menu** (with ImperiumEssentials): **Adventure and events › Invasion** (with a notice badge) and **Staff › Invasion
(staff)**.

Screens follow the standard Imperium screen template: path at the top, tabs, **Back**, **Home**, **Back to menu** (only with
ImperiumEssentials) and **Close**; dangerous actions ask **Confirm/Cancel**. A screen calls the same service as the command, never
allows more than it, and uses the viewer's game language.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /invasao | `/invasao` | Opens the invasion screen (now/next, scoreboard, heroes, Go button) | free | Screen |
| info | `/invasao info` | Status in chat | free | Chat |
| proxima | `/invasao proxima` | When the next invasion is | free | Chat |
| placar | `/invasao placar` | Invasion scoreboard | free | Chat |
| regras | `/invasao regras` | Scoreboard and reward rules | free | Chat |
| herois | `/invasao herois` | Heroes (who won the most) | free | Chat |
| historico | `/invasao historico` | Latest invasions | free | Chat |
| ir | `/invasao ir` | Teleports to the arena while the portal is open | free | Chat |

### Administration (`imperiuminvasao.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /invasaoadm | `/invasaoadm` | Opens the staff panel | `imperiuminvasao.admin` | Screen |
| status | `/invasaoadm status` | Summary (schedule, arena, valid NPC roles) | `imperiuminvasao.admin` | Chat |
| recarregar | `/invasaoadm recarregar` | Reloads config and languages | `imperiuminvasao.admin` | Chat |
| iniciar | `/invasaoadm iniciar` | Starts an invasion now | `imperiuminvasao.admin` | Chat |
| parar | `/invasaoadm parar` | Ends the running invasion | `imperiuminvasao.admin` | Chat |
| pular | `/invasaoadm pular` | Skips to the next stage | `imperiuminvasao.admin` | Chat |
| arena | `/invasaoadm arena` | Sets the arena where you stand | `imperiuminvasao.admin` | Chat |
| diagnostico | `/invasaoadm diagnostico` | Tests whether creatures can spawn in the arena | `imperiuminvasao.admin` | Chat |
| pagar | `/invasaoadm pagar <nick>` | Delivers the player's stored rewards | `imperiuminvasao.admin` | Chat |
| testar | `/invasaoadm testar <golpe\|abate\|elite\|entrar\|fuga> …` | Simulates a hit, kill, elite, presence or flight (only with `permitirTestes`) | `imperiuminvasao.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiuminvasao.admin` | Administrators | `/invasaoadm` and all its subcommands |
| `imperiuminvasao.fora` | Staff, camera accounts | Excluded from the scoreboard and rewards (node configurable in `permissaoFora`) |

## Configuration
File: `mods/ImperiumHub_ImperiumInvasao/config.json`. Reload: `/invasaoadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&4Invasão&8] &r` | Message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Schedule time zone (set your server's time zone) |
| `banco` | `ligado: false` | Optional MariaDB/MySQL connection (`ligado`, `host`, `porta`, `base`, `usuario`, `senha`) — see "Database" |
| `usarBancoDaPonte` | `true` | Internal use within the ImperiumHub ecosystem; no effect on a regular server (use the `banco` block) |
| `permissaoFora` | `imperiuminvasao.fora` | Who is left out of the scoreboard |
| `mostrar` | `10` | Scoreboard rows (3–50) |
| `permitirTestes` | `false` | Enables `/invasaoadm testar` (testing only; keep it `false`) |
| `calendario.ligado` | `true` | Turns the schedule on |
| `calendario.horarios` | `FRIDAY 21:00`, `SATURDAY 21:00` | List of `dia` (day, in English) and `hora` (time) |
| `calendario.avisosMinutos` | `[30, 10, 5, 1]` | Warning minutes |
| `calendario.minutosClimaGuerra` | `10` | From how many minutes before the warnings switch to the war mood (0 = off, regular title) |
| `calendario.somGuerra` | `SFX_Gobliterator_Arena_Horn` | Sound played to everyone in war-mood warnings (empty = none) |
| `calendario.minimoOnline` | `1` | Minimum online; fewer postpones |
| `arena.mundo` | `default` | Arena world |
| `arena.x` / `arena.y` / `arena.z` | `null` | Arena center — empty = world spawn + 40 blocks on x; mark it with `/invasaoadm arena` |
| `arena.definida` | `false` | Marks whether the arena was set in game |
| `arena.raio` / `arena.altura` | `40` / `18` | Arena size |
| `arena.portalNoSpawn` | `true` | Opens a portal at spawn |
| `arena.spawnX` / `arena.spawnY` / `arena.spawnZ` | `null` | Portal position — empty = world spawn |
| `arena.segundosAbertura` | `90` | How long the portal stays open |
| `arena.irLiberado` | `true` | Enables `/invasao ir` |
| `arena.chunksCarregados` | `2` | Radius of map sections kept loaded |
| `arena.particulaPortal` | `Dungeon_Goblin_Void_Cinematic_Portal` | Portal particle |
| `hordas.ondas` / `base` / `porJogador` / `extraPorOnda` / `maximoPorOnda` | `3` / `4` / `2` / `2` / `18` | Wave size |
| `hordas.maximoVivas` | `30` | Cap on living creatures |
| `hordas.segundosOnda` / `segundosEntreOndas` | `120` / `12` | Wave timing |
| `hordas.raioNascer` | `14` | Spawn radius for creatures |
| `hordas.criaturas` | 5 NPC roles (`papel`, `peso`) | Horde creatures (see Compatibility) |
| `hordas.elites` | 2 NPC roles | Last-wave elites |
| `chefe.rodizio` | 4 bosses (`papel`, `nome`, `peso`) | Boss rotation |
| `chefe.vidaBase` / `porJogador` / `tetoGolpe` | `8000` / `0.60` / `150` | Health and per-hit cap |
| `chefe.armadura` / `chefe.barras` | `[0.35, 0.25, 0.15]` / `Couraça, Fúria, Coração` | Armor and name of each bar |
| `chefe.segundosEscudo` / `segundosSemGolpeRegen` / `regenPorSegundo` | `5` / `10` / `0.004` | Shield and regeneration |
| `chefe.minutosLimite` | `20` | Fight time before the boss flees |
| `chefe.multiplicadorDano` | `[1.0, 1.2, 1.5]` | Damage per phase |
| `chefe.rugidoSegundos` / `rugidoRaio` / `rugidoEfeito` | `30` / `18` / `Ability_Frost_Slow` | Roar |
| `chefe.golpeSismicoSegundos` / `golpeSismicoRaio` / `golpeSismicoDano` | `22` / `7` / `18` | Seismic Strike |
| `chefe.reforcosSegundos` / `reforcosQuantidade` | `40` / `3` | Reinforcements |
| `chefe.efeitoFuria` | `Ability_Enrage_Buff` | Fury effect |
| `chefe.coleira` | `30` | Maximum distance from the center |
| `antiAbuso.segundosAfk` / `segundosAmostra` | `60` / `5` | AFK detection |
| `antiAbuso.distanciaMaxima` / `alturaAcimaMaxima` | `40` / `6` | Maximum distance and height |
| `antiAbuso.bloquearVoo` / `bloquearCriativo` / `soDanoDeJogador` | `true` / `true` / `true` | What doesn't count as damage |
| `pontos.porDanoChefe` / `porDanoHorda` / `porAbateHorda` / `porAbateElite` / `golpeFinal` | `1.0` / `0.5` / `25` / `120` / `300` | Scoring |
| `premios.minimoPontos` / `minimoSegundosAtivo` / `minimoPontosCombate` | `100` / `120` / `40` | Minimum to earn a reward |
| `premios.participacao` | 3000 + 1 common key | Participation reward (`dinheiro`, `chaves`, `comandos`) |
| `premios.reaisPorPonto` | `2.0` | Money per point |
| `premios.top` | 20000+legendary / 12000+epic / 8000+rare | Top 3 rewards |
| `premios.fatorFuga` | `0.5` | Reward multiplier if the boss flees |
| `premios.tetoDinheiroPorJogador` / `tetoChavesPorJogador` / `tetoDinheiroPorInvasao` | `40000` / `4` / `250000` | Caps |
| `premios.reliquiaComandos` / `reliquiaNome` | `give {nick} Endgame_Void_Dragon_Heart --quantity=1` / `Coração do Dragão do Vazio` | MVP relic (Endgame&QoL item) |
| `premios.tituloMvpGrupo` / `tituloMvpNome` / `tituloMvpDias` | `titulo_defensor_reino` / `Defensor do Reino` / `7` | MVP temporary title (LuckPerms group) |
| `premios.tituloVeteranoGrupo` / `tituloVeteranoNome` / `tituloVeteranoVitorias` | `titulo_veterano_invasoes` / `Veterano das Invasões` / `10` | Permanent title |
| `premios.comandoTituloTemporario` / `comandoTitulo` | `lp user {nick} parent addtemp {grupo} {dias}d` / `lp user {nick} parent add {grupo}` | Title commands |
| `premios.comandoDinheiro` / `comandoChave` | `money add {nick} {valor}` / `lootbox givekey {nick} {caixa} {qtd}` | Money and key commands |
| `premios.nomesChaves` | rarity → crate name | Crate names |
| `premios.segundosAposEntrar` / `segundosPorComando` | `10` / `10` | Delivery for offline players |
| `integracoes.missoes` / `idMissao` | `true` / `invasao_reino` | Mission progress on victory (ImperiumMissoes) |
| `integracoes.discord` / `canalDiscord` | `true` / `conquistas` | Discord notices (ImperiumDiscord) |
| `integracoes.site` / `segundosSite` / `eventos` | `true` / `10` / `true` | Copy and events in the database (only act with the database on) |

**Before opening the server, adjust to your world:**
- `arena.x/y/z` and `arena.spawnX/Y/Z` start empty (world spawn). Use `/invasaoadm arena` in a flat, open place and, if you want, set the
  portal position.
- `hordas.criaturas`, `hordas.elites` and `chefe.rodizio` are NPC roles from third-party mods. A role that doesn't exist on the server is
  ignored; if no boss exists, the invasion won't start and `/invasaoadm status` warns you.
- Reward values and the `comum/rara/epica/lendaria` crates: adjust to your economy.

Data: `mods/ImperiumHub_ImperiumInvasao/dados.json` (heroes, history, stored rewards, schedule). Texts: `idiomas/pt-BR.lang` and
`idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above is editable in game through **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
config class itself, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit. Object lists
(creatures, bosses, schedule, top rewards) are edited in the file; the database connection isn't shown; reward commands and title groups
can only be changed with `imperiumcore.config.comandos`.

This plugin's permissions show up in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiuminvasao`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/invasaoadm recarregar`: everything works the same.

## Database (optional)
The plugin works in two modes, chosen in `banco.ligado`:
- **No database — `"ligado": false` (factory default):** everything lives in files in the plugin folder. Event, scoreboard, rewards,
  screens, heroes, history, single-use operations and audit all work normally. Nothing tries to connect.
- **With a database — `"ligado": true`:** fill in `host`, `porta`, `base`, `usuario` and `senha` for **your** MariaDB/MySQL (the plugin's
  own connection). On top of everything above, the live state and invasion history (tables `invasao_estado`, `invasao_evento`,
  `invasao_participante`) and feed events go to the database, for a website or panel to show (`integracoes.site`). `dados.json` remains
  the source of truth; database down = the game goes on and the backlog is resent. The tables are not created by the plugin: the schema
  comes in the download package. Without them, the plugin warns once and just doesn't write the copy.

**Upgrading from an older version:** with no `ligado` key in `config.json`, the plugin decides once at startup (on if there was already a
connection, otherwise off) and writes the value to the file. Nothing changes for those already using a database.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.
- **Mods that provide the creatures and bosses.** The defaults use roles from **Endgame&QoL** (`Endgame_*`) and other creature mods
  (`BME_Elite_Skeleton`, `ArcanePower_Skeleton_Fire_Wraith`, `Cult_Knight`, `Azaroth`, `Construct_Ancient_Dark_Titan`). Without them,
  switch to NPC roles your server has (including base-game ones).

**Integrates with (optional — works without)**
- **ImperiumEssentials** (1.4.2+) — pays money rewards with operation proof (`money add … op=`); the Invasion shows up in the **Realm
  Menu** (Adventure and events, with a notice badge; panel under Staff) and screens get **Back to menu**. Without it, the money stays
  with staff, never paid twice.
- **LuckPerms** — MVP and veteran titles through the `lp` commands and node autocomplete.
- **Better LootBox** — keys as rewards.
- **ImperiumMissoes** — counts participation toward missions.
- **ImperiumDiscord** — invasion notices on Discord.
- **EssentialsPlus** — coexists (load order only).

**Recommended**
- An area-protection plugin for the arena (without blocking creatures or damage) · **ImperiumClas** (invasion points in clan prestige)
  · **ImperiumTempo** and **ImperiumAventura** (other weekly rankings).

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| MajorDungeons | Conflict | The default boss `Azaroth` is a MajorDungeons creature, and that mod treats it as its own boss inside the Invasion arena too: a second health bar (its own, always full, because the boss's real health never drops) shows next to ours, and its arena logic may add health packs and a guard shield. If Azaroth really dies (for example by `/kill`), MajorDungeons gives its reward to every attacker, outside the Invasion's cap. On a normal ending the Invasion removes the boss, so that extra reward does not fire. | Remove `Azaroth` from `chefe.rodizio` in `config.json` and use bosses from another mod (the `Endgame_*` ones, for example) or `Construct_Ancient_Dark_Titan`, which is not a MajorDungeons boss. |
| EssentialsPlus (economy) or another mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: the money reward stays with the staff. Nothing is ever paid twice. | Use ImperiumEssentials 1.4.2+ as the owner of `/money`, or point `premios.comandoDinheiro` to your economy's command under another name (runs once, never repeated). |

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.4.3+) and `ImperiumInvasao-1.3.0.jar` in `mods/` (plus the mods that provide the creatures).
3. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumInvasao/`.
4. In game, in a flat, open place, use `/invasaoadm arena`; protect the area without blocking creatures or damage.
5. Run `/invasaoadm diagnostico` (it must say the creature spawned) and adjust schedule, creatures, bosses and rewards through the
   Settings screen (Core 1.4+) or in `config.json` + `/invasaoadm recarregar`.
6. Give `imperiuminvasao.admin` to administrators and `imperiuminvasao.fora` to accounts that shouldn't score.
7. Do a rehearsal with players (`/invasaoadm iniciar`) before announcing: the server only creates the creatures with players nearby.

Undo: remove the jar. Heroes, history and stored rewards stay in `dados.json`.

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` is complete. On first start the plugin copies both to `mods/ImperiumHub_ImperiumInvasao/idiomas/`; edit the copy and run
`/invasaoadm recarregar`. A missing key falls back to the original file. Screens, warnings (including "THE HORDE APPROACHES") and
announcements follow the recipient's game language (pt → pt-BR, en → en-US). Other languages without recompiling (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumInvasao` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` →
`/imperiumcore idioma conferir ImperiumInvasao <code>` → restart. Boss, bar and title names live in `config.json`.

## Audit and logs
The invasion writes to the **ImperiumCore central audit** (append-only journal with a hash chain; view it in `/auditoria`, Realm Menu ›
Staff):
- **Event:** `invasao.iniciar`, `invasao.arena.carregar`, `invasao.onda`, `invasao.onda.fim`, `invasao.chefe.nascer`,
  `invasao.chefe.barra`, `invasao.chefe.golpe-final`, `invasao.chefe.sismo`, `invasao.chefe.reforcos`, `invasao.terminar`,
  `invasao.fim` (result, players, money distributed, MVP, outcome of each reward) and `invasao.cancelar`.
- **Teleports with origin and destination:** `teleporte.invasao.ir` and `teleporte.invasao.chefe` (leash).
- **Rewards:** `premio.invasao.participacao`, `premio.invasao.ranking`, `premio.invasao.chefe` and `premio.invasao.veterano`;
  `missao.invasao.progresso`.
- **Staff:** `admin.invasao.*` (panel, start, stop, skip, reload, arena with position before/after, diagnosis, pay, test).

**Nothing paid twice:** each reward is a single-use operation with a fixed id (`invasao:<no.>:<uuid>:<type>`), saved to `dados.json`
before any delivery. Double click, two admins or a restart → "already recorded". Partial payment, a command with no answer or an error →
**pending for staff** in `/auditoria` › Operations. After a crash, only what is on disk decides (never the clock); unreadable
`dados.json` → locked mode (numbering never restarts). With ImperiumEssentials 1.4.2+, the money credit carries an `op=` derived from
the operation; an uncertain answer stays pending for staff. Keys and titles are never repeated on their own.

**Safe mode:** if the audit journal stops writing, no reward is delivered (it stays stored) and `pagar`/`testar` are refused; the
invasion, lookups and screens keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumInvasao/YYYY-MM-DD.jsonl`, with the operation id.

**Honest limits:** individual hits and points don't go to the audit (the final scoreboard goes in `invasao.fim`); a relic created by
`give` carries no origin mark.

## FAQ
- **Does standing still in the arena earn a reward?** No. Besides 100 points and 120 s active, you need at least 40 combat points.
- **Why didn't my hit count?** You were flying, in creative, AFK, far from the target or on top of a pillar. The game tells you (at most
  every 15 s).
- **What about killing creatures while flying?** Horde **kills** score even while flying or on a pillar; only **damage** is filtered. The
  combat-points minimum limits abuse.
- **What if I'm offline when rewards are paid?** The reward is stored and delivered on join.
- **Can I change the day and time?** Yes, in `calendario.horarios` (days in English: `FRIDAY`, `SATURDAY`…) and `fusoHorario`.
- **I don't want the horn.** Leave `calendario.somGuerra` empty, or set `calendario.minutosClimaGuerra: 0` to go back to the regular
  warning.
- **The invasion didn't start.** Check `/invasaoadm status`: too few players online (`minimoOnline`) postpones; no valid boss in
  `chefe.rodizio` prevents the start.
- **Can another mod take down the boss?** No. Only the "Realm health", under the event rules, takes down the boss.

## Version history
- **1.3.1** (2026-12-23) — server currency through ImperiumCore 1.4.4 (no fixed "R$"); arena and portal empty by default (world spawn; with no readable spawn the invasion does not start); `/invasaoadm` replies (status, reload, start, stop, skip, arena, diagnostics, test) in the reader's language.
- **1.3.0** (23/12/2026) — war mood: "THE HORDE APPROACHES" title and a war horn for everyone in the last 10 minutes' warnings
  (`calendario.minutosClimaGuerra`, `calendario.somGuerra`).
- **1.2.4** — truly optional database (`banco.ligado`, default `false`; old configs migrate on their own); requires ImperiumCore 1.4.3+;
  complete English texts.
- **1.2.2** — `config.json` editable through the ImperiumCore 1.4+ Settings screen; three-state economy answer (only an explicit refusal
  undoes).
- **1.2.1** — security review: unreadable `dados.json` = locked mode, verified economy, uncertain answers pending for staff, current name
  in commands.
- **1.2.0** — ImperiumCore central audit, reward as a single-use operation, safe mode, per-player language.
- **1.1.0** — player screens and staff panel, Realm Menu entry, argument suggestions.
- **1.0.2** — optional database copy and security review.
- **1.0.1** — resource pack (texts and screens) bundled in the jar.
- **1.0.0** — first version.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumCompeticao/icone.png" alt="" width="32"> | [ImperiumCompeticao](../ImperiumCompeticao/README.en.md) | 1v1 PvP colosseum, seasons and events. |
| <img src="../ImperiumGuarda/icone.png" alt="" width="32"> | [ImperiumGuarda](../ImperiumGuarda/README.en.md) | Escalating punishments, no-fly zones and combat tag. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.en.md) | Daily reward, quests and season pass. |
| <img src="../ImperiumTesouros/icone.png" alt="" width="32"> | [ImperiumTesouros](../ImperiumTesouros/README.en.md) | Extra treasure in world chests. |
