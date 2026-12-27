![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumReliquias-1.2.5)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumreliquias)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumReliquias — VIP relics: tree-felling axe, XP crystal, tamer's amulet and lantern

> Version 1.2.5 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Gives players with the permission (designed for VIPs) four **relics** with their own look, bound to their owner:

- **King's Axe** — hit a natural log and the **whole tree** comes down gradually; the logs go to your inventory and the sapling is replanted. Every block goes through land protection, so nothing belonging to another player is cut down.
- **Crystal of Knowledge** — kept in your inventory, it gives RPGLeveling XP every minute you are active, with a daily cap (half a level per day by default).
- **Tamer's Amulet** — use it on a creature **you** tamed with Alec's Tamework: maximum happiness and full health.
- **Kingdom Lantern** — strong golden light in hand. Without the permission it goes out on its own and lights up again when the permission comes back.

Players with the permission receive the relics when they join. Lost one? From the `/reliquias` screen you can recover it (once every 24 h per relic): a new one is issued and the old one stops working.

## Features
- 4 relics with items, icons and textures included in the jar (asset pack).
- Bound to the owner: another player's relics do not work; another owner's lantern goes out.
- Automatic delivery to whoever has the permission.
- Recovery with a cooldown, without creating copies (each relic has a serial; the old one dissolves).
- Safe axe: every block fires a cancellable break event on behalf of the player; wood placed by players is left alone.
- Crystal with a daily cap and no gain for players standing still.
- Cannot be crafted or placed on the ground; no relic generates money.
- Own screen and on-screen admin panel.
- Central audit with single-use operations: no relic or log is ever delivered twice.

## Screens
- **Realm Relics** (`/reliquias`, or Kingdom Menu › Character › Realm Relics): **Relics** tab (your relics, numbers and **Recover**) and **How it works** tab.
- **Relics (admin)** (`/reliquiasadm`, or Kingdom Menu › Staff › Relics (admin), with `imperiumreliquias.admin`): status, reload, view a player, give a relic and reset the Recover cooldown (with confirmation). The player is picked from a list of who is online.
- Chat only: `/reliquiasadm teste` and `testeop` (test tools, only with `permitirTestes`).

All screens follow the standard Imperium screen layout: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu** (only with ImperiumEssentials) and **Close**. Actions affecting another player ask for **confirmation** on the screen itself, and the confirmation runs exactly what it showed. Permissions are the same as the commands — the screen never grants more. The console still gets text.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/reliquias` | `/reliquias` | Opens the relics screen | free (receiving and using requires `imperiumreliquias.usar`) | Screen |
| `/reliquias recuperar` | `/reliquias recuperar <type>` | Recovers a lost relic (`cortador`, `cristal`, `domador`, `lanterna`) | `imperiumreliquias.usar` | Chat |
| `/reliquias info` | `/reliquias info` | Explains each relic | free | Chat |

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/reliquiasadm` | `/reliquiasadm` | Opens the Admin tab of the screen (on the console, shows the status) | `imperiumreliquias.admin` | Screen |
| `/reliquiasadm status` | `/reliquiasadm status` | Plugin summary | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm recarregar` | `/reliquiasadm recarregar` | Reloads config and languages | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm ver` | `/reliquiasadm ver <nick>` | Shows the player's registered relics | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm dar` | `/reliquiasadm dar <nick> <type>` | Gives a new relic (player online; the old one stops working) | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm liberar` | `/reliquiasadm liberar <nick> <type\|todas>` | Resets the Recover cooldown | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm teste` | `/reliquiasadm teste <x> <y> <z>` | Fells the tree at that spot without a player (only with `permitirTestes`) | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm testeop` | `/reliquiasadm testeop <name>` | Proves the single-use operation without a player: first time delivers, repeating gives REPEATED (only with `permitirTestes`) | `imperiumreliquias.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumreliquias.usar` | VIP | Receive, use and recover the relics (the node name can be changed in `permissao`) |
| `imperiumreliquias.admin` | Administration | `/reliquiasadm` (screen and all subcommands) and the Relics (admin) entry in the Kingdom Menu |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus vanish) in pick lists and nick suggestions |

## Configuration
File: `mods/ImperiumHub_ImperiumReliquias/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language for messages |
| `prefixo` | `&8[&6Relíquias&8] &r` | Chat prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for the Crystal's daily cap (change it to your server's) |
| `permissao` | `imperiumreliquias.usar` | Node to receive and use |
| `entregaAutomatica` | `true` | Delivers on join and on every scan |
| `horasRecuperar` | `24` | Hours between recoveries of the same relic (0–720) |
| `segundosVarredura` | `60` | Inventory scan interval (15–600) |
| `cortador.ligado` | `true` | Enables the King's Axe |
| `cortador.item` | `ImperiumTale_Reliquia_Cortador` | Axe item id |
| `cortador.maxBlocos` | `1500` | Maximum blocks per tree (16–5000) |
| `cortador.porTique` | `48` | Blocks felled per tick (4–256) |
| `cortador.raio` | `7` | Maximum horizontal distance from the first log (2–12) |
| `cortador.folhasMinimas` | `3` | Minimum leaves to count as a tree (0–50) |
| `cortador.replantar` | `true` | Replants the sapling |
| `cortador.segundosEspera` | `3` | Cooldown between two trees (0–120) |
| `cristal.ligado` | `true` | Enables the Crystal of Knowledge |
| `cristal.item` | `ImperiumTale_Reliquia_Cristal` | Crystal item id |
| `cristal.fracaoPorMinuto` | `0.0025` | Fraction of a level per active minute (0–0.05) |
| `cristal.fracaoMaxDia` | `0.5` | Daily cap as a fraction of a level (0–3) |
| `cristal.minutosParado` | `5` | Standing still longer than this gives nothing (1–60) |
| `domador.ligado` | `true` | Enables the Tamer's Amulet |
| `domador.item` | `ImperiumTale_Reliquia_Domador` | Amulet item id |
| `domador.minutosPorFera` | `10` | Cooldown per creature (0–1440) |
| `domador.segundosEntreUsos` | `10` | Cooldown between uses (0–600) |
| `domador.curar` | `true` | Heals the creature |
| `lanterna.ligado` | `true` | Enables the Kingdom Lantern |
| `lanterna.item` | `ImperiumTale_Reliquia_Lanterna` | Lit lantern item id |
| `lanterna.itemApagada` | `ImperiumTale_Reliquia_Lanterna_Apagada` | Unlit lantern item id |
| `permitirTestes` | `false` | Enables `/reliquiasadm teste` and `testeop` (testing only; keep `false`) |

The `ImperiumTale_Reliquia_*` ids are the items shipped in the jar; do not change them, or relics already delivered will no longer be recognised.

Data: `mods/ImperiumHub_ImperiumReliquias/dados/reliquias.json` (relics per player) and `dados/colocados.bin` (wood placed by players).
Reload: `/reliquiasadm recarregar`.

## Settings panel (ImperiumCore 1.4+)
ImperiumReliquias registers its config class in the ImperiumCore panel. With **ImperiumCore 1.4+**, every option in `config.json` can be edited from the **Kingdom Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the config class range and its `normalizar()`, the previous file becomes `.bak`, the plugin reloads immediately (if the reload fails, the previous file comes back) and the change goes to the audit log. The `permissao` option affects access and can only be changed by someone who also has `imperiumcore.config.comandos`; the `permitirTestes` test switch does not appear on the screen.

The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree imperiumreliquias`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/reliquiasadm recarregar` (the plugin works the same and only logs that the screen is unavailable).

## Database (optional)
ImperiumReliquias works in two modes:
- **Without a database (factory default):** everything is stored in local files (JSON and the placed-blocks binary); the audit trail stays in the ImperiumCore local journal. All features work.
- **With a MariaDB/MySQL database:** the plugin copies (mirrors) each player's data (delivered serials, recoveries and counters, type `jogador`) to the `reliquias_espelho` table — useful for websites, dashboards and backups. The **file remains the source of truth**: the game never depends on the database. Only changes are written; whatever disappears from the file is deleted from the database. Database down: the game keeps running and pending changes are resent automatically when it comes back.

The mirror **only turns on** if the file `mods/ImperiumHub_ImperiumCore/espelho.json` exists with the connection details (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Without that file, data stays on disk only. The plugin does not create the table: create it in your database with this schema:

```sql
CREATE TABLE IF NOT EXISTS reliquias_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To disable: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the settings panel). Items, icons and textures ship inside the jar.

**Integrates with (optional — works without them)**
- **RPGLeveling** — source of the Crystal of Knowledge XP. Without it, the Crystal stays idle (the startup log says so).
- **Alec's Tamework!** — creatures for the Tamer's Amulet. Without it, the Amulet only shows a notice.
- **ImperiumEssentials 1.4.2+** — shows up in the Kingdom Menu (Character category; the admin part under Staff) and the screen gets **Back to menu**.
- **SimpleClaims** (or any protection that cancels block breaking) — the Axe respects protection block by block.
- **EssentialsPlus** — invisible players (`/vanish`) do not show up in pick lists or nick suggestions for anyone without `imperium.ver-invisiveis` (detected at runtime; not declared in the manifest).
- **LuckPerms** — declared only for load order; to give `imperiumreliquias.usar` to the VIP group. With Core 1.4+, the nodes show up in `/lp tree` and in the web editor.

**Recommended**
- **ImperiumVip** — the relics were designed as a VIP Pass perk.
- **ImperiumForja** — another special-items system that goes well with the relics.

## Do not use with

No known conflicts with third-party mods as of this version. Found one? Open an issue on GitHub.

## Installation
1. Stop the server.
2. Put the ImperiumCore (1.3.3+) jar and the ImperiumReliquias jar in `mods/`.
3. (Optional) Install RPGLeveling and Alec's Tamework!.
4. Start the server (the `mods/ImperiumHub_ImperiumReliquias/` folder is created with `config.json`).
5. Give `imperiumreliquias.usar` to the VIP group and `imperiumreliquias.admin` to staff; adjust `fusoHorario`.
6. Run `/reliquiasadm recarregar`.

## How to translate
Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` is complete. Each player sees screens and chat messages in their own game language, chosen by ImperiumCore (pt → pt-BR, en → en-US, any other language with a file in `idiomas/` → that one; otherwise the server default). Missing keys fall back to the default. To translate into another language:
1. `/imperiumcore idioma exportar ImperiumReliquias` → writes `idiomas/_modelo.lang` with every key;
2. copy it to `mods/ImperiumHub_ImperiumReliquias/idiomas/<code>.lang` (e.g. `es-ES.lang`) and translate after the `=`, keeping the `{{markers}}` and the `&` color codes;
3. `/imperiumcore idioma conferir ImperiumReliquias <code>` (missing/extra keys, different markers) and restart.

Command descriptions in `/help` come from inside the jar and only exist in pt-BR and en-US. Staff replies (`/reliquiasadm status`, `recarregar`, `teste` and the Admin tab) use the language of whoever asks; the technical log stays in Portuguese. The "Relic of <nick>" name stored on the item follows the server default language (Hytale stores the text on the item).

## Audit and logs
Relics write to the **ImperiumCore central audit log** (append-only journal with a hash chain and, if there is a database, a copy there; browse with `/auditoria`, Kingdom Menu › Staff):
- `item.reliquia.entregar` (first delivery), `item.reliquia.recuperar` (the player) and `item.reliquia.dar-admin` (staff) — who, to whom, relic, serial, item, amount, operation id and the reason for each refusal (no permission, cooldown, safe mode, request being checked, offline…).
- `item.reliquia.antiga-removida` (an old-serial copy that dissolved, with its origin mark), `item.reliquia.lanterna` (lit, went out without permission, went out in another player's hand), `item.reliquia.colocar` (attempt to place a relic on the ground — refused, with the position).
- `bloco.reliquia.machado` — every tree felled by the King's Axe: world and position of the hit, species, blocks, logs delivered per item, blocks stopped by protection, replanting; refusals (someone else's relic, old copy, no permission, safe mode).
- `xp.reliquia.cristal` — RPG XP given by the Crystal of Knowledge, **summed** per player every 10 minutes, on logout and on shutdown (with the day's total); an RPGLeveling refusal is recorded immediately.
- `fera.reliquia.domador` — creature cared for by the Amulet (creature id, name, result, whether it healed).
- `admin.painel`, `admin.status`, `admin.recarregar`, `admin.ver`, `admin.liberar` (with the old cooldown), `admin.teste`, `admin.teste-operacao` and recovery after a crash.

**Nothing delivered twice.** Each relic delivery and each King's Axe log delivery is an ImperiumCore **single-use operation**, with the number and request saved in `reliquias.json` atomically **before** the reservation. Only one request per relic at a time: double click, two admins, the automatic delivery together with Recover, or a restart midway → "request already being checked" / "already registered". The delivered relic carries an invisible **origin mark** with the operation id. Outcomes: delivered → completed; player left before it started → undone (nothing left); inventory error or timeout → **pending for staff** in `/auditoria` › Operations, never repeated nor undone on its own. Recovery after a crash: with the saved proof → completed; without proof → pending for staff. Staff requests use an id derived only from the request, with a double-click window.

**Safe mode.** If the audit journal stops writing, nothing that creates value happens: no relic is delivered (automatic, Recover or staff), the King's Axe becomes a normal axe (the tree does not fall) and the Crystal gives no XP — with a notice in the player's language. Lantern, old copies, Amulet, screens and queries keep working.

**Technical log.** Warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumReliquias/YYYY-MM-DD.jsonl` with the operation id as correlation; handled failures are never swallowed. A screen button is recorded as the admin who pressed it; the console only shows up when it was the console.

**Honest limits:** Crystal XP is not a single-use operation (it is continuous): the daily cap and total live in `reliquias.json`, and the audit log receives the sum every 10 min (a crash can lose at most the sum not yet recorded — the XP itself was already given). Logs from an already felled tree whose delivery was refused (safe mode that started midway, player who left) are lost — never duplicated — and are recorded. Items delivered to the inventory are saved immediately; items on the ground depend on the world save (10 s).

## FAQ
**I lost my relic.** Use `/reliquias` → Recover (or `/reliquias recuperar <type>`), once every 24 h per relic; the old one disappears.

**The axe left some blocks standing.** They were on protected land or were wood placed by a player — the axe does not touch those.

**The axe felled an old wooden house.** The placed-wood registry starts when the plugin is installed; anything built before is not in it. Land protection (e.g. SimpleClaims) still applies block by block — protect older buildings with it.

**The crystal stopped giving XP.** You hit the daily cap or stood still for more than 5 minutes (or RPGLeveling is not installed).

**The lantern went out.** Your permission ended (or the lantern belongs to another player). It lights up again when the permission comes back.

**What if I remove the plugin?** The items become "unknown item" in the inventories of whoever has them.

## Version history
- **1.2.5** (2026-12-23) — ImperiumCore 1.4.4 currency (no hard-coded "R$").
- **1.2.4** (2026-12-23) — release build (no behaviour change).
- **1.2.3** (2026-12-23) — staff replies (`status`, `recarregar`, `teste` and Admin tab) in the language of whoever asks (pt-BR/en-US).
- **1.2.2** (2026-12-23) — options editable from the ImperiumCore 1.4+ settings panel.
- **1.2.1** (2026-12-23) — security review: staff requests never duplicate, real actor for screen buttons, undo only with proof.
- **1.2.0** (2026-12-23) — ImperiumCore 1.3 central audit, single-use operations with an origin mark on every delivery, safe mode, per-player language and technical log.
- **1.1.0** (2026-12-23) — standard-layout screens, on-screen admin panel, Kingdom Menu entry, player picked from a list.
- **1.0.2** (2026-12-22) — optional data mirror to a MariaDB/MySQL database.
- **1.0.0** (2026-12-22) — first version: King's Axe, Crystal of Knowledge, Tamer's Amulet and Kingdom Lantern.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.en.md) | Migrated: now ships inside ImperiumPortal. |
| <img src="../ImperiumForja/icone.png" alt="" width="32"> | [ImperiumForja](../ImperiumForja/README.en.md) | Tools and weapons that level up with use. |
| <img src="../ImperiumFrascos/icone.png" alt="" width="32"> | [ImperiumFrascos](../ImperiumFrascos/README.en.md) | Store and transfer XP between skills (MMOSkillTree). |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.en.md) | Timed VIP ranks (LuckPerms). |
