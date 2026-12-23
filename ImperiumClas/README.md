<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumClas — Guerra de Clãs declarada, com janelas, cerco ao estandarte e prestígio

> Versão 1.2.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz

O ImperiumClas transforma os clãs do **SimpleClaims** em facções que podem **declarar guerra** umas às outras. O líder declara (pagando um custo), o outro clã aceita ou a guerra começa sozinha depois de um prazo. Durante a guerra dá para propor **trégua**, **paz** ou **se render**.

A guerra só "acontece" nas **janelas de horário** configuradas (por padrão, todo dia das 20h às 22h e sábado/domingo das 15h às 17h). Dentro da janela, o **PvP fica liberado só entre os dois clãs em guerra**, inclusive dentro dos terrenos deles — sem liberar quebrar blocos. Fora da janela tudo volta a ser protegido.

Os clãs ganham pontos por abates (com regras anti-farm), primeiro sangue, sequências e pela **captura do estandarte** inimigo (ficar no raio sem defensores por um tempo). Quem vence recebe prêmios com teto e **prestígio**, que sobe o **nível do clã** (de Acampamento a Império). O clã também ganha uma **tag no chat** escolhida pelo líder.

> **Importante:** os clãs SÃO os grupos (parties) do SimpleClaims. O manifest declara o SimpleClaims como opcional só para o servidor não recusar ligar sem ele, mas **sem o SimpleClaims não existem clãs**: o plugin liga, avisa no log ("SimpleClaims ausente") e os comandos só respondem que não há clãs. Na prática, o SimpleClaims é obrigatório.

## Recursos

- Declarar, aceitar, cancelar, trégua, paz e rendição, com prazos e confirmação entre líderes.
- Regras de equilíbrio: membros mínimos, proporção de tamanho, diferença de nível, proteção a clãs novatos, intervalo entre os mesmos clãs e descanso após a guerra.
- Janelas de guerra por dia da semana e horário, no fuso que você escolher.
- PvP liberado só entre os clãs em guerra, também nos terrenos deles, sem quebra de blocos; zonas sem guerra (ex.: o spawn do seu servidor).
- Pontuação: abate, primeiro sangue, sequência, captura de estandarte; anti-farm por vítima e por tempo; membros novos só contam depois de um período.
- Estandarte fincado pelo líder no terreno do clã, com cerco, captura e recarga (é um ponto marcado: o plugin não põe nem tira bloco).
- Prêmios em dinheiro por membro vencedor, com teto por guerra e semanal; custo devolvido ao vencedor. Pagamento nunca em dobro.
- Prestígio e 10 níveis de clã; ranking dos clãs.
- Tag colorida do clã no chat e placeholders `%imperiumclas_…%`.
- Morte em guerra: segue o ImperiumTumulo ou "sem perda".
- Clã desfeito no SimpleClaims encerra a guerra sozinho.
- Todas as opções editáveis pelo painel do ADM dentro do jogo (com ImperiumCore 1.4+).

## Telas

Todas as telas seguem o molde padrão das telas Imperium: caminho no topo, **Voltar**, **Início**, abas, ação perigosa com **Confirmar/Cancelar** e, com o ImperiumEssentials, **Voltar ao menu**. A tela chama o mesmo serviço do comando: as permissões e regras são as mesmas — a tela nunca libera mais do que o comando. O comando sem argumento abre a tela; os subcomandos continuam como atalhos no chat.

- **Painel do clã** — `/guerra` ou **Menu do Reino › Correio e mensagens › Guerra de clãs**: Meu clã (dados, placar da guerra aberta e as ações do **líder** conforme o estado: Declarar · Aceitar/Retirar quando pendente · Propor trégua/Propor paz/Render-se quando ativa · Estandarte aqui), Clãs (todos, com **Ver** e **Declarar** escolhendo o clã na lista), Ranking, Histórico e Janelas/regras. Declarar (mostra o custo), Retirar, Trégua, Paz e Render-se pedem confirmação.
- **Painel da equipe** — `/guerraadm` ou **Menu do Reino › Equipe › Guerras (equipe)**: Situação (status, ler clãs e prestígio, recarregar), Guerras abertas com **Terminar** e **Paz forçada**, **Prêmios guardados** (Pagar) e **Prestígio** (escolher o clã e ajustar +10/+100/−100), tudo com confirmação.
- O Menu do Reino também mostra uma linha de informação com o clã do jogador.
- Ficam no chat: `/guerra tag <TAG>` (texto digitado), `/guerraadm pagar <nick>`, `prestigio <clã> <pontos>` e `testar …` (laboratório).
- Listas longas em páginas (« Anterior · Página x de y · Próxima »). Sugestões nos argumentos dos comandos (nicks online, clãs).

## Comandos

### Jogadores

| Comando | Sintaxe | O que faz | Permissão |
|---|---|---|---|
| `/guerra` | `/guerra` | Abre o painel do clã | livre |
| `/guerra info` | `/guerra info` | Seu clã e a guerra no chat | livre |
| `/guerra declarar` | `/guerra declarar <cla>` | (líder) Declara guerra — pela tag, nome do clã ou nick de um membro | livre (líder) |
| `/guerra aceitar` | `/guerra aceitar` | (líder) Aceita a guerra e ela começa na hora | livre (líder) |
| `/guerra cancelar` | `/guerra cancelar` | (líder) Retira a declaração antes de começar (o custo não volta) | livre (líder) |
| `/guerra tregua` | `/guerra tregua` | (líder) Propõe ou aceita trégua | livre (líder) |
| `/guerra paz` | `/guerra paz` | (líder) Propõe ou aceita a paz (sem vencedor e sem prêmio) | livre (líder) |
| `/guerra render` | `/guerra render` | (líder) Rende o clã: o outro vence | livre (líder) |
| `/guerra estandarte` | `/guerra estandarte` | (líder) Finca o estandarte onde você está (no seu terreno) | livre (líder) |
| `/guerra tag` | `/guerra tag <tag>` | (líder) Escolhe a tag do clã no chat (2 a 5 letras/números) | livre (líder) |
| `/guerra placar` | `/guerra placar` | Placar, melhores guerreiros e estandarte inimigo | livre |
| `/guerra historico` | `/guerra historico` | Últimas guerras do seu clã | livre |
| `/guerra ranking` | `/guerra ranking` | Top 10 clãs por prestígio | livre |
| `/guerra ver` | `/guerra ver <cla>` | Nível, prestígio e guerras de um clã | livre |
| `/guerra janelas` | `/guerra janelas` | Horários da guerra | livre |
| `/guerra regras` | `/guerra regras` | Como funciona | livre |

Quem é líder ou membro é decidido pelo SimpleClaims.

### Administração

| Comando | Sintaxe | O que faz | Permissão |
|---|---|---|---|
| `/guerraadm` | `/guerraadm` | Abre o painel da equipe | `imperiumclas.admin` |
| `/guerraadm status` | `/guerraadm status` | Situação, guerras abertas, janela e prêmios | `imperiumclas.admin` |
| `/guerraadm recarregar` | `/guerraadm recarregar` | Relê config e idiomas | `imperiumclas.admin` |
| `/guerraadm ler` | `/guerraadm ler` | Atualiza membros dos clãs e prestígio vindo do banco | `imperiumclas.admin` |
| `/guerraadm pagar` | `/guerraadm pagar <nick>` | Tenta pagar prêmios guardados de um jogador | `imperiumclas.admin` |
| `/guerraadm terminar` | `/guerraadm terminar <id>` | Encerra uma guerra decidindo pelos pontos | `imperiumclas.admin` |
| `/guerraadm cancelar` | `/guerraadm cancelar <id>` | Encerra uma guerra sem vencedor | `imperiumclas.admin` |
| `/guerraadm prestigio` | `/guerraadm prestigio <cla> <pontos>` | Soma (ou tira, com negativo) prestígio | `imperiumclas.admin` |
| `/guerraadm testar …` | `cla` · `apagar` · `aliar` · `como` · `abate` · `pvp` · `janela` · `captura` · `prazo` · `premio` | Testes de laboratório (só com `permitirTestes = true`) | `imperiumclas.admin` |

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumclas.admin` | Administradores | `/guerraadm` e o painel da equipe |
| `imperiumclas.fora` | Equipe | Fica fora do ranking de abates (nó configurável em `permissaoFora`) |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (/vanish do EssentialsPlus) nas sugestões de nick (nó comum a todos os plugins Imperium) |

Os comandos de jogador são livres; o que cada um pode fazer (declarar, aceitar, render…) depende de ser líder do clã no SimpleClaims.

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumClas/config.json` (criado na primeira partida). Recarregar: `/guerraadm recarregar` (ou pelo painel de configurações, ver abaixo).

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor (avisos, Discord) |
| `prefixo` | `&8[&6Guerra&8] &7` | Prefixo das mensagens |
| `permitirTestes` | `false` | Libera `/guerraadm testar` (só laboratório) |
| `banco` | vazio | Conexão MariaDB/MySQL própria (formato do ImperiumCore: `host`, `porta`, `base`, `usuario`, `senha`…) |
| `usarBancoDaPonte` | `true` | Com `banco` vazio, usa a conexão do ImperiumPonte se ele estiver instalado |
| `mundos` | `default` | Mundos onde a guerra vale |
| `fuso` | `America/Sao_Paulo` | Fuso das janelas (ajuste para o seu) |
| `janelas[]` | `todos 20:00–22:00`, `sab,dom 15:00–17:00` | `dias` (`todos` ou `seg,ter,qua,qui,sex,sab,dom`), `inicio`, `fim` |
| `declaracao.custo` | `5000` | Custo da declaração |
| `declaracao.prazoAceiteHoras` | `24` | Prazo para aceitar (depois começa sozinha) |
| `declaracao.duracaoHoras` | `72` | Duração da guerra |
| `declaracao.intervaloMesmoParDias` | `7` | Intervalo entre guerras dos mesmos clãs |
| `declaracao.descansoHoras` | `48` | Proteção após uma guerra |
| `declaracao.minimoMembros` | `3` | Membros mínimos |
| `declaracao.proporcaoMinimaMembros` | `0.5` | Atacado precisa ter ao menos esta fração dos membros do atacante |
| `declaracao.diferencaMaximaNivel` | `3` | Diferença máxima de nível |
| `declaracao.diasNovato` | `3` | Dias de proteção de clã novo |
| `pontos.abate` / `primeiroSangue` / `sequencia` / `sequenciaTamanho` / `captura` | `10` / `5` / `5` / `3` / `50` | Pontuação |
| `pontos.minimoParaVencer` | `20` | Abaixo disso = empate |
| `pontos.abatesMesmaVitimaPorDia` / `intervaloMesmaVitimaMin` | `2` / `5` | Anti-farm |
| `pontos.horasNovoMembro` | `24` | Horas até um membro novo contar |
| `estandarte.ligado` / `raio` / `segundosCaptura` / `minutosRecarga` | `true` / `6` / `60` / `30` | Cerco ao estandarte |
| `tregua.horas` / `maxPorGuerra` / `minutosConfirmar` | `24` / `1` / `10` | Trégua e confirmação de trégua/paz |
| `premios.porMembroVencedor` | `2000` | Prêmio por membro do clã vencedor |
| `premios.maxMembrosPremiados` | `15` | Membros premiados no máximo |
| `premios.tetoPorGuerra` / `tetoSemanal` | `30000` / `150000` | Tetos |
| `premios.devolverCustoAoVencedor` | `true` | Devolve o custo ao vencedor |
| `premios.prestigioVitoria` / `prestigioEmpate` / `prestigioDerrota` / `prestigioRendicao` | `100` / `30` / `10` / `20` | Prestígio por resultado (rendição perde) |
| `prestigio.minutosLeitura` | `5` | Leitura do prestígio externo no banco |
| `prestigio.pesoArena` / `pesoInvasao` / `pesoGuilda` | `10` / `0.1` / `0.5` | Peso de cada fonte externa (só com banco) |
| `prestigio.niveis` / `nomes` | 0…6000 / Acampamento…Império | 10 níveis do clã |
| `tag.ligado` / `formato` / `corPadrao` | `true` / `<{cor}>[{tag}]</{cor}> ` / `#C9A227` | Tag no chat |
| `morte.modo` | `tumulo` | `tumulo` (segue o ImperiumTumulo) ou `sem-perda` |
| `zonasSemGuerra[]` | mundo `default`, centro (757, 478), raio 160 | Áreas onde a guerra nunca libera PvP — **troque pelo spawn do seu mapa** (ver abaixo) |
| `discord.ligado` / `canal` | `true` / `conquistas` | Anúncios pelo ImperiumDiscord (nome do canal configurado lá) |
| `espelho.ligado` / `segundos` / `eventos` | `true` / `60` / `true` | Cópia no banco (só age com banco configurado) |
| `minutosClaSumido` | `10` | Clã sumido do SimpleClaims por esse tempo = desfeito |
| `permissaoFora` | `imperiumclas.fora` | Nó fora do ranking |

**Zona sem guerra padrão:** o valor de fábrica (`default`, x 757, z 478, raio 160) é o spawn do mapa onde o plugin foi feito e não tem significado no seu mundo. Ao instalar, troque pelo centro do seu spawn (ou de qualquer área segura) — pelo painel de configurações não dá para editar listas de objetos, então edite `zonasSemGuerra` no `config.json` e use `/guerraadm recarregar`. Exemplo: `"zonasSemGuerra": [{"mundo": "default", "x": 0, "z": 0, "raio": 150}]`.

Dados: `dados/clas.json` (fonte da verdade). Textos: `Server/Languages/<idioma>/imperiumclas.lang` (pt-BR e en-US). Placeholders: `%imperiumclas_tag%`, `_nome`, `_nivel`, `_nivel_nome`, `_prestigio`, `_guerra`.

## Painel de configurações (ImperiumCore 1.4+)

Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis dentro do jogo pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pelas faixas do plugin, o arquivo anterior vira `.bak`, o plugin recarrega na hora e a mudança entra na auditoria. Dados do banco e senhas nunca aparecem na tela; listas de objetos (janelas, zonas) aparecem só para leitura.

As permissões do plugin aparecem no catálogo **`/permissoes`** (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edita-se o `config.json` e usa-se `/guerraadm recarregar`.

## Banco de dados (opcional)

- **Sem banco (padrão de fábrica):** tudo funciona só com arquivos (`dados/clas.json`). O `banco` vem vazio; nada é conectado. O prestígio vem só das guerras.
- **Com banco MariaDB/MySQL:** o plugin mantém uma **cópia** (espelho) do ranking de clãs, do placar/histórico das guerras e dos eventos para você mostrar num site, e lê o prestígio externo de tabelas de outros plugins Imperium (Arena, Invasão, Guilda) quando elas existirem. O arquivo continua sendo a verdade.
- Como ligar: preencha `banco` no `config.json` (ou instale o ImperiumPonte com banco e deixe `usarBancoDaPonte = true`). As tabelas estão em `sql/` do código-fonte.
- **Atenção (até a 1.2.1):** com o ImperiumPonte instalado e `usarBancoDaPonte = true`, o espelho ligava sozinho; desde a 1.2.2 só liga com `banco.ligado = true`. Para não usar banco nesse caso, ponha `usarBancoDaPonte = false` ou `espelho.ligado = false`.

## Sem banco / com banco (`banco.ligado`)
- **Sem banco — `"banco": { "ligado": false }` (padrão de fábrica):** tudo funciona só com os arquivos da pasta do plugin: dados, telas, rankings, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar.
- **Com banco — `"ligado": true`:** o ranking de clãs e o placar/histórico das guerras (e o prestígio lido de outros plugins) vai também para um banco MariaDB/MySQL (para um site ou painel). Use a conexão do próprio `banco` ou deixe-a vazia com `usarBancoDaPonte = true` para usar a do ImperiumPonte (se lá estiver `ligado: false`, não usa). O arquivo continua sendo a fonte da verdade; banco fora do ar = o jogo segue e a pendência é reenviada.
- **Atualizando de uma versão anterior:** sem a chave no `config.json`, o plugin decide uma vez na partida — liga se já havia conexão (aqui ou na Ponte), senão desliga — e grava o valor no arquivo. Nada muda para quem já usava banco.
- A chave fica só no arquivo (a tela Configurações do painel esconde a conexão inteira, que tem senha).

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para o painel de configurações).
- **SimpleClaims (Buuz135)** — exigido na prática: os clãs SÃO os grupos de terreno dele; sem ele o plugin liga mas não há clãs nem guerra.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — as telas aparecem no **Menu do Reino** (Correio e mensagens › Guerra de clãs; painel da equipe em Equipe) com "Voltar ao menu", e o `money add … op=` paga prêmios e devoluções sem nunca pagar em dobro (sem ele os prêmios ficam guardados).
- **VaultUnlocked** + uma economia — cobrança do custo da declaração e saldo antes/depois na auditoria.
- **PlaceholderAPI** — tag e nível do clã em outros plugins; **EssentialsPlus** — formato de chat que mostra a tag.
- **ImperiumTumulo** — regra do túmulo no PvP de guerra (`morte.modo = tumulo`).
- **ImperiumDiscord** — anúncios de guerras no Discord.
- **ImperiumPonte** — conexão do banco compartilhada (espelho e prestígio externo).
- **LuckPerms** — permissões.

**Recomendados**
- ImperiumCompeticao, ImperiumInvasao e ImperiumHistoria (somam prestígio pelo banco: Arena, Invasão, Guilda) · ImperiumTerreno (terrenos do SimpleClaims com tela).

## Instalação

1. Pare o servidor.
2. Copie o `ImperiumCore` e o `ImperiumClas-1.2.1.jar` para `mods/` e instale o SimpleClaims.
3. Para cobrar a declaração e pagar prêmios: VaultUnlocked (com uma economia) e ImperiumEssentials 1.4.2+. PlaceholderAPI se quiser a tag no chat.
4. Suba o servidor; o `config.json` é criado.
5. Ajuste `mundos`, `fuso`, `janelas`, prêmios e **`zonasSemGuerra` (o seu spawn)**; use `/guerraadm recarregar`.

## Como traduzir

- Os textos ficam em `Server/Languages/pt-BR/imperiumclas.lang` (padrão) e `en-US/imperiumclas.lang` (inglês completo), no formato `chave = texto`, com códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores.
- Na primeira partida o plugin copia os dois arquivos para `mods/ImperiumHub_ImperiumClas/idiomas/`; edite a cópia e use `/guerraadm recarregar`. Chave que faltar na cópia vem do arquivo original.
- Telas, respostas e avisos seguem o idioma de cada jogador (pt → pt-BR, en → en-US); Discord e site ficam no `idioma` do servidor.
- Outros idiomas (es-ES, fr-FR…) sem recompilar, pelo ImperiumCore: `/imperiumcore idioma exportar ImperiumClas` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` e traduza.

## Auditoria e logs

O ImperiumClas grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do Reino › Equipe):
- **Guerras:** declarar (com o motivo de cada recusa), aceitar, início automático, cancelar, trégua, paz, rendição, abertura/fechamento das janelas, cada abate (matador, vítima, posição, pontos ou motivo de não pontuar) e o fim (vencedor, placar, prêmios, prestígio antes/depois).
- **Estandartes:** colocar (posição e recusas), tomado, fora do terreno.
- **Clãs** (observados na leitura do SimpleClaims a cada 10 s): criado, membro entrou/saiu, líder trocou, desfeito, tag, ajustes de prestígio.
- **Dinheiro:** custo da declaração e prêmios com saldo antes/depois e id da operação; cortes por teto.
- **Equipe:** abrir painel, status, recarregar, ler, pagar, terminar/cancelar guerra, testes.

**Nada pago em dobro.** Cada prêmio (e a devolução do custo) é uma **operação única** do Core com id determinístico, entregue por `money add <uuid> <valor> op=<ref>` (ImperiumEssentials 1.4.2+). Resultado incerto fica pendente para a equipe em `/auditoria` › Operações; nada é concluído sem prova após uma queda.

**Modo seguro.** Se o diário da auditoria parar de gravar, nada que cria valor acontece (prêmios ficam guardados); declarar, aceitar, placar e telas continuam.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumClas/AAAA-MM-DD.jsonl`.

**O que não é registrado:** o SimpleClaims não avisa eventos — criar/desfazer clã, entrar, sair e troca de líder são vistos pela leitura a cada 10 s (saída e expulsão não se distinguem); convites, cargos e opções do grupo são do SimpleClaims.

## Perguntas frequentes

**Funciona sem o SimpleClaims?** O servidor liga, mas não há clãs nem guerra. Instale o SimpleClaims.

**Posso quebrar blocos do clã inimigo na guerra?** Não. A guerra só libera o PvP entre os dois clãs, inclusive nos terrenos deles; os blocos continuam protegidos.

**Fora do horário da guerra o que acontece?** Nada conta e os terrenos voltam a ser protegidos normalmente.

**Matar o mesmo jogador várias vezes dá pontos?** Só até `abatesMesmaVitimaPorDia` por dia, com intervalo mínimo entre os pontos.

**Um clã muito maior pode atacar um pequeno?** Não, se ele tiver mais que o dobro de membros (padrão) ou estiver mais de 3 níveis acima.

**O clã inimigo não aceitou. E agora?** Depois de `prazoAceiteHoras` a guerra começa sozinha.

**Os prêmios não foram pagos.** Sem o ImperiumEssentials 1.4.2+ eles ficam guardados; a equipe paga depois em `/guerraadm` › Prêmios guardados.

## Histórico de versões

- **1.2.3** (23/12/2026) — banco OPCIONAL de verdade, centralizado no ImperiumCore 1.4.3 (exige Core 1.4.3+): chave `banco.ligado` (padrão de fábrica `false`; config antigo migra sozinho mantendo o que já usava) e nada do servidor de origem nos textos/padrões.
- **1.2.1** (23/12/2026) — config editável no painel do ADM do ImperiumCore 1.4+ (Menu do Reino › Equipe › Configurações), com conferência de faixas, `.bak` e recarga.
- **1.2.0** (23/12/2026) — auditoria central em tudo; prêmios e devolução do custo por operação única (nunca em dobro); modo seguro; log técnico; idioma por jogador; en-US completo.
- **1.1.0** (22–23/12/2026) — telas para jogador e equipe; Menu do Reino opcional; sugestões de argumentos; pt-BR e en-US.
- **1.0.2** (22/12/2026) — espelho opcional no banco (ImperiumCore 1.2.0+).
- **1.0.1** (22/12/2026) — revisão de segurança.
- **1.0.0** — primeira versão.

## Licença

Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
