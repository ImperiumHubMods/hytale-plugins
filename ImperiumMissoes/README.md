![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumMissoes-1.2.6)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiummissoes)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumMissoes — recompensa diária, missões e Passe de temporada

> Versão 1.2.6 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz

Dá ao jogador um motivo para voltar todo dia. Com `/recompensas` ele resgata o prêmio do dia e monta uma sequência de dias seguidos: o ciclo tem 7 prêmios (o 7º é o maior) e há marcos de sequência com bônus e títulos. Uma falta pode ser perdoada: a cada 7 dias seguidos o jogador guarda 1 perdão.

Com `/missoes` ele recebe missões diárias e semanais sorteadas só para ele (sem repetir categoria), como derrotar criaturas, quebrar blocos, colher, pescar, fabricar, votar ou ficar online. Concluiu, o prêmio cai na hora. Dá para trocar uma missão diária por dia.

O **Passe de temporada** (`/passe`) soma pontos da recompensa diária e das missões: são níveis com trilha grátis e trilha VIP. Temporada nova zera o Passe, mas os títulos ficam. Os **títulos** (`/titulos`) aparecem no chat no lugar do rank.

## Recursos

- Recompensa diária com sequência, ciclo de 7 dias, marcos e "perdão" de falta.
- Missões diárias (renovam à meia-noite) e semanais (renovam na segunda-feira), sorteadas por peso, por jogador.
- 11 tipos de gatilho: MATAR, CHEFE, MASMORRA, QUEBRAR, COLHER, PESCAR, CRAFTAR, VOTAR, ONLINE, MUNDO, CONQUISTA. Tipo cujo mod não está instalado sai do sorteio sozinho.
- Anti-abuso: bloco colocado por jogador não conta ao ser quebrado; tempo parado (AFK) não conta como online.
- Passe de temporada (padrão 50 níveis × 60 pontos) com trilha grátis e VIP (por permissão).
- Títulos exclusivos ligados a grupos do LuckPerms.
- Tetos de segurança diários e semanais de dinheiro e chaves (o excesso é cortado, avisado e registrado).
- Catálogo (missões, prêmios, Passe, títulos) editável em `catalogo.json`, com recarga sem reiniciar.
- Cada prêmio é uma operação única: nada entregue em dobro.
- Todas as opções do `config.json` editáveis pelo painel do ADM dentro do jogo (com ImperiumCore 1.4+).

## Telas

- **Tela do jogador** com 4 abas — Recompensa diária, Missões, Passe do Reino e Títulos. Abre por `/recompensas`, `/missoes`, `/passe` ou `/titulos` (cada um na sua aba) ou pelo **Menu do Reino**: Recompensa diária em **Kits e recompensas**, Missões e Passe do Reino em **Aventura e eventos**, Títulos em **Meu perfil**. No molde padrão das telas Imperium (caminho, abas, Voltar, Início, Voltar ao menu, Fechar): Passe e Títulos em páginas e trocar uma missão diária pede confirmação. Os botões fazem o mesmo que os subcomandos.
- **Painel de admin** — `/missoesadm` ou **Menu do Reino › Equipe › Missões (admin)**, no molde padrão das telas Imperium (caminho, abas, Voltar, Início, Voltar ao menu, Fechar): estado, recarregar, ver um jogador (escolhido numa lista dos online), somar pontos do Passe, dar/tirar título, resetar (diárias, semanais, passe, sequência, tudo) e resgatar no lugar do jogador — tudo com confirmação. `simular` segue no chat.

A tela usa o idioma do jogo de quem vê (pt-BR ou en-US). Permissões são as mesmas dos comandos — a tela nunca libera mais.

## Comandos

### Jogadores (livres)

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/recompensas` | `/recompensas` | Abre a tela na aba da recompensa diária | livre | Tela |
| `/recompensas resgatar` | `/recompensas resgatar` | Resgata o prêmio do dia | livre | Chat |
| `/missoes` | `/missoes` | Abre a tela na aba das missões | livre | Tela |
| `/missoes lista` | `/missoes lista` | Lista as missões diárias e semanais com progresso | livre | Chat |
| `/missoes trocar` | `/missoes trocar <numero>` | Troca a missão diária nº 1, 2 ou 3 (limite por dia) | livre | Chat |
| `/passe` | `/passe` | Abre a tela na aba do Passe | livre | Tela |
| `/passe resgatar` | `/passe resgatar` | Resgata os níveis do Passe já alcançados (grátis e, se tiver, VIP) | livre | Chat |
| `/titulos` | `/titulos` | Abre a tela na aba dos títulos | livre | Tela |
| `/titulos usar` | `/titulos usar <titulo>` | Passa a usar um título já desbloqueado | livre | Chat |
| `/titulos tirar` | `/titulos tirar` | Tira o título em uso | livre | Chat |

### Administração (o console pode tudo)

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/missoesadm` | `/missoesadm` | Abre o painel de admin | `imperiummissoes.admin` | Tela |
| `/missoesadm status` | `/missoesadm status` | Resumo: gatilhos ativos, catálogo, Passe, banco | `imperiummissoes.admin` | Chat |
| `/missoesadm recarregar` | `/missoesadm recarregar` | Relê config, idiomas e catálogo; reabre o banco | `imperiummissoes.admin` | Chat |
| `/missoesadm ver` | `/missoesadm ver <nick>` | Mostra tudo do jogador (sequência, Passe, missões, títulos, tetos) | `imperiummissoes.admin` | Chat |
| `/missoesadm pontos` | `/missoesadm pontos <nick> <pontos>` | Soma (ou tira, com negativo) pontos do Passe | `imperiummissoes.admin` | Chat |
| `/missoesadm dartitulo` | `/missoesadm dartitulo <nick> <titulo>` | Desbloqueia um título | `imperiummissoes.admin` | Chat |
| `/missoesadm tirartitulo` | `/missoesadm tirartitulo <nick> <titulo>` | Remove um título | `imperiummissoes.admin` | Chat |
| `/missoesadm resetar` | `/missoesadm resetar <diarias\|semanais\|passe\|sequencia\|tudo> <nick>` | Zera a parte escolhida (prêmio já pago nunca é reaberto) | `imperiummissoes.admin` | Chat |
| `/missoesadm resgatar` | `/missoesadm resgatar <diaria\|passe> <nick> [--vip=sim]` | Entrega como se o jogador tivesse resgatado (suporte) | `imperiummissoes.admin` | Chat |
| `/missoesadm simular` | `/missoesadm simular <tipo> <nick> <valor> [--qtd=N]` | Simula um gatilho (matar, chefe, masmorra, quebrar, colher, pescar, craftar, votar, online, mundo, conquista) | `imperiummissoes.admin` | Chat |

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiummissoes.admin` | Administradores | Todo o `/missoesadm` e o painel de admin |
| `imperiummissoes.passe.vip` | Quem comprou/ganhou o Passe VIP | Trilha VIP do Passe (nó configurável em `catalogo.json` → `passe.permissaoVip`) |
| `imperiummissoes.trocas.extra` | VIP (opcional) | +1 troca de missão diária por dia (nó configurável em `missoes.permissaoTrocaExtra`) |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (/vanish do EssentialsPlus) nas listas e sugestões de nick (nó comum a todos os plugins Imperium) |

## Configuração

Pasta: `mods/ImperiumHub_ImperiumMissoes/` — `config.json` (abaixo) e `catalogo.json` (missões e prêmios). Recarregar: `/missoesadm recarregar` (intervalos de gravação só mudam ao reiniciar).

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão dos textos |
| `prefixo` | `&8[&6Reino&8] &r` | Prefixo das mensagens no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso da virada do dia/semana (ajuste para o seu) |
| `banco.*` | vazio | Ver "Banco de dados (opcional)" |
| `servidor` | `principal` | Nome do servidor gravado no banco (para quem tem vários servidores) |
| `tetos.dinheiroDia` / `dinheiroSemana` / `chavesDia` | `6000` / `60000` / `6` | Tetos anti-abuso |
| `missoes.diarias` / `semanais` | `3` / `3` | Quantas missões (0–5) |
| `missoes.trocasPorDia` | `1` | Trocas grátis por dia (0–5) |
| `missoes.permissaoTrocaExtra` | `imperiummissoes.trocas.extra` | Nó que dá +1 troca |
| `missoes.categoriasDiferentes` | `true` | Não repetir categoria no sorteio |
| `gatilhos.minutosParadoAfk` | `5` | Minutos parado para virar AFK |
| `gatilhos.posicoesColocadas` | `200000` | Quantas posições de blocos colocados guardar |
| `gatilhos.segundosMesmaPosicao` | `120` | Mesma posição quebrada de novo nesse tempo não conta |
| `gatilhos.segundosVotos` | `30` | Intervalo de leitura dos votos (ImperiumVotos) |
| `avisos.lembreteLogin` / `segundosAposEntrar` | `true` / `8` | Lembrete da recompensa ao entrar |
| `avisos.tituloNaTela` | `true` | Título grande ao concluir missão/subir nível |
| `avisos.anunciarMarcos` | `true` | Anuncia marcos do Passe e da sequência a todos |
| `titulos.ativo` | `true` | Liga os títulos no chat |
| `titulos.comandoPor` / `comandoTirar` | `lp user {nick} parent add {grupo}` / `lp user {nick} parent remove {grupo}` | Comandos de console do título |
| `espelho.segundos` / `eventos` / `niveisPublicos` | `60` / `true` / `[10,20,30,40,50]` | Cópia no banco e eventos públicos (só com banco) |
| `nomesChaves` | comum, rara, epica, lendaria | Nome mostrado de cada caixa |
| `comandoDinheiro` | `money add {nick} {valor}` | Comando de console que paga (o `op=` é acrescentado sozinho) |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Comando de console que dá chave |
| `permitirJogadorTeste` | `false` | Só para testes de desenvolvimento (jogador de teste no `/missoesadm`). Deixe `false` |
| `segundosSalvar` | `30` | Intervalo de gravação dos dados |
| `segundosPorComando` | `10` | Espera máxima de cada comando de prêmio |

**`catalogo.json`** — missões, recompensa diária (ciclo de 7 dias e marcos), Passe (temporada, níveis, pontos por nível, prêmios grátis/VIP, `permissaoVip`), títulos (id, nome, cor, grupo do LuckPerms) e marcos. Nasce do catálogo padrão do jar; catálogo inválido mantém o anterior. A temporada de fábrica é um exemplo **sem prazo** (`"passe": {"temporada": {"id": "t1", "nome": "Temporada 1", "inicio": "", "fim": ""}}`): o Passe fica aberto até você pôr as datas da sua (`AAAA-MM-DD`); trocar o `id` começa uma temporada nova. Os prêmios padrão usam as caixas `comum`, `rara`, `epica` e `lendaria` do Better LootBox e os grupos `titulo_<id>` do LuckPerms — crie-os no seu servidor ou troque no catálogo. Ele não aparece no painel de configurações (edite o arquivo e use `/missoesadm recarregar`).

Dados: `dados/jogadores/<uuid>.json` (com `.bak`) e `dados/nicks.json`. Textos: `Server/Languages/<idioma>/imperiummissoes.lang` (pt-BR e en-US).

## Painel de configurações (ImperiumCore 1.4+)

Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis dentro do jogo pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pelas faixas do plugin, o arquivo anterior vira `.bak`, o plugin recarrega na hora e a mudança entra na auditoria. Dados do banco e senhas nunca aparecem; opções que rodam comandos (`comandoDinheiro`, `comandoChave`, `titulos.comandoPor`…) só mudam com `imperiumcore.config.comandos`. O `catalogo.json` continua no arquivo.

As permissões do plugin aparecem no catálogo **`/permissoes`** (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edita-se o `config.json` e usa-se `/missoesadm recarregar`.

## Banco de dados (opcional)

- **Sem banco (padrão de fábrica — `banco` vazio):** tudo funciona só com os arquivos da pasta do plugin — dados, telas, operação única e auditoria (diário local do ImperiumCore). Nada é conectado.
- **Com banco MariaDB/MySQL:** o progresso, as missões ativas, o histórico e a temporada vão também para tabelas próprias (`missao_*`), para um site ou painel mostrar, e os níveis de `espelho.niveisPublicos` viram eventos públicos. O arquivo continua sendo a fonte da verdade; banco fora do ar = o jogo segue e a pendência é reenviada.
- **Como ligar:** preencha o bloco `banco` do `config.json` (`host`, `porta` 3306, `base`, `usuario`, `senha` e, se quiser, `parametros`, `tamanhoPool`, `segundosConectar`, `segundosConsulta`). Com o ImperiumCore 1.4.3+, `banco.ligado: false` desliga de vez, mesmo com os dados preenchidos — e, desde a 1.2.5, também não usa conexão compartilhada de outro plugin ImperiumHub (`usarBancoDaPonte`). As tabelas **não são criadas pelo plugin**: o esquema SQL vem no pacote de download — aplique-o no seu banco. Sem as tabelas, o plugin avisa no log e só não espelha.
- A conexão (que tem senha) fica só no arquivo: a tela de Configurações nunca a mostra.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — aparece no **Menu do Reino** (Recompensa diária, Missões, Passe do Reino e Títulos abrem cada aba direto; admin em Equipe) e paga os prêmios em dinheiro com `money add … op=` sem nunca pagar em dobro. Sem ele (ou com o `/money` de outro plugin), o prêmio em dinheiro fica pendente para a equipe — nunca repetido sozinho.
- **Better LootBox** — prêmios em chaves de caixa.
- **LuckPerms** — grupos dos títulos e permissão do Passe VIP.
- **ImperiumVotos** — missões VOTAR.
- **Endgame & QoL** (CHEFE e CONQUISTA) · **MajorDungeons** (CHEFE e MASMORRA) · **GoneFishing** (PESCAR).
- **EssentialsPlus** — formato de chat que mostra o título.
- **VaultUnlocked** — declarado só para a ordem de carga e a leitura da resposta da economia; o pagamento é pelo comando de console.

**Recomendados**
- ImperiumTempo · ImperiumSorte · ImperiumRankup.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: o prêmio em dinheiro fica pendente para a equipe, nunca repetido sozinho. Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

## Instalação

1. Pare o servidor.
2. Coloque o `ImperiumCore` e o `ImperiumMissoes-1.2.2.jar` em `mods/`.
3. Instale os mods opcionais que quiser usar (ImperiumEssentials para o dinheiro, Better LootBox, LuckPerms etc.).
4. Suba o servidor; a pasta `mods/ImperiumHub_ImperiumMissoes/` é criada com `config.json` e `catalogo.json`.
5. Ajuste o catálogo e a config (caixas do Better LootBox e grupos `titulo_*` no LuckPerms — crie-os ou troque no catálogo) e o `fusoHorario`.
6. `/missoesadm recarregar`.

## Como traduzir

- Os textos ficam em `Server/Languages/pt-BR/imperiummissoes.lang` (padrão) e `en-US/imperiummissoes.lang`, no formato `chave = texto` com marcadores `{{nome}}` e cores `&` — mantenha os marcadores.
- Na primeira partida o plugin copia os arquivos para `mods/ImperiumHub_ImperiumMissoes/idiomas/`; edite a cópia e use `/missoesadm recarregar`. Chave que faltar cai no padrão.
- Cada jogador vê telas e avisos no idioma do próprio jogo (pt → pt-BR, en → en-US); anúncios a todos e o console usam o `idioma` do servidor. Nomes de missões, prêmios e títulos vêm do `catalogo.json` (traduza lá).
- Novos idiomas (ex.: `es-ES.lang`) sem recompilar, pelo ImperiumCore: `/imperiumcore idioma exportar ImperiumMissoes` → copie para `idiomas/<codigo>.lang`, traduza e confira com `/imperiumcore idioma conferir ImperiumMissoes <codigo>`.

## Auditoria e logs

As missões gravam na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do Reino › Equipe):
- **Prêmios** (diária, missão, Passe): jogador, id da operação, dinheiro, chaves, títulos, pontos, corte do teto e o desfecho (entregue / repetido / recusado / pendente para a equipe).
- **Progresso:** missão concluída, missão trocada, nível do Passe, título ganho/equipado/tirado, anúncios de marcos.
- **Equipe:** abrir painel, recarregar, ver, pontos (antes/depois), dar/tirar título, resetar (estado antes), resgatar, simular.

**Nada entregue em dobro.** Cada prêmio é uma **operação única** do Core com id determinístico (dia, missão + período, temporada + nível + trilha). Clique duplo, dois admins ou reinício no meio → "já registrado". O dinheiro sai por `money add … op=<ref>` (ImperiumEssentials 1.4.2+). Depois de uma queda, só o que está provado no arquivo do jogador é concluído; o resto fica **pendente para a equipe** em `/auditoria` › Operações.

**Modo seguro.** Se o diário da auditoria parar de gravar, os resgates são recusados com aviso e a missão que bate o alvo espera; progresso, telas e consultas continuam.

**Log técnico:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumMissoes/AAAA-MM-DD.jsonl`.

**O que não é registrado aqui:** o saldo da carteira é do provedor de economia (o ImperiumEssentials registra o próprio `money add`); a entrega da chave é do Better LootBox.

## Perguntas frequentes

**Perdi um dia, perdi a sequência?** Não necessariamente: a cada 7 dias seguidos você guarda 1 perdão, que cobre uma falta.

**Por que quebrar blocos que eu mesmo coloquei não conta?** É proteção contra abuso: blocos colocados por jogador são ignorados.

**Não aparece missão de pesca/masmorra.** O mod daquele tipo não está instalado; essas missões saem do sorteio até ele ser ligado.

**Ganhei menos dinheiro do que a missão dizia.** Você bateu o teto diário ou semanal; o excesso é cortado e avisado.

**Como libero a trilha VIP do Passe?** Dê a permissão `imperiummissoes.passe.vip` ao grupo.

**Sem banco funciona?** Sim. O banco é só cópia para site; os dados ficam em arquivo.

**O prêmio em dinheiro não caiu.** Sem o ImperiumEssentials 1.4.2+ ele fica pendente para a equipe em `/auditoria` › Operações.

## Histórico de versões
- **1.2.6** (24/12/2026) — Passe de fábrica neutro: temporada de exemplo "Temporada 1" sem datas (= sem prazo, sem aviso), títulos e textos do catálogo padrão sem "Temporada I" e "Dinheiro na moeda do servidor"; quem já tem `catalogo.json` continua igual.
- **1.2.5** (23/12/2026) — `banco.ligado: false` vale também para a conexão compartilhada; `/missoesadm status` e `recarregar` nos dois idiomas; valores em dinheiro com o símbolo da moeda do servidor (ImperiumCore 1.4.4+; antes "R$" fixo).
- **1.2.2** (23/12/2026) — config editável no painel do ADM do ImperiumCore 1.4+ (Menu do Reino › Equipe › Configurações), com conferência de faixas, `.bak` e recarga; tela do jogador no molde novo (páginas no Passe e nos Títulos, confirmação da troca) e en-US completo.
- **1.2.1** (23/12/2026) — revisão de segurança: economia conferida (ImperiumEssentials 1.4.2+), resposta incerta pendente para a equipe, pedidos da equipe sem duplicação, nome atual nos comandos.
- **1.2.0** (23/12/2026) — auditoria central, operação única em todo prêmio, prova no arquivo do jogador com retomada segura, modo seguro, idioma por jogador, log técnico.
- **1.1.0** (23/12/2026) — painel de admin em tela, Menu do Reino, sugestão de nicks, pt-BR e en-US.
- **1.0.0** — primeira versão: recompensa diária, missões diárias/semanais, Passe do Reino e títulos.

## Licença

Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.md) | Masmorra sem fim e caçada às criaturas de elite. |
| <img src="../ImperiumCompeticao/icone.png" alt="" width="32"> | [ImperiumCompeticao](../ImperiumCompeticao/README.md) | Coliseu PvP 1x1, temporadas e gincanas. |
| <img src="../ImperiumHistoria/icone.png" alt="" width="32"> | [ImperiumHistoria](../ImperiumHistoria/README.md) | História com NPCs, guilda e ofícios. |
| <img src="../ImperiumInvasao/icone.png" alt="" width="32"> | [ImperiumInvasao](../ImperiumInvasao/README.md) | Chefe cooperativo em hora marcada. |
| <img src="../ImperiumRankup/icone.png" alt="" width="32"> | [ImperiumRankup](../ImperiumRankup/README.md) | Ranks e prestígios com requisitos configuráveis. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.md) | Ranking de tempo jogado, com prêmios. |
