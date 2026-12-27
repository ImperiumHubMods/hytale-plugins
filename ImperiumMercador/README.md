![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumMercador-1.3.5)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiummercador)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumMercador — o baú que vende sozinho, e o Alfaiate de roupas de mobs

> Versão 1.3.5 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O **Baú do Mercador** é um baú com visual próprio que **vende sozinho o que tem dentro** pelo preço de venda da loja do servidor
(BetterShopAuction) e deposita o dinheiro **na conta do dono** pela VaultUnlocked, mesmo com ele fora do jogo.

Há dois tipos: o **Baú do Mercador** (prêmio de evento ou loja; taxa de 10%, teto de 20.000 por dia, 18 espaços) e o **Baú do
Mercador Real** (para VIP; taxa de 3%, teto de 50.000 por dia, 27 espaços). Sem o VIP, o baú Real **pausa e guarda** os itens e volta a
vender sozinho quando o VIP volta.

O baú foi feito para não virar uma "torneira" de dinheiro: nunca paga mais que a loja, cobra taxa, tem teto por dono e teto do
servidor inteiro. Os itens saem do baú e o dinheiro entra na mesma operação; se a economia recusar, os itens voltam aos mesmos espaços.
Item especial (encantado, com nome, com nível de forja) e item sem preço nunca são vendidos — ficam no baú.

Só o dono (e a equipe) abre, bate e quebra o baú; explosão não o quebra. Quebrar pelo dono devolve o baú com tudo dentro.

O plugin traz também o **Alfaiate do Reino**: uma vitrine semanal de **roupas de mobs** (Trork, Kweebec, Aço Antigo, Lã, Aço,
Mergulho…) trocadas item por item, retalhos fixos sempre disponíveis e um atalho para a categoria de roupas da sua loja.

## Recursos
- Dois blocos com modelo e textura próprios (comum e Real), incluídos no jar.
- Venda automática pelo preço de venda (`sellPrice`) da loja, mais preços extras opcionais no config.
- Taxa, teto diário por dono, limite de baús por jogador e teto diário do servidor — tudo configurável.
- Cada venda é uma operação única: nunca paga duas vezes pelos mesmos itens; resposta incerta da economia trava o baú até a equipe
  decidir.
- Só vende com o pedaço do mundo já carregado (não carrega chunk à toa); ciclo leve de 10 s, só nos baús registrados.
- Entrega automática de um baú Real a quem tem a permissão de VIP (uma vez).
- Resumo no chat a cada 15 min (só quando vendeu) e diário de vendas por dia.
- **Alfaiate do Reino:** 22 trocas na roda, 6 sorteadas por semana (iguais para todo o servidor, mudam toda segunda 00:00), limite por
  jogador por troca por semana, 3 retalhos fixos e botão para a loja de roupas. Cada troca é uma operação única; itens encantados, com
  nome, da forja, gastos ou vestidos nunca são usados como pagamento.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/mercador` — **Mercador**: abas **Meus baús** (tipo, onde, vendido hoje/teto, total, Pausar/Ligar) e **Preços** (com a taxa de cada
  tipo).
- `/mercadoradm` — **Mercador (admin)**: estado, recarregar, baús de todos com filtro por nick e Remover, dar baús e mudar o limite de
  um jogador (com confirmação).
- `/alfaiate` — **Alfaiate do Reino**: abas **Vitrine da semana**, **Retalhos**, **Loja de roupas** e, com `imperiummercador.admin`,
  **Admin** (estado, prévia das próximas semanas, recarregar).
- Ficam no chat: `/mercadoradm simular` e `teste`, `/alfaiateadm teste`.

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Dinheiro e comércio › Mercador**, **Personagem e evolução › Alfaiate do
Reino** e **Equipe › Mercador (admin)**.

As telas seguem o molde padrão das telas Imperium: caminho no topo, abas, **Voltar**, **Início**, **Voltar ao menu** (só com o
ImperiumEssentials) e **Fechar**; ação perigosa pede **Confirmar/Cancelar**. A tela chama o mesmo serviço do comando — nunca libera
mais do que ele — e usa o idioma do jogo de quem vê.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /mercador | `/mercador` | Abre a tela dos seus baús (no console, mostra o resumo) | livre | Tela |
| lista | `/mercador lista` | Lista seus baús | livre | Chat |
| precos | `/mercador precos` | Tabela de preços (os 40 mais caros) com a taxa de cada tipo | livre | Chat |
| /alfaiate | `/alfaiate` | Abre a tela do Alfaiate | livre | Tela |
| trocar | `/alfaiate trocar <id>` | Faz uma troca da vitrine ou dos retalhos | livre | Chat |
| loja | `/alfaiate loja` | Abre a categoria de roupas da loja (`comandoLoja`) | livre | Loja |
| lista | `/alfaiate lista` | Lista as trocas da semana | livre | Chat |

### Administração (`imperiummercador.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /mercadoradm | `/mercadoradm` | Abre o painel de admin | `imperiummercador.admin` | Tela |
| status | `/mercadoradm status` | Resumo (loja, economia, banco, VIP) | `imperiummercador.admin` | Chat |
| recarregar | `/mercadoradm recarregar` | Relê config, idiomas e preços | `imperiummercador.admin` | Chat |
| lista | `/mercadoradm lista [nick]` | Lista os baús (de todos ou de um jogador) | `imperiummercador.admin` | Chat |
| dar | `/mercadoradm dar <nick> <premio\|real> [qtd]` | Entrega baús ao jogador | `imperiummercador.admin` | Chat |
| limite | `/mercadoradm limite <nick> <tipo> <total>` | Muda quantos baús daquele tipo o jogador pode ter | `imperiummercador.admin` | Chat |
| remover | `/mercadoradm remover <id>` | Tira um baú do registro | `imperiummercador.admin` | Chat |
| simular | `/mercadoradm simular <nick> <id>` | Confere se um não-dono conseguiria abrir/bater/quebrar o baú | `imperiummercador.admin` | Chat |
| teste | `/mercadoradm teste <x> <y> <z> <tipo> <item> <qtd>` | Baú de teste em coordenadas (só com `permitirTestes`) | `imperiummercador.admin` | Chat |
| /alfaiateadm | `/alfaiateadm status\|recarregar\|previa` | Estado do Alfaiate, relê os arquivos, prévia das próximas semanas | `imperiummercador.admin` | Chat |
| teste | `/alfaiateadm teste <id> [vezes] [extra]` | Troca de teste (só com `permitirTestes` do `alfaiate.json`) | `imperiummercador.admin` | Chat |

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
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&2Mercador&8] &r` | Prefixo das mensagens no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso para virar o dia dos tetos (ajuste para o seu) |
| `arquivoLoja` | `GilloDaby_BetterShopAuction/Shop/shop.json` | Arquivo da loja (relativo a `mods/`) de onde vem o preço de venda |
| `precosExtras` | `{}` | Preços por unidade (id do item → valor) que valem por cima da loja |
| `premio.item` / `real.item` | ids dos baús do jar | Item/bloco de cada baú (incluídos no jar; não troque) |
| `premio.taxa` | `0.10` | Taxa do baú comum (0–0,9) |
| `premio.tetoDia` | `20000` | Teto por dono por dia |
| `premio.limite` | `1` | Baús por jogador (0–50; mais por `/mercadoradm limite`) |
| `premio.permissao` | vazio | Permissão exigida do dono (vazio = sempre funciona) |
| `real.taxa` | `0.03` | Taxa do baú Real (0–0,9) |
| `real.tetoDia` | `50000` | Teto por dono por dia |
| `real.limite` | `1` | Baús por jogador (0–50) |
| `real.permissao` | `imperiummercador.vip` | Sem ela o baú pausa e guarda |
| `segundosVenda` | `10` | Intervalo entre vendas (5–300) |
| `minutosResumo` | `15` | Intervalo do resumo no chat (1–240) |
| `tetoServidorDia` | `1000000` | Teto diário do servidor inteiro (0 = sem teto) |
| `entregarVip` | `true` | Entrega 1 baú Real a quem tem a permissão de VIP |
| `diasDeLog` | `14` | Dias que o diário de vendas fica guardado (1–90) |
| `espelho.ligado` | `true` | Cópia das vendas do dia no banco (só age com o banco ligado) |
| `espelho.segundos` | `60` | Intervalo da cópia (15–600) |
| `banco.ligado` | `false` | Liga o banco de dados opcional (veja abaixo) |
| `banco.host`, `porta`, `base`, `usuario`, `senha` | vazio, `3306` | Conexão própria do plugin com MariaDB/MySQL |
| `usarBancoDaPonte` | `true` | Uso interno; não muda nada numa instalação comum |
| `permitirTestes` | `false` | Libera `/mercadoradm teste` (deixe `false`) |

Dados: `dados/mercador.json` (baús e donos), `dados/vendas/AAAA-MM-DD.log` (diário de vendas) e `alfaiate-dados.json` (trocas da
semana). Textos: `idiomas/pt-BR` e `idiomas/en-US`.

**Importante para a economia:** as roupas que saem das trocas do Alfaiate não devem ter preço de **venda** na sua loja — senão o jogador
troca material barato por roupa e vende. Deixe o `sellPrice` delas em 0 no BetterShopAuction.

### Alfaiate do Reino — `alfaiate.json`
Arquivo à parte na mesma pasta, criado do padrão na primeira partida; edite e use `/alfaiateadm recarregar` (ele não aparece no painel
de configurações).

| Opção | Padrão | O que faz |
|---|---|---|
| `ligado` | `true` | Liga o Alfaiate |
| `comandoLoja` | vazio (sem botão) | Comando rodado como o jogador no botão "Loja de roupas" — **aponte para a categoria de roupas da SUA loja** (vazio = sem botão) |
| `fuso` | `America/Sao_Paulo` | Fuso da virada da semana (segunda 00:00) |
| `vitrinePorSemana` | `6` | Quantas trocas da roda aparecem por semana (0–12) |
| `semente` | `padrao` | Semente do sorteio semanal — **troque por qualquer texto seu** para ter uma vitrine diferente |
| `limitePadraoSemana` | `2` | Vezes por jogador por troca por semana (0–64) |
| `permitirTestes` | `false` | Libera `/alfaiateadm teste` |
| `fixas[]` / `vitrine[]` | 3 retalhos / 22 trocas | Cada troca: `id` (a-z, 0-9 e -), `tema`, `peso` (chance no sorteio), `limiteSemana` (-1 = usa o padrão; 0 = sem limite), `saida` {item, qtd}, `entrada[]` |

Troca com id, item ou entrada inválidos é descartada com aviso no log ao carregar.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. A conexão
do banco (que tem senha) não aparece na tela: fica só no arquivo. O `alfaiate.json` continua sendo editado no arquivo.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiummercador`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/mercadoradm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos por `banco.ligado` no `config.json`:
- **Sem banco — `"ligado": false` (padrão de fábrica):** tudo fica nos arquivos da pasta do plugin: baús, vendas, tetos, Alfaiate,
  telas, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar. Nada do jogo fica de fora.
- **Com banco MariaDB/MySQL — `"ligado": true`:** além dos arquivos, o plugin copia para a tabela `mercador_dia` quanto cada dono vendeu
  no dia (por tipo de baú), quantos itens e quantos baús tem — para um site ou painel. Sem coordenadas. O **arquivo continua sendo a
  fonte da verdade**: banco fora do ar = o jogo segue e a pendência é reenviada no ciclo seguinte. Linhas com mais de 60 dias são
  apagadas sozinhas.

Para ligar: preencha o bloco `banco` (`host`, `porta`, `base`, `usuario`, `senha`) com `"ligado": true` e crie a tabela no seu banco —
o plugin **não cria a tabela sozinho** (sem ela, avisa no log e os baús seguem funcionando):

```sql
CREATE TABLE IF NOT EXISTS mercador_dia (
  uuid CHAR(36) NOT NULL, dia DATE NOT NULL, nick VARCHAR(16) NOT NULL,
  vendido_premio DECIMAL(15,2) NOT NULL DEFAULT 0, vendido_real DECIMAL(15,2) NOT NULL DEFAULT 0,
  itens INT UNSIGNED NOT NULL DEFAULT 0, baus TINYINT UNSIGNED NOT NULL DEFAULT 0, atualizado_em DATETIME NOT NULL,
  PRIMARY KEY (uuid, dia), KEY ix_dia (dia)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

O usuário do banco precisa de `SELECT, INSERT, UPDATE, DELETE` nessa tabela. Para desligar: `"ligado": false` (ou `espelho.ligado`
`false`). O `/mercadoradm status` mostra se o banco e a tabela estão ok.

**Atualizando de uma versão anterior:** sem a chave `banco.ligado` no arquivo, o plugin decide uma vez na partida — liga se já havia
conexão, senão desliga — e grava o valor no `config.json`. Nada muda para quem já usava banco.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.
- **VaultUnlocked** com um plugin de economia — exigido na prática para pagar as vendas (sem ele o baú não vende).

**Integra com (opcional — funciona sem)**
- **BetterShopAuction** — tabela de preços de venda e a loja de roupas do Alfaiate (sem ele só valem os `precosExtras` e o botão da loja
  não funciona).
- **ImperiumEssentials** (1.4.2+) — aparece no **Menu do Reino** (Mercador em Dinheiro e comércio, Alfaiate em Personagem e evolução,
  admin em Equipe) e as telas ganham **Voltar ao menu**.
- **ImperiumVip** — confirma o VIP do dono mesmo fora do jogo (baú Real).
- **LuckPerms** — permissão de VIP e de admin, e autocompletar dos nós.
- **EssentialsPlus** — jogadores invisíveis escondidos nas listas.

**Recomendados**
- **ImperiumBanco** · **ImperiumArmazem** · **ImperiumTerreno** ou **SimpleClaims** (proteja o chão embaixo do baú) · um mod de NPC
  (ex.: HyCitizens) que rode `/alfaiate` como o jogador ao clicar.

## Não use junto com

Nenhum conflito conhecido com mods de terceiros até esta versão. Achou um? Abra uma issue no GitHub.

## Instalação
1. Pare o servidor.
2. Coloque em `mods/` o `ImperiumCore` (1.4.3+), o VaultUnlocked (com um plugin de economia), o BetterShopAuction e o
   `ImperiumMercador-1.3.4.jar`.
3. Suba o servidor; o `config.json` e o `alfaiate.json` são criados em `mods/ImperiumHub_ImperiumMercador/`.
4. Confira `arquivoLoja`, taxas, tetos e `fusoHorario` no `config.json`, e `comandoLoja`, `semente` e `fuso` no `alfaiate.json`.
5. Dê `imperiummercador.admin` à administração e `imperiummercador.vip` ao grupo VIP.
6. Rode `/mercadoradm recarregar`; entregue baús com `/mercadoradm dar <nick> premio`.

Desfazer: tirar o jar. Os baús viram baús comuns e o registro fica em `dados/`.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Na primeira partida o plugin copia os dois para `mods/ImperiumHub_ImperiumMercador/idiomas/`; edite a
cópia e use `/mercadoradm recarregar`. Chave que faltar vem do arquivo original. Telas, respostas e avisos de venda seguem o idioma do
jogo de quem recebe (pt → pt-BR, en → en-US). Outros idiomas sem recompilar (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumMercador` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` →
`/imperiumcore idioma conferir ImperiumMercador <codigo>` → reinicie.

## Auditoria e logs
O Mercador grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu
do Reino › Equipe):
- `dinheiro.mercador.vender` (dono, baú, mundo e x y z, itens, valor, taxa, carteira antes/depois, o que sobrou, motivo da recusa) e
  `dinheiro.mercador.teto` (o dono ou o servidor bateu o teto do dia).
- `bau.mercador.colocar` / `quebrar` / `abrir` / `remover` / `alternar` / `protegido` / `liberado` — com posição e conteúdo resumido, e as
  tentativas recusadas de quem não é o dono.
- `item.mercador.vip` / `dar` / `teste` — entregas de baús (cada item leva uma marca de origem invisível).
- `item.mercador.alfaiate.troca` (o que entrou, o que saiu, situação, semana), `comando.mercador.alfaiate.loja`.
- Equipe: `admin.mercador.limite` / `simular` / `precos`, `admin.alfaiate.previa` / `teste`, recarregar e abrir painel.

**Nada pago ou entregue em dobro:** cada venda, entrega e troca é uma **operação única** do Core, gravada antes de mexer nos itens. Se
algo ficar incerto (erro ao pagar, queda no meio), fica **pendente para a equipe** em `/auditoria` › Operações e o baú fica **travado**
até a decisão — nunca repetido nem desfeito sozinho. Clique duplo ou dois admins pedindo a mesma entrega = uma entrega só.

**Modo seguro:** se o diário da auditoria parar de gravar, o Mercador não vende (os baús guardam tudo), não entrega baús e o Alfaiate não
troca; colocar, listar, preços e telas continuam.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumMercador/AAAA-MM-DD.jsonl`; o diário de vendas próprio
(`dados/vendas/`) continua.

**Limites honestos:** o Hytale 0.8.3 não avisa mexidas em contêiner, então o que o dono tira ou põe depois de abrir não é registrado
(fica quem abriu e o que havia dentro naquele momento). Cada golpe recusado no baú e a compra/venda dentro do BetterShopAuction também
não passam pelo plugin. Como qualquer baú, se o chão embaixo dele for quebrado o jogo derruba o baú e o conteúdo; um mod que puxe itens de
baús vizinhos também puxaria deste.

## Perguntas frequentes
- **O baú paga mais que a loja?** Nunca. É o preço de venda da loja menos a taxa; o VIP ganha taxa menor e teto maior, não multiplicador.
- **Passei do teto do dia. Perdi os itens?** Não. O que sobrou fica no baú e volta a vender no dia seguinte.
- **Por que um item não vendeu?** Item sem preço na loja ou com dados próprios (encantado, com nome, com nível de forja) nunca é vendido.
- **O baú vende com o dono fora do jogo?** Sim, desde que o pedaço do mundo onde ele está esteja carregado.
- **Outro jogador pode roubar do meu baú?** Só o dono e a equipe abrem, batem e quebram. Proteja o chão embaixo com terreno.
- **O baú diz que está travado.** Uma venda ficou incerta (queda ou erro da economia); a equipe decide em `/auditoria` › Operações e o
  baú volta sozinho.
- **Reiniciar o servidor muda a vitrine do Alfaiate?** Não. O sorteio é fixo pela semana (semente + semana); muda só na segunda 00:00.
- **Como coloco o Alfaiate num NPC?** Use um mod de NPC que rode um comando como o jogador ao clicar (ex.: HyCitizens) com `/alfaiate`.
- **Minha roupa não foi aceita na troca.** Peças encantadas, com nome, da forja, gastas ou que você está vestindo não contam como
  pagamento.

## Histórico de versões
- **1.3.5** (23/12/2026) — valores na moeda do servidor (símbolo do ImperiumCore 1.4.4+; com Core antigo, "$"); `/mercadoradm status`, `recarregar` e `simular` no idioma de quem pede (pt-BR e en-US); dica do Alfaiate sem caminhos do servidor de origem; Alfaiate de fábrica com `comandoLoja` vazio (sem botão) e `semente` = `padrao`.
- **1.3.4** (23/12/2026) — banco opcional de verdade: chave `banco.ligado` (padrão de fábrica `false`; config antigo migra sozinho
  mantendo o que já usava); exige ImperiumCore 1.4.3+; textos e padrões sem o nome do servidor de origem.
- **1.3.2** — opções editáveis no painel de configurações do ImperiumCore 1.4+; permissões no catálogo e no LuckPerms.
- **1.3.1** — revisão do Alfaiate: roupas de troca sem preço de venda, peça gasta não paga troca, catálogo recarregado no meio recusa a
  troca, vez da semana sem perda.
- **1.3.0** — Alfaiate do Reino (vitrine semanal de roupas de mobs, retalhos, loja de roupas).
- **1.2.1** — revisão de segurança: pagamento em 3 estados (incerto trava o baú), pedidos da equipe sem duplicação.
- **1.2.0** — auditoria central, operação única por venda e entrega, modo seguro, log técnico e idioma por jogador.
- **1.1.0** — telas, Menu do Reino e painel de admin.
- **1.0.1** — revisão de segurança.
- **1.0.0** — primeira versão.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.md) | Armazém virtual do clã no terreno. |
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.md) | Banco do jogador, com extrato e rendimento diário. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.md) | Comandos essenciais: economia, casas, warps, kits, punições. |
| <img src="../ImperiumForja/icone.png" alt="" width="32"> | [ImperiumForja](../ImperiumForja/README.md) | Ferramentas e armas que sobem de nível com o uso. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.md) | Blocos da sorte. |
