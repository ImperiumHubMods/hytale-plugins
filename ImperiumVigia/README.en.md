![](banner.png)

**[⬇️ Download (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumVigia-1.0.2)** · **[⬇️ Download on CurseForge](https://www.curseforge.com/hytale/mods/imperiumvigia)** · [💬 Help on Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Report an issue](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumVigia — staff AI agents connected to the server, safely and with human approval

> ⚠️ **This plugin is now part of ImperiumRegistro.** Everything described here ships inside **ImperiumRegistro 1.2.3** (or newer) and
> this separate jar no longer gets updates. Install only ImperiumRegistro and remove `ImperiumVigia` from the `mods/` folder — your configuration keeps working.

> Version 1.0.2 · Hytale >=0.8.0 <0.9.0 (tested on 0.8.3) · Java 25 · Author: ImperiumHub

## What it does
Gives your staff's AI agents (monitoring, support) an **internal, signed** HTTP door into the server, in three levels:
- **Level 1 — read:** status (TPS, memory, uptime, players, worlds), online players (no IPs), latest warnings/errors per plugin, audit
  and block-log lookup, pending items and a **live event** queue (join, quit, death, new error, alert, request, journal failure) via
  long-polling.
- **Level 2 — safe actions:** broadcast in chat, private message, staff alert, reload the config of a plugin from a list **you** define,
  and reply on Discord in the channels you allowed. Everything goes out sanitised and tagged **[IA]**.
- **Level 3 — approval only:** punish, give item, give money, VIP, rollback, restart, permission, announcement and decide a pending
  operation. The agent **only creates the request**; a staff member approves it **in game**. Execution of each type sits behind a switch
  that is **off by default** and a command template written by you.

## Features
- Ships **off and closed**: the door only opens with the master switch on, an internal IP set and the source IP list filled in (empty list
  = refuse everything; `0.0.0.0` only with a list).
- One key per agent (HMAC-SHA256 of method, path with query, time, nonce and body sha256). 60 s window, nonce unique for 10 min,
  constant-time comparison. The key is generated **only from the console** and **never** shows up in logs, screens or chat — only its
  fingerprint. It lives in `chaves.json`, an owner-only file (600 where the file system supports it).
- 60 requests per minute per agent, body up to 64 KB, parameters validated one by one, responses with up to 500 items + cursor.
- No free-form console command: only the fixed route list. Reloads and level-3 templates are lines written by the owner.
- **Approval with an exact preview:** before saying "yes", the person sees the exact command line that will run and confirms with a code.
  Each template placeholder becomes exactly **one** argument (free text in quotes, nothing starting with `-`); a placeholder with no value
  = the request is approved but not executed.
- Everything the agent does becomes a `vigia.*` audit event with actor `ia:<agent>` (private message text is never stored).
- Emergency button: `/vigia desligar <agent>` (or on the screen) refuses the agent immediately.
- Imperium-style screens in pt-BR and en-US, and `config.json` options editable in game with ImperiumCore 1.4+.

## Screens
- `/vigia` — tabs **Status** · **Agents** (on/off, usage per minute, last call, key fingerprint) · **Requests** (approval queue, with a
  confirmation showing exactly what will be done) · **Activity** (latest calls) · **Alerts** (AI alerts).

Path in the **Realm Menu** (with ImperiumEssentials): **Staff › Vigia**.

Screens follow the standard Imperium layout (path at the top, tabs, Back, Home, Back to menu with ImperiumEssentials, Close; dangerous
actions ask Confirm/Cancel). Every click checks the permission and calls the same service as the command.

## Commands
### Staff
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| /vigia | `/vigia` | Opens the panel (on the console, shows help) | `imperiumvigia.ver` | Screen |
| status (`estado`) | `/vigia status` | Door, agents, audit, actions | `imperiumvigia.ver` | Chat |
| pedidos (`fila`) | `/vigia pedidos` | Approval queue | `imperiumvigia.aprovar` | Chat |
| aprovar (`sim`) | `/vigia aprovar <id> [code]` | Without a code: shows the exact line and the code; with the code: approves (player only, in game) | `imperiumvigia.aprovar` | Chat |
| recusar (`nao`) | `/vigia recusar <id> [reason]` | Refuses the request (player only, in game) | `imperiumvigia.aprovar` | Chat |

### Administration
| Command | Syntax | What it does | Permission | Screen or chat |
|---|---|---|---|---|
| ligar / desligar (`on` / `off`) | `/vigia ligar <agent>` · `/vigia desligar <agent>` | Per-agent switch | `imperiumvigia.admin` | Chat |
| geral | `/vigia geral <ligar\|desligar>` | Master switch (opens/closes the door) | `imperiumvigia.admin` | Chat |
| recarregar (`reload`) | `/vigia recarregar` | Reloads config, languages, keys and door | `imperiumvigia.admin` | Chat |
| idioma (`lang`) | `/vigia idioma <exportar\|conferir> <code>` | Translations | `imperiumvigia.admin` | Chat |
| chave (`key`) | `vigia chave <gerar\|revogar\|ver> <agent>` | Agent keys — **server console only** | console | Console |

## Permissions
| Node | Who should have it | What it unlocks |
|---|---|---|
| `imperiumvigia.ver` | Staff | `/vigia` panel and `/vigia status` (door, agents, audit, actions) |
| `imperiumvigia.aprovar` | Administration | Level-3 request queue: approve or refuse (player only, in game, with a code) |
| `imperiumvigia.admin` | Server owner | Agent and master switches, reload, languages; also receives the alerts |
| `imperiumvigia.alertas` | Staff | Receive the AI's alerts in game (node configurable in `permissaoAlertas`) |

## API (contract v1)
Base `http://<internal-ip>:<port>/vigia/v1`. Headers: `X-Vigia-Agente`, `X-Vigia-Hora` (epoch ms), `X-Vigia-Nonce` (uuid),
`X-Vigia-Assinatura` = `hex(HMAC-SHA256(key, METHOD\npath?query\ntime\nnonce\nhex(sha256(body))))`.
Response: `{"ok":true,"dados":…,"agente":"…","hora":…}` or `{"ok":false,"erro":"code","msg":"…"}`.
Errors: 400 parametro · 401 assinatura/hora · 403 origem/agente-desligado/acao-desligada/fora-da-lista · 404 caminho · 405 metodo ·
409 nonce/jogador-offline · 413 corpo-grande · 429 limite (with `tentarEm`) · 503 ocupado/auditoria.

| Route | Method | Parameters |
|---|---|---|
| `/status` | GET | — |
| `/players` | GET | — |
| `/erros` | GET | `plugin`, `desde` |
| `/auditoria` | GET | `jogador`, `plugin`, `tipo`, `desde`, `ate`, `cursor`, `limite` |
| `/registro` | GET | `x`, `y`, `z`, `mundo`, `raio` (≤100), `desde`, `ate`, `jogador`, `limite` |
| `/pendencias` | GET | — |
| `/eventos` | GET | `cursor`, `espera` (≤25 s), `limite` |
| `/pedidos` | GET / POST | GET: `etapa`, `agente`, `limite` · POST: `{"tipo":…,"motivo":…, …}` |
| `/acao/avisar` | POST | `{"texto"}` |
| `/acao/privada` | POST | `{"jogador","texto"}` |
| `/acao/alerta` | POST | `{"texto","gravidade":"info\|aviso\|critico"}` |
| `/acao/recarregar` | POST | `{"alvo"}` (name from the config's `recarregar` list) |
| `/acao/discord` | POST | `{"canal","texto"}` |

Dates: epoch ms, `YYYY-MM-DD` or ISO-8601. Request types (level 3): `punir`, `dar_item`, `dar_dinheiro`, `vip`, `desfazer`, `reiniciar`,
`permissao`, `anuncio`, `decidir_operacao`.

Python example (standard library):
```python
import hashlib, hmac, json, time, uuid, urllib.request
key = bytes.fromhex(open("myagent.chave").read().strip())
def call(method, path, body=b""):
    t, nonce = str(int(time.time()*1000)), str(uuid.uuid4())
    text = "\n".join([method, path, t, nonce, hashlib.sha256(body).hexdigest()])
    sig = hmac.new(key, text.encode(), hashlib.sha256).hexdigest()
    req = urllib.request.Request("http://INTERNAL-IP:8770" + path, data=body or None, method=method,
        headers={"X-Vigia-Agente": "myagent", "X-Vigia-Hora": t, "X-Vigia-Nonce": nonce, "X-Vigia-Assinatura": sig})
    return json.load(urllib.request.urlopen(req, timeout=40))
print(call("GET", "/vigia/v1/status"))
```

## Configuration
File: `mods/ImperiumHub_ImperiumVigia/config.json` (written owner-only). Reload: `/vigia recarregar`.

| Key | Default | What it does |
|---|---|---|
| `idioma` | `pt-BR` | Server default language |
| `prefixo` | `&8[&bVigia&8] &r` | Chat message prefix |
| `ligado` | `false` | Master switch (`false` = the door doesn't even open) |
| `http.endereco` | `127.0.0.1` | IP the door listens on (default: this machine only) — for agents on another machine, put the server's **internal** IP (`0.0.0.0` only with the IP list) |
| `http.porta` | `8770` | HTTP port (1024–65535) |
| `http.ipsPermitidos` | empty | Accepted source IPs (empty = refuse everything) |
| `http.threads` | `8` | HTTP server threads (2–32; never the world's) |
| `limites.pedidosPorMinuto` | `60` | Requests per minute per agent (1–600) |
| `limites.corpoMaxBytes` | `65536` | Maximum body size (1024–65536) |
| `limites.itensMax` | `500` | Items per response (1–500) |
| `limites.esperaMaxSegundos` | `25` | Maximum long-poll wait (1–25) |
| `limites.janelaSegundos` | `60` | Signature time tolerance (10–60) |
| `limites.nonceMinutos` | `10` | Time a nonce can't repeat |
| `limites.textoMax` | `200` | Maximum length of sent texts (20–500) |
| `limites.filaEventos` | `5000` | Events kept in the live queue (100–50000) |
| `limites.longPollPorAgente` | `2` | Simultaneous long-polls per agent (1–4) |
| `agentes` | one sample agent (`assistente`) | Agent name (a-z, 0-9, `_`, `-`) → `ligado`. Replace with your agents' names |
| `acoes.avisar` / `privada` / `alerta` / `recarregar` | `true` | Level-2 actions |
| `acoes.discord` | `false` | Reply on Discord (needs ImperiumDiscord and the channels filled in) |
| `recarregar` | `vigia`, `registro` | Short name → **fixed** command line (the agent only picks the name) |
| `discord.canais` | `suporte`, `abrir-ticket`, `comandos` (empty) | Short name → channel id where the AI may reply (empty = not allowed) |
| `discord.canalAlertas` | empty | Staff channel for AI alerts (empty = in game only) |
| `pedidos.executar` | all `false` | Level-3 type → execute after approval |
| `pedidos.modelos` | empty | Type → command line with `{jogador}` `{item}` `{quantidade}` `{valor}` `{grupo}` `{duracao}` `{motivo}` `{texto}` `{operacao}` |
| `pedidos.expiraHoras` | `24` | Hours until a pending request expires (1–168) |
| `pedidos.maxPendentesPorAgente` | `20` | Pending requests per agent (1–200) |
| `permissaoAlertas` | `imperiumvigia.alertas` | Permission of who receives the AI alerts |
| `retencaoLogDias` | `30` | Days of technical log |
| `laboratorio` | `false` | Enables the console approval simulation (development tests). **Never** turn it on on a real server |

Keys live in `chaves.json`, separate from the config.

## Settings panel (ImperiumCore 1.4+)
With **ImperiumCore 1.4+**, the `config.json` options can be edited in game from **Realm Menu › Staff › Settings** (`/imperiumconfig`,
permission `imperiumcore.config.editar`): current value, default, range and description; the value is validated by the config class
itself, the previous file becomes `.bak`, the plugin reloads on the spot and every change goes to the audit.

For safety, the master switch, actions, agents, requests, reload list, Discord and retention only change with the
`imperiumcore.config.comandos` permission (Core 1.4.1+). Address, port, allowed IPs and `laboratorio` **never** show up on the screen,
and keys stay only in `chaves.json`.

This plugin's permissions show up in the `/permissoes` catalogue (Realm Menu › Staff › Permissions) and in **LuckPerms** (`/lp tree
imperiumvigia`, web editor), with autocomplete via `/permissoes dar <grupo|jogador> <name> <Tab>`.

Without Core 1.4, edit `config.json` and use `/vigia recarregar` — everything works the same.

## Database (optional)
ImperiumVigia **has no database of its own**: requests, keys, activity and events live in files in the plugin folder.
- **Without ImperiumCore:** ImperiumVigia writes its own audit journal; the `/auditoria` and `/erros` routes are limited and item/money
  requests are refused at execution (there's no single-use operation to guarantee nothing goes out twice).
- **With ImperiumCore 1.3.3+:** the audit goes to the Core's central audit (and, if the Core is connected to a MariaDB/MySQL database, it
  follows the Core's copy). Audit lookup, per-plugin errors and single-use operations for item/money start working.

## Compatibility and recommendations

**Requirements (mandatory)**
- Hytale `>=0.8.0 <0.9.0` (tested on server 0.8.3) · Java 25. No other plugin.

**Integrates with (optional — works without)**
- **ImperiumCore** 1.3.3+ — central audit, lookup, per-plugin errors and single-use operations for item/money. 1.4+ for the settings
  panel (1.4.1+ for the protected options).
- **ImperiumRegistro** — `/registro` route (block-log lookup).
- **ImperiumEssentials** 1.4+ — entry in the **Realm Menu** (Staff) and a **Back to menu** button.
- **ImperiumDiscord** 1.2+ — replies and alerts on Discord.
- **LuckPerms** — grant permissions per group and node autocomplete.

**Recommended**
- Keep the door on the internal network only and the IP list with the single IP the agents call from.

## Installation
1. Stop the server.
2. Put `ImperiumVigia-1.0.2.jar` in `mods/` (preferably with ImperiumCore).
3. Start the server; `config.json` is created in `mods/ImperiumHub_ImperiumVigia/`, with everything off.
4. In `config.json`, fill in `http.endereco` (internal IP), `http.ipsPermitidos` and your agents' names in `agentes`.
5. On the console: `vigia chave gerar <agent>` for each agent and hand the key to the agent through a safe channel.
6. Give `imperiumvigia.ver` to staff, `imperiumvigia.aprovar` to approvers and `imperiumvigia.admin` to the owner.
7. `/vigia geral ligar` (or `ligado: true` + `/vigia recarregar`).

Uninstall: `/vigia geral desligar` or remove the jar.

## How to translate
Texts live in `.lang` files (`key = text`, `&` colour codes and `{{name}}` placeholders — keep the placeholders): `pt-BR` is the default
and `en-US` ships complete. For another language: `/vigia idioma exportar es-ES` → translate `idiomas/modelo-es-ES.lang` after the `=` →
rename it to `es-ES.lang` → `/vigia idioma conferir es-ES` → `/vigia recarregar`. Command descriptions in `/help` come only in pt-BR and
en-US.

## Audit and logs
- Events `vigia.consulta`, `vigia.acao.*`, `vigia.pedido.criar|aprovar|recusar|executar`, `vigia.agente.*`, `vigia.geral.*`,
  `vigia.chave.gerar|revogar` and `vigia.recusado` (signature, time, nonce, origin, path, method, parameter, limit, agent off — up to 30
  per minute), with actor `ia:<agent>` or the nick of whoever acted. With ImperiumCore, look them up in `/auditoria`.
- Own technical log in `logs/vigia-YYYY-MM-DD.log` (30 days), with no key, signature, nonce or body.

## FAQ
- **Can the AI give items on its own?** No. Item/money is level 3: it needs a person's "yes" in game (with a code), the type's switch on, a
  command template written by you and ImperiumCore's single-use operation (never delivers twice).
- **The request was approved and nothing happened.** The type's switch in `pedidos.executar` is `false`, the template is empty or a
  placeholder had no value — the request's note says why.
- **The door doesn't open.** Check `ligado`, `http.endereco` and `http.ipsPermitidos` (an empty list refuses everything); `/vigia status`
  shows the reason.
- **What if a key leaks?** `vigia chave revogar <agent>` on the console (or turn the agent off on the screen) and generate another.
- **Can I expose the door to the internet?** Don't. It was made for the internal network, behind the IP list.

## Version history
- **1.0.2** (2026-12-23) — factory `http.endereco` is now `127.0.0.1` (this machine only) and the sample agent is `assistente`; existing configs keep their values.
- **1.0.1** (2026-12-23) — `config.json` editable in the ImperiumCore 1.4+ settings panel (sensitive options protected by
  `imperiumcore.config.comandos`; address, port, IPs and `laboratorio` kept off the screen); level-3 approval with the exact line and one
  argument per placeholder.
- **1.0.0** — first version: levels 1 and 2, level-3 queue with in-game approval (execution off), panel, pt-BR/en-US.

## License
Copyright © 2026 ImperiumHub. All rights reserved. Free to use on any Hytale server, personal or commercial. You may configure and translate it freely. Reselling or redistributing the plugin, original or modified, outside CurseForge and the official repository (github.com/ImperiumHubMods/hytale-plugins) is not allowed.

## Works great with

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.en.md) | Chat and announcements between server and Discord. |
| <img src="../ImperiumFiltro/icone.png" alt="" width="32"> | [ImperiumFiltro](../ImperiumFiltro/README.en.md) | Migrated: now ships inside ImperiumCore. |
| <img src="../ImperiumGuarda/icone.png" alt="" width="32"> | [ImperiumGuarda](../ImperiumGuarda/README.en.md) | Escalating punishments, no-fly zones and combat tag. |
| <img src="../ImperiumIdioma/icone.png" alt="" width="32"> | [ImperiumIdioma](../ImperiumIdioma/README.en.md) | Migrated: now ships inside ImperiumCore. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.en.md) | Block and chest logging with rollback. |
