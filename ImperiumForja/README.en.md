![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumForja-1.2.3)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumforja)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumForja — tools and weapons that level up with use (Mastery)

> Version 1.2.3 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does

In the Realm Forge, every **tool or weapon with durability gains Mastery with use**. Breaking blocks (ores are worth more), landing hits and defeating creatures (elites and bosses are worth more) gives XP to the item.

Each level grants **bonuses**: tools break faster, weapons deal more damage, and both get a chance to **not consume durability**. At **milestones**, the item **rises in rarity** (the inventory frame changes), gains a **title** in its name ("Aprendiz", "Mestre", "Relíquia Lendária"…) and the owner receives a **reward** (with a daily cap).

The level is **stored in the item itself**: swapping hands, putting it in a chest, dropping it or giving it to another player carries the Mastery along. Blocks placed by players give no XP, and there is an XP-per-minute cap against macros and farms.

## Features

- XP per broken block (regex table), per weapon hit and per defeated creature (table by creature role).
- Configurable XP curve up to level 50 (~56k XP), max level adjustable up to 200.
- Per-level bonuses: breaking speed, damage and chance to save durability (capped).
- Titles and rarities per level (rarity only goes up; an item born rare is never downgraded).
- Milestone rewards (money and keys) with per-player and per-server daily caps; optional announcement.
- Reward paid **only once** per player, item type and milestone — even after a server crash.
- Level in the item name (items with a custom name from another mod keep theirs).
- Forge lines in the item tooltip with DynamicTooltipsLib.
- Works alongside SimpleEnchantments (bonuses stack; separate data in the item).
- Anti-macro: player-placed blocks don't count; XP-per-minute cap; worlds without XP.
- Excluded by default: ammo, bombs and throwables.
- Player and staff screens in pt-BR and en-US (each player sees them in their own game language).

## Screens

- **Realm Forge** — `/forja` (or `/maestria`); in the Realm Menu: **Character and progression › Realm Forge**. Shows the Mastery of the item in hand (level, XP, bonuses, next milestone) and a **Read the item in hand** button to check another one.
- **Forge (admin)** — `/forjaadm`; in the Realm Menu: **Staff › Forge (admin)** (permission `imperiumforja.admin`). Daily status, reload and, on the item an online player is holding (picked from a list), set the level or add XP — with confirmation.

The screens follow the standard Imperium screen template: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu** (only with ImperiumEssentials) and **Close**. Actions on another player's item ask for **confirmation** on the screen itself, and the confirmation runs exactly what it showed. A screen never grants more than the command.

## Commands

### Players

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/forja` (`/maestria`) | `/forja` | Opens the Mastery screen for the item in hand | open | Screen |
| `/forja info` | `/forja info` | Mastery of the item in hand as text: level, XP, bonuses and next milestone | open | Chat |

### Administration

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/forjaadm` | `/forjaadm` | Opens the admin screen | `imperiumforja.admin` | Screen |
| `/forjaadm status` | `/forjaadm status` | Levels gained today, caps, curve, bonuses and economy status | `imperiumforja.admin` | Chat |
| `/forjaadm recarregar` | `/forjaadm recarregar` | Reloads `config.json` and texts | `imperiumforja.admin` | Chat |
| `/forjaadm nivel` | `/forjaadm nivel <nick> <level>` | Sets the level of an online player's item in hand (Tab suggests nicks) | `imperiumforja.admin` | Chat |
| `/forjaadm xp` | `/forjaadm xp <nick> <xp>` | Adds XP to an online player's item in hand (goes through milestones); to lower it, use `/forjaadm nivel` | `imperiumforja.admin` | Chat |
| `/forjaadm testepremio` | `/forjaadm testepremio <nick> <level>` | Testing only: pays the milestone reward through the real path (requires `permitirTestes: true`) | `imperiumforja.admin` | Chat |

## Permissions

| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumforja.admin` | Administrators | `/forjaadm` (screen and subcommands) and the "Forge (admin)" entry in the Realm Menu |

The player commands (`/forja`, `/forja info`) are open to everyone.

## Configuration

File: `mods/ImperiumHub_ImperiumForja/config.json` (created on first start). Reload: `/forjaadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language for the plugin texts |
| `prefixo` | `&8[&6Forja&8] &r` | Chat message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone used to roll over the daily caps — set it to your server's |
| `nivelMax` | `50` | Max level (1 to 200) |
| `curvaBase` | `40` | XP from level n to n+1 = base + linear·n + quadratic·n² |
| `curvaLinear` | `12` | Linear term of the curve |
| `curvaQuadratico` | `0.9` | Quadratic term of the curve |
| `xpBlocos` | rare ores 12, mid ores 7, other ores 4, gems/crystals 6, trunks 2, soil/rubble/plants 0.5 | Block id regex → XP (the first match wins) |
| `xpBlocoPadrao` | `1` | XP for a block without a rule |
| `xpGolpe` | `1` | XP per weapon hit that consumed durability |
| `xpAbate` | `8` | XP per defeated creature (players don't count) |
| `xpAbatePapeis` | bosses 120, elites/golems 35, small critters 1 | Creature role regex → XP |
| `xpMaxPorMinuto` | `260` | XP cap per player per minute |
| `bonus.velocidadePorNivel` | `0.012` | +1.2% breaking speed per level (tools) |
| `bonus.danoPorNivel` | `0.008` | +0.8% damage per level (weapons) |
| `bonus.pouparPorNivel` | `0.006` | Per-level chance of not consuming durability |
| `bonus.pouparMax` | `0.30` | Cap of the durability-saving chance (30%) |
| `titulos` | 1 Aprendiz · 10 Artesão · 20 Oficial · 30 Mestre · 40 Grão-Mestre · 50 Relíquia Lendária | Title per level (the highest level ≤ the item's wins) |
| `raridades` | 10 Uncommon · 20 Rare · 30 Epic · 45 Legendary | Rarity (Hytale ItemQuality) per level |
| `marcos` | 10: 1,000 · 20: 2,500 + `comum` key · 30: 5,000 + `rara` · 40: 8,000 + `rara` · 50: 15,000 + `epica` | Reward per milestone (`dinheiro`, `chaves` {crate: qty}, `anunciar`) |
| `limites.dinheiroJogadorDia` | `25000` | Reward money cap per player per day |
| `limites.dinheiroServidorDia` | `200000` | Reward money cap for the server per day |
| `limites.chavesJogadorDia` | `3` | Key cap per player per day |
| `limites.chavesServidorDia` | `30` | Key cap for the server per day |
| `excluir` | ammo, bombs, throwables | Regex of item ids that never level up |
| `nivelNoNome` | `true` | Shows the level in the item name |
| `comandoDinheiro` | `money add {uuid} {valor}` | Console command that pays money (the single-operation `op=` is appended automatically) |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Console command that gives the key (with `{nick}`, only runs with the player online) |
| `segundosPorComando` | `10` | Max time for each reward command |
| `permitirTestes` | `false` | Enables `/forjaadm testepremio` (testing only) |
| `mundosSemXp` | `minijogos.*` | Regex of world names where the Forge gives no XP — replace with your minigame world names |

**Your server's rewards:** the crate names `comum`, `rara` and `epica` are examples — replace them with your Better LootBox crate names (or another key mod, changing `comandoChave`), or leave `chaves` empty. Without a compatible economy, set `dinheiro: 0` in the milestones.

Data: the level lives in the item; `dados/limites.json` (daily caps), `dados/jogadores/<uuid>.json` (proof of paid rewards) and `forja.log` (human-readable text).

## Settings panel (ImperiumCore 1.4+)

With ImperiumCore 1.4 or newer, every `config.json` option can be edited through the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the config class range, the previous file becomes `.bak`, the plugin reloads right away and the change goes to the audit log. Structures (XP tables, titles, rarities, milestones) are shown read-only — edit them in the file. Options that run console commands (`comandoDinheiro`, `comandoChave`) can only be changed with `imperiumcore.config.comandos`.

The `imperiumforja.admin` permission shows in the `/permissoes` catalog and in LuckPerms (`/lp tree`, web editor), with autocomplete via `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/forjaadm recarregar`.

## Database (optional)

The Forge works in both modes:

- **No database (factory default):** everything lives in the item and in the plugin folder files. Every feature works — XP, bonuses, rewards, screens and audit.
- **With a MariaDB/MySQL database:** ImperiumCore copies (mirrors) the Forge data into the `forja_espelho` table — useful to show on a website or dashboard. The file remains the source of truth: the game never depends on the database. What goes: `jogador_dia` (money/keys of the day per player) and `limites` (server cap). Only what changed is written, on its own thread; database down = the pending change is kept and resent automatically when it comes back.

The mirror only turns on if `mods/ImperiumHub_ImperiumCore/espelho.json` exists with `"ligado": true` and the `banco` block (host, port, database, user and password of **your** database). Without that file, everything stays on disk (one line in the log). To turn it off, set `"ligado": false` or delete the file. The plugin does not create the table by itself; create it in your database:

```sql
CREATE TABLE IF NOT EXISTS forja_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), tested on 0.8.3 · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the settings panel).

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — with it, the plugin shows in the Realm Menu (Character and progression category; the staff one under Staff) and screens get **Back to menu**. It is also the economy that pays money rewards (`money add … op=`, which never credits twice); without it, money rewards are kept for later, never paid twice.
- **DynamicTooltipsLib** — Forge lines (level, XP, bonuses) in the item tooltip.
- **SimpleEnchantments** — enchantments and Mastery stack on the same item.
- **Better LootBox** — crate keys as milestone rewards (`lootbox givekey`).
- **EssentialsPlus** — vanished players (`/vanish`) don't show in the staff nick lists and suggestions.
- **LuckPerms** — manages the `imperiumforja.admin` permission.

**Recommended**
- **ImperiumSorte** and **ImperiumTesouros** — more reasons to mine and explore with a tool that levels up.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| LevelTools | Replaces | Does the same thing (tools that level up with use). Together, both add levels and bonuses to the same tool under different rules; in LevelTools, levelling up fully repairs the tool, which makes it practically everlasting. In our review it did not even load on Hytale 0.8.3. | Remove LevelTools. There is no migrator: its levels do not carry over to Forja. |
| Socket Reforge | Conflict | Its reforge can break the item (30% chance in the configuration we reviewed). On a server with Forja, that destroys a tool that took a long time to level up. | Set Socket Reforge not to break items on reforge, or warn players about the risk. |
| EssentialsPlus (economy) or another mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: money rewards stay stored. Nothing is ever paid twice. | Use ImperiumEssentials 1.4.2+ as the owner of `/money`, or point `comandoDinheiro` to your economy's command under another name (runs once, never repeated). |

## Installation

1. Stop the server.
2. Copy `ImperiumCore` (1.3.3+) and `ImperiumForja-1.2.2.jar` into the `mods/` folder.
3. (Optional) Install ImperiumEssentials (Realm Menu and economy), DynamicTooltipsLib and Better LootBox.
4. Start the server; `config.json` is created.
5. Adjust XP, bonuses, rewards (crate names, amounts or nothing) and `mundosSemXp`, then use `/forjaadm recarregar`.

## How to translate

Texts live in `mods/ImperiumHub_ImperiumForja/idiomas/` (`pt-BR.lang` default, `en-US.lang` complete). Each player sees screens and messages in their own game language (pt → pt-BR, en → en-US; other → the server default). For another language, create `idiomas/<code>.lang` (e.g. `es-ES.lang`) with the same keys — no recompiling; missing keys fall back to the default. With ImperiumCore, `/imperiumcore idioma exportar` generates the template file and `/imperiumcore idioma conferir` lists missing or extra keys. Then run `/forjaadm recarregar`. Level titles come from `config.json` and don't change per player.

## Audit and logs

The Forge writes to the **ImperiumCore central audit** (browse with `/auditoria` or Realm Menu › Staff):
- `forja.nivel.subir` — item that leveled up through use: item, slot, XP gained, level/XP before and after. The upgraded item replaces the original in the same slot in a single inventory operation: both never exist at once.
- `dinheiro.forja.marco` — milestone reward: amount, keys, item, level and outcome (delivered, repeated, pending, partial, kept or refused with the reason).
- `forja.uso.resumo` — usage XP summed per player every 5 minutes.
- `admin.forja.*` — staff actions (level, XP, reload, status, panel, test), with the item before/after.

**Nothing paid twice:** each reward is a single operation with a fixed id per player, item type and milestone; the proof is kept in `dados/jogadores/<uuid>.json`. If the server crashes mid-payment, the operation shows as pending for staff under `/auditoria` › Operações. With the audit journal stopped (safe mode), rewards are kept and paid later with the same id.

**Technical log:** warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumForja/YYYY-MM-DD.jsonl`, with the operation id to link the error to what the player did.

## FAQ

**If I give my pickaxe to another player, does the level go along?** Yes. The level is stored in the item. A milestone reward, however, is paid only once per player and item type.

**Does placing and breaking the same block level up the tool?** No. Player-placed blocks give no XP, and there is an XP-per-minute cap.

**Does it work with enchantments?** Yes, with SimpleEnchantments the bonuses stack.

**Why don't my arrows level up?** Ammo, bombs and throwables are left out (`excluir` list).

**Can a rare item drop in rarity?** No. The Forge only raises rarity.

**The money reward didn't arrive.** Check `/forjaadm status`: without a compatible economy (ImperiumEssentials 1.4.2+), the reward is kept and paid when it becomes available. The daily caps may also have been reached.

## Version history

- **1.2.3** (23/12/2026) — server currency through ImperiumCore 1.4.4+ (previously a fixed "R$", also in the milestone reward detail).
- **1.2.2** (12/23/2026) — license notice (`LICENSE.txt`, pt/en) inside the jar; nothing changes in game.
- **1.2.1** — options editable through the ImperiumCore 1.4+ settings panel.
- **1.2.0** — central audit (level-ups, rewards, staff actions), milestone reward as a single operation with safe resume, safe mode, ImperiumEssentials 1.4.2+ economy, per-player language and technical log.
- **1.1.0** — screens on the standard template (player and staff), Realm Menu entries, pt-BR and en-US texts, player picked from a list and nick suggestions.
- **1.0.1** — optional copy of the data into a MariaDB/MySQL database (ImperiumCore mirror).
- **1.0.0** — first version: Mastery in the item, bonuses, titles, rarities and milestone rewards.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumFrascos/icone.png" alt="" width="32"> | [ImperiumFrascos](../ImperiumFrascos/README.en.md) | Store and transfer XP between skills (MMOSkillTree). |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.en.md) | Chest that sells its contents at shop price. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.en.md) | Special owner-bound VIP items. |
