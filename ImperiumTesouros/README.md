![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumTesouros-1.2.5)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumtesouros)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumTesouros — tesouros extras nos baús naturais de estruturas e masmorras

> Versão 1.2.5 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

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
| `banco.ligado` | `false` | Liga o banco opcional (veja "Banco de dados") |
| `banco` | vazio | Conexão MariaDB/MySQL opcional (`host`, `porta`, `base`, `usuario`, `senha`), só para o evento |
| `usarBancoDaPonte` | `true` | Com `banco` vazio, reaproveita uma conexão compartilhada de outro plugin ImperiumHub, se houver; sem ela, nada muda |
| `permitirTestes` | `false` | Libera `simular`, `anotar`, `gerarbau`, `carregar` (só para testar; deixe `false`) |

Os valores de dinheiro padrão (prêmios de 150 a 2500 por baú, tetos diários) e as chaves `comum/rara/epica/lendaria` são só um ponto de partida — ajuste à sua economia e às caixas que você criou no Better LootBox.

Dados: `dados/baus-anotados.txt`, `dados/baus-pessoais.txt`, `dados/limites.json`, `dados/operacoes.json` e `tesouros.log`. Recarregar: `/tesourosadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`), com conferência pela própria classe de config, cópia `.bak`, recarga automática e registro na auditoria. Regiões e kits (listas de objetos) aparecem só para leitura; a conexão do banco nunca aparece; comandos de prêmio só mudam com `imperiumcore.config.comandos`. As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/tesourosadm recarregar`.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos no `config.json` pela chave `banco.ligado`:
- **Sem banco — `"banco": { "ligado": false }` (padrão de fábrica):** tudo funciona só com os arquivos de `dados/`: sorteio, prêmios,
  limites, telas, anúncio no jogo, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar.
- **Com banco — `"ligado": true` e a conexão preenchida em `banco` (`host`, `porta`, `base`, `usuario`, `senha`):** além de tudo isso,
  cada achado raro anunciado (com `eventoNoSite: true`) também é gravado no banco MariaDB/MySQL, para um site ou painel mostrar. O
  evento vai para a tabela `ponte_evento` (colunas `tipo`, `uuid`, `nick`, `dados`, `publico`; tipo `TESOURO`). O plugin **não cria**
  essa tabela (crie-a com o exemplo `evento.sql` do pacote de download): se ela não existir, o aviso sai
  uma vez no log e os raros ficam só no anúncio do jogo. Os arquivos continuam sendo a
  fonte da verdade; banco fora do ar = o jogo segue e o evento é tentado de novo.
- **Atualizando de uma versão anterior:** sem a chave no `config.json`, o plugin decide uma vez na partida — liga se já havia conexão,
  senão desliga — e grava o valor no arquivo. Nada muda para quem já usava banco.
- A conexão fica só no arquivo: a tela de Configurações esconde o bloco `banco` inteiro (tem senha).

**Espelho dos limites (independente do `banco.ligado`):** o ImperiumCore pode copiar os limites do dia (por jogador e do servidor) para a
tabela `tesouros_espelho`; os baús anotados ficam de fora de propósito. Só o que mudou é gravado; banco fora → a pendência é reenviada
quando ele voltar. Para ligar, crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true`, `"segundos"` e o bloco `"banco"`
(`host`, `porta`, `base`, `usuario`, `senha`). Sem esse arquivo, fica só no disco. O plugin não cria a tabela: crie-a com este esquema:

```sql
CREATE TABLE IF NOT EXISTS tesouros_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Para desligar o espelho: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.4.3+** (banco opcional e tela de Configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — paga os prêmios `dinheiro:` com prova de operação (`money add … op=`); com ele, aparece no Menu do Reino (Aventura e eventos › Tesouros do Reino) e a tela ganha **Voltar ao menu**. Sem ele, o `/money` não roda e o tesouro em dinheiro não sai (nunca em dobro).
- **Better LootBox** — prêmios `chave:` (`comandoChave`).
- **YUNG's HyDungeons, MajorDungeons, Endgame&QoL** — baús das masmorras entram na região `masmorras`; baús pessoais "shared loot" do Endgame valem uma vez por jogador.
- **EssentialsPlus** — convive (dependência só de ordem de carga).

**Recomendados**
- ImperiumSorte e ImperiumForja (economia de itens raros), Better LootBox (caixas das chaves).

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: o tesouro em dinheiro não sai (fica registrado como não entregue). Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.4.3+) e `ImperiumTesouros-1.2.4.jar` em `mods/`.
3. (Opcional) Instale ImperiumEssentials 1.4.2+ e Better LootBox; crie as caixas `comum`, `rara`, `epica`, `lendaria` ou troque os nomes no config.
4. Suba o servidor, ajuste `config.json` e confira o equilíbrio com `/tesourosadm testar masmorras`.
5. `/tesourosadm recarregar`.

**Importante:** só vale para áreas geradas **depois** da instalação — baús já enchidos antes não têm mais droplist. Masmorras e portais (instâncias novas) valem desde o primeiro dia.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto), copiados para `mods/ImperiumHub_ImperiumTesouros/idiomas/`. `pt-BR` é o padrão e `en-US` vem completo (telas, mensagens no chat, nomes das regiões e descrições dos comandos); para mudar um texto, edite a cópia e use `/tesourosadm recarregar`. Cada jogador vê no idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor). Novos idiomas (ex.: `es-ES.lang`) entram pelo esquema central de idiomas do ImperiumCore. As respostas de `testar`, `contar` e `carregar` seguem o idioma de quem pede; as linhas de diagnóstico do `status` são só em português.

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
- **1.2.5** (23/12/2026) — valores na moeda do servidor (símbolo do ImperiumCore 1.4.4+; com Core antigo, "$"); `/tesourosadm status` e `recarregar` no idioma de quem pede (pt-BR e en-US).
- **1.2.4** (23/12/2026) — banco opcional pela chave `banco.ligado` do ImperiumCore 1.4.3 (exige Core 1.4.3+): padrão de fábrica `false`; config antigo migra sozinho mantendo o que já usava.
- **1.2.3** (23/12/2026) — `en-US` completo; respostas de `testar`, `contar` e `carregar` no idioma de quem pede; primeira versão do `banco.ligado`.
- **1.2.2** (23/12/2026) — `config.json` editável pela tela de Configurações do ImperiumCore 1.4+; resposta da economia em três estados (só recusa explícita desfaz).
- **1.2.1** (23/12/2026) — revisão de segurança: um tesouro por baú natural (e por ciclo no baú pessoal do Endgame), economia conferida, respostas incertas pendentes para a equipe, nome atual nos comandos.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore 1.3, operação única em todo tesouro, modo seguro, idioma de cada jogador.
- **1.1.0** (23/12/2026) — telas no molde padrão, painel de ADM em tela, entrada no Menu do Reino.
- **1.0.2** (22/12/2026) — espelho opcional no banco (`tesouros_espelho`).
- **1.0.1** (22/12/2026) — ajuda dos comandos em português.
- **1.0.0** (22/12/2026) — primeira versão: tesouros por região nos baús naturais, kits, limites e anúncio.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.md) | Masmorra sem fim e caçada às criaturas de elite. |
| <img src="../ImperiumHistoria/icone.png" alt="" width="32"> | [ImperiumHistoria](../ImperiumHistoria/README.md) | História com NPCs, guilda e ofícios. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.md) | Chefe cooperativo em hora marcada. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.md) | Blocos da sorte. |
