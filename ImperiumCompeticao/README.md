<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumCompeticao — Coliseu PvP 1x1, Temporadas e Gincana
> Versão 1.0.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Autor: ImperiumHub

> **Atenção (1.2.0): apostas em dinheiro desligadas nesta versão, aguardando revisão; não religar sem revisão independente.**
> A opção `apostasAtivas` (config.json) vem `false`: desafio com aposta é recusado com aviso e nenhum caminho cobra, devolve ou
> paga aposta. Duelos sem aposta, temporada e gincana funcionam normalmente. Aposta antiga de duelo interrompido não é paga nem
> devolvida sozinha: vai para a equipe em `/auditoria` › Operações.

## O que faz
O ImperiumCompeticao junta três modos de competição num plugin só, com uma tela de 4 abas (Coliseu, Temporada, Gincana e Hall).

**Coliseu (Arena PvP 1x1):** desafie alguém com `/duelo <jogador>` (com aposta opcional) ou entre na **fila ranqueada** por ELO com `/duelo fila`. A luta acontece num Coliseu que o próprio plugin constrói. **Ninguém morre** — o golpe fatal decide — e **nada se perde**: o inventário é guardado em disco antes da luta e devolvido no fim, com o jogador de volta ao lugar de onde saiu. Vitórias contra outro clã somam pontos ao clã.

**Temporadas:** rankings por categoria (dinheiro juntado, níveis de habilidade, tempo jogado, chefes, pontos no Coliseu e pontos na Invasão), medindo o que cada jogador **ganhou desde o começo da temporada**. No fim, prêmios para o pódio, título permanente ao 1º e registro no **Hall da Temporada**. Nada do jogador é apagado; só a contagem recomeça.

**Gincana:** evento com período e lista de missões; cada meta batida dá pontos na hora, e no fim os 3 primeiros ganham prêmio e o 1º leva o título de campeão.

## Recursos
- Desafio direto com convite de 60 s, aposta com caução (R$ 100 a R$ 50.000) e taxa de 5% que sai da economia.
- Fila ranqueada por ELO (tolerância que cresce com a espera), ELO inicial 1000 e fator K maior para novatos.
- Anti-farm: no máximo 3 duelos valendo ELO por dupla por dia; desistência antes de 30 s vira amistoso.
- Inventário guardado com o formato do próprio jogo e devolvido slot a slot (a quantidade nunca aumenta).
- Volta automática no próximo login se o servidor cair no meio, com aposta devolvida.
- PvP só entre os dois duelistas, mesmo num mundo com PvP desligado; espectadores na arquibancada.
- Coliseu construído por comando com a API de blocos e protegido contra edição.
- Temporadas com 6 categorias configuráveis, podem seguir as datas do Passe do ImperiumMissoes.
- Gincanas com missões por meta, pontos, prêmios e título.
- Prêmios por comandos configuráveis, com tetos por prêmio, por temporada e por gincana, e fila para offline.
- Espelho opcional num banco MariaDB/MySQL para páginas de ranking no site.

## Telas (versão 1.1.0)

Painel de ADM em tela (`/competicaoadm` sem subcomando): reler contadores, ver jogador na temporada, pagar prêmios guardados, definir Elo, fechar temporada e gincana. `arena centro/construir/cancelar/ir` (posição de quem digita) e `testar` seguem no chat.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/duelo` | `/duelo` | Abre a tela na aba Coliseu | livre | Tela |
| `/duelo <jogador>` | `/duelo <jogador> [aposta]` | Desafia um jogador (com aposta opcional) | livre | Chat |
| `/duelo aceitar` / `recusar` | `/duelo aceitar` · `/duelo recusar` | Responde ao convite | livre | Chat |
| `/duelo fila` | `/duelo fila` | Entra/sai da fila ranqueada | livre | Chat |
| `/duelo sair` | `/duelo sair` | Desiste do duelo ou sai da fila | livre | Chat |
| `/duelo assistir` / `voltar` | `/duelo assistir` · `/duelo voltar` | Vai para a arquibancada e volta | livre | Chat |
| `/duelo ranking` | `/duelo ranking` | Ranking por ELO | livre | Chat |
| `/duelo historico` | `/duelo historico` | Seus últimos duelos | livre | Chat |
| `/duelo clas` | `/duelo clas` | Ranking de clãs | livre | Chat |
| `/duelo regras` | `/duelo regras` | Regras do Coliseu | livre | Chat |
| `/duelo ver` | `/duelo ver <nick>` | Ficha de duelos de um jogador | livre | Chat |
| `/temporada` | `/temporada` | Abre a tela na aba Temporada | livre | Tela |
| `/temporada top` | `/temporada top <categoria>` | Ranking de uma categoria (`riqueza`, `nivel`, `tempo`, `chefes`, `arena`, `invasao`) | livre | Chat |
| `/temporada hall` | `/temporada hall` | Hall das temporadas | livre | Chat |
| `/temporada regras` | `/temporada regras` | Regras da temporada | livre | Chat |
| `/temporada ver` | `/temporada ver <nick>` | Posição de um jogador | livre | Chat |
| `/gincana` | `/gincana` | Abre a tela na aba Gincana | livre | Tela |
| `/gincana missoes` | `/gincana missoes` | Missões e seu progresso | livre | Chat |
| `/gincana top` | `/gincana top` | Ranking da gincana | livre | Chat |
| `/gincana regras` | `/gincana regras` | Regras da gincana | livre | Chat |
| `/gincana ver` | `/gincana ver <nick>` | Pontos de um jogador | livre | Chat |

Pelo console, `/duelo` mostra o ranking.

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/competicaoadm status` | `/competicaoadm status` | Resumo | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm recarregar` | `/competicaoadm recarregar` | Relê config e idiomas | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm ler` | `/competicaoadm ler` | Lê os contadores agora | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm pagar` | `/competicaoadm pagar <nick>` | Entrega prêmios guardados | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena centro` | `/competicaoadm arena centro` | Define o centro do Coliseu onde você está | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena construir` | `/competicaoadm arena construir` | Constrói o Coliseu | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena cancelar` | `/competicaoadm arena cancelar` | Cancela o duelo em andamento | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena ir` | `/competicaoadm arena ir` | Teleporta ao Coliseu | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm arena elo` | `/competicaoadm arena elo <nick> <elo>` | Ajusta o ELO de um jogador | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm temporada ver` | `/competicaoadm temporada ver <nick>` | Detalhes da temporada de um jogador | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm temporada fechar` | `/competicaoadm temporada fechar` | Fecha a temporada (só com `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm gincana fechar` | `/competicaoadm gincana fechar <id>` | Fecha uma gincana (só com `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm testar duelo` | `/competicaoadm testar duelo <a> <b> <vencedor>` | Registra duelo de teste (só com `permitirTestes`) | `imperiumcompeticao.admin` | Chat |
| `/competicaoadm testar contador` | `/competicaoadm testar contador <nick> <fonte> <valor>` | Ajusta contador de teste (só com `permitirTestes`) | `imperiumcompeticao.admin` | Chat |

O console pode usar todos os comandos.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumcompeticao.admin` | Administração | `/competicaoadm` e todos os subcomandos; editar o Coliseu |
| `imperiumcompeticao.fora` (configurável em `permissaoFora`) | Equipe | Fica fora dos rankings de temporada e gincana |

Títulos padrão (grupos de permissão dados pelo `comandoTitulo`): `titulo_magnata`, `titulo_sabio_reino`, `titulo_incansavel`, `titulo_matador_chefes`, `titulo_gladiador`, `titulo_heroi_invasoes`, `titulo_campeao_gincana`.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumCompeticao/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` / `prefixo` / `fusoHorario` | `pt-BR` / `&8[&6Coliseu&8] &r` / `America/Sao_Paulo` | Idioma, prefixo e fuso |
| `banco.*` | vazio | Conexão MariaDB/MySQL (contadores e espelho) |
| `usarBancoDaPonte` | `true` | Sem `banco`, usa a conexão do ImperiumPonte |
| `permissaoFora` | `imperiumcompeticao.fora` | Quem fica fora dos rankings |
| `comandoDinheiro` / `comandoChave` / `comandoTitulo` | `money add {nick} {valor}` / `lootbox givekey {nick} {caixa} {qtd}` / `lp user {nick} parent add {grupo}` | Comandos dos prêmios |
| `nomesChaves` | raridade → nome da caixa | Nomes das caixas |
| `segundosLeitura` / `segundosSalvar` / `segundosPorComando` | `300` / `60` / `10` | Leitura dos contadores, gravação e intervalo entre comandos de prêmio |
| `permitirTestes` | `false` | Libera os comandos de teste |
| `arena.ligada` | `true` | Liga o Coliseu |
| `arena.mundo` / `centroX` / `centroY` / `centroZ` / `raio` | `minijogos` / `0.5` / `100` / `80.5` / `13` | Onde fica o Coliseu |
| `arena.distanciaInicio` | `8` | Distância entre os duelistas no início |
| `arena.blocos.piso` / `detalhe` / `base` / `vidro` / `centro` | `Rock_Stone_Brick` / `Rock_Marble_Brick` / `Rock_Stone` / `Glass_Block` / `Glass_Block_Yellow` | Blocos da construção |
| `arena.segundosConvite` / `segundosContagem` / `segundosMaximo` / `segundosFim` | `60` / `5` / `300` / `4` | Tempos do duelo |
| `arena.filaMaxima` | `6` | Duplas esperando |
| `arena.limiteDuplaDia` | `3` | Duelos valendo ELO por dupla por dia |
| `arena.diferencaEloFila` | `200` | Tolerância de ELO na fila |
| `arena.eloInicial` / `fatorK` / `fatorKNovato` / `duelosNovato` | `1000` / `32` / `48` / `10` | Cálculo de ELO |
| `arena.pontosVitoria` / `pontosEmpate` / `pontosCla` | `3` / `1` / `1` | Pontos de temporada e de clã |
| `arena.aposta.ligada` / `minimo` / `maximo` / `taxa` | `true` / `100` / `50000` / `0.05` | Aposta |
| `arena.anunciar` / `protegerConstrucao` / `soDanoDoAdversario` | `true` / `true` / `true` | Anúncios, proteção e filtro de dano |
| `temporada.ligada` / `alinharComPasse` | `true` / `true` | Liga e segue as datas do Passe (ImperiumMissoes) |
| `temporada.id` / `nome` / `inicio` / `fim` | `t1` / nome / `2026-12-22` / `2027-01-31` | Temporada sem o Passe |
| `temporada.mostrar` | `10` | Linhas do ranking |
| `temporada.categorias` | 6 categorias | `id`, `nome`, `fonte`, `modo`, `formato`, `unidade`, `minimo`, `premios`, `tituloGrupo`, `tituloNome` |
| `gincanas` | 1 gincana de exemplo | `id`, `nome`, `inicio`, `fim`, `descricao`, `missoes` (`id`, `nome`, `fonte`, `meta`, `pontos`), `premios`, `tituloGrupo`, `tituloNome`, `minimo`, `mostrar` |
| `tetos.dinheiroPorPremio` / `chavesPorPremio` / `dinheiroPorTemporada` / `dinheiroPorGincana` | `100000` / `3` / `600000` / `150000` | Tetos dos prêmios |
| `espelho.ligado` / `segundos` / `duelosHistorico` / `eventos` | `true` / `60` / `2000` / `true` | Espelho no banco |

Fontes aceitas nas categorias e missões: `saldo`, `nivel_rpg`, `nivel_mmo`, `tempo`, `chefes`, `masmorras`, `abates_mobs`, `abates_jogadores`, `votos`, `invasao_pontos`, `invasao_participacoes`, `arena_pontos`, `arena_vitorias`. Só as duas últimas vêm do próprio plugin; as demais são lidas do banco mantido pelo ImperiumPonte (e pelo ImperiumInvasao).

Dados (fonte da verdade, gravação atômica com `.bak`): `dados/arena.json`, `dados/guardados/` (inventários de quem está em duelo — não apague com o servidor ligado), `dados/temporada.json`, `dados/hall.json`, `dados/gincanas.json`, `dados/premios.json`, `dados/contadores.json`.
Textos: `mods/ImperiumHub_ImperiumCompeticao/idiomas/<idioma>.lang`.
Recarregar: `/competicaoadm recarregar`.

## Dependências
- **Obrigatórias:** ImperiumHub:ImperiumCore.
- **Opcionais:** ImperiumHub:ImperiumPonte (banco com os contadores de temporada/gincana) · ImperiumHub:ImperiumMissoes (datas do Passe) · TheNewEconomy:VaultUnlocked (aposta) · Buuz135:SimpleClaims (clãs) · LuckPerms:LuckPerms (títulos) · fof1092:EssentialsPlus (comando de dinheiro) · GilloDaby:Better LootBox (chaves).
- **Banco de dados:** JSON em arquivo é a fonte da verdade; MariaDB/MySQL para ler contadores e espelhar rankings (sem banco, as temporadas e gincanas ficam paradas, mas nada se perde).
- **Outros plugins Imperium:** ImperiumPonte, ImperiumMissoes e ImperiumInvasao, opcionais.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- ImperiumCore `*`.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** — Com o **ImperiumEssentials** (1.3.0+), aparece no **Menu do Reino** (categoria Aventura) abrindo as telas e o painel de ADM. Sem ele, tudo funciona igual pelos comandos.
- **VaultUnlocked** — apostas e prêmios em dinheiro.
- **EndgameAndQoL**, **MajorDungeons**, **GoneFishing** — fontes de pontos da gincana.
- **ImperiumVotos** — votos contam na gincana.

**Recomendados**
- **ImperiumRankup** · **ImperiumHistoria**.

## Instalação
1. Pare o servidor.
2. Coloque os jars da ImperiumCore e do ImperiumCompeticao em `mods/` (e VaultUnlocked/SimpleClaims, se quiser aposta e clãs).
3. Suba o servidor e ajuste `arena`, `temporada`, `gincanas` e os comandos de prêmio no `config.json`.
4. Crie os grupos de título no seu sistema de permissões e dê `imperiumcompeticao.admin` à administração.
5. Em jogo, rode `/competicaoadm arena construir` uma vez (ou `/competicaoadm arena centro` antes, para escolher o lugar).
6. Rode `/competicaoadm recarregar`.

Para desinstalar, tire o jar; os dados ficam no disco e inventários guardados voltam quando o plugin voltar.

## Perguntas frequentes
**Perco meus itens no duelo?** Não. O inventário é guardado antes e devolvido no fim. Poções e flechas gastas na luta não voltam.

**O servidor caiu no meio do duelo. E agora?** No próximo login você volta ao lugar de antes com o inventário, e a aposta é devolvida.

**Posso farmar ELO com uma conta secundária?** Não compensa: no máximo 3 duelos valendo por dupla por dia, e desistência antes de 30 s vira amistoso.

**Para onde vai a taxa da aposta?** Some da economia (5%), para segurar a inflação. A aposta nunca cria dinheiro.

**Por que o ranking da temporada não mexe?** Ele depende da leitura dos contadores no banco a cada 5 minutos; sem o banco, a contagem fica parada.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` vem completo. Para mudar um texto, edite a cópia que o plugin cria em `mods/ImperiumHub_Competicao/idiomas/` e recarregue com o comando de admin. Cada jogador vê as telas no idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor). Chave que faltar cai no padrão. Novos idiomas para a comunidade (ex.: `es-ES.lang`) entram pelo esquema central de idiomas do ImperiumCore.

## Auditoria e logs
Desde a 1.2.0 a competição grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes + cópia
no banco; consulta em `/auditoria`, Menu do Reino › Equipe):
- **Arena:** `arena.desafio`, `arena.aceitar`, `arena.recusar`, `arena.fila.entrar` / `arena.fila.sair`, `arena.sair`,
  `arena.duelo.inicio` (duelo, adversário, ranqueado, aposta), `arena.duelo.fim` (vencedor, motivo, ELO antes/variação,
  temporada), `arena.duelo.cancelar` — com o motivo de cada recusa (sem saldo, modo seguro, foto do inventário falhou…).
- **Teleportes com origem e destino:** `teleporte.arena.ida` (até o Coliseu), `teleporte.arena.volta` (de volta ao lugar de
  origem), `teleporte.arena.assistir`, `teleporte.arena.voltar` e `teleporte.arena.admin` (`/competicaoadm arena ir`).
- **Inventário:** `item.arena.foto` (itens guardados antes do duelo e onde estava) e `item.arena.devolver` (devolução; o que não
  estava mais no lugar NÃO é recriado). `item.arena.soltar` e `bloco.arena.mexer` registram as recusas (no máximo 1 a cada 3 s).
- **Dinheiro (saldo antes/depois):** `dinheiro.arena.aposta` (cobrança), `dinheiro.arena.pote`, `dinheiro.arena.devolver` e, para
  prêmios, `dinheiro.premio.pagar`; chaves `item.premio.chave`; título `rank.premio.titulo`; `premio.guardar` quando o prêmio entra
  na fila de entrega.
- **Temporada e gincana:** `temporada.abrir` / `temporada.fechar` (pódio), `gincana.abrir`, `gincana.missao` (pontos antes/depois),
  `gincana.fechar`.
- **Equipe:** `admin.painel.abrir`, `admin.recarregar`, `admin.ler`, `admin.pagar`, `admin.arena.centro`, `bloco.arena.construir`
  (centro, raio, blocos postos), `admin.arena.cancelar`, `rank.arena.elo` (ELO antes/depois), `admin.testar.*`.

**Nada pago em dobro.** Cada crédito ou prêmio é uma **operação única** do Core com id determinístico: pote
`arena:<duelo>:pote`, devolução de aposta `arena:<duelo>:<jogador>:devolve`, prêmio de temporada
`temporada:<id>:<categoria>:<posição>:din|cx:<caixa>|tit`, de gincana `gincana:<id>:<posição>:…`. Fechar a mesma temporada de novo
não cria outro prêmio; clique duplo, dois admins ou reinício no meio → "pedido já registrado". Dinheiro por comando de console vai
com `op=<ref>` (contrato do ImperiumEssentials 1.4.0: o mesmo ref nunca credita duas vezes). Antes de acertar uma aposta, a
decisão (devolve ou pote) é gravada no arquivo do duelo; numa queda, a partida refaz os **mesmos** créditos e os já feitos dão
"repetida". Se a entrega ficar incerta (sem resposta da economia, comando sem confirmação), fica **pendente para a equipe** em
`/auditoria` › Operações — nunca repetida sozinha. Na retomada, só se conclui sozinha a operação cujo id está gravado nos dados
do plugin (`premios.json`/`arena.json`); sem essa prova, a equipe decide.

**Modo seguro.** Se o diário da auditoria parar de gravar: prêmios não são pagos (continuam guardados), duelos com aposta não
começam, e `pagar`, fechar temporada/gincana, ajustar ELO e testes da equipe são recusados com aviso. Duelo sem aposta, rankings,
telas e consultas continuam.

**Log técnico.** Avisos e erros vão para `mods/ImperiumHub_ImperiumCore/logs/ImperiumCompeticao/AAAA-MM-DD.jsonl` com o id da
operação como correlação; falhas tratadas nunca são engolidas.

**Idioma.** Telas, respostas dos comandos e anúncios seguem o idioma do jogo de quem lê, pelo ImperiumCore (pt → pt-BR, en →
en-US e os da comunidade em `idiomas/`).

**O que não é registrado / limites honestos:** o saldo da carteira é do provedor de economia — registramos o que ele informou.
A entrega de chaves (Better LootBox) e título (LuckPerms) por console não tem `op=`: se o comando não confirmar, fica pendente
para a equipe conferir no jogo. Se o servidor cair entre cobrar a aposta e gravar o duelo em disco (fração de segundo), a
cobrança aparece na auditoria mas a devolução automática não acontece — a equipe devolve pelo registro.

### Garantias novas da 1.2.1 (revisão de segurança, 23/12/2026)
- **Economia conferida:** o plugin confere pela API quem é o dono do `/money`. Só com o ImperiumEssentials 1.4.2+ um crédito por console roda (com `op=` derivado da operação; um `op=` escrito no config é ignorado). Sem ele, o `/money` não roda e nunca é repetido.
- **Resposta incerta não é recusa:** quando a economia não responde com clareza, a operação fica pendente para a equipe em /auditoria › Operações — nada é devolvido nem repetido sozinho.
- **Pedidos da equipe:** clique duplo ou dois admins com o mesmo pedido entregam uma vez só (id do pedido, sem relógio, com janela anti-clique-duplo).
- **Quem fez:** o botão de tela é registrado como o admin que o apertou; o console só aparece quando foi o console.
- **Nome atual:** comandos de prêmio com `{nick}` usam o nome atual do jogador (quem trocou de nick não é pago na pessoa errada).
- **Limite honesto:** itens entregues no inventário são salvos na hora; baús, blocos e itens no chão dependem do salvamento do mundo (10 s).
- **Neste plugin:** Aposta com cobrança incerta fica pendente; com apostas desligadas nenhum crédito de arena sai sozinho; duelo em preparação não pode ser cancelado.

## Histórico de versões
- **1.2.1** (23/12/2026) — revisão de segurança: Aposta com cobrança incerta fica pendente; com apostas desligadas nenhum crédito de arena sai sozinho; duelo em preparação não pode ser cancelado. Economia conferida pela API (ImperiumEssentials 1.4.2+), respostas incertas pendentes para a equipe, pedidos da equipe sem relógio, ator real do botão de tela, nome atual nos comandos.
- **1.2.0** (23/12/2026) — auditoria central de todo efeito (duelos, teleportes com origem e destino, inventário, apostas e prêmios com saldo antes/depois, temporada, gincana, ações da equipe), operação única com id determinístico em todo crédito e prêmio (dinheiro com `op=`), retomada segura depois de queda, modo seguro, log técnico e idioma por jogador também no chat e nos anúncios.
- **1.1.0** (23/12/2026) — telas no molde padrão do ImperiumTale (caminho, abas, Voltar, Início, Voltar ao menu com o ImperiumEssentials, confirmação que executa exatamente o que mostrou), painel de ADM em tela, opções no Menu do Reino, textos em pt-BR e en-US. Painéis de ADM com escolha do jogador numa lista dos que estão online (em vez de digitar o nick), sugestão de nicks ao digitar os comandos (Tab), e nenhuma falha engolida em silêncio.

## Licença
A definir (Todos os direitos reservados até a definição).
