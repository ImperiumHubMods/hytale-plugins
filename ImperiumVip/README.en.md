<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumVip — time-limited VIP Pass on LuckPerms, reminders, bonus, chat tag and reserved slots

> Version 1.2.2 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Turns a LuckPerms group (default `vip`) into a **time-limited VIP Pass**. Giving the Pass again **adds** the days to the existing expiry; when it runs out, LuckPerms removes the group and the perks (the permissions living in the group) disappear by themselves. Works with the player offline.

The player checks their status with `/vip`: until when the Pass lasts, how many days are left and the list of perks. They get reminders a few days before it ends (3 and 1 day by default) and when it ends, with an on-screen title. Each Pass received triggers a **welcome bonus** (configurable console commands); if the player is offline, the bonus is kept for their next login.

In chat, the `imperiumvip` PlaceholderAPI expansion adds a **VIP tag** and a message color. When the server is almost full, the last slots are **reserved** for VIPs and staff.

## Features
- Expiry via a LuckPerms temporary node (adds up on repurchase); a VIP given by hand without expiry is treated as permanent and left alone.
- Day caps per command and accumulated (guards against typos).
- **Never twice:** each give, take and bonus is an ImperiumCore single operation; the same `loja-…` order never adds twice and the same `estorno-…` never takes twice.
- Bonus on receipt (online right away, offline on next login); a refund cancels a bonus not yet delivered.
- Reminders before expiry and on expiry, with an on-screen title; commands on expiry (optional).
- Placeholders: `%imperiumvip_tag%`, `%imperiumvip_cor%`, `%imperiumvip_ativo%`, `%imperiumvip_dias%`, `%imperiumvip_ate%`.
- Reserved slots checked before the player joins.
- Per-player history (who gave/took, days, reason).
- Public API (`br.com.imperiumhub.vip.ApiVip.expira(uuid)` / `ativo(uuid)`) for other plugins.

## Screens
- **`/vip`** opens the Pass screen: status (active until when, days left, permanent or no Pass), the perks and a **"Show store link"** button (sends a clickable link in chat). `/vip vantagens` stays in chat.
- **`/vipadm`** (staff) opens the panel: active VIPs, pick a player (online or by nick), view status and history, and **Give** (7/30/90 days), **Take** (7/30 days) or **Remove** — with a mandatory reason and confirmation; **Health** tab (audit log status, pending items and latest errors).
- **With ImperiumEssentials:** Realm Menu (`/painel`) › **My profile › VIP pass** and **Staff › VIP pass (staff)**; the player card shows the Pass days and gets an "expires in N d" badge in the last week; screens get **Back** and **Realm Menu**.
- `"tela": false` in the config switches back to chat text.

## Commands
### Players (free)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /vip (alias `/passevip`) | `/vip` | Your Pass status and perks | none | Screen |
| /vip vantagens | `/vip vantagens` | Just the perk list | none | Chat |

### Administration (`imperiumvip.admin`; the console can do everything)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| vipadm | `/vipadm` | Opens the staff panel | imperiumvip.admin | Screen |
| status | `/vipadm status` | Plugin summary | imperiumvip.admin | Chat |
| recarregar | `/vipadm recarregar` | Reloads config and texts | imperiumvip.admin | Chat |
| saude | `/vipadm saude` | Audit log, pending operations and latest warnings/errors | imperiumvip.admin | Chat |
| lista | `/vipadm lista` | Lists VIPs (up to 30) | imperiumvip.admin | Chat |
| ver | `/vipadm ver <nick>` | Status, grants, pending bonus and latest events | imperiumvip.admin | Chat |
| dar | `/vipadm dar <nick> <days> <reason>` | Adds days to the Pass (a reason starting with `loja` gives the bonus) | imperiumvip.admin | Chat |
| tirar | `/vipadm tirar <nick> <days> <reason>` | Takes days from the Pass | imperiumvip.admin | Chat |
| remover | `/vipadm remover <nick>` | Removes the time-limited Pass | imperiumvip.admin | Chat |

`<nick>` also accepts the UUID. `<reason>` has no spaces, only `A–Z a–z 0–9 _ . -`, up to 60 characters. An external store can deliver through the console with `vipadm dar {uuid} {days} loja-{order}` (and refund with `vipadm tirar … estorno-{order}`).

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumvip.admin` | Administrators | All of `/vipadm` |
| `imperiumvip.vaga` | VIP group and staff | Use the reserved slots (node configurable in `vagas.permissao`) |

The Pass itself is the **LuckPerms group** (`group.vip` by default), given by the plugin with an expiry: put the perk permissions in it.

## Configuration
File: `mods/ImperiumHub_ImperiumVip/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `idiomaDoJogador` | `true` | Each player sees their own game language; `false` = everyone in `idioma` |
| `prefixo` | `&8[&e✦ VIP&8] &r` | Message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for dates — **set your server's time zone** |
| `grupo` | `vip` | LuckPerms group that is the Pass |
| `loja` | author's store address | Address shown in `/vip` and in the server-full message — **replace with yours** (see below) |
| `tela` | `true` | `/vip` and `/vipadm` open the screen; `false` = chat text |
| `diasMaxPorComando` | `400` | Day cap per command (1–3650) |
| `diasMaxAcumulado` | `1100` | Accumulated expiry cap |
| `avisarDiasAntes` | `[3, 1]` | Days before expiry to remind (1–60) |
| `minutosVerificar` | `5` | Check interval (1–60; restart only) |
| `comandosAoReceber` | `lootbox givekey {nick} lendaria 1` | Console commands when receiving the Pass (`{nick}`, `{uuid}`) |
| `comandosAoTerminar` | empty | Console commands when the Pass ends |
| `vagas.ativo` | `true` | Turns reserved slots on |
| `vagas.reservadas` | `5` | Slots of the server maximum only for VIP/staff (0–50) |
| `vagas.permissao` | `imperiumvip.vaga` | Node that can also use the reserved slots |
| `chat.tag` | `<#FFD700><bold>[✦ VIP]</bold></#FFD700> ` | Value of `%imperiumvip_tag%` |
| `chat.corVip` | `#FFF3B0` | Value of `%imperiumvip_cor%` for VIPs |
| `chat.corNormal` | `#AAAAAA` | Value of `%imperiumvip_cor%` for others |
| `vantagens` | list of texts | Perk texts in `/vip` — **adjust to what your VIP group gives** |

**Before opening your server, change these defaults (they came from the author's server):**
- `loja` — the default points to the author's website store. Put your store address (without `https://`) or leave it empty.
- `vantagens` — the default list describes the author's server perks (VIP kit, Realm Pass, flasks, grave, Discord role…). Rewrite it with what your `vip` group really gives.
- `comandosAoReceber` — the default gives 1 `lendaria` Better LootBox key; change it to your crate or empty it.
- Server-full text — in this version the `vagas.cheio` message names the author's server. Edit that key in `mods/ImperiumHub_ImperiumVip/idiomas/pt-BR.lang` and `en-US.lang`, then run `/vipadm recarregar`.

Data: `dados/vip.json` (with `.bak`; an unreadable file is never overwritten). The source of truth for expiry is always LuckPerms. Reload: `/vipadm recarregar`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every option in `config.json` can be edited from the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`), checked by the plugin's own config class, with a `.bak` copy, automatic reload and an audit entry. Options that run commands or grant access (`comandosAoReceber`, `comandosAoTerminar`, `grupo`, `vagas.permissao`) only change with `imperiumcore.config.comandos`; `minutosVerificar` only applies after a restart. The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree`, web editor), with autocomplete through `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/vipadm recarregar`.

## Database (optional)
- **No database (files only):** everything works — expiry (in LuckPerms), reminders, bonus, tag, slots, screens and audit. `dados/vip.json` is the source of truth for history.
- **With a MariaDB/MySQL database** (ImperiumCore 1.2.1+ mirror): table `vip_espelho` with each player's record (seen expiry, reminders, pending bonus, history), for a website or panel to read. Only changes are written; if the database is down, pending data is resent when it comes back.
- **Factory default:** the mirror uses `mods/ImperiumHub_ImperiumCore/espelho.json`; without that file (and without a configured ImperiumPonte) there is **no database**. To turn it off for good: `"ligado": false` in `espelho.json`.
- The table must be created first with the author's `espelho.sql` script (adjust database name and user to your server).

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.2+** (1.4+ for the Settings screen).
- **LuckPerms** — declared optional in the manifest, but **required in practice**: the Pass lives there; without it the Pass can't be given or taken.

**Integrates with (optional — works without them)**
- **PlaceholderAPI** — VIP tag and color in the chat of any plugin that resolves placeholders.
- **EssentialsPlus** — chat format with the VIP placeholders.
- **ImperiumEssentials** — Pass in the Realm Menu (My profile and Staff), days on the player card, expiry badge and Back/Realm Menu navigation.
- **Better LootBox** — welcome key of the default bonus.
- **ImperiumPonte** — automatic delivery of web store purchases through the console (`vipadm dar … loja-<order>`).

**Recommended**
- LuckPerms + PlaceholderAPI; ImperiumEssentials for the unified menu.

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.3.2+), LuckPerms and `ImperiumVip-1.2.2.jar` in `mods/` (PlaceholderAPI if you want the chat tag).
3. Create the `vip` group in LuckPerms with the perk permissions; give `imperiumvip.vaga` to `vip` and to staff.
4. Put `%imperiumvip_tag%` in the chat format (e.g. EssentialsPlus).
5. Start the server, adjust `loja`, `vantagens` and `comandosAoReceber` in `config.json` and run `/vipadm recarregar`.

Uninstall: remove the jar **and** the placeholders from the chat format (otherwise they show raw). Expiries already given stay in LuckPerms until they run out.

## How to translate
Texts live in `Server/Languages/<language>/imperiumvip.lang` inside the jar (pt-BR default, en-US **complete**) and are copied to `mods/ImperiumHub_ImperiumVip/idiomas/`, where you can edit them (missing keys come from the jar). Each player sees their own game language: pt* → pt-BR, en* → en-US, and also community languages (e.g. es-ES) without recompiling.

New language, step by step (permission `imperiumcore.admin`):
1. `/imperiumcore idioma exportar ImperiumVip` — writes `idiomas/_modelo.lang` with every key.
2. Copy it to `mods/ImperiumHub_ImperiumVip/idiomas/<code>.lang` (e.g. `es-ES.lang`) and translate what comes after `=`, keeping `{{placeholders}}`, `&` codes and `\n`.
3. `/imperiumcore idioma conferir ImperiumVip es-ES` — shows missing/extra keys and mismatched placeholders.
4. Restart the server. Limit: command descriptions in `/help` only exist in pt-BR and en-US.

## Audit and logs
Everything goes to the **ImperiumCore central audit** (append-only journal with a hash chain; view with `/auditoria`):

| Type | When | What it stores |
|---|---|---|
| `vip.dar` / `vip.tirar` | giving/taking days (screen, command, console or store) | who, target uuid+nick, days, reason, group, expiry before/after, operation id; refusals with the reason |
| `vip.remover` | removing the Pass | who, target, previous expiry, cancelled bonuses |
| `vip.expirar` | the expiry ran out (online or offline) | target, commands run on expiry |
| `vip.bonus` | welcome bonus delivered | target, bonus number, commands, operation id |
| `admin.recarregar`, `admin.painel.abrir`, `admin.saude.ver` | staff actions | who and where |
| `operacao.retomar` | check after a crash | decision (done / undone / staff) |

- **Never twice (single operation):** each give, take and bonus records "pending" before touching LuckPerms and "done" afterwards. The LuckPerms write carries an operation mark, which is the proof used to finish after a failure or crash; without certainty, the operation stays pending for staff in `/auditoria` › Operations. Double clicks, two admins, a resending queue or a crash midway never deliver twice.
- **Safe mode:** if the audit log stops writing, anything that CREATES value (giving/extending the Pass, bonus) is refused with a notice; anything that REMOVES a benefit (expiry, refund) always applies and is recorded.
- **Technical log:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumVip/YYYY-MM-DD.jsonl`, with the operation id.
- **Health tab** of `/vipadm` (and `/vipadm saude`): log working or safe mode, queue, database, pending items and latest warnings/errors — details only with `imperiumcore.auditoria`.

## FAQ
- **I bought again, did I lose my days?** No: new days add to the current expiry.
- **I got the Pass while offline. What about the bonus?** It's kept and delivered on your next login.
- **The server was full and I got in.** With an active Pass (or `imperiumvip.vaga`) you use the reserved slots.
- **I gave VIP with `lp ... parent add vip` and the plugin says "permanent".** Without an expiry, the plugin leaves it alone.
- **Did the store deliver the same order twice?** It doesn't add up: the same `loja-<order>` answers "already delivered".
- **Two admins clicked "Give 30 days" at the same time.** Only one counts; the repeat answers "repeated request — nothing changed". To give again on purpose, change the reason or wait ~2 minutes.
- **"Audit log unavailable: action blocked".** That's ImperiumCore safe mode: giving the Pass and the bonus are blocked until the log comes back (see the Health tab).

## Version history
- **1.2.3** (23/12/2026) — neutral texts and defaults (no name, website or store of the original server — yours goes in the config and in `idiomas/`).
- **1.2.2** (2026-12-23) — `config.json` editable from the ImperiumCore 1.4+ Settings screen.
- **1.2.1** (2026-12-23) — security review: LuckPerms operation mark never erased, undo only with proof, bonus only leaves the queue once the operation is done; requires ImperiumCore 1.3.2+.
- **1.2.0** (2026-12-23) — ImperiumCore central audit, single operation on give/take/bonus, safe mode, community languages, Health tab.
- **1.1.0** (2026-12-23) — `/vip` and `/vipadm` screens, Realm Menu entry, two languages, nick autocomplete.
- **1.0.2** (2026-12-22) — optional database mirror (`vip_espelho`).
- **1.0.1** (2026-12-22) — fixes from an independent security review.
- **1.0.0** (2026-12-22) — first version: time-limited VIP Pass on LuckPerms, reminders, bonus, tag and slots.

## License
All rights reserved. Free to use on any server (including monetized servers); reselling, re-uploading or redistributing the plugin, modified or not, is not allowed. See LICENSE in LICENCA.md.
