<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumRankup — ranks, rankup e prestígios com editor visual no jogo

> Versão 1.4.3 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz

O ImperiumRankup cria uma **escada de ranks** para o seu servidor. O jogador junta o que o próximo rank pede — dinheiro, nível, tempo de jogo, itens, permissões — e usa `/rankup` para subir. Cada subida pode trocar o grupo de permissão, rodar comandos, mostrar um título grande na tela e anunciar para todos.

Depois do topo, o servidor pode liberar **prestígios**: o jogador recomeça a escada (opcional) e ganha um título de prestígio.

Tudo se configura **dentro do jogo** pelo editor visual (`/rankup3 editor`), com abas para ranks, custos, recompensas, mensagens, prestígios e geral. O `config.json` continua sendo a fonte da verdade, e o editor grava nele na hora, sem reiniciar.

Foi inspirado no Rankup 3 do Minecraft: os nomes dos placeholders são os mesmos, o que facilita a migração.

## Recursos

- `/rankup` com confirmação por **tela**, por **texto** (digitar de novo) ou sem confirmação.
- `/ranks`: tela com a escada inteira (concluído / você / próximo / bloqueado), barra de progresso, requisitos com ✔/✖ e o que o próximo rank desbloqueia. Sem tela: lista no chat.
- `/maxrankup`: tela que mostra até onde dá para subir e quanto vai custar; confirma e sobe quantos ranks der de uma vez.
- Prestígios (`/prestige`, `/prestiges`) depois do topo, com volta opcional ao rank inicial.
- Requisitos: `dinheiro`, `nivel-rpg` (RPGLeveling), `nivel-mmo` (MMOSkillTree), `tempo-jogo` (contado pelo próprio plugin, em modo online ou ativo), `permissao`, `grupo`, `item`, `placeholder` (PlaceholderAPI).
- Recompensas ao subir com prefixos `[console]`, `[jogador]`, `[mensagem]`, `[anuncio]`, `[discord]`, `[titulo] título | subtítulo`.
- Troca de grupo segura: só troca o grupo de rank; nunca remove os grupos protegidos (VIP, staff…).
- Placeholders `%rankup_...%` (mesmos nomes do Rankup 3).
- Anúncio no Discord por webhook ou pelo DiscordBridge.
- Dados por jogador em JSON (padrão) ou MySQL/MariaDB.
- Rankup e prestígio cobrados **uma vez só**, mesmo com clique duplo, dois admins ao mesmo tempo ou queda do servidor.
- Idiomas pt-BR e en-US completos; cada jogador vê no idioma do próprio jogo.
- Config de exemplo com 36 ranks prontos (de Aldeão a Imperador) e 3 prestígios (desligados).

## Telas

- **Escada de ranks** — `/ranks` (ou `/escada`): a escada, o seu progresso e os requisitos.
- **Confirmação do rankup/prestígio** — `/rankup` e `/prestige` (com `geral.confirmacao = "tela"`): mostra o destino, o custo e os requisitos; a confirmação executa exatamente o que mostrou.
- **Subir o máximo** — `/maxrankup`; no Menu do Reino: **Personagem e evolução › Subir o máximo**.
- **Prestígios** — `/prestiges`; no Menu do Reino: **Personagem e evolução › Prestígios**.
- **Rankup (admin)** — `/rankup3`; no Menu do Reino: **Equipe › Rankup (admin)** (permissão `imperiumrankup.admin`): ver um jogador, forçar rankup/prestígio, definir rank, somar tempo, resetar — com confirmação, escolhendo o jogador numa lista dos que estão online.
- **Editor da escada** — `/rankup3 editor`: ranks, custos, recompensas, mensagens, prestígios e geral.

Com o ImperiumEssentials, o cartão do jogador no Menu do Reino mostra o **Rank do Reino**. As telas seguem o molde padrão das telas Imperium: caminho no topo, abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. A tela nunca libera mais que o comando.

## Comandos

### Jogadores

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/rankup` | `/rankup` | Sobe para o próximo rank (com confirmação conforme a config) | livre | Tela (se `geral.confirmacao = "tela"`); senão chat |
| `/ranks` (apelido `/escada`) | `/ranks` | Mostra a escada de ranks e o seu progresso | livre | Tela (se `geral.ranksEmTela = true`); senão chat |
| `/maxrankup` (apelido `/rankupmax`) | `/maxrankup` | Abre a tela para subir o máximo de ranks de uma vez | livre | Tela |
| `/maxrankup agora` | `/maxrankup agora` | Sobe agora todos os ranks que puder, sem tela | livre | Chat |
| `/prestige` (apelido `/prestigio`) | `/prestige` | Sobe de prestígio (precisa estar no topo) | livre | Tela (confirmação, se `geral.confirmacao = "tela"`); senão chat |
| `/prestiges` (apelido `/prestigios`) | `/prestiges` | Lista os prestígios e o que cada um dá | livre | Tela |
| `/prestiges chat` | `/prestiges chat` | Lista os prestígios no chat | livre | Chat |

### Administração

Comando principal `/rankup3` (apelido `/irankup`). Sem subcomando, abre a tela de administração.

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/rankup3` | `/rankup3` | Abre a tela de administração | `imperiumrankup.admin` | Tela |
| `/rankup3 reload` | `/rankup3 reload` | Relê o `config.json`, os idiomas e as integrações (espera as subidas em curso) | `imperiumrankup.admin` | Chat |
| `/rankup3 editor` | `/rankup3 editor` | Abre o editor visual da escada | `imperiumrankup.admin` | Tela |
| `/rankup3 forcerankup` | `/rankup3 forcerankup <jogador>` | Sobe o jogador um rank sem requisitos e sem cobrar | `imperiumrankup.admin` | Chat |
| `/rankup3 forceprestige` | `/rankup3 forceprestige <jogador>` | Sobe o prestígio do jogador sem requisitos | `imperiumrankup.admin` | Chat |
| `/rankup3 setrank` | `/rankup3 setrank <jogador> <rank>` | Coloca o jogador num rank | `imperiumrankup.admin` | Chat |
| `/rankup3 info` | `/rankup3 info <jogador>` | Mostra rank, próximo, prestígio, tempo de jogo e requisitos | `imperiumrankup.admin` | Chat |
| `/rankup3 tempo` | `/rankup3 tempo <jogador> <minutos>` | Soma (ou subtrai, com número negativo) minutos de tempo de jogo | `imperiumrankup.admin` | Chat |
| `/rankup3 resetar` | `/rankup3 resetar <jogador>` | Volta o jogador ao rank inicial, zera o prestígio e tira os grupos de prestígio | `imperiumrankup.admin` | Chat |
| `/rankup3 teste` | `/rankup3 teste <nick> <valor> <ref>` | Só para teste (exige `permitirTestes: true`): prova a entrega única do crédito de recompensa | `imperiumrankup.admin` | Chat |

Apelidos extras podem ser definidos em `geral.apelidos` (valem depois de reiniciar o servidor).

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumrankup.admin` | Administradores | Todos os subcomandos de `/rankup3`, incluindo o editor, e a opção "Rankup (admin)" no Menu do Reino |

Os comandos de jogador não exigem permissão. Requisitos do tipo `permissao` usam o nó que você escrever em `alvo`.

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumRankup/config.json` (criado no primeiro início a partir da config de exemplo). Recarregar: `/rankup3 reload` (o editor já grava e aplica sozinho).

| Chave | Padrão | O que faz |
|---|---|---|
| `permitirTestes` | `false` | Só para teste: libera `/rankup3 teste` |
| `geral.idioma` | `pt-BR` | Idioma padrão das mensagens (`pt-BR` ou `en-US`) |
| `geral.idiomaPorJogador` | `true` | Cada jogador vê no idioma do próprio jogo |
| `geral.prefixo` | `""` | Prefixo antes das mensagens do plugin |
| `geral.confirmacao` | `tela` | Confirmação do `/rankup` e `/prestige`: `tela`, `texto` ou `nenhuma` |
| `geral.segundosConfirmacao` | `15` | Tempo para repetir o comando no modo `texto` |
| `geral.cooldownSegundos` | `0` | Espera mínima entre duas subidas (0 = sem espera) |
| `geral.anunciarPublico` | `true` | Anunciar a todos quando alguém sobe |
| `geral.tituloAoSubir` | `true` | Título grande na tela de quem subiu |
| `geral.ranksEmTela` | `true` | `/ranks` abre a tela (false = só chat) |
| `geral.requisitosSemIntegracao` | `ignorar` | Requisito de mod ausente (RPG, MMO, PlaceholderAPI): `ignorar` (conta como cumprido) ou `bloquear` |
| `geral.rankInicial` | `default` | Id do rank de quem ainda não tem rank (vazio = primeiro da escada) |
| `geral.autosaveMinutos` | `5` | Intervalo da gravação automática dos jogadores |
| `geral.apelidos` | `ranks: escada`, `prestige: prestigio`, `prestiges: prestigios`, `maxrankup: rankupmax`, `rankup3: irankup` | Apelidos extras dos comandos (lidos ao iniciar o servidor) |
| `grupos.trocarGrupo` | `true` | Troca o grupo de permissão ao subir |
| `grupos.provedor` | `auto` | `auto` (LuckPerms se houver, senão grupos do Hytale), `luckperms`, `hytale` ou `nenhum` |
| `grupos.protegidos` | `vip, vip+, mvp, admin, moderador, staff, OP` | Grupos que o plugin nunca remove — ajuste aos nomes dos seus grupos |
| `economia.simbolo` | `R$ ` | Símbolo antes dos valores |
| `economia.formato` | `pt-BR` | `pt-BR` (1.000,50) ou `en-US` (1,000.50) |
| `economia.casasDecimais` | `0` | Casas decimais mostradas |
| `economia.usarFormatoDaEconomia` | `false` | Usar a formatação da própria economia (VaultUnlocked) |
| `discord.modo` | `auto` | `auto` (webhook se preenchido, senão DiscordBridge), `webhook`, `discordbridge` ou `desligado` |
| `discord.webhookUrl` | `""` | URL do webhook do canal (nunca publique; não aparece na tela de configurações) |
| `discord.nomeWebhook` | `ImperiumTale` | Nome mostrado no Discord ao usar webhook — troque pelo nome do seu servidor |
| `discord.anunciarRankup` | `false` | Anunciar cada rankup no Discord (além dos comandos `[discord]`) |
| `discord.anunciarPrestigio` | `false` | Anunciar cada prestígio no Discord |
| `discord.mensagemRankup` | `🎉 **{{player}}** subiu para **{{next.name}}**!` | Texto do anúncio de rankup |
| `discord.mensagemPrestigio` | `🌟 **{{player}}** alcançou o prestígio **{{next.name}}**!` | Texto do anúncio de prestígio |
| `armazenamento.tipo` | `json` | `json` (um arquivo por jogador em `dados/jogadores/`) ou `mysql` |
| `armazenamento.mysqlUrl` | `jdbc:mariadb://127.0.0.1:3306/hytale` | Endereço JDBC do banco (exemplo; troque pelo seu) |
| `armazenamento.mysqlUsuario` | `hytale` | Usuário do banco (exemplo) |
| `armazenamento.mysqlSenha` | `""` | Senha do banco (não aparece na tela de configurações) |
| `armazenamento.mysqlTabela` | `imperiumrankup_jogadores` | Tabela usada no modo `mysql` |
| `tempoDeJogo.modo` | `online` | `online` (todo o tempo conectado, AFK incluído) ou `ativo` (só conta enquanto o jogador mexe a câmera ou anda) |
| `tempoDeJogo.minutosParaInativo` | `5` | Modo ativo: parado por tantos minutos, os minutos seguintes não contam (1 a 60) |
| `tempoDeJogo.andarConta` | `true` | Modo ativo: andar também conta como atividade |
| `tempoDeJogo.distanciaMinima` | `1.5` | Modo ativo: blocos na horizontal para valer como andar |
| `prestigios.ativado` | `false` | Liga os prestígios |
| `prestigios.resetarRank` | `true` | Ao subir de prestígio, volta ao rank inicial |
| `prestigios.lista` | 3 de exemplo (Prestígio I a III) | Cada um com `id`, `nome`, `grupo`, `requisitos`, `comandos`, `mensagens` |
| `ranks` | 36 de exemplo (Aldeão a Imperador) | Cada um com `id`, `nome`, `grupo` (vazio = usa o id), `proximo` (vazio = topo), `requisitos` (`tipo`, `valor`, `alvo`, `cobrar`), `comandos`, `desbloqueia`, `mensagens` |

**A escada de exemplo é um ponto de partida, não está pronta para o seu servidor.** Os 36 ranks vêm com custos em dinheiro, nível RPG (RPGLeveling) e tempo de jogo, e as listas `desbloqueia` e as mensagens citam vantagens de exemplo (blocos de terreno, casas, kits, lojas, comandos como `/worth` e `/feed`, chaves de caixa) que dependem de outros plugins e das suas regras. Antes de abrir o servidor, revise pelo `/rankup3 editor` (ou no `config.json`) os nomes, custos, grupos, recompensas e textos de cada rank — ou apague a lista e monte a sua escada.

Textos: `mods/ImperiumHub_ImperiumRankup/idiomas/pt-BR.lang` e `en-US.lang` (criados no primeiro início; a cópia editável vale mais que a do jar).

## Painel de configurações (ImperiumCore 1.4+)

Com o ImperiumCore 1.4 ou mais novo, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pela faixa da classe de config, o arquivo anterior vira `.bak`, o plugin é recarregado na hora e a troca vai para a auditoria. Senha e endereço do banco e o webhook do Discord nunca aparecem. A escada (`ranks`, `prestigios.lista`) aparece só para leitura — edite-a no `/rankup3 editor`.

A permissão `imperiumrankup.admin` aparece no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edita-se o `config.json` (ou usa-se o editor) e `/rankup3 reload`.

## Banco de dados (opcional)

O Rankup funciona sem banco e tem dois jeitos de usar um banco MariaDB/MySQL:

- **Sem banco (padrão de fábrica):** `armazenamento.tipo = "json"` — um arquivo por jogador em `dados/jogadores/`. Tudo funciona: ranks, prestígios, tempo de jogo, telas e auditoria.
- **Banco como armazenamento principal:** `armazenamento.tipo = "mysql"` com `mysqlUrl`, `mysqlUsuario`, `mysqlSenha` e `mysqlTabela` do **seu** banco. Os dados dos jogadores passam a ficar no banco. O driver JDBC é procurado primeiro no servidor e depois na pasta `lib/` dentro da pasta do plugin (coloque lá o `mariadb-java-client` se o log disser que não o achou).
- **Cópia (espelho) para um site:** no modo `json`, o ImperiumCore pode copiar os dados para a tabela `rankup_espelho` — rank, prestígio, minutos jogados e rankups de cada jogador. O arquivo continua sendo a fonte da verdade; só o que mudou é gravado, numa thread própria, e o que ficou pendente com o banco fora do ar é reenviado sozinho. O espelho só liga se existir `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true` e o bloco `banco` do seu servidor; sem esse arquivo, fica só no disco. A tabela tem as colunas `tipo`, `chave`, `uuid`, `nick`, `dados` (JSON), `hash` e `atualizado_em`, com chave primária (`tipo`, `chave`).

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), testado na 0.8.3 · Java 25.
- **ImperiumCore 1.3.3+** (auditoria, operação única, idiomas, agendador e log técnico; 1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — com ele, o Menu do Reino mostra o Rank do Reino no cartão do jogador, Prestígios e Subir o máximo (categoria Personagem e evolução) e Rankup (admin) em Equipe; as telas ganham **Voltar ao menu**. É também o `/money` com `op=` que paga recompensas em dinheiro uma vez só.
- **VaultUnlocked** — requisito `dinheiro` e cobrança do rank.
- **LuckPerms** — troca de grupo dos ranks (sem ele, grupos nativos do Hytale).
- **PlaceholderAPI** — placeholders `%rankup_...%` em outros plugins e requisito `placeholder`.
- **RPGLeveling** — requisito `nivel-rpg`.
- **MMOSkillTree** — requisito `nivel-mmo`.
- **DiscordBridge** — anúncios no Discord sem webhook.

**Recomendados**
- **ImperiumDiscord** (cargo do rank no Discord) e **ImperiumBanco** (limite por rank).
- Uma economia compatível com VaultUnlocked e o LuckPerms, para usar a escada completa.

## Instalação

1. Pare o servidor.
2. Copie `ImperiumCore` (1.3.3+) e `ImperiumRankup-1.4.3.jar` para a pasta `mods/`.
3. (Opcional) Instale as integrações desejadas: ImperiumEssentials, VaultUnlocked, LuckPerms, PlaceholderAPI, RPGLeveling, MMOSkillTree, DiscordBridge.
4. Suba o servidor; a pasta `mods/ImperiumHub_ImperiumRankup/` é criada com `config.json`, `idiomas/` e `dados/jogadores/`.
5. Dê `imperiumrankup.admin` à equipe e ajuste a escada com `/rankup3 editor` (ou edite o arquivo e use `/rankup3 reload`). Troque `discord.nomeWebhook` e revise os textos de exemplo dos ranks.

## Como traduzir

Os textos ficam em `mods/ImperiumHub_ImperiumRankup/idiomas/` (`pt-BR.lang` padrão, `en-US.lang` completo). Cada jogador vê telas e mensagens no idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor). Para outro idioma, crie `idiomas/<código>.lang` (ex.: `es-ES.lang`) com as mesmas chaves — sem recompilar; chave que faltar cai no padrão. Com o ImperiumCore, `/imperiumcore idioma exportar` gera o arquivo modelo e `/imperiumcore idioma conferir` aponta chaves faltando ou sobrando. Depois, `/rankup3 reload`. Nomes, mensagens e `desbloqueia` de cada rank vêm do `config.json` e não mudam por jogador.

## Auditoria e logs

O Rankup grava na **auditoria central do ImperiumCore** (consulta em `/auditoria` ou Menu do Reino › Equipe):
- `rank.rankup` / `rank.prestigio` — quem, rank e prestígio antes e depois, requisitos conferidos (cada um com ok/FALTA), cobrança (valor, saldo antes/depois, itens tirados) e o motivo de cada recusa.
- `rank.adm.*` — rankup e prestígio forçados, setrank, resetar e tempo (minutos antes/depois); `admin.*` — recarregar, info, painel e cada gravação do editor.
- `permissao.rank.grupo` — grupos tirados e dados em cada subida, prestígio ou setrank.
- `rank.recompensa` / `dinheiro.rank.recompensa` — cada comando de recompensa e o resultado.
- `dados.bloqueado` — arquivo de um jogador ilegível (o jogador fica bloqueado; nada é gravado por cima).

**Nunca cobrado duas vezes, nunca dois ranks por um clique:** cada subida é uma **operação única** do Core. Clique duplo, dois admins ou reinício → "pedido já feito", sem cobrar. Se a economia não responder, os itens saírem em parte ou o servidor cair no meio, a operação fica **pendente para a equipe** em `/auditoria` › Operações — nunca repetida nem desfeita sozinha. Com o diário da auditoria parado (modo seguro), rankups pagos ou com recompensa ficam recusados; consultas e telas continuam.

**Log técnico:** avisos e erros vão para `mods/ImperiumHub_ImperiumCore/logs/ImperiumRankup/AAAA-MM-DD.jsonl`, com o id da operação para ligar o erro ao que o jogador fez.

## Perguntas frequentes

**O plugin vai tirar o VIP do jogador ao subir de rank?** Não. Ele só troca grupos que são de ranks da escada e nunca remove os grupos listados em `grupos.protegidos`.

**Não tenho RPGLeveling/MMOSkillTree. O requisito de nível trava tudo?** Por padrão não: com `geral.requisitosSemIntegracao = "ignorar"` o requisito conta como cumprido. Use `bloquear` para impedir a subida.

**Mudei os apelidos e eles não funcionam.** Apelidos são lidos ao iniciar o servidor; reinicie.

**Como migro do Rankup 3?** Os placeholders têm os mesmos nomes; a escada é montada no `/rankup3 editor` ou no `config.json` (mesmos conceitos: requisitos, comandos, mensagens e prestígios).

**O tempo de jogo é do Hytale?** Não, é contado pelo próprio plugin (minuto a minuto) e pode ser ajustado com `/rankup3 tempo`.

**Tempo online ou tempo ativo?** Você escolhe em `tempoDeJogo.modo`: `online` (padrão — todo o tempo conectado) ou `ativo` (só conta enquanto o jogador mexe a câmera ou anda). É um contador só: trocar de modo não zera nem duplica. A tela `/ranks` mostra o modo que está valendo.

## Histórico de versões

- **1.5.1** (23/12/2026) — ranks de fábrica sem as vantagens de outro servidor (cada servidor descreve as suas em `desbloqueia`), webhook com nome neutro e site do autor no manifest.
- **1.4.3** — opções editáveis pelo painel de configurações do ImperiumCore 1.4+; permissões no catálogo e no LuckPerms.
- **1.4.2** — escada de exemplo com 36 ranks (Imperador é o topo); modo do tempo de jogo `online` ou `ativo`.
- **1.4.1** — requisito de tempo de jogo na escada de exemplo; `resetar` tira os grupos de prestígio; cobrança incerta fica pendente para a equipe.
- **1.4.0** — auditoria central, rankup/prestígio como operação única à prova de clique duplo e reinício, modo seguro, economia em 3 estados e ImperiumCore obrigatório.
- **1.3.0** — telas no molde padrão (escada, prestígios, subir o máximo, painel de ADM), opções no Menu do Reino e sugestão de nicks.
- **1.2.0** — cópia opcional dos dados em banco MariaDB/MySQL (espelho do ImperiumCore).
- **1.0.1** — tarefas em thread própria (ou no agendador do ImperiumCore) e revisão da tradução pt-BR.
- **1.0.0** — primeira versão: rankup, ranks, maxrankup, prestígios, editor visual, placeholders e integrações opcionais.

## Licença

Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
