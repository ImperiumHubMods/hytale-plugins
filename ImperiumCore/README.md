<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumCore — biblioteca base dos plugins ImperiumHub

> Versão 1.2.2 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Autor: ImperiumHub

## O que faz

O ImperiumCore é a base comum de todos os plugins ImperiumHub. Sozinho ele não muda nada no jogo dos jogadores: ele oferece, para os outros plugins, as peças que todos usam — textos em vários idiomas, arquivo de configuração em JSON, conexão com banco MariaDB/MySQL, **espelho dos dados no banco**, cores no chat e tarefas agendadas.

Também detecta, sem exigir, a economia (VaultUnlocked) e os grupos (LuckPerms). Se esses mods não estiverem instalados, os plugins Imperium continuam funcionando com os recursos nativos do Hytale.

Para o administrador, o Core traz uma função útil por conta própria: uma lista de **comandos de console que rodam uma vez, sozinhos, logo depois que o servidor termina de subir** (pós-boot). O padrão já resolve um problema conhecido: lojas que procuram a economia antes de ela ser registrada.

## Recursos

- **1.2.2:** `Integracoes.gruposEstrito(uuid)` — grupos para decisões de segurança: com o LuckPerms instalado, só ele vale; inclui os grupos herdados; falha, jogador não carregado ou LuckPerms instalado mas desligado devolve null (só usa os grupos do Hytale quando o LuckPerms não existe). Se o LuckPerms já foi visto e some, também devolve null; `luckPermsObrigatorio` no config.json (padrão false; no ImperiumTale, true) faz devolver null sempre que o LuckPerms não estiver presente. Diagnóstico: `/imperiumcore grupos <uuid>`.
- Banco MariaDB/MySQL com pool simples de conexões, consultas fora da thread do mundo, reconexão automática com espera crescente (5 s, 10 s, 20 s… até 60 s) e um único aviso no log ao cair e ao voltar.
- Driver MariaDB Connector/J 3.5.2 (LGPL-2.1) já embutido no jar — nada a instalar à parte.
- Configuração JSON com padrões: arquivo novo nasce com os valores padrão; chave nova entra sozinha (guarda cópia `.bak`); JSON quebrado não é sobrescrito.
- Idiomas: arquivos `.lang` (pt-BR e en-US) copiados para a pasta do plugin, editáveis.
- Cores no estilo `&a`, `&l`, `&#RRGGBB` convertidas para o formato do Hytale.
- Agendador de tarefas com proteção contra erros (cada erro vira uma linha no log).
- Integração opcional: saldo via VaultUnlocked; grupos via LuckPerms (ou grupos nativos do Hytale).
- Lista de comandos pós-boot configurável, com condição "só se o plugin X estiver carregado".
- **Espelho no banco** (1.2.0+): cópia opcional dos dados de cada plugin em MariaDB/MySQL, só do que mudou, sem nunca travar o jogo.

## Comandos

### Jogadores
Nenhum.

### Administração

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/imperiumcore status` | `/imperiumcore status` | Mostra versão, economia e grupos detectados e a lista de comandos pós-boot | `imperiumcore.admin` | Chat |
| `/imperiumcore recarregar` | `/imperiumcore recarregar` | Relê o `config.json` (a lista nova vale no próximo boot) | `imperiumcore.admin` | Chat |
| `/imperiumcore posboot` | `/imperiumcore posboot` | Roda agora a lista de comandos pós-boot | `imperiumcore.admin` | Chat |
| `/imperiumconfig` | `/imperiumconfig` · `lista` · `ver <Plugin[/arquivo.json]>` · `definir <Plugin> <opção> <valor>` | Configurações de todos os plugins (tela; no console: lista/ver/definir) | `imperiumcore.config` (ver) · `imperiumcore.config.editar` (mudar) | Tela |
| `/permissoes` | `/permissoes` · `buscar <texto>` · `exportar` · `luckperms` · `dar\|tirar <grupo\|jogador> <nome> <permissão>` | Catálogo de permissões de todos os plugins; `dar/tirar` com Tab das permissões, roda o LuckPerms como você | `imperiumcore.permissoes` · `exportar`: `imperiumcore.admin` | Tela |

O console pode usar todos os comandos.

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumcore.admin` | Administradores | Todos os subcomandos de `/imperiumcore` |
| `imperiumcore.config` | Equipe | Ver a tela de Configurações (Menu do Reino › Equipe › Configurações, ou `/imperiumconfig`) |
| `imperiumcore.config.editar` | Administradores | Mudar opções de TODOS os plugins pela tela ou por `/imperiumconfig definir` |
| `imperiumcore.config.editar.<plugin>` | Administradores | Mudar opções só daquele plugin (ex.: `imperiumcore.config.editar.imperiumvip`), junto com `imperiumcore.config` |
| `imperiumcore.permissoes` | Equipe | Tela/comando de Permissões (dar/tirar exige também a permissão do LuckPerms) |
| `imperiumcore.config.comandos` | Dono do servidor | (1.4.1) Mudar pela tela/comando as opções que RODAM COMANDO de console ou CONCEDEM ACESSO (modelos de prêmio, grupos, permissões, listas de permitidos). É à parte: `imperiumcore.config.editar` e `editar.<plugin>` não bastam |
| `imperiumcore.auditoria` | Administradores | Tela e comando `/auditoria` (pesquisar, saúde, conferir, exportar) e detalhes da saúde nas telas dos outros plugins |
| `imperiumcore.auditoria.operacoes` | Administradores | Aba Operações da `/auditoria`: concluir ou desfazer operações pendentes (com confirmação) |

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumCore/config.json` (criado no primeiro boot).

| Chave | Padrão | O que faz |
|---|---|---|
| `posBoot.ativo` | `true` | Liga/desliga a lista inteira de comandos pós-boot |
| `posBoot.atrasoSegundos` | `10` | Espera depois que o servidor sobe antes de rodar a lista (0 a 600) |
| `posBoot.limiteSegundosPorComando` | `30` | Tempo máximo de cada comando (1 a 300) |
| `posBoot.comandos[].comando` | `economyprovider reload` | Comando de console, sem a barra |
| `posBoot.comandos[].somenteSePlugin` | `GilloDaby:BetterShopAuction` | `Grupo:Nome` do plugin que precisa estar carregado (vazio = roda sempre) |
| `posBoot.comandos[].nota` | (texto explicativo) | Anotação livre, não é usada pelo código |

Cada execução vira uma linha `Pós-boot: …` no log, com a resposta do comando.

**Espelho no banco:** `mods/ImperiumHub_ImperiumCore/espelho.json` (opcional, criado à mão) — `{"ligado": true, "segundos": 10, "banco": {…}}` com o mesmo bloco de conexão da tabela abaixo. `segundos` = intervalo do envio (2 a 300, padrão 10); `"ligado": false` desliga o espelho de todos os plugins. Sem esse arquivo, o espelho usa o banco da ImperiumPonte (se existir); sem nenhum dos dois, tudo fica só no disco (uma linha no log).

**Conexão com banco (usada por outros plugins):** os plugins Imperium que usam banco têm, no próprio `config.json`, um bloco com as chaves abaixo (formato definido pelo Core). Ele nasce vazio: sem `host`, `base` e `usuario` o plugin não tenta conectar.

| Chave | Padrão | O que faz |
|---|---|---|
| `host` | `""` | Endereço do servidor MariaDB/MySQL |
| `porta` | `3306` | Porta |
| `base` | `""` | Nome do banco |
| `usuario` | `""` | Usuário |
| `senha` | `""` | Senha (fica só no config do servidor) |
| `parametros` | `""` | Parâmetros extras da URL JDBC (ex.: `sslMode=disable`) |
| `tamanhoPool` | `3` | Conexões simultâneas no máximo |
| `segundosConectar` | `5` | Tempo para desistir de abrir a conexão |
| `segundosConsulta` | `15` | Tempo para desistir de uma consulta parada |

Textos: `Server/Languages/<idioma>/imperiumcore.lang` dentro do jar (pt-BR e en-US). Recarregar: `/imperiumcore recarregar`.

## Painel do ADM: Configurações e Permissões (desde a 1.4.0)
**Configurações** (Menu do Reino › Equipe › Configurações, ou `/imperiumconfig`): todos os plugins → arquivo → opções (valor atual,
padrão, descrição, tipo) → editar → **revisar** → confirmar. Sim/não vira botão Ligar/Desligar; escolhas viram botões; número, texto e
lista (separada por vírgula) por campo de texto. Ninguém precisa abrir pasta.
- **Segredos nunca aparecem:** senha, token, conexão do banco, webhook, chaves, URLs, portas e travas de laboratório (`permitirTestes`)
  são escondidos pelo nome — nem na tela, nem no `/imperiumconfig ver`/`definir` (conferido de novo na gravação).
- **Nada quebra sem aviso:** o valor é convertido pelo tipo; no modo **completo** (plugin que registrou a classe de config) o arquivo novo
  é lido pela própria classe e passa pelo `normalizar()` dela — se o plugin fosse ajustar o valor (fora da faixa), a mudança é recusada
  mostrando para quanto. No modo **básico** (plugin que ainda não registrou): tipo mantido, sem trocar sinal, sem zerar tempos/limites.
- **Gravação segura:** só a chave mudada muda (o resto do arquivo fica igual), cópia `.bak` do anterior, troca atômica, sem seguir link
  simbólico; depois recarrega o plugin (pelo método dele ou pelo comando de recarregar) — se a recarga acusar erro, o arquivo anterior
  volta sozinho. Cada mudança (e cada recusa) vai para a auditoria com quem, plugin, opção, antes e depois.
- Estruturas (listas de objetos, mapas: ranks, kits, lojas…) aparecem só para leitura — editam-se pela tela do próprio plugin.
- O `auditoria.json` e a trava `luckPermsObrigatorio` ficam fora da tela de propósito.
- **(1.4.1) Comando e acesso à parte:** opção que RODA COMANDO de console ou CONCEDE ACESSO — nome com comando/command/cmd,
  permissão, grupo, admin, permitidos, op, dono, console, modelo…, valor que começa com `/` ou `http(s)://`, tem `lp `/`op `/`give `,
  `{nick}`/`{uuid}` ou `comando:` — só muda quem tem **`imperiumcore.config.comandos`** (além de poder editar o plugin). Quem tem só
  `imperiumcore.config.editar.<plugin>` não consegue pôr `lp user X permission set *` num prêmio. A conferência é feita na gravação
  (tela e console) e a recusa vai para a auditoria. Marca **[C]** na lista. Endereço de API, IPs e `laboratorio` nem aparecem.
- **(1.4.1) Só reiniciando:** opções lidas só na partida (intervalos de tarefas, fila do diário…) levam a marca **[R]**, aviso na tela,
  na revisão e na resposta do console.
- **(1.4.1) Recusas auditadas também antes da gravação** (sem permissão, opção protegida, valor inválido), com limite de 6 por minuto
  por pessoa — o excesso vira um resumo com a contagem.
- **(1.4.1) Prova pelo console:** `imperiumconfig simular <plugin> <opção> <perm1+perm2|-> <valor>` roda todas as travas como alguém com
  exatamente essas permissões, sem gravar nada.

**Permissões** (Menu do Reino › Equipe › Permissões, ou `/permissoes`): todas as permissões de todos os plugins, por plugin e com busca;
cada uma com quem deve ter, o que libera e o comando do LuckPerms. "Dar/tirar ao grupo/jogador" roda o `lp` **como você** (o LuckPerms
confere se você pode). `/permissoes exportar` grava `catalogo/PERMISSOES.pt-BR.md`, `PERMISSOES.en-US.md` e `permissoes.json`.

**LuckPerms:** o LuckPerms do Hytale (5.5.x) conhece as permissões pelos comandos e pelas registradas no Hytale
(`PermissionsModule.registerPermission`) no boot. O Core registra todas as do catálogo (sem dar a ninguém) e empurra as que chegam depois
do boot; elas aparecem no `/lp tree <prefixo>` e no editor web (`/lp editor`). O Tab do próprio `/lp … permission set` **não** sugere
nada no Hytale (o comando do LuckPerms não declara argumentos ao Hytale) — para isso use `/permissoes dar <grupo|jogador> <nome> <Tab>`.

**Para quem faz plugin (API):** `Catalogo.plugin("MeuPlugin").config("config.json", caminho, MinhaConfig.class, this::recarregar)`;
anotação opcional `@Opcao(min, max, reiniciar, privilegiado, sensivel, oculto, escolhas)` nos campos; `.reiniciar(...)` e `.privilegiadas(...)` no registro (ou `reiniciar[]`/`privilegiadas[]` no catálogo, por prefixo); descrições nas chaves `cfg.<caminho>` e
`perm.<nó>` do arquivo de idioma do plugin, ou um `imperium-catalogo.json` dentro do jar (`recarregar`, `permissoes[]`, `opcoes{}`).

## Auditoria central (desde a 1.3.0)

> 1.3.2: nada reaberto sem prova — só `desfazerComProva` (ou a equipe, com aviso na tela) libera refazer o mesmo pedido; linha ilegível no meio de `operacoes.jsonl` bloqueia as operações até `/auditoria liberar <motivo>`; linha recusada de vez pelo banco é isolada depois de 5 tentativas (fica no diário, aparece na Saúde) sem travar a cópia; nada se perde no desligamento.

> 1.3.1: cópia no banco sem `INSERT IGNORE` (duplicata = já gravado e conferido pelo hash; dado fora do formato = erro no log, nunca corte silencioso) e motivo obrigatório para concluir/desfazer operação pendente, registrado na auditoria.
- **/auditoria** (tela; Menu do Reino › Equipe quando o ImperiumEssentials existe): **Pesquisar** por jogador, plugin, tipo,
  período e raio, com detalhe e exportação (.jsonl + .csv); **Saúde** (eventos, fila, falhas, banco, pendências e os últimos
  avisos/erros de cada plugin); **Operações** (entregas que ficaram pendentes numa queda: concluir ou desfazer com confirmação);
  **Conferir** (corrente de hashes por dia e diário × banco). Permissões `imperiumcore.auditoria` e
  `imperiumcore.auditoria.operacoes`. Console: `/auditoria saude | buscar <filtro> | exportar <filtro> | detalhe <nº> |
  conferir [dia|tudo] | operacoes | concluir <id> | desfazer <id> <motivo>`.
- Diário local só de acréscimo, numerado e encadeado por hash (qualquer edição aparece na conferência), gravado em lotes de até
  200 ms com fsync; cópia opcional no banco (só INSERT) com reenvio automático; **modo seguro** quando o registro falha.
- **Operação única**: entregas de itens/dinheiro dos plugins nunca acontecem em dobro (clique duplo, dois admins, reinício no meio).
- Registra sozinho: entrada/saída, troca de mundo, morte, reaparecimento e todo comando (argumentos sensíveis escondidos).
- **Idiomas da comunidade** para todos os plugins que usam o Core: `idiomas/<codigo>.lang`, `/imperiumcore idioma exportar|conferir`.
- **Log técnico** estruturado por plugin (`logs/<plugin>/`), sem segredos, com id de correlação.
- API para outros mods: veja AUDITORIA-API.md.

### Como traduzir
`/imperiumcore idioma exportar <plugin>` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` (ex.: `es-ES.lang`) →
traduza depois do `=` mantendo `{{marcadores}}` → `/imperiumcore idioma conferir <plugin> <codigo>` → reinicie. Chave que faltar
cai no idioma padrão.

## Espelho no banco (desde a 1.2.0)
Peça `EspelhoBanco` para os outros plugins guardarem uma **cópia** dos seus dados num banco MariaDB/MySQL (sites, painéis, backup). O **arquivo de cada plugin continua sendo a fonte da verdade**: o jogo nunca depende do banco.
- Cada plugin tem a sua tabela `<prefixo>_espelho` (`tipo`, `chave`, `uuid`, `nick`, `dados` JSON, `hash`, `atualizado_em`), criada pelo `sql/espelho.sql` do próprio plugin.
- Numa thread própria por plugin, o texto do arquivo é separado em linhas e comparado por SHA-1: só vai o que mudou; o que sumiu do arquivo é apagado. Na 1ª vez de cada tipo na sessão, o banco é acertado com o arquivo (importação inicial e conserto depois de queda).
- Banco fora ou tabela faltando: o jogo segue, a pendência fica guardada (uma por chave, a mais nova vence) e é reenviada sozinha quando o banco volta; aviso uma vez no log. Reiniciou com pendência: o arquivo é relido no boot.
- Só `PreparedStatement`; nome de tabela validado (`[a-z][a-z0-9_]*`).
- A 1.2.1 acrescenta `arquivoEmDisco` (o espelho lê o arquivo depois da gravação, para plugins que gravam pelo `ConfigJson`).
- Usam o espelho hoje: ImperiumTerreno, ImperiumTumulo, ImperiumReliquias, ImperiumArmazem, ImperiumEspaco, ImperiumGeradores e ImperiumRankup (1.2.0+); ImperiumFrascos, ImperiumVip, ImperiumVotos, ImperiumDiscord, ImperiumGuarda, ImperiumForja, ImperiumSorte, ImperiumTesouros, ImperiumPortal e ImperiumLive (1.2.1+).

## Dependências

- **Obrigatórias:** nenhuma.
- **Opcionais:** `TheNewEconomy:VaultUnlocked` (leitura de saldo para os outros plugins) · `LuckPerms:LuckPerms` (grupos; sem ele usa os grupos nativos do Hytale).
- **Banco de dados:** o Core não grava dados próprios além do `config.json`. Oferece a conexão MariaDB/MySQL e o espelho no banco para os plugins que precisam.
- **Outros plugins Imperium:** é dependência de quase todos (ImperiumEssentials, ImperiumBanco, ImperiumClas, ImperiumAventura, ImperiumArmazem, ImperiumEspaco, ImperiumFiltro, ImperiumForja e outros). Opcional no ImperiumRankup. Os plugins com espelho pedem o Core **1.2.0+** ou **1.2.1+** (veja "Espelho no banco").

## Compatibilidade

Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), testado na 0.8.3. Compilado para Java 25 (`--release 25`).

## Instalação

1. Pare o servidor.
2. Copie `ImperiumCore-1.3.1.jar` para a pasta `mods/`.
3. (Opcional) Instale VaultUnlocked e LuckPerms.
4. Instale os plugins Imperium que dependem do Core.
5. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumCore/`.
6. Ajuste a lista pós-boot se quiser e use `/imperiumcore recarregar`.

## Perguntas frequentes

**Preciso instalar o driver do MariaDB?** Não. O MariaDB Connector/J 3.5.2 já vem dentro do jar.

**O Core conecta em algum banco sozinho?** Não. A conexão só existe quando algum plugin a configura (ou quando você cria o `espelho.json`), e ela nasce vazia.

**O espelho no banco é obrigatório?** Não. Sem `espelho.json` (e sem a ImperiumPonte) tudo fica só nos arquivos, como antes.

**Editei a lista pós-boot e nada aconteceu.** `/imperiumcore recarregar` relê o arquivo, mas a lista só roda sozinha no próximo boot. Para rodar agora, use `/imperiumcore posboot`.

**E se o banco cair?** Os plugins recebem falha imediata (sem travar o servidor) e o Core tenta reconectar com espera crescente até 60 s. O log mostra um aviso ao cair e uma linha ao voltar.

**Funciona sem VaultUnlocked e LuckPerms?** Sim. Sem eles a economia aparece como ausente e os grupos usados são os nativos do Hytale.

## Licença

A definir (Todos os direitos reservados até a definição).
