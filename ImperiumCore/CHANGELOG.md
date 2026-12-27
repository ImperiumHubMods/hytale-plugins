# Changelog — ImperiumCore

## 1.5.8 — Português
- Filtro de chat: letras de outros alfabetos que imitam as nossas (cirílico, grego e outras: `meuservidor.сom`), mais "pontos" falsos
  e espaços invisíveis não escondem mais um endereço; todos os domínios oficiais da internet (lista da IANA) são reconhecidos; domínio
  colado em hífen ou número (`discord.gg-entrem`, `discord.gg²`) e link com letras grudadas antes (`1http://`) viram [link].
- Menos falso positivo: "palavra.Palavra" sem espaço (`cheguei.De noite`, nome de clã `Lobos.GG`) não é mais tratado como link;
  tudo em maiúsculas, com caminho (`/`) ou com `.com/.net/.org/.br/.io/.xyz` continua sendo.
- Registro de blocos postos: a marca de área de uma seção com minério (ou outro bloco valioso, lista `livro.valiosos` na config)
  nunca vence — guardar minério posto e esperar não devolve o XP. Atividade numa área grande já marcada renova a marca dela. A data do
  servidor adiantada de repente não apaga marcas. A limpeza das marcas vencidas não trava mais o servidor por dezenas de milissegundos.
- Para quem programa plugins: `Hospedeiro.paraTeste(…, ClassLoader)` exige `-Dimperium.teste=sim`; recarregar um plugin tira a
  instância velha das telas; a marca de dono de máquina sobrevive a recarregar ou atualizar o plugin. `trocarEnderecos` examina até
  65.536 caracteres.

## 1.5.8 — English
- Chat filter: letters from other alphabets that imitate ours (Cyrillic, Greek and others: `meuservidor.сom`), more fake "dots" and
  invisible spaces no longer hide an address; every official internet domain (IANA list) is recognized; a domain glued to a hyphen
  or number (`discord.gg-entrem`, `discord.gg²`) and a link with letters glued before it (`1http://`) become [link].
- Fewer false positives: "word.Word" without a space (`cheguei.De noite`, clan name `Lobos.GG`) is no longer treated as a link; all
  caps, with a path (`/`) or with `.com/.net/.org/.br/.io/.xyz` still is.
- Placed-block record: the area mark of a section with ore (or another valuable block, list `livro.valiosos` in the config) never
  expires — storing placed ore and waiting does not give the XP back. Activity inside a large marked area renews its mark. A sudden
  jump forward of the server date does not erase marks. Cleaning expired marks no longer stalls the server for tens of milliseconds.
- For plugin developers: `Hospedeiro.paraTeste(…, ClassLoader)` requires `-Dimperium.teste=sim`; reloading a plugin removes the old
  instance from the screens; a machine owner mark survives reloading or updating the plugin. `trocarEnderecos` examines up to 65,536
  characters.

## 1.5.7 — Português
- Filtro de chat: endereço disfarçado não passa mais — sublinhado colado (`_discord.gg/abc`, `meuserver.com_`), hífen nas pontas,
  letras de largura cheia, ponto falso (`discord。gg`), domínios fora da lista antiga (`.de`, `.us` e outros) e link sem ponto
  (`http://localhost/x`) viram [link]. Nome de clã, grupo e holograma também não guarda domínio nem IP.
- Registro de blocos postos: a marca de "área suspeita" (que tira o XP de mineração de blocos sem registro) vence depois de 30 dias
  sem atividade na área (config `livro.validadeLapidesDias`, 0 = nunca) e não engrossa além de 1.024 blocos de lado
  (`livro.nivelMaxLapides`). Encher o registro de propósito continua sem liberar XP de bloco posto recente.
- Gravação do registro mais segura: faltando luz no meio da troca de arquivos, o arquivo novo completo é lido antes da cópia antiga.
- Para quem programa plugins: `Hospedeiro.setup()/start()/shutdown()` sem argumento agem só nos módulos do plugin que chama (nunca
  nos do Core); uma `Protecao.Resposta` sem decisão vale como falha (NÃO PODE); a marca de dono por nome de plugin exige também o jar
  de quem marcou; o número por permissão avisa uma vez quando um nó fora da grade (ex.: `.12345`) é ignorado e não trava com faixa
  encostada em `Integer.MAX_VALUE`. Atenção: a `Resposta` tem 5 campos desde a 1.5.5 — um *record pattern* de 3 campos
  (`Resposta(var d, var q, var p)`) não compila mais; o construtor e os acessores antigos continuam.

## 1.5.7 — English
- Chat filter: disguised addresses no longer get through — glued underscore (`_discord.gg/abc`, `meuserver.com_`), hyphens at the
  edges, full-width letters, fake dots (`discord。gg`), domains missing from the old list (`.de`, `.us` and others) and dot-less links
  (`http://localhost/x`) become [link]. Clan, party and hologram names no longer keep a domain or IP either.
- Placed-block record: the "suspicious area" mark (which removes mining XP from unrecorded blocks) expires after 30 days without
  activity in the area (config `livro.validadeLapidesDias`, 0 = never) and does not grow coarser than 1,024 blocks per side
  (`livro.nivelMaxLapides`). Filling the record on purpose still does not release XP for recently placed blocks.
- Safer record saving: if power fails in the middle of the file swap, the complete new file is read before the old copy.
- For plugin developers: `Hospedeiro.setup()/start()/shutdown()` without arguments act only on the calling plugin's modules (never
  the Core's); a `Protecao.Resposta` without a decision counts as a failure (CANNOT); the owner mark by plugin name also requires the
  marking jar; number-by-permission warns once when an off-grid node (e.g. `.12345`) is ignored and no longer hangs with a range
  touching `Integer.MAX_VALUE`. Note: `Resposta` has had 5 components since 1.5.5 — a 3-component *record pattern*
  (`Resposta(var d, var q, var p)`) no longer compiles; the old constructor and accessors remain.

## 1.5.6 — Português
- Filtro de chat: um endereço (site ou IP) escondido no meio de muitos códigos de cor, ou colado em pontuação ("1.2.3.4."), não passa
  mais — vira [link].
- Para quem programa plugins: o número por permissão aceita faixas largas (ex.: limite de chunks de 1 a 100 000) com teto escolhido
  por chamada, sem inundar o LuckPerms de perguntas.

## 1.5.6 — English
- Chat filter: an address (site or IP) hidden among many colour codes, or glued to punctuation ("1.2.3.4."), no longer gets through —
  it becomes [link].
- For plugin developers: number-by-permission accepts wide ranges (e.g. chunk limit from 1 to 100 000) with a per-call ceiling, without
  flooding LuckPerms with checks.

## 1.5.5 — Português
- Blocos postos guardados no arquivo não "viram naturais" depois de reiniciar quando o registro está acima do limite: a área que não
  coube fica marcada e continua contando como posta.
- Quem coloca blocos em quantidade enorme numa hora não empurra para fora do registro os blocos dos outros jogadores — sai primeiro o
  enchimento dele.
- Filtro de chat no Core: qualquer plugin de chat (clã, grupo, Reino) pede ao Core o texto pronto — sem cores, sem links, sem
  caracteres invisíveis e com o antispam único do servidor (um histórico só para todos os canais).
- Para quem programa plugins: a resposta da proteção diz se a recusa é regra ou defeito do provedor, e o vínculo entre jogadores lista
  todos os laços (mesmo grupo, mesmo clã, aliado) separados.

## 1.5.5 — English
- Placed blocks saved in the file no longer "turn natural" after a restart when the record is over its limit: the area that did not fit
  stays marked and still counts as placed.
- Someone placing a huge number of blocks in one hour no longer pushes other players' blocks out of the record — their own filler leaves
  first.
- Chat filter in the Core: any chat plugin (clan, party, kingdom) asks the Core for the ready text — no colours, no links, no invisible
  characters, plus the server's single anti-spam (one history for every channel).
- For plugin developers: the protection answer says whether a refusal is a rule or a provider failure, and the player bond lists every
  tie (same party, same clan, ally) separately.

## 1.5.4 — Português
- Blocos postos não "viram naturais" quando o registro enche: a área que sai do registro deixa uma marca, e bloco sem registro nessa área
  conta como posto (não dá XP de mineração). Áreas com minério saem por último. O registro ficou mais compacto e guarda até 5 milhões
  de blocos (antes 1 milhão).
- A limpeza do registro de blocos postos roda em segundo plano: colocar blocos nunca mais engasga o mundo.
- Proteção de máquinas: as marcas de dono de máquinas paradas há mais de 7 dias (ou que sumiram) são limpas sozinhas, com aviso no log
  quando o registro se aproxima do limite. Um plugin não troca nem apaga o dono de uma máquina marcada por outro plugin.
- O arquivo do registro aceita nome de mundo e bloco de mod com nome longo (antes podia ser recusado no boot), limita o que lê de um
  arquivo estragado e fica gravado com segurança mesmo se faltar luz logo depois.
- Para quem programa plugins: cada plugin pode ter o seu próprio hospedeiro de módulos (`Hospedeiro.de(this)`), sem misturar com o Core.

## 1.5.4 — English
- Placed blocks no longer "turn natural" when the record is full: the area that leaves the record leaves a marker, and a block with no
  record in that area counts as placed (no mining XP). Areas with ore leave last. The record is more compact and now holds up to 5 million
  blocks (was 1 million).
- Cleaning the placed-block record runs in the background: placing blocks never stalls the world.
- Machine protection: owner marks of machines idle for more than 7 days (or gone) are cleaned automatically, with a log warning when the
  record gets close to its limit. A plugin cannot change or remove the owner of a machine marked by another plugin.
- The record file accepts long world names and long mod block ids (before, it could be rejected on boot), limits what it reads from a
  damaged file and stays safely written even after a power cut right after saving.
- For plugin developers: each plugin can have its own module host (`Hospedeiro.de(this)`), without mixing with the Core.

## 1.5.3 — Português
- Blocos postos por jogadores continuam reconhecidos depois de reiniciar o servidor: o registro vai para o disco (a cada 5 min e ao
  desligar, com cópia de segurança) e é lido de volta ao ligar. Antes ele ficava só na memória e se perdia no reinício, o que deixava
  ganhar XP de mineração quebrando blocos colocados por você mesmo.
- O registro de blocos postos tem limite de memória e, ao chegar nele, descarta só as áreas menos usadas (antes apagava tudo de uma vez).
- Proteção: quando uma máquina, carrinho ou projétil mexe num bloco sem jogador, o pedido de proteção agora diz de quem é a máquina.
  Assim a proteção de terreno pode deixar a sua máquina funcionar no seu terreno. Sem dono conhecido, continua bloqueado.

## 1.5.3 — English
- Blocks placed by players are still recognised after a server restart: the record is saved to disk (every 5 minutes and on shutdown,
  with a backup copy) and loaded back on start. Before, it lived only in memory and was lost on restart, which let players earn mining
  XP by breaking blocks they had placed themselves.
- The placed-block record has a memory limit and, when it is reached, drops only the least used areas (before, it erased everything).
- Protection: when a machine, cart or projectile changes a block with no player, the protection request now says who owns the machine,
  so land protection can let your machine work on your land. With no known owner, it stays blocked.

## 1.5.2 — Português
- O valor mostrado é sempre o valor cobrado. Valor inteiro continua com ",00"; se algum plugin cobrar com centavo, o centavo aparece
  ("R$ 10,50"). Antes a tela cortava o centavo e podia mostrar menos do que era cobrado (achado da revisão de segurança).

## 1.5.2 — English
- The amount shown is always the amount charged. Whole values still show ",00"; if a plugin charges cents, the cents are shown
  ("R$ 10,50"). Before, the display dropped the cents and could show less than what was charged (security review finding).

## 1.5.1 — Português
- Dinheiro aparece sempre inteiro e com ",00" em todos os plugins ("R$ 1.234,00"); centavo que aparecer é zerado, nunca arredondado para cima.
- Permissão com número fora da faixa (ex.: `fabricacao.150` quando o máximo é 100) continua ignorada e agora é avisada no log, uma vez por jogador.
- Cobrança por teleporte no `config.json` (seção `teleporte`): desligada de fábrica, com custo por tipo (spawn, home, tpa, warp, rtp, back).
- O antispam passou a morar no módulo Filtro (ainda não ligado em canal de chat: entra com o chat do Essentials).
- Licença: a arte e os arquivos do plugin são de uso só junto do mod; proibido extrair ou reaproveitar.
- Tiradas 9 imagens `@2x` repetidas (pixel transparente); os caminhos que o jogo cita continuam.

## 1.5.1 — English
- Money always shows as a whole number with ",00"/".00" in every plugin ("R$ 1.234,00"); any cents are dropped, never rounded up.
- A numbered permission out of range (e.g. `fabricacao.150` when the maximum is 100) is still ignored and is now reported in the log, once per player.
- Teleport charging in `config.json` (`teleporte` section): off by default, with a cost per type (spawn, home, tpa, warp, rtp, back).
- The anti-spam now lives in the Filtro module (not yet wired to a chat channel: it comes with the Essentials chat).
- License: the plugin's art and files are for use only together with the mod; extracting or reusing them is prohibited.
- Removed 9 duplicated `@2x` images (transparent pixel); the paths the game references are still there.

## 1.5.0 — Português
- Hospedeiro de módulos: o ImperiumFiltro e o ImperiumIdioma agora rodam dentro do ImperiumCore (um jar a menos cada). Pasta de dados, config, comandos e permissões continuam os mesmos.
- Cada módulo tem interruptor `modulos.<nome>.ligado` no `config.json`; módulo com erro se desliga sozinho e o resto segue.
- Se o jar antigo do ImperiumFiltro ou do ImperiumIdioma ainda estiver instalado, o módulo fica desligado (nunca dois filtros); `/imperiumcore status` mostra o estado de cada módulo.
- Gravação mais segura para todos os plugins Imperium: a versão anterior de cada arquivo fica em `.bak`; arquivo ilegível é lido do `.bak` e uma cópia vai para `quarentena/`; gravar por link simbólico ou com `..` é recusado; arquivo gravado por versão mais nova não é rebaixado; `"64"` e `64.0` valem 64.
- Operação única mais firme: item que empilha não recebe mais marca escondida (continua empilhando; a origem fica na auditoria), e o mesmo pedido repetido com valores diferentes é recusado com alerta.
- Base de economia segura para os plugins de dinheiro: valores inteiros arredondados a favor do servidor, taxa para baixo, transferências sem travamento e alerta de dinheiro criado por fonte desconhecida.
- Número por permissão lido de um jeito só (ex.: `imperium.fabricacao.<1-100>`): vale o maior para limites e o menor para esperas, respeitando herança e negação do LuckPerms ou do sistema nativo.
- Trava de instância no banco: uma cópia do servidor (laboratório) nunca grava no banco do servidor de verdade (tabela `imperium_instancia`, `sql/instancia.sql`).
- Tradução: cliente em português de Portugal (e de Angola, Moçambique etc.) recebe o pt-BR em vez do inglês; tradução com marcador errado fica em inglês sozinha (nunca mensagem quebrada) e, se a tradução inteira falhar, tudo volta ao inglês sem parar o servidor; correções por arquivo (`correcoes.lang`) e `/imperiumidioma auditar` para achar o que falta traduzir.
- Interações com os nomes `CI_PlaceBlockBypass`, `CI_PlaceFluidBypass` e `CI_ExactStatsCondition` (no lugar do CheeInteracts): bloco e fluido perguntam à proteção antes; fogo não entra em terreno de outro nem no spawn, nem pela beira. `/imperiumcore interacoes` mostra quem é dono de cada nome e avisa se outro mod tomou um nome nosso.
- Proteção no centro: quebrar, colocar, usar bloco, fluido e fogo perguntam à proteção do servidor (terreno e spawn) num lugar só. Comer, beber e golpear não passam por ela. A tabela que diz o que cada interação faz vem do jogo e é conferida no boot; se o jogo mudou e a tabela ficou velha, aparece um aviso e o que era duvidoso fica negado em área com dono até regenerar.
- Placeholders nossos: `%imperium_<id>_<chave>%` (e as formas curtas), com `/imperium placeholders` (`list`, `parse`, `reload`, `version`…) e tela. Se o PlaceholderAPI estiver instalado, os dois conversam; se não estiver, `/papi` funciona igual. Os nomes antigos do EssentialsPlus, do SimpleClaims e do BetterScoreBoard continuam respondendo. IP nunca aparece em placeholder.
- `/imperium desempenho`: TPS e tempo de tick por mundo e quanto cada tarefa dos plugins Imperium gasta; tarefa lenta gera aviso.
- `/imperium pacotes`: mede quanto tempo os pacotes levam para sair, quantos somem no caminho e o tamanho da entrada de cada jogador. Só mede, não muda nada. Se algum mod engolir o pacote de teleporte, a medição por filtro abre sozinha e mostra quem foi.
- Licença offline para recursos premium (`/imperium licenca`): arquivo assinado preso à máquina, sem internet. Os plugins grátis não precisam dela.
- `/imperium preferencias`: cada jogador guarda as próprias preferências.

## 1.5.0 — English
- Module host: ImperiumFiltro and ImperiumIdioma now run inside ImperiumCore (one jar less each). Data folder, config, commands and permissions stay the same.
- Each module has a `modulos.<name>.ligado` switch in `config.json`; a module that fails turns itself off and the rest keeps running.
- If the old ImperiumFiltro or ImperiumIdioma jar is still installed, the module stays off (never two filters); `/imperiumcore status` shows each module.
- Safer saving for every Imperium plugin: the previous version of each file is kept as `.bak`; an unreadable file is read from `.bak` and a copy goes to `quarentena/`; writing through a symbolic link or with `..` is refused; a file saved by a newer version is never downgraded; `"64"` and `64.0` count as 64.
- Stronger one-time operations: stackable items no longer get a hidden mark (they keep stacking; the origin stays in the audit log), and the same request repeated with different values is refused with an alert.
- Safe economy base for money plugins: whole values rounded in the server's favour, fees rounded down, deadlock-free transfers and an alert for money created by an unknown source.
- Numeric permissions read one single way (e.g. `imperium.fabricacao.<1-100>`): the highest counts for limits and the lowest for cooldowns, respecting LuckPerms or native inheritance and negation.
- Database instance lock: a copy of the server (test lab) never writes to the real server's database (`imperium_instancia` table, `sql/instancia.sql`).
- Translation: Portuguese-from-Portugal (and Angola, Mozambique etc.) clients get pt-BR instead of English; a translation with a wrong placeholder stays in English on its own (never a broken message) and, if the whole translation fails, everything goes back to English without stopping the server; file corrections (`correcoes.lang`) and `/imperiumidioma auditar` to find what is left to translate.
- Interactions named `CI_PlaceBlockBypass`, `CI_PlaceFluidBypass` and `CI_ExactStatsCondition` (replacing CheeInteracts): block and fluid placement ask the protection first; fire never gets into someone else's claim or the spawn, not even from the edge. `/imperiumcore interacoes` shows who owns each name and warns when another mod took one of ours.
- Protection in the center: breaking, placing, using a block, fluids and fire ask the server protection (claims and spawn) in one single place. Eating, drinking and hitting don't go through it. The table that says what each interaction does comes from the game and is checked at boot; if the game changed and the table is old, a warning shows up and anything doubtful is denied in owned areas until it is regenerated.
- Our own placeholders: `%imperium_<id>_<key>%` (and the short forms), with `/imperium placeholders` (`list`, `parse`, `reload`, `version`…) and a screen. If PlaceholderAPI is installed, both talk to each other; if not, `/papi` works the same. The old EssentialsPlus, SimpleClaims and BetterScoreBoard names keep answering. An IP never shows in a placeholder.
- `/imperium desempenho`: TPS and tick time per world and how much each Imperium plugin task costs; a slow task raises a warning.
- `/imperium pacotes`: measures how long packets take to go out, how many get lost on the way and each player's join size. It only measures, it changes nothing. If a mod swallows the teleport packet, per-filter measuring opens on its own and shows who did it.
- Offline license for premium features (`/imperium licenca`): signed file bound to the machine, no internet. The free plugins don't need it.
- `/imperium preferencias`: each player keeps their own preferences.

## 1.4.4 — Português
- Moeda única para todos os plugins Imperium: `moeda.simbolo` (vazio = automático pelo ImperiumEssentials/VaultUnlocked, senão `$`) e separadores; os plugins deixam de ter "R$" fixo.
- Tela de Configurações mostra o interruptor `banco.ligado` de cada plugin (só ele: host, usuário e senha nunca aparecem).
- `/imperiumcore status`, `recarregar` e `grupos` em pt-BR e en-US.

## 1.4.4 — English
- Single currency for every Imperium plugin: `moeda.simbolo` (empty = automatic from ImperiumEssentials/VaultUnlocked, else `$`) and separators; plugins no longer have a fixed "R$".
- The Settings screen shows each plugin's `banco.ligado` switch (only that: host, user and password never show up).
- `/imperiumcore status`, `recarregar` and `grupos` in pt-BR and en-US.

## 1.4.3 — Português
- Primeira versão pública.
- Painel do ADM: Configurações de todos os plugins Imperium pela tela (`/imperiumconfig`), com revisão, gravação segura e volta automática em caso de erro.
- Permissões pela tela (`/permissoes`): catálogo de todos os plugins com busca, dar/tirar pelo LuckPerms e registro no `/lp tree` e `/lp editor`.
- Opções que rodam comando ou dão acesso exigem `imperiumcore.config.comandos`; marcas [C] e [R]; segredos nunca aparecem.
- Auditoria central (`/auditoria`): diário encadeado por hash, pesquisa, exportação, saúde, operações pendentes e conferência.
- Operação única: entregas dos plugins nunca acontecem em dobro.
- Banco de dados opcional: `banco.ligado` em cada plugin (padrão desligado); sem banco tudo funciona pelos arquivos locais.
- Idiomas da comunidade para todos os plugins (`/imperiumcore idioma`), log técnico por plugin e comandos pós-boot.
- Aviso de licença (`LICENSE.txt`) dentro do jar.

## 1.4.3 — English
- First public release.
- Admin panel: on-screen Settings for every Imperium plugin (`/imperiumconfig`), with review, safe saving and automatic rollback on error.
- On-screen Permissions (`/permissoes`): catalog of every plugin with search, grant/remove through LuckPerms and registration in `/lp tree` and `/lp editor`.
- Options that run commands or grant access need `imperiumcore.config.comandos`; [C] and [R] marks; secrets never shown.
- Central audit log (`/auditoria`): hash-chained journal, search, export, health, pending operations and verification.
- Single-use operations: plugin deliveries never happen twice.
- Optional database: `banco.ligado` in each plugin (off by default); without a database everything works with local files.
- Community languages for every plugin (`/imperiumcore idioma`), per-plugin technical log and post-boot commands.
- License notice (`LICENSE.txt`) inside the jar.

### Versões anteriores / Previous versions
- 1.4.0–1.4.2 — painel do ADM / admin panel.
- 1.3.0–1.3.4 — auditoria central e operação única / central audit log and single-use operations.
- 1.2.0–1.2.2 — espelho opcional no banco / optional database mirror.
- 1.1.x — comandos pós-boot / post-boot commands.
- 1.0.0 — primeira versão / first version.
