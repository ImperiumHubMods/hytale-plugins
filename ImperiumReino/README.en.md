![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumReino-1.1.1)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumreino)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumReino — Kingdom Arrival, a living Capital, live holograms and a Kingdom Guide on its own screen

> Version 1.1.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Makes the server feel "alive" from the first minute.

- **Kingdom Arrival:** on their first join, the player sees the title "Welcome to the Kingdom, {nick}!", hears a sound, gets the
  command that leads to the Capital in chat, and the **King's Letter** opens on its own (a Guide tab with buttons such as Go to the
  Capital, Kingdom Menu and Start the story). On the first visit to the Capital world, the title "KINGDOM CAPITAL" shows up. Each thing
  happens once per player.
- **Living Capital:** fixed spots that emit particles (smoke at the foundry, embers at the forge, a glow at the portal…), only when a
  player is nearby.
- **Holograms:** colored floating texts, one color per line, with data that updates on its own: online players, time, the richest
  players, the rank gallery, who played the most today, this week or this month, and the **coronation wall** (Kingdom Top and the last
  crowned player, with ImperiumTempo). They are **not saved in the world**: restarting the server never leaves duplicated or lost
  holograms.
- **Kingdom Guide** (`/menu`, alias `/reino`): a tabbed screen (King's Letter, Home with the player profile, Travel, Shops, Kits and
  crates, Ranking and Help). Tabs and buttons come from `config.json`; each button can run a command as the player, teleport to a
  destination, switch tabs or send a link. A button only shows if the player has its permission **and** the command exists on the
  server: plugin missing, the button disappears on its own.

## Features
- Welcome on first join (title, sound, message and King's Letter) and a title on the first visit to the Capital, once per player.
- Fixed particles at chosen spots, only with a player within `raio` blocks (empty by default).
- Lightweight holograms: invisible entities with only the floating name, not saved in the world and untouchable; they spawn when that
  part of the map is active (no copies). Only the changed line is resent; rankings are read off the world thread.
- Placeholders: `{online}`, `{conhecidos}` (known players), `{hora}` (time), `{riqueza_N_nick}`/`{riqueza_N_valor}` (wealth),
  `{rank_N_nick}`/`{rank_N_rank}`, `{tempo_dia|semana|mes|total_N_nick}`/`{tempo_..._N_tempo}` (playtime),
  `{reino_N_nick}`/`{reino_N_pontos}` (Kingdom Top), `{coroado_nick}`/`{coroado_pontos}` (last crowned) (N = 1 to `dados.tamanho`).
- Staff (LuckPerms groups) and chosen nicks are left out of the rankings.
- Screen with configurable tabs and `comando:`, `ir:`, `aba:`, `link:` actions; buttons without permission or from a missing plugin
  don't show.
- Built-in teleport to config destinations, with a cooldown (staff don't wait).
- In-game hologram editor (`/holograma`) and orphan line diagnosis (`varrer`/`limpar`).
- Every `config.json` and `hologramas.json` option editable in game with ImperiumCore 1.4+.

## Screens
- **Kingdom Guide** — `/menu` (or `/reino`), `/menu <tab>`: King's Letter, Home (profile + shortcuts), Travel, Shops, Kits and crates,
  Ranking (richest, rank gallery and most dedicated of the week) and Help tabs. All editable in `config.json`.
- **King's Letter** — `/menu carta`; opens on its own on first join (`chegada.abrirCarta`).

Path in the **Realm Menu** (with ImperiumEssentials): **Other mods › Kingdom Guide**.

The Guide shows the player profile at the top (rank, balance, ranking position), the tabs and a **Close** button. Each button runs the
same command the player would type, with their permissions, and never allows more than that.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /menu (alias `/reino`) | `/menu` | Opens the Kingdom Guide on the first tab (on the console, prints the rankings) | free | Screen |
| \<tab\> | `/menu <carta\|inicio\|viajar\|lojas\|kits\|ranking\|ajuda>` | Opens straight on the tab (tabs come from the config) | free | Screen |

The `/menu` aliases are configurable in `menu.apelidos` (`menu` itself can't be an alias).

### Administration (`imperiumreino.admin`; the console can do everything)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| lista | `/holograma lista` | Lists the holograms and visible lines | `imperiumreino.admin` | Chat |
| ver | `/holograma ver <id>` | Shows a hologram's lines and current text | `imperiumreino.admin` | Chat |
| criar | `/holograma criar <id> <text>` | Creates a hologram where you stand, with the 1st line | `imperiumreino.admin` | Chat |
| linha | `/holograma linha <id> <n> <text>` | Replaces line n (n greater than the total appends at the end) | `imperiumreino.admin` | Chat |
| tirar | `/holograma tirar <id> <n>` | Removes line n | `imperiumreino.admin` | Chat |
| apagar | `/holograma apagar <id>` | Deletes the hologram | `imperiumreino.admin` | Chat |
| ligar / desligar | `/holograma ligar <id>` · `/holograma desligar <id>` | Shows or hides without deleting | `imperiumreino.admin` | Chat |
| aqui | `/holograma aqui <id>` | Moves the hologram to where you stand | `imperiumreino.admin` | Chat |
| varrer | `/holograma varrer` | Counts hologram lines in the world (the plugin's × orphaned) | `imperiumreino.admin` | Chat |
| limpar | `/holograma limpar` | Deletes orphaned lines | `imperiumreino.admin` | Chat |
| recarregar | `/holograma recarregar` | Reloads `config.json` and `hologramas.json` | `imperiumreino.admin` | Chat |
| status | `/reinoadm status` | Status of rankings, holograms and menu | `imperiumreino.admin` | Chat |
| recarregar | `/reinoadm recarregar` | Reloads config, texts and holograms | `imperiumreino.admin` | Chat |
| dados | `/reinoadm dados` | Re-reads the rankings now | `imperiumreino.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumreino.admin` | Administrators | `/holograma`, `/reinoadm` and menu teleport without cooldown |

Besides this node, **you choose** permissions per button (`menu.abas[].itens[].permissao`) and per destination
(`destinos.<id>.permissao`): empty = everyone sees it; filled in = only players with that node see the button/destination.

## Configuration
Folder: `mods/ImperiumHub_ImperiumReino/` — `config.json` (below) and `hologramas.json`. Reload: `/reinoadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&6[Reino] &r` | Message prefix |
| `chegada.ligada` | `true` | Turns on the first-join welcome and the first-visit Capital title |
| `chegada.segundosAposEntrar` | `4` | Delay after joining, so the player sees the world before the title (1–60) |
| `chegada.som` | `SFX_Discovery_Z1_Medium` | Welcome and Capital sound (game sound id; empty = none) |
| `chegada.abaCarta` | `carta` | `/menu` tab with the King's Letter (empty = no letter) |
| `chegada.abrirCarta` | `true` | Open the Letter on its own on first join (false = chat notice only) |
| `chegada.comandoCapital` | `spawn` | Command that leads to the Capital (shown in the welcome message) |
| `chegada.mundoCapital` | empty | Name of the Capital world ("KINGDOM CAPITAL" title on the first visit; empty = none) |
| `enfeites.ligado` | `true` | Turns on the fixed particles |
| `enfeites.segundos` | `4` | How often each spot emits its particle (1–120) |
| `enfeites.raio` | `40` | Only emits if a player is within this many blocks (4–128) |
| `enfeites.pontos` | empty | List of spots: `nome`, `mundo`, `x`, `y`, `z`, `particula` (game particle id, e.g. `Embers`, `Fire_Furnace_On`, `MagicPortal`, `Fireflies_GS`) |
| `dados.segundos` | `120` | Ranking refresh interval (30–3600) |
| `dados.tamanho` | `10` | Names per ranking (3–50) |
| `dados.gruposFora` | `admin, dono, moderador, staff` | LuckPerms groups left out of the rankings |
| `dados.nicksFora` | empty | Nicks left out of the rankings |
| `hologramas.ligado` | `true` | Turns holograms on |
| `hologramas.segundosVerificar` | `5` | Check of the holograms' map sections (2–120) |
| `hologramas.segundosTexto` | `30` | Recomputes the texts (5–3600) |
| `hologramas.espacoLinhas` | `0.28` | Spacing between lines, in blocks (0.15–1.0) |
| `hologramas.manterChunks` | `false` | Keeps each hologram's map section always loaded |
| `hologramas.maxLinhas` | `16` | Maximum lines per hologram (1–40) |
| `teleporte.esperaSegundos` | `10` | Cooldown between menu teleports (0–600) |
| `menu.apelidos` | `reino` | `/menu` aliases |
| `menu.site` | empty | Your server's website address, used by the `link:site` button (empty = the button disappears) |
| `menu.discord` | `/discord convite` | Discord text/command |
| `menu.abas` | 6 sample tabs: carta, inicio, viajar, kits, ranking, ajuda | Tabs (`id`, `nome`, `tipo` = `itens`/`inicio`/`ranking`, `texto`, `itens[]`) |
| `menu.abas[].itens` | example buttons | Each button: `nome`, `descricao`, `acao` (`comando:<cmd>`, `ir:<destination>`, `aba:<id>`, `link:<url\|site>`) and `permissao` |
| `destinos` | spawn (world `default`, `null` coordinates) | `ir:` destinations (`nome`, `mundo`, `x`, `y`, `z`, `yaw`, `permissao`; `x`/`y`/`z` `null` = world spawn) |

`hologramas.json` — a `hologramas[]` list with `id` (a–z, 0–9, `_`, `-`, up to 32), `ligado`, `mundo`, `x`, `y`, `z` (top line) and
`linhas[]`. **It starts with no holograms**: create them with `/holograma criar`.

**Before opening the server, adjust to your world:**
- `destinos` — the factory default is only `spawn` (spawn of the `default` world). Add your own (e.g. market, arena) with coordinates or delete
  them; an `ir:` button with a missing destination doesn't show.
- `chegada.mundoCapital` and `chegada.comandoCapital` — the name of your Capital (or spawn) world and the command that leads there.
- `enfeites.pontos` — the spots in your Capital that should emit particles.
- The King's Letter text, the Help tab and the button descriptions (e.g. "Kits — Os kits que você pode pegar") are examples, in
  Portuguese: edit them in `menu.abas` to match your economy and language.
- The holograms' `{hora}` always uses Brasília time (not configurable in this version).

Colors: `&` codes at the start of the line set the line's color (`&6`, `&#FFD84A`…). Avoid emoji (the floating name font may not have
them). Data: `dados/chegada.json` (who already got the welcome and already visited the Capital).

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, the `config.json` and `hologramas.json` options are editable in game through **Realm Menu › Staff ›
Settings** (`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is
checked by the config class itself, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit.
Object lists (tabs, buttons, destinations, particle spots, hologram lines) are edited in the file or with `/holograma`.

The `imperiumreino.admin` permission shows up in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms**
(`/lp tree imperiumreino`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/reinoadm recarregar`: everything works the same.

## Database (optional)
This plugin **doesn't use a database**: it works the same on any server, with files only (`config.json`, `hologramas.json`,
`dados/chegada.json`, texts). Rankings are read from the other plugins (economy, ImperiumRankup, ImperiumTempo) at each interval; if
those plugins use a database, Reino still reads through the plugin itself, with no connection of yours.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** (1.4+ for the settings panel).

**Integrates with (optional — works without)**
- **ImperiumEssentials** — wealth ranking and balance from its economy; the Guide shows up in the **Realm Menu** (Other mods › Kingdom
  Guide).
- **EssentialsPlus** — wealth ranking (the same as `/money top`) when the ImperiumEssentials economy isn't active.
- **ImperiumRankup** — rank gallery and `{rank_N_*}` placeholders.
- **ImperiumTempo** — playtime ranking (`{tempo_*}`) and, from 1.3.0, the coronation wall (`{reino_N_*}`, `{coroado_*}`).
- **ImperiumMissoes** — daily reward, missions and pass buttons.
- **LuckPerms** — staff groups left out of the ranking (`dados.gruposFora`) and node autocomplete.
- **BetterShopAuction** and **Better LootBox** — shop, auction, request and crate buttons.

**Recommended**
- **ImperiumEssentials** (Realm Menu), **ImperiumRankup** and **ImperiumTempo** for complete holograms · **ImperiumHistoria** (the King's
  Letter "Start the story" button) · **ImperiumPortal** (the Capital Portal).

## Do not use with

No known conflict with third-party mods as of this version. Found one? Open an issue on GitHub.

## Installation
1. Stop the server.
2. Put `ImperiumCore` and `ImperiumReino-1.1.0.jar` in `mods/`.
3. Start the server; `config.json` is created with the defaults in `mods/ImperiumHub_ImperiumReino/`.
4. Adjust `destinos`, `chegada.mundoCapital`, `menu.site` and the tab texts (see "Before opening the server"); create holograms with
   `/holograma criar <id> <text>`.
5. `/reinoadm recarregar`.

Undo: remove the jar. Holograms aren't kept in the world (they go away with the plugin); `config.json`, `hologramas.json` and `dados/`
stay in the folder.

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` is complete. Edit the copy in `mods/ImperiumHub_ImperiumReino/idiomas/` and run `/reinoadm recarregar`. A missing key falls
back to the original file. The welcome, the Capital title and replies follow the recipient's game language (pt → pt-BR, en → en-US).
Tab, button and destination names and the King's Letter text live in `config.json` and don't change per player. Other languages without
recompiling (ImperiumCore 1.3.1+): `/imperiumcore idioma exportar ImperiumReino` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang`
→ translate after the `=` → `/imperiumcore idioma conferir ImperiumReino <code>` → restart.

## Audit and logs
- Startup, reload, hologram counts and failures (a button whose command failed, teleport, unreadable file) go to the server log.
- Changes made through the ImperiumCore 1.4+ Settings screen go to the Core audit (who, option, before and after).
- The plugin doesn't move money or items, so there are no operations to check; `/holograma` has no audit record of its own.

## FAQ
- **A menu button doesn't show.** The player doesn't have the button's permission, or its command doesn't exist on the server (plugin
  missing), or the `ir:` destination doesn't exist.
- **The King's Letter didn't open.** It only opens on each player's first join. Check `chegada.ligada`, `chegada.abrirCarta` and whether
  the `chegada.abaCarta` tab exists in `menu.abas`. It can always be opened with `/menu carta`.
- **"KINGDOM CAPITAL" doesn't show.** Fill in `chegada.mundoCapital` with your Capital world's name.
- **The particles don't show.** The `enfeites.pontos` list starts empty; each spot only emits with a player within `enfeites.raio`
  blocks.
- **The hologram disappeared when everyone left spawn.** That's normal: it spawns again when someone comes close. Use
  `hologramas.manterChunks: true` to keep it always.
- **Can I use several colors on the same line?** No: Hytale's floating name has one color per line; the code at the start wins.
- **I restarted and the hologram duplicated?** It shouldn't: the lines aren't saved in the world. Use `/holograma varrer` and
  `/holograma limpar` if you notice leftovers.
- **Are `/menu` and `/painel` the same?** No: `/menu` is this plugin's Kingdom Guide; `/painel` is the ImperiumEssentials Realm Menu,
  which shows the Guide as one of its options.

## Version history
- **1.1.1** (2026-12-23) — generic factory menu and destinations (6 sample tabs; `spawn` destination at the world spawn, `null` coordinates = spawn); amounts in the server currency (ImperiumCore 1.4.4+); `/reinoadm status`, `recarregar` and `/holograma lista` in the language of whoever asks.
- **1.1.0** (23/12/2026) — Kingdom Arrival (welcome, King's Letter and a title on the first Capital visit), living Capital (fixed
  particles) and the coronation wall on holograms (Kingdom Top and last crowned player, with ImperiumTempo 1.3.0+).
- **1.0.5** — neutral default texts and values (your website and shop go in the config and `idiomas/`); `menu.site` empty by default.
- **1.0.3** — `config.json` and `hologramas.json` editable through the ImperiumCore 1.4+ Settings screen.
- **1.0.2** — wealth ranking from the ImperiumEssentials economy when it's active.
- **1.0.1** — PvP Arena, Season and Gymkhana buttons (they disappear without the plugin).
- **1.0.0** — first version: live-data holograms, Kingdom Guide on its own screen, teleport and `/holograma`.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.en.md) | Essential commands: economy, homes, warps, kits, punishments. |
| <img src="../ImperiumIdioma/icone.png" alt="" width="32"> | [ImperiumIdioma](../ImperiumIdioma/README.en.md) | Migrated: now ships inside ImperiumCore. |
| <img src="../ImperiumLive/icone.png" alt="" width="32"> | [ImperiumLive](../ImperiumLive/README.en.md) | Migrated: now ships inside ImperiumDiscord. |
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.en.md) | Safe random teleport by level. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.en.md) | Ranks and prestiges with configurable requirements. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.en.md) | Playtime ranking with rewards. |
