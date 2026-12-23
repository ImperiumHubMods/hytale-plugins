<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumReino — hologramas com dados ao vivo e Guia do Reino em tela própria

> Versão 1.0.3 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Deixa o spawn "vivo". Os **hologramas** são textos flutuantes coloridos, uma cor por linha, que mostram dados que mudam sozinhos: jogadores online, hora, os mais ricos do servidor, a galeria dos ranks e quem mais jogou no dia, na semana ou no mês. Eles **não são gravados no mundo**: reiniciar o servidor nunca deixa holograma duplicado nem perdido.

O **Guia do Reino** (`/menu`, apelido `/reino`) abre uma tela com abas: perfil do jogador (rank, saldo, posição no ranking), viagens, lojas, kits e caixas, ranking e ajuda. Abas e botões vêm do `config.json`; cada botão pode rodar um comando como o jogador, teleportar para um destino, trocar de aba ou mandar um link. Um botão só aparece se o jogador tem a permissão dele **e** se o comando existe no servidor — plugin ausente, botão some sozinho.

## Recursos
- Hologramas leves: entidades invisíveis só com o nome flutuante, não gravadas no mundo e intocáveis; nascem quando o trecho do mapa está ativo (sem cópias).
- Só a linha que mudou é reenviada; os rankings são lidos fora da thread do mundo (padrão a cada 120 s).
- Marcadores: `{online}`, `{conhecidos}`, `{hora}`, `{riqueza_N_nick}`/`{riqueza_N_valor}`, `{rank_N_nick}`/`{rank_N_rank}`, `{tempo_dia|semana|mes|total_N_nick}`/`{tempo_..._N_tempo}` (N = 1 até `dados.tamanho`).
- Equipe (grupos do LuckPerms) e nicks escolhidos ficam fora dos rankings.
- Tela com abas configuráveis e ações `comando:`, `ir:`, `aba:`, `link:`; botão sem permissão ou de plugin ausente não aparece.
- Teleporte próprio para destinos do config, com espera entre usos (a equipe não espera).
- Aba Ranking: mais ricos, galeria dos ranks e mais dedicados da semana.
- Editor de hologramas em jogo (`/holograma`) e diagnóstico de linhas órfãs (`varrer`/`limpar`).

## Telas
- **Guia do Reino** (`/menu`, `/reino`, `/menu <aba>`): abas Início (perfil + atalhos), Viajar, Lojas, Kits e caixas, Ranking e Ajuda (padrões; tudo editável).
- **Com o ImperiumEssentials:** aparece no Menu do Reino (`/painel`, tecla F9) em **Outros mods › Guia do Reino**.

## Comandos
### Jogadores (livres)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /menu (apelido `/reino`) | `/menu` | Abre o Guia do Reino na primeira aba (no console, imprime os rankings) | nenhuma | Tela |
| /menu \<aba\> | `/menu <inicio\|viajar\|lojas\|kits\|ranking\|ajuda>` | Abre direto na aba (as abas vêm do config) | nenhuma | Tela |

Os apelidos do `/menu` são configuráveis em `menu.apelidos` (`menu` em si não pode ser apelido).

### Administração (`imperiumreino.admin`; o console pode tudo)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| holograma lista | `/holograma lista` | Lista os hologramas e as linhas visíveis | imperiumreino.admin | Chat |
| holograma ver | `/holograma ver <id>` | Mostra as linhas de um holograma e o texto atual | imperiumreino.admin | Chat |
| holograma criar | `/holograma criar <id> <texto>` | Cria um holograma onde você está, com a 1ª linha | imperiumreino.admin | Chat |
| holograma linha | `/holograma linha <id> <n> <texto>` | Troca a linha n (n maior que o total acrescenta no fim) | imperiumreino.admin | Chat |
| holograma tirar | `/holograma tirar <id> <n>` | Remove a linha n | imperiumreino.admin | Chat |
| holograma apagar | `/holograma apagar <id>` | Apaga o holograma | imperiumreino.admin | Chat |
| holograma ligar / desligar | `/holograma ligar <id>` · `/holograma desligar <id>` | Mostra ou esconde sem apagar | imperiumreino.admin | Chat |
| holograma aqui | `/holograma aqui <id>` | Move o holograma para onde você está | imperiumreino.admin | Chat |
| holograma varrer | `/holograma varrer` | Conta as linhas de holograma no mundo (do plugin × órfãs) | imperiumreino.admin | Chat |
| holograma limpar | `/holograma limpar` | Apaga as linhas órfãs | imperiumreino.admin | Chat |
| holograma recarregar | `/holograma recarregar` | Relê `config.json` e `hologramas.json` | imperiumreino.admin | Chat |
| reinoadm status | `/reinoadm status` | Situação dos rankings, hologramas e menu | imperiumreino.admin | Chat |
| reinoadm recarregar | `/reinoadm recarregar` | Relê config, textos e hologramas | imperiumreino.admin | Chat |
| reinoadm dados | `/reinoadm dados` | Relê os rankings agora | imperiumreino.admin | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumreino.admin` | Administradores | `/holograma`, `/reinoadm` e teleporte do menu sem espera |

Além desse nó, **você escolhe** permissões por botão (`menu.abas[].itens[].permissao`) e por destino (`destinos.<id>.permissao`): vazio = todos veem; preenchido = só quem tem aquele nó vê o botão/destino.

## Configuração
Pasta: `mods/ImperiumHub_ImperiumReino/` — `config.json` (abaixo) e `hologramas.json`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma dos textos |
| `prefixo` | `&6[Reino] &r` | Prefixo das mensagens |
| `dados.segundos` | `120` | Intervalo de releitura dos rankings (30–3600) |
| `dados.tamanho` | `10` | Nomes por ranking (3–50) |
| `dados.gruposFora` | `admin, dono, moderador, staff` | Grupos do LuckPerms fora dos rankings |
| `dados.nicksFora` | vazio | Nicks fora dos rankings |
| `hologramas.ligado` | `true` | Liga os hologramas |
| `hologramas.segundosVerificar` | `5` | Conferência dos trechos do mapa dos hologramas (2–120) |
| `hologramas.segundosTexto` | `30` | Recalcula os textos (5–3600) |
| `hologramas.espacoLinhas` | `0.28` | Espaço entre linhas, em blocos (0.15–1.0) |
| `hologramas.manterChunks` | `false` | Mantém sempre carregado o trecho do mapa de cada holograma |
| `hologramas.maxLinhas` | `16` | Máximo de linhas por holograma (1–40) |
| `teleporte.esperaSegundos` | `10` | Espera entre teleportes do menu (0–600) |
| `menu.apelidos` | `reino` | Apelidos do `/menu` |
| `menu.site` | endereço do site do autor | Link do botão `link:site` — **troque pelo site do seu servidor** (veja abaixo) |
| `menu.discord` | `/discord convite` | Texto/comando do Discord |
| `menu.abas` | 6 abas: inicio, viajar, lojas, kits, ranking, ajuda | Abas (`id`, `nome`, `tipo` = `itens`/`inicio`/`ranking`, `texto`, `itens[]`) |
| `menu.abas[].itens` | botões padrão | Cada botão: `nome`, `descricao`, `acao` (`comando:<cmd>`, `ir:<destino>`, `aba:<id>`, `link:<url\|site>`) e `permissao` |
| `destinos` | mercado, lojas, minijogos | Lugares do `ir:` (`nome`, `mundo`, `x`, `y`, `z`, `yaw`, `permissao`) — **ajuste ao seu mapa** |

`hologramas.json` — lista `hologramas[]` com `id` (a–z, 0–9, `_`, `-`, até 32), `ligado`, `mundo`, `x`, `y`, `z` (linha de cima) e `linhas[]`. **Não nasce com hologramas**: crie com `/holograma criar`.

**Antes de abrir o servidor, troque estes padrões (vieram do servidor do autor):**
- `menu.site` — o padrão aponta para o site do autor. Ponha o endereço do seu site ou apague o botão de ação `link:site` da aba Ajuda (`menu.abas` › `ajuda` › `itens`). O nome desse botão vem com o nome do site do autor: troque-o ali também.
- `destinos` — as coordenadas de `mercado`, `lojas` e `minijogos` (mundo `minijogos`) são do mapa do autor. Troque pelas suas ou apague; botão `ir:` de destino inexistente não aparece.
- Textos da aba Ajuda e descrições dos botões (ex.: "Bônus diário — R$ 250 + 1 Chave Comum") descrevem a economia do autor: edite em `menu.abas`.
- `{hora}` dos hologramas usa sempre o horário de Brasília (não configurável nesta versão).

Cores: códigos `&` no começo da linha dão a cor da linha (`&6`, `&#FFD84A`…). Evite emoji (a fonte do nome flutuante pode não ter). Recarregar: `/reinoadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` e do `hologramas.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`), com conferência de faixa pela própria classe de config, cópia `.bak`, recarga automática e registro na auditoria do Core. Listas de objetos (abas, botões, destinos, linhas de holograma) aparecem só para leitura — edite-as no arquivo ou com `/holograma`. As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/reinoadm recarregar`.

## Banco de dados (opcional)
Este plugin **não usa banco de dados**: tudo fica em arquivos (`config.json`, `hologramas.json`, textos). Os rankings são lidos dos outros plugins (economia, ImperiumRankup, ImperiumTempo) a cada intervalo.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore** (1.4+ para a tela de Configurações; antes disso funciona igual, sem a tela).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** — ranking de riqueza e saldo pela economia dele; o Guia aparece no Menu do Reino (Outros mods › Guia do Reino).
- **EssentialsPlus** — ranking de riqueza (o mesmo do `/money top`) quando a economia do ImperiumEssentials não está ativa.
- **ImperiumRankup** — galeria dos ranks e marcadores `{rank_N_*}`.
- **ImperiumTempo** — ranking de tempo jogado e marcadores `{tempo_*}`.
- **ImperiumMissoes** — botões de recompensa diária, missões e passe.
- **LuckPerms** — grupos da equipe fora do ranking (`dados.gruposFora`).
- **BetterShopAuction** e **Better LootBox** — botões de lojas, leilão, pedidos e caixas.

**Recomendados**
- ImperiumEssentials (Menu do Reino), ImperiumRankup e ImperiumTempo para os hologramas completos; LuckPerms para as permissões por botão.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` e `ImperiumReino-1.0.3.jar` em `mods/`.
3. Suba o servidor; o `config.json` nasce com os padrões.
4. Ajuste `menu.site`, os `destinos` e as abas (veja "Antes de abrir o servidor"); crie hologramas com `/holograma criar <id> <texto>`.
5. `/reinoadm recarregar`.

## Como traduzir
Os textos ficam em `mods/ImperiumHub_ImperiumReino/idiomas/pt-BR.lang` e `en-US.lang` (copiados do jar no primeiro início). **Nesta versão o `en-US.lang` traz os mesmos textos em português** — para inglês, traduza o `en-US.lang` e ponha `"idioma": "en-US"` no `config.json`. Nomes de abas, botões e destinos ficam no `config.json`. Depois: `/reinoadm recarregar`. Cada chave `cmd.*` é também a descrição do comando no jogo.

## Auditoria e logs
- Início, recarga, contagem de hologramas e falhas (botão com comando que falhou, teleporte, arquivo ilegível) vão para o log do servidor.
- Mudanças feitas pela tela de Configurações do ImperiumCore 1.4+ vão para a auditoria do Core (quem, opção, antes e depois). O `/holograma` não tem registro de auditoria próprio nesta versão.

## Perguntas frequentes
- **Um botão do menu não aparece.** O jogador não tem a permissão do botão, ou o comando dele não existe no servidor (plugin ausente), ou o destino `ir:` não existe.
- **O holograma sumiu quando todos saíram do spawn.** É normal: ele nasce de novo quando alguém chega perto. Use `hologramas.manterChunks: true` para mantê-lo sempre.
- **Posso usar várias cores na mesma linha?** Não: o nome flutuante do Hytale tem uma cor por linha; vale o código do começo.
- **Por que o administrador não aparece no ranking?** Grupos em `dados.gruposFora` e nicks em `dados.nicksFora` ficam fora.
- **Reiniciei e o holograma duplicou?** Não deveria: as linhas não são gravadas no mundo. Use `/holograma varrer` e `/holograma limpar` se notar sobras.
- **`/menu` e `/painel` são a mesma coisa?** Não: `/menu` é o Guia do Reino deste plugin; `/painel` é o Menu do Reino do ImperiumEssentials, que mostra o Guia como uma das opções.

## Histórico de versões
- **1.0.5** (23/12/2026) — textos e valores padrão neutros (sem o nome, site ou loja do servidor de origem — o seu vai no config e em `idiomas/`).
- **1.0.3** (23/12/2026) — `config.json` e `hologramas.json` editáveis pela tela de Configurações do ImperiumCore 1.4+.
- **1.0.2** (22/12/2026) — ranking de riqueza pela economia do ImperiumEssentials quando ela está ativa.
- **1.0.1** (22/12/2026) — botões padrão de Arena PvP, Temporada e Gincana (somem sem o plugin).
- **1.0.0** (22/12/2026) — primeira versão: hologramas com dados ao vivo, Guia do Reino em tela própria, teleporte e `/holograma`.

## Licença
Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
