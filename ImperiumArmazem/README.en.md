![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumArmazem-1.2.4)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumarmazem)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumArmazem — virtual clan storage, with screen, search and selling

> Version 1.2.4 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
The Storage is a **core** (a special block) that the clan owner places in the clan's claim (SimpleClaims). It keeps items in a **virtual
stock**: it starts with 540 slots and can reach 10,000 by buying levels with in-game money. Each slot holds one stack of an item.

Clan members open the storage by hitting the core or with `/armazem` from anywhere in the claim. The screen has **search by name**,
taking one stack or everything, storing your backpack, **pulling every chest in the claim** at once, selling, upgrading and picking up
the core.

The clan owner can **sell** items from the storage at the server shop's sell price (BetterShopAuction), with a fee and a daily cap, so
the storage never pays more than the shop.

It was built so nothing is duplicated: the item leaves its origin before entering the destination, and leftovers go back. Items never
vanish — without VIP, the storage only stops accepting beyond its capacity; taking out is always allowed.

## Features
- Virtual stock from 540 to 10,000 slots (20 paid, configurable levels).
- Own screen with search, icons, take 1 stack / all, sell 1 stack, store backpack, pull claim chests, upgrade, pick up.
- Opens by hitting the core or with `/armazem` inside the clan's claim.
- Only the clan owner and members can open it (allies and people who rented claim access can't).
- Pulls chests through the game's container index, only in loaded world chunks; ignored-chest list.
- Sells at the shop price minus a fee, with per-storage and server-wide daily caps.
- Indestructible core (not even explosions); picking it up keeps the stock; a lost core is returned for free.
- Only plain items go in (no enchantments, custom names or wear), so special data is never wiped.
- VIP levels: only count while the owner has VIP.
- Nothing twice: purchases, levels, sales and withdrawals are ImperiumCore single-use operations.
- Item, texture, icon and screens included in the jar.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- **Stock** (hit the core or `/armazem`): search, take, store backpack, pull chests, sell, upgrade, pick up.
- **Panel** (`/armazem painel`, from the menu, or `/armazem` while the clan has no storage yet): **Storage** tab (status, Open stock,
  **Buy core** with confirmation and get the core again), **Levels** tab (slots, cost and requirement of each level) and, with
  `imperiumarmazem.admin`, the **Admin** tab (status, reload and the storage list with Open).

Path in the **Realm Menu** (with ImperiumEssentials): **Land and homes › Clan Storage** and **Staff › Storage (admin)**.

Screens follow the standard Imperium screen layout: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu**
(ImperiumEssentials only) and **Close**; buying, selling and picking up ask for confirmation. Each screen uses the viewer's game language
and never grants more than the commands.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /armazem (`/armazém`) | `/armazem` | Opens your clan's storage (without one, opens the panel) | free (clan member with chest access) | Screen |
| painel | `/armazem painel` | Opens the panel (status, levels, purchase) | free | Screen |
| comprar | `/armazem comprar` | Buys the core (1 per clan) | free (clan owner only) | Chat |
| nucleo | `/armazem nucleo` | Returns a lost core (60 s cooldown) | free (clan owner only) | Chat |
| niveis | `/armazem niveis` | Lists levels, slots, cost and requirement | free | Chat |

### Administration (`imperiumarmazem.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /armazemadm | `/armazemadm` | Opens the Admin tab | `imperiumarmazem.admin` | Screen |
| status | `/armazemadm status` | Plugin and integration summary | `imperiumarmazem.admin` | Chat |
| recarregar | `/armazemadm recarregar` | Reloads `config.json` and languages | `imperiumarmazem.admin` | Chat |
| lista | `/armazemadm lista` | Lists storages | `imperiumarmazem.admin` | Chat |
| ver | `/armazemadm ver <target>` | A storage's data (by nick or id) | `imperiumarmazem.admin` | Chat |
| abrir | `/armazemadm abrir <target>` | Opens another clan's storage | `imperiumarmazem.admin` | Screen |
| nivel | `/armazemadm nivel <target> <level>` | Sets the level | `imperiumarmazem.admin` | Chat |
| dar | `/armazemadm dar <nick>` | Gives a core to a clan owner | `imperiumarmazem.admin` | Chat |
| teste | `/armazemadm teste <action> <args>` | Test tools (only with `permitirTestes`) | `imperiumarmazem.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumarmazem.admin` | Administrators | `/armazemadm` and picking up/upgrading any storage |
| `imperiumarmazem.nivel.<classe>` | Rank group | Upgrading to the levels that require that class (default: `iniciante`, `aprendiz`, `veterano`, `elite`, `mestre`, `heroi`, `lenda`, `prestigio`) |
| `imperiumarmazem.vip` | VIP | VIP-marked levels take effect (node configurable in `permissaoVip`) |

Who can open the storage is decided by SimpleClaims: the clan owner and members with chest permission.

**Default rank classes:** the names `iniciante`, `aprendiz`… are the rank classes of an example server. On your server you can (a) give these
nodes to your LuckPerms groups, (b) replace the `permissao` field of each level in `niveis[]` with nodes named after your ranks (e.g.
`imperiumarmazem.nivel.iron`), or (c) leave `permissao` empty so the level is free for everyone.

## Configuration
File: `mods/ImperiumHub_ImperiumArmazem/config.json`. Reload: `/armazemadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&6Armazém&8] &r` | Chat message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for the journal and daily caps |
| `itemNucleo` | `ImperiumTale_Armazem_Reino` | Core item/block id (shipped in the jar; don't change it without another item) |
| `precoNucleo` | `2500` | Core price |
| `espacosAtivacao` | `540` | Slots when the core is bought (level 0) |
| `niveis[]` | 20 levels (756 → 10,000 slots; 2,000 → 13,000,000) | Each level with `espacos` (slots), `custo` (cost), `permissao` (empty = free) and `vip` (levels 11–20 are VIP); hard cap of 10,000 slots |
| `permissaoVip` | `imperiumarmazem.vip` | Permission that makes VIP levels count |
| `maxBausPorPuxada` | `200` | Maximum chests pulled at once (1–2000) |
| `bausIgnorados` | `ImperiumTale_Bau_Mercador*` | Chest ids never pulled (prefix with `*`) |
| `itensProibidos` | empty | Items that can't go in (prefix with `*`) |
| `venda.ligada` | `true` | Enables selling from the storage |
| `venda.arquivoLoja` | `GilloDaby_BetterShopAuction/Shop/shop.json` | Shop the sell price comes from |
| `venda.taxa` | `0.05` | Share of each sale kept by the server (0–0.9) |
| `venda.tetoDia` | `25000` | Sales cap per storage per day |
| `venda.tetoServidorDia` | `500000` | Server-wide cap per day (0 = no cap) |
| `venda.precosExtras` | empty | Prices for items not in the shop (id → price) |
| `segundosGravar` | `10` | Storage save interval (2–300; takes effect on restart) |
| `diasDeLog` | `30` | Days of journal kept (1–180) |
| `msEntreAcoes` | `150` | Minimum wait between screen clicks, in ms |
| `permitirTestes` | `false` | Enables `/armazemadm teste` (testing only; keep `false` on a live server) |

`bausIgnorados` ships with the id of a shop chest from another Imperium plugin (ImperiumMercador), which sells on its own; without that
plugin the entry does nothing — replace it or add the chests that should never be pulled on your server.
Data: `dados/armazens/<id>.json` (+ `.bak`) and `dados/diario/YYYY-MM-DD.log`. Texts: `idiomas/pt-BR.lang` and `idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
plugin's own config class, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit log.
Options that grant access (such as `permissaoVip`) can only be changed with `imperiumcore.config.comandos`; the `niveis[]` list is
read-only there and edited in the file. `segundosGravar` carries the "restart required" mark.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumarmazem`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/armazemadm recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes:
- **No database (factory default):** everything lives in files (`dados/armazens/`). Stock, purchases, sales, screens and audit work
  normally.
- **With a MariaDB/MySQL database:** ImperiumCore copies (mirrors) the data to the `armazem_espelho` table, for a website, panel or
  backup: `armazem` (each clan's stock) and `geral` (the server's daily cap). The **file remains the source of truth**: the game never
  depends on the database. Only what changed is written; if the database goes down, pending changes are re-sent automatically when it
  comes back.

To enable: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `"ligado": true`, `"segundos"` and a `"banco"` block (`host`,
`porta`, `base`, `usuario`, `senha`) and create the table in your database:

```sql
CREATE TABLE IF NOT EXISTS armazem_espelho (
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
- **SimpleClaims** — the storage belongs to the clan and sits in its claim.

**Integrates with (optional — works without them)**
- **ImperiumEssentials** (1.4.2+) — shows up in the **Realm Menu** (Land and homes category; the admin panel under Staff), screens get
  **Back to menu**, and it is the economy with double-payment protection.
- **VaultUnlocked** — buying the core, levels and selling (without an economy those actions are paused; storing and taking still work).
- **BetterShopAuction** — sell prices (without it, only `venda.precosExtras`).
- **LuckPerms** — level and VIP permissions, with node autocomplete.
- **ImperiumVip** — knows whether the owner has VIP while offline.
- **EssentialsPlus** — used only by the test tools (`permitirTestes`).

**Recommended**
- **ImperiumTerreno** (advanced options for the same claim) · **ImperiumMercador**.

## Do not use with

No known conflicts with third-party mods as of this version. Found one? Open an issue on GitHub.

## Installation
1. Stop the server.
2. Put `ImperiumCore`, `SimpleClaims` and `ImperiumArmazem-1.2.3.jar` in `mods/`.
3. (Recommended) Install VaultUnlocked and an economy (ImperiumEssentials works), BetterShopAuction and LuckPerms.
4. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumArmazem/`.
5. Adapt the levels to your server's ranks (see "Default rank classes"), give `imperiumarmazem.vip` to VIPs and
   `imperiumarmazem.admin` to admins, and run `/armazemadm recarregar`.

## How to translate
Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` is complete. To change a text (including the core item's
name, key `itens.ImperiumTale_Armazem_Reino.name`), edit the copy the plugin creates in `mods/ImperiumHub_ImperiumArmazem/idiomas/` and
run `/armazemadm recarregar`. Each player sees screens in their own game language (pt → pt-BR, en → en-US; anything else → the server
default). Missing keys fall back to the default. For a new language (e.g. `es-ES.lang`), copy `en-US.lang`, translate it and put it in
the same folder.

## Audit and logs
The storage writes to the **ImperiumCore central audit log** (append-only journal with a hash chain; browse it with `/auditoria`, Realm
Menu › Staff):
- **Core in the world:** `bloco.armazem.colocar` and `bloco.armazem.recolher` with world and position, `bloco.armazem.quebrar` (always
  refused).
- **Money:** `dinheiro.armazem.comprar`, `dinheiro.armazem.nivel` and `dinheiro.armazem.vender`, with amount, wallet before and after and
  the reason for each refusal.
- **Items:** `item.armazem.guardar`, `item.armazem.retirar`, `bau.armazem.puxar` (what left which chests), `item.armazem.nucleo`.
- **Staff:** opening the panel, opening/viewing another clan's storage, reload, giving a storage, changing level, tests and
  configuration changes through the Core panel.

**Nothing twice:** buying the core, upgrading, selling, taking out and staff actions that create value are Core single-use operations, on
a single queue; the id goes into the storage file in the same atomic write as the effect. After a crash, anything that can't be
confirmed is left **pending for staff** in `/auditoria` › Operations — never retried on its own. An uncertain economy reply is also left
pending (never treated as "not paid").

**Safe mode:** if the audit journal stops writing, the storage refuses buying, upgrading, selling, taking out, getting the core again,
picking up and giving a storage, with a warning; storing, pulling chests and queries keep working. **Technical log:** warnings and errors
in `mods/ImperiumHub_ImperiumCore/logs/ImperiumArmazem/YYYY-MM-DD.jsonl`; its own journal stays in `dados/diario/`.

**Honest limits:** chests and inventories are saved by Hytale on its own schedule — a crash between the storage save and the world save
can leave a difference (taking out saves the stock before delivering, so the risk is a "pending shortage", never duplication).

## FAQ
- **My VIP ended. Do I lose my items?** No. The stock stays; the storage just stops accepting beyond the non-VIP capacity. Taking out is
  always allowed.
- **Why won't my enchanted item go in?** Only plain items go in, so special data (enchantment, name, level, wear) is never wiped.
- **How do I move the core?** Use "Pick up" on the screen (the stock stays) and place the core again. Lost the item? `/armazem nucleo`.
- **Can clan allies open it?** No. Only the owner and members with chest permission in SimpleClaims.
- **Why weren't some chests pulled?** Only chests in loaded world chunks, up to `maxBausPorPuxada` at a time, and never those in
  `bausIgnorados`.
- **Amounts show as "R$".** In this version the currency symbol is fixed; amounts follow your server's economy.
- **I can't upgrade.** You're missing the level's permission (`niveis[].permissao`) or money; see the requirement on the Levels tab.

## Version history
- **1.2.4** (23/12/2026) — server currency through ImperiumCore 1.4.4+ (previously a fixed "R$"); example factory rank classes (`iniciante`…`lenda`, `prestigio`).
- **1.2.3** (12/23/2026) — license notice (`LICENSE.txt`, pt/en) inside the jar; nothing changes in game.
- **1.2.2** — the wallet refusal reason (insufficient balance, economy unavailable, refused) is shown in the language of whoever buys or
  upgrades.
- **1.2.1** — options editable in the ImperiumCore 1.4+ settings panel.
- **1.2.0** — ImperiumCore central audit, single-use operations for charges, sales, withdrawals and staff actions, safe mode, per-player
  language and fully revised English.
- **1.1.0** — panel in the standard layout, admin panel on screen, Realm Menu entry, pt-BR and en-US texts.
- **1.0.1** — security review and optional database mirror (MariaDB/MySQL).
- **1.0.0** — first version: core, virtual stock, levels, chest pulling and selling.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.en.md) | Player bank with statement and daily interest. |
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.en.md) | Clan wars. |
| <img src="../ImperiumGeradores/icone.png" alt="" width="32"> | [ImperiumGeradores](../ImperiumGeradores/README.en.md) | Creature drop generators, lag-free. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.en.md) | Chest that sells its contents at shop price. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.en.md) | Extra options for claims (SimpleClaims). |
