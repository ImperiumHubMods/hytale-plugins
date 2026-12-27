![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumLive-1.0.4)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumlive)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumLive — automatic camera for live streams

> ⚠️ **This plugin is now part of ImperiumDiscord.** Everything described here ships inside **ImperiumDiscord 1.3.3** (or newer) and
> this separate jar no longer gets updates. Install only ImperiumDiscord and remove `ImperiumLive` from the `mods/` folder — your configuration keeps working.

> Version 1.1.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
ImperiumLive turns a staff account into a streaming camera. When turned on, the account enters Hytale's native spectator mode (the same one used by `/spectate`), becomes invisible to players and follows a randomly picked player in third person. Every interval (60 s by default) the camera switches to another player, if there is one.

When there is nobody to film, the camera takes a cinematic tour: a smooth circle around a central point (configurable) or a path through points marked in game by the administration.

The camera account's screen only shows the title "Watching: Someone" (or the tour title) — never coordinates. When turned off, the account goes back exactly where it was, so the live mode cannot be used as a teleport.

Any player can ask not to appear on the stream with `/live privacidade`. Staff, accounts in blocked worlds (by default worlds whose name starts with `espacos`) and dead or spectating players are never filmed either.

## Features
- Third-person camera locked to the player, using the game's native spectator.
- Automatic player switching on a configurable timer; manual switching with `/live proximo`.
- Cinematic tour in a circle (center, radius, height and duration configurable) or through up to 40 points marked in game.
- Follows the target into another world (only the camera account travels; the target is never moved).
- Per-player privacy (`/live privacidade`) and a permission to hide staff.
- Blocked worlds by name prefix.
- Automatic return to the starting point when turned off.
- Saved session: if the account disconnects or the server restarts, the live mode resumes on its own 5 seconds after the account joins.

## Screens
ImperiumLive has no screen of its own and no entry in the Kingdom Menu: everything is done by chat commands. The camera account only sees the on-screen title (name of the player being filmed or the tour title), which can be turned off with `mostrarNome`.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/live` | `/live` | Without staff permission: shows the explanation and whether you are visible to the live or not | free | Chat |
| `/live privacidade` | `/live privacidade` | Toggles "I don't want to appear on the live" | free | Chat |

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/live` | `/live` | On your own account: turns the camera on; again, turns it off and returns you to your spot | `imperiumlive.usar` | Chat |
| `/live proximo` | `/live proximo` | Switches to the next player | `imperiumlive.usar` | Chat |
| `/live parar` | `/live parar` | Turns the camera off and returns you to your previous spot | `imperiumlive.usar` | Chat |
| `/live status` | `/live status` | Live status summary (also works from the console) | `imperiumlive.usar` | Chat |
| `/live seguir` | `/live seguir <nick>` | Locks the camera on a player (respects privacy, staff and blocked worlds) | `imperiumlive.admin` | Chat |
| `/live ponto add` | `/live ponto add` | Marks your current position and facing as a tour point | `imperiumlive.admin` | Chat |
| `/live ponto lista` | `/live ponto lista` | Lists the tour points | `imperiumlive.admin` | Chat |
| `/live ponto limpar` | `/live ponto limpar` | Clears the points (back to the circle tour) | `imperiumlive.admin` | Chat |
| `/live recarregar` | `/live recarregar` | Reloads config and languages (also works from the console) | `imperiumlive.admin` | Chat |

From the console, `/live` shows the status summary.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumlive.usar` | Staff / camera account | Turn on, turn off, next, stop, status |
| `imperiumlive.admin` | Administration | Follow player, tour points, reload |
| `imperiumlive.oculto` | Staff and camera account | Never appear on the live (the node name can be changed in `permissaoOculto`) |

`/live` (explanation) and `/live privacidade` are free for everyone.

## Configuration
File: `mods/ImperiumHub_ImperiumLive/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Language of the plugin's messages |
| `prefixo` | `&8[&dLive&8] &r` | Chat message prefix |
| `permissaoOculto` | `imperiumlive.oculto` | Whoever has this permission is never filmed |
| `segundosPorJogador` | `60` | Time on each player before switching (10–3600) |
| `mundosBloqueados` | `["espacos"]` | Worlds that are not filmed (matches the start of the name) |
| `mostrarNome` | `true` | Shows the "Watching: Someone" title on the camera's screen |
| `voltarAoDesligar` | `true` | When turned off, the account returns to where it was |
| `passeio.ligado` | `true` | Enables the tour when there is nobody to film |
| `passeio.mundo` | `default` | World of the circle tour |
| `passeio.x` | `null` | Circle tour center, X — empty = spawn of the tour world; for another place, set X, Y and Z |
| `passeio.y` | `null` | Circle tour center, Y — empty = spawn of the tour world |
| `passeio.z` | `null` | Circle tour center, Z — empty = spawn of the tour world |
| `passeio.raio` | `30` | Circle radius (4–200) |
| `passeio.altura` | `18` | Camera height above the center (-20–120) |
| `passeio.segundosVolta` | `48` | Duration of a full lap (12–600) |
| `passeio.pontos` | `[]` | Points marked with `/live ponto add` (world, x, y, z, yaw, pitch); with points, the tour goes from one to the next. All in the same world, up to 40 |
| `passeio.segundosPorPonto` | `8` | Time between points (2–120) |

By default the tour circles the spawn of world `passeio.mundo` (`passeio.x/y/z` empty). For another center, set all three numbers, or mark points with `/live ponto add`.

Data: `mods/ImperiumHub_ImperiumLive/dados/sessoes.json` (active live sessions and return spot) and `dados/nao-filmar.json` (who asked for privacy).
Reload: `/live recarregar`.

## Settings panel (ImperiumCore 1.4+)
ImperiumLive registers its config class in the ImperiumCore panel. With **ImperiumCore 1.4+**, every option in `config.json` can be edited from the **Kingdom Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the config class range, the previous file becomes `.bak`, the plugin reloads immediately and the change goes to the Core audit log. The `permissaoOculto` option affects access and can only be changed by someone who also has `imperiumcore.config.comandos`.

The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree imperiumlive`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/live recarregar` (the plugin works the same and only logs that the screen is unavailable).

## Database (optional)
ImperiumLive works in two modes:
- **Without a database (factory default):** everything is stored in JSON files in the plugin folder. All features work.
- **With a MariaDB/MySQL database:** with **ImperiumCore 1.2.1+**, the plugin copies (mirrors) its data to the `live_espelho` table — useful for websites, dashboards and backups. The **file remains the source of truth**: the game never depends on the database. What is mirrored: `sessao` (active live session and return spot) and `nao_filmar` (who asked for privacy). Only changes are written; whatever disappears from the file is deleted from the database. Database down: the game keeps running and pending changes are resent automatically when it comes back.

The mirror **only turns on** if the file `mods/ImperiumHub_ImperiumCore/espelho.json` exists with the connection details (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Without that file, data stays on disk only. The plugin does not create the table: create it in your database with this schema:

```sql
CREATE TABLE IF NOT EXISTS live_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To disable: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.2.1+** (1.4+ for the settings panel).

**Integrates with (optional — works without them)**
- **LuckPerms** — declared only for load order; permissions work with any permission system on the server. With Core 1.4+, the nodes show up in `/lp tree` and in the web editor.
- **ImperiumCore 1.4+** — options editable from the Settings screen and permissions in the `/permissoes` catalog.

**Recommended**
- **ImperiumEspaco** — its private worlds start with `espacos`, which is already blocked in the live mode.
- **LuckPerms** — to give `imperiumlive.oculto` to a whole staff group at once.

## Installation
1. Stop the server.
2. Put the ImperiumCore (1.2.1+) jar and the ImperiumLive jar in `mods/`.
3. Start the server (the `mods/ImperiumHub_ImperiumLive/` folder is created with `config.json`).
4. Set the tour center (`passeio.mundo` and `passeio.x/y/z`) to your map's spawn, or mark points with `/live ponto add`.
5. Give `imperiumlive.usar`, `imperiumlive.admin` and `imperiumlive.oculto` to staff and to the camera account.
6. Run `/live recarregar`.

## How to translate
- Texts live in `mods/ImperiumHub_ImperiumLive/idiomas/<language>.lang` (copied from the jar on first start; editable). The `cmd.*` and `arg.*` keys are also the in-game command descriptions.
- The message language is the server's, chosen with `idioma` in the config.
- For a new language, create `idiomas/<code>.lang` (e.g. `es-ES.lang`) in the same folder; missing keys fall back to the default. With ImperiumCore 1.3+, `/imperiumcore idioma exportar` generates the template with every key and `/imperiumcore idioma conferir` points out missing or extra keys.
- The `en-US.lang` shipped in the jar is fully in English (since 1.0.4); status, reload and tour point messages follow each viewer's game language, and the rest follows the config `idioma` (set `"idioma": "en-US"` for everything in English).
- The subtitle shown on the camera's screen (key `hud.sub`) ships as "Live broadcast": to show your server's name, change that key in your `idiomas/<language>.lang` and run `/live recarregar`.

## Audit and logs
- The server log records startup (interval, tour type, saved sessions, how many players asked for privacy), every tour point marked (who, world and position), point clearing, every reload and errors with their cause.
- With ImperiumCore 1.4+, every configuration change made from the screen goes to the Core central audit log (who, option, before and after).
- `/live status` shows who has the live mode on, who is being filmed and how many players opted out.

## FAQ
**Can the camera be used to spy on someone's base?** Only players with `imperiumlive.usar` can turn the camera on, and when turned off the account returns to its starting point. No coordinates are ever shown.

**I don't want to appear on the live. What do I do?** Type `/live privacidade`. The camera switches target the next second, and this also applies to `/live seguir`.

**What happens if the camera account disconnects?** The session is saved; when the account joins again, the live mode resumes on its own 5 seconds later.

**The tour circles the wrong place.** The default center is only an example. Adjust `passeio.x/y/z` and `passeio.mundo`, or mark points with `/live ponto add`.

**Why doesn't the camera switch players?** It only switches if there is another player who can be filmed (not staff, no privacy, alive and outside blocked worlds).

**I removed the plugin with the live mode on and the account stayed in spectator.** Turn the live mode off before removing the plugin; if you already removed it, leave spectator mode with the game's own `/spectate`.

## Version history
- **1.1.1** (2026-12-26) — with the module off or broken, `/live` answers "module off"; old jar checked before setup. Ships in ImperiumDiscord 1.3.1.
- **1.1.0** (2026-12-26) — Live now ships **inside ImperiumDiscord 1.3.0** (module; do not install a separate jar). Same folder (`mods/ImperiumHub_ImperiumLive/`), same config, commands, permissions and texts; turn it on/off with `modulos.live.ligado` in the ImperiumDiscord config. With the old jar installed, the module waits for you to remove it.
- **1.0.4** (2026-12-23) — tour center empty by default (`passeio.x/y/z` = `null` → spawn of the tour world); status, reload and point texts in the viewer's language; `en-US.lang` truly translated.
- **1.0.3** (2026-12-23) — neutral camera subtitle (`hud.sub`) by default: "Live broadcast" (your server's name goes in `idiomas/`).
- **1.0.2** (2026-12-23) — options editable from the ImperiumCore 1.4+ settings panel.
- **1.0.1** (2026-12-22) — optional data mirror to a MariaDB/MySQL database (ImperiumCore 1.2.1+).
- **1.0.0** (2026-12-22) — first version: native spectator camera, automatic switching, cinematic tour, per-player privacy.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.en.md) | Chat and announcements between server and Discord. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.en.md) | Live-data holograms and server guide. |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.en.md) | Rewards for server list votes. |
