![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumClas-1.6.2)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumclas)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumClas — Declared Clan Wars, with time windows, banner sieges and prestige

> Version 1.6.2 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
ImperiumClas turns **SimpleClaims** clans into factions that can **declare war** on each other. The leader declares (paying a cost),
the other clan accepts or the war starts on its own after a deadline. During the war you can propose a **truce**, **peace** or
**surrender**.

The war only "happens" during the configured **time windows** (by default, every day 20:00–22:00 and Saturday/Sunday 15:00–17:00).
Inside the window, **PvP is enabled only between the two clans at war**, including inside their claims, without allowing block
breaking. Outside the window everything is protected again.

Clans score points for kills (with anti-farm rules), first blood, streaks and **capturing the enemy banner** (holding its radius with
no defenders for a while). The winner gets capped rewards and **prestige**, which raises the **clan level** (from Camp to Empire). The
clan also gets a **chat tag** chosen by the leader.

> **Important:** clans ARE SimpleClaims groups (parties). Without SimpleClaims the plugin starts, warns in the log and commands just
> reply that there are no clans. In practice, SimpleClaims is required.

## Features
- Declare, accept, cancel, truce, peace and surrender, with deadlines and confirmation between leaders.
- Balance rules: minimum members, size ratio, level difference, protection for new clans, cooldown between the same clans and rest
  after a war.
- War windows by weekday and time, in the time zone you choose.
- PvP enabled only between clans at war, also in their claims, without block breaking; war-free zones (e.g. spawn).
- Scoring: kill, first blood, streak, banner capture; anti-farm per victim and per time; new members only count after a period.
- Banner planted by the leader in the clan's claim, with siege, capture and cooldown (it's a marked point: the plugin doesn't place or
  remove blocks).
- Money rewards per winning member, with per-war and weekly caps; cost refunded to the winner. Never paid twice.
- Prestige and 10 clan levels; clan ranking.
- Colored clan tag in chat and `%imperiumclas_…%` placeholders.
- Death in war: follows ImperiumTumulo or "no loss".
- A clan disbanded in SimpleClaims ends its war on its own.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
- **Clan panel** — `/guerra`: My clan (details, scoreboard of the open war and the **leader's** actions depending on state: Declare ·
  Accept/Withdraw when pending · Propose truce/Propose peace/Surrender when active · Banner here), Clans (all, with **View** and
  **Declare** picking the clan from the list), Ranking, History and Windows/rules. Declare (shows the cost), Withdraw, Truce, Peace and
  Surrender ask for confirmation.
- **Staff panel** — `/guerraadm`: Status (status, read clans and prestige, reload), Open wars with **End** and **Forced peace**,
  **Stored rewards** (Pay) and **Prestige** (pick the clan and adjust +10/+100/−100), all with confirmation.
- Kept in chat: `/guerra tag <TAG>` (typed text), `/guerraadm pagar <nick>`, `prestigio <clan> <points>` and `testar …`. Long lists are
  paged; nick and clan suggestions in arguments.

Path in the **Realm Menu** (with ImperiumEssentials): **Mail and messages › Clan wars** (with a badge when a war is declared) and **Staff
› Wars (staff)**. The menu also shows a line with the player's clan.

Screens follow the standard Imperium screen template: path at the top, tabs, **Back**, **Home**, **Back to menu** (only with
ImperiumEssentials) and **Close**; dangerous actions ask **Confirm/Cancel**. A screen calls the same service as the command, never
allows more than it, and uses the viewer's game language.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /guerra | `/guerra` | Opens the clan panel | free | Screen |
| info | `/guerra info` | Your clan and the war | free | Chat |
| declarar | `/guerra declarar <clan>` | (leader) Declares war — by tag, clan name or a member's nick | free (leader) | Chat |
| aceitar | `/guerra aceitar` | (leader) Accepts the war and it starts right away | free (leader) | Chat |
| cancelar | `/guerra cancelar` | (leader) Withdraws the declaration before it starts (the cost isn't refunded) | free (leader) | Chat |
| tregua | `/guerra tregua` | (leader) Proposes or accepts a truce | free (leader) | Chat |
| paz | `/guerra paz` | (leader) Proposes or accepts peace (no winner, no reward) | free (leader) | Chat |
| render | `/guerra render` | (leader) Surrenders: the other clan wins | free (leader) | Chat |
| estandarte | `/guerra estandarte` | (leader) Plants the banner where you stand (in your claim) | free (leader) | Chat |
| tag | `/guerra tag <tag>` | (leader) Sets the clan's chat tag (2 to 5 letters/numbers) | free (leader) | Chat |
| placar | `/guerra placar` | Scoreboard, top warriors and enemy banner | free | Chat |
| historico | `/guerra historico` | Your clan's latest wars | free | Chat |
| ranking | `/guerra ranking` | Top 10 clans by prestige | free | Chat |
| ver | `/guerra ver <clan>` | A clan's level, prestige and wars | free | Chat |
| janelas | `/guerra janelas` | War times | free | Chat |
| regras | `/guerra regras` | How it works | free | Chat |

Who is leader or member is decided by SimpleClaims.

### Administration (`imperiumclas.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /guerraadm | `/guerraadm` | Opens the staff panel | `imperiumclas.admin` | Screen |
| status | `/guerraadm status` | Status, open wars, window and rewards | `imperiumclas.admin` | Chat |
| recarregar | `/guerraadm recarregar` | Reloads config and languages | `imperiumclas.admin` | Chat |
| ler | `/guerraadm ler` | Refreshes clan members (and external prestige, with a database) | `imperiumclas.admin` | Chat |
| pagar | `/guerraadm pagar <nick>` | Tries to pay a player's stored rewards | `imperiumclas.admin` | Chat |
| terminar | `/guerraadm terminar <id>` | Ends a war deciding by points | `imperiumclas.admin` | Chat |
| cancelar | `/guerraadm cancelar <id>` | Ends a war with no winner | `imperiumclas.admin` | Chat |
| prestigio | `/guerraadm prestigio <clan> <points>` | Adds (or removes, with a negative number) prestige | `imperiumclas.admin` | Chat |
| testar | `/guerraadm testar <cla\|apagar\|aliar\|como\|abate\|pvp\|janela\|captura\|prazo\|premio> …` | Clan, PvP, window, capture and reward tests (only with `permitirTestes`) | `imperiumclas.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumclas.admin` | Administrators | `/guerraadm` and the staff panel |
| `imperiumclas.fora` | Staff | Excluded from the kill ranking (node configurable in `permissaoFora`) |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus /vanish) in nick suggestions (node shared by all Imperium plugins) |

Player commands are free; what each player can do (declare, accept, surrender…) depends on being the clan leader in SimpleClaims.

## Configuration
File: `mods/ImperiumHub_ImperiumClas/config.json` (created on first start). Reload: `/guerraadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language (notices, Discord) |
| `prefixo` | `&8[&6Guerra&8] &7` | Message prefix |
| `permitirTestes` | `false` | Enables `/guerraadm testar` (testing only; keep it `false`) |
| `banco` | `ligado: false` | Optional MariaDB/MySQL connection (`ligado`, `host`, `porta`, `base`, `usuario`, `senha`) — see "Database" |
| `usarBancoDaPonte` | `true` | Internal use within the ImperiumHub ecosystem; no effect on a regular server (use the `banco` block) |
| `mundos` | `default` | Worlds where war applies |
| `fuso` | `America/Sao_Paulo` | Time zone of the windows (set yours) |
| `janelas[]` | `todos 20:00–22:00`, `sab,dom 15:00–17:00` | `dias` (`todos` = every day, or `seg,ter,qua,qui,sex,sab,dom` = Mon…Sun), `inicio`, `fim` |
| `declaracao.custo` | `5000` | Declaration cost |
| `declaracao.prazoAceiteHoras` | `24` | Deadline to accept (then it starts on its own) |
| `declaracao.duracaoHoras` | `72` | War length |
| `declaracao.intervaloMesmoParDias` | `7` | Cooldown between wars of the same clans |
| `declaracao.descansoHoras` | `48` | Protection after a war |
| `declaracao.minimoMembros` | `3` | Minimum members |
| `declaracao.proporcaoMinimaMembros` | `0.5` | The target needs at least this fraction of the attacker's members |
| `declaracao.diferencaMaximaNivel` | `3` | Maximum level difference |
| `declaracao.diasNovato` | `3` | Days of protection for a new clan |
| `pontos.abate` / `primeiroSangue` / `sequencia` / `sequenciaTamanho` / `captura` | `10` / `5` / `5` / `3` / `50` | Scoring |
| `pontos.minimoParaVencer` | `20` | Below this = draw |
| `pontos.abatesMesmaVitimaPorDia` / `intervaloMesmaVitimaMin` | `2` / `5` | Anti-farm |
| `pontos.horasNovoMembro` | `24` | Hours until a new member counts |
| `estandarte.ligado` / `raio` / `segundosCaptura` / `minutosRecarga` | `true` / `6` / `60` / `30` | Banner siege |
| `tregua.horas` / `maxPorGuerra` / `minutosConfirmar` | `24` / `1` / `10` | Truce and truce/peace confirmation |
| `premios.porMembroVencedor` | `2000` | Reward per member of the winning clan |
| `premios.maxMembrosPremiados` | `15` | Maximum rewarded members |
| `premios.tetoPorGuerra` / `tetoSemanal` | `30000` / `150000` | Caps |
| `premios.devolverCustoAoVencedor` | `true` | Refunds the cost to the winner |
| `premios.prestigioVitoria` / `prestigioEmpate` / `prestigioDerrota` / `prestigioRendicao` | `100` / `30` / `10` / `20` | Prestige per result (surrender loses) |
| `prestigio.minutosLeitura` | `5` | External prestige read interval (database) |
| `prestigio.pesoArena` / `pesoInvasao` / `pesoGuilda` | `10` / `0.1` / `0.5` | Weight of each external source (database only) |
| `prestigio.niveis` / `nomes` | 0…6000 / Acampamento…Império | 10 clan levels |
| `tag.ligado` / `formato` / `corPadrao` | `true` / `<{cor}>[{tag}]</{cor}> ` / `#C9A227` | Chat tag |
| `morte.modo` | `tumulo` | `tumulo` (follows ImperiumTumulo) or `sem-perda` (no loss) |
| `zonasSemGuerra[]` | `[]` (empty) | Areas where war never enables PvP — mark your spawn |
| `discord.ligado` / `canal` | `true` / `conquistas` | Announcements through ImperiumDiscord (channel name set there) |
| `espelho.ligado` / `segundos` / `eventos` | `true` / `60` / `true` | Copy to the database (only acts with the database on) |
| `minutosClaSumido` | `10` | Clan missing from SimpleClaims for this long = disbanded |
| `permissaoFora` | `imperiumclas.fora` | Node left out of the ranking |

**War-free zone:** the list starts empty. When installing, set the center of your
spawn (or any safe area) in `config.json` and run `/guerraadm recarregar`. Example:
`"zonasSemGuerra": [{"mundo": "default", "x": 0, "z": 0, "raio": 150}]`.

Data: `dados/clas.json` (source of truth). Texts: `idiomas/pt-BR.lang` and `idiomas/en-US.lang`. Placeholders: `%imperiumclas_tag%`,
`_nome`, `_nivel`, `_nivel_nome`, `_prestigio`, `_guerra`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above is editable in game through **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
config class itself, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit. The database
connection isn't shown; object lists (windows, zones) are edited in the file.

This plugin's permissions show up in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumclas`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/guerraadm recarregar`: everything works the same.

## Database (optional)
The plugin works in two modes, chosen in `banco.ligado`:
- **No database — `"ligado": false` (factory default):** everything lives in files (`dados/clas.json`). Wars, points, banner, rewards,
  war prestige, screens, single-use operations and audit all work normally. Nothing tries to connect. Prestige comes only from wars (and
  staff adjustments).
- **With a database — `"ligado": true`:** fill in `host`, `porta`, `base`, `usuario` and `senha` for **your** MariaDB/MySQL (the plugin's
  own connection). On top of everything above, the plugin keeps a **copy** of the clan ranking, war scoreboard/history and events (tables
  `cla_guerra`, `cla_guerra_evento`, `cla_prestigio`) for a website to show, and starts adding prestige from other ImperiumHub plugins
  that write to the same database (ImperiumCompeticao Arena, ImperiumInvasao heroes, ImperiumHistoria Guild), using the `prestigio.peso*`
  weights. `dados/clas.json` remains the source of truth; database down = the game goes on and the backlog is resent. The tables are not
  created by the plugin: the schema comes in the download package.

**Upgrading from an older version:** with no `ligado` key in `config.json`, the plugin decides once at startup (on if there was already a
connection, otherwise off) and writes the value to the file. Nothing changes for those already using a database.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.
- **SimpleClaims (Buuz135)** — optional since 1.4.0: while installed, claims and clans stay its own; without it, Clas uses its own
  core. To switch, run the migrator (preview first) and then remove SimpleClaims.

**Integrates with (optional — works without)**
- **ImperiumEssentials** (1.4.2+) — the screens show up in the **Realm Menu** (Mail and messages › Clan wars; panel under Staff) with
  **Back to menu**, and `money add … op=` pays rewards and refunds without ever paying twice (without it, rewards stay stored).
- **VaultUnlocked** + an economy — charging the declaration cost and balance before/after in the audit.
- **PlaceholderAPI** — clan tag and level in other plugins; **EssentialsPlus** — chat format that shows the tag.
- **ImperiumTumulo** — grave rules in war PvP (`morte.modo = tumulo`).
- **ImperiumDiscord** — war announcements on Discord.
- **LuckPerms** — permissions and node autocomplete.

**Recommended**
- **ImperiumCompeticao**, **ImperiumInvasao** and **ImperiumHistoria** (add prestige through the database) · **ImperiumTerreno**
  (SimpleClaims claims with a screen).

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| SimpleClaims | Replaces | Since 1.4.0 Clas has its own clans and land. With SimpleClaims installed, `auto` mode keeps its own core off and wars use SimpleClaims' clans (nothing is duplicated). | To switch: `/clas migrar simpleclaims simular`, then `aplicar`; remove SimpleClaims and restart (the own core turns on by itself). |
| WorldProtect | Replaces | The Regions module does what it did. With WorldProtect installed, `auto` mode keeps Regions off (never two region protections). | `/rg migrar simular` and `/rg migrar aplicar`; remove WorldProtect and restart. |
| PartyPro | Replaces | Clas has its own temporary party (`/grupo`, HUD, party chat and ping). With the own core on and PartyPro installed, you get two party systems. | `/clas migrar partypro simular`, then `aplicar` (party passwords are not imported); remove PartyPro. |

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.4.3+) and `ImperiumClas-1.2.3.jar` in `mods/` and install SimpleClaims.
3. To charge the declaration and pay rewards: VaultUnlocked (with an economy) and ImperiumEssentials 1.4.2+. PlaceholderAPI if you want
   the tag in other plugins.
4. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumClas/`.
5. Adjust `mundos`, `fuso`, `janelas`, rewards and `zonasSemGuerra` (your spawn), through the Settings screen (Core 1.4+) or in
   `config.json` + `/guerraadm recarregar`.
6. Give `imperiumclas.admin` to administrators.

Undo: remove the jar. Clans stay in SimpleClaims; wars, prestige and stored rewards stay in `dados/clas.json`.

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` is complete. On first start the plugin copies both to `mods/ImperiumHub_ImperiumClas/idiomas/`; edit the copy and run
`/guerraadm recarregar`. A missing key falls back to the original file. Screens, replies and notices follow the recipient's game language
(pt → pt-BR, en → en-US); Discord uses the server `idioma`. Other languages without recompiling (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumClas` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` →
`/imperiumcore idioma conferir ImperiumClas <code>` → restart. Level names live in `config.json` (`prestigio.nomes`).

## Audit and logs
ImperiumClas writes to the **ImperiumCore central audit** (append-only journal with a hash chain; view it in `/auditoria`, Realm Menu ›
Staff):
- **Wars:** declare (with the reason for each refusal), accept, automatic start, cancel, truce, peace, surrender, window
  opening/closing, each kill (killer, victim, position, points or reason for not scoring) and the end (winner, score, rewards, prestige
  before/after).
- **Banners:** placing (position and refusals), taken, outside the claim.
- **Clans** (observed by reading SimpleClaims every 10 s): created, member joined/left, leader changed, disbanded, tag, prestige
  adjustments.
- **Money:** declaration cost and rewards with balance before/after and the operation id; cuts by caps.
- **Staff:** opening the panel, status, reload, read, pay, end/cancel war, tests.

**Nothing paid twice:** each reward (and the cost refund) is a Core **single-use operation** with a fixed id, delivered by `money add
<uuid> <amount> op=<ref>` (ImperiumEssentials 1.4.2+). An uncertain result stays **pending for staff** in `/auditoria` › Operations;
nothing is marked done without proof after a crash.

**Safe mode:** if the audit journal stops writing, nothing that creates value happens (rewards stay stored); declaring, accepting, the
scoreboard and screens keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumClas/YYYY-MM-DD.jsonl`.

**Honest limits:** SimpleClaims doesn't fire events — creating/disbanding a clan, joining, leaving and leader changes are seen by reading
every 10 s (leaving and being kicked can't be told apart); invites, roles and group options belong to SimpleClaims.

## FAQ
- **Does it work without SimpleClaims?** The server starts, but there are no clans or wars. Install SimpleClaims.
- **Can I break the enemy clan's blocks during war?** No. War only enables PvP between the two clans, including in their claims; blocks
  stay protected.
- **What happens outside war hours?** Nothing counts and claims are protected as usual again.
- **Does killing the same player many times give points?** Only up to `abatesMesmaVitimaPorDia` per day, with a minimum interval between
  points.
- **Can a much bigger clan attack a small one?** No, if it has more than twice the members (default) or is more than 3 levels above.
- **The enemy clan didn't accept. Now what?** After `prazoAceiteHoras` the war starts on its own.
- **PvP got enabled at spawn.** Set `zonasSemGuerra` to your spawn: the default is only an example.
- **Rewards weren't paid.** Without ImperiumEssentials 1.4.2+ they stay stored; staff pay them later in `/guerraadm` › Stored rewards.

## Version history
- **1.6.2** (2026-12-27) — final fix: a war attacker standing in a third clan's land is blocked too (land checked at both positions); closed protection cancels damage only inside the land/regions of the read-only copy; item drop/grab follow Regions when closed; camelCase graves, the "closed" preset keeps entry closed, per-player rule for tamed damage.
- **1.6.1** (2026-12-27) — re-review: during a war, a player inside a region with PvP denied (spawn) can neither hit nor be hit (both positions count); with land or Regions in error, PvP, fall, mobs and entry are closed too (not only blocks); an old `nucleo.json` restarts everyone's abandonment clock; owners can change PvP, friendly fire, entry and `tamed_damage` in the menu (locked by permission); expired temporary members no longer count for alliances; graves also recognised by camelCase, digits and plurals; clan chat closed without the Core filter; per-player password attempt cap.
- **1.6.0** (2026-12-27) — security review: flags really apply (PvP at both positions, fall, mobs, tamed, entry, drop/grab); flags the game cannot control are no longer offered; abandonment counts only server-up time and is capped; graves are never chests; party password hashed outside the lock; chunk limit from the owner permission (up to 100,000 with ImperiumCore 1.5.6; above 1000 only round numbers); fail-closed with `ligado: "nao"` without the old mod; importers repeatable and never half-applied. Requires ImperiumCore 1.5.6+.
- **1.5.0** (2026-12-27) — in-game screens: "My land" with 7 tabs (Visitors, Members/Roles, Player, Chests, Items, Creatures, Environment) with locks and reasons, presets, copy and undo, plus the clickable chunk map (left claims, right releases); party screen (invite, browser, HUD with health/distance sent only on change, ping on map and compass for 30 s, party PvP switch, stats and 10 milestones, ranking); Regions screen with flags and a wand mode (no item); clan disbanded after 90 days of owner inactivity (warning 7 days before) and temporary clan members; party XP shared through RPGLeveling (R19: split × size bonus); private chat filtered by ImperiumCore 1.5.5 `Texto.filtrarChat` when present (fail-closed if incompatible); old SimpleClaims JSON importer; messages in en-US.
- **1.4.0** (2026-12-27) — complete own clan/land/party system + **Regions** module (ex-WorldProtect); `/clas`, `/grupo`, `/regiao` (`/rg`) commands; land menu with locks and presets; alliances only when both sides accept; private clan/party chat; SimpleClaims and WorldProtect importers (SimpleClaims database read with SimpleClaims' own driver, only during the import; preview first, nothing partial); the owner's machine works on its own land (requires ImperiumCore 1.5.3); wars read the own core; ImperiumTerreno 1.4.0 becomes a module and no longer requires SimpleClaims.
- **1.3.0** (2026-12-26) — own clan/land/party core (turns on without SimpleClaims), party XP split with bonus, PartyPro importer, permissions in autocomplete.
- **1.2.4** (2026-12-23) — server currency through ImperiumCore 1.4.4 (no fixed "R$"); `zonasSemGuerra` empty by default; `/guerraadm status` and `recarregar` in the reader's language.
- **1.2.3** (23/12/2026) — truly optional database (`banco.ligado`, default `false`; old configs migrate on their own); requires
  ImperiumCore 1.4.3+; nothing from the origin server in the texts.
- **1.2.1** — config editable in the ImperiumCore 1.4+ settings panel.
- **1.2.0** — central audit for everything; rewards and cost refund as single-use operations (never twice); safe mode; technical log;
  per-player language; complete en-US.
- **1.1.0** — player and staff screens; optional Realm Menu; argument suggestions.
- **1.0.2** — optional database copy.
- **1.0.1** — security review.
- **1.0.0** — first version.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.en.md) | Virtual clan storage on claimed land. |
| <img src="../ImperiumCompeticao/icone.png" alt="" width="32"> | [ImperiumCompeticao](../ImperiumCompeticao/README.en.md) | 1v1 PvP colosseum, seasons and events. |
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.en.md) | Chat and announcements between server and Discord. |
| <img src="../ImperiumGuarda/icone.png" alt="" width="32"> | [ImperiumGuarda](../ImperiumGuarda/README.en.md) | Escalating punishments, no-fly zones and combat tag. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.en.md) | Extra options for claims (SimpleClaims). |
