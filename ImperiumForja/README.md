![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumForja-1.2.3)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumforja)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumForja — ferramentas e armas que sobem de nível com o uso (Maestria)

> Versão 1.2.3 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz

Na Forja do Reino, toda **ferramenta ou arma com durabilidade ganha Maestria com o uso**. Quebrar blocos (minérios valem mais), acertar golpes e derrotar criaturas (elites e chefes valem mais) dá XP ao item.

Cada nível dá **bônus**: ferramentas quebram mais rápido, armas causam mais dano, e as duas ganham chance de **não gastar durabilidade**. Nos **marcos**, o item **sobe de raridade** (a moldura no inventário muda), ganha um **título** no nome ("Aprendiz", "Mestre", "Relíquia Lendária"…) e o dono recebe um **prêmio** (com teto diário).

O nível fica **gravado no próprio item**: trocar de mão, guardar no baú, jogar no chão ou dar para outro jogador leva a Maestria junto. Blocos colocados por jogadores não dão XP, e há um teto de XP por minuto contra macros e fazendas.

## Recursos

- XP por bloco quebrado (tabela por expressão regular), por golpe de arma e por criatura derrotada (tabela por papel da criatura).
- Curva de XP configurável até o nível 50 (~56 mil XP), nível máximo ajustável até 200.
- Bônus por nível: velocidade de quebra, dano e chance de poupar durabilidade (com teto).
- Títulos e raridades por nível (só sobe a raridade, nunca rebaixa um item que já nasceu raro).
- Prêmios nos marcos (dinheiro e chaves) com tetos por jogador e por servidor por dia; anúncio opcional.
- Prêmio pago **uma vez só** por jogador, tipo de item e marco — nem depois de uma queda do servidor.
- Nível no nome do item (itens com nome próprio de outro mod mantêm o nome).
- Linhas da Forja na descrição do item com a DynamicTooltipsLib.
- Convive com o SimpleEnchantments (os bônus se somam; dados separados no item).
- Anti-macro: blocos colocados por jogador não valem; teto de XP por minuto; mundos sem XP.
- Itens excluídos por padrão: munição, bombas e arremessáveis.
- Telas para o jogador e para a equipe, nos idiomas pt-BR e en-US (cada um vê no idioma do próprio jogo).

## Telas

- **Forja do Reino** — `/forja` (ou `/maestria`); no Menu do Reino: **Personagem e evolução › Forja do Reino**. Mostra a Maestria do item da mão (nível, XP, bônus, próximo marco) e o botão **Ler o item da mão** para ver outro.
- **Forja (admin)** — `/forjaadm`; no Menu do Reino: **Equipe › Forja (admin)** (permissão `imperiumforja.admin`). Estado do dia, recarregar e, no item que um jogador online está segurando (escolhido numa lista), definir nível ou somar XP — com confirmação.

As telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. Ação que mexe no item de outro jogador pede **confirmação** na própria tela, e a confirmação executa exatamente o que mostrou. A tela nunca libera mais que o comando.

## Comandos

### Jogadores

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/forja` (`/maestria`) | `/forja` | Abre a tela da Maestria do item da mão | livre | Tela |
| `/forja info` | `/forja info` | Maestria do item da mão em texto: nível, XP, bônus e próximo marco | livre | Chat |

### Administração

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/forjaadm` | `/forjaadm` | Abre a tela de administração | `imperiumforja.admin` | Tela |
| `/forjaadm status` | `/forjaadm status` | Níveis subidos hoje, tetos, curva, bônus e estado da economia | `imperiumforja.admin` | Chat |
| `/forjaadm recarregar` | `/forjaadm recarregar` | Relê o `config.json` e os textos | `imperiumforja.admin` | Chat |
| `/forjaadm nivel` | `/forjaadm nivel <nick> <nível>` | Põe o item da mão de um jogador online num nível (Tab sugere os nicks) | `imperiumforja.admin` | Chat |
| `/forjaadm xp` | `/forjaadm xp <nick> <xp>` | Soma XP ao item da mão de um jogador online (passa pelos marcos); para baixar, use `/forjaadm nivel` | `imperiumforja.admin` | Chat |
| `/forjaadm testepremio` | `/forjaadm testepremio <nick> <nível>` | Só para teste: paga o prêmio do marco pelo caminho real (exige `permitirTestes: true`) | `imperiumforja.admin` | Chat |

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumforja.admin` | Administradores | `/forjaadm` (tela e subcomandos) e a opção "Forja (admin)" no Menu do Reino |

Os comandos de jogador (`/forja`, `/forja info`) são livres.

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumForja/config.json` (criado no primeiro início). Recarregar: `/forjaadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor para os textos do plugin |
| `prefixo` | `&8[&6Forja&8] &r` | Prefixo das mensagens no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso usado para virar o dia dos tetos diários — ajuste ao seu servidor |
| `nivelMax` | `50` | Nível máximo (1 a 200) |
| `curvaBase` | `40` | XP do nível n ao n+1 = base + linear·n + quadrático·n² |
| `curvaLinear` | `12` | Termo linear da curva |
| `curvaQuadratico` | `0.9` | Termo quadrático da curva |
| `xpBlocos` | minérios raros 12, minérios médios 7, outros minérios 4, gemas/cristais 6, troncos 2, terra/entulho/plantas 0,5 | Regex do id do bloco → XP (a 1ª que casar vale) |
| `xpBlocoPadrao` | `1` | XP de bloco sem regra |
| `xpGolpe` | `1` | XP por golpe de arma que gastou durabilidade |
| `xpAbate` | `8` | XP por criatura derrotada (jogador não conta) |
| `xpAbatePapeis` | chefes 120, elites/golens 35, bichos pequenos 1 | Regex do papel da criatura → XP |
| `xpMaxPorMinuto` | `260` | Teto de XP por jogador por minuto |
| `bonus.velocidadePorNivel` | `0.012` | +1,2% de velocidade de quebra por nível (ferramentas) |
| `bonus.danoPorNivel` | `0.008` | +0,8% de dano por nível (armas) |
| `bonus.pouparPorNivel` | `0.006` | Chance por nível de não gastar durabilidade |
| `bonus.pouparMax` | `0.30` | Teto da chance de poupar durabilidade (30%) |
| `titulos` | 1 Aprendiz · 10 Artesão · 20 Oficial · 30 Mestre · 40 Grão-Mestre · 50 Relíquia Lendária | Título por nível (vale o maior nível ≤ ao do item) |
| `raridades` | 10 Uncommon · 20 Rare · 30 Epic · 45 Legendary | Raridade (ItemQuality do Hytale) por nível |
| `marcos` | 10: 1.000 · 20: 2.500 + chave `comum` · 30: 5.000 + `rara` · 40: 8.000 + `rara` · 50: 15.000 + `epica` | Prêmio por marco (`dinheiro`, `chaves` {caixa: qtd}, `anunciar`) |
| `limites.dinheiroJogadorDia` | `25000` | Teto de dinheiro de prêmio por jogador por dia |
| `limites.dinheiroServidorDia` | `200000` | Teto de dinheiro de prêmio do servidor por dia |
| `limites.chavesJogadorDia` | `3` | Teto de chaves por jogador por dia |
| `limites.chavesServidorDia` | `30` | Teto de chaves do servidor por dia |
| `excluir` | munição, bombas, arremessáveis | Regex de ids de itens que nunca entram |
| `nivelNoNome` | `true` | Mostra o nível no nome do item |
| `comandoDinheiro` | `money add {uuid} {valor}` | Comando de console que paga o dinheiro (o `op=` da operação única é posto sozinho) |
| `comandoChave` | `lootbox givekey {nick} {caixa} {qtd}` | Comando de console que dá a chave (com `{nick}`, só roda com o jogador online) |
| `segundosPorComando` | `10` | Tempo máximo de cada comando de prêmio |
| `permitirTestes` | `false` | Libera `/forjaadm testepremio` (só para teste) |
| `mundosSemXp` | `minijogos.*` | Regex de nomes de mundo onde a Forja não dá XP — troque pelos nomes dos seus mundos de minijogo |

**Prêmios do seu servidor:** os nomes de caixa `comum`, `rara` e `epica` são exemplos — troque pelos nomes das caixas do seu Better LootBox (ou outro mod de chaves, mudando `comandoChave`), ou deixe `chaves` vazio. Sem economia compatível, deixe `dinheiro: 0` nos marcos.

Dados: o nível fica no próprio item; `dados/limites.json` (tetos do dia), `dados/jogadores/<uuid>.json` (prova dos prêmios pagos) e `forja.log` (texto legível).

## Painel de configurações (ImperiumCore 1.4+)

Com o ImperiumCore 1.4 ou mais novo, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pela faixa da classe de config, o arquivo anterior vira `.bak`, o plugin é recarregado na hora e a troca vai para a auditoria. Estruturas (tabelas de XP, títulos, raridades, marcos) aparecem só para leitura — edite-as no arquivo. Opções que rodam comando de console (`comandoDinheiro`, `comandoChave`) só mudam com `imperiumcore.config.comandos`.

A permissão `imperiumforja.admin` aparece no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edita-se o `config.json` e usa-se `/forjaadm recarregar`.

## Banco de dados (opcional)

A Forja funciona nos dois modos:

- **Sem banco (padrão de fábrica):** tudo fica no item e nos arquivos da pasta do plugin. Todas as funções funcionam — XP, bônus, prêmios, telas e auditoria.
- **Com banco MariaDB/MySQL:** o ImperiumCore copia (espelha) os dados da Forja para a tabela `forja_espelho` — útil para mostrar em um site ou painel. O arquivo continua sendo a fonte da verdade: o jogo nunca depende do banco. O que vai: `jogador_dia` (dinheiro/chaves do dia por jogador) e `limites` (teto do servidor). Só o que mudou é gravado, numa thread própria; banco fora do ar = a pendência fica guardada e é reenviada sozinha quando ele volta.

O espelho só liga se existir `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true` e o bloco `banco` (endereço, porta, base, usuário e senha do **seu** banco). Sem esse arquivo, fica só no disco (uma linha no log). Para desligar, `"ligado": false` ou apague o arquivo. O plugin não cria a tabela sozinho; crie no seu banco:

```sql
CREATE TABLE IF NOT EXISTS forja_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), testado na 0.8.3 · Java 25.
- **ImperiumCore 1.3.3+** (1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — com ele, aparece no Menu do Reino (categoria Personagem e evolução; a da equipe em Equipe) e as telas ganham **Voltar ao menu**. É também a economia que paga os prêmios em dinheiro (`money add … op=`, que nunca credita duas vezes); sem ele, os prêmios em dinheiro ficam guardados, nunca pagos em dobro.
- **DynamicTooltipsLib** — linhas da Forja (nível, XP, bônus) na descrição do item.
- **SimpleEnchantments** — encantamentos e Maestria se somam no mesmo item.
- **Better LootBox** — chaves de caixa como prêmio de marco (`lootbox givekey`).
- **EssentialsPlus** — jogador invisível (`/vanish`) não aparece nas listas e sugestões de nick da equipe.
- **LuckPerms** — gerencia a permissão `imperiumforja.admin`.

**Recomendados**
- **ImperiumSorte** e **ImperiumTesouros** — mais motivos para minerar e explorar com a ferramenta que sobe de nível.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| LevelTools | Substitui | Faz a mesma coisa (ferramenta que sobe de nível com o uso). Os dois juntos dão nível e bônus à mesma ferramenta, com regras diferentes; no LevelTools, subir de nível repara a ferramenta inteira, o que a deixa praticamente eterna. Na nossa leitura, ele nem carregava no Hytale 0.8.3. | Remova o LevelTools. Não há migrador: os níveis dele não passam para a Forja. |
| Socket Reforge | Conflito | O refino dele pode quebrar o item (30% de chance na configuração lida). Num servidor com a Forja, isso destrói uma ferramenta que levou muito tempo para subir de nível. | Configure o Socket Reforge para não quebrar o item no refino, ou avise os jogadores do risco. |
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: os prêmios em dinheiro ficam guardados. Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

## Instalação

1. Pare o servidor.
2. Copie `ImperiumCore` (1.3.3+) e `ImperiumForja-1.2.2.jar` para a pasta `mods/`.
3. (Opcional) Instale ImperiumEssentials (Menu do Reino e economia), DynamicTooltipsLib e Better LootBox.
4. Suba o servidor; o `config.json` é criado.
5. Ajuste XP, bônus, prêmios (nomes das caixas, valores ou nada) e `mundosSemXp`, e use `/forjaadm recarregar`.

## Como traduzir

Os textos ficam em `mods/ImperiumHub_ImperiumForja/idiomas/` (`pt-BR.lang` padrão, `en-US.lang` completo). Cada jogador vê telas e mensagens no idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor). Para outro idioma, crie `idiomas/<código>.lang` (ex.: `es-ES.lang`) com as mesmas chaves — sem recompilar; chave que faltar cai no padrão. Com o ImperiumCore, `/imperiumcore idioma exportar` gera o arquivo modelo e `/imperiumcore idioma conferir` aponta chaves faltando ou sobrando. Depois, `/forjaadm recarregar`. Os títulos de nível vêm do `config.json` e não mudam por jogador.

## Auditoria e logs

A Forja grava na **auditoria central do ImperiumCore** (consulta em `/auditoria` ou Menu do Reino › Equipe):
- `forja.nivel.subir` — item que subiu de nível pelo uso: item, espaço, XP ganho, nível/XP antes e depois. O item melhorado troca o original no mesmo espaço numa única operação do inventário: nunca existem os dois.
- `dinheiro.forja.marco` — prêmio de marco: valor, chaves, item, nível e desfecho (entregue, repetido, pendente, parcial, guardado ou recusado com o motivo).
- `forja.uso.resumo` — XP do uso somado por jogador a cada 5 minutos.
- `admin.forja.*` — ações da equipe (nível, XP, recarregar, status, painel, teste), com antes/depois do item.

**Nada pago em dobro:** cada prêmio é uma operação única com id fixo por jogador, tipo de item e marco; a prova fica em `dados/jogadores/<uuid>.json`. Se o servidor cair no meio de um pagamento, a operação aparece como pendente para a equipe em `/auditoria` › Operações. Com o diário da auditoria parado (modo seguro), os prêmios ficam guardados e são pagos depois com o mesmo id.

**Log técnico:** avisos e erros vão para `mods/ImperiumHub_ImperiumCore/logs/ImperiumForja/AAAA-MM-DD.jsonl`, com o id da operação para ligar o erro ao que o jogador fez.

## Perguntas frequentes

**Se eu der minha picareta para outro jogador, o nível vai junto?** Sim. O nível fica gravado no item. O prêmio de um marco, porém, é pago uma vez só por jogador e tipo de item.

**Colocar e quebrar o mesmo bloco sobe a ferramenta?** Não. Blocos colocados por jogadores não dão XP, e há um teto de XP por minuto.

**Funciona junto com encantamentos?** Sim, com o SimpleEnchantments os bônus se somam.

**Por que minhas flechas não ganham nível?** Munição, bombas e arremessáveis ficam de fora (lista `excluir`).

**Um item raro pode cair de raridade?** Não. A Forja só sobe a raridade.

**O prêmio em dinheiro não chegou.** Confira `/forjaadm status`: sem uma economia compatível (ImperiumEssentials 1.4.2+), o prêmio fica guardado e é pago quando ela estiver disponível. Os tetos diários também podem ter sido atingidos.

## Histórico de versões

- **1.2.3** (23/12/2026) — moeda do servidor pelo ImperiumCore 1.4.4+ (antes "R$" fixo, também no detalhe do prêmio de marco).
- **1.2.2** (23/12/2026) — aviso de licença (`LICENSE.txt`, pt/en) dentro do jar; nada muda no jogo.
- **1.2.1** — opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- **1.2.0** — auditoria central (subida de nível, prêmios, ações da equipe), prêmio de marco como operação única com retomada segura, modo seguro, economia ImperiumEssentials 1.4.2+, idioma por jogador e log técnico.
- **1.1.0** — telas no molde padrão (jogador e equipe), opções no Menu do Reino, textos em pt-BR e en-US, escolha do jogador numa lista e sugestão de nicks.
- **1.0.1** — cópia opcional dos dados em banco MariaDB/MySQL (espelho do ImperiumCore).
- **1.0.0** — primeira versão: Maestria no item, bônus, títulos, raridades e prêmios nos marcos.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumFrascos/icone.png" alt="" width="32"> | [ImperiumFrascos](../ImperiumFrascos/README.md) | Guarda e transfere XP entre habilidades (MMOSkillTree). |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.md) | Baú que vende sozinho pelo preço da loja. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.md) | Itens VIP especiais presos ao dono. |
