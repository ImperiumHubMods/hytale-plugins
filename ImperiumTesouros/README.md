<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumTesouros — tesouros extras nos baús naturais de estruturas e masmorras

> Versão 1.2.2 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Coloca **tesouros extras** nos baús naturais do mundo — estruturas do jogo base, masmorras (YUNG's HyDungeons, MajorDungeons, Endgame) e portais. O **primeiro jogador que abre** um baú natural ganha a chance de um bônus: dinheiro, chaves de caixas, itens ou um "kit de tesouro" (uma peça de armadura, espada ou picareta de cobre, ferro, tório, cobalto ou adamantita — e o raríssimo conjunto lendário completo). O saque normal do jogo continua igual; o tesouro **soma**.

A chance e os prêmios dependem da **região**: masmorras pagam mais que portais, que pagam mais que as zonas do mapa (zona 4 > zona 3 > zona 2 > zona 1). Baús de tier maior têm chance maior. Os itens vão para dentro do próprio baú.

Baús de jogador nunca entram, e baús gerados sem ninguém por perto não viram "fábrica" de tesouro. Há limites por jogador e por servidor por dia. Os achados raros são anunciados no jogo.

## Recursos
- Detecta baús **naturais** no momento em que o jogo os enche (pelo droplist), antes de qualquer abertura.
- Um tesouro por baú natural (1ª abertura); baús pessoais do Endgame valem uma vez por jogador e por ciclo.
- 7 regiões padrão (masmorras, portais, zona4, zona3, zona2, zona1, outros) por expressão regular de droplist e de mundo.
- Bônus de chance por tier do baú.
- Prêmios `dinheiro:`, `chave:`, `item:`, `kit:`; kits com peça aleatória ou conjunto inteiro.
- Limites diários por jogador e por servidor; teto estourado troca o prêmio por item da região.
- **Nada entregue em dobro:** cada tesouro é uma operação única do ImperiumCore, à prova de clique duplo e de reinício no meio.
- Anúncio dos raros no jogo e evento opcional para o feed de um site.
- Simulador de economia (`/tesourosadm testar`) e ferramentas de diagnóstico.

## Telas
`/tesouros` abre a tela: como funciona, chance por região e quantos tesouros você ainda pode achar hoje. Com `imperiumtesouros.admin`, aba **Admin** (`/tesourosadm`): estado, recarregar, testar uma região (só conta), zerar o limite de um jogador (com confirmação) e simular (só com `permitirTestes`). `contar`, `gerarbau`, `carregar` e `anotar` seguem no chat (pedem mundo e coordenadas). `/tesouros info` = texto no chat.

Todas as telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. Ação perigosa pede **confirmação** na própria tela. As permissões são as mesmas dos comandos — a tela nunca libera mais.

**Com o ImperiumEssentials:** Menu do Reino (`/painel`) › **Aventura e eventos › Tesouros do Reino**; a equipe vê **Equipe › Tesouros (admin)**.

## Comandos
### Jogadores (livres)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /tesouros | `/tesouros` | Abre a tela: como funciona, chance por região e quanto você ainda pode achar hoje | nenhuma | Tela |
| /tesouros info | `/tesouros info` | O mesmo em texto | nenhuma | Chat |

### Administração (`imperiumtesouros.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| tesourosadm | `/tesourosadm` | Abre a aba Admin da tela | imperiumtesouros.admin | Tela |
| status | `/tesourosadm status` | Resumo e linha de diagnóstico dos baús anotados | imperiumtesouros.admin | Chat |
| recarregar | `/tesourosadm recarregar` | Relê config e idiomas (confere os itens de novo) | imperiumtesouros.admin | Chat |
| testar | `/tesourosadm testar <regiao> [--baus=N] [--droplist=X]` | Simula N baús (padrão 10000) da região — não entrega nada | imperiumtesouros.admin | Chat |
| limpar | `/tesourosadm limpar <nick>` | Zera os limites de hoje do jogador | imperiumtesouros.admin | Chat |
| contar | `/tesourosadm contar <mundo>` | Conta os baús carregados de um mundo (diagnóstico) | imperiumtesouros.admin | Chat |
| simular | `/tesourosadm simular <regiao> <nick>` | Dá um tesouro da região ao jogador (só com `permitirTestes`) | imperiumtesouros.admin | Chat |
| anotar | `/tesourosadm anotar <mundo> <x> <y> <z> <droplist>` | Anota um baú à mão (só com `permitirTestes`) | imperiumtesouros.admin | Chat |
| gerarbau | `/tesourosadm gerarbau <mundo> <x> <y> <z> <tabela>` | Gera um baú de teste (só com `permitirTestes`) | imperiumtesouros.admin | Chat |
| carregar | `/tesourosadm carregar <mundo> <x> <z> <raio>` | Carrega uma área para teste (só com `permitirTestes`) | imperiumtesouros.admin | Chat |

As regiões viram subcomandos de `testar` e `simular` a partir do config.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumtesouros.admin` | Administradores | Todo o `/tesourosadm` e a aba Admin da tela |

Abrir baús e ganhar tesouros não exige permissão.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumTesouros/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&6Tesouro&8] &r` | Prefixo das mensagens |
| `fusoHorario` | `America/Sao_Paulo` | Fuso da virada do dia (limites diários) — **ponha o fuso do seu servidor** |
| `limites.porJogadorDia` | `6` | Tesouros por jogador por dia (0 = sem limite) |
| `limites.dinheiroJogadorDia` | `8000` | Teto de dinheiro por jogador por dia |
| `limites.dinheiroServidorDia` | `150000` | Teto de dinheiro do servidor por dia |
| `limites.chavesServidorDia` | `40` | Teto de chaves do servidor por dia |
| `regioes` | masmorras 14%, portais 10%, zona4 12%, zona3 10%, zona2 8%, zona1 6%, outros 5% | Regiões em ordem (a 1ª que bater vale): `nome`, `droplist[]`, `mundo[]`, `chance`, `bonusPorTier`, `tesouros[]` (`item`, `peso`, `qtd`, `anunciar`) |
| `kits` | explorador1–4, lendario, lendario_completo | Kits de tesouro (`nome`, `pecaAleatoria`, `itens[]`) |
| `nomesChaves` | comum, rara, epica, lendaria | Nome de cada caixa |
| `nomesItens` | ids → nomes | Nome dos itens no chat |
| `comandoDinheiro` | `money add {nick} {valor}` | Comando de console que paga |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Comando de console que dá chave (Better LootBox) |
| `segundosPorComando` | `10` | Espera máxima de cada comando |
| `diasValidade` | `90` | Dias que um baú anotado espera a 1ª abertura |
| `maxAnotados` | `300000` | Teto de baús anotados |
| `eventoNoSite` | `true` | Evento dos raros para o feed de um site (só age com banco) |
| `banco` | vazio | Conexão MariaDB/MySQL opcional, só para o evento — veja "Banco de dados" |
| `usarBancoDaPonte` | `true` | Com `banco` vazio, usa a conexão do config da ImperiumPonte, se ela existir |
| `permitirTestes` | `false` | Libera `simular`, `anotar`, `gerarbau`, `carregar` (só laboratório) |

Os valores de dinheiro padrão (prêmios de 150 a 2500 por baú, tetos diários) e as chaves `comum/rara/epica/lendaria` vieram do servidor do autor — ajuste à sua economia e às caixas que você criou no Better LootBox.

Dados: `dados/baus-anotados.txt`, `dados/baus-pessoais.txt`, `dados/limites.json`, `dados/operacoes.json` e `tesouros.log`. Recarregar: `/tesourosadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`), com conferência pela própria classe de config, cópia `.bak`, recarga automática e registro na auditoria. Regiões e kits (listas de objetos) aparecem só para leitura; a conexão do banco nunca aparece; comandos de prêmio só mudam com `imperiumcore.config.comandos`. As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/tesourosadm recarregar`.

## Banco de dados (opcional)
- **Sem banco (só arquivos):** tudo funciona — sorteio, prêmios, limites, telas, anúncio no jogo e auditoria. Os arquivos em `dados/` são a fonte da verdade.
- **Com banco MariaDB/MySQL**, há duas cópias independentes, ambas só para um site ler:
  - **Evento dos raros** (`eventoNoSite`): achados anunciados vão para a tabela de eventos da ImperiumPonte (feed do site).
  - **Espelho** (ImperiumCore 1.2.1+): tabela `tesouros_espelho` com os limites do dia por jogador e do servidor (os baús anotados ficam de fora de propósito). Só o que mudou é gravado; banco fora → a pendência é reenviada quando ele voltar. A conexão vem de `mods/ImperiumHub_ImperiumCore/espelho.json`; `"ligado": false` desliga.
- **Padrão de fábrica desta versão:** `banco` vazio, `usarBancoDaPonte: true`, `eventoNoSite: true`. Num servidor sem a ImperiumPonte e sem `espelho.json`, **não há banco** (só arquivos). **Se a ImperiumPonte estiver instalada com conexão preenchida, o evento passa a usá-la sozinho.** Para nunca usar banco: `eventoNoSite: false` e `"ligado": false` no `espelho.json` do Core.
- A tabela do espelho precisa ser criada antes com o script `espelho.sql` do autor (ajuste nome da base e usuário ao seu servidor).

## Sem banco / com banco (`banco.ligado`)
> (Vale a partir da próxima versão, a primeira do Histórico de versões.)
- **Sem banco — `"banco": { "ligado": false }` (padrão de fábrica):** tudo funciona só com os arquivos da pasta do plugin: dados, telas, rankings, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar.
- **Com banco — `"ligado": true`:** os eventos de tesouro (achados raros) vai também para um banco MariaDB/MySQL (para um site ou painel). Use a conexão do próprio `banco` ou deixe-a vazia com `usarBancoDaPonte = true` para usar a do ImperiumPonte (se lá estiver `ligado: false`, não usa). O arquivo continua sendo a fonte da verdade; banco fora do ar = o jogo segue e a pendência é reenviada.
- **Atualizando de uma versão anterior:** sem a chave no `config.json`, o plugin decide uma vez na partida — liga se já havia conexão (aqui ou na Ponte), senão desliga — e grava o valor no arquivo. Nada muda para quem já usava banco.
- A chave fica só no arquivo (a tela Configurações do painel esconde a conexão inteira, que tem senha).

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para a tela de Configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — paga os prêmios `dinheiro:` com prova de operação (`money add … op=`); com ele, aparece no Menu do Reino (Aventura e eventos › Tesouros do Reino) e a tela ganha **Voltar ao menu**. Sem ele, o `/money` não roda e o tesouro em dinheiro não sai (nunca em dobro).
- **Better LootBox** — prêmios `chave:` (`comandoChave`).
- **YUNG's HyDungeons, MajorDungeons, Endgame&QoL** — baús das masmorras entram na região `masmorras`; baús pessoais "shared loot" do Endgame valem uma vez por jogador.
- **ImperiumPonte** — reaproveita a conexão de banco para o evento do site.
- **EssentialsPlus** — convive (dependência só de ordem de carga).

**Recomendados**
- ImperiumSorte e ImperiumForja (economia de itens raros), Better LootBox (caixas das chaves).

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.3.3+) e `ImperiumTesouros-1.2.2.jar` em `mods/`.
3. (Opcional) Instale ImperiumEssentials 1.4.2+ e Better LootBox; crie as caixas `comum`, `rara`, `epica`, `lendaria` ou troque os nomes no config.
4. Suba o servidor, ajuste `config.json` e confira o equilíbrio com `/tesourosadm testar masmorras`.
5. `/tesourosadm recarregar`.

**Importante:** só vale para áreas geradas **depois** da instalação — baús já enchidos antes não têm mais droplist. Masmorras e portais (instâncias novas) valem desde o primeiro dia.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto), copiados para `mods/ImperiumHub_ImperiumTesouros/idiomas/`. `pt-BR` é o padrão. **O `en-US` desta versão é parcial:** as telas estão em inglês, mas as mensagens do tesouro no chat (achado, anúncio, `/tesouros info`), os nomes das regiões e as descrições dos comandos ainda estão em português — traduza essas chaves no `en-US.lang` e use `/tesourosadm recarregar`. Cada jogador vê no idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor). Novos idiomas (ex.: `es-ES.lang`) entram pelo esquema central de idiomas do ImperiumCore. As linhas de diagnóstico do `status` e do `testar` são só em português.

## Auditoria e logs
Os tesouros gravam na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do Reino › Equipe):
- `bau.tesouro.abrir` — cada abertura de baú natural anotado: quem, mundo e posição, droplist, região, conteúdo resumido e o resultado.
- `item.tesouro.premio`, `dinheiro.tesouro.premio` e `item.tesouro.chave` — cada entrega, onde os itens foram parar (baú, inventário ou chão), o teto que cortou e o desfecho.
- Ações da equipe (`admin.*`, `bau.tesouro.anotar`, `bau.tesouro.gerar`), `bau.tesouro.podar`, `tesouro.dia.fechar` e `operacao.retomar`.

**Nada entregue em dobro.** Cada tesouro é uma operação única com id determinístico ligado ao baú (um por baú natural; no baú pessoal do Endgame, um por jogador e por ciclo). A prova fica em `dados/operacoes.json` (troca atômica). Se o servidor cair no meio, na volta: entregue → concluída; sem prova → **pendente para a equipe** em `/auditoria` › Operações (nunca repetida nem desfeita sozinha).

**Economia conferida.** O plugin confere quem é o dono do `/money`; só com o ImperiumEssentials 1.4.2+ o crédito roda, com `op=` derivado da operação. Recusa clara da economia → nada creditado e a operação é desfeita; resposta incerta → pendente para a equipe. Chaves e comandos extras nunca são repetidos.

**Modo seguro.** Se o diário da auditoria parar de gravar, nada que cria valor acontece: o tesouro do baú fica guardado (o baú continua valendo), simulação e `gerarbau` são recusados.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumTesouros/AAAA-MM-DD.jsonl`; o `tesouros.log` do plugin é um diário legível com o id de cada operação.

**O que não é registrado:** saldo antes/depois da carteira (a economia por console não informa); a anotação automática de cada baú durante a geração do mapa; o que o jogador faz depois com os itens.

## Perguntas frequentes
- **Abri um baú e não veio tesouro.** É uma chance (5% a 14% conforme a região), e só o primeiro a abrir o baú concorre.
- **O baú que eu coloquei nunca dá tesouro.** Baú de jogador nunca entra; só baús naturais.
- **Em áreas antigas do mapa não aparece nada.** Só vale em áreas geradas depois da instalação.
- **Ganhei um item em vez de dinheiro.** Um teto diário (seu ou do servidor) foi atingido.
- **Como confiro se os baús estão sendo detectados?** `/tesourosadm status` (linha Diagnóstico) e `/tesourosadm contar <mundo>`.

## Histórico de versões
- **1.2.4** (23/12/2026) — banco OPCIONAL de verdade, centralizado no ImperiumCore 1.4.3 (exige Core 1.4.3+): chave `banco.ligado` (padrão de fábrica `false`; config antigo migra sozinho mantendo o que já usava) e nada do servidor de origem nos textos/padrões.
- **1.2.2** (23/12/2026) — `config.json` editável pela tela de Configurações do ImperiumCore 1.4+; resposta da economia em três estados (só recusa explícita desfaz).
- **1.2.1** (23/12/2026) — revisão de segurança: um tesouro por baú natural (e por ciclo no baú pessoal do Endgame), economia conferida, respostas incertas pendentes para a equipe, nome atual nos comandos.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore 1.3, operação única em todo tesouro, modo seguro, idioma de cada jogador.
- **1.1.0** (23/12/2026) — telas no molde padrão, painel de ADM em tela, entrada no Menu do Reino.
- **1.0.2** (22/12/2026) — espelho opcional no banco (`tesouros_espelho`).
- **1.0.1** (22/12/2026) — ajuda dos comandos em português.
- **1.0.0** (22/12/2026) — primeira versão: tesouros por região nos baús naturais, kits, limites e anúncio.

## Licença
Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
