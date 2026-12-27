![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumSorte-1.2.4)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumsorte)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumSorte — Blocos da Sorte com prêmios, pegadinhas e teto anti-abuso

> Versão 1.2.4 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Adiciona dois blocos com arte própria: o **Bloco da Sorte** (esmeralda) e o **Bloco da Sorte Real** (veludo com coroa). Ao quebrar, o bloco sorteia um evento: dinheiro, chaves de caixas, itens, chuva de prêmios em volta, outro bloco da sorte, efeitos bons — ou pegadinhas, como criaturas que saem do bloco, veneno, raízes nos pés ou um "diamante" que era só pedra pintada. Nenhum evento quebra construções.

O jogador acha o Bloco da Sorte comum ao minerar minério natural (0,4% por minério, até 3 por dia). A equipe também pode entregar blocos por comando ou pela tela, e outros plugins (missões, tesouros, caixas) podem usá-los como prêmio.

Tudo tem teto: por jogador e por servidor, por dia. Passou do teto de dinheiro ou chaves, o prêmio vira itens; passou do limite de blocos, o bloco volta para o inventário. O prêmio só sai se o bloco sumiu de verdade — proteção de terreno é respeitada e não há prêmio duplicado.

## Recursos
- 2 tipos de bloco com textura, ícone e luz própria incluídos no jar (asset pack); quebram fácil com a mão.
- Tabela de eventos por tipo (24 no comum, 20 no real), com peso, sorte (BOM/NEUTRO/RUIM), anúncio e lista de ações.
- Ações: `dinheiro:`, `chave:`, `item:`, `chuva:`, `bloco:`, `criatura:`, `efeito:`, `particula:`, `mensagem:`, `comando:`.
- Item, efeito ou criatura que não existir no servidor sai do sorteio na partida (avisado no log e no `/sorteadm status`).
- Achado ao minerar minério natural (minério colocado por jogador não conta).
- Tetos diários por jogador e por servidor; limite de criaturas por evento.
- Mundos onde o bloco não sorteia (ex.: minijogos).
- Simulador para equilibrar a economia: `/sorteadm testar` sorteia milhares de blocos sem entregar nada e mostra a média.
- Tela para o jogador e painel de administração em tela.
- Auditoria central com operação única: nenhum prêmio sai em dobro.

## Telas
- **Blocos da Sorte** (`/sorte`, ou Menu do Reino › Aventura › Blocos da Sorte): o que são os Blocos da Sorte, onde achar, os tipos e quantos você ainda pode abrir hoje (barra).
- **Sorte (admin)** (`/sorteadm`, ou Menu do Reino › Equipe › Sorte (admin), com `imperiumsorte.admin`): estado, recarregar, testar 10 mil blocos de um tipo, dar blocos a um jogador e zerar os limites dele (com confirmação); simular só com `permitirTestes`. O jogador é escolhido numa lista dos que estão online.

Todas as telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. Ação que mexe em outro jogador pede **confirmação** na própria tela, e a confirmação executa exatamente o que mostrou. A tela usa o idioma do jogo de quem vê. As permissões são as mesmas dos comandos — a tela nunca libera mais. O console continua recebendo texto.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/sorte` | `/sorte` | Abre a tela dos Blocos da Sorte (no console, mostra o texto) | livre | Tela |
| `/sorte info` | `/sorte info` | O que é o bloco, onde achar e quanto você ainda abre hoje | livre | Chat |

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/sorteadm` | `/sorteadm` | Abre a aba Admin da tela (no console, o estado) | `imperiumsorte.admin` | Tela |
| `/sorteadm status` | `/sorteadm status` | Resumo do plugin e do dia | `imperiumsorte.admin` | Chat |
| `/sorteadm recarregar` | `/sorteadm recarregar` | Relê config e idiomas | `imperiumsorte.admin` | Chat |
| `/sorteadm testar` | `/sorteadm testar <comum\|real> [--blocos=N]` | Simula N blocos (padrão 10000; 100–1.000.000) e mostra médias — não entrega nada | `imperiumsorte.admin` | Chat |
| `/sorteadm dar` | `/sorteadm dar <comum\|real> <nick> <qtd>` | Dá blocos a um jogador online (1–64) | `imperiumsorte.admin` | Chat |
| `/sorteadm simular` | `/sorteadm simular <comum\|real> <nick>` | Abre um bloco para o jogador sem bloco no mundo (só com `permitirTestes`) | `imperiumsorte.admin` | Chat |
| `/sorteadm limpar` | `/sorteadm limpar <nick>` | Zera os limites de hoje do jogador (online) | `imperiumsorte.admin` | Chat |

Os tipos (`comum`, `real`) viram subcomandos a partir do config; tipo novo aparece no Tab depois de reiniciar. O console pode usar todo o `/sorteadm`.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumsorte.admin` | Administração | `/sorteadm` (tela e todos os subcomandos) e a entrada Sorte (admin) no Menu do Reino |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (vanish do EssentialsPlus) nas listas de escolha e nas sugestões de nick |

Quebrar e abrir os blocos e o `/sorte` não exigem permissão.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumSorte/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor para as mensagens |
| `prefixo` | `&8[&6Sorte&8] &r` | Prefixo do chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso da virada do dia (troque para o do seu servidor) |
| `limites.blocosJogadorDia` | `24` | Blocos que sorteiam por jogador/dia (0 = sem limite) |
| `limites.dinheiroJogadorDia` | `12000` | Teto de dinheiro por jogador/dia |
| `limites.dinheiroServidorDia` | `200000` | Teto de dinheiro do servidor/dia |
| `limites.chavesJogadorDia` | `4` | Teto de chaves por jogador/dia |
| `limites.chavesServidorDia` | `50` | Teto de chaves do servidor/dia |
| `limites.criaturasPorEvento` | `4` | Criaturas vivas por jogador ao mesmo tempo |
| `tipos` | `comum` e `real` | Tipos de bloco: `item`, `nome` e `eventos[]` (`id`, `nome`, `sorte`, `peso`, `anunciar`, `acoes[]`) — 24 eventos no comum, 20 no real |
| `achadoMinerando.ligado` | `true` | Liga o achado ao minerar |
| `achadoMinerando.chance` | `0.004` | Chance por minério (máx. 0,2) |
| `achadoMinerando.blocos` | `^Ore_.*` | Regex dos blocos que contam |
| `achadoMinerando.tipo` | `comum` | Tipo achado |
| `achadoMinerando.maxJogadorDia` | `3` | Máximo achado por jogador/dia |
| `nomesItens` | ids → nomes | Nome dos itens no chat |
| `nomesChaves` | `comum`, `rara`, `epica`, `lendaria` | Nome das chaves no chat |
| `comandoDinheiro` | `money add {nick} {valor}` | Comando de console que paga o dinheiro |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Comando de console que dá a chave |
| `segundosPorComando` | `10` | Espera máxima de cada comando |
| `mundosBloqueados` | `["minijogos.*"]` | Regex de mundos onde não sorteia (o bloco volta) |
| `permitirTestes` | `false` | Libera `/sorteadm simular` (só para testar; deixe `false`) |

Os eventos padrão citam itens do jogo e alguns de mods (fichas de XP, montarias); o que não existir no servidor sai do sorteio sozinho. As ações `dinheiro:` e `chave:` não saem do sorteio: dependem dos comandos acima (veja "Compatibilidade").

Dados: `mods/ImperiumHub_ImperiumSorte/dados/limites.json` (contadores do dia), `dados/quebras.json` (contador de quebras usado nas operações únicas) e `sorte.log` (diário legível).
Recarregar: `/sorteadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
O ImperiumSorte registra a sua classe de config no painel do ImperiumCore. Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pela faixa da classe de config e pelo `normalizar()`, o arquivo anterior vira `.bak`, o plugin recarrega na hora (se a recarga falhar, o arquivo anterior volta) e a troca vai para a auditoria. `comandoDinheiro` e `comandoChave` rodam comando de console e só podem ser trocados por quem também tem `imperiumcore.config.comandos`; `tipos`, `nomesItens` e `nomesChaves` aparecem só para leitura; a trava `permitirTestes` não aparece na tela.

As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree imperiumsorte`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/sorteadm recarregar` (o plugin funciona igual e só avisa no log que a tela não está disponível).

## Banco de dados (opcional)
O ImperiumSorte funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos JSON e no `sorte.log`; a auditoria fica no diário local do ImperiumCore. Todas as funções funcionam.
- **Com banco MariaDB/MySQL:** o plugin copia (espelha) os contadores para a tabela `sorte_espelho` — útil para sites, painéis e backup. O que vai: `jogador_dia` (blocos, dinheiro e chaves do dia por jogador) e `limites` (totais do servidor). O **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do banco. Só o que mudou é gravado; o que sumiu do arquivo é apagado do banco. Banco fora: o jogo segue e a pendência é reenviada sozinha quando o banco volta.

O espelho **só liga** se existir o arquivo `mods/ImperiumHub_ImperiumCore/espelho.json` com os dados da conexão (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Sem esse arquivo, fica só no disco. O plugin não cria a tabela: crie-a no seu banco com este esquema:

```sql
CREATE TABLE IF NOT EXISTS sorte_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Para desligar: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para o painel de configurações). Blocos, ícones e texturas vão dentro do jar.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — dono do `/money`: só com ele os prêmios `dinheiro:` são pagos (o comando leva uma referência única, então o mesmo prêmio nunca é creditado duas vezes). Também põe a tela no Menu do Reino (categoria Aventura; a parte de admin em Equipe) com **Voltar ao menu**. Sem ele, ou com o `/money` de outro plugin, o prêmio em dinheiro **não é pago** (fica registrado como não entregue): tire as ações `dinheiro:` dos eventos ou troque `comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição).
- **Better LootBox** — dá as chaves das ações `chave:` pelo `lootbox givekey` (caixas padrão `comum`, `rara`, `epica`, `lendaria` — crie-as ou troque nos eventos). Sem ele, a chave não é entregue (registrada como não entregue).
- **EssentialsPlus** — jogadores invisíveis (`/vanish`) não aparecem nas listas de escolha nem nas sugestões de nick para quem não tem `imperium.ver-invisiveis`.
- **SimpleClaims** (ou qualquer proteção que cancele a quebra) — o prêmio só sai se o bloco sumiu de verdade.
- **ImperiumTesouros** e **ImperiumMissoes** — podem entregar blocos da sorte como prêmio.

**Recomendados**
- **ImperiumTesouros** e **ImperiumForja** — outros sistemas de recompensa que combinam com os blocos.
- **LuckPerms** — para dar `imperiumsorte.admin` à equipe.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: o prêmio em dinheiro não é pago (fica registrado como não entregue). Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

## Instalação
1. Pare o servidor.
2. Coloque o jar do ImperiumCore (1.3.3+) e o do ImperiumSorte em `mods/`.
3. (Opcional) Instale o ImperiumEssentials 1.4.2+ (dinheiro) e o Better LootBox (chaves); crie as caixas usadas nas ações `chave:` ou troque-as no config.
4. Suba o servidor (a pasta `mods/ImperiumHub_ImperiumSorte/` é criada com o `config.json`); confira no log se alguma ação saiu do sorteio.
5. Ajuste limites, eventos e `fusoHorario`; confira o equilíbrio com `/sorteadm testar comum`.
6. Dê `imperiumsorte.admin` à equipe e rode `/sorteadm recarregar`.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` vem completo. Telas, respostas dos comandos, avisos de prêmio e o anúncio para todos seguem o idioma do jogo de cada jogador, pelo ImperiumCore (pt → pt-BR, en → en-US, outro idioma que tenha arquivo em `idiomas/` → ele; senão o padrão do servidor). Chave que faltar cai no padrão. Para traduzir para outro idioma:
1. `/imperiumcore idioma exportar ImperiumSorte` → grava `idiomas/_modelo.lang` com todas as chaves;
2. copie para `mods/ImperiumHub_ImperiumSorte/idiomas/<codigo>.lang` (ex.: `es-ES.lang`) e traduza depois do `=`, mantendo os `{{marcadores}}` e os códigos de cor `&`;
3. `/imperiumcore idioma conferir ImperiumSorte <codigo>` (chaves faltando/sobrando, marcadores diferentes) e reinicie.

As descrições dos comandos no `/help` ficam só em pt-BR/en-US (estão no jar). Os nomes dos eventos, itens e chaves mostrados vêm do config (`tipos`, `nomesItens`, `nomesChaves`).

## Auditoria e logs
O Sorte grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes e, se houver banco, cópia nele; consulta em `/auditoria`, Menu do Reino › Equipe):
- `bloco.sorte.abrir` — quem quebrou, **mundo e posição** do bloco, tipo, evento sorteado (bom/neutro/ruim), prêmio resumido e corte pelo teto; recusas com motivo (limite diário, mundo bloqueado, saiu antes, modo seguro — com a quebra **cancelada**). Simulações (`/sorteadm simular`) saem marcadas como simuladas.
- `item.sorte.premio` (itens no inventário + chuva em volta, pilhas que caíram no chão), `dinheiro.sorte.premio` (valor), `item.sorte.chave` (caixa e quantidade), `comando.sorte.premio` (comando extra do evento), `item.sorte.devolver` (bloco devolvido por limite/mundo bloqueado), `item.sorte.achado` (achado ao minerar, com o minério e a posição), `criatura.sorte.surpresa` (criaturas e efeitos).
- ADM: `item.sorte.admin-dar`, `admin.sorte.limpar` (contadores antes/depois), `admin.sorte.testar`, `admin.sorte.simular`, recarregar, abrir o painel e a retomada depois de uma queda.

**Nada entregue em dobro.** Cada parte do prêmio (itens, dinheiro, cada chave, cada comando extra, devolução, achado, "dar" da equipe) é uma **operação única** do Core, com id ligado ao bloco e ao número da quebra (gravado em disco **antes** da reserva). A reserva fica "pendente" antes de entregar e "concluída" depois: clique duplo, dois admins ou reinício no meio → "pedido já registrado". Erro, tempo estourado ou resposta ambígua → a parte fica **pendente para a equipe** em `/auditoria` › Operações — nunca repetida nem desfeita sozinha. Erro ao pôr itens no inventário nunca manda a mesma pilha ao chão de novo.

**Dinheiro sem duplicar.** O `/money` do ImperiumEssentials 1.4.2+ recebe a referência da operação: sem resposta a tempo, repete até 2 vezes com a **mesma** referência (seguro); recusa clara → nada creditado e a parte fica pendente para a equipe. Chaves e comandos extras (sem referência) nunca são repetidos.

**Modo seguro.** Se o diário da auditoria parar de gravar (ou o contador de quebras estiver ilegível), o Bloco da Sorte **não quebra** (a quebra é cancelada, o bloco fica no lugar) e nada com valor é entregue: prêmio, devolução, achado minerando, "dar" da equipe e simular são recusados com aviso no idioma do jogador. Consultas, `/sorte`, status e testar (só conta) continuam.

**Log técnico.** Avisos e erros vão para `mods/ImperiumHub_ImperiumCore/logs/ImperiumSorte/AAAA-MM-DD.jsonl` com o id da operação como correlação; falhas tratadas nunca são engolidas. O `sorte.log` legível continua. O botão de tela é registrado como o admin que o apertou.

**Limites honestos:**
- Dinheiro e chaves são pagos por **comando de console** de outro plugin: registramos valor e comando, mas **não** o saldo antes/depois, e "comando terminou sem erro" é o máximo que o Hytale informa.
- Itens de prêmio **não** recebem marca de origem (são itens comuns que precisam empilhar); o id da operação fica na auditoria.
- Quem pega os itens que caíram no chão (inventário cheio / chuva) não é registrado; itens no chão dependem do salvamento do mundo (10 s).
- Se o jogador sair entre a quebra e a entrega, a parte de itens não é entregue (fica "desfeita", com o sorteio registrado para a equipe compensar).
- Depois de uma queda, o que ficou no meio fica pendente para a equipe (o Sorte não tem prova própria da entrega).

## Perguntas frequentes
**Quebrei o bloco e ele voltou para o inventário.** Você atingiu o limite diário de blocos, ou está num mundo bloqueado.

**O Bloco da Sorte não quebra e aparece "registro de auditoria indisponível".** É o modo seguro: sem registro, nenhum prêmio sai — o bloco fica no lugar até o registro voltar.

**Apareceu "parte do prêmio ficou em conferência".** A entrega não confirmou (erro ou tempo estourado); a equipe vê em `/auditoria` › Operações e decide — nada é entregue duas vezes.

**Ganhei lingotes em vez de dinheiro.** O teto diário (seu ou do servidor) foi atingido; o prêmio vira itens.

**O prêmio em dinheiro não chegou.** O `/money` do servidor não é do ImperiumEssentials 1.4.2+; veja o log (`economia.indisponivel`) e a seção "Compatibilidade".

**Quebrei num terreno protegido e nada aconteceu.** O prêmio só sai se o bloco realmente sumiu; a proteção foi respeitada.

**Como sei se a tabela está equilibrada?** `/sorteadm testar <tipo> --blocos=50000` mostra a média de dinheiro, chaves e a parte boa/ruim.

**Posso criar um terceiro tipo?** Sim, em `tipos`, desde que exista um item/bloco com o id informado; reinicie para o Tab mostrar.

**Que símbolo de moeda aparece?** Desde a 1.2.4, o do ImperiumCore 1.4.4+ (`moeda.simbolo` do Core → `economia.simbolo` do ImperiumEssentials → VaultUnlocked → "$").

## Histórico de versões
- **1.2.4** (23/12/2026) — valores na moeda do servidor (símbolo do ImperiumCore 1.4.4+; com Core antigo, "$"); `/sorteadm status`, `recarregar` e `testar` no idioma de quem pede (pt-BR e en-US).
- **1.2.3** (23/12/2026) — descrição do plugin revisada (sem mudança de funcionamento).
- **1.2.2** (23/12/2026) — opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- **1.2.1** (23/12/2026) — revisão de segurança: erro ao pôr itens nunca solta a mesma pilha no chão, `/money` só do ImperiumEssentials 1.4.2+ com referência única, pedidos da equipe sem duplicar, ator real do botão de tela.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore 1.3, operação única em todo prêmio, modo seguro (o bloco não quebra sem registro), idioma de cada jogador (inclusive no anúncio), en-US completo e log técnico.
- **1.1.0** (23/12/2026) — telas no molde padrão, painel de ADM em tela, entrada no Menu do Reino, escolha de jogador numa lista.
- **1.0.2** (22/12/2026) — espelho opcional dos dados em banco MariaDB/MySQL.
- **1.0.1** (22/12/2026) — revisão de segurança independente.
- **1.0.0** (22/12/2026) — primeira versão: Bloco da Sorte e Bloco da Sorte Real, eventos, tetos e achado ao minerar.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.md) | Masmorra sem fim e caçada às criaturas de elite. |
| <img src="../ImperiumFrascos/icone.png" alt="" width="32"> | [ImperiumFrascos](../ImperiumFrascos/README.md) | Guarda e transfere XP entre habilidades (MMOSkillTree). |
| <img src="../ImperiumGeradores/icone.png" alt="" width="32"> | [ImperiumGeradores](../ImperiumGeradores/README.md) | Geradores de drops de criaturas, sem lag. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.md) | Baú que vende sozinho pelo preço da loja. |
| <img src="../ImperiumTesouros/icone.png" alt="" width="32"> | [ImperiumTesouros](../ImperiumTesouros/README.md) | Tesouros extras nos baús do mundo. |
