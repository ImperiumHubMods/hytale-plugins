![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumVip-1.2.4)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumvip)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumVip — time-limited VIP Pass on LuckPerms, reminders, bonus, chat tag and reserved slots

> Version 1.2.4 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Turns a LuckPerms group (default `vip`) into a **time-limited VIP Pass**. Giving the Pass again **adds** the days to the existing
expiry; when it runs out, LuckPerms removes the group and the perks (the permissions living in the group) disappear by themselves.
Works with the player offline.

The player checks their status with `/vip`: until when the Pass lasts, how many days are left and the list of perks. They get
reminders a few days before it ends (3 and 1 day by default) and when it ends, with an on-screen title. Each Pass coming from a
purchase (reason `loja-…`) triggers a **welcome bonus** (configurable console commands); if the player is offline, the bonus is kept
for their next login.

In chat, the `imperiumvip` PlaceholderAPI expansion adds a **VIP tag** and a message color. When the server is almost full, the last
slots are **reserved** for VIPs and staff.

## Features
- Expiry through a LuckPerms temporary node (adds up when given again); a VIP given by hand without expiry is treated as permanent and
  left alone.
- Day caps per command and accumulated (protects against typos).
- **Never twice:** every give, take and bonus is an ImperiumCore single-use operation, with a mark written in LuckPerms itself; the
  same `loja-…` order never adds twice and the same `estorno-…` refund never takes twice.
- Bonus on receipt (online right away, offline at next login); a refund cancels a bonus that has not been delivered yet.
- Reminders before and on expiry, with an on-screen title; commands on expiry (optional).
- Placeholders: `%imperiumvip_tag%`, `%imperiumvip_cor%`, `%imperiumvip_ativo%`, `%imperiumvip_dias%`, `%imperiumvip_ate%`.
- Reserved slots, decided before the player joins.
- Per-player history (who gave/took, days, reason).
- Public API (`br.com.imperiumhub.vip.ApiVip.expira(uuid)` / `ativo(uuid)`) for other plugins.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- `/vip` — **VIP Pass**: status (active until when, days left, permanent or no Pass), the perks and a **Show store link** button
  (sends the link in chat; only shown when `loja` is filled in). `/vip vantagens` stays in chat.
- `/vipadm` — **staff panel**, with the **Players** tab (active VIPs, pick a player online or by nick, status and history; **Give**
  7/30/90 days, **Take** 7/30 days or **Remove**, with a mandatory reason and confirmation) and the **Health** tab (audit log, pending
  operations and latest warnings/errors; details only with `imperiumcore.auditoria`).

Path in the **Realm Menu** (with ImperiumEssentials): **My profile › VIP pass** and **Staff › VIP pass (staff)**. The player card shows
the Pass days and gets an "ends in N d" badge in the last week.

The screens follow the standard Imperium screen layout: path at the top, tabs, **Back**, **Back to menu** (only with ImperiumEssentials)
and **Close**; dangerous actions ask **Confirm/Cancel**. A screen calls the same service as the command and uses the viewer's game
language. `"tela": false` in the config switches back to chat text.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /vip (alias `/passevip`) | `/vip` | Your Pass status and perks | none | Screen |
| vantagens | `/vip vantagens` | Only the perk list | none | Chat |

### Administration (`imperiumvip.admin`; the console can do everything)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /vipadm | `/vipadm` | Opens the staff panel | `imperiumvip.admin` | Screen |
| status | `/vipadm status` | Plugin summary | `imperiumvip.admin` | Chat |
| recarregar | `/vipadm recarregar` | Reloads config and texts | `imperiumvip.admin` | Chat |
| saude | `/vipadm saude` | Audit log, pending operations and latest warnings/errors | `imperiumvip.admin` | Chat |
| lista | `/vipadm lista` | Lists VIPs (up to 30) | `imperiumvip.admin` | Chat |
| ver | `/vipadm ver <nick>` | Status, grants, pending bonus and latest events | `imperiumvip.admin` | Chat |
| dar | `/vipadm dar <nick> <days> <reason>` | Adds days to the Pass (a reason starting with `loja` gives the bonus) | `imperiumvip.admin` | Chat |
| tirar | `/vipadm tirar <nick> <days> <reason>` | Takes days from the Pass | `imperiumvip.admin` | Chat |
| remover | `/vipadm remover <nick>` | Removes the timed Pass (cancels pending bonuses) | `imperiumvip.admin` | Chat |

`<nick>` also accepts the UUID. `<reason>` without spaces, only `A–Z a–z 0–9 _ . -`, up to 60 characters. An external store can
deliver through the console with `vipadm dar {uuid} {days} loja-{order}` and refund with `vipadm tirar {uuid} {days} estorno-{order}`;
if delivery fails (LuckPerms missing, cap, permanent VIP), the command ends with an error so the store queue can retry.

## Permissions
| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumvip.admin` | Administrators | All of `/vipadm` |
| `imperiumvip.vaga` | VIP group and staff | Use the reserved slots (node configurable in `vagas.permissao`) |

The Pass itself is the **LuckPerms group** (`vip` by default), given by the plugin with an expiry: put the perk permissions in it.

## Configuration
File: `mods/ImperiumHub_ImperiumVip/config.json`. Reload: `/vipadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `idiomaDoJogador` | `true` | Each player sees their own game language; `false` = everyone in `idioma` |
| `prefixo` | `&8[&e✦ VIP&8] &r` | Message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for dates — set your server's time zone |
| `grupo` | `vip` | LuckPerms group that is the Pass |
| `loja` | empty | Your store address (without `https://`), shown in `/vip`, in reminders and in the server-full message |
| `tela` | `true` | `/vip` and `/vipadm` open the screen; `false` = chat text |
| `diasMaxPorComando` | `400` | Day cap per command (1–3650) |
| `diasMaxAcumulado` | `1100` | Accumulated expiry cap (at least the per-command cap; up to 36500) |
| `avisarDiasAntes` | `[3, 1]` | Days before the end when it reminds (1–60) |
| `minutosVerificar` | `5` | Interval for checking online VIPs (1–60; only changes on restart) |
| `comandosAoReceber` | empty (example: `lootbox givekey {nick} lendaria 1`) | Console commands for each purchased Pass (`{nick}`, `{uuid}`) |
| `comandosAoTerminar` | empty | Console commands when the Pass ends |
| `vagas.ativo` | `true` | Turns reserved slots on |
| `vagas.reservadas` | `5` | Slots of the server maximum kept for VIP/staff (0–50) |
| `vagas.permissao` | `imperiumvip.vaga` | Node that can also use the reserved slots |
| `chat.tag` | `<#FFD700><bold>[✦ VIP]</bold></#FFD700> ` | Value of `%imperiumvip_tag%` |
| `chat.corVip` | `#FFF3B0` | Value of `%imperiumvip_cor%` for VIPs |
| `chat.corNormal` | `#AAAAAA` | Value of `%imperiumvip_cor%` for everyone else |
| `vantagens` | sample list | Perk text shown in `/vip` |

**Adjust before opening the server:**
- `loja` — set your store address or leave it empty (then the link is not shown).
- `vantagens` — the factory list is only a generic sample (tag, reserved slot). Rewrite it with what your `vip` group
  really gives.
- `comandosAoReceber` — empty by default (1.2.4); example: `lootbox givekey {nick} lendaria 1` gives 1 Better LootBox key.

Data: `dados/vip.json` (with `.bak`; an unreadable file is never overwritten). The source of truth for the expiry is always LuckPerms.
Texts: `idiomas/pt-BR.lang` and `idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game on the **Realm Menu › Staff › Settings** screen
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
config class itself, the previous file becomes `.bak`, the plugin reloads right away and every change goes to the audit log. Options that
run commands or grant access (`comandosAoReceber`, `comandosAoTerminar`, `grupo`, `vagas.permissao`) only change with
`imperiumcore.config.comandos`; `minutosVerificar` only applies after a restart.

This plugin's permissions show up in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumvip`, web editor), with autocomplete through `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/vipadm recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes:
- **No database (factory default):** everything lives in files (`dados/vip.json`) and the expiry in LuckPerms. Pass, reminders, bonus,
  tag, slots, screens and audit work normally.
- **With a MariaDB/MySQL database:** ImperiumCore copies (mirrors) each player's record (last seen expiry, reminders, pending bonuses,
  history) to the `vip_espelho` table, for a website, panel or backup. The **file stays the source of truth**: the game never depends on
  the database. Only what changed is written; if the database goes down, pending rows are resent automatically when it comes back.

To turn it on: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `"ligado": true`, `"segundos"` and the `"banco"` block (`host`,
`porta`, `base`, `usuario`, `senha`) and create the table in your database (the plugin does not create it by itself):

```sql
CREATE TABLE IF NOT EXISTS vip_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To turn it off: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.2` (1.4+ for the settings panel).
- **LuckPerms** — declared optional, but **needed in practice**: the Pass lives there; without it the Pass cannot be given or taken.

**Integrates with (optional — works without)**
- **ImperiumEssentials** — Pass in the Realm Menu (My profile and Staff), days on the player card, expiry badge and **Back to menu** on
  the screens.
- **PlaceholderAPI** — VIP tag and color in the chat of any plugin that resolves placeholders.
- **EssentialsPlus** — chat format with the VIP placeholders.
- **Better LootBox** — key for the default welcome bonus.

**Recommended**
- LuckPerms + PlaceholderAPI · a store that runs console commands to deliver the Pass automatically · ImperiumTumulo (home chest as a
  VIP perk).

## Do not use with

No known conflicts with third-party mods as of this version. Found one? Open an issue on GitHub.

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.3.2+), LuckPerms and `ImperiumVip-1.2.3.jar` in `mods/` (PlaceholderAPI if you want the chat tag).
3. Create the `vip` group in LuckPerms with the perk permissions; give `imperiumvip.vaga` to `vip` and staff, and `imperiumvip.admin` to
   staff.
4. Put `%imperiumvip_tag%` in the chat format (e.g. EssentialsPlus).
5. Start the server and adjust `loja`, `vantagens` and `comandosAoReceber` on the Settings screen (Core 1.4+) or in `config.json` +
   `/vipadm recarregar`.

Undo: remove the jar **and** the placeholders from the chat format (otherwise they show raw). Expiries already given stay in LuckPerms
until they end (`lp user <nick> parent removetemp vip` to remove earlier).

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` is complete. On first start the plugin copies both to `mods/ImperiumHub_ImperiumVip/idiomas/`; edit the copy and use
`/vipadm recarregar`. A missing key falls back to the original file. Screens, replies and reminders follow the recipient's game language
(pt → pt-BR, en → en-US). Other languages without recompiling (ImperiumCore 1.3.1+): `/imperiumcore idioma exportar ImperiumVip` → copy
`idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` → `/imperiumcore idioma conferir ImperiumVip <code>` →
restart. Command descriptions in `/help` only exist in pt-BR and en-US.

## Audit and logs
The Pass writes to the **ImperiumCore central audit** (append-only journal with a hash chain; browse with `/auditoria`, Realm Menu ›
Staff):
- `vip.dar` / `vip.tirar` — who (screen, command, console or store), target, days, reason, group, expiry before/after, operation id;
  refusals with the reason.
- `vip.remover` (expiry before, cancelled bonuses), `vip.expirar` (online or offline, commands on expiry), `vip.bonus` (bonus number,
  commands, operation id).
- Staff: `admin.recarregar`, `admin.painel.abrir`, `admin.saude.ver`; `operacao.retomar` when checking after a crash.

**Nothing delivered twice:** every give, take and bonus is a Core single-use operation, recorded as pending **before** LuckPerms is
touched. The LuckPerms write carries an operation mark, which is the proof used to finish after a failure or crash; without certainty,
the operation stays **pending for staff** in `/auditoria` › Operations — never repeated or undone by itself. A double click, two admins
at once or the store queue resending answer "repeated request — nothing changed". To give again on purpose, change the reason or wait
about 2 minutes.

**Safe mode:** if the audit journal stops writing, whatever creates value (giving/extending the Pass, bonus) is refused, with a warning to
the requester and to staff; whatever removes a benefit (Pass expiry, refund) always applies and is recorded.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumVip/YYYY-MM-DD.jsonl`, with the operation id. A
bonus command that timed out shows as `[INCERTO] … — confira à mão` (check by hand) and is never repeated.

## FAQ
- **I bought again — did I lose the days I had?** No: the new days are added to the current expiry.
- **I got the Pass while offline. What about the bonus?** It is kept and delivered at your next login.
- **Staff gave me the Pass and no bonus came.** The bonus only comes with a reason starting with `loja` (purchase).
- **The server was full and I got in.** With an active Pass (or `imperiumvip.vaga`) you use the reserved slots.
- **I gave VIP with `lp ... parent add vip` and the plugin says "permanent".** Without an expiry, the plugin leaves it alone.
- **Did the store deliver the same order twice?** It does not add up: the same `loja-<order>` answers "already delivered".
- **"Audit log unavailable: action blocked".** That is ImperiumCore safe mode: giving the Pass and the bonus are blocked until the log is
  back (see the Health tab).
- **Chat shows a raw `%imperiumvip_tag%`.** PlaceholderAPI is missing, or the jar was removed without cleaning the chat format.

## Version history
- **1.2.4** (2026-12-23) — ImperiumCore 1.4.4 currency; admin status, reload and list in both languages; generic sample `vantagens` and empty `comandosAoReceber` by default.
- **1.2.3** (2026-12-23) — neutral default texts and values: `loja` empty by default and server-full message without the origin
  server's name.
- **1.2.2** — options editable in the ImperiumCore 1.4+ settings panel.
- **1.2.1** — security review: the operation mark in LuckPerms is never deleted, undo only with proof, the bonus only leaves the queue
  once the operation is done; requires ImperiumCore 1.3.2+.
- **1.2.0** — ImperiumCore central audit, single-use operation on give/take/bonus, safe mode, community languages, technical log and
  Health tab.
- **1.1.0** — `/vip` and `/vipadm` screens, Realm Menu entry, pt-BR and en-US texts, nick autocomplete.
- **1.0.1–1.0.2** — security review fixes (a store order never adds twice) and optional database mirror.
- **1.0.0** — first version.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and
translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository
(github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.en.md) | Player bank with statement and daily interest. |
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.en.md) | Migrated: now ships inside ImperiumPortal. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.en.md) | Essential commands: economy, homes, warps, kits, punishments. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.en.md) | Special owner-bound VIP items. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.en.md) | Extra options for claims (SimpleClaims). |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.en.md) | Rewards for server list votes. |
