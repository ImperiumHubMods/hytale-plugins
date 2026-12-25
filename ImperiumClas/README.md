![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumClas-1.2.4)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumclas)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumClas — Guerra de Clãs declarada, com janelas, cerco ao estandarte e prestígio

> Versão 1.2.4 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O ImperiumClas transforma os clãs do **SimpleClaims** em facções que podem **declarar guerra** umas às outras. O líder declara
(pagando um custo), o outro clã aceita ou a guerra começa sozinha depois de um prazo. Durante a guerra dá para propor **trégua**,
**paz** ou **se render**.

A guerra só "acontece" nas **janelas de horário** configuradas (por padrão, todo dia das 20h às 22h e sábado/domingo das 15h às 17h).
Dentro da janela, o **PvP fica liberado só entre os dois clãs em guerra**, inclusive dentro dos terrenos deles, sem liberar quebrar
blocos. Fora da janela tudo volta a ser protegido.

Os clãs ganham pontos por abates (com regras anti-farm), primeiro sangue, sequências e pela **captura do estandarte** inimigo (ficar no
raio sem defensores por um tempo). Quem vence recebe prêmios com teto e **prestígio**, que sobe o **nível do clã** (de Acampamento a
Império). O clã também ganha uma **tag no chat** escolhida pelo líder.

> **Importante:** os clãs SÃO os grupos (parties) do SimpleClaims. Sem o SimpleClaims o plugin liga, avisa no log e os comandos só
> respondem que não há clãs. Na prática, o SimpleClaims é obrigatório.

## Recursos
- Declarar, aceitar, cancelar, trégua, paz e rendição, com prazos e confirmação entre líderes.
- Regras de equilíbrio: membros mínimos, proporção de tamanho, diferença de nível, proteção a clãs novatos, intervalo entre os mesmos
  clãs e descanso após a guerra.
- Janelas de guerra por dia da semana e horário, no fuso que você escolher.
- PvP liberado só entre os clãs em guerra, também nos terrenos deles, sem quebra de blocos; zonas sem guerra (ex.: o spawn).
- Pontuação: abate, primeiro sangue, sequência, captura de estandarte; anti-farm por vítima e por tempo; membros novos só contam depois
  de um período.
- Estandarte fincado pelo líder no terreno do clã, com cerco, captura e recarga (é um ponto marcado: o plugin não põe nem tira bloco).
- Prêmios em dinheiro por membro vencedor, com teto por guerra e semanal; custo devolvido ao vencedor. Pagamento nunca em dobro.
- Prestígio e 10 níveis de clã; ranking dos clãs.
- Tag colorida do clã no chat e placeholders `%imperiumclas_…%`.
- Morte em guerra: segue o ImperiumTumulo ou "sem perda".
- Clã desfeito no SimpleClaims encerra a guerra sozinho.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- **Painel do clã** — `/guerra`: Meu clã (dados, placar da guerra aberta e as ações do **líder** conforme o estado: Declarar ·
  Aceitar/Retirar quando pendente · Propor trégua/Propor paz/Render-se quando ativa · Estandarte aqui), Clãs (todos, com **Ver** e
  **Declarar** escolhendo o clã na lista), Ranking, Histórico e Janelas/regras. Declarar (mostra o custo), Retirar, Trégua, Paz e
  Render-se pedem confirmação.
- **Painel da equipe** — `/guerraadm`: Situação (status, ler clãs e prestígio, recarregar), Guerras abertas com **Terminar** e **Paz
  forçada**, **Prêmios guardados** (Pagar) e **Prestígio** (escolher o clã e ajustar +10/+100/−100), tudo com confirmação.
- Ficam no chat: `/guerra tag <TAG>` (texto digitado), `/guerraadm pagar <nick>`, `prestigio <clã> <pontos>` e `testar …`. Listas
  longas em páginas; sugestões de nicks e clãs nos argumentos.

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Correio e mensagens › Guerra de clãs** (com selo quando há guerra declarada)
e **Equipe › Guerras (equipe)**. O menu também mostra uma linha com o clã do jogador.

As telas seguem o molde padrão das telas Imperium: caminho no topo, abas, **Voltar**, **Início**, **Voltar ao menu** (só com o
ImperiumEssentials) e **Fechar**; ação perigosa pede **Confirmar/Cancelar**. A tela chama o mesmo serviço do comando, nunca libera
mais do que ele, e usa o idioma do jogo de quem vê.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /guerra | `/guerra` | Abre o painel do clã | livre | Tela |
| info | `/guerra info` | Seu clã e a guerra | livre | Chat |
| declarar | `/guerra declarar <cla>` | (líder) Declara guerra — pela tag, nome do clã ou nick de um membro | livre (líder) | Chat |
| aceitar | `/guerra aceitar` | (líder) Aceita a guerra e ela começa na hora | livre (líder) | Chat |
| cancelar | `/guerra cancelar` | (líder) Retira a declaração antes de começar (o custo não volta) | livre (líder) | Chat |
| tregua | `/guerra tregua` | (líder) Propõe ou aceita trégua | livre (líder) | Chat |
| paz | `/guerra paz` | (líder) Propõe ou aceita a paz (sem vencedor e sem prêmio) | livre (líder) | Chat |
| render | `/guerra render` | (líder) Rende o clã: o outro vence | livre (líder) | Chat |
| estandarte | `/guerra estandarte` | (líder) Finca o estandarte onde você está (no seu terreno) | livre (líder) | Chat |
| tag | `/guerra tag <tag>` | (líder) Escolhe a tag do clã no chat (2 a 5 letras/números) | livre (líder) | Chat |
| placar | `/guerra placar` | Placar, melhores guerreiros e estandarte inimigo | livre | Chat |
| historico | `/guerra historico` | Últimas guerras do seu clã | livre | Chat |
| ranking | `/guerra ranking` | Top 10 clãs por prestígio | livre | Chat |
| ver | `/guerra ver <cla>` | Nível, prestígio e guerras de um clã | livre | Chat |
| janelas | `/guerra janelas` | Horários da guerra | livre | Chat |
| regras | `/guerra regras` | Como funciona | livre | Chat |

Quem é líder ou membro é decidido pelo SimpleClaims.

### Administração (`imperiumclas.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /guerraadm | `/guerraadm` | Abre o painel da equipe | `imperiumclas.admin` | Tela |
| status | `/guerraadm status` | Situação, guerras abertas, janela e prêmios | `imperiumclas.admin` | Chat |
| recarregar | `/guerraadm recarregar` | Relê config e idiomas | `imperiumclas.admin` | Chat |
| ler | `/guerraadm ler` | Atualiza membros dos clãs (e o prestígio externo, com banco) | `imperiumclas.admin` | Chat |
| pagar | `/guerraadm pagar <nick>` | Tenta pagar os prêmios guardados de um jogador | `imperiumclas.admin` | Chat |
| terminar | `/guerraadm terminar <id>` | Encerra uma guerra decidindo pelos pontos | `imperiumclas.admin` | Chat |
| cancelar | `/guerraadm cancelar <id>` | Encerra uma guerra sem vencedor | `imperiumclas.admin` | Chat |
| prestigio | `/guerraadm prestigio <cla> <pontos>` | Soma (ou tira, com negativo) prestígio | `imperiumclas.admin` | Chat |
| testar | `/guerraadm testar <cla\|apagar\|aliar\|como\|abate\|pvp\|janela\|captura\|prazo\|premio> …` | Testes de clã, PvP, janela, captura e prêmio (só com `permitirTestes`) | `imperiumclas.admin` | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumclas.admin` | Administradores | `/guerraadm` e o painel da equipe |
| `imperiumclas.fora` | Equipe | Fica fora do ranking de abates (nó configurável em `permissaoFora`) |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (/vanish do EssentialsPlus) nas sugestões de nick (nó comum a todos os plugins Imperium) |

Os comandos de jogador são livres; o que cada um pode fazer (declarar, aceitar, render…) depende de ser líder do clã no SimpleClaims.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumClas/config.json` (criado na primeira partida). Recarregar: `/guerraadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor (avisos, Discord) |
| `prefixo` | `&8[&6Guerra&8] &7` | Prefixo das mensagens |
| `permitirTestes` | `false` | Libera `/guerraadm testar` (só para teste; deixe `false`) |
| `banco` | `ligado: false` | Conexão MariaDB/MySQL opcional (`ligado`, `host`, `porta`, `base`, `usuario`, `senha`) — veja "Banco de dados" |
| `usarBancoDaPonte` | `true` | Uso interno do ecossistema ImperiumHub; num servidor comum não tem efeito (use o bloco `banco`) |
| `mundos` | `default` | Mundos onde a guerra vale |
| `fuso` | `America/Sao_Paulo` | Fuso das janelas (ajuste para o seu) |
| `janelas[]` | `todos 20:00–22:00`, `sab,dom 15:00–17:00` | `dias` (`todos` ou `seg,ter,qua,qui,sex,sab,dom`), `inicio`, `fim` |
| `declaracao.custo` | `5000` | Custo da declaração |
| `declaracao.prazoAceiteHoras` | `24` | Prazo para aceitar (depois começa sozinha) |
| `declaracao.duracaoHoras` | `72` | Duração da guerra |
| `declaracao.intervaloMesmoParDias` | `7` | Intervalo entre guerras dos mesmos clãs |
| `declaracao.descansoHoras` | `48` | Proteção após uma guerra |
| `declaracao.minimoMembros` | `3` | Membros mínimos |
| `declaracao.proporcaoMinimaMembros` | `0.5` | O atacado precisa ter ao menos esta fração dos membros do atacante |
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
| `zonasSemGuerra[]` | `[]` (vazia) | Áreas onde a guerra nunca libera PvP — marque o seu spawn |
| `discord.ligado` / `canal` | `true` / `conquistas` | Anúncios pelo ImperiumDiscord (nome do canal configurado lá) |
| `espelho.ligado` / `segundos` / `eventos` | `true` / `60` / `true` | Cópia no banco (só age com o banco ligado) |
| `minutosClaSumido` | `10` | Clã sumido do SimpleClaims por esse tempo = desfeito |
| `permissaoFora` | `imperiumclas.fora` | Nó fora do ranking |

**Zona sem guerra:** de fábrica a lista vem vazia. Ao instalar, marque o centro do seu
spawn (ou de qualquer área segura) no `config.json` e use `/guerraadm recarregar`. Exemplo:
`"zonasSemGuerra": [{"mundo": "default", "x": 0, "z": 0, "raio": 150}]`.

Dados: `dados/clas.json` (fonte da verdade). Textos: `idiomas/pt-BR.lang` e `idiomas/en-US.lang`. Placeholders: `%imperiumclas_tag%`,
`_nome`, `_nivel`, `_nivel_nome`, `_prestigio`, `_guerra`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. A conexão
do banco não aparece; listas de objetos (janelas, zonas) se editam no arquivo.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumclas`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/guerraadm recarregar`: tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos em `banco.ligado`:
- **Sem banco — `"ligado": false` (padrão de fábrica):** tudo fica nos arquivos (`dados/clas.json`). Guerras, pontos, estandarte,
  prêmios, prestígio das guerras, telas, operação única e auditoria funcionam normalmente. Nada tenta conectar. O prestígio vem só das
  guerras (e dos ajustes da equipe).
- **Com banco — `"ligado": true`:** preencha `host`, `porta`, `base`, `usuario` e `senha` do **seu** MariaDB/MySQL (conexão própria do
  plugin). Além de tudo acima, o plugin mantém uma **cópia** do ranking de clãs, do placar/histórico das guerras e dos eventos (tabelas
  `cla_guerra`, `cla_guerra_evento`, `cla_prestigio`) para um site mostrar, e passa a somar prestígio de outros plugins ImperiumHub que
  gravam no mesmo banco (Arena do ImperiumCompeticao, heróis do ImperiumInvasao, Guilda do ImperiumHistoria), com os pesos de
  `prestigio.peso*`. O `dados/clas.json` continua sendo a fonte da verdade; banco fora do ar = o jogo segue e a pendência é reenviada.
  As tabelas não são criadas pelo plugin: o esquema vem no pacote de download.

**Atualizando de uma versão anterior:** sem a chave `ligado` no `config.json`, o plugin decide uma vez na partida (liga se já havia
conexão, senão desliga) e grava o valor no arquivo. Nada muda para quem já usava banco.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.
- **SimpleClaims (Buuz135)** — exigido na prática: os clãs SÃO os grupos de terreno dele; sem ele o plugin liga, mas não há clãs nem
  guerra.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** (1.4.2+) — as telas aparecem no **Menu do Reino** (Correio e mensagens › Guerra de clãs; painel em Equipe) com
  **Voltar ao menu**, e o `money add … op=` paga prêmios e devoluções sem nunca pagar em dobro (sem ele, os prêmios ficam guardados).
- **VaultUnlocked** + uma economia — cobrança do custo da declaração e saldo antes/depois na auditoria.
- **PlaceholderAPI** — tag e nível do clã em outros plugins; **EssentialsPlus** — formato de chat que mostra a tag.
- **ImperiumTumulo** — regra do túmulo no PvP de guerra (`morte.modo = tumulo`).
- **ImperiumDiscord** — anúncios de guerras no Discord.
- **LuckPerms** — permissões e autocompletar dos nós.

**Recomendados**
- **ImperiumCompeticao**, **ImperiumInvasao** e **ImperiumHistoria** (somam prestígio pelo banco) · **ImperiumTerreno** (terrenos do
  SimpleClaims com tela).

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.4.3+) e `ImperiumClas-1.2.3.jar` em `mods/` e instale o SimpleClaims.
3. Para cobrar a declaração e pagar prêmios: VaultUnlocked (com uma economia) e ImperiumEssentials 1.4.2+. PlaceholderAPI se quiser a
   tag em outros plugins.
4. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumClas/`.
5. Ajuste `mundos`, `fuso`, `janelas`, prêmios e `zonasSemGuerra` (o seu spawn), pela tela de Configurações (Core 1.4+) ou no
   `config.json` + `/guerraadm recarregar`.
6. Dê `imperiumclas.admin` à administração.

Desfazer: tirar o jar. Clãs continuam no SimpleClaims; guerras, prestígio e prêmios guardados ficam em `dados/clas.json`.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Na primeira partida o plugin copia os dois para `mods/ImperiumHub_ImperiumClas/idiomas/`; edite a cópia
e use `/guerraadm recarregar`. Chave que faltar vem do arquivo original. Telas, respostas e avisos seguem o idioma do jogo de quem
recebe (pt → pt-BR, en → en-US); Discord fica no `idioma` do servidor. Outros idiomas sem recompilar (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumClas` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` →
`/imperiumcore idioma conferir ImperiumClas <codigo>` → reinicie. Os nomes dos níveis ficam no `config.json` (`prestigio.nomes`).

## Auditoria e logs
O ImperiumClas grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`,
Menu do Reino › Equipe):
- **Guerras:** declarar (com o motivo de cada recusa), aceitar, início automático, cancelar, trégua, paz, rendição, abertura/fechamento
  das janelas, cada abate (matador, vítima, posição, pontos ou motivo de não pontuar) e o fim (vencedor, placar, prêmios, prestígio
  antes/depois).
- **Estandartes:** colocar (posição e recusas), tomado, fora do terreno.
- **Clãs** (observados na leitura do SimpleClaims a cada 10 s): criado, membro entrou/saiu, líder trocou, desfeito, tag, ajustes de
  prestígio.
- **Dinheiro:** custo da declaração e prêmios com saldo antes/depois e id da operação; cortes por teto.
- **Equipe:** abrir painel, status, recarregar, ler, pagar, terminar/cancelar guerra, testes.

**Nada pago em dobro:** cada prêmio (e a devolução do custo) é uma **operação única** do Core com id fixo, entregue por `money add
<uuid> <valor> op=<ref>` (ImperiumEssentials 1.4.2+). Resultado incerto fica **pendente para a equipe** em `/auditoria` › Operações;
nada é concluído sem prova depois de uma queda.

**Modo seguro:** se o diário da auditoria parar de gravar, nada que cria valor acontece (prêmios ficam guardados); declarar, aceitar,
placar e telas continuam.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumClas/AAAA-MM-DD.jsonl`.

**Limites honestos:** o SimpleClaims não avisa eventos — criar/desfazer clã, entrar, sair e troca de líder são vistos pela leitura a cada
10 s (saída e expulsão não se distinguem); convites, cargos e opções do grupo são do SimpleClaims.

## Perguntas frequentes
- **Funciona sem o SimpleClaims?** O servidor liga, mas não há clãs nem guerra. Instale o SimpleClaims.
- **Posso quebrar blocos do clã inimigo na guerra?** Não. A guerra só libera o PvP entre os dois clãs, inclusive nos terrenos deles; os
  blocos continuam protegidos.
- **Fora do horário da guerra o que acontece?** Nada conta e os terrenos voltam a ser protegidos normalmente.
- **Matar o mesmo jogador várias vezes dá pontos?** Só até `abatesMesmaVitimaPorDia` por dia, com intervalo mínimo entre os pontos.
- **Um clã muito maior pode atacar um pequeno?** Não, se ele tiver mais que o dobro de membros (padrão) ou estiver mais de 3 níveis
  acima.
- **O clã inimigo não aceitou. E agora?** Depois de `prazoAceiteHoras` a guerra começa sozinha.
- **O PvP liberou no spawn.** Ajuste `zonasSemGuerra` ao seu spawn: o padrão é só um exemplo.
- **Os prêmios não foram pagos.** Sem o ImperiumEssentials 1.4.2+ eles ficam guardados; a equipe paga depois em `/guerraadm` › Prêmios
  guardados.

## Histórico de versões
- **1.2.4** (23/12/2026) — moeda do servidor pelo ImperiumCore 1.4.4 (sem "R$" fixo); `zonasSemGuerra` vazia de fábrica; `/guerraadm status` e `recarregar` no idioma de quem lê.
- **1.2.3** (23/12/2026) — banco opcional de verdade (`banco.ligado`, padrão `false`; config antigo migra sozinho); exige ImperiumCore
  1.4.3+; nada do servidor de origem nos textos.
- **1.2.1** — config editável no painel de configurações do ImperiumCore 1.4+.
- **1.2.0** — auditoria central em tudo; prêmios e devolução do custo por operação única (nunca em dobro); modo seguro; log técnico;
  idioma por jogador; en-US completo.
- **1.1.0** — telas para jogador e equipe; Menu do Reino opcional; sugestões de argumentos.
- **1.0.2** — cópia opcional no banco.
- **1.0.1** — revisão de segurança.
- **1.0.0** — primeira versão.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.md) | Armazém virtual do clã no terreno. |
| <img src="../ImperiumCompeticao/icone.png" alt="" width="32"> | [ImperiumCompeticao](../ImperiumCompeticao/README.md) | Coliseu PvP 1x1, temporadas e gincanas. |
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.md) | Chat e avisos entre o servidor e o Discord. |
| <img src="../ImperiumGuarda/icone.png" alt="" width="32"> | [ImperiumGuarda](../ImperiumGuarda/README.md) | Punições em escada, áreas sem voo e marca de combate. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.md) | Opções extras para terrenos (SimpleClaims). |
