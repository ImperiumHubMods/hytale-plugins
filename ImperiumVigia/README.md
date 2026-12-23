<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumVigia — agentes de IA da equipe ligados ao servidor, com segurança e aprovação humana

> Hytale 0.8.x · servidor · pt-BR (padrão) e en-US · funciona sozinho

## O que faz
Dá aos agentes de IA da sua equipe (monitoramento, suporte) uma porta **interna** para o servidor:
- **Nível 1 — leitura:** estado (TPS, memória, uptime, jogadores, mundos), jogadores online (sem IP), últimos avisos/erros por
  plugin, pesquisa na auditoria e no registro de blocos, pendências e uma fila de **eventos ao vivo** (entrada, saída, morte,
  erro novo, alerta, pedido, queda do diário) por long-polling.
- **Nível 2 — ações seguras:** avisar no chat, mensagem privada, alerta para a equipe, recarregar a configuração de um plugin da
  lista que **você** definiu, responder no Discord nos canais que você permitiu. Tudo sai limpo e marcado **[IA]**.
- **Nível 3 — só com aprovação:** punir, dar item/dinheiro, VIP, desfazer, reiniciar, permissões, anúncio, decidir operação
  pendente. O agente **só cria o pedido**; uma pessoa da equipe aprova **no jogo** (`/vigia pedidos`). A execução de cada tipo
  fica atrás de um interruptor **desligado por padrão**.

## Segurança (o que torna isto seguro de ligar)
- Nasce **desligado** e fechado: a porta só abre com o interruptor geral ligado, um IP interno configurado e a lista de IPs
  de origem preenchida (lista vazia = recusa tudo; `0.0.0.0` só com lista).
- Cada agente tem a sua chave (HMAC-SHA256 do método, caminho com query, hora, nonce e sha256 do corpo). Janela de 60 s,
  nonce único por 10 min, comparação em tempo constante. A chave é gerada no **console** (`vigia chave gerar <agente>`) com
  `SecureRandom`, gravada num arquivo só do dono (600) e **nunca** aparece em log, tela ou chat — só a impressão digital.
- 60 pedidos por minuto por agente, corpo de até 64 KB, parâmetros validados um a um, respostas com até 500 itens + cursor.
- Nenhum comando livre de console: só a lista fixa de rotas. Recargas e modelos de nível 3 são linhas escritas **por você**.
- Tudo o que o agente faz vira evento de auditoria `vigia.*` com ator `ia:<agente>` (texto de mensagem privada nunca é gravado).
- Botão de emergência: `/vigia desligar <agente>` (ou na tela) recusa o agente na hora.

## Telas (`/vigia` ou Menu do Reino › Equipe)
Estado · Agentes (ligar/desligar, uso por minuto, última chamada, impressão digital da chave) · Pedidos (fila de aprovação
com confirmação que mostra exatamente o que será feito) · Atividade (últimas chamadas) · Alertas da IA.

## Comandos
| Comando | O que faz | Permissão |
|---|---|---|
| `/vigia` | abre o painel | `imperiumvigia.ver` |
| `/vigia status` | porta, agentes, auditoria, ações | `imperiumvigia.ver` |
| `/vigia desligar <agente>` · `ligar <agente>` | interruptor por agente | `imperiumvigia.admin` |
| `/vigia geral <ligar\|desligar>` | interruptor geral (abre/fecha a porta) | `imperiumvigia.admin` |
| `/vigia pedidos` | fila de aprovação | `imperiumvigia.aprovar` |
| `/vigia aprovar <id> [código]` · `recusar <id> [motivo]` | decide um pedido (só jogador, no jogo); sem código mostra a linha EXATA que será executada | `imperiumvigia.aprovar` |
| `/vigia recarregar` | config, idiomas, chaves e porta | `imperiumvigia.admin` |
| `/vigia idioma <exportar\|conferir> <codigo>` | traduções da comunidade | `imperiumvigia.admin` |
| `vigia chave <gerar\|revogar\|ver> <agente>` | chaves dos agentes (**só console**) | console |

Quem recebe os alertas da IA: `imperiumvigia.alertas` (configurável) ou `imperiumvigia.admin`.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumvigia.ver` | Equipe | Painel `/vigia` e `/vigia status` (porta, agentes, auditoria, ações) |
| `imperiumvigia.aprovar` | Administração | Fila de pedidos de nível 3: aprovar ou recusar (só jogador, no jogo, com código) |
| `imperiumvigia.admin` | Dono do servidor | Ligar/desligar agentes e o interruptor geral, recarregar, idiomas; também recebe os alertas |
| `imperiumvigia.alertas` | Equipe | Receber no jogo os alertas enviados pela IA (nó configurável em `permissaoAlertas`) |

## API (contrato v1)
Base `http://<ip-interno>:<porta>/vigia/v1`. Cabeçalhos: `X-Vigia-Agente`, `X-Vigia-Hora` (epoch ms), `X-Vigia-Nonce` (uuid),
`X-Vigia-Assinatura` = `hex(HMAC-SHA256(chave, MÉTODO\ncaminho?query\nhora\nnonce\nhex(sha256(corpo))))`.
Resposta: `{"ok":true,"dados":…,"agente":"…","hora":…}` ou `{"ok":false,"erro":"código","msg":"…"}`.
Erros: 400 parametro · 401 assinatura/hora · 403 origem/agente-desligado/acao-desligada/fora-da-lista · 404 caminho ·
405 metodo · 409 nonce/jogador-offline · 413 corpo-grande · 429 limite (com `tentarEm`) · 503 ocupado/auditoria.

| Rota | Método | Parâmetros |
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
| `/acao/recarregar` | POST | `{"alvo"}` (nome da lista do config) |
| `/acao/discord` | POST | `{"canal","texto"}` |

Datas: epoch ms, `AAAA-MM-DD` ou ISO-8601. Clientes de exemplo (Python e bash) na pasta `exemplos/` do projeto.

Exemplo em Python (biblioteca padrão):
```python
import hashlib, hmac, json, time, uuid, urllib.request
chave = bytes.fromhex(open("heimdall.chave").read().strip())
def chamar(metodo, caminho, corpo=b""):
    hora, nonce = str(int(time.time()*1000)), str(uuid.uuid4())
    texto = "\n".join([metodo, caminho, hora, nonce, hashlib.sha256(corpo).hexdigest()])
    ass = hmac.new(chave, texto.encode(), hashlib.sha256).hexdigest()
    req = urllib.request.Request("http://IP-INTERNO:8770" + caminho, data=corpo or None, method=metodo,
        headers={"X-Vigia-Agente": "heimdall", "X-Vigia-Hora": hora, "X-Vigia-Nonce": nonce, "X-Vigia-Assinatura": ass})
    return json.load(urllib.request.urlopen(req, timeout=40))
print(chamar("GET", "/vigia/v1/status"))
```

## Configuração (`mods/ImperiumHub_ImperiumVigia/config.json`)
`ligado` (geral) · `http.endereco` / `http.porta` / `http.ipsPermitidos` · `limites` (por minuto, corpo, itens, espera, janela,
nonce, tamanho do texto, fila de eventos) · `agentes` (nome → ligado) · `acoes` (avisar, privada, alerta, recarregar, discord) ·
`recarregar` (nome curto → linha de comando fixa) · `discord.canais` (nome → id) e `discord.canalAlertas` ·
`pedidos.executar` (tipo → true/false, tudo false) · `pedidos.modelos` (tipo → linha de comando com `{jogador}` `{item}`
`{quantidade}` `{valor}` `{grupo}` `{duracao}` `{motivo}`…; cada marcador vira exatamente UM argumento, texto livre entre aspas e nada começando por `-`; marcador sem valor = não executa) · `pedidos.expiraHoras` · `laboratorio` (**nunca** na produção).
As chaves ficam em `chaves.json` (600), separadas.

## Compatibilidade e recomendações
- **Exigências:** nenhuma.
- **Integra com:** ImperiumCore 1.3.3+ (auditoria central, pesquisa, erros, operação única para item/dinheiro — sem ele o
  Vigia grava diário próprio e recusa executar item/dinheiro), ImperiumRegistro (rota `/registro`), ImperiumEssentials 1.4+
  (entrada no Menu do Reino), ImperiumDiscord 1.2+ (respostas e alertas no Discord).
- **Recomendado:** deixar a porta só na rede interna e a lista de IPs com o único IP de onde os agentes chamam.

## Como traduzir
`/vigia idioma exportar es-ES` → traduza `idiomas/modelo-es-ES.lang` → renomeie para `es-ES.lang` →
`/vigia idioma conferir es-ES` → `/vigia recarregar`. Descrições dos comandos no `/help` só em pt-BR/en-US (vêm do jar).

## Auditoria e logs
Eventos `vigia.consulta`, `vigia.acao.*`, `vigia.pedido.*`, `vigia.agente.*`, `vigia.chave.*`, `vigia.recusado` (até 30/min).
Log técnico próprio em `logs/vigia-AAAA-MM-DD.log` (30 dias), sem chave, assinatura, nonce ou corpo.

## Perguntas frequentes
- **A IA pode dar itens sozinha?** Não. Item/dinheiro é nível 3: precisa do "sim" de uma pessoa no jogo, do interruptor do tipo
  ligado e da operação única do ImperiumCore (nunca entrega duas vezes).
- **E se a chave vazar?** `vigia chave revogar <agente>` no console (ou desligue o agente pela tela) e gere outra.
- **Posso expor a porta na internet?** Não faça isso. Ela foi feita para a rede interna, atrás da lista de IPs.

## Histórico de versões
- **1.0.0** — primeira versão: níveis 1 e 2, fila do nível 3 com aprovação no jogo (execução desligada), painel, pt-BR/en-US.
