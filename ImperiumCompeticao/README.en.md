<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumCompeticao — 1v1 PvP Colosseum, Seasons and Gymkhana
> Version 1.0.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Author: ImperiumHub

> **Warning (1.2.0): money wagers are turned off in this version, awaiting review; do not turn them back on without an independent review.**
> The `apostasAtivas` option (config.json) defaults to `false`: a challenge with a wager is refused with a notice and no path
> charges, refunds or pays a wager. Duels without wagers, seasons and gymkhanas work normally. Old wagers from an interrupted duel
> are neither paid nor refunded automatically: they go to the staff in `/auditoria` › Operations.

## What it does
ImperiumCompeticao bundles three competition modes into one plugin, with a 4-tab screen (Colosseum, Season, Gymkhana and Hall).

**Colosseum (1v1 PvP Arena):** challenge someone with `/duelo <player>` (optional wager) or join the **ranked queue** by ELO with `/duelo fila`. Fights take place in a Colosseum the plugin builds itself. **Nobody dies** — the fatal blow decides — and **nothing is lost**: the inventory is saved to disk before the fight and returned at the end, with the player sent back to where they came from. Wins against another clan add points to the clan.

**Seasons:** rankings per category (money earned, skill levels, playtime, bosses, Colosseum points and Invasion points), measuring what each player **gained since the season started**. At the end, podium rewards, a permanent title for 1st place and an entry in the **Season Hall**. Nothing is wiped from players; only the count restarts.

**Gymkhana:** an event with a period and a list of missions; each goal reached gives points immediately, and at the end the top 3 get rewards and 1st place gets the champion title.

## Features
- Direct challenge with a 60 s invite, escrowed wager (R$ 100 to R$ 50,000) and a 5% fee removed from the economy.
- Ranked queue by ELO (tolerance grows with waiting time), starting ELO 1000 and a higher K factor for newcomers.
- Anti-farm: at most 3 ELO duels per pair per day; forfeits before 30 s count as friendly.
- Inventory saved in the game's own format and returned slot by slot (quantities never increase).
- Automatic return on next login if the server goes down mid-fight, with the wager refunded.
- PvP only between the two duelists, even in a world with PvP disabled; spectators in the stands.
- Colosseum built by command through the block API and protected against editing.
- Seasons with 6 configurable categories, optionally following the ImperiumMissoes Pass dates.
- Gymkhanas with goal-based missions, points, rewards and title.
- Rewards through configurable commands, with caps per reward, per season and per gymkhana, and an offline queue.
- Optional MariaDB/MySQL mirror for ranking pages on a website.

## Screens (version 1.1.0)

Admin panel on screen (`/competicaoadm` with no subcommand): reread counters, view player in season, pay stored prizes, set Elo, close season and contest. `arena centro/construir/cancelar/ir` (typer's position) and `testar` stay in chat.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/duelo` | `/duelo` | Opens the screen on the Colosseum tab | free | Screen |
| `/duelo <player>` | `/duelo <player> [wager]` | Challenges a player (optional wager) | free | Chat |
| `/duelo aceitar` / `recusar` | `/duelo aceitar` · `/duelo recusar` | Answers the invite | free | Chat |
| `/duelo fila` | `/duelo fila` | Joins/leaves the ranked queue | free | Chat |
| `/duelo sair` | `/duelo sair` | Forfeits the duel or leaves the queue | free | Chat |
| `/duelo assistir` / `voltar` | `/duelo assistir` · `/duelo voltar` | Goes to the stands and back | free | Chat |
| `/duelo ranking` | `/duelo ranking` | ELO ranking | free | Chat |
| `/duelo historico` | `/duelo historico` | Your latest duels | free | Chat |
| `/duelo clas` | `/duelo clas` | Clan ranking | free | Chat |
| `/duelo regras` | `/duelo regras` | Colosseum rules | free | Chat |
| `/duelo ver` | `/duelo ver <nick>` | A player's duel record | free | Chat |
| `/temporada` | `/temporada` | Opens the screen on the Season tab | free | Screen |
| `/temporada top` | `/temporada top <category>` | Ranking of a category (`riqueza`, `nivel`, `tempo`, `chefes`, `arena`, `invasao`) | free | Chat |
| `/temporada hall` | `/temporada hall` | Season Hall | free | Chat |
| `/temporada regras` | `/temporada regras` | Season rules | free | Chat |
| `/temporada ver` | `/temporada ver <nick>` | A player's position | free | Chat |
| `/gincana` | `/gincana` | Opens the screen on the Gymkhana tab | free | Screen |
| `/gincana missoes` | `/gincana missoes` | Missions and your progress | free | Chat |
| `/gincana top` | `/gincana top` | Gymkhana ranking | free | Chat |
| `/gincana regras` | `/gincana regras` | Gymkhana rules | free | Chat |
| `/gincana ver` | `/gincana ver <nick>` | A player's points | free | Chat |

From the console, `/duelo` shows the ranking.

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/competicaoadm status` | `/competicaoadm status` | Summary | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm recarregar` | `/competicaoadm recarregar` | Reloads config and languages | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm ler` | `/competicaoadm ler` | Reads the counters now | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm pagar` | `/competicaoadm pagar <nick>` | Delivers stored rewards | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena centro` | `/competicaoadm arena centro` | Sets the Colosseum center where you stand | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena construir` | `/competicaoadm arena construir` | Builds the Colosseum | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena cancelar` | `/competicaoadm arena cancelar` | Cancels the running duel | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena ir` | `/competicaoadm arena ir` | Teleports to the Colosseum | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena elo` | `/competicaoadm arena elo <nick> <elo>` | Sets a player's ELO | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm temporada ver` | `/competicaoadm temporada ver <nick>` | A player's season details | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm temporada fechar` | `/competicaoadm temporada fechar` | Closes the season (only with `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm gincana fechar` | `/competicaoadm gincana fechar <id>` | Closes a gymkhana (only with `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm testar duelo` | `/competicaoadm testar duelo <a> <b> <winner>` | Records a test duel (only with `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm testar contador` | `/competicaoadm testar contador <nick> <source> <value>` | Sets a test counter (only with `permitirTestes`) | `imperiumcompeticao.admin` | Chat |

The console can use every command.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumcompeticao.admin` | Administration | `/competicaoadm` and all subcommands; editing the Colosseum |
| `imperiumcompeticao.fora` (configurable in `permissaoFora`) | Staff | Excluded from season and gymkhana rankings |

Default titles (permission groups granted through `comandoTitulo`): `titulo_magnata`, `titulo_sabio_reino`, `titulo_incansavel`, `titulo_matador_chefes`, `titulo_gladiador`, `titulo_heroi_invasoes`, `titulo_campeao_gincana`.

## Configuration
File: `mods/ImperiumHub_ImperiumCompeticao/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` / `prefixo` / `fusoHorario` | `pt-BR` / `&8[&6Coliseu&8] &r` / `America/Sao_Paulo` | Language, prefix and time zone |
| `banco.*` | empty | MariaDB/MySQL connection (counters and mirror) |
| `usarBancoDaPonte` | `true` | With `banco` empty, borrows the ImperiumPonte connection |
| `permissaoFora` | `imperiumcompeticao.fora` | Who is excluded from rankings |
| `comandoDinheiro` / `comandoChave` / `comandoTitulo` | `money add {nick} {valor}` / `lootbox givekey {nick} {caixa} {qtd}` / `lp user {nick} parent add {grupo}` | Reward commands |
| `nomesChaves` | rarity → crate name | Crate names |
| `segundosLeitura` / `segundosSalvar` / `segundosPorComando` | `300` / `60` / `10` | Counter reading, saving and interval between reward commands |
| `permitirTestes` | `false` | Enables test commands |
| `arena.ligada` | `true` | Enables the Colosseum |
| `arena.mundo` / `centroX` / `centroY` / `centroZ` / `raio` | `minijogos` / `0.5` / `100` / `80.5` / `13` | Colosseum location |
| `arena.distanciaInicio` | `8` | Distance between duelists at start |
| `arena.blocos.piso` / `detalhe` / `base` / `vidro` / `centro` | `Rock_Stone_Brick` / `Rock_Marble_Brick` / `Rock_Stone` / `Glass_Block` / `Glass_Block_Yellow` | Construction blocks |
| `arena.segundosConvite` / `segundosContagem` / `segundosMaximo` / `segundosFim` | `60` / `5` / `300` / `4` | Duel timings |
| `arena.filaMaxima` | `6` | Pairs waiting |
| `arena.limiteDuplaDia` | `3` | ELO duels per pair per day |
| `arena.diferencaEloFila` | `200` | Queue ELO tolerance |
| `arena.eloInicial` / `fatorK` / `fatorKNovato` / `duelosNovato` | `1000` / `32` / `48` / `10` | ELO calculation |
| `arena.pontosVitoria` / `pontosEmpate` / `pontosCla` | `3` / `1` / `1` | Season and clan points |
| `arena.aposta.ligada` / `minimo` / `maximo` / `taxa` | `true` / `100` / `50000` / `0.05` | Wager |
| `arena.anunciar` / `protegerConstrucao` / `soDanoDoAdversario` | `true` / `true` / `true` | Announcements, protection and damage filter |
| `temporada.ligada` / `alinharComPasse` | `true` / `true` | Enables and follows the Pass dates (ImperiumMissoes) |
| `temporada.id` / `nome` / `inicio` / `fim` | `t1` / name / `2026-12-22` / `2027-01-31` | Season without the Pass |
| `temporada.mostrar` | `10` | Ranking lines |
| `temporada.categorias` | 6 categories | `id`, `nome`, `fonte`, `modo`, `formato`, `unidade`, `minimo`, `premios`, `tituloGrupo`, `tituloNome` |
| `gincanas` | 1 sample gymkhana | `id`, `nome`, `inicio`, `fim`, `descricao`, `missoes` (`id`, `nome`, `fonte`, `meta`, `pontos`), `premios`, `tituloGrupo`, `tituloNome`, `minimo`, `mostrar` |
| `tetos.dinheiroPorPremio` / `chavesPorPremio` / `dinheiroPorTemporada` / `dinheiroPorGincana` | `100000` / `3` / `600000` / `150000` | Reward caps |
| `espelho.ligado` / `segundos` / `duelosHistorico` / `eventos` | `true` / `60` / `2000` / `true` | Database mirror |

Sources accepted in categories and missions: `saldo`, `nivel_rpg`, `nivel_mmo`, `tempo`, `chefes`, `masmorras`, `abates_mobs`, `abates_jogadores`, `votos`, `invasao_pontos`, `invasao_participacoes`, `arena_pontos`, `arena_vitorias`. Only the last two come from the plugin itself; the others are read from the database maintained by ImperiumPonte (and ImperiumInvasao).

Data (source of truth, atomic writes with `.bak`): `dados/arena.json`, `dados/guardados/` (inventories of players in a duel — do not delete while the server is running), `dados/temporada.json`, `dados/hall.json`, `dados/gincanas.json`, `dados/premios.json`, `dados/contadores.json`.
Texts: `mods/ImperiumHub_ImperiumCompeticao/idiomas/<language>.lang`.
Reload: `/competicaoadm recarregar`.

## Dependencies
- **Required:** ImperiumHub:ImperiumCore.
- **Optional:** ImperiumHub:ImperiumPonte (database with season/gymkhana counters) · ImperiumHub:ImperiumMissoes (Pass dates) · TheNewEconomy:VaultUnlocked (wagers) · Buuz135:SimpleClaims (clans) · LuckPerms:LuckPerms (titles) · fof1092:EssentialsPlus (money command) · GilloDaby:Better LootBox (keys).
- **Database:** JSON files are the source of truth; MariaDB/MySQL to read counters and mirror rankings (without a database, seasons and gymkhanas stand still, but nothing is lost).
- **Other Imperium plugins:** ImperiumPonte, ImperiumMissoes and ImperiumInvasao, optional.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- ImperiumCore `*`.

**Integrates with (optional — works without them)**
- **ImperiumEssentials** — With **ImperiumEssentials** (1.3.0+), it shows up in the **Realm Menu** (Adventure category) opening the screens and the admin panel. Without it, everything works the same through commands.
- **VaultUnlocked** — bets and money prizes.
- **EndgameAndQoL**, **MajorDungeons**, **GoneFishing** — contest point sources.
- **ImperiumVotos** — votes count in the contest.

**Recommended**
- **ImperiumRankup** · **ImperiumHistoria**.

## Installation
1. Stop the server.
2. Put the ImperiumCore and ImperiumCompeticao jars in `mods/` (plus VaultUnlocked/SimpleClaims if you want wagers and clans).
3. Start the server and adjust `arena`, `temporada`, `gincanas` and the reward commands in `config.json`.
4. Create the title groups in your permission system and give `imperiumcompeticao.admin` to administrators.
5. In game, run `/competicaoadm arena construir` once (or `/competicaoadm arena centro` first, to choose the spot).
6. Run `/competicaoadm recarregar`.

To uninstall, remove the jar; data stays on disk and saved inventories are returned when the plugin comes back.

## FAQ
**Do I lose my items in a duel?** No. The inventory is saved beforehand and returned at the end. Potions and arrows used during the fight are not returned.

**The server went down mid-duel. Now what?** On your next login you go back to where you were with your inventory, and the wager is refunded.

**Can I farm ELO with an alt account?** It doesn't pay off: at most 3 counted duels per pair per day, and forfeits before 30 s are friendly.

**Where does the wager fee go?** It is removed from the economy (5%) to curb inflation. Wagers never create money.

**Why doesn't the season ranking move?** It depends on reading the counters from the database every 5 minutes; without the database, the count stands still.

## How to translate
Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` is complete. To change a text, edit the copy the plugin creates in `mods/ImperiumHub_Competicao/idiomas/` and reload with the admin command. Each player sees the screens in their own game language (pt → pt-BR, en → en-US; anything else → the server default). Missing keys fall back to the default. New community languages (e.g. `es-ES.lang`) come through ImperiumCore's central language scheme.

## Audit and logs
Since 1.2.0 the plugin writes to the **ImperiumCore central audit log** (append-only journal with a hash chain + database copy;
query it with `/auditoria`, Realm Menu › Staff):
- **Arena:** `arena.desafio`, `arena.aceitar`, `arena.recusar`, `arena.fila.entrar` / `arena.fila.sair`, `arena.sair`,
  `arena.duelo.inicio` (duel, opponent, ranked, wager), `arena.duelo.fim` (winner, reason, ELO before/change, season),
  `arena.duelo.cancelar` — with the reason for every refusal (no balance, safe mode, inventory snapshot failed…).
- **Teleports with origin and destination:** `teleporte.arena.ida` (to the Colosseum), `teleporte.arena.volta` (back to where the
  player came from), `teleporte.arena.assistir`, `teleporte.arena.voltar` and `teleporte.arena.admin` (`/competicaoadm arena ir`).
- **Inventory:** `item.arena.foto` (items stored before the duel and where the player was) and `item.arena.devolver` (return;
  anything no longer in place is NOT recreated). `item.arena.soltar` and `bloco.arena.mexer` record refusals (at most 1 every 3 s).
- **Money (balance before/after):** `dinheiro.arena.aposta` (charge), `dinheiro.arena.pote`, `dinheiro.arena.devolver` and, for
  prizes, `dinheiro.premio.pagar`; keys `item.premio.chave`; title `rank.premio.titulo`; `premio.guardar` when a prize is queued.
- **Season and gymkhana:** `temporada.abrir` / `temporada.fechar` (podium), `gincana.abrir`, `gincana.missao` (points
  before/after), `gincana.fechar`.
- **Staff:** `admin.painel.abrir`, `admin.recarregar`, `admin.ler`, `admin.pagar`, `admin.arena.centro`, `bloco.arena.construir`
  (center, radius, blocks placed), `admin.arena.cancelar`, `rank.arena.elo` (ELO before/after), `admin.testar.*`.

**Nothing paid twice.** Every credit or prize is a Core **single-use operation** with a deterministic id: pot
`arena:<duel>:pote`, wager refund `arena:<duel>:<player>:devolve`, season prize `temporada:<id>:<category>:<place>:din|cx:<box>|tit`,
gymkhana prize `gincana:<id>:<place>:…`. Closing the same season again creates no new prize; double clicks, two admins or a
restart halfway → "request already recorded". Money paid through a console command carries `op=<ref>` (ImperiumEssentials 1.4.0
contract: the same ref never credits twice). Before a wager is settled, the decision (refund or pot) is written to the duel file;
after a crash the server redoes the **same** credits and the ones already done come back as "repeated". An uncertain delivery (no
answer from the economy, unconfirmed command) stays **pending for the staff** in `/auditoria` › Operations — never repeated on its
own. On restart, an operation is only closed automatically when its id is stored in the plugin data (`premios.json`/`arena.json`);
without that proof, the staff decides.

**Safe mode.** If the audit journal stops writing: prizes are not paid (they stay queued), wager duels do not start, and staff
`pagar`, closing a season/gymkhana, ELO changes and tests are refused with a notice. Duels without wagers, rankings, screens and
queries keep working.

**Technical log.** Warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumCompeticao/YYYY-MM-DD.jsonl` with the
operation id as correlation; handled failures are never swallowed.

**Language.** Screens, command replies and announcements follow the reader's game language through ImperiumCore (pt → pt-BR,
en → en-US and community languages in `idiomas/`).

**Not recorded / honest limits:** the wallet balance belongs to the economy provider — we record what it reported. Keys (Better
LootBox) and titles (LuckPerms) given by console have no `op=`: if the command does not confirm, it stays pending for the staff to
check in game. If the server dies between charging the wager and writing the duel to disk (a split second), the charge is in the
audit log but the automatic refund does not happen — the staff refunds it from the record.

### New guarantees in 1.2.1 (security review, Dec 23, 2026)
- **Economy checked:** the plugin checks through the API who owns `/money`. Console credits only run with ImperiumEssentials 1.4.2+ (with an `op=` derived from the operation; an `op=` written in the config is ignored). Without it, `/money` does not run and is never retried.
- **An unclear answer is not a refusal:** when the economy does not answer clearly, the operation stays pending for the staff in /auditoria › Operations — nothing is refunded or retried on its own.
- **Staff requests:** a double click or two admins sending the same request deliver only once (request id, no clock, with an anti-double-click window).
- **Who did it:** a screen button is recorded as the admin who pressed it; the console only appears when it really was the console.
- **Current name:** reward commands with `{nick}` use the player's current name (a renamed player is never paid under someone else's name).
- **Honest limit:** items delivered to the inventory are saved right away; chests, blocks and items on the ground depend on the world save (10 s).
- **In this plugin:** A bet with an unclear charge stays pending; with bets off no arena credit goes out on its own; a duel being prepared cannot be cancelled.

## Version history
- **1.2.1** (Dec 23, 2026) — security review: A bet with an unclear charge stays pending; with bets off no arena credit goes out on its own; a duel being prepared cannot be cancelled. Economy checked through the API (ImperiumEssentials 1.4.2+), unclear answers pending for the staff, staff requests without clock, real actor for screen buttons, current name in commands.
- **1.2.0** (2026-12-23) — central audit of every effect (duels, teleports with origin and destination, inventory, wagers and prizes with balance before/after, season, gymkhana, staff actions), single-use operation with a deterministic id for every credit and prize (money with `op=`), safe recovery after a crash, safe mode, technical log and per-player language in chat and announcements too.
- **1.1.0** (2026-12-23) — screens in the standard ImperiumTale layout (path, tabs, Back, Home, Back to menu with ImperiumEssentials, confirmation that runs exactly what it showed), admin panel on screen, Realm Menu entries, texts in pt-BR and en-US. Admin panels let you pick the player from the online list (instead of typing the nick), commands suggest nicks while typing (Tab), and no failure is silently swallowed.

## License
To be defined (All rights reserved until defined).
