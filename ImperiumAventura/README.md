![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumAventura-1.2.5)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumaventura)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumAventura — Masmorra sem fim e Caçada às Elites com ranking semanal

> Versão 1.2.5 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O ImperiumAventura traz dois modos de aventura com ranking semanal.

A **Masmorra do Reino** fica aberta 24 h: o jogador entra numa arena só da corrida (uma instância do jogo) e enfrenta **andares sem
fim**, cada um mais difícil que o anterior, com um **guardião a cada 5 andares**. Dá para chamar até 3 amigos. **Ninguém perde
itens**: o golpe que mataria o jogador é cancelado, ele é curado e sai da masmorra levando o que já ganhou. O ranking da semana premia
quem chegar mais longe (empate = menor tempo).

A **Caçada Elite** aproveita as elites ★ e ★★ que o RPGLeveling já sorteia: quanto mais longe do spawn, mais fortes elas ficam e melhor
o saque. Elas ganham nome colorido, dão dinheiro, chaves, XP extra e, raramente, uma relíquia, tudo com teto diário para não virar
torneira de dinheiro. Os Caçadores também têm ranking semanal.

## Recursos
- Corrida em instância própria (lista de mapas configurável; o primeiro que existir é usado), até 4 jogadores por corrida e 4 corridas
  ao mesmo tempo.
- Dificuldade crescente por andar e por jogador, com tetos; faixas de criaturas que mudam com os andares; guardiões nomeados.
- Morte cancelada: o jogador é curado e sai; vale o último andar vencido. Cura entre andares.
- Prêmio por andar com teto por corrida e por dia; chaves em marcos; relíquia rara semanal; XP do RPGLeveling.
- Ranking semanal (segunda 00:00) com prêmios para o top 3 e título temporário.
- Caçada Elite: bônus por distância do spawn, cor no nome das elites, aviso no primeiro golpe, saque com tetos (dinheiro e chaves por
  dia, relíquia por semana).
- Anúncio de elite ★★ e de relíquia (chat e Discord, com intervalo).
- Prêmios para quem estiver offline ficam guardados e saem no próximo login.
- **Nada pago em dobro:** cada parte de cada prêmio é uma operação única do ImperiumCore, com retomada segura depois de queda.
- Limites de desempenho: criaturas vivas por corrida e no servidor, nascimentos naturais desligados na instância.
- Integração com missões (ImperiumMissoes) e banco MariaDB/MySQL opcional para um site.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/masmorra` — **sala do grupo**: fora de corrida, convite pendente com **Aceitar**, **Entrar na masmorra** e o seu recorde; dentro,
  membros (dentro/chegando/caiu/saiu), **Convidar** escolhendo quem está online, **Começar agora** (líder, na espera) e **Sair** (com
  confirmação). Abas Ranking (sua linha em verde), Campeões, Histórico e Regras. Quem começa é o líder (ou a espera acaba sozinha).
- `/elites` — **Caçada Elite**: seus números da semana, Ranking dos Caçadores, Campeões e Regras.
- `/aventuraadm` — **painel da equipe**: Situação (status, conferir, recarregar), Corridas em andamento com **Cancelar** (confirmação;
  os andares vencidos são pagos) e **Prêmios guardados** (Pagar com confirmação).
- Ficam no chat: `/aventuraadm pagar <nick>` e `testar …`. Listas longas em páginas; sugestões de nicks nos argumentos.

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Aventura e eventos › Masmorras** e **Aventura e eventos › Caçada Elite** (com
selo de aviso); **Equipe › Masmorra (equipe)**.

As telas seguem o molde padrão das telas Imperium: caminho no topo, abas, **Voltar**, **Início**, **Voltar ao menu** (só com o
ImperiumEssentials) e **Fechar**; ação perigosa pede **Confirmar/Cancelar**. A tela chama o mesmo serviço do comando, nunca libera
mais do que ele, e usa o idioma do jogo de quem vê.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /masmorra | `/masmorra` | Abre a sala do grupo (entrar, convidar, aceitar, começar, ranking) | livre | Tela |
| info | `/masmorra info` | Situação no chat | livre | Chat |
| entrar | `/masmorra entrar` | Abre uma corrida nova (você é o líder) | livre | Chat |
| sair | `/masmorra sair` | Sai da corrida (vale o último andar vencido) | livre | Chat |
| convidar | `/masmorra convidar <nick>` | Convida um jogador (antes do 1º andar) | livre | Chat |
| aceitar | `/masmorra aceitar` | Aceita o convite | livre | Chat |
| comecar | `/masmorra comecar` | O líder começa o 1º andar sem esperar | livre | Chat |
| ranking | `/masmorra ranking` | Ranking da semana | livre | Chat |
| campeoes | `/masmorra campeoes` | Campeões das últimas semanas | livre | Chat |
| historico | `/masmorra historico` | Últimas corridas | livre | Chat |
| regras | `/masmorra regras` | Como funciona | livre | Chat |
| /elites | `/elites` | Abre a tela da Caçada Elite (seus números, ranking, campeões) | livre | Tela |
| info | `/elites info` | Seus números no chat | livre | Chat |
| ranking | `/elites ranking` | Ranking da semana dos Caçadores | livre | Chat |
| campeoes | `/elites campeoes` | Campeões das últimas semanas | livre | Chat |
| regras | `/elites regras` | Como funciona a Caçada Elite | livre | Chat |

### Administração (`imperiumaventura.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /aventuraadm | `/aventuraadm` | Abre o painel da equipe | `imperiumaventura.admin` | Tela |
| status | `/aventuraadm status` | Corridas, criaturas, semana, banco | `imperiumaventura.admin` | Chat |
| recarregar | `/aventuraadm recarregar` | Relê config e textos e confere mapas e criaturas | `imperiumaventura.admin` | Chat |
| conferir | `/aventuraadm conferir` | Confere papéis das criaturas, mapas e RPGLeveling | `imperiumaventura.admin` | Chat |
| pagar | `/aventuraadm pagar <nick>` | Entrega os prêmios guardados de um jogador | `imperiumaventura.admin` | Chat |
| cancelar | `/aventuraadm cancelar <numero>` | Cancela uma corrida (andares vencidos são pagos) | `imperiumaventura.admin` | Chat |
| testar | `/aventuraadm testar <corrida\|limpar\|cair\|sair\|elite\|elitereal\|semana> …` | Testes de corrida, elite e fechamento da semana (só com `permitirTestes`) | `imperiumaventura.admin` | Chat |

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
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixoMasmorra` / `prefixoElite` | `&8[&5Masmorra&8] &r` / `&8[&6Caçada Elite&8] &r` | Prefixos |
| `fusoHorario` | `America/Sao_Paulo` | Fuso dos dias e da virada da semana |
| `banco` | `ligado: false` | Conexão MariaDB/MySQL opcional (`ligado`, `host`, `porta`, `base`, `usuario`, `senha`) — veja "Banco de dados" |
| `usarBancoDaPonte` | `true` | Uso interno do ecossistema ImperiumHub; num servidor comum não tem efeito (use o bloco `banco`) |
| `permissaoFora` | `imperiumaventura.fora` | Nó que tira dos rankings |
| `mostrar` | `10` | Linhas nos rankings |
| `permitirTestes` | `false` | Libera `/aventuraadm testar` (só para teste; deixe `false`) |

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
| `masmorra.semanal[]` | 25000 + lendária / 15000 + épica / 8000 + rara | Prêmios do top 3 |
| `masmorra.semanalAndarMinimo` | `5` | Andar mínimo para o prêmio semanal |
| `masmorra.tituloGrupo` / `tituloNome` / `tituloDias` | `titulo_senhor_masmorra` / `Senhor da Masmorra` / `7` | Título do 1º lugar |

**caca** (Caçada Elite)

| Chave | Padrão | O que faz |
|---|---|---|
| `caca.ligada` | `true` | Liga a Caçada |
| `caca.mundos` | `default` | Mundos onde vale |
| `caca.spawnX` / `spawnZ` | `null` | Centro para medir a distância — vazio = spawn do mundo da elite |
| `caca.distanciaPasso` / `bonusPorPasso` / `bonusMaximo` | `750` / `0.12` / `0.72` | Bônus de força e saque pela distância |
| `caca.estrelas[]` | ★: 120 + 3/nível, XP 15, 1 ponto · ★★: 450 + 8/nível, XP 60, 5 pontos, relíquia 1% | `reaisBase`, `reaisPorNivel`, `chaves` (chance por caixa), `reliquiaChance`, `xp`, `pontos` |
| `caca.reliquiaComandos` / `reliquiaNome` | `give {nick} Tritale_Heros_Bow --quantity=1` / `Arco do Herói` | Relíquia |
| `caca.tetoDiarioDinheiro` / `tetoDiarioChaves` / `tetoReliquiasSemana` | `8000` / `3` / `1` | Tetos por jogador |
| `caca.anunciarDuasEstrelas` / `segundosEntreAnuncios` | `true` / `300` | Anúncio de elite ★★ |
| `caca.corUmaEstrela` / `corDuasEstrelas` | `Ember` / `LegendaryGold` | Cor do nome das elites |
| `caca.avisoPrimeiroGolpe` | `true` | Aviso de nível e bônus no 1º golpe |
| `caca.semanal[]` | 20000 + lendária / 12000 + épica / 6000 + rara | Prêmios do top 3 |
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
| `integracoes.discord` / `canalDiscord` | `true` / `conquistas` | Anúncios pelo ImperiumDiscord |
| `integracoes.site` / `segundosSite` / `eventos` | `true` / `15` / `true` | Cópia e eventos no banco (só agem com o banco ligado) |

**Antes de abrir o servidor, ajuste ao seu mundo:**
- `caca.spawnX/spawnZ` — vazios usam o spawn do mundo; grave outro centro só se a distância deve contar de outro lugar.
- `masmorra.modelos[]` — os mapas de arena que o seu servidor tem; o padrão usa a instância `Tritale_Arena_Heros_Shade`, de um pacote de
  conteúdo de terceiros.
- `masmorra.faixas[]` e as relíquias (`Tritale_*`) — papéis de NPC e itens de mods; troque pelos que o seu servidor tem. Use
  `/aventuraadm conferir` para ver o que existe.
- Valores de prêmio e caixas `comum/rara/epica/lendaria`: ajuste à sua economia.

Dados: `dados.json` na pasta do plugin. Textos: `idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. Listas de
objetos (mapas, faixas, estrelas, prêmios semanais) se editam no arquivo; a conexão do banco não aparece; comandos de prêmio só mudam com
`imperiumcore.config.comandos`.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumaventura`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/aventuraadm recarregar`: tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos em `banco.ligado`:
- **Sem banco — `"ligado": false` (padrão de fábrica):** tudo fica nos arquivos da pasta do plugin. Masmorra, Caçada, rankings,
  prêmios, telas, operação única e auditoria funcionam normalmente. Nada tenta conectar.
- **Com banco — `"ligado": true`:** preencha `host`, `porta`, `base`, `usuario` e `senha` do **seu** MariaDB/MySQL (conexão própria do
  plugin). Além de tudo acima, o estado ao vivo, os rankings da semana, o histórico de corridas, os campeões e os eventos (recorde da
  masmorra, elite lendária) vão para o banco, para um site ou painel mostrar (`integracoes.site`). O `dados.json` continua sendo a fonte
  da verdade; banco fora do ar = o jogo segue e a pendência é reenviada. As tabelas (`aventura_estado`, `masmorra_semana`,
  `elite_semana`, `masmorra_corrida`, `aventura_campeao`) não são criadas pelo plugin: o esquema vem no pacote de download. O
  `/aventuraadm status` mostra se elas existem.

**Atualizando de uma versão anterior:** sem a chave `ligado` no `config.json`, o plugin decide uma vez na partida (liga se já havia
conexão, senão desliga) e grava o valor no arquivo. Nada muda para quem já usava banco.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.
- Um mapa de arena instalado para a masmorra (veja `masmorra.modelos`).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** (1.4.2+) — paga os prêmios em dinheiro com prova de operação (`money add … op=`); as telas aparecem no **Menu do
  Reino** (Aventura e eventos, com selo de aviso; painel em Equipe) e ganham **Voltar ao menu**. Sem ele, o dinheiro fica com a equipe,
  nunca pago em dobro.
- **RPGLeveling** — base da Caçada Elite (elites com estrelas, nível e XP) e XP da masmorra. Sem ele, a Caçada fica sem elites.
- **Better LootBox** — chaves como prêmio.
- **LuckPerms** — títulos temporários e autocompletar dos nós.
- **ImperiumMissoes** — conta andares e abates nas missões.
- **ImperiumDiscord** — anúncios no Discord.
- **EssentialsPlus** — convive (só ordem de carga).

**Recomendados**
- **ImperiumTumulo** (ninguém perde itens fora da masmorra) · **PartyPro** (grupo) · **ImperiumTempo** e **ImperiumInvasao** (outros
  rankings semanais).

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| MajorDungeons | Conflito | O guardião `Cult_Knight_Miniboss` da masmorra é uma criatura do MajorDungeons, que o trata como chefe dele em qualquer mundo: aparece uma segunda barra de vida (a dele), a arena dele pode pôr pacotes de vida e, quando o guardião morre, o MajorDungeons entrega o prêmio próprio, fora do teto da Aventura. | Troque os guardiões do Culto (`Cult_*`) em `masmorra.faixas[].guardioes` por criaturas de outro mod ou do jogo base, ou aceite a barra e o prêmio extras. |
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: o prêmio em dinheiro fica com a equipe. Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `premios.comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.4.3+) e `ImperiumAventura-1.2.4.jar` em `mods/`.
3. Instale o RPGLeveling e um mapa de arena (ou ajuste `masmorra.modelos`); instale Better LootBox e LuckPerms se for usar chaves e
   títulos.
4. Suba o servidor e confira com `/aventuraadm conferir`.
5. Ajuste spawn, mapas, criaturas e prêmios pela tela de Configurações (Core 1.4+) ou no `config.json` + `/aventuraadm recarregar`.
6. Dê `imperiumaventura.admin` à administração e `imperiumaventura.fora` às contas que não devem pontuar.

Desfazer: tirar o jar. Rankings, campeões e prêmios guardados ficam no `dados.json`.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Na primeira partida o plugin copia os dois para `mods/ImperiumHub_ImperiumAventura/idiomas/`; edite a
cópia e use `/aventuraadm recarregar`. Chave que faltar vem do arquivo original. Telas, respostas e anúncios seguem o idioma do jogo de
quem recebe (pt → pt-BR, en → en-US). Outros idiomas sem recompilar (ImperiumCore 1.3.1+): `/imperiumcore idioma exportar
ImperiumAventura` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` → `/imperiumcore idioma conferir
ImperiumAventura <codigo>` → reinicie. Nomes de guardiões, relíquias e títulos ficam no `config.json`.

## Auditoria e logs
O Aventura grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu
do Reino › Equipe): abrir corrida, convite, começar, sair, **teleporte de entrada e de saída da masmorra com origem e destino**
(`teleporte.masmorra.entrar` / `teleporte.masmorra.sair`), andar vencido, guardião derrotado, fim da corrida (resultado, andar, valor),
abate de elite (nível, estrelas, distância, bônus, relíquia), XP extra, fechamento da semana e cada prêmio semanal, cada parte de prêmio
entregue (dinheiro, chave, comando) e as ações da equipe (painel, recarregar, conferir, pagar, cancelar, testes). Recusas aparecem com o
motivo.

**Nada pago em dobro:** cada prêmio tem um id fixo (corrida + jogador, abate + jogador, semana + jogador) e cada parte é uma operação
única do Core. O prêmio entra primeiro na fila do `dados.json` (gravação atômica) e só depois é pago; quem está offline recebe ao entrar.
Com o ImperiumEssentials 1.4.2+, o dinheiro sai com `op=` derivado da operação e a economia nunca credita o mesmo `op=` duas vezes.
Entrega duvidosa (economia sem resposta, erro no meio) fica **pendente para a equipe** em `/auditoria` › Operações, nunca repetida nem
desfeita sozinha. Depois de uma queda, a operação só é dada como concluída se estiver provada no `dados.json`. Comandos de prêmio com
`{nick}` usam o nome atual do jogador.

**Modo seguro:** se o diário da auditoria parar de gravar, nenhum prêmio é pago (fica guardado) e `pagar` e os testes que geram prêmio
são recusados, com aviso. Consultas, rankings e telas continuam.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/Aventura/AAAA-MM-DD.jsonl`, com o id da operação.

**Limites honestos:** o saldo antes/depois do dinheiro fica do lado da economia; o XP extra é só evento (não é item nem dinheiro); itens
entregues no inventário são salvos na hora, mas baús, blocos e itens no chão dependem do salvamento do mundo.

## Perguntas frequentes
- **Perco meus itens se morrer na masmorra?** Não. O golpe que mataria você é cancelado, você é curado e sai levando o que já ganhou.
- **O servidor caiu durante a corrida. E agora?** Os andares vencidos são pagos (guardados para o próximo login) e a instância que sobrou
  é apagada na partida seguinte.
- **Por que não ganho mais dinheiro com elites hoje?** Há teto diário de dinheiro e de chaves por jogador, e de relíquias por semana.
- **As elites são criadas por este plugin?** Não. A chance de elite é a do RPGLeveling; este plugin só deixa elas mais fortes pela
  distância e dá o saque.
- **A masmorra não abre.** Nenhum mapa de `masmorra.modelos` existe no servidor. Rode `/aventuraadm conferir` e ponha um mapa de arena
  que você tenha.
- **Quem não aparece no ranking?** Quem tiver o nó de `permissaoFora` (padrão `imperiumaventura.fora`).

## Histórico de versões
- **1.2.5** (23/12/2026) — moeda do servidor pelo ImperiumCore 1.4.4 (sem "R$" fixo, também nas regras com `{{moeda}}`); `caca.spawnX/spawnZ` vazios de fábrica (spawn do mundo); `/aventuraadm status`, `recarregar`, `conferir` e `testar` no idioma de quem lê.
- **1.2.4** (23/12/2026) — banco opcional de verdade (`banco.ligado`, padrão `false`; config antigo migra sozinho); exige ImperiumCore
  1.4.3+; textos em inglês completos.
- **1.2.2** — `config.json` editável pela tela de Configurações do ImperiumCore 1.4+.
- **1.2.1** — revisão de segurança: economia conferida (ImperiumEssentials 1.4.2+), respostas incertas pendentes para a equipe, pedidos
  da equipe entregues uma vez só, autor certo nas ações pela tela, nome atual nos comandos de prêmio.
- **1.2.0** — auditoria central do ImperiumCore, operação única em cada parte de prêmio, fila de prêmios persistente, modo seguro,
  idioma de cada jogador e log técnico.
- **1.1.0** — telas para jogador e painel da equipe, entrada no Menu do Reino, sugestões de argumentos.
- **1.0.2** — cópia opcional no banco e revisão de segurança.
- **1.0.0** — primeira versão.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.md) | Chat e avisos entre o servidor e o Discord. |
| <img src="../ImperiumHistoria/icone.png" alt="" width="32"> | [ImperiumHistoria](../ImperiumHistoria/README.md) | História com NPCs, guilda e ofícios. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.md) | Recompensa diária, missões e passe de temporada. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.md) | Blocos da sorte. |
| <img src="../ImperiumTesouros/icone.png" alt="" width="32"> | [ImperiumTesouros](../ImperiumTesouros/README.md) | Tesouros extras nos baús do mundo. |
