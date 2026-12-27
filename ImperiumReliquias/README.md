![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumReliquias-1.2.5)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumreliquias)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumReliquias — relíquias VIP: machado que derruba a árvore, cristal de XP, amuleto do domador e lanterna

> Versão 1.2.5 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Dá aos jogadores com a permissão (pensado para o VIP) quatro **relíquias** com visual próprio, presas ao dono:

- **Machado do Rei** — golpeie um tronco natural e a **árvore inteira** cai aos poucos; os troncos vão para o inventário e a muda é replantada. Cada bloco passa pela proteção de terrenos, então nada de outro jogador é derrubado.
- **Cristal do Saber** — no inventário, dá XP do RPGLeveling a cada minuto em que você está ativo, com teto diário (meio nível por dia no padrão).
- **Amuleto do Domador** — use numa fera **sua** do Alec's Tamework: felicidade no máximo e vida cheia.
- **Lanterna do Reino** — luz forte e dourada na mão. Sem a permissão ela apaga sozinha e volta a acender quando a permissão volta.

Quem tem a permissão recebe as relíquias ao entrar. Perdeu? Pela tela `/reliquias` dá para recuperar (uma vez a cada 24 h por relíquia): sai uma nova e a antiga deixa de valer.

## Recursos
- 4 relíquias com itens, ícones e texturas incluídos no jar (asset pack).
- Presas ao dono: de outro jogador não funcionam; a lanterna de outro dono apaga.
- Entrega automática a quem tem a permissão.
- Recuperação com espera, sem gerar cópias (cada relíquia tem uma série; a antiga se desfaz).
- Machado seguro: cada bloco dispara um evento de quebra cancelável em nome do jogador; madeira colocada por jogador não entra.
- Cristal com teto diário e sem ganho para quem fica parado.
- Não se fabricam e não se colocam no chão; nenhuma relíquia gera dinheiro.
- Tela própria e painel de administração em tela.
- Auditoria central com operação única: nenhuma relíquia nem tronco é entregue em dobro.

## Telas
- **Relíquias do Reino** (`/reliquias`, ou Menu do Reino › Personagem › Relíquias do Reino): abas **Relíquias** (as suas relíquias, números e **Recuperar**) e **Como funciona**.
- **Relíquias (admin)** (`/reliquiasadm`, ou Menu do Reino › Equipe › Relíquias (admin), com `imperiumreliquias.admin`): estado, recarregar, ver um jogador, dar uma relíquia e zerar a espera de Recuperar (com confirmação). O jogador é escolhido numa lista dos que estão online.
- Ficam no chat: `/reliquiasadm teste` e `testeop` (ferramentas de teste, só com `permitirTestes`).

Todas as telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. Ação que mexe em outro jogador pede **confirmação** na própria tela, e a confirmação executa exatamente o que mostrou. As permissões são as mesmas dos comandos — a tela nunca libera mais. O console continua recebendo texto.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/reliquias` | `/reliquias` | Abre a tela das relíquias | livre (receber e usar exige `imperiumreliquias.usar`) | Tela |
| `/reliquias recuperar` | `/reliquias recuperar <tipo>` | Recupera uma relíquia perdida (`cortador`, `cristal`, `domador`, `lanterna`) | `imperiumreliquias.usar` | Chat |
| `/reliquias info` | `/reliquias info` | Explica cada relíquia | livre | Chat |

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/reliquiasadm` | `/reliquiasadm` | Abre a aba Admin da tela (no console, mostra o estado) | `imperiumreliquias.admin` | Tela |
| `/reliquiasadm status` | `/reliquiasadm status` | Resumo do plugin | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm recarregar` | `/reliquiasadm recarregar` | Relê config e idiomas | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm ver` | `/reliquiasadm ver <nick>` | Mostra as relíquias registradas do jogador | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm dar` | `/reliquiasadm dar <nick> <tipo>` | Entrega uma relíquia nova (jogador online; a antiga deixa de valer) | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm liberar` | `/reliquiasadm liberar <nick> <tipo\|todas>` | Zera a espera de Recuperar | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm teste` | `/reliquiasadm teste <x> <y> <z>` | Derruba a árvore nesse ponto sem jogador (só com `permitirTestes`) | `imperiumreliquias.admin` | Chat |
| `/reliquiasadm testeop` | `/reliquiasadm testeop <nome>` | Prova a operação única sem jogador: 1ª vez entrega, repetir dá REPETIDA (só com `permitirTestes`) | `imperiumreliquias.admin` | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumreliquias.usar` | VIP | Receber, usar e recuperar as relíquias (o nome do nó pode ser trocado em `permissao`) |
| `imperiumreliquias.admin` | Administração | `/reliquiasadm` (tela e todos os subcomandos) e a entrada Relíquias (admin) no Menu do Reino |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (vanish do EssentialsPlus) nas listas de escolha e nas sugestões de nick |

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumReliquias/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor para as mensagens |
| `prefixo` | `&8[&6Relíquias&8] &r` | Prefixo do chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso do teto diário do Cristal (troque para o do seu servidor) |
| `permissao` | `imperiumreliquias.usar` | Nó para receber e usar |
| `entregaAutomatica` | `true` | Entrega ao entrar e a cada varredura |
| `horasRecuperar` | `24` | Horas entre recuperações da mesma relíquia (0–720) |
| `segundosVarredura` | `60` | Intervalo da varredura do inventário (15–600) |
| `cortador.ligado` | `true` | Liga o Machado do Rei |
| `cortador.item` | `ImperiumTale_Reliquia_Cortador` | Id do item do machado |
| `cortador.maxBlocos` | `1500` | Máximo de blocos por árvore (16–5000) |
| `cortador.porTique` | `48` | Blocos derrubados por tique (4–256) |
| `cortador.raio` | `7` | Distância horizontal máxima do 1º tronco (2–12) |
| `cortador.folhasMinimas` | `3` | Folhas mínimas para ser árvore (0–50) |
| `cortador.replantar` | `true` | Replanta a muda |
| `cortador.segundosEspera` | `3` | Espera entre duas árvores (0–120) |
| `cristal.ligado` | `true` | Liga o Cristal do Saber |
| `cristal.item` | `ImperiumTale_Reliquia_Cristal` | Id do item do cristal |
| `cristal.fracaoPorMinuto` | `0.0025` | Fração do nível por minuto ativo (0–0,05) |
| `cristal.fracaoMaxDia` | `0.5` | Teto diário em fração de nível (0–3) |
| `cristal.minutosParado` | `5` | Parado por mais que isso não ganha (1–60) |
| `domador.ligado` | `true` | Liga o Amuleto do Domador |
| `domador.item` | `ImperiumTale_Reliquia_Domador` | Id do item do amuleto |
| `domador.minutosPorFera` | `10` | Espera por fera (0–1440) |
| `domador.segundosEntreUsos` | `10` | Espera entre usos (0–600) |
| `domador.curar` | `true` | Cura a fera |
| `lanterna.ligado` | `true` | Liga a Lanterna do Reino |
| `lanterna.item` | `ImperiumTale_Reliquia_Lanterna` | Id do item da lanterna acesa |
| `lanterna.itemApagada` | `ImperiumTale_Reliquia_Lanterna_Apagada` | Id do item da lanterna apagada |
| `permitirTestes` | `false` | Libera `/reliquiasadm teste` e `testeop` (só para testar; deixe `false`) |

Os ids `ImperiumTale_Reliquia_*` são os itens que vêm no jar; não troque, senão as relíquias já entregues deixam de ser reconhecidas.

Dados: `mods/ImperiumHub_ImperiumReliquias/dados/reliquias.json` (relíquias por jogador) e `dados/colocados.bin` (madeira colocada por jogadores).
Recarregar: `/reliquiasadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
O ImperiumReliquias registra a sua classe de config no painel do ImperiumCore. Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pela faixa da classe de config e pelo `normalizar()`, o arquivo anterior vira `.bak`, o plugin recarrega na hora (se a recarga falhar, o arquivo anterior volta) e a troca vai para a auditoria. A opção `permissao` mexe com acesso e só pode ser trocada por quem também tem `imperiumcore.config.comandos`; a trava de testes `permitirTestes` não aparece na tela.

As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree imperiumreliquias`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/reliquiasadm recarregar` (o plugin funciona igual e só avisa no log que a tela não está disponível).

## Banco de dados (opcional)
O ImperiumReliquias funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos locais (JSON e o binário dos blocos colocados); a auditoria fica no diário local do ImperiumCore. Todas as funções funcionam.
- **Com banco MariaDB/MySQL:** o plugin copia (espelha) os dados de cada jogador (séries entregues, recuperações e contadores, tipo `jogador`) para a tabela `reliquias_espelho` — útil para sites, painéis e backup. O **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do banco. Só o que mudou é gravado; o que sumiu do arquivo é apagado do banco. Banco fora: o jogo segue e a pendência é reenviada sozinha quando o banco volta.

O espelho **só liga** se existir o arquivo `mods/ImperiumHub_ImperiumCore/espelho.json` com os dados da conexão (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Sem esse arquivo, fica só no disco. O plugin não cria a tabela: crie-a no seu banco com este esquema:

```sql
CREATE TABLE IF NOT EXISTS reliquias_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Para desligar: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para o painel de configurações). Itens, ícones e texturas vão dentro do jar.

**Integra com (opcional — funciona sem)**
- **RPGLeveling** — fonte do XP do Cristal do Saber. Sem ele, o Cristal fica parado (o log da partida avisa).
- **Alec's Tamework!** — feras do Amuleto do Domador. Sem ele, o Amuleto só avisa.
- **ImperiumEssentials 1.4.2+** — aparece no Menu do Reino (categoria Personagem; a parte de admin em Equipe) e a tela ganha **Voltar ao menu**.
- **SimpleClaims** (ou qualquer proteção que cancele a quebra de bloco) — o Machado respeita a proteção bloco a bloco.
- **EssentialsPlus** — jogadores invisíveis (`/vanish`) não aparecem nas listas de escolha nem nas sugestões de nick para quem não tem `imperium.ver-invisiveis` (detectado na hora; não é declarado no manifest).
- **LuckPerms** — declarado só para ordem de carga; para dar `imperiumreliquias.usar` ao grupo VIP. Com o Core 1.4+, os nós aparecem no `/lp tree` e no editor web.

**Recomendados**
- **ImperiumVip** — as relíquias foram pensadas como vantagem do Passe VIP.
- **ImperiumForja** — outro sistema de itens especiais que combina com as relíquias.

## Não use junto com

Nenhum conflito conhecido com mods de terceiros até esta versão. Achou um? Abra uma issue no GitHub.

## Instalação
1. Pare o servidor.
2. Coloque o jar do ImperiumCore (1.3.3+) e o do ImperiumReliquias em `mods/`.
3. (Opcional) Instale RPGLeveling e Alec's Tamework!.
4. Suba o servidor (a pasta `mods/ImperiumHub_ImperiumReliquias/` é criada com o `config.json`).
5. Dê `imperiumreliquias.usar` ao grupo VIP e `imperiumreliquias.admin` à equipe; ajuste o `fusoHorario`.
6. Rode `/reliquiasadm recarregar`.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` vem completo. Cada jogador vê telas e mensagens de chat no idioma do próprio jogo, escolhido pelo ImperiumCore (pt → pt-BR, en → en-US, outro idioma que tenha arquivo em `idiomas/` → ele; senão o padrão do servidor). Chave que faltar cai no padrão. Para traduzir para outro idioma:
1. `/imperiumcore idioma exportar ImperiumReliquias` → grava `idiomas/_modelo.lang` com todas as chaves;
2. copie para `mods/ImperiumHub_ImperiumReliquias/idiomas/<codigo>.lang` (ex.: `es-ES.lang`) e traduza depois do `=`, mantendo os `{{marcadores}}` e os códigos de cor `&`;
3. `/imperiumcore idioma conferir ImperiumReliquias <codigo>` (chaves faltando/sobrando, marcadores diferentes) e reinicie.

As descrições dos comandos no `/help` vêm de dentro do jar e só existem em pt-BR e en-US. As respostas da equipe (`/reliquiasadm status`, `recarregar`, `teste` e a aba Admin) saem no idioma de quem pede; o log técnico fica em português. O nome "Relíquia de <nick>" gravado no item segue o idioma padrão do servidor (o Hytale guarda o texto no item).

## Auditoria e logs
As relíquias gravam na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes e, se houver banco, cópia nele; consulta em `/auditoria`, Menu do Reino › Equipe):
- `item.reliquia.entregar` (1ª entrega), `item.reliquia.recuperar` (o jogador) e `item.reliquia.dar-admin` (a equipe) — quem, para quem, relíquia, série, item, quantidade, id da operação e o motivo de cada recusa (sem permissão, espera, modo seguro, pedido em conferência, offline…).
- `item.reliquia.antiga-removida` (cópia de série velha que se desfez, com a marca de origem), `item.reliquia.lanterna` (acendeu, apagou sem permissão, apagou na mão de outro), `item.reliquia.colocar` (tentativa de pôr relíquia no chão — recusada, com a posição).
- `bloco.reliquia.machado` — cada árvore derrubada pelo Machado do Rei: mundo e posição do golpe, espécie, blocos, troncos entregues por item, blocos barrados por proteção, replantio; recusas (relíquia de outro, cópia antiga, sem permissão, modo seguro).
- `xp.reliquia.cristal` — XP do RPG dado pelo Cristal do Saber, **somado** por jogador a cada 10 minutos, ao sair e ao desligar (com o total do dia); recusa do RPGLeveling registrada na hora.
- `fera.reliquia.domador` — fera cuidada pelo Amuleto (id da fera, nome, resultado, se curou).
- `admin.painel`, `admin.status`, `admin.recarregar`, `admin.ver`, `admin.liberar` (com a espera antiga), `admin.teste`, `admin.teste-operacao` e a retomada depois de uma queda.

**Nada entregue em dobro.** Cada entrega de relíquia e cada entrega de troncos do Machado é uma **operação única** do Core, com o número e o pedido gravados no `reliquias.json` por troca atômica **antes** da reserva. Só um pedido por relíquia de cada vez: clique duplo, dois admins, a entrega automática junto com o Recuperar ou reinício no meio → "pedido já em conferência" / "já registrado". A relíquia entregue leva uma **marca de origem** invisível com o id da operação. Desfechos: entregue → concluída; jogador saiu antes de começar → desfeita (nada saiu); erro do inventário ou tempo estourado → **pendente para a equipe** em `/auditoria` › Operações, nunca repetida nem desfeita sozinha. Retomada depois de queda: com a prova gravada → concluída; sem a prova → pendente para a equipe. Pedidos da equipe usam um id derivado só do pedido, com janela contra clique duplo.

**Modo seguro.** Se o diário da auditoria parar de gravar, nada que cria valor acontece: nenhuma relíquia é entregue (automática, Recuperar ou da equipe), o Machado do Rei vira um machado comum (a árvore não cai) e o Cristal não dá XP — com aviso no idioma do jogador. Lanterna, cópias antigas, Amuleto, telas e consultas continuam.

**Log técnico.** Avisos e erros vão para `mods/ImperiumHub_ImperiumCore/logs/ImperiumReliquias/AAAA-MM-DD.jsonl` com o id da operação como correlação; falhas tratadas nunca são engolidas. O botão de tela é registrado como o admin que o apertou; o console só aparece quando foi o console.

**Limites honestos:** o XP do Cristal não é operação única (é contínuo): o teto diário e o total ficam no `reliquias.json`, e a auditoria recebe a soma a cada 10 min (uma queda pode perder no máximo a soma ainda não registrada — o XP em si já foi dado). Troncos de uma árvore já derrubada cuja entrega foi recusada (modo seguro que começou no meio, jogador que saiu) se perdem — nunca se duplicam — e ficam registrados. Itens entregues no inventário são salvos na hora; itens no chão dependem do salvamento do mundo (10 s).

## Perguntas frequentes
**Perdi minha relíquia.** Use `/reliquias` → Recuperar (ou `/reliquias recuperar <tipo>`), uma vez a cada 24 h por relíquia; a antiga some.

**O machado deixou blocos de pé.** Eram de terreno protegido ou madeira colocada por jogador — o machado não mexe nesses.

**O machado derrubou uma casa de madeira antiga.** O registro de madeira colocada começa quando o plugin é instalado; o que foi construído antes não está nele. A proteção de terrenos (ex.: SimpleClaims) continua valendo bloco a bloco — proteja as construções antigas com ela.

**O cristal parou de dar XP.** Você bateu o teto do dia ou ficou parado mais de 5 minutos (ou o RPGLeveling não está instalado).

**A lanterna apagou.** Sua permissão acabou (ou a lanterna é de outro jogador). Ela acende de novo quando a permissão volta.

**Se eu tirar o plugin?** Os itens viram "item desconhecido" no inventário de quem tem.

## Histórico de versões
- **1.2.5** (23/12/2026) — moeda do ImperiumCore 1.4.4 (sem "R$" fixo no código).
- **1.2.4** (23/12/2026) — versão de publicação (sem mudança de funcionamento).
- **1.2.3** (23/12/2026) — respostas da equipe (`status`, `recarregar`, `teste` e aba Admin) no idioma de quem pede (pt-BR/en-US).
- **1.2.2** (23/12/2026) — opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- **1.2.1** (23/12/2026) — revisão de segurança: pedidos da equipe sem duplicar, ator real do botão de tela, desfeita só com prova.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore 1.3, operação única com marca de origem em toda entrega, modo seguro, idioma de cada jogador e log técnico.
- **1.1.0** (23/12/2026) — telas no molde padrão, painel de ADM em tela, entrada no Menu do Reino, escolha de jogador numa lista.
- **1.0.2** (22/12/2026) — espelho opcional dos dados em banco MariaDB/MySQL.
- **1.0.0** (22/12/2026) — primeira versão: Machado do Rei, Cristal do Saber, Amuleto do Domador e Lanterna do Reino.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.md) | Migrado: agora vem dentro do ImperiumPortal. |
| <img src="../ImperiumForja/icone.png" alt="" width="32"> | [ImperiumForja](../ImperiumForja/README.md) | Ferramentas e armas que sobem de nível com o uso. |
| <img src="../ImperiumFrascos/icone.png" alt="" width="32"> | [ImperiumFrascos](../ImperiumFrascos/README.md) | Guarda e transfere XP entre habilidades (MMOSkillTree). |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.md) | VIP com prazo (LuckPerms). |
