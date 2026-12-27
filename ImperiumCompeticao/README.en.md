![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumCompeticao-1.2.7)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumcompeticao)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumCompeticao — 1v1 PvP Colosseum, Seasons and Gymkhana

> Version 1.2.7 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
ImperiumCompeticao brings three competition modes into one plugin, with a 4-tab screen (Colosseum, Season, Gymkhana and Hall).

**Colosseum (1v1 PvP Arena):** challenge someone with `/duelo <player>` (or by picking the player from the list on the screen) or join
the **ranked queue** by ELO with `/duelo fila`. The fight takes place in a Colosseum the plugin builds itself. **Nobody dies** — the
killing blow decides — and **nothing is lost**: the inventory is saved to disk before the fight and returned at the end, with the player
back where they came from. Wins against another clan add points to the clan. **Money wagers** are optional and ship turned off
(`apostasAtivas`).

**Seasons:** rankings per category (money gathered, skill levels, time played, bosses, Colosseum points and Invasion points), measuring
what each player **gained since the start of the season**. At the end, prizes for the podium, a permanent title for 1st place and an
entry in the **Season Hall**. Nothing of the player's is wiped; only the count restarts.

**Gymkhana:** an event with a period and a list of missions; each goal reached gives points right away and, at the end, the top 3 get
prizes and 1st place takes the champion title.

## Features
- Direct challenge with a 60 s invite; ranked ELO queue (tolerance grows while waiting), starting ELO 1000 and a higher K factor for
  newcomers.
- Anti-farm: at most 3 ELO-counting duels per pair per day; giving up before 30 s becomes a friendly match.
- Inventory saved in the game's own format and returned slot by slot (quantity never grows); automatic return on next login if the
  server crashes midway.
- PvP only between the two duelists, even in a world with PvP off; spectators in the stands.
- Colosseum built by command and protected against editing.
- **Wagers (optional):** stake of R$ 100 to R$ 50,000 per duel and a 5% fee that leaves the economy. The charge is recorded before the
  withdrawal, every credit is a single-use operation and an uncertain economy answer stays pending for staff — never refunded or paid
  twice.
- Seasons with 6 configurable categories, which can follow the ImperiumMissoes Pass dates.
- Gymkhanas with goal-based missions, points, prizes and a title.
- Prizes via configurable commands (money, crate keys, title), with caps per prize, per season and per gymkhana, and a queue for offline
  players.
- Central audit, single-use operations on every credit and prize, safe mode and texts in each player's language.
- Optional MariaDB/MySQL database (mirror for ranking pages and counter reading).
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/duelo` — opens the screen on the **Colosseum** tab: challenge by picking from a list of online players, ranked queue, stands, ELO
  ranking, your history and clan ranking.
- `/temporada` — **Season** tab: categories as buttons, paged ranking and your position.
- `/gincana` — **Gymkhana** tab: missions with your progress and ranking.
- **Hall** tab — podiums of past seasons.
- `/competicaoadm` — **admin panel**: re-read counters, view a player in the season, pay stored prizes, set ELO, close season and
  gymkhana (gymkhanas in a list); players picked from a list of those online. `arena centro/construir/cancelar/ir` (they use the typing
  player's position) and the tests stay in chat.

Path in the **Realm Menu** (with ImperiumEssentials): **Staff › Competição (admin)**. Player screens open from the commands.

Screens follow the standard Imperium layout (path at the top, tabs, pages, Back, Home, Back to menu with ImperiumEssentials, Close;
dangerous actions ask Confirm/Cancel and run exactly what they showed). Nick suggestions while typing commands (Tab).

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /duelo | `/duelo` | Opens the screen on the Colosseum tab (on the console, shows the ranking) | free | Screen |
| challenge | `/duelo <player>` · `/duelo <player> <wager>` | Challenges a player (wager only with wagers on) | free | Chat |
| aceitar / recusar | `/duelo aceitar` · `/duelo recusar` | Answers the invite | free | Chat |
| fila | `/duelo fila` | Joins/leaves the ranked queue | free | Chat |
| sair | `/duelo sair` | Gives up the duel or leaves the queue | free | Chat |
| assistir / voltar | `/duelo assistir` · `/duelo voltar` | Goes to the stands and back | free | Chat |
| ranking | `/duelo ranking` | ELO ranking | free | Chat |
| historico | `/duelo historico` | Your latest duels | free | Chat |
| clas | `/duelo clas` | Clan ranking | free | Chat |
| regras | `/duelo regras` | Colosseum rules | free | Chat |
| ver | `/duelo ver <nick>` | A player's duel record | free | Chat |
| /temporada | `/temporada` | Opens the screen on the Season tab | free | Screen |
| top | `/temporada top <category>` | A category's ranking (default: `riqueza`, `nivel`, `tempo`, `chefes`, `arena`, `invasao`) | free | Chat |
| hall | `/temporada hall` | Season Hall | free | Chat |
| regras | `/temporada regras` | Season rules | free | Chat |
| ver | `/temporada ver <nick>` | A player's position | free | Chat |
| /gincana | `/gincana` | Opens the screen on the Gymkhana tab | free | Screen |
| missoes | `/gincana missoes` | Missions and your progress | free | Chat |
| top | `/gincana top` | Gymkhana ranking | free | Chat |
| regras | `/gincana regras` | Gymkhana rules | free | Chat |
| ver | `/gincana ver <nick>` | A player's points | free | Chat |

### Administration (`imperiumcompeticao.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /competicaoadm | `/competicaoadm` | Opens the admin panel | `imperiumcompeticao.admin` | Screen |
| status | `/competicaoadm status` | Summary (economy, clans, database, test mode) | `imperiumcompeticao.admin` | Chat |
| recarregar | `/competicaoadm recarregar` | Reloads config, languages and database | `imperiumcompeticao.admin` | Chat |
| ler | `/competicaoadm ler` | Reads the counters now | `imperiumcompeticao.admin` | Chat |
| pagar | `/competicaoadm pagar <nick>` | Delivers stored prizes (player online) | `imperiumcompeticao.admin` | Chat |
| arena centro | `/competicaoadm arena centro` | Sets the Colosseum centre where you stand | `imperiumcompeticao.admin` | Chat |
| arena construir | `/competicaoadm arena construir` | Builds the Colosseum | `imperiumcompeticao.admin` | Chat |
| arena cancelar | `/competicaoadm arena cancelar` | Cancels the running duel (not during preparation) | `imperiumcompeticao.admin` | Chat |
| arena ir | `/competicaoadm arena ir` | Teleports to the Colosseum | `imperiumcompeticao.admin` | Chat |
| arena elo | `/competicaoadm arena elo <nick> <elo>` | Sets a player's ELO | `imperiumcompeticao.admin` | Chat |
| temporada ver | `/competicaoadm temporada ver <nick>` | A player's season details | `imperiumcompeticao.admin` | Chat |
| temporada fechar | `/competicaoadm temporada fechar` | Closes the season early (only with `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| gincana fechar | `/competicaoadm gincana fechar <id>` | Closes a gymkhana early (only with `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| testar duelo | `/competicaoadm testar duelo <a> <b> <winner>` | Records a test duel (only with `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| testar contador | `/competicaoadm testar contador <nick> <source> <value>` | Sets a test counter (only with `permitirTestes`) | `imperiumcompeticao.admin` | Chat |

The console can use every command. Seasons and gymkhanas close on their own on the end date.

## Permissions
| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumcompeticao.admin` | Administration | `/competicaoadm` and all subcommands; editing the Colosseum; Realm Menu entry |
| `imperiumcompeticao.fora` (configurable in `permissaoFora`) | Staff | Left out of season and gymkhana rankings |

Default titles (permission groups given by `comandoTitulo`): `titulo_magnata`, `titulo_sabio_reino`, `titulo_incansavel`,
`titulo_matador_chefes`, `titulo_gladiador`, `titulo_heroi_invasoes`, `titulo_campeao_gincana`. Create these groups in your permission
system (or change the names in the config).

## Configuration
File: `mods/ImperiumHub_ImperiumCompeticao/config.json`. Reload: `/competicaoadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` / `prefixo` / `fusoHorario` | `pt-BR` / `&8[&6Coliseu&8] &r` / `America/Sao_Paulo` | Language, prefix and time zone |
| `apostasAtivas` | `false` | Turns money wagers on (also needs `arena.aposta.ligada` and the economy) |
| `banco.*` | off | See "Database (optional)" |
| `permissaoFora` | `imperiumcompeticao.fora` | Who is left out of the rankings |
| `comandoDinheiro` | `money add {uuid} {valor}` | Money prize command (only this format is accepted; anything else reverts to the default) |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Crate key command |
| `comandoTitulo` | `lp user {nick} parent add {grupo}` | Title command |
| `nomesChaves` | `comum`, `rara`, `epica`, `lendaria` | Rarity → crate name |
| `segundosLeitura` / `segundosSalvar` / `segundosPorComando` | `300` / `60` / `10` | Counter reading, saving and interval between prize commands |
| `permitirTestes` | `false` | Enables test commands and early closing. Keep `false` on a real server |
| `arena.ligada` | `true` | Turns the Colosseum on |
| `arena.mundo` / `centroX` / `centroY` / `centroZ` | `default` / `null` / `null` / `null` | Where the Colosseum is (`null` = world spawn; the floor is 1 block below) — change to your server's world (or use `arena centro`) |
| `arena.raio` | `13` | Colosseum inner radius (6–40); going past it + 2 blocks = loss |
| `arena.distanciaInicio` | `8` | Each duelist's distance from the centre at the start |
| `arena.blocos.piso` / `detalhe` / `base` / `vidro` / `centro` | `Rock_Stone_Brick` / `Rock_Marble_Brick` / `Rock_Stone` / `Glass_Block` / `Glass_Block_Yellow` | Building blocks (missing → `Rock_Stone`) |
| `arena.segundosConvite` / `segundosContagem` / `segundosMaximo` / `segundosFim` | `60` / `5` / `300` / `4` | Duel timers (past the maximum without a killing blow = draw) |
| `arena.filaMaxima` | `6` | Pairs waiting for the Colosseum |
| `arena.limiteDuplaDia` | `3` | ELO-counting duels per pair per day |
| `arena.diferencaEloFila` | `200` | ELO tolerance in the queue (grows 25 every 10 s of waiting) |
| `arena.eloInicial` / `fatorK` / `fatorKNovato` / `duelosNovato` | `1000` / `32` / `48` / `10` | ELO calculation |
| `arena.pontosVitoria` / `pontosEmpate` / `pontosCla` | `3` / `1` / `1` | Season and clan points |
| `arena.aposta.ligada` / `minimo` / `maximo` / `taxa` | `true` / `100` / `50000` / `0.05` | Wager (fee from 0 to 0.5) |
| `arena.anunciar` / `protegerConstrucao` / `soDanoDoAdversario` | `true` / `true` / `true` | Broadcasts, Colosseum protection and damage filter |
| `temporada.ligada` / `alinharComPasse` | `false` / `true` | Turns the season on (ships **off**: it is an example) and follows the Pass dates (ImperiumMissoes) |
| `temporada.id` / `nome` / `inicio` / `fim` | `t1` / `Temporada 1` / `2027-01-01` / `2027-03-31` (example) | Season without the Pass (`YYYY-MM-DD` dates) |
| `temporada.mostrar` | `10` | Ranking lines (3–50) |
| `temporada.categorias` | 6 categories | `id`, `nome`, `fonte`, `modo` (`ganho`/`absoluto`), `formato` (`reais`/`minutos`/`numero`), `unidade`, `minimo`, `premios`, `tituloGrupo`, `tituloNome` |
| `gincanas` | none (empty list; example under Installation) | `id`, `nome`, `inicio`, `fim` (`YYYY-MM-DDTHH:MM`), `descricao`, `missoes` (`id`, `nome`, `fonte`, `meta`, `pontos`), `premios`, `tituloGrupo`, `tituloNome`, `minimo`, `mostrar` |
| `tetos.dinheiroPorPremio` / `chavesPorPremio` / `dinheiroPorTemporada` / `dinheiroPorGincana` | `100000` / `3` / `600000` / `150000` | Prize caps (excess is cut and noted in the log) |
| `espelho.ligado` / `segundos` / `duelosHistorico` / `eventos` | `true` / `60` / `2000` / `true` | Database mirror (only acts with the database on) |

**Sources** accepted in categories and missions: `saldo`, `nivel_rpg`, `nivel_mmo`, `tempo`, `chefes`, `masmorras`, `abates_mobs`,
`abates_jogadores`, `votos`, `invasao_pontos`, `invasao_participacoes`, `arena_pontos`, `arena_vitorias`. `arena_pontos` and
`arena_vitorias` come from the plugin itself and work in any mode. The others are **read from the database**, from counter tables this
plugin doesn't fill (player counters and ImperiumInvasao's `invasao_heroi`): without that integration, categories and missions using them
stand still. On a server without it, build seasons and gymkhanas with the `arena_*` sources.

Data (source of truth, atomic writes with `.bak`): `dados/arena.json`, `dados/guardados/` (inventories of players in a duel — don't delete
with the server running), `dados/temporada.json`, `dados/hall.json`, `dados/gincanas.json`, `dados/premios.json`, `dados/contadores.json`.
Texts: `idiomas/<language>.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is validated by
the config class itself, the previous file becomes `.bak`, the plugin reloads on the spot and every change goes to the audit. Database
password and details never show up on the screen.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumcompeticao`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

ImperiumCompeticao requires Core 1.4.3+, so the panel is always available; editing `config.json` + `/competicaoadm recarregar` also works.

## Database (optional)
The plugin works in two modes, chosen by `banco.ligado`:
- **No database (`false`, factory default):** everything stays in files (`dados/`). Colosseum, ELO, history, clans, wagers, season,
  gymkhana, prizes, Hall, screens and audit work normally. Seasons and gymkhanas only move with the `arena_*` sources; nothing is
  mirrored out.
- **With MariaDB/MySQL (`true`):** the files **remain the source of truth**; the plugin **mirrors** the arena ranking, duel history,
  clans, seasons, podiums and gymkhanas to its own tables (for ranking pages on a website) and **reads** the other sources' counters, if
  their tables exist. Database down = rankings from those sources just stop moving; nothing is lost and it resumes on the next read.

To turn it on, fill in `config.json`: `banco.ligado: true`, `host`, `porta` (3306), `base`, `usuario`, `senha` and, optionally,
`parametros`, `tamanhoPool`, `segundosConectar` and `segundosConsulta`. The mirror tables **are not created by the plugin**: the SQL schema
comes in the download package — apply it to your database. Without the tables, the plugin warns once in the log and just doesn't mirror.
The password stays only in the server's `config.json`.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.

**Integrates with (optional — works without)**
- **ImperiumEssentials** 1.4.2+ — entry in the **Realm Menu** (Staff), **Back to menu** button, and its `/money` with single-use
  confirmation (`op=`), required to pay money prizes and for wagers.
- **VaultUnlocked** — economy for wagers.
- **SimpleClaims** — the player's clan (clan points in the Colosseum).
- **ImperiumMissoes** — the season follows the Pass dates.
- **LuckPerms** — titles by group.
- **Better LootBox** — crate keys in prizes.
- **ImperiumInvasao** — Invasion points and participations (with database).

**Recommended**
- **ImperiumRankup** · **ImperiumHistoria**.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| EssentialsPlus (economy) or any other mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: money prizes stay saved until staff pays them with `/competicaoadm pagar <nick>`. Nothing is ever paid twice. | For money rewards, let ImperiumEssentials 1.4.2+ own `/money`; otherwise prefer item or key rewards. |

## Installation
1. Stop the server.
2. Put ImperiumCore (1.4.3+) and `ImperiumCompeticao-1.2.7.jar` in `mods/` (and ImperiumEssentials, VaultUnlocked and SimpleClaims if you
   want money prizes, wagers and clans).
3. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumCompeticao/`.
4. Adjust `arena`, `temporada`, `gincanas` and the prize commands (Settings screen or `config.json`).
5. Create the title groups in your permission system and give `imperiumcompeticao.admin` to administration.
6. In game, run `/competicaoadm arena centro` at the chosen spot and then `/competicaoadm arena construir`.
7. If you want wagers, turn on `apostasAtivas` and run `/competicaoadm recarregar`.

The season ships turned off: set `temporada.ligada = true` with your own id, name and dates. No gymkhana ships ready: create yours in
`gincanas` (example below, in `config.json`, then `/competicaoadm recarregar`):

```json
"gincanas": [
  {
    "id": "exemplo", "nome": "Sample Gymkhana",
    "inicio": "2027-02-01T00:00", "fim": "2027-02-14T23:59",
    "descricao": "Two weeks of missions: every goal reached is worth points.",
    "missoes": [
      { "id": "tempo5h", "nome": "Play for 5 hours", "fonte": "tempo", "meta": 300, "pontos": 10 },
      { "id": "duelo1", "nome": "Win 1 duel in the Colosseum", "fonte": "arena_vitorias", "meta": 1, "pontos": 10 }
    ],
    "premios": [ { "dinheiro": 5000 }, { "dinheiro": 3000 }, { "dinheiro": 1000 } ],
    "tituloGrupo": "titulo_campeao_gincana", "tituloNome": "Gymkhana Champion",
    "minimo": 10, "mostrar": 10
  }
]
```

Uninstall: remove the jar. Data stays on disk and saved inventories come back when the plugin returns.

## How to translate
Texts live in `.lang` files (`key = text`, `&` colour codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` ships complete. Edit the copy the plugin creates in `mods/ImperiumHub_ImperiumCompeticao/idiomas/` and use
`/competicaoadm recarregar`. Screens, command replies and broadcasts follow the reader's game language (pt → pt-BR, en → en-US; other →
the server default). A missing key falls back to the default. Other languages without recompiling (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumCompeticao` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` →
`/imperiumcore idioma conferir ImperiumCompeticao <code>` → restart.

## Audit and logs
Everything goes to the **ImperiumCore central audit** (append-only, hash-chained journal; look up in `/auditoria`, Realm Menu › Staff):
- **Arena:** `arena.desafio`, `arena.aceitar`, `arena.recusar`, `arena.fila.entrar` / `arena.fila.sair`, `arena.sair`,
  `arena.duelo.inicio`, `arena.duelo.fim` (winner, reason, ELO), `arena.duelo.cancelar` — with the reason for every refusal.
- **Teleports with origin and destination:** `teleporte.arena.ida`, `teleporte.arena.volta`, `teleporte.arena.assistir`,
  `teleporte.arena.voltar`, `teleporte.arena.admin`.
- **Inventory:** `item.arena.foto` and `item.arena.devolver` (what was no longer in place is not recreated); `item.arena.soltar` and
  `bloco.arena.mexer` record refusals.
- **Money (balance before/after):** `dinheiro.arena.aposta`, `dinheiro.arena.pote`, `dinheiro.arena.devolver`, `dinheiro.premio.pagar`;
  `item.premio.chave`; `rank.premio.titulo`; `premio.guardar`.
- **Season and gymkhana:** `temporada.abrir` / `temporada.fechar`, `gincana.abrir`, `gincana.missao`, `gincana.fechar`.
- **Staff:** `admin.painel.abrir`, `admin.recarregar`, `admin.ler`, `admin.pagar`, `admin.arena.centro`, `bloco.arena.construir`,
  `admin.arena.cancelar`, `rank.arena.elo`, `admin.testar.*`.

**Nothing paid twice.** Every credit or prize is a Core **single-use operation** with a fixed id (wager pot and refund per duel, prize per
season/gymkhana, category and position). Closing the same season again doesn't create another prize; double click, two admins or a
restart midway → "request already recorded". Money goes by the player's UUID, with `op=` (the same id never credits twice). For wagers,
the open charge is recorded before the withdrawal and the decision (refund or pot) before settling; after a crash, startup redoes the
**same** credits and those already done come back as "repeated". Uncertain delivery stays **pending for staff** in `/auditoria` ›
Operations — never repeated on its own. Turning wagers off in the middle of a duel charges nothing.

**Safe mode.** If the audit journal stops writing: prizes aren't paid (they stay stored), wager duels don't start, and `pagar`, closing
season/gymkhana, setting ELO and tests are refused with a warning. Duels without wagers, rankings, screens and lookups keep working.

**Technical log.** Warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumCompeticao/YYYY-MM-DD.jsonl`, with the operation id.

**Honest limits:** the balance belongs to the economy provider — we record what it reported. Keys (Better LootBox) and title (LuckPerms) via
console have no single-use confirmation: if the command doesn't confirm, it stays pending for staff to check. Items delivered to the
inventory are saved immediately; chests, blocks and items on the ground depend on the world save (10 s).

## FAQ
- **Do I lose my items in a duel?** No. The inventory is saved first and returned at the end. Potions and arrows used in the fight don't
  come back.
- **The server crashed mid-duel. Now what?** On your next login you go back to where you were with your inventory; an open wager is
  settled from the record (or left to staff if the charge was uncertain).
- **The wager option doesn't show.** Turn on `apostasAtivas` (and `arena.aposta.ligada`) and check that there's an economy (VaultUnlocked)
  and ImperiumEssentials 1.4.2+.
- **Can I farm ELO with an alt?** Not worth it: at most 3 counting duels per pair per day, and giving up before 30 s is a friendly.
- **Where does the wager fee go?** It leaves the economy (5%) to hold inflation. Wagers never create money.
- **Why doesn't the season ranking move?** Categories with sources outside `arena_*` depend on counters in the database; without them, the
  count stands still. Use the `arena_*` sources or connect the integration.
- **The money prize wasn't paid.** ImperiumEssentials 1.4.2+ is required (its `/money` with single-use confirmation); without it, the prize
  stays stored and is never paid twice. Use `/competicaoadm pagar <nick>` with the player online.

## Version history
- **1.2.7** (2026-12-24) — neutral factory defaults: the sample season ships turned off (`temporada.ligada = false`, "Temporada 1") and no gymkhana ships ready (example in the manual); existing configs stay the same.
- **1.2.6** (2026-12-23) — amounts in the server currency (symbol from ImperiumCore 1.4.4+; with an older Core, "$"); `/competicaoadm status` and `recarregar` in the language of whoever asks (pt-BR and en-US); factory Colosseum in the `default` world centred on the world spawn (`centroX/Y/Z` = null).
- **1.2.5** (2026-12-23) — optional database with `banco.ligado` (new installs without a database; requires ImperiumCore 1.4.3+).
- **1.2.4** — wagers rewritten with no money lost or duplicated (charge recorded before withdrawal, double settlement blocked, turning off
  midway charges nothing), prizes by UUID, `/duelo`, `/temporada` and `/gincana` screens in the new layout (challenge by picking the
  player from a list, categories as buttons, pages), gymkhanas in a list on the admin panel and full en-US.
- **1.2.3** — options editable in the ImperiumCore 1.4+ settings panel.
- **1.2.1** — security review: 3-state wager charge, economy checked through the API, staff requests without duplicates, real actor for
  screen buttons, current name in commands.
- **1.2.0** — central audit, single-use operations on every credit and prize, safe resume, safe mode, technical log and per-player language.
- **1.1.0** — Imperium-style screens, admin panel on screen, Realm Menu entry, pt-BR and en-US.
- **1.0.0–1.0.1** — first version (Colosseum, Seasons and Gymkhana) and security review.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.en.md) | Clan wars. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.en.md) | Scheduled cooperative boss fight. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.en.md) | Daily reward, quests and season pass. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.en.md) | Block and chest logging with rollback. |
