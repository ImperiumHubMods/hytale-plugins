![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumCompeticao-1.2.7)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumcompeticao)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumCompeticao — Coliseu PvP 1x1, Temporadas e Gincana

> Versão 1.2.7 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O ImperiumCompeticao junta três modos de competição num plugin só, com uma tela de 4 abas (Coliseu, Temporada, Gincana e Hall).

**Coliseu (Arena PvP 1x1):** desafie alguém com `/duelo <jogador>` (ou escolhendo o jogador na lista da tela) ou entre na **fila
ranqueada** por ELO com `/duelo fila`. A luta acontece num Coliseu que o próprio plugin constrói. **Ninguém morre** — o golpe fatal
decide — e **nada se perde**: o inventário é guardado em disco antes da luta e devolvido no fim, com o jogador de volta ao lugar de onde
saiu. Vitórias contra outro clã somam pontos ao clã. **Apostas em dinheiro** são opcionais e nascem desligadas (`apostasAtivas`).

**Temporadas:** rankings por categoria (dinheiro juntado, níveis de habilidade, tempo jogado, chefes, pontos no Coliseu e pontos na
Invasão), medindo o que cada jogador **ganhou desde o começo da temporada**. No fim, prêmios para o pódio, título permanente ao 1º e
registro no **Hall da Temporada**. Nada do jogador é apagado; só a contagem recomeça.

**Gincana:** evento com período e lista de missões; cada meta batida dá pontos na hora e, no fim, os 3 primeiros ganham prêmio e o 1º
leva o título de campeão.

## Recursos
- Desafio direto com convite de 60 s; fila ranqueada por ELO (tolerância que cresce com a espera), ELO inicial 1000 e fator K maior
  para novatos.
- Anti-farm: no máximo 3 duelos valendo ELO por dupla por dia; desistência antes de 30 s vira amistoso.
- Inventário guardado no formato do próprio jogo e devolvido slot a slot (a quantidade nunca aumenta); volta automática no próximo login
  se o servidor cair no meio.
- PvP só entre os dois duelistas, mesmo num mundo com PvP desligado; espectadores na arquibancada.
- Coliseu construído por comando e protegido contra edição.
- **Apostas (opcionais):** caução de R$ 100 a R$ 50.000 por duelo e taxa de 5% que sai da economia. A cobrança é gravada antes do saque,
  cada crédito é uma operação única e resposta incerta da economia fica pendente para a equipe — nunca devolvida nem paga em dobro.
- Temporadas com 6 categorias configuráveis, que podem seguir as datas do Passe do ImperiumMissoes.
- Gincanas com missões por meta, pontos, prêmios e título.
- Prêmios por comandos configuráveis (dinheiro, chaves de caixa, título), com tetos por prêmio, por temporada e por gincana, e fila para
  quem está offline.
- Auditoria central, operação única em todo crédito e prêmio, modo seguro e textos no idioma de cada jogador.
- Banco MariaDB/MySQL opcional (espelho para páginas de ranking e leitura de contadores).
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/duelo` — abre a tela na aba **Coliseu**: desafiar escolhendo o jogador numa lista dos online, fila ranqueada, arquibancada, ranking
  por ELO, seu histórico e ranking de clãs.
- `/temporada` — aba **Temporada**: categorias em botões, ranking em páginas e sua posição.
- `/gincana` — aba **Gincana**: missões com o seu progresso e ranking.
- Aba **Hall** — pódios das temporadas passadas.
- `/competicaoadm` — **painel de ADM**: reler contadores, ver jogador na temporada, pagar prêmios guardados, definir ELO, fechar
  temporada e gincana (gincanas em lista); jogadores escolhidos numa lista dos online. `arena centro/construir/cancelar/ir` (usam a
  posição de quem digita) e os testes seguem no chat.

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Equipe › Competição (admin)**. As telas de jogador abrem pelos comandos.

As telas seguem o molde padrão das telas Imperium (caminho no topo, abas, páginas, Voltar, Início, Voltar ao menu com o
ImperiumEssentials, Fechar; ação perigosa pede Confirmar/Cancelar e executa exatamente o que mostrou). Sugestão de nicks ao digitar os
comandos (Tab).

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /duelo | `/duelo` | Abre a tela na aba Coliseu (no console, mostra o ranking) | livre | Tela |
| desafio | `/duelo <jogador>` · `/duelo <jogador> <aposta>` | Desafia um jogador (aposta só com apostas ligadas) | livre | Chat |
| aceitar / recusar | `/duelo aceitar` · `/duelo recusar` | Responde ao convite | livre | Chat |
| fila | `/duelo fila` | Entra/sai da fila ranqueada | livre | Chat |
| sair | `/duelo sair` | Desiste do duelo ou sai da fila | livre | Chat |
| assistir / voltar | `/duelo assistir` · `/duelo voltar` | Vai para a arquibancada e volta | livre | Chat |
| ranking | `/duelo ranking` | Ranking por ELO | livre | Chat |
| historico | `/duelo historico` | Seus últimos duelos | livre | Chat |
| clas | `/duelo clas` | Ranking de clãs | livre | Chat |
| regras | `/duelo regras` | Regras do Coliseu | livre | Chat |
| ver | `/duelo ver <nick>` | Ficha de duelos de um jogador | livre | Chat |
| /temporada | `/temporada` | Abre a tela na aba Temporada | livre | Tela |
| top | `/temporada top <categoria>` | Ranking de uma categoria (padrão: `riqueza`, `nivel`, `tempo`, `chefes`, `arena`, `invasao`) | livre | Chat |
| hall | `/temporada hall` | Hall das temporadas | livre | Chat |
| regras | `/temporada regras` | Regras da temporada | livre | Chat |
| ver | `/temporada ver <nick>` | Posição de um jogador | livre | Chat |
| /gincana | `/gincana` | Abre a tela na aba Gincana | livre | Tela |
| missoes | `/gincana missoes` | Missões e seu progresso | livre | Chat |
| top | `/gincana top` | Ranking da gincana | livre | Chat |
| regras | `/gincana regras` | Regras da gincana | livre | Chat |
| ver | `/gincana ver <nick>` | Pontos de um jogador | livre | Chat |

### Administração (`imperiumcompeticao.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /competicaoadm | `/competicaoadm` | Abre o painel de ADM | `imperiumcompeticao.admin` | Tela |
| status | `/competicaoadm status` | Resumo (economia, clãs, banco, modo de testes) | `imperiumcompeticao.admin` | Chat |
| recarregar | `/competicaoadm recarregar` | Relê config, idiomas e banco | `imperiumcompeticao.admin` | Chat |
| ler | `/competicaoadm ler` | Lê os contadores agora | `imperiumcompeticao.admin` | Chat |
| pagar | `/competicaoadm pagar <nick>` | Entrega prêmios guardados (jogador online) | `imperiumcompeticao.admin` | Chat |
| arena centro | `/competicaoadm arena centro` | Define o centro do Coliseu onde você está | `imperiumcompeticao.admin` | Chat |
| arena construir | `/competicaoadm arena construir` | Constrói o Coliseu | `imperiumcompeticao.admin` | Chat |
| arena cancelar | `/competicaoadm arena cancelar` | Cancela o duelo em andamento (não vale na preparação) | `imperiumcompeticao.admin` | Chat |
| arena ir | `/competicaoadm arena ir` | Teleporta ao Coliseu | `imperiumcompeticao.admin` | Chat |
| arena elo | `/competicaoadm arena elo <nick> <elo>` | Ajusta o ELO de um jogador | `imperiumcompeticao.admin` | Chat |
| temporada ver | `/competicaoadm temporada ver <nick>` | Detalhes da temporada de um jogador | `imperiumcompeticao.admin` | Chat |
| temporada fechar | `/competicaoadm temporada fechar` | Fecha a temporada antes da hora (só com `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| gincana fechar | `/competicaoadm gincana fechar <id>` | Fecha uma gincana antes da hora (só com `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| testar duelo | `/competicaoadm testar duelo <a> <b> <vencedor>` | Registra um duelo de teste (só com `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| testar contador | `/competicaoadm testar contador <nick> <fonte> <valor>` | Ajusta um contador de teste (só com `permitirTestes`) | `imperiumcompeticao.admin` | Chat |

O console pode usar todos os comandos. Temporadas e gincanas fecham sozinhas na data de fim.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumcompeticao.admin` | Administração | `/competicaoadm` e todos os subcomandos; editar o Coliseu; entrada no Menu do Reino |
| `imperiumcompeticao.fora` (configurável em `permissaoFora`) | Equipe | Fica fora dos rankings de temporada e gincana |

Títulos padrão (grupos de permissão dados pelo `comandoTitulo`): `titulo_magnata`, `titulo_sabio_reino`, `titulo_incansavel`,
`titulo_matador_chefes`, `titulo_gladiador`, `titulo_heroi_invasoes`, `titulo_campeao_gincana`. Crie esses grupos no seu sistema de
permissões (ou troque os nomes no config).

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumCompeticao/config.json`. Recarregar: `/competicaoadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` / `prefixo` / `fusoHorario` | `pt-BR` / `&8[&6Coliseu&8] &r` / `America/Sao_Paulo` | Idioma, prefixo e fuso |
| `apostasAtivas` | `false` | Liga as apostas em dinheiro (precisa também de `arena.aposta.ligada` e da economia) |
| `banco.*` | desligado | Ver "Banco de dados (opcional)" |
| `permissaoFora` | `imperiumcompeticao.fora` | Quem fica fora dos rankings |
| `comandoDinheiro` | `money add {uuid} {valor}` | Comando do prêmio em dinheiro (só esse formato é aceito; outro volta ao padrão) |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Comando das chaves de caixa |
| `comandoTitulo` | `lp user {nick} parent add {grupo}` | Comando do título |
| `nomesChaves` | `comum`, `rara`, `epica`, `lendaria` | Raridade → nome da caixa |
| `segundosLeitura` / `segundosSalvar` / `segundosPorComando` | `300` / `60` / `10` | Leitura dos contadores, gravação e intervalo entre comandos de prêmio |
| `permitirTestes` | `false` | Libera os comandos de teste e fechar antes da hora. Deixe `false` num servidor real |
| `arena.ligada` | `true` | Liga o Coliseu |
| `arena.mundo` / `centroX` / `centroY` / `centroZ` | `default` / `null` / `null` / `null` | Onde fica o Coliseu (`null` = spawn do mundo; o piso fica 1 bloco abaixo) — troque pelo mundo do seu servidor (ou use `arena centro`) |
| `arena.raio` | `13` | Raio interno do Coliseu (6–40); passar dele + 2 blocos = perde |
| `arena.distanciaInicio` | `8` | Distância de cada duelista ao centro no início |
| `arena.blocos.piso` / `detalhe` / `base` / `vidro` / `centro` | `Rock_Stone_Brick` / `Rock_Marble_Brick` / `Rock_Stone` / `Glass_Block` / `Glass_Block_Yellow` | Blocos da construção (inexistente vira `Rock_Stone`) |
| `arena.segundosConvite` / `segundosContagem` / `segundosMaximo` / `segundosFim` | `60` / `5` / `300` / `4` | Tempos do duelo (passou do máximo sem golpe fatal = empate) |
| `arena.filaMaxima` | `6` | Duplas esperando o Coliseu |
| `arena.limiteDuplaDia` | `3` | Duelos valendo ELO por dupla por dia |
| `arena.diferencaEloFila` | `200` | Tolerância de ELO na fila (cresce 25 a cada 10 s de espera) |
| `arena.eloInicial` / `fatorK` / `fatorKNovato` / `duelosNovato` | `1000` / `32` / `48` / `10` | Cálculo de ELO |
| `arena.pontosVitoria` / `pontosEmpate` / `pontosCla` | `3` / `1` / `1` | Pontos de temporada e de clã |
| `arena.aposta.ligada` / `minimo` / `maximo` / `taxa` | `true` / `100` / `50000` / `0.05` | Aposta (taxa de 0 a 0,5) |
| `arena.anunciar` / `protegerConstrucao` / `soDanoDoAdversario` | `true` / `true` / `true` | Anúncios, proteção do Coliseu e filtro de dano |
| `temporada.ligada` / `alinharComPasse` | `false` / `true` | Liga a temporada (de fábrica vem **desligada**: é um exemplo) e segue as datas do Passe (ImperiumMissoes) |
| `temporada.id` / `nome` / `inicio` / `fim` | `t1` / `Temporada 1` / `2027-01-01` / `2027-03-31` (exemplo) | Temporada sem o Passe (datas `AAAA-MM-DD`) |
| `temporada.mostrar` | `10` | Linhas do ranking (3–50) |
| `temporada.categorias` | 6 categorias | `id`, `nome`, `fonte`, `modo` (`ganho`/`absoluto`), `formato` (`reais`/`minutos`/`numero`), `unidade`, `minimo`, `premios`, `tituloGrupo`, `tituloNome` |
| `gincanas` | nenhuma (lista vazia; exemplo na Instalação) | `id`, `nome`, `inicio`, `fim` (`AAAA-MM-DDTHH:MM`), `descricao`, `missoes` (`id`, `nome`, `fonte`, `meta`, `pontos`), `premios`, `tituloGrupo`, `tituloNome`, `minimo`, `mostrar` |
| `tetos.dinheiroPorPremio` / `chavesPorPremio` / `dinheiroPorTemporada` / `dinheiroPorGincana` | `100000` / `3` / `600000` / `150000` | Tetos dos prêmios (o que passar é cortado e anotado no log) |
| `espelho.ligado` / `segundos` / `duelosHistorico` / `eventos` | `true` / `60` / `2000` / `true` | Espelho no banco (só age com banco ligado) |

**Fontes** aceitas nas categorias e missões: `saldo`, `nivel_rpg`, `nivel_mmo`, `tempo`, `chefes`, `masmorras`, `abates_mobs`,
`abates_jogadores`, `votos`, `invasao_pontos`, `invasao_participacoes`, `arena_pontos`, `arena_vitorias`. `arena_pontos` e
`arena_vitorias` vêm do próprio plugin e funcionam em qualquer modo. As demais são **lidas do banco**, de tabelas de contadores que este
plugin não preenche (contadores de jogador e `invasao_heroi` do ImperiumInvasao): sem essa integração, as categorias e missões dessas
fontes ficam paradas. Num servidor sem ela, monte as temporadas e gincanas com as fontes `arena_*`.

Dados (fonte da verdade, gravação atômica com `.bak`): `dados/arena.json`, `dados/guardados/` (inventários de quem está em duelo — não
apague com o servidor ligado), `dados/temporada.json`, `dados/hall.json`, `dados/gincanas.json`, `dados/premios.json`,
`dados/contadores.json`. Textos: `idiomas/<idioma>.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. Senha e
dados do banco nunca aparecem na tela.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumcompeticao`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

O ImperiumCompeticao exige o Core 1.4.3+, então o painel está sempre disponível; editar o `config.json` + `/competicaoadm recarregar`
também funciona.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos por `banco.ligado`:
- **Sem banco (`false`, padrão de fábrica):** tudo fica em arquivos (`dados/`). Coliseu, ELO, histórico, clãs, apostas, temporada,
  gincana, prêmios, Hall, telas e auditoria funcionam normalmente. Temporadas e gincanas andam só com as fontes `arena_*`; nada é
  espelhado para fora.
- **Com banco MariaDB/MySQL (`true`):** os arquivos **continuam sendo a fonte da verdade**; o plugin **espelha** ranking da arena,
  histórico de duelos, clãs, temporadas, pódios e gincanas para tabelas próprias (para páginas de ranking num site) e **lê** os
  contadores das outras fontes, se as tabelas deles existirem. Banco fora do ar = os rankings dessas fontes só param de andar; nada se
  perde e volta na próxima leitura.

Para ligar, preencha no `config.json`: `banco.ligado: true`, `host`, `porta` (3306), `base`, `usuario`, `senha` e, se quiser,
`parametros`, `tamanhoPool`, `segundosConectar` e `segundosConsulta`. As tabelas do espelho **não são criadas pelo plugin**: o esquema
SQL vem no pacote de download — aplique-o no seu banco. Sem as tabelas, o plugin avisa uma vez no log e só não espelha. A senha fica só
no `config.json` do servidor.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** 1.4.2+ — entrada no **Menu do Reino** (Equipe), botão **Voltar ao menu**, e o `/money` dele com
  confirmação única (`op=`), necessário para pagar prêmios em dinheiro e para as apostas.
- **VaultUnlocked** — economia das apostas.
- **SimpleClaims** — clã do jogador (pontos de clã no Coliseu).
- **ImperiumMissoes** — a temporada segue as datas do Passe.
- **LuckPerms** — títulos por grupo.
- **Better LootBox** — chaves de caixa nos prêmios.
- **ImperiumInvasao** — pontos e participações na Invasão (com banco).

**Recomendados**
- **ImperiumRankup** · **ImperiumHistoria**.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: os prêmios em dinheiro ficam guardados até a equipe pagar com `/competicaoadm pagar <nick>`. Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

## Instalação
1. Pare o servidor.
2. Coloque o ImperiumCore (1.4.3+) e `ImperiumCompeticao-1.2.7.jar` em `mods/` (e ImperiumEssentials, VaultUnlocked e SimpleClaims, se
   quiser prêmios em dinheiro, apostas e clãs).
3. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumCompeticao/`.
4. Ajuste `arena`, `temporada` e os comandos de prêmio (tela de Configurações ou `config.json`). A temporada vem desligada: ponha
   `temporada.ligada = true` com o id, o nome e as datas da sua. Nenhuma gincana vem pronta: crie as suas em `gincanas` (exemplo abaixo).
5. Crie os grupos de título no seu sistema de permissões e dê `imperiumcompeticao.admin` à administração.
6. Em jogo, rode `/competicaoadm arena centro` no lugar escolhido e depois `/competicaoadm arena construir`.
7. Se quiser apostas, ligue `apostasAtivas` e rode `/competicaoadm recarregar`.

Exemplo de gincana (no `config.json`, depois `/competicaoadm recarregar`):

```json
"gincanas": [
  {
    "id": "exemplo", "nome": "Gincana de Exemplo",
    "inicio": "2027-02-01T00:00", "fim": "2027-02-14T23:59",
    "descricao": "Duas semanas de missões: cada meta batida vale pontos.",
    "missoes": [
      { "id": "tempo5h", "nome": "Jogar 5 horas", "fonte": "tempo", "meta": 300, "pontos": 10 },
      { "id": "duelo1", "nome": "Vencer 1 duelo no Coliseu", "fonte": "arena_vitorias", "meta": 1, "pontos": 10 }
    ],
    "premios": [ { "dinheiro": 5000 }, { "dinheiro": 3000 }, { "dinheiro": 1000 } ],
    "tituloGrupo": "titulo_campeao_gincana", "tituloNome": "Campeão da Gincana",
    "minimo": 10, "mostrar": 10
  }
]
```

Desfazer: tirar o jar. Os dados ficam no disco e inventários guardados voltam quando o plugin voltar.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Edite a cópia que o plugin cria em `mods/ImperiumHub_ImperiumCompeticao/idiomas/` e use
`/competicaoadm recarregar`. Telas, respostas dos comandos e anúncios seguem o idioma do jogo de quem lê (pt → pt-BR, en → en-US; outro →
o padrão do servidor). Chave que faltar cai no padrão. Outros idiomas sem recompilar (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumCompeticao` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` →
`/imperiumcore idioma conferir ImperiumCompeticao <codigo>` → reinicie.

## Auditoria e logs
Tudo vai para a **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do
Reino › Equipe):
- **Arena:** `arena.desafio`, `arena.aceitar`, `arena.recusar`, `arena.fila.entrar` / `arena.fila.sair`, `arena.sair`,
  `arena.duelo.inicio`, `arena.duelo.fim` (vencedor, motivo, ELO), `arena.duelo.cancelar` — com o motivo de cada recusa.
- **Teleportes com origem e destino:** `teleporte.arena.ida`, `teleporte.arena.volta`, `teleporte.arena.assistir`,
  `teleporte.arena.voltar`, `teleporte.arena.admin`.
- **Inventário:** `item.arena.foto` e `item.arena.devolver` (o que não estava mais no lugar não é recriado); `item.arena.soltar` e
  `bloco.arena.mexer` registram as recusas.
- **Dinheiro (saldo antes/depois):** `dinheiro.arena.aposta`, `dinheiro.arena.pote`, `dinheiro.arena.devolver`, `dinheiro.premio.pagar`;
  `item.premio.chave`; `rank.premio.titulo`; `premio.guardar`.
- **Temporada e gincana:** `temporada.abrir` / `temporada.fechar`, `gincana.abrir`, `gincana.missao`, `gincana.fechar`.
- **Equipe:** `admin.painel.abrir`, `admin.recarregar`, `admin.ler`, `admin.pagar`, `admin.arena.centro`, `bloco.arena.construir`,
  `admin.arena.cancelar`, `rank.arena.elo`, `admin.testar.*`.

**Nada pago em dobro.** Cada crédito ou prêmio é uma **operação única** do Core com id fixo (pote e devolução de aposta por duelo, prêmio
por temporada/gincana, categoria e posição). Fechar a mesma temporada de novo não cria outro prêmio; clique duplo, dois admins ou reinício
no meio → "pedido já registrado". O dinheiro vai pelo UUID do jogador, com `op=` (o mesmo id nunca credita duas vezes). Na aposta, a
cobrança em aberto é gravada antes do saque e a decisão (devolve ou pote) antes de acertar; numa queda, a partida refaz os **mesmos**
créditos e os já feitos dão "repetida". Entrega incerta fica **pendente para a equipe** em `/auditoria` › Operações — nunca repetida
sozinha. Desligar as apostas no meio de um duelo não cobra nada.

**Modo seguro.** Se o diário da auditoria parar de gravar: prêmios não são pagos (continuam guardados), duelos com aposta não começam, e
`pagar`, fechar temporada/gincana, ajustar ELO e testes são recusados com aviso. Duelo sem aposta, rankings, telas e consultas continuam.

**Log técnico.** Avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumCompeticao/AAAA-MM-DD.jsonl`, com o id da operação.

**Limites honestos:** o saldo é do provedor de economia — registramos o que ele informou. Chaves (Better LootBox) e título (LuckPerms) por
console não têm confirmação única: se o comando não confirmar, fica pendente para a equipe conferir. Itens entregues no inventário são
salvos na hora; baús, blocos e itens no chão dependem do salvamento do mundo (10 s).

## Perguntas frequentes
- **Perco meus itens no duelo?** Não. O inventário é guardado antes e devolvido no fim. Poções e flechas gastas na luta não voltam.
- **O servidor caiu no meio do duelo. E agora?** No próximo login você volta ao lugar de antes com o inventário; uma aposta em aberto é
  acertada pelo registro (ou fica para a equipe, se a cobrança ficou incerta).
- **Não aparece a opção de aposta.** Ligue `apostasAtivas` (e `arena.aposta.ligada`) e confira se há economia (VaultUnlocked) e o
  ImperiumEssentials 1.4.2+.
- **Posso farmar ELO com uma conta secundária?** Não compensa: no máximo 3 duelos valendo por dupla por dia, e desistência antes de 30 s
  vira amistoso.
- **Para onde vai a taxa da aposta?** Some da economia (5%), para segurar a inflação. A aposta nunca cria dinheiro.
- **Por que o ranking da temporada não mexe?** Categorias com fontes fora de `arena_*` dependem dos contadores no banco; sem eles, a
  contagem fica parada. Use as fontes `arena_*` ou ligue a integração.
- **O prêmio em dinheiro não saiu.** É preciso o ImperiumEssentials 1.4.2+ (o `/money` com confirmação única); sem ele, o prêmio fica
  guardado e nunca é pago em dobro. Use `/competicaoadm pagar <nick>` com o jogador online.

## Histórico de versões
- **1.2.7** (24/12/2026) — padrões de fábrica neutros: a temporada de exemplo vem desligada (`temporada.ligada = false`, "Temporada 1") e nenhuma gincana vem pronta (exemplo no manual); quem já tem config continua igual.
- **1.2.6** (23/12/2026) — valores na moeda do servidor (símbolo do ImperiumCore 1.4.4+; com Core antigo, "$"); `/competicaoadm status` e `recarregar` no idioma de quem pede (pt-BR e en-US); Coliseu de fábrica no mundo `default` com centro no spawn do mundo (`centroX/Y/Z` = null).
- **1.2.5** (23/12/2026) — banco opcional com `banco.ligado` (instalação nova sem banco; exige ImperiumCore 1.4.3+).
- **1.2.4** — apostas reescritas sem dinheiro perdido nem duplicado (cobrança gravada antes do saque, acerto duplo bloqueado, desligar no
  meio não cobra), prêmios pelo UUID, telas `/duelo`, `/temporada` e `/gincana` no molde novo (desafiar escolhendo o jogador na lista,
  categorias em botões, páginas), gincanas em lista no painel de ADM e en-US completo.
- **1.2.3** — opções editáveis no painel de configurações do ImperiumCore 1.4+.
- **1.2.1** — revisão de segurança: cobrança da aposta em 3 estados, economia conferida pela API, pedidos da equipe sem duplicar, ator real
  do botão de tela, nome atual nos comandos.
- **1.2.0** — auditoria central, operação única em todo crédito e prêmio, retomada segura, modo seguro, log técnico e idioma por jogador.
- **1.1.0** — telas no molde Imperium, painel de ADM em tela, entrada no Menu do Reino, pt-BR e en-US.
- **1.0.0–1.0.1** — primeira versão (Coliseu, Temporadas e Gincana) e revisão de segurança.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.md) | Guerra de clãs. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.md) | Chefe cooperativo em hora marcada. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.md) | Recompensa diária, missões e passe de temporada. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.md) | Registro de blocos e baús, com desfazer. |
