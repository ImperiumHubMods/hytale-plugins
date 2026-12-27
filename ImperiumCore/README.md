![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumCore-1.5.8)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumcore)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumCore — base dos plugins ImperiumHub, com painel do ADM e auditoria central

> Versão 1.5.8 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz

O ImperiumCore é a base comum de todos os plugins ImperiumHub — **instale-o antes ou junto de qualquer outro plugin Imperium**.
Sozinho ele não muda o jogo dos jogadores, mas traz ferramentas úteis para o administrador:

- **Configurações pela tela** (`/imperiumconfig`): todas as opções de todos os plugins Imperium, com valor atual, padrão e
  explicação — muda, revisa e confirma sem abrir pasta nenhuma.
- **Permissões pela tela** (`/permissoes`): o catálogo de todas as permissões de todos os plugins, com busca, explicação de
  cada uma e "dar/tirar" a grupo ou jogador pelo LuckPerms.
- **Auditoria central** (`/auditoria`): quem fez o quê, onde e quando, em todos os plugins, num diário à prova de edição.
- **Nada entregue em dobro**: entregas de itens e dinheiro dos plugins viram "operação única" (clique duplo, dois admins ao
  mesmo tempo ou reinício no meio não duplicam nada).
- **Comandos pós-boot**: comandos de console que rodam sozinhos uma vez, logo depois que o servidor sobe.
- **Idiomas da comunidade**: qualquer plugin Imperium pode ser traduzido para outro idioma sem mexer no jar.

Para os outros plugins ele oferece as peças que todos usam: textos em vários idiomas, config em JSON, banco MariaDB/MySQL
**opcional**, cópia dos dados no banco, cores no chat, agendador e acesso opcional ao LuckPerms e ao VaultUnlocked.

## Recursos

- Painel do ADM: Configurações e Permissões de todos os plugins, pela tela e pelo console.
- Gravação segura das configurações: só a opção mudada muda, cópia `.bak`, recarga automática e volta sozinha se der erro.
- Segredos nunca aparecem na tela (senha, token, conexão do banco, webhook, chaves, endereços).
- Opções perigosas (que rodam comando de console ou dão acesso) exigem uma permissão à parte, só do dono.
- Catálogo de permissões registrado no Hytale e no LuckPerms (aparecem no `/lp tree` e no `/lp editor`), sem dar a ninguém.
- Auditoria central com diário local encadeado por hash, pesquisa, exportação, saúde dos plugins e conferência.
- Registro automático de entrada/saída, troca de mundo, morte, reaparecimento e todo comando (argumentos sensíveis escondidos).
- Log técnico por plugin (`logs/<plugin>/`), sem segredos.
- Banco de dados **opcional** (MariaDB/MySQL), com reconexão automática; driver MariaDB Connector/J 3.5.2 (LGPL-2.1) já embutido.
- Idiomas pt-BR e en-US completos; traduções da comunidade em `idiomas/<codigo>.lang`.
- Cores `&a`, `&l`, `&#RRGGBB` no chat.

## Telas

| Tela | Como abrir | Quem vê |
|---|---|---|
| Configurações | Menu do Reino › Equipe › Configurações, ou `/imperiumconfig` | `imperiumcore.config` |
| Permissões | Menu do Reino › Equipe › Permissões, ou `/permissoes` | `imperiumcore.permissoes` |
| Auditoria | Menu do Reino › Equipe › Auditoria, ou `/auditoria` | `imperiumcore.auditoria` |

O Menu do Reino é do ImperiumEssentials (opcional). Sem ele, as telas abrem pelo comando.

### Configurações
Plugin → arquivo → opções (valor atual, padrão, descrição, tipo) → editar → **revisar** → confirmar. Sim/não vira botão
Ligar/Desligar; escolhas viram botões; número, texto e lista (separada por vírgula) por campo de texto.
- Valor fora da faixa é recusado, mostrando o valor que o plugin aceitaria.
- Marca **[R]**: a opção só vale depois de reiniciar o servidor (aviso na tela e na revisão).
- Marca **[C]**: a opção roda comando de console ou dá acesso — só muda quem tem `imperiumcore.config.comandos`.
- Listas de objetos (ranks, kits, lojas…) aparecem só para leitura: edite pela tela do próprio plugin.
- Cada mudança e cada recusa vai para a auditoria (quem, plugin, opção, antes e depois).

### Permissões
Todas as permissões de todos os plugins, por plugin e com busca; cada uma com quem deve ter, o que libera e o comando do
LuckPerms. "Dar/tirar ao grupo/jogador" roda o `lp` **como você** (o LuckPerms confere se você pode).

### Auditoria
- **Pesquisar** por jogador, plugin, tipo, mundo, período e raio, com detalhe e exportação (.jsonl + .csv).
- **Saúde**: eventos, fila, falhas, banco, pendências e os últimos avisos/erros de cada plugin.
- **Operações**: entregas que ficaram pendentes numa queda — concluir ou desfazer, com confirmação e motivo.
- **Conferir**: corrente de hashes por dia (qualquer edição no diário aparece) e diário × banco.

## Comandos

### Jogadores
Nenhum.

### Administração

| Comando | O que faz | Permissão |
|---|---|---|
| `/imperiumcore status` | Versão, economia e grupos detectados e a lista pós-boot | `imperiumcore.admin` |
| `/imperiumcore recarregar` | Relê o `config.json` | `imperiumcore.admin` |
| `/imperiumcore posboot` | Roda agora a lista de comandos pós-boot | `imperiumcore.admin` |
| `/imperiumcore grupos <uuid>` | Diagnóstico dos grupos de um jogador (LuckPerms ou Hytale) | `imperiumcore.admin` |
| `/imperiumcore idioma lista` | Plugins e idiomas disponíveis | `imperiumcore.admin` |
| `/imperiumcore idioma exportar <plugin>` | Gera o modelo para traduzir aquele plugin | `imperiumcore.admin` |
| `/imperiumcore idioma conferir <plugin> <codigo>` | Confere uma tradução (faltando, sobrando, marcadores errados) | `imperiumcore.admin` |
| `/imperiumcore interacoes` | Quem é dono de cada interação `CI_*` e `Imperium*` (avisa se outro mod tomou um nome nosso) | `imperiumcore.admin` |
| `/imperium placeholders` · `list` · `parse <me\|nick> <texto>` · `reload` · `version` | Placeholders nossos (sem argumento abre a tela). `/papi` faz o mesmo quando o PlaceholderAPI não está instalado | `imperiumcore.placeholders.admin` |
| `/imperium desempenho [status\|zerar]` | TPS e tempo de tick por mundo e custo das tarefas dos plugins | `imperiumcore.desempenho` |
| `/imperium pacotes [status\|entradas\|medir <s>\|parar\|zerar]` | Mede pacotes e entradas (só mede) | `imperiumcore.pacotes` |
| `/imperium modulos status\|ligar\|desligar <módulo>` | Módulos do Core (Filtro, Idioma, Interações, Pacotes) | `imperiumcore.admin` |
| `/imperium migrador status\|previa\|aplicar <migrador>` | Migração de dados de plugins antigos: prévia antes, aplicar depois | `imperiumcore.migrador` |
| `/imperium licenca status\|recarregar` | Estado da licença offline dos recursos premium | `imperiumcore.licenca.admin` |
| `/imperium preferencias` | Suas preferências | todos os jogadores |
| `/imperiumconfig` | Abre a tela de Configurações | `imperiumcore.config` |
| `/imperiumconfig lista` · `ver <Plugin[/arquivo.json]>` | Lista plugins / mostra as opções | `imperiumcore.config` |
| `/imperiumconfig definir <Plugin> <opção> <valor>` | Muda uma opção | `imperiumcore.config.editar` (ou `.editar.<plugin>`) |
| `/imperiumconfig simular <plugin> <opção> <perm1+perm2\|-> <valor>` | (console) Testa as travas como alguém com essas permissões, sem gravar | console |
| `/permissoes` · `buscar <texto>` | Abre a tela / busca permissões | `imperiumcore.permissoes` |
| `/permissoes dar\|tirar <grupo\|jogador> <nome> <permissão>` | Dá/tira pelo LuckPerms, com Tab das permissões | `imperiumcore.permissoes` + a do LuckPerms |
| `/permissoes luckperms` | Diagnóstico: como o LuckPerms e o Tab do Hytale enxergam o catálogo | `imperiumcore.permissoes` |
| `/permissoes exportar` | Grava o catálogo em `catalogo/` (pt-BR, en-US e JSON) | `imperiumcore.admin` |
| `/auditoria` | Abre a tela de Auditoria | `imperiumcore.auditoria` |
| `/auditoria saude` · `buscar <filtro>` · `exportar <filtro>` · `detalhe <nº>` · `conferir [dia\|tudo]` | Saúde, pesquisa, exportação, detalhe e conferência | `imperiumcore.auditoria` |
| `/auditoria operacoes` · `concluir <id> <motivo>` · `desfazer <id> <motivo>` · `liberar <motivo>` | Operações pendentes | `imperiumcore.auditoria.operacoes` |

Filtros da busca: `jogador:`, `plugin:`, `tipo:`, `mundo:`, `texto:`, `x:`, `z:`, `raio:`, `periodo:`, `limite:`.
O console pode usar todos os comandos.

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumcore.admin` | Administradores | Todos os subcomandos de `/imperiumcore` e `/permissoes exportar` |
| `imperiumcore.config` | Equipe | Ver a tela de Configurações |
| `imperiumcore.config.editar` | Administradores | Mudar opções de TODOS os plugins |
| `imperiumcore.config.editar.<plugin>` | Administradores | Mudar opções só daquele plugin (ex.: `imperiumcore.config.editar.imperiumvip`), junto com `imperiumcore.config` |
| `imperiumcore.config.comandos` | Dono do servidor | Mudar opções que rodam comando de console ou dão acesso (prêmios, grupos, permissões, listas de permitidos). É à parte: `config.editar` não basta |
| `imperiumcore.permissoes` | Equipe | Tela e comando de Permissões (dar/tirar exige também a permissão do LuckPerms) |
| `imperiumcore.auditoria` | Administradores | Tela e comando `/auditoria` e detalhes da saúde nas telas dos outros plugins |
| `imperiumcore.auditoria.operacoes` | Administradores | Concluir, desfazer e liberar operações pendentes |
| `imperiumcore.placeholders.admin` | Administradores | `/imperium placeholders` (e `/papi` sem o PlaceholderAPI) |
| `imperiumcore.desempenho` | Administradores | `/imperium desempenho` e a tela Desempenho |
| `imperiumcore.pacotes` | Administradores | `/imperium pacotes` e a tela Pacotes/Entrada |
| `imperiumcore.migrador` | Administradores | `/imperium migrador` |
| `imperiumcore.licenca.admin` | Dono do servidor | `/imperium licenca` |
| `imperiumcore.spawn.construir` | Equipe de construção | Construir dentro da área protegida do spawn |

## Configuração

Pasta: `mods/ImperiumHub_ImperiumCore/` (criada no primeiro boot). Quase tudo também muda pela tela de Configurações.

**`config.json`**

| Chave | Padrão | O que faz |
|---|---|---|
| `posBoot.ativo` | `true` | Liga/desliga a lista de comandos pós-boot |
| `posBoot.atrasoSegundos` | `10` | Espera depois que o servidor sobe (0 a 600) |
| `posBoot.limiteSegundosPorComando` | `30` | Tempo máximo de cada comando (1 a 300) |
| `posBoot.comandos[].comando` | `economyprovider reload` | Comando de console, sem a barra |
| `posBoot.comandos[].somenteSePlugin` | `GilloDaby:BetterShopAuction` | `Grupo:Nome` do plugin que precisa estar carregado (vazio = sempre) |
| `posBoot.comandos[].nota` | (texto) | Anotação livre |
| `luckPermsObrigatorio` | `false` | `true` = decisões de segurança dos plugins recusam quando o LuckPerms não está presente |
| `moeda.simbolo` | vazio | Símbolo do dinheiro em todos os plugins Imperium. Vazio = automático: o `economia.simbolo` do ImperiumEssentials, senão o do provedor do VaultUnlocked, senão `$` |
| `moeda.separadorMilhar` · `moeda.separadorDecimal` | vazio | Vazio = automático (`.` e `,` com `R$`; `,` e `.` com os outros) |
| `teleporte.cobrar` | `false` | Liga a cobrança por teleporte. Desligada, nenhum teleporte custa nada |
| `teleporte.custos` | 0 em tudo | Custo inteiro por tipo (`spawn`, `home`, `tpa`, `warp`, `rtp`, `back`); 0 ou negativo = grátis |

O padrão do pós-boot resolve um problema conhecido: lojas que procuram a economia antes de ela ser registrada.

**`auditoria.json`** (principais)

| Chave | Padrão | O que faz |
|---|---|---|
| `servidor` | `principal` | Nome deste servidor nos registros |
| `fuso` | `America/Sao_Paulo` | Fuso dos horários |
| `retencaoDias` | `365` | Dias que o diário é guardado |
| `compactarAposDias` | `7` | Dias até compactar os arquivos antigos |
| `sessao.entradaSaida` · `trocaDeMundo` · `morte` · `reaparecer` | `true` | O que é registrado sozinho |
| `comandos.registrar` | `true` | Registra os comandos usados |
| `comandos.sempreOcultos` | `login`, `senha`, `password`… | Comandos cujos argumentos nunca são gravados |
| `comandos.ignorar` | `[]` | Comandos que não são registrados |
| `logs.retencaoDias` · `logs.tamanhoMaxMb` | `30` · `10` | Log técnico |
| `banco.ligado` | `true` | Cópia da auditoria no banco, quando houver banco |
| `banco.conexao` | vazio | Conexão própria (vazia = usa a do `espelho.json`) |
| `operacaoExigeBanco` | `false` | `true` = entregas só acontecem com o banco no ar |

O `auditoria.json` e a trava `luckPermsObrigatorio` ficam fora da tela de Configurações de propósito.

**Bloco de conexão** (usado pelos plugins que têm banco, no `banco` do config de cada um, e no `espelho.json`):

| Chave | Padrão | O que faz |
|---|---|---|
| `ligado` | `false` em instalação nova | `true` = usa o banco; `false` = nada conecta |
| `host` · `porta` · `base` | `""` · `3306` · `""` | Servidor MariaDB/MySQL |
| `usuario` · `senha` | `""` | Login (fica só no config do servidor; nunca aparece na tela) |
| `parametros` | `""` | Parâmetros extras da URL JDBC (ex.: `sslMode=disable`) |
| `tamanhoPool` | `3` | Conexões simultâneas no máximo |
| `segundosConectar` · `segundosConsulta` | `5` · `15` | Tempo para desistir de conectar / de uma consulta parada |

## Painel de configurações (ImperiumCore 1.4+)

O próprio Core traz a tela de Configurações usada por todos os plugins Imperium. Plugins que registram a classe de config
(modo **completo**) têm cada mudança conferida pela própria regra do plugin; os demais aparecem no modo **básico** (tipo
mantido, sem trocar sinal nem zerar tempos e limites). A gravação é atômica, guarda `.bak`, recarrega o plugin e volta o
arquivo anterior se a recarga der erro.

**Para quem faz plugin:** `Catalogo.plugin("MeuPlugin").config("config.json", caminho, MinhaConfig.class, this::recarregar)`;
anotação opcional `@Opcao(min, max, reiniciar, privilegiado, sensivel, oculto, escolhas)` nos campos; descrições nas chaves
`cfg.<caminho>` e `perm.<nó>` do arquivo de idioma do plugin, ou um `imperium-catalogo.json` dentro do jar.

## Banco de dados (opcional)

O Core funciona nos dois modos, e todos os plugins Imperium também.

**Sem banco (padrão de fábrica):** tudo fica nos arquivos locais. Auditoria (diário local), operação única, pesquisa, telas,
rankings e dados dos plugins funcionam normalmente. Nada a configurar.

**Com banco (MariaDB/MySQL):** além dos arquivos, o Core mantém uma cópia — da auditoria (tabelas `auditoria` e
`auditoria_operacao`) e, pelo espelho, dos dados de cada plugin (tabela `<plugin>_espelho`), útil para sites e painéis.
O arquivo continua sendo a fonte da verdade: o jogo nunca depende do banco.
- Ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `{"ligado": true, "segundos": 10, "banco": {…}}` (bloco de
  conexão acima). `"ligado": false` desliga o espelho de todos os plugins.
- Em cada plugin, `banco.ligado` escolhe o modo daquele plugin. `false` = aquele plugin nunca conecta. Desde a 1.4.4 esse interruptor aparece na tela de Configurações (host, usuário e senha continuam só no arquivo).
- Só vai o que mudou; banco fora = o jogo segue, a pendência fica guardada e é reenviada sozinha quando ele volta (um aviso
  no log ao cair e outro ao voltar). Reconexão com espera crescente (5 s, 10 s, 20 s… até 60 s).
- As tabelas são criadas pelo administrador com o script SQL que vem no pacote de download de cada plugin.

## Compatibilidade e recomendações

- **Exigências:** nenhuma. Hytale 0.8.x, Java 25.
- **Integra com (opcional):** LuckPerms (grupos e catálogo de permissões; sem ele usa os grupos do Hytale) · VaultUnlocked
  (saldo para os outros plugins) · ImperiumEssentials (Menu do Reino com as telas da Equipe).
- **Recomendados:** LuckPerms, para usar a tela de Permissões com "dar/tirar".
- É dependência de quase todos os plugins Imperium; cada um diz no próprio manual a versão mínima do Core.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| PlaceholderAPI | Convive (automático) | O Core tem placeholders próprios e publica os dele no PlaceholderAPI. Com o PlaceholderAPI instalado, o `/papi` fica com ele e os do Core ficam em `/imperium placeholders`. | Nada: pode manter os dois. |
| CheeInteracts | Substitui | O módulo Interações do Core registra as mesmas três interações (`CI_PlaceBlockBypass`, `CI_PlaceFluidBypass`, `CI_ExactStatsCondition`) com os mesmos nomes. Com os dois, um sobrescreve o outro; o Core registra de novo para ficar com elas e avisa no log. | Remova o CheeInteracts; os blocos que usam essas interações continuam funcionando pelo Core. Antes, confira se algum pacote exige o CheeInteracts como dependência no manifesto. |
| ImperiumFiltro (antigo) | Substitui | Virou módulo do Core; o jar separado não recebe mais atualizações. | Substitui — remova o jar antigo (a configuração continua valendo). |
| ImperiumIdioma (antigo) | Substitui | Virou módulo do Core; o jar separado não recebe mais atualizações. | Substitui — remova o jar antigo (a configuração continua valendo). |

## Instalação

1. Pare o servidor.
2. Copie `ImperiumCore-1.5.8.jar` para a pasta `mods/`. Se você tinha o `ImperiumFiltro` ou o `ImperiumIdioma` instalados à parte, tire os jars deles: agora eles vêm dentro do Core (a pasta, a config e as permissões continuam as mesmas). Se esquecer, nada quebra: o módulo espera desligado até você tirar o jar antigo.
3. (Opcional) Instale LuckPerms e VaultUnlocked.
4. Instale os plugins Imperium que quiser.
5. Suba o servidor; a pasta `mods/ImperiumHub_ImperiumCore/` é criada.
6. Dê `imperiumcore.config`, `imperiumcore.permissoes` e `imperiumcore.auditoria` à sua equipe e use `/imperiumconfig`.

## Como traduzir

1. `/imperiumcore idioma exportar <plugin>` gera `idiomas/_modelo.lang` na pasta do plugin.
2. Copie para `idiomas/<codigo>.lang` (ex.: `es-ES.lang`) e traduza o texto depois do `=`, mantendo os `{{marcadores}}`.
3. `/imperiumcore idioma conferir <plugin> <codigo>` mostra o que falta, o que sobra e marcadores errados.
4. Reinicie. Chave que faltar cai no idioma padrão.

Vale para o Core e para todos os plugins Imperium.

## Auditoria e logs

- Diário local só de acréscimo, numerado e encadeado por hash, gravado em lotes com fsync; **modo seguro** se o registro falhar.
- Cópia no banco opcional (só INSERT), com reenvio automático e conferência pelo hash.
- Operações pendentes depois de uma queda aparecem na aba Operações; concluir/desfazer exige motivo, registrado na auditoria.
- Log técnico estruturado por plugin em `logs/<plugin>/`, sem segredos, com id de correlação.
- Mudanças e recusas na tela de Configurações também vão para a auditoria.
- Outros mods podem registrar eventos na mesma auditoria pela API do Core.

## Perguntas frequentes

**Preciso de banco de dados?** Não. Sem banco tudo funciona pelos arquivos locais, inclusive a auditoria.

**Preciso instalar o driver do MariaDB?** Não. O MariaDB Connector/J 3.5.2 já vem dentro do jar.

**O Core conecta em algum banco sozinho?** Não. Só conecta se você criar o `espelho.json` ou preencher e ligar o `banco` de um plugin.

**Mudei uma opção pela tela e nada aconteceu.** Veja se ela tem a marca **[R]**: só vale depois de reiniciar.

**Um admin não consegue mudar o comando de um prêmio.** Opções com a marca **[C]** exigem `imperiumcore.config.comandos`, que
fica à parte de propósito: ninguém com `config.editar` consegue se dar acesso escondendo um comando num prêmio.

**O Tab do `/lp ... permission set` não sugere as permissões.** É limite do LuckPerms no Hytale. Use
`/permissoes dar <grupo|jogador> <nome>` e aperte Tab; as permissões também aparecem no `/lp tree` e no `/lp editor`.

**Editei a lista pós-boot e nada aconteceu.** A lista roda sozinha no próximo boot. Para rodar agora: `/imperiumcore posboot`.

**Funciona sem VaultUnlocked e LuckPerms?** Sim. Sem eles a economia aparece como ausente e os grupos usados são os do Hytale.

## Histórico de versões
- **1.5.8** — filtro de chat: letras de outros alfabetos que imitam as nossas, pontos falsos e espaços invisíveis não escondem endereço; todos os domínios oficiais reconhecidos; menos falso positivo em "palavra.Palavra"; a marca de área com minério nunca vence e a data adiantada não apaga marcas.
- **1.5.7** — filtro de chat: endereço disfarçado (sublinhado colado, letras de largura cheia, ponto falso como 。, domínios .de/.us e outros) vira [link]; o registro de blocos postos deixa de marcar áreas para sempre (a marca vence depois de 30 dias sem atividade, configurável) e não cresce além do limite escolhido.
- **1.5.6** — filtro de chat: endereço escondido atrás de códigos de cor ou colado em pontuação não passa mais; número por permissão aceita faixas largas (ex.: limite de chunks até 100 000) sem inundar o plugin de permissões.
- **1.5.5** — blocos postos guardados não viram naturais depois de reiniciar com o registro cheio; quem enche o registro de propósito empurra para fora só o próprio enchimento; filtro de chat no Core (sem cor, link nem invisível, antispam único para todos os canais); proteção diz se a recusa é regra ou defeito; vínculo lista os laços separados.
- **1.5.4** — blocos postos não viram naturais quando o registro enche (a área que sai deixa marca; minério sai por último; registro compacto de até 5 milhões de blocos, limpo em segundo plano sem engasgar o mundo); marcas de dono de máquina vencem e são limpas, com aviso perto do limite; nomes longos não estragam o arquivo; cada plugin pode hospedar os próprios módulos.
- **1.5.3** — blocos postos continuam reconhecidos depois de reiniciar (registro gravado em disco, com limite de memória que descarta só as áreas menos usadas); a proteção sabe de quem é a máquina que mexe num bloco sem jogador (sem dono conhecido, continua bloqueado).
- **1.5.2** — o valor mostrado é sempre o valor cobrado: inteiro aparece com ",00" e, se uma cobrança tiver centavo, o centavo aparece (antes a tela cortava o centavo).
- **1.5.1** — dinheiro sempre inteiro com ",00"; aviso de permissão numérica fora da faixa; cobrança de teleporte no config (desligada); antispam no módulo Filtro; licença "só junto do mod".
- **1.5.0** — Filtro e Idioma viram módulos do Core (um jar a menos cada, com interruptor por módulo); proteção num lugar só (bloco, fluido, fogo); placeholders nossos com `/papi` de reserva; `/imperium desempenho`, `/imperium pacotes`, licença offline e preferências do jogador; gravação mais segura (`.bak`, quarentena); interações `CI_*` no lugar do CheeInteracts; tradução pt-PT recebe o pt-BR.

- **1.4.4** — moeda única (`moeda.*`, `Moeda.formatar`) para todos os plugins, sem "R$" fixo; interruptor `banco.ligado` de cada plugin na tela de Configurações; `/imperiumcore status`, `recarregar` e `grupos` nos dois idiomas.

- **1.4.3** — banco opcional centralizado: `banco.ligado` (true/false) em cada plugin; desligado nunca conecta. Aviso de licença (`LICENSE.txt`) dentro do jar.
- **1.4.2** — `imperiumconfig simular` aceita várias permissões separadas por `+`.
- **1.4.1** — opções que rodam comando ou dão acesso exigem `imperiumcore.config.comandos`; marcas [C] e [R]; recusas auditadas; `imperiumconfig simular`.
- **1.4.0** — painel do ADM: Configurações (`/imperiumconfig`) e Permissões (`/permissoes`) de todos os plugins; catálogo entregue ao LuckPerms.
- **1.3.0–1.3.4** — auditoria central (`/auditoria`), operação única, idiomas da comunidade, log técnico; gravação de config durável.
- **1.2.0–1.2.2** — espelho opcional dos dados no banco; grupos estritos para decisões de segurança.
- **1.1.x** — comandos pós-boot.
- **1.0.0** — primeira versão.

## Licença

Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.md) | Armazém virtual do clã no terreno. |
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.md) | Masmorra sem fim e caçada às criaturas de elite. |
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.md) | Banco do jogador, com extrato e rendimento diário. |
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.md) | Guerra de clãs. |
| <img src="../ImperiumCompeticao/icone.png" alt="" width="32"> | [ImperiumCompeticao](../ImperiumCompeticao/README.md) | Coliseu PvP 1x1, temporadas e gincanas. |
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.md) | Chat e avisos entre o servidor e o Discord. |
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.md) | Migrado: agora vem dentro do ImperiumPortal. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.md) | Comandos essenciais: economia, casas, warps, kits, punições. |
| <img src="../ImperiumFiltro/icone.png" alt="" width="32"> | [ImperiumFiltro](../ImperiumFiltro/README.md) | Migrado: agora vem dentro do ImperiumCore. |
| <img src="../ImperiumForja/icone.png" alt="" width="32"> | [ImperiumForja](../ImperiumForja/README.md) | Ferramentas e armas que sobem de nível com o uso. |
| <img src="../ImperiumFrascos/icone.png" alt="" width="32"> | [ImperiumFrascos](../ImperiumFrascos/README.md) | Guarda e transfere XP entre habilidades (MMOSkillTree). |
| <img src="../ImperiumGeradores/icone.png" alt="" width="32"> | [ImperiumGeradores](../ImperiumGeradores/README.md) | Geradores de drops de criaturas, sem lag. |
| <img src="../ImperiumGuarda/icone.png" alt="" width="32"> | [ImperiumGuarda](../ImperiumGuarda/README.md) | Punições em escada, áreas sem voo e marca de combate. |
| <img src="../ImperiumHistoria/icone.png" alt="" width="32"> | [ImperiumHistoria](../ImperiumHistoria/README.md) | História com NPCs, guilda e ofícios. |
| <img src="../ImperiumIdioma/icone.png" alt="" width="32"> | [ImperiumIdioma](../ImperiumIdioma/README.md) | Migrado: agora vem dentro do ImperiumCore. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.md) | Chefe cooperativo em hora marcada. |
| <img src="../ImperiumLive/icone.png" alt="" width="32"> | [ImperiumLive](../ImperiumLive/README.md) | Migrado: agora vem dentro do ImperiumDiscord. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.md) | Baú que vende sozinho pelo preço da loja. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.md) | Recompensa diária, missões e passe de temporada. |
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.md) | Teleporte aleatório seguro por nível. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.md) | Ranks e prestígios com requisitos configuráveis. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.md) | Registro de blocos e baús, com desfazer. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.md) | Hologramas com dados ao vivo e guia do servidor. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.md) | Itens VIP especiais presos ao dono. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.md) | Blocos da sorte. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.md) | Ranking de tempo jogado, com prêmios. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.md) | Opções extras para terrenos (SimpleClaims). |
| <img src="../ImperiumTesouros/icone.png" alt="" width="32"> | [ImperiumTesouros](../ImperiumTesouros/README.md) | Tesouros extras nos baús do mundo. |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.md) | Túmulo com os itens ao morrer. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.md) | Migrado: agora vem dentro do ImperiumRegistro. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.md) | VIP com prazo (LuckPerms). |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.md) | Recompensas por voto em listas de servidores. |
