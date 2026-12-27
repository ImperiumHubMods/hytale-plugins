![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumFrascos-1.2.5)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumfrascos)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumFrascos — frascos de experiência para o MMOSkillTree

> Versão 1.2.5 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O Hytale não tem uma barra de XP "gastável". O ImperiumFrascos usa o XP de cada habilidade do mod **MMOSkillTree** (Mineração, Espadas, Ferraria, Construção…) e deixa o jogador **guardar XP de uma habilidade num frasco e despejar em outra**. Quem subiu Construção sem querer, por exemplo, pode levar parte disso para Espadas.

Para não virar atalho, há regras: parte do XP evapora ao encher, encher custa dinheiro, o frasco tem capacidade máxima, há limite por dia e nada passa do nível máximo da habilidade de destino.

Toda operação mostra uma **prévia completa** (XP que sai e entra, nível antes e depois, evaporação, custo e saldo) e só acontece depois da confirmação. Nada é cobrado sem você confirmar, e se o mod recusar a mudança de XP o dinheiro é devolvido.

## Recursos
- Tela própria: lista de habilidades com nível e XP, botões de Encher/Despejar, quantidades rápidas ou valor digitado, prévia e confirmação.
- Quantidade em XP (`5000`), porcentagem (`25%`), níveis (`3n`) ou `tudo`.
- Habilidade pelo nome exibido ou pelo id do mod (`mineracao`, `MINING`).
- Evaporação, custo fixo + por mil XP, custo para despejar, capacidade, limite diário e nível mínimo que fica — tudo configurável.
- Frasco maior para quem tem uma permissão (ex.: VIP).
- Respeita o teto de nível por permissão do MMOSkillTree; prêmios de nível não se repetem.
- Painel de administração em tela: estado, recarregar, ver o frasco de um jogador e dar/tirar XP.
- Operação única com auditoria: clique duplo, dois admins ou queda do servidor nunca entregam em dobro.

## Telas
- **Frascos de Experiência** (`/frascos`, ou Menu do Reino › Personagem › Frascos de Experiência): habilidades com nível/XP e **Encher/Despejar** → quantidade (atalhos ou valor digitado) → prévia → **Confirmar** (quadro de confirmação; o dinheiro só sai no Sim).
- **Frascos (admin)** (`/frascosadm`, ou Menu do Reino › Equipe › Frascos (admin), com `imperiumfrascos.admin`): estado, recarregar, ver o frasco de um jogador e dar/tirar XP (com confirmação). O jogador é escolhido numa lista dos que estão online.

Todas as telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. Ação que gasta dinheiro ou mexe em outro jogador pede **confirmação** na própria tela, e a confirmação executa exatamente o que mostrou. A tela usa o idioma do jogo de quem vê. As permissões são as mesmas dos comandos — a tela nunca libera mais. O console continua recebendo texto.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/frascos` | `/frascos` | Abre a tela dos frascos | livre | Tela |
| `/frascos ver` | `/frascos ver` | Mostra XP no frasco, capacidade e quanto já encheu hoje | livre | Chat |
| `/frascos encher` | `/frascos encher <habilidade> <quantidade>` | Prévia de tirar XP da habilidade para o frasco | livre | Chat |
| `/frascos despejar` | `/frascos despejar <habilidade> <quantidade>` | Prévia de passar XP do frasco para a habilidade | livre | Chat |
| `/frascos confirmar` | `/frascos confirmar` | Confirma a prévia pendente | livre | Chat |
| `/frascos cancelar` | `/frascos cancelar` | Cancela a prévia pendente | livre | Chat |

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/frascosadm` | `/frascosadm` | Abre a aba Admin da tela | `imperiumfrascos.admin` | Tela |
| `/frascosadm status` | `/frascosadm status` | Resumo (MMOSkillTree, economia, regras) | `imperiumfrascos.admin` | Chat |
| `/frascosadm recarregar` | `/frascosadm recarregar` | Relê config e idiomas | `imperiumfrascos.admin` | Chat |
| `/frascosadm ver` | `/frascosadm ver <nick>` | Frasco de um jogador (XP, hoje, totais, operações) | `imperiumfrascos.admin` | Chat |
| `/frascosadm dar` | `/frascosadm dar <nick> <xp>` | Põe XP no frasco do jogador | `imperiumfrascos.admin` | Chat |
| `/frascosadm tirar` | `/frascosadm tirar <nick> <xp>` | Tira XP do frasco do jogador | `imperiumfrascos.admin` | Chat |

Pelo console, `/frascos` mostra o resumo. Em `ver`, `dar` e `tirar`, `<nick>` também aceita o UUID do jogador, e o Tab sugere os nicks online.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumfrascos.admin` | Administração | `/frascosadm` (tela e todos os subcomandos) e a entrada Frascos (admin) no Menu do Reino |
| `imperiumfrascos.capacidade.vip` | VIP | Usa `capacidadeVip` em vez de `capacidade` (o nome do nó pode ser trocado em `permissaoCapacidadeVip`) |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (vanish do EssentialsPlus) nas listas de escolha e nas sugestões de nick |

Os comandos de jogador (`/frascos …`) são livres para todos.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumFrascos/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor para as mensagens |
| `prefixo` | `&8[&bFrascos&8] &r` | Prefixo no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso usado para virar o limite diário (troque para o fuso do seu servidor) |
| `evaporacao` | `0.20` | Fração que evapora ao encher (0–0,9) |
| `custoFixo` | `500` | Custo fixo para encher |
| `custoPorMilXp` | `2` | Custo extra por mil XP retirado |
| `custoDespejar` | `0` | Custo para despejar (0 = grátis) |
| `capacidade` | `2000000` | XP máximo no frasco (mínimo 1.000) |
| `permissaoCapacidadeVip` | `imperiumfrascos.capacidade.vip` | Permissão do frasco maior |
| `capacidadeVip` | `5000000` | Capacidade com a permissão acima (nunca menor que `capacidade`) |
| `limiteEncherDia` | `1000000` | XP que cada jogador pode tirar por dia (0 = sem limite) |
| `nivelMinimoQueFica` | `1` | A habilidade nunca desce abaixo deste nível |
| `minimoXp` | `100` | Mínimo de XP por operação |
| `bloqueadas` | `[]` | Ids de habilidades que não podem usar o frasco |
| `segundosConfirmar` | `30` | Prazo da confirmação (5–300) |
| `nomes` | 25 habilidades (`MINING` → `Mineração`…) | Nome exibido de cada id do MMOSkillTree |

Com custo zero (`custoFixo`, `custoPorMilXp` e `custoDespejar` em 0) o plugin não precisa de economia.

Dados: `mods/ImperiumHub_ImperiumFrascos/dados/frascos.json` (com cópia `.bak`; se ficar ilegível, os frascos são bloqueados e nada é sobrescrito) e `frascos.log` (diário em texto).
Recarregar: `/frascosadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
O ImperiumFrascos registra a sua classe de config no painel do ImperiumCore. Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pela faixa da classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e a troca vai para a auditoria. A opção `permissaoCapacidadeVip` mexe com acesso e só pode ser trocada por quem também tem `imperiumcore.config.comandos`; a lista `nomes` aparece só para leitura.

As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree imperiumfrascos`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/frascosadm recarregar` (o plugin funciona igual e só avisa no log que a tela não está disponível).

## Banco de dados (opcional)
O ImperiumFrascos funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos JSON na pasta do plugin; a auditoria fica no diário local do ImperiumCore. Todas as funções funcionam.
- **Com banco MariaDB/MySQL:** o plugin copia (espelha) os frascos de cada jogador (XP guardado e contadores, tipo `frasco`) para a tabela `frascos_espelho` — útil para sites, painéis e backup. O **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do banco. Só o que mudou é gravado; o que sumiu do arquivo é apagado do banco. Banco fora: o jogo segue e a pendência é reenviada sozinha quando o banco volta.

O espelho **só liga** se existir o arquivo `mods/ImperiumHub_ImperiumCore/espelho.json` com os dados da conexão (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Sem esse arquivo, fica só no disco; `"ligado": false` desliga. O log da partida diz se o espelho ligou. O plugin não cria a tabela sozinho; crie no seu banco:

```sql
CREATE TABLE IF NOT EXISTS frascos_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para o painel de configurações).
- **MMOSkillTree** — declarado como opcional no manifest, mas sem ele o plugin liga, avisa no log e os frascos ficam indisponíveis: na prática é necessário.

**Integra com (opcional — funciona sem)**
- **VaultUnlocked** (com um plugin de economia) — cobra o custo de encher/despejar. Sem ele, operações com custo são recusadas; com custo zero, tudo funciona.
- **ImperiumEssentials 1.4.2+** — aparece no Menu do Reino (categoria Personagem; a parte de admin em Equipe) e a tela ganha **Voltar ao menu**. Sendo ele a economia (1.4.3+), as recusas de cobrança vêm com motivo e são separadas das respostas incertas.
- **EssentialsPlus** — jogadores invisíveis (`/vanish`) não aparecem nas listas de escolha nem nas sugestões de nick para quem não tem `imperium.ver-invisiveis`. Não é chamado para mais nada.
- **LuckPerms** — declarado só para ordem de carga; as permissões funcionam com qualquer sistema de permissões. Com o Core 1.4+, os nós aparecem no `/lp tree` e no editor web.

**Recomendados**
- **ImperiumForja** e **ImperiumRankup** — outras formas de progressão que combinam com o XP por habilidade.
- **ImperiumVip** — para dar `imperiumfrascos.capacidade.vip` como vantagem do VIP.

## Não use junto com

Nenhum conflito conhecido com mods de terceiros até esta versão. Achou um? Abra uma issue no GitHub.

## Instalação
1. Pare o servidor.
2. Coloque em `mods/` os jars do ImperiumCore (1.3.3+), do MMOSkillTree, do VaultUnlocked com um plugin de economia (se for cobrar) e do ImperiumFrascos.
3. Suba o servidor (a pasta `mods/ImperiumHub_ImperiumFrascos/` é criada com o `config.json`).
4. Ajuste custos, capacidade, limite e `fusoHorario` no `config.json` (ou pela tela Configurações com o Core 1.4+).
5. Dê `imperiumfrascos.admin` à administração e, se quiser, `imperiumfrascos.capacidade.vip` ao VIP.
6. Rode `/frascosadm recarregar`.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` vem completo. Cada jogador vê telas e respostas dos comandos no idioma do próprio jogo, escolhido pelo ImperiumCore (pt → pt-BR, en → en-US, outro idioma que tenha arquivo em `idiomas/` → ele; senão o padrão do servidor). Chave que faltar cai no padrão. Para traduzir para outro idioma:
1. `/imperiumcore idioma exportar ImperiumFrascos` → grava `idiomas/_modelo.lang` com todas as chaves;
2. copie para `mods/ImperiumHub_ImperiumFrascos/idiomas/<codigo>.lang` (ex.: `es-ES.lang`) e traduza depois do `=`, mantendo os `{{marcadores}}` e os códigos de cor `&`;
3. `/imperiumcore idioma conferir ImperiumFrascos <codigo>` (chaves faltando/sobrando, marcadores diferentes) e reinicie.

As descrições dos comandos no `/help` vêm de dentro do jar e só existem em pt-BR e en-US. Os nomes das habilidades exibidos vêm da chave `nomes` do config.

## Auditoria e logs
Os frascos gravam na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes e, se houver banco, cópia nele; consulta em `/auditoria`, Menu do Reino › Equipe):
- `xp.frascos.encher` / `xp.frascos.despejar` — quem, onde (mundo e posição), habilidade, XP pedido e movido, custo, e o **antes e depois** do XP da habilidade, do frasco e da carteira; recusas com o motivo (modo seguro, pedido repetido, XP ou preço mudou, cobrança recusada, frasco cheio…). `xp.frascos.confirmar` recusado quando não há prévia aberta.
- `dinheiro.frascos.devolver` — cada estorno do custo quando o MMOSkillTree não aceitou mexer no XP (carteira antes/depois).
- `xp.frascos.admin.dar` / `xp.frascos.admin.tirar` — ajustes da equipe (quem, alvo, XP, frasco antes/depois); `admin.frascos.painel.abrir`, `admin.frascos.ver`, `admin.frascos.status`, `admin.frascos.recarregar`.
- Retomada depois de uma queda e arquivo de dados ilegível também são registrados.

**Nada em dobro.** Encher, despejar e dar XP pela equipe são **operações únicas** do Core, com id próprio gravado como pendente **antes** de mexer em qualquer coisa; o `frascos.json` é gravado na hora de cada operação, por troca atômica, junto com o id. No **despejar** o frasco é debitado e gravado **antes** de a habilidade receber o XP — uma queda no meio nunca deixa o XP nos dois lugares. Clique duplo, dois admins ou reinício → "pedido já registrado". Na volta de uma queda o plugin só conclui com prova no `frascos.json`; sem prova a operação fica **pendente para a equipe** em `/auditoria` › Operações — nunca concluída nem desfeita sozinha, nunca repetida.

**Economia em três estados.** Cada cobrança ou estorno pelo VaultUnlocked termina em OK, RECUSADO (com certeza nada mexeu: economia ausente, saldo insuficiente, valor inválido ou recusa com código `RECUSADO:` do ImperiumEssentials 1.4.3+) ou INCERTO (sem resposta clara). Resposta incerta nunca é contada como feita nem repetida: fica pendente para a equipe.

**Modo seguro.** Se o diário da auditoria parar de gravar, encher, despejar e dar XP pela equipe são recusados (com aviso no idioma do jogador); ver o frasco, prévias, tirar XP pela equipe, status e consultas continuam.

**Log técnico.** Avisos e erros vão para `mods/ImperiumHub_ImperiumCore/logs/ImperiumFrascos/AAAA-MM-DD.jsonl` com o id da operação como correlação; falhas tratadas nunca são engolidas. O `frascos.log` (texto simples) continua. O botão de tela é registrado como o admin que o apertou; o console só aparece quando foi o console.

**Limites honestos:**
- O XP das habilidades é do MMOSkillTree e fica nos dados do jogador, que o **Hytale grava no tempo dele**. Se o servidor cair depois de um "encher" e antes de o Hytale salvar o jogador, a habilidade pode voltar ao XP de antes enquanto o frasco já foi creditado (no despejar, o contrário). A auditoria guarda o antes/depois de cada operação para a equipe acertar à mão.
- O saldo da carteira é do provedor de economia — o plugin registra o que a carteira informou na hora.
- Prévias e cancelamentos não são registrados (não mudam nada).

## Perguntas frequentes
**Tirar e devolver XP repete os prêmios de nível?** Não. O MMOSkillTree marca os prêmios como recebidos.

**Posso despejar acima do nível máximo?** Não. O plugin calcula o teto efetivo (inclusive o teto por permissão) e só despeja o que cabe; a prévia avisa quando a quantidade foi reduzida.

**Fui cobrado e não recebi o XP?** A ordem é: confere de novo, cobra, mexe no XP; se o mod recusar, o dinheiro é devolvido. Se a economia não respondeu com clareza, a operação aparece pendente para a equipe em `/auditoria` › Operações.

**Aparece "economia indisponível".** Instale o VaultUnlocked com um plugin de economia, ou zere os custos.

**Aparece "frascos indisponíveis".** O MMOSkillTree não está instalado ou não carregou — confira o log da partida.

**Os valores aparecem com "R$".** O símbolo da moeda é fixo nesta versão.

**Como desinstalar sem perder XP dos jogadores?** O XP guardado fica em `frascos.json`; use `/frascosadm ver <nick>` para saber quanto cada um tem antes de tirar o jar.

## Histórico de versões
- **1.2.5** (23/12/2026) — moeda do servidor pelo ImperiumCore 1.4.4+ (antes "R$" fixo); `/frascosadm status` e `recarregar` no idioma de quem pede.
- **1.2.4** (23/12/2026) — aviso de licença (`LICENSE.txt`, pt/en) dentro do jar; nada muda no jogo.
- **1.2.3** (23/12/2026) — opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- **1.2.2** (23/12/2026) — economia em três estados: só a recusa com código (`RECUSADO:`) conta como "nada saiu"; o resto fica pendente para a equipe.
- **1.2.1** (23/12/2026) — revisão de segurança: cobranças e estornos incertos ficam pendentes, pedidos da equipe sem duplicar, ator real do botão de tela.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore 1.3, operação única, modo seguro, idioma de cada jogador, en-US completo, alvo por UUID e log técnico.
- **1.1.0** (23/12/2026) — telas no molde padrão, painel de ADM em tela, entrada no Menu do Reino, escolha de jogador numa lista.
- **1.0.1** (22/12/2026) — espelho opcional dos dados em banco MariaDB/MySQL.
- **1.0.0** (22/12/2026) — primeira versão: encher e despejar com prévia, custo, evaporação, capacidade e limite diário.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumForja/icone.png" alt="" width="32"> | [ImperiumForja](../ImperiumForja/README.md) | Ferramentas e armas que sobem de nível com o uso. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.md) | Itens VIP especiais presos ao dono. |
| <img src="../ImperiumSorte/icone.png" alt="" width="32"> | [ImperiumSorte](../ImperiumSorte/README.md) | Blocos da sorte. |
