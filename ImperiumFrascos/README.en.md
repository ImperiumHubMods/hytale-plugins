![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumFrascos-1.2.5)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumfrascos)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumFrascos — experience flasks for MMOSkillTree

> Version 1.2.5 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Hytale has no "spendable" XP bar. ImperiumFrascos uses the per-skill XP of the **MMOSkillTree** mod (Mining, Swords, Smithing, Building…) and lets players **store XP from one skill in a flask and pour it into another**. Someone who levelled Building by accident, for example, can move part of it to Swords.

To keep it from becoming a shortcut, there are rules: part of the XP evaporates when filling, filling costs money, the flask has a maximum capacity, there is a daily limit and nothing goes past the target skill's maximum level.

Every operation shows a **full preview** (XP out and in, level before and after, evaporation, cost and balance) and only happens after confirmation. Nothing is charged without your confirmation, and if the mod refuses the XP change the money is refunded.

## Features
- Own screen: skill list with level and XP, Fill/Pour buttons, quick amounts or a typed value, preview and confirmation.
- Amount in XP (`5000`), percentage (`25%`), levels (`3n`) or `tudo` (all).
- Skill by display name or by the mod's id (`mineracao`, `MINING`).
- Evaporation, fixed cost + cost per thousand XP, pouring cost, capacity, daily limit and minimum level kept — all configurable.
- Bigger flask for players with a permission (e.g. VIP).
- Respects MMOSkillTree's per-permission level cap; level rewards are never repeated.
- On-screen admin panel: status, reload, view a player's flask and give/take XP.
- Single-use operations with audit: double clicks, two admins or a server crash never deliver twice.

## Screens
- **Experience Flasks** (`/frascos`, or Kingdom Menu › Character › Experience Flasks): skills with level/XP and **Fill/Pour** → amount (shortcuts or typed value) → preview → **Confirm** (confirmation box; money only leaves on Yes).
- **Flasks (admin)** (`/frascosadm`, or Kingdom Menu › Staff › Flasks (admin), with `imperiumfrascos.admin`): status, reload, view a player's flask and give/take XP (with confirmation). The player is picked from a list of who is online.

All screens follow the standard Imperium screen layout: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu** (only with ImperiumEssentials) and **Close**. Actions that spend money or affect another player ask for **confirmation** on the screen itself, and the confirmation runs exactly what it showed. The screen uses the game language of whoever is viewing it. Permissions are the same as the commands — the screen never grants more. The console still gets text.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/frascos` | `/frascos` | Opens the flasks screen | free | Screen |
| `/frascos ver` | `/frascos ver` | Shows XP in the flask, capacity and how much you filled today | free | Chat |
| `/frascos encher` | `/frascos encher <skill> <amount>` | Preview of taking XP from the skill into the flask | free | Chat |
| `/frascos despejar` | `/frascos despejar <skill> <amount>` | Preview of moving XP from the flask into the skill | free | Chat |
| `/frascos confirmar` | `/frascos confirmar` | Confirms the pending preview | free | Chat |
| `/frascos cancelar` | `/frascos cancelar` | Cancels the pending preview | free | Chat |

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| `/frascosadm` | `/frascosadm` | Opens the Admin tab of the screen | `imperiumfrascos.admin` | Screen |
| `/frascosadm status` | `/frascosadm status` | Summary (MMOSkillTree, economy, rules) | `imperiumfrascos.admin` | Chat |
| `/frascosadm recarregar` | `/frascosadm recarregar` | Reloads config and languages | `imperiumfrascos.admin` | Chat |
| `/frascosadm ver` | `/frascosadm ver <nick>` | A player's flask (XP, today, totals, operations) | `imperiumfrascos.admin` | Chat |
| `/frascosadm dar` | `/frascosadm dar <nick> <xp>` | Adds XP to the player's flask | `imperiumfrascos.admin` | Chat |
| `/frascosadm tirar` | `/frascosadm tirar <nick> <xp>` | Removes XP from the player's flask | `imperiumfrascos.admin` | Chat |

From the console, `/frascos` shows the summary. In `ver`, `dar` and `tirar`, `<nick>` also accepts the player's UUID, and Tab suggests online nicks.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumfrascos.admin` | Administration | `/frascosadm` (screen and all subcommands) and the Flasks (admin) entry in the Kingdom Menu |
| `imperiumfrascos.capacidade.vip` | VIP | Uses `capacidadeVip` instead of `capacidade` (the node name can be changed in `permissaoCapacidadeVip`) |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus vanish) in pick lists and nick suggestions |

Player commands (`/frascos …`) are free for everyone.

## Configuration
File: `mods/ImperiumHub_ImperiumFrascos/config.json`

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language for messages |
| `prefixo` | `&8[&bFrascos&8] &r` | Chat prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone used to reset the daily limit (change it to your server's time zone) |
| `evaporacao` | `0.20` | Fraction that evaporates when filling (0–0.9) |
| `custoFixo` | `500` | Fixed cost to fill |
| `custoPorMilXp` | `2` | Extra cost per thousand XP taken |
| `custoDespejar` | `0` | Cost to pour (0 = free) |
| `capacidade` | `2000000` | Maximum XP in the flask (minimum 1,000) |
| `permissaoCapacidadeVip` | `imperiumfrascos.capacidade.vip` | Permission for the bigger flask |
| `capacidadeVip` | `5000000` | Capacity with the permission above (never lower than `capacidade`) |
| `limiteEncherDia` | `1000000` | XP each player can take per day (0 = no limit) |
| `nivelMinimoQueFica` | `1` | A skill never drops below this level |
| `minimoXp` | `100` | Minimum XP per operation |
| `bloqueadas` | `[]` | Skill ids that cannot use the flask |
| `segundosConfirmar` | `30` | Confirmation window in seconds (5–300) |
| `nomes` | 25 skills (`MINING` → `Mineração`…) | Display name of each MMOSkillTree id |

With zero cost (`custoFixo`, `custoPorMilXp` and `custoDespejar` at 0) the plugin needs no economy.

Data: `mods/ImperiumHub_ImperiumFrascos/dados/frascos.json` (with a `.bak` copy; if it becomes unreadable, flasks are locked and nothing is overwritten) and `frascos.log` (plain-text log).
Reload: `/frascosadm recarregar`.

## Settings panel (ImperiumCore 1.4+)
ImperiumFrascos registers its config class in the ImperiumCore panel. With **ImperiumCore 1.4+**, every option in `config.json` can be edited from the **Kingdom Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the config class range, the previous file becomes `.bak`, the plugin reloads immediately and the change goes to the audit log. The `permissaoCapacidadeVip` option affects access and can only be changed by someone who also has `imperiumcore.config.comandos`; the `nomes` map is shown read-only.

The plugin's permissions show up in the `/permissoes` catalog and in LuckPerms (`/lp tree imperiumfrascos`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/frascosadm recarregar` (the plugin works the same and only logs that the screen is unavailable).

## Database (optional)
ImperiumFrascos works in two modes:
- **Without a database (factory default):** everything is stored in JSON files in the plugin folder; the audit trail stays in the ImperiumCore local journal. All features work.
- **With a MariaDB/MySQL database:** the plugin copies (mirrors) each player's flask (stored XP and counters, type `frasco`) to the `frascos_espelho` table — useful for websites, dashboards and backups. The **file remains the source of truth**: the game never depends on the database. Only changes are written; whatever disappears from the file is deleted from the database. Database down: the game keeps running and pending changes are resent automatically when it comes back.

The mirror **only turns on** if the file `mods/ImperiumHub_ImperiumCore/espelho.json` exists with the connection details (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Without that file, data stays on disk only; `"ligado": false` turns it off. The startup log says whether the mirror is on. The plugin does not create the table by itself; create it in your database:

```sql
CREATE TABLE IF NOT EXISTS frascos_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the settings panel).
- **MMOSkillTree** — declared optional in the manifest, but without it the plugin starts, logs a warning and flasks are unavailable: in practice it is required.

**Integrates with (optional — works without them)**
- **VaultUnlocked** (with an economy plugin) — charges the fill/pour cost. Without it, operations with a cost are refused; with zero cost, everything works.
- **ImperiumEssentials 1.4.2+** — shows up in the Kingdom Menu (Character category; the admin part under Staff) and the screen gets **Back to menu**. When it is the economy provider (1.4.3+), charge refusals come with a reason and are told apart from uncertain answers.
- **EssentialsPlus** — invisible players (`/vanish`) do not show up in pick lists or nick suggestions for anyone without `imperium.ver-invisiveis`. It is not called for anything else.
- **LuckPerms** — declared only for load order; permissions work with any permission system. With Core 1.4+, the nodes show up in `/lp tree` and in the web editor.

**Recommended**
- **ImperiumForja** and **ImperiumRankup** — other progression systems that go well with per-skill XP.
- **ImperiumVip** — to hand out `imperiumfrascos.capacidade.vip` as a VIP perk.

## Do not use with

No known conflicts with third-party mods as of this version. Found one? Open an issue on GitHub.

## Installation
1. Stop the server.
2. Put in `mods/` the jars of ImperiumCore (1.3.3+), MMOSkillTree, VaultUnlocked with an economy plugin (if you will charge) and ImperiumFrascos.
3. Start the server (the `mods/ImperiumHub_ImperiumFrascos/` folder is created with `config.json`).
4. Adjust costs, capacity, limit and `fusoHorario` in `config.json` (or from the Settings screen with Core 1.4+).
5. Give `imperiumfrascos.admin` to administration and, if you want, `imperiumfrascos.capacidade.vip` to VIPs.
6. Run `/frascosadm recarregar`.

## How to translate
Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` is complete. Each player sees screens and command replies in their own game language, chosen by ImperiumCore (pt → pt-BR, en → en-US, any other language with a file in `idiomas/` → that one; otherwise the server default). Missing keys fall back to the default. To translate into another language:
1. `/imperiumcore idioma exportar ImperiumFrascos` → writes `idiomas/_modelo.lang` with every key;
2. copy it to `mods/ImperiumHub_ImperiumFrascos/idiomas/<code>.lang` (e.g. `es-ES.lang`) and translate after the `=`, keeping the `{{markers}}` and the `&` color codes;
3. `/imperiumcore idioma conferir ImperiumFrascos <code>` (missing/extra keys, different markers) and restart.

Command descriptions in `/help` come from inside the jar and only exist in pt-BR and en-US. Skill display names come from the `nomes` config key.

## Audit and logs
Flasks write to the **ImperiumCore central audit log** (append-only journal with a hash chain and, if there is a database, a copy there; browse with `/auditoria`, Kingdom Menu › Staff):
- `xp.frascos.encher` / `xp.frascos.despejar` — who, where (world and position), skill, XP requested and moved, cost, and **before and after** of the skill XP, the flask and the wallet; refusals with the reason (safe mode, repeated request, XP or price changed, charge refused, flask full…). `xp.frascos.confirmar` refused when there is no open preview.
- `dinheiro.frascos.devolver` — every refund of the cost when MMOSkillTree did not accept the XP change (wallet before/after).
- `xp.frascos.admin.dar` / `xp.frascos.admin.tirar` — staff adjustments (who, target, XP, flask before/after); `admin.frascos.painel.abrir`, `admin.frascos.ver`, `admin.frascos.status`, `admin.frascos.recarregar`.
- Recovery after a crash and an unreadable data file are recorded too.

**Nothing twice.** Fill, pour and staff XP grants are ImperiumCore **single-use operations**, with their own id saved as pending **before** anything is touched; `frascos.json` is written at the moment of each operation, atomically, together with the id. When **pouring**, the flask is debited and saved **before** the skill receives the XP — a crash in the middle never leaves the XP in both places. Double click, two admins or restart → "request already registered". After a crash the plugin only completes with proof in `frascos.json`; without proof the operation stays **pending for staff** in `/auditoria` › Operations — never completed or undone on its own, never repeated.

**Three-state economy.** Each charge or refund through VaultUnlocked ends as OK, REFUSED (certainly nothing moved: no economy, insufficient balance, invalid amount or a refusal with ImperiumEssentials 1.4.3+'s `RECUSADO:` code) or UNCERTAIN (no clear answer). An uncertain answer is never counted as done nor repeated: it stays pending for staff.

**Safe mode.** If the audit journal stops writing, fill, pour and staff XP grants are refused (with a notice in the player's language); viewing the flask, previews, staff XP removal, status and queries keep working.

**Technical log.** Warnings and errors go to `mods/ImperiumHub_ImperiumCore/logs/ImperiumFrascos/YYYY-MM-DD.jsonl` with the operation id as correlation; handled failures are never swallowed. The `frascos.log` (plain text) is kept. A screen button is recorded as the admin who pressed it; the console only shows up when it was the console.

**Honest limits:**
- Skill XP belongs to MMOSkillTree and lives in the player data, which **Hytale saves on its own schedule**. If the server crashes after a "fill" and before Hytale saves the player, the skill may go back to the previous XP while the flask was already credited (when pouring, the opposite). The audit log keeps before/after of every operation so staff can fix it by hand.
- The wallet balance belongs to the economy provider — the plugin records what the wallet reported at the time.
- Previews and cancellations are not recorded (they change nothing).

## FAQ
**Does taking and returning XP repeat level rewards?** No. MMOSkillTree marks rewards as received.

**Can I pour above the maximum level?** No. The plugin computes the effective cap (including the per-permission cap) and only pours what fits; the preview warns when the amount was reduced.

**I was charged and did not get the XP?** The order is: re-check, charge, change the XP; if the mod refuses, the money is refunded. If the economy did not answer clearly, the operation shows up pending for staff in `/auditoria` › Operations.

**It says "economy unavailable".** Install VaultUnlocked with an economy plugin, or set the costs to zero.

**It says "flasks unavailable".** MMOSkillTree is not installed or did not load — check the startup log.

**Amounts show "R$".** The currency symbol is fixed in this version.

**How do I uninstall without losing players' XP?** Stored XP lives in `frascos.json`; use `/frascosadm ver <nick>` to see how much each player has before removing the jar.

## Version history
- **1.2.5** (23/12/2026) — server currency through ImperiumCore 1.4.4+ (previously a fixed "R$"); `/frascosadm status` and `reload` in the requester's language.
- **1.2.4** (2026-12-23) — license notice (`LICENSE.txt`, pt/en) inside the jar; nothing changes in game.
- **1.2.3** (2026-12-23) — options editable from the ImperiumCore 1.4+ settings panel.
- **1.2.2** (2026-12-23) — three-state economy: only a refusal with a code (`RECUSADO:`) counts as "nothing left"; everything else stays pending for staff.
- **1.2.1** (2026-12-23) — security review: uncertain charges and refunds stay pending, staff requests never duplicate, real actor for screen buttons.
- **1.2.0** (2026-12-23) — ImperiumCore 1.3 central audit, single-use operations, safe mode, per-player language, full en-US, UUID targets and technical log.
- **1.1.0** (2026-12-23) — standard-layout screens, on-screen admin panel, Kingdom Menu entry, player picked from a list.
- **1.0.1** (2026-12-22) — optional data mirror to a MariaDB/MySQL database.
- **1.0.0** (2026-12-22) — first version: fill and pour with preview, cost, evaporation, capacity and daily limit.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumForja/icone.png" alt="" width="32"> | [ImperiumForja](../ImperiumForja/README.en.md) | Tools and weapons that level up with use. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.en.md) | Special owner-bound VIP items. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.en.md) | Lucky blocks. |
