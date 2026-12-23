<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumAventura — endless Dungeon and Elite Hunt with weekly rankings

> Version 1.1.0 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Author: ImperiumHub

## What it does

ImperiumAventura adds two adventure modes with weekly rankings.

The **Kingdom Dungeon** is open 24/7: the player enters an arena of their own (a game instance) and faces **endless floors**, each harder than the last, with a **guardian every 5 floors**. Up to 3 friends can join. **Nobody loses items**: the hit that would kill a player is cancelled, they are healed and leave the dungeon keeping what they earned. The weekly ranking rewards whoever goes furthest (ties = shortest time).

The **Elite Hunt** builds on the ★ and ★★ elites RPGLeveling already rolls: the further from spawn, the stronger they get and the better the loot. They get a colored name and drop money, keys, extra XP and, rarely, a relic — all with daily caps so it never becomes a money faucet. Hunters also have a weekly ranking.

## Features

- Runs in their own instance (configurable map with fallback), up to 4 players per run and 4 runs at once.
- Difficulty scaling per floor and per player, with caps; creature tiers that change with floors; named guardians.
- Death cancelled: the player is healed and leaves; the last cleared floor counts. Healing between floors.
- Per-floor reward with per-run and daily caps; keys at milestones; weekly rare relic; RPGLeveling XP.
- Weekly ranking (Monday 00:00) with top-3 rewards and a temporary title.
- Elite Hunt: bonus by distance from spawn, colored elite names, first-hit notice, capped loot (money and keys per day, relic per week).
- Announcements for ★★ elites and relics (chat and Discord, rate-limited).
- Rewards for offline players are stored and delivered on next login (never twice).
- Quest integration (ImperiumMissoes) and optional website mirror.
- Performance limits: live creatures per run and server-wide, natural spawns off inside the instance.

## Commands

### Players

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/masmorra` | `/masmorra` | Opens the group room (enter, invite, accept, start, ranking) | free | Screen |
| `/masmorra info` | `/masmorra info` | Status in chat (what `/masmorra` did up to 1.0.2) | free | Chat |
| `/masmorra entrar` | `/masmorra entrar` | Starts a new run (you are the leader) | free | Chat |
| `/masmorra sair` | `/masmorra sair` | Leaves the run (last cleared floor counts) | free | Chat |
| `/masmorra convidar` | `/masmorra convidar <nick>` | Invites a player (before floor 1) | free | Chat |
| `/masmorra aceitar` | `/masmorra aceitar` | Accepts the invite | free | Chat |
| `/masmorra comecar` | `/masmorra comecar` | Leader starts floor 1 right away | free | Chat |
| `/masmorra ranking` | `/masmorra ranking` | Weekly ranking | free | Chat |
| `/masmorra campeoes` | `/masmorra campeoes` | Champions of past weeks | free | Chat |
| `/masmorra historico` | `/masmorra historico` | Latest runs | free | Chat |
| `/masmorra regras` | `/masmorra regras` | How it works | free | Chat |
| `/elites` | `/elites` | Opens the Elite Hunt screen (your numbers, ranking, champions) | free | Screen |
| `/elites info` | `/elites info` | Your numbers in chat (what `/elites` did up to 1.0.2) | free | Chat |
| `/elites ranking` | `/elites ranking` | Weekly Hunters ranking | free | Chat |
| `/elites campeoes` | `/elites campeoes` | Champions of past weeks | free | Chat |
| `/elites regras` | `/elites regras` | How the Elite Hunt works | free | Chat |

Command names are in Portuguese (`masmorra` = dungeon, `entrar` = enter, `sair` = leave, `convidar` = invite, `aceitar` = accept, `comecar` = start, `campeoes` = champions, `historico` = history, `regras` = rules).

### Administration

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/aventuraadm status` | `/aventuraadm status` | Runs, creatures, week, database | `imperiumaventura.admin` | Chat |
| `/aventuraadm recarregar` | `/aventuraadm recarregar` | Reloads config and texts and checks maps and creatures | `imperiumaventura.admin` | Chat |
| `/aventuraadm conferir` | `/aventuraadm conferir` | Checks creature roles, maps and RPGLeveling | `imperiumaventura.admin` | Chat |
| `/aventuraadm pagar` | `/aventuraadm pagar <nick>` | Delivers a player's stored rewards | `imperiumaventura.admin` | Chat |
| `/aventuraadm cancelar` | `/aventuraadm cancelar <number>` | Cancels a run (cleared floors are paid) | `imperiumaventura.admin` | Chat |
| `/aventuraadm testar …` | `corrida <nick>` · `limpar` · `cair <nick>` · `sair <nick>` · `elite <nick> <stars> <level> <distance>` · `elitereal <role> <stars> <distance>` · `semana` | Lab tests (only with `permitirTestes = true`) | `imperiumaventura.admin` | Chat |

## Screens (new in 1.1.0)
Every screen uses the same layout: breadcrumb at the top, **Back**, **Home**, tabs, dangerous actions with **Confirm/Cancel** and, with ImperiumEssentials 1.3.0+, **Back to menu**. The screen calls the same service as the command: same permissions and rules — a screen never allows more than the command. The command without arguments opens the screen; subcommands stay as chat shortcuts.

- `/masmorra` — **group room**: outside a run → pending invite with **Accept**, **Enter the dungeon** and your record; inside → members (inside/arriving/fell/left), **Invite** picking someone online, **Start now** (leader, while waiting) and **Leave** (with confirmation). Ranking (your line in green), Champions, History and Rules tabs. There is no per-player "ready": the leader starts (or the wait ends by itself).
- `/elites` — **Elite Hunt**: your numbers this week, Hunters ranking, Champions and Rules.
- `/aventuraadm` — **staff panel**: Status (status, check, reload) and running runs with **Cancel** (confirmation; cleared floors are paid).
- Stay in chat: `/aventuraadm pagar <nick>` and `testar …` (lab).
- The staff panel gained the **Stored rewards** tab (Pay with confirmation, same as `/aventuraadm pagar`).
- Long lists are paginated (« Previous · Page x of y · Next »). Command arguments suggest values (online nicks, clans, zones, owners).

## Permissions

| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumaventura.admin` | Administrators | `/aventuraadm` |
| `imperiumaventura.fora` | Testing staff, cameras | Excluded from rankings and weekly rewards (node configurable in `permissaoFora`) |

## Configuration

File: `mods/ImperiumHub_ImperiumAventura/config.json`. Reload: `/aventuraadm recarregar`.

**General**

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Language |
| `prefixoMasmorra` / `prefixoElite` | `&8[&5Masmorra&8] &r` / `&8[&6Caçada Elite&8] &r` | Prefixes |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for days and week rollover |
| `banco` | empty | MariaDB connection for the mirror (ImperiumCore format) |
| `usarBancoDaPonte` | `true` | Empty `banco` = use ImperiumPonte's |
| `permissaoFora` | `imperiumaventura.fora` | Node that excludes from rankings |
| `mostrar` | `10` | Ranking lines |
| `permitirTestes` | `false` | Enables `/aventuraadm testar` |

**masmorra** (dungeon)

| Key | Default | What it does |
|---|---|---|
| `masmorra.ligada` | `true` | Enables the dungeon |
| `masmorra.modelos[]` | `Tritale_Arena_Heros_Shade`, fallback `Gyms/Gym_Arena` | Maps (instances) with `instancia`, `nome`, `x`, `y`, `z`, `raioNascer`, `raioArena`; the first one found is used |
| `masmorra.maximoCorridas` | `4` | Simultaneous runs |
| `masmorra.maximoJogadores` | `4` | Players per run |
| `masmorra.segundosEspera` / `segundosIntervalo` | `25` / `8` | Wait before floor 1 / between floors |
| `masmorra.segundosAndar` | `240` | Floor time limit |
| `masmorra.minutosMaximo` | `60` | Run time limit |
| `masmorra.andarMaximo` | `50` | Last floor (full victory) |
| `masmorra.segundosEntreCorridas` | `60` | Cooldown between runs for the same player |
| `masmorra.base` / `porAndar` / `porJogadorExtra` / `maximoPorAndar` | `3` / `0.45` / `2` / `14` | Creatures per floor |
| `masmorra.maximoVivas` / `maximoVivasServidor` | `16` / `48` | Live creatures per run / server-wide |
| `masmorra.vidaPorAndar` / `vidaPorJogador` / `danoPorAndar` | `0.12` / `0.45` / `0.05` | Strength scaling |
| `masmorra.vidaMaxima` / `danoMaximo` | `8` / `3.5` | Multiplier caps |
| `masmorra.guardiaoACada` / `guardiaoVida` / `guardiaoDano` | `5` / `4` / `1.4` | Guardian |
| `masmorra.curarEntreAndares` | `true` | Heal after clearing a floor |
| `masmorra.desligarNascimentosNaturais` | `true` | Only dungeon creatures inside the instance |
| `masmorra.removerQuandoVazia` | `true` | Removes the instance when empty |
| `masmorra.faixas[]` | 5 tiers (floors 1/6/11/16/21) | `deAndar`, `criaturas[]` and `guardioes[]` (`papel`, `peso`, `nome`) |
| `masmorra.reaisBase` / `reaisPorAndar` | `100` / `25` | Reward per cleared floor |
| `masmorra.tetoPorCorrida` / `tetoDiario` | `8000` / `12000` | Money caps |
| `masmorra.marcos` | 10→common, 20→rare, 30→epic, 40→legendary | Key per milestone (once per day) |
| `masmorra.reliquiaAndarMinimo` / `reliquiaChance` | `30` / `0.15` | Rare relic (max 1 per week) |
| `masmorra.reliquiaComandos` / `reliquiaNome` | `give {nick} Tritale_Ancient_Heros_Sword --quantity=1` / `Espada Ancestral do Herói` | Relic delivery |
| `masmorra.xpPorAndar` | `20` | RPGLeveling XP per floor |
| `masmorra.missaoAndarMinimo` | `5` | Minimum floors for the quest |
| `masmorra.semanal[]` | 25,000 + legendary / 15,000 + epic / 8,000 + rare | Top-3 rewards |
| `masmorra.semanalAndarMinimo` | `5` | Minimum floor for weekly reward |
| `masmorra.tituloGrupo` / `tituloNome` / `tituloDias` | `titulo_senhor_masmorra` / `Senhor da Masmorra` / `7` | 1st place title |

**caca** (Elite Hunt)

| Key | Default | What it does |
|---|---|---|
| `caca.ligada` | `true` | Enables the Hunt |
| `caca.mundos` | `default` | Worlds where it applies |
| `caca.spawnX` / `spawnZ` | `757` / `478` | Center used for distance |
| `caca.distanciaPasso` / `bonusPorPasso` / `bonusMaximo` | `750` / `0.12` / `0.72` | Strength and loot bonus by distance |
| `caca.estrelas[]` | ★: 120 + 3/level, XP 15, 1 point · ★★: 450 + 8/level, XP 60, 5 points, 1% relic | `reaisBase`, `reaisPorNivel`, `chaves`, `reliquiaChance`, `xp`, `pontos` |
| `caca.reliquiaComandos` / `reliquiaNome` | `give {nick} Tritale_Heros_Bow --quantity=1` / `Arco do Herói` | Relic |
| `caca.tetoDiarioDinheiro` / `tetoDiarioChaves` / `tetoReliquiasSemana` | `8000` / `3` / `1` | Per-player caps |
| `caca.anunciarDuasEstrelas` / `segundosEntreAnuncios` | `true` / `300` | ★★ elite announcement |
| `caca.corUmaEstrela` / `corDuasEstrelas` | `Ember` / `LegendaryGold` | Elite name color |
| `caca.avisoPrimeiroGolpe` | `true` | Level and bonus notice on first hit |
| `caca.semanal[]` | 20,000 + legendary / 12,000 + epic / 6,000 + rare | Top-3 rewards |
| `caca.semanalPontosMinimo` | `10` | Minimum points |
| `caca.tituloGrupo` / `tituloNome` / `tituloDias` | `titulo_cacador_elite` / `Caçador de Elites` / `7` | 1st place title |

**premios** (rewards) and **integracoes** (integrations)

| Key | Default | What it does |
|---|---|---|
| `premios.comandoDinheiro` | `money add {nick} {valor}` | Console command to give money |
| `premios.comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Command to give a key |
| `premios.comandoTitulo` / `comandoTituloTemporario` | `lp user {nick} parent add {grupo}` / `lp user {nick} parent addtemp {grupo} {dias}d` | Title commands |
| `premios.nomesChaves` | comum, rara, epica, lendaria | Display names |
| `premios.segundosAposEntrar` / `segundosPorComando` | `10` / `10` | Delivery to players who were offline |
| `premios.tetoSemanalTotal` | `120000` | Cap for both weekly rewards combined |
| `integracoes.missoes` | `true` | ImperiumMissoes progress |
| `integracoes.valorMissaoMasmorra` / `prefixoMissaoElite` | `masmorra_reino` / `Elite:` | Quest values |
| `integracoes.rpgLeveling` | `true` | Reads elites and gives XP via RPGLeveling |
| `integracoes.discord` / `canalDiscord` | `true` / `conquistas` | Announcements via ImperiumDiscord |
| `integracoes.site` / `segundosSite` / `eventos` | `true` / `15` / `true` | Website mirror and events |

Data: `dados.json` in the plugin folder. Texts: `Server/Languages/<language>/imperiumaventura.lang` (pt-BR and en-US).

## Dependencies

- **Required:** `ImperiumHub:ImperiumCore`.
- **Optional:**
  - `Zuxaw:RPGLeveling` — basis of the Elite Hunt (elites, levels, XP) and dungeon XP.
  - `GilloDaby:Better LootBox` — reward keys (`lootbox givekey`).
  - `fof1092:EssentialsPlus` — provides the `money add` command used for money rewards (ImperiumEssentials provides it too).
  - `LuckPerms:LuckPerms` — temporary titles.
  - `ImperiumHub:ImperiumMissoes` — quest progress.
  - `ImperiumHub:ImperiumDiscord` — Discord announcements.
  - `ImperiumHub:ImperiumPonte` — website mirror database.
- **Dungeon map:** `Tritale_Arena_Heros_Shade` instance (third-party content pack) or the `Gyms/Gym_Arena` fallback.
- **Database:** JSON file (`dados.json`) + optional MariaDB mirror (`masmorra_*`, `elite_*`, `aventura_*` tables).
- **Other Imperium plugins:** ImperiumCore (required); ImperiumPonte, ImperiumMissoes, ImperiumDiscord (optional). The default money command (`money add`) exists in EssentialsPlus and ImperiumEssentials.

## Without a database / with a database (`banco.ligado`)
- **No database — `"banco": { "ligado": false }` (factory default):** everything works with the plugin folder files only: data, screens, rankings, single operations and audit (ImperiumCore local journal). Nothing tries to connect.
- **With a database — `"ligado": true`:** the live state and the weekly Dungeon and Elite Hunt rankings also go to a MariaDB/MySQL database (for a website or panel). Use this plugin's own `banco` connection or leave it empty with `usarBancoDaPonte = true` to use ImperiumPonte's (if that one says `ligado: false`, it is not used). The file stays the source of truth; database down = the game goes on and pending writes are resent.
- **Upgrading from an older version:** without the key in `config.json`, the plugin decides once at startup — on if there was already a connection (here or in Ponte), off otherwise — and writes the value to the file. Nothing changes for existing users.
- The key lives only in the file (the panel's Settings screen hides the whole connection, which has a password).

## Compatibility

Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), tested on 0.8.3. Compiled for Java 25 (`--release 25`).

## Compatibility and recommendations
Each plugin works on its own and together with the others.

**Requirements:** Hytale 0.8.x (tested on 0.8.3) · **ImperiumCore** (required) · an arena map installed for the dungeon.

**Integrates with (optional):**
- **ImperiumEssentials 1.3.0+** (optional) — the screens show up in the **Realm Menu** (`/painel`) with a status badge and the staff panel under Staff; the screens get a "Back to menu" button. Without it, everything works the same through commands.
- RPGLeveling — elites with stars, level and bonus XP.
- ImperiumMissoes — counts floors and kills in quests.
- ImperiumDiscord — announcements.
- ImperiumPonte — website ranking.
- Better LootBox — keys as rewards.

**Recommended:** ImperiumTumulo (nobody loses items outside the dungeon) · PartyPro or ZiggfreedCommon (party).

## Installation

1. Stop the server.
2. Copy `ImperiumCore` and `ImperiumAventura-1.1.0.jar` into `mods/`.
3. Install RPGLeveling and an arena map (or adjust `masmorra.modelos`); install Better LootBox and LuckPerms if you want keys and titles.
4. Start the server and check with `/aventuraadm conferir`.
5. Adjust spawn, creatures, rewards and reward commands in `config.json` and run `/aventuraadm recarregar`.

## How to translate
- Texts live in `Server/Languages/pt-BR/<plugin>.lang` (default) and `en-US/<plugin>.lang` (full English), as `key = text`, with `&` color codes and `{{name}}` placeholders — keep the placeholders.
- On first start the plugin copies both files to `mods/ImperiumHub_<plugin>/idiomas/`; edit the copy and use the staff panel's reload. Keys missing from the copy come from the original file.
- The server language is `idioma` in `config.json`; on screens, text follows the viewer's game language (pt* → pt-BR, en* → en-US).
- Other languages (es-ES, fr-FR…) as community files, no recompiling: coming with the next ImperiumCore version (central for all our plugins). Send us your translation!

## Audit and logs
Requires **ImperiumCore 1.3.x** (central audit log, single-use operations, technical log).
- **Everything goes to the central audit log** (`/auditoria`, append-only journal with a hash chain): opening a run, invites,
  starting, leaving, **dungeon entry and exit teleports with origin and destination** (`teleporte.masmorra.entrar` /
  `teleporte.masmorra.sair`), cleared floors, defeated guardians, end of run (result, floor, money), elite kills (level, stars,
  distance, bonus, relic), RPGLeveling bonus XP, the weekly close and each weekly prize, every delivered prize part (money, key,
  command) and staff actions (opening the panel, reload, check, pay, cancel, tests). Refusals are recorded with the reason.
- **Nothing is paid twice**: each prize has a fixed id (run + player, kill + player, week + player) and each part is a Core
  single-use operation. Money is paid with `money add <nick> <amount> op=<ref>` — the economy never credits the same `op=` twice.
  Double clicks, two admins, a restart in the middle: at most one delivery.
- **No prize is lost**: the prize goes first into the `dados.json` queue (atomic write) and only then is paid; offline players get
  it when they join. A doubtful delivery (economy did not answer, error in the middle) **stays pending for the staff** in
  `/auditoria › Operations` — never repeated or undone by itself.
- **Server crash in the middle**: on restart an operation is only marked as done if its id is saved in `dados.json`; without that
  proof it stays pending for the staff.
- **Safe mode**: if the audit journal stops, no prize is paid (it stays stored) and "pay" and prize-generating tests are refused,
  with a message in the player's language. Queries, rankings and screens keep working.
- **Technical log** in `mods/ImperiumHub_ImperiumCore/logs/Aventura/` with the operation id as correlation; no error swallowed.
- **Not recorded (honest limits)**: money balance before/after (credit goes through the economy console command, which records the
  balance on its side); the exact final position when leaving the instance (Hytale does not return it — we record the point saved
  on entry); the instance world name on entry (still loading — we record the template and the arena point); bonus XP is not a
  single-use operation (it is neither item nor money), only an event.

### New guarantees in 1.2.1 (security review, Dec 23, 2026)
- **Economy checked:** the plugin checks through the API who owns `/money`. Console credits only run with ImperiumEssentials 1.4.2+ (with an `op=` derived from the operation; an `op=` written in the config is ignored). Without it, `/money` does not run and is never retried.
- **An unclear answer is not a refusal:** when the economy does not answer clearly, the operation stays pending for the staff in /auditoria › Operations — nothing is refunded or retried on its own.
- **Staff requests:** a double click or two admins sending the same request deliver only once (request id, no clock, with an anti-double-click window).
- **Who did it:** a screen button is recorded as the admin who pressed it; the console only appears when it really was the console.
- **Current name:** reward commands with `{nick}` use the player's current name (a renamed player is never paid under someone else's name).
- **Honest limit:** items delivered to the inventory are saved right away; chests, blocks and items on the ground depend on the world save (10 s).
- **In this plugin:** Rewards paid with the online player's current name.

## Version history
- **1.2.4** (23/12/2026) — truly OPTIONAL database, centralized in ImperiumCore 1.4.3 (requires Core 1.4.3+): `banco.ligado` key (factory default `false`; an old config migrates by itself keeping what it used) and nothing from the original server in texts/defaults. Full English texts (91 strings were missing).
- **1.2.1** (Dec 23, 2026) — security review: Rewards paid with the online player's current name. Economy checked through the API (ImperiumEssentials 1.4.2+), unclear answers pending for the staff, staff requests without clock, real actor for screen buttons, current name in commands.
- **1.2.0** (Dec 23, 2026) — ImperiumCore 1.3 central audit (every effect, dungeon teleports with origin and destination, staff actions), single-use operation for each prize part (run, kill, week), money with `op=` (never credited twice), persistent prize queue, crash recovery only with proof in `dados.json`, safe mode, each player's language also in chat and announcements, technical log.
- **1.1.0** (Dec 22–23, 2026) — screens for player commands and a staff panel (tabs, pagination, confirmation on dangerous actions); optional integration with the ImperiumEssentials 1.3.0+ Realm Menu; argument suggestions (nicks, names, numbers); pt-BR and en-US texts with each player's language on screens; no failure silently swallowed.
- **1.0.2** (Dec 22, 2026) — optional database mirror (ImperiumCore 1.2.0+) and security review.
- **1.0.0** — first version.

## FAQ

**Do I lose my items if I die in the dungeon?** No. The killing hit is cancelled, you are healed and leave keeping what you earned.

**The server crashed during a run. What now?** Cleared floors are paid (stored for your next login) and the leftover instance is deleted on the next boot.

**Why am I not earning more from elites today?** There are daily per-player caps on money and keys, and a weekly cap on relics.

**Does this plugin create the elites?** No. Elite chance comes from RPGLeveling; this plugin only makes them stronger by distance and gives the loot.

**Who is left out of the ranking?** Anyone with the `permissaoFora` node (default `imperiumaventura.fora`).

## License

To be defined (All rights reserved until defined).
