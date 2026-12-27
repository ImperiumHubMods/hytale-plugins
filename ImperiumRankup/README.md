![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumRankup-1.5.2)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumrankup)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumRankup — ranks, rankup e prestígios com cerimônia de promoção e editor visual no jogo

> Versão 1.5.2 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O ImperiumRankup cria uma **escada de ranks** para o seu servidor. O jogador junta o que o próximo rank pede (dinheiro, nível,
tempo de jogo, itens, permissões) e usa `/rankup` para subir. Cada subida pode trocar o grupo de permissão, rodar comandos e virar
uma **cerimônia de promoção**: título grande, som e partícula para quem subiu e anúncio para todos. Quando o jogador muda de
**categoria** (por exemplo, de "Plebeu" para "Militar"), o anúncio é especial: som e título na tela de todos os online.

Depois do topo, o servidor pode liberar **prestígios**: o jogador recomeça a escada (opcional) e ganha um título de prestígio.

Tudo se configura **dentro do jogo** pelo editor visual (`/rankup3 editor`), com abas para ranks, custos, recompensas, mensagens,
prestígios e geral. O `config.json` continua sendo a fonte da verdade; o editor grava nele na hora, sem reiniciar.

Foi inspirado no Rankup 3 do Minecraft: os nomes dos placeholders são os mesmos, o que facilita a migração.

## Recursos
- `/rankup` com confirmação por **tela**, por **texto** (digitar de novo) ou sem confirmação.
- `/ranks`: tela com a escada inteira (concluído / você / próximo / bloqueado), barra de progresso, requisitos com ✔/✖ e o que o
  próximo rank desbloqueia. Sem tela: lista no chat.
- `/maxrankup`: tela que mostra até onde dá para subir e quanto vai custar; confirma e sobe quantos ranks der de uma vez, sem nunca
  gastar mais do que a tela mostrou.
- Prestígios (`/prestige`, `/prestiges`) depois do topo, com volta opcional ao rank inicial.
- Requisitos: `dinheiro`, `nivel-rpg` (RPGLeveling), `nivel-mmo` (MMOSkillTree), `tempo-jogo` (contado pelo próprio plugin, em modo
  **online** ou **ativo**), `permissao`, `grupo`, `item`, `placeholder` (PlaceholderAPI).
- **Cerimônia de promoção:** título, som e partícula a cada rank; campo opcional `categoria` em cada rank e anúncio especial (som e
  título para todos) ao trocar de categoria. O `/maxrankup` faz um anúncio só, no fim.
- Recompensas ao subir com prefixos `[console]`, `[jogador]`, `[mensagem]`, `[anuncio]`, `[discord]`, `[titulo] título | subtítulo`.
- Troca de grupo segura: só troca o grupo de rank; nunca remove os grupos protegidos (VIP, staff…).
- Placeholders `%rankup_...%` (mesmos nomes do Rankup 3).
- Anúncio no Discord por webhook ou pelo DiscordBridge.
- Dados por jogador em JSON (padrão) ou MySQL/MariaDB.
- Rankup e prestígio cobrados **uma vez só**, mesmo com clique duplo, dois admins ao mesmo tempo ou queda do servidor.
- Idiomas pt-BR e en-US completos; cada jogador vê no idioma do próprio jogo.
- Escada de exemplo genérica com 7 ranks em 3 categorias (de Novato a Lenda) e 3 prestígios (desligados) — configure a sua
  escada inteira (quantos ranks quiser, nomes, custos, grupos e recompensas) no `/rankup3 editor` ou no `config.json`.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- **Escada de ranks** — `/ranks` (ou `/escada`): a escada, o seu progresso, os requisitos e o modo do tempo de jogo que está valendo.
- **Confirmação do rankup/prestígio** — `/rankup` e `/prestige` (com `geral.confirmacao = "tela"`): mostra o destino, o custo e os
  requisitos; a confirmação executa exatamente o que mostrou.
- **Subir o máximo** — `/maxrankup`.
- **Prestígios** — `/prestiges`.
- **Rankup (admin)** — `/rankup3` (permissão `imperiumrankup.admin`): ver um jogador, forçar rankup/prestígio, definir rank
  (escolhendo o rank numa lista), somar tempo, resetar — com confirmação, escolhendo o jogador numa lista dos que estão online.
- **Editor da escada** — `/rankup3 editor`: ranks (com o campo Categoria), custos, recompensas, mensagens, prestígios e geral (com os
  interruptores da cerimônia).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Personagem e evolução › Subir o máximo** e **Personagem e evolução ›
Prestígios**; **Equipe › Rankup (admin)**. O cartão do jogador no Menu do Reino mostra o **Rank do Reino**.

As telas seguem o molde padrão das telas Imperium: caminho no topo, abas, **Voltar**, **Início**, **Voltar ao menu** (só com o
ImperiumEssentials) e **Fechar**; ação perigosa pede **Confirmar/Cancelar**. A tela chama o mesmo serviço do comando, nunca libera
mais do que ele, e usa o idioma do jogo de quem vê.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /rankup | `/rankup` | Sobe para o próximo rank (com confirmação conforme a config) | livre | Tela (se `geral.confirmacao = "tela"`); senão chat |
| /ranks (apelido `/escada`) | `/ranks` | Mostra a escada de ranks e o seu progresso | livre | Tela (se `geral.ranksEmTela = true`); senão chat |
| /maxrankup (apelido `/rankupmax`) | `/maxrankup` | Abre a tela para subir o máximo de ranks de uma vez | livre | Tela |
| agora | `/maxrankup agora` | Sobe agora todos os ranks que puder, sem tela | livre | Chat |
| /prestige (apelido `/prestigio`) | `/prestige` | Sobe de prestígio (precisa estar no topo) | livre | Tela (confirmação, se `geral.confirmacao = "tela"`); senão chat |
| /prestiges (apelido `/prestigios`) | `/prestiges` | Lista os prestígios e o que cada um dá | livre | Tela |
| chat | `/prestiges chat` | Lista os prestígios no chat | livre | Chat |

### Administração (`imperiumrankup.admin`)
Comando principal `/rankup3` (apelido `/irankup`). Sem subcomando, abre a tela de administração.

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /rankup3 | `/rankup3` | Abre a tela de administração | `imperiumrankup.admin` | Tela |
| reload | `/rankup3 reload` | Relê o `config.json`, os idiomas e as integrações (espera as subidas em curso) | `imperiumrankup.admin` | Chat |
| editor | `/rankup3 editor` | Abre o editor visual da escada | `imperiumrankup.admin` | Tela |
| forcerankup | `/rankup3 forcerankup <jogador>` | Sobe o jogador um rank sem requisitos e sem cobrar | `imperiumrankup.admin` | Chat |
| forceprestige | `/rankup3 forceprestige <jogador>` | Sobe o prestígio do jogador sem requisitos | `imperiumrankup.admin` | Chat |
| setrank | `/rankup3 setrank <jogador> <rank>` | Coloca o jogador num rank | `imperiumrankup.admin` | Chat |
| info | `/rankup3 info <jogador>` | Mostra rank, próximo, prestígio, tempo de jogo e requisitos | `imperiumrankup.admin` | Chat |
| tempo | `/rankup3 tempo <jogador> <minutos>` | Soma (ou subtrai, com número negativo) minutos de tempo de jogo | `imperiumrankup.admin` | Chat |
| resetar | `/rankup3 resetar <jogador>` | Volta o jogador ao rank inicial, zera o prestígio e tira os grupos de prestígio | `imperiumrankup.admin` | Chat |
| teste | `/rankup3 teste <nick> <valor> <ref>` | Prova a entrega única do crédito de recompensa (só com `permitirTestes`) | `imperiumrankup.admin` | Chat |

Apelidos extras podem ser definidos em `geral.apelidos` (valem depois de reiniciar o servidor).

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumrankup.admin` | Administradores | Todos os subcomandos de `/rankup3`, incluindo o editor, e a opção "Rankup (admin)" no Menu do Reino |

Os comandos de jogador não exigem permissão. Requisitos do tipo `permissao` usam o nó que você escrever em `alvo`.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumRankup/config.json` (criado no primeiro início a partir da escada de exemplo). Recarregar:
`/rankup3 reload` (o editor já grava e aplica sozinho).

| Chave | Padrão | O que faz |
|---|---|---|
| `permitirTestes` | `false` | Libera `/rankup3 teste` (só para teste; deixe `false`) |
| `geral.idioma` | `pt-BR` | Idioma padrão das mensagens (`pt-BR` ou `en-US`) |
| `geral.idiomaPorJogador` | `true` | Cada jogador vê no idioma do próprio jogo |
| `geral.prefixo` | vazio | Prefixo antes das mensagens do plugin |
| `geral.confirmacao` | `tela` | Confirmação do `/rankup` e `/prestige`: `tela`, `texto` ou `nenhuma` |
| `geral.segundosConfirmacao` | `15` | Tempo para repetir o comando no modo `texto` |
| `geral.cooldownSegundos` | `0` | Espera mínima entre duas subidas (0 = sem espera) |
| `geral.anunciarPublico` | `true` | Interruptor geral dos anúncios públicos de subida |
| `geral.tituloAoSubir` | `true` | Título grande na tela de quem subiu |
| `geral.ranksEmTela` | `true` | `/ranks` abre a tela (false = só chat) |
| `geral.requisitosSemIntegracao` | `ignorar` | Requisito de mod ausente (RPG, MMO, PlaceholderAPI): `ignorar` (conta como cumprido) ou `bloquear` |
| `geral.rankInicial` | `default` | Id do rank de quem ainda não tem rank (vazio = primeiro da escada) |
| `geral.autosaveMinutos` | `5` | Intervalo da gravação automática dos jogadores |
| `geral.apelidos` | `ranks: escada`, `prestige: prestigio`, `prestiges: prestigios`, `maxrankup: rankupmax`, `rankup3: irankup` | Apelidos extras dos comandos (lidos ao iniciar o servidor) |
| `anuncios.cadaRank` | `true` | Anunciar a todos cada subida de rank (exige também `geral.anunciarPublico`) |
| `anuncios.trocaCategoria` | `true` | Anúncio especial (chat, som e título para todos) quando o jogador muda de categoria |
| `anuncios.tituloParaTodosNaCategoria` | `true` | Na troca de categoria, título grande também na tela de todos os online (false = só no chat) |
| `anuncios.somSubida` | `SFX_Discovery_Z1_Short` | Som para quem subiu (id de som do jogo; vazio = sem som) |
| `anuncios.somCategoria` | `SFX_Event_Chapter_1_Complete_Sting` | Som para todos na troca de categoria (vazio = sem som) |
| `anuncios.particulaSubida` | `Upgrade_Celebration` | Partícula em volta de quem subiu (id de partícula do jogo; vazio = sem) |
| `anuncios.particulaCategoria` | `Effect_Crown_Gold` | Partícula em volta de quem trocou de categoria |
| `grupos.trocarGrupo` | `true` | Troca o grupo de permissão ao subir |
| `grupos.provedor` | `auto` | `auto` (LuckPerms se houver, senão grupos do Hytale), `luckperms`, `hytale` ou `nenhum` |
| `grupos.protegidos` | `vip, vip+, mvp, admin, moderador, staff, OP` | Grupos que o plugin nunca remove (ajuste aos nomes dos seus grupos) |
| `economia.simbolo` | vazio | Símbolo antes dos valores (vazio = moeda do servidor pelo ImperiumCore 1.4.4+; aí `formato` e `casasDecimais` vêm de lá) |
| `economia.formato` | `pt-BR` | `pt-BR` (1.000,50) ou `en-US` (1,000.50) |
| `economia.casasDecimais` | `0` | Casas decimais mostradas |
| `economia.usarFormatoDaEconomia` | `false` | Usar a formatação da própria economia (VaultUnlocked) |
| `discord.modo` | `auto` | `auto` (webhook se preenchido, senão DiscordBridge), `webhook`, `discordbridge` ou `desligado` |
| `discord.webhookUrl` | vazio | URL do webhook do canal (é segredo: nunca publique) |
| `discord.nomeWebhook` | `ImperiumRankup` | Nome mostrado no Discord ao usar webhook |
| `discord.anunciarRankup` | `false` | Anunciar cada rankup no Discord (além dos comandos `[discord]`) |
| `discord.anunciarPrestigio` | `false` | Anunciar cada prestígio no Discord |
| `discord.mensagemRankup` | `🎉 **{{player}}** subiu para **{{next.name}}**!` | Texto do anúncio de rankup |
| `discord.mensagemPrestigio` | `🌟 **{{player}}** alcançou o prestígio **{{next.name}}**!` | Texto do anúncio de prestígio |
| `armazenamento.tipo` | `json` | `json` (um arquivo por jogador em `dados/jogadores/`) ou `mysql` |
| `armazenamento.mysqlUrl` | `jdbc:mariadb://127.0.0.1:3306/hytale` | Endereço JDBC do banco (exemplo; troque pelo seu) |
| `armazenamento.mysqlUsuario` | `hytale` | Usuário do banco (exemplo) |
| `armazenamento.mysqlSenha` | vazio | Senha do banco |
| `armazenamento.mysqlTabela` | `imperiumrankup_jogadores` | Tabela usada no modo `mysql` |
| `tempoDeJogo.modo` | `online` | `online` (todo o tempo conectado, AFK incluído) ou `ativo` (só conta enquanto o jogador mexe a câmera ou anda) |
| `tempoDeJogo.minutosParaInativo` | `5` | Modo ativo: parado por tantos minutos, os minutos seguintes não contam (1 a 60) |
| `tempoDeJogo.andarConta` | `true` | Modo ativo: andar também conta como atividade |
| `tempoDeJogo.distanciaMinima` | `1.5` | Modo ativo: blocos na horizontal para valer como andar |
| `prestigios.ativado` | `false` | Liga os prestígios |
| `prestigios.resetarRank` | `true` | Ao subir de prestígio, volta ao rank inicial |
| `prestigios.lista` | 3 de exemplo (Prestígio I a III) | Cada um com `id`, `nome`, `grupo`, `requisitos`, `comandos`, `mensagens` |
| `ranks` | 7 de exemplo (Novato a Lenda, categorias Iniciante/Aventureiro/Lenda) | Cada um com `id`, `nome`, `grupo` (vazio = usa o id), `categoria` (opcional), `proximo` (vazio = topo), `requisitos` (`tipo`, `valor`, `alvo`, `cobrar`), `comandos`, `desbloqueia`, `mensagens` |

**Categorias:** o campo `categoria` de cada rank é opcional e vem vazio na escada de exemplo, então de fábrica só existe o anúncio de
cada rank. Preencha a categoria dos ranks (no editor, aba Ranks, ou no `config.json`) para ganhar o anúncio especial: quando o rank de
destino tem categoria diferente da do rank atual, a mensagem pública é a do rank (ou a padrão de troca de categoria), quem subiu vê
"NOVA CATEGORIA", todos ouvem `anuncios.somCategoria` e, com `tituloParaTodosNaCategoria`, veem o título. Som, partícula e título
nunca travam a subida: se falharem, vão só para o log.

**A escada de exemplo é um ponto de partida.** Os 7 ranks vêm com custos só em dinheiro (1.000 a 250.000, sem depender de
outros mods) e as listas `desbloqueia` vêm vazias para cada servidor descrever as próprias vantagens. Antes de abrir o servidor, revise pelo
`/rankup3 editor` (ou no `config.json`) nomes, custos, grupos, recompensas e textos de cada rank, ou apague a lista e monte a sua escada.

Textos: `mods/ImperiumHub_ImperiumRankup/idiomas/pt-BR.lang` e `en-US.lang` (criados no primeiro início; a cópia editável vale mais
que a do jar).

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. Senha do
banco e webhook aparecem mascarados e não se editam pela tela. A escada (`ranks`, `prestigios.lista`) se edita no `/rankup3 editor`.

A permissão `imperiumrankup.admin` aparece no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms**
(`/lp tree imperiumrankup`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` (ou use o editor) e `/rankup3 reload`: tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos em `armazenamento.tipo`:
- **Sem banco (padrão de fábrica, `json`):** um arquivo por jogador em `dados/jogadores/`. Ranks, prestígios, tempo de jogo, cerimônia,
  telas e auditoria funcionam normalmente.
- **Com banco MariaDB/MySQL (`mysql`):** preencha `mysqlUrl`, `mysqlUsuario`, `mysqlSenha` e `mysqlTabela` com os dados do **seu**
  banco. Os dados dos jogadores passam a ficar no banco, e o plugin cria a tabela sozinho na primeira conexão. O driver JDBC é procurado
  primeiro no servidor e depois na pasta `lib/` dentro da pasta do plugin (coloque lá o `mariadb-java-client` se o log disser que não o
  achou). O resto (telas, cerimônia, auditoria) não muda.

**Cópia (espelho) para um site ou painel:** no modo `json`, o ImperiumCore pode copiar os dados para a tabela `rankup_espelho` (rank,
prestígio, minutos jogados e rankups de cada jogador). O arquivo continua sendo a fonte da verdade: só o que mudou é gravado e, se o
banco cair, a pendência é reenviada sozinha quando ele voltar. Para ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com
`"ligado": true`, `"segundos"` e o bloco `"banco"` (`host`, `porta`, `base`, `usuario`, `senha`) e crie a tabela no seu banco:

```sql
CREATE TABLE IF NOT EXISTS rankup_espelho (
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

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** (1.4.2+) — Rank do Reino no cartão do jogador, Prestígios e Subir o máximo no **Menu do Reino** (categoria
  Personagem e evolução) e Rankup (admin) em Equipe; as telas ganham **Voltar ao menu**. É também o `/money` com `op=` que paga
  recompensas em dinheiro uma vez só.
- **VaultUnlocked** — requisito `dinheiro` e cobrança do rank.
- **LuckPerms** — troca de grupo dos ranks (sem ele, grupos nativos do Hytale) e autocompletar dos nós.
- **PlaceholderAPI** — placeholders `%rankup_...%` em outros plugins e requisito `placeholder`.
- **RPGLeveling** — requisito `nivel-rpg`.
- **MMOSkillTree** — requisito `nivel-mmo`.
- **DiscordBridge** — anúncios no Discord sem webhook.

**Recomendados**
- **ImperiumDiscord** (cargo do rank no Discord) · **ImperiumBanco** (limite por rank) · uma economia compatível com VaultUnlocked e o
  LuckPerms, para usar a escada completa.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: a subida de rank cujas recompensas têm um comando `money` é recusada (nada é cobrado). Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` e `ImperiumRankup-1.5.1.jar` em `mods/`.
3. (Opcional) Instale as integrações desejadas: ImperiumEssentials, VaultUnlocked, LuckPerms, PlaceholderAPI, RPGLeveling,
   MMOSkillTree, DiscordBridge.
4. Suba o servidor; a pasta `mods/ImperiumHub_ImperiumRankup/` é criada com `config.json`, `idiomas/` e `dados/jogadores/`.
5. Dê `imperiumrankup.admin` à equipe e ajuste a escada com `/rankup3 editor` (ou edite o arquivo e use `/rankup3 reload`). Revise os
   textos de exemplo dos ranks e, se quiser o anúncio especial, preencha as categorias.

Desfazer: tirar o jar. Os dados dos jogadores ficam em `dados/jogadores/` (ou no seu banco).

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Na primeira partida o plugin copia os dois para `mods/ImperiumHub_ImperiumRankup/idiomas/`; edite a
cópia e use `/rankup3 reload`. Chave que faltar vem do arquivo original. Telas, respostas e anúncios (inclusive o título da troca de
categoria) seguem o idioma do jogo de quem recebe (pt → pt-BR, en → en-US). Outros idiomas sem recompilar (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumRankup` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` →
`/imperiumcore idioma conferir ImperiumRankup <codigo>` → reinicie. Nomes, categorias, mensagens e `desbloqueia` de cada rank vêm do
`config.json` e não mudam por jogador.

## Auditoria e logs
O Rankup grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu
do Reino › Equipe):
- `rank.rankup` / `rank.prestigio` — quem, rank e prestígio antes e depois, requisitos conferidos (cada um com ok/FALTA), cobrança
  (valor, saldo antes/depois, itens tirados) e o motivo de cada recusa.
- `rank.adm.*` — rankup e prestígio forçados, setrank, resetar e tempo (minutos antes/depois); `admin.*` — recarregar, info, painel e
  cada gravação do editor.
- `permissao.rank.grupo` — grupos tirados e dados em cada subida, prestígio ou setrank.
- `rank.recompensa` / `dinheiro.rank.recompensa` — cada comando de recompensa e o resultado.
- `dados.bloqueado` — arquivo de um jogador ilegível (o jogador fica bloqueado; nada é gravado por cima).

**Nunca cobrado duas vezes, nunca dois ranks por um clique:** cada subida é uma **operação única** do Core. Clique duplo, dois admins
ou reinício → "pedido já feito", sem cobrar. Se a economia não responder, os itens saírem em parte ou o servidor cair no meio, a
operação fica **pendente para a equipe** em `/auditoria` › Operações, nunca repetida nem desfeita sozinha.

**Modo seguro:** com o diário da auditoria parado, rankups pagos ou com recompensa ficam recusados (com aviso); consultas e telas
continuam.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumRankup/AAAA-MM-DD.jsonl`, com o id da operação para
ligar o erro ao que o jogador fez.

## Perguntas frequentes
- **O plugin vai tirar o VIP do jogador ao subir de rank?** Não. Ele só troca grupos que são de ranks da escada e nunca remove os grupos
  listados em `grupos.protegidos`.
- **Não tenho RPGLeveling/MMOSkillTree. O requisito de nível trava tudo?** Por padrão não: com `geral.requisitosSemIntegracao =
  "ignorar"` o requisito conta como cumprido. Use `bloquear` para impedir a subida.
- **Tempo online ou tempo ativo?** Você escolhe em `tempoDeJogo.modo`: `online` (padrão, todo o tempo conectado) ou `ativo` (só conta
  enquanto o jogador mexe a câmera ou anda). É um contador só: trocar de modo não zera nem duplica. A tela `/ranks` mostra o modo que
  está valendo.
- **O tempo de jogo é do Hytale?** Não, é contado pelo próprio plugin (minuto a minuto) e pode ser ajustado com `/rankup3 tempo`.
- **O anúncio especial de categoria não aparece.** Os ranks de exemplo vêm sem `categoria`. Preencha o campo nos ranks e confira
  `anuncios.trocaCategoria`.
- **Quero subir sem barulho.** Deixe vazios `anuncios.somSubida`/`particulaSubida`, ou desligue `anuncios.cadaRank` (só o anúncio
  público) ou `geral.tituloAoSubir`.
- **Mudei os apelidos e eles não funcionam.** Apelidos são lidos ao iniciar o servidor; reinicie.
- **Como migro do Rankup 3?** Os placeholders têm os mesmos nomes; a escada é montada no `/rankup3 editor` ou no `config.json` (mesmos
  conceitos: requisitos, comandos, mensagens e prestígios).

## Histórico de versões
- **1.5.2** (23/12/2026) — escada de exemplo genérica (7 ranks em 3 categorias: Iniciante, Aventureiro, Lenda; só dinheiro); `economia.simbolo` vazio de fábrica = moeda do servidor (ImperiumCore 1.4.4+); resumo das integrações do `/rankup3 reload` no idioma de quem pede.
- **1.5.1** (23/12/2026) — ranks de exemplo sem vantagens prontas (`desbloqueia` vazio para cada servidor descrever as suas) e webhook
  com nome neutro (`ImperiumRankup`).
- **1.5.0** — cerimônia de promoção: título, som e partícula a cada rank; campo `categoria` e anúncio especial (som e título para todos)
  ao trocar de categoria; opções `anuncios.*` no painel e no editor.
- **1.4.4** — o painel de ADM escolhe o rank numa lista (setrank sem digitar).
- **1.4.3** — opções editáveis pelo painel de configurações do ImperiumCore 1.4+; permissões no catálogo e no LuckPerms.
- **1.4.2** — escada de exemplo com 36 ranks (Imperador é o topo); modo do tempo de jogo `online` ou `ativo`.
- **1.4.1** — requisito de tempo de jogo na escada de exemplo; `resetar` tira os grupos de prestígio; cobrança incerta fica pendente
  para a equipe.
- **1.4.0** — auditoria central, rankup/prestígio como operação única à prova de clique duplo e reinício, modo seguro e ImperiumCore
  obrigatório.
- **1.3.0** — telas no molde padrão (escada, prestígios, subir o máximo, painel de ADM), opções no Menu do Reino e sugestão de nicks.
- **1.2.0** — cópia opcional dos dados em banco MariaDB/MySQL (espelho do ImperiumCore).
- **1.0.1** — tarefas em thread própria (ou no agendador do ImperiumCore) e revisão da tradução pt-BR.
- **1.0.0** — primeira versão: rankup, ranks, maxrankup, prestígios, editor visual, placeholders e integrações opcionais.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.md) | Chat e avisos entre o servidor e o Discord. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.md) | Comandos essenciais: economia, casas, warps, kits, punições. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.md) | Recompensa diária, missões e passe de temporada. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.md) | Hologramas com dados ao vivo e guia do servidor. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.md) | Ranking de tempo jogado, com prêmios. |
