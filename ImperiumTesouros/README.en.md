![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumTesouros-1.2.5)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumtesouros)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumTesouros — extra treasures in the natural chests of structures and dungeons

> Version 1.2.5 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Adds **extra treasures** to the world's natural chests — base-game structures, dungeons (YUNG's HyDungeons, MajorDungeons, Endgame) and portals. The **first player to open** a natural chest gets a chance at a bonus: money, crate keys, items or a "treasure kit" (one armor piece, sword or pickaxe of copper, iron, thorium, cobalt or adamantite — and the ultra-rare full legendary set). The game's normal loot stays the same; the treasure **adds** to it.

Chance and rewards depend on the **region**: dungeons pay more than portals, which pay more than the map zones (zone 4 > zone 3 > zone 2 > zone 1). Higher-tier chests have a higher chance. Items go inside the chest itself.

Player chests never count, and chests generated with nobody around don't become a treasure "factory". There are daily limits per player and per server. Rare finds are announced in game.

## Features
- Detects **natural** chests the moment the game fills them (by droplist), before anyone opens them.
- One treasure per natural chest (1st opening); Endgame personal chests count once per player per cycle.
- 7 default regions (masmorras, portais, zona4, zona3, zona2, zona1, outros) by droplist and world regular expressions.
- Chance bonus per chest tier.
- Rewards `dinheiro:`, `chave:`, `item:`, `kit:`; kits with a random piece or the full set.
- Daily limits per player and per server; a hit cap swaps the reward for a regional item.
- **Never delivered twice:** each treasure is an ImperiumCore single operation, safe against double clicks and restarts midway.
- In-game announcement of rare finds and an optional event for a website feed.
- Economy simulator (`/tesourosadm testar`) and diagnostic tools.

## Screens
`/tesouros` opens the screen: how it works, chance per region and how many treasures you can still find today. With `imperiumtesouros.admin`, an **Admin** tab (`/tesourosadm`): status, reload, test a region (count only), reset a player's limit (with confirmation) and simulate (only with `permitirTestes`). `contar`, `gerarbau`, `carregar` and `anotar` stay in chat (they need world and coordinates). `/tesouros info` = text in chat.

Every screen follows the standard Imperium screen template: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu** (only with ImperiumEssentials) and **Close**. Dangerous actions ask for **confirmation** on the screen itself. Permissions are the same as the commands — the screen never grants more.

**With ImperiumEssentials:** Realm Menu (`/painel`) › **Adventure and events › Realm Treasures**; staff see **Staff › Treasures (admin)**.

## Commands
### Players (free)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /tesouros | `/tesouros` | Opens the screen: how it works, chance per region and how much you can still find today | none | Screen |
| /tesouros info | `/tesouros info` | The same as text | none | Chat |

### Administration (`imperiumtesouros.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| tesourosadm | `/tesourosadm` | Opens the screen's Admin tab | imperiumtesouros.admin | Screen |
| status | `/tesourosadm status` | Summary and diagnostic line of annotated chests | imperiumtesouros.admin | Chat |
| recarregar | `/tesourosadm recarregar` | Reloads config and languages (rechecks items) | imperiumtesouros.admin | Chat |
| testar | `/tesourosadm testar <region> [--baus=N] [--droplist=X]` | Simulates N chests (default 10000) of the region — delivers nothing | imperiumtesouros.admin | Chat |
| limpar | `/tesourosadm limpar <nick>` | Resets the player's limits for today | imperiumtesouros.admin | Chat |
| contar | `/tesourosadm contar <world>` | Counts loaded chests in a world (diagnostics) | imperiumtesouros.admin | Chat |
| simular | `/tesourosadm simular <region> <nick>` | Gives the player a treasure from the region (only with `permitirTestes`) | imperiumtesouros.admin | Chat |
| anotar | `/tesourosadm anotar <world> <x> <y> <z> <droplist>` | Annotates a chest by hand (only with `permitirTestes`) | imperiumtesouros.admin | Chat |
| gerarbau | `/tesourosadm gerarbau <world> <x> <y> <z> <table>` | Generates a test chest (only with `permitirTestes`) | imperiumtesouros.admin | Chat |
| carregar | `/tesourosadm carregar <world> <x> <z> <radius>` | Loads an area for testing (only with `permitirTestes`) | imperiumtesouros.admin | Chat |

Regions become subcommands of `testar` and `simular` from the config.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumtesouros.admin` | Administrators | All of `/tesourosadm` and the screen's Admin tab |

Opening chests and winning treasures needs no permission.

## Configuration
File: `mods/ImperiumHub_ImperiumTesouros/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&6Tesouro&8] &r` | Message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone of the day rollover (daily limits) — **set your server's time zone** |
| `limites.porJogadorDia` | `6` | Treasures per player per day (0 = no limit) |
| `limites.dinheiroJogadorDia` | `8000` | Money cap per player per day |
| `limites.dinheiroServidorDia` | `150000` | Server money cap per day |
| `limites.chavesServidorDia` | `40` | Server key cap per day |
| `regioes` | masmorras 14%, portais 10%, zona4 12%, zona3 10%, zona2 8%, zona1 6%, outros 5% | Regions in order (the 1st match wins): `nome`, `droplist[]`, `mundo[]`, `chance`, `bonusPorTier`, `tesouros[]` (`item`, `peso`, `qtd`, `anunciar`) |
| `kits` | explorador1–4, lendario, lendario_completo | Treasure kits (`nome`, `pecaAleatoria`, `itens[]`) |
| `nomesChaves` | comum, rara, epica, lendaria | Name of each crate |
| `nomesItens` | ids → names | Item names in chat |
| `comandoDinheiro` | `money add {nick} {valor}` | Console command that pays |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Console command that gives keys (Better LootBox) |
| `segundosPorComando` | `10` | Max wait for each command |
| `diasValidade` | `90` | Days an annotated chest waits for its 1st opening |
| `maxAnotados` | `300000` | Cap of annotated chests |
| `eventoNoSite` | `true` | Rare-find event for a website feed (only acts with a database) |
| `banco.ligado` | `false` | Turns the optional database on (see "Database") |
| `banco` | empty | Optional MariaDB/MySQL connection (`host`, `porta`, `base`, `usuario`, `senha`), for the event only |
| `usarBancoDaPonte` | `true` | With `banco` empty, reuses a shared connection from another ImperiumHub plugin, if any; without one, nothing changes |
| `permitirTestes` | `false` | Enables `simular`, `anotar`, `gerarbau`, `carregar` (testing only; keep `false`) |

The default money values (150 to 2500 per chest, daily caps) and the `comum/rara/epica/lendaria` keys are only a starting point — tune them to your economy and to the crates you created in Better LootBox.

Data: `dados/baus-anotados.txt`, `dados/baus-pessoais.txt`, `dados/limites.json`, `dados/operacoes.json` and `tesouros.log`. Reload: `/tesourosadm recarregar`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every option in `config.json` can be edited from the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`), checked by the plugin's own config class, with a `.bak` copy, automatic reload and an audit entry. Regions and kits (lists of objects) are read-only there; the database connection never shows; reward commands only change with `imperiumcore.config.comandos`. The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree`, web editor), with autocomplete through `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/tesourosadm recarregar`.

## Database (optional)
The plugin works in two modes, chosen in `config.json` with the `banco.ligado` key:
- **No database — `"banco": { "ligado": false }` (factory default):** everything works with the `dados/` files only: draws, rewards,
  limits, screens, in-game announcement, single-use operations and audit (ImperiumCore local journal). Nothing tries to connect.
- **With a database — `"ligado": true` and the connection filled in `banco` (`host`, `porta`, `base`, `usuario`, `senha`):** on top of
  all that, every announced rare find (with `eventoNoSite: true`) is also written to the MariaDB/MySQL database, for a website or panel
  to show. The event goes to the `ponte_evento` table (columns `tipo`, `uuid`, `nick`, `dados`, `publico`; type `TESOURO`). The plugin
  **does not create** that table (create it with the sample `evento.sql` in the download package): if it doesn't exist, a warning is logged once and rare finds stay in the in-game announcement only.
  The files remain the source of truth; database down = the game goes on and the event is retried.
- **Upgrading from an older version:** without the key in `config.json`, the plugin decides once at startup — on if there was already a
  connection, off otherwise — and writes the value to the file. Nothing changes for existing users.
- The connection lives only in the file: the Settings screen hides the whole `banco` block (it has a password).

**Limits mirror (independent of `banco.ligado`):** ImperiumCore can copy the daily limits (per player and per server) to the
`tesouros_espelho` table; annotated chests are left out on purpose. Only changes are written; database down → pending data is resent when
it comes back. To enable it, create `mods/ImperiumHub_ImperiumCore/espelho.json` with `"ligado": true`, `"segundos"` and a `"banco"` block
(`host`, `porta`, `base`, `usuario`, `senha`). Without that file, data stays on disk only. The plugin does not create the table: create it
with this schema:

```sql
CREATE TABLE IF NOT EXISTS tesouros_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To disable the mirror: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.4.3+** (optional database and Settings screen).

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — pays `dinheiro:` rewards with operation proof (`money add … op=`); with it, the plugin shows up in the Realm Menu (Adventure and events › Realm Treasures) and the screen gets **Back to menu**. Without it, `/money` doesn't run and the money treasure isn't paid (never twice).
- **Better LootBox** — `chave:` rewards (`comandoChave`).
- **YUNG's HyDungeons, MajorDungeons, Endgame&QoL** — dungeon chests fall into the `masmorras` region; Endgame "shared loot" personal chests count once per player.
- **EssentialsPlus** — coexists (load-order dependency only).

**Recommended**
- ImperiumSorte and ImperiumForja (rare item economy), Better LootBox (key crates).

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| EssentialsPlus (economy) or another mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: the money treasure is not paid (logged as not delivered). Nothing is ever paid twice. | Use ImperiumEssentials 1.4.2+ as the owner of `/money`, or point `comandoDinheiro` to your economy's command under another name (runs once, never repeated). |

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.4.3+) and `ImperiumTesouros-1.2.4.jar` in `mods/`.
3. (Optional) Install ImperiumEssentials 1.4.2+ and Better LootBox; create the `comum`, `rara`, `epica`, `lendaria` crates or rename them in the config.
4. Start the server, adjust `config.json` and check the balance with `/tesourosadm testar masmorras`.
5. `/tesourosadm recarregar`.

**Important:** it only applies to areas generated **after** installation — chests filled before no longer have a droplist. Dungeons and portals (new instances) work from day one.

## How to translate
Texts live in `.lang` files (key = text), copied to `mods/ImperiumHub_ImperiumTesouros/idiomas/`. `pt-BR` is the default and `en-US` is complete (screens, chat messages, region names and command descriptions); to change a text, edit the copy and run `/tesourosadm recarregar`. Each player sees their own game language (pt → pt-BR, en → en-US; anything else → the server default). New languages (e.g. `es-ES.lang`) go through ImperiumCore's central language scheme. Replies from `testar`, `contar` and `carregar` follow the language of whoever asks; the `status` diagnostic lines are Portuguese only.

## Audit and logs
Treasures are written to the **ImperiumCore central audit** (append-only journal with a hash chain; view with `/auditoria`, Realm Menu › Staff):
- `bau.tesouro.abrir` — each opening of an annotated natural chest: who, world and position, droplist, region, summarized contents and the result.
- `item.tesouro.premio`, `dinheiro.tesouro.premio` and `item.tesouro.chave` — each delivery, where the items went (chest, inventory or ground), which cap cut it and the outcome.
- Staff actions (`admin.*`, `bau.tesouro.anotar`, `bau.tesouro.gerar`), `bau.tesouro.podar`, `tesouro.dia.fechar` and `operacao.retomar`.

**Never delivered twice.** Each treasure is a single operation with a deterministic id tied to the chest (one per natural chest; on the Endgame personal chest, one per player per cycle). Proof is kept in `dados/operacoes.json` (atomic swap). If the server crashes midway, on restart: delivered → done; no proof → **pending for staff** in `/auditoria` › Operations (never repeated or undone automatically).

**Economy checked.** The plugin checks who owns `/money`; the credit only runs with ImperiumEssentials 1.4.2+, with an `op=` derived from the operation. A clear refusal → nothing credited and the operation is undone; an unclear answer → pending for staff. Keys and extra commands are never repeated.

**Safe mode.** If the audit journal stops writing, nothing that creates value happens: the chest's treasure stays stored (the chest still counts), simulation and `gerarbau` are refused.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumTesouros/YYYY-MM-DD.jsonl`; the plugin's `tesouros.log` is a readable journal with each operation id.

**What is not logged:** wallet balance before/after (console economy doesn't report it); automatic annotation of each chest during map generation; what the player does with the items afterwards.

## FAQ
- **I opened a chest and got no treasure.** It's a chance (5% to 14% by region), and only the first player to open the chest competes.
- **The chest I placed never gives treasure.** Player chests never count; only natural chests.
- **Nothing shows up in old areas of the map.** It only applies to areas generated after installation.
- **I got an item instead of money.** A daily cap (yours or the server's) was reached.
- **How do I check chests are being detected?** `/tesourosadm status` (Diagnostic line) and `/tesourosadm contar <world>`.

## Version history
- **1.2.5** (2026-12-23) — amounts in the server currency (symbol from ImperiumCore 1.4.4+; with an older Core, "$"); `/tesourosadm status` and `recarregar` in the language of whoever asks (pt-BR and en-US).
- **1.2.4** (2026-12-23) — optional database through ImperiumCore 1.4.3's `banco.ligado` key (requires Core 1.4.3+): factory default `false`; an old config migrates by itself, keeping what it used.
- **1.2.3** (2026-12-23) — complete `en-US`; replies from `testar`, `contar` and `carregar` in the language of whoever asks; first `banco.ligado` version.
- **1.2.2** (2026-12-23) — `config.json` editable from the ImperiumCore 1.4+ Settings screen; three-state economy answer (only an explicit refusal undoes).
- **1.2.1** (2026-12-23) — security review: one treasure per natural chest (and per cycle on the Endgame personal chest), economy checked, unclear answers pending for staff, current name in commands.
- **1.2.0** (2026-12-23) — ImperiumCore 1.3 central audit, single operation on every treasure, safe mode, per-player language.
- **1.1.0** (2026-12-23) — screens on the standard template, admin panel on screen, Realm Menu entry.
- **1.0.2** (2026-12-22) — optional database mirror (`tesouros_espelho`).
- **1.0.1** (2026-12-22) — command help in Portuguese.
- **1.0.0** (2026-12-22) — first version: regional treasures in natural chests, kits, limits and announcement.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.en.md) | Endless dungeon and elite creature hunts. |
| <img src="../ImperiumHistoria/icone.png" alt="" width="32"> | [ImperiumHistoria](../ImperiumHistoria/README.en.md) | Story with NPCs, guild and professions. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.en.md) | Scheduled cooperative boss fight. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.en.md) | Lucky blocks. |
