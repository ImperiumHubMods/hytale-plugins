![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumTumulo-1.2.4)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumtumulo)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumTumulo — túmulo seguro com lápide ao morrer, sem perder nem duplicar itens

> Versão 1.2.4 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Quando o jogador morre, os itens dele (inventário, barra, armadura, utilidades, ferramentas e mochila) vão para um **túmulo** com uma
**lápide** no lugar seguro mais perto da morte — chão firme, sem água nem lava. Se não houver lugar (caiu no vazio, terreno de outro
grupo, masmorra temporária), vira um **túmulo espiritual**: sem lápide, aberto por comando ou pela tela.

Os itens ficam guardados pelo plugin, nunca num baú do mundo; a lápide é só o marcador. Por isso explosões, quebra de blocos ou
rollback não mexem nos itens. Durante a proteção (30 minutos no padrão) só o dono — e quem está no mesmo grupo — abre o túmulo. Depois,
ele pode ficar aberto a todos ou continuar só do dono, e vence em 72 horas.

Bater na lápide abre a janela do túmulo (só para retirar); agachado, pega tudo de uma vez (a armadura volta para o corpo). O túmulo
aparece no mapa e na bússola só para quem pode abrir, e o chat mostra as coordenadas. VIPs podem marcar um **baú de casa**: na morte,
os itens vão para lá.

## Recursos
- Túmulo no lugar seguro mais perto da morte, com busca em raio e subida até a superfície.
- Túmulo espiritual para vazio, terreno alheio e instâncias.
- Itens guardados no próprio formato do jogo (durabilidade e metadados preservados).
- Proteção do dono e do grupo (PartyPro ou grupo do SimpleClaims); regra depois da proteção e ao vencer.
- Anti-duplicação: o sistema age entre as etapas de morte do jogo; uma pessoa por vez na janela; "Pegar tudo" e "Devolver" são
  operações únicas (nunca entregam duas vezes); se algo falhar, os itens caem no chão como no jogo normal.
- Modos de PvP: `saqueavel`, `matador`, `protegido`, `nativo`.
- Respeita a regra de perda de itens do mundo (keepInventory, criativo, perda configurada e durabilidade da morte).
- Mundos sem túmulo (ex.: minijogos) e mundos espirituais (instâncias).
- Marcador no mapa e na bússola; `/tumulo onde` com distância e direção.
- Baú de casa do VIP e resgate de longe.
- Limite de túmulos por jogador e lista de itens que ficam no inventário.
- API pública (`br.com.imperiumhub.tumulo.api.ApiTumulo`) com contadores e eventos para outros plugins.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/tumulo` — **Meus túmulos**: cada túmulo com lugar, pilhas, estado e distância/direção; botões **Onde**, **Pegar tudo** e **Abrir**
  (Abrir usa a janela de baú do jogo). Aba **Baú de casa** (VIP): marcar o baú mais perto e desmarcar (com confirmação).
- `/tumuloadm` — **painel da equipe**: Situação (status e recarregar) e Túmulos (jogador → túmulos com Abrir, Devolver, Vencer e Apagar;
  Vencer e Apagar pedem confirmação).
- Listas longas em páginas (« Anterior · Página x de y · Próxima »); sugestões nos argumentos dos comandos (nicks online, números).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Aventura e eventos › Meus túmulos** (com selo de quantos túmulos você tem) e
**Equipe › Túmulos (equipe)**.

As telas seguem o molde padrão das telas Imperium: caminho no topo, abas, **Voltar**, **Início**, **Voltar ao menu** (só com o
ImperiumEssentials) e **Fechar**; ação perigosa pede **Confirmar/Cancelar**. A tela chama o mesmo serviço do comando — nunca libera
mais do que ele — e usa o idioma do jogo de quem vê.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /tumulo (apelidos `/tumulos`, `/tumba`) | `/tumulo` | Abre a tela dos seus túmulos | livre | Tela |
| lista | `/tumulo lista` | Lista seus túmulos | livre | Chat |
| onde | `/tumulo onde [n]` | Coordenadas, distância e direção (sem número = o mais perto) | livre | Chat |
| abrir | `/tumulo abrir [n]` | Abre a janela de itens (perto da lápide; espiritual de qualquer lugar; VIP de longe) | livre | Janela do jogo |
| pegar | `/tumulo pegar [n]` | Pega tudo do túmulo | livre | Chat |
| casa | `/tumulo casa <marcar\|ver\|tirar>` | Marca, mostra ou tira o baú de casa | `imperiumtumulo.casa` | Chat |

### Administração (`imperiumtumulo.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /tumuloadm | `/tumuloadm` | Abre o painel da equipe | `imperiumtumulo.admin` | Tela |
| status | `/tumuloadm status` | Estado do plugin | `imperiumtumulo.admin` | Chat |
| recarregar | `/tumuloadm recarregar` | Relê config e idiomas | `imperiumtumulo.admin` | Chat |
| lista | `/tumuloadm lista [jogador]` | Donos com túmulos, ou túmulos e contas (criados/recuperados/perdidos) de um jogador | `imperiumtumulo.admin` | Chat |
| abrir | `/tumuloadm abrir <jogador> <n>` | A equipe abre o túmulo | `imperiumtumulo.admin` | Janela do jogo |
| devolver | `/tumuloadm devolver <jogador> <n>` | Devolve os itens ao dono (online) | `imperiumtumulo.admin` | Chat |
| remover | `/tumuloadm remover <jogador> <n>` | Apaga o túmulo | `imperiumtumulo.admin` | Chat |
| vencer | `/tumuloadm vencer <jogador> <n>` | Vence o túmulo agora (segue `aoVencer`) | `imperiumtumulo.admin` | Chat |
| teste | `/tumuloadm teste <x> <y> <z> [mundo]` | Cria um túmulo de teste pelo mesmo caminho da morte (só com `permitirTestes` ligado) | `imperiumtumulo.admin` | Chat |

`[n]` = número da lista (sem número = o túmulo mais perto).

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumtumulo.casa` | VIP | Baú de casa e resgate do túmulo de longe |
| `imperiumtumulo.admin` | Administradores | Todo o `/tumuloadm` e abrir túmulos de outros |

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumTumulo/config.json`. Recarregar: `/tumuloadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&7Túmulo&8] &r` | Prefixo das mensagens no chat |
| `protecaoMinutos` | `30` | Minutos em que só o dono (e o grupo) abre |
| `aposProtecao` | `saque` | Depois da proteção: `saque` (todos abrem) ou `dono` |
| `vidaHoras` | `72` | Horas até o túmulo vencer (mínimo 1) |
| `aoVencer` | `sumir` | `sumir` (fica registrado) ou `derrubar` (itens no chão na lápide) |
| `maxPorJogador` | `10` | Túmulos ativos por jogador; passou, o mais antigo vence (0 = sem limite) |
| `blocoLapide` | `Furniture_Village_Tombstone` | Bloco da lápide (inexistente = túmulo espiritual) |
| `raioBusca` | `6` | Raio para achar lugar seguro, em blocos (0–16) |
| `subirAte` | `48` | Altura máxima de subida até a superfície (0–128) |
| `alturaMinima` | `0` | Abaixo disso conta como "caiu no vazio" (túmulo espiritual) |
| `distanciaAbrir` | `6` | Distância para abrir/pegar por comando (2–32) |
| `respeitarTerrenos` | `true` | Não põe lápide em terreno alheio do SimpleClaims |
| `mundosSemTumulo` | vazio | Mundos onde a morte segue a regra normal do jogo (aceita `*`) |
| `mundosEspirituais` | `instance-*` | Mundos temporários com túmulo espiritual (aceita `*`) |
| `manterNaMorte` | vazio | Ids de itens que ficam no inventário (aceita `*`) |
| `grupoAbre` | `true` | O grupo do dono (PartyPro ou SimpleClaims) abre durante a proteção |
| `pvp.modo` | `saqueavel` | Morte por jogador: `protegido`, `saqueavel`, `matador` ou `nativo` |
| `casa.ativo` | `true` | Liga o baú de casa do VIP |
| `casa.raioMarcar` | `4` | Raio para achar o baú ao marcar (1–8) |
| `marcadorNoMapa` | `true` | Mostra os túmulos no mapa (só para quem pode abrir) |
| `iconeMapa` | `Death.png` | Ícone do marcador no mapa |
| `permitirTestes` | `false` | Libera `/tumuloadm teste` (só para testar; deixe `false`) |

`mundosSemTumulo` vem vazio: ponha os nomes dos mundos de minijogo do seu servidor (ex.: `minijogos`, `arena_*`).
Dados: `dados/tumulos.json` (itens), `dados/casas.json`, `dados/estatisticas.json`, `dados/tumulos.log`. Se o `tumulos.json` estiver
ilegível, o plugin não grava por cima. Textos: `idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumtumulo`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/tumuloadm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos (`dados/`). Túmulos, baú de casa, telas e auditoria funcionam normalmente.
- **Com banco MariaDB/MySQL:** o ImperiumCore copia (espelha) os dados para a tabela `tumulo_espelho`, para um site, painel ou backup:
  `tumulo` (túmulos ativos com os itens), `casa` (baú de casa do VIP) e `estatistica` (criados/recuperados/perdidos por jogador). O
  **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do banco. Só o que mudou é gravado; se o banco cair, a pendência é
  reenviada sozinha quando ele voltar.

Para ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true`, `"segundos"` e o bloco `"banco"` (`host`, `porta`,
`base`, `usuario`, `senha`) e crie a tabela no seu banco:

```sql
CREATE TABLE IF NOT EXISTS tumulo_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Para desligar: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.3` (1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** (1.4.2+) — aparece no **Menu do Reino** (categoria Aventura e eventos, com selo de túmulos; o painel da equipe
  em Equipe) e as telas ganham **Voltar ao menu**.
- **PartyPro** — o grupo do dono abre o túmulo durante a proteção.
- **SimpleClaims** — o grupo do terreno abre; a lápide não entra em terreno alheio.
- **MajorDungeons** — masmorras com perda de itens desligada são respeitadas (sem túmulo); instâncias viram túmulo espiritual.
- **LuckPerms** — dar `imperiumtumulo.casa` a um grupo VIP e autocompletar dos nós.

**Recomendados**
- **ImperiumVip** (ou qualquer grupo VIP) para o baú de casa · **ImperiumClas** (guerras de clã) · **BetterMap** (o marcador do túmulo
  convive com o dele) · **EssentialsPlus** (o `/back` leva para perto do túmulo).

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| Gravestones | Substitui | Faz a mesma coisa (túmulo com os itens na morte). Os dois agem na mesma morte; o Gravestones não declara ordem com o drop do jogo e guarda os itens dentro do bloco do mundo, que explosão, rollback ou quebra podem apagar. | Remova o Gravestones. Não há migrador: antes de tirá-lo, deixe os jogadores recolherem os túmulos abertos dele. |

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` e `ImperiumTumulo-1.2.3.jar` em `mods/`.
3. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumTumulo/`.
4. Dê `imperiumtumulo.casa` ao VIP e `imperiumtumulo.admin` à equipe.
5. Ajuste `mundosSemTumulo` com os mundos de minijogo do seu servidor, pela tela de Configurações (Core 1.4+) ou no `config.json` +
   `/tumuloadm recarregar`.

Desfazer: tirar o jar. Os túmulos ficam em `dados/`; lápides que estiverem no mundo viram blocos comuns.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Na primeira partida o plugin copia os dois para `mods/ImperiumHub_ImperiumTumulo/idiomas/`; edite a cópia
e use `/tumuloadm recarregar`. Chave que faltar vem do arquivo original. Telas, respostas, avisos e o texto do marcador no mapa seguem o
idioma do jogo de quem recebe (pt → pt-BR, en → en-US). Outros idiomas sem recompilar (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumTumulo` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` →
`/imperiumcore idioma conferir ImperiumTumulo <codigo>` → reinicie.

## Auditoria e logs
O túmulo grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu
do Reino › Equipe):
- `bau.tumulo.criar` (dono, posição da morte, conteúdo resumido, matador em PvP, o que caiu no chão), `bau.tumulo.lapide` /
  `bau.tumulo.espiritual`.
- `bau.tumulo.abrir` (quem abriu e a relação com o túmulo; tentativas barradas também), `bau.tumulo.retirar` (quem pegou o quê pela
  janela).
- `item.tumulo.pegar` / `item.tumulo.devolver` (itens entregues, pilhas que ficaram, id da operação).
- `bau.tumulo.casa`, `casa.tumulo.marcar` / `casa.tumulo.tirar` / `casa.tumulo.sumiu`.
- `bau.tumulo.encerrar`, `bau.tumulo.vencer`, `bau.tumulo.travar` / `bau.tumulo.destravar`.
- Equipe: `admin.tumulo.*` (painel, recarregar, abrir, devolver, vencer, remover, teste), pela tela ou pelo chat.

**Nada entregue em dobro:** "Pegar tudo", "Devolver" e o baú de casa são operações únicas do Core, gravadas como pendentes **antes** de
mexer nos itens; a prova é o próprio `tumulos.json` (troca atômica). Depois de uma queda, o que o arquivo não provar fica **pendente
para a equipe** em `/auditoria` › Operações e o túmulo fica travado ("em conferência") — nunca repetido nem desfeito sozinho. Uma falha
depois de criar o túmulo nunca derruba os itens de novo.

**Modo seguro:** se o diário da auditoria parar de gravar, pegar, devolver, abrir a janela, baú de casa e teste ficam recusados (com
aviso) e o vencimento é adiado — os itens continuam guardados. A morte continua criando túmulo.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumTumulo/AAAA-MM-DD.jsonl`; o `dados/tumulos.log` continua.

**Limites honestos:** o Hytale 0.8.3 não avisa quando grava o inventário do jogador; numa queda logo depois de uma entrega, o jogador
pode perder o que recebeu (nunca ganhar em dobro — o conteúdo fica na auditoria para a equipe recriar).

## Perguntas frequentes
- **Morri e não apareceu lápide.** Você caiu no vazio, morreu em terreno alheio ou numa masmorra: o túmulo é espiritual. Use `/tumulo abrir`.
- **Outro jogador pode pegar meus itens?** Durante a proteção, só você e seu grupo. Depois, depende de `aposProtecao`. Em PvP, o padrão
  é o túmulo nascer aberto (`saqueavel`).
- **A lápide quebra se baterem nela?** Não: bater abre a janela; o dano é cancelado.
- **Posso pegar tudo de uma vez?** Sim: bata agachado, use o botão Pegar tudo ou `/tumulo pegar`.
- **No minijogo os itens caíram no chão.** Mundos em `mundosSemTumulo` seguem a regra normal do jogo.
- **Meu túmulo sumiu.** Ele venceu (72 h no padrão) ou você passou do limite de túmulos e o mais antigo venceu.
- **O túmulo diz "em conferência".** Uma retirada foi interrompida por uma queda; a equipe decide em `/auditoria` › Operações.

## Histórico de versões
- **1.2.4** (23/12/2026) — `/tumuloadm status` e `recarregar` (chat e tela) nos dois idiomas.
- **1.2.3** (23/12/2026) — `mundosSemTumulo` vem vazio de fábrica (cada servidor põe os seus mundos de minijogo).
- **1.2.2** — opções editáveis no painel de configurações do ImperiumCore 1.4+.
- **1.2.1** — revisão de segurança: falha depois de criar o túmulo nunca derruba itens de novo; a janela não leva a culpa do que o
  sistema tirou; pedidos da equipe entregam uma vez só; teste só com `permitirTestes`.
- **1.2.0** — auditoria central do ImperiumCore, pegar/devolver/baú de casa como operação única, modo seguro, log técnico e idioma por
  jogador também no chat e no mapa.
- **1.1.0** — telas do jogador e painel da equipe, entrada no Menu do Reino, textos pt-BR e en-US.
- **1.0.1–1.0.2** — correções, revisão de segurança e espelho opcional no banco (MariaDB/MySQL).
- **1.0.0** — primeira versão.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.md) | Migrado: agora vem dentro do ImperiumPortal. |
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.md) | Teleporte aleatório seguro por nível. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.md) | Registro de blocos e baús, com desfazer. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.md) | Opções extras para terrenos (SimpleClaims). |
