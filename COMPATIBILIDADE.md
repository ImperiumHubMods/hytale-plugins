# Compatibilidade dos plugins ImperiumHub — obrigatórios, recomendados e "não use junto com"

> Gerado por `gerar-compatibilidade.py` (não editar à mão). Obrigatórios e recomendados saem do manifest de cada jar — é o
> que o servidor exige ao carregar. "Não use junto com" só traz casos com evidência (código, mods lidos, teste).

**Tipos:** **Conflito** — os dois juntos quebram ou duplicam algo · **Convive (automático)** — o nosso detecta o outro e se
ajusta sozinho · **Substitui** — o nosso faz o mesmo; remova o outro (com migrador quando houver).

## 1. Por plugin nosso

### ImperiumArmazem 1.2.4

- **Obrigatório para funcionar:** **ImperiumCore**, **SimpleClaims**
- **Recomendado (opcional, integra):** ImperiumEssentials, VaultUnlocked, EssentialsPlus, BetterShopAuction, LuckPerms, ImperiumVip
- **Não use junto com:** nenhum conflito conhecido.

### ImperiumAventura 1.2.5

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, ImperiumMissoes, ImperiumDiscord, RPG Leveling, LuckPerms, EssentialsPlus, Better LootBox
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| MajorDungeons | Conflito | O guardião `Cult_Knight_Miniboss` da masmorra é uma criatura do MajorDungeons, que o trata como chefe dele em qualquer mundo: aparece uma segunda barra de vida (a dele), a arena dele pode pôr pacotes de vida e, quando o guardião morre, o MajorDungeons entrega o prêmio próprio, fora do teto da Aventura. | Troque os guardiões do Culto (`Cult_*`) em `masmorra.faixas[].guardioes` por criaturas de outro mod ou do jogo base, ou aceite a barra e o prêmio extras. |
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: o prêmio em dinheiro fica com a equipe. Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `premios.comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

### ImperiumBanco 1.2.6

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, VaultUnlocked, EssentialsPlus, LuckPerms
- **Não use junto com:** nenhum conflito conhecido.

### ImperiumClas 1.6.2

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, SimpleClaims, WorldProtect, ImperiumTumulo, ImperiumDiscord, VaultUnlocked, PlaceholderAPI, EssentialsPlus, LuckPerms
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| SimpleClaims | Substitui | Desde a 1.4.0 o Clas tem clã e terreno próprios. Com o SimpleClaims instalado, o modo `auto` deixa o núcleo próprio desligado e a guerra usa os clãs dele (nada fica duplicado). | Para trocar: `/clas migrar simpleclaims simular` e depois `aplicar`; remova o SimpleClaims e reinicie (o núcleo próprio liga sozinho). |
| WorldProtect | Substitui | O módulo Regiões faz o que ele fazia. Com o WorldProtect instalado, o modo `auto` deixa as Regiões desligadas (nunca duas proteções de região). | `/rg migrar simular` e `/rg migrar aplicar`; remova o WorldProtect e reinicie. |
| PartyPro | Substitui | O Clas tem grupo temporário próprio (`/grupo`, HUD, chat e ping do grupo). Com o núcleo próprio ligado e o PartyPro instalado, ficam dois sistemas de grupo. | `/clas migrar partypro simular` e depois `aplicar` (senhas de grupo não são importadas); remova o PartyPro. |

### ImperiumCompeticao 1.2.7

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, ImperiumMissoes, LuckPerms, EssentialsPlus, Better LootBox, VaultUnlocked, SimpleClaims
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: os prêmios em dinheiro ficam guardados até a equipe pagar com `/competicaoadm pagar <nick>`. Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

### ImperiumCore 1.5.8

- **Obrigatório para funcionar:** nenhum
- **Recomendado (opcional, integra):** VaultUnlocked, LuckPerms, EssentialsPlus, SimpleClaims, PartyPro, PlaceholderAPI
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| PlaceholderAPI | Convive (automático) | O Core tem placeholders próprios e publica os dele no PlaceholderAPI. Com o PlaceholderAPI instalado, o `/papi` fica com ele e os do Core ficam em `/imperium placeholders`. | Nada: pode manter os dois. |
| CheeInteracts | Substitui | O módulo Interações do Core registra as mesmas três interações (`CI_PlaceBlockBypass`, `CI_PlaceFluidBypass`, `CI_ExactStatsCondition`) com os mesmos nomes. Com os dois, um sobrescreve o outro; o Core registra de novo para ficar com elas e avisa no log. | Remova o CheeInteracts; os blocos que usam essas interações continuam funcionando pelo Core. Antes, confira se algum pacote exige o CheeInteracts como dependência no manifesto. |
| ImperiumFiltro (antigo) | Substitui | Virou módulo do Core; o jar separado não recebe mais atualizações. | Substitui — remova o jar antigo (a configuração continua valendo). |
| ImperiumIdioma (antigo) | Substitui | Virou módulo do Core; o jar separado não recebe mais atualizações. | Substitui — remova o jar antigo (a configuração continua valendo). |

### ImperiumDiscord 1.3.3

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, ImperiumRankup, JHS-Votifier, EssentialsPlus, Endgame & QoL, MajorDungeons, LuckPerms
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus | Conflito | Os dois registram `/discord`; o ImperiumDiscord não desliga o do EssentialsPlus sozinho. | Ponha `discord` no `disabledCommands` do EssentialsPlus. |
| ImperiumLive (antigo) | Substitui | Virou o módulo Live do ImperiumDiscord; o jar separado não recebe mais atualizações. | Substitui — remova o jar antigo (mesma pasta e config). |

### ImperiumEssentials 1.9.1

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** VaultUnlocked, EssentialsPlus, LuckPerms, PlaceholderAPI
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus | Convive (automático) | O Essentials lê o `disabledCommands` do EssentialsPlus e só registra os comandos que ele liberou (`/msg`, `/r`, `/mail`, `/mute` e `/unmute` só os cinco juntos). A economia do Essentials não liga enquanto a do EssentialsPlus estiver ligada (nunca duas economias). `/spawn` e `/tp` são sempre do Essentials. | Pode manter. Para trocar de vez: `/essmigrar simular` e `/essmigrar aplicar` (casas, warps, spawns, kits, saldos, silêncios, bans temporários e mais) e depois remova o EssentialsPlus. |
| AdminUI | Substitui | O Essentials tem o índice da equipe em `/admin` (com os apelidos do AdminUI), ban, whitelist, silêncio, backup e o bastão do ADM. Os dois usam o comando `/admin`, e cada um tem o próprio silêncio, que não conversam. | Rode `/essmigrar aplicar` (traz os silêncios e as escolhas do bastão) e remova o AdminUI. |
| BetterModlist | Substitui | O Essentials tem `/modlist` (`/mods`) com busca e filtro; os dois usam o comando `/modlist`. | Remova o BetterModlist (não há dados a migrar). |

### ImperiumForja 1.2.3

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, DynamicTooltipsLib, SimpleEnchantments, EssentialsPlus, Better LootBox
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| LevelTools | Substitui | Faz a mesma coisa (ferramenta que sobe de nível com o uso). Os dois juntos dão nível e bônus à mesma ferramenta, com regras diferentes; no LevelTools, subir de nível repara a ferramenta inteira, o que a deixa praticamente eterna. Na nossa leitura, ele nem carregava no Hytale 0.8.3. | Remova o LevelTools. Não há migrador: os níveis dele não passam para a Forja. |
| Socket Reforge | Conflito | O refino dele pode quebrar o item (30% de chance na configuração lida). Num servidor com a Forja, isso destrói uma ferramenta que levou muito tempo para subir de nível. | Configure o Socket Reforge para não quebrar o item no refino, ou avise os jogadores do risco. |
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: os prêmios em dinheiro ficam guardados. Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

### ImperiumFrascos 1.2.5

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, MMOSkillTree, VaultUnlocked, EssentialsPlus, LuckPerms
- **Não use junto com:** nenhum conflito conhecido.

### ImperiumGeradores 1.2.6

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, VaultUnlocked, EssentialsPlus, BetterShopAuction, LuckPerms
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| Alec's Animal Husbandry | Convive (automático) | A criatura de vitrine do gerador não é um NPC (é só um modelo parado, sem IA e sem gravação no mundo), então a Lanterna de Alma desse mod não consegue capturá-la: não há como duplicar bicho. | Nada; podem ficar juntos. |

### ImperiumGuarda 1.6.2

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, HyAntiCheat, ImperiumDiscord, ImperiumInvasao, LuckPerms
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| HyAntiCheat | Substitui | Desde a 1.5.0 a Guarda tem anticheat próprio, escrito do zero (vem desligado em `anticheat.ligado`). Use um anticheat só: os dois ligados vigiam a mesma coisa em dobro. Com o anticheat da Guarda desligado, o HyAntiCheat continua chamando a escada (`/guarda punir`) normalmente. | Use um só: ligue `anticheat.ligado` e remova o HyAntiCheat, ou mantenha o HyAntiCheat com `anticheat.ligado = false` (padrão). |

### ImperiumHistoria 1.2.1

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, VaultUnlocked, LuckPerms, EssentialsPlus, Endgame & QoL, MajorDungeons, Better LootBox, MMOSkillTree, RPG Leveling, HyCitizens
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| MajorDungeons | Conflito | A etapa "chefe derrotado" conta os chefes do MajorDungeons em qualquer mundo, não só nas masmorras dele. Com a ImperiumAventura junto, o guardião do Culto morto na Masmorra do Reino conta duas vezes (como chefe do MajorDungeons e como guardião). | Não use chefes do Culto (`md_Cult_*`) como alvo de etapa de chefe se os mesmos guardiões aparecem em outro conteúdo do servidor. |
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: a parte em dinheiro fica adiada no arquivo do jogador (não se perde e não é repetida). Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

### ImperiumInvasao 1.3.1

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, ImperiumMissoes, ImperiumDiscord, LuckPerms, EssentialsPlus, Better LootBox
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| MajorDungeons | Conflito | O chefe padrão `Azaroth` é uma criatura do MajorDungeons, que o trata como chefe dele também na arena da Invasão: aparece uma segunda barra de vida (a dele, sempre cheia, porque a vida real do chefe nunca cai) junto com as nossas, e a arena dele pode pôr pacotes de vida e escudo de guardas. Se o Azaroth morrer de verdade (por exemplo, por `/kill`), o MajorDungeons entrega o prêmio dele a cada atacante, fora do teto da Invasão. No fim normal a Invasão remove o chefe, então esse prêmio extra não sai. | Tire o `Azaroth` de `chefe.rodizio` no `config.json` e use chefes de outro mod (os `Endgame_*`, por exemplo) ou o `Construct_Ancient_Dark_Titan`, que não é chefe do MajorDungeons. |
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: o prêmio em dinheiro fica com a equipe. Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `premios.comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

### ImperiumMercador 1.3.5

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, VaultUnlocked, EssentialsPlus, BetterShopAuction, LuckPerms, ImperiumVip
- **Não use junto com:** nenhum conflito conhecido.

### ImperiumMissoes 1.2.6

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, ImperiumVotos, VaultUnlocked, LuckPerms, EssentialsPlus, Endgame & QoL, MajorDungeons, Better LootBox, GoneFishing
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: o prêmio em dinheiro fica pendente para a equipe, nunca repetido sozinho. Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

### ImperiumPortal 2.4.2

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, RPG Leveling, SimpleClaims, LuckPerms, Endgame & QoL
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus | Conflito | Os dois registram `/rtp`; o Portal não desliga o do EssentialsPlus sozinho. | Ponha `rtp` no `disabledCommands` do EssentialsPlus. Os nós de redução de espera (`essentialsplus.rtp.reduce.cooldown.*`) continuam valendo no Portal. |
| HiddenTeleporters | Substitui | O Portal lê o `warps_hidden.json` dele e devolve os warps ao arquivo do jogo; enquanto o mod estiver instalado, o `warps.json` fica como espelho. | Confira com `/portaladm warps previa`, aplique com `/portaladm warps aplicar` e remova o HiddenTeleporters (o arquivo antigo fica guardado como `.migrado`). |
| ImperiumEspaco (antigo) | Substitui | Virou o módulo Espaço do Portal; o jar separado não recebe mais atualizações. | Substitui — remova o jar antigo (a configuração continua valendo). |

### ImperiumRankup 1.5.2

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, VaultUnlocked, LuckPerms, PlaceholderAPI, RPG Leveling, MMOSkillTree, DiscordBridge
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: a subida de rank cujas recompensas têm um comando `money` é recusada (nada é cobrado). Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

### ImperiumRegistro 1.2.3

- **Obrigatório para funcionar:** nenhum
- **Recomendado (opcional, integra):** ImperiumCore, ImperiumEssentials, ImperiumTumulo, ImperiumDiscord
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| CoreProtect | Substitui | O Registro faz o registro de blocos, a pesquisa, o desfazer e as funções do CoreProtect que faltavam. Os dois podem rodar juntos durante uma troca (o Registro usa `/registro`, não `/co`), e cada um guarda o próprio histórico. | Use os dois só durante a troca e depois remova o CoreProtect. Não há migrador do histórico dele. |
| ImperiumVigia (antigo) | Substitui | Vem dentro do Registro desde a 1.2.0. Se o jar antigo ficar, o módulo não sobe (nunca duas portas abertas). | Substitui — remova o jar antigo (mesma pasta e mesmas chaves). |

### ImperiumReino 1.1.1

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumRankup, ImperiumTempo, ImperiumMissoes, EssentialsPlus, ImperiumEssentials, LuckPerms, BetterShopAuction, Better LootBox
- **Não use junto com:** nenhum conflito conhecido.

### ImperiumReliquias 1.2.5

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, RPG Leveling, Alec's Tamework!, LuckPerms
- **Não use junto com:** nenhum conflito conhecido.

### ImperiumSorte 1.2.4

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, EssentialsPlus, Better LootBox
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: o prêmio em dinheiro não é pago (fica registrado como não entregue). Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

### ImperiumTempo 1.3.1

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, LuckPerms, EssentialsPlus, Better LootBox
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: os prêmios em dinheiro do pódio e da coroação ficam guardados. Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

### ImperiumTerreno 1.5.1

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** SimpleClaims, ImperiumClas, ImperiumEssentials, VaultUnlocked, EssentialsPlus, LuckPerms, ImperiumVip, HyAntiCheat
- **Não use junto com:** nenhum conflito conhecido.

### ImperiumTesouros 1.2.5

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, EssentialsPlus, Better LootBox, Endgame & QoL, MajorDungeons
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: o tesouro em dinheiro não sai (fica registrado como não entregue). Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

### ImperiumTumulo 1.2.4

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, PartyPro, SimpleClaims
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| Gravestones | Substitui | Faz a mesma coisa (túmulo com os itens na morte). Os dois agem na mesma morte; o Gravestones não declara ordem com o drop do jogo e guarda os itens dentro do bloco do mundo, que explosão, rollback ou quebra podem apagar. | Remova o Gravestones. Não há migrador: antes de tirá-lo, deixe os jogadores recolherem os túmulos abertos dele. |

### ImperiumVip 1.2.4

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** ImperiumEssentials, LuckPerms, PlaceholderAPI, EssentialsPlus, Better LootBox
- **Não use junto com:** nenhum conflito conhecido.

### ImperiumVotos 1.3.4

- **Obrigatório para funcionar:** **ImperiumCore**
- **Recomendado (opcional, integra):** JHS-Votifier, ImperiumEssentials
- **Não use junto com:**

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| JHS-Votifier | Conflito | Ele é o receptor dos votos e deve ficar instalado, mas tem recompensas, anúncio, lembrete, festa, sequência e voto offline próprios. Com eles ligados, o jogador recebe prêmio e aviso em dobro (a sequência dele chega a disparar o mesmo voto duas vezes). | Use o JHS-Votifier só como receptor: desligue nele as recompensas, o anúncio e o lembrete no chat, a festa, a sequência e os votos offline. |
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: a parte em dinheiro da recompensa não é creditada (fica registrada no log); o resto da recompensa sai normalmente. Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

## 2. Por mod de terceiro (cruzado)

| Mod | Exigido por | Integra com (opcional) | Conflito | Convive (automático) | Substitui |
|---|---|---|---|---|---|
| AdminUI | — | — | — | — | ImperiumEssentials |
| Alec's Animal Husbandry | — | — | — | ImperiumGeradores | — |
| Alec's Tamework! | — | ImperiumReliquias | — | — | — |
| Better LootBox | — | ImperiumAventura, ImperiumCompeticao, ImperiumForja, ImperiumHistoria, ImperiumInvasao, ImperiumMissoes, ImperiumReino, ImperiumSorte, ImperiumTempo, ImperiumTesouros, ImperiumVip | — | — | — |
| BetterModlist | — | — | — | — | ImperiumEssentials |
| BetterShopAuction | — | ImperiumArmazem, ImperiumGeradores, ImperiumMercador, ImperiumReino | — | — | — |
| CheeInteracts | — | — | — | — | ImperiumCore |
| CoreProtect | — | — | — | — | ImperiumRegistro |
| DiscordBridge | — | ImperiumRankup | — | — | — |
| DynamicTooltipsLib | — | ImperiumForja | — | — | — |
| Endgame & QoL | — | ImperiumDiscord, ImperiumHistoria, ImperiumMissoes, ImperiumPortal, ImperiumTesouros | — | — | — |
| EssentialsPlus | — | ImperiumArmazem, ImperiumAventura, ImperiumBanco, ImperiumClas, ImperiumCompeticao, ImperiumCore, ImperiumDiscord, ImperiumEssentials, ImperiumForja, ImperiumFrascos, ImperiumGeradores, ImperiumHistoria, ImperiumInvasao, ImperiumMercador, ImperiumMissoes, ImperiumReino, ImperiumSorte, ImperiumTempo, ImperiumTerreno, ImperiumTesouros, ImperiumVip | ImperiumDiscord, ImperiumPortal | ImperiumAventura, ImperiumCompeticao, ImperiumEssentials, ImperiumForja, ImperiumHistoria, ImperiumInvasao, ImperiumMissoes, ImperiumRankup, ImperiumSorte, ImperiumTempo, ImperiumTesouros, ImperiumVotos | — |
| GoneFishing | — | ImperiumMissoes | — | — | — |
| Gravestones | — | — | — | — | ImperiumTumulo |
| HiddenTeleporters | — | — | — | — | ImperiumPortal |
| HyAntiCheat | — | ImperiumGuarda, ImperiumTerreno | — | — | ImperiumGuarda |
| HyCitizens | — | ImperiumHistoria | — | — | — |
| ImperiumEspaco | — | — | — | — | ImperiumPortal |
| ImperiumFiltro | — | — | — | — | ImperiumCore |
| ImperiumIdioma | — | — | — | — | ImperiumCore |
| ImperiumLive | — | — | — | — | ImperiumDiscord |
| ImperiumVigia | — | — | — | — | ImperiumRegistro |
| JHS-Votifier | — | ImperiumDiscord, ImperiumVotos | ImperiumVotos | — | — |
| LevelTools | — | — | — | — | ImperiumForja |
| LuckPerms | — | ImperiumArmazem, ImperiumAventura, ImperiumBanco, ImperiumClas, ImperiumCompeticao, ImperiumCore, ImperiumDiscord, ImperiumEssentials, ImperiumFrascos, ImperiumGeradores, ImperiumGuarda, ImperiumHistoria, ImperiumInvasao, ImperiumMercador, ImperiumMissoes, ImperiumPortal, ImperiumRankup, ImperiumReino, ImperiumReliquias, ImperiumTempo, ImperiumTerreno, ImperiumVip | — | — | — |
| MajorDungeons | — | ImperiumDiscord, ImperiumHistoria, ImperiumMissoes, ImperiumTesouros | ImperiumAventura, ImperiumHistoria, ImperiumInvasao | — | — |
| MMOSkillTree | — | ImperiumFrascos, ImperiumHistoria, ImperiumRankup | — | — | — |
| PartyPro | — | ImperiumCore, ImperiumTumulo | — | — | ImperiumClas |
| PlaceholderAPI | — | ImperiumClas, ImperiumCore, ImperiumEssentials, ImperiumRankup, ImperiumVip | — | ImperiumCore | — |
| RPG Leveling | — | ImperiumAventura, ImperiumHistoria, ImperiumPortal, ImperiumRankup, ImperiumReliquias | — | — | — |
| SimpleClaims | ImperiumArmazem | ImperiumClas, ImperiumCompeticao, ImperiumCore, ImperiumPortal, ImperiumTerreno, ImperiumTumulo | — | — | ImperiumClas |
| SimpleEnchantments | — | ImperiumForja | — | — | — |
| Socket Reforge | — | — | ImperiumForja | — | — |
| VaultUnlocked | — | ImperiumArmazem, ImperiumBanco, ImperiumClas, ImperiumCompeticao, ImperiumCore, ImperiumEssentials, ImperiumFrascos, ImperiumGeradores, ImperiumHistoria, ImperiumMercador, ImperiumMissoes, ImperiumRankup, ImperiumTerreno | — | — | — |
| WorldProtect | — | ImperiumClas | — | — | ImperiumClas |

## 3. Plugins antigos que viraram módulo

| Antigo | Agora dentro de | O que fazer |
|---|---|---|
| ImperiumFiltro | ImperiumCore | instale só o ImperiumCore e remova o jar antigo — a configuração continua valendo |
| ImperiumIdioma | ImperiumCore | instale só o ImperiumCore e remova o jar antigo — a configuração continua valendo |
| ImperiumVigia | ImperiumRegistro | instale só o ImperiumRegistro e remova o jar antigo — a configuração continua valendo |
| ImperiumEspaco | ImperiumPortal | instale só o ImperiumPortal e remova o jar antigo — a configuração continua valendo |
| ImperiumLive | ImperiumDiscord | instale só o ImperiumDiscord e remova o jar antigo — a configuração continua valendo |
