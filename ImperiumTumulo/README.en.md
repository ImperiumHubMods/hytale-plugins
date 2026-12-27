![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumTumulo-1.2.4)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumtumulo)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumTumulo — safe grave with a tombstone on death, without losing or duplicating items

> Version 1.2.4 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
When a player dies, their items (inventory, hotbar, armour, utility, tools and backpack) go into a **grave** with a **tombstone** at the
nearest safe spot to the death — solid ground, no water or lava. If there is no spot (fell into the void, someone else's claim, a
temporary dungeon), it becomes a **spirit grave**: no tombstone, opened by command or from the screen.

Items are stored by the plugin, never in a world chest; the tombstone is just a marker. That's why explosions, block breaking or
rollbacks never touch the items. During protection (30 minutes by default) only the owner — and their group — can open the grave.
Afterwards it can be open to everyone or stay owner-only, and it expires after 72 hours.

Hitting the tombstone opens the grave window (take-only); while crouching, it takes everything at once (armour goes back on). The grave
shows on the map and compass only to whoever can open it, and chat shows the coordinates. VIPs can mark a **home chest**: on death, items
go there.

## Features
- Grave at the nearest safe spot to the death, with radius search and climbing up to the surface.
- Spirit grave for the void, other people's claims and instances.
- Items stored in the game's own format (durability and metadata preserved).
- Owner and group protection (PartyPro or SimpleClaims group); rules after protection and on expiry.
- Anti-duplication: acts between the game's death steps; one person at a time in the window; "Take all" and "Return" are single-use
  operations (never delivered twice); if anything fails, items drop on the ground like in the vanilla game.
- PvP modes: `saqueavel` (lootable), `matador` (killer), `protegido` (protected), `nativo` (vanilla).
- Respects the world's item-loss rules (keepInventory, creative, configured loss and death durability).
- Worlds without graves (e.g. minigames) and spirit worlds (instances).
- Map and compass marker; `/tumulo onde` with distance and direction.
- VIP home chest and remote recovery.
- Grave limit per player and a list of items that stay in the inventory.
- Public API (`br.com.imperiumhub.tumulo.api.ApiTumulo`) with counters and events for other plugins.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/tumulo` — **My graves**: each grave with place, stacks, state and distance/direction; **Where**, **Take all** and **Open** buttons
  (Open uses the game's chest window). **Home chest** tab (VIP): mark the nearest chest and unmark it (with confirmation).
- `/tumuloadm` — **staff panel**: Status (status and reload) and Graves (player → graves with Open, Return, Expire and Delete; Expire and
  Delete ask for confirmation).
- Long lists are paged (« Previous · Page x of y · Next »); command arguments have suggestions (online nicks, numbers).

Path in the **Realm Menu** (with ImperiumEssentials): **Adventure and events › My graves** (with a badge showing how many graves you
have) and **Staff › Graves (staff)**.

Screens follow the standard Imperium screen layout: path at the top, tabs, **Back**, **Home**, **Back to menu** (ImperiumEssentials
only) and **Close**; dangerous actions ask **Confirm/Cancel**. A screen calls the same service as the command — never grants more — and
uses the viewer's game language.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /tumulo (aliases `/tumulos`, `/tumba`) | `/tumulo` | Opens the screen with your graves | free | Screen |
| lista | `/tumulo lista` | Lists your graves | free | Chat |
| onde | `/tumulo onde [n]` | Coordinates, distance and direction (no number = nearest) | free | Chat |
| abrir | `/tumulo abrir [n]` | Opens the item window (near the tombstone; spirit graves from anywhere; VIP from afar) | free | Game window |
| pegar | `/tumulo pegar [n]` | Takes everything from the grave | free | Chat |
| casa | `/tumulo casa <marcar\|ver\|tirar>` | Marks, shows or removes the home chest | `imperiumtumulo.casa` | Chat |

### Administration (`imperiumtumulo.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /tumuloadm | `/tumuloadm` | Opens the staff panel | `imperiumtumulo.admin` | Screen |
| status | `/tumuloadm status` | Plugin status | `imperiumtumulo.admin` | Chat |
| recarregar | `/tumuloadm recarregar` | Reloads config and languages | `imperiumtumulo.admin` | Chat |
| lista | `/tumuloadm lista [player]` | Owners with graves, or a player's graves and counts (created/recovered/lost) | `imperiumtumulo.admin` | Chat |
| abrir | `/tumuloadm abrir <player> <n>` | Staff opens the grave | `imperiumtumulo.admin` | Game window |
| devolver | `/tumuloadm devolver <player> <n>` | Returns the items to the (online) owner | `imperiumtumulo.admin` | Chat |
| remover | `/tumuloadm remover <player> <n>` | Deletes the grave | `imperiumtumulo.admin` | Chat |
| vencer | `/tumuloadm vencer <player> <n>` | Expires the grave now (follows `aoVencer`) | `imperiumtumulo.admin` | Chat |
| teste | `/tumuloadm teste <x> <y> <z> [world]` | Creates a test grave through the same death path (only with `permitirTestes` on) | `imperiumtumulo.admin` | Chat |

`[n]` = number in the list (no number = nearest grave).

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumtumulo.casa` | VIP | Home chest and remote grave recovery |
| `imperiumtumulo.admin` | Administrators | All of `/tumuloadm` and opening others' graves |

## Configuration
File: `mods/ImperiumHub_ImperiumTumulo/config.json`. Reload: `/tumuloadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&7Túmulo&8] &r` | Chat message prefix |
| `protecaoMinutos` | `30` | Minutes in which only the owner (and group) can open |
| `aposProtecao` | `saque` | After protection: `saque` (everyone can open) or `dono` (owner only) |
| `vidaHoras` | `72` | Hours until the grave expires (minimum 1) |
| `aoVencer` | `sumir` | `sumir` (vanish, logged) or `derrubar` (drop the items at the tombstone) |
| `maxPorJogador` | `10` | Active graves per player; above it, the oldest expires (0 = no limit) |
| `blocoLapide` | `Furniture_Village_Tombstone` | Tombstone block (missing = spirit grave) |
| `raioBusca` | `6` | Radius to find a safe spot, in blocks (0–16) |
| `subirAte` | `48` | Maximum climb up to the surface (0–128) |
| `alturaMinima` | `0` | Below this counts as "fell into the void" (spirit grave) |
| `distanciaAbrir` | `6` | Distance to open/take by command (2–32) |
| `respeitarTerrenos` | `true` | Never places a tombstone in someone else's SimpleClaims claim |
| `mundosSemTumulo` | empty | Worlds where death follows the vanilla rule (`*` allowed) |
| `mundosEspirituais` | `instance-*` | Temporary worlds with spirit graves (`*` allowed) |
| `manterNaMorte` | empty | Item ids kept in the inventory (`*` allowed) |
| `grupoAbre` | `true` | The owner's group (PartyPro or SimpleClaims) can open during protection |
| `pvp.modo` | `saqueavel` | Death by a player: `protegido`, `saqueavel`, `matador` or `nativo` |
| `casa.ativo` | `true` | Enables the VIP home chest |
| `casa.raioMarcar` | `4` | Radius to find the chest when marking (1–8) |
| `marcadorNoMapa` | `true` | Shows graves on the map (only to whoever can open them) |
| `iconeMapa` | `Death.png` | Map marker icon |
| `permitirTestes` | `false` | Enables `/tumuloadm teste` (testing only; keep `false`) |

`mundosSemTumulo` ships empty: add your server's minigame world names (e.g. `minijogos`, `arena_*`).
Data: `dados/tumulos.json` (items), `dados/casas.json`, `dados/estatisticas.json`, `dados/tumulos.log`. If `tumulos.json` is unreadable,
the plugin never writes over it. Texts: `idiomas/pt-BR.lang` and `idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
plugin's own config class, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit log.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumtumulo`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/tumuloadm recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes:
- **No database (factory default):** everything lives in files (`dados/`). Graves, home chest, screens and audit work normally.
- **With a MariaDB/MySQL database:** ImperiumCore copies (mirrors) the data to the `tumulo_espelho` table, for a website, panel or
  backup: `tumulo` (active graves with their items), `casa` (VIP home chest) and `estatistica` (created/recovered/lost per player). The
  **file remains the source of truth**: the game never depends on the database. Only what changed is written; if the database goes
  down, pending changes are re-sent automatically when it comes back.

To enable: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `"ligado": true`, `"segundos"` and a `"banco"` block (`host`,
`porta`, `base`, `usuario`, `senha`) and create the table in your database:

```sql
CREATE TABLE IF NOT EXISTS tumulo_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To disable: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.3` (1.4+ for the settings panel).

**Integrates with (optional — works without them)**
- **ImperiumEssentials** (1.4.2+) — shows up in the **Realm Menu** (Adventure and events category, with a grave badge; the staff panel
  under Staff) and screens get **Back to menu**.
- **PartyPro** — the owner's party can open the grave during protection.
- **SimpleClaims** — the claim's group can open; the tombstone never enters someone else's claim.
- **MajorDungeons** — dungeons with item loss disabled are respected (no grave); instances become spirit graves.
- **LuckPerms** — give `imperiumtumulo.casa` to a VIP group and autocomplete nodes.

**Recommended**
- **ImperiumVip** (or any VIP group) for the home chest · **ImperiumClas** (clan wars) · **BetterMap** (the grave marker coexists with
  its own) · **EssentialsPlus** (`/back` takes you near the grave).

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| Gravestones | Replaces | Does the same thing (a grave holding your items on death). Both act on the same death; Gravestones declares no order relative to the game's drop and keeps items inside a world block, which explosions, rollbacks or breaking can wipe. | Remove Gravestones. There is no migrator: before removing it, let players collect their open graves from it. |

## Installation
1. Stop the server.
2. Put `ImperiumCore` and `ImperiumTumulo-1.2.3.jar` in `mods/`.
3. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumTumulo/`.
4. Give `imperiumtumulo.casa` to VIPs and `imperiumtumulo.admin` to staff.
5. Set `mundosSemTumulo` to your server's minigame worlds, from the Settings screen (Core 1.4+) or in `config.json` +
   `/tumuloadm recarregar`.

Uninstall: remove the jar. Graves stay in `dados/`; tombstones left in the world become ordinary blocks.

## How to translate
Texts live in `.lang` files (`key = text`, `&` colour codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` is complete. On first start the plugin copies both to `mods/ImperiumHub_ImperiumTumulo/idiomas/`; edit the copy and run
`/tumuloadm recarregar`. Missing keys come from the original file. Screens, replies, alerts and the map marker text follow the recipient's
game language (pt → pt-BR, en → en-US). Other languages without recompiling (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumTumulo` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` →
`/imperiumcore idioma conferir ImperiumTumulo <code>` → restart.

## Audit and logs
The grave writes to the **ImperiumCore central audit log** (append-only journal with a hash chain; browse it with `/auditoria`, Realm
Menu › Staff):
- `bau.tumulo.criar` (owner, death position, content summary, killer in PvP, what dropped), `bau.tumulo.lapide` /
  `bau.tumulo.espiritual`.
- `bau.tumulo.abrir` (who opened and their relation to the grave; blocked attempts too), `bau.tumulo.retirar` (who took what through the
  window).
- `item.tumulo.pegar` / `item.tumulo.devolver` (items delivered, stacks left, operation id).
- `bau.tumulo.casa`, `casa.tumulo.marcar` / `casa.tumulo.tirar` / `casa.tumulo.sumiu`.
- `bau.tumulo.encerrar`, `bau.tumulo.vencer`, `bau.tumulo.travar` / `bau.tumulo.destravar`.
- Staff: `admin.tumulo.*` (panel, reload, open, return, expire, remove, test), from the screen or chat.

**Nothing delivered twice:** "Take all", "Return" and the home chest are Core single-use operations, recorded as pending **before**
touching the items; the proof is `tumulos.json` itself (atomic swap). After a crash, anything the file can't prove is left **pending for
staff** in `/auditoria` › Operations and the grave is locked ("under review") — never retried or undone on its own. A failure after the
grave is created never drops the items again.

**Safe mode:** if the audit journal stops writing, take, return, opening the window, home chest and test are refused (with a warning)
and expiry is postponed — items stay stored. Deaths still create graves.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumTumulo/YYYY-MM-DD.jsonl`; `dados/tumulos.log` stays.

**Honest limits:** Hytale 0.8.3 doesn't signal when it saves the player's inventory; in a crash right after a delivery, the player may
lose what they received (never gain it twice — the content stays in the audit log so staff can recreate it).

## FAQ
- **I died and no tombstone appeared.** You fell into the void, died in someone else's claim or in a dungeon: the grave is a spirit grave. Use `/tumulo abrir`.
- **Can another player take my items?** During protection, only you and your group. Afterwards, it depends on `aposProtecao`. In PvP, by
  default the grave spawns open (`saqueavel`).
- **Does the tombstone break if hit?** No: hitting opens the window; damage is cancelled.
- **Can I take everything at once?** Yes: hit it while crouching, use the Take all button or `/tumulo pegar`.
- **In the minigame my items dropped on the ground.** Worlds in `mundosSemTumulo` follow the vanilla rule.
- **My grave is gone.** It expired (72 h by default) or you went over the grave limit and the oldest expired.
- **The grave says "under review".** A take was interrupted by a crash; staff decides in `/auditoria` › Operations.

## Version history
- **1.2.4** (2026-12-23) — `/tumuloadm status` and `recarregar` (chat and screen) in both languages.
- **1.2.3** (23/12/2026) — `mundosSemTumulo` ships empty (each server adds its own minigame worlds).
- **1.2.2** — options editable in the ImperiumCore 1.4+ settings panel.
- **1.2.1** — security review: a failure after creating the grave never drops items again; the window isn't blamed for what the system
  removed; staff requests deliver only once; test only with `permitirTestes`.
- **1.2.0** — ImperiumCore central audit, take/return/home chest as single-use operations, safe mode, technical log and per-player
  language in chat and on the map too.
- **1.1.0** — player screens and staff panel, Realm Menu entry, pt-BR and en-US texts.
- **1.0.1–1.0.2** — fixes, security review and optional database mirror (MariaDB/MySQL).
- **1.0.0** — first version.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.en.md) | Migrated: now ships inside ImperiumPortal. |
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.en.md) | Safe random teleport by level. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.en.md) | Block and chest logging with rollback. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.en.md) | Extra options for claims (SimpleClaims). |
