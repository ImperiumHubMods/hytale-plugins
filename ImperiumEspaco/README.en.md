![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumEspaco-1.2.3)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumespaco)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumEspaco — a private island for each player, in a separate world

> ⚠️ **This plugin is now part of ImperiumPortal.** Everything described here ships inside **ImperiumPortal 2.4.2** (or newer) and
> this separate jar no longer gets updates. Install only ImperiumPortal and remove `ImperiumEspaco` from the `mods/` folder — your configuration keeps working.

> Version 1.3.0 (module of ImperiumPortal 2.3.0) · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does

ImperiumEspaco gives each authorized player (for example, VIPs) an **island of their own**, 64×64 blocks by default, in a **separate, empty world**. Islands are 1,024 blocks apart, so nobody sees their neighbor.

In the spaces world there is **no PvP, no creature spawning and no fall damage**, and the time of day is fixed. Only the owner and **invited players** can build; nobody builds outside the islands. The owner can **open the space to visitors** (visitors can only look).

To keep the server light, the spaces world is **unloaded** when it has been empty for a few minutes and only loads again when someone enters. The island is created the first time the player goes to their space.

## Features

- Own island created automatically (size, ground layers, border and sapling configurable).
- Separate empty world, no PvP, no creatures, no fall damage.
- Invites (up to 10 per space, configurable) and spaces open to visitors.
- Returns the player to where they were when leaving.
- Whoever falls into the void or leaves the island is brought back; whoever enters an island without access is removed.
- World unloaded when empty (performance).
- The island is built **only once**, even with a double click or a server crash midway.
- Without the permission (e.g. VIP expired), the space is kept and comes back when the permission returns.
- Player and staff screens in pt-BR and en-US (each player sees them in their own game language).

## Screens

- **Private Space** — `/espaco` (or `/espaco menu`); in the Realm Menu: **Land and homes › Private Space**. Tabs: **My space** (status, Go/Create, Leave, open/close to visitors, invite, invited players with Remove — with confirmation) and **Visit** (spaces you are invited to or that are open, and visit by the owner's nick).
- **Spaces (admin)** — `/espacoadm`; in the Realm Menu: **Staff › Spaces (admin)** (permission `imperiumespaco.admin`). Status, reload, view/go to/delete a player's space (picked from a list) and load/unload the world.

The screens follow the standard Imperium screen template: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu** (only with ImperiumEssentials) and **Close**. Dangerous actions (removing an invite, deleting a space) ask for **confirmation** on the screen itself, and the confirmation runs exactly what it showed. A screen never grants more than the command. Only the test commands (`simular`, `teste`, `testerepetir`) stay chat-only.

## Commands

### Players

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/espaco` | `/espaco` | Opens your space screen | open (to own a space: `imperiumespaco.usar`) | Screen |
| `/espaco menu` | `/espaco menu` | Opens your space screen | open | Screen |
| `/espaco ir` | `/espaco ir` | Goes to your space (creates the island the first time) | `imperiumespaco.usar` (configurable in `permissao`) | Chat |
| `/espaco sair` | `/espaco sair` | Leaves the spaces world and returns to where you were | open | Chat |
| `/espaco convidar` | `/espaco convidar <nick>` | Invites a player (can enter and build); Tab suggests nicks | open (must own a space) | Chat |
| `/espaco remover` | `/espaco remover <nick>` | Removes the invite | open (must own a space) | Chat |
| `/espaco visitar` | `/espaco visitar <nick>` | Visits the space of someone who invited you or that is open | open | Chat |
| `/espaco membros` | `/espaco membros` | Your invited players and the spaces you are invited to | open | Chat |
| `/espaco publico` | `/espaco publico` | Opens/closes your space to visitors | open (must own a space) | Chat |
| `/espaco info` | `/espaco info` | Information about your space | open | Chat |

### Administration

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/espacoadm` | `/espacoadm` | Opens the admin screen | `imperiumespaco.admin` | Screen |
| `/espacoadm status` | `/espacoadm status` | Spaces created and world state | `imperiumespaco.admin` | Chat |
| `/espacoadm recarregar` | `/espacoadm recarregar` | Reloads config, texts and spaces | `imperiumespaco.admin` | Chat |
| `/espacoadm ver` | `/espacoadm ver <nick>` | A player's space | `imperiumespaco.admin` | Chat |
| `/espacoadm ir` | `/espacoadm ir <nick>` | Goes to a player's space (staff can enter any) | `imperiumespaco.admin` | Chat |
| `/espacoadm apagar` | `/espacoadm apagar <nick>` | Deletes the space record (the island stays in the world) | `imperiumespaco.admin` | Chat |
| `/espacoadm carregar` | `/espacoadm carregar` | Loads the spaces world now | `imperiumespaco.admin` | Chat |
| `/espacoadm descarregar` | `/espacoadm descarregar` | Unloads the world now (only when empty) | `imperiumespaco.admin` | Chat |
| `/espacoadm simular` | `/espacoadm simular <nick> <owner> <action>` | Access test: `ver` always; `convidar`, `remover` and `publico` only with `permitirTestes` | `imperiumespaco.admin` | Chat |
| `/espacoadm teste` | `/espacoadm teste <nick>` | Testing only (`permitirTestes`): creates the space and island of a test owner | `imperiumespaco.admin` | Chat |
| `/espacoadm testerepetir` | `/espacoadm testerepetir <nick>` | Testing only (`permitirTestes`): requests the already-built island again with the same id — proves nothing is placed twice | `imperiumespaco.admin` | Chat |

## Permissions

| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumespaco.usar` | VIP (or whoever you choose) | Owning a space and going to it (the node can be changed in the `permissao` key) |
| `imperiumespaco.admin` | Administrators | `/espacoadm` (screen and subcommands), entering any space and the "Spaces (admin)" entry in the Realm Menu |

The other player commands are open (invited players and visitors need no permission).

## Configuration

File: `mods/ImperiumHub_ImperiumEspaco/config.json` (created on first start). Reload: `/espacoadm recarregar`. Changing the world, distance or size after spaces exist only applies to new ones.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language for the plugin texts |
| `prefixo` | `&8[&dEspaço&8] &r` | Chat message prefix |
| `mundo` | `espacos` | Name of the spaces world (lowercase, digits and `_`, 3 to 32) |
| `tamanho` | `64` | Island side in blocks (even, 16 to 256) |
| `distancia` | `1024` | Distance between island centers (minimum size + 256, up to 8192) |
| `colunas` | `32` | Islands per grid row |
| `altura` | `100` | Island ground height |
| `alturaConstrucao` | `96` | How high you can build above the ground |
| `profundidade` | `24` | How deep you can dig below the ground |
| `camadas` | `Soil_Grass, Soil_Dirt, Soil_Dirt, Rock_Stone, Rock_Stone` | Ground layers, top to bottom (up to 8) |
| `borda` | `Rock_Stone_Brick` | Border block (empty = no border) |
| `muda` | `Plant_Sapling_Oak` | Sapling in the center (empty = none) |
| `maxMembros` | `10` | Invited players per space (0 to 50) |
| `permissao` | `imperiumespaco.usar` | Permission to own a space |
| `minutosDescarregar` | `3` | Minutes the world must be empty before unloading (0 = never) |
| `segundosVigia` | `2` | Interval of the check for players who fell or left the island |
| `segundosEspera` | `1` | Wait before teleporting (lets the island load) |
| `permitirTestes` | `false` | Testing only: enables `teste`, `testerepetir` and the `simular` actions that change invites |

Data: `dados/espacos.json` (spaces, invited players and return points).

**Your server's texts:** some default messages call the access the "VIP Pass" and point to the `/vip` command (e.g. `erro.sem-vip`, `tela.sem-vip`). If your server uses another name or command, change those texts in `idiomas/pt-BR.lang` and `idiomas/en-US.lang` and run `/espacoadm recarregar`.

## Settings panel (ImperiumCore 1.4+)

With ImperiumCore 1.4 or newer, every `config.json` option can be edited through the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the config class range, the previous file becomes `.bak`, the plugin reloads right away and the change goes to the audit log. The `permissao` option (grants access) can only be changed with `imperiumcore.config.comandos`.

The plugin permissions show in the `/permissoes` catalog and in LuckPerms (`/lp tree`, web editor), with autocomplete via `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/espacoadm recarregar`.

## Database (optional)

The plugin works in both modes:

- **No database (factory default):** everything lives in `dados/espacos.json`. Every feature works — spaces, invites, visits, screens and audit.
- **With a MariaDB/MySQL database:** ImperiumCore copies (mirrors) the data into the `espaco_espelho` table — useful to show on a website or dashboard. The file remains the source of truth: the game never depends on the database. What goes: `espaco` (each space: owner, invited players, open or not) and `volta` (where the player was before entering). Only what changed is written, on its own thread; database down = the pending change is kept and resent automatically when it comes back.

The mirror only turns on if `mods/ImperiumHub_ImperiumCore/espelho.json` exists with `"ligado": true` and the `banco` block (host, port, database, user and password of **your** database). Without that file, everything stays on disk (one line in the log). To turn it off, set `"ligado": false` or delete the file. The plugin does not create the table by itself; create it in your database:

```sql
CREATE TABLE IF NOT EXISTS espaco_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), tested on 0.8.3 · Java 25.
- **ImperiumCore 1.3.3+** (audit, single operation, languages and technical log; 1.4+ for the settings panel).

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — with it, the plugin shows in the Realm Menu (Land and homes category; the staff one under Staff) and screens get **Back to menu**. Without it, everything works the same through commands.
- **ImperiumVip** — tells whether a space owner still has VIP while offline (without it, the permission from the owner's last time online applies).
- **LuckPerms** — gives `imperiumespaco.usar` to the VIP group (or whoever you choose).
- **EssentialsPlus** — vanished players (`/vanish`) don't show in nick lists and suggestions.

**Recommended**
- **ImperiumTerreno** (land protection in the main world) and **ImperiumArmazem** (storage) — they complete the Land and homes category.

## Installation

1. Stop the server.
2. Copy `ImperiumCore` (1.3.3+) and `ImperiumEspaco-1.2.2.jar` into the `mods/` folder.
3. Start the server; `config.json` is created.
4. Give `imperiumespaco.usar` to the group allowed to own a space and `imperiumespaco.admin` to staff.
5. Adjust island size and look before players create spaces, then use `/espacoadm recarregar`.

## How to translate

Texts live in `mods/ImperiumHub_ImperiumEspaco/idiomas/` (`pt-BR.lang` default, `en-US.lang` complete). Each player sees screens and messages in their own game language (pt → pt-BR, en → en-US; other → the server default). For another language, create `idiomas/<code>.lang` (e.g. `es-ES.lang`) with the same keys — no recompiling; missing keys fall back to the default. With ImperiumCore, `/imperiumcore idioma exportar` generates the template file and `/imperiumcore idioma conferir` lists missing or extra keys. Then run `/espacoadm recarregar`.

## Audit and logs

The plugin writes to the **ImperiumCore central audit** (browse with `/auditoria` or Realm Menu › Staff):
- `teleporte.espaco.ir` / `.visitar` / `.admin` / `.sair` / `.vigia` — trips in and out with origin and destination, and refusals with the reason (no invite, no permission, owner without VIP…).
- `espaco.criar`, `espaco.ilha.construir` (where, blocks placed, layers, border, sapling), `espaco.convidar`, `espaco.desconvidar`, `espaco.publico`, `espaco.apagar`, `espaco.expulsar` and `protecao.barrar` (protected block, at most one entry every 2 s per player).
- Staff actions (`admin.*`) and system actions (`mundo.espacos.carregar` / `descarregar`).

**Nothing twice:** the island is built as an ImperiumCore **single operation**, with the proof stored in `espacos.json` itself. A double click, two requests or a restart midway place no blocks again; if the server crashes midway, the operation shows as pending for staff under `/auditoria` › Operações. With the audit journal stopped (safe mode), creating a space and building an island are refused; going, leaving, visiting and inviting keep working. The plugin neither pays nor charges anything.

**Technical log:** warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumEspaco/YYYY-MM-DD.jsonl`, with the operation id to link the error to what the player did.

## FAQ

**My VIP expired. Did I lose my island?** No. It is kept; you just can't enter until you have the permission again.

**Can visitors break things?** No. Visitors only look; only the owner and invited players build.

**Does the spaces world weigh on the server?** It only stays loaded with someone inside and is unloaded after `minutosDescarregar` empty.

**I changed the island size. Do old islands change?** No; only islands created afterwards.

**I fell off the island. Now what?** You are brought back automatically.

**I deleted a player's space. Does the island disappear?** No: only the record is deleted. If they create it again, a new island is made.

## Version history
- **1.3.0** (2026-12-26) — becomes a module of ImperiumPortal 2.3.0; island also protected against buckets, harvesting, rotating, mounting, pushing and explosions.
- **1.2.3** (2026-12-23) — ImperiumCore 1.4.4 currency (no hard-coded "R$").

- **1.2.2** (12/23/2026) — license notice (`LICENSE.txt`, pt/en) inside the jar; nothing changes in game.
- **1.2.1** — options editable through the ImperiumCore 1.4+ settings panel.
- **1.2.0** — central audit (teleports, creation, island, invites, visits, staff actions), island as a single operation with safe resume, safe mode, per-player language and technical log.
- **1.1.0** — screens on the standard template (player and staff), `/espaco` opens the screen, Realm Menu entries, player picked from a list and nick suggestions.
- **1.0.2** — optional copy of the data into a MariaDB/MySQL database (ImperiumCore mirror).
- **1.0.1** — security review: whoever enters an island without access (teleport from another mod, invite removed, VIP expired) is removed at once; `/espacoadm simular`.
- **1.0.0** — first version: private island in a separate world, invites, visits and a world that unloads when empty.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.en.md) | Safe random teleport by level. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.en.md) | Special owner-bound VIP items. |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.en.md) | Grave that keeps your items on death. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.en.md) | Timed VIP ranks (LuckPerms). |
