# Novidades — ImperiumCore

## 1.5.8 — Português
A maior atualização do ImperiumCore até agora: ele passa a trazer dentro dele o filtro de chat e a tradução, ganha placeholders próprios, um sistema de interações e uma proteção central que vale para todos os plugins Imperium.

### O que tem de novo
- Agora o ImperiumCore traz dentro dele o que antes era o ImperiumFiltro e o ImperiumIdioma; quem usava esses plugins separados pode removê-los. Pasta de dados, config, comandos e permissões continuam os mesmos.
- Cada módulo tem um interruptor próprio (`modulos.<nome>.ligado` no `config.json`). Se um módulo der erro, só ele se desliga e o resto segue funcionando; `/imperiumcore status` mostra o estado de cada um.
- Placeholders próprios: `%imperium_<id>_<chave>%` (e as formas curtas), com `/imperium placeholders` (`list`, `parse`, `reload`, `version`…) e uma tela. Com o PlaceholderAPI instalado, os dois conversam; sem ele, `/papi` funciona igual.
- Os nomes de placeholder antigos do EssentialsPlus, do SimpleClaims e do BetterScoreBoard continuam respondendo. IP nunca aparece em placeholder.
- Interações `CI_PlaceBlockBypass`, `CI_PlaceFluidBypass` e `CI_ExactStatsCondition`, no lugar do CheeInteracts: bloco e fluido perguntam à proteção antes, e fogo não entra em terreno de outro jogador nem no spawn, nem pela beira.
- `/imperiumcore interacoes` mostra quem é dono de cada nome de interação e avisa se outro mod tomou um nome nosso.
- Proteção no centro: quebrar, colocar, usar bloco, fluido e fogo perguntam à proteção do servidor (terreno e spawn) num lugar só. Comer, beber e golpear não passam por ela.
- Filtro de chat no Core: qualquer plugin de chat (clã, grupo e outros) recebe do Core o texto pronto — sem cores, sem links, sem caracteres invisíveis e com um antispam único para todos os canais.
- `/imperium desempenho`: TPS e tempo de tick por mundo, e quanto cada tarefa dos plugins Imperium gasta; tarefa lenta gera aviso.
- `/imperium pacotes`: mede quanto tempo os pacotes levam para sair, quantos se perdem no caminho e o tamanho da entrada de cada jogador. Só mede, não muda nada; se algum mod engolir o pacote de teleporte, mostra quem foi.
- `/imperium preferencias`: cada jogador guarda as próprias preferências.
- Cobrança por teleporte (seção `teleporte` do `config.json`): desligada de fábrica, com custo por tipo (spawn, home, tpa, warp, rtp, back).
- Base de economia segura para os plugins de dinheiro: valores inteiros arredondados a favor do servidor, taxa para baixo, transferências sem travamento e alerta de dinheiro criado por fonte desconhecida.
- Trava de instância no banco: uma cópia de teste do servidor nunca grava no banco do servidor de verdade (tabela `imperium_instancia`, `sql/instancia.sql`).
- Licença offline para recursos premium (`/imperium licenca`): arquivo assinado, preso à máquina, sem internet. Os plugins grátis não precisam dela.

### Melhorias
- Tradução: cliente em português de Portugal (e de Angola, Moçambique etc.) recebe o pt-BR em vez do inglês; correções por arquivo (`correcoes.lang`) e `/imperiumidioma auditar` para achar o que falta traduzir.
- Registro de blocos postos guardado em disco (a cada 5 minutos e ao desligar, com cópia de segurança), mais compacto e com espaço para até 5 milhões de blocos (antes 1 milhão). A limpeza roda em segundo plano: colocar blocos não engasga mais o mundo.
- Quem coloca blocos em quantidade enorme não empurra para fora do registro os blocos dos outros jogadores — sai primeiro o enchimento dele. Áreas com minério saem por último.
- A marca de "área suspeita" vence após 30 dias sem atividade (`livro.validadeLapidesDias`, 0 = nunca) e não passa de 1.024 blocos de lado (`livro.nivelMaxLapides`). Atividade numa área marcada renova a marca.
- O filtro de chat reconhece todos os domínios oficiais da internet (lista da IANA) e dá menos falso positivo: "palavra.Palavra" sem espaço (`cheguei.De noite`, clã `Lobos.GG`) não vira mais link.
- Gravação mais segura para todos os plugins Imperium: a versão anterior fica em `.bak`, arquivo ilegível é lido do `.bak` (com cópia em `quarentena/`), gravação por link simbólico ou com `..` é recusada, e arquivo de versão mais nova não é rebaixado. Mesmo faltando luz no meio, o arquivo novo completo é usado.
- Proteção de máquinas: o pedido de proteção diz de quem é a máquina, carrinho ou projétil, então a sua máquina funciona no seu terreno (sem dono conhecido, continua bloqueada). Marcas de máquinas paradas há mais de 7 dias são limpas sozinhas, e um plugin não troca o dono marcado por outro.
- Número por permissão (ex.: `imperium.fabricacao.<1-100>`) lido de um jeito só: vale o maior para limites e o menor para esperas, respeitando herança e negação do LuckPerms. Valor fora da faixa é avisado no log, uma vez por jogador.
- Para quem programa plugins: cada plugin pode ter o próprio hospedeiro de módulos (`Hospedeiro.de(this)`); o número por permissão aceita faixas largas (até 100 000); a resposta da proteção diz se a recusa é regra ou defeito; e o vínculo entre jogadores lista todos os laços separados.

### Correções
- Dava para ganhar XP de mineração quebrando blocos que você mesmo colocou, porque o registro se perdia ao reiniciar o servidor — não acontece mais.
- Blocos postos "viravam naturais" quando o registro enchia ou depois de reiniciar acima do limite — agora a área fica marcada e continua contando como posta.
- Guardar minério posto e esperar a marca vencer devolvia o XP — a marca de área com minério (ou com bloco da lista `livro.valiosos`) nunca vence.
- Adiantar a data do servidor de repente apagava marcas, e a limpeza das marcas vencidas travava o servidor por dezenas de milissegundos — os dois problemas acabaram.
- Endereço disfarçado escapava do filtro: letras de outros alfabetos (`meuservidor.сom`), letras de largura cheia, pontos falsos (`discord。gg`), espaços invisíveis, sublinhado ou hífen nas pontas, domínio colado em hífen ou número (`discord.gg-entrem`), `1http://` e link sem ponto (`http://localhost/x`) — agora tudo vira [link].
- Endereço escondido no meio de muitos códigos de cor ou colado em pontuação (um IP terminado em ponto) passava pelo filtro — agora vira [link]. Nome de clã, grupo e holograma também não guarda mais domínio nem IP.
- A tela podia mostrar um valor menor do que o cobrado, porque cortava o centavo — agora o valor mostrado é sempre o cobrado ("R$ 1.234,00", ou "R$ 10,50" se houver centavo).
- O arquivo do registro podia ser recusado no boot com nome de mundo ou bloco de mod longo — agora é aceito, e um arquivo estragado não é lido sem limite.
- Tradução com marcador errado mostrava mensagem quebrada — agora essa frase fica em inglês; se a tradução inteira falhar, tudo volta ao inglês sem parar o servidor.
- Item que empilha recebia uma marca escondida — não recebe mais (continua empilhando), e o mesmo pedido repetido com valores diferentes é recusado com alerta.

### Por que mudou
- Juntar o filtro de chat e a tradução no Core deixa o dono do servidor com menos plugins para instalar e atualizar.
- Proteção, economia e filtro num lugar só fazem todos os plugins Imperium seguirem as mesmas regras, sem brechas entre um e outro.
- Os ajustes no registro de blocos e no filtro fecham truques de XP e de divulgação de outros servidores, sem pesar no desempenho.

### Ao atualizar
- Remova `ImperiumFiltro-*.jar` e `ImperiumIdioma-*.jar` da pasta `mods/`: enquanto eles estiverem instalados, o módulo correspondente fica desligado (para nunca haver dois filtros).
- Para quem programa plugins: `Protecao.Resposta` tem 5 campos desde a 1.5.5 — um *record pattern* de 3 campos não compila mais; o construtor e os acessores antigos continuam.

## 1.5.8 — English
The biggest ImperiumCore update so far: it now carries the chat filter and the translation inside it, and gains its own placeholders, an interactions system and central protection that applies to every Imperium plugin.

### What's new
- ImperiumCore now carries inside it what used to be ImperiumFiltro and ImperiumIdioma; if you used those plugins separately, you can remove them. Data folder, config, commands and permissions stay the same.
- Each module has its own switch (`modulos.<nome>.ligado` in `config.json`). If a module fails, only that one turns off and the rest keeps running; `/imperiumcore status` shows the state of each one.
- Our own placeholders: `%imperium_<id>_<chave>%` (and the short forms), with `/imperium placeholders` (`list`, `parse`, `reload`, `version`…) and a screen. With PlaceholderAPI installed, both talk to each other; without it, `/papi` works the same.
- The old placeholder names from EssentialsPlus, SimpleClaims and BetterScoreBoard keep answering. An IP never shows up in a placeholder.
- Interactions `CI_PlaceBlockBypass`, `CI_PlaceFluidBypass` and `CI_ExactStatsCondition`, replacing CheeInteracts: blocks and fluids ask the protection first, and fire does not get into another player's land or the spawn, not even from the edge.
- `/imperiumcore interacoes` shows who owns each interaction name and warns if another mod took one of ours.
- Central protection: breaking, placing, using blocks, fluids and fire ask the server protection (land and spawn) in a single place. Eating, drinking and hitting do not go through it.
- Chat filter in the Core: any chat plugin (clan, party and others) gets the ready text from the Core — no colors, no links, no invisible characters, and a single anti-spam for every channel.
- `/imperium desempenho`: TPS and tick time per world, and how much each Imperium plugin task costs; slow tasks raise a warning.
- `/imperium pacotes`: measures how long packets take to go out, how many get lost on the way and the size of each player's inbound queue. It only measures and changes nothing; if a mod swallows the teleport packet, it shows which one.
- `/imperium preferencias`: each player keeps their own preferences.
- Teleport charges (`teleporte` section of `config.json`): off by default, with a cost per type (spawn, home, tpa, warp, rtp, back).
- Safe economy base for money plugins: whole values rounded in the server's favor, fees rounded down, transfers without deadlocks and an alert for money created by an unknown source.
- Database instance lock: a test copy of the server never writes to the real server's database (`imperium_instancia` table, `sql/instancia.sql`).
- Offline license for premium features (`/imperium licenca`): a signed file, bound to the machine, no internet needed. The free plugins do not need it.

### Improvements
- Translation: clients in European Portuguese (and Angola, Mozambique etc.) get pt-BR instead of English; per-file corrections (`correcoes.lang`) and `/imperiumidioma auditar` to find what is still untranslated.
- The placed-blocks record is saved to disk (every 5 minutes and on shutdown, with a backup copy), is more compact and holds up to 5 million blocks (was 1 million). Cleanup runs in the background: placing blocks no longer makes the world stutter.
- Someone placing a huge amount of blocks no longer pushes other players' blocks out of the record — their own filler goes first. Areas with ore go last.
- The "suspicious area" mark expires after 30 days without activity (`livro.validadeLapidesDias`, 0 = never) and never grows beyond 1,024 blocks per side (`livro.nivelMaxLapides`). Activity in a marked area renews the mark.
- The chat filter recognizes every official internet domain (IANA list) and gives fewer false positives: "word.Word" without a space (`cheguei.De noite`, clan `Lobos.GG`) is no longer treated as a link.
- Safer saving for every Imperium plugin: the previous version stays in `.bak`, an unreadable file is read from `.bak` (with a copy in `quarentena/`), saving through a symbolic link or with `..` is refused, and a file written by a newer version is not downgraded. Even if power fails midway, the complete new file is used.
- Machine protection: the protection request says who owns the machine, cart or projectile, so your machine works on your land (with no known owner, it stays blocked). Owner marks of machines idle for more than 7 days are cleaned up automatically, and one plugin cannot replace an owner marked by another.
- Number-by-permission (e.g. `imperium.fabricacao.<1-100>`) is read in a single way: the highest counts for limits and the lowest for cooldowns, respecting LuckPerms inheritance and negation. Out-of-range values are logged, once per player.
- For plugin developers: each plugin can have its own module host (`Hospedeiro.de(this)`); number-by-permission accepts wide ranges (up to 100,000); the protection answer says whether a refusal is a rule or a provider fault; and the link between players lists every tie separately.

### Fixes
- You could earn mining XP by breaking blocks you placed yourself, because the record was lost when the server restarted — this no longer happens.
- Placed blocks "turned natural" when the record filled up or after a restart above the limit — now the area stays marked and still counts as placed.
- Storing placed ore and waiting for the mark to expire gave the XP back — the mark of an area with ore (or with a block from the `livro.valiosos` list) never expires.
- Suddenly moving the server date forward erased marks, and cleaning up expired marks froze the server for tens of milliseconds — both problems are gone.
- Disguised addresses slipped past the filter: letters from other alphabets (`meuservidor.сom`), full-width letters, fake dots (`discord。gg`), invisible spaces, underscores or hyphens at the ends, domains stuck to a hyphen or number (`discord.gg-entrem`), `1http://` and links without a dot (`http://localhost/x`) — now all of them become [link].
- An address hidden among many color codes or stuck to punctuation (an IP ending in a dot) got through the filter — now it becomes [link]. Clan, party and hologram names no longer keep a domain or IP either.
- The screen could show less than what was charged, because it cut off the cents — now the value shown is always the value charged ("R$ 1.234,00", or "R$ 10,50" if there are cents).
- The record file could be refused at boot with a long world name or mod block name — now it is accepted, and a damaged file is not read without a limit.
- A translation with a wrong placeholder showed a broken message — now that line stays in English; if the whole translation fails, everything falls back to English without stopping the server.
- Stackable items received a hidden mark — they no longer do (they keep stacking), and the same request repeated with different values is refused with an alert.

### Why it changed
- Bringing the chat filter and the translation into the Core leaves server owners with fewer plugins to install and update.
- Protection, economy and filter in a single place make every Imperium plugin follow the same rules, with no gaps between them.
- The changes to the placed-blocks record and the filter close XP tricks and advertising of other servers, without hurting performance.

### When updating
- Remove `ImperiumFiltro-*.jar` and `ImperiumIdioma-*.jar` from the `mods/` folder: while they are installed, the matching module stays off (so there are never two filters).
- For plugin developers: `Protecao.Resposta` has 5 fields since 1.5.5 — a 3-field *record pattern* no longer compiles; the old constructor and accessors still work.
