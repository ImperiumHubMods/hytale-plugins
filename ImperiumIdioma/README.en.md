![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumIdioma-1.1.3)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumidioma)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumIdioma — server console and fixed messages in Portuguese

> ⚠️ **This plugin is now part of ImperiumCore.** Everything described here ships inside **ImperiumCore 1.5.8** (or newer) and
> this separate jar no longer gets updates. Install only ImperiumCore and remove `ImperiumIdioma` from the `mods/` folder — your configuration keeps working.

> Version 1.1.5 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub
>
> **Since 1.1.4 ImperiumIdioma comes inside ImperiumCore 1.5.0** as a module. There is no separate jar anymore: install only the Core.

## What it does

The Hytale server **always writes to the console in English**, even when the game has a complete pt-BR translation: command help, errors such as "Sender must be a player" and mod messages show up in English for administrators. A regular language pack doesn't fix it, because the base game loads its texts before any mod and the first definition of each text wins.

ImperiumIdioma fixes this **in memory**, without changing any game file: it copies each pt-BR text over the same English text the console uses. This happens on startup, at the end of boot and whenever the server publishes new messages. Texts with no pt-BR version stay as they are.

It also translates the server's **fixed text** that does not go through the language system — command help ("Argument Types", examples), argument type names and examples, and parsing errors ("Player not found", "Invalid integer") — both in the console and in player chat. Technical log lines are never translated, so tools that look for those texts in English keep working.

## Features

- Console in Portuguese using the pt-BR translation of the game itself and of the installed mods.
- Re-applies automatically at the end of boot and whenever server messages change.
- Table of 62 translated fixed server phrases (command help, examples, argument errors), in console and chat.
- Fixes known wrong official translations (e.g. argument type "Double" translated as "Dobro" → "Decimal").
- Imperium plugins that already ship real English (`imperium…` keys whose en-US differs from pt-BR) are not overwritten: players with an English client see those command descriptions in English (in the console, those descriptions stay in English).
- Players with the game in Portuguese from Portugal (and Angola, Mozambique etc.) get pt-BR. Before they fell back to English, because the game has no pt-PT.
- A broken translation never reaches the player: if a phrase's pt-BR has a different placeholder than the English (`{name}`, `%s`…), that phrase stays in English. If the whole translation fails, everything goes back to English and the server keeps running; the warning goes to the log and the audit log.
- Your own corrections on top of the factory ones, in the `correcoes.lang` file, without touching the jar.
- `/imperiumidioma auditar` lists what still has no pt-BR, what is the same as the English and wrong placeholders.
- Translation is done in memory: no game file is changed. On shutdown, the fixed-text replacements are reverted.
- Never translates technical log lines (asset warnings, plugin loading, "Booted").

## Screens

**Tradução** (`/imperiumidioma` with no argument): translation state and buttons to audit and reload.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/imperiumidioma status` | How many texts were replaced, how many have no pt-BR and whether the fallback was used | `imperiumidioma.admin` |
| `/imperiumidioma auditar` | Lists what is left to translate and wrong placeholders; writes `auditoria-ingles.txt` | `imperiumidioma.admin` |
| `/imperiumidioma recarregar` | Re-reads `correcoes.lang` and applies again | `imperiumidioma.admin` |

The console can use all of them.

## Permissions

| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumidioma.admin` | Admins | `/imperiumidioma` and the Tradução screen |

## Configuration

Folder `mods/ImperiumHub_ImperiumIdioma/`:
- `correcoes.lang` — your corrections, one per line: `key = text`. They go on top of the factory corrections. A line with a placeholder different from the English or a key that doesn't exist is refused with a warning in the log.
- `auditoria-ingles.txt` — written by `/imperiumidioma auditar`.

The fixed-phrase table is still inside the jar (`textos-fixos.tsv`). To turn off only the translation: `modulos.idioma.ligado: false` in ImperiumCore's `config.json` (takes effect on the next restart).

## Settings panel (ImperiumCore 1.4+)

The `imperiumidioma.admin` permission shows in the Core's permission catalog. The module on/off switch is in the Core's `config.json` (`modulos.idioma.ligado`).

## Database (optional)

It uses no database. Translation happens in memory; the only files are your `correcoes.lang` and the auditor report.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), tested on 0.8.3 · Java 25.
- ImperiumCore 1.5.0 or newer (Idioma comes inside it).
- Uses internal fields of the server's language module; a Hytale update may require a new version. If the fields are not found, the plugin only warns in the log and the console stays in English (nothing breaks).

**Integrates with (optional — works without them)**
- **Any mod with a pt-BR translation** — those mods' messages also show in Portuguese in the console.
- **ImperiumFiltro** — also a Core module; both hook the console output in a chained way and run together without conflict.

**Recommended**
- **ImperiumFiltro** — hides repeated, harmless warnings from the console; together with ImperiumIdioma, the console is clean and in Portuguese.
- pt-BR translation packs for the mods you use (LuckPerms, EssentialsPlus and others): the more is translated, the more Portuguese in the console.

## Installation

1. Stop the server.
2. Copy `ImperiumCore-1.5.0.jar` (or newer) into the `mods/` folder. Idioma already comes inside it.
   - **Coming from 1.1.3 or older:** remove `ImperiumIdioma-*.jar` from `mods/`. If it stays, the module waits turned off; `/imperiumcore status` shows the state.
3. Start the server and check the log for the lines "Console em português" and "Texto fixo do servidor em português".

## How to translate

The plugin has no texts of its own to translate: it applies the **pt-BR that the game and mods already ship**. To improve a mod's translation, edit that mod's pt-BR language file. The fixed-phrase table (`textos-fixos.tsv`) ships inside the jar; suggestions for new phrases or fixes can be sent in the project page comments.

## Audit and logs

The plugin performs no player actions, so it writes no audit entries. In the server log it reports, on each application, how many texts were replaced, how many keys had no pt-BR and how many keys from bilingual plugins were kept in English. Failures (internal fields not found, event unavailable) show up as warnings with the cause.

## FAQ

**Does it change game files?** No. Everything is done in memory; to undo it, turn off the module (`modulos.idioma.ligado: false`) and restart.

**Will players with an English client see Portuguese?** Yes, in the messages the server sends from base-game keys and from mods without their own English. It is an accepted side effect: the plugin is made for Brazilian servers. Bilingual Imperium plugins stay in English for those players.

**Some messages are still in English.** They are texts without a pt-BR translation (the log says how many), technical log lines (intentionally not translated) or bilingual plugin descriptions kept in English.

**Do I need ImperiumCore?** Yes, since 1.1.4: Idioma comes inside Core 1.5.0.

**Can I put the console in another language (Spanish, for example)?** Not in this version: the source is fixed to pt-BR.

## Version history
- **1.1.5** (2026-12-26) — pt-PT and variants get pt-BR; a phrase with a wrong placeholder stays in English and, if everything fails, it goes back to English without stopping the server; `correcoes.lang`; `/imperiumidioma status|auditar|recarregar` and the Tradução screen.
- **1.1.4** (2026-12-26) — becomes a module of ImperiumCore 1.5.0; same behavior.
- **1.1.3** (2026-12-23) — rebuilt with the licence notice (`LICENSE.txt`) inside the jar; same code as 1.1.2.

- **1.1.2** (12/23/2026) — plugin description revised; nothing changes in how it works.
- **1.1.1** — bilingual Imperium plugins keep their own English (not overwritten by pt-BR).
- **1.1.0** — translation of the server's fixed text (command help, examples, argument errors) in console and chat; "Dobro" → "Decimal" fix.
- **1.0.0** — console in Portuguese: pt-BR copied over en-US in memory, re-applied at boot and when messages change.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumFiltro/icone.png" alt="" width="32"> | [ImperiumFiltro](../ImperiumFiltro/README.en.md) | Migrated: now ships inside ImperiumCore. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.en.md) | Live-data holograms and server guide. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.en.md) | Migrated: now ships inside ImperiumRegistro. |
