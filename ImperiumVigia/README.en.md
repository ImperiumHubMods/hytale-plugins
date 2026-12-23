<img src="icone.png" alt="" width="96" align="right">

[Português](README.md) · **English** · [All plugins](../README.en.md)

# ImperiumVigia — staff AI agents connected to the server, safely and with human approval

> Hytale 0.8.x · server · pt-BR (default) and en-US · works on its own

## What it does
Gives your staff AI agents (monitoring, support) an **internal** door into the server:
- **Level 1 — read-only:** state (TPS, memory, uptime, players, worlds), online players (no IP), latest warnings/errors per
  plugin, audit log and block-log lookup, pending items and a **live event feed** (join, leave, death, new error, alert,
  request, journal outage) through long-polling.
- **Level 2 — safe actions:** chat notice, private message, staff alert, reload the config of a plugin from the list **you**
  defined, reply on Discord in the channels you allowed. Everything is cleaned and tagged **[IA]**.
- **Level 3 — approval only:** punish, give item/money, VIP, undo, restart, permissions, announcement, decide a pending
  operation. The agent **only creates the request**; a staff member approves it **in game** (`/vigia pedidos`). Execution of
  each type sits behind a switch that is **off by default**.

## Security
- Ships **off** and closed: the port only opens with the main switch on, an internal IP set and the source-IP allow list
  filled (empty list = refuse everything; `0.0.0.0` only with a list).
- One key per agent (HMAC-SHA256 over method, path with query, time, nonce and the body sha256). 60 s window, nonce unique for
  10 min, constant-time comparison. Keys are generated from the **console** (`vigia chave gerar <agent>`) with `SecureRandom`,
  stored in an owner-only file (600) and **never** shown in logs, screens or chat — only the fingerprint.
- 60 requests per minute per agent, body up to 64 KB, every parameter validated, responses with up to 500 items + cursor.
- No free-form console command: only the fixed route list. Reloads and level-3 templates are lines **you** write.
- Everything the agent does becomes a `vigia.*` audit event with actor `ia:<agent>` (private-message text is never stored).
- Emergency button: `/vigia desligar <agent>` (or the screen) refuses the agent immediately.

## Screens (`/vigia` or Kingdom Menu › Staff)
State · Agents (on/off, use per minute, last call, key fingerprint) · Requests (approval queue; the confirmation shows exactly
what will run) · Activity (latest calls) · AI alerts.

## Commands
| Command | What it does | Permission |
|---|---|---|
| `/vigia` | opens the panel | `imperiumvigia.ver` |
| `/vigia status` | port, agents, audit log, actions | `imperiumvigia.ver` |
| `/vigia desligar <agent>` · `ligar <agent>` | per-agent switch | `imperiumvigia.admin` |
| `/vigia geral <ligar\|desligar>` | main switch (opens/closes the port) | `imperiumvigia.admin` |
| `/vigia pedidos` | approval queue | `imperiumvigia.aprovar` |
| `/vigia aprovar <id> [code]` · `recusar <id> [reason]` | decide a request (player only, in game); without the code it shows the EXACT line that will run | `imperiumvigia.aprovar` |
| `/vigia recarregar` | config, languages, keys and port | `imperiumvigia.admin` |
| `/vigia idioma <exportar\|conferir> <code>` | community translations | `imperiumvigia.admin` |
| `vigia chave <gerar\|revogar\|ver> <agent>` | agent keys (**console only**) | console |

AI alerts go to holders of `imperiumvigia.alertas` (configurable) or `imperiumvigia.admin`.

## Permissions
| Node | Who should have it | What it grants |
|---|---|---|
| `imperiumvigia.ver` | Staff | `/vigia` panel and `/vigia status` (port, agents, audit log, actions) |
| `imperiumvigia.aprovar` | Administration | Level 3 request queue: approve or refuse (player only, in game, with code) |
| `imperiumvigia.admin` | Server owner | Switch agents and the main switch, reload, languages; also receives alerts |
| `imperiumvigia.alertas` | Staff | Receive in game the alerts sent by the AI (node configurable in `permissaoAlertas`) |

## API (contract v1)
Base `http://<internal-ip>:<port>/vigia/v1`. Headers: `X-Vigia-Agente`, `X-Vigia-Hora` (epoch ms), `X-Vigia-Nonce` (uuid),
`X-Vigia-Assinatura` = `hex(HMAC-SHA256(key, METHOD\npath?query\ntime\nnonce\nhex(sha256(body))))`.
Reply: `{"ok":true,"dados":…,"agente":"…","hora":…}` or `{"ok":false,"erro":"code","msg":"…"}`.
Errors: 400 parametro · 401 assinatura/hora · 403 origem/agente-desligado/acao-desligada/fora-da-lista · 404 caminho ·
405 metodo · 409 nonce/jogador-offline · 413 corpo-grande · 429 limite (with `tentarEm`) · 503 ocupado/auditoria.

| Route | Method | Parameters |
|---|---|---|
| `/status` | GET | — |
| `/players` | GET | — |
| `/erros` | GET | `plugin`, `desde` |
| `/auditoria` | GET | `jogador`, `plugin`, `tipo`, `desde`, `ate`, `cursor`, `limite` |
| `/registro` | GET | `x`,`y`,`z`, `mundo`, `raio` (≤100), `desde`, `ate`, `jogador`, `limite` |
| `/pendencias` | GET | — |
| `/eventos` | GET | `cursor`, `espera` (≤25 s), `limite` |
| `/pedidos` | GET / POST | GET: `etapa`, `agente`, `limite` · POST: `{"tipo":…,"motivo":…, …}` |
| `/acao/avisar` | POST | `{"texto"}` |
| `/acao/privada` | POST | `{"jogador","texto"}` |
| `/acao/alerta` | POST | `{"texto","gravidade":"info\|aviso\|critico"}` |
| `/acao/recarregar` | POST | `{"alvo"}` (name from the config list) |
| `/acao/discord` | POST | `{"canal","texto"}` |

Dates: epoch ms, `YYYY-MM-DD` or ISO-8601. Example clients (Python and bash) in the project's `exemplos/` folder.

Python example (standard library):
```python
import hashlib, hmac, json, time, uuid, urllib.request
key = bytes.fromhex(open("heimdall.chave").read().strip())
def call(method, path, body=b""):
    t, nonce = str(int(time.time()*1000)), str(uuid.uuid4())
    text = "\n".join([method, path, t, nonce, hashlib.sha256(body).hexdigest()])
    sig = hmac.new(key, text.encode(), hashlib.sha256).hexdigest()
    req = urllib.request.Request("http://INTERNAL-IP:8770" + path, data=body or None, method=method,
        headers={"X-Vigia-Agente": "heimdall", "X-Vigia-Hora": t, "X-Vigia-Nonce": nonce, "X-Vigia-Assinatura": sig})
    return json.load(urllib.request.urlopen(req, timeout=40))
print(call("GET", "/vigia/v1/status"))
```

## Configuration (`mods/ImperiumHub_ImperiumVigia/config.json`)
`ligado` (main) · `http.endereco` / `http.porta` / `http.ipsPermitidos` · `limites` · `agentes` (name → on) · `acoes`
(avisar, privada, alerta, recarregar, discord) · `recarregar` (short name → fixed command line) · `discord.canais` (name → id)
and `discord.canalAlertas` · `pedidos.executar` (type → true/false, all false) · `pedidos.modelos` (type → command line with
`{jogador}` `{item}` `{quantidade}` `{valor}` `{grupo}` `{duracao}` `{motivo}`…; each placeholder becomes exactly ONE argument, free text quoted and nothing starting with `-`; a placeholder without a value = not run) · `pedidos.expiraHoras` · `laboratorio`
(**never** in production). Keys live apart, in `chaves.json` (600).

## Compatibility and recommendations
- **Requires:** nothing.
- **Integrates with:** ImperiumCore 1.3.3+ (central audit log, lookup, errors, single-use operation for items/money — without
  it Vigia keeps its own journal and refuses to run item/money requests), ImperiumRegistro (`/registro` route),
  ImperiumEssentials 1.4+ (Kingdom Menu entry), ImperiumDiscord 1.2+ (Discord replies and alerts).
- **Recommended:** keep the port on the internal network and the allow list with the single IP the agents call from.

## How to translate
`/vigia idioma exportar es-ES` → translate `idiomas/modelo-es-ES.lang` → rename to `es-ES.lang` →
`/vigia idioma conferir es-ES` → `/vigia recarregar`. Command descriptions in `/help` stay pt-BR/en-US (they live in the jar).

## Audit log and logs
Events `vigia.consulta`, `vigia.acao.*`, `vigia.pedido.*`, `vigia.agente.*`, `vigia.chave.*`, `vigia.recusado` (up to 30/min).
Own technical log in `logs/vigia-YYYY-MM-DD.log` (30 days), with no key, signature, nonce or body.

## FAQ
- **Can the AI give items on its own?** No. Items/money are level 3: they need a staff "yes" in game, the type switch on and
  the ImperiumCore single-use operation (never delivered twice).
- **What if a key leaks?** `vigia chave revogar <agent>` on the console (or turn the agent off on the screen) and make a new one.
- **Can I expose the port to the internet?** Don't. It is built for the internal network, behind the IP allow list.

## Version history
- **1.0.0** — first version: levels 1 and 2, level-3 queue with in-game approval (execution off), panel, pt-BR/en-US.
