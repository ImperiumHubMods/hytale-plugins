<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumHistoria — NPC storyline, Adventurers' Guild and Crafts
> Version 1.0.0 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Author: ImperiumHub

## What it does
ImperiumHistoria adds three progression systems told through NPCs.

**The Shadow over the Kingdom:** a storyline in 5 chapters of 5 steps each, told by NPCs in a hall near spawn. Each step has its own dialogue and objectives — reach a place, defeat creatures, gather blocks or crops, craft, deliver items to the NPC, enter a dungeon, beat a boss. The current NPC shows **on the map and the compass**. At three moments the player makes **choices** that change future dialogue and the final title. Each chapter requires a minimum RPG level.

**Adventurers' Guild:** a board with hunting, dungeon, gathering and delivery contracts that refreshes every 6 hours. Completing contracts gives money and **reputation** in 6 tiers, unlocking more simultaneous contracts, payment bonuses, better contracts and titles.

**Kingdom Crafts:** a prestige layer over MMOSkillTree's crafting skills. On reaching the Apprentice (10), Journeyman (25), Master (50) and Grandmaster (100) ranks, the player gets a one-time reward (retroactive too), an announcement and titles.

Everything shows up in the **Adventurer's Book**, a screen with History, Guild, Crafts and Titles tabs; NPC conversations open in a dialogue screen with buttons.

## Features
- 5 chapters × 5 steps, with choices that change dialogue and the final title; all content editable in `historia.json`.
- 9 objective types: `MATAR`, `QUEBRAR`, `COLHER`, `CRAFTAR`, `CHEFE`, `MASMORRA`, `MUNDO`, `DISTANCIA`, `ENTREGAR`.
- Triggers based on events the game and mods already fire (player-placed blocks do not count as gathering).
- Map marker for the current NPC, on-screen title and login reminder.
- Guild with a per-player board, deadlines, reputation and daily caps on money, keys and contracts.
- Crafts with prestige ranks over 13 MMOSkillTree skills (reads the level only; gives no XP).
- Earned titles can be shown or hidden in chat by the player.
- Rewards via configurable commands (money, keys), RPGLeveling XP and titles through permission groups.
- Optional MariaDB/MySQL mirror for a chronicle page on a website.

## Screens (version 1.1.0)

Admin panel on screen (`/historiaadm` with no subcommand): view player, objectives, board, stage, reputation, trade, contract, talk to NPC, reset (story, guild, trades, everything) and view NPC — each button runs the command with the clicker's permissions; dangerous actions show the exact line first. `simular` stays in chat.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/historia` | `/historia` | Opens the Adventurer's Book on the History tab | free | Screen |
| `/historia falar` | `/historia falar <npc>` | Talks to an NPC (within 8 blocks; this is what clicking the NPC runs) | free | Screen |
| `/historia diario` | `/historia diario` | Current step and objectives | free | Chat |
| `/historia titulo` | `/historia titulo <id>` | Shows/hides a title in chat | free | Chat |
| `/guilda` | `/guilda` | Opens the Book on the Guild tab | free | Screen |
| `/guilda contratos` | `/guilda contratos` | Contract board | free | Chat |
| `/guilda aceitar` | `/guilda aceitar <id>` | Accepts a contract | free | Chat |
| `/guilda desistir` | `/guilda desistir <id>` | Abandons a contract | free | Chat |
| `/guilda renovar` | `/guilda renovar` | Refreshes the board now (Silver reputation or higher) | free | Chat |
| `/guilda entregar` | `/guilda entregar` | Delivers items for delivery contracts | free | Chat |
| `/oficios` | `/oficios` | Opens the Book on the Crafts tab | free | Screen |
| `/oficios lista` | `/oficios lista` | Rank of each craft | free | Chat |

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/historiaadm status` | `/historiaadm status` | Summary and detected integrations | `imperiumhistoria.admin` | Chat |
| `/historiaadm recarregar` | `/historiaadm recarregar` | Reloads config, `historia.json` and languages | `imperiumhistoria.admin` | Chat |
| `/historiaadm ver` | `/historiaadm ver <nick>` | A player's progress | `imperiumhistoria.admin` | Chat |
| `/historiaadm etapa` | `/historiaadm etapa <nick> <step>` | Moves the player to a step (e.g. `c1e1`) | `imperiumhistoria.admin` | Chat |
| `/historiaadm objetivos` | `/historiaadm objetivos <nick>` | The player's current objectives | `imperiumhistoria.admin` | Chat |
| `/historiaadm falar` | `/historiaadm falar <nick> <npc> [--acao=ver\|aceitar\|entregar\|concluir\|decidir\|escolher] [--arg=<value>]` | Simulates a player's conversation with an NPC | `imperiumhistoria.admin` | Chat |
| `/historiaadm resetar` | `/historiaadm resetar <historia\|guilda\|oficios\|tudo> <nick>` | Resets part of the progress | `imperiumhistoria.admin` | Chat |
| `/historiaadm reputacao` | `/historiaadm reputacao <nick> <points>` | Sets Guild reputation | `imperiumhistoria.admin` | Chat |
| `/historiaadm simular` | `/historiaadm simular <matar\|quebrar\|colher\|craftar\|chefe\|masmorra\|mundo\|distancia\|entregar> <nick> <value> [--qtd=<n>]` | Simulates an objective trigger | `imperiumhistoria.admin` | Chat |
| `/historiaadm oficio` | `/historiaadm oficio <nick> <SKILL> <level>` | Simulates a craft level | `imperiumhistoria.admin` | Chat |
| `/historiaadm quadro` | `/historiaadm quadro <nick>` | The player's contract board | `imperiumhistoria.admin` | Chat |
| `/historiaadm contrato` | `/historiaadm contrato <nick> <id>` | Gives a contract to the player | `imperiumhistoria.admin` | Chat |
| `/historiaadm npc` | `/historiaadm npc <id>` | Saves your position as the NPC's (marker and talk distance) | `imperiumhistoria.admin` | Chat |

The console can use every administration command.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumhistoria.admin` | Administration | `/historiaadm` and all subcommands |

Titles are `titulo_*` permission groups granted by the command in `titulos.comandoPor`.

## Configuration
File: `mods/ImperiumHub_ImperiumHistoria/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` / `prefixo` / `fusoHorario` | `pt-BR` / `&8[&6Crônica&8] &r` / `America/Sao_Paulo` | Language, prefix and time zone |
| `banco.*` | empty | Optional MariaDB/MySQL connection for the mirror |
| `usarBancoDaPonte` | `true` | With `banco` empty, borrows the ImperiumPonte connection |
| `spawn.mundo` / `x` / `y` / `z` | `default` / `757.5` / `108` / `478.5` | Spawn reference (distances and relative NPC positions) — set it for your map |
| `posicoesNpc` | `{}` | Positions saved with `/historiaadm npc` |
| `distanciaFalar` | `8` | Maximum talk distance |
| `exigirNivelRpg` | `true` | Requires an RPG level per chapter |
| `guilda.ofertas` / `horasQuadro` / `horasPrazo` | `4` / `6` / `24` | Board contracts, refresh and deadline |
| `guilda.chancesChave` / `caixaPorTier` | default tables | Key chance and crate per tier |
| `guilda.tetoDinheiroDia` / `tetoChavesDia` / `tetoContratosDia` | `60000` / `4` / `12` | Daily caps |
| `oficios.ativo` / `minutosReler` / `anunciar` | `true` / `10` / `true` | Crafts |
| `avisos.tituloNaTela` / `lembreteLogin` / `segundosAposEntrar` | `true` / `true` / `10` | Notices |
| `avisos.marcadorNoMapa` / `iconeMapa` / `anunciarCapitulo` | `true` / `Temple_GatewayCTA.png` / `true` | Marker and announcements |
| `titulos.ativo` / `comandoPor` / `comandoTirar` | `true` / `lp user {nick} parent add {grupo}` / `lp user {nick} parent remove {grupo}` | Titles |
| `espelho.segundos` / `eventos` | `60` / `true` | Database mirror |
| `nomesChaves` | rarity → crate name | Crate names |
| `comandoDinheiro` / `comandoChave` | `money add {nick} {valor}` / `lootbox givekey {nick} {caixa} {qtd}` | Reward commands |
| `permitirJogadorTeste` | `false` | Testing only |
| `segundosSalvar` / `segundosPorComando` / `segundosPosicao` | `30` / `10` / `5` | Saving, interval between commands and position check |

Content: `mods/ImperiumHub_ImperiumHistoria/historia.json` (created from the default inside the jar: NPCs, chapters, steps, dialogue, choices, contracts and crafts; edit it and run `/historiaadm recarregar`).
Data (source of truth): `dados/jogadores/<uuid>.json` (with `.bak`) and `dados/nicks.json`.
Interface texts: `mods/ImperiumHub_ImperiumHistoria/idiomas/<language>.lang`.

## Dependencies
- **Required:** ImperiumHub:ImperiumCore.
- **Optional:** com.electro:HyCitizens (clickable NPCs that run `historia falar <id>`) · Ziggfreed:MMOSkillTree (Crafts) · Zuxaw:RPGLeveling (level per chapter and XP rewards) · Config:Endgame&QoL (bosses) · MAJOR76:MajorDungeons (dungeons) · fof1092:EssentialsPlus (money) · GilloDaby:Better LootBox (keys) · LuckPerms:LuckPerms (titles) · TheNewEconomy:VaultUnlocked · ImperiumHub:ImperiumPonte (database connection).
- **Database:** JSON files for the game; MariaDB/MySQL **optional**, only for the mirror.
- **Other Imperium plugins:** ImperiumPonte, optional.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- ImperiumCore `*`.

**Integrates with (optional — works without them)**
- **ImperiumEssentials** — With **ImperiumEssentials** (1.3.0+), it shows up in the **Realm Menu** (Adventure category) opening the screens and the admin panel. Without it, everything works the same through commands.
- **ImperiumMissoes** and **ImperiumTempo** — progress that ties into the story.

**Recommended**
- **ImperiumMissoes** · **ImperiumCompeticao**.

## Installation
1. Stop the server.
2. Put the ImperiumCore and ImperiumHistoria jars in `mods/` (plus any optional mods you want to use).
3. Start the server: the default `historia.json` is created.
4. Adjust `spawn` and, if needed, edit `historia.json` for your map and mods.
5. Create the NPCs in HyCitizens with the click action `historia falar <npc id>`; then, standing where each NPC is, run `/historiaadm npc <id>`.
6. Create the title groups, give `imperiumhistoria.admin` to administrators and run `/historiaadm recarregar`.

## FAQ
**Can I replay the story?** The story pays out once per lifetime. Only administrators can reset it with `/historiaadm resetar`.

**Why didn't a block I placed and broke count?** Player-placed blocks do not count for gathering, to prevent abuse.

**Do Crafts give skill XP?** No. They only read the MMOSkillTree level and reward the prestige ranks.

**I did lots of contracts and payment stopped.** The Guild has daily caps (money, keys and contracts). The excess is cut and you are notified.

**How do I change NPC dialogue?** Edit `historia.json` and run `/historiaadm recarregar`.

## How to translate
Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` is complete. To change a text, edit the copy the plugin creates in `mods/ImperiumHub_Historia/idiomas/` and reload with the admin command. Each player sees the screens in their own game language (pt → pt-BR, en → en-US; anything else → the server default). Missing keys fall back to the default. New community languages (e.g. `es-ES.lang`) come through ImperiumCore's central language scheme.

## Audit and logs
Since 1.2.0 the Chronicle writes to the **ImperiumCore central audit** (append-only journal with a hash chain + database copy;
browse it with `/auditoria`, Realm Menu › Staff):
- Story: `historia.etapa.aceitar`, `historia.etapa.concluir` (stage, chapter, choice), `historia.capitulo.concluir`, `historia.fim`.
- Items handed to the NPCs/Master (they leave the inventory BEFORE the reward exists): `item.historia.entregar` and
  `item.contrato.entregar` (item filter, amount consumed, progress before/after).
- Guild: `contrato.aceitar` (and refusals: not offered, limit, daily cap), `contrato.abandonar`, `contrato.vencer`, `contrato.concluir`
  (completion number), `contrato.quadro.renovar`; reputation `reputacao.ganhar` (guild faction, points and level before/after) and `reputacao.nivel`.
- Trades: `oficio.grau`, `oficio.marco`. Titles: `titulo.historia.ganhar`, `titulo.historia.alternar`.
- Rewards: `premio.historia.criar` (what will be delivered) and one event per part — `premio.historia.dinheiro` (amount),
  `premio.historia.chave` (crate and amount), `premio.historia.xp`, `premio.historia.titulo` (group) — with the outcome (delivered,
  repeated/already delivered, deferred, refused, uncertain) and `premio.historia.parcial` (what went out and what stayed with the staff).
- Admin: `admin.painel`, `admin.recarregar`, `admin.etapa`/`admin.objetivos`/`admin.resetar`/`admin.reputacao` (before/after),
  `admin.simular`, `admin.oficio`, `admin.quadro`, `admin.contrato`, `admin.falar`, `admin.npc`, `admin.teste-premio`.

**Nothing delivered twice.** Each completion (stage, contract, rank, milestone, title) takes the next number of a per-player counter,
saved in the SAME player file, in the same change: the reward id is `historia:<uuid>:<source>:<ref>:<n>` and each part (money, key,
XP, title) is an ImperiumCore **single operation**. The player file is written (atomic swap, one write at a time, an old snapshot
never overwrites a newer one) BEFORE reserving; the delivered id goes into the file. A double click does not complete twice (the
stage already moved on); a restart in the middle → an operation already reserved never runs again. Money only through
`money add … op=<ref>` from ImperiumEssentials 1.4.2+ (the same ref never credits twice). After a crash, the player file decides:
delivered id → completed; reserved without confirmation → **pending for the staff** in `/auditoria` › Operations (never repeated
nor undone on its own). A partial delivery never counts as complete: the missing part stays with the staff and the player is told.

**Safe mode.** If the audit journal stops writing, rewards are **kept in the player file** and go out once it is back (nothing is
lost, nothing goes out twice); `/historiaadm` refuses giving reputation, stage, objectives, simulate and trade level. Progress,
conversations, contracts, lookups and resets keep working.

**Economy:** requires ImperiumEssentials 1.4.2+ to pay; without it (or with another plugin's /money) money payments are deferred —
never doubled.

**Technical log.** Warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumHistoria/YYYY-MM-DD.jsonl` with the
operation id as correlation; handled failures are never swallowed.

**Language.** Screens, conversations, notices and replies follow the game language of the viewer, through ImperiumCore;
announcements and console use the server default. NPC lines (historia.json) are a single text.

**Not recorded here:** the balance before/after a money credit belongs to ImperiumEssentials (the credit runs through the console;
it records the balance in its own event). Handed-in items leave the inventory right away; if the server crashes before the game
saves the inventory and the player file, the hand-in and the progress roll back together (Hytale exposes no atomic save of both).

## Version history
- **1.2.0** (2026-12-23) — wired to ImperiumCore 1.3.3+: audit events for everything (story, item hand-ins, contracts, reputation,
  trades, titles, rewards and admin), rewards as one single operation per part with a deterministic id and proof in the player file,
  crash recovery, safe mode (deferred rewards), money only through ImperiumEssentials 1.4.2+ with op=, per-player language, en-US
  fully translated, `/historiaadm premios` and `/historiaadm testepremio` (lab).
- **1.1.0** (2026-12-23) — screens in the standard ImperiumTale layout (path, tabs, Back, Home, Back to menu with ImperiumEssentials, confirmation that runs exactly what it showed), admin panel on screen, Realm Menu entries, texts in pt-BR and en-US. Admin panels let you pick the player from the online list (instead of typing the nick), commands suggest nicks while typing (Tab), and no failure is silently swallowed.

## License
To be defined (All rights reserved until defined).
