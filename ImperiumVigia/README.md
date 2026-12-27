![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumVigia-1.0.2)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumvigia)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumVigia — agentes de IA da equipe ligados ao servidor, com segurança e aprovação humana

> ⚠️ **Este plugin agora faz parte do ImperiumRegistro.** Tudo o que está descrito aqui vem dentro do **ImperiumRegistro 1.2.3** (ou mais novo) e
> este jar separado não recebe mais atualizações. Instale só o ImperiumRegistro e remova o `ImperiumVigia` da pasta `mods/` — a configuração continua valendo.

> Versão 1.0.2 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Dá aos agentes de IA da sua equipe (monitoramento, suporte) uma porta HTTP **interna e assinada** para o servidor, em três níveis:
- **Nível 1 — leitura:** estado (TPS, memória, uptime, jogadores, mundos), jogadores online (sem IP), últimos avisos/erros por plugin,
  pesquisa na auditoria e no registro de blocos, pendências e uma fila de **eventos ao vivo** (entrada, saída, morte, erro novo,
  alerta, pedido, queda do diário) por long-polling.
- **Nível 2 — ações seguras:** avisar no chat, mensagem privada, alerta para a equipe, recarregar a configuração de um plugin da lista
  que **você** definiu e responder no Discord nos canais que você permitiu. Tudo sai limpo e marcado **[IA]**.
- **Nível 3 — só com aprovação:** punir, dar item, dar dinheiro, VIP, desfazer, reiniciar, permissão, anúncio e decidir operação
  pendente. O agente **só cria o pedido**; uma pessoa da equipe aprova **no jogo**. A execução de cada tipo fica atrás de um
  interruptor **desligado por padrão** e de um modelo de comando escrito por você.

## Recursos
- Nasce **desligado e fechado**: a porta só abre com o interruptor geral ligado, um IP interno configurado e a lista de IPs de origem
  preenchida (lista vazia = recusa tudo; `0.0.0.0` só com lista).
- Uma chave por agente (HMAC-SHA256 do método, caminho com query, hora, nonce e sha256 do corpo). Janela de 60 s, nonce único por
  10 min, comparação em tempo constante. A chave é gerada **só no console** e **nunca** aparece em log, tela ou chat — só a impressão
  digital. Fica em `chaves.json`, arquivo só do dono (600 onde o sistema aceita).
- 60 pedidos por minuto por agente, corpo de até 64 KB, parâmetros validados um a um, respostas com até 500 itens + cursor.
- Nenhum comando livre de console: só a lista fixa de rotas. Recargas e modelos de nível 3 são linhas escritas pelo dono.
- **Aprovação com prévia exata:** antes do "sim", a pessoa vê a linha de comando exata que será executada e confirma com um código.
  Cada marcador do modelo vira exatamente **um** argumento (texto livre entre aspas, nada começando por `-`); marcador sem valor = o
  pedido é aprovado mas não executado.
- Tudo o que o agente faz vira evento de auditoria `vigia.*` com ator `ia:<agente>` (o texto de mensagem privada nunca é gravado).
- Botão de emergência: `/vigia desligar <agente>` (ou na tela) recusa o agente na hora.
- Telas no molde Imperium, em pt-BR e en-US, e opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/vigia` — abas **Estado** · **Agentes** (ligar/desligar, uso por minuto, última chamada, impressão digital da chave) · **Pedidos**
  (fila de aprovação, com confirmação que mostra exatamente o que será feito) · **Atividade** (últimas chamadas) · **Alertas** (alertas
  da IA).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Equipe › Vigia**.

As telas seguem o molde padrão das telas Imperium (caminho no topo, abas, Voltar, Início, Voltar ao menu com o ImperiumEssentials,
Fechar; ação perigosa pede Confirmar/Cancelar). Cada clique confere a permissão e chama o mesmo serviço do comando.

## Comandos
### Equipe
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /vigia | `/vigia` | Abre o painel (no console, mostra a ajuda) | `imperiumvigia.ver` | Tela |
| status (`estado`) | `/vigia status` | Porta, agentes, auditoria, ações | `imperiumvigia.ver` | Chat |
| pedidos (`fila`) | `/vigia pedidos` | Fila de aprovação | `imperiumvigia.aprovar` | Chat |
| aprovar (`sim`) | `/vigia aprovar <id> [código]` | Sem código: mostra a linha exata e o código; com o código: aprova (só jogador, no jogo) | `imperiumvigia.aprovar` | Chat |
| recusar (`nao`) | `/vigia recusar <id> [motivo]` | Recusa o pedido (só jogador, no jogo) | `imperiumvigia.aprovar` | Chat |

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| ligar / desligar (`on` / `off`) | `/vigia ligar <agente>` · `/vigia desligar <agente>` | Interruptor por agente | `imperiumvigia.admin` | Chat |
| geral | `/vigia geral <ligar\|desligar>` | Interruptor geral (abre/fecha a porta) | `imperiumvigia.admin` | Chat |
| recarregar (`reload`) | `/vigia recarregar` | Relê config, idiomas, chaves e porta | `imperiumvigia.admin` | Chat |
| idioma (`lang`) | `/vigia idioma <exportar\|conferir> <codigo>` | Traduções | `imperiumvigia.admin` | Chat |
| chave (`key`) | `vigia chave <gerar\|revogar\|ver> <agente>` | Chaves dos agentes — **só no console do servidor** | console | Console |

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
Erros: 400 parametro · 401 assinatura/hora · 403 origem/agente-desligado/acao-desligada/fora-da-lista · 404 caminho · 405 metodo ·
409 nonce/jogador-offline · 413 corpo-grande · 429 limite (com `tentarEm`) · 503 ocupado/auditoria.

| Rota | Método | Parâmetros |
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
| `/acao/recarregar` | POST | `{"alvo"}` (nome da lista `recarregar` do config) |
| `/acao/discord` | POST | `{"canal","texto"}` |

Datas: epoch ms, `AAAA-MM-DD` ou ISO-8601. Tipos de pedido (nível 3): `punir`, `dar_item`, `dar_dinheiro`, `vip`, `desfazer`,
`reiniciar`, `permissao`, `anuncio`, `decidir_operacao`.

Exemplo em Python (biblioteca padrão):
```python
import hashlib, hmac, json, time, uuid, urllib.request
chave = bytes.fromhex(open("meuagente.chave").read().strip())
def chamar(metodo, caminho, corpo=b""):
    hora, nonce = str(int(time.time()*1000)), str(uuid.uuid4())
    texto = "\n".join([metodo, caminho, hora, nonce, hashlib.sha256(corpo).hexdigest()])
    ass = hmac.new(chave, texto.encode(), hashlib.sha256).hexdigest()
    req = urllib.request.Request("http://IP-INTERNO:8770" + caminho, data=corpo or None, method=metodo,
        headers={"X-Vigia-Agente": "meuagente", "X-Vigia-Hora": hora, "X-Vigia-Nonce": nonce, "X-Vigia-Assinatura": ass})
    return json.load(urllib.request.urlopen(req, timeout=40))
print(chamar("GET", "/vigia/v1/status"))
```

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumVigia/config.json` (gravado só para o dono). Recarregar: `/vigia recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&bVigia&8] &r` | Prefixo das mensagens no chat |
| `ligado` | `false` | Interruptor geral (`false` = a porta nem abre) |
| `http.endereco` | `127.0.0.1` | IP em que a porta escuta (padrão: só a própria máquina) — para agentes em outra máquina, ponha o IP **interno** do servidor (`0.0.0.0` só com a lista de IPs) |
| `http.porta` | `8770` | Porta HTTP (1024–65535) |
| `http.ipsPermitidos` | vazio | IPs de origem aceitos (vazio = recusa tudo) |
| `http.threads` | `8` | Threads do servidor HTTP (2–32; nunca as do mundo) |
| `limites.pedidosPorMinuto` | `60` | Pedidos por minuto por agente (1–600) |
| `limites.corpoMaxBytes` | `65536` | Tamanho máximo do corpo (1024–65536) |
| `limites.itensMax` | `500` | Itens por resposta (1–500) |
| `limites.esperaMaxSegundos` | `25` | Espera máxima do long-polling (1–25) |
| `limites.janelaSegundos` | `60` | Tolerância de hora da assinatura (10–60) |
| `limites.nonceMinutos` | `10` | Tempo em que um nonce não pode se repetir |
| `limites.textoMax` | `200` | Tamanho máximo dos textos enviados (20–500) |
| `limites.filaEventos` | `5000` | Eventos guardados na fila ao vivo (100–50000) |
| `limites.longPollPorAgente` | `2` | Long-polls simultâneos por agente (1–4) |
| `agentes` | um agente de exemplo (`assistente`) | Nome do agente (a-z, 0-9, `_`, `-`) → `ligado`. Troque pelos nomes dos seus agentes |
| `acoes.avisar` / `privada` / `alerta` / `recarregar` | `true` | Ações de nível 2 |
| `acoes.discord` | `false` | Responder no Discord (precisa do ImperiumDiscord e dos canais preenchidos) |
| `recarregar` | `vigia`, `registro` | Nome curto → linha de comando **fixa** (o agente escolhe só o nome) |
| `discord.canais` | `suporte`, `abrir-ticket`, `comandos` (vazios) | Nome curto → id do canal em que a IA pode responder (vazio = não permitido) |
| `discord.canalAlertas` | vazio | Canal da equipe para os alertas da IA (vazio = só no jogo) |
| `pedidos.executar` | tudo `false` | Tipo de nível 3 → executar depois da aprovação |
| `pedidos.modelos` | vazios | Tipo → linha de comando com `{jogador}` `{item}` `{quantidade}` `{valor}` `{grupo}` `{duracao}` `{motivo}` `{texto}` `{operacao}` |
| `pedidos.expiraHoras` | `24` | Horas até um pedido pendente vencer (1–168) |
| `pedidos.maxPendentesPorAgente` | `20` | Pedidos pendentes por agente (1–200) |
| `permissaoAlertas` | `imperiumvigia.alertas` | Permissão de quem recebe os alertas da IA |
| `retencaoLogDias` | `30` | Dias de log técnico |
| `laboratorio` | `false` | Libera no console a simulação de aprovação (testes de desenvolvimento). **Nunca** ligue num servidor real |

As chaves ficam em `chaves.json`, separadas do config.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, as opções do `config.json` ficam editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria.

Por segurança, interruptor geral, ações, agentes, pedidos, lista de recarga, Discord e retenção só mudam com a permissão
`imperiumcore.config.comandos` (Core 1.4.1+). Endereço, porta, IPs permitidos e `laboratorio` **nunca** aparecem na tela, e as chaves
continuam só em `chaves.json`.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumvigia`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/vigia recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O Vigia **não tem banco próprio**: pedidos, chaves, atividade e eventos ficam em arquivos na pasta do plugin.
- **Sem o ImperiumCore:** o Vigia grava um diário de auditoria próprio; as rotas `/auditoria` e `/erros` ficam limitadas e os pedidos de
  item/dinheiro são recusados na execução (não há operação única para garantir que nada sai duas vezes).
- **Com o ImperiumCore 1.3.3+:** a auditoria vai para a auditoria central do Core (e, se o Core estiver ligado a um banco
  MariaDB/MySQL, segue a cópia que o Core faz). Pesquisa na auditoria, erros por plugin e operação única para item/dinheiro passam a
  funcionar.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25. Nenhum outro plugin.

**Integra com (opcional — funciona sem)**
- **ImperiumCore** 1.3.3+ — auditoria central, pesquisa, erros por plugin e operação única para item/dinheiro. 1.4+ para o painel de
  configurações (1.4.1+ para as opções protegidas).
- **ImperiumRegistro** — rota `/registro` (pesquisa no registro de blocos).
- **ImperiumEssentials** 1.4+ — entrada no **Menu do Reino** (Equipe) e botão **Voltar ao menu**.
- **ImperiumDiscord** 1.2+ — respostas e alertas no Discord.
- **LuckPerms** — dar as permissões por grupo e autocompletar dos nós.

**Recomendados**
- Deixar a porta só na rede interna e a lista de IPs com o único IP de onde os agentes chamam.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumVigia-1.0.2.jar` em `mods/` (de preferência com o ImperiumCore).
3. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumVigia/`, com tudo desligado.
4. No `config.json`, preencha `http.endereco` (IP interno), `http.ipsPermitidos` e os nomes dos seus agentes em `agentes`.
5. No console: `vigia chave gerar <agente>` para cada agente e entregue a chave ao agente por um caminho seguro.
6. Dê `imperiumvigia.ver` à equipe, `imperiumvigia.aprovar` a quem aprova e `imperiumvigia.admin` ao dono.
7. `/vigia geral ligar` (ou `ligado: true` + `/vigia recarregar`).

Desfazer: `/vigia geral desligar` ou tirar o jar.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Para outro idioma: `/vigia idioma exportar es-ES` → traduza `idiomas/modelo-es-ES.lang` depois do `=` →
renomeie para `es-ES.lang` → `/vigia idioma conferir es-ES` → `/vigia recarregar`. As descrições dos comandos no `/help` vêm só em pt-BR e
en-US.

## Auditoria e logs
- Eventos `vigia.consulta`, `vigia.acao.*`, `vigia.pedido.criar|aprovar|recusar|executar`, `vigia.agente.*`, `vigia.geral.*`,
  `vigia.chave.gerar|revogar` e `vigia.recusado` (assinatura, hora, nonce, origem, caminho, método, parâmetro, limite, agente
  desligado — até 30 por minuto), com ator `ia:<agente>` ou o nick de quem agiu. Com o ImperiumCore, consulta em `/auditoria`.
- Log técnico próprio em `logs/vigia-AAAA-MM-DD.log` (30 dias), sem chave, assinatura, nonce ou corpo.

## Perguntas frequentes
- **A IA pode dar itens sozinha?** Não. Item/dinheiro é nível 3: precisa do "sim" de uma pessoa no jogo (com código), do interruptor do
  tipo ligado, de um modelo de comando escrito por você e da operação única do ImperiumCore (nunca entrega duas vezes).
- **O pedido foi aprovado e nada aconteceu.** O interruptor do tipo em `pedidos.executar` está `false`, o modelo está vazio ou faltou
  valor para um marcador — a nota do pedido diz o motivo.
- **A porta não abre.** Confira `ligado`, `http.endereco` e `http.ipsPermitidos` (lista vazia recusa tudo); `/vigia status` mostra o
  motivo.
- **E se a chave vazar?** `vigia chave revogar <agente>` no console (ou desligue o agente pela tela) e gere outra.
- **Posso expor a porta na internet?** Não faça isso. Ela foi feita para a rede interna, atrás da lista de IPs.

## Histórico de versões
- **1.0.2** (23/12/2026) — `http.endereco` de fábrica passa a ser `127.0.0.1` (só a própria máquina) e o agente de exemplo é `assistente`; quem já tem config continua com o seu.
- **1.0.1** (23/12/2026) — `config.json` editável no painel de configurações do ImperiumCore 1.4+ (opções sensíveis protegidas por
  `imperiumcore.config.comandos`; endereço, porta, IPs e `laboratorio` fora da tela); aprovação de nível 3 com a linha exata e um
  argumento por marcador.
- **1.0.0** — primeira versão: níveis 1 e 2, fila do nível 3 com aprovação no jogo (execução desligada), painel, pt-BR/en-US.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.md) | Chat e avisos entre o servidor e o Discord. |
| <img src="../ImperiumFiltro/icone.png" alt="" width="32"> | [ImperiumFiltro](../ImperiumFiltro/README.md) | Migrado: agora vem dentro do ImperiumCore. |
| <img src="../ImperiumGuarda/icone.png" alt="" width="32"> | [ImperiumGuarda](../ImperiumGuarda/README.md) | Punições em escada, áreas sem voo e marca de combate. |
| <img src="../ImperiumIdioma/icone.png" alt="" width="32"> | [ImperiumIdioma](../ImperiumIdioma/README.md) | Migrado: agora vem dentro do ImperiumCore. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.md) | Registro de blocos e baús, com desfazer. |
