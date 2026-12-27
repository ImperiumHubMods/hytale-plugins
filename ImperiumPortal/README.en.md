![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumPortal-2.4.2)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumportal)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumPortal — safe level-based random travel and a protected capital

> Version 2.4.2 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does

`/rtp` takes the player to a **safe** spot in the open world, chosen inside the difficulty zone that matches their level (from RPGLeveling). Safe means: outside protected claims (with a margin), outside forbidden areas (spawn, arenas), solid ground that is not leaves, lava or a trap, no big drop around and no dangerous monster nearby.

The player stands still for a few seconds before travelling (moving or fighting cancels) and arrives with short damage protection. Players in combat cannot escape with `/rtp`. The cooldown between trips can be reduced by rank/VIP.

There is also a **capital** (a world of its own on your server) protected by permission — only staff build — and a **portal**: stepping into the capital's portal box is the same as using `/rtp`, without the warm-up. The plugin also removes mod NPCs from the game's Forgotten Temple, keeps chosen NPCs in the capital and reloads the capital by itself if the world goes down.

> **Important:** the factory coordinates (center, forbidden areas, portal box) come from the map the plugin was built on. On your server, adjust them as explained in **Configuration › Adapting it to your map** before opening `/rtp` to players.

## Features

- RTP by level zone (zones 1–4, same ranges as RPGLeveling).
- Pick a zone equal to or below yours (`/rtp zona <n>`); higher only for staff.
- Background search with a queue, time limit and many safety filters; a failure does not cost cooldown.
- Still warm-up, arrival protection, combat-escape block.
- Cooldown by permission (uses the same EssentialsPlus reduction nodes), with a minimum floor.
- Allowed/blocked worlds for the command.
- Protected capital: placing, breaking, damaging and using blocks only with permission (doors, seats and benches allowed).
- Configurable capital portal (the admin marks the 3×3 box where they stand).
- Watchdog: reloads the capital world if it is unloaded (up to 5 times per hour).
- Admin tools to test searches, simulate decisions and check a spot.
- Trip log in `viagens.log` and central audit of every teleport.
- Every option editable from the in-game admin panel (with ImperiumCore 1.4+).

## Screens

All screens follow the standard Imperium screen template: path at the top, **Back**, **Home**, tabs, dangerous actions with **Confirm/Cancel** and, with ImperiumEssentials, **Back to menu**. A screen calls the same service as the command — it never allows more.

- **Random travel** — `/rtp`, `/rtp zonas` or **Realm Menu › Teleport › Random travel / Travel zones**: your level, your zone and cooldown; every enabled zone — allowed ones with **Travel**, those above your level **locked showing the required level**. **Travel to my zone** button.
- **Staff panel** — `/portaladm` or **Realm Menu › Staff › Portal and travel (staff)**: Status (status, reload), Zones (ranges, on/off, trips/refusals) and Tools (Check where I stand, Simulate level × zone).
- Chat only (they depend on the admin's position or are diagnostics): `portal`, `npc`, `npcs`, `achar`, `mapa`, `conferir`, `testar`, `simular`, `zonas`, `provas`, `templo`.
- Plain `/rtp` opens the screen; travelling directly is **`/rtp ir`**. The capital portal travels directly.

## Commands

### Players

| Command | Syntax | What it does | Permission |
|---|---|---|---|
| `/rtp` | `/rtp` | Opens the travel screen | `essentialsplus.rtp` (configurable in `rtp.permissaoUsar`; empty = free) |
| `/rtp ir` | `/rtp ir` | Travels now to a safe spot in your level's zone | same |
| `/rtp zona` | `/rtp zona <number>` | Travels to the chosen zone (equal to or below yours) | same |
| `/rtp zonas` | `/rtp zonas` | Opens the same zones screen | free |
| `/portais destinos` | `/portais destinos` | Lists the destinations you can pick: your portals and those of players linked to you (never others') | free |
| `/portais destino` | `/portais destino <your portal> <destination>` | Points one of your portals to a destination from the list (0 = none) — replaces the game screen | free |

### Administration

| Command | Syntax | What it does | Permission |
|---|---|---|---|
| `/portaladm` | `/portaladm` | Opens the staff panel | `imperiumportal.admin` |
| `/portaladm status` | `/portaladm status` | Plugin summary (integrations, protection, watchdog) | `imperiumportal.admin` |
| `/portaladm recarregar` | `/portaladm recarregar` | Reloads config and languages | `imperiumportal.admin` |
| `/portaladm zonas` | `/portaladm zonas` | Map of where each zone is | `imperiumportal.admin` |
| `/portaladm testar` | `/portaladm testar <zone> <times>` | Runs real searches without teleporting | `imperiumportal.admin` |
| `/portaladm simular` | `/portaladm simular <level> <zone>` | Tells whether a player of that level could go to the zone | `imperiumportal.admin` |
| `/portaladm conferir` | `/portaladm conferir <x> <z>` | Tells what RTP would decide at that spot | `imperiumportal.admin` |
| `/portaladm portal` | `/portaladm portal` | Marks the 3×3 portal box where you stand (in the capital) and saves it | `imperiumportal.admin` |
| `/portaladm npc` | `/portaladm npc <role>` | Moves an NPC from the `npcsDeMod.naCapital` list to where you stand | `imperiumportal.admin` |
| `/portaladm achar` | `/portaladm achar <text> <radius>` | Finds blocks whose id contains the text | `imperiumportal.admin` |
| `/portaladm mapa` | `/portaladm mapa <radius> <top>` | Ground map around you | `imperiumportal.admin` |
| `/portaladm npcs` | `/portaladm npcs <world>` | Lists NPCs in a world | `imperiumportal.admin` |
| `/portaladm provas` | `/portaladm provas` | Automatic refusal checks (only with `permitirTestes`) | `imperiumportal.admin` |
| `/portaladm templo` | `/portaladm templo` | Forgotten Temple test (only with `permitirTestes` and an empty server) | `imperiumportal.admin` |

## Permissions

| Node | Who should have it | What it grants | Package |
|---|---|---|---|
| `essentialsplus.rtp` | Everyone (default) | Use `/rtp` (node configurable in `rtp.permissaoUsar`) | jogador |
| `essentialsplus.rtp.reduce.cooldown.infinite` / `.9m` / `.7m` / `.5m` / `.3m` | Ranks/VIP | Reduces the cooldown (the best one wins; "infinite" becomes the `esperaMinima` floor) | jogador |
| `imperiumportal.semespera` | Staff | No cooldown at all | moderador |
| `imperiumportal.qualquerzona` | Staff | Pick a zone above your level | moderador |
| `imperiumportal.construir` | Staff/builders | Build and use blocks in the capital | moderador |
| `imperiumportal.admin` | Administrators | All of `/portaladm` and the staff panel | admin |
| `imperiumportal.limite.<n>` | By rank/VIP | How many teleporters the player may have (highest wins; none = 4) | jogador |
| `imperiumportal.limite.ilimitado` | Staff | No teleporter limit | admin |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus /vanish) in nick suggestions (node shared by all Imperium plugins) | moderador |
| `imperiumportal.elevador` | Everyone (config default) | Use and create elevators (node in `elevador.permissaoUsar`) | jogador |
| `imperiumportal.classificar` | Staff | `/classificarportal`: fix whether another mod's portal counts toward the limit | admin |
| `imperiumportal.fenda` | Staff | `/fenda abrir` and `/fenda fechar` (testing) | admin |
| `imperiumportal.semcusto` | Staff/VIP | Free trip when the Core charge is on (node in `rtp.permissaoSemCusto`) | moderador |
| `imperiumespaco.usar` | VIP | Own a Private Space (Space module) | jogador |
| `imperiumespaco.menu` | Everyone | Space option in the Kingdom Menu | jogador |
| `imperiumespaco.admin` | Staff | `/espacoadm` and bypass island protection | admin |
| `imperiummultiversos.admin` | Administrators | `/mundos`: rules, border, pre-generation and trim | admin |
| `imperiummultiversos.ignorar.borda` | Staff | Go past the world border (2.4.0: was `imperiummultiversos.borda.ignorar`) | moderador |

## Configuration

File: `mods/ImperiumHub_ImperiumPortal/config.json`. Reload: `/portaladm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Default language |
| `permitirTestes` | `false` | Enables `provas` and `templo` (testing only; keep `false`) |
| `prefixo` | `&#7FD4FF[Portal do Reino] &r` | Chat prefix |
| `mundoDestino` | `default` | Open world RTP takes players to |
| `portalJogador.telaDoJogo` | `false` | 2.4.0: `false` = outside staff nobody opens the game's teleporter screen (it lists EVERY portal in the world); pick the destination with `/portais destino`. `true` = game screen as before (leaks names) |
| `mundoCapital` | `reino` | Capital world — **set your capital's world name** |
| `rtp.ligado` | `true` | Turns RTP on |
| `rtp.centroX` / `centroZ` | `null` / `null` | Center for the radii — empty = spawn of `mundoDestino`; for another center, set both |
| `rtp.raioMinimo` / `raioMaximo` | `350` / `7000` | Minimum and maximum distance from the center |
| `rtp.sorteiosPorBusca` | `4000` | Cheap draws per search |
| `rtp.tentativasCarregar` | `12` | Spots actually checked per search |
| `rtp.buscasSimultaneas` | `2` | Concurrent searches (1–4) |
| `rtp.segundosLimiteBusca` | `25` | Maximum search time |
| `rtp.alturaMinima` / `alturaMaxima` | `40` / `300` | Accepted height range |
| `rtp.margemTerrenoChunks` | `1` | Margin around SimpleClaims claims |
| `rtp.raioMonstros` | `24` | Radius with no hostile monster |
| `rtp.segundosProtecao` | `8` | Arrival protection |
| `rtp.segundosAquecimento` | `5` | Standing still before travelling (portal = instant) |
| `rtp.esperaMinima` | `30` | Cooldown floor for ranks/VIP |
| `rtp.exigirTerrenos` | `true` | Without SimpleClaims RTP refuses everything (set `false` if you do not use claims) |
| `rtp.margemArea` | `24` | Margin of forbidden areas |
| `rtp.mundosPermitidos` | `default`, `reino` | Worlds where `/rtp` can be used |
| `rtp.papeisPerigosos` | wolf, bear, trork, skeleton… | Creatures treated as dangerous |
| `rtp.falhasParaEspera` / `esperaPorFalhas` | `3` / `60` | Consecutive failures that give a short cooldown |
| `rtp.segundosCombate` | `15` | Recent damage that blocks travel |
| `rtp.esperaPadrao` | `600` | Cooldown between trips (seconds) |
| `rtp.reducoes` | `essentialsplus.rtp.reduce.cooldown.*` nodes | Node → cooldown |
| `rtp.permissaoUsar` | `essentialsplus.rtp` | Node to use `/rtp` |
| `rtp.permissaoQualquerZona` | `imperiumportal.qualquerzona` | Node for zones above your level |
| `rtp.permissaoSemEspera` | `imperiumportal.semespera` | No-cooldown node |
| `rtp.mundosBloqueados` | `instance-*`, `minijogos`, `espaco*` | Worlds where `/rtp` is denied |
| `rtp.chaoProibido` | leaves, lava, magma… | Id fragments that are not valid ground |
| `rtp.quedaMaxima` | `3` | Maximum height difference around |
| `zonas[]` | 1–15, 15–50, 50–75, 75–100 | Zones (`numero`, `nome`, `nivelMinimo`, `nivelMaximo`, `ligada`); with RPGLeveling its ranges apply |
| `areasProibidas[]` | `[]` (empty) | Boxes RTP never lands in (`id`, `mundo`, `x1`, `z1`, `x2`, `z2`, `nota`) — mark your map's |
| `portais[]` | `[]` (empty) | Portal box — mark yours with `/portaladm portal` |
| `capital.proteger` | `true` | Protects the capital |
| `capital.permissaoConstruir` | `imperiumportal.construir` | Node to build |
| `capital.mensagemNegado` | text | Message when blocked |
| `capital.usoLiberado` | door, gate, chair, seat, stool, bench, ladder, sign | Blocks everyone may use |
| `npcsDeMod.ligado` | `true` | Enables mod NPC removal/upkeep |
| `npcsDeMod.mundosTemplo` | `instance-forgotten_temple`, `instance-forgotten-temple` | Temple worlds |
| `npcsDeMod.tirarDoTemplo` | `Endgame_Temple_Keeper` | Roles removed from the temple (Endgame & QoL NPC) |
| `npcsDeMod.naCapital[]` | empty | NPCs kept in the capital (`papel`, `x`, `y`, `z`, `yaw`, `nota`, `ligado`) |

### Adapting it to your map

By default `rtp.centroX/centroZ` are empty (= spawn of `mundoDestino`) and `areasProibidas` and `portais` start empty. When installing:

1. If the radii should count from somewhere other than the world spawn, note x and z and put them in `rtp.centroX` and `rtp.centroZ` (settings panel or `config.json`).
2. In `areasProibidas`, mark the areas nobody should land in (spawn, arenas, towns), using corners x1,z1 and x2,z2. An empty list `[]` is fine too (claims and the minimum radius still protect).
3. If you have a capital in its own world, put its name in `mundoCapital` and in `rtp.mundosPermitidos`; enter the capital, stand in the middle of your portal and run `/portaladm portal` (saves the 3×3 box). No capital? Set `capital.proteger = false` and leave `portais` empty (`[]`).
4. `/portaladm recarregar`, then `/portaladm zonas` and `/portaladm testar 1 5` to check.

Lists of objects (`zonas`, `areasProibidas`, `portais`, `npcsDeMod.naCapital`) are read-only in the panel; edit them in `config.json`.

Other files: `esperas.json` (cooldowns, saved every 15 s), `viagens.log`, `testes-rtp.log`. Texts: `Server/Languages/<language>/imperiumportal.lang` (pt-BR and en-US).

## Settings panel (ImperiumCore 1.4+)

With **ImperiumCore 1.4+**, every option in `config.json` can be edited in game on the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the plugin's ranges, the previous file becomes `.bak`, the plugin reloads immediately and the change is audited. Options that grant access (permission nodes) only change with `imperiumcore.config.comandos`.

The plugin's permissions appear in the **`/permissoes`** catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/portaladm recarregar`.

## Database (optional)

- **No database (factory default):** everything works with files only (`esperas.json`). Nothing connects.
- **With a MariaDB/MySQL database:** ImperiumCore keeps a **copy** (mirror) of each player's `/rtp` cooldown end in the `portal_espelho` table, for a website or dashboard. The file stays the source of truth; a database outage never affects the game.
- How to enable: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `"ligado": true`, `"segundos"` and a `"banco"` block (`host`, `porta`, `base`, `usuario`, `senha`). Without that file, data stays on disk only. The plugin does not create the table: create it in your database with this schema:

```sql
CREATE TABLE IF NOT EXISTS portal_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

- To disable: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.5.5+** (party/clan link and unified protection for the player portal).
- **SimpleClaims** for `/rtp` with the default `rtp.exigirTerrenos = true` (without it RTP refuses everything; set `false` if your server has no claims).

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — screens appear in the **Realm Menu** (Teleport › Random travel and Travel zones; panel under Staff) with "Back to menu".
- **RPGLeveling** — player level and zone ranges (without it everyone is in zone 1).
- **SimpleClaims** — never lands in anyone's claim.
- **LuckPerms** — cooldown by rank/VIP.
- **Endgame & QoL** — the Temple Keeper is removed from the Forgotten Temple.
- **EssentialsPlus** — same cooldown reduction nodes; disable its `/rtp` (`disabledCommands`) so there are not two.

**Recommended**
- ImperiumGuarda (region protection) · ImperiumTerreno · an NPC mod to populate the capital.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| EssentialsPlus | Conflict | Both register `/rtp`; the Portal does not turn off EssentialsPlus' one by itself. | Add `rtp` to EssentialsPlus' `disabledCommands`. The wait-reduction nodes (`essentialsplus.rtp.reduce.cooldown.*`) still work in the Portal. |
| HiddenTeleporters | Replaces | The Portal reads its `warps_hidden.json` and returns the warps to the game file; while the mod is installed, `warps.json` is kept as a mirror. | Check with `/portaladm warps previa`, apply with `/portaladm warps aplicar` and remove HiddenTeleporters (the old file is kept as `.migrado`). |
| ImperiumEspaco (old) | Replaces | It became the Portal's Space module; the separate jar gets no more updates. | Replaces — remove the old jar (the configuration still applies). |

## Installation

1. Stop the server.
2. Put `ImperiumCore` and `ImperiumPortal-2.4.2.jar` in `mods/`; install SimpleClaims (and RPGLeveling if you want level zones).
3. Disable EssentialsPlus `/rtp` if it is installed.
4. Start the server and follow **Adapting it to your map** (center, forbidden areas, capital and portal).
5. `/portaladm recarregar` and `/portaladm testar 1 5`.

## How to translate

- Texts live in `Server/Languages/pt-BR/imperiumportal.lang` (default) and `en-US/imperiumportal.lang` (full English), as `key = text` with `{{name}}` markers — keep the markers.
- On first start the plugin copies them to `mods/ImperiumHub_ImperiumPortal/idiomas/`; edit the copy and run `/portaladm recarregar`. Missing keys come from the original.
- Screens and messages follow the viewer's game language (pt → pt-BR, en → en-US). The protected-capital message also follows the reader's language while `capital.mensagemNegado` keeps its factory text; if you change it in the config, your text is used for everyone. Replies from `/portaladm testar`, `simular` and `zonas` also follow the language of whoever runs them.
- New languages (es-ES, fr-FR…) without recompiling, through ImperiumCore: `/imperiumcore idioma exportar ImperiumPortal` → copy to `idiomas/<code>.lang`, translate and check with `/imperiumcore idioma conferir ImperiumPortal <code>`.

## Audit and logs

With ImperiumCore 1.3.3+, every effect of the plugin goes to the **central audit** (append-only with a hash chain; browse with `/auditoria`, Realm Menu › Staff):
- **Teleports:** `/rtp` and the capital portal, with **origin** and **destination** (world x,y,z), zone, level, cooldown and protection; every refusal with its reason (cooldown, combat, zone above level, blocked world, no safe spot, cancelled…).
- **Staff:** reload, panel opened, portal box changed (old → new), capital NPC moved, tests (`provas`, `templo`).
- **System:** NPC removed from the temple, capital NPCs created/replaced, watchdog reloading the capital, block denied in the capital (at most 1 entry per player every 2 s).
- **No money, no items:** the plugin never charges or delivers anything; Core safe mode does not block travel (status shows it).
- **Technical log:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumPortal/YYYY-MM-DD.jsonl`; `viagens.log` and `testes-rtp.log` remain human-readable.
- **Not recorded:** every hit cancelled by arrival protection and every combat tag (counters only in status), breaking without a player in the capital (explosions).

## FAQ

**/rtp says it found no spot.** The search applies many filters; try again (a failure costs no cooldown). Three failures in a row give a 1-minute cooldown. Also check that `rtp.centroX/centroZ` are on your map.

**Why can't I go to zone 4?** Only zones equal to or below your level; higher only with `imperiumportal.qualquerzona`.

**RTP refuses everything.** SimpleClaims was not detected and `rtp.exigirTerrenos` is on.

**I was cancelled midway.** Moving during the warm-up or taking/dealing damage cancels.

**My VIP had "no cooldown", but I wait 30 s.** "infinite" becomes the `esperaMinima` floor; zero cooldown only with `imperiumportal.semespera`.

**I have no capital.** Set `capital.proteger = false` and `portais = []`; `/rtp` works the same.

## Version history
- **2.4.2** (2026-12-27) — player portal: the check now covers your whole body height (from the block below up to your head) and, if it cannot check everything, the trip is cancelled; another mod's portal with "teleporter" in its name works again.
- **2.4.1** (2026-12-27) — player portal: only the game teleporter opens the gate, and with two under your feet you must be allowed to use both; RTP: `exigirTerrenos` only via SimpleClaims or ImperiumClas land; spaces world with the old jar opens only if it is enabled right now; charge also refunded when the world fails before the trip.
- **2.4.0** (2026-12-26) — fix batch from the independent review: the player portal never stays open without the target block; single use lets you pick the same destination again after it is cleared; teleporter screen replaced by `/portais destinos`; migrated warps checked after reload; elevator, border and Rift only take you to a safe spot; elevator and Rift are no combat escape; charge refunded automatically if the trip does not happen; RTP respects unified-protection claims; spaces world locked while the module is down; trim stops if the world opens and checks disk space. Requires ImperiumCore 1.5.5.
- **2.3.0** (2026-12-26) — Space and Multiverses become modules of this jar; Space protected on every action; Multiverses (per-world rules, border, pre-generation, trim with double confirmation and copy); elevator; other mods' portals in the limit; Kingdom Rift; arrival without bouncing.
- **2.2.0** (2026-12-26) — random travel with a safe destination (fluid in column and neighbours, head room, loaded piece); zones up to level 175; dismount before changing worlds; optional charge (shown = charged).
- **2.1.0** (2026-12-26) — portal only for owner, party and clan (checked on use); single use that survives restarts (`/portais`); breaking rule; map with your own portals and party ones with another icon; limit security fixes.
- **2.0.0** (2026-12-26) — HiddenTeleporters warps migrated without loss (`/portaladm warps`); player portal with a per-unit limit (default 4, `imperiumportal.limite.<n>`); permissions in LuckPerms autocomplete.

- **1.2.4** (2026-12-23) — neutral factory defaults: `rtp.centroX/centroZ` empty (= spawn of the destination world), `areasProibidas` and `portais` empty; the temple test returns to the world spawn.

- **1.2.3** (2026-12-23) — release build (no behaviour change).
- **1.2.2** (2026-12-23) — protected-capital message and replies from `/portaladm testar`, `simular` and `zonas` in the reader's language (pt-BR/en-US).
- **1.2.1** (2026-12-23) — config editable in the ImperiumCore 1.4+ admin panel (Realm Menu › Staff › Settings), with range checks, `.bak` and reload.
- **1.2.0** (2026-12-23) — central audit (teleports with origin and destination, refusals, staff and system actions), technical log, per-player language, atomic cooldown saving.
- **1.1.0** (2026-12-22/23) — player and staff screens, Realm Menu, argument suggestions, pt-BR and en-US.
- **1.0.2** (2026-12-22) — optional database mirror and security review.
- **1.0.1** — watchdog that reloads the capital.
- **1.0.0** — first version.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.en.md) | Migrated: now ships inside ImperiumPortal. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.en.md) | Live-data holograms and server guide. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.en.md) | Extra options for claims (SimpleClaims). |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.en.md) | Grave that keeps your items on death. |
