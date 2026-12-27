![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumDiscord-1.3.3)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumdiscord)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumDiscord — ponte completa entre o servidor e o Discord

> Versão 1.3.3 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O ImperiumDiscord liga o seu servidor a um servidor do Discord através de um **robô seu**, sem biblioteca pesada (API REST e Gateway
do Discord direto pelo Java).

O **chat** vai e volta: o que se fala no jogo aparece num canal do Discord e o que se fala nesse canal aparece no jogo — só para quem
vinculou a conta, e nunca para quem está silenciado ou banido. Menções em massa, formatação e códigos de cor são neutralizados.

O robô também publica **avisos**: entrada, saída, primeira vez no servidor, morte, servidor ligou/desligou e conquistas (rank, votos,
chefes, masmorras). Mantém um **contador de jogadores online** no nome de um canal e um status "Jogando…".

Um **canal de console** espelha o log do servidor (escondendo linhas com senha, token e endereços IP) e deixa cargos ou usuários
autorizados rodarem comandos no servidor pelo Discord.

O **vínculo de conta** é feito por código: o jogador usa `/discord vincular`, recebe um código de uso único, manda por mensagem privada
ao robô e confirma no jogo com `/discord confirmar`. Vinculado, ganha o cargo do rank e o apelido igual ao nick.

Sem token, o plugin fica desligado e quieto (uma linha no log e nada mais).

## Recursos
- Chat jogo ↔ Discord com proteção contra menções, markdown e códigos de cor; ninguém é marcado pelas mensagens do robô.
- Só quem vinculou fala do Discord para o jogo; silenciado ou banido é bloqueado (se a checagem falhar, a mensagem é descartada).
- 14 tipos de aviso, cada um liga/desliga, em mensagem embutida colorida (embed) ou texto simples.
- Contador de online no nome de um canal (respeitando o limite de trocas do Discord) e status do robô.
- Canal de console com espelho do log, linhas sensíveis escondidas, IPs trocados por `[ip]`, limite de linhas por minuto e comandos só
  para cargos/usuários permitidos.
- Vínculo por código de 8 a 12 caracteres, uso único, validade curta, limite por pessoa e limite global contra chute, e confirmação
  obrigatória no jogo.
- Cargos sincronizados: um cargo por rank, grupos de permissão → cargos, cargo de "vinculado" e apelido = nick.
- Presente opcional ao vincular, uma vez por conta do jogo **e** por conta do Discord, nunca em dobro.
- Todos os textos editáveis nos arquivos de idioma, inclusive os enviados ao Discord.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/discord` — **Minha conta**: situação do vínculo, **Gerar código**, **Confirmar vínculo**, **Desligar do Discord** (com confirmação)
  e **Convite no chat**. Cada botão só aparece para quem tem a permissão do subcomando.
- `/discordadm` — **Admin** (com `imperiumdiscord.admin`): estado, recarregar, avisos de teste, quem é / conferir cargos / vincular /
  desvincular um jogador (escolhido numa lista dos online) e anunciar num canal (com confirmação).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Correio e mensagens › Discord** e **Equipe › Discord (admin)**.

As telas seguem o molde padrão das telas Imperium: caminho no topo, abas, **Voltar**, **Início**, **Voltar ao menu** (só com o
ImperiumEssentials) e **Fechar**; ação perigosa pede **Confirmar/Cancelar**. A tela usa as mesmas permissões dos comandos — nunca libera
mais — e o idioma do jogo de quem vê.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /discord | `/discord` | Abre a tela Minha conta | livre | Tela |
| vincular | `/discord vincular` | Gera o código para mandar ao robô | `imperiumdiscord.vincular` | Chat |
| confirmar | `/discord confirmar` | Confirma o vínculo pedido pelo Discord | `imperiumdiscord.confirmar` | Chat |
| desvincular | `/discord desvincular` | Desfaz o vínculo (se `vinculo.permitirDesvincular`) | `imperiumdiscord.desvincular` | Chat |
| convite | `/discord convite` | Mostra o convite do Discord | `imperiumdiscord.convite` | Chat |

### Administração (`imperiumdiscord.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /discordadm | `/discordadm` | Abre o painel de admin | `imperiumdiscord.admin` | Tela |
| status | `/discordadm status` | Conexão, canais que faltam e estado do vínculo por código | `imperiumdiscord.admin` | Chat |
| recarregar | `/discordadm recarregar` | Relê config, token, idiomas e dados | `imperiumdiscord.admin` | Chat |
| testar | `/discordadm testar <tudo\|entrada\|saida\|primeira\|morte\|pvp\|chat\|rankup\|voto\|chefe\|conquista\|masmorra\|vinculo\|ligou\|desligou>` | Envia um aviso de teste | `imperiumdiscord.admin` | Chat |
| anunciar | `/discordadm anunciar <conquistas\|chat\|status\|registro\|console> <texto>` | Envia um texto a um canal (outros plugins usam pelo console) | `imperiumdiscord.admin` | Chat |
| vincular | `/discordadm vincular <jogador> <idDiscord>` | Vincula à mão | `imperiumdiscord.admin` | Chat |
| desvincular | `/discordadm desvincular <jogador>` | Desfaz um vínculo | `imperiumdiscord.admin` | Chat |
| quem | `/discordadm quem <jogador\|idDiscord>` | Mostra o vínculo de um jogador ou de uma conta do Discord | `imperiumdiscord.admin` | Chat |
| sincronizar | `/discordadm sincronizar <jogador\|*>` | Sincroniza cargos agora | `imperiumdiscord.admin` | Chat |
| testepresente | `/discordadm testepresente <jogador> <idDiscord>` | Testa o presente de vínculo sem o robô (só com `permitirTestes`) | `imperiumdiscord.admin` | Chat |

O console pode usar todos os comandos de administração. O Tab completa cada parte (tipos de teste, canais e nicks online).

## Permissões
| Nó | Quem deve ter | O que libera | Pacote |
|---|---|---|---|
| `imperiumdiscord.vincular` | Todos os jogadores | `/discord vincular` | jogador |
| `imperiumdiscord.confirmar` | Todos os jogadores | `/discord confirmar` | jogador |
| `imperiumdiscord.desvincular` | Todos os jogadores | `/discord desvincular` | jogador |
| `imperiumdiscord.convite` | Todos os jogadores | `/discord convite` | jogador |
| `imperiumdiscord.admin` | Administradores | `/discordadm` e o painel de admin; desvincular mesmo com `permitirDesvincular` desligado | admin |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (/vanish do EssentialsPlus) nas listas e sugestões de nick (nó comum aos plugins Imperium) | moderador |

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumDiscord/config.json`. O **token do robô** fica num arquivo separado na mesma pasta (`arquivoToken`,
padrão `token.txt`), nunca no `config.json`: proteja-o e não o publique. Recarregar: `/discordadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor (e das mensagens no Discord) |
| `prefixo` | `&8[&9Discord&8] &r` | Prefixo das mensagens no chat do jogo |
| `arquivoToken` | `token.txt` | Arquivo com o token do robô (uma linha, sem "Bot ") |
| `apiBase` | API v10 oficial do Discord | Endereço da API (só muda em teste) |
| `servidor` | vazio | ID do servidor (guild) do Discord |
| `convite` | vazio | Link de convite mostrado no `/discord convite` |
| `permitirTestes` | `false` | Libera `/discordadm testepresente` (deixe `false` em produção) |
| `canais.chat` / `conquistas` / `status` / `console` / `online` / `registro` | vazio | IDs dos canais (vazio = recurso desligado) |
| `canais.alertas` | vazio | Canal de alertas da equipe (Moderação, anticheat, sentinela, tradução desligada). Só aviso, nunca ban, sem IP. Vazio = alertas só no log. Fica quieto se o ImperiumCore já usa o webhook `alertaDiscordWebhook` |
| `modulos.live.ligado` | `true` | Liga o módulo Live (câmera de live) dentro deste jar; vale no próximo reinício |
| `cargos.vinculado` | vazio | Cargo de quem vinculou |
| `cargos.ranks` / `cargos.grupos` | `{}` | Rank → cargo e grupo de permissão → cargo |
| `cargos.apelidoIgualAoNick` | `true` | Troca o apelido no Discord pelo nick do jogo |
| `cargos.minutosSincronia` | `5` | Intervalo da conferência de cargos dos online (mínimo 1) |
| `chat.jogoParaDiscord` / `discordParaJogo` | `true` / `true` | Sentidos do chat |
| `chat.soVinculadoFala` | `true` | Do Discord para o jogo só fala quem vinculou (deixe ligado) |
| `chat.maxCaracteres` | `256` | Tamanho máximo de uma mensagem do Discord no jogo (16–1000) |
| `chat.aceitarCanceladoPeloEssentials` | `true` | Sem efeito desde a 1.3.2: mensagem cancelada (clã, grupo, /mute) nunca vai ao Discord |
| `avisos.entrada` / `saida` / `primeiraVez` / `morte` | `true` | Avisos de presença |
| `avisos.ligou` / `desligou` / `statusNoChat` | `true` | Servidor ligou/desligou (e também no canal de chat) |
| `avisos.rankup` | `false` | Anúncio próprio de rank (desligado para não sair em dobro com os comandos do Rankup) |
| `avisos.votos` / `chefes` / `masmorras` / `conquistasEndgame` / `vinculos` | `true` | Avisos de conquistas e de vínculo |
| `avisos.embeds` | `true` | Avisos em mensagem embutida colorida (`false` = texto simples) |
| `vinculo.caracteresCodigo` | `8` | Tamanho do código (8–12) |
| `vinculo.minutosValidade` | `5` | Validade do código (1–10 min) |
| `vinculo.tentativasPor10Min` | `5` | Códigos errados por conta do Discord a cada 10 min (1–20) |
| `vinculo.falhasGlobaisPor10Min` | `20` | Códigos errados somando todas as contas antes da pausa global (5–200) |
| `vinculo.minutosPausaGlobal` | `10` | Duração da pausa global (1–60 min) |
| `vinculo.minutosConfirmacao` | `2` | Prazo para `/discord confirmar` (1–10 min) |
| `vinculo.comandosPresente` | vazio | Comandos de console do presente de vínculo (ex.: `money add {uuid} 500`; marcadores `{uuid}`, `{discord}`, `{jogador}`) |
| `vinculo.permitirDesvincular` | `true` | Jogador pode desvincular sozinho |
| `online.ativo` / `online.minutos` | `true` / `10` | Contador de online no nome do canal e intervalo (mínimo 5) |
| `online.formato` / `formatoDesligado` | `👥┃Online: {n}` / `🔴┃Servidor desligado` | Nome do canal ligado/desligado |
| `online.statusRobo` | `{n} jogadores online 👑` | Status "Jogando…" do robô (vazio = sem status) |
| `console.espelharLog` | `true` | Espelha o log no canal de console |
| `console.ignorar` | lista de padrões | Linhas do log que não vão ao canal (expressões regulares) |
| `console.ocultar` | senha/password/token/secret/segredo/jdbc | Linhas mostradas como `[linha oculta]` |
| `console.cargosPermitidos` / `usuariosPermitidos` | vazio | IDs de cargos e de pessoas que podem rodar comandos pelo canal |
| `console.segundosComando` | `10` | Espera pela resposta de um comando (1–60 s) |
| `console.maxLinhasPorMinuto` | `120` | Linhas do log por minuto (o excesso vira "N linhas omitidas") |
| `gateway.conteudoMensagens` | `true` | Pede a "Message Content Intent" |
| `gateway.endereco` | vazio | Endereço do Gateway (vazio = o que o Discord indicar; só muda em teste) |

IDs do Discord aceitam só números; valor inválido vira vazio. No presente, prefira `{uuid}` (o ImperiumEssentials aceita UUID no
`money`); `{jogador}` só para comando que exige nick — aí o presente espera o jogador estar online. Config antiga com
`money … {jogador}` vira `{uuid}` na leitura (com aviso no log).

Dados: `dados/vinculos.json` (vínculos, presentes já dados e quem já entrou; gravação atômica com `.bak`). Textos:
`idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. O arquivo
do token não aparece na tela; opções que rodam comando ou dão acesso (comandos do presente, cargos/usuários do console, grupos → cargos)
só mudam com `imperiumcore.config.comandos`.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumdiscord`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/discordadm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos (`dados/vinculos.json`). Chat, avisos, console, vínculo, cargos, presente,
  telas e auditoria funcionam normalmente. Nada é conectado.
- **Com banco MariaDB/MySQL:** o ImperiumCore copia (espelha) os dados para a tabela `discord_espelho`, para um site, painel ou backup:
  `vinculo` (conta do Discord de cada jogador), `presentes` e `conhecidos` (quem já entrou). O **arquivo continua sendo a fonte da
  verdade**: o jogo nunca depende do banco. Só o que mudou é gravado; se o banco cair, a pendência é reenviada sozinha quando ele voltar.

Para ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true`, `"segundos"` e o bloco `"banco"` (`host`, `porta`,
`base`, `usuario`, `senha`) e crie a tabela no seu banco (o plugin não cria a tabela sozinho):

```sql
CREATE TABLE IF NOT EXISTS discord_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

O usuário do banco precisa de `SELECT, INSERT, UPDATE, DELETE` nessa tabela. Para desligar: `"ligado": false` no `espelho.json` (ou
apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.5.5`.
- Um robô do Discord seu, com a **Message Content Intent** ligada no portal de desenvolvedores. Sem ela, o chat Discord → jogo e os
  comandos do console ficam desligados; o resto (avisos, contador, cargos, vínculo por mensagem privada) funciona.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** (1.4.2+) — aparece no **Menu do Reino** (Correio e mensagens › Discord; admin em Equipe) e as telas ganham
  **Voltar ao menu**; o `money … op=` paga o presente de vínculo sem nunca pagar em dobro.
- **ImperiumRankup** — rank do jogador → cargo no Discord e anúncio de rank.
- **EssentialsPlus** — silenciado/banido bloqueado no chat do Discord, invisíveis escondidos, chat formatado.
- **Votifier** (avisos de voto), **Endgame & QoL** (chefes e conquistas), **MajorDungeons** (masmorras).
- **LuckPerms** — grupos de permissão → cargos e autocompletar dos nós.

**Recomendados**
- **ImperiumVotos** · **ImperiumRankup** · **ImperiumClas** (anuncia guerras no canal de conquistas).

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus | Conflito | Os dois registram `/discord`; o ImperiumDiscord não desliga o do EssentialsPlus sozinho. | Ponha `discord` no `disabledCommands` do EssentialsPlus. |
| ImperiumLive (antigo) | Substitui | Virou o módulo Live do ImperiumDiscord; o jar separado não recebe mais atualizações. | Substitui — remova o jar antigo (mesma pasta e config). |

## Instalação
1. Crie um aplicativo e um robô no portal de desenvolvedores do Discord, ligue a **Message Content Intent** (Bot › Privileged Gateway
   Intents) e convide o robô ao seu servidor do Discord.
2. Pare o servidor do jogo.
3. Coloque `ImperiumCore` (1.5.5+) e `ImperiumDiscord-1.3.3.jar` em `mods/`. Se você usava o `ImperiumLive` à parte, tire o jar dele: o Live já vem dentro (mesma pasta e config).
4. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumDiscord/`.
5. Grave o token do robô em `mods/ImperiumHub_ImperiumDiscord/token.txt` (acesso restrito) e preencha `servidor`, `convite`, os IDs dos
   canais e dos cargos, pela tela de Configurações (Core 1.4+) ou no `config.json`.
6. Dê `imperiumdiscord.vincular`, `.confirmar`, `.desvincular` e `.convite` a todos e `imperiumdiscord.admin` à equipe.
7. Rode `/discordadm recarregar`, depois `/discordadm status` (deve dizer conectado) e `/discordadm testar tudo`.

Desfazer: tirar o jar. Os vínculos ficam em `dados/`. Se outros plugins chamam `discordadm anunciar` pelo console, esses comandos
passam a falhar sem efeito no jogo.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Na primeira partida o plugin copia os dois para `mods/ImperiumHub_ImperiumDiscord/idiomas/`; edite a
cópia e use `/discordadm recarregar`. Chave que faltar vem do arquivo original. Telas e respostas seguem o idioma do jogo de quem vê
(pt → pt-BR, en → en-US); as mensagens no Discord saem no `idioma` do servidor. Outros idiomas sem recompilar (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumDiscord` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` →
`/imperiumcore idioma conferir ImperiumDiscord <codigo>` → reinicie.

## Auditoria e logs
A ponte grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu
do Reino › Equipe):
- `vinculo.codigo.gerar` (o código **nunca** é gravado), `vinculo.codigo.usar` (tentativas recusadas, com o ID do Discord que tentou),
  `vinculo.codigo.pausa`, `vinculo.codigo.aceito`, `vinculo.codigo.expirou`, `vinculo.confirmacao.expirou`, `vinculo.confirmar`.
- `vinculo.vincular` / `vinculo.desvincular` (jogador ↔ ID do Discord, como e quem fez).
- `cargo.dar` / `cargo.tirar` / `discord.apelido` (com o motivo e a resposta do Discord).
- `discord.mensagem` — só o **tipo**, o canal e o resultado, **nunca o texto**. O chat e o espelho do console não viram evento.
- `presente.vinculo` / `presente.vinculo.retomada`.
- Equipe: `admin.*` (painel, recarregar, testar, anunciar, vincular, desvincular, quem, sincronizar, comandos pelo canal de console),
  pela tela, pelo chat ou pelo Discord.

**Nada entregue em dobro:** o presente de vínculo é uma operação única do Core, reservada por conta do jogo **e** por conta do Discord
antes de qualquer entrega. Depois de uma queda, o que o arquivo não provar fica **pendente para a equipe** em `/auditoria` › Operações —
nunca repetido nem desfeito sozinho.

**Modo seguro:** se o diário da auditoria parar de gravar, o presente fica adiado (tenta de novo depois); vincular, cargos e avisos
continuam.

**Dados ilegíveis:** se o `vinculos.json` não abrir na partida, vincular, desvincular e presentes ficam recusados e o arquivo nunca é
sobrescrito, até você consertar e usar `/discordadm recarregar`.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumDiscord/AAAA-MM-DD.jsonl`.

## Perguntas frequentes
- **Sem token o plugin dá erro?** Não. Ele escreve uma linha no log e não abre nenhuma conexão.
- **Alguém pode vincular minha conta chutando códigos?** O código tem pelo menos 8 caracteres, uso único, vale poucos minutos, há limite
  por pessoa e global, e mesmo com o código certo o vínculo só acontece depois que **você** confirma no jogo.
- **Um jogador silenciado pode falar pelo Discord?** Não. Silenciado ou banido é bloqueado; se a checagem falhar, a mensagem é descartada.
- **O canal de console mostra senhas ou IPs?** Linhas com senha, token ou segredo são escondidas, e endereços IP viram `[ip]`.
- **O chat do Discord não chega ao jogo.** Ligue a Message Content Intent no portal do robô e confira se a pessoa vinculou a conta.
- **O contador de online não atualiza na hora.** O Discord só permite renomear um canal 2 vezes a cada 10 minutos; o plugin respeita isso.
- **Dá para ganhar o presente de vínculo duas vezes?** Não: ele é único por conta do jogo e por conta do Discord.

## Histórico de versões
- **1.3.3** (27/12/2026) — voto de jogador desconhecido sai sem o nome enquanto houver invisível ainda não conhecido pelo nick; limite de alertas também por alerta (3/min), para um jogador em laço não calar o de outro; aviso no log com o chat do Reino desligado; nada de disco na thread do jogo.
- **1.3.2** (27/12/2026) — invisível fora também dos avisos de morte (quem mata invisível não é citado), subida de rank (os cargos continuam sincronizando) e voto (online ou offline). Mensagem cancelada (chat de clã/grupo, /mute) nunca vai ao Discord. Exige ImperiumCore 1.5.5+.
- **1.3.1** (26/12/2026) — só o **chat Geral** vai ao Discord, pelo canal que o ImperiumEssentials 1.6.0+ marca (o Comércio não vaza; o /ignore de alguém não cala o outro; sem o Essentials o chat não vai). Invisível fora dos avisos; masmorra em grupo = um aviso. IP nunca vai ao Discord (nem com cor no meio, nem digitado no chat). Limite de 5 avisos públicos e 20 alertas por minuto. Canal de alertas acompanha o webhook do Core sem recarregar. Live 1.1.1: `/live` responde "módulo desligado" quando o módulo caiu.
- **1.3.0** (26/12/2026) — o **Live virou módulo deste jar** (um jar a menos; pasta, comandos, permissões e textos do Live não mudam; `modulos.live.ligado` liga/desliga; com o jar antigo do Live instalado o módulo fica desligado até você tirá-lo). Só o **chat geral** vai ao Discord (chat de grupo, clã, equipe ou comércio nunca). **Canal de alertas da equipe** (`canais.alertas`): Moderação, anticheat, sentinela de permissões e tradução desligada — só aviso, nunca ban, sem IP; se o ImperiumCore já manda os alertas pelo webhook, este canal fica quieto (sem alerta em dobro). Avisos de **chefe e masmorra pelos eventos do ImperiumCore**, com o mundo onde foi. Rede caindo: espera cresce até 15 min (sem martelar o Discord nem o log). Invisível lido do ImperiumCore. Todas as permissões aparecem no autocompletar do LuckPerms desde o boot. API pública `AvisosDiscord.publico` para outros plugins mandarem aviso (ex.: Fenda do Reino). Exige ImperiumCore 1.5.2+.
- **1.2.3** (23/12/2026) — status do ADM (motivo do robô desligado) e exemplos do `/discordadm testar` nos dois idiomas.
- **1.2.2** (23/12/2026) — textos e valores padrão neutros, sem o nome do servidor de origem (o seu vai no config e em `idiomas/`).
- **1.2.1** — opções editáveis no painel de configurações do ImperiumCore 1.4+.
- **1.2.0** — auditoria central do ImperiumCore; presente de vínculo como operação única (por conta do jogo e do Discord); modo seguro;
  log técnico; valores neutralizados no Discord; idioma por jogador; en-US completo.
- **1.1.0** — telas Minha conta e Admin, entrada no Menu do Reino, sugestões de nick, textos pt-BR e en-US.
- **1.0.2–1.0.6** — revisão de segurança independente (pausa global sem derrubar o vínculo de todos, IP escondido no console) e espelho
  opcional no banco (MariaDB/MySQL).
- **1.0.1** — vínculo seguro (código de 8 caracteres, limite global, confirmação no jogo) e bloqueio de silenciados/banidos.
- **1.0.0** — primeira versão.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.md) | Masmorra sem fim e caçada às criaturas de elite. |
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.md) | Guerra de clãs. |
| <img src="../ImperiumLive/icone.png" alt="" width="32"> | [ImperiumLive](../ImperiumLive/README.md) | Migrado: agora vem dentro do ImperiumDiscord. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.md) | Ranks e prestígios com requisitos configuráveis. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.md) | Migrado: agora vem dentro do ImperiumRegistro. |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.md) | Recompensas por voto em listas de servidores. |
