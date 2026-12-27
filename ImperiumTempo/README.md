![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumTempo-1.3.1)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumtempo)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumTempo — ranking de tempo ativo, coroação semanal (Top do Reino), prêmios e Mural dos Campeões

> Versão 1.3.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Conta quanto tempo cada jogador joga de verdade, só o tempo **ativo**. Mexer a câmera, andar, quebrar ou colocar bloco, fabricar e
falar no chat contam como atividade; ficar parado mais de 5 minutos (configurável) faz aquele intervalo inteiro não contar.

São três rankings que viram sozinhos: **hoje** (vira à meia-noite), **semana** (de sábado a sexta no padrão) e **mês**, além do total
de sempre. Ao fechar cada período, o pódio (top 3) é anunciado e premiado com dinheiro, chaves e comandos extras, respeitando um tempo
mínimo e tetos de prêmio. O prêmio fica guardado e é entregue quando o jogador entra, mesmo que ele estivesse offline. O **Mural dos
Campeões** guarda o histórico de pódios e um contador de vitórias que nunca zera.

Toda semana há a **Coroação do Reino**: quatro rankings da semana (tempo online, tempo ativo, missões concluídas e criaturas derrotadas)
dão pontos por posição, e a soma forma o **Top do Reino**. No horário marcado (domingo 20:00 no padrão), o 1º é **coroado**: anúncio
no chat, título "COROAÇÃO DO REINO" na tela de todos, som e partícula no coroado, e prêmios para o pódio.

## Recursos
- Contagem só do tempo ativo, com regra de AFK configurável.
- Períodos dia, semana (início configurável) e mês; servidor desligado na virada fecha o período no próximo início.
- **Coroação semanal / Top do Reino:** rankings `online`, `ativo`, `missoes` (com o ImperiumMissoes) e `mobs` (criaturas derrotadas
  pelo jogador), cada um liga/desliga; pontos por posição, mínimo de minutos online na semana, desempate por mais 1º lugares e depois
  mais minutos online; cerimônia com anúncio, título e som para todos.
- Pódio com mínimo de minutos, equipe fora do ranking por permissão e regra "sem repetir" (o campeão do mês não concorre ao 1º lugar do
  mês seguinte, no padrão).
- Prêmios por posição (dinheiro, chaves, comandos) com tetos por prêmio e por período; teto próprio da coroação.
- Prêmio pago mesmo offline (fica guardado e sai no login).
- **Nada pago em dobro:** cada lugar do pódio e da coroação é uma operação única do ImperiumCore, à prova de clique duplo e de reinício
  no meio. Na coroação, a classificação é gravada antes dos prêmios; numa queda, a retomada usa essa foto (mesmas pessoas nas mesmas
  posições).
- Tela própria com abas e comandos de chat equivalentes.
- Mural dos Campeões e contador de vitórias.
- API pública (`br.com.imperiumhub.tempo.api.ApiTempo`), com o Top do Reino e o último coroado, para outros plugins (ex.: hologramas do
  ImperiumReino).
- Banco MariaDB/MySQL opcional para mostrar o ranking num site.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/tempo` — tela em abas: **Hoje · Semana · Mês · Total** (ranking, sua posição, quanto falta para fechar, o prêmio e a distância até
  o 1º lugar), **Top do Reino** (pontos da semana, campeões de cada ranking e o último coroado; só com a coroação ligada),
  **Campeões**, **Ver jogador** e, com `imperiumtempo.admin`, **Admin**: estado, recarregar, ver com prêmios guardados, ajustar minutos
  (jogador escolhido numa lista dos online) e pagar prêmios guardados (com confirmação).
- `/tempo reino` abre direto o Top do Reino; `/tempoadm` abre a aba Admin. `simular`, `fechar` e `coroar` ficam no chat.

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Meu perfil › Tempo jogado**; a equipe vê **Equipe › Tempo (admin)**; o
cartão do jogador no menu mostra "Jogado hoje".

As telas seguem o molde padrão das telas Imperium: caminho no topo, abas, **Voltar**, **Início**, **Voltar ao menu** (só com o
ImperiumEssentials) e **Fechar**; ação perigosa pede **Confirmar/Cancelar**. A tela chama o mesmo serviço do comando, nunca libera
mais do que ele, e usa o idioma do jogo de quem vê.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /tempo | `/tempo` | Abre a tela na aba Hoje (no console, mostra o top do dia) | livre | Tela |
| top | `/tempo top <dia\|semana\|mes\|total>` | Top do período | livre | Chat |
| reino | `/tempo reino` | Abre o Top do Reino (no console, em texto) | livre | Tela |
| ver | `/tempo ver <nick>` | Tempo e posição de um jogador em cada período, e vitórias | livre | Chat |
| campeoes | `/tempo campeoes` | Últimos campeões e quem mais venceu | livre | Chat |

### Administração (`imperiumtempo.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /tempoadm | `/tempoadm` | Abre a aba Admin da tela | `imperiumtempo.admin` | Tela |
| status | `/tempoadm status` | Resumo do plugin, inclusive a próxima coroação | `imperiumtempo.admin` | Chat |
| recarregar | `/tempoadm recarregar` | Relê config e idiomas | `imperiumtempo.admin` | Chat |
| ver | `/tempoadm ver <nick>` | Detalhes do jogador (inclui prêmios guardados) | `imperiumtempo.admin` | Chat |
| ajustar | `/tempoadm ajustar <dia\|semana\|mes\|total\|todos> <nick> <minutos>` | Soma (ou tira, com negativo) minutos | `imperiumtempo.admin` | Chat |
| pagar | `/tempoadm pagar <nick>` | Tenta pagar agora os prêmios guardados (jogador online) | `imperiumtempo.admin` | Chat |
| simular | `/tempoadm simular <dia\|semana\|mes\|total\|todos> <nick> <minutos>` | Soma tempo sem jogar (só com `permitirTestes`) | `imperiumtempo.admin` | Chat |
| fechar | `/tempoadm fechar <dia\|semana\|mes>` | Fecha o período antes da hora e paga (só com `permitirTestes`) | `imperiumtempo.admin` | Chat |
| coroar | `/tempoadm coroar` | Prévia: mostra quem seria coroado agora, sem gravar, pagar nem anunciar (só com `permitirTestes`) | `imperiumtempo.admin` | Chat |
| testepremio / testeparcial | `/tempoadm testepremio <nick> <valor>` | Prêmio de teste pelo caminho real (só com `permitirTestes`) | `imperiumtempo.admin` | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumtempo.admin` | Administradores | Todo o `/tempoadm` e a aba Admin da tela |
| `imperiumtempo.fora` | Equipe, contas de câmera/teste | Fica fora dos rankings e do Top do Reino (nó configurável em `permissaoFora`) |

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumTempo/config.json`. Recarregar: `/tempoadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&6Tempo&8] &r` | Prefixo das mensagens |
| `fusoHorario` | `America/Sao_Paulo` | Fuso da virada do dia e da coroação (ponha o fuso do seu servidor) |
| `inicioSemana` | `SATURDAY` | Dia em que a semana do ranking começa (nome do dia em inglês) |
| `banco` | `ligado: false` | Conexão MariaDB/MySQL opcional (`ligado`, `host`, `porta`, `base`, `usuario`, `senha`) — veja "Banco de dados" |
| `usarBancoDaPonte` | `true` | Uso interno do ecossistema ImperiumHub; num servidor comum não tem efeito (use o bloco `banco`) |
| `afk.minutos` | `5` | Minutos parado para virar AFK (1–60) |
| `afk.andarConta` | `true` | Andar conta como atividade |
| `afk.distanciaMinima` | `1.5` | Blocos na horizontal para valer como andar |
| `mostrar` | `10` | Quantos aparecem no top (3–50) |
| `permissaoFora` | `imperiumtempo.fora` | Nó que tira do ranking |
| `minutosMinimos` | dia 60, semana 300, mes 1200 | Mínimo para ganhar prêmio |
| `semRepetir` | dia false, semana false, mes true | Campeão anterior não concorre ao 1º lugar |
| `premios` | dia 2000+1 comum / 1000 / 500; semana 15000+1 rara / 10000+2 comuns / 5000+1 comum; mes 40000+1 lendária+1 épica / 25000+1 épica / 15000+1 rara | Prêmios por posição (dinheiro, chaves, comandos); ajuste à sua economia |
| `tetos.dinheiroPorPremio` | `50000` | Teto de dinheiro por prêmio |
| `tetos.chavesPorPremio` | `3` | Teto de chaves por prêmio |
| `tetos.dinheiroPorPeriodo` | `80000` | Teto de dinheiro por período |
| `comandoDinheiro` | `money add {uuid} {valor}` | Comando de console que paga |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Comando de console que dá chave (Better LootBox) |
| `nomesChaves` | comum, rara, epica, lendaria | Nome mostrado de cada caixa |
| `avisos.anunciarFechamento` | `true` | Anuncia o pódio ao fechar cada período |
| `avisos.lembrarSemana` | `true` | Lembrete no login (sextas e sábados) |
| `avisos.segundosAposEntrar` | `10` | Espera do lembrete depois de entrar |
| `coroacao.ligada` | `true` | Liga a coroação semanal e a aba Top do Reino |
| `coroacao.dia` / `hora` / `minuto` | `SUNDAY` / `20` / `0` | Quando a coroação acontece (a semana da coroação vai de uma coroação até a próxima) |
| `coroacao.rankings` | online, ativo, missoes, mobs = `true` | Rankings que contam (false = não aparece nem dá pontos) |
| `coroacao.pontos` | `10, 8, 6, 5, 4, 3, 2, 1` | Pontos por posição em cada ranking |
| `coroacao.minimoMinutosOnline` | `60` | Minutos online mínimos na semana para entrar no Top do Reino |
| `coroacao.premios` | 1º 20000 + 1 lendária; 2º 10000 + 1 épica; 3º 5000 + 1 rara | Prêmios do Top do Reino por posição (passam pelos `tetos`) |
| `coroacao.tetoDinheiro` | `40000` | Soma máxima de dinheiro de uma coroação |
| `coroacao.tituloParaTodos` | `true` | Título grande na tela de todos os online na coroação |
| `coroacao.som` | `SFX_Event_Chapter_1_Complete_Sting` | Som da coroação para todos (vazio = sem) |
| `coroacao.particula` | `Effect_Crown_Gold` | Partícula em volta do coroado, se estiver online (vazio = sem) |
| `coroacao.pastaMissoes` | vazio | Pasta dos jogadores do ImperiumMissoes (vazio = a pasta padrão dele) |
| `coroacao.mostrar` | `5` | Quantos aparecem em cada ranking na tela |
| `espelho.ligado` | `true` | Cópia no banco (só age com o banco ligado) |
| `espelho.segundos` | `120` | Intervalo da cópia |
| `espelho.diasHistorico` | `40` | Dias de ranking diário guardados no banco |
| `espelho.eventos` | `true` | Evento de campeão (semana e mês) para o feed do site |
| `permitirTestes` | `false` | Libera `simular`, `fechar`, `coroar` e os prêmios de teste (deixe `false`) |
| `segundosAmostra` | `15` | Intervalo da amostra de atividade (5–60) |
| `segundosSalvar` | `60` | Intervalo de gravação |
| `segundosPorComando` | `10` | Espera máxima de cada comando de prêmio |

Os prêmios em chaves usam o Better LootBox; um prêmio também pode ter `comandos` extras de console (`{nick}`), por exemplo para dar um
título temporário ao coroado pelo seu plugin de permissões.

Dados: `dados/estado.json`, `dados/mural.json`, `dados/pendentes.json` e `dados/coroacao.json` (com `.bak`; arquivo ilegível não é
sobrescrito: com o `coroacao.json` ilegível, a coroação fica parada). Textos: `idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. A conexão
do banco (que tem senha) não aparece na tela; comandos de prêmio só mudam com `imperiumcore.config.comandos`.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumtempo`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/tempoadm recarregar`: tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos em `banco.ligado`:
- **Sem banco — `"ligado": false` (padrão de fábrica):** tudo fica nos arquivos da pasta do plugin. Contagem, rankings, coroação,
  telas, prêmios, mural, operação única e auditoria funcionam normalmente. Nada tenta conectar.
- **Com banco — `"ligado": true`:** preencha `host`, `porta`, `base`, `usuario` e `senha` do **seu** MariaDB/MySQL (conexão própria do
  plugin). Além de tudo acima, o plugin mantém uma **cópia** (ranking, períodos, campeões e vitórias) para um site mostrar, e um evento
  de campeão para o feed. Os arquivos continuam sendo a fonte da verdade; banco fora do ar = o jogo segue e a cópia é regravada quando
  ele voltar. As tabelas (`tempo_ranking`, `tempo_periodo`, `tempo_campeao`, `tempo_vitorias`) não são criadas pelo plugin: o esquema vem
  no pacote de download. Sem elas, o plugin avisa uma vez e só não grava a cópia.

**Atualizando de uma versão anterior:** sem a chave `ligado` no `config.json`, o plugin decide uma vez na partida (liga se já havia
conexão, senão desliga) e grava o valor no arquivo. Nada muda para quem já usava banco.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** (1.4.2+) — paga os prêmios em dinheiro com prova de operação (`money add … op=`); o Tempo aparece no **Menu do
  Reino** (Meu perfil › Tempo jogado; Equipe › Tempo (admin)) e a tela ganha **Voltar ao menu**. Sem ele, prêmios em dinheiro ficam
  guardados, nunca pagos em dobro.
- **ImperiumMissoes** — ranking de missões concluídas na coroação (sem ele, esse ranking fica vazio).
- **ImperiumReino** — hologramas com o ranking de tempo, o Top do Reino e o último coroado.
- **Better LootBox** — prêmios em chaves (`comandoChave`).
- **LuckPerms** — dar `imperiumtempo.fora` à equipe e autocompletar dos nós.
- **EssentialsPlus** — convive (só ordem de carga).

**Recomendados**
- **ImperiumRankup** (requisito de tempo de jogo na escada) · **ImperiumAventura** e **ImperiumInvasao** (outros rankings semanais).

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: os prêmios em dinheiro do pódio e da coroação ficam guardados. Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.4.3+) e `ImperiumTempo-1.3.0.jar` em `mods/`.
3. (Opcional) Instale ImperiumEssentials 1.4.2+ e Better LootBox para os prêmios, e o ImperiumMissoes para o ranking de missões.
4. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumTempo/`.
5. Dê `imperiumtempo.fora` à equipe e `imperiumtempo.admin` aos administradores.
6. Ajuste `fusoHorario`, o horário da coroação e os prêmios à sua economia, pela tela de Configurações (Core 1.4+) ou no `config.json`
   + `/tempoadm recarregar`.

Desfazer: tirar o jar. Rankings, mural e prêmios guardados ficam em `dados/`.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Edite a cópia em `mods/ImperiumHub_ImperiumTempo/idiomas/` e use `/tempoadm recarregar`. Chave que faltar
vem do arquivo original. Telas, respostas, anúncios do pódio e da coroação seguem o idioma do jogo de quem recebe (pt → pt-BR, en →
en-US). Outros idiomas sem recompilar (ImperiumCore 1.3.1+): `/imperiumcore idioma exportar ImperiumTempo` → copie
`idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` → `/imperiumcore idioma conferir ImperiumTempo <codigo>` →
reinicie.

## Auditoria e logs
O Tempo grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do
Reino › Equipe):
- `tempo.periodo.fechar` (cada fechamento) e `tempo.meta.podio` (cada lugar do pódio, com o id da operação do prêmio).
- `tempo.coroacao.fechar` e `tempo.meta.coroacao` (cada coroação e cada lugar do Top do Reino); `tempo.coroacao.previa` (prévias da
  equipe).
- `recompensa.tempo.premio` / `recompensa.tempo.parcial` (cada pagamento e desfecho), `dinheiro.tempo.premio` (valor e saldo antes e
  depois), `item.tempo.chave`, `comando.tempo.extra`; recusas com o motivo.
- `tempo.ajustar` / `tempo.simular` (quem, alvo, período, minutos antes e depois), `tempo.fora.entrar` / `tempo.fora.sair` e ações da
  equipe (`admin.tempo.*`).

**Nada pago em dobro:** cada lugar do pódio é uma operação única com id fixo (`tempo:<período>:<chave>:<posição>`; na coroação,
`tempo:coroacao:<semana>:<posição>`). Na coroação, a ordem é: foto da classificação gravada → prêmios gravados → só então a semana
avança. Se o servidor cair no meio, na volta só o que está gravado em disco decide: pago → concluída; sem prova → **pendente para a
equipe** em `/auditoria` › Operações, nunca repetido nem desfeito sozinho. Prêmio pago em parte avisa o jogador e a parte recusada fica
com a equipe.

**Modo seguro:** se o diário da auditoria parar de gravar, nenhum prêmio é pago e ajustes que somam tempo são recusados; o prêmio
continua guardado e sai quando o registro voltar. Contagem, rankings e telas continuam.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumTempo/AAAA-MM-DD.jsonl`, com o id da operação.

**Limites honestos:** a contagem segundo a segundo não vai para a auditoria (só fechamentos e ajustes); a entrega de chaves e comandos
extras é "o comando terminou sem erro" (o Hytale não devolve a resposta do console).

## Perguntas frequentes
- **Fiquei uma hora online e contou pouco.** O ranking normal só conta tempo ativo; parado mais de `afk.minutos`, aquele intervalo
  inteiro não conta. Na coroação existe também o ranking de tempo online.
- **Ganhei, mas estava offline.** O prêmio fica guardado e é entregue quando você entrar.
- **Como funciona o Top do Reino?** Cada ranking da semana dá pontos por posição (`coroacao.pontos`); a soma decide. Empate: quem tem
  mais 1º lugares, depois quem tem mais minutos online. É preciso ter pelo menos `minimoMinutosOnline` na semana.
- **O ranking de missões está vazio.** Ele depende do ImperiumMissoes; sem ele, desligue `coroacao.rankings.missoes`.
- **Quero ver quem seria coroado antes da hora.** Num servidor de teste, ligue `permitirTestes` e use `/tempoadm coroar`: é só uma
  prévia, nada é gravado nem pago.
- **Por que o campeão do mês passado não está em 1º?** Com `semRepetir.mes: true`, ele não concorre ao 1º lugar do mês seguinte.
- **Quando a semana vira?** O ranking semanal vira à meia-noite de sexta para sábado (`inicioSemana`); a semana da coroação vai de uma
  coroação até a próxima. Tudo no `fusoHorario` configurado.
- **A equipe aparece no ranking?** Não, se tiver `imperiumtempo.fora`.
- **Sem banco funciona?** Sim. O banco é só uma cópia para site.

## Histórico de versões
- **1.3.1** (23/12/2026) — valores na moeda do servidor (símbolo do ImperiumCore 1.4.4+; com Core antigo, "$"); linha do site no `/tempoadm status` no idioma de quem pede.
- **1.3.0** (23/12/2026) — Coroação semanal / Top do Reino: rankings online, ativo, missões e criaturas, pontos por posição, cerimônia
  (anúncio, título e som para todos) e prêmios por operação única com a classificação gravada antes; aba Top do Reino e `/tempo reino`.
- **1.2.3** — banco opcional de verdade (`banco.ligado`, padrão `false`; config antigo migra sozinho); exige ImperiumCore 1.4.3+.
- **1.2.1** — `config.json` editável pela tela de Configurações do ImperiumCore 1.4+.
- **1.2.0** — auditoria central do ImperiumCore, prêmio como operação única (nunca em dobro), modo seguro, idioma por jogador e en-US
  completo.
- **1.1.0** — telas no molde padrão, painel de ADM em tela, entrada no Menu do Reino, sugestão de nicks.
- **1.0.1** — correção das chaves de texto do `/tempo top`.
- **1.0.0** — primeira versão: ranking de tempo ativo, prêmios, mural e cópia opcional no banco.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.md) | Recompensa diária, missões e passe de temporada. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.md) | Ranks e prestígios com requisitos configuráveis. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.md) | Hologramas com dados ao vivo e guia do servidor. |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.md) | Recompensas por voto em listas de servidores. |
