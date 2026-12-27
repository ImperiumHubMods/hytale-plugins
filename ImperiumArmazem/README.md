![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumArmazem-1.2.4)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumarmazem)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumArmazem — armazém virtual do clã, com tela, busca e venda

> Versão 1.2.4 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O Armazém é um **núcleo** (um bloco especial) que o dono do clã coloca no terreno do clã (SimpleClaims). Ele guarda itens num
**estoque virtual**: começa com 540 espaços e pode chegar a 10.000, comprando níveis com dinheiro do jogo. Cada espaço guarda uma pilha
do item.

Os membros do clã abrem o armazém batendo no núcleo ou com `/armazem` de qualquer ponto do terreno. A tela tem **busca por nome**,
retirada de uma pilha ou de tudo, guardar a mochila, **puxar os baús do terreno** de uma vez, vender, melhorar e recolher o núcleo.

O dono do clã pode **vender** itens do armazém pelo preço de venda da loja do servidor (BetterShopAuction), com taxa e teto diário, para
que o armazém nunca pague mais que a loja.

Foi feito para não duplicar nada: o item sai da origem antes de entrar no destino, e a sobra volta. Itens nunca somem — sem VIP, o
armazém só deixa de aceitar além da capacidade; retirar é sempre livre.

## Recursos
- Estoque virtual de 540 a 10.000 espaços (20 níveis pagos, configuráveis).
- Tela própria com busca, ícones, retirar 1 pilha / tudo, vender 1 pilha, guardar mochila, puxar baús do terreno, melhorar, recolher.
- Abre batendo no núcleo ou por `/armazem` dentro do terreno do clã.
- Só dono e membros do clã abrem (aliados e quem alugou acesso ao terreno não).
- Puxa baús pelo índice de contêineres do jogo, só em pedaços do mundo já carregados; lista de baús ignorados.
- Venda pelo preço da loja menos taxa, com teto por armazém e por servidor por dia.
- Núcleo indestrutível (nem explosão); recolher mantém o estoque; núcleo perdido é devolvido de graça.
- Só itens simples entram (sem encantamento, nome personalizado ou desgaste), para não apagar dados especiais.
- Níveis VIP: só valem enquanto o dono tiver o VIP.
- Nada em dobro: compras, níveis, vendas e retiradas são operações únicas do ImperiumCore.
- Item, textura, ícone e telas incluídos no jar.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- **Estoque** (bater no núcleo ou `/armazem`): busca, retirar, guardar mochila, puxar baús, vender, melhorar, recolher.
- **Painel** (`/armazem painel`, pelo menu, ou `/armazem` quando o clã ainda não tem armazém): aba **Armazém** (situação, Abrir o
  estoque, **Comprar núcleo** com confirmação e pegar o núcleo de novo), aba **Níveis** (espaços, custo e requisito de cada nível) e,
  com `imperiumarmazem.admin`, aba **Admin** (estado, recarregar e a lista de armazéns com Abrir).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Terrenos e casas › Armazém do clã** e **Equipe › Armazém (admin)**.

As telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu**
(só com o ImperiumEssentials) e **Fechar**; comprar, vender e recolher pedem confirmação. A tela usa o idioma do jogo de quem vê e nunca
libera mais do que os comandos.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /armazem (`/armazém`) | `/armazem` | Abre o armazém do seu clã (sem armazém, abre o painel) | livre (membro do clã com acesso a baús) | Tela |
| painel | `/armazem painel` | Abre o painel (situação, níveis, compra) | livre | Tela |
| comprar | `/armazem comprar` | Compra o núcleo (1 por clã) | livre (só o dono do clã) | Chat |
| nucleo | `/armazem nucleo` | Devolve o núcleo perdido (espera de 60 s) | livre (só o dono do clã) | Chat |
| niveis | `/armazem niveis` | Lista níveis, espaços, custo e requisito | livre | Chat |

### Administração (`imperiumarmazem.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /armazemadm | `/armazemadm` | Abre a aba Admin | `imperiumarmazem.admin` | Tela |
| status | `/armazemadm status` | Resumo do plugin e integrações | `imperiumarmazem.admin` | Chat |
| recarregar | `/armazemadm recarregar` | Relê o `config.json` e os idiomas | `imperiumarmazem.admin` | Chat |
| lista | `/armazemadm lista` | Lista os armazéns | `imperiumarmazem.admin` | Chat |
| ver | `/armazemadm ver <alvo>` | Dados de um armazém (por nick ou id) | `imperiumarmazem.admin` | Chat |
| abrir | `/armazemadm abrir <alvo>` | Abre o armazém de outro clã | `imperiumarmazem.admin` | Tela |
| nivel | `/armazemadm nivel <alvo> <nivel>` | Define o nível | `imperiumarmazem.admin` | Chat |
| dar | `/armazemadm dar <nick>` | Entrega um núcleo ao dono de clã | `imperiumarmazem.admin` | Chat |
| teste | `/armazemadm teste <acao> <args>` | Ferramentas de teste (só com `permitirTestes`) | `imperiumarmazem.admin` | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumarmazem.admin` | Administradores | `/armazemadm` e recolher/melhorar qualquer armazém |
| `imperiumarmazem.nivel.<classe>` | Grupo do rank | Melhorar para os níveis que pedem aquela classe (padrão: `iniciante`, `aprendiz`, `veterano`, `elite`, `mestre`, `heroi`, `lenda`, `prestigio`) |
| `imperiumarmazem.vip` | VIP | Níveis marcados como VIP passam a valer (nó configurável em `permissaoVip`) |

Quem abre o armazém é decidido pelo SimpleClaims: dono e membros do clã com permissão de baús.

**Classes de rank padrão:** os nomes `iniciante`, `aprendiz`… são as classes de rank de um servidor de exemplo. No seu servidor você pode
(a) dar esses nós aos seus grupos do LuckPerms, (b) trocar o campo `permissao` de cada nível em `niveis[]` por nós com os nomes dos seus
ranks (ex.: `imperiumarmazem.nivel.ferro`), ou (c) deixar `permissao` vazio para o nível ficar livre a todos.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumArmazem/config.json`. Recarregar: `/armazemadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&6Armazém&8] &r` | Prefixo das mensagens no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso do diário e dos tetos diários |
| `itemNucleo` | `ImperiumTale_Armazem_Reino` | Id do item/bloco do núcleo (vem no jar; não troque sem ter outro item) |
| `precoNucleo` | `2500` | Preço do núcleo |
| `espacosAtivacao` | `540` | Espaços ao comprar o núcleo (nível 0) |
| `niveis[]` | 20 níveis (756 → 10.000 espaços; 2.000 → 13.000.000) | Cada nível com `espacos`, `custo`, `permissao` (vazio = livre) e `vip` (níveis 11–20 são VIP); teto de 10.000 espaços |
| `permissaoVip` | `imperiumarmazem.vip` | Permissão que faz os níveis VIP valerem |
| `maxBausPorPuxada` | `200` | Máximo de baús puxados por vez (1–2000) |
| `bausIgnorados` | `ImperiumTale_Bau_Mercador*` | Ids de baús nunca puxados (prefixo com `*`) |
| `itensProibidos` | vazio | Itens que não entram (prefixo com `*`) |
| `venda.ligada` | `true` | Liga a venda pelo armazém |
| `venda.arquivoLoja` | `GilloDaby_BetterShopAuction/Shop/shop.json` | Loja de onde vem o preço de venda |
| `venda.taxa` | `0.05` | Fração de cada venda que fica com o servidor (0–0,9) |
| `venda.tetoDia` | `25000` | Teto de venda por armazém por dia |
| `venda.tetoServidorDia` | `500000` | Teto do servidor inteiro por dia (0 = sem teto) |
| `venda.precosExtras` | vazio | Preços para itens fora da loja (id → preço) |
| `segundosGravar` | `10` | Intervalo de gravação dos armazéns (2–300; vale ao reiniciar) |
| `diasDeLog` | `30` | Dias de diário guardados (1–180) |
| `msEntreAcoes` | `150` | Espera mínima entre cliques na tela, em ms |
| `permitirTestes` | `false` | Libera `/armazemadm teste` (só para testes; deixe `false` em servidor aberto) |

`bausIgnorados` vem com o id de um baú de loja de outro plugin Imperium (ImperiumMercador), que vende sozinho; sem esse plugin, a linha
não faz nada — troque ou acrescente os baús que não devem ser puxados no seu servidor.
Dados: `dados/armazens/<id>.json` (+ `.bak`) e `dados/diario/AAAA-MM-DD.log`. Textos: `idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. Opções
que concedem acesso (como `permissaoVip`) só mudam com `imperiumcore.config.comandos`; a lista `niveis[]` aparece só para leitura e se
edita no arquivo. `segundosGravar` leva a marca de "só reiniciando".

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumarmazem`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/armazemadm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos (`dados/armazens/`). Estoque, compras, vendas, telas e auditoria funcionam
  normalmente.
- **Com banco MariaDB/MySQL:** o ImperiumCore copia (espelha) os dados para a tabela `armazem_espelho`, para um site, painel ou backup:
  `armazem` (estoque de cada clã) e `geral` (teto do servidor no dia). O **arquivo continua sendo a fonte da verdade**: o jogo nunca
  depende do banco. Só o que mudou é gravado; se o banco cair, a pendência é reenviada sozinha quando ele voltar.

Para ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true`, `"segundos"` e o bloco `"banco"` (`host`, `porta`,
`base`, `usuario`, `senha`) e crie a tabela no seu banco:

```sql
CREATE TABLE IF NOT EXISTS armazem_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Para desligar: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.3` (1.4+ para o painel de configurações).
- **SimpleClaims** — o armazém é do clã e fica no terreno dele.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** (1.4.2+) — aparece no **Menu do Reino** (categoria Terrenos e casas; o painel de ADM em Equipe), a tela ganha
  **Voltar ao menu** e é a economia com proteção contra pagamento em dobro.
- **VaultUnlocked** — compra do núcleo, níveis e venda (sem economia, essas ações ficam paradas; guardar e retirar funcionam).
- **BetterShopAuction** — preços de venda (sem ele, só os `venda.precosExtras`).
- **LuckPerms** — permissões de nível e VIP, com autocompletar dos nós.
- **ImperiumVip** — saber se o dono tem VIP quando está fora do jogo.
- **EssentialsPlus** — usado só pelas ferramentas de teste (`permitirTestes`).

**Recomendados**
- **ImperiumTerreno** (opções avançadas do mesmo terreno) · **ImperiumMercador**.

## Não use junto com

Nenhum conflito conhecido com mods de terceiros até esta versão. Achou um? Abra uma issue no GitHub.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore`, `SimpleClaims` e `ImperiumArmazem-1.2.3.jar` em `mods/`.
3. (Recomendado) Instale VaultUnlocked e uma economia (o ImperiumEssentials serve), BetterShopAuction e LuckPerms.
4. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumArmazem/`.
5. Ajuste os níveis às classes/ranks do seu servidor (veja "Classes de rank padrão"), dê `imperiumarmazem.vip` ao VIP e
   `imperiumarmazem.admin` à administração, e use `/armazemadm recarregar`.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` vem completo. Para mudar um texto (inclusive o nome do
item do núcleo, chave `itens.ImperiumTale_Armazem_Reino.name`), edite a cópia que o plugin cria em
`mods/ImperiumHub_ImperiumArmazem/idiomas/` e use `/armazemadm recarregar`. Cada jogador vê as telas no idioma do próprio jogo (pt →
pt-BR, en → en-US; outro → o padrão do servidor). Chave que faltar cai no padrão. Para um idioma novo (ex.: `es-ES.lang`), copie o
`en-US.lang`, traduza e coloque na mesma pasta.

## Auditoria e logs
O armazém grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu
do Reino › Equipe):
- **Núcleo no mundo:** `bloco.armazem.colocar` e `bloco.armazem.recolher` com mundo e posição, `bloco.armazem.quebrar` (sempre recusado).
- **Dinheiro:** `dinheiro.armazem.comprar`, `dinheiro.armazem.nivel` e `dinheiro.armazem.vender`, com valor, carteira antes e depois e o
  motivo de cada recusa.
- **Itens:** `item.armazem.guardar`, `item.armazem.retirar`, `bau.armazem.puxar` (o que saiu de quais baús), `item.armazem.nucleo`.
- **Equipe:** abrir o painel, abrir/ver o armazém de outro clã, recarregar, dar armazém, mudar nível, testes e mudanças de
  configuração pelo painel do Core.

**Nada em dobro:** comprar o núcleo, subir de nível, vender, retirar e as ações da equipe que criam valor são operações únicas do Core,
numa fila única; o id vai para o arquivo do armazém na mesma gravação atômica do efeito. Depois de uma queda, o que não der para
confirmar fica **pendente para a equipe** em `/auditoria` › Operações — nunca repetido sozinho. Resposta incerta da economia também fica
pendente (nunca é tratada como "não pago").

**Modo seguro:** se o diário da auditoria parar de gravar, o armazém recusa comprar, subir de nível, vender, retirar, pegar o núcleo de
novo, recolher e dar armazém, com aviso; guardar, puxar baús e consultar continuam. **Log técnico:** avisos e erros em
`mods/ImperiumHub_ImperiumCore/logs/ImperiumArmazem/AAAA-MM-DD.jsonl`; o diário próprio continua em `dados/diario/`.

**Limites honestos:** baús e inventários são gravados pelo Hytale no tempo dele — uma queda entre a gravação do armazém e a do mundo pode
deixar diferença (a retirada grava o estoque antes de entregar, para o risco ser "falta pendente" e não duplicação).

## Perguntas frequentes
- **Meu VIP acabou. Perco os itens?** Não. O estoque fica; o armazém só deixa de aceitar além da capacidade sem VIP. Retirar é sempre livre.
- **Por que meu item encantado não entra?** Só itens simples entram, para não apagar dados especiais (encantamento, nome, nível, desgaste).
- **Como mudo o núcleo de lugar?** Use "Recolher" na tela (o estoque fica) e coloque o núcleo de novo. Perdeu o item? `/armazem nucleo`.
- **Aliados do clã podem abrir?** Não. Só o dono e os membros com permissão de baús no SimpleClaims.
- **Por que alguns baús não foram puxados?** Só baús em pedaços do mundo já carregados entram, até `maxBausPorPuxada` por vez, e os de
  `bausIgnorados` nunca.
- **Os valores aparecem como "R$".** Nesta versão o símbolo da moeda é fixo; os valores seguem a economia do seu servidor.
- **Não consigo melhorar o nível.** Falta a permissão do nível (`niveis[].permissao`) ou dinheiro; veja o requisito na aba Níveis.

## Histórico de versões
- **1.2.4** (23/12/2026) — moeda do servidor pelo ImperiumCore 1.4.4+ (antes "R$" fixo); classes de rank de fábrica de exemplo (`iniciante`…`lenda`, `prestigio`).
- **1.2.3** (23/12/2026) — aviso de licença (`LICENSE.txt`, pt/en) dentro do jar; nada muda no jogo.
- **1.2.2** — o motivo da recusa da carteira (saldo insuficiente, economia indisponível, recusado) sai no idioma de quem compra ou
  melhora.
- **1.2.1** — opções editáveis no painel de configurações do ImperiumCore 1.4+.
- **1.2.0** — auditoria central do ImperiumCore, operação única em cobranças, vendas, retiradas e ações da equipe, modo seguro, idioma por
  jogador e inglês revisado.
- **1.1.0** — painel no molde padrão, painel de ADM em tela, entrada no Menu do Reino, textos pt-BR e en-US.
- **1.0.1** — revisão de segurança e espelho opcional no banco (MariaDB/MySQL).
- **1.0.0** — primeira versão: núcleo, estoque virtual, níveis, puxar baús e venda.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.md) | Banco do jogador, com extrato e rendimento diário. |
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.md) | Guerra de clãs. |
| <img src="../ImperiumGeradores/icone.png" alt="" width="32"> | [ImperiumGeradores](../ImperiumGeradores/README.md) | Geradores de drops de criaturas, sem lag. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.md) | Baú que vende sozinho pelo preço da loja. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.md) | Opções extras para terrenos (SimpleClaims). |
