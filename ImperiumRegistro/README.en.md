<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumRegistro — block, container and item logging with rollback, inventory backups and screens

Find out who broke, placed, took from a chest or killed — and undo it with a preview. Keeps inventory backups (the item
data, not a picture) on death, logout, teleport and every N minutes, and returns them without duplication. Screens in
Portuguese and English; runs on its own.

## What it does
- Logs: block place/break (player, creature, explosion), fire and liquids destroying blocks, items going in and out of
  chests and benches, dropped/picked items, doors/levers/buttons, deaths (cause and killer), join/leave/world change, chat and
  commands (sensitive arguments hidden).
- Inspector, filtered lookup, rollback/restore with preview and confirmation, and "undo this rollback".
- Inventory backups: return everything, some items, or deliver into a chest.

## What makes it different
- **No lost trail:** local append-only journal flushed to disk every 250 ms, with a sequence number and a hash chain — any
  edited or deleted line shows up in `/registroadm conferir`. Optional MariaDB with automatic resend when it comes back.
- **No duplication:** every return/rollback is a single-use operation written before delivery; repeating, double clicks, two
  admins or a crash mid-way never deliver twice. Delivered items carry an invisible origin mark.
- **Chest-theft rollback done right:** puts items back by taking them from the thief's inventory (online); never recreates
  items on its own; taking 10 and putting 4 back counts as a theft of 6. Anything that can't be proven goes to staff, fully logged.
- **Safe mode:** if the disk fails, item/block actions are blocked until it recovers.

## Screens (`/registro` or Realm Menu › Staff)
Inspector · Lookup (button filters, paged results, detail and "go there") · Rollback/Restore (wizard: what → where → when →
who → preview → confirm) · Inventories (backups by player and reason, item by item, return all, return selected, deliver to
chest) · Statistics (health, daily volume, top authors, pending operations, latest warnings) · Settings (what to log,
periodic copy).

## Commands
| Command | What it does |
|---|---|
| `/registro` (`/reg`) | opens the screen |
| `/registro inspetor` | toggles the inspector |
| `/registro pesquisar u:player t:2h r:10 a:break b:block` | lookup |
| `/registro pagina [n]`, `/registro perto [radius]` | next page; what happened nearby |
| `/registro desfazer <filter>`, `/registro refazer <filter>` | preview (nothing changes) |
| `/registro confirmar <id>` | runs exactly the preview |
| `/registro inventario <nick>`, `ver <id>`, `backup <nick>`, `devolver <id> [slots]`, `bau <id> <world x y z>` | inventory backups |
| `/registroadm estado`, `conferir`, `operacoes`, `operacao <id> concluida\|desfeita <reason>`, `reabrir`, `idioma`, `recarregar` | administration |

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumregistro.usar` | Staff | Open the `/registro` screen (Kingdom Menu › Staff) |
| `imperiumregistro.inspetor` | Staff | Inspector mode: click a block or chest and see who changed it |
| `imperiumregistro.pesquisar` | Staff | Search the history (player, area, period, action type) |
| `imperiumregistro.desfazer` | Moderation | Undo (rollback) changes in an area limited by the maximum radius |
| `imperiumregistro.desfazer.global` | Administration | Undo on the whole server (no radius) |
| `imperiumregistro.inventario` | Moderation | View players' inventory backups |
| `imperiumregistro.inventario.devolver` | Moderation | Give an inventory backup back to the player |
| `imperiumregistro.inventario.redevolver` | Administration | Reopen and give back an already used backup |
| `imperiumregistro.admin` | Administration | Status, reload and the plugin's Settings screen |
| `imperiumregistro.admin.decidir` | Administration | Decide an operation left inconclusive (finish or undo) |

## Configuration
`config.json`: language, database (optional; off by default), what to log (per type, ignored worlds and blocks), backups
(interval, death, logout, teleport, world change, how many to keep), rollback limits (max radius, max changes), retention.
The Settings screen changes the main ones.

## Compatibility and recommendations
- **Requires:** Hytale 0.8.x. Nothing else.
- **Integrates with (optional):** ImperiumCore 1.3+ (database and central audit: operations show there and sessions/commands
  stay with it), ImperiumEssentials 1.3+ (Realm Menu entry).
- **Recommended:** MariaDB for big servers (fast lookup and statistics). Without a database everything works from the journal.
- Can run next to CoreProtect (uses `/registro`, not `/co`).

## How to translate
`/registroadm idioma exportar es-ES` → translate `idiomas/modelo-es-ES.lang` → rename it to `es-ES.lang` →
`/registroadm recarregar` → `/registroadm idioma conferir es-ES`. Each player sees their client language.

## Audit and logs
Hash-chained journal (`diario/`), operations (`operacoes.jsonl`), daily technical log (`logs/`, with level, event and
correlation id), latest warnings on the Statistics screen and in `/registroadm estado`.

## What Hytale does not let us log yet
Bucket liquids, plant growth, pistons, hoppers moving items with nobody looking, automatic item pickup (only the key
"pick up") and sign text. They will be added when the game exposes them.

## FAQ
- **Can a rollback wipe another player's build?** No: each block only goes back if it is still as the log left it; if someone
  changed it later, it is skipped and counted as a conflict.
- **What if the server crashes during a return?** On restart the item mark is checked: delivered → done; never started →
  undone; unsure → stays reserved and staff decides. It never re-delivers on its own.
- **Does it work without a database?** Yes (file mode).

## Version history
- **1.0.1** — logging, inspector, lookup and statistics; rollback/restore and inventory returns off by default (back in 1.1); sturdier journal (broken line, invalid UTF-8, partial write).
- **1.0.0** — first version: logging, inspector, lookup, rollback/restore with preview, inventory backup and return,
  screens, pt-BR and en-US.
