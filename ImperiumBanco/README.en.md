<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumBanco — personal bank with statement, per-rank limit and controlled interest

> Version 1.2.3 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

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
- Limit per permission level (the highest one counts) and VIP bonus.
- Daily interest on the day's lowest balance, with per-player cap, server cap (proportional split) and minimum balance.
- Statement with the reason for staff adjustments.
- Safety: a single queue for every operation; the wallet is only charged if the account is saved (and vice versa); one file per
  account with atomic swap and `.bak`; an unreadable account is locked.
- Nothing paid twice: deposit, withdrawal, interest and adjustment are ImperiumCore single-use operations (a crash never pays twice).
- Optional copy of balance and statement to a MariaDB/MySQL database (to show in the player's private panel on a website).
- Every `config.json` option editable in game with ImperiumCore 1.4+.

## Screens
`/banco` opens a tabbed screen:
- **Bank** — bank, wallet, rank limit, usage bar, 10%/25%/50%/all shortcuts and a typed amount to deposit or withdraw.
- **Statement** — last 15 movements.
- **Admin** — with `imperiumbanco.admin` (`/bancoadm`): status, reload, view a player's account (picked from a list of online players)
  and adjust the balance (with confirmation).

Path in the **Realm Menu** (with ImperiumEssentials): **Money and trade › Realm Bank** and **Staff › Bank (admin)**.

Screens follow the standard Imperium screen layout: path at the top (Menu › Mod › Tab), tabs, **Back**, **Home**, **Back to menu**
(ImperiumEssentials only) and **Close**. Each screen uses the viewer's game language and never grants more than the commands.

## Commands
### Players
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /banco | `/banco` | Opens the bank screen | free | Screen |
| depositar | `/banco depositar <amount>` | Stores money from the wallet in the bank | free | Chat |
| sacar | `/banco sacar <amount>` | Takes money from the bank to the wallet | free | Chat |
| saldo | `/banco saldo` | Bank balance, wallet and limit | free | Chat |
| extrato | `/banco extrato` | Latest movements | free | Chat |

### Administration (`imperiumbanco.admin`; the console can do everything)
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /bancoadm | `/bancoadm` | Opens the Admin tab | `imperiumbanco.admin` | Screen |
| status | `/bancoadm status` | Status, totals, interest and database | `imperiumbanco.admin` | Chat |
| recarregar | `/bancoadm recarregar` | Reloads config, texts and accounts | `imperiumbanco.admin` | Chat |
| ver | `/bancoadm ver <nick>` | A player's account and statement | `imperiumbanco.admin` | Chat |
| ajustar | `/bancoadm ajustar <nick> <amount> <reason>` | Adjusts the balance (use `-` to remove; reason without spaces; goes to the statement) | `imperiumbanco.admin` | Chat |
| fechar | `/bancoadm fechar` | Closes the day now and pays interest (only with `permitirTestes`, lab use) | `imperiumbanco.admin` | Chat |
| teste | `/bancoadm teste <action> <nick> <amount>` | Test account (only with `permitirTestes`, lab use) | `imperiumbanco.admin` | Chat |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumbanco.admin` | Administrators | `/bancoadm` and the Admin tab |
| `imperiumbanco.vip` | VIP | +50% limit (node and bonus configurable in `permissaoVip` and `bonusVip`) |
| `imperiumbanco.nivel.<classe>` | Rank group | That level's limit (default: `plebeu`, `militar`, `baixanobreza`, `clero`, `medianobreza`, `altanobreza`, `soberano`, `prestigio`) |

**Default rank classes:** the `plebeu`, `militar`… levels are the rank classes of an example server. On your server you can (a) give
these nodes to your LuckPerms groups, (b) replace `niveis[]` with your own ranks — each level has `permissao` (the node), `nome` (shown on
screen) and `limite` —, e.g. `{"permissao": "imperiumbanco.nivel.iron", "nome": "Iron", "limite": 50000}`, or (c) empty the list and use
only `limitePadrao` for everyone.

## Configuration
File: `mods/ImperiumHub_ImperiumBanco/config.json`. Reload: `/bancoadm recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&6Banco&8] &r` | Chat message prefix |
| `fusoHorario` | `America/Sao_Paulo` | Time zone of the day rollover (interest) |
| `limitePadrao` | `10000` | Limit for players without any level node |
| `niveis[]` | Plebeu 25k · Militar 100k · Baixa Nobreza 400k · Clero 1M · Média Nobreza 2.5M · Alta Nobreza 5M · Soberano 10M · Prestígio 10M | Levels with `permissao`, `nome` and `limite` (the highest one the player has counts) |
| `permissaoVip` | `imperiumbanco.vip` | VIP node |
| `bonusVip` | `0.5` | VIP limit bonus (0.5 = +50%; 0–5) |
| `valorMinimo` | `1` | Smallest deposit/withdrawal |
| `segundosEntreOperacoes` | `2` | Wait between two operations by the same player (0–60) |
| `extratoMax` | `60` | Movements kept per account on disk (10–500) |
| `rendimento.ligado` | `true` | Enables daily interest |
| `rendimento.taxaDia` | `0.001` | Share of the day's lowest balance paid at rollover (0.1% a day; max 1%) |
| `rendimento.tetoJogadorDia` | `250` | Interest cap per player per day |
| `rendimento.tetoServidorDia` | `15000` | Server cap per day (above it, everyone gets proportionally less) |
| `rendimento.saldoMinimo` | `1000` | Lowest daily balance that earns interest |
| `rendimento.exigeTerJogado` | `true` | Only players who joined that day earn interest |
| `espelho.ligado` | `true` | Copies balance and statement to the database, **if there is a connection** (without one, it does nothing) |
| `espelho.segundos` | `30` | Copy interval, in seconds (10–600) |
| `espelho.extratoMax` | `200` | Movements kept per player in the database (20–2000) |
| `banco` | empty | Own MariaDB/MySQL connection (`host`, `porta`, `base`, `usuario`, `senha`); empty = no own connection |
| `usarBancoDaPonte` | `true` | With `banco` empty, uses ImperiumPonte's connection if it is installed |
| `permitirTestes` | `false` | Enables `/bancoadm fechar` and `/bancoadm teste` (lab only; keep `false`) |

Data: `dados/contas/<uuid>.json` (+ `.bak`) and `dados/estado.json`. Texts: `idiomas/pt-BR.lang` and `idiomas/en-US.lang`.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, every `config.json` option above can be edited in game from **Realm Menu › Staff › Settings**
(`/imperiumconfig`, permission `imperiumcore.config.editar`): current value, default, range and description; the value is checked by the
plugin's own config class, the previous file becomes `.bak`, the plugin reloads immediately and every change goes to the audit log. The
`banco` connection (it has a password) never shows on screen; `permissaoVip` can only be changed with `imperiumcore.config.comandos`; the
`niveis[]` list is read-only there and edited in the file.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumbanco`, web editor), with autocomplete through `/permissoes dar <group|player> <name> <Tab>`.

Without Core 1.4, edit `config.json` and run `/bancoadm recarregar` — everything works the same.

## Database (optional)
The plugin works in two modes:
- **No database (factory default):** with `banco` empty and no ImperiumPonte, nothing tries to connect. Accounts, statement, interest,
  screens and audit work with just the files in the plugin folder.
- **With a MariaDB/MySQL database:** each account's balance and statement are copied to the `banco_conta` and `banco_extrato` tables,
  to show in the player's own private panel on a website (never on a public profile). The **file remains the source of truth**: database
  down = the game keeps going and the copy is redone when it comes back.

To enable: fill in `banco` (`host`, `porta`, `base`, `usuario`, `senha`) in `config.json` and create the tables:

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

Without the tables, the plugin warns once in the log and simply doesn't copy. To disable: `espelho.ligado = false` (or leave `banco`
empty and set `usarBancoDaPonte = false`). `/bancoadm status` and the startup log say whether there is a connection.

## Without a database / with a database (`banco.ligado`)
> (Applies from the upcoming version listed first in the Version history.)
- **No database — `"banco": { "ligado": false }` (factory default):** everything works with the plugin folder files only: data, screens, rankings, single operations and audit (ImperiumCore local journal). Nothing tries to connect.
- **With a database — `"ligado": true`:** each account's balance and statement also go to a MariaDB/MySQL database (for a website or panel). Use this plugin's own `banco` connection or leave it empty with `usarBancoDaPonte = true` to use ImperiumPonte's (if that one says `ligado: false`, it is not used). The file stays the source of truth; database down = the game goes on and pending writes are resent.
- **Upgrading from an older version:** without the key in `config.json`, the plugin decides once at startup — on if there was already a connection (here or in Ponte), off otherwise — and writes the value to the file. Nothing changes for existing users.
- The key lives only in the file (the panel's Settings screen hides the whole connection, which has a password).

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.3` (1.4+ for the settings panel).

**Integrates with (optional — works without them)**
- **VaultUnlocked** + an economy — the server wallet (needed in practice: without an economy, deposits and withdrawals are refused).
- **ImperiumEssentials** (1.4.2+) — shows up in the **Realm Menu** (Money and trade category; the admin panel under Staff), screens get
  **Back to menu**, and it is the economy with double-payment protection.
- **EssentialsPlus** — can be the wallet economy (through VaultUnlocked).
- **LuckPerms** — level and VIP nodes, with autocomplete.
- **ImperiumPonte** — reuses its database connection.

**Recommended**
- **ImperiumRankup** (ranks that unlock bigger limits) · **ImperiumVip**.

## Installation
1. Stop the server.
2. Put `ImperiumCore` and `ImperiumBanco-1.2.3.jar` in `mods/`.
3. Install VaultUnlocked and an economy registered in it (ImperiumEssentials works); LuckPerms recommended.
4. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumBanco/`.
5. Adapt the levels to your server's ranks (see "Default rank classes") or use only `limitePadrao`, give `imperiumbanco.vip` to VIPs and
   `imperiumbanco.admin` to admins, and run `/bancoadm recarregar`.

## How to translate
Texts live in `.lang` files (key = text): `pt-BR` is the default and `en-US` has the screens and messages in English (the command
descriptions shown in `/help`, keys `cmd.*` and `arg.*`, are still in Portuguese in this version). To change a text, edit the copy the
plugin creates in `mods/ImperiumHub_ImperiumBanco/idiomas/` and run `/bancoadm recarregar`. Each player sees screens in their own game
language (pt → pt-BR, en → en-US; anything else → the server default). Missing keys fall back to the default. For a new language (e.g.
`es-ES.lang`), copy `en-US.lang`, translate it and put it in the same folder.

## Audit and logs
The bank writes to the **ImperiumCore central audit log** (append-only journal with a hash chain; browse it with `/auditoria`, Realm
Menu › Staff):
- `dinheiro.banco.depositar` / `dinheiro.banco.sacar` — who, amount, wallet and account before and after, and the reason for each refusal
  (limit, not enough in the wallet, locked account, request too fast, safe mode…).
- `dinheiro.banco.rendimento` — each daily credit (account, amount, day, cut by the server cap).
- `dinheiro.banco.ajustar` — staff adjustments (who, target, amount, reason, before/after).
- `admin.conta.ver`, `admin.recarregar`, `admin.painel.abrir`, `admin.dia.fechar`, `admin.teste`, `banco.conta.travada`,
  `operacao.retomar`; configuration changes through the Core panel.

**Nothing paid twice:** deposit, withdrawal, interest and adjustment are Core single-use operations, recorded as pending **before**
touching the balance; the id goes into the account file together with the entry. Double click, two admins or a restart midway →
"request already recorded". After a crash, the account file decides; anything the wallet didn't confirm is left **pending for staff** in
`/auditoria` › Operations — never retried or refunded on its own.

**Safe mode:** if the audit journal stops writing, the bank refuses withdrawals and staff adjustments (with a warning) and postpones the
day's interest until the journal is back; deposits, statement, balance and queries keep working. **Technical log:** warnings and errors in
`mods/ImperiumHub_ImperiumCore/logs/ImperiumBanco/YYYY-MM-DD.jsonl`.

The wallet balance itself belongs to the economy provider; the bank records the before/after the wallet reported at that moment.

## FAQ
- **Can other players see how much I have in the bank?** No. Rankings only see the wallet; on the website (if any), the statement only
  shows in your own panel.
- **I deposited at 23:59 and withdrew at 00:01. Did it earn interest?** No. Interest is on the day's lowest balance.
- **My rank dropped and my limit got smaller. Do I lose money?** No. What is stored stays; you just can't add more.
- **What if the wallet refuses the withdrawal?** The money goes back to the bank and the movement stays in the statement; an uncertain
  reply is left pending for staff.
- **How do I turn off interest?** `rendimento.ligado = false` and `/bancoadm recarregar` (or from the Settings screen).
- **Amounts show as "R$".** In this version the currency symbol is fixed; the amounts themselves follow your server's economy.

## Version history
- **1.2.5** (23/12/2026) — truly OPTIONAL database, centralized in ImperiumCore 1.4.3 (requires Core 1.4.3+): `banco.ligado` key (factory default `false`; an old config migrates by itself keeping what it used) and nothing from the original server in texts/defaults.
- **1.2.3** — options editable in the ImperiumCore 1.4+ settings panel.
- **1.2.2** — economy: only the ImperiumEssentials 1.4.3+ stable refusal code counts as "not paid"; anything else is left pending for staff.
- **1.2.1** — security review: deposit as a single-use operation, adjustment identified by account + amount + reason, economy checked,
  real author of screen buttons.
- **1.2.0** — ImperiumCore central audit, single-use withdrawal, interest and adjustments, safe mode, per-player language and technical log.
- **1.1.0** — tabbed screens, admin panel on screen, Realm Menu entry, pt-BR and en-US texts.
- **1.0.1** — security review (single queue, value validation, cap per typed amount).
- **1.0.0** — first version.

## License
All rights reserved. Free to use on any server (including monetized servers); reselling, re-uploading or redistributing the plugin,
modified or not, is not allowed. See LICENSE in LICENCA.md.
