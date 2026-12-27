![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumGeradores-1.2.6)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumgeradores)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumGeradores — lag-free creature generators with production caps

> Version 1.2.6 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Hytale has no player "spawner". ImperiumGeradores adds **generator blocks** with their own look: each one produces the items of a creature (chicken, zombie, spirits, golems…) by rolling the **game's official drop table**, without spawning any creature. Zero entities, zero AI, zero farm lag.

On top of the block stands the creature (a scenery object with no AI, no collision and never saved to the world) and a floating name with type, stack, level and owner.

To keep it from becoming an AFK farm or a money tap, the generator **only works with its owner nearby**, stores at most 2 hours of production and respects caps: sellable items and value per block per hour, value per owner per day and value for the whole server per hour. Past the cap, sellable items stop coming out; the rest (hide, bones, essences…) keeps going.

The player collects with **F on the block**, stacks up to 8 units on the same block and upgrades to level 5 paying with in-game money. Breaking it returns the units with their level and everything stored.

## Features
- 18 ready-made types (animals, monsters, spirits and golems), each with its own item, icon, texture and model on top of the block.
- Production from the official drop table; the `itensFora` list keeps progression items from coming out of the generator.
- Stacking (up to 8) and 5 upgrade levels (×1 to ×2), with a cost proportional to the type's price.
- Only produces with the owner within 64 blocks and the world chunk already loaded (never loads chunks).
- Caps per category (items and value per block/hour), per owner/day (higher by permission) and per server/hour.
- Limits per player (higher by permission), per type and per map chunk.
- Blocked worlds for placing generators (regex).
- Only the owner and staff can use, hit and break them; explosions never break them.
- Player screens and a staff panel, with a "Give generator" wizard.
- Central audit with single-use operations: collecting, returning and giving never deliver twice.

## Screens
All screens follow the standard Imperium screen layout: path at the top, **Back**, **Home**, tabs, dangerous actions with **Confirm/Cancel** and, with ImperiumEssentials, **Back to menu**. The screen calls the same service as the command: permissions and rules are the same — the screen never grants more than the command. The command without arguments opens the screen; subcommands remain as chat shortcuts.

- **My generators** (`/geradores`, or Kingdom Menu › Money › Generators, with a "to collect" badge when something is stored): list with level, stack, location and what is stored; **Details**, **Upgrade** (shows the price and asks for confirmation before charging) and **Collect nearby** (yours within 32 blocks). **Prices and levels** tab.
- **Staff panel** (`/geradoresadm`, or Kingdom Menu › Staff › Generators (staff)): Status (status, reload), Generators (player → generators → details and **Remove**, with confirmation) and the **Give generator** wizard (type → player → amount and level → confirm).
- Chat only: `/geradores empilhar` (uses the item in hand) and `/geradoresadm teste …` (test tools that depend on an exact world position).
- Long lists are paginated; suggestions (Tab) on command arguments.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/geradores` (alias `/gerador`) | `/geradores` | Opens your generators screen | free | Screen |
| `/geradores lista` | `/geradores lista` | Lists your generators in chat | free | Chat |
| `/geradores coletar` | `/geradores coletar` | Collects from your generators within 32 blocks | free | Chat |
| `/geradores empilhar` | `/geradores empilhar` | Stacks the generator in your hand onto an identical one within 6 blocks | free | Chat |
| `/geradores melhorar` | `/geradores melhorar [id]` | Upgrades the generator (charges in-game money) | free | Chat |
| `/geradores precos` | `/geradores precos` | Types, prices and categories | free | Chat |
| `/geradores ajuda` | `/geradores ajuda` | Explains how to use it | free | Chat |

On the block: **F** collects; **F with an identical generator in hand** stacks.

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/geradoresadm` | `/geradoresadm` | Opens the staff panel | `imperiumgeradores.admin` | Screen |
| `/geradoresadm status` | `/geradoresadm status` | Plugin summary | `imperiumgeradores.admin` | Chat |
| `/geradoresadm recarregar` | `/geradoresadm recarregar` | Reloads config, languages and prices | `imperiumgeradores.admin` | Chat |
| `/geradoresadm lista` | `/geradoresadm lista [--nick=<nick>]` | Lists generators (all or one player's) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm info` | `/geradoresadm info <id>` | Details of a generator | `imperiumgeradores.admin` | Chat |
| `/geradoresadm dar` | `/geradoresadm dar <type> <nick> <qty> [--nivel=<n>]` | Gives generators to the player | `imperiumgeradores.admin` | Chat |
| `/geradoresadm remover` | `/geradoresadm remover <id>` | Removes a generator from the registry | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste colocar` | `/geradoresadm teste colocar <type> <x> <y> <z> [--pilha=<n>] [--nivel=<n>]` | Test generator (only with `permitirTestes`) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste produzir` | `/geradoresadm teste produzir <id> <hours>` | Simulates hours of production (only with `permitirTestes`) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste novahora` | `/geradoresadm teste novahora <id>` | Rolls over the cap hour (only with `permitirTestes`) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste coletar` | `/geradoresadm teste coletar <id> <ref>` | Collects to the ground as a single-use operation (same `ref` = repeated; only with `permitirTestes`) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste quebrar` | `/geradoresadm teste quebrar <id>` | Removes the block and drops everything, without a player (only with `permitirTestes`) | `imperiumgeradores.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumgeradores.admin` | Administration | `/geradoresadm` (screen and subcommands); use and break other players' generators |
| `imperiumgeradores.limite.<n>` | Ranks/groups | Up to `<n>` generator blocks (highest wins; above the `limites.porJogador` default, up to 64) |
| `imperiumgeradores.teto.veterano` | Ranks/groups | Daily cap of 25,000 (name and value editable in `limites.reaisDiaPorPermissao`) |
| `imperiumgeradores.teto.elite` | Ranks/groups | Daily cap of 35,000 (editable in `limites.reaisDiaPorPermissao`) |
| `imperiumgeradores.teto.mestre` | Ranks/groups | Daily cap of 45,000 (editable in `limites.reaisDiaPorPermissao`) |
| `imperiumgeradores.teto.heroi` | Ranks/groups | Daily cap of 55,000 (editable in `limites.reaisDiaPorPermissao`) |
| `imperiumgeradores.teto.lenda` | Ranks/groups | Daily cap of 70,000 (editable in `limites.reaisDiaPorPermissao`) |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus vanish) in nick suggestions |

The `imperiumgeradores.teto.*` nodes ship with example names; replace the keys of `limites.reaisDiaPorPermissao` with any names you like (e.g. `imperiumgeradores.teto.vip`). Player commands are free for everyone.

## Configuration
File: `mods/ImperiumHub_ImperiumGeradores/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language for messages |
| `prefixo` | `&8[&6Geradores&8] &r` | Chat prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for the day rollover (change it to your server's) |
| `arquivoLoja` | `GilloDaby_BetterShopAuction/Shop/shop.json` | Shop that defines what is sellable and for how much (relative to `mods/`; the highest sell price of each item counts) |
| `precosExtras` | `{}` | Extra sell prices (item id → value), added to the shop's |
| `cicloSegundos` | `60` | Production cycle |
| `raioDono` | `64` | Maximum distance from the owner (0 = the loaded chunk is enough) |
| `horasArmazem` | `2.0` | Hours of production the generator can hold |
| `pilhaMaxima` | `8` | Units per block |
| `mundosBloqueados` | `["minijogos.*","instance-.*",".*masmorra.*"]` | Worlds where generators cannot be placed (regex) |
| `itensFora` | `Upgrade_.*`, `.*Key.*`, `Coffer_.*`, `Weapon_.*`, `Armor_.*`, `Tool_.*`, `Recipe_.*`, `.*Lootbox.*`, `.*_Chave.*` | Items the generator never produces (regex) |
| `limites.porJogador` | `4` | Blocks per player |
| `limites.mesmoTipoPorJogador` | `5` | Blocks of the same type per player |
| `limites.porChunk` | `4` | Blocks per map chunk (any owner) |
| `limites.reaisDiaJogador` | `15000` | Daily cap of sellable value per owner (0 = none) |
| `limites.reaisDiaPorPermissao` | 5 `imperiumgeradores.teto.*` permissions | Higher daily cap by permission (highest wins) |
| `limites.reaisHoraServidor` | `400000` | Hourly cap for the whole server (0 = none) |
| `niveis` | 1: ×1.00 · 2: ×1.25 (0.25) · 3: ×1.5 (0.5) · 4: ×1.75 (0.75) · 5: ×2 (1.0) | `nivel`, `multiplicador` and `custo` (factor × type price × units) |
| `categorias` | basica 20/600 · comum 30/1200 · intermediaria 40/2000 · boa 80/3500 · avancada 160/5500 · fimdejogo 320/8000 | `nome`, `itensVendaveisHora`, `reaisHora`, `cor` |
| `tipos` | 18 types (`galinha`, `porco`, `vaca`, `ovelha`, `esqueleto`, `zumbi`, `aranha`, `goblin_mineiro`, `espirito_raiz`, `espirito_brasa`, `espirito_gelo`, `espirito_trovao`, `golem_acofogo`, `golem_trovao`, `golem_terra`, `golem_gelo`, `golem_chama`, `golem_areia`) | `item`, `nome`, `modelo`, `escalaModelo`, `categoria`, `abatesHora`, `drops` (`lista`, `chance`), `preco`, `loja` |
| `vitrine.ligada` | `true` | Shows the creature and name on top of the block |
| `vitrine.modelo` | `true` | Shows the model (false = name only) |
| `vitrine.altura` | `1.0` | Model height above the block |
| `vitrine.alturaNome` | `2.1` | Floating name height |
| `diasDeLog` | `14` | Days of local log kept |
| `permitirTestes` | `false` | Enables `/geradoresadm teste` (testing only; keep `false` on a live server) |

Each type's `loja` field is just a label shown in `/geradores precos` (where the block is sold). The defaults (`iniciante`, `aprendiz`, `veterano`, `elite`, `mestre`, `heroi`, `lenda`) are example names: replace them with your shops' names or leave them empty.

Without the BetterShopAuction shop and without `precosExtras`, no item counts as "sellable": the value caps cut nothing and only the block limits hold production back.

Data: `mods/ImperiumHub_ImperiumGeradores/dados/geradores.json` (registry; saved every 60 s and on shutdown; if it becomes unreadable, the plugin enters locked mode and nothing is written over it) and `dados/diario/YYYY-MM-DD.log`.
Reload: `/geradoresadm recarregar`.

## Settings panel (ImperiumCore 1.4+)
ImperiumGeradores registers its config class in the ImperiumCore panel. With **ImperiumCore 1.4+**, every option in `config.json` can be edited from the **Kingdom Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the config class range, the previous file becomes `.bak`, the plugin reloads immediately and the change goes to the audit log. Structures (`tipos`, `categorias`, `niveis`, `limites.reaisDiaPorPermissao`) are shown read-only; the `permitirTestes` test switch does not appear on the screen.

The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree imperiumgeradores`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/geradoresadm recarregar` (the plugin works the same and only logs that the screen is unavailable).

## Database (optional)
ImperiumGeradores works in two modes:
- **Without a database (factory default):** everything is stored in JSON files in the plugin folder; the audit trail stays in the ImperiumCore local journal. All features work.
- **With a MariaDB/MySQL database:** the plugin copies (mirrors) its data to the `geradores_espelho` table — useful for websites, dashboards and backups. What is mirrored: `gerador` (each placed generator: owner, level, stored items) and `dono_dia` (value sold per owner today). The **file remains the source of truth**: the game never depends on the database. Only changes are written; whatever disappears from the file is deleted from the database. Database down: the game keeps running and pending changes are resent automatically when it comes back.

The mirror **only turns on** if the file `mods/ImperiumHub_ImperiumCore/espelho.json` exists with the connection details (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Without that file, data stays on disk only; `"ligado": false` turns it off. The startup log says whether the mirror is on. The plugin does not create the table by itself; create it in your database:

```sql
CREATE TABLE IF NOT EXISTS geradores_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the settings panel). Items, icons, textures and models ship inside the jar.

**Integrates with (optional — works without them)**
- **VaultUnlocked** (with an economy plugin) — charges for upgrades and for stacking onto an already upgraded block. Without it, those charges are refused; everything else works.
- **BetterShopAuction** — the plugin only **reads** the shop file (`arquivoLoja`) to know what is sellable and for how much, the basis of the value caps. Another shop: use `precosExtras`.
- **ImperiumEssentials 1.4.2+** — the screen shows up in the Kingdom Menu (Money category, with a badge when there is something to collect) and the staff panel under Staff; screens get **Back to menu**. When it is the economy provider (1.4.3+), charge refusals come with a reason and are told apart from uncertain answers.
- **EssentialsPlus** — invisible players (`/vanish`) do not show up in nick suggestions for anyone without `imperium.ver-invisiveis`. It is not called for anything else.
- **LuckPerms** — declared only for load order; per-permission limits and caps work with any permission system. With Core 1.4+, the nodes show up in `/lp tree` and in the web editor.

**Recommended**
- A shop that sells the generator blocks (e.g. **ImperiumMercador** or **BetterShopAuction**) — or hand them out with `/geradoresadm dar`.
- **LuckPerms** with ranks (e.g. **ImperiumRankup**) — to give higher limits and caps per rank.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| Alec's Animal Husbandry | Coexists (automatic) | The generator's display creature is not an NPC (just a still model, no AI, never saved to the world), so this mod's Soul Lantern cannot capture it: no way to duplicate mobs. | Nothing; they can be used together. |

## Installation
1. Stop the server.
2. Put in `mods/` the jars of ImperiumCore (1.3.3+), ImperiumGeradores and, if you want, VaultUnlocked (with an economy plugin) and BetterShopAuction.
3. Start the server (the `mods/ImperiumHub_ImperiumGeradores/` folder is created with `config.json`).
4. Put the `ImperiumTale_Gerador_*` items up for sale in your shop (or hand them out with `/geradoresadm dar`).
5. Adjust caps, limits, types, `fusoHorario` and the `loja` labels in `config.json` and give the limit/cap permissions to your ranks.
6. Run `/geradoresadm recarregar`.

To uninstall, remove the jar: placed blocks become "unknown block" and the registry stays in `dados/`. Before that, if you want to give them back, use `/geradoresadm lista` and `dar`.

## How to translate
- Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` is complete, with `&` color codes and `{{name}}` markers — keep the markers.
- On first start the plugin copies the files to `mods/ImperiumHub_ImperiumGeradores/idiomas/`; edit the copy and use `/geradoresadm recarregar`. Keys missing from the copy come from the original file.
- Screens and chat (including the F-on-block reply) follow the game language of whoever is viewing (pt → pt-BR, en → en-US, plus community languages); any other language → the config's `idioma`.
- Other languages (es-ES, fr-FR…), without recompiling: `/imperiumcore idioma exportar ImperiumGeradores` writes the template with every key → copy it to `idiomas/<code>.lang` → translate after the `=` (keeping `{{markers}}` and `&colors`) → `/imperiumcore idioma conferir ImperiumGeradores <code>` → restart. Command descriptions in `/help` stay in pt-BR/en-US (they are inside the jar). The displayed type names come from each type's `nome` key in the config.

## Audit and logs
Generators write to the **ImperiumCore central audit log** (append-only journal with a hash chain and, if there is a database, a copy there; browse with `/auditoria`, Kingdom Menu › Staff), always with the block's world and position:
- `gerador.colocar` (type, level; refusals: limit, type limit, chunk limit, blocked world, disabled type) and `gerador.colocar.desfeito` (another protection cancelled the placement).
- `gerador.quebrar` (what was stored) and `item.gerador.devolver` (the generator with its level + the stored items; who received them or "on the ground").
- `item.gerador.coletar` — one per generator, with the collected content and what was left (full inventory).
- `gerador.empilhar` and `dinheiro.gerador.melhorar` — amount charged and **balance before/after** (and level before/after); `dinheiro.gerador.estorno` when a charge has to be refunded.
- `item.gerador.dar` (staff gives generators), `admin.gerador.remover` (with the stored items lost), `gerador.remover` (system: the block disappeared from the world), `admin.gerador.ver`, `admin.painel.abrir`, `admin.recarregar`, `admin.teste`, `gerador.dados.ilegivel` and recovery after a crash.

**Nothing delivered twice.** Collecting, returning a broken generator, refunding a charge and staff "give" are ImperiumCore **single-use operations**: the id is saved as pending **before** delivery and completed afterwards. The plugin's proof is the operation id saved in `dados/geradores.json` itself, in the same atomic write as the effect. When collecting, what leaves the generator is **saved before** it goes to the inventory; when returning, the broken generator only leaves the registry after it is delivered — a crash in the middle never leaves the items in the generator and with the player at the same time. Double click or two admins with the same request → "request already registered". If the server crashes midway, on restart only the proof decides: delivery saved → completed; saved that nothing left → undone; any doubt → **pending for staff** in `/auditoria` › Operations, never repeated nor undone on its own. Generators given by staff carry an invisible origin mark (operation id).

**Three-state economy.** Each charge or refund through VaultUnlocked ends as OK, REFUSED (certainly nothing moved: no economy, insufficient balance, invalid amount or a refusal with ImperiumEssentials 1.4.3+'s `RECUSADO:` code) or UNCERTAIN (no clear answer). An uncertain answer is never counted as done nor repeated: it stays pending for staff.

**Safe mode.** If the audit journal stops writing, nothing that delivers items happens: collecting, breaking a generator (the return) and staff "give" are refused with a notice; stacking that would cost money too. Production, queries, screens, upgrading and removing keep working. The return of an already broken generator waits and is retried automatically when the journal comes back.

**Technical log.** Warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumGeradores/YYYY-MM-DD.jsonl` with the operation (or generator) id as correlation; handled failures are never swallowed. The local log `dados/diario/YYYY-MM-DD.log` is kept (place, stack, upgrade, collect, break, cap). A screen button is recorded as the admin who pressed it.

**What is not recorded:** each cycle's production (only cap cuts go to the local log); the wallet balance belongs to the economy provider — we record the before/after it reported; the player's inventory after delivery is saved by Hytale (the plugin requests an immediate save; items on the ground depend on the world save, every 10 s).

## FAQ
**Does any creature spawn?** No. The generator rolls the creature's drop table; the figure on top of the block is just scenery.

**My generator stopped.** It only works with you within 64 blocks and stores at most 2 hours of production — collect it so it starts again.

**Why did some items stop coming out?** The hourly (block), daily (owner) or hourly (server) cap was reached. Non-sellable items keep coming out.

**Does breaking and placing it again reset the hourly cap?** No. The cap window is kept per owner and type and continues where it left off.

**Can I place a generator in a dungeon or minigame?** Not in the worlds listed in `mundosBloqueados`.

**Amounts show "R$".** The currency symbol is fixed in this version.

**I don't use BetterShopAuction.** Everything works; set sell prices in `precosExtras` for the value caps to apply, or set `arquivoLoja` to empty.

## Version history
- **1.2.6** (23/12/2026) — server currency through ImperiumCore 1.4.4+ (previously a fixed "R$"); factory per-permission caps and `loja` labels with example ranks (`veterano`…`lenda`).
- **1.2.5** (2026-12-23) — license notice (`LICENSE.txt`, pt/en) inside the jar; nothing changes in game.
- **1.2.4** (2026-12-23) — staff summary, reload and info, the wallet refusal reason and the item's "Level N stored" line in the
  reader's language (pt-BR or en-US).
- **1.2.3** (2026-12-23) — options editable from the ImperiumCore 1.4+ settings panel.
- **1.2.2** (2026-12-23) — three-state economy: only a refusal with a code (`RECUSADO:`) counts as "nothing left"; everything else stays pending for staff.
- **1.2.1** (2026-12-23) — security review: unreadable `geradores.json` = locked mode; uncertain charges pending; staff requests never duplicate; real actor for screen buttons.
- **1.2.0** (2026-12-23) — ImperiumCore 1.3 central audit, single-use operations with proof in the data file, safe mode, per-player language in chat and technical log.
- **1.1.0** (2026-12-23) — player screens and staff panel, Kingdom Menu entry, argument suggestions, texts in pt-BR and en-US.
- **1.0.2** (2026-12-22) — optional data mirror to a MariaDB/MySQL database and security review.
- **1.0.0** (2026-12-22) — first version: 18 generator types, stacking, upgrades and production caps.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.en.md) | Virtual clan storage on claimed land. |
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.en.md) | Player bank with statement and daily interest. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.en.md) | Lucky blocks. |
