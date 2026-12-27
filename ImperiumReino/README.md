![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumReino-1.1.1)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumreino)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumReino — Chegada ao Reino, Capital viva, hologramas ao vivo e Guia do Reino em tela própria

> Versão 1.1.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Deixa o servidor "vivo" desde o primeiro minuto.

- **Chegada ao Reino:** na primeira entrada, o jogador vê o título "Bem-vindo ao Reino, {nick}!", ouve um som, recebe no chat o
  comando que leva à Capital e a **Carta do Rei** abre sozinha (uma aba do Guia com botões como Ir à Capital, Menu do Reino e Começar a
  história). Na primeira visita ao mundo da Capital aparece o título "CAPITAL DO REINO". Cada coisa acontece uma vez por jogador.
- **Capital viva:** pontos fixos que soltam partículas (fumaça na fundição, brasas na ferraria, brilho no portal…), só quando há
  jogador por perto.
- **Hologramas:** textos flutuantes coloridos, uma cor por linha, com dados que mudam sozinhos: jogadores online, hora, os mais ricos,
  a galeria dos ranks, quem mais jogou no dia, na semana ou no mês e o **mural da coroação** (Top do Reino e o último coroado, com o
  ImperiumTempo). Eles **não são gravados no mundo**: reiniciar o servidor nunca deixa holograma duplicado nem perdido.
- **Guia do Reino** (`/menu`, apelido `/reino`): tela com abas (Carta do Rei, Início com o perfil do jogador, Viajar, Lojas, Kits e
  caixas, Ranking e Ajuda). Abas e botões vêm do `config.json`; cada botão pode rodar um comando como o jogador, teleportar para um
  destino, trocar de aba ou mandar um link. Um botão só aparece se o jogador tem a permissão dele **e** se o comando existe no
  servidor: plugin ausente, botão some sozinho.

## Recursos
- Boas-vindas na 1ª entrada (título, som, mensagem e Carta do Rei) e título na 1ª visita à Capital, uma vez por jogador.
- Partículas fixas em pontos escolhidos, só com jogador a até `raio` blocos (vazio de fábrica).
- Hologramas leves: entidades invisíveis só com o nome flutuante, não gravadas no mundo e intocáveis; nascem quando o trecho do mapa
  está ativo (sem cópias). Só a linha que mudou é reenviada; os rankings são lidos fora da thread do mundo.
- Marcadores: `{online}`, `{conhecidos}`, `{hora}`, `{riqueza_N_nick}`/`{riqueza_N_valor}`, `{rank_N_nick}`/`{rank_N_rank}`,
  `{tempo_dia|semana|mes|total_N_nick}`/`{tempo_..._N_tempo}`, `{reino_N_nick}`/`{reino_N_pontos}`, `{coroado_nick}`/`{coroado_pontos}`
  (N = 1 até `dados.tamanho`).
- Equipe (grupos do LuckPerms) e nicks escolhidos ficam fora dos rankings.
- Tela com abas configuráveis e ações `comando:`, `ir:`, `aba:`, `link:`; botão sem permissão ou de plugin ausente não aparece.
- Teleporte próprio para destinos do config, com espera entre usos (a equipe não espera).
- Editor de hologramas em jogo (`/holograma`) e diagnóstico de linhas órfãs (`varrer`/`limpar`).
- Todas as opções do `config.json` e do `hologramas.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- **Guia do Reino** — `/menu` (ou `/reino`), `/menu <aba>`: abas Carta do Rei, Início (perfil + atalhos), Viajar, Lojas, Kits e caixas,
  Ranking (mais ricos, galeria dos ranks e mais dedicados da semana) e Ajuda. Tudo editável no `config.json`.
- **Carta do Rei** — `/menu carta`; abre sozinha na 1ª entrada (`chegada.abrirCarta`).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Outros mods › Guia do Reino**.

O Guia mostra no topo o perfil do jogador (rank, saldo, posição no ranking), as abas e o botão **Fechar**. Cada botão roda o mesmo
comando que o jogador digitaria, com as permissões dele, e nunca libera mais do que isso.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /menu (apelido `/reino`) | `/menu` | Abre o Guia do Reino na primeira aba (no console, imprime os rankings) | livre | Tela |
| \<aba\> | `/menu <carta\|inicio\|viajar\|lojas\|kits\|ranking\|ajuda>` | Abre direto na aba (as abas vêm do config) | livre | Tela |

Os apelidos do `/menu` são configuráveis em `menu.apelidos` (`menu` em si não pode ser apelido).

### Administração (`imperiumreino.admin`; o console pode tudo)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| lista | `/holograma lista` | Lista os hologramas e as linhas visíveis | `imperiumreino.admin` | Chat |
| ver | `/holograma ver <id>` | Mostra as linhas de um holograma e o texto atual | `imperiumreino.admin` | Chat |
| criar | `/holograma criar <id> <texto>` | Cria um holograma onde você está, com a 1ª linha | `imperiumreino.admin` | Chat |
| linha | `/holograma linha <id> <n> <texto>` | Troca a linha n (n maior que o total acrescenta no fim) | `imperiumreino.admin` | Chat |
| tirar | `/holograma tirar <id> <n>` | Remove a linha n | `imperiumreino.admin` | Chat |
| apagar | `/holograma apagar <id>` | Apaga o holograma | `imperiumreino.admin` | Chat |
| ligar / desligar | `/holograma ligar <id>` · `/holograma desligar <id>` | Mostra ou esconde sem apagar | `imperiumreino.admin` | Chat |
| aqui | `/holograma aqui <id>` | Move o holograma para onde você está | `imperiumreino.admin` | Chat |
| varrer | `/holograma varrer` | Conta as linhas de holograma no mundo (do plugin × órfãs) | `imperiumreino.admin` | Chat |
| limpar | `/holograma limpar` | Apaga as linhas órfãs | `imperiumreino.admin` | Chat |
| recarregar | `/holograma recarregar` | Relê `config.json` e `hologramas.json` | `imperiumreino.admin` | Chat |
| status | `/reinoadm status` | Situação dos rankings, hologramas e menu | `imperiumreino.admin` | Chat |
| recarregar | `/reinoadm recarregar` | Relê config, textos e hologramas | `imperiumreino.admin` | Chat |
| dados | `/reinoadm dados` | Relê os rankings agora | `imperiumreino.admin` | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumreino.admin` | Administradores | `/holograma`, `/reinoadm` e teleporte do menu sem espera |

Além desse nó, **você escolhe** permissões por botão (`menu.abas[].itens[].permissao`) e por destino (`destinos.<id>.permissao`): vazio
= todos veem; preenchido = só quem tem aquele nó vê o botão/destino.

## Configuração
Pasta: `mods/ImperiumHub_ImperiumReino/` — `config.json` (abaixo) e `hologramas.json`. Recarregar: `/reinoadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&6[Reino] &r` | Prefixo das mensagens |
| `chegada.ligada` | `true` | Liga as boas-vindas da 1ª entrada e o título da 1ª visita à Capital |
| `chegada.segundosAposEntrar` | `4` | Espera depois de entrar, para o jogador ver o mundo antes do título (1–60) |
| `chegada.som` | `SFX_Discovery_Z1_Medium` | Som das boas-vindas e da Capital (id de som do jogo; vazio = sem) |
| `chegada.abaCarta` | `carta` | Aba do `/menu` com a Carta do Rei (vazio = sem carta) |
| `chegada.abrirCarta` | `true` | Abrir a Carta sozinha na 1ª entrada (false = só avisa no chat) |
| `chegada.comandoCapital` | `spawn` | Comando que leva à Capital (aparece na mensagem de boas-vindas) |
| `chegada.mundoCapital` | vazio | Nome do mundo da Capital (título "CAPITAL DO REINO" na 1ª visita; vazio = sem) |
| `enfeites.ligado` | `true` | Liga as partículas fixas |
| `enfeites.segundos` | `4` | De quanto em quanto tempo cada ponto solta a partícula (1–120) |
| `enfeites.raio` | `40` | Só solta se houver jogador a até tantos blocos (4–128) |
| `enfeites.pontos` | vazio | Lista de pontos: `nome`, `mundo`, `x`, `y`, `z`, `particula` (id de partícula do jogo, ex.: `Embers`, `Fire_Furnace_On`, `MagicPortal`, `Fireflies_GS`) |
| `dados.segundos` | `120` | Intervalo de releitura dos rankings (30–3600) |
| `dados.tamanho` | `10` | Nomes por ranking (3–50) |
| `dados.gruposFora` | `admin, dono, moderador, staff` | Grupos do LuckPerms fora dos rankings |
| `dados.nicksFora` | vazio | Nicks fora dos rankings |
| `hologramas.ligado` | `true` | Liga os hologramas |
| `hologramas.segundosVerificar` | `5` | Conferência dos trechos do mapa dos hologramas (2–120) |
| `hologramas.segundosTexto` | `30` | Recalcula os textos (5–3600) |
| `hologramas.espacoLinhas` | `0.28` | Espaço entre linhas, em blocos (0.15–1.0) |
| `hologramas.manterChunks` | `false` | Mantém sempre carregado o trecho do mapa de cada holograma |
| `hologramas.maxLinhas` | `16` | Máximo de linhas por holograma (1–40) |
| `teleporte.esperaSegundos` | `10` | Espera entre teleportes do menu (0–600) |
| `menu.apelidos` | `reino` | Apelidos do `/menu` |
| `menu.site` | vazio | Endereço do site do seu servidor, usado pelo botão `link:site` (vazio = o botão some) |
| `menu.discord` | `/discord convite` | Texto/comando do Discord |
| `menu.abas` | 6 abas de exemplo: carta, inicio, viajar, kits, ranking, ajuda | Abas (`id`, `nome`, `tipo` = `itens`/`inicio`/`ranking`, `texto`, `itens[]`) |
| `menu.abas[].itens` | botões de exemplo | Cada botão: `nome`, `descricao`, `acao` (`comando:<cmd>`, `ir:<destino>`, `aba:<id>`, `link:<url\|site>`) e `permissao` |
| `destinos` | spawn (mundo `default`, coordenadas `null`) | Lugares do `ir:` (`nome`, `mundo`, `x`, `y`, `z`, `yaw`, `permissao`; `x`/`y`/`z` `null` = spawn do mundo) |

`hologramas.json` — lista `hologramas[]` com `id` (a–z, 0–9, `_`, `-`, até 32), `ligado`, `mundo`, `x`, `y`, `z` (linha de cima) e
`linhas[]`. **Não nasce com hologramas**: crie com `/holograma criar`.

**Antes de abrir o servidor, ajuste ao seu mundo:**
- `destinos` — de fábrica só há `spawn` (spawn do mundo `default`). Acrescente os seus (ex.: mercado, arena) com coordenadas; botão
  `ir:` de destino inexistente não aparece.
- `chegada.mundoCapital` e `chegada.comandoCapital` — o nome do mundo da sua Capital (ou spawn) e o comando que leva até lá.
- `enfeites.pontos` — os pontos da sua Capital que devem soltar partículas.
- Textos da Carta do Rei, da aba Ajuda e as descrições dos botões (ex.: "Kits — Os kits que você pode pegar") são exemplos: edite em
  `menu.abas` conforme a sua economia.
- `{hora}` dos hologramas usa sempre o horário de Brasília (não configurável nesta versão).

Cores: códigos `&` no começo da linha dão a cor da linha (`&6`, `&#FFD84A`…). Evite emoji (a fonte do nome flutuante pode não ter).
Dados: `dados/chegada.json` (quem já recebeu as boas-vindas e já visitou a Capital).

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, as opções do `config.json` e do `hologramas.json` são editáveis dentro do jogo pela tela **Menu do Reino ›
Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é
conferido pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria.
Listas de objetos (abas, botões, destinos, pontos de partícula, linhas de holograma) se editam no arquivo ou com `/holograma`.

A permissão `imperiumreino.admin` aparece no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumreino`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/reinoadm recarregar`: tudo funciona igual.

## Banco de dados (opcional)
Este plugin **não usa banco de dados**: funciona do mesmo jeito em qualquer servidor, só com arquivos (`config.json`, `hologramas.json`,
`dados/chegada.json`, textos). Os rankings são lidos dos outros plugins (economia, ImperiumRankup, ImperiumTempo) a cada intervalo; se
esses plugins usam banco, o Reino continua lendo pelo próprio plugin, sem conexão sua.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** (1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** — ranking de riqueza e saldo pela economia dele; o Guia aparece no **Menu do Reino** (Outros mods › Guia do
  Reino).
- **EssentialsPlus** — ranking de riqueza (o mesmo do `/money top`) quando a economia do ImperiumEssentials não está ativa.
- **ImperiumRankup** — galeria dos ranks e marcadores `{rank_N_*}`.
- **ImperiumTempo** — ranking de tempo jogado (`{tempo_*}`) e, a partir da 1.3.0, o mural da coroação (`{reino_N_*}`, `{coroado_*}`).
- **ImperiumMissoes** — botões de recompensa diária, missões e passe.
- **LuckPerms** — grupos da equipe fora do ranking (`dados.gruposFora`) e autocompletar dos nós.
- **BetterShopAuction** e **Better LootBox** — botões de lojas, leilão, pedidos e caixas.

**Recomendados**
- **ImperiumEssentials** (Menu do Reino), **ImperiumRankup** e **ImperiumTempo** para os hologramas completos · **ImperiumHistoria**
  (botão "Começar a história" da Carta do Rei) · **ImperiumPortal** (o Portal da Capital).

## Não use junto com

Nenhum conflito conhecido com mods de terceiros até esta versão. Achou um? Abra uma issue no GitHub.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` e `ImperiumReino-1.1.0.jar` em `mods/`.
3. Suba o servidor; o `config.json` nasce com os padrões em `mods/ImperiumHub_ImperiumReino/`.
4. Ajuste `destinos`, `chegada.mundoCapital`, `menu.site` e os textos das abas (veja "Antes de abrir o servidor"); crie hologramas com
   `/holograma criar <id> <texto>`.
5. `/reinoadm recarregar`.

Desfazer: tirar o jar. Os hologramas não ficam no mundo (somem com o plugin); `config.json`, `hologramas.json` e `dados/` continuam na
pasta.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Edite a cópia em `mods/ImperiumHub_ImperiumReino/idiomas/` e use `/reinoadm recarregar`. Chave que faltar
vem do arquivo original. Boas-vindas, título da Capital e respostas seguem o idioma do jogo de quem recebe (pt → pt-BR, en → en-US).
Nomes de abas, botões, destinos e o texto da Carta do Rei ficam no `config.json` e não mudam por jogador. Outros idiomas sem recompilar
(ImperiumCore 1.3.1+): `/imperiumcore idioma exportar ImperiumReino` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` →
traduza depois do `=` → `/imperiumcore idioma conferir ImperiumReino <codigo>` → reinicie.

## Auditoria e logs
- Início, recarga, contagem de hologramas e falhas (botão com comando que falhou, teleporte, arquivo ilegível) vão para o log do
  servidor.
- Mudanças feitas pela tela de Configurações do ImperiumCore 1.4+ vão para a auditoria do Core (quem, opção, antes e depois).
- O plugin não move dinheiro nem itens, então não tem operações a conferir; o `/holograma` não tem registro de auditoria próprio.

## Perguntas frequentes
- **Um botão do menu não aparece.** O jogador não tem a permissão do botão, ou o comando dele não existe no servidor (plugin ausente), ou
  o destino `ir:` não existe.
- **A Carta do Rei não abriu.** Ela só abre na 1ª entrada de cada jogador. Confira `chegada.ligada`, `chegada.abrirCarta` e se a aba de
  `chegada.abaCarta` existe em `menu.abas`. Ela sempre pode ser aberta com `/menu carta`.
- **Não aparece "CAPITAL DO REINO".** Preencha `chegada.mundoCapital` com o nome do mundo da sua Capital.
- **As partículas não aparecem.** A lista `enfeites.pontos` vem vazia; cada ponto só solta partícula com jogador a até `enfeites.raio`
  blocos.
- **O holograma sumiu quando todos saíram do spawn.** É normal: ele nasce de novo quando alguém chega perto. Use
  `hologramas.manterChunks: true` para mantê-lo sempre.
- **Posso usar várias cores na mesma linha?** Não: o nome flutuante do Hytale tem uma cor por linha; vale o código do começo.
- **Reiniciei e o holograma duplicou?** Não deveria: as linhas não são gravadas no mundo. Use `/holograma varrer` e `/holograma limpar`
  se notar sobras.
- **`/menu` e `/painel` são a mesma coisa?** Não: `/menu` é o Guia do Reino deste plugin; `/painel` é o Menu do Reino do
  ImperiumEssentials, que mostra o Guia como uma das opções.

## Histórico de versões
- **1.1.1** (23/12/2026) — menu e destinos de fábrica genéricos (6 abas de exemplo; destino `spawn` no spawn do mundo, coordenadas `null` = spawn); valores na moeda do servidor (ImperiumCore 1.4.4+); `/reinoadm status`, `recarregar` e `/holograma lista` no idioma de quem pede.
- **1.1.0** (23/12/2026) — Chegada ao Reino (boas-vindas, Carta do Rei e título na 1ª visita à Capital), Capital viva (partículas fixas)
  e mural da coroação nos hologramas (Top do Reino e último coroado, com o ImperiumTempo 1.3.0+).
- **1.0.5** — textos e valores padrão neutros (o seu site e a sua loja vão no config e em `idiomas/`); `menu.site` vazio de fábrica.
- **1.0.3** — `config.json` e `hologramas.json` editáveis pela tela de Configurações do ImperiumCore 1.4+.
- **1.0.2** — ranking de riqueza pela economia do ImperiumEssentials quando ela está ativa.
- **1.0.1** — botões de Arena PvP, Temporada e Gincana (somem sem o plugin).
- **1.0.0** — primeira versão: hologramas com dados ao vivo, Guia do Reino em tela própria, teleporte e `/holograma`.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.md) | Comandos essenciais: economia, casas, warps, kits, punições. |
| <img src="../ImperiumIdioma/icone.png" alt="" width="32"> | [ImperiumIdioma](../ImperiumIdioma/README.md) | Migrado: agora vem dentro do ImperiumCore. |
| <img src="../ImperiumLive/icone.png" alt="" width="32"> | [ImperiumLive](../ImperiumLive/README.md) | Migrado: agora vem dentro do ImperiumDiscord. |
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.md) | Teleporte aleatório seguro por nível. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.md) | Ranks e prestígios com requisitos configuráveis. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.md) | Ranking de tempo jogado, com prêmios. |
