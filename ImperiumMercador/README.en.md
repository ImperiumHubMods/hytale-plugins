<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumMercador — the chest that sells by itself, plus a Tailor of mob outfits

> Version 1.3.2 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does

The **Merchant Chest** is a chest with its own look that **sells whatever is inside by itself** at the server shop's sell price (BetterShopAuction) and deposits the money **into the owner's account** through VaultUnlocked, even while they are offline.

There are two kinds: the **Merchant Chest** (event or shop reward; 10% fee, 20,000 cap per day) and the **Royal Merchant Chest** (for VIPs; 3% fee, 50,000 cap per day). Without VIP, the Royal chest **pauses and keeps** the items, and sells again by itself when VIP comes back.

The chest was designed not to become a money faucet: it never pays more than the shop, charges a fee, has a per-owner and a server-wide daily cap, and only removes items **after** the sale is reserved; if the economy refuses, the items go back. Special items (enchanted, renamed, with a forge level) are never sold — they stay in the chest.

Only the owner (and staff) can open, hit and break the chest; explosions do not break it. Breaking it as the owner returns the chest with everything inside.

The plugin also includes the **Royal Tailor**: a weekly showcase of **mob outfits** (Trork, Kweebec, Ancient Steel, Wool, Steel, Diving…) traded item for item, fixed "scraps" trades and a shortcut to the clothing category of your shop.

## Features

- Two blocks with their own model and texture (regular and Royal), included in the jar.
- Automatic selling at the shop sell price (`sellPrice`), plus optional extra prices.
- Fee, daily cap per owner, chests per player and a server-wide daily cap — all configurable.
- Each sale is a single-use operation: the same items are never paid twice; refused payment = items go back to the chest; uncertain answer = chest locked until staff decide.
- Sells only in already-loaded chunks (never loads chunks); light 10 s cycle.
- Automatic delivery of a Royal chest to players with the VIP permission.
- Chat summary every 15 min (only when something sold) and a daily sales log.
- **Royal Tailor:** 22 trades in the pool, 6 drawn per week (same for the whole server, change every Monday 00:00), per-player weekly limit, fixed scraps trades always available and a clothing shop button. Each trade is a single-use operation; enchanted, renamed, forged, damaged or worn items are never taken as payment.
- Every `config.json` option editable from the in-game admin panel (with ImperiumCore 1.4+).

## Screens

All screens follow the standard Imperium screen template: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu** (ImperiumEssentials only) and **Close**. Dangerous actions ask for **confirmation** on the screen. The screen uses the viewer's game language. Permissions are the same as the commands — a screen never allows more.

- **Merchant** — `/mercador` or **Realm Menu › Money and trade › Merchant**: **My chests** (type, location, sold today/cap, total, Pause/Resume) and **Prices** (with each type's fee).
- **Merchant (admin)** — `/mercadoradm` or **Realm Menu › Staff › Merchant (admin)**: status, reload, everyone's chests with nick filter and Remove, give chests and change a player's limit (with confirmation).
- **Royal Tailor** — `/alfaiate` or **Realm Menu › Character and progression › Royal Tailor**: **Weekly showcase**, **Scraps**, **Clothing shop** and, with `imperiummercador.admin`, **Admin** (status, preview of the next 4 weeks, reload).
- Chat only: `/mercadoradm simular` and `teste`, `/alfaiateadm teste` (lab).

## Commands

### Players

| Command | Syntax | What it does | Permission |
|---|---|---|---|
| `/mercador` | `/mercador` | Opens your chests screen (summary in the console) | free |
| `/mercador lista` | `/mercador lista` | Lists your chests in chat | free |
| `/mercador precos` | `/mercador precos` | Price table (40 most expensive) with each type's fee | free |
| `/alfaiate` | `/alfaiate` | Opens the Tailor screen | free |
| `/alfaiate trocar` | `/alfaiate trocar <id>` | Makes a showcase or scraps trade | free |
| `/alfaiate loja` | `/alfaiate loja` | Opens the shop clothing category (`comandoLoja`) | free |
| `/alfaiate lista` | `/alfaiate lista` | Lists this week's trades in chat | free |

### Administration

| Command | Syntax | What it does | Permission |
|---|---|---|---|
| `/mercadoradm` | `/mercadoradm` | Opens the admin panel | `imperiummercador.admin` |
| `/mercadoradm status` | `/mercadoradm status` | Summary (shop, economy, database, VIP) | `imperiummercador.admin` |
| `/mercadoradm recarregar` | `/mercadoradm recarregar` | Reloads config, languages and prices | `imperiummercador.admin` |
| `/mercadoradm lista` | `/mercadoradm lista [nick]` | Lists chests (everyone's or one player's) | `imperiummercador.admin` |
| `/mercadoradm dar` | `/mercadoradm dar <nick> <premio\|real> [qty]` | Gives chests to a player | `imperiummercador.admin` |
| `/mercadoradm limite` | `/mercadoradm limite <nick> <type> <total>` | Changes how many chests of that type a player may have | `imperiummercador.admin` |
| `/mercadoradm remover` | `/mercadoradm remover <id>` | Removes a chest from the registry | `imperiummercador.admin` |
| `/mercadoradm simular` | `/mercadoradm simular <nick> <id>` | Checks whether a non-owner could open/hit/break the chest | `imperiummercador.admin` |
| `/mercadoradm teste` | `/mercadoradm teste <x> <y> <z> <type> <item> <qty>` | Test chest at coordinates (only with `permitirTestes`) | `imperiummercador.admin` |
| `/alfaiateadm` | `/alfaiateadm status\|recarregar\|previa` | Tailor status, reload `alfaiate.json`, preview of the next weeks | `imperiummercador.admin` |
| `/alfaiateadm teste` | `/alfaiateadm teste <id> [times] [extra]` | Lab trade (only with `permitirTestes` in `alfaiate.json`) | `imperiummercador.admin` |

## Permissions

| Node | Who should have it | What it grants |
|---|---|---|
| `imperiummercador.admin` | Administration | `/mercadoradm`, `/alfaiateadm` and all subcommands; opening/breaking other players' chests |
| `imperiummercador.vip` | VIP | Royal chest works and is delivered automatically (node configurable in `real.permissao`) |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus /vanish) in lists and nick suggestions (node shared by all Imperium plugins) |

## Configuration

File: `mods/ImperiumHub_ImperiumMercador/config.json`. Reload: `/mercadoradm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Default language |
| `prefixo` | `&8[&2Mercador&8] &r` | Chat prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for the daily caps (set yours) |
| `arquivoLoja` | `GilloDaby_BetterShopAuction/Shop/shop.json` | Shop file (relative to `mods/`) providing the sell price |
| `precosExtras` | `{}` | Per-unit prices (item id → value) on top of the shop |
| `premio.item` | `ImperiumTale_Bau_Mercador` | Regular chest item/block (shipped in the jar; do not change) |
| `premio.taxa` | `0.10` | Regular chest fee (0–0.9) |
| `premio.tetoDia` | `20000` | Cap per owner per day |
| `premio.limite` | `1` | Chests per player (0–50) |
| `premio.permissao` | empty | Permission required from the owner (empty = always) |
| `real.item` | `ImperiumTale_Bau_Mercador_Real` | Royal chest item/block (shipped in the jar; do not change) |
| `real.taxa` | `0.03` | Royal chest fee |
| `real.tetoDia` | `50000` | Cap per owner per day |
| `real.limite` | `1` | Chests per player |
| `real.permissao` | `imperiummercador.vip` | Without it the chest pauses and keeps items |
| `segundosVenda` | `10` | Seconds between sales (5–300) |
| `minutosResumo` | `15` | Chat summary interval (1–240) |
| `tetoServidorDia` | `1000000` | Server-wide daily cap (0 = none) |
| `entregarVip` | `true` | Gives 1 Royal chest to players with the VIP permission |
| `diasDeLog` | `14` | Days the sales log is kept (1–90) |
| `espelho.ligado` | `true` | Database copy of today's sales (only acts with a database configured) |
| `espelho.segundos` | `60` | Mirror interval (15–600) |
| `banco` | empty | Own MariaDB/MySQL connection (`host`, `porta`, `base`, `usuario`, `senha`…) |
| `usarBancoDaPonte` | `true` | With `banco` empty, uses ImperiumPonte's connection if installed |
| `permitirTestes` | `false` | Enables `/mercadoradm teste` |

Data: `dados/mercador.json` (chests and owners), `dados/vendas/YYYY-MM-DD.log` (log) and `alfaiate-dados.json` (weekly trades). Texts: `Server/Languages/<language>/` (pt-BR and en-US).

**Important for your economy:** outfits that come out of Tailor trades should have no **sell** price in your shop — otherwise players trade cheap materials for outfits and sell them. Keep their `sellPrice` at 0 in BetterShopAuction.

## Royal Tailor — alfaiate.json

Separate file in the same folder, created from the default on first start; edit it and run `/alfaiateadm recarregar` (it does not appear in the settings panel).

| Option | Default | What it does |
|---|---|---|
| `ligado` | `true` | Turns the Tailor on |
| `comandoLoja` | `shop select main 5` | Command run as the player by the "Clothing shop" button — **point it to the clothing category of YOUR shop** (empty = no button) |
| `fuso` | `America/Sao_Paulo` | Time zone of the weekly reset (Monday 00:00) |
| `vitrinePorSemana` | `6` | Trades from the pool shown per week |
| `semente` | `imperiumtale` | Weekly draw seed — **replace with any text of your own** for a different showcase |
| `limitePadraoSemana` | `2` | Times per player per trade per week (each trade may set `limiteSemana`) |
| `permitirTestes` | `false` | Enables `/alfaiateadm teste` |
| `fixas[]` / `vitrine[]` | 3 scraps / 22 trades | Trades: `id`, `tema`, `peso`, `limiteSemana`, `saida` {item, qtd}, `entrada[]` |

## Settings panel (ImperiumCore 1.4+)

With **ImperiumCore 1.4+**, every option in `config.json` can be edited in game on the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the plugin's ranges, the previous file becomes `.bak`, the plugin reloads immediately and the change is audited. Database details and passwords never appear on screen. `alfaiate.json` is still edited in the file.

The plugin's permissions appear in the **`/permissoes`** catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/mercadoradm recarregar`.

## Database (optional)

- **No database (factory default):** everything works with files only. `banco` ships empty; nothing connects.
- **With a MariaDB/MySQL database:** the plugin keeps a **copy** (mirror) of today's sales per owner (`mercador_dia` table) for a web dashboard. The game never depends on it.
- How to enable: fill `banco` in `config.json` (or install ImperiumPonte with a database and keep `usarBancoDaPonte = true`); the table is in the source `sql/` folder.
- **Note:** with ImperiumPonte installed and `usarBancoDaPonte = true` (default), the mirror turns on by itself using its database. To avoid it, set `usarBancoDaPonte = false` or `espelho.ligado = false`.

## Without a database / with a database (`banco.ligado`)
> (Applies from the upcoming version listed first in the Version history.)
- **No database — `"banco": { "ligado": false }` (factory default):** everything works with the plugin folder files only: data, screens, rankings, single operations and audit (ImperiumCore local journal). Nothing tries to connect.
- **With a database — `"ligado": true`:** the Merchant sales also go to a MariaDB/MySQL database (for a website or panel). Use this plugin's own `banco` connection or leave it empty with `usarBancoDaPonte = true` to use ImperiumPonte's (if that one says `ligado: false`, it is not used). The file stays the source of truth; database down = the game goes on and pending writes are resent.
- **Upgrading from an older version:** without the key in `config.json`, the plugin decides once at startup — on if there was already a connection (here or in Ponte), off otherwise — and writes the value to the file. Nothing changes for existing users.
- The key lives only in the file (the panel's Settings screen hides the whole connection, which has a password).

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the settings panel).
- **VaultUnlocked** with an economy plugin — required in practice to pay sales (without it the chest does not sell).

**Integrates with (optional — works without them)**
- **BetterShopAuction** — sell price table and the Tailor's clothing shop (without it only `precosExtras` count and the shop button does nothing).
- **ImperiumEssentials 1.4.2+** — appears in the **Realm Menu** (Merchant under Money and trade, Tailor under Character and progression, admin under Staff) and screens get **Back to menu**.
- **ImperiumVip** — confirms the owner's VIP even while offline (Royal chest).
- **LuckPerms** — VIP and admin permissions.
- **ImperiumPonte** — shared database connection for the mirror.
- **EssentialsPlus** — invisible players hidden from lists.

**Recommended**
- ImperiumBanco · ImperiumArmazem · ImperiumTerreno or SimpleClaims (protect the ground under the chest) · an NPC mod (e.g. HyCitizens) that runs `/alfaiate` as the player.

## Installation

1. Stop the server.
2. Put `ImperiumCore`, VaultUnlocked (with an economy plugin), BetterShopAuction and `ImperiumMercador-1.3.2.jar` in `mods/`.
3. Start the server.
4. Check `arquivoLoja`, fees, caps and `fusoHorario` in `config.json`, and `comandoLoja`, `semente` and `fuso` in `alfaiate.json`.
5. Give `imperiummercador.admin` to administrators and `imperiummercador.vip` to the VIP group.
6. Run `/mercadoradm recarregar` and `/alfaiateadm recarregar`; give chests with `/mercadoradm dar <nick> premio`.

To uninstall, remove the jar: the chests become regular chests and the registry stays in `dados/`.

## How to translate

- Texts live in `Server/Languages/pt-BR/` (default) and `en-US/` (full English), as `key = text` with `{{name}}` markers — keep the markers.
- On first start the plugin copies them to `mods/ImperiumHub_ImperiumMercador/idiomas/`; edit the copy and run `/mercadoradm recarregar`. Missing keys fall back to the default.
- Each player sees screens and sale notices in their own game language (pt → pt-BR, en → en-US; anything else → server default).
- New languages (e.g. `es-ES.lang`) without recompiling, through ImperiumCore: `/imperiumcore idioma exportar ImperiumMercador`.

## Audit and logs

The Merchant writes to the **ImperiumCore central audit** (append-only journal with a hash chain; browse with `/auditoria`, Realm Menu › Staff):
- **Sales:** each sale with owner, chest (world and x, y, z), items, amount, fee, wallet before/after, what was left and the reason for sales not made; the day the owner or the server hit the cap.
- **Chests:** place, break, open, remove, pause/resume — with position and summarized contents, and refused attempts by non-owners; blocked explosions.
- **Deliveries:** VIP, staff and test chests, each carrying an invisible origin mark on the item.
- **Tailor:** each trade (what went in, what came out, status, week), clothing shop opening, preview and tests.
- **Staff:** limits (before/after), reload, panel opened, simulate.

**Never paid or delivered twice.** Each sale, delivery and trade is an ImperiumCore **single-use operation**. If something is uncertain (payment error, crash midway), it stays **pending for staff** in `/auditoria` › Operations and the chest stays **locked** until they decide — never retried by itself.

**Safe mode.** If the audit journal stops writing, the Merchant does not sell (chests keep everything), does not deliver chests and the Tailor does not trade; placing, listing, prices and screens keep working.

**Technical log:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumMercador/YYYY-MM-DD.jsonl`; the plugin's own sales log (`dados/vendas/`) continues.

**Not recorded:** what the owner takes out or puts in after opening (Hytale 0.8.3 fires no container-change events — who opened it and what was inside at that moment is recorded); every refused hit on the chest; buying and selling inside BetterShopAuction (that belongs to the shop).

## FAQ

**Does the chest pay more than the shop?** Never. It is the shop sell price minus the fee; VIPs get a lower fee and a higher cap, not a multiplier.

**I hit the daily cap. Did I lose my items?** No. What is left stays in the chest and sells again the next day.

**Why didn't an item sell?** Items with no shop price or with their own data (enchanted, renamed, forge level) are never sold.

**Does the chest sell while the owner is offline?** Yes, as long as the chunk it is in is loaded.

**Can another player steal from my chest?** Only the owner and staff can open, hit and break it. Note: if the ground below is broken, the game drops the chest like any other — protect it with a claim.

**Does restarting the server change the Tailor's showcase?** No. The draw is fixed per week (seed + week); it only changes on Monday 00:00.

**How do I put the Tailor on an NPC?** Use any NPC mod that runs a command as the player on click (e.g. HyCitizens) with `/alfaiate`.

## Version history
- **1.3.4** (23/12/2026) — truly OPTIONAL database, centralized in ImperiumCore 1.4.3 (requires Core 1.4.3+): `banco.ligado` key (factory default `false`; an old config migrates by itself keeping what it used) and nothing from the original server in texts/defaults.

- **1.3.2** (2026-12-23) — config editable in the ImperiumCore 1.4+ admin panel (Realm Menu › Staff › Settings); permissions in the catalog and LuckPerms.
- **1.3.1** (2026-12-23) — independent Tailor review: damaged items do not pay trades, ids with full UUID, catalog reloaded midway refuses the trade, weekly count never lost.
- **1.3.0** (2026-12-23) — Royal Tailor (weekly mob outfit showcase, scraps, clothing shop).
- **1.2.1** (2026-12-23) — adversarial review: 3-state payment (uncertain locks the chest), staff requests never duplicated.
- **1.2.0** (2026-12-23) — central audit, single-use operation per sale and delivery, safe mode, technical log.
- **1.1.0** (2026-12-23) — screens, Realm Menu and admin panel.
- **1.0.1** (2026-12-22) — security review.
- **1.0.0** — first version.

## License

All rights reserved. Free to use on any server (including monetized servers); reselling, re-uploading or redistributing the plugin, modified or not, is not allowed. See LICENSE in LICENCA.md.
