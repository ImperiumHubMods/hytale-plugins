![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumSorte-1.2.4)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumsorte)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumSorte — Lucky Blocks with prizes, pranks and anti-abuse caps

> Version 1.2.4 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Adds two blocks with their own art: the **Lucky Block** (emerald) and the **Royal Lucky Block** (velvet with a crown). When broken, the block rolls an event: money, crate keys, items, a shower of prizes around you, another lucky block, good effects — or pranks, such as creatures coming out of the block, poison, roots at your feet or a "diamond" that was just painted stone. No event ever breaks buildings.

Players find the common Lucky Block while mining natural ore (0.4% per ore, up to 3 per day). Staff can also hand out blocks by command or from the screen, and other plugins (quests, treasures, crates) can use them as prizes.

Everything is capped: per player and per server, per day. Past the money or key cap, the prize turns into items; past the block limit, the block goes back to the inventory. The prize only comes out if the block is really gone — land protection is respected and there are no duplicate prizes.

## Features
- 2 block types with their own texture, icon and light, included in the jar (asset pack); they break easily by hand.
- Event table per type (24 in the common one, 20 in the royal one), with weight, luck (BOM/NEUTRO/RUIM = good/neutral/bad), announcement and a list of actions.
- Actions: `dinheiro:` (money), `chave:` (key), `item:`, `chuva:` (shower), `bloco:` (block), `criatura:` (creature), `efeito:` (effect), `particula:` (particle), `mensagem:` (message), `comando:` (command).
- Items, effects or creatures that do not exist on the server are removed from the draw at startup (reported in the log and in `/sorteadm status`).
- Found while mining natural ore (player-placed ore does not count).
- Daily caps per player and per server; creature limit per event.
- Worlds where the block does not roll (e.g. minigames).
- Economy balancing simulator: `/sorteadm testar` rolls thousands of blocks without delivering anything and shows the average.
- Player screen and on-screen admin panel.
- Central audit with single-use operations: no prize ever comes out twice.

## Screens
- **Lucky Blocks** (`/sorte`, or Kingdom Menu › Adventure › Lucky Blocks): what Lucky Blocks are, where to find them, the types and how many you can still open today (bar).
- **Luck (admin)** (`/sorteadm`, or Kingdom Menu › Staff › Luck (admin), with `imperiumsorte.admin`): status, reload, test 10 thousand blocks of a type, give blocks to a player and reset their limits (with confirmation); simulate only with `permitirTestes`. The player is picked from a list of who is online.

All screens follow the standard Imperium screen layout: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu** (only with ImperiumEssentials) and **Close**. Actions affecting another player ask for **confirmation** on the screen itself, and the confirmation runs exactly what it showed. The screen uses the game language of whoever is viewing it. Permissions are the same as the commands — the screen never grants more. The console still gets text.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/sorte` | `/sorte` | Opens the Lucky Blocks screen (on the console, shows the text) | free | Screen |
| `/sorte info` | `/sorte info` | What the block is, where to find it and how many you can still open today | free | Chat |

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/sorteadm` | `/sorteadm` | Opens the Admin tab of the screen (on the console, the status) | `imperiumsorte.admin` | Screen |
| `/sorteadm status` | `/sorteadm status` | Plugin and daily summary | `imperiumsorte.admin` | Chat |
| `/sorteadm recarregar` | `/sorteadm recarregar` | Reloads config and languages | `imperiumsorte.admin` | Chat |
| `/sorteadm testar` | `/sorteadm testar <comum\|real> [--blocos=N]` | Simulates N blocks (default 10000; 100–1,000,000) and shows averages — delivers nothing | `imperiumsorte.admin` | Chat |
| `/sorteadm dar` | `/sorteadm dar <comum\|real> <nick> <qty>` | Gives blocks to an online player (1–64) | `imperiumsorte.admin` | Chat |
| `/sorteadm simular` | `/sorteadm simular <comum\|real> <nick>` | Opens a block for the player without a block in the world (only with `permitirTestes`) | `imperiumsorte.admin` | Chat |
| `/sorteadm limpar` | `/sorteadm limpar <nick>` | Resets the player's limits for today (online) | `imperiumsorte.admin` | Chat |

The types (`comum` = common, `real` = royal) become subcommands from the config; a new type shows up in Tab after a restart. The console can use all of `/sorteadm`.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumsorte.admin` | Administration | `/sorteadm` (screen and all subcommands) and the Luck (admin) entry in the Kingdom Menu |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus vanish) in pick lists and nick suggestions |

Breaking and opening the blocks and `/sorte` require no permission.

## Configuration
File: `mods/ImperiumHub_ImperiumSorte/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language for messages |
| `prefixo` | `&8[&6Sorte&8] &r` | Chat prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for the day rollover (change it to your server's) |
| `limites.blocosJogadorDia` | `24` | Blocks that roll per player/day (0 = no limit) |
| `limites.dinheiroJogadorDia` | `12000` | Money cap per player/day |
| `limites.dinheiroServidorDia` | `200000` | Money cap for the server/day |
| `limites.chavesJogadorDia` | `4` | Key cap per player/day |
| `limites.chavesServidorDia` | `50` | Key cap for the server/day |
| `limites.criaturasPorEvento` | `4` | Creatures alive per player at the same time |
| `tipos` | `comum` and `real` | Block types: `item`, `nome` and `eventos[]` (`id`, `nome`, `sorte`, `peso`, `anunciar`, `acoes[]`) — 24 events in the common one, 20 in the royal one |
| `achadoMinerando.ligado` | `true` | Enables finding blocks while mining |
| `achadoMinerando.chance` | `0.004` | Chance per ore (max 0.2) |
| `achadoMinerando.blocos` | `^Ore_.*` | Regex of the blocks that count |
| `achadoMinerando.tipo` | `comum` | Type found |
| `achadoMinerando.maxJogadorDia` | `3` | Maximum found per player/day |
| `nomesItens` | ids → names | Item names in chat |
| `nomesChaves` | `comum`, `rara`, `epica`, `lendaria` | Key names in chat |
| `comandoDinheiro` | `money add {nick} {valor}` | Console command that pays money |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Console command that gives a key |
| `segundosPorComando` | `10` | Maximum wait for each command |
| `mundosBloqueados` | `["minijogos.*"]` | Regex of worlds where it does not roll (the block comes back) |
| `permitirTestes` | `false` | Enables `/sorteadm simular` (testing only; keep `false`) |

The default events reference game items and a few from mods (XP tokens, mounts); whatever does not exist on the server is removed from the draw automatically. The `dinheiro:` and `chave:` actions are not removed: they depend on the commands above (see "Compatibility").

Data: `mods/ImperiumHub_ImperiumSorte/dados/limites.json` (daily counters), `dados/quebras.json` (break counter used in single-use operations) and `sorte.log` (readable log).
Reload: `/sorteadm recarregar`.

## Settings panel (ImperiumCore 1.4+)
ImperiumSorte registers its config class in the ImperiumCore panel. With **ImperiumCore 1.4+**, every option in `config.json` can be edited from the **Kingdom Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the config class range and its `normalizar()`, the previous file becomes `.bak`, the plugin reloads immediately (if the reload fails, the previous file comes back) and the change goes to the audit log. `comandoDinheiro` and `comandoChave` run console commands and can only be changed by someone who also has `imperiumcore.config.comandos`; `tipos`, `nomesItens` and `nomesChaves` are shown read-only; the `permitirTestes` switch does not appear on the screen.

The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree imperiumsorte`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/sorteadm recarregar` (the plugin works the same and only logs that the screen is unavailable).

## Database (optional)
ImperiumSorte works in two modes:
- **Without a database (factory default):** everything is stored in JSON files and `sorte.log`; the audit trail stays in the ImperiumCore local journal. All features work.
- **With a MariaDB/MySQL database:** the plugin copies (mirrors) the counters to the `sorte_espelho` table — useful for websites, dashboards and backups. What is mirrored: `jogador_dia` (blocks, money and keys of the day per player) and `limites` (server totals). The **file remains the source of truth**: the game never depends on the database. Only changes are written; whatever disappears from the file is deleted from the database. Database down: the game keeps running and pending changes are resent automatically when it comes back.

The mirror **only turns on** if the file `mods/ImperiumHub_ImperiumCore/espelho.json` exists with the connection details (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Without that file, data stays on disk only. The plugin does not create the table: create it in your database with this schema:

```sql
CREATE TABLE IF NOT EXISTS sorte_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To disable: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the settings panel). Blocks, icons and textures ship inside the jar.

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — owner of `/money`: only with it are `dinheiro:` prizes paid (the command carries a unique reference, so the same prize is never credited twice). It also puts the screen in the Kingdom Menu (Adventure category; the admin part under Staff) with **Back to menu**. Without it, or with `/money` owned by another plugin, the money prize is **not paid** (recorded as not delivered): remove the `dinheiro:` actions from the events or change `comandoDinheiro` to your economy's command under another name (runs once, never repeated).
- **Better LootBox** — gives the keys for `chave:` actions through `lootbox givekey` (default crates `comum`, `rara`, `epica`, `lendaria` — create them or change them in the events). Without it, the key is not delivered (recorded as not delivered).
- **EssentialsPlus** — invisible players (`/vanish`) do not show up in pick lists or nick suggestions for anyone without `imperium.ver-invisiveis`.
- **SimpleClaims** (or any protection that cancels breaking) — the prize only comes out if the block is really gone.
- **ImperiumTesouros** and **ImperiumMissoes** — can hand out lucky blocks as prizes.

**Recommended**
- **ImperiumTesouros** and **ImperiumForja** — other reward systems that go well with the blocks.
- **LuckPerms** — to give `imperiumsorte.admin` to staff.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| EssentialsPlus (economy) or another mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: the money reward is not paid (logged as not delivered). Nothing is ever paid twice. | Use ImperiumEssentials 1.4.2+ as the owner of `/money`, or point `comandoDinheiro` to your economy's command under another name (runs once, never repeated). |

## Installation
1. Stop the server.
2. Put the ImperiumCore (1.3.3+) jar and the ImperiumSorte jar in `mods/`.
3. (Optional) Install ImperiumEssentials 1.4.2+ (money) and Better LootBox (keys); create the crates used by the `chave:` actions or change them in the config.
4. Start the server (the `mods/ImperiumHub_ImperiumSorte/` folder is created with `config.json`); check the log for any action removed from the draw.
5. Adjust limits, events and `fusoHorario`; check the balance with `/sorteadm testar comum`.
6. Give `imperiumsorte.admin` to staff and run `/sorteadm recarregar`.

## How to translate
Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` is complete. Screens, command replies, prize notices and the server-wide announcement follow each player's game language, through ImperiumCore (pt → pt-BR, en → en-US, any other language with a file in `idiomas/` → that one; otherwise the server default). Missing keys fall back to the default. To translate into another language:
1. `/imperiumcore idioma exportar ImperiumSorte` → writes `idiomas/_modelo.lang` with every key;
2. copy it to `mods/ImperiumHub_ImperiumSorte/idiomas/<code>.lang` (e.g. `es-ES.lang`) and translate after the `=`, keeping the `{{markers}}` and the `&` color codes;
3. `/imperiumcore idioma conferir ImperiumSorte <code>` (missing/extra keys, different markers) and restart.

Command descriptions in `/help` only exist in pt-BR/en-US (they are inside the jar). The event, item and key names shown come from the config (`tipos`, `nomesItens`, `nomesChaves`).

## Audit and logs
ImperiumSorte writes to the **ImperiumCore central audit log** (append-only journal with a hash chain and, if there is a database, a copy there; browse with `/auditoria`, Kingdom Menu › Staff):
- `bloco.sorte.abrir` — who broke it, block **world and position**, type, rolled event (good/neutral/bad), prize summary and cap cut; refusals with a reason (daily limit, blocked world, left early, safe mode — with the break **cancelled**). Simulations (`/sorteadm simular`) are marked as simulated.
- `item.sorte.premio` (items in the inventory + shower around, stacks dropped on the ground), `dinheiro.sorte.premio` (amount), `item.sorte.chave` (crate and amount), `comando.sorte.premio` (extra event command), `item.sorte.devolver` (block returned by limit/blocked world), `item.sorte.achado` (found while mining, with the ore and position), `criatura.sorte.surpresa` (creatures and effects).
- Admin: `item.sorte.admin-dar`, `admin.sorte.limpar` (counters before/after), `admin.sorte.testar`, `admin.sorte.simular`, reload, opening the panel and recovery after a crash.

**Nothing delivered twice.** Every part of a prize (items, money, each key, each extra command, return, find, staff "give") is an ImperiumCore **single-use operation**, with an id tied to the block and the break number (saved to disk **before** the reservation). The reservation is "pending" before delivery and "completed" afterwards: double click, two admins or a restart midway → "request already registered". Error, timeout or ambiguous answer → that part stays **pending for staff** in `/auditoria` › Operations — never repeated nor undone on its own. An error while putting items in the inventory never drops the same stack on the ground again.

**Money without duplicates.** ImperiumEssentials 1.4.2+'s `/money` receives the operation reference: with no answer in time, it retries up to 2 times with the **same** reference (safe); a clear refusal → nothing credited and the part stays pending for staff. Keys and extra commands (without a reference) are never repeated.

**Safe mode.** If the audit journal stops writing (or the break counter is unreadable), the Lucky Block **does not break** (the break is cancelled, the block stays) and nothing of value is delivered: prize, return, mining find, staff "give" and simulate are refused with a notice in the player's language. Queries, `/sorte`, status and testar (count only) keep working.

**Technical log.** Warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumSorte/YYYY-MM-DD.jsonl` with the operation id as correlation; handled failures are never swallowed. The readable `sorte.log` is kept. A screen button is recorded as the admin who pressed it.

**Honest limits:**
- Money and keys are paid through another plugin's **console command**: we record the amount and command, but **not** the balance before/after, and "command finished without error" is the most Hytale reports.
- Prize items do **not** get an origin mark (they are ordinary items that must stack); the operation id stays in the audit log.
- Who picks up items dropped on the ground (full inventory / shower) is not recorded; items on the ground depend on the world save (10 s).
- If the player leaves between the break and the delivery, the items part is not delivered (marked "undone", with the roll recorded so staff can compensate).
- After a crash, whatever was midway stays pending for staff (ImperiumSorte has no proof of its own for the delivery).

## FAQ
**I broke the block and it came back to my inventory.** You hit the daily block limit, or you are in a blocked world.

**The Lucky Block won't break and says "audit log unavailable".** That is safe mode: without the log, no prize comes out — the block stays until the log is back.

**It said "part of the prize is being checked".** The delivery was not confirmed (error or timeout); staff see it in `/auditoria` › Operations and decide — nothing is delivered twice.

**I got ingots instead of money.** The daily cap (yours or the server's) was reached; the prize turns into items.

**The money prize never arrived.** The server's `/money` is not ImperiumEssentials 1.4.2+'s; check the log (`economia.indisponivel`) and the "Compatibility" section.

**I broke it on protected land and nothing happened.** The prize only comes out if the block is really gone; the protection was respected.

**How do I know the table is balanced?** `/sorteadm testar <type> --blocos=50000` shows the average money, keys and the good/bad share.

**Can I create a third type?** Yes, in `tipos`, as long as an item/block with that id exists; restart for Tab to show it.

**Which currency symbol is shown?** Since 1.2.4, the one from ImperiumCore 1.4.4+ (Core `moeda.simbolo` → ImperiumEssentials `economia.simbolo` → VaultUnlocked → "$").

## Version history
- **1.2.4** (2026-12-23) — amounts in the server currency (symbol from ImperiumCore 1.4.4+; with an older Core, "$"); `/sorteadm status`, `recarregar` and `testar` in the language of whoever asks (pt-BR and en-US).
- **1.2.3** (2026-12-23) — plugin description revised (no behaviour change).
- **1.2.2** (2026-12-23) — options editable from the ImperiumCore 1.4+ settings panel.
- **1.2.1** (2026-12-23) — security review: an item error never drops the same stack again, `/money` only from ImperiumEssentials 1.4.2+ with a unique reference, staff requests never duplicate, real actor for screen buttons.
- **1.2.0** (2026-12-23) — ImperiumCore 1.3 central audit, single-use operation for every prize, safe mode (the block does not break without the log), per-player language (including the announcement), full en-US and technical log.
- **1.1.0** (2026-12-23) — standard-layout screens, on-screen admin panel, Kingdom Menu entry, player picked from a list.
- **1.0.2** (2026-12-22) — optional data mirror to a MariaDB/MySQL database.
- **1.0.1** (2026-12-22) — independent security review.
- **1.0.0** (2026-12-22) — first version: Lucky Block and Royal Lucky Block, events, caps and mining finds.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.en.md) | Endless dungeon and elite creature hunts. |
| <img src="../ImperiumFrascos/icone.png" alt="" width="32"> | [ImperiumFrascos](../ImperiumFrascos/README.en.md) | Store and transfer XP between skills (MMOSkillTree). |
| <img src="../ImperiumGeradores/icone.png" alt="" width="32"> | [ImperiumGeradores](../ImperiumGeradores/README.en.md) | Creature drop generators, lag-free. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.en.md) | Chest that sells its contents at shop price. |
| <img src="../ImperiumTesouros/icone.png" alt="" width="32"> | [ImperiumTesouros](../ImperiumTesouros/README.en.md) | Extra treasure in world chests. |
