![](banner.png)

[💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumHistoria — NPC storyline, Adventurers' Guild and Crafts

> Version 1.2.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
ImperiumHistoria brings three progression systems told by NPCs.

**The Shadow over the Realm:** a story in 5 chapters of 5 steps each, told by NPCs near spawn. Each step has its own lines and objectives —
go to a place, defeat creatures, gather blocks or crops, craft, hand items to the NPC, enter a dungeon, beat a boss. The current NPC shows
up **on the map and compass**. At three moments the player makes **choices** that change future lines and the final title. Each chapter can
require a minimum RPG level.

**Adventurers' Guild:** a board with hunting, dungeon, gathering and delivery contracts that refreshes every 6 hours. Completing contracts
gives money and **reputation** in 6 levels, unlocking more simultaneous contracts, pay bonuses, better contracts and titles.

**Crafts of the Realm:** a prestige layer over MMOSkillTree's craft skills. On reaching Apprentice (10), Journeyman (25), Master (50) and
Grand Master (100), the player gets a one-time prize (retroactive too), a broadcast and titles.

Everything shows up in the **Adventurer's Book**, a screen with History, Guild, Crafts and Titles tabs; NPC conversations open in a dialogue
screen with buttons. The whole content (NPCs, chapters, lines, choices, contracts, crafts) lives in an editable file.

## Features
- 5 chapters × 5 steps, with choices that change lines and the final title; the whole content editable in `historia.json`.
- 9 objective types: `MATAR`, `QUEBRAR`, `COLHER`, `CRAFTAR`, `CHEFE`, `MASMORRA`, `MUNDO`, `DISTANCIA`, `ENTREGAR`.
- Triggers from events the game and mods already fire (a block placed by a player doesn't count as gathering).
- Map marker for the current NPC, on-screen title and a reminder on join.
- Guild with a per-player board, deadlines, reputation and daily caps on money, keys and contracts.
- Crafts with prestige ranks over 13 MMOSkillTree skills (only reads the level; gives no XP).
- Earned titles can be shown or hidden in chat by the player.
- Prizes via configurable commands (money, keys), RPGLeveling XP and titles by permission group.
- **Nothing delivered twice:** each part of each reward is a single-use operation, with proof in the player's file; central audit and safe
  mode.
- Optional MariaDB/MySQL database (mirror for a chronicle page on a website).
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/historia` — **Adventurer's Book** on the **History** tab (current step, objectives, chapters); `/guilda` opens on the **Guild** tab
  (board, contracts, reputation); `/oficios` on the **Crafts** tab (rank of each craft); **Titles** tab (show/hide in chat).
- **Dialogue** — opens when clicking the NPC (or `/historia falar <npc>`): lines, accept step, hand in items, complete, choose.
- `/historiaadm` — **admin panel**: view player, objectives, board, step, reputation, craft, contract, talk to NPC, reset (history, guild,
  crafts, all) and view NPC; player picked from a list of those online. Each button runs the command with the clicker's permissions;
  dangerous actions show the exact line first. `simular` stays in chat.

Path in the **Realm Menu** (with ImperiumEssentials): **Staff › História (admin)**. The Book opens from the commands.

Screens follow the standard Imperium layout (path at the top, tabs, Back, Home, Back to menu with ImperiumEssentials, Close; dangerous
actions ask Confirm/Cancel). Nick suggestions while typing commands (Tab).

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /historia | `/historia` | Opens the Adventurer's Book on the History tab | free | Screen |
| falar | `/historia falar <npc>` | Talks to an NPC (within `distanciaFalar` blocks; it's what clicking the NPC runs) | free | Screen |
| diario | `/historia diario` | Current step and objectives | free | Chat |
| titulo | `/historia titulo <id>` | Shows/hides a title in chat | free | Chat |
| /guilda | `/guilda` | Opens the Book on the Guild tab | free | Screen |
| contratos | `/guilda contratos` | Contract board | free | Chat |
| aceitar | `/guilda aceitar <id>` | Accepts a contract | free | Chat |
| desistir | `/guilda desistir <id>` | Abandons a contract | free | Chat |
| renovar | `/guilda renovar` | Refreshes the board now (Silver reputation or higher) | free | Chat |
| entregar | `/guilda entregar` | Hands in items for delivery contracts | free | Chat |
| /oficios | `/oficios` | Opens the Book on the Crafts tab | free | Screen |
| lista | `/oficios lista` | Rank of each craft | free | Chat |

### Administration (`imperiumhistoria.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /historiaadm | `/historiaadm` | Opens the admin panel | `imperiumhistoria.admin` | Screen |
| status | `/historiaadm status` | Summary and detected integrations | `imperiumhistoria.admin` | Chat |
| recarregar | `/historiaadm recarregar` | Reloads config, `historia.json` and languages | `imperiumhistoria.admin` | Chat |
| ver | `/historiaadm ver <nick>` | A player's progress | `imperiumhistoria.admin` | Chat |
| premios | `/historiaadm premios <nick>` | The player's rewards (to deliver, with staff, refused) | `imperiumhistoria.admin` | Chat |
| etapa | `/historiaadm etapa <nick> <step>` | Puts the player on a step (e.g. `c1e1`) | `imperiumhistoria.admin` | Chat |
| objetivos | `/historiaadm objetivos <nick>` | The player's current objectives | `imperiumhistoria.admin` | Chat |
| falar | `/historiaadm falar <nick> <npc> [--acao=ver\|aceitar\|entregar\|concluir\|decidir\|escolher] [--arg=<value>]` | Simulates a player's conversation with an NPC | `imperiumhistoria.admin` | Chat |
| resetar | `/historiaadm resetar <historia\|guilda\|oficios\|tudo> <nick>` | Resets part of the progress | `imperiumhistoria.admin` | Chat |
| reputacao | `/historiaadm reputacao <nick> <points>` | Adjusts Guild reputation | `imperiumhistoria.admin` | Chat |
| simular | `/historiaadm simular <matar\|quebrar\|colher\|craftar\|chefe\|masmorra\|mundo\|distancia\|entregar> <nick> <value> [--qtd=<n>]` | Simulates an objective trigger | `imperiumhistoria.admin` | Chat |
| oficio | `/historiaadm oficio <nick> <SKILL> <level>` | Simulates a craft level | `imperiumhistoria.admin` | Chat |
| quadro | `/historiaadm quadro <nick>` | The player's contract board | `imperiumhistoria.admin` | Chat |
| contrato | `/historiaadm contrato <nick> <id>` | Gives the player a contract | `imperiumhistoria.admin` | Chat |
| npc | `/historiaadm npc <id>` | Saves your position as the NPC's (marker and talk distance) | `imperiumhistoria.admin` | Chat |
| testepremio | `/historiaadm testepremio <nick> <ref> <value>` | Test reward (only with `permitirTestes`) | `imperiumhistoria.admin` | Chat |

The console can use every admin command.

## Permissions
| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumhistoria.admin` | Administration | `/historiaadm` and all subcommands; Realm Menu entry |

Player commands are free. Titles are `titulo_*` permission groups given by the command in `titulos.comandoPor` — create these groups in your
permission system.

## Configuration
File: `mods/ImperiumHub_ImperiumHistoria/config.json`. Reload: `/historiaadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` / `prefixo` / `fusoHorario` | `pt-BR` / `&8[&6Crônica&8] &r` / `America/Sao_Paulo` | Language, prefix and time zone |
| `banco.*` | empty | See "Database (optional)" |
| `spawn.mundo` / `x` / `y` / `z` | `default` / `757.5` / `108` / `478.5` | Reference centre (relative NPC positions and distance for `DISTANCIA` objectives) — adjust to your map |
| `posicoesNpc` | empty | Exact NPC positions, saved by `/historiaadm npc` |
| `distanciaFalar` | `8` | Maximum distance (blocks) to talk |
| `exigirNivelRpg` | `true` | Each chapter requires a minimum RPGLeveling level |
| `guilda.ofertas` / `horasQuadro` / `horasPrazo` | `4` / `6` / `24` | Contracts on the board, refresh and deadline |
| `guilda.chancesChave` / `caixaPorTier` | default tables | Key chance and crate per contract tier (1–4) |
| `guilda.tetoDinheiroDia` / `tetoChavesDia` / `tetoContratosDia` | `60000` / `4` / `12` | Daily caps (excess is cut and the player warned) |
| `oficios.ativo` / `minutosReler` / `anunciar` | `true` / `10` / `true` | Crafts |
| `avisos.tituloNaTela` / `lembreteLogin` / `segundosAposEntrar` | `true` / `true` / `10` | Notices |
| `avisos.marcadorNoMapa` / `iconeMapa` / `anunciarCapitulo` | `true` / `Temple_GatewayCTA.png` / `true` | Marker and broadcasts |
| `titulos.ativo` / `comandoPor` / `comandoTirar` | `true` / `lp user {nick} parent add {grupo}` / `lp user {nick} parent remove {grupo}` | Titles |
| `espelho.segundos` / `eventos` | `60` / `true` | Database mirror |
| `nomesChaves` | rarity → crate name | Crate names |
| `comandoDinheiro` / `comandoChave` | `money add {nick} {valor}` / `lootbox givekey {nick} {caixa} {qtd}` | Prize commands |
| `permitirJogadorTeste` / `permitirTestes` | `false` / `false` | Development tests only. Keep `false` on a real server |
| `segundosSalvar` / `segundosPorComando` / `segundosPosicao` | `30` / `10` / `5` | Saving, interval between prize commands and position check |

Intervals (`segundosPosicao`, `segundosSalvar`, `oficios.minutosReler`, `espelho.segundos`) only apply after a restart.
Content: `historia.json` (created from the default inside the jar: NPCs, chapters, steps, lines, choices, contracts and crafts; edit it and
use `/historiaadm recarregar`). Data (source of truth): `dados/jogadores/<uuid>.json` (with `.bak`) and `dados/nicks.json`. Texts:
`idiomas/<language>.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is validated by
the config class itself, the previous file becomes `.bak`, the plugin reloads on the spot and every change goes to the audit.

For safety, the prize commands (`comandoDinheiro`, `titulos.comandoPor` and `titulos.comandoTirar`) only change with the
`imperiumcore.config.comandos` permission (Core 1.4.1+). The screen warns when an option only applies after a restart.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumhistoria`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/historiaadm recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes:
- **No database (factory default — `banco` empty):** everything stays in files (`dados/`). History, Guild, Crafts, titles, rewards, screens
  and audit work normally. There's just no copy outside.
- **With MariaDB/MySQL:** the files **remain the source of truth**; the plugin **mirrors** player progress, crafts, history and the catalogue
  to its own tables (for a chronicle page on a website). The database being down doesn't affect the game.

To turn it on, fill in the `banco` block in `config.json` (`host`, `porta` 3306, `base`, `usuario`, `senha`, and optionally `parametros`,
`tamanhoPool`, `segundosConectar`, `segundosConsulta`). With ImperiumCore 1.4.3+, `banco.ligado: false` turns it off for good, even with
the details filled in. The mirror tables **are not created by the plugin**: the SQL schema comes in the download package — apply it to your
database. Without the tables, the plugin warns in the log and just doesn't mirror. The password stays only in the server's `config.json`.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.3` (1.4+ for the settings panel).

**Integrates with (optional — works without)**
- **ImperiumEssentials** 1.4.2+ — entry in the **Realm Menu** (Staff), **Back to menu** button, and its `/money` with single-use
  confirmation (`op=`), required to pay money rewards.
- **HyCitizens** — clickable NPCs that run `historia falar <id>`.
- **MMOSkillTree** — Crafts.
- **RPGLeveling** — level per chapter and XP prizes.
- **Endgame&QoL** — bosses · **MajorDungeons** — dungeons.
- **Better LootBox** — keys · **LuckPerms** — titles · **VaultUnlocked** · **EssentialsPlus**.

**Recommended**
- **ImperiumMissoes** · **ImperiumCompeticao**.

The default content references specific items, creatures and mods; on another server, review `historia.json` for your mods and map.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| MajorDungeons | Conflict | The "boss defeated" step counts MajorDungeons bosses in any world, not only inside its dungeons. With ImperiumAventura installed too, a Cult guardian killed in the Kingdom Dungeon counts twice (as a MajorDungeons boss and as a guardian). | Do not use Cult bosses (`md_Cult_*`) as boss-step targets if the same guardians appear in other content on your server. |
| EssentialsPlus (economy) or another mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: the money part stays postponed in the player's file (never lost, never repeated). Nothing is ever paid twice. | Use ImperiumEssentials 1.4.2+ as the owner of `/money`, or point `comandoDinheiro` to your economy's command under another name (runs once, never repeated). |

## Installation
1. Stop the server.
2. Put ImperiumCore and `ImperiumHistoria-1.2.1.jar` in `mods/` (and the optional mods you want to use).
3. Start the server: `config.json` and the default `historia.json` are created in `mods/ImperiumHub_ImperiumHistoria/`.
4. Adjust `spawn` and, if needed, edit `historia.json` for your map and mods.
5. Create the NPCs in HyCitizens with the click action `historia falar <npc id>`; then, standing at each NPC's spot, run
   `/historiaadm npc <id>`.
6. Create the title groups, give `imperiumhistoria.admin` to administration and run `/historiaadm recarregar`.

Uninstall: remove the jar. Progress stays in `dados/`.

## How to translate
Interface texts live in `.lang` files (`key = text`, `&` colour codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the
default and `en-US` ships complete. Edit the copy the plugin creates in `mods/ImperiumHub_ImperiumHistoria/idiomas/` and use
`/historiaadm recarregar`. Screens, conversations, notices and replies follow the viewer's game language (pt → pt-BR, en → en-US; other →
the server default); broadcasts and console use the default language. NPC lines (`historia.json`) are a single text. Other languages without
recompiling (ImperiumCore 1.3.1+): `/imperiumcore idioma exportar ImperiumHistoria` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang`
→ translate after the `=` → `/imperiumcore idioma conferir ImperiumHistoria <code>` → restart.

## Audit and logs
Everything goes to the **ImperiumCore central audit** (append-only, hash-chained journal; look up in `/auditoria`, Realm Menu › Staff):
- History: `historia.etapa.aceitar`, `historia.etapa.concluir` (step, chapter, choice), `historia.capitulo.concluir`, `historia.fim`.
- Items handed to NPCs: `item.historia.entregar` and `item.contrato.entregar` (item, quantity, progress before/after).
- Guild: `contrato.aceitar` (and refusals), `contrato.abandonar`, `contrato.vencer`, `contrato.concluir`, `contrato.quadro.renovar`;
  `reputacao.ganhar` and `reputacao.nivel`.
- Crafts: `oficio.grau`, `oficio.marco`. Titles: `titulo.historia.ganhar`, `titulo.historia.alternar`.
- Rewards: `premio.historia.criar` and one event per part — `premio.historia.dinheiro`, `premio.historia.chave`, `premio.historia.xp`,
  `premio.historia.titulo` — with the status (delivered, already delivered, deferred, refused, uncertain) and `premio.historia.parcial`.
- Admin: `admin.painel`, `admin.recarregar`, `admin.etapa`, `admin.objetivos`, `admin.resetar`, `admin.reputacao`, `admin.simular`,
  `admin.oficio`, `admin.quadro`, `admin.contrato`, `admin.falar`, `admin.npc`, `admin.teste-premio`.

**Nothing delivered twice.** Each completion (step, contract, rank, milestone, title) takes the next number of a player counter, stored in
their file in the same change; each part of the reward (money, key, XP, title) is a Core **single-use operation**. The player's file is
saved before reserving. A double click doesn't complete twice; a restart midway never runs the same operation again. Money by the player's
UUID, with `op=` (the same id never credits twice). After a crash, the player's file decides: delivered → finished; reserved without
confirmation → **pending for staff** in `/auditoria` › Operations. A partial delivery never counts as whole.

**Safe mode.** If the audit journal stops writing, rewards stay stored in the player's file and go out when logging returns; `/historiaadm`
refuses giving reputation, step, objectives, simulate and craft. Progress, conversations, contracts and lookups keep working.

**Technical log.** Warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumHistoria/YYYY-MM-DD.jsonl`, with the operation id.

**Honest limits:** the balance before/after a money credit is recorded by ImperiumEssentials. If the server crashes before the game saves the
inventory and the player file, the item hand-in and the progress roll back together.

## FAQ
- **Can I redo the story?** The story pays once per lifetime. Only administration can reset it with `/historiaadm resetar`.
- **Why didn't the block I placed and broke count?** Blocks placed by players don't count for gathering, to prevent abuse.
- **Do Crafts give skill XP?** No. They only read the MMOSkillTree level and reward prestige ranks.
- **I did many contracts and pay stopped.** The Guild has daily caps (money, keys and contracts). The excess is cut and you're told.
- **The money reward didn't arrive.** ImperiumEssentials 1.4.2+ is required; without it, payment is deferred (never doubled). Check with
  `/historiaadm premios <nick>`.
- **How do I change NPC lines?** Edit `historia.json` and run `/historiaadm recarregar`.

## Version history
- **1.2.1** (2026-12-23) — options editable in the ImperiumCore 1.4+ settings panel (prize commands protected by
  `imperiumcore.config.comandos`).
- **1.2.0** — central audit of everything, rewards as single-use operations per part with proof in the player's file, resume after a crash,
  safe mode, money only through ImperiumEssentials 1.4.2+ with `op=` (by UUID), per-player language, full en-US, `/historiaadm premios`.
- **1.1.0** — Imperium-style screens, admin panel on screen, Realm Menu entry, pt-BR and en-US.
- **1.0.0** — first version: The Shadow over the Realm, Adventurers' Guild and Crafts of the Realm.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.en.md) | Endless dungeon and elite creature hunts. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.en.md) | Daily reward, quests and season pass. |
| <img src="../ImperiumTesouros/icone.png" alt="" width="32"> | [ImperiumTesouros](../ImperiumTesouros/README.en.md) | Extra treasure in world chests. |
