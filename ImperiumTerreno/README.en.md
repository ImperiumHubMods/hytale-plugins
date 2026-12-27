![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumTerreno-1.5.1)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumterreno)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumTerreno — advanced options for clan claims

> Version 1.5.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Gives the owner of a clan (from **ImperiumClas** or **SimpleClaims**) advanced options that apply to the clan's whole claim, all in one screen (`/terreno`):
flight inside the claim, entry and exit messages and title, an alert when an outsider walks in, a claim closed to visitors, a block
list and kicking, no natural mob spawning, mobs that deal no damage, no fall damage, health and stamina slowly coming back, and **its
own time and weather** only for whoever is inside (the world stays the same for everyone else).

It also creates **subdivisions** with separate access (private, or with access only there) and lets owners **sell or rent access** to
the claim or a subdivision for money and for a number of days, with a fee kept by the server. Access expires on its own.

Each option requires a permission, so the server owner decides what each rank or VIP unlocks. Only the clan owner (or staff) changes
the options.

## Features
- Flight in your own claim (owner, or clan and allies), with fall protection when leaving; does not touch staff `/fly` or creative mode.
- Entry/exit messages (`%nome%`, `%dono%`, `%cla%`), on-screen title and owner alert.
- Closed claim, player block list and immediate kick (clan members and staff cannot be blocked).
- No naturally spawning mobs (spawners, eggs and events still work), no mob damage, no fall damage, health and stamina regeneration.
- Per-player time and weather, using the game's own "override" packets.
- Builder pack (VIP): clan flies, no fall damage, noon and sun.
- Box subdivisions (point 1 and point 2), private or with an access list.
- Selling/renting `visita` (visit), `baus` (chests) or `construir` (build) access, with fee, daily cap per clan, offer "locked" for
  2 minutes while buying and refund if anything fails. Never charges or pays twice (ImperiumCore single-use operation).
- Compatible with server-granted flight as recognised by HyAntiCheat.
- Own screen showing each option's requirement; editable, translatable texts.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
`/terreno` opens a tabbed screen:
- **Options** — toggle each option showing its requirement (permission), time and weather.
- **Messages** — entry, exit and title, with Save.
- **Visitors** — blocked players with Unblock; block and kick by nick.
- **Subdivisions** — mark the corners where you stand, create, private/open, delete, give/remove access.
- **Sale** — put on sale, stop, revoke access.
- **Here** — the claim you are standing in and buying access (without a clan, the screen opens on this tab).
- **Admin** — with `imperiumterreno.admin` (same panel as `/terrenoadm`).

Path in the **Realm Menu** (with ImperiumEssentials): **Land and homes › Clan land** (players) and **Staff › Land (admin)**.
Selling, buying, blocking, kicking, deleting and revoking ask for confirmation on the screen itself.

Screens follow the standard Imperium screen layout: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu**
(ImperiumEssentials only) and **Close**. Each screen uses the viewer's game language (pt-BR or en-US; anything else = the server
default). Permissions are the same as the chat commands — a screen never grants more.

## Commands
### Players (free; every action checks on the server that you own the clan and have that option's permission)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /terreno | `/terreno` | Opens your clan's claim screen | free | Screen |
| opcoes | `/terreno opcoes` | Opens the options screen | free | Screen |
| info | `/terreno info` | Shows the options enabled in the claim you are in | free | Chat |
| opcao | `/terreno opcao <id>` | Toggles an option (`voo`, `voomembros`, `avisar`, `visitantes`, `criaturas`, `semdanomonstro`, `semqueda`, `regeneracao`, `vigor`, `construtor`) | `imperiumterreno.opcao.<id>` | Chat |
| entrada / saida / titulo | `/terreno entrada <text\|limpar>` (same for `saida`, `titulo`) | Entry message, exit message or title | `imperiumterreno.opcao.mensagens` / `.titulo` | Chat |
| hora / clima | `/terreno hora <name\|normal>` · `/terreno clima <name\|normal>` | Fixed time or weather for whoever is inside | `imperiumterreno.opcao.horaclima` | Chat |
| bloquear / desbloquear | `/terreno bloquear <nick>` · `/terreno desbloquear <nick>` | Block list | block: `imperiumterreno.opcao.visitantes`; unblock: be the owner | Chat |
| expulsar | `/terreno expulsar <nick>` | Removes the player from the claim now | `imperiumterreno.opcao.visitantes` | Chat |
| sub ponto1 / ponto2 | `/terreno sub ponto1` · `/terreno sub ponto2` | Marks the subdivision corners where you stand | free | Chat |
| sub criar / apagar | `/terreno sub criar <name>` · `/terreno sub apagar <name>` | Creates or deletes the subdivision | create: `imperiumterreno.opcao.subdivisoes`; delete: be the owner | Chat |
| sub privada | `/terreno sub privada <name>` | Toggles a private subdivision (not even the clan can touch it) | be the owner | Chat |
| sub dar / tirar | `/terreno sub dar <name> <nick>` · `/terreno sub tirar <name> <nick>` | Access to that subdivision only | be the owner | Chat |
| sub lista | `/terreno sub lista` | Lists subdivisions | free | Chat |
| vender | `/terreno vender <visita\|baus\|construir> <price> <days> [--sub=name]` | Puts access up for sale/rent | `imperiumterreno.opcao.vender` | Chat |
| pararvenda | `/terreno pararvenda` | Removes the offer | be the owner | Chat |
| comprar | `/terreno comprar` | Shows (and locks for 2 min) the offer of the claim you are in | free | Chat |
| comprar confirmar | `/terreno comprar confirmar` | Pays and receives access, if the offer is the one you saw | free | Chat |
| revogar | `/terreno revogar <nick>` | Removes a sold access | be the owner | Chat |

### Administration (`imperiumterreno.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| status | `/terrenoadm status` | Summary (economy, ImperiumVip, data, counters) | `imperiumterreno.admin` | Chat |
| recarregar | `/terrenoadm recarregar` | Reloads config and languages | `imperiumterreno.admin` | Chat |
| ver | `/terrenoadm ver <nick\|clan>` | A clan's options and sold access (by a member's nick or the clan name) | `imperiumterreno.admin` | Chat |
| teste | `/terrenoadm teste <action> <args>` | Client-less tests (only with `permitirTestes` on) | `imperiumterreno.admin` | Chat |

## Permissions
| Node | Package | Who should have it | What it grants |
|---|---|---|---|
| `imperiumterreno.opcao.voo` | jogador | Chosen ranks | Owner flight in the claim |
| `imperiumterreno.opcao.voomembros` | jogador | Chosen ranks | Clan and allies fly in the claim |
| `imperiumterreno.opcao.mensagens` | jogador | Chosen ranks | Entry/exit messages |
| `imperiumterreno.opcao.titulo` | jogador | Chosen ranks | Entry title |
| `imperiumterreno.opcao.avisar` | jogador | Chosen ranks | Owner alert when an outsider enters |
| `imperiumterreno.opcao.visitantes` | jogador | Chosen ranks | Closed claim, block and kick |
| `imperiumterreno.opcao.criaturas` | jogador | Chosen ranks | No mob spawning |
| `imperiumterreno.opcao.semdanomonstro` | jogador | Chosen ranks | Mobs deal no damage |
| `imperiumterreno.opcao.semqueda` | jogador | Chosen ranks | No fall damage |
| `imperiumterreno.opcao.regeneracao` | jogador | Chosen ranks | Health slowly comes back |
| `imperiumterreno.opcao.vigor` | jogador | Chosen ranks | Stamina slowly comes back |
| `imperiumterreno.opcao.horaclima` | jogador | Chosen ranks | Own time and weather |
| `imperiumterreno.opcao.construtor` | vip | VIP | Builder pack |
| `imperiumterreno.opcao.subdivisoes` | jogador | Chosen ranks | Create subdivisions |
| `imperiumterreno.opcao.vender` | jogador | Chosen ranks | Sell/rent access |
| `imperiumterreno.admin` | admin | Administrators | `/terrenoadm`, Admin tab and editing any clan |

Each option's node can be changed in `permissoes` (empty = free for every clan owner).

## Configuration
File: `mods/ImperiumHub_ImperiumTerreno/config.json`. Reload: `/terrenoadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language (players on another language see theirs, if available) |
| `prefixo` | `&8[&2Terreno&8] &r` | Chat message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone used to roll over the daily sales cap |
| `permissoes` | `imperiumterreno.opcao.<id>` for each option | Node required per option (empty = free for every clan owner) |
| `msChecagem` | `1000` | Entry/exit check interval, in ms (250–5000) |
| `segundosConforto` | `5` | Comfort health/stamina cycle, in seconds (1–60) |
| `vidaPorCiclo` | `3` | Health restored per cycle (0–20) |
| `vigorPorCiclo` | `10` | Stamina restored per cycle (0–50) |
| `segundosQuedaSegura` | `12` | Seconds without fall damage after flying out of the claim (0–60) |
| `maxTexto` | `120` | Maximum message length (10–200) |
| `maxBloqueados` | `30` | Blocked players per clan (0–200) |
| `maxSubdivisoes` | `12` | Subdivisions per clan (0–100) |
| `maxLadoSubdivisao` | `96` | Longest side of a subdivision, in blocks (2–512) |
| `maxPorSubdivisao` | `12` | Players with access per subdivision (1–100) |
| `horas` | `manha` 7, `meiodia` 12, `tarde` 17, `noite` 21, `meianoite` 0 | Names accepted by `/terreno hora` → time of day (0–24) |
| `climas` | `sol`, `vagalumes`, `nublado`, `neblina`, `chuva`, `tempestade`, `neve`, `aurora` | Names accepted by `/terreno clima` → game weather id |
| `venda.ligada` | `true` | Enables selling/renting access |
| `venda.taxa` | `0.10` | Share of each sale kept by the server (0–0.9) |
| `venda.precoMinimo` | `100` | Minimum offer price |
| `venda.precoMaximo` | `1000000` | Maximum offer price |
| `venda.diasMaximo` | `30` | Maximum access duration, in days (1–365) |
| `venda.maxAcessos` | `20` | Active sold accesses per clan (0–200) |
| `venda.tetoDiaCla` | `200000` | How much a clan can receive per day from sales |
| `permitirTestes` | `false` | Enables `/terrenoadm teste` (testing only; keep `false`) |

Out-of-range values are clamped to the nearest limit. Data: `dados/terrenos.json` (atomic write + `.bak`).
Texts: `idiomas/pt-BR.lang` and `idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
plugin's own config class, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit log.
Options that grant access (such as the nodes in `permissoes`) can only be changed with `imperiumcore.config.comandos`.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumterreno`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/terrenoadm recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes:
- **No database (factory default):** everything lives in files (`dados/terrenos.json`). Options, access sales, screens and audit work
  normally.
- **With a MariaDB/MySQL database:** ImperiumCore copies (mirrors) each clan's options to the `terreno_espelho` table, for a website,
  panel or backup. The **file remains the source of truth**: the game never depends on the database. Only what changed is written, on
  its own thread; if the database goes down, pending changes are re-sent automatically when it comes back.

To enable: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `"ligado": true`, `"segundos"` and a `"banco"` block (`host`,
`porta`, `base`, `usuario`, `senha`) and create the table in your database:

```sql
CREATE TABLE IF NOT EXISTS terreno_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To disable: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.5.5`.
- **A source of claims and clans:** **ImperiumClas** `>=1.6.1` (recommended) **or** **SimpleClaims**. Without either,
  there is no claim to configure and selling access is refused.

**Integrates with (optional — works without them)**
- **ImperiumEssentials** (1.4.2+) — shows up in the **Realm Menu** (Land and homes category; the admin panel under Staff) and screens
  get **Back to menu**; it is also the economy with double-payment protection, and staff `/fly` from it is respected.
- **VaultUnlocked** — economy for selling/renting access (without an economy, sales are paused; everything else works).
- **EssentialsPlus** — staff `/fly` from it is respected.
- **LuckPerms** — per-rank permissions and node autocomplete.
- **ImperiumVip** — checks that the owner's VIP is active for the builder pack.
- **HyAntiCheat** — the plugin's flight is the game's official flight, recognised with no setup.

**Recommended**
- **ImperiumArmazem** (clan storage in the same claim) and **ImperiumEspaco**.

## Do not use with

No known conflict with third-party mods as of this version. Found one? Open an issue on GitHub.

## Installation
1. Stop the server.
2. Put `ImperiumCore`, `ImperiumClas` (or `SimpleClaims`) and `ImperiumTerreno` in `mods/`. To sell access, also install VaultUnlocked and an
   economy (ImperiumEssentials works).
3. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumTerreno/`.
4. Give the `imperiumterreno.opcao.*` permissions to the ranks that should have each option and `imperiumterreno.admin` to admins.
5. Adjust options from the Settings screen (Core 1.4+) or in `config.json` + `/terrenoadm recarregar`.

## How to translate
Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` is complete. To change a text, edit the copy the plugin
creates in `mods/ImperiumHub_ImperiumTerreno/idiomas/` and run `/terrenoadm recarregar`. Each player sees screens and replies in their
own game language (pt → pt-BR, en → en-US; anything else → the server default); so do staff `status`, `recarregar` and
`/terrenoadm ver`. Missing keys fall back to the default. For a new language
(e.g. `es-ES.lang`), copy `en-US.lang`, translate it and put it in the same folder.

## Audit and logs
The plugin writes to the **ImperiumCore central audit log** (append-only journal with a hash chain; browse it with `/auditoria`, Realm
Menu › Staff). Every effect records who did it, the clan, the position when relevant, before/after and the reason for each refusal:
- **Options and texts:** `terreno.opcao`, `terreno.texto`, `terreno.horaclima`.
- **Visitors:** `terreno.bloquear` / `terreno.desbloquear`, `terreno.expulsar` (origin and destination), `teleporte.terreno.barrado`.
- **Subdivisions:** `terreno.sub.ponto`, `terreno.sub.criar` / `terreno.sub.apagar` (with the area), `terreno.sub.privada`,
  `terreno.sub.dar` / `terreno.sub.tirar`, `terreno.regra.negado`.
- **Sale/rent:** `terreno.venda.ofertar` / `terreno.venda.parar`, `terreno.acesso.comprar` (price, fee and balances before/after),
  `dinheiro.terreno.venda`, `dinheiro.terreno.estorno`, `terreno.acesso.revogar`, `terreno.acesso.encerrar`.
- **Flight and staff:** `terreno.voo.ligar` / `terreno.voo.desligar`, `admin.*`; configuration changes through the Core panel.

**No double charge or payment:** every purchase is a Core single-use operation (fixed id), on a single queue; the buyer pays, the access
and its proof are saved together in the file, and the owner is paid through a credit with a unique reference (never twice). If something
fails midway, the operation is left **pending for staff** in `/auditoria` › Operations — never retried or undone on its own. After a
crash, startup checks pending items before accepting new purchases.

**Safe mode:** if the audit journal stops writing, purchases and payouts wait (with a warning); options, subdivisions and screens keep
working. **Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumTerreno/YYYY-MM-DD.jsonl`.

Not recorded by this plugin: creating/deleting the claim and inviting/kicking clan members (those belong to ImperiumClas or SimpleClaims); applied
time/weather, comfort health/stamina, blocked mobs and cancelled damage only show in the `/terrenoadm status` counters.

## FAQ
- **I can't change an option.** Only the clan owner can, and they need that option's permission.
- **I flew out of the claim and didn't die.** Flight turns off when you leave and falls are protected for `segundosQuedaSegura` (12 s).
- **Mobs still show up.** The option only removes naturally spawning mobs; spawners, eggs and events still work.
- **Did the owner change the price while I was buying?** The purchase is only paid if the offer matches the one you saw in `/terreno comprar`.
- **The access I bought is gone.** It expired (days) or the owner revoked it.
- **Sales don't show up.** There is no economy (VaultUnlocked + economy) or `venda.ligada` is `false`.
- **Amounts show as "R$".** In this version the currency symbol is fixed; amounts follow your server's economy.
- **I'm uninstalling.** Sold access remains as allies in the claim source (ImperiumClas or SimpleClaims) until it expires or is revoked; revoke it first.

## Version history
- **1.5.1** (2026-12-27) — with the ImperiumClas core turned off, sold access is no longer erased without being revoked (the source answers "unknown"). Requires ImperiumClas 1.6.1+ as the source.
- **1.5.0** (2026-12-27) — sold access survives the SimpleClaims import (`sc-<id>`) and is cleared only when the source confirms; charges through ImperiumCore safe economy (whole price, shown = charged); permissions registered at boot and Package column. Requires ImperiumCore 1.5.5+.
- **1.4.0** (2026-12-27) — becomes a module of the ImperiumClas system: SimpleClaims is no longer required (with ImperiumClas 1.4.0 land, clans and sold access come from its own core; with SimpleClaims installed nothing changes).
- **1.3.0** (26/12/2026) — access sale price always whole; the amount shown is the amount charged.
- **1.2.4** (23/12/2026) — server currency through ImperiumCore 1.4.4+ (previously a fixed "R$", also in the access sale price); requirement texts without the origin server's classes.
- **1.2.3** (2026-12-23) — release build (no behaviour change).
- **1.2.2** — staff `status`, `recarregar` and `/terrenoadm ver` in the language of whoever asks (pt-BR/en-US).
- **1.2.1** — options editable in the ImperiumCore 1.4+ settings panel.
- **1.2.0** — ImperiumCore central audit, single-use access purchase (no double charge/payment), safe mode, per-player language and
  technical log.
- **1.1.0** — tabbed screens in the standard layout, admin panel on screen, Realm Menu entry, pt-BR and en-US texts.
- **1.0.x** — security fixes and optional database mirror (MariaDB/MySQL).
- **1.0.0** — first version: claim options, subdivisions and access sale/rent.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.en.md) | Virtual clan storage on claimed land. |
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.en.md) | Clan wars. |
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.en.md) | Safe random teleport by level. |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.en.md) | Grave that keeps your items on death. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.en.md) | Timed VIP ranks (LuckPerms). |
