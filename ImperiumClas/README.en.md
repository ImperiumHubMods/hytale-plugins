<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumClas — Declared Clan Wars, with war windows, banner siege and prestige

> Version 1.2.1 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does

ImperiumClas turns **SimpleClaims** clans into factions that can **declare war** on each other. The leader declares (paying a cost), the other clan accepts or the war starts on its own after a deadline. During the war leaders can propose a **truce**, **peace** or **surrender**.

The war only "happens" inside the configured **time windows** (by default every day 20:00–22:00 and Saturday/Sunday 15:00–17:00). Inside the window, **PvP is allowed only between the two warring clans**, even inside their own claims — block breaking stays forbidden. Outside the window everything is protected again.

Clans score points for kills (with anti-farm rules), first blood, streaks and **capturing the enemy banner** (staying in its radius with no defenders for a while). The winner gets capped rewards and **prestige**, which raises the **clan level** (from Camp to Empire). Each clan also gets a **chat tag** chosen by its leader.

> **Important:** clans ARE SimpleClaims parties. The manifest lists SimpleClaims as optional only so the server does not refuse to start without it, but **without SimpleClaims there are no clans**: the plugin starts, logs "SimpleClaims ausente" (missing) and commands only reply that there are no clans. In practice SimpleClaims is required.

## Features

- Declare, accept, cancel, truce, peace and surrender, with deadlines and leader confirmation.
- Balance rules: minimum members, size ratio, level gap, protection for new clans, interval between the same two clans and a rest period after a war.
- War windows per weekday and time, in the time zone you choose.
- PvP only between warring clans, also inside their claims, never block breaking; no-war zones (e.g. your server spawn).
- Scoring: kill, first blood, streak, banner capture; anti-farm per victim and per time; new members only count after a while.
- Banner planted by the leader in the clan's claim, with siege, capture and cooldown (it is a marked point: the plugin never places or removes blocks).
- Money rewards per winning member, capped per war and per week; declaration cost refunded to the winner. Never paid twice.
- Prestige and 10 clan levels; clan ranking.
- Colored clan tag in chat and `%imperiumclas_…%` placeholders.
- Death in war: follows ImperiumTumulo or "no loss".
- A clan disbanded in SimpleClaims ends its war automatically.
- Every option editable from the in-game admin panel (with ImperiumCore 1.4+).

## Screens

All screens follow the standard Imperium screen template: path at the top, **Back**, **Home**, tabs, dangerous actions with **Confirm/Cancel** and, with ImperiumEssentials, **Back to menu**. A screen calls the same service as the command: same permissions and rules — a screen never allows more than the command. The command without arguments opens the screen; subcommands stay as chat shortcuts.

- **Clan panel** — `/guerra` or **Realm Menu › Mail and messages › Clan wars**: My clan (data, score of the open war and the **leader** actions for each state: Declare · Accept/Withdraw when pending · Propose truce/Propose peace/Surrender when active · Banner here), Clans (all of them, with **View** and **Declare** picking the clan from the list), Ranking, History and Windows/rules. Declare (shows the cost), Withdraw, Truce, Peace and Surrender ask for confirmation.
- **Staff panel** — `/guerraadm` or **Realm Menu › Staff › Wars (staff)**: Status (status, read clans and prestige, reload), Open wars with **End** and **Forced peace**, **Stored rewards** (Pay) and **Prestige** (pick the clan and adjust +10/+100/−100), all with confirmation.
- The Realm Menu also shows an info line with the player's clan.
- Chat only: `/guerra tag <TAG>` (typed text), `/guerraadm pagar <nick>`, `prestigio <clan> <points>` and `testar …` (lab).
- Long lists are paged (« Previous · Page x of y · Next »). Argument suggestions in commands (online nicks, clans).

## Commands

### Players

| Command | Syntax | What it does | Permission |
|---|---|---|---|
| `/guerra` | `/guerra` | Opens the clan panel | free |
| `/guerra info` | `/guerra info` | Your clan and war in chat | free |
| `/guerra declarar` | `/guerra declarar <clan>` | (leader) Declares war — by tag, clan name or a member's nick | free (leader) |
| `/guerra aceitar` | `/guerra aceitar` | (leader) Accepts the war; it starts immediately | free (leader) |
| `/guerra cancelar` | `/guerra cancelar` | (leader) Withdraws the declaration before it starts (cost not refunded) | free (leader) |
| `/guerra tregua` | `/guerra tregua` | (leader) Proposes or accepts a truce | free (leader) |
| `/guerra paz` | `/guerra paz` | (leader) Proposes or accepts peace (no winner, no reward) | free (leader) |
| `/guerra render` | `/guerra render` | (leader) Surrenders: the other clan wins | free (leader) |
| `/guerra estandarte` | `/guerra estandarte` | (leader) Plants the banner where you stand (in your claim) | free (leader) |
| `/guerra tag` | `/guerra tag <tag>` | (leader) Sets the clan chat tag (2 to 5 letters/digits) | free (leader) |
| `/guerra placar` | `/guerra placar` | Score, top fighters and enemy banner | free |
| `/guerra historico` | `/guerra historico` | Your clan's latest wars | free |
| `/guerra ranking` | `/guerra ranking` | Top 10 clans by prestige | free |
| `/guerra ver` | `/guerra ver <clan>` | Level, prestige and wars of a clan | free |
| `/guerra janelas` | `/guerra janelas` | War time windows | free |
| `/guerra regras` | `/guerra regras` | How it works | free |

Leader and members are decided by SimpleClaims.

### Administration

| Command | Syntax | What it does | Permission |
|---|---|---|---|
| `/guerraadm` | `/guerraadm` | Opens the staff panel | `imperiumclas.admin` |
| `/guerraadm status` | `/guerraadm status` | Status, open wars, window and rewards | `imperiumclas.admin` |
| `/guerraadm recarregar` | `/guerraadm recarregar` | Reloads config and languages | `imperiumclas.admin` |
| `/guerraadm ler` | `/guerraadm ler` | Refreshes clan members and prestige from the database | `imperiumclas.admin` |
| `/guerraadm pagar` | `/guerraadm pagar <nick>` | Tries to pay a player's stored rewards | `imperiumclas.admin` |
| `/guerraadm terminar` | `/guerraadm terminar <id>` | Ends a war deciding by points | `imperiumclas.admin` |
| `/guerraadm cancelar` | `/guerraadm cancelar <id>` | Ends a war with no winner | `imperiumclas.admin` |
| `/guerraadm prestigio` | `/guerraadm prestigio <clan> <points>` | Adds (or removes, if negative) prestige | `imperiumclas.admin` |
| `/guerraadm testar …` | `cla` · `apagar` · `aliar` · `como` · `abate` · `pvp` · `janela` · `captura` · `prazo` · `premio` | Lab tests (only with `permitirTestes = true`) | `imperiumclas.admin` |

## Permissions

| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumclas.admin` | Administrators | `/guerraadm` and the staff panel |
| `imperiumclas.fora` | Staff | Excluded from the kill ranking (node configurable in `permissaoFora`) |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus /vanish) in nick suggestions (node shared by all Imperium plugins) |

Player commands are free; what each player can do (declare, accept, surrender…) depends on being the clan leader in SimpleClaims.

## Configuration

File: `mods/ImperiumHub_ImperiumClas/config.json` (created on first start). Reload: `/guerraadm recarregar` (or through the settings panel, see below).

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language (notices, Discord) |
| `prefixo` | `&8[&6Guerra&8] &7` | Message prefix |
| `permitirTestes` | `false` | Enables `/guerraadm testar` (lab only) |
| `banco` | empty | Own MariaDB/MySQL connection (ImperiumCore format: `host`, `porta`, `base`, `usuario`, `senha`…) |
| `usarBancoDaPonte` | `true` | With `banco` empty, uses ImperiumPonte's connection if it is installed |
| `mundos` | `default` | Worlds where wars apply |
| `fuso` | `America/Sao_Paulo` | Time zone of the windows (set yours) |
| `janelas[]` | `todos 20:00–22:00`, `sab,dom 15:00–17:00` | `dias` (`todos` or `seg,ter,qua,qui,sex,sab,dom`), `inicio`, `fim` |
| `declaracao.custo` | `5000` | Declaration cost |
| `declaracao.prazoAceiteHoras` | `24` | Hours to accept (then it starts on its own) |
| `declaracao.duracaoHoras` | `72` | War duration |
| `declaracao.intervaloMesmoParDias` | `7` | Days between wars of the same two clans |
| `declaracao.descansoHoras` | `48` | Protection after a war |
| `declaracao.minimoMembros` | `3` | Minimum members |
| `declaracao.proporcaoMinimaMembros` | `0.5` | Target must have at least this fraction of the attacker's members |
| `declaracao.diferencaMaximaNivel` | `3` | Maximum level gap |
| `declaracao.diasNovato` | `3` | New-clan protection days |
| `pontos.abate` / `primeiroSangue` / `sequencia` / `sequenciaTamanho` / `captura` | `10` / `5` / `5` / `3` / `50` | Scoring |
| `pontos.minimoParaVencer` | `20` | Below this = draw |
| `pontos.abatesMesmaVitimaPorDia` / `intervaloMesmaVitimaMin` | `2` / `5` | Anti-farm |
| `pontos.horasNovoMembro` | `24` | Hours until a new member counts |
| `estandarte.ligado` / `raio` / `segundosCaptura` / `minutosRecarga` | `true` / `6` / `60` / `30` | Banner siege |
| `tregua.horas` / `maxPorGuerra` / `minutosConfirmar` | `24` / `1` / `10` | Truce and truce/peace confirmation |
| `premios.porMembroVencedor` | `2000` | Reward per winning member |
| `premios.maxMembrosPremiados` | `15` | Maximum rewarded members |
| `premios.tetoPorGuerra` / `tetoSemanal` | `30000` / `150000` | Caps |
| `premios.devolverCustoAoVencedor` | `true` | Refunds the cost to the winner |
| `premios.prestigioVitoria` / `prestigioEmpate` / `prestigioDerrota` / `prestigioRendicao` | `100` / `30` / `10` / `20` | Prestige per result (surrender loses) |
| `prestigio.minutosLeitura` | `5` | External prestige read interval (database) |
| `prestigio.pesoArena` / `pesoInvasao` / `pesoGuilda` | `10` / `0.1` / `0.5` | Weight of each external source (database only) |
| `prestigio.niveis` / `nomes` | 0…6000 / Acampamento…Império | 10 clan levels (names are editable) |
| `tag.ligado` / `formato` / `corPadrao` | `true` / `<{cor}>[{tag}]</{cor}> ` / `#C9A227` | Chat tag |
| `morte.modo` | `tumulo` | `tumulo` (follows ImperiumTumulo) or `sem-perda` |
| `zonasSemGuerra[]` | world `default`, center (757, 478), radius 160 | Areas where war never enables PvP — **replace with your map's spawn** (see below) |
| `discord.ligado` / `canal` | `true` / `conquistas` | Announcements through ImperiumDiscord (channel name configured there) |
| `espelho.ligado` / `segundos` / `eventos` | `true` / `60` / `true` | Database copy (only acts with a database configured) |
| `minutosClaSumido` | `10` | Clan missing from SimpleClaims this long = disbanded |
| `permissaoFora` | `imperiumclas.fora` | Node excluded from the ranking |

**Default no-war zone:** the factory value (`default`, x 757, z 478, radius 160) is the spawn of the map the plugin was built on and means nothing in your world. When installing, replace it with your spawn center (or any safe area) — lists of objects cannot be edited in the settings panel, so edit `zonasSemGuerra` in `config.json` and run `/guerraadm recarregar`. Example: `"zonasSemGuerra": [{"mundo": "default", "x": 0, "z": 0, "raio": 150}]`.

Data: `dados/clas.json` (source of truth). Texts: `Server/Languages/<language>/imperiumclas.lang` (pt-BR and en-US). Placeholders: `%imperiumclas_tag%`, `_nome`, `_nivel`, `_nivel_nome`, `_prestigio`, `_guerra`.

## Settings panel (ImperiumCore 1.4+)

With **ImperiumCore 1.4+**, every option in `config.json` can be edited in game on the **Realm Menu › Staff › Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): each value is checked against the plugin's ranges, the previous file becomes `.bak`, the plugin reloads immediately and the change is audited. Database details and passwords never appear on screen; lists of objects (windows, zones) are read-only there.

The plugin's permissions appear in the **`/permissoes`** catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/guerraadm recarregar`.

## Database (optional)

- **No database (factory default):** everything works with files only (`dados/clas.json`). `banco` ships empty; nothing connects. Prestige comes from wars only.
- **With a MariaDB/MySQL database:** the plugin keeps a **copy** (mirror) of the clan ranking, war score/history and events so you can show them on a website, and reads external prestige from other Imperium plugins' tables (Arena, Invasion, Guild) when they exist. The file stays the source of truth.
- How to enable: fill `banco` in `config.json` (or install ImperiumPonte with a database and keep `usarBancoDaPonte = true`). The tables are in the source `sql/` folder.
- **Note (up to 1.2.1):** with ImperiumPonte installed and `usarBancoDaPonte = true`, the mirror turned on by itself; since 1.2.2 it only does with `banco.ligado = true`. To avoid the database in that case, set `usarBancoDaPonte = false` or `espelho.ligado = false`.

## Without a database / with a database (`banco.ligado`)
- **No database — `"banco": { "ligado": false }` (factory default):** everything works with the plugin folder files only: data, screens, rankings, single operations and audit (ImperiumCore local journal). Nothing tries to connect.
- **With a database — `"ligado": true`:** the clan ranking and the war scoreboard/history (and prestige read from other plugins) also go to a MariaDB/MySQL database (for a website or panel). Use this plugin's own `banco` connection or leave it empty with `usarBancoDaPonte = true` to use ImperiumPonte's (if that one says `ligado: false`, it is not used). The file stays the source of truth; database down = the game goes on and pending writes are resent.
- **Upgrading from an older version:** without the key in `config.json`, the plugin decides once at startup — on if there was already a connection (here or in Ponte), off otherwise — and writes the value to the file. Nothing changes for existing users.
- The key lives only in the file (the panel's Settings screen hides the whole connection, which has a password).

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ for the settings panel).
- **SimpleClaims (Buuz135)** — required in practice: clans ARE its claim parties; without it the plugin starts but there are no clans or wars.

**Integrates with (optional — works without them)**
- **ImperiumEssentials 1.4.2+** — screens appear in the **Realm Menu** (Mail and messages › Clan wars; staff panel under Staff) with "Back to menu", and `money add … op=` pays rewards and refunds never twice (without it rewards are stored).
- **VaultUnlocked** + an economy — declaration cost and balance before/after in the audit.
- **PlaceholderAPI** — clan tag and level in other plugins; **EssentialsPlus** — chat format that shows the tag.
- **ImperiumTumulo** — grave rules in war PvP (`morte.modo = tumulo`).
- **ImperiumDiscord** — war announcements on Discord.
- **ImperiumPonte** — shared database connection (mirror and external prestige).
- **LuckPerms** — permissions.

**Recommended**
- ImperiumCompeticao, ImperiumInvasao and ImperiumHistoria (add prestige through the database: Arena, Invasion, Guild) · ImperiumTerreno (SimpleClaims claims with screens).

## Installation

1. Stop the server.
2. Copy `ImperiumCore` and `ImperiumClas-1.2.1.jar` to `mods/` and install SimpleClaims.
3. To charge declarations and pay rewards: VaultUnlocked (with an economy) and ImperiumEssentials 1.4.2+. PlaceholderAPI if you want the chat tag.
4. Start the server; `config.json` is created.
5. Adjust `mundos`, `fuso`, `janelas`, rewards and **`zonasSemGuerra` (your spawn)**; run `/guerraadm recarregar`.

## How to translate

- Texts live in `Server/Languages/pt-BR/imperiumclas.lang` (default) and `en-US/imperiumclas.lang` (full English), as `key = text`, with `&` color codes and `{{name}}` markers — keep the markers.
- On first start the plugin copies both files to `mods/ImperiumHub_ImperiumClas/idiomas/`; edit the copy and run `/guerraadm recarregar`. Keys missing in the copy come from the original file.
- Screens, replies and notices follow each player's language (pt → pt-BR, en → en-US); Discord and website use the server `idioma`.
- Other languages (es-ES, fr-FR…) without recompiling, through ImperiumCore: `/imperiumcore idioma exportar ImperiumClas` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` and translate.

## Audit and logs

ImperiumClas writes to the **ImperiumCore central audit** (append-only journal with a hash chain; browse with `/auditoria`, Realm Menu › Staff):
- **Wars:** declare (with the reason for each refusal), accept, automatic start, cancel, truce, peace, surrender, window open/close, every kill (killer, victim, position, points or why it did not score) and the end (winner, score, rewards, prestige before/after).
- **Banners:** placement (position and refusals), taken, out of claim.
- **Clans** (observed by reading SimpleClaims every 10 s): created, member joined/left, leader changed, disbanded, tag, prestige adjustments.
- **Money:** declaration cost and rewards with balance before/after and operation id; cap cuts.
- **Staff:** panel opened, status, reload, read, pay, end/cancel war, tests.

**Never paid twice.** Each reward (and cost refund) is an ImperiumCore **single-use operation** with a deterministic id, delivered with `money add <uuid> <amount> op=<ref>` (ImperiumEssentials 1.4.2+). An uncertain result stays pending for staff in `/auditoria` › Operations; nothing is completed without proof after a crash.

**Safe mode.** If the audit journal stops writing, nothing that creates value happens (rewards are stored); declare, accept, score and screens keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumClas/YYYY-MM-DD.jsonl`.

**Not recorded:** SimpleClaims fires no events — clan creation/disband, join, leave and leader change are seen by the 10 s read (leaving and being kicked look the same); invites, roles and party options belong to SimpleClaims.

## FAQ

**Does it work without SimpleClaims?** The server starts, but there are no clans or wars. Install SimpleClaims.

**Can I break the enemy clan's blocks during war?** No. War only enables PvP between the two clans, even in their claims; blocks stay protected.

**What happens outside the war window?** Nothing counts and claims are protected as usual.

**Does killing the same player many times give points?** Only up to `abatesMesmaVitimaPorDia` per day, with a minimum interval between scoring kills.

**Can a much larger clan attack a small one?** Not if it has more than twice the members (default) or is more than 3 levels above.

**The enemy clan did not accept. Now what?** After `prazoAceiteHoras` the war starts on its own.

**Rewards were not paid.** Without ImperiumEssentials 1.4.2+ they are stored; staff can pay later in `/guerraadm` › Stored rewards.

## Version history

- **1.2.3** (23/12/2026) — truly OPTIONAL database, centralized in ImperiumCore 1.4.3 (requires Core 1.4.3+): `banco.ligado` key (factory default `false`; an old config migrates by itself keeping what it used) and nothing from the original server in texts/defaults.
- **1.2.1** (2026-12-23) — config editable in the ImperiumCore 1.4+ admin panel (Realm Menu › Staff › Settings), with range checks, `.bak` and reload.
- **1.2.0** (2026-12-23) — central audit everywhere; rewards and cost refund as single-use operations (never twice); safe mode; technical log; per-player language; full en-US.
- **1.1.0** (2026-12-22/23) — screens for players and staff; optional Realm Menu; argument suggestions; pt-BR and en-US.
- **1.0.2** (2026-12-22) — optional database mirror (ImperiumCore 1.2.0+).
- **1.0.1** (2026-12-22) — security review.
- **1.0.0** — first version.

## License

All rights reserved. Free to use on any server (including monetized servers); reselling, re-uploading or redistributing the plugin, modified or not, is not allowed. See LICENSE in LICENCA.md.
