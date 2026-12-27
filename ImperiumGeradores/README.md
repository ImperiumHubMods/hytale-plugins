![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumGeradores-1.2.6)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumgeradores)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumGeradores — geradores de criaturas sem lag e com teto de produção

> Versão 1.2.6 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O Hytale não tem "spawner" para o jogador. O ImperiumGeradores cria **blocos geradores** com visual próprio: cada um produz os itens de uma criatura (galinha, zumbi, espíritos, golens…) sorteando a **tabela de drop oficial do jogo**, sem fazer nenhuma criatura nascer. Zero entidade, zero IA, zero lag de fazenda.

Em cima do bloco aparece a criatura parada (um objeto de cenário, sem IA, sem colisão e nunca gravado no mundo) e um nome flutuante com tipo, pilha, nível e dono.

Para não virar fazenda AFK nem torneira de dinheiro, o gerador **só trabalha com o dono por perto**, guarda no máximo 2 horas de produção e respeita tetos: itens vendáveis e valor por bloco por hora, valor por dono por dia e valor do servidor inteiro por hora. Passou do teto, o que é vendável deixa de sair; o resto (couro, ossos, essências…) continua.

O jogador coleta com **F no bloco**, empilha até 8 unidades no mesmo bloco e melhora até o nível 5 pagando com dinheiro do jogo. Quebrar devolve as unidades com o nível e tudo o que estava guardado.

## Recursos
- 18 tipos prontos (animais, monstros, espíritos e golens), cada um com item, ícone, textura e modelo em cima do bloco.
- Produção pela tabela de drop oficial; a lista `itensFora` impede que itens de progressão saiam do gerador.
- Empilhar (até 8) e 5 níveis de melhoria (×1 a ×2), com custo proporcional ao preço do tipo.
- Só produz com o dono a até 64 blocos e o pedaço do mundo já carregado (nunca carrega chunk).
- Tetos por categoria (itens e valor por bloco/hora), por dono/dia (maior por permissão) e do servidor/hora.
- Limites por jogador (maior por permissão), por tipo e por pedaço do mapa.
- Mundos bloqueados para colocar geradores (regex).
- Só o dono e a equipe usam, batem e quebram; explosão nunca quebra.
- Telas para o jogador e painel da equipe, com assistente "Dar gerador".
- Auditoria central com operação única: coletar, devolver e dar nunca entregam em dobro.

## Telas
Todas as telas seguem o molde padrão das telas Imperium: caminho no topo, **Voltar**, **Início**, abas, ação perigosa com **Confirmar/Cancelar** e, com o ImperiumEssentials, **Voltar ao menu**. A tela chama o mesmo serviço do comando: as permissões e regras são as mesmas — a tela nunca libera mais do que o comando. O comando sem argumento abre a tela; os subcomandos continuam como atalhos no chat.

- **Meus geradores** (`/geradores`, ou Menu do Reino › Dinheiro › Geradores, com selo "p/ coletar" quando há algo guardado): lista com nível, pilha, lugar e o que está guardado; **Detalhes**, **Melhorar** (mostra o preço e pede confirmação antes de cobrar) e **Coletar os de perto** (os seus a até 32 blocos). Aba **Preços e níveis**.
- **Painel da equipe** (`/geradoresadm`, ou Menu do Reino › Equipe › Geradores (equipe)): Situação (status, recarregar), Geradores (jogador → geradores → detalhes e **Remover**, com confirmação) e o assistente **Dar gerador** (tipo → jogador → quantidade e nível → confirmar).
- Ficam no chat: `/geradores empilhar` (usa o item da mão) e `/geradoresadm teste …` (ferramentas de teste, dependem de posição exata no mundo).
- Listas longas em páginas; sugestões (Tab) nos argumentos dos comandos.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/geradores` (alias `/gerador`) | `/geradores` | Abre a tela dos seus geradores | livre | Tela |
| `/geradores lista` | `/geradores lista` | Lista os seus geradores no chat | livre | Chat |
| `/geradores coletar` | `/geradores coletar` | Coleta dos seus geradores a até 32 blocos | livre | Chat |
| `/geradores empilhar` | `/geradores empilhar` | Empilha o gerador da mão num igual a até 6 blocos | livre | Chat |
| `/geradores melhorar` | `/geradores melhorar [id]` | Sobe o nível do gerador (cobra em dinheiro do jogo) | livre | Chat |
| `/geradores precos` | `/geradores precos` | Tipos, preços e categorias | livre | Chat |
| `/geradores ajuda` | `/geradores ajuda` | Explica como usar | livre | Chat |

No bloco: **F** coleta; **F com um gerador igual na mão** empilha.

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/geradoresadm` | `/geradoresadm` | Abre o painel da equipe | `imperiumgeradores.admin` | Tela |
| `/geradoresadm status` | `/geradoresadm status` | Resumo do plugin | `imperiumgeradores.admin` | Chat |
| `/geradoresadm recarregar` | `/geradoresadm recarregar` | Relê config, idiomas e preços | `imperiumgeradores.admin` | Chat |
| `/geradoresadm lista` | `/geradoresadm lista [--nick=<nick>]` | Lista os geradores (todos ou de um jogador) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm info` | `/geradoresadm info <id>` | Detalhes de um gerador | `imperiumgeradores.admin` | Chat |
| `/geradoresadm dar` | `/geradoresadm dar <tipo> <nick> <qtd> [--nivel=<n>]` | Entrega geradores ao jogador | `imperiumgeradores.admin` | Chat |
| `/geradoresadm remover` | `/geradoresadm remover <id>` | Remove um gerador do registro | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste colocar` | `/geradoresadm teste colocar <tipo> <x> <y> <z> [--pilha=<n>] [--nivel=<n>]` | Gerador de teste (só com `permitirTestes`) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste produzir` | `/geradoresadm teste produzir <id> <horas>` | Simula horas de produção (só com `permitirTestes`) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste novahora` | `/geradoresadm teste novahora <id>` | Vira a hora do teto (só com `permitirTestes`) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste coletar` | `/geradoresadm teste coletar <id> <ref>` | Coleta no chão como operação única (mesma `ref` = repetida; só com `permitirTestes`) | `imperiumgeradores.admin` | Chat |
| `/geradoresadm teste quebrar` | `/geradoresadm teste quebrar <id>` | Tira o bloco e devolve tudo no chão, sem jogador (só com `permitirTestes`) | `imperiumgeradores.admin` | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumgeradores.admin` | Administração | `/geradoresadm` (tela e subcomandos); usar e quebrar geradores de outros |
| `imperiumgeradores.limite.<n>` | Ranks/grupos | Até `<n>` blocos de gerador (vale o maior; acima do padrão `limites.porJogador`, até 64) |
| `imperiumgeradores.teto.veterano` | Ranks/grupos | Teto diário de 25.000 (nome e valor editáveis em `limites.reaisDiaPorPermissao`) |
| `imperiumgeradores.teto.elite` | Ranks/grupos | Teto diário de 35.000 (editável em `limites.reaisDiaPorPermissao`) |
| `imperiumgeradores.teto.mestre` | Ranks/grupos | Teto diário de 45.000 (editável em `limites.reaisDiaPorPermissao`) |
| `imperiumgeradores.teto.heroi` | Ranks/grupos | Teto diário de 55.000 (editável em `limites.reaisDiaPorPermissao`) |
| `imperiumgeradores.teto.lenda` | Ranks/grupos | Teto diário de 70.000 (editável em `limites.reaisDiaPorPermissao`) |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (vanish do EssentialsPlus) nas sugestões de nick |

Os nós `imperiumgeradores.teto.*` vêm com nomes de exemplo; troque as chaves de `limites.reaisDiaPorPermissao` pelos nomes que quiser (ex.: `imperiumgeradores.teto.vip`). Os comandos de jogador são livres para todos.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumGeradores/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor para as mensagens |
| `prefixo` | `&8[&6Geradores&8] &r` | Prefixo no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso para virar o dia (troque para o do seu servidor) |
| `arquivoLoja` | `GilloDaby_BetterShopAuction/Shop/shop.json` | Loja que define o que é vendável e por quanto (relativo a `mods/`; vale o maior preço de venda de cada item) |
| `precosExtras` | `{}` | Preços de venda extras (id do item → valor), somados aos da loja |
| `cicloSegundos` | `60` | Ciclo de produção |
| `raioDono` | `64` | Distância máxima do dono (0 = basta o pedaço carregado) |
| `horasArmazem` | `2.0` | Horas de produção que cabem no gerador |
| `pilhaMaxima` | `8` | Unidades por bloco |
| `mundosBloqueados` | `["minijogos.*","instance-.*",".*masmorra.*"]` | Mundos onde não se coloca gerador (regex) |
| `itensFora` | `Upgrade_.*`, `.*Key.*`, `Coffer_.*`, `Weapon_.*`, `Armor_.*`, `Tool_.*`, `Recipe_.*`, `.*Lootbox.*`, `.*_Chave.*` | Itens que o gerador nunca produz (regex) |
| `limites.porJogador` | `4` | Blocos por jogador |
| `limites.mesmoTipoPorJogador` | `5` | Blocos do mesmo tipo por jogador |
| `limites.porChunk` | `4` | Blocos por pedaço do mapa (qualquer dono) |
| `limites.reaisDiaJogador` | `15000` | Teto diário de valor vendável por dono (0 = sem) |
| `limites.reaisDiaPorPermissao` | 5 permissões `imperiumgeradores.teto.*` | Teto diário maior por permissão (vale o maior) |
| `limites.reaisHoraServidor` | `400000` | Teto por hora do servidor inteiro (0 = sem) |
| `niveis` | 1: ×1,00 · 2: ×1,25 (0,25) · 3: ×1,5 (0,5) · 4: ×1,75 (0,75) · 5: ×2 (1,0) | `nivel`, `multiplicador` e `custo` (fator × preço do tipo × unidades) |
| `categorias` | basica 20/600 · comum 30/1200 · intermediaria 40/2000 · boa 80/3500 · avancada 160/5500 · fimdejogo 320/8000 | `nome`, `itensVendaveisHora`, `reaisHora`, `cor` |
| `tipos` | 18 tipos (`galinha`, `porco`, `vaca`, `ovelha`, `esqueleto`, `zumbi`, `aranha`, `goblin_mineiro`, `espirito_raiz`, `espirito_brasa`, `espirito_gelo`, `espirito_trovao`, `golem_acofogo`, `golem_trovao`, `golem_terra`, `golem_gelo`, `golem_chama`, `golem_areia`) | `item`, `nome`, `modelo`, `escalaModelo`, `categoria`, `abatesHora`, `drops` (`lista`, `chance`), `preco`, `loja` |
| `vitrine.ligada` | `true` | Mostra criatura e nome em cima do bloco |
| `vitrine.modelo` | `true` | Mostra o modelo (false = só o nome) |
| `vitrine.altura` | `1.0` | Altura do modelo acima do bloco |
| `vitrine.alturaNome` | `2.1` | Altura do nome flutuante |
| `diasDeLog` | `14` | Dias de diário local guardados |
| `permitirTestes` | `false` | Libera `/geradoresadm teste` (só para testes; deixe `false` em servidor aberto) |

O campo `loja` de cada tipo é só um rótulo mostrado em `/geradores precos` (onde o bloco é vendido). Os padrões (`iniciante`, `aprendiz`, `veterano`, `elite`, `mestre`, `heroi`, `lenda`) são nomes de exemplo: troque pelo nome das suas lojas ou deixe vazio.

Sem a loja do BetterShopAuction e sem `precosExtras`, nenhum item conta como "vendável": os tetos em valor não cortam nada e só os limites de blocos seguram a produção.

Dados: `mods/ImperiumHub_ImperiumGeradores/dados/geradores.json` (registro; gravado a cada 60 s e ao desligar; se ficar ilegível, o plugin entra em modo bloqueado e nada é gravado por cima) e `dados/diario/AAAA-MM-DD.log`.
Recarregar: `/geradoresadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
O ImperiumGeradores registra a sua classe de config no painel do ImperiumCore. Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pela faixa da classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e a troca vai para a auditoria. Estruturas (`tipos`, `categorias`, `niveis`, `limites.reaisDiaPorPermissao`) aparecem só para leitura; a trava de testes `permitirTestes` não aparece na tela.

As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree imperiumgeradores`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/geradoresadm recarregar` (o plugin funciona igual e só avisa no log que a tela não está disponível).

## Banco de dados (opcional)
O ImperiumGeradores funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos JSON na pasta do plugin; a auditoria fica no diário local do ImperiumCore. Todas as funções funcionam.
- **Com banco MariaDB/MySQL:** o plugin copia (espelha) os dados para a tabela `geradores_espelho` — útil para sites, painéis e backup. O que vai: `gerador` (cada gerador colocado: dono, nível, itens guardados) e `dono_dia` (valor vendido no dia por dono). O **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do banco. Só o que mudou é gravado; o que sumiu do arquivo é apagado do banco. Banco fora: o jogo segue e a pendência é reenviada sozinha quando o banco volta.

O espelho **só liga** se existir o arquivo `mods/ImperiumHub_ImperiumCore/espelho.json` com os dados da conexão (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Sem esse arquivo, fica só no disco; `"ligado": false` desliga. O log da partida diz se o espelho ligou. O plugin não cria a tabela sozinho; crie no seu banco:

```sql
CREATE TABLE IF NOT EXISTS geradores_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para o painel de configurações). Itens, ícones, texturas e modelos vão dentro do jar.

**Integra com (opcional — funciona sem)**
- **VaultUnlocked** (com um plugin de economia) — cobra as melhorias e o empilhar num bloco já melhorado. Sem ele, essas cobranças são recusadas; o resto funciona.
- **BetterShopAuction** — o plugin só **lê** o arquivo da loja (`arquivoLoja`) para saber o que é vendável e por quanto, base dos tetos em valor. Outra loja: use `precosExtras`.
- **ImperiumEssentials 1.4.2+** — a tela aparece no Menu do Reino (categoria Dinheiro, com selo quando há o que coletar) e o painel da equipe em Equipe; as telas ganham **Voltar ao menu**. Sendo ele a economia (1.4.3+), as recusas de cobrança vêm com motivo e são separadas das respostas incertas.
- **EssentialsPlus** — jogadores invisíveis (`/vanish`) não aparecem nas sugestões de nick para quem não tem `imperium.ver-invisiveis`. Não é chamado para mais nada.
- **LuckPerms** — declarado só para ordem de carga; os limites e tetos por permissão funcionam com qualquer sistema de permissões. Com o Core 1.4+, os nós aparecem no `/lp tree` e no editor web.

**Recomendados**
- Uma loja que venda os blocos de gerador (ex.: **ImperiumMercador** ou **BetterShopAuction**) — ou entregue com `/geradoresadm dar`.
- **LuckPerms** com ranks (ex.: **ImperiumRankup**) — para dar limites e tetos maiores por rank.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| Alec's Animal Husbandry | Convive (automático) | A criatura de vitrine do gerador não é um NPC (é só um modelo parado, sem IA e sem gravação no mundo), então a Lanterna de Alma desse mod não consegue capturá-la: não há como duplicar bicho. | Nada; podem ficar juntos. |

## Instalação
1. Pare o servidor.
2. Coloque em `mods/` os jars do ImperiumCore (1.3.3+), do ImperiumGeradores e, se quiser, do VaultUnlocked (com um plugin de economia) e do BetterShopAuction.
3. Suba o servidor (a pasta `mods/ImperiumHub_ImperiumGeradores/` é criada com o `config.json`).
4. Ponha os itens `ImperiumTale_Gerador_*` à venda na sua loja (ou entregue com `/geradoresadm dar`).
5. Ajuste tetos, limites, tipos, `fusoHorario` e os rótulos `loja` no `config.json` e dê as permissões de limite/teto aos seus ranks.
6. Rode `/geradoresadm recarregar`.

Para desinstalar, tire o jar: os blocos colocados viram "bloco desconhecido" e o registro fica em `dados/`. Antes, se quiser devolver, use `/geradoresadm lista` e `dar`.

## Como traduzir
- Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` vem completo, com códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores.
- Na primeira partida o plugin copia os arquivos para `mods/ImperiumHub_ImperiumGeradores/idiomas/`; edite a cópia e use `/geradoresadm recarregar`. Chave que faltar na cópia vem do arquivo original.
- Telas e chat (inclusive a resposta do F no bloco) seguem o idioma do jogo de quem vê (pt → pt-BR, en → en-US, e os da comunidade); outro idioma → o `idioma` do config.
- Outros idiomas (es-ES, fr-FR…), sem recompilar: `/imperiumcore idioma exportar ImperiumGeradores` grava o modelo com todas as chaves → copie para `idiomas/<codigo>.lang` → traduza depois do `=` (mantendo `{{marcadores}}` e `&cores`) → `/imperiumcore idioma conferir ImperiumGeradores <codigo>` → reinicie. As descrições dos comandos no `/help` ficam em pt-BR/en-US (estão no jar). Os nomes dos tipos exibidos vêm da chave `nome` de cada tipo no config.

## Auditoria e logs
Os geradores gravam na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes e, se houver banco, cópia nele; consulta em `/auditoria`, Menu do Reino › Equipe), sempre com mundo e posição do bloco:
- `gerador.colocar` (tipo, nível; recusas: limite, limite do tipo, limite do pedaço, mundo bloqueado, tipo desligado) e `gerador.colocar.desfeito` (outra proteção cancelou a colocação).
- `gerador.quebrar` (o que estava guardado) e `item.gerador.devolver` (o gerador com o nível + o guardado; quem recebeu ou "no chão").
- `item.gerador.coletar` — um por gerador, com o conteúdo coletado e o que ficou (inventário cheio).
- `gerador.empilhar` e `dinheiro.gerador.melhorar` — valor cobrado e **saldo antes/depois** (e o nível antes/depois); `dinheiro.gerador.estorno` quando uma cobrança precisa voltar.
- `item.gerador.dar` (equipe dá geradores), `admin.gerador.remover` (com o guardado perdido), `gerador.remover` (sistema: o bloco sumiu do mundo), `admin.gerador.ver`, `admin.painel.abrir`, `admin.recarregar`, `admin.teste`, `gerador.dados.ilegivel` e a retomada depois de uma queda.

**Nada entregue em dobro.** Coletar, devolver o gerador quebrado, estornar cobrança e "dar" da equipe são **operações únicas** do Core: o id é gravado como pendente **antes** de entregar e concluído depois. A prova do plugin é o id da operação gravado no próprio `dados/geradores.json`, na mesma gravação atômica do efeito. Na coleta o que sai do gerador é **gravado antes** de ir ao inventário; na devolução o gerador quebrado só sai do registro depois de entregue — uma queda no meio nunca deixa os itens no gerador e no jogador ao mesmo tempo. Clique duplo ou dois admins com o mesmo pedido → "pedido já registrado". Se o servidor cair no meio, na volta só a prova decide: entrega gravada → concluída; gravado que nada saiu → desfeita; qualquer dúvida → **pendente para a equipe** em `/auditoria` › Operações, nunca repetida nem desfeita sozinha. Geradores dados pela equipe levam uma marca invisível de origem (id da operação).

**Economia em três estados.** Cada cobrança ou estorno pelo VaultUnlocked termina em OK, RECUSADO (com certeza nada mexeu: economia ausente, saldo insuficiente, valor inválido ou recusa com código `RECUSADO:` do ImperiumEssentials 1.4.3+) ou INCERTO (sem resposta clara). Resposta incerta nunca é contada como feita nem repetida: fica pendente para a equipe.

**Modo seguro.** Se o diário da auditoria parar de gravar, nada que entrega itens acontece: coletar, quebrar o gerador (a devolução) e "dar" da equipe são recusados com aviso; empilhar que custaria dinheiro também. Produção, consultas, telas, melhorar e remover seguem. A devolução de um gerador já quebrado espera e é tentada de novo sozinha quando o registro volta.

**Log técnico.** Avisos e erros vão para `mods/ImperiumHub_ImperiumCore/logs/ImperiumGeradores/AAAA-MM-DD.jsonl` com o id da operação (ou do gerador) como correlação; falhas tratadas nunca são engolidas. O diário local `dados/diario/AAAA-MM-DD.log` continua (colocar, empilhar, melhorar, coletar, quebrar, teto). O botão de tela é registrado como o admin que o apertou.

**O que não é registrado:** a produção de cada ciclo (só o corte pelo teto vai ao diário local); o saldo da carteira é do provedor de economia — registramos o antes/depois que ele informou; o inventário do jogador depois da entrega é salvo pelo Hytale (o plugin pede o salvamento na hora; itens no chão dependem do salvamento do mundo, a cada 10 s).

## Perguntas frequentes
**Nasce alguma criatura?** Não. O gerador sorteia a tabela de drop da criatura; a figura em cima do bloco é só cenário.

**Meu gerador parou.** Ele só trabalha com você a até 64 blocos e guarda no máximo 2 horas de produção — colete para ele voltar.

**Por que alguns itens pararam de sair?** O teto por hora (bloco), por dia (dono) ou por hora (servidor) foi atingido. Itens não vendáveis continuam saindo.

**Quebrar e recolocar zera o teto da hora?** Não. A janela do teto fica guardada por dono e tipo e continua de onde parou.

**Posso colocar gerador em masmorra ou minijogo?** Não nos mundos listados em `mundosBloqueados`.

**Os valores aparecem com "R$".** O símbolo da moeda é fixo nesta versão.

**Não uso o BetterShopAuction.** Tudo funciona; defina os preços de venda em `precosExtras` para os tetos em valor valerem, ou aponte `arquivoLoja` para vazio.

## Histórico de versões
- **1.2.6** (23/12/2026) — moeda do servidor pelo ImperiumCore 1.4.4+ (antes "R$" fixo); tetos por permissão e rótulos `loja` de fábrica com ranks de exemplo (`veterano`…`lenda`).
- **1.2.5** (23/12/2026) — aviso de licença (`LICENSE.txt`, pt/en) dentro do jar; nada muda no jogo.
- **1.2.4** (23/12/2026) — resumo, recarregar e info da equipe, motivo da recusa da carteira e o "Nível N guardado" do item no idioma
  de quem lê (pt-BR ou en-US).
- **1.2.3** (23/12/2026) — opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- **1.2.2** (23/12/2026) — economia em três estados: só a recusa com código (`RECUSADO:`) conta como "nada saiu"; o resto fica pendente para a equipe.
- **1.2.1** (23/12/2026) — revisão de segurança: `geradores.json` ilegível = modo bloqueado; cobranças incertas pendentes; pedidos da equipe sem duplicar; ator real do botão de tela.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore 1.3, operações únicas com prova no arquivo de dados, modo seguro, idioma de cada jogador no chat e log técnico.
- **1.1.0** (23/12/2026) — telas para o jogador e painel da equipe, entrada no Menu do Reino, sugestões de argumentos, textos em pt-BR e en-US.
- **1.0.2** (22/12/2026) — espelho opcional dos dados em banco MariaDB/MySQL e revisão de segurança.
- **1.0.0** (22/12/2026) — primeira versão: 18 tipos de gerador, empilhar, melhorar e tetos de produção.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.md) | Armazém virtual do clã no terreno. |
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.md) | Banco do jogador, com extrato e rendimento diário. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.md) | Blocos da sorte. |
