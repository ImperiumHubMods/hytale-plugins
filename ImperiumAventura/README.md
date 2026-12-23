<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumAventura — Masmorra sem fim e Caçada às Elites com ranking semanal

> Versão 1.1.0 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Autor: ImperiumHub

## O que faz

O ImperiumAventura traz dois modos de aventura com ranking semanal.

A **Masmorra do Reino** fica aberta 24 h: o jogador entra numa arena só da corrida (uma instância do jogo) e enfrenta **andares sem fim**, cada um mais difícil que o anterior, com um **guardião a cada 5 andares**. Dá para chamar até 3 amigos. **Ninguém perde itens**: o golpe que mataria o jogador é cancelado, ele é curado e sai da masmorra levando o que já ganhou. O ranking da semana premia quem chegar mais longe (empate = menor tempo).

A **Caçada Elite** aproveita as elites ★ e ★★ que o RPGLeveling já sorteia: quanto mais longe do spawn, mais fortes elas ficam e melhor o saque. Elas ganham nome colorido, dão dinheiro, chaves, XP extra e, raramente, uma relíquia — tudo com teto diário para não virar torneira de dinheiro. Os Caçadores também têm ranking semanal.

## Recursos

- Corrida em instância própria (mapa configurável, com reserva), até 4 jogadores por corrida e 4 corridas ao mesmo tempo.
- Dificuldade crescente por andar e por jogador, com tetos; faixas de criaturas que mudam com os andares; guardiões nomeados.
- Morte cancelada: o jogador é curado e sai; vale o último andar vencido. Cura entre andares.
- Prêmio por andar com teto por corrida e por dia; chaves em marcos; relíquia rara semanal; XP do RPGLeveling.
- Ranking semanal (segunda 00:00) com prêmios para o top 3 e título temporário.
- Caçada Elite: bônus por distância do spawn, cor no nome das elites, aviso no primeiro golpe, saque com tetos (dinheiro e chaves por dia, relíquia por semana).
- Anúncio de elite ★★ e relíquia (chat e Discord, com intervalo).
- Prêmios para quem estiver offline ficam guardados e saem no próximo login (nunca em dobro).
- Integração com missões (ImperiumMissoes) e espelho opcional no site.
- Limites de desempenho: criaturas vivas por corrida e no servidor, nascimentos naturais desligados na instância.

## Comandos

### Jogadores

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/masmorra` | `/masmorra` | Abre a sala do grupo (entrar, convidar, aceitar, começar, ranking) | livre | Tela |
| `/masmorra info` | `/masmorra info` | Situação no chat (o que o `/masmorra` fazia até a 1.0.2) | livre | Chat |
| `/masmorra entrar` | `/masmorra entrar` | Abre uma corrida nova (você é o líder) | livre | Chat |
| `/masmorra sair` | `/masmorra sair` | Sai da corrida (vale o último andar vencido) | livre | Chat |
| `/masmorra convidar` | `/masmorra convidar <nick>` | Convida um jogador (antes do 1º andar) | livre | Chat |
| `/masmorra aceitar` | `/masmorra aceitar` | Aceita o convite | livre | Chat |
| `/masmorra comecar` | `/masmorra comecar` | Líder começa o 1º andar sem esperar | livre | Chat |
| `/masmorra ranking` | `/masmorra ranking` | Ranking da semana | livre | Chat |
| `/masmorra campeoes` | `/masmorra campeoes` | Campeões das últimas semanas | livre | Chat |
| `/masmorra historico` | `/masmorra historico` | Últimas corridas | livre | Chat |
| `/masmorra regras` | `/masmorra regras` | Como funciona | livre | Chat |
| `/elites` | `/elites` | Abre a tela da Caçada Elite (seus números, ranking, campeões) | livre | Tela |
| `/elites info` | `/elites info` | Seus números no chat (o que o `/elites` fazia até a 1.0.2) | livre | Chat |
| `/elites ranking` | `/elites ranking` | Ranking da semana dos Caçadores | livre | Chat |
| `/elites campeoes` | `/elites campeoes` | Campeões das últimas semanas | livre | Chat |
| `/elites regras` | `/elites regras` | Como funciona a Caçada Elite | livre | Chat |

### Administração

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/aventuraadm status` | `/aventuraadm status` | Corridas, criaturas, semana, banco | `imperiumaventura.admin` | Chat |
| `/aventuraadm recarregar` | `/aventuraadm recarregar` | Relê config e textos e confere mapas e criaturas | `imperiumaventura.admin` | Chat |
| `/aventuraadm conferir` | `/aventuraadm conferir` | Confere papéis das criaturas, mapas e RPGLeveling | `imperiumaventura.admin` | Chat |
| `/aventuraadm pagar` | `/aventuraadm pagar <nick>` | Entrega prêmios guardados de um jogador | `imperiumaventura.admin` | Chat |
| `/aventuraadm cancelar` | `/aventuraadm cancelar <numero>` | Cancela uma corrida (andares vencidos são pagos) | `imperiumaventura.admin` | Chat |
| `/aventuraadm testar …` | `corrida <nick>` · `limpar` · `cair <nick>` · `sair <nick>` · `elite <nick> <estrelas> <nivel> <distancia>` · `elitereal <papel> <estrelas> <distancia>` · `semana` | Testes de laboratório (só com `permitirTestes = true`) | `imperiumaventura.admin` | Chat |

## Telas (novo na 1.1.0)
Todas as telas seguem o mesmo molde: caminho no topo, **Voltar**, **Início**, abas, ação perigosa com **Confirmar/Cancelar** e, com o ImperiumEssentials 1.3.0+, **Voltar ao menu**. A tela chama o mesmo serviço do comando: as permissões e regras são as mesmas — a tela nunca libera mais do que o comando. O comando sem argumento abre a tela; os subcomandos continuam como atalhos no chat.

- `/masmorra` — **sala do grupo**: fora de corrida → convite pendente com **Aceitar**, **Entrar na masmorra** e o seu recorde; dentro → membros (dentro/chegando/caiu/saiu), **Convidar** escolhendo quem está online, **Começar agora** (líder, na espera) e **Sair** (com confirmação). Abas Ranking (sua linha em verde), Campeões, Histórico e Regras. Não há "pronto" por jogador: quem começa é o líder (ou a espera acaba sozinha).
- `/elites` — **Caçada Elite**: seus números da semana, Ranking dos Caçadores, Campeões e Regras.
- `/aventuraadm` — **painel da equipe**: Situação (status, conferir, recarregar) e Corridas em andamento com **Cancelar** (confirmação; os andares vencidos são pagos).
- Ficam no chat: `/aventuraadm pagar <nick>` e `testar …` (laboratório).
- Painel da equipe ganhou a aba **Prêmios guardados** (Pagar com confirmação, igual ao `/aventuraadm pagar`).
- Listas longas em páginas (« Anterior · Página x de y · Próxima »). Sugestões nos argumentos dos comandos (nicks online, clãs, zonas, donos).

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumaventura.admin` | Administradores | `/aventuraadm` |
| `imperiumaventura.fora` | Equipe que testa, câmeras | Fica fora dos rankings e dos prêmios semanais (nó configurável em `permissaoFora`) |

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumAventura/config.json`. Recarregar: `/aventuraadm recarregar`.

**Geral**

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma |
| `prefixoMasmorra` / `prefixoElite` | `&8[&5Masmorra&8] &r` / `&8[&6Caçada Elite&8] &r` | Prefixos |
| `fusoHorario` | `America/Sao_Paulo` | Fuso dos dias e da virada da semana |
| `banco` | vazio | Conexão MariaDB do espelho (formato do ImperiumCore) |
| `usarBancoDaPonte` | `true` | Banco vazio = usa o do ImperiumPonte |
| `permissaoFora` | `imperiumaventura.fora` | Nó que tira dos rankings |
| `mostrar` | `10` | Linhas nos rankings |
| `permitirTestes` | `false` | Libera `/aventuraadm testar` |

**masmorra**

| Chave | Padrão | O que faz |
|---|---|---|
| `masmorra.ligada` | `true` | Liga a masmorra |
| `masmorra.modelos[]` | `Tritale_Arena_Heros_Shade`, reserva `Gyms/Gym_Arena` | Mapas (instâncias) com `instancia`, `nome`, `x`, `y`, `z`, `raioNascer`, `raioArena`; o 1º que existir é usado |
| `masmorra.maximoCorridas` | `4` | Corridas simultâneas |
| `masmorra.maximoJogadores` | `4` | Jogadores por corrida |
| `masmorra.segundosEspera` / `segundosIntervalo` | `25` / `8` | Espera antes do 1º andar / entre andares |
| `masmorra.segundosAndar` | `240` | Tempo máximo de um andar |
| `masmorra.minutosMaximo` | `60` | Duração máxima da corrida |
| `masmorra.andarMaximo` | `50` | Último andar (vitória total) |
| `masmorra.segundosEntreCorridas` | `60` | Espera entre corridas do mesmo jogador |
| `masmorra.base` / `porAndar` / `porJogadorExtra` / `maximoPorAndar` | `3` / `0.45` / `2` / `14` | Quantidade de criaturas por andar |
| `masmorra.maximoVivas` / `maximoVivasServidor` | `16` / `48` | Criaturas vivas por corrida / no servidor |
| `masmorra.vidaPorAndar` / `vidaPorJogador` / `danoPorAndar` | `0.12` / `0.45` / `0.05` | Escala de força |
| `masmorra.vidaMaxima` / `danoMaximo` | `8` / `3.5` | Tetos dos multiplicadores |
| `masmorra.guardiaoACada` / `guardiaoVida` / `guardiaoDano` | `5` / `4` / `1.4` | Guardião |
| `masmorra.curarEntreAndares` | `true` | Cura ao vencer um andar |
| `masmorra.desligarNascimentosNaturais` | `true` | Só criaturas da masmorra na instância |
| `masmorra.removerQuandoVazia` | `true` | Remove a instância vazia |
| `masmorra.faixas[]` | 5 faixas (andares 1/6/11/16/21) | `deAndar`, `criaturas[]` e `guardioes[]` (`papel`, `peso`, `nome`) |
| `masmorra.reaisBase` / `reaisPorAndar` | `100` / `25` | Prêmio por andar vencido |
| `masmorra.tetoPorCorrida` / `tetoDiario` | `8000` / `12000` | Tetos de dinheiro |
| `masmorra.marcos` | 10→comum, 20→rara, 30→épica, 40→lendária | Chave por marco (1× por dia) |
| `masmorra.reliquiaAndarMinimo` / `reliquiaChance` | `30` / `0.15` | Relíquia rara (máx. 1 por semana) |
| `masmorra.reliquiaComandos` / `reliquiaNome` | `give {nick} Tritale_Ancient_Heros_Sword --quantity=1` / `Espada Ancestral do Herói` | Entrega da relíquia |
| `masmorra.xpPorAndar` | `20` | XP do RPGLeveling por andar |
| `masmorra.missaoAndarMinimo` | `5` | Andares mínimos para a missão |
| `masmorra.semanal[]` | 25.000 + lendária / 15.000 + épica / 8.000 + rara | Prêmios do top 3 |
| `masmorra.semanalAndarMinimo` | `5` | Andar mínimo para o prêmio semanal |
| `masmorra.tituloGrupo` / `tituloNome` / `tituloDias` | `titulo_senhor_masmorra` / `Senhor da Masmorra` / `7` | Título do 1º lugar |

**caca** (Caçada Elite)

| Chave | Padrão | O que faz |
|---|---|---|
| `caca.ligada` | `true` | Liga a Caçada |
| `caca.mundos` | `default` | Mundos onde vale |
| `caca.spawnX` / `spawnZ` | `757` / `478` | Centro para medir a distância |
| `caca.distanciaPasso` / `bonusPorPasso` / `bonusMaximo` | `750` / `0.12` / `0.72` | Bônus de força e saque pela distância |
| `caca.estrelas[]` | ★: 120 + 3/nível, XP 15, 1 ponto · ★★: 450 + 8/nível, XP 60, 5 pontos, relíquia 1% | `reaisBase`, `reaisPorNivel`, `chaves`, `reliquiaChance`, `xp`, `pontos` |
| `caca.reliquiaComandos` / `reliquiaNome` | `give {nick} Tritale_Heros_Bow --quantity=1` / `Arco do Herói` | Relíquia |
| `caca.tetoDiarioDinheiro` / `tetoDiarioChaves` / `tetoReliquiasSemana` | `8000` / `3` / `1` | Tetos por jogador |
| `caca.anunciarDuasEstrelas` / `segundosEntreAnuncios` | `true` / `300` | Anúncio de elite ★★ |
| `caca.corUmaEstrela` / `corDuasEstrelas` | `Ember` / `LegendaryGold` | Cor do nome das elites |
| `caca.avisoPrimeiroGolpe` | `true` | Aviso de nível e bônus no 1º golpe |
| `caca.semanal[]` | 20.000 + lendária / 12.000 + épica / 6.000 + rara | Prêmios do top 3 |
| `caca.semanalPontosMinimo` | `10` | Pontos mínimos |
| `caca.tituloGrupo` / `tituloNome` / `tituloDias` | `titulo_cacador_elite` / `Caçador de Elites` / `7` | Título do 1º lugar |

**premios** e **integracoes**

| Chave | Padrão | O que faz |
|---|---|---|
| `premios.comandoDinheiro` | `money add {nick} {valor}` | Comando de console para dar dinheiro |
| `premios.comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Comando para dar chave |
| `premios.comandoTitulo` / `comandoTituloTemporario` | `lp user {nick} parent add {grupo}` / `lp user {nick} parent addtemp {grupo} {dias}d` | Comandos de título |
| `premios.nomesChaves` | comum, rara, epica, lendaria | Nomes mostrados |
| `premios.segundosAposEntrar` / `segundosPorComando` | `10` / `10` | Entrega a quem estava offline |
| `premios.tetoSemanalTotal` | `120000` | Teto dos prêmios semanais somados |
| `integracoes.missoes` | `true` | Progresso no ImperiumMissoes |
| `integracoes.valorMissaoMasmorra` / `prefixoMissaoElite` | `masmorra_reino` / `Elite:` | Valores das missões |
| `integracoes.rpgLeveling` | `true` | Lê elites e dá XP pelo RPGLeveling |
| `integracoes.discord` / `canalDiscord` | `true` / `conquistas` | Anúncios via ImperiumDiscord |
| `integracoes.site` / `segundosSite` / `eventos` | `true` / `15` / `true` | Espelho no site e eventos |

Dados: `dados.json` na pasta do plugin. Textos: `Server/Languages/<idioma>/imperiumaventura.lang` (pt-BR e en-US).

## Dependências

- **Obrigatórias:** `ImperiumHub:ImperiumCore`.
- **Opcionais:**
  - `Zuxaw:RPGLeveling` — base da Caçada Elite (elites, níveis, XP) e XP da masmorra.
  - `GilloDaby:Better LootBox` — chaves de prêmio (`lootbox givekey`).
  - `fof1092:EssentialsPlus` — fornece o comando `money add` usado para pagar prêmios em dinheiro (o ImperiumEssentials também fornece).
  - `LuckPerms:LuckPerms` — títulos temporários.
  - `ImperiumHub:ImperiumMissoes` — progresso de missões.
  - `ImperiumHub:ImperiumDiscord` — anúncios no Discord.
  - `ImperiumHub:ImperiumPonte` — banco do espelho no site.
- **Mapa da masmorra:** instância `Tritale_Arena_Heros_Shade` (pacote de conteúdo de terceiros) ou a reserva `Gyms/Gym_Arena`.
- **Banco de dados:** JSON em arquivo (`dados.json`) + espelho opcional em MariaDB (tabelas `masmorra_*`, `elite_*`, `aventura_*`).
- **Outros plugins Imperium:** ImperiumCore (obrigatório); ImperiumPonte, ImperiumMissoes, ImperiumDiscord (opcionais). O comando de dinheiro padrão (`money add`) existe no EssentialsPlus e no ImperiumEssentials.

## Sem banco / com banco (`banco.ligado`)
- **Sem banco — `"banco": { "ligado": false }` (padrão de fábrica):** tudo funciona só com os arquivos da pasta do plugin: dados, telas, rankings, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar.
- **Com banco — `"ligado": true`:** o estado ao vivo e os rankings semanais da Masmorra e da Caçada Elite vai também para um banco MariaDB/MySQL (para um site ou painel). Use a conexão do próprio `banco` ou deixe-a vazia com `usarBancoDaPonte = true` para usar a do ImperiumPonte (se lá estiver `ligado: false`, não usa). O arquivo continua sendo a fonte da verdade; banco fora do ar = o jogo segue e a pendência é reenviada.
- **Atualizando de uma versão anterior:** sem a chave no `config.json`, o plugin decide uma vez na partida — liga se já havia conexão (aqui ou na Ponte), senão desliga — e grava o valor no arquivo. Nada muda para quem já usava banco.
- A chave fica só no arquivo (a tela Configurações do painel esconde a conexão inteira, que tem senha).

## Compatibilidade

Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), testado na 0.8.3. Compilado para Java 25 (`--release 25`).

## Compatibilidade e recomendações
Cada plugin funciona sozinho e também junto com os outros.

**Exigências:** Hytale 0.8.x (testado na 0.8.3) · **ImperiumCore** (obrigatória) · um mapa de arena instalado para a masmorra.

**Integra com (opcional):**
- **ImperiumEssentials 1.3.0+** (opcional) — as telas aparecem no **menu do Reino** (`/painel`) com selo de aviso e o painel da equipe na categoria Equipe; as telas ganham o botão "Voltar ao menu". Sem ele, tudo funciona igual pelos comandos.
- RPGLeveling — elites com estrelas, nível e XP extra.
- ImperiumMissoes — conta andares e abates nas missões.
- ImperiumDiscord — anúncios.
- ImperiumPonte — ranking no site.
- Better LootBox — chaves como prêmio.

**Recomendados:** ImperiumTumulo (ninguém perde itens fora da masmorra) · PartyPro ou ZiggfreedCommon (grupo).

## Instalação

1. Pare o servidor.
2. Copie `ImperiumCore` e `ImperiumAventura-1.1.0.jar` para `mods/`.
3. Instale o RPGLeveling e um mapa de arena (ou ajuste `masmorra.modelos`); instale Better LootBox e LuckPerms se for usar chaves e títulos.
4. Suba o servidor e confira com `/aventuraadm conferir`.
5. Ajuste spawn, criaturas, prêmios e comandos de prêmio no `config.json` e use `/aventuraadm recarregar`.

## Como traduzir
- Os textos ficam em `Server/Languages/pt-BR/<plugin>.lang` (padrão) e `en-US/<plugin>.lang` (inglês completo), no formato `chave = texto`, com códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores.
- Na primeira partida o plugin copia os dois arquivos para `mods/ImperiumHub_<plugin>/idiomas/`; edite a cópia e use o comando `recarregar` do painel da equipe. Chave que faltar na cópia vem do arquivo original.
- O idioma do servidor é o `idioma` do `config.json`; nas telas, o texto segue o idioma do jogo de quem vê (pt* → pt-BR, en* → en-US).
- Outros idiomas (es-ES, fr-FR…) em arquivo extra da comunidade, sem recompilar: chegam com a próxima versão do ImperiumCore (central para todos os nossos plugins). Mande sua tradução para nós!

## Auditoria e logs
Exige o **ImperiumCore 1.3.x** (auditoria central, operação única, log técnico).
- **Tudo vai para a auditoria central** (`/auditoria`, diário só de acréscimo com corrente de hashes): abrir corrida, convite,
  começar, sair, **teleporte de entrada e de saída da masmorra com origem e destino** (`teleporte.masmorra.entrar` /
  `teleporte.masmorra.sair`), andar vencido, guardião derrotado, fim da corrida (resultado, andar, R$), abate de elite (nível,
  estrelas, distância, bônus, relíquia), XP extra do RPGLeveling, fechamento da semana e cada prêmio semanal, cada parte de
  prêmio entregue (dinheiro, chave, comando) e as ações da equipe (abrir o painel, recarregar, conferir, pagar, cancelar,
  testes). Recusas aparecem como "recusado" com o motivo.
- **Nada é pago em dobro**: cada prêmio tem um id fixo (corrida + jogador, abate + jogador, semana + jogador) e cada parte é uma
  operação única do Core. O dinheiro sai por `money add <nick> <valor> op=<ref>` — a economia nunca credita o mesmo `op=` duas
  vezes. Clique duplo, dois admins, reinício no meio: no máximo uma entrega.
- **Nenhum prêmio se perde**: o prêmio entra primeiro na fila do `dados.json` (gravação atômica) e só depois é pago; quem está
  offline recebe ao entrar. Entrega duvidosa (economia sem resposta, erro no meio) **fica pendente para a equipe** em
  `/auditoria › Operações` — nunca é repetida nem desfeita sozinha.
- **Queda do servidor no meio**: na volta, a operação só é dada como concluída se o id dela estiver gravado no `dados.json`;
  sem essa prova fica pendente para a equipe.
- **Modo seguro**: se o diário da auditoria parar, nenhum prêmio é pago (fica guardado) e "pagar" e os testes que geram prêmio
  são recusados, com aviso no idioma do jogador. Consultas, rankings e telas seguem.
- **Log técnico** em `mods/ImperiumHub_ImperiumCore/logs/Aventura/` com o id da operação como correlação; nenhum erro engolido.
- **O que não é registrado (limite honesto)**: o saldo antes/depois do dinheiro (o crédito é pelo console da economia, que
  registra o saldo do lado dela); a posição final exata da volta da instância (o Hytale não devolve — registramos o ponto
  guardado na entrada); o nome do mundo da instância na entrada (ela ainda está carregando — registramos o modelo e o ponto da
  arena); o XP extra não é operação única (não é item nem dinheiro), só evento.

### Garantias novas da 1.2.1 (revisão de segurança, 23/12/2026)
- **Economia conferida:** o plugin confere pela API quem é o dono do `/money`. Só com o ImperiumEssentials 1.4.2+ um crédito por console roda (com `op=` derivado da operação; um `op=` escrito no config é ignorado). Sem ele, o `/money` não roda e nunca é repetido.
- **Resposta incerta não é recusa:** quando a economia não responde com clareza, a operação fica pendente para a equipe em /auditoria › Operações — nada é devolvido nem repetido sozinho.
- **Pedidos da equipe:** clique duplo ou dois admins com o mesmo pedido entregam uma vez só (id do pedido, sem relógio, com janela anti-clique-duplo).
- **Quem fez:** o botão de tela é registrado como o admin que o apertou; o console só aparece quando foi o console.
- **Nome atual:** comandos de prêmio com `{nick}` usam o nome atual do jogador (quem trocou de nick não é pago na pessoa errada).
- **Limite honesto:** itens entregues no inventário são salvos na hora; baús, blocos e itens no chão dependem do salvamento do mundo (10 s).
- **Neste plugin:** Prêmios pagos com o nome atual do jogador online.

## Histórico de versões
- **1.2.4** (23/12/2026) — banco OPCIONAL de verdade, centralizado no ImperiumCore 1.4.3 (exige Core 1.4.3+): chave `banco.ligado` (padrão de fábrica `false`; config antigo migra sozinho mantendo o que já usava) e nada do servidor de origem nos textos/padrões. Textos em inglês completos (faltavam 91).
- **1.2.1** (23/12/2026) — revisão de segurança: Prêmios pagos com o nome atual do jogador online. Economia conferida pela API (ImperiumEssentials 1.4.2+), respostas incertas pendentes para a equipe, pedidos da equipe sem relógio, ator real do botão de tela, nome atual nos comandos.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore 1.3 (todos os efeitos, teleportes da masmorra com origem e destino, ações da equipe), operação única em cada parte de prêmio (corrida, abate, semana), dinheiro com `op=` (nunca credita duas vezes), fila de prêmios persistente, retomada só com prova no `dados.json`, modo seguro, idioma de cada jogador também no chat e nos anúncios, log técnico.
- **1.1.0** (22–23/12/2026) — telas para os comandos de jogador e painel da equipe (abas, paginação, confirmação nas ações perigosas); integração opcional com o menu do Reino do ImperiumEssentials 1.3.0+; sugestões de argumentos (nicks, nomes, números); textos em pt-BR e en-US com o idioma de cada jogador nas telas; nenhuma falha engolida em silêncio.
- **1.0.2** (22/12/2026) — espelho opcional no banco (ImperiumCore 1.2.0+) e revisão de segurança.
- **1.0.0** — primeira versão.

## Perguntas frequentes

**Perco meus itens se morrer na masmorra?** Não. O golpe que mataria você é cancelado, você é curado e sai levando o que já ganhou.

**O servidor caiu durante a corrida. E agora?** Os andares vencidos são pagos (guardados para o próximo login) e a instância que sobrou é apagada no boot seguinte.

**Por que não ganho mais dinheiro com elites hoje?** Há teto diário de dinheiro e de chaves por jogador, e de relíquias por semana.

**As elites são criadas por este plugin?** Não. A chance de elite é a do RPGLeveling; este plugin só deixa elas mais fortes pela distância e dá o saque.

**Quem não aparece no ranking?** Quem tiver o nó de `permissaoFora` (padrão `imperiumaventura.fora`).

## Licença

A definir (Todos os direitos reservados até a definição).
