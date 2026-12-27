![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumFiltro-1.0.3)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumfiltro)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumFiltro — clean console, without hiding real problems

> ⚠️ **This plugin is now part of ImperiumCore.** Everything described here ships inside **ImperiumCore 1.5.8** (or newer) and
> this separate jar no longer gets updates. Install only ImperiumCore and remove `ImperiumFiltro` from the `mods/` folder — your configuration keeps working.

> Version 1.0.7 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub
>
> **Since 1.0.4 ImperiumFiltro comes inside ImperiumCore 1.5.0** as a module. There is no separate jar anymore: install only the Core.

## What it does

Servers with many mods flood the console and the log file with repeated, harmless warnings — and the warning that matters gets lost in the middle. ImperiumFiltro **hides only warnings that are already known and investigated**, counting how many times each one appeared.

The golden rule: **it never hides a line with an exception** (stack trace, "Caused by:"), and a **SEVERE** line is only hidden if the rule explicitly allows it. Anything not on the list keeps showing.

The `/filtro status` command shows how many lines each rule hid, and `/filtro testar` tells whether a line would be hidden and by which rule — handy to check a new rule before trusting it.

## Features

- Filters the console and, optionally, the server log file (`logs/*_server.log`).
- Hooks in as early as possible (when the jar loads, before other plugins), to also catch warnings printed during startup.
- Rules by logger tag (mandatory) + exact message start and/or regular expression.
- Never hides exceptions; SEVERE only with `severo: true`.
- Per-rule counters and a summary line in the log every N minutes (only when something was hidden).
- Turn on/off at runtime (until the next restart) and reset counters.
- If the filter fails for any reason, the line is written normally — no warning is lost because of a plugin bug.
- 9 default rules for warnings common on modded servers (native buffer, duplicate SLF4J, plugin target version, unused asset keys, hoe/fertilizer interaction, update check, TagSet, caves).
- Replies in the language of whoever asks (pt-BR or en-US); on the console, in the server default language.

## Screens

None: it is a console tool for staff. With ImperiumCore 1.4+, the `config.json` options can be edited through the Core Settings screen (see below).

## Commands

### Players
None.

### Administration

| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/filtro status` | `/filtro status` | Filter state and lines hidden per rule | `imperiumfiltro.admin` | Chat/console |
| `/filtro recarregar` | `/filtro recarregar` | Reloads `config.json` (rules) and texts | `imperiumfiltro.admin` | Chat/console |
| `/filtro ligar` | `/filtro ligar` | Turns the filter on (until the next restart) | `imperiumfiltro.admin` | Chat/console |
| `/filtro desligar` | `/filtro desligar` | Turns it off: everything shows again (until the next restart) | `imperiumfiltro.admin` | Chat/console |
| `/filtro zerar` | `/filtro zerar` | Resets the counters | `imperiumfiltro.admin` | Chat/console |
| `/filtro testar` | `/filtro testar <log line>` | Tells whether the line would be hidden (as a warning and as SEVERE) and by which rule | `imperiumfiltro.admin` | Chat/console |

The server console can use every subcommand.

## Permissions

| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumfiltro.admin` | Administrators | All `/filtro` subcommands |

## Configuration

File: `mods/ImperiumHub_ImperiumFiltro/config.json` (created on first start). Reload: `/filtro recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Default language of the plugin texts |
| `prefixo` | `&8[&6Filtro&8] &r` | Chat message prefix |
| `ativo` | `true` | Turns the whole filter on/off (`/filtro ligar/desligar` does not write to the file) |
| `filtrarArquivo` | `true` | Also filters the server log file, besides the console (applies on next restart) |
| `minutosResumo` | `60` | One summary line in the log every N minutes, only when something was hidden (0 = never) |
| `regras` | 9 rules | List of rules; each with `nome`, `etiqueta` (start of the logger name, no brackets — mandatory), `trecho` (exact message start), `regex` (matches from the start), `severo` (may hide SEVERE) and `nota` (documentation only) |

Default rules: `reallocate`, `slf4j-provedor`, `slf4j-subtipo`, `versao-de-plugin`, `chaves-sem-uso`, `enxada-e-adubo`, `checar-atualizacao`, `tagset-papel-ausente`, `cavernas-anonimas`. Review them for your server: they are warnings seen on 0.8.3 with content mods; delete the ones that don't apply and add your own.

## Settings panel (ImperiumCore 1.4+)

With ImperiumCore 1.4 or newer, every `config.json` option can be edited through the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`), with a review step before saving, a copy of the previous file and automatic reload. The `regras` list is shown read-only (it is a structure) — edit it in the file and use `/filtro recarregar`.

The `imperiumfiltro.admin` permission shows in the `/permissoes` catalog and in LuckPerms (`/lp tree`, web editor), with autocomplete via `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/filtro recarregar`.

## Database (optional)

It uses no database: only `config.json`. The behavior is the same on any server.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), tested on 0.8.3 · Java 25.
- **ImperiumCore** (any version; 1.4+ adds the settings panel).

**Integrates with (optional — works without them)**
- **LuckPerms** — manages the `imperiumfiltro.admin` permission.
- **ImperiumIdioma** — both hook the console output in a chained way; they work together without conflict.

**Recommended**
- **ImperiumIdioma** — console in Portuguese; together with the filter, the console is clean and readable.
- Servers with many content mods (creatures, blocks, world generation) benefit the most from the filter.

## Installation

1. Stop the server.
2. Copy `ImperiumCore-1.5.0.jar` (or newer) into the `mods/` folder. The filter already comes inside it.
   - **Coming from 1.0.3 or older:** remove `ImperiumFiltro-*.jar` from `mods/`. The `mods/ImperiumHub_ImperiumFiltro/` folder, `config.json`, `/filtro` and the `imperiumfiltro.admin` permission stay the same. If the old jar stays, the module waits turned off (never two filters at once); `/imperiumcore status` shows the state.
   - To turn off only the filter: `modulos.filtro.ligado: false` in the Core's `config.json` (takes effect on the next restart).
3. Start the server; `config.json` is created with the default rules.
4. After a while, use `/filtro status` to see what was hidden.
5. To add a new warning: test it with `/filtro testar <line>`, add the rule to `config.json` and use `/filtro recarregar`.

## How to translate

Texts live in `mods/ImperiumHub_ImperiumFiltro/idiomas/` (`pt-BR.lang` default, `en-US.lang` complete). `/filtro` replies follow the game language of whoever asks (pt → pt-BR, en → en-US); on the console, the server default. For another language, create `idiomas/<code>.lang` (e.g. `es-ES.lang`) with the same keys — no recompiling; missing keys fall back to the default. With ImperiumCore, `/imperiumcore idioma exportar` generates the template file and `/imperiumcore idioma conferir` lists missing or extra keys. Then run `/filtro recarregar`.

## Audit and logs

The filter performs no gameplay actions. Everything it does goes to the server log: installation on the console and file, turning on/off by command, counter resets, rule reloads, invalid rules and the periodic summary of how many lines each rule hid. On server shutdown, it logs the total hidden in the session.

## FAQ

**Will I miss an important error?** Lines with exceptions are never hidden, and SEVERE is only hidden if the rule has `severo: true`. Anything not on the list always shows.

**I used /filtro desligar and it came back after a restart.** The command lasts until the next restart; to turn it off for good, use `ativo: false` in `config.json` (or through the Core 1.4+ Settings screen).

**How do I write a rule?** Fill in the `etiqueta` (logger name without brackets, e.g. `AssetStore`) and the `trecho` with the exact start of the message, or a `regex` that matches from the start. Test it first with `/filtro testar`.

**Is the log file cleaned too?** Yes, with `filtrarArquivo: true` (default).

**Some warnings at the very start of boot still show.** Whatever is printed before plugins load (the boot header, for example) stays in the log as usual.

## Version history

- **1.0.7** (12/27/2026) — the anti-spam history is cleaned every minute (accounts silent for 30 s leave); ships with ImperiumCore 1.5.7.
- **1.0.6** (12/27/2026) — the anti-spam joins the ImperiumCore 1.5.5 chat filter (`Texto.filtrarChat`), one history for every channel.
- **1.0.5** (12/26/2026) — now holds the server's single anti-spam (shipped in ImperiumCore 1.5.1); no chat channel wired yet.
- **1.0.4** (12/26/2026) — becomes a module of ImperiumCore 1.5.0; same behavior, same folder, config and permission.
- **1.0.3** (12/23/2026) — factory rule notes revised.
- **1.0.2** — `/filtro` replies in the language of whoever asks; complete English texts.
- **1.0.1** — options editable through the ImperiumCore 1.4+ settings panel.
- **1.0.0** — first version: console and log file filter, 9 default rules, `/filtro status|testar|ligar|desligar|zerar|recarregar`.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumIdioma/icone.png" alt="" width="32"> | [ImperiumIdioma](../ImperiumIdioma/README.en.md) | Migrated: now ships inside ImperiumCore. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.en.md) | Block and chest logging with rollback. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.en.md) | Migrated: now ships inside ImperiumRegistro. |
