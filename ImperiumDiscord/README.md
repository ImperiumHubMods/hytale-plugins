<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumDiscord — ponte completa entre o servidor e o Discord

> Versão 1.2.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz

O ImperiumDiscord liga o seu servidor a um servidor do Discord através de um **robô próprio**, sem biblioteca pesada (API REST e Gateway do Discord direto pelo Java).

O **chat** vai e volta: o que se fala no jogo aparece num canal do Discord e o que se fala nesse canal aparece no jogo — só para quem vinculou a conta, e nunca para quem está silenciado ou banido. Menções em massa e formatação são neutralizadas.

O robô também publica **avisos**: entrada, saída, primeira vez no servidor, morte, servidor ligou/desligou, conquistas (rank, votos, chefes, masmorras), além de manter um **contador de jogadores online** no nome de um canal e um status "Jogando…".

Um **canal de console** espelha o log do servidor (escondendo linhas com senha, token e endereços IP) e permite que cargos ou usuários autorizados rodem comandos no servidor pelo Discord.

O **vínculo de conta** é feito por código: o jogador usa `/discord vincular`, recebe um código de uso único, manda por mensagem privada ao robô e confirma no jogo com `/discord confirmar`. Vinculado, ganha o cargo do rank e apelido igual ao nick.

Sem token configurado, o plugin fica desligado e quieto (uma linha no log e nada mais).

## Recursos

- Chat jogo ↔ Discord com proteção contra menções, markdown e códigos de cor.
- Só vinculado fala do Discord para o jogo; silenciado/banido é bloqueado (na dúvida, bloqueia).
- 14 tipos de aviso, cada um liga/desliga, com mensagens embutidas (embeds) opcionais.
- Contador de online no nome de um canal (respeitando o limite de trocas do Discord) e status do robô.
- Canal de console com espelho do log, filtro de linhas sensíveis, limite de linhas por minuto e execução de comandos por cargo/usuário permitido.
- Vínculo por código de 8 caracteres, uso único, validade curta, limite por pessoa e limite global contra chute, e confirmação obrigatória no jogo.
- Cargos sincronizados: um cargo por rank, grupos de permissão → cargos, cargo de "vinculado" e apelido = nick.
- Presente opcional ao vincular, uma vez por conta do jogo **e** por conta do Discord, nunca em dobro.
- Tudo editável no `.lang`, inclusive os textos enviados ao Discord.
- Todas as opções editáveis pelo painel do ADM dentro do jogo (com ImperiumCore 1.4+).

## Telas

- **Minha conta** — `/discord` ou **Menu do Reino › Correio e mensagens › Discord**: situação do vínculo, **Gerar código**, **Confirmar vínculo**, **Desligar do Discord** (com confirmação) e **Convite no chat** — cada botão só aparece com a mesma permissão do subcomando.
- **Admin** — `/discordadm` ou **Menu do Reino › Equipe › Discord (admin)** (com `imperiumdiscord.admin`): estado, recarregar, avisos de teste, quem é / conferir cargos / vincular / desvincular um jogador (escolhido numa lista dos online) e anunciar num canal (com confirmação).

Todas as telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. Ação perigosa pede **confirmação** na própria tela. A tela usa o idioma do jogo de quem vê (pt-BR ou en-US; outro = o padrão do servidor). Permissões são as mesmas dos comandos — a tela nunca libera mais.

## Comandos

### Jogadores

| Comando | Sintaxe | O que faz | Permissão |
|---|---|---|---|
| `/discord` | `/discord` | Abre a tela Minha conta | livre |
| `/discord vincular` | `/discord vincular` | Gera o código para mandar ao robô | `imperiumdiscord.vincular` |
| `/discord confirmar` | `/discord confirmar` | Confirma o vínculo pedido pelo Discord | `imperiumdiscord.confirmar` |
| `/discord desvincular` | `/discord desvincular` | Desfaz o vínculo (se `vinculo.permitirDesvincular`) | `imperiumdiscord.desvincular` |
| `/discord convite` | `/discord convite` | Mostra o convite do Discord | `imperiumdiscord.convite` |

### Administração

| Comando | Sintaxe | O que faz | Permissão |
|---|---|---|---|
| `/discordadm` | `/discordadm` | Abre o painel de admin | `imperiumdiscord.admin` |
| `/discordadm status` | `/discordadm status` | Conexão, canais e estado do vínculo | `imperiumdiscord.admin` |
| `/discordadm recarregar` | `/discordadm recarregar` | Relê config, token e idiomas | `imperiumdiscord.admin` |
| `/discordadm testar` | `/discordadm testar <tudo\|entrada\|saida\|primeira\|morte\|pvp\|chat\|rankup\|voto\|chefe\|conquista\|masmorra\|vinculo\|ligou\|desligou>` | Envia um aviso de teste | `imperiumdiscord.admin` |
| `/discordadm anunciar` | `/discordadm anunciar <conquistas\|chat\|status\|registro\|console> <texto>` | Envia um texto a um canal (usado por outros plugins pelo console) | `imperiumdiscord.admin` |
| `/discordadm vincular` | `/discordadm vincular <jogador> <idDiscord>` | Vincula à mão | `imperiumdiscord.admin` |
| `/discordadm desvincular` | `/discordadm desvincular <jogador>` | Desfaz um vínculo | `imperiumdiscord.admin` |
| `/discordadm quem` | `/discordadm quem <jogador>` | Mostra o vínculo de um jogador (nick ou id) | `imperiumdiscord.admin` |
| `/discordadm sincronizar` | `/discordadm sincronizar <jogador\|*>` | Sincroniza cargos agora | `imperiumdiscord.admin` |
| `/discordadm testepresente` | `/discordadm testepresente <nick> <idDiscord>` | Testa o presente de vínculo sem robô (só com `permitirTestes = true`) | `imperiumdiscord.admin` |

O console pode usar todos os comandos de administração.

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumdiscord.vincular` | Todos os jogadores | `/discord vincular` |
| `imperiumdiscord.confirmar` | Todos os jogadores | `/discord confirmar` |
| `imperiumdiscord.desvincular` | Todos os jogadores | `/discord desvincular` |
| `imperiumdiscord.convite` | Todos os jogadores | `/discord convite` |
| `imperiumdiscord.admin` | Administração | `/discordadm` e o painel de admin; desvincular mesmo com `permitirDesvincular` desligado |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (/vanish do EssentialsPlus) nas listas e sugestões de nick (nó comum a todos os plugins Imperium) |

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumDiscord/config.json`. O **token do robô** fica num arquivo separado na mesma pasta (`arquivoToken`, padrão `token.txt`) — nunca dentro do `config.json`; proteja-o e não o publique. Recarregar: `/discordadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão (mensagens no Discord) |
| `prefixo` | `&8[&9Discord&8] &r` | Prefixo no jogo |
| `arquivoToken` | `token.txt` | Arquivo com o token do robô |
| `apiBase` | API v10 oficial do Discord | Endereço da API (só muda em teste) |
| `servidor` | vazio | ID do servidor (guild) do Discord |
| `convite` | vazio | Link de convite mostrado no `/discord convite` |
| `permitirTestes` | `false` | Libera `/discordadm testepresente` (laboratório) |
| `canais.chat` / `conquistas` / `status` / `console` / `online` / `registro` | vazio | IDs dos canais (vazio = recurso desligado) |
| `cargos.vinculado` | vazio | Cargo de quem vinculou |
| `cargos.ranks` / `cargos.grupos` | `{}` | Rank → cargo e grupo de permissão → cargo |
| `cargos.apelidoIgualAoNick` / `minutosSincronia` | `true` / `5` | Apelido e intervalo de sincronia |
| `chat.jogoParaDiscord` / `discordParaJogo` / `soVinculadoFala` | `true` / `true` / `true` | Sentidos do chat (deixe `soVinculadoFala` ligado) |
| `chat.maxCaracteres` | `256` | Tamanho máximo da mensagem |
| `chat.aceitarCanceladoPeloEssentials` | `true` | Aceita mensagens que o EssentialsPlus reformatou (menos de silenciados) |
| `avisos.entrada` / `saida` / `primeiraVez` / `morte` / `ligou` / `desligou` / `statusNoChat` | `true` | Avisos de presença e servidor |
| `avisos.rankup` | `false` | Anúncio próprio de rank (desligado para não sair em dobro) |
| `avisos.votos` / `chefes` / `masmorras` / `conquistasEndgame` / `vinculos` | `true` | Avisos de conquistas |
| `avisos.embeds` | `true` | Mensagens embutidas coloridas |
| `vinculo.caracteresCodigo` / `minutosValidade` | `8` / `5` | Tamanho (8–12) e validade (1–10 min) do código |
| `vinculo.tentativasPor10Min` / `falhasGlobaisPor10Min` / `minutosPausaGlobal` | `5` / `20` / `10` | Limites contra chute de código |
| `vinculo.minutosConfirmacao` | `2` | Prazo para `/discord confirmar` |
| `vinculo.comandosPresente` | `[]` | Comandos do presente de vínculo (ex.: `money add {uuid} 500`) |
| `vinculo.permitirDesvincular` | `true` | Jogador pode desvincular sozinho |
| `online.ativo` / `minutos` | `true` / `10` | Contador de online no nome do canal |
| `online.formato` / `formatoDesligado` | `👥┃Online: {n}` / `🔴┃Servidor desligado` | Nome do canal ligado/desligado |
| `online.statusRobo` | `ImperiumTale · {n} súditos no Reino 👑` | Status "Jogando…" do robô — **troque pelo nome do seu servidor** |
| `console.espelharLog` | `true` | Espelha o log no canal de console |
| `console.ignorar` | lista de padrões | Linhas do log que não vão ao canal |
| `console.ocultar` | padrão com senha/token/segredo | Linhas escondidas como `[linha oculta]` |
| `console.cargosPermitidos` / `usuariosPermitidos` | `[]` | Quem pode rodar comandos pelo canal |
| `console.segundosComando` / `maxLinhasPorMinuto` | `10` / `120` | Tempo de resposta e limite de linhas |
| `gateway.conteudoMensagens` | `true` | Pede a "Message Content Intent" |
| `gateway.endereco` | vazio | Endereço do Gateway (só muda em teste) |

**Nome do servidor nos textos padrão:** nesta versão, o status do robô (`online.statusRobo`) e alguns textos padrão do `.lang` (`cmd.discord`, `cmd.discord.convite`, `jogo.convite`, `jogo.sem-convite`, `discord.ligou`, `discord.voto`, `discord.dm-ok`) citam o nome do servidor onde o plugin foi criado. Troque-os: `online.statusRobo` pelo painel de configurações ou no `config.json`, e os textos na cópia `mods/ImperiumHub_ImperiumDiscord/idiomas/<idioma>.lang` (depois `/discordadm recarregar`). Se o robô ainda não conectou, o nome mostrado no painel cai num nome padrão até o Discord responder.

Dados: `mods/ImperiumHub_ImperiumDiscord/dados/vinculos.json` (vínculos, presentes, quem já entrou; gravação atômica com `.bak`).

## Painel de configurações (ImperiumCore 1.4+)

Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis dentro do jogo pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pelas faixas do plugin, o arquivo anterior vira `.bak`, o plugin recarrega na hora e a mudança entra na auditoria. O token, endereços de API e o arquivo do token nunca aparecem na tela; opções que dão acesso (ex.: cargos/usuários que rodam comandos, comandos do presente) só mudam com `imperiumcore.config.comandos`.

As permissões do plugin aparecem no catálogo **`/permissoes`** (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edita-se o `config.json` e usa-se `/discordadm recarregar`.

## Banco de dados (opcional)

- **Sem banco (padrão de fábrica):** tudo funciona só com arquivos (`dados/vinculos.json`). Nada é conectado.
- **Com banco MariaDB/MySQL:** o ImperiumCore mantém uma **cópia** (espelho) dos vínculos, presentes e jogadores conhecidos na tabela `discord_espelho` — útil para um site ou painel mostrar quem vinculou. O arquivo continua sendo a verdade; banco fora não atrapalha o jogo (a pendência é reenviada quando ele volta).
- Como ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `ligado`, `segundos` e `banco` (`host`, `porta`, `base`, `usuario`, `senha`), e a tabela com o `sql/espelho.sql` do código-fonte (ajuste base e usuário). Sem esse arquivo, o Core usa o banco do ImperiumPonte se ele estiver instalado; sem nenhum dos dois, fica só no disco.
- Para desligar mesmo com o ImperiumPonte instalado: `"ligado": false` no `espelho.json` do Core. O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para o painel de configurações).
- Um robô do Discord seu, com a **Message Content Intent** ligada no portal de desenvolvedores (sem ela, o chat Discord → jogo e o console ficam desligados; o resto funciona).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — aparece no **Menu do Reino** (Correio e mensagens › Discord; admin em Equipe) e a tela ganha **Voltar ao menu**; o `money add … op=` paga o presente de vínculo sem nunca pagar em dobro (sem ele, um presente com `money` fica adiado).
- **ImperiumRankup** — rank do jogador → cargo no Discord e anúncio de rank.
- **EssentialsPlus** — silenciado/banido bloqueado, invisíveis escondidos, chat formatado.
- **Votifier** (avisos de voto), **Endgame & QoL** (chefes e conquistas), **MajorDungeons** (masmorras).
- **LuckPerms** — grupos de permissão → cargos.

**Recomendados**
- ImperiumVotos · ImperiumRankup · ImperiumClas (anuncia guerras no canal de conquistas).

## Instalação

1. Crie um aplicativo e um robô no portal de desenvolvedores do Discord, ligue a Message Content Intent e convide o robô ao seu servidor.
2. Pare o servidor do jogo e coloque o `ImperiumCore` (1.3.3+) e o `ImperiumDiscord-1.2.1.jar` em `mods/`.
3. Suba uma vez para criar `mods/ImperiumHub_ImperiumDiscord/config.json`.
4. Grave o token do robô no arquivo `token.txt` da pasta do plugin (permissão restrita) e preencha os IDs de servidor, canais e cargos no `config.json`.
5. Troque `online.statusRobo` e os textos com o nome do servidor (ver Configuração).
6. Dê `imperiumdiscord.vincular`, `.confirmar`, `.desvincular` e `.convite` a todos e `imperiumdiscord.admin` à administração.
7. Rode `/discordadm recarregar`, depois `/discordadm status` e `/discordadm testar tudo`.

## Como traduzir

- Os textos ficam em `Server/Languages/pt-BR/imperiumdiscord.lang` (padrão) e `en-US/imperiumdiscord.lang` (inglês completo), no formato `chave = texto` com marcadores `{{nome}}` — mantenha os marcadores.
- Na primeira partida o plugin copia os arquivos para `mods/ImperiumHub_ImperiumDiscord/idiomas/`; edite a cópia e use `/discordadm recarregar`. Chave que faltar cai no padrão.
- Telas e respostas seguem o idioma do jogo de quem vê (pt → pt-BR, en → en-US); as mensagens no Discord saem no `idioma` do servidor.
- Novos idiomas (ex.: `es-ES.lang`) sem recompilar, pelo ImperiumCore: `/imperiumcore idioma exportar ImperiumDiscord`.

## Auditoria e logs

A ponte grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do Reino › Equipe):
- **Vínculo por código:** gerar (o código **nunca** é gravado), tentativas recusadas (inexistente, vencido, limite, pausa global, com o ID do Discord que tentou), aceito, expirou.
- **Vincular/desvincular:** jogador ↔ ID do Discord, como (código + confirmação, ADM, tela) e quem fez.
- **Cargos:** dar/tirar com o motivo (vinculado, rank, grupo, desvínculo) e a resposta do Discord; apelido.
- **Mensagens do sistema ao Discord:** só o **tipo**, o canal e o resultado — **nunca o texto**. O chat e o espelho do console não viram evento (privacidade e volume).
- **ADM:** abrir painel, recarregar, testar, anunciar, quem, sincronizar, comandos pelo canal de console (quem, só o nome do comando).
- **Presente de vínculo:** operação única do Core (por conta do jogo e por conta do Discord); entregue, adiado, parcial ou incerto — incerto fica **pendente para a equipe** em `/auditoria` › Operações, nunca repetido sozinho.

**Modo seguro:** com o diário da auditoria parado, o presente fica adiado; vincular, cargos e avisos continuam.
**Dados ilegíveis:** `vinculos.json` que não abre → modo **BLOQUEADO** (vincular/desvincular/presentes recusados, arquivo nunca sobrescrito) até você consertar e recarregar.
**Log técnico:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumDiscord/AAAA-MM-DD.jsonl`.
**Valores no Discord:** nicks validados e valores livres sem `&`, `§`, menções e quebras de linha; mensagens com `allowed_mentions` vazio (ninguém é marcado).

## Perguntas frequentes

**Sem token o plugin dá erro?** Não. Ele escreve uma linha no log e não abre nenhuma conexão.

**Alguém pode vincular minha conta chutando códigos?** O código tem 8 caracteres, uso único, vale poucos minutos, há limite por pessoa e global, e mesmo com o código certo o vínculo só acontece depois que **você** confirma no jogo.

**Um jogador silenciado pode falar pelo Discord?** Não. Silenciado ou banido é bloqueado; se a checagem falhar, a mensagem é descartada.

**O canal de console mostra senhas ou IPs?** Linhas com senha, token ou segredo são escondidas, e endereços IP viram `[ip]`.

**O contador de online não atualiza na hora.** O Discord só permite renomear um canal 2 vezes a cada 10 minutos; o plugin respeita esse limite.

**Dá para ganhar o presente de vínculo duas vezes?** Não: ele é único por conta do jogo e por conta do Discord.

## Histórico de versões

- **1.2.2** (23/12/2026) — textos e valores padrão neutros (sem o nome, site ou loja do servidor de origem — o seu vai no config e em `idiomas/`).
- **1.2.1** (23/12/2026) — config editável no painel do ADM do ImperiumCore 1.4+ (Menu do Reino › Equipe › Configurações), com conferência de faixas, `.bak` e recarga.
- **1.2.0** (23/12/2026) — auditoria central; presente de vínculo como operação única (por conta do jogo e do Discord); modo seguro e modo BLOQUEADO; log técnico; valores neutralizados no Discord; idioma por jogador; en-US completo.
- **1.1.0** (23/12/2026) — telas (Minha conta e Admin), Menu do Reino, sugestões de nick, pt-BR e en-US.
- **1.0.2–1.0.6** (20–22/12/2026) — revisão de segurança independente, bloqueio de silenciados/banidos e espelho opcional no banco (1.0.6).
- **1.0.1** (20/12/2026) — vínculo seguro (código de 8 caracteres, limite global, confirmação no jogo).
- **1.0.0** — primeira versão.

## Licença

Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
