![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumGuarda-1.6.2)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumguarda)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumGuarda — escada de punições do anticheat, áreas sem voo e marca de combate

> Versão 1.6.2 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O ImperiumGuarda é um complemento do HyAntiCheat. O anticheat detecta e corrige trapaças; a guarda decide **o que fazer com o jogador**,
com uma escada de punições razoável: primeiro um aviso, depois expulsão, depois ban temporário. **Nunca existe ban automático
permanente.** Tudo fica registrado com histórico, perdão e aviso para a equipe.

Ele também cria **áreas sem voo** (spawn, mundo de minijogos, arena de evento, masmorras). Quem tem voo liberado pelo servidor e entra
numa dessas áreas tem o voo desligado do mesmo jeito que o jogo faz, e a queda fica protegida por alguns segundos.

Por fim, a **marca de combate**: um golpe válido de jogador em jogador marca os dois por 15 segundos. Quem sai do jogo marcado gera aviso
para a equipe e linha no diário — sem punição automática, porque queda de internet existe e a equipe decide.

## Recursos
- Escada de punições editável (`aviso`, `expulsar`, `ban:<minutos>`), com memória de 7 dias e agrupamento de rajadas em 60 s.
- Ban nativo do Hytale com data de fim (o próprio jogo recusa a entrada e mostra o tempo que falta); teto de 7 dias (máximo absoluto 30).
- Equipe isenta: só registro e aviso "confira se é falso positivo". Hierarquia: punir alguém da equipe exige permissão própria.
- Histórico por jogador, perdão do ban dado pela guarda e perdão de qualquer ban.
- Avisos no chat para quem tem permissão e, opcionalmente, no Discord.
- Áreas sem voo de vários tipos: mundo inteiro, prefixo de mundo, caixa, cilindro e arena da Invasão; marcação em jogo.
- Queda protegida após cortar o voo; equipe, criativo e espectador ficam livres.
- Marca de combate PvP com aviso de fuga.
- Auditoria central do ImperiumCore, modo seguro, log técnico e aba **Saúde**; diário mensal próprio.
- Textos em pt-BR e en-US, no idioma do cliente de cada jogador.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/guarda` — **tela da equipe** com cinco abas: **Jogadores** (escolher online ou pelo nick → histórico, punir pela escada — aviso,
  expulsar, ban temporário; exige também `imperiumguarda.punir` — e perdoar/perdoar ban), **Áreas sem voo** (lista, marcar aqui com nome
  e raio 10/25/50/100, remover), **Combate** (quem está marcado agora), **Status** (resumo e recarregar) e **Saúde** (estado da auditoria
  do ImperiumCore — modo seguro, fila, banco, operações pendentes — e os últimos avisos/erros do log técnico do plugin, em páginas; detalhes
  só para quem tem `imperiumcore.auditoria`).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Equipe › Guarda**.

Toda ação pede confirmação no rodapé; a tela ganha "Voltar" e "Menu do Reino" com o ImperiumEssentials. A tela chama o mesmo serviço do
comando e nunca libera mais do que ele.

## Comandos
### Jogadores
Nenhum. A guarda é ferramenta da equipe.

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /guarda | `/guarda` | Abre a tela da equipe | `imperiumguarda.admin` | Tela |
| status | `/guarda status` | Resumo do plugin | `imperiumguarda.admin` | Chat |
| recarregar | `/guarda recarregar` | Relê config, idiomas e a arena da Invasão | `imperiumguarda.admin` | Chat |
| areas | `/guarda areas` | Lista as áreas sem voo | `imperiumguarda.admin` | Chat |
| combate | `/guarda combate` | Quem está marcado em combate agora | `imperiumguarda.admin` | Chat |
| anticheat | `/guarda anticheat` | Estado do anticheat nosso (jogadores acompanhados, violações, pedidos, pacotes descartados) | `imperiumguarda.admin` | Chat |
| historico | `/guarda historico <nick>` | Histórico de infrações do jogador | `imperiumguarda.admin` | Chat |
| perdoar | `/guarda perdoar <nick>` | Tira o ban que a guarda deu e ainda vale | `imperiumguarda.admin` | Chat |
| perdoarban | `/guarda perdoarban <nick>` | Tira qualquer ban do jogador | `imperiumguarda.admin` | Chat |
| punir | `/guarda punir <nick> <aviso\|kick\|ban> [motivo]` | Registra uma infração e aplica o próximo degrau (é o comando que o HyAntiCheat chama pelo console) | `imperiumguarda.admin` + `imperiumguarda.punir` | Chat |
| area marcar | `/guarda area marcar <nome> <raio>` | Cria área sem voo em círculo onde você está (altura ±64) | `imperiumguarda.admin` | Chat |
| area remover | `/guarda area remover <nome>` | Remove uma área | `imperiumguarda.admin` | Chat |
| teste | `/guarda teste <nick>` | Cria histórico de teste para um nick (só com `permitirTestes`) | `imperiumguarda.admin` | Chat |

O console pode usar todos os comandos. Sugestão de nicks ao digitar (Tab).

## Permissões
| Nó | Quem deve ter | O que libera | Pacote |
|---|---|---|---|
| `imperiumguarda.admin` | Equipe | Comando `/guarda`, a tela e todos os subcomandos | moderador |
| `imperiumguarda.punir` | Administração (e console) | `/guarda punir` e punir pela tela | admin |
| `imperiumguarda.punir.equipe` | Administração | Punir também quem é da equipe (sem ela, `/guarda punir` recusa alvo da equipe; console e anticheat sempre podem) | admin |
| `imperiumguarda.avisos` (configurável em `permissaoAvisos`) | Equipe | Recebe os avisos da guarda no chat | moderador |
| `imperiumguarda.isento` (configurável em `punicao.permissaoIsento`) | Equipe | Nunca é punido automaticamente | moderador |
| `imperiumguarda.voo.liberar` (configurável em `voo.permissaoLiberar`) | Equipe | Voa dentro das áreas sem voo | moderador |
| `imperiumguarda.anticheat.isento` (configurável em `anticheat.permissaoIsento`) | Equipe | O anticheat não verifica | moderador |
| `imperiumguarda.anticheat.alertas` (configurável em `anticheat.permissaoAlertas`) | Equipe | Recebe a linha detalhada de cada violação do anticheat | moderador |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis nas listas de escolha e nas sugestões de nick (nó comum aos plugins Imperium) | moderador |

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumGuarda/config.json`. Recarregar: `/guarda recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão das mensagens |
| `idiomaDoJogador` | `true` | Cada jogador vê no idioma do cliente dele (`false` = todos no `idioma`) |
| `prefixo` | `&8[&cGuarda&8] &r` | Prefixo no chat |
| `gruposEquipe` | `dono`, `admin`, `moderador`, `staff` | Grupos do LuckPerms que contam como equipe (hierarquia do punir) |
| `permissaoAvisos` | `imperiumguarda.avisos` | Quem recebe os avisos no chat |
| `avisarDiscord` | `true` | Envia os avisos ao Discord (precisa do ImperiumDiscord) |
| `canalDiscord` | `registro` | Canal lógico do Discord: `registro`, `console` ou `status` |
| `permitirTestes` | `false` | Libera `/guarda teste` (testes de desenvolvimento). Deixe `false` |
| `punicao.ligada` | `true` | Liga a escada de punições |
| `punicao.degraus` | `["aviso","expulsar","ban:60","ban:1440"]` | Os degraus da escada (ban sem minutos é recusado) |
| `punicao.diasMemoria` | `7` | Infrações mais antigas saem da conta (1–90) |
| `punicao.segundosAgrupar` | `60` | Pedidos dentro desta janela contam como uma infração (0–3600) |
| `punicao.maxMinutosBan` | `10080` | Teto do ban automático (máximo absoluto 43200 = 30 dias) |
| `punicao.permissaoIsento` | `imperiumguarda.isento` | Permissão de quem nunca é punido |
| `punicao.motivo` | texto padrão | Motivo mostrado ao jogador |
| `punicao.rodapeBan` | texto padrão | Rodapé da mensagem de ban (ajuste para o seu canal de contato) |
| `voo.ligado` | `true` | Liga as áreas sem voo |
| `voo.msChecagem` | `1000` | Intervalo da checagem (250–10000 ms) |
| `voo.segundosQuedaSegura` | `10` | Segundos sem dano de queda após cortar o voo |
| `voo.permissaoLiberar` | `imperiumguarda.voo.liberar` | Permissão para voar nas áreas |
| `voo.areas` | `masmorras` | Lista de áreas (ver abaixo) |
| `combate.ligado` | `true` | Liga a marca de combate |
| `combate.segundosMarca` | `15` | Duração da marca (3–120) |
| `combate.avisarFuga` | `true` | Avisa a equipe de quem sai marcado |
| `anticheat.ligado` | `false` | Liga o anticheat nosso (nasce desligado) |
| `anticheat.soRegistrar` | `false` | Só registra, sem pedir punição (para calibrar) |
| `anticheat.velocidade` / `voo` / `puloAlto` / `limiteMovimento` / `timer` / `pacoteRuim` | ver config | Cada verificação: `ligada`, `limiar` (violações até o pedido) e `parametro` (blocos/s, ms no ar, blocos, pacotes/s) |
| `anticheat.isentarMontaria` / `isentarPlanador` / `isentarNadando` / `isentarEscalando` | `true` | Isenções pelo estado do SERVIDOR (nunca pelo que o cliente diz) |
| `anticheat.pulosExtrasMaximos` | `0` | Pulos extras no ar permitidos (mod de pulo duplo: aumente) |
| `anticheat.msAposTeleporte` / `msAposImpulso` | `3000` / `2000` | Isenção depois de teleporte/impulso nativo |
| `anticheat.decaimentoPorSegundo` / `decaimentoLentoPorSegundo` | `0.5` / `0.02` | Quanto as violações caem por segundo |
| `anticheat.segundosEntrePedidos` | `60` | Entre dois pedidos da mesma verificação para o mesmo jogador |

Cada área tem `nome`, `tipo`, `mundo`, `x`, `y`, `z`, `x2`, `y2`, `z2`, `raio`, `altura` e `nota`. Tipos: `mundo` (mundo inteiro), `prefixo`
(todo mundo cujo nome começa com `mundo`, ex.: `instance-`), `caixa` (de x,y,z a x2,y2,z2), `cilindro` (centro, raio e altura) e `invasao`
(lê a arena do ImperiumInvasao; sem ele usa os valores da própria área). As áreas padrão são exemplos (coordenadas e nomes de mundo de um
mapa de exemplo): ajuste para o seu mapa ou marque as suas com `/guarda area marcar`.

Dados: `dados/historico.json` e `dados/diario/guarda-AAAA-MM.log`. Textos: `idiomas/<idioma>.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumguarda`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/guarda recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos (`dados/`). Escada de punições, histórico, perdões, áreas sem voo, marca de
  combate, telas e auditoria funcionam normalmente.
- **Com banco MariaDB/MySQL:** o ImperiumCore copia (espelha) o histórico de punições por jogador (`historico`) para a tabela
  `guarda_espelho`, para um site, painel ou backup. O **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do banco. Só o que
  mudou é gravado; se o banco cair, a pendência é reenviada sozinha quando ele voltar.

Para ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true`, `"segundos"` e o bloco `"banco"` (`host`, `porta`,
`base`, `usuario`, `senha`) e crie a tabela no seu banco:

```sql
CREATE TABLE IF NOT EXISTS guarda_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Para desligar: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou. Banco fora do ar não
bloqueia nada.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.1` (1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **HyAntiCheat** — é quem detecta as trapaças e chama a escada de punições (`/guarda punir`).
- **ImperiumDiscord** — avisos da Guarda no Discord.
- **ImperiumInvasao** — a arena da Invasão vira área sem voo.
- **LuckPerms** — grupos da equipe (hierarquia) e permissões.
- **ImperiumEssentials** — Guarda no Menu do Reino (Equipe) e navegação Voltar/Menu.

**Recomendados**
- HyAntiCheat + LuckPerms; ImperiumEssentials para o painel da equipe unificado.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| HyAntiCheat | Substitui | Desde a 1.5.0 a Guarda tem anticheat próprio, escrito do zero (vem desligado em `anticheat.ligado`). Use um anticheat só: os dois ligados vigiam a mesma coisa em dobro. Com o anticheat da Guarda desligado, o HyAntiCheat continua chamando a escada (`/guarda punir`) normalmente. | Use um só: ligue `anticheat.ligado` e remova o HyAntiCheat, ou mantenha o HyAntiCheat com `anticheat.ligado = false` (padrão). |

## Instalação
1. Pare o servidor.
2. Coloque o ImperiumCore (1.3.1+), `ImperiumGuarda-1.2.1.jar` e o HyAntiCheat em `mods/`.
3. No arquivo de punições do HyAntiCheat, troque as ações de expulsar/banir/reportar por `guarda punir %playername% kick`,
   `guarda punir %playername% ban` e `guarda punir %playername% aviso`.
4. Suba o servidor e ajuste `voo.areas`, `gruposEquipe` e `punicao.rodapeBan` para o seu mapa e a sua comunidade.
5. Dê `imperiumguarda.admin`, `.punir`, `.avisos`, `.isento` e `.voo.liberar` à equipe.
6. Rode `/guarda recarregar`.

Desfazer: tire o jar **e** volte as ações originais do HyAntiCheat — sem a guarda, o anticheat chamaria um comando que não existe.

## Como traduzir
Os textos ficam em `.lang` dentro do jar (pt-BR padrão, en-US completo) e são copiados para `mods/ImperiumHub_ImperiumGuarda/idiomas/`,
onde o dono pode editar (`chave = texto`, códigos `&` e marcadores `{{…}}` — mantenha os marcadores; chave que faltar vem do jar).
Idioma novo, sem recompilar (ImperiumCore 1.3.1+):
1. `/imperiumcore idioma exportar imperiumguarda` — grava `idiomas/_modelo.lang` com todas as chaves.
2. Copie para `idiomas/<codigo>.lang` (ex.: `es-ES.lang`) e traduza depois do `=`.
3. `/imperiumcore idioma conferir imperiumguarda es-ES` — mostra chaves faltando/sobrando e marcadores diferentes.
4. Reinicie o servidor (ou `/guarda recarregar`).

Cada jogador vê no idioma do jogo dele: pt* → pt-BR, en* → en-US, outro código com arquivo na pasta → ele; senão o `idioma` do config. As
descrições dos comandos no `/help` só existem em pt-BR e en-US.

## Auditoria e logs
Todo efeito da Guarda vai para a **auditoria central do ImperiumCore** (diário com corrente de hashes; consulta em `/auditoria`), com quem
fez (jogador, console/anticheat ou o próprio plugin), o alvo (uuid + nick), a posição, o motivo, a duração e o antes/depois do histórico:
`punicao.aviso` · `punicao.expulsar` · `punicao.tempban` (com minutos e fim) · `punicao.agrupada` · `punicao.pedido` (toda recusa: modo
seguro, tipo/nick inválido, offline sem histórico, escada desligada, isento, hierarquia) · `punicao.perdoar` · `punicao.perdoarban` ·
`punicao.expirou` · `voo.cortado` (posição e área) · `combate.fuga` · `area.marcar` / `area.mover` / `area.remover` · `admin.recarregar` ·
`admin.tela.abrir` · `admin.tela` · `teste.semear`.

**Modo seguro:** se o diário da auditoria parar de gravar, só os pedidos da **equipe** (punir/perdoar) são recusados, com aviso à equipe
online. A fiscalização **não para**: pedidos do HyAntiCheat e do console continuam aplicando aviso, expulsão e ban temporário, e o registro
leva a marca `modo_seguro`. Comando de console sem resposta a tempo fica como incerto, nunca repetido.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumGuarda/AAAA-MM-DD.jsonl` (rotação e retenção pelo
ImperiumCore); os últimos aparecem na aba **Saúde** e em `/auditoria` › Saúde. Nada de senha ou token no log. A Guarda não entrega itens nem
dinheiro. Cada punição continua também no histórico e no diário mensal da Guarda.

## Perguntas frequentes
- **A guarda pode banir alguém para sempre?** Não. Degrau `ban` sem minutos é recusado e o teto é de 7 dias (30 no máximo, mesmo editando).
- **Várias verificações dispararam ao mesmo tempo. O jogador subiu a escada inteira?** Não. Pedidos dentro de 60 segundos contam como uma
  infração.
- **A equipe com `/fly` é punida?** Não. O HyAntiCheat reconhece o voo liberado pelo servidor, e quem tem `imperiumguarda.isento` nunca é
  punido.
- **Um moderador pode punir outro pela guarda?** Só com `imperiumguarda.punir.equipe`. Console e anticheat sempre podem.
- **Teleporte em combate é bloqueado?** Não. O Hytale 0.8.3 não tem evento de comando, e bloquear teleporte atrapalharia minijogos e eventos
  que teleportam no fim da luta.
- **Um terreno com voo liberado dentro de uma área sem voo funciona?** Os dois ficam brigando (o terreno liga, a guarda desliga). Evite
  sobrepor essas áreas.

## Histórico de versões
- **1.6.2** (2026-12-27) — a lista `rede.ipsDaPonte` vem só com `127.0.0.1`; cada servidor põe os IPs do próprio repasse no `config.json`.
- **1.6.1** (27/12/2026) — perdão do ban da escada dado pela equipe exige autoridade sobre quem aplicou; autoridade do Essentials reconferida a cada 60 s; troca de ban que falha sem restaurar barra a conta na entrada.
- **1.6.0** (27/12/2026) — ban da escada nunca troca ban de outra pessoa da equipe; `perdoarban` com a autoridade do Essentials (DONO > ADM > moderação); nick conferido no serviço oficial (repetido = recusa); anticheat nunca bane sozinho (travado no código); troca de ban que falha devolve o anterior; recuo nunca volta para antes de um teleporte.
- **1.5.0** (27/12/2026) — anticheat completo (o resto do HyAntiCheat), nunca bane sozinho.
- **1.4.1** (26/12/2026) — "na água"/"na escada" pelo bloco lido pelo servidor; planador só com planador na mão e descendo (quem finge planar é apontado; quem plana de verdade, não).
- **1.4.0** (26/12/2026) — anticheat nosso (substitui o HyAntiCheat; nasce desligado; isenções só pelo estado do servidor; nada por IP; violação vira alerta, nunca ban sozinho); expulsão/ban da equipe logo após um alerta automático não é mais agrupado.
- **1.3.0** (26/12/2026) — pedido automático (anticheat/console) de expulsão ou ban vira alerta à equipe, nada aplicado sozinho (`punicao.automaticoSoAlerta`); nada por IP atrás de ponte (`rede.atrasDePonte`); permissões no autocompletar do LuckPerms.
- **1.2.2** (23/12/2026) — moeda do ImperiumCore 1.4.4; status do ADM e descrição das áreas sem voo nos dois idiomas; de fábrica só a
  área `masmorras` e motivo/rodapé de ban neutros.
- **1.2.1** (23/12/2026) — opções editáveis no painel de configurações do ImperiumCore 1.4+; permissões no catálogo `/permissoes` e no
  LuckPerms.
- **1.2.0** — auditoria central do ImperiumCore 1.3.1 em todas as punições, perdões, expirações de ban, cortes de voo, fugas de combate,
  áreas e recarregar (com recusas); modo seguro que não para a fiscalização; log técnico; aba **Saúde**; avisos no idioma de cada um;
  idiomas da comunidade.
- **1.1.0** — tela da equipe (`/guarda`), hierarquia no punir (`imperiumguarda.punir.equipe`), dois idiomas, autocompletar de nick.
- **1.0.x** — escada de punições do anticheat, áreas sem voo, marca de combate, espelho no banco.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.md) | Guerra de clãs. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.md) | Chefe cooperativo em hora marcada. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.md) | Registro de blocos e baús, com desfazer. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.md) | Migrado: agora vem dentro do ImperiumRegistro. |
