![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumMercador-1.3.5)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiummercador)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumMercador — the chest that sells by itself, and the Tailor of mob outfits

> Version 1.3.5 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
The **Merchant Chest** is a chest with its own look that **sells its contents by itself** at the sell price of the server shop
(BetterShopAuction) and deposits the money **into the owner's account** through VaultUnlocked, even while they are offline.

There are two types: the **Merchant Chest** (event or shop prize; 10% fee, 20,000 cap per day, 18 slots) and the **Royal Merchant
Chest** (for VIPs; 3% fee, 50,000 cap per day, 27 slots). Without VIP, the Royal chest **pauses and keeps** the items and starts selling
again on its own when VIP comes back.

The chest is built not to become a money "faucet": it never pays more than the shop, charges a fee, and has a per-owner cap and a
server-wide cap. Items leave the chest and the money comes in within the same operation; if the economy refuses, the items go back to the
same slots. Special items (enchanted, named, with a forge level) and items without a price are never sold — they stay in the chest.

Only the owner (and staff) can open, hit and break the chest; explosions don't break it. Breaking it as the owner gives the chest back
with everything inside.

The plugin also includes the **Royal Tailor**: a weekly showcase of **mob outfits** (Trork, Kweebec, Ancient Steel, Wool, Steel,
Diving…) traded item for item, fixed scraps trades always available and a shortcut to your shop's clothing category.

## Features
- Two blocks with their own model and texture (regular and Royal), bundled in the jar.
- Automatic selling at the shop's sell price (`sellPrice`), plus optional extra prices in the config.
- Fee, per-owner daily cap, chest limit per player and server-wide daily cap — all configurable.
- Each sale is a single-use operation: never paid twice for the same items; an uncertain economy answer locks the chest until staff
  decide.
- Only sells when the world chunk is already loaded (never loads chunks needlessly); light 10 s cycle, registered chests only.
- Automatic delivery of one Royal chest to whoever has the VIP permission (once).
- Chat summary every 15 min (only when something sold) and a daily sales log.
- **Royal Tailor:** 22 trades in the pool, 6 drawn per week (the same for the whole server, changing every Monday 00:00), a per-player
  limit per trade per week, 3 fixed scraps trades and a clothing shop button. Each trade is a single-use operation; enchanted, named,
  forged, worn-out or equipped items are never accepted as payment.
- Every option in `config.json` editable in game with ImperiumCore 1.4+.

## Screens
- `/mercador` — **Merchant**: **My chests** tab (type, location, sold today/cap, total, Pause/Resume) and **Prices** (with each type's
  fee).
- `/mercadoradm` — **Merchant (admin)**: status, reload, everyone's chests with a nick filter and Remove, give chests and change a
  player's limit (with confirmation).
- `/alfaiate` — **Royal Tailor**: **Weekly showcase**, **Scraps**, **Clothing shop** tabs and, with `imperiummercador.admin`, **Admin**
  (status, preview of the next weeks, reload).
- Chat only: `/mercadoradm simular` and `teste`, `/alfaiateadm teste`.

Path in the **Realm Menu** (with ImperiumEssentials): **Money and trade › Merchant**, **Character and progression › Royal Tailor** and
**Staff › Merchant (admin)**.

Screens follow the standard Imperium screen layout: path at the top, tabs, **Back**, **Home**, **Back to menu** (only with
ImperiumEssentials) and **Close**; dangerous actions ask **Confirm/Cancel**. A screen calls the same service as the command — never
allowing more than it — and uses the viewer's game language.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /mercador | `/mercador` | Opens your chests screen (in the console, shows the summary) | free | Screen |
| lista | `/mercador lista` | Lists your chests | free | Chat |
| precos | `/mercador precos` | Price table (the 40 most expensive) with each type's fee | free | Chat |
| /alfaiate | `/alfaiate` | Opens the Tailor screen | free | Screen |
| trocar | `/alfaiate trocar <id>` | Makes a showcase or scraps trade | free | Chat |
| loja | `/alfaiate loja` | Opens the shop's clothing category (`comandoLoja`) | free | Shop |
| lista | `/alfaiate lista` | Lists this week's trades | free | Chat |

### Administration (`imperiummercador.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /mercadoradm | `/mercadoradm` | Opens the admin panel | `imperiummercador.admin` | Screen |
| status | `/mercadoradm status` | Summary (shop, economy, database, VIP) | `imperiummercador.admin` | Chat |
| recarregar | `/mercadoradm recarregar` | Reloads config, languages and prices | `imperiummercador.admin` | Chat |
| lista | `/mercadoradm lista [nick]` | Lists chests (everyone's or one player's) | `imperiummercador.admin` | Chat |
| dar | `/mercadoradm dar <nick> <premio\|real> [qty]` | Gives chests to a player | `imperiummercador.admin` | Chat |
| limite | `/mercadoradm limite <nick> <type> <total>` | Changes how many chests of that type the player may own | `imperiummercador.admin` | Chat |
| remover | `/mercadoradm remover <id>` | Removes a chest from the registry | `imperiummercador.admin` | Chat |
| simular | `/mercadoradm simular <nick> <id>` | Checks whether a non-owner could open/hit/break the chest | `imperiummercador.admin` | Chat |
| teste | `/mercadoradm teste <x> <y> <z> <type> <item> <qty>` | Test chest at coordinates (only with `permitirTestes`) | `imperiummercador.admin` | Chat |
| /alfaiateadm | `/alfaiateadm status\|recarregar\|previa` | Tailor status, reload files, preview of upcoming weeks | `imperiummercador.admin` | Chat |
| teste | `/alfaiateadm teste <id> [times] [extra]` | Test trade (only with `permitirTestes` in `alfaiate.json`) | `imperiummercador.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiummercador.admin` | Administration | `/mercadoradm`, `/alfaiateadm` and all subcommands; open/break other players' chests |
| `imperiummercador.vip` | VIP | Royal chest works and is delivered automatically (node configurable in `real.permissao`) |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus /vanish) in lists and nick suggestions (node shared by all Imperium plugins) |

## Configuration
File: `mods/ImperiumHub_ImperiumMercador/config.json`. Reload: `/mercadoradm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&2Mercador&8] &r` | Chat message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for the daily cap reset (set yours) |
| `arquivoLoja` | `GilloDaby_BetterShopAuction/Shop/shop.json` | Shop file (relative to `mods/`) the sell price comes from |
| `precosExtras` | `{}` | Per-unit prices (item id → value) that override the shop |
| `premio.item` / `real.item` | ids of the bundled chests | Item/block of each chest (bundled in the jar; don't change) |
| `premio.taxa` | `0.10` | Regular chest fee (0–0.9) |
| `premio.tetoDia` | `20000` | Cap per owner per day |
| `premio.limite` | `1` | Chests per player (0–50; more via `/mercadoradm limite`) |
| `premio.permissao` | empty | Permission the owner needs (empty = always works) |
| `real.taxa` | `0.03` | Royal chest fee (0–0.9) |
| `real.tetoDia` | `50000` | Cap per owner per day |
| `real.limite` | `1` | Chests per player (0–50) |
| `real.permissao` | `imperiummercador.vip` | Without it the chest pauses and keeps items |
| `segundosVenda` | `10` | Interval between sales (5–300) |
| `minutosResumo` | `15` | Chat summary interval (1–240) |
| `tetoServidorDia` | `1000000` | Server-wide daily cap (0 = no cap) |
| `entregarVip` | `true` | Gives 1 Royal chest to whoever has the VIP permission |
| `diasDeLog` | `14` | Days the sales log is kept (1–90) |
| `espelho.ligado` | `true` | Copy of the day's sales to the database (only acts with the database on) |
| `espelho.segundos` | `60` | Copy interval (15–600) |
| `banco.ligado` | `false` | Turns on the optional database (see below) |
| `banco.host`, `porta`, `base`, `usuario`, `senha` | empty, `3306` | The plugin's own MariaDB/MySQL connection |
| `usarBancoDaPonte` | `true` | Internal use; changes nothing on a regular install |
| `permitirTestes` | `false` | Enables `/mercadoradm teste` (leave `false`) |

Data: `dados/mercador.json` (chests and owners), `dados/vendas/YYYY-MM-DD.log` (sales log) and `alfaiate-dados.json` (weekly trades).
Texts: `idiomas/pt-BR` and `idiomas/en-US`.

**Important for the economy:** outfits handed out by Tailor trades should have no **sell** price in your shop — otherwise players trade
cheap materials for outfits and sell them. Keep their `sellPrice` at 0 in BetterShopAuction.

### Royal Tailor — `alfaiate.json`
A separate file in the same folder, created from the default on first start; edit it and use `/alfaiateadm recarregar` (it is not in
the settings panel).

| Option | Default | What it does |
|---|---|---|
| `ligado` | `true` | Turns the Tailor on |
| `comandoLoja` | empty (no button) | Command run as the player by the "Clothing shop" button — **point it to YOUR shop's clothing category** (empty = no button) |
| `fuso` | `America/Sao_Paulo` | Time zone for the weekly reset (Monday 00:00) |
| `vitrinePorSemana` | `6` | How many pool trades show each week (0–12) |
| `semente` | `padrao` | Seed of the weekly draw — **change it to any text of yours** for a different showcase |
| `limitePadraoSemana` | `2` | Times per player per trade per week (0–64) |
| `permitirTestes` | `false` | Enables `/alfaiateadm teste` |
| `fixas[]` / `vitrine[]` | 3 scraps / 22 trades | Each trade: `id` (a-z, 0-9 and -), `tema`, `peso` (draw weight), `limiteSemana` (-1 = use the default; 0 = no limit), `saida` {item, qtd}, `entrada[]` |

Trades with an invalid id, item or input are discarded with a log warning on load.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game on the **Realm Menu › Staff › Settings** screen
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
config class itself, the previous file becomes `.bak`, the plugin reloads immediately and every change is audited. The database
connection (which has a password) is not shown on screen: it stays in the file only. `alfaiate.json` is still edited in the file.

This plugin's permissions appear in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiummercador`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/mercadoradm recarregar` — everything works the same.

## Database (optional)
The plugin runs in two modes, chosen with `banco.ligado` in `config.json`:
- **No database — `"ligado": false` (factory default):** everything lives in the plugin folder files: chests, sales, caps, Tailor,
  screens, single-use operations and audit (ImperiumCore local journal). Nothing tries to connect. Nothing in the game is left out.
- **With MariaDB/MySQL — `"ligado": true`:** besides the files, the plugin copies to the `mercador_dia` table how much each owner sold
  that day (per chest type), how many items and how many chests they own — for a website or panel. No coordinates. The **file stays the
  source of truth**: database down = the game goes on and the pending data is resent on the next cycle. Rows older than 60 days are
  deleted automatically.

To turn it on: fill in the `banco` block (`host`, `porta`, `base`, `usuario`, `senha`) with `"ligado": true` and create the table in
your database — the plugin **does not create the table by itself** (without it, it warns in the log and the chests keep working):

```sql
CREATE TABLE IF NOT EXISTS mercador_dia (
  uuid CHAR(36) NOT NULL, dia DATE NOT NULL, nick VARCHAR(16) NOT NULL,
  vendido_premio DECIMAL(15,2) NOT NULL DEFAULT 0, vendido_real DECIMAL(15,2) NOT NULL DEFAULT 0,
  itens INT UNSIGNED NOT NULL DEFAULT 0, baus TINYINT UNSIGNED NOT NULL DEFAULT 0, atualizado_em DATETIME NOT NULL,
  PRIMARY KEY (uuid, dia), KEY ix_dia (dia)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

The database user needs `SELECT, INSERT, UPDATE, DELETE` on that table. To turn it off: `"ligado": false` (or `espelho.ligado` `false`).
`/mercadoradm status` shows whether the database and the table are fine.

**Upgrading from an earlier version:** without the `banco.ligado` key in the file, the plugin decides once at startup — on if there was
already a connection, off otherwise — and writes the value to `config.json`. Nothing changes for those who already used a database.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.
- **VaultUnlocked** with an economy plugin — required in practice to pay for sales (without it the chest doesn't sell).

**Integrates with (optional — works without)**
- **BetterShopAuction** — sell price table and the Tailor's clothing shop (without it only `precosExtras` apply and the shop button does
  nothing).
- **ImperiumEssentials** (1.4.2+) — shows in the **Realm Menu** (Merchant under Money and trade, Tailor under Character and progression,
  admin under Staff) and screens get **Back to menu**.
- **ImperiumVip** — confirms the owner's VIP even while offline (Royal chest).
- **LuckPerms** — VIP and admin permissions, and node autocomplete.
- **EssentialsPlus** — invisible players hidden from lists.

**Recommended**
- **ImperiumBanco** · **ImperiumArmazem** · **ImperiumTerreno** or **SimpleClaims** (protect the ground under the chest) · an NPC mod
  (e.g. HyCitizens) that runs `/alfaiate` as the player on click.

## Do not use with

No known conflicts with third-party mods as of this version. Found one? Open an issue on GitHub.

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.4.3+), VaultUnlocked (with an economy plugin), BetterShopAuction and `ImperiumMercador-1.3.4.jar` in `mods/`.
3. Start the server; `config.json` and `alfaiate.json` are created in `mods/ImperiumHub_ImperiumMercador/`.
4. Check `arquivoLoja`, fees, caps and `fusoHorario` in `config.json`, and `comandoLoja`, `semente` and `fuso` in `alfaiate.json`.
5. Give `imperiummercador.admin` to administration and `imperiummercador.vip` to the VIP group.
6. Run `/mercadoradm recarregar`; hand out chests with `/mercadoradm dar <nick> premio`.

Undo: remove the jar. The chests become regular chests and the registry stays in `dados/`.

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` ships complete. On first start the plugin copies both to `mods/ImperiumHub_ImperiumMercador/idiomas/`; edit the copy and use
`/mercadoradm recarregar`. A missing key falls back to the original file. Screens, replies and sale notices follow the recipient's game
language (pt → pt-BR, en → en-US). Other languages without recompiling (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumMercador` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` →
`/imperiumcore idioma conferir ImperiumMercador <code>` → restart.

## Audit and logs
The Merchant writes to the **ImperiumCore central audit** (append-only journal with a hash chain; browse with `/auditoria`, Realm Menu ›
Staff):
- `dinheiro.mercador.vender` (owner, chest, world and x y z, items, value, fee, wallet before/after, what was left, refusal reason) and
  `dinheiro.mercador.teto` (the owner or the server hit the daily cap).
- `bau.mercador.colocar` / `quebrar` / `abrir` / `remover` / `alternar` / `protegido` / `liberado` — with position and a content summary,
  plus refused attempts by non-owners.
- `item.mercador.vip` / `dar` / `teste` — chest deliveries (each item carries an invisible origin mark).
- `item.mercador.alfaiate.troca` (what went in, what came out, status, week), `comando.mercador.alfaiate.loja`.
- Staff: `admin.mercador.limite` / `simular` / `precos`, `admin.alfaiate.previa` / `teste`, reload and panel opening.

**Nothing paid or delivered twice:** every sale, delivery and trade is an ImperiumCore **single-use operation**, recorded before items
are touched. If something becomes uncertain (payment error, crash midway), it stays **pending for staff** under `/auditoria` ›
Operations and the chest is **locked** until a decision — never repeated or undone on its own. A double click or two admins asking for
the same delivery = a single delivery.

**Safe mode:** if the audit journal stops writing, the Merchant doesn't sell (chests keep everything), doesn't deliver chests and the
Tailor doesn't trade; placing, listing, prices and screens keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumMercador/YYYY-MM-DD.jsonl`; the plugin's own sales
log (`dados/vendas/`) is kept.

**Honest limits:** Hytale 0.8.3 doesn't report container changes, so what the owner takes or puts after opening is not recorded (who
opened it and what was inside at that moment is). Each refused hit on the chest and buying/selling inside BetterShopAuction don't go
through the plugin either. Like any chest, if the ground under it is broken the game drops the chest and its contents; a mod that pulls
items from nearby chests would pull from this one too.

## FAQ
- **Does the chest pay more than the shop?** Never. It's the shop sell price minus the fee; VIP gets a lower fee and a higher cap, not a
  multiplier.
- **I hit the daily cap. Did I lose items?** No. What's left stays in the chest and sells again the next day.
- **Why didn't an item sell?** Items without a shop price or with their own data (enchanted, named, with a forge level) are never sold.
- **Does the chest sell while the owner is offline?** Yes, as long as the world chunk it is in is loaded.
- **Can another player steal from my chest?** Only the owner and staff can open, hit and break it. Protect the ground under it with a
  claim.
- **The chest says it's locked.** A sale became uncertain (crash or economy error); staff decide under `/auditoria` › Operations and the
  chest comes back on its own.
- **Does restarting the server change the Tailor's showcase?** No. The draw is fixed per week (seed + week); it only changes on Monday
  00:00.
- **How do I put the Tailor on an NPC?** Use an NPC mod that runs a command as the player on click (e.g. HyCitizens) with `/alfaiate`.
- **My outfit wasn't accepted in a trade.** Enchanted, named, forged, worn-out or equipped pieces don't count as payment.

## Version history
- **1.3.5** (2026-12-23) — amounts in the server currency (symbol from ImperiumCore 1.4.4+; with an older Core, "$"); `/mercadoradm status`, `recarregar` and `simular` in the language of whoever asks (pt-BR and en-US); Tailor hint without paths from the original server; factory Tailor with an empty `comandoLoja` (no button) and `semente` = `padrao`.
- **1.3.4** (2026-12-23) — truly optional database: `banco.ligado` key (factory default `false`; old configs migrate on their own,
  keeping what they used); requires ImperiumCore 1.4.3+; texts and defaults without the origin server's name.
- **1.3.2** — options editable in the ImperiumCore 1.4+ settings panel; permissions in the catalog and LuckPerms.
- **1.3.1** — Tailor review: trade outfits without a sell price, worn-out pieces don't pay trades, a catalog reloaded midway refuses the
  trade, weekly count never lost.
- **1.3.0** — Royal Tailor (weekly showcase of mob outfits, scraps, clothing shop).
- **1.2.1** — security review: 3-state payment (uncertain locks the chest), staff requests without duplication.
- **1.2.0** — central audit, single-use operation per sale and delivery, safe mode, technical log and per-player language.
- **1.1.0** — screens, Realm Menu and admin panel.
- **1.0.1** — security review.
- **1.0.0** — first version.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.en.md) | Virtual clan storage on claimed land. |
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.en.md) | Player bank with statement and daily interest. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.en.md) | Essential commands: economy, homes, warps, kits, punishments. |
| <img src="../ImperiumForja/icone.png" alt="" width="32"> | [ImperiumForja](../ImperiumForja/README.en.md) | Tools and weapons that level up with use. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.en.md) | Lucky blocks. |
