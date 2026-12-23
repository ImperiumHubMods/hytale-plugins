<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumTempo — ranking de tempo ativo por dia, semana e mês, com prêmios e Mural dos Campeões

> Versão 1.2.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Conta quanto tempo cada jogador joga de verdade — só o tempo **ativo**. Mexer a câmera, andar, quebrar ou colocar bloco, fabricar e falar no chat contam como atividade; ficar parado mais de 5 minutos (configurável) faz aquele intervalo inteiro não contar.

São três rankings que viram sozinhos: **hoje** (vira à meia-noite), **semana** (de sábado a sexta no padrão) e **mês**, além do total de sempre. O `/tempo` abre uma tela com abas: sua posição, seu tempo, quanto falta para fechar o período, o prêmio e a distância até o 1º lugar.

Ao fechar cada período, o pódio (top 3) é anunciado e premiado com dinheiro, chaves e comandos extras, respeitando um tempo mínimo para ganhar e tetos de prêmio. O prêmio fica guardado e é entregue quando o jogador entra, mesmo que ele estivesse offline. O **Mural dos Campeões** guarda o histórico de pódios e um contador de vitórias que nunca zera. O campeão do mês não concorre ao 1º lugar no mês seguinte (configurável).

## Recursos
- Contagem só do tempo ativo, com regra de AFK configurável.
- Períodos dia, semana (início configurável) e mês; servidor desligado na virada fecha o período no próximo início.
- Tela própria com abas e comandos de chat equivalentes.
- Pódio com mínimo de minutos, equipe fora do ranking por permissão e regra "sem repetir".
- Prêmios por posição (dinheiro, chaves, comandos) com tetos por prêmio e por período.
- Prêmio pago mesmo offline (fica guardado e sai no login).
- **Nada pago em dobro:** cada lugar do pódio é uma operação única do ImperiumCore, à prova de clique duplo e de reinício no meio.
- Mural dos Campeões e contador de vitórias.
- API pública (`br.com.imperiumhub.tempo.api.ApiTempo`) para outros plugins (ex.: hologramas do ImperiumReino).
- Cópia opcional em banco MariaDB/MySQL para mostrar num site.

## Telas
`/tempo` abre a tela em abas: **Hoje · Semana · Mês · De sempre** (ranking, sua posição, quanto falta e o prêmio), **Campeões**, **Ver jogador** e, com `imperiumtempo.admin`, **Admin**: estado, recarregar, ver com prêmios guardados, ajustar minutos (jogador escolhido numa lista dos online) e pagar prêmios guardados (com confirmação). `simular` e `fechar` seguem no chat.

Todas as telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. Ação perigosa pede **confirmação** na própria tela, que executa exatamente o que mostrou. A tela usa o idioma do jogo de quem vê (pt-BR ou en-US; outro = o padrão do servidor). As permissões são as mesmas dos comandos — a tela nunca libera mais.

**Com o ImperiumEssentials:** Menu do Reino (`/painel`) › **Meu perfil › Tempo jogado**; a equipe vê **Equipe › Tempo (admin)**; o cartão do jogador no menu mostra "Jogado hoje".

## Comandos
### Jogadores (livres)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /tempo | `/tempo` | Abre a tela na aba Hoje (no console mostra o top do dia) | nenhuma | Tela |
| /tempo top | `/tempo top <dia\|semana\|mes\|total>` | Top do período no chat | nenhuma | Chat |
| /tempo ver | `/tempo ver <nick>` | Tempo e posição de um jogador em cada período, e vitórias | nenhuma | Chat |
| /tempo campeoes | `/tempo campeoes` | Últimos campeões e quem mais venceu | nenhuma | Chat |

### Administração (`imperiumtempo.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| tempoadm | `/tempoadm` | Abre a aba Admin da tela | imperiumtempo.admin | Tela |
| status | `/tempoadm status` | Resumo do plugin | imperiumtempo.admin | Chat |
| recarregar | `/tempoadm recarregar` | Relê config e idiomas | imperiumtempo.admin | Chat |
| ver | `/tempoadm ver <nick>` | Detalhes do jogador (inclui prêmios guardados) | imperiumtempo.admin | Chat |
| ajustar | `/tempoadm ajustar <dia\|semana\|mes\|total\|todos> <nick> <minutos>` | Soma (ou tira, com negativo) minutos | imperiumtempo.admin | Chat |
| pagar | `/tempoadm pagar <nick>` | Tenta pagar agora os prêmios guardados (jogador online) | imperiumtempo.admin | Chat |
| simular | `/tempoadm simular <dia\|semana\|mes\|total\|todos> <nick> <minutos>` | Soma tempo sem jogar (só com `permitirTestes`) | imperiumtempo.admin | Chat |
| fechar | `/tempoadm fechar <dia\|semana\|mes>` | Fecha o período antes da hora e paga (só com `permitirTestes`) | imperiumtempo.admin | Chat |
| testepremio / testeparcial | `/tempoadm testepremio <nick> <valor>` | Prêmio de teste pelo caminho real (só com `permitirTestes`) | imperiumtempo.admin | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumtempo.admin` | Administradores | Todo o `/tempoadm` e a aba Admin da tela |
| `imperiumtempo.fora` | Equipe, contas de câmera/teste | Fica fora do ranking (nó configurável em `permissaoFora`) |

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumTempo/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&6Tempo&8] &r` | Prefixo das mensagens |
| `fusoHorario` | `America/Sao_Paulo` | Fuso da virada do dia — **ponha o fuso do seu servidor** |
| `inicioSemana` | `SATURDAY` | Dia em que a semana começa (nome do dia em inglês) |
| `banco` | vazio | Conexão MariaDB/MySQL opcional (host, porta, base, usuário, senha…) — veja "Banco de dados" |
| `usarBancoDaPonte` | `true` | Com `banco` vazio, usa a conexão do config da ImperiumPonte, se ela existir |
| `afk.minutos` | `5` | Minutos parado para virar AFK (1–60) |
| `afk.andarConta` | `true` | Andar conta como atividade |
| `afk.distanciaMinima` | `1.5` | Blocos na horizontal para valer como andar |
| `mostrar` | `10` | Quantos aparecem no top (3–50) |
| `permissaoFora` | `imperiumtempo.fora` | Nó que tira do ranking |
| `minutosMinimos` | dia 60, semana 300, mes 1200 | Mínimo para ganhar prêmio |
| `semRepetir` | dia false, semana false, mes true | Campeão anterior não concorre ao 1º lugar |
| `premios` | dia 2000+1 comum / 1000 / 500; semana 15000+1 rara / 10000+2 comuns / 5000+1 comum; mes 40000+1 lendária+1 épica / 25000+1 épica / 15000+1 rara | Prêmios por posição (dinheiro, chaves, comandos) — ajuste à sua economia |
| `tetos.dinheiroPorPremio` | `50000` | Teto de dinheiro por prêmio |
| `tetos.chavesPorPremio` | `3` | Teto de chaves por prêmio |
| `tetos.dinheiroPorPeriodo` | `80000` | Teto de dinheiro por período |
| `comandoDinheiro` | `money add {uuid} {valor}` | Comando de console que paga |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Comando de console que dá chave (Better LootBox) |
| `nomesChaves` | comum, rara, epica, lendaria | Nome de cada caixa |
| `avisos.anunciarFechamento` | `true` | Anuncia o pódio |
| `avisos.lembrarSemana` | `true` | Lembrete no login (sextas e sábados) |
| `avisos.segundosAposEntrar` | `10` | Espera do lembrete depois de entrar |
| `espelho.ligado` | `true` | Cópia no banco (só age se houver conexão) |
| `espelho.segundos` | `120` | Intervalo da cópia |
| `espelho.diasHistorico` | `40` | Dias de histórico guardados no banco |
| `espelho.eventos` | `true` | Evento de campeão para o feed do site |
| `permitirTestes` | `false` | Libera `simular`, `fechar` e `testepremio` (só laboratório) |
| `segundosAmostra` | `15` | Intervalo da amostra de atividade (5–60) |
| `segundosSalvar` | `60` | Intervalo de gravação |
| `segundosPorComando` | `10` | Espera máxima de cada comando de prêmio |

Dados: `dados/estado.json`, `dados/mural.json`, `dados/pendentes.json` (com `.bak`; arquivo ilegível não é sobrescrito). Recarregar: `/tempoadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`), com conferência pela própria classe de config, cópia `.bak`, recarga automática e registro na auditoria. A conexão do banco nunca aparece na tela; comandos de prêmio só mudam com `imperiumcore.config.comandos`. As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/tempoadm recarregar`.

## Banco de dados (opcional)
- **Sem banco (só arquivos):** tudo funciona — contagem, rankings, telas, prêmios, mural e auditoria. Os arquivos em `dados/` são sempre a fonte da verdade.
- **Com banco MariaDB/MySQL:** além disso, o plugin mantém uma **cópia** (ranking, períodos, campeões e vitórias) para um site mostrar, e um evento de campeão para o feed. O jogo nunca depende do banco: banco fora do ar → a cópia espera e é regravada quando ele voltar.
- **Padrão de fábrica desta versão:** `banco` vazio e `usarBancoDaPonte: true`. Num servidor sem a ImperiumPonte, **não há banco** (só arquivos). **Se a ImperiumPonte estiver instalada com conexão preenchida, o Tempo passa a usar essa conexão sozinho.** Para nunca usar banco: `espelho.ligado: false` (ou `usarBancoDaPonte: false` com `banco` vazio).
- As tabelas (`tempo_ranking`, `tempo_periodo`, `tempo_campeao`, `tempo_vitorias`) precisam ser criadas antes com o script `tempo.sql` do autor; sem elas o plugin avisa uma vez e só não grava a cópia.

## Sem banco / com banco (`banco.ligado`)
- **Sem banco — `"banco": { "ligado": false }` (padrão de fábrica):** tudo funciona só com os arquivos da pasta do plugin: dados, telas, rankings, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar.
- **Com banco — `"ligado": true`:** os períodos, o mural e os campeões vai também para um banco MariaDB/MySQL (para um site ou painel). Use a conexão do próprio `banco` ou deixe-a vazia com `usarBancoDaPonte = true` para usar a do ImperiumPonte (se lá estiver `ligado: false`, não usa). O arquivo continua sendo a fonte da verdade; banco fora do ar = o jogo segue e a pendência é reenviada.
- **Atualizando de uma versão anterior:** sem a chave no `config.json`, o plugin decide uma vez na partida — liga se já havia conexão (aqui ou na Ponte), senão desliga — e grava o valor no arquivo. Nada muda para quem já usava banco.
- A chave fica só no arquivo (a tela Configurações do painel esconde a conexão inteira, que tem senha).

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para a tela de Configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — paga os prêmios em dinheiro com prova de operação (`money add … op=`); com ele, o Tempo aparece no Menu do Reino (Meu perfil › Tempo jogado) e a tela ganha **Voltar ao menu**. Sem ele, prêmios em dinheiro ficam guardados/recusados — nunca pagos em dobro.
- **Better LootBox** — prêmios em chaves (`comandoChave`).
- **LuckPerms** — dar `imperiumtempo.fora` à equipe.
- **ImperiumPonte** — reaproveita a conexão de banco (cópia para site).
- **ImperiumReino** — hologramas com o ranking de tempo (`{tempo_*}`).
- **EssentialsPlus** — convive (dependência só de ordem de carga).

**Recomendados**
- ImperiumEssentials (economia e menu), Better LootBox (chaves), ImperiumReino (hologramas), ImperiumRankup e ImperiumMissoes.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.3.3+) e `ImperiumTempo-1.2.1.jar` em `mods/`.
3. (Opcional) Instale ImperiumEssentials 1.4.2+ e Better LootBox para os prêmios.
4. Dê `imperiumtempo.fora` à equipe e `imperiumtempo.admin` aos administradores.
5. Suba o servidor, ajuste `fusoHorario` e os `premios` à sua economia e use `/tempoadm recarregar`.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` vem **completo**. Para mudar um texto, edite a cópia em `mods/ImperiumHub_ImperiumTempo/idiomas/` e use `/tempoadm recarregar`. Cada jogador vê telas e mensagens no idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor). Chave que faltar cai no padrão. Novos idiomas (ex.: `es-ES.lang`) entram pelo esquema central de idiomas do ImperiumCore.

## Auditoria e logs
O Tempo grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do Reino › Equipe):
- `tempo.periodo.fechar` (cada fechamento) e `tempo.meta.podio` (cada lugar do pódio, com o id da operação do prêmio).
- `recompensa.tempo.premio` (cada pagamento e desfecho), `dinheiro.tempo.premio` (valor e saldo **antes e depois**), `item.tempo.chave`, `comando.tempo.extra`; recusas com o motivo.
- `tempo.ajustar` / `tempo.simular` (quem, alvo, período, minutos antes e depois), `tempo.fora.entrar` / `tempo.fora.sair`, ações de admin (`admin.tempo.*`) e `operacao.retomar`.

**Nada pago em dobro.** Cada lugar do pódio é uma operação única com id determinístico (`tempo:<período>:<chave>:<posição>`). Se o servidor cair no meio, na volta só o que está gravado em disco decide: pago → concluída; sem prova → **pendente para a equipe** em `/auditoria` › Operações (nunca repetido nem desfeito sozinho). Prêmio pago em parte avisa o jogador e a parte recusada fica com a equipe.

**Modo seguro.** Se o diário da auditoria parar de gravar, nenhum prêmio é pago e ajustes que somam tempo são recusados; o prêmio continua guardado e sai quando o registro voltar. Contagem, ranking e telas continuam.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumTempo/AAAA-MM-DD.jsonl`, com o id da operação.

**O que não é registrado:** o segundo a segundo da contagem (só fechamentos e ajustes); a entrega de chaves e comandos extras é "o comando terminou sem erro" (o Hytale não devolve a resposta do console).

## Perguntas frequentes
- **Fiquei uma hora online e contou pouco.** Só conta tempo ativo; parado mais de `afk.minutos`, aquele intervalo inteiro não conta.
- **Ganhei, mas estava offline.** O prêmio fica guardado e é entregue quando você entrar.
- **Por que o campeão do mês passado não está em 1º?** Com `semRepetir.mes: true`, ele não concorre ao 1º lugar do mês seguinte.
- **Quando a semana vira?** No padrão, à meia-noite de sexta para sábado (`inicioSemana`), no `fusoHorario` configurado.
- **A equipe aparece no ranking?** Não, se tiver `imperiumtempo.fora`.
- **Sem banco funciona?** Sim. O banco é só uma cópia para site.

## Histórico de versões
- **1.2.3** (23/12/2026) — banco OPCIONAL de verdade, centralizado no ImperiumCore 1.4.3 (exige Core 1.4.3+): chave `banco.ligado` (padrão de fábrica `false`; config antigo migra sozinho mantendo o que já usava) e nada do servidor de origem nos textos/padrões.
- **1.2.1** (23/12/2026) — `config.json` editável pela tela de Configurações do ImperiumCore 1.4+.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore 1.3.3, prêmio como operação única (nunca em dobro), modo seguro, idioma por jogador, en-US completo.
- **1.1.0** (23/12/2026) — telas no molde padrão, painel de ADM em tela, entrada no Menu do Reino, sugestão de nicks (Tab).
- **1.0.1** (22/12/2026) — correção das chaves de texto do `/tempo top`.
- **1.0.0** (22/12/2026) — primeira versão: ranking de tempo ativo, prêmios, mural e cópia opcional no banco.

## Licença
Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
