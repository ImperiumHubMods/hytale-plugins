<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumReino — live-data holograms and a Realm Guide on its own screen

> Version 1.0.3 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Makes your spawn feel alive. **Holograms** are colored floating texts, one color per line, showing data that updates by itself: players online, time, the richest players, the rank gallery and who played the most today, this week or this month. They are **never saved in the world**: restarting the server never leaves a duplicated or lost hologram.

The **Realm Guide** (`/menu`, alias `/reino`) opens a screen with tabs: player profile (rank, balance, ranking position), travel, shops, kits and crates, ranking and help. Tabs and buttons come from `config.json`; each button can run a command as the player, teleport to a destination, switch tab or send a link. A button only shows up if the player has its permission **and** the command exists on the server — missing plugin, the button disappears by itself.

## Features
- Lightweight holograms: invisible entities with only a floating name, never saved in the world and untouchable; they spawn when that part of the map is active (no copies).
- Only the line that changed is resent; rankings are read off the world thread (every 120 s by default).
- Placeholders: `{online}`, `{conhecidos}`, `{hora}`, `{riqueza_N_nick}`/`{riqueza_N_valor}`, `{rank_N_nick}`/`{rank_N_rank}`, `{tempo_dia|semana|mes|total_N_nick}`/`{tempo_..._N_tempo}` (N = 1 to `dados.tamanho`).
- Staff (LuckPerms groups) and chosen nicks are left out of the rankings.
- Screen with configurable tabs and actions `comando:`, `ir:`, `aba:`, `link:`; buttons without permission or from a missing plugin are hidden.
- Built-in teleport to destinations from the config, with a cooldown (staff skip it).
- Ranking tab: richest players, rank gallery and most dedicated players of the week.
- In-game hologram editor (`/holograma`) and orphan line diagnostics (`varrer`/`limpar`).

## Screens
- **Realm Guide** (`/menu`, `/reino`, `/menu <tab>`): tabs Start (profile + shortcuts), Travel, Shops, Kits and crates, Ranking and Help (defaults; all editable).
- **With ImperiumEssentials:** it shows up in the Realm Menu (`/painel`, F9 key) under **Other mods › Realm guide**.

## Commands
### Players (free)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /menu (alias `/reino`) | `/menu` | Opens the Realm Guide on the first tab (on the console, prints the rankings) | none | Screen |
| /menu \<tab\> | `/menu <inicio\|viajar\|lojas\|kits\|ranking\|ajuda>` | Opens straight on that tab (tabs come from the config) | none | Screen |

`/menu` aliases are configurable in `menu.apelidos` (`menu` itself cannot be an alias).

### Administration (`imperiumreino.admin`; the console can do everything)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| holograma lista | `/holograma lista` | Lists holograms and visible lines | imperiumreino.admin | Chat |
| holograma ver | `/holograma ver <id>` | Shows a hologram's lines and current text | imperiumreino.admin | Chat |
| holograma criar | `/holograma criar <id> <text>` | Creates a hologram where you stand, with its 1st line | imperiumreino.admin | Chat |
| holograma linha | `/holograma linha <id> <n> <text>` | Replaces line n (n above the total appends at the end) | imperiumreino.admin | Chat |
| holograma tirar | `/holograma tirar <id> <n>` | Removes line n | imperiumreino.admin | Chat |
| holograma apagar | `/holograma apagar <id>` | Deletes the hologram | imperiumreino.admin | Chat |
| holograma ligar / desligar | `/holograma ligar <id>` · `/holograma desligar <id>` | Shows or hides without deleting | imperiumreino.admin | Chat |
| holograma aqui | `/holograma aqui <id>` | Moves the hologram to where you stand | imperiumreino.admin | Chat |
| holograma varrer | `/holograma varrer` | Counts hologram lines in the world (plugin × orphan) | imperiumreino.admin | Chat |
| holograma limpar | `/holograma limpar` | Deletes orphan lines | imperiumreino.admin | Chat |
| holograma recarregar | `/holograma recarregar` | Reloads `config.json` and `hologramas.json` | imperiumreino.admin | Chat |
| reinoadm status | `/reinoadm status` | Status of rankings, holograms and menu | imperiumreino.admin | Chat |
| reinoadm recarregar | `/reinoadm recarregar` | Reloads config, texts and holograms | imperiumreino.admin | Chat |
| reinoadm dados | `/reinoadm dados` | Reloads the rankings now | imperiumreino.admin | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumreino.admin` | Administrators | `/holograma`, `/reinoadm` and menu teleport without cooldown |

Besides this node, **you choose** permissions per button (`menu.abas[].itens[].permissao`) and per destination (`destinos.<id>.permissao`): empty = everyone sees it; filled = only players with that node see the button/destination.

## Configuration
Folder: `mods/ImperiumHub_ImperiumReino/` — `config.json` (below) and `hologramas.json`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Text language |
| `prefixo` | `&6[Reino] &r` | Message prefix |
| `dados.segundos` | `120` | Ranking reload interval (30–3600) |
| `dados.tamanho` | `10` | Names per ranking (3–50) |
| `dados.gruposFora` | `admin, dono, moderador, staff` | LuckPerms groups left out of the rankings |
| `dados.nicksFora` | empty | Nicks left out of the rankings |
| `hologramas.ligado` | `true` | Turns holograms on |
| `hologramas.segundosVerificar` | `5` | Check of the map sections holding holograms (2–120) |
| `hologramas.segundosTexto` | `30` | Recomputes texts (5–3600) |
| `hologramas.espacoLinhas` | `0.28` | Space between lines, in blocks (0.15–1.0) |
| `hologramas.manterChunks` | `false` | Keeps each hologram's map section always loaded |
| `hologramas.maxLinhas` | `16` | Max lines per hologram (1–40) |
| `teleporte.esperaSegundos` | `10` | Cooldown between menu teleports (0–600) |
| `menu.apelidos` | `reino` | `/menu` aliases |
| `menu.site` | author's website address | Link of the `link:site` button — **replace with your server's website** (see below) |
| `menu.discord` | `/discord convite` | Discord text/command |
| `menu.abas` | 6 tabs: inicio, viajar, lojas, kits, ranking, ajuda | Tabs (`id`, `nome`, `tipo` = `itens`/`inicio`/`ranking`, `texto`, `itens[]`) |
| `menu.abas[].itens` | default buttons | Each button: `nome`, `descricao`, `acao` (`comando:<cmd>`, `ir:<destination>`, `aba:<id>`, `link:<url\|site>`) and `permissao` |
| `destinos` | mercado, lojas, minijogos | `ir:` places (`nome`, `mundo`, `x`, `y`, `z`, `yaw`, `permissao`) — **adjust to your map** |

`hologramas.json` — list `hologramas[]` with `id` (a–z, 0–9, `_`, `-`, up to 32), `ligado`, `mundo`, `x`, `y`, `z` (top line) and `linhas[]`. **It starts with no holograms**: create them with `/holograma criar`.

**Before opening your server, change these defaults (they came from the author's server):**
- `menu.site` — the default points to the author's website. Put your website address or delete the `link:site` button from the Help tab (`menu.abas` › `ajuda` › `itens`). That button's name carries the author's site name: change it there too.
- `destinos` — the coordinates of `mercado`, `lojas` and `minijogos` (world `minijogos`) are from the author's map. Replace or delete them; an `ir:` button with a missing destination is hidden.
- Help tab texts and button descriptions (e.g. "Bônus diário — R$ 250 + 1 Chave Comum") describe the author's economy: edit them in `menu.abas`.
- The holograms' `{hora}` always uses Brasília time (not configurable in this version).

Colors: `&` codes at the start of a line set that line's color (`&6`, `&#FFD84A`…). Avoid emoji (the floating name font may lack them). Reload: `/reinoadm recarregar`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every option in `config.json` and `hologramas.json` can be edited from the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`), with range checks by the plugin's own config class, a `.bak` copy, automatic reload and an entry in the Core's audit log. Lists of objects (tabs, buttons, destinations, hologram lines) are read-only there — edit them in the file or with `/holograma`. The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree`, web editor), with autocomplete through `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/reinoadm recarregar`.

## Database (optional)
This plugin **does not use a database**: everything lives in files (`config.json`, `hologramas.json`, texts). Rankings are read from the other plugins (economy, ImperiumRankup, ImperiumTempo) at each interval.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore** (1.4+ for the Settings screen; older versions work the same, without the screen).

**Integrates with (optional — works without them)**
- **ImperiumEssentials** — wealth ranking and balance from its economy; the Guide shows up in the Realm Menu (Other mods › Realm guide).
- **EssentialsPlus** — wealth ranking (the same as `/money top`) when the ImperiumEssentials economy is not active.
- **ImperiumRankup** — rank gallery and `{rank_N_*}` placeholders.
- **ImperiumTempo** — playtime ranking and `{tempo_*}` placeholders.
- **ImperiumMissoes** — daily reward, missions and pass buttons.
- **LuckPerms** — staff groups left out of the ranking (`dados.gruposFora`).
- **BetterShopAuction** and **Better LootBox** — shop, auction, request and crate buttons.

**Recommended**
- ImperiumEssentials (Realm Menu), ImperiumRankup and ImperiumTempo for full holograms; LuckPerms for per-button permissions.

## Installation
1. Stop the server.
2. Put `ImperiumCore` and `ImperiumReino-1.0.3.jar` in `mods/`.
3. Start the server; `config.json` is created with the defaults.
4. Adjust `menu.site`, `destinos` and the tabs (see "Before opening your server"); create holograms with `/holograma criar <id> <text>`.
5. `/reinoadm recarregar`.

## How to translate
Texts live in `mods/ImperiumHub_ImperiumReino/idiomas/pt-BR.lang` and `en-US.lang` (copied from the jar on first start). **In this version `en-US.lang` holds the same Portuguese texts** — for English, translate `en-US.lang` and set `"idioma": "en-US"` in `config.json`. Tab, button and destination names live in `config.json`. Then: `/reinoadm recarregar`. Each `cmd.*` key is also the in-game command description.

## Audit and logs
- Startup, reloads, hologram counts and failures (a button whose command failed, teleport, unreadable file) go to the server log.
- Changes made through the ImperiumCore 1.4+ Settings screen go to the Core's audit log (who, option, before and after). `/holograma` has no audit entry of its own in this version.

## FAQ
- **A menu button doesn't show up.** The player lacks the button's permission, or its command doesn't exist on the server (missing plugin), or the `ir:` destination doesn't exist.
- **The hologram vanished when everyone left spawn.** That's normal: it spawns again when someone gets close. Use `hologramas.manterChunks: true` to keep it always.
- **Can I use several colors on the same line?** No: Hytale's floating name has one color per line; the code at the start wins.
- **Why isn't the admin in the ranking?** Groups in `dados.gruposFora` and nicks in `dados.nicksFora` are left out.
- **I restarted and the hologram duplicated?** It shouldn't: lines are not saved in the world. Use `/holograma varrer` and `/holograma limpar` if you notice leftovers.
- **Are `/menu` and `/painel` the same?** No: `/menu` is this plugin's Realm Guide; `/painel` is the ImperiumEssentials Realm Menu, which lists the Guide as one of its options.

## Version history
- **1.0.5** (23/12/2026) — neutral texts and defaults (no name, website or store of the original server — yours goes in the config and in `idiomas/`).
- **1.0.3** (2026-12-23) — `config.json` and `hologramas.json` editable from the ImperiumCore 1.4+ Settings screen.
- **1.0.2** (2026-12-22) — wealth ranking from the ImperiumEssentials economy when it is active.
- **1.0.1** (2026-12-22) — default PvP Arena, Season and Gymkhana buttons (hidden without the plugin).
- **1.0.0** (2026-12-22) — first version: live-data holograms, Realm Guide on its own screen, teleport and `/holograma`.

## License
All rights reserved. Free to use on any server (including monetized servers); reselling, re-uploading or redistributing the plugin, modified or not, is not allowed. See LICENSE in LICENCA.md.
