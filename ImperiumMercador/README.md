<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumMercador — o baú que vende sozinho, e o Alfaiate de roupas de mobs

> Versão 1.3.2 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz

O **Baú do Mercador** é um baú com visual próprio que **vende sozinho o que tem dentro** pelo preço de venda da loja do servidor (BetterShopAuction) e deposita o dinheiro **na conta do dono** pela VaultUnlocked, mesmo com ele fora do jogo.

Existem dois tipos: o **Baú do Mercador** (prêmio de evento ou loja; taxa de 10%, teto de 20.000 por dia) e o **Baú do Mercador Real** (para VIP; taxa de 3%, teto de 50.000 por dia). Sem o VIP, o baú Real **pausa e guarda** os itens, e volta a vender sozinho quando o VIP volta.

O baú foi feito para não virar uma "torneira" de dinheiro: nunca paga mais que a loja, cobra uma taxa, tem teto por dono e teto do servidor inteiro, e só tira o item **depois** de ter a venda reservada; se a economia recusar, os itens voltam. Item especial (encantado, com nome, com nível de forja) nunca é vendido — fica no baú.

Só o dono (e a equipe) abre, bate e quebra o baú; explosão não o quebra. Quebrar pelo dono devolve o baú com tudo dentro.

O plugin traz também o **Alfaiate do Reino**: uma vitrine semanal de **roupas de mobs** (Trork, Kweebec, Aço Antigo, Lã, Aço, Mergulho…) trocadas item por item, retalhos fixos e um atalho para a categoria de roupas da sua loja.

## Recursos

- Dois blocos com modelo e textura próprios (comum e Real), incluídos no jar.
- Venda automática pelo preço de venda (`sellPrice`) da loja, mais preços extras opcionais.
- Taxa, teto diário por dono, limite de baús por jogador e teto diário do servidor — tudo configurável.
- Cada venda é uma operação única: nunca paga duas vezes pelos mesmos itens; pagamento recusado = os itens voltam ao baú; resposta incerta = baú travado até a equipe decidir.
- Só vende com o pedaço do mundo já carregado (não carrega chunk à toa); ciclo leve de 10 s.
- Entrega automática de um baú Real a quem tem a permissão de VIP.
- Resumo no chat a cada 15 min (só quando vendeu) e diário de vendas por dia.
- **Alfaiate do Reino:** 22 trocas na roda, 6 sorteadas por semana (iguais para todo o servidor, mudam toda segunda 00:00), limite por jogador por semana, retalhos fixos sempre disponíveis e botão para a loja de roupas. Cada troca é uma operação única; itens encantados, com nome, da Forja, gastos ou vestidos nunca são usados como pagamento.
- Todas as opções do `config.json` editáveis pelo painel do ADM dentro do jogo (com ImperiumCore 1.4+).

## Telas

Todas as telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. Ação perigosa pede **confirmação** na própria tela. A tela usa o idioma do jogo de quem vê. Permissões são as mesmas dos comandos — a tela nunca libera mais.

- **Mercador** — `/mercador` ou **Menu do Reino › Dinheiro e comércio › Mercador**: **Meus baús** (tipo, onde, vendido hoje/teto, total, Pausar/Ligar) e **Preços** (com a taxa de cada tipo).
- **Mercador (admin)** — `/mercadoradm` ou **Menu do Reino › Equipe › Mercador (admin)**: estado, recarregar, baús de todos com filtro por nick e Remover, dar baús e mudar o limite de um jogador (com confirmação).
- **Alfaiate do Reino** — `/alfaiate` ou **Menu do Reino › Personagem e evolução › Alfaiate do Reino**: abas **Vitrine da semana**, **Retalhos**, **Loja de roupas** e, com `imperiummercador.admin`, **Admin** (estado, prévia das próximas 4 semanas, recarregar).
- Ficam no chat: `/mercadoradm simular` e `teste`, `/alfaiateadm teste` (laboratório).

## Comandos

### Jogadores

| Comando | Sintaxe | O que faz | Permissão |
|---|---|---|---|
| `/mercador` | `/mercador` | Abre a tela dos seus baús (no console, mostra o resumo) | livre |
| `/mercador lista` | `/mercador lista` | Lista seus baús no chat | livre |
| `/mercador precos` | `/mercador precos` | Tabela de preços (os 40 mais caros) com a taxa de cada tipo | livre |
| `/alfaiate` | `/alfaiate` | Abre a tela do Alfaiate | livre |
| `/alfaiate trocar` | `/alfaiate trocar <id>` | Faz uma troca da vitrine ou dos retalhos | livre |
| `/alfaiate loja` | `/alfaiate loja` | Abre a categoria de roupas da loja (`comandoLoja`) | livre |
| `/alfaiate lista` | `/alfaiate lista` | Lista as trocas da semana no chat | livre |

### Administração

| Comando | Sintaxe | O que faz | Permissão |
|---|---|---|---|
| `/mercadoradm` | `/mercadoradm` | Abre o painel de admin | `imperiummercador.admin` |
| `/mercadoradm status` | `/mercadoradm status` | Resumo (loja, economia, banco, VIP) | `imperiummercador.admin` |
| `/mercadoradm recarregar` | `/mercadoradm recarregar` | Relê config, idiomas e preços | `imperiummercador.admin` |
| `/mercadoradm lista` | `/mercadoradm lista [nick]` | Lista os baús (de todos ou de um jogador) | `imperiummercador.admin` |
| `/mercadoradm dar` | `/mercadoradm dar <nick> <premio\|real> [qtd]` | Entrega baús ao jogador | `imperiummercador.admin` |
| `/mercadoradm limite` | `/mercadoradm limite <nick> <tipo> <total>` | Muda quantos baús daquele tipo o jogador pode ter | `imperiummercador.admin` |
| `/mercadoradm remover` | `/mercadoradm remover <id>` | Tira um baú do registro | `imperiummercador.admin` |
| `/mercadoradm simular` | `/mercadoradm simular <nick> <id>` | Confere se um não-dono conseguiria abrir/bater/quebrar o baú | `imperiummercador.admin` |
| `/mercadoradm teste` | `/mercadoradm teste <x> <y> <z> <tipo> <item> <qtd>` | Baú de teste em coordenadas (só com `permitirTestes`) | `imperiummercador.admin` |
| `/alfaiateadm` | `/alfaiateadm status\|recarregar\|previa` | Estado do Alfaiate, relê `alfaiate.json`, prévia das próximas semanas | `imperiummercador.admin` |
| `/alfaiateadm teste` | `/alfaiateadm teste <id> [vezes] [extra]` | Troca de laboratório (só com `permitirTestes` do `alfaiate.json`) | `imperiummercador.admin` |

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiummercador.admin` | Administração | `/mercadoradm`, `/alfaiateadm` e todos os subcomandos; abrir/quebrar baús de outros |
| `imperiummercador.vip` | VIP | Baú Real funciona e é entregue automaticamente (nó configurável em `real.permissao`) |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (/vanish do EssentialsPlus) nas listas e sugestões de nick (nó comum a todos os plugins Imperium) |

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumMercador/config.json`. Recarregar: `/mercadoradm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão |
| `prefixo` | `&8[&2Mercador&8] &r` | Prefixo no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso para virar o dia dos tetos (ajuste para o seu) |
| `arquivoLoja` | `GilloDaby_BetterShopAuction/Shop/shop.json` | Arquivo da loja (relativo a `mods/`) de onde vem o preço de venda |
| `precosExtras` | `{}` | Preços por unidade (id do item → valor) por cima da loja |
| `premio.item` | `ImperiumTale_Bau_Mercador` | Item/bloco do baú comum (incluído no jar; não troque) |
| `premio.taxa` | `0.10` | Taxa do baú comum (0–0,9) |
| `premio.tetoDia` | `20000` | Teto por dono por dia |
| `premio.limite` | `1` | Baús por jogador (0–50) |
| `premio.permissao` | vazio | Permissão exigida do dono (vazio = sempre) |
| `real.item` | `ImperiumTale_Bau_Mercador_Real` | Item/bloco do baú Real (incluído no jar; não troque) |
| `real.taxa` | `0.03` | Taxa do baú Real |
| `real.tetoDia` | `50000` | Teto por dono por dia |
| `real.limite` | `1` | Baús por jogador |
| `real.permissao` | `imperiummercador.vip` | Sem ela o baú pausa e guarda |
| `segundosVenda` | `10` | Intervalo entre vendas (5–300) |
| `minutosResumo` | `15` | Intervalo do resumo no chat (1–240) |
| `tetoServidorDia` | `1000000` | Teto diário do servidor inteiro (0 = sem teto) |
| `entregarVip` | `true` | Entrega 1 baú Real a quem tem a permissão de VIP |
| `diasDeLog` | `14` | Dias que o diário de vendas fica guardado (1–90) |
| `espelho.ligado` | `true` | Cópia das vendas do dia no banco (só age com banco configurado) |
| `espelho.segundos` | `60` | Intervalo do espelho (15–600) |
| `banco` | vazio | Conexão MariaDB/MySQL própria (`host`, `porta`, `base`, `usuario`, `senha`…) |
| `usarBancoDaPonte` | `true` | Com `banco` vazio, usa a conexão do ImperiumPonte se ele estiver instalado |
| `permitirTestes` | `false` | Libera `/mercadoradm teste` |

Dados: `dados/mercador.json` (baús e donos), `dados/vendas/AAAA-MM-DD.log` (diário) e `alfaiate-dados.json` (trocas da semana). Textos: `Server/Languages/<idioma>/` (pt-BR e en-US).

**Importante para a economia:** as roupas que saem das trocas do Alfaiate não devem ter preço de **venda** na sua loja — senão o jogador troca material barato por roupa e vende. Deixe o `sellPrice` delas em 0 no BetterShopAuction.

## Alfaiate do Reino — alfaiate.json

Arquivo à parte na mesma pasta, criado do padrão na primeira partida; edite e use `/alfaiateadm recarregar` (ele não aparece no painel de configurações).

| Opção | Padrão | O que faz |
|---|---|---|
| `ligado` | `true` | Liga o Alfaiate |
| `comandoLoja` | `shop select main 5` | Comando rodado como o jogador no botão "Loja de roupas" — **aponte para a categoria de roupas da SUA loja** (vazio = sem botão) |
| `fuso` | `America/Sao_Paulo` | Fuso da virada da semana (segunda 00:00) |
| `vitrinePorSemana` | `6` | Quantas trocas da roda aparecem por semana |
| `semente` | `imperiumtale` | Semente do sorteio semanal — **troque por qualquer texto seu** para ter uma vitrine diferente |
| `limitePadraoSemana` | `2` | Vezes por jogador por troca por semana (cada troca pode ter `limiteSemana`) |
| `permitirTestes` | `false` | Libera `/alfaiateadm teste` |
| `fixas[]` / `vitrine[]` | 3 retalhos / 22 trocas | Trocas: `id`, `tema`, `peso`, `limiteSemana`, `saida` {item, qtd}, `entrada[]` |

## Painel de configurações (ImperiumCore 1.4+)

Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis dentro do jogo pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pelas faixas do plugin, o arquivo anterior vira `.bak`, o plugin recarrega na hora e a mudança entra na auditoria. Dados do banco e senhas nunca aparecem na tela. O `alfaiate.json` continua sendo editado no arquivo.

As permissões do plugin aparecem no catálogo **`/permissoes`** (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edita-se o `config.json` e usa-se `/mercadoradm recarregar`.

## Banco de dados (opcional)

- **Sem banco (padrão de fábrica):** tudo funciona só com arquivos. O `banco` vem vazio; nada é conectado.
- **Com banco MariaDB/MySQL:** o plugin mantém uma **cópia** (espelho) das vendas do dia por dono (tabela `mercador_dia`) para um painel web. O jogo nunca depende dele.
- Como ligar: preencha `banco` no `config.json` (ou instale o ImperiumPonte com banco e deixe `usarBancoDaPonte = true`); a tabela está em `sql/` do código-fonte.
- **Atenção:** com o ImperiumPonte instalado e `usarBancoDaPonte = true` (padrão), o espelho liga sozinho com o banco dele. Para não usar banco, ponha `usarBancoDaPonte = false` ou `espelho.ligado = false`.

## Sem banco / com banco (`banco.ligado`)
> (Vale a partir da próxima versão, a primeira do Histórico de versões.)
- **Sem banco — `"banco": { "ligado": false }` (padrão de fábrica):** tudo funciona só com os arquivos da pasta do plugin: dados, telas, rankings, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar.
- **Com banco — `"ligado": true`:** as vendas do Mercador vai também para um banco MariaDB/MySQL (para um site ou painel). Use a conexão do próprio `banco` ou deixe-a vazia com `usarBancoDaPonte = true` para usar a do ImperiumPonte (se lá estiver `ligado: false`, não usa). O arquivo continua sendo a fonte da verdade; banco fora do ar = o jogo segue e a pendência é reenviada.
- **Atualizando de uma versão anterior:** sem a chave no `config.json`, o plugin decide uma vez na partida — liga se já havia conexão (aqui ou na Ponte), senão desliga — e grava o valor no arquivo. Nada muda para quem já usava banco.
- A chave fica só no arquivo (a tela Configurações do painel esconde a conexão inteira, que tem senha).

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para o painel de configurações).
- **VaultUnlocked** com um plugin de economia — exigido na prática para pagar as vendas (sem ele o baú não vende).

**Integra com (opcional — funciona sem)**
- **BetterShopAuction** — tabela de preços de venda e a loja de roupas do Alfaiate (sem ele só valem os `precosExtras` e o botão da loja não funciona).
- **ImperiumEssentials 1.4.2+** — aparece no **Menu do Reino** (Mercador em Dinheiro e comércio, Alfaiate em Personagem e evolução, admin em Equipe) e a tela ganha **Voltar ao menu**.
- **ImperiumVip** — confirma o VIP do dono mesmo fora do jogo (baú Real).
- **LuckPerms** — permissão de VIP e de admin.
- **ImperiumPonte** — conexão do banco compartilhada para o espelho.
- **EssentialsPlus** — jogadores invisíveis escondidos nas listas.

**Recomendados**
- ImperiumBanco · ImperiumArmazem · ImperiumTerreno ou SimpleClaims (proteja o chão embaixo do baú) · um NPC (ex.: HyCitizens) que rode `/alfaiate` como o jogador.

## Instalação

1. Pare o servidor.
2. Coloque em `mods/` o `ImperiumCore`, o VaultUnlocked (com um plugin de economia), o BetterShopAuction e o `ImperiumMercador-1.3.2.jar`.
3. Suba o servidor.
4. Confira `arquivoLoja`, taxas, tetos e `fusoHorario` no `config.json`, e `comandoLoja`, `semente` e `fuso` no `alfaiate.json`.
5. Dê `imperiummercador.admin` à administração e `imperiummercador.vip` ao grupo VIP.
6. Rode `/mercadoradm recarregar` e `/alfaiateadm recarregar`; entregue baús com `/mercadoradm dar <nick> premio`.

Para desinstalar, tire o jar: os baús viram baús comuns e o registro fica em `dados/`.

## Como traduzir

- Os textos ficam em `Server/Languages/pt-BR/` (padrão) e `en-US/` (inglês completo), no formato `chave = texto` com marcadores `{{nome}}` — mantenha os marcadores.
- Na primeira partida o plugin copia os arquivos para `mods/ImperiumHub_ImperiumMercador/idiomas/`; edite a cópia e use `/mercadoradm recarregar`. Chave que faltar cai no padrão.
- Cada jogador vê telas e avisos de venda no idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor).
- Novos idiomas (ex.: `es-ES.lang`) sem recompilar, pelo ImperiumCore: `/imperiumcore idioma exportar ImperiumMercador`.

## Auditoria e logs

O Mercador grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do Reino › Equipe):
- **Vendas:** cada venda com dono, baú (mundo e x, y, z), itens, valor, taxa, carteira antes/depois, o que sobrou e o motivo das vendas não feitas; o dia em que o dono ou o servidor bateu o teto.
- **Baús:** colocar, quebrar, abrir, remover, pausar/ligar — com posição e conteúdo resumido, e as tentativas recusadas de quem não é o dono; explosão bloqueada.
- **Entregas:** baús do VIP, da equipe e de teste, cada uma com marca de origem invisível no item.
- **Alfaiate:** cada troca (o que entrou, o que saiu, situação, semana), abertura da loja de roupas, prévia e testes.
- **Equipe:** limites (antes/depois), recarregar, abrir painel, simular.

**Nada pago ou entregue em dobro.** Cada venda, entrega e troca é uma **operação única** do Core. Se algo ficar incerto (erro ao pagar, queda no meio), fica **pendente para a equipe** em `/auditoria` › Operações e o baú fica **travado** até a decisão — nunca repetido sozinho.

**Modo seguro.** Se o diário da auditoria parar de gravar, o Mercador não vende (os baús guardam tudo), não entrega baús e o Alfaiate não troca; colocar, listar, preços e telas continuam.

**Log técnico:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumMercador/AAAA-MM-DD.jsonl`; o diário de vendas próprio (`dados/vendas/`) continua.

**O que não é registrado:** o que o dono tira ou põe no baú depois de abrir (o Hytale 0.8.3 não avisa mexidas em contêiner — fica registrado quem abriu e o que havia dentro naquele momento); cada golpe recusado no baú; a compra e venda dentro do BetterShopAuction (é da loja).

## Perguntas frequentes

**O baú paga mais que a loja?** Nunca. É o preço de venda da loja menos a taxa; o VIP ganha taxa menor e teto maior, não multiplicador.

**Passei do teto do dia. Perdi os itens?** Não. O que sobrou fica guardado no baú e volta a vender no dia seguinte.

**Por que um item não vendeu?** Item sem preço na loja ou item com dados próprios (encantado, com nome, com nível de forja) nunca é vendido.

**O baú vende com o dono fora do jogo?** Sim, desde que o pedaço do mundo onde ele está esteja carregado.

**Outro jogador pode roubar do meu baú?** Só o dono e a equipe abrem, batem e quebram. Atenção: se o chão embaixo for quebrado, o jogo derruba o baú como qualquer outro — proteja com terreno.

**Reiniciar o servidor muda a vitrine do Alfaiate?** Não. O sorteio é fixo pela semana (semente + semana); muda só na segunda 00:00.

**Como coloco o Alfaiate num NPC?** Use qualquer mod de NPC que rode um comando como o jogador ao clicar (ex.: HyCitizens) com `/alfaiate`.

## Histórico de versões
- **1.3.4** (23/12/2026) — banco OPCIONAL de verdade, centralizado no ImperiumCore 1.4.3 (exige Core 1.4.3+): chave `banco.ligado` (padrão de fábrica `false`; config antigo migra sozinho mantendo o que já usava) e nada do servidor de origem nos textos/padrões.

- **1.3.2** (23/12/2026) — config editável no painel do ADM do ImperiumCore 1.4+ (Menu do Reino › Equipe › Configurações); permissões no catálogo e no LuckPerms.
- **1.3.1** (23/12/2026) — revisão independente do Alfaiate: peça gasta não paga troca, id com UUID inteiro, catálogo recarregado no meio recusa a troca, vez da semana sem perda.
- **1.3.0** (23/12/2026) — Alfaiate do Reino (vitrine semanal de roupas de mobs, retalhos, loja de roupas).
- **1.2.1** (23/12/2026) — revisão adversarial: pagamento em 3 estados (incerto trava o baú), pedidos da equipe sem duplicação.
- **1.2.0** (23/12/2026) — auditoria central, operação única por venda e entrega, modo seguro, log técnico.
- **1.1.0** (23/12/2026) — telas, Menu do Reino e painel de admin.
- **1.0.1** (22/12/2026) — revisão de segurança.
- **1.0.0** — primeira versão.

## Licença

Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
