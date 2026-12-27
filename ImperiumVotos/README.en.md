![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumVotos-1.3.4)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumvotos)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumVotos — vote rewards, offline votes, vote party, streaks and monthly ranking

> Version 1.3.4 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Rewards players who vote for the server on server lists. The voting protocol (Votifier V1/V2, HTTP, validation and duplicates) is
handled by **JHS-Votifier**; this plugin listens to every accepted vote and takes care of everything after it: rewards, announcement,
party, streak and ranking.

If the player is **offline**, the vote counts immediately (ranking, streak and party) and the reward is stored until they join. Every N
server votes a **vote party** happens with prizes for everyone online. Voting on consecutive days builds a **streak** with milestones
(3, 7 and 30 days by default). The `/votar` screen shows the list links, whether you already voted today on each, your votes and the
party; `/topvotos` shows the monthly ranking.

Online players who haven't voted yet get a reminder. Everything is safe against malicious nicks or list names: values with forbidden
characters never reach commands, and every vote is paid only once.

## Features
- Receives votes from JHS-Votifier (`VoteEvent`); the voter's IP is never read.
- Rewards through console commands with `{nick}`, `{uuid}`, `{site}`, `{sequencia}`.
- Offline votes stored (30 days by default) and delivered on login; a never-seen nick is stored until their first login.
- Vote party with chat countdown, global and per-player commands.
- Daily streak with milestones and announcements.
- Monthly ranking (24 months kept per player).
- Reminder for players who haven't voted today.
- Clickable links and "already voted today" per list.
- Unknown list: counted as `OutraLista` (configurable) or discarded.
- Nick validation (`^[A-Za-z0-9_]{3,16}$`) and validation of every value used in a command.
- Nothing paid twice: vote, streak and party are ImperiumCore single-use operations.
- Read API (`br.com.imperiumhub.votos.api.ApiVotos`) for other plugins.
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
`/votar` opens a tabbed screen:
- **Vote** — lists, whether you voted today on each, your votes (month, total, streak) and the party bar; each list's button sends the
  clickable link to chat.
- **Monthly ranking** — `/topvotos` opens straight on it.
- **Admin** — with `imperiumvotos.admin` (`/votosadmin` without a subcommand): status, reload, force party and test vote (only with `permitirTestes`).

Path in the **Realm Menu** (with ImperiumEssentials): **Kits and rewards › Vote for the server** (with a "vote today" badge until you
vote) and **Kits and rewards › Vote ranking**; administration under **Staff › Votes (admin)**.

Screens follow the standard Imperium screen layout: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu**
(ImperiumEssentials only) and **Close**; dangerous actions ask for confirmation. Each screen uses the viewer's game language and never
grants more than the commands.

## Commands
### Players (free)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /votar | `/votar` | Lists, today's votes, your votes and the party | free | Screen |
| links | `/votar links` | The clickable link list in chat | free | Chat |
| /topvotos | `/topvotos` | Month's top and your position | free | Screen |

### Administration (`imperiumvotos.admin`; the console can always run them)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /votosadmin | `/votosadmin` | Opens the Admin tab | `imperiumvotos.admin` | Screen |
| status | `/votosadmin status` | Plugin and receiver summary | `imperiumvotos.admin` | Chat |
| recarregar | `/votosadmin recarregar` | Reloads config, languages and data | `imperiumvotos.admin` | Chat |
| testar | `/votosadmin testar <nick> [--site=<list>] [--momento=<ms>]` | Simulates a real vote (counts and rewards; default `Teste`); the same nick + list + moment never pays twice. Only with `permitirTestes` (test server) | `imperiumvotos.admin` | Chat |
| festa | `/votosadmin festa` | Forces a party now (doesn't touch the counter) | `imperiumvotos.admin` | Chat |

JHS-Votifier's `/testvote` also goes through this plugin.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumvotos.admin` | Administrators | All of `/votosadmin` and the Admin tab |

## Configuration
File: `mods/ImperiumHub_ImperiumVotos/config.json` (created with 7 public lists and **empty links**, no reward commands).
Reload: `/votosadmin recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&6Votos&8] &r` | Chat message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone of the "day" (today's vote, streak, ranking month) |
| `sites[]` | Hyvote, HytaleServerIndex, Hylist.io, HytaleTop100, HytaleServers.club, hytaleserverlist.me, hytale-servers.com | `/votar` lists, in order; each with `nome`, `link` (empty = "coming soon"), `servico` (name the list sends in the vote) and `chave` (short id) |
| `recompensas.comandos` | empty | Console commands on every vote (offline: run when the player joins) |
| `recompensas.mensagem` | empty (default text) | Message on receiving |
| `festa.ativo` | `true` | Enables the vote party |
| `festa.votosNecessarios` | `50` | Server votes per party |
| `festa.anunciarFaltando` | `[10, 5, 3, 1]` | Alerts of how many votes are left |
| `festa.comandosPorJogador` | empty | Commands for each online player at the party |
| `festa.comandosGlobais` | empty | Commands run once at the party |
| `sequencia.ativo` | `true` | Enables the daily streak |
| `sequencia.marcos[]` | 3 (no announcement), 7 and 30 (announced), no commands | Milestones (`dias`, `comandos`, `anunciar`) |
| `lembrete.ativo` | `true` | Reminder for players who haven't voted today |
| `lembrete.minutos` | `30` | Repeats the reminder every so many minutes (minimum 5) |
| `lembrete.segundosAoEntrar` | `60` | First reminder after joining (minimum 5) |
| `offline.diasGuardar` | `30` | Days an offline vote's reward stays stored |
| `offline.segundosAposEntrar` | `5` | Wait after login before delivering |
| `offline.maxPorEntrega` | `20` | Stored rewards delivered per round |
| `anuncio.ativo` | `true` | Tells everyone in chat when someone votes |
| `aceitarListaDesconhecida` | `true` | Counts votes from lists that aren't registered |
| `nomeListaDesconhecida` | `OutraLista` | Name used for them |
| `topTamanho` | `10` | Ranking size (1–50) |
| `segundosPorComando` | `10` | Maximum wait for each console command |
| `segundosSalvar` | `30` | Disk save interval (minimum 5) |
| `permitirTestes` | `false` | Enables the test vote (test server only; keep `false`) |

Variables: `{nick}`, `{uuid}`, `{site}`, `{sequencia}`, and for the party `{votos}` and `{festa}`. Commands without the leading slash.
Money prizes (`money add {nick} 100`) with ImperiumEssentials 1.4.2+ automatically get a unique reference and never credit twice.
Data: `dados/votos.json` (atomic swap + `.bak`; an unreadable file is never overwritten). Texts: `idiomas/pt-BR.lang` and
`idiomas/en-US.lang`.

**`/votar` header:** it ships neutral ("Vote for the server"). To show your server's name, edit the `votar.cabecalho` and
`tela.cab-votar` keys of the files in `idiomas/` and run `/votosadmin recarregar`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
plugin's own config class, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit log.
Reward commands (which run on the console) can only be changed with `imperiumcore.config.comandos`; object lists (`sites[]`, milestones)
are read-only there and edited in the file.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumvotos`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/votosadmin recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes:
- **No database (factory default):** everything lives in a file (`dados/votos.json`). Votes, rewards, party, streak, ranking, screens
  and audit work normally.
- **With a MariaDB/MySQL database:** ImperiumCore copies (mirrors) the data to the `votos_espelho` table, for a website, panel or
  backup: `jogador` (total, months, streak, per list), `sem_dono` (rewards waiting), `festa`, `servidor_mes` and `servidor_total`. The
  **file remains the source of truth**: the game never depends on the database. Only what changed is written; if the database goes
  down, pending changes are re-sent automatically when it comes back.

To enable: create `mods/ImperiumHub_ImperiumCore/espelho.json` with `"ligado": true`, `"segundos"` and a `"banco"` block (`host`,
`porta`, `base`, `usuario`, `senha`). The plugin does not create the table: create it once in your database with:

```sql
CREATE TABLE IF NOT EXISTS votos_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

To disable: `"ligado": false` in `espelho.json` (or delete the file). The startup log says whether the mirror is on.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.3` (1.4+ for the settings panel).

**Integrates with (optional — works without them)**
- **JHS-Votifier** — receives votes from the lists (needed in practice: without it, only the test vote). Turn off its own rewards,
  announcements, party, streak and offline votes so nothing is rewarded twice.
- **ImperiumEssentials** (1.4.2+) — shows up in the **Realm Menu** (Kits and rewards category, with the "vote today" badge; the panel
  under Staff), screens get **Back to menu** and money prizes paid by console never credit twice.
- **LuckPerms** — give `imperiumvotos.admin` to staff and autocomplete nodes.

**Recommended**
- **ImperiumMissoes** (vote quests) · any economy for money prizes.

## Do not use with

| Mod | Type | What happens | What to do |
|---|---|---|---|
| JHS-Votifier | Conflict | It is the vote receiver and must stay installed, but it has its own rewards, announcement, reminder, vote party, streaks and offline votes. With those on, players get rewards and messages twice (its streak feature can even fire the same vote twice). | Use JHS-Votifier only as the receiver: turn off its rewards, chat announcement and reminder, vote party, streaks and offline votes. |
| EssentialsPlus (economy) or any other mod that owns `/money` | Coexists (automatic) | The plugin checks who owns `/money`. If it is not ImperiumEssentials 1.4.2+, it does not run `/money`: the money part of the reward is not credited (it is logged); the rest of the reward is delivered normally. Nothing is ever paid twice. | For money rewards, let ImperiumEssentials 1.4.2+ own `/money`; otherwise prefer item or key rewards. |

## Installation
1. Stop the server.
2. Put `ImperiumCore`, `JHS-Votifier` and `ImperiumVotos-1.3.3.jar` in `mods/`.
3. In JHS-Votifier, turn off its rewards, announcements, party, streak and offline votes.
4. Start the server; fill in `sites[].link`, `recompensas.comandos` and the party and milestone commands; optionally put your server's
   name in `votar.cabecalho` and `tela.cab-votar` (`idiomas/` folder).
5. `/votosadmin recarregar`. On the first real vote from each list, check the service name in the log and adjust `sites[].servico` if
   needed.

## How to translate
Texts live in `.lang` files (`key = text`, `&` colour codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` is complete. On first start the plugin copies both to `mods/ImperiumHub_ImperiumVotos/idiomas/`; edit the copy and run
`/votosadmin recarregar`. Missing keys fall back to the original file. Each player sees screens and replies in their own game language
(pt → pt-BR, en → en-US; anything else → the server default). Other languages without recompiling (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumVotos` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the `=` →
`/imperiumcore idioma conferir ImperiumVotos <code>` → restart.

## Audit and logs
The plugin writes to the **ImperiumCore central audit log** (append-only journal with a hash chain; browse it with `/auditoria`, Realm
Menu › Staff), with the reason for each refusal:
- `voto.receber` (ok or refused: invalid nick, unknown list, invalid list name), `voto.vincular` (votes from a never-seen nick counted on
  their first login), `voto.expirar` (stored rewards that expired).
- `recompensa.voto`, `recompensa.sequencia`, `recompensa.festa`, `recompensa.festa-global`, `festa.votos`.
- `operacao.retomar` (check after a crash) and staff: `admin.painel`, `admin.recarregar`, `admin.festa`, `admin.testar`.

**Nothing paid twice:** every vote becomes a Core single-use operation with an id taken from the vote itself (player + list + time);
streak and party too. A stored reward only leaves the list when its proof is saved; after a crash, anything without proof is left
**pending for staff** in `/auditoria` › Operations — never retried or undone on its own.

**Safe mode:** if the audit journal stops writing, no reward is paid (stored ones stay stored), that moment's party is not paid and test
/forced party are refused; counting, ranking, queries and screens keep working. **Technical log:** warnings and errors in
`mods/ImperiumHub_ImperiumCore/logs/ImperiumVotos/YYYY-MM-DD.jsonl`.

## FAQ
- **I voted while offline. Did I lose the reward?** No: the vote counts immediately and the reward is delivered when you join.
- **I voted and nothing happened.** Check that JHS-Votifier received the vote and that the list name matches `sites[].servico`.
- **A new list sent a vote.** With `aceitarListaDesconhecida: true`, it counts as `OutraLista`; register it later using the name in the log.
- **When does the party happen?** Every `festa.votosNecessarios` server votes; chat warns when it's close.
- **`/votosadmin testar` is refused.** The test gives a real reward, so it ships turned off; turn on `permitirTestes` only on a test
  server.

## Version history
- **1.3.4** (2026-12-23) — `/votosadmin status` and `recarregar` in both languages (in the requester's language).
- **1.3.3** (23/12/2026) — neutral texts and defaults (no name, website or store of the original server — yours goes in the config and in `idiomas/`).
- **1.3.2** — options editable in the ImperiumCore 1.4+ settings panel.
- **1.3.1** — security review: a stored reward only leaves the list once its proof is saved; economy checked; test only with
  `permitirTestes`.
- **1.3.0** — ImperiumCore central audit, single-use operations for vote/streak/party, safe mode, per-player language and technical log.
- **1.2.0** — screens (Vote, Monthly ranking, Admin) and Realm Menu entry.
- **1.1.x** — optional database mirror (MariaDB/MySQL) and fixes.
- **1.0.0** — first version: rewards, offline votes, party, streak and ranking.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.en.md) | Chat and announcements between server and Discord. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.en.md) | Essential commands: economy, homes, warps, kits, punishments. |
| <img src="../ImperiumLive/icone.png" alt="" width="32"> | [ImperiumLive](../ImperiumLive/README.en.md) | Migrated: now ships inside ImperiumDiscord. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.en.md) | Playtime ranking with rewards. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.en.md) | Timed VIP ranks (LuckPerms). |
