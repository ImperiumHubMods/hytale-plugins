![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumAventura-1.2.5)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumaventura)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumAventura — Endless Dungeon and Elite Hunt with weekly rankings

> Version 1.2.5 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
ImperiumAventura adds two adventure modes with weekly rankings.

The **Realm Dungeon** is open 24 h: the player enters an arena just for that run (a game instance) and faces **endless floors**, each
harder than the last, with a **guardian every 5 floors**. Up to 3 friends can join. **Nobody loses items**: the hit that would kill
the player is cancelled, they are healed and leave the dungeon with what they already earned. The weekly ranking rewards whoever gets
the furthest (tie = shortest time).

The **Elite Hunt** builds on the ★ and ★★ elites that RPGLeveling already rolls: the further from spawn, the stronger they get and the
better the loot. They get a colored name and give money, keys, extra XP and, rarely, a relic, all with daily caps so it never becomes a
money faucet. Hunters also have a weekly ranking.

## Features
- Runs in their own instance (configurable map list; the first one that exists is used), up to 4 players per run and 4 runs at once.
- Difficulty grows per floor and per player, with caps; creature tiers that change with floors; named guardians.
- Death cancelled: the player is healed and leaves; the last cleared floor counts. Healing between floors.
- Per-floor reward with per-run and per-day caps; keys at milestones; rare weekly relic; RPGLeveling XP.
- Weekly ranking (Monday 00:00) with top 3 rewards and a temporary title.
- Elite Hunt: bonus by distance from spawn, colored elite names, first-hit notice, loot with caps (money and keys per day, relic per
  week).
- ★★ elite and relic announcements (chat and Discord, with a cooldown).
- Rewards for offline players are kept and delivered on their next login.
- **Nothing paid twice:** each part of each reward is an ImperiumCore single-use operation, with safe recovery after a crash.
- Performance limits: living creatures per run and server-wide, natural spawns off in the instance.
- Missions integration (ImperiumMissoes) and an optional MariaDB/MySQL database for a website.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/masmorra` — **group room**: outside a run, pending invite with **Accept**, **Enter the dungeon** and your record; inside, members
  (in/arriving/fell/left), **Invite** picking from who is online, **Start now** (leader, while waiting) and **Leave** (with
  confirmation). Ranking (your row in green), Champions, History and Rules tabs. The leader starts (or the wait ends on its own).
- `/elites` — **Elite Hunt**: your numbers this week, Hunters ranking, Champions and Rules.
- `/aventuraadm` — **staff panel**: Status (status, check, reload), Runs in progress with **Cancel** (confirmation; cleared floors are
  paid) and **Stored rewards** (Pay with confirmation).
- Kept in chat: `/aventuraadm pagar <nick>` and `testar …`. Long lists are paged; nick suggestions in arguments.

Path in the **Realm Menu** (with ImperiumEssentials): **Adventure and events › Dungeons** and **Adventure and events › Elite Hunt** (with a
notice badge); **Staff › Dungeon (staff)**.

Screens follow the standard Imperium screen template: path at the top, tabs, **Back**, **Home**, **Back to menu** (only with
ImperiumEssentials) and **Close**; dangerous actions ask **Confirm/Cancel**. A screen calls the same service as the command, never
allows more than it, and uses the viewer's game language.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /masmorra | `/masmorra` | Opens the group room (enter, invite, accept, start, ranking) | free | Screen |
| info | `/masmorra info` | Status in chat | free | Chat |
| entrar | `/masmorra entrar` | Opens a new run (you are the leader) | free | Chat |
| sair | `/masmorra sair` | Leaves the run (the last cleared floor counts) | free | Chat |
| convidar | `/masmorra convidar <nick>` | Invites a player (before the 1st floor) | free | Chat |
| aceitar | `/masmorra aceitar` | Accepts the invite | free | Chat |
| comecar | `/masmorra comecar` | The leader starts the 1st floor without waiting | free | Chat |
| ranking | `/masmorra ranking` | Weekly ranking | free | Chat |
| campeoes | `/masmorra campeoes` | Champions of recent weeks | free | Chat |
| historico | `/masmorra historico` | Latest runs | free | Chat |
| regras | `/masmorra regras` | How it works | free | Chat |
| /elites | `/elites` | Opens the Elite Hunt screen (your numbers, ranking, champions) | free | Screen |
| info | `/elites info` | Your numbers in chat | free | Chat |
| ranking | `/elites ranking` | Hunters' weekly ranking | free | Chat |
| campeoes | `/elites campeoes` | Champions of recent weeks | free | Chat |
| regras | `/elites regras` | How the Elite Hunt works | free | Chat |

### Administration (`imperiumaventura.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /aventuraadm | `/aventuraadm` | Opens the staff panel | `imperiumaventura.admin` | Screen |
| status | `/aventuraadm status` | Runs, creatures, week, database | `imperiumaventura.admin` | Chat |
| recarregar | `/aventuraadm recarregar` | Reloads config and texts and checks maps and creatures | `imperiumaventura.admin` | Chat |
| conferir | `/aventuraadm conferir` | Checks creature roles, maps and RPGLeveling | `imperiumaventura.admin` | Chat |
| pagar | `/aventuraadm pagar <nick>` | Delivers a player's stored rewards | `imperiumaventura.admin` | Chat |
| cancelar | `/aventuraadm cancelar <number>` | Cancels a run (cleared floors are paid) | `imperiumaventura.admin` | Chat |
| testar | `/aventuraadm testar <corrida\|limpar\|cair\|sair\|elite\|elitereal\|semana> …` | Run, elite and week-closing tests (only with `permitirTestes`) | `imperiumaventura.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumaventura.admin` | Administrators | `/aventuraadm` |
| `imperiumaventura.fora` | Testing staff, cameras | Excluded from rankings and weekly rewards (node configurable in `permissaoFora`) |

## Configuration
File: `mods/ImperiumHub_ImperiumAventura/config.json`. Reload: `/aventuraadm recarregar`.

**General**

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixoMasmorra` / `prefixoElite` | `&8[&5Masmorra&8] &r` / `&8[&6Caçada Elite&8] &r` | Prefixes |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for days and the weekly rollover |
| `banco` | `ligado: false` | Optional MariaDB/MySQL connection (`ligado`, `host`, `porta`, `base`, `usuario`, `senha`) — see "Database" |
| `usarBancoDaPonte` | `true` | Internal use within the ImperiumHub ecosystem; no effect on a regular server (use the `banco` block) |
| `permissaoFora` | `imperiumaventura.fora` | Node that removes a player from the rankings |
| `mostrar` | `10` | Ranking rows |
| `permitirTestes` | `false` | Enables `/aventuraadm testar` (testing only; keep it `false`) |

**masmorra** (dungeon)

| Key | Default | What it does |
|---|---|---|
| `masmorra.ligada` | `true` | Turns the dungeon on |
| `masmorra.modelos[]` | `Tritale_Arena_Heros_Shade`, fallback `Gyms/Gym_Arena` | Maps (instances) with `instancia`, `nome`, `x`, `y`, `z`, `raioNascer`, `raioArena`; the 1st that exists is used |
| `masmorra.maximoCorridas` | `4` | Simultaneous runs |
| `masmorra.maximoJogadores` | `4` | Players per run |
| `masmorra.segundosEspera` / `segundosIntervalo` | `25` / `8` | Wait before the 1st floor / between floors |
| `masmorra.segundosAndar` | `240` | Maximum time for a floor |
| `masmorra.minutosMaximo` | `60` | Maximum run length |
| `masmorra.andarMaximo` | `50` | Last floor (full victory) |
| `masmorra.segundosEntreCorridas` | `60` | Wait between runs of the same player |
| `masmorra.base` / `porAndar` / `porJogadorExtra` / `maximoPorAndar` | `3` / `0.45` / `2` / `14` | Number of creatures per floor |
| `masmorra.maximoVivas` / `maximoVivasServidor` | `16` / `48` | Living creatures per run / server-wide |
| `masmorra.vidaPorAndar` / `vidaPorJogador` / `danoPorAndar` | `0.12` / `0.45` / `0.05` | Strength scaling |
| `masmorra.vidaMaxima` / `danoMaximo` | `8` / `3.5` | Multiplier caps |
| `masmorra.guardiaoACada` / `guardiaoVida` / `guardiaoDano` | `5` / `4` / `1.4` | Guardian |
| `masmorra.curarEntreAndares` | `true` | Heal on clearing a floor |
| `masmorra.desligarNascimentosNaturais` | `true` | Only dungeon creatures in the instance |
| `masmorra.removerQuandoVazia` | `true` | Removes the empty instance |
| `masmorra.faixas[]` | 5 tiers (floors 1/6/11/16/21) | `deAndar`, `criaturas[]` and `guardioes[]` (`papel`, `peso`, `nome`) |
| `masmorra.reaisBase` / `reaisPorAndar` | `100` / `25` | Reward per cleared floor |
| `masmorra.tetoPorCorrida` / `tetoDiario` | `8000` / `12000` | Money caps |
| `masmorra.marcos` | 10→common, 20→rare, 30→epic, 40→legendary | Key per milestone (once per day) |
| `masmorra.reliquiaAndarMinimo` / `reliquiaChance` | `30` / `0.15` | Rare relic (max. 1 per week) |
| `masmorra.reliquiaComandos` / `reliquiaNome` | `give {nick} Tritale_Ancient_Heros_Sword --quantity=1` / `Espada Ancestral do Herói` | Relic delivery |
| `masmorra.xpPorAndar` | `20` | RPGLeveling XP per floor |
| `masmorra.missaoAndarMinimo` | `5` | Minimum floors for the mission |
| `masmorra.semanal[]` | 25000 + legendary / 15000 + epic / 8000 + rare | Top 3 rewards |
| `masmorra.semanalAndarMinimo` | `5` | Minimum floor for the weekly reward |
| `masmorra.tituloGrupo` / `tituloNome` / `tituloDias` | `titulo_senhor_masmorra` / `Senhor da Masmorra` / `7` | 1st place title |

**caca** (Elite Hunt)

| Key | Default | What it does |
|---|---|---|
| `caca.ligada` | `true` | Turns the Hunt on |
| `caca.mundos` | `default` | Worlds where it applies |
| `caca.spawnX` / `spawnZ` | `null` | Center for measuring distance — empty = spawn of the elite's world |
| `caca.distanciaPasso` / `bonusPorPasso` / `bonusMaximo` | `750` / `0.12` / `0.72` | Strength and loot bonus by distance |
| `caca.estrelas[]` | ★: 120 + 3/level, XP 15, 1 point · ★★: 450 + 8/level, XP 60, 5 points, relic 1% | `reaisBase`, `reaisPorNivel`, `chaves` (chance per crate), `reliquiaChance`, `xp`, `pontos` |
| `caca.reliquiaComandos` / `reliquiaNome` | `give {nick} Tritale_Heros_Bow --quantity=1` / `Arco do Herói` | Relic |
| `caca.tetoDiarioDinheiro` / `tetoDiarioChaves` / `tetoReliquiasSemana` | `8000` / `3` / `1` | Per-player caps |
| `caca.anunciarDuasEstrelas` / `segundosEntreAnuncios` | `true` / `300` | ★★ elite announcement |
| `caca.corUmaEstrela` / `corDuasEstrelas` | `Ember` / `LegendaryGold` | Elite name color |
| `caca.avisoPrimeiroGolpe` | `true` | Level and bonus notice on the 1st hit |
| `caca.semanal[]` | 20000 + legendary / 12000 + epic / 6000 + rare | Top 3 rewards |
| `caca.semanalPontosMinimo` | `10` | Minimum points |
| `caca.tituloGrupo` / `tituloNome` / `tituloDias` | `titulo_cacador_elite` / `Caçador de Elites` / `7` | 1st place title |

**premios** and **integracoes**

| Key | Default | What it does |
|---|---|---|
| `premios.comandoDinheiro` | `money add {nick} {valor}` | Console command that gives money |
| `premios.comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Command that gives a key |
| `premios.comandoTitulo` / `comandoTituloTemporario` | `lp user {nick} parent add {grupo}` / `lp user {nick} parent addtemp {grupo} {dias}d` | Title commands |
| `premios.nomesChaves` | comum, rara, epica, lendaria | Display names |
| `premios.segundosAposEntrar` / `segundosPorComando` | `10` / `10` | Delivery for offline players |
| `premios.tetoSemanalTotal` | `120000` | Cap on all weekly rewards combined |
| `integracoes.missoes` | `true` | Progress in ImperiumMissoes |
| `integracoes.valorMissaoMasmorra` / `prefixoMissaoElite` | `masmorra_reino` / `Elite:` | Mission values |
| `integracoes.rpgLeveling` | `true` | Reads elites and gives XP through RPGLeveling |
| `integracoes.discord` / `canalDiscord` | `true` / `conquistas` | Announcements through ImperiumDiscord |
| `integracoes.site` / `segundosSite` / `eventos` | `true` / `15` / `true` | Copy and events in the database (only act with the database on) |

**Before opening the server, adjust to your world:**
- `caca.spawnX/spawnZ` — empty uses the world spawn; set another center only if distance should count from somewhere else.
- `masmorra.modelos[]` — the arena maps your server has; the default uses the `Tritale_Arena_Heros_Shade` instance, from a third-party
  content pack.
- `masmorra.faixas[]` and the relics (`Tritale_*`) — NPC roles and items from mods; switch to the ones your server has. Use
  `/aventuraadm conferir` to see what exists.
- Reward values and the `comum/rara/epica/lendaria` crates: adjust to your economy.

Data: `dados.json` in the plugin folder. Texts: `idiomas/pt-BR.lang` and `idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above is editable in game through **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
config class itself, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit. Object lists
(maps, tiers, stars, weekly rewards) are edited in the file; the database connection isn't shown; reward commands can only be changed
with `imperiumcore.config.comandos`.

This plugin's permissions show up in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumaventura`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/aventuraadm recarregar`: everything works the same.

## Database (optional)
The plugin works in two modes, chosen in `banco.ligado`:
- **No database — `"ligado": false` (factory default):** everything lives in files in the plugin folder. Dungeon, Hunt, rankings,
  rewards, screens, single-use operations and audit all work normally. Nothing tries to connect.
- **With a database — `"ligado": true`:** fill in `host`, `porta`, `base`, `usuario` and `senha` for **your** MariaDB/MySQL (the plugin's
  own connection). On top of everything above, the live state, weekly rankings, run history, champions and events (dungeon record,
  legendary elite) go to the database, for a website or panel to show (`integracoes.site`). `dados.json` remains the source of truth;
  database down = the game goes on and the backlog is resent. The tables (`aventura_estado`, `masmorra_semana`, `elite_semana`,
  `masmorra_corrida`, `aventura_campeao`) are not created by the plugin: the schema comes in the download package. `/aventuraadm status`
  shows whether they exist.

**Upgrading from an older version:** with no `ligado` key in `config.json`, the plugin decides once at startup (on if there was already a
connection, otherwise off) and writes the value to the file. Nothing changes for those already using a database.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.
- An arena map installed for the dungeon (see `masmorra.modelos`).

**Integrates with (optional — works without)**
- **ImperiumEssentials** (1.4.2+) — pays money rewards with operation proof (`money add … op=`); the screens show up in the **Realm Menu**
  (Adventure and events, with a notice badge; panel under Staff) and get **Back to menu**. Without it, the money stays with staff, never
  paid twice.
- **RPGLeveling** — the basis of the Elite Hunt (elites with stars, level and XP) and dungeon XP. Without it, the Hunt has no elites.
- **Better LootBox** — keys as rewards.
- **LuckPerms** — temporary titles and node autocomplete.
- **ImperiumMissoes** — counts floors and kills toward missions.
- **ImperiumDiscord** — Discord announcements.
- **EssentialsPlus** — coexists (load order only).

**Recommended**
- **ImperiumTumulo** (nobody loses items outside the dungeon) · **PartyPro** (groups) · **ImperiumTempo** and **ImperiumInvasao** (other
  weekly rankings).

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| MajorDungeons | Conflict | The dungeon guardian `Cult_Knight_Miniboss` is a MajorDungeons creature, and that mod treats it as its own boss in any world: a second health bar (its own) shows up, its arena logic may drop health packs and, when the guardian dies, MajorDungeons hands out its own reward, outside Aventura's cap. | Replace the Cult guardians (`Cult_*`) in `masmorra.faixas[].guardioes` with creatures from another mod or the base game, or accept the extra bar and reward. |
| EssentialsPlus (economy) or another mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: the money reward stays with the staff. Nothing is ever paid twice. | Use ImperiumEssentials 1.4.2+ as the owner of `/money`, or point `premios.comandoDinheiro` to your economy's command under another name (runs once, never repeated). |

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.4.3+) and `ImperiumAventura-1.2.4.jar` in `mods/`.
3. Install RPGLeveling and an arena map (or adjust `masmorra.modelos`); install Better LootBox and LuckPerms if you'll use keys and
   titles.
4. Start the server and check with `/aventuraadm conferir`.
5. Adjust spawn, maps, creatures and rewards through the Settings screen (Core 1.4+) or in `config.json` + `/aventuraadm recarregar`.
6. Give `imperiumaventura.admin` to administrators and `imperiumaventura.fora` to accounts that shouldn't score.

Undo: remove the jar. Rankings, champions and stored rewards stay in `dados.json`.

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` is complete. On first start the plugin copies both to `mods/ImperiumHub_ImperiumAventura/idiomas/`; edit the copy and run
`/aventuraadm recarregar`. A missing key falls back to the original file. Screens, replies and announcements follow the recipient's game
language (pt → pt-BR, en → en-US). Other languages without recompiling (ImperiumCore 1.3.1+): `/imperiumcore idioma exportar
ImperiumAventura` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` → `/imperiumcore idioma conferir
ImperiumAventura <code>` → restart. Guardian, relic and title names live in `config.json`.

## Audit and logs
Aventura writes to the **ImperiumCore central audit** (append-only journal with a hash chain; view it in `/auditoria`, Realm Menu ›
Staff): opening a run, invite, start, leave, **dungeon entry and exit teleports with origin and destination**
(`teleporte.masmorra.entrar` / `teleporte.masmorra.sair`), cleared floor, guardian defeated, end of run (result, floor, amount), elite
kill (level, stars, distance, bonus, relic), extra XP, week closing and each weekly reward, each delivered reward part (money, key,
command) and staff actions (panel, reload, check, pay, cancel, tests). Refusals show up with the reason.

**Nothing paid twice:** each reward has a fixed id (run + player, kill + player, week + player) and each part is a Core single-use
operation. The reward first enters the `dados.json` queue (atomic write) and only then is paid; offline players receive it on join. With
ImperiumEssentials 1.4.2+, money goes out with an `op=` derived from the operation and the economy never credits the same `op=` twice. A
doubtful delivery (economy not answering, error midway) stays **pending for staff** in `/auditoria` › Operations, never repeated or undone
on its own. After a crash, an operation only counts as done if it is proven in `dados.json`. Reward commands with `{nick}` use the
player's current name.

**Safe mode:** if the audit journal stops writing, no reward is paid (it stays stored) and `pagar` and reward-generating tests are
refused, with a notice. Lookups, rankings and screens keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/Aventura/YYYY-MM-DD.jsonl`, with the operation id.

**Honest limits:** the money balance before/after is kept on the economy's side; extra XP is only an event (it isn't an item or money);
items delivered to the inventory are saved right away, but chests, blocks and dropped items depend on the world save.

## FAQ
- **Do I lose my items if I die in the dungeon?** No. The hit that would kill you is cancelled, you are healed and leave with what you
  already earned.
- **The server crashed during the run. Now what?** Cleared floors are paid (stored for the next login) and the leftover instance is
  deleted on the next startup.
- **Why don't I get more money from elites today?** There are daily money and key caps per player, and a weekly relic cap.
- **Does this plugin create the elites?** No. The elite chance is RPGLeveling's; this plugin only makes them stronger by distance and
  gives the loot.
- **The dungeon won't open.** None of the `masmorra.modelos` maps exist on the server. Run `/aventuraadm conferir` and set an arena map you
  have.
- **Who doesn't show in the ranking?** Anyone with the `permissaoFora` node (default `imperiumaventura.fora`).

## Version history
- **1.2.5** (2026-12-23) — server currency through ImperiumCore 1.4.4 (no fixed "R$", also in the rules via `{{moeda}}`); `caca.spawnX/spawnZ` empty by default (world spawn); `/aventuraadm status`, `recarregar`, `conferir` and `testar` in the reader's language.
- **1.2.4** (23/12/2026) — truly optional database (`banco.ligado`, default `false`; old configs migrate on their own); requires
  ImperiumCore 1.4.3+; complete English texts.
- **1.2.2** — `config.json` editable through the ImperiumCore 1.4+ Settings screen.
- **1.2.1** — security review: verified economy (ImperiumEssentials 1.4.2+), uncertain answers pending for staff, staff requests delivered
  only once, correct author for screen actions, current name in reward commands.
- **1.2.0** — ImperiumCore central audit, single-use operation for each reward part, persistent reward queue, safe mode, per-player
  language and technical log.
- **1.1.0** — player screens and staff panel, Realm Menu entry, argument suggestions.
- **1.0.2** — optional database copy and security review.
- **1.0.0** — first version.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.en.md) | Chat and announcements between server and Discord. |
| <img src="../ImperiumHistoria/icone.png" alt="" width="32"> | [ImperiumHistoria](../ImperiumHistoria/README.en.md) | Story with NPCs, guild and professions. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.en.md) | Daily reward, quests and season pass. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.en.md) | Lucky blocks. |
| <img src="../ImperiumTesouros/icone.png" alt="" width="32"> | [ImperiumTesouros](../ImperiumTesouros/README.en.md) | Extra treasure in world chests. |
