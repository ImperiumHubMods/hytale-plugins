<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumInvasao — chefe cooperativo em hora marcada, com hordas, placar justo e prêmios

> Versão 1.2.2 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
A Invasão do Reino é um evento de chefe cooperativo que acontece sozinho em horários marcados (padrão: sexta e sábado às 21h). O servidor avisa com antecedência no chat e com título na tela, abre um portal no spawn e os jogadores vão para a arena com `/invasao ir`.

Primeiro vêm as **hordas** (3 ondas que crescem com o número de jogadores, com elites na última). Depois nasce o **chefe**, que tem uma vida própria em **3 barras** (Couraça, Fúria, Coração) com armadura, escudo quando uma barra cai, regeneração se ninguém luta e habilidades que ficam mais fortes a cada fase. Se o tempo acabar, o chefe **foge** e o prêmio cai pela metade.

O **placar de contribuição** soma dano no chefe, dano em hordas, abates, elite, golpe final e presença ativa na arena. Dano feito voando, em criativo, AFK, longe ou em cima de pilar **não conta**, e o jogador é avisado quando o golpe não vale.

Os **prêmios** têm teto por jogador e por invasão: dinheiro, chaves de caixa, prêmio de participação, top 3, relíquia e título temporário para o MVP da vitória e título permanente de veterano. Quem estiver offline recebe ao entrar, sem pagamento em dobro.

## Recursos
- Calendário por dia da semana e hora, com fuso; não repete depois de reiniciar; adia se houver pouca gente online.
- Avisos em 30/10/5/1 min com título na tela e contagem regressiva.
- Portal de partícula no spawn e na arena; arena carregada e presa na memória antes de nascer criatura.
- Hordas com teto de criaturas vivas (nunca passa de `maximoVivas`).
- Rodízio de chefes, vida escalada por jogador, teto por golpe, armadura por barra, escudo, regeneração e coleira.
- Habilidades: Rugido (lentidão), Golpe Sísmico (dano em área), Reforços e Fúria.
- Anti-abuso no dano: AFK, voo, criativo, distância, altura acima do chefe e dano que não é de jogador.
- **Nada pago em dobro:** cada prêmio é uma operação única do ImperiumCore, com retomada segura depois de queda.
- Heróis e histórico das últimas invasões.
- Integrações opcionais: missões, Discord e cópia num banco MariaDB/MySQL.

## Telas
Todas as telas seguem o molde padrão das telas Imperium: caminho no topo, **Voltar**, **Início**, abas, ação perigosa com **Confirmar/Cancelar** e, com o ImperiumEssentials, **Voltar ao menu**. A tela chama o mesmo serviço do comando — nunca libera mais do que o comando.

- `/invasao` — **Invasão do Reino**: aba Agora (próxima invasão e calendário, ou a fase da que está acontecendo com o botão **Ir para a arena**), Placar (sua linha destacada), Heróis, Histórico e Regras.
- `/invasaoadm` — **painel da equipe**: situação, **Iniciar agora**, **Parar** e **Pular fase** (com confirmação), recarregar, aba **Prêmios guardados** (Pagar com confirmação) e botão **Diagnóstico da arena**.
- Ficam no chat: `arena`, `pagar <nick>` e `testar …` (laboratório). Listas longas em páginas; sugestão de nicks nos argumentos.
- **Com o ImperiumEssentials:** Menu do Reino (`/painel`) › **Aventura e eventos › Invasão** (com selo de aviso) e **Equipe › Invasão (equipe)**.

## Comandos
### Jogadores (livres)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /invasao | `/invasao` | Abre a tela da invasão (agora/próxima, placar, heróis, botão Ir) | nenhuma | Tela |
| /invasao info | `/invasao info` | Situação no chat | nenhuma | Chat |
| /invasao proxima | `/invasao proxima` | Quando é a próxima invasão | nenhuma | Chat |
| /invasao placar | `/invasao placar` | Placar da invasão | nenhuma | Chat |
| /invasao regras | `/invasao regras` | Regras do placar e dos prêmios | nenhuma | Chat |
| /invasao herois | `/invasao herois` | Heróis (quem mais venceu) | nenhuma | Chat |
| /invasao historico | `/invasao historico` | Últimas invasões | nenhuma | Chat |
| /invasao ir | `/invasao ir` | Teleporta para a arena enquanto o portal está aberto | nenhuma | Chat |

### Administração (`imperiuminvasao.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| invasaoadm | `/invasaoadm` | Abre o painel da equipe | imperiuminvasao.admin | Tela |
| status | `/invasaoadm status` | Resumo (calendário, arena, papéis de NPC válidos) | imperiuminvasao.admin | Chat |
| recarregar | `/invasaoadm recarregar` | Relê config e idiomas | imperiuminvasao.admin | Chat |
| iniciar | `/invasaoadm iniciar` | Começa uma invasão agora | imperiuminvasao.admin | Chat |
| parar | `/invasaoadm parar` | Encerra a invasão em andamento | imperiuminvasao.admin | Chat |
| pular | `/invasaoadm pular` | Pula para a próxima etapa | imperiuminvasao.admin | Chat |
| arena | `/invasaoadm arena` | Define a arena onde você está | imperiuminvasao.admin | Chat |
| diagnostico | `/invasaoadm diagnostico` | Testa se as criaturas conseguem nascer na arena | imperiuminvasao.admin | Chat |
| pagar | `/invasaoadm pagar <nick>` | Entrega os prêmios guardados do jogador | imperiuminvasao.admin | Chat |
| testar | `/invasaoadm testar <golpe\|abate\|elite\|entrar\|fuga> …` | Simula golpe, abate, elite, presença ou fuga (só com `permitirTestes`) | imperiuminvasao.admin | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiuminvasao.admin` | Administradores | `/invasaoadm` e todos os subcomandos |
| `imperiuminvasao.fora` | Equipe, conta de câmera | Fica fora do placar e dos prêmios (nó configurável em `permissaoFora`) |

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumInvasao/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&4Invasão&8] &r` | Prefixo das mensagens |
| `fusoHorario` | `America/Sao_Paulo` | Fuso do calendário — **ponha o fuso do seu servidor** |
| `banco` | vazio | Conexão MariaDB/MySQL opcional — veja "Banco de dados" |
| `usarBancoDaPonte` | `true` | Com `banco` vazio, usa a conexão do config da ImperiumPonte, se ela existir |
| `permissaoFora` | `imperiuminvasao.fora` | Quem fica fora do placar |
| `mostrar` | `10` | Linhas do placar (3–50) |
| `permitirTestes` | `false` | Libera `/invasaoadm testar` (só laboratório) |
| `calendario.ligado` | `true` | Liga o calendário |
| `calendario.horarios` | `FRIDAY 21:00`, `SATURDAY 21:00` | Lista de `dia` (em inglês) e `hora` |
| `calendario.avisosMinutos` | `[30, 10, 5, 1]` | Minutos dos avisos |
| `calendario.minimoOnline` | `1` | Mínimo online; menos que isso adia |
| `arena.mundo` | `default` | Mundo da arena |
| `arena.x` / `arena.y` / `arena.z` | `797` / `108` / `478` | Centro da arena — **ajuste ao seu mapa** (ou use `/invasaoadm arena`) |
| `arena.definida` | `false` | Marca se a arena foi definida em jogo |
| `arena.raio` / `arena.altura` | `40` / `18` | Tamanho da arena |
| `arena.portalNoSpawn` | `true` | Abre um portal no spawn |
| `arena.spawnX` / `arena.spawnY` / `arena.spawnZ` | `757` / `108` / `478` | Posição do portal no spawn — **ajuste ao seu mapa** |
| `arena.segundosAbertura` | `90` | Tempo do portal aberto |
| `arena.irLiberado` | `true` | Libera `/invasao ir` |
| `arena.chunksCarregados` | `2` | Raio de trechos do mapa mantidos carregados |
| `arena.particulaPortal` | `Dungeon_Goblin_Void_Cinematic_Portal` | Partícula do portal |
| `hordas.ondas` / `base` / `porJogador` / `extraPorOnda` / `maximoPorOnda` | `3` / `4` / `2` / `2` / `18` | Tamanho das ondas |
| `hordas.maximoVivas` | `30` | Teto de criaturas vivas |
| `hordas.segundosOnda` / `segundosEntreOndas` | `120` / `12` | Tempo das ondas |
| `hordas.raioNascer` | `14` | Raio onde as criaturas nascem |
| `hordas.criaturas` | 5 papéis de NPC (`papel`, `peso`) | Criaturas das hordas — de mods de terceiros (veja Compatibilidade) |
| `hordas.elites` | 2 papéis de NPC | Elites da última onda |
| `chefe.rodizio` | 4 chefes (`papel`, `nome`, `peso`) | Chefes em rodízio |
| `chefe.vidaBase` / `porJogador` / `tetoGolpe` | `8000` / `0.60` / `150` | Vida e teto por golpe |
| `chefe.armadura` / `chefe.barras` | `[0.35, 0.25, 0.15]` / `Couraça, Fúria, Coração` | Armadura e nome de cada barra |
| `chefe.segundosEscudo` / `segundosSemGolpeRegen` / `regenPorSegundo` | `5` / `10` / `0.004` | Escudo e regeneração |
| `chefe.minutosLimite` | `20` | Tempo de luta antes da fuga |
| `chefe.multiplicadorDano` | `[1.0, 1.2, 1.5]` | Dano por fase |
| `chefe.rugidoSegundos` / `rugidoRaio` / `rugidoEfeito` | `30` / `18` / `Ability_Frost_Slow` | Rugido |
| `chefe.golpeSismicoSegundos` / `golpeSismicoRaio` / `golpeSismicoDano` | `22` / `7` / `18` | Golpe Sísmico |
| `chefe.reforcosSegundos` / `reforcosQuantidade` | `40` / `3` | Reforços |
| `chefe.efeitoFuria` | `Ability_Enrage_Buff` | Efeito da Fúria |
| `chefe.coleira` | `30` | Distância máxima do centro |
| `antiAbuso.segundosAfk` / `segundosAmostra` | `60` / `5` | Detecção de AFK |
| `antiAbuso.distanciaMaxima` / `alturaAcimaMaxima` | `40` / `6` | Distância e altura máximas |
| `antiAbuso.bloquearVoo` / `bloquearCriativo` / `soDanoDeJogador` | `true` / `true` / `true` | O que não conta no dano |
| `pontos.porDanoChefe` / `porDanoHorda` / `porAbateHorda` / `porAbateElite` / `golpeFinal` | `1.0` / `0.5` / `25` / `120` / `300` | Pontuação |
| `premios.minimoPontos` / `minimoSegundosAtivo` / `minimoPontosCombate` | `100` / `120` / `40` | Mínimo para ganhar prêmio |
| `premios.participacao` | 3000 + 1 chave comum | Prêmio de participação (`dinheiro`, `chaves`, `comandos`) |
| `premios.reaisPorPonto` | `2.0` | Dinheiro por ponto |
| `premios.top` | 20000+lendária / 12000+épica / 8000+rara | Prêmios do top 3 |
| `premios.fatorFuga` | `0.5` | Multiplicador do prêmio em caso de fuga |
| `premios.tetoDinheiroPorJogador` / `tetoChavesPorJogador` / `tetoDinheiroPorInvasao` | `40000` / `4` / `250000` | Tetos |
| `premios.reliquiaComandos` / `reliquiaNome` | `give {nick} Endgame_Void_Dragon_Heart --quantity=1` / `Coração do Dragão do Vazio` | Relíquia do MVP (item do Endgame&QoL) |
| `premios.tituloMvpGrupo` / `tituloMvpNome` / `tituloMvpDias` | `titulo_defensor_reino` / `Defensor do Reino` / `7` | Título temporário do MVP (grupo do LuckPerms) |
| `premios.tituloVeteranoGrupo` / `tituloVeteranoNome` / `tituloVeteranoVitorias` | `titulo_veterano_invasoes` / `Veterano das Invasões` / `10` | Título permanente |
| `premios.comandoTituloTemporario` / `comandoTitulo` | `lp user {nick} parent addtemp {grupo} {dias}d` / `lp user {nick} parent add {grupo}` | Comandos dos títulos |
| `premios.comandoDinheiro` / `comandoChave` | `money add {nick} {valor}` / `lootbox givekey {nick} {caixa} {qtd}` | Comandos de dinheiro e chaves |
| `premios.nomesChaves` | raridade → nome da caixa | Nomes das caixas |
| `premios.segundosAposEntrar` / `segundosPorComando` | `10` / `10` | Entrega para quem estava offline |
| `integracoes.missoes` / `idMissao` | `true` / `invasao_reino` | Progresso de missão na vitória (ImperiumMissoes) |
| `integracoes.discord` / `canalDiscord` | `true` / `conquistas` | Avisos no Discord (ImperiumDiscord) |
| `integracoes.site` / `segundosSite` / `eventos` | `true` / `10` / `true` | Cópia e eventos no banco (só agem com conexão) |

**Antes de abrir o servidor, troque estes padrões (vieram do servidor do autor):**
- `arena.x/y/z` e `arena.spawnX/Y/Z` — coordenadas do mapa do autor. Use `/invasaoadm arena` num lugar plano e aberto e ajuste o portal do spawn.
- `hordas.criaturas`, `hordas.elites` e `chefe.rodizio` — papéis de NPC de mods de terceiros. Papel que não existe no servidor é ignorado; se nenhum chefe existir, a invasão não começa e o `/invasaoadm status` avisa.
- Valores de prêmio e caixas `comum/rara/epica/lendaria` — ajuste à sua economia.
- Textos: a mensagem do Discord (`discord.aviso`) cita o nome do servidor do autor, e os textos de calendário dizem "horário de Brasília". Edite em `mods/ImperiumHub_ImperiumInvasao/idiomas/pt-BR.lang` e use `/invasaoadm recarregar`.

Dados: `mods/ImperiumHub_ImperiumInvasao/dados.json` (heróis, histórico, prêmios guardados, calendário). Recarregar: `/invasaoadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`), com conferência pela própria classe de config, cópia `.bak`, recarga automática e registro na auditoria. Listas de objetos (criaturas, chefes, horários, prêmios do top) aparecem só para leitura; a conexão do banco nunca aparece; comandos de prêmio e grupos de título só mudam com `imperiumcore.config.comandos`. As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/invasaoadm recarregar`.

## Banco de dados (opcional)
- **Sem banco (só arquivos):** tudo funciona — evento, placar, prêmios, telas, heróis, histórico e auditoria. O `dados.json` é a fonte da verdade.
- **Com banco MariaDB/MySQL:** além disso, o estado ao vivo e o histórico das invasões (tabelas `invasao_estado`, `invasao_evento`, `invasao_participante`) e os eventos para o feed vão para o banco, para um site ou painel mostrar. Banco fora do ar → o jogo segue e a pendência é reenviada.
- **Padrão de fábrica desta versão:** `banco` vazio, `usarBancoDaPonte: true`, `integracoes.site: true`. Num servidor sem a ImperiumPonte, **não há banco** (só arquivos). **Se a ImperiumPonte estiver instalada com conexão preenchida, a Invasão passa a usá-la sozinha.** Para nunca usar banco: `integracoes.site: false` (ou `usarBancoDaPonte: false` com `banco` vazio).
- As tabelas precisam ser criadas antes com o script `invasao.sql` do autor; sem elas o plugin avisa uma vez e só não grava a cópia.

## Sem banco / com banco (`banco.ligado`)
> (Vale a partir da próxima versão, a primeira do Histórico de versões.)
- **Sem banco — `"banco": { "ligado": false }` (padrão de fábrica):** tudo funciona só com os arquivos da pasta do plugin: dados, telas, rankings, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar.
- **Com banco — `"ligado": true`:** o estado ao vivo e o histórico das invasões vai também para um banco MariaDB/MySQL (para um site ou painel). Use a conexão do próprio `banco` ou deixe-a vazia com `usarBancoDaPonte = true` para usar a do ImperiumPonte (se lá estiver `ligado: false`, não usa). O arquivo continua sendo a fonte da verdade; banco fora do ar = o jogo segue e a pendência é reenviada.
- **Atualizando de uma versão anterior:** sem a chave no `config.json`, o plugin decide uma vez na partida — liga se já havia conexão (aqui ou na Ponte), senão desliga — e grava o valor no arquivo. Nada muda para quem já usava banco.
- A chave fica só no arquivo (a tela Configurações do painel esconde a conexão inteira, que tem senha).

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para a tela de Configurações).
- **Mods que fornecem as criaturas e os chefes.** Os padrões usam papéis do **Endgame&QoL** (`Endgame_*`) e de outros mods de criaturas (`BME_Elite_Skeleton`, `ArcanePower_Skeleton_Fire_Wraith`, `Cult_Knight`, `Azaroth`, `Construct_Ancient_Dark_Titan`). Sem eles, troque por papéis de NPC que o seu servidor tem (inclusive os do jogo base).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — paga os prêmios em dinheiro com prova de operação (`money add … op=`); com ele, a Invasão aparece no Menu do Reino (Aventura e eventos, com selo de aviso; painel em Equipe) e as telas ganham **Voltar ao menu**. Sem ele, o `/money` não roda e o dinheiro fica com a equipe — nunca pago em dobro.
- **LuckPerms** — títulos de MVP e veterano pelos comandos `lp`.
- **Better LootBox** — chaves como prêmio.
- **ImperiumMissoes** — conta a participação nas missões.
- **ImperiumDiscord** — avisos da invasão no Discord.
- **ImperiumPonte** — reaproveita a conexão de banco (heróis e histórico num site).
- **EssentialsPlus** — convive (dependência só de ordem de carga).

**Recomendados**
- Um plugin de proteção de área para a arena (sem bloquear criaturas nem dano) e o ImperiumClas (pontos de invasão no prestígio do clã).

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.3.3+) e `ImperiumInvasao-1.2.2.jar` em `mods/` (e os mods que fornecem as criaturas).
3. Suba o servidor.
4. Em jogo, num lugar plano e aberto, use `/invasaoadm arena`; proteja a área sem bloquear criaturas nem dano.
5. Rode `/invasaoadm diagnostico` (tem que dizer que a criatura nasceu) e ajuste horários, criaturas, chefes e comandos de prêmio no `config.json`.
6. Dê `imperiuminvasao.admin` à administração e rode `/invasaoadm recarregar`.
7. **Faça um ensaio com jogadores** (`/invasaoadm iniciar`) antes de anunciar: os testes automáticos do autor rodaram pelo console, e o servidor só cria as criaturas com jogadores por perto.

## Como traduzir
Os textos ficam em `.lang` (`chave = texto`, com códigos `&` e marcadores `{{nome}}` — mantenha os marcadores), copiados para `mods/ImperiumHub_ImperiumInvasao/idiomas/` na primeira partida. `pt-BR` é o padrão. **O `en-US` desta versão é parcial** (96 de 185 textos; o que falta aparece em português, como o painel da equipe e parte dos avisos) — traduza as chaves que faltam no `en-US.lang` e use `/invasaoadm recarregar`. Nas telas e anúncios, o texto segue o idioma do jogo de quem vê (pt → pt-BR, en → en-US e idiomas da comunidade pelo esquema central do ImperiumCore). Respostas de administração pelo chat saem em português.

## Auditoria e logs
A invasão grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do Reino › Equipe):
- **Evento:** `invasao.iniciar`, `invasao.arena.carregar`, `invasao.onda`, `invasao.onda.fim`, `invasao.chefe.nascer`, `invasao.chefe.barra`, `invasao.chefe.golpe-final`, `invasao.chefe.sismo`, `invasao.chefe.reforcos`, `invasao.terminar`, `invasao.fim` (resultado, jogadores, dinheiro distribuído, MVP, desfecho de cada prêmio) e `invasao.cancelar`.
- **Teleportes com origem e destino:** `teleporte.invasao.ir` e `teleporte.invasao.chefe` (coleira).
- **Prêmios:** `premio.invasao.participacao`, `premio.invasao.ranking`, `premio.invasao.chefe` e `premio.invasao.veterano`; `missao.invasao.progresso`.
- **Equipe:** `admin.invasao.*` (painel, iniciar, parar, pular, recarregar, arena com posição antes/depois, diagnóstico, pagar, testar).

**Nada pago em dobro.** Cada prêmio é uma operação única com id determinístico (`invasao:<nº>:<uuid>:<tipo>`), gravado no `dados.json` antes de qualquer entrega. Clique duplo, dois admins ou reinício → "já registrado". Pagamento em parte, comando sem resposta ou erro → **pendente para a equipe** em `/auditoria` › Operações. Depois de uma queda, só o que está em disco decide (nunca o relógio); `dados.json` ilegível → modo bloqueado (a numeração nunca recomeça).

**Economia conferida.** Só com o ImperiumEssentials 1.4.2+ o crédito em dinheiro roda, com `op=` derivado da operação; resposta incerta fica pendente para a equipe. Chaves e títulos nunca são repetidos sozinhos.

**Modo seguro.** Se o diário da auditoria parar de gravar, nenhum prêmio é entregue (fica guardado) e `pagar`/`testar` são recusados; a invasão, as consultas e as telas continuam.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumInvasao/AAAA-MM-DD.jsonl`, com o id da operação.

**O que não é registrado:** cada golpe e cada ponto (o placar final vai no `invasao.fim`); o saldo antes/depois da carteira; a posição de cada criatura; a relíquia criada por `give` não leva a marca de origem.

## Perguntas frequentes
- **Quem fica parado na arena ganha prêmio?** Não. Além de 100 pontos e 120 s ativos, é preciso ter pelo menos 40 pontos de combate.
- **Por que meu golpe não contou?** Você estava voando, em criativo, AFK, longe do alvo ou em cima de um pilar. O jogo avisa (no máximo a cada 15 s).
- **E o abate de criatura voando?** Nesta versão o **abate** de horda conta pontos mesmo voando ou em cima de pilar; só o **dano** é filtrado. O mínimo de pontos de combate limita o abuso.
- **E se eu estiver offline na hora do pagamento?** O prêmio fica guardado e é entregue ao entrar.
- **Dá para mudar o dia e a hora?** Sim, em `calendario.horarios` (dias em inglês: `FRIDAY`, `SATURDAY`…) e `fusoHorario`.
- **A invasão não começou.** Veja `/invasaoadm status`: pouca gente online (`minimoOnline`) adia; nenhum chefe válido em `chefe.rodizio` impede o início.
- **O chefe pode ser derrubado por outro mod?** Não. Só a "vida do Reino", com as regras do evento, derruba o chefe.

## Histórico de versões
- **1.2.4** (23/12/2026) — banco OPCIONAL de verdade, centralizado no ImperiumCore 1.4.3 (exige Core 1.4.3+): chave `banco.ligado` (padrão de fábrica `false`; config antigo migra sozinho mantendo o que já usava) e nada do servidor de origem nos textos/padrões. Textos em inglês completos (faltavam 89).
- **1.2.2** (23/12/2026) — `config.json` editável pela tela de Configurações do ImperiumCore 1.4+; resposta da economia em três estados (só recusa explícita desfaz).
- **1.2.1** (23/12/2026) — revisão de segurança: `dados.json` ilegível = modo bloqueado, economia conferida, respostas incertas pendentes para a equipe, nome atual nos comandos.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore, prêmio como operação única, modo seguro, idioma de cada jogador.
- **1.1.0** (22–23/12/2026) — telas para jogador e painel da equipe, entrada no Menu do Reino, sugestões de argumentos.
- **1.0.2** (22/12/2026) — cópia opcional no banco e revisão de segurança.
- **1.0.1** (22/12/2026) — pacote de recursos (textos e telas) embutido no jar.
- **1.0.0** (22/12/2026) — primeira versão.

## Licença
Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
