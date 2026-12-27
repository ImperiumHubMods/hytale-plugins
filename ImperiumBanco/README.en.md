![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumBanco-1.2.6)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumbanco)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumBanco — personal bank with statement, per-rank limit and controlled interest

> Version 1.2.6 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
The Bank lets players **store money from their wallet** in an account of their own. What is in the bank **is hidden from everyone**:
wealth rankings only see the wallet.

The account has a **statement** (deposits, withdrawals, interest and staff adjustments), a **limit** that grows with rank (VIP gets +50%)
and a **small daily interest**, capped so it never inflates the economy: only on the day's lowest balance, only for players who played
that day, with per-player and server-wide caps.

Everything happens on its own screen (`/banco`), with 10%, 25%, 50% and all buttons, or through commands that accept values such as
`10k`, `2.5mi`, `25%`, `metade` (half) and `tudo` (all).

## Features
- Screen with bank balance × wallet, limit bar, quick buttons, typed amount and latest movements.
- Flexible values: `1000`, `1.500`, `1500.50`, `10k`, `2.5mi`, `25%`, `metade`, `tudo`.
- Limit per permission level (the highest one counts) and VIP bonus. Went up a level and down later? What is stored stays; you just
  can't deposit more.
- Daily interest on the day's lowest balance, with per-player cap, server cap (proportional split) and minimum balance.
- Statement with the reason for staff adjustments.
- Safety: a single queue for every operation; the wallet is only charged if the account is saved (and vice versa); one file per
  account with atomic swap and `.bak`; an unreadable account is locked and never overwritten.
- Nothing paid twice: deposit, withdrawal, interest and adjustment are ImperiumCore single-use operations (a crash never pays twice).
- Optional database (MariaDB/MySQL), off by default: copy of balance and statement to show in the player's private panel on a website.
- Every `config.json` option editable in game through the ImperiumCore settings panel.

## Screens
`/banco` opens a tabbed screen:
- **Bank** — bank, wallet, rank limit, usage bar, 10%/25%/50%/all shortcuts and a typed amount to deposit or withdraw.
- **Statement** — last 15 movements.
- **Admin** — with `imperiumbanco.admin` (`/bancoadm`): status, reload, view a player's account (picked from a list of online players)
  and adjust the balance (with confirmation).

Path in the **Realm Menu** (with ImperiumEssentials): **Money and trade › Realm Bank** and **Staff › Bank (admin)**.

Screens follow the standard Imperium screen layout: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu**
(ImperiumEssentials only) and **Close**; dangerous actions ask **Confirm/Cancel**. Each screen uses the viewer's game language and never
grants more than the commands. On the console, `/banco` prints the summary as text.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /banco | `/banco` | Opens the bank screen | free | Screen |
| depositar | `/banco depositar <amount>` | Moves money from the wallet into the bank | free | Chat |
| sacar | `/banco sacar <amount>` | Moves money from the bank to the wallet | free | Chat |
| saldo | `/banco saldo` | Bank, wallet, limit, level and interest forecast | free | Chat |
| extrato | `/banco extrato` | Last 10 movements | free | Chat |

### Administration (`imperiumbanco.admin`)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /bancoadm | `/bancoadm` | Opens the Admin tab | `imperiumbanco.admin` | Screen |
| status | `/bancoadm status` | Status, totals, interest and database | `imperiumbanco.admin` | Chat |
| recarregar | `/bancoadm recarregar` | Reloads config, texts and accounts | `imperiumbanco.admin` | Chat |
| ver | `/bancoadm ver <nick>` | A player's account and statement (nick or UUID) | `imperiumbanco.admin` | Chat |
| ajustar | `/bancoadm ajustar <nick> <amount> <reason>` | Adjusts the balance (use `-` to remove; reason without spaces; goes to the statement) | `imperiumbanco.admin` | Chat |
| fechar | `/bancoadm fechar` | Closes the day now and pays interest (only with `permitirTestes`) | `imperiumbanco.admin` | Chat |
| teste | `/bancoadm teste <depositar\|sacar\|marcar\|dar\|carteira> <nick> <amount>` | Test account with no player (only with `permitirTestes`) | `imperiumbanco.admin` | Chat |

`fechar` and `teste` are testing tools: they are refused while `permitirTestes` is `false` (the default). An adjustment is identified by
account + amount + reason: to repeat an identical adjustment, use another reason.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumbanco.admin` | Administrators | `/bancoadm` and the Admin tab |
| `imperiumbanco.vip` | VIP | +50% limit (node and bonus configurable in `permissaoVip` and `bonusVip`) |
| `imperiumbanco.nivel.<classe>` | Rank group | That level's limit (default: `iniciante`, `aprendiz`, `veterano`, `elite`, `mestre`, `heroi`, `lenda`, `prestigio`) |
| `imperium.ver-invisiveis` | Staff | See invisible players (EssentialsPlus /vanish) in nick suggestions and player pickers (node shared by all Imperium plugins) |

**Example levels:** `iniciante`, `aprendiz`… are only examples. On your server you can (a) give those nodes to your LuckPerms groups,
(b) replace `niveis[]` with your own ranks — each level has `permissao` (the node), `nome` (shown on screen) and `limite` —, for example
`{"permissao": "imperiumbanco.nivel.iron", "nome": "Iron", "limite": 50000}`, or (c) clear the list and use only `limitePadrao` for
everyone.

## Configuration
File: `mods/ImperiumHub_ImperiumBanco/config.json`. Reload: `/bancoadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&6Banco&8] &r` | Chat message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone for the day rollover (interest) |
| `limitePadrao` | `10000` | Limit for players with no level node |
| `niveis[]` | Iniciante 25k · Aprendiz 100k · Veterano 400k · Elite 1M · Mestre 2.5M · Herói 5M · Lenda 10M · Prestígio 10M | Levels with `permissao`, `nome` and `limite` (the highest the player has counts) |
| `permissaoVip` | `imperiumbanco.vip` | VIP node |
| `bonusVip` | `0.5` | VIP limit bonus (0.5 = +50%; 0–5) |
| `valorMinimo` | `1` | Smallest deposit/withdrawal |
| `segundosEntreOperacoes` | `2` | Wait between two operations by the same player (0–60) |
| `extratoMax` | `60` | Movements kept per account on disk (10–500) |
| `rendimento.ligado` | `true` | Turns daily interest on |
| `rendimento.taxaDia` | `0.001` | Share of the day's lowest balance paid at rollover (0.1% a day; max 1%) |
| `rendimento.tetoJogadorDia` | `250` | Interest cap per player per day |
| `rendimento.tetoServidorDia` | `15000` | Server cap per day (above it, everyone gets proportionally less) |
| `rendimento.saldoMinimo` | `1000` | Lowest daily balance that earns interest |
| `rendimento.exigeTerJogado` | `true` | Only players who joined that day earn interest |
| `banco.ligado` | `false` | Turns the database on (see "Database (optional)") |
| `banco.host`, `porta`, `base`, `usuario`, `senha` | empty, `3306` | MariaDB/MySQL connection (only used with `banco.ligado = true`) |
| `espelho.ligado` | `true` | With the database on, copies balance and statement to it |
| `espelho.segundos` | `30` | Copy interval in seconds (10–600) |
| `espelho.extratoMax` | `200` | Movements kept per player in the database (20–2000) |
| `usarBancoDaPonte` | `true` | With the `banco` connection empty, tries a shared connection for internal use; without one, does nothing. You can set it to `false` |
| `permitirTestes` | `false` | Enables `/bancoadm fechar` and `/bancoadm teste` (testing only; keep `false`) |

Data: `dados/contas/<uuid>.json` (+ `.bak`) and `dados/estado.json`. Texts: `idiomas/pt-BR.lang` and `idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With ImperiumCore (1.4.3+, already required), every `config.json` option above can be edited in game on the **Realm Menu › Staff ›
Settings** screen (`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value
is checked by the config class itself, the previous file becomes `.bak`, the plugin reloads at once and every change goes to the audit.
The `banco` block (it has a password) and `usarBancoDaPonte` never show on screen — they change only in the file; `permissaoVip` only
changes with `imperiumcore.config.comandos`; the `niveis[]` list is edited in the file.

This plugin's permissions show in the `/permissoes` catalog (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumbanco`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

If you prefer, edit `config.json` and use `/bancoadm recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes, chosen by `banco.ligado`:
- **No database — `"banco": { "ligado": false }` (factory default):** everything runs only on the files in the plugin folder: accounts,
  statement, interest, screens, single-use operations and audit (ImperiumCore local journal). Nothing tries to connect.
- **With database — `"ligado": true` + connection:** besides the files, each account's balance and statement are copied to the
  `banco_conta` and `banco_extrato` tables in MariaDB/MySQL, to show in the player's own private panel on a website (never on a public
  profile). The **file stays the source of truth**: database down = the game goes on and the copy is redone when it comes back.
  What changes: only that copy for the website; the game works the same in both modes.

**To turn it on:** in `config.json`, set `"ligado": true` and fill `host`, `porta`, `base`, `usuario` and `senha` inside `banco`, then
use `/bancoadm recarregar`. The plugin **does not create the tables**: the schema ships in the download package and is this:

```sql
CREATE TABLE IF NOT EXISTS banco_conta (
  uuid CHAR(36) NOT NULL PRIMARY KEY, nick VARCHAR(16) NOT NULL,
  saldo DECIMAL(15,2) NOT NULL DEFAULT 0, limite DECIMAL(15,2) NOT NULL DEFAULT 0,
  rendido_total DECIMAL(15,2) NOT NULL DEFAULT 0, depositado_total DECIMAL(15,2) NOT NULL DEFAULT 0,
  sacado_total DECIMAL(15,2) NOT NULL DEFAULT 0, atualizado_em DATETIME NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS banco_extrato (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY, uuid CHAR(36) NOT NULL,
  tipo ENUM('DEPOSITO','SAQUE','RENDIMENTO','AJUSTE') NOT NULL, valor DECIMAL(15,2) NOT NULL,
  saldo_depois DECIMAL(15,2) NOT NULL, descricao VARCHAR(120) NOT NULL DEFAULT '', momento DATETIME NOT NULL,
  KEY ix_uuid (uuid, id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Without the tables, the plugin warns in the log and simply doesn't copy. **To turn it off:** `"ligado": false` (or just
`espelho.ligado = false`). `/bancoadm status` and the startup log say whether the database is on.

**Upgrading from an earlier version:** with no `banco.ligado` key in the file, the plugin decides once at startup — on if a connection
was already filled in, off otherwise — and writes the value to `config.json`. Nothing changes for those already using a database.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.

**Integrates with (optional — works without)**
- **VaultUnlocked** + an economy — the server wallet (needed in practice: with no economy, deposits and withdrawals are refused).
- **ImperiumEssentials** (1.4.2+) — shows in the **Realm Menu** (Money and trade category; the admin panel under Staff), the screen gets
  **Back to menu** and it can be the wallet economy (through VaultUnlocked).
- **EssentialsPlus** — can be the wallet economy (through VaultUnlocked); players in /vanish are left out of nick suggestions.
- **LuckPerms** — level and VIP nodes, with autocomplete.

**Recommended**
- **ImperiumRankup** (ranks that unlock higher limits) · **ImperiumVip**.

## Do not use with

No known conflicts with third-party mods as of this version. Found one? Open an issue on GitHub.

## Installation
1. Stop the server.
2. Put `ImperiumCore` (1.4.3+) and `ImperiumBanco-1.2.5.jar` in `mods/`.
3. Install VaultUnlocked and an economy registered in it (ImperiumEssentials works); LuckPerms recommended.
4. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumBanco/` (database off).
5. Match the levels to your server's ranks (see "Example levels") or use only `limitePadrao`, give `imperiumbanco.vip` to VIPs and
   `imperiumbanco.admin` to administrators, and use `/bancoadm recarregar`.

Uninstall: remove the jar. Stored money stays in the account files (`dados/contas/`): before removing it for good, ask players to
withdraw or give the balances back through your economy (`/bancoadm ver <nick>` shows how much each one has).

## How to translate
Texts live in `.lang` files (`key = text`, `&` color codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` ships complete (screens, messages and command descriptions). On first start the plugin copies both to
`mods/ImperiumHub_ImperiumBanco/idiomas/`; edit the copy and use `/bancoadm recarregar`. A missing key comes from the original file.
Screens and replies follow the recipient's game language (pt → pt-BR, en → en-US; other → server default). Other languages without
recompiling: `/imperiumcore idioma exportar ImperiumBanco` → copy `idiomas/_modelo.lang` to `idiomas/<code>.lang` → translate after the
`=` → `/imperiumcore idioma conferir ImperiumBanco <code>` → restart.

## Audit and logs
The bank writes to the **ImperiumCore central audit** (append-only journal with a hash chain; view it with `/auditoria`, Realm Menu ›
Staff):
- `dinheiro.banco.depositar` / `dinheiro.banco.sacar` — who, amount, wallet and account before and after, and the reason for each refusal
  (limit, not enough in the wallet, locked account, request too fast, safe mode…).
- `dinheiro.banco.rendimento` — each daily credit (account, amount, day, cut by the server cap).
- `dinheiro.banco.ajustar` — staff adjustments (who, target, amount, reason, before/after).
- `admin.conta.ver`, `admin.recarregar`, `admin.painel.abrir`, `admin.dia.fechar`, `admin.teste`, `banco.conta.travada`,
  `operacao.retomar`; config changes through the Core panel.

**Nothing paid twice:** deposit, withdrawal, interest and adjustment are Core single-use operations, recorded as pending **before** the
balance changes; the id goes into the account file together with the entry. Double click, two admins or a restart in the middle →
"request already recorded". After a crash, the account file decides; whatever the wallet did not confirm (empty answer or economy error)
stays **pending for staff** under `/auditoria` › Operations — never repeated or refunded on its own. Only a clear refusal from the economy
counts as "nothing changed".

**Safe mode:** if the audit journal stops writing, the bank refuses withdrawals and staff adjustments (with a notice) and postpones the
day's interest until logging is back; deposits, statement, balance and queries keep working.

**Technical log:** warnings and errors in `mods/ImperiumHub_ImperiumCore/logs/ImperiumBanco/YYYY-MM-DD.jsonl`.

The wallet balance itself belongs to the economy provider; the bank records the before/after the wallet reported at that moment.

## FAQ
- **Can other players see how much I have in the bank?** No. Rankings only see the wallet; on the website (if there is a database), the
  statement shows only on your own panel.
- **Do I need a database?** No. It ships turned off and everything works with files.
- **I deposited at 23:59 and withdrew at 00:01. Did it earn interest?** No. Interest is on the day's lowest balance.
- **My rank dropped and the limit got smaller. Do I lose money?** No. What is stored stays; you just can't deposit more.
- **What if the wallet refuses the withdrawal?** The money returns to the bank and the movement shows in the statement; an uncertain
  answer stays pending for staff.
- **How do I turn interest off?** `rendimento.ligado = false` and `/bancoadm recarregar` (or on the Settings screen).
- **Amounts show as "R$".** In this version the currency symbol is fixed; the amounts themselves follow your server's economy.

## Version history
- **1.2.6** (23/12/2026) — server currency through ImperiumCore 1.4.4+ (previously a fixed "R$"); `/bancoadm status` and `reload` in the requester's language; example factory levels (`iniciante`…`lenda`, `prestigio`).
- **1.2.5** (2026-12-23) — truly optional database (requires ImperiumCore 1.4.3+): `banco.ligado` key, off by default; old configs
  migrate on their own keeping what they used; neutral texts and defaults.
- **1.2.3** — options editable in the ImperiumCore 1.4+ settings panel.
- **1.2.2** — economy: only the explicit refusal from ImperiumEssentials 1.4.3+ counts as "not paid"; anything else stays pending for staff.
- **1.2.1** — security review: deposit as a single-use operation, adjustment identified by account + amount + reason, economy checked,
  real actor for screen buttons.
- **1.2.0** — ImperiumCore central audit, single-use operations for withdrawal, interest and adjustments, safe mode, per-player language
  and technical log.
- **1.1.0** — tabbed screens, admin panel on screen, Realm Menu entry, pt-BR and en-US texts.
- **1.0.1** — security review (single queue, amount validation, cap per typed amount).
- **1.0.0** — first version.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and
translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository
(github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.en.md) | Virtual clan storage on claimed land. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.en.md) | Essential commands: economy, homes, warps, kits, punishments. |
| <img src="../ImperiumGeradores/icone.png" alt="" width="32"> | [ImperiumGeradores](../ImperiumGeradores/README.en.md) | Creature drop generators, lag-free. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.en.md) | Chest that sells its contents at shop price. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.en.md) | Timed VIP ranks (LuckPerms). |
