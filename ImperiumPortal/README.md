![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumPortal-2.4.2)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumportal)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumPortal — viagem aleatória segura por nível e capital protegida

> Versão 2.4.2 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz

O `/rtp` leva o jogador a um lugar **seguro** do mundo aberto, escolhido dentro da zona de dificuldade que combina com o nível dele (pelo RPGLeveling). Lugar seguro quer dizer: fora de terrenos protegidos (com margem), fora das áreas proibidas (spawn, arenas), chão firme que não é folha, lava ou armadilha, sem queda grande em volta e sem monstro perigoso perto.

O jogador fica parado alguns segundos antes de viajar (andar ou lutar cancela) e chega com uma proteção curta contra dano. Quem está em combate não pode fugir pelo `/rtp`. A espera entre viagens pode ser reduzida por rank/VIP.

Há também uma **capital** (um mundo próprio do seu servidor) protegida por permissão — só a equipe constrói — e um **portal**: entrar na caixa do portal da capital é o mesmo que usar `/rtp`, sem precisar esperar parado. O plugin ainda tira NPCs de mod do Templo Esquecido do jogo, mantém NPCs escolhidos na capital e recarrega a capital sozinho se o mundo cair.

> **Importante:** as coordenadas de fábrica (centro, áreas proibidas, caixa do portal) são do mapa onde o plugin foi feito. No seu servidor, ajuste-as como explicado em **Configuração › Como adaptar ao seu mapa** antes de abrir o `/rtp` aos jogadores.

## Recursos

- RTP por zona de nível (zonas 1–4, faixas iguais às do RPGLeveling).
- Escolher zona igual ou abaixo da sua (`/rtp zona <n>`); acima só a equipe.
- Busca em segundo plano com fila, limite de tempo e vários filtros de segurança; falha não cobra espera.
- Aquecimento parado, proteção na chegada, bloqueio de fuga de combate.
- Espera por permissão (usa os mesmos nós de redução do EssentialsPlus), com piso mínimo.
- Mundos permitidos/bloqueados para o comando.
- Capital protegida: colocar, quebrar, danificar e usar blocos só com permissão (portas, assentos e bancadas liberados).
- Portal da capital configurável (o admin marca a caixa 3×3 onde está).
- Vigia: recarrega o mundo da capital se ele for descarregado (até 5 vezes por hora).
- Ferramentas de admin para testar buscas, simular decisões e conferir um ponto.
- Registro de viagens em `viagens.log` e auditoria central de todo teleporte.
- Todas as opções editáveis pelo painel do ADM dentro do jogo (com ImperiumCore 1.4+).

## Telas

Todas as telas seguem o molde padrão das telas Imperium: caminho no topo, **Voltar**, **Início**, abas, ação perigosa com **Confirmar/Cancelar** e, com o ImperiumEssentials, **Voltar ao menu**. A tela chama o mesmo serviço do comando — nunca libera mais do que ele.

- **Viagem aleatória** — `/rtp`, `/rtp zonas` ou **Menu do Reino › Teleporte › Viagem aleatória / Zonas de viagem**: seu nível, sua zona e a espera; todas as zonas ligadas — as liberadas com **Viajar**, as acima do seu nível **bloqueadas com o nível exigido**. Botão **Viajar para a minha zona**.
- **Painel da equipe** — `/portaladm` ou **Menu do Reino › Equipe › Portal e viagem (equipe)**: Situação (status, recarregar), Zonas (faixas, ligada/desligada, viagens/recusas) e Ferramentas (Conferir onde estou, Simular nível × zona).
- Ficam no chat (dependem da posição do admin no mundo ou são diagnóstico): `portal`, `npc`, `npcs`, `achar`, `mapa`, `conferir`, `testar`, `simular`, `zonas`, `provas`, `templo`.
- O `/rtp` puro abre a tela; viajar direto é **`/rtp ir`**. O portal da capital viaja direto.

## Comandos

### Jogadores

| Comando | Sintaxe | O que faz | Permissão |
|---|---|---|---|
| `/rtp` | `/rtp` | Abre a tela da viagem | `essentialsplus.rtp` (configurável em `rtp.permissaoUsar`; vazio = livre) |
| `/rtp ir` | `/rtp ir` | Viaja já para um lugar seguro na zona do seu nível | idem |
| `/rtp zona` | `/rtp zona <numero>` | Viaja para a zona escolhida (igual ou abaixo da sua) | idem |
| `/rtp zonas` | `/rtp zonas` | Abre a mesma tela das zonas | livre |
| `/portais destinos` | `/portais destinos` | Lista os destinos que você pode escolher: seus portais e os de quem tem vínculo com você (nunca os de outros) | livre |
| `/portais destino` | `/portais destino <seu portal> <destino>` | Aponta um portal seu para um destino da lista (0 = sem destino) — substitui a tela do jogo | livre |

### Administração

| Comando | Sintaxe | O que faz | Permissão |
|---|---|---|---|
| `/portaladm` | `/portaladm` | Abre o painel da equipe | `imperiumportal.admin` |
| `/portaladm status` | `/portaladm status` | Resumo do plugin (integrações, proteção, vigia) | `imperiumportal.admin` |
| `/portaladm recarregar` | `/portaladm recarregar` | Relê config e idiomas | `imperiumportal.admin` |
| `/portaladm zonas` | `/portaladm zonas` | Mapa de onde fica cada zona | `imperiumportal.admin` |
| `/portaladm testar` | `/portaladm testar <zona> <vezes>` | Faz buscas reais sem teleportar | `imperiumportal.admin` |
| `/portaladm simular` | `/portaladm simular <nivel> <zona>` | Diz se um jogador daquele nível poderia ir à zona | `imperiumportal.admin` |
| `/portaladm conferir` | `/portaladm conferir <x> <z>` | Diz o que o RTP decidiria naquele ponto | `imperiumportal.admin` |
| `/portaladm portal` | `/portaladm portal` | Marca a caixa 3×3 do portal onde você está (na capital) e grava no config | `imperiumportal.admin` |
| `/portaladm npc` | `/portaladm npc <papel>` | Move um NPC da lista `npcsDeMod.naCapital` para onde você está | `imperiumportal.admin` |
| `/portaladm achar` | `/portaladm achar <texto> <raio>` | Procura blocos cujo id contém o texto | `imperiumportal.admin` |
| `/portaladm mapa` | `/portaladm mapa <raio> <topo>` | Mapa do chão em volta | `imperiumportal.admin` |
| `/portaladm npcs` | `/portaladm npcs <mundo>` | Lista NPCs de um mundo | `imperiumportal.admin` |
| `/portaladm provas` | `/portaladm provas` | Prova automática das recusas (só com `permitirTestes`) | `imperiumportal.admin` |
| `/portaladm templo` | `/portaladm templo` | Teste do Templo Esquecido (só com `permitirTestes` e servidor vazio) | `imperiumportal.admin` |

## Permissões

| Nó | Quem deve ter | O que libera | Pacote |
|---|---|---|---|
| `essentialsplus.rtp` | Todos (padrão) | Usar `/rtp` (nó configurável em `rtp.permissaoUsar`) | jogador |
| `essentialsplus.rtp.reduce.cooldown.infinite` / `.9m` / `.7m` / `.5m` / `.3m` | Ranks/VIP | Reduz a espera (vale a maior; "infinite" vira o piso `esperaMinima`) | jogador |
| `imperiumportal.semespera` | Equipe | Sem espera nenhuma | moderador |
| `imperiumportal.qualquerzona` | Equipe | Escolher zona acima do nível | moderador |
| `imperiumportal.construir` | Equipe/construtores | Construir e usar blocos na capital | moderador |
| `imperiumportal.admin` | Administradores | Todo o `/portaladm` e o painel da equipe | admin |
| `imperiumportal.limite.<n>` | Por rank/VIP | Quantos teleportadores a pessoa pode ter (vale o maior; sem nenhum = 4) | jogador |
| `imperiumportal.limite.ilimitado` | Equipe | Sem limite de teleportadores | admin |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (/vanish do EssentialsPlus) nas sugestões de nick (nó comum a todos os plugins Imperium) | moderador |
| `imperiumportal.elevador` | Todos (padrão da config) | Usar e criar elevador (nó em `elevador.permissaoUsar`) | jogador |
| `imperiumportal.classificar` | Equipe | `/classificarportal`: corrigir se um portal de outro mod conta no limite | admin |
| `imperiumportal.fenda` | Equipe | `/fenda abrir` e `/fenda fechar` (teste) | admin |
| `imperiumportal.semcusto` | Equipe/VIP | Viagem sem custo quando a cobrança do Core estiver ligada (nó em `rtp.permissaoSemCusto`) | moderador |
| `imperiumespaco.usar` | VIP | Ter um Espaço Privado (módulo Espaço) | jogador |
| `imperiumespaco.menu` | Todos | Opção do Espaço no Menu do Reino | jogador |
| `imperiumespaco.admin` | Equipe | `/espacoadm` e passar pela proteção das ilhas | admin |
| `imperiummultiversos.admin` | Administradores | `/mundos`: regras, borda, pré-geração e trim | admin |
| `imperiummultiversos.ignorar.borda` | Equipe | Passar da borda do mundo (2.4.0: era `imperiummultiversos.borda.ignorar`) | moderador |

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumPortal/config.json`. Recarregar: `/portaladm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão |
| `permitirTestes` | `false` | Libera `provas` e `templo` (só para testar; deixe `false`) |
| `prefixo` | `&#7FD4FF[Portal do Reino] &r` | Prefixo do chat |
| `mundoDestino` | `default` | Mundo aberto para onde o RTP leva |
| `portalJogador.telaDoJogo` | `false` | 2.4.0: `false` = fora da equipe ninguém abre a tela do teleportador do jogo (ela lista os portais de TODO o mundo); o destino é escolhido por `/portais destino`. `true` = tela do jogo como antes (vaza nomes) |
| `mundoCapital` | `reino` | Mundo da capital — **troque pelo nome do mundo da sua capital** |
| `rtp.ligado` | `true` | Liga o RTP |
| `rtp.centroX` / `centroZ` | `null` / `null` | Centro para os raios — vazio = spawn do `mundoDestino`; para outro centro, grave os dois |
| `rtp.raioMinimo` / `raioMaximo` | `350` / `7000` | Distância mínima e máxima do centro |
| `rtp.sorteiosPorBusca` | `4000` | Sorteios baratos por busca |
| `rtp.tentativasCarregar` | `12` | Lugares conferidos de verdade por busca |
| `rtp.buscasSimultaneas` | `2` | Buscas ao mesmo tempo (1–4) |
| `rtp.segundosLimiteBusca` | `25` | Tempo máximo de uma busca |
| `rtp.alturaMinima` / `alturaMaxima` | `40` / `300` | Faixa de altura aceita |
| `rtp.margemTerrenoChunks` | `1` | Margem em volta de terrenos do SimpleClaims |
| `rtp.raioMonstros` | `24` | Raio sem monstro hostil |
| `rtp.segundosProtecao` | `8` | Proteção ao chegar |
| `rtp.segundosAquecimento` | `5` | Tempo parado antes de viajar (portal = imediato) |
| `rtp.esperaMinima` | `30` | Piso da espera para ranks/VIP |
| `rtp.exigirTerrenos` | `true` | Sem SimpleClaims o RTP recusa tudo (ponha `false` se não usa terrenos) |
| `rtp.margemArea` | `24` | Margem das áreas proibidas |
| `rtp.mundosPermitidos` | `default`, `reino` | Mundos onde o `/rtp` pode ser usado |
| `rtp.papeisPerigosos` | wolf, bear, trork, skeleton… | Criaturas tratadas como perigosas |
| `rtp.falhasParaEspera` / `esperaPorFalhas` | `3` / `60` | Falhas seguidas que dão espera curta |
| `rtp.segundosCombate` | `15` | Dano recente que impede viajar |
| `rtp.esperaPadrao` | `600` | Espera entre viagens (segundos) |
| `rtp.reducoes` | nós `essentialsplus.rtp.reduce.cooldown.*` | Nó → tempo de espera |
| `rtp.permissaoUsar` | `essentialsplus.rtp` | Nó para usar o `/rtp` |
| `rtp.permissaoQualquerZona` | `imperiumportal.qualquerzona` | Nó para zona acima do nível |
| `rtp.permissaoSemEspera` | `imperiumportal.semespera` | Nó sem espera |
| `rtp.mundosBloqueados` | `instance-*`, `minijogos`, `espaco*` | Mundos onde o `/rtp` é negado |
| `rtp.chaoProibido` | leaves, lava, magma… | Pedaços de id que não servem de chão |
| `rtp.quedaMaxima` | `3` | Desnível máximo em volta |
| `zonas[]` | 1–15, 15–50, 50–75, 75–100 | Zonas (`numero`, `nome`, `nivelMinimo`, `nivelMaximo`, `ligada`); com RPGLeveling vale a faixa dele |
| `areasProibidas[]` | `[]` (vazia) | Caixas onde o RTP nunca cai (`id`, `mundo`, `x1`, `z1`, `x2`, `z2`, `nota`) — marque as do seu mapa |
| `portais[]` | `[]` (vazia) | Caixa do portal — marque a sua com `/portaladm portal` |
| `capital.proteger` | `true` | Protege a capital |
| `capital.permissaoConstruir` | `imperiumportal.construir` | Nó para construir |
| `capital.mensagemNegado` | texto | Mensagem ao barrar |
| `capital.usoLiberado` | door, gate, chair, seat, stool, bench, ladder, sign | Blocos que todos podem usar |
| `npcsDeMod.ligado` | `true` | Liga a remoção/manutenção de NPCs de mod |
| `npcsDeMod.mundosTemplo` | `instance-forgotten_temple`, `instance-forgotten-temple` | Mundos do templo |
| `npcsDeMod.tirarDoTemplo` | `Endgame_Temple_Keeper` | Papéis tirados do templo (NPC do Endgame & QoL) |
| `npcsDeMod.naCapital[]` | vazio | NPCs mantidos na capital (`papel`, `x`, `y`, `z`, `yaw`, `nota`, `ligado`) |

### Como adaptar ao seu mapa

De fábrica `rtp.centroX/centroZ` ficam vazios (= spawn do `mundoDestino`) e `areasProibidas` e `portais` vêm vazios. Ao instalar:

1. Se os raios devem contar de outro lugar que não o spawn do mundo, anote x e z e ponha em `rtp.centroX` e `rtp.centroZ` (pelo painel de configurações ou no `config.json`).
2. Em `areasProibidas`, marque as áreas onde ninguém deve cair (spawn, arenas, cidades), com os cantos x1,z1 e x2,z2. Lista vazia `[]` também vale (só os terrenos e o raio mínimo protegem).
3. Se tiver uma capital em mundo próprio, ponha o nome dele em `mundoCapital` e em `rtp.mundosPermitidos`; entre na capital, pare no meio do seu portal e rode `/portaladm portal` (grava a caixa 3×3). Sem capital, ponha `capital.proteger = false` e deixe `portais` vazio (`[]`).
4. `/portaladm recarregar`, depois `/portaladm zonas` e `/portaladm testar 1 5` para conferir.

Listas de objetos (`zonas`, `areasProibidas`, `portais`, `npcsDeMod.naCapital`) aparecem só para leitura no painel; edite-as no `config.json`.

Outros arquivos: `esperas.json` (esperas, gravadas a cada 15 s), `viagens.log`, `testes-rtp.log`. Textos: `Server/Languages/<idioma>/imperiumportal.lang` (pt-BR e en-US).

## Painel de configurações (ImperiumCore 1.4+)

Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis dentro do jogo pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pelas faixas do plugin, o arquivo anterior vira `.bak`, o plugin recarrega na hora e a mudança entra na auditoria. Opções que concedem acesso (nós de permissão) só mudam com `imperiumcore.config.comandos`.

As permissões do plugin aparecem no catálogo **`/permissoes`** (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edita-se o `config.json` e usa-se `/portaladm recarregar`.

## Banco de dados (opcional)

- **Sem banco (padrão de fábrica):** tudo funciona só com arquivos (`esperas.json`). Nada é conectado.
- **Com banco MariaDB/MySQL:** o ImperiumCore mantém uma **cópia** (espelho) do fim da espera do `/rtp` de cada jogador na tabela `portal_espelho`, para um site ou painel. O arquivo continua sendo a verdade; banco fora não atrapalha o jogo.
- Como ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true`, `"segundos"` e o bloco `"banco"` (`host`, `porta`, `base`, `usuario`, `senha`). Sem esse arquivo, fica só no disco. O plugin não cria a tabela: crie-a no seu banco com este esquema:

```sql
CREATE TABLE IF NOT EXISTS portal_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

- Para desligar: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.5.5+** (vínculo grupo/clã e proteção única do portal de jogador).
- **SimpleClaims** para o `/rtp` com o padrão `rtp.exigirTerrenos = true` (sem ele o RTP recusa tudo; ponha `false` se o seu servidor não usa terrenos).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — as telas aparecem no **Menu do Reino** (Teleporte › Viagem aleatória e Zonas de viagem; painel em Equipe) com "Voltar ao menu".
- **RPGLeveling** — nível do jogador e faixas das zonas (sem ele, todos ficam na zona 1).
- **SimpleClaims** — nunca cai em terreno de ninguém.
- **LuckPerms** — espera por rank/VIP.
- **Endgame & QoL** — o Guardião do Templo é tirado do Templo Esquecido.
- **EssentialsPlus** — usa os mesmos nós de redução de espera; desligue o `/rtp` dele (`disabledCommands`) para não haver dois.

**Recomendados**
- ImperiumGuarda (proteção de regiões) · ImperiumTerreno · um mod de NPC para povoar a capital.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| EssentialsPlus | Conflito | Os dois registram `/rtp`; o Portal não desliga o do EssentialsPlus sozinho. | Ponha `rtp` no `disabledCommands` do EssentialsPlus. Os nós de redução de espera (`essentialsplus.rtp.reduce.cooldown.*`) continuam valendo no Portal. |
| HiddenTeleporters | Substitui | O Portal lê o `warps_hidden.json` dele e devolve os warps ao arquivo do jogo; enquanto o mod estiver instalado, o `warps.json` fica como espelho. | Confira com `/portaladm warps previa`, aplique com `/portaladm warps aplicar` e remova o HiddenTeleporters (o arquivo antigo fica guardado como `.migrado`). |
| ImperiumEspaco (antigo) | Substitui | Virou o módulo Espaço do Portal; o jar separado não recebe mais atualizações. | Substitui — remova o jar antigo (a configuração continua valendo). |

## Instalação

1. Pare o servidor.
2. Coloque o `ImperiumCore` e o `ImperiumPortal-2.4.2.jar` em `mods/`; instale o SimpleClaims (e o RPGLeveling, se quiser zonas por nível).
3. Desligue o `/rtp` do EssentialsPlus, se ele estiver instalado.
4. Suba o servidor e siga **Como adaptar ao seu mapa** (centro, áreas proibidas, capital e portal).
5. `/portaladm recarregar` e `/portaladm testar 1 5`.

## Como traduzir

- Os textos ficam em `Server/Languages/pt-BR/imperiumportal.lang` (padrão) e `en-US/imperiumportal.lang` (inglês completo), no formato `chave = texto` com marcadores `{{nome}}` — mantenha os marcadores.
- Na primeira partida o plugin copia os arquivos para `mods/ImperiumHub_ImperiumPortal/idiomas/`; edite a cópia e use `/portaladm recarregar`. Chave que faltar vem do original.
- Telas e mensagens seguem o idioma do jogo de quem vê (pt → pt-BR, en → en-US). A mensagem da capital protegida também sai no idioma de quem lê enquanto `capital.mensagemNegado` tiver o texto de fábrica; se você trocar o texto na config, vale o seu texto para todos. As respostas de `/portaladm testar`, `simular` e `zonas` também seguem o idioma de quem pede.
- Novos idiomas (es-ES, fr-FR…) sem recompilar, pelo ImperiumCore: `/imperiumcore idioma exportar ImperiumPortal` → copie para `idiomas/<codigo>.lang`, traduza e confira com `/imperiumcore idioma conferir ImperiumPortal <codigo>`.

## Auditoria e logs

Com o ImperiumCore 1.3.3+, todo efeito do plugin vai para a **auditoria central** (só acréscimo, com corrente de hashes; consulta em `/auditoria`, Menu do Reino › Equipe):
- **Teleportes:** `/rtp` e portal da capital, com **origem** e **destino** (mundo x,y,z), zona, nível, espera e proteção; toda recusa com o motivo (espera, combate, zona acima do nível, mundo bloqueado, sem lugar seguro, cancelado…).
- **Equipe:** recarregar, abrir painel, mudar a caixa do portal (antiga → nova), mudar o lugar de um NPC da capital, testes (`provas`, `templo`).
- **Sistema:** NPC tirado do templo, NPCs da capital criados/recolocados, vigia recarregando a capital, bloco negado na capital (no máximo 1 registro por jogador a cada 2 s).
- **Sem dinheiro e sem itens:** o plugin não cobra nem entrega nada; o modo seguro do Core não bloqueia viagens (o status avisa).
- **Log técnico:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumPortal/AAAA-MM-DD.jsonl`; `viagens.log` e `testes-rtp.log` continuam para leitura humana.
- **Não registrado:** cada golpe anulado pela proteção de chegada e cada marcação de combate (só contadores no status), quebra sem jogador na capital (explosão).

## Perguntas frequentes

**O /rtp diz que não achou lugar.** A busca respeita muitos filtros; tente de novo (falha não cobra espera). Três falhas seguidas dão 1 minuto de espera. Confira também se `rtp.centroX/centroZ` estão no seu mapa.

**Por que não posso ir para a zona 4?** Só zonas iguais ou abaixo do seu nível; acima só com `imperiumportal.qualquerzona`.

**O RTP recusa tudo.** O SimpleClaims não foi detectado e `rtp.exigirTerrenos` está ligado.

**Fui cancelado no meio.** Andar durante o aquecimento ou receber/dar dano cancela.

**Meu VIP tinha "sem espera", mas espero 30 s.** O "infinite" vira o piso `esperaMinima`; espera zero só com `imperiumportal.semespera`.

**Não tenho capital.** Ponha `capital.proteger = false` e `portais = []`; o `/rtp` funciona igual.

## Histórico de versões
- **2.4.2** (27/12/2026) — portal de jogador: a conferência agora olha a altura inteira do corpo (do bloco de baixo até a cabeça) e, se não der para olhar tudo, a viagem é cancelada; o portal de outro mod com "teleporter" no nome volta a funcionar.
- **2.4.1** (27/12/2026) — portal de jogador: só o teleportador do jogo abre o portão, e com dois sob os pés é preciso poder usar os dois; RTP: `exigirTerrenos` só pelo SimpleClaims ou pelo terreno do ImperiumClas; mundo dos espaços com o jar antigo só abre se ele estiver ligado na hora; cobrança devolvida também quando o mundo falha antes da viagem.
- **2.4.0** (26/12/2026) — lote de correções da revisão independente: portal de jogador nunca fica aberto sem o bloco-alvo; uso único deixa escolher o mesmo destino depois de limpar; tela do teleportador trocada por `/portais destinos`; warps migrados conferidos depois de reler; elevador, borda e Fenda só levam a lugar seguro; elevador e Fenda sem fuga de combate; cobrança devolvida sozinha se a viagem não acontecer; RTP respeita os terrenos da proteção única; mundo dos espaços travado com o módulo fora do ar; trim para se o mundo abrir e confere o disco. Exige ImperiumCore 1.5.5.
- **2.3.0** (26/12/2026) — Espaço e Multiversos viram módulos deste jar; Espaço protegido em todas as portas; Multiversos (regras por mundo, borda, pré-geração, trim com confirmação dupla e cópia); elevador; portais de outros mods no limite; Fenda do Reino; chegada sem ricochete.
- **2.2.0** (26/12/2026) — viagem aleatória com destino seguro (fluido na coluna e nos vizinhos, espaço para a cabeça, pedaço carregado); zonas até o nível 175; desmonta antes de trocar de mundo; cobrança opcional (mostrado = cobrado).
- **2.1.0** (26/12/2026) — portal só do dono, do grupo e do clã (conferido no uso); uso único que sobrevive ao reinício (`/portais`); regra de quebra; mapa com os próprios portais e os do grupo em outro ícone; correções de segurança do limite.
- **2.0.0** (26/12/2026) — warps do HiddenTeleporters migrados sem perda (`/portaladm warps`); portal de jogador com limite por unidade (padrão 4, `imperiumportal.limite.<n>`); permissões no autocompletar do LuckPerms.

- **1.2.4** (23/12/2026) — padrões neutros de fábrica: `rtp.centroX/centroZ` vazios (= spawn do mundo de destino), `areasProibidas` e `portais` vazios; o teste do templo volta ao spawn do mundo.

- **1.2.3** (23/12/2026) — versão de publicação (sem mudança de funcionamento).
- **1.2.2** (23/12/2026) — aviso da capital protegida e respostas de `/portaladm testar`, `simular` e `zonas` no idioma de quem lê (pt-BR/en-US).
- **1.2.1** (23/12/2026) — config editável no painel do ADM do ImperiumCore 1.4+ (Menu do Reino › Equipe › Configurações), com conferência de faixas, `.bak` e recarga.
- **1.2.0** (23/12/2026) — auditoria central (teleportes com origem e destino, recusas, ações da equipe e do sistema), log técnico, idioma por jogador, gravação atômica das esperas.
- **1.1.0** (22–23/12/2026) — telas para jogador e equipe, Menu do Reino, sugestões de argumentos, pt-BR e en-US.
- **1.0.2** (22/12/2026) — espelho opcional no banco e revisão de segurança.
- **1.0.1** — vigia que recarrega a capital.
- **1.0.0** — primeira versão.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.md) | Migrado: agora vem dentro do ImperiumPortal. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.md) | Hologramas com dados ao vivo e guia do servidor. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.md) | Opções extras para terrenos (SimpleClaims). |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.md) | Túmulo com os itens ao morrer. |
