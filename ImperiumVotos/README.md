![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumVotos-1.3.4)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumvotos)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumVotos — recompensas por voto, voto offline, festa de votos, sequência e ranking mensal

> Versão 1.3.4 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Recompensa quem vota no servidor nas listas de servidores. O protocolo de votação (Votifier V1/V2, HTTP, validação e duplicados) fica
com o **JHS-Votifier**; este plugin ouve cada voto aceito e cuida de tudo que vem depois: recompensa, anúncio, festa, sequência e
ranking.

Se o jogador estiver **offline**, o voto conta na hora (ranking, sequência e festa) e a recompensa fica guardada até ele entrar. A cada N
votos do servidor acontece uma **festa de votos** com prêmios para todos que estão online. Votar dias seguidos forma uma **sequência**
com marcos (3, 7 e 30 dias no padrão). A tela `/votar` mostra os links das listas, se você já votou hoje em cada uma, seus votos e a
festa; `/topvotos` mostra o ranking do mês.

Quem está online e ainda não votou recebe um lembrete. Tudo é seguro contra nick ou nome de lista malicioso: valores com caracteres
proibidos nunca vão para comandos, e cada voto é pago uma vez só.

## Recursos
- Recebe votos do JHS-Votifier (evento `VoteEvent`); o IP do votante nunca é lido.
- Recompensas por comandos de console com `{nick}`, `{uuid}`, `{site}`, `{sequencia}`.
- Voto offline guardado (30 dias no padrão) e entregue no login; nick nunca visto é guardado até o 1º login.
- Festa de votos com contagem regressiva no chat, comandos globais e por jogador.
- Sequência de dias com marcos e anúncio.
- Ranking mensal (guarda 24 meses por jogador).
- Lembrete para quem não votou hoje.
- Links clicáveis e "já votou hoje" por lista.
- Lista desconhecida: conta como `OutraLista` (configurável) ou é descartada.
- Validação de nick (`^[A-Za-z0-9_]{3,16}$`) e de todo valor usado em comando.
- Nada pago em dobro: voto, sequência e festa são operações únicas do ImperiumCore.
- API de leitura (`br.com.imperiumhub.votos.api.ApiVotos`) para outros plugins.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
`/votar` abre a tela em abas:
- **Votar** — listas, se você já votou hoje em cada uma, seus votos (mês, total, sequência) e a barra da festa; o botão de cada lista
  manda o link clicável no chat.
- **Ranking do mês** — `/topvotos` abre direto nela.
- **Admin** — com `imperiumvotos.admin` (`/votosadmin` sem subcomando): estado, recarregar, forçar festa e voto de teste (só com `permitirTestes`).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Kits e recompensas › Votar no servidor** (com o selo "votar hoje" enquanto
você não votou) e **Kits e recompensas › Ranking de votos**; administração em **Equipe › Votos (admin)**.

As telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu**
(só com o ImperiumEssentials) e **Fechar**; ação perigosa pede confirmação. A tela usa o idioma do jogo de quem vê e nunca libera mais
do que os comandos.

## Comandos
### Jogadores (livres)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /votar | `/votar` | Listas, votos de hoje, seus votos e a festa | livre | Tela |
| links | `/votar links` | A lista de links clicáveis no chat | livre | Chat |
| /topvotos | `/topvotos` | Top do mês e sua posição | livre | Tela |

### Administração (`imperiumvotos.admin`; o console sempre pode)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /votosadmin | `/votosadmin` | Abre a aba Admin | `imperiumvotos.admin` | Tela |
| status | `/votosadmin status` | Resumo do plugin e do receptor | `imperiumvotos.admin` | Chat |
| recarregar | `/votosadmin recarregar` | Relê config, idiomas e dados | `imperiumvotos.admin` | Chat |
| testar | `/votosadmin testar <nick> [--site=<lista>] [--momento=<ms>]` | Simula um voto de verdade (conta e dá recompensa; padrão `Teste`); o mesmo nick + lista + momento não paga em dobro. Só com `permitirTestes` (servidor de testes) | `imperiumvotos.admin` | Chat |
| festa | `/votosadmin festa` | Força uma festa agora (não mexe no contador) | `imperiumvotos.admin` | Chat |

O `/testvote` do JHS-Votifier também passa por este plugin.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumvotos.admin` | Administradores | Todo o `/votosadmin` e a aba Admin |

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumVotos/config.json` (nasce com 7 listas públicas e **links vazios**, sem comandos de recompensa).
Recarregar: `/votosadmin recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&6Votos&8] &r` | Prefixo das mensagens no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso do "dia" (voto de hoje, sequência, mês do ranking) |
| `sites[]` | Hyvote, HytaleServerIndex, Hylist.io, HytaleTop100, HytaleServers.club, hytaleserverlist.me, hytale-servers.com | Listas do `/votar`, na ordem; cada uma com `nome`, `link` (vazio = "em breve"), `servico` (nome que a lista manda no voto) e `chave` (id curto) |
| `recompensas.comandos` | vazio | Comandos de console a cada voto (offline: rodam quando o jogador entrar) |
| `recompensas.mensagem` | vazio (texto padrão) | Mensagem ao receber |
| `festa.ativo` | `true` | Liga a festa de votos |
| `festa.votosNecessarios` | `50` | Votos do servidor por festa |
| `festa.anunciarFaltando` | `[10, 5, 3, 1]` | Avisos de quantos votos faltam |
| `festa.comandosPorJogador` | vazio | Comandos para cada jogador online na festa |
| `festa.comandosGlobais` | vazio | Comandos rodados uma vez na festa |
| `sequencia.ativo` | `true` | Liga a sequência de dias |
| `sequencia.marcos[]` | 3 (sem anúncio), 7 e 30 (com anúncio), sem comandos | Marcos (`dias`, `comandos`, `anunciar`) |
| `lembrete.ativo` | `true` | Lembrete para quem não votou hoje |
| `lembrete.minutos` | `30` | Repete o lembrete a cada tantos minutos (mínimo 5) |
| `lembrete.segundosAoEntrar` | `60` | Primeiro lembrete depois de entrar (mínimo 5) |
| `offline.diasGuardar` | `30` | Dias que a recompensa de um voto offline fica guardada |
| `offline.segundosAposEntrar` | `5` | Espera depois do login antes de entregar |
| `offline.maxPorEntrega` | `20` | Recompensas guardadas entregues por vez |
| `anuncio.ativo` | `true` | Avisa todos no chat quando alguém vota |
| `aceitarListaDesconhecida` | `true` | Conta votos de listas não cadastradas |
| `nomeListaDesconhecida` | `OutraLista` | Nome usado para elas |
| `topTamanho` | `10` | Tamanho do ranking (1–50) |
| `segundosPorComando` | `10` | Espera máxima de cada comando de console |
| `segundosSalvar` | `30` | Intervalo de gravação no disco (mínimo 5) |
| `permitirTestes` | `false` | Libera o voto de teste (só servidor de testes; deixe `false`) |

Variáveis: `{nick}`, `{uuid}`, `{site}`, `{sequencia}`, e na festa `{votos}` e `{festa}`. Comandos sem a barra inicial. Prêmio em
dinheiro (`money add {nick} 100`) com o ImperiumEssentials 1.4.2+ ganha sozinho uma referência única e nunca credita duas vezes.
Dados: `dados/votos.json` (troca atômica + `.bak`; ilegível não é sobrescrito). Textos: `idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

**Cabeçalho do `/votar`:** vem neutro ("Vote no servidor"). Para pôr o nome do seu servidor, edite as chaves `votar.cabecalho` e
`tela.cab-votar` dos arquivos em `idiomas/` e use `/votosadmin recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. Os
comandos de recompensa (que rodam no console) só mudam com `imperiumcore.config.comandos`; listas de objetos (`sites[]`, marcos)
aparecem só para leitura e se editam no arquivo.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumvotos`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/votosadmin recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivo (`dados/votos.json`). Votos, recompensas, festa, sequência, ranking, telas e
  auditoria funcionam normalmente.
- **Com banco MariaDB/MySQL:** o ImperiumCore copia (espelha) os dados para a tabela `votos_espelho`, para um site, painel ou backup:
  `jogador` (total, meses, sequência, por lista), `sem_dono` (recompensas esperando), `festa`, `servidor_mes` e `servidor_total`. O
  **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do banco. Só o que mudou é gravado; se o banco cair, a pendência é
  reenviada sozinha quando ele voltar.

Para ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true`, `"segundos"` e o bloco `"banco"` (`host`, `porta`,
`base`, `usuario`, `senha`). O plugin não cria a tabela: crie-a uma vez no seu banco com este comando:

```sql
CREATE TABLE IF NOT EXISTS votos_espelho (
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
- **JHS-Votifier** — recebe os votos das listas (na prática necessário: sem ele, só o voto de teste). Desligue nele as recompensas,
  anúncios, festa, sequência e voto offline próprios para não premiar em dobro.
- **ImperiumEssentials** (1.4.2+) — aparece no **Menu do Reino** (categoria Kits e recompensas, com o selo "votar hoje"; o painel em
  Equipe), a tela ganha **Voltar ao menu** e o prêmio em dinheiro por console nunca credita duas vezes.
- **LuckPerms** — dar `imperiumvotos.admin` à equipe e autocompletar dos nós.

**Recomendados**
- **ImperiumMissoes** (missões de voto) · qualquer economia para prêmios em dinheiro.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| JHS-Votifier | Conflito | Ele é o receptor dos votos e deve ficar instalado, mas tem recompensas, anúncio, lembrete, festa, sequência e voto offline próprios. Com eles ligados, o jogador recebe prêmio e aviso em dobro (a sequência dele chega a disparar o mesmo voto duas vezes). | Use o JHS-Votifier só como receptor: desligue nele as recompensas, o anúncio e o lembrete no chat, a festa, a sequência e os votos offline. |
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: a parte em dinheiro da recompensa não é creditada (fica registrada no log); o resto da recompensa sai normalmente. Nada é pago em dobro. | Para prêmios em dinheiro, use o ImperiumEssentials 1.4.2+ como dono do `/money`; senão, prefira prêmios em itens ou chaves. |

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore`, `JHS-Votifier` e `ImperiumVotos-1.3.3.jar` em `mods/`.
3. No JHS-Votifier, desligue as recompensas, anúncios, festa, sequência e votos offline dele.
4. Suba o servidor; preencha `sites[].link`, `recompensas.comandos` e os comandos da festa e dos marcos; se quiser, ponha o nome do seu
   servidor em `votar.cabecalho` e `tela.cab-votar` (pasta `idiomas/`).
5. `/votosadmin recarregar`. No 1º voto real de cada lista, confira no log o nome do serviço e ajuste `sites[].servico` se precisar.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Na primeira partida o plugin copia os dois para `mods/ImperiumHub_ImperiumVotos/idiomas/`; edite a cópia
e use `/votosadmin recarregar`. Chave que faltar vem do arquivo original. Cada jogador vê as telas e respostas no idioma do próprio jogo
(pt → pt-BR, en → en-US; outro → o padrão do servidor). Outros idiomas sem recompilar (ImperiumCore 1.3.1+):
`/imperiumcore idioma exportar ImperiumVotos` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` →
`/imperiumcore idioma conferir ImperiumVotos <codigo>` → reinicie.

## Auditoria e logs
O plugin grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu
do Reino › Equipe), com o motivo de cada recusa:
- `voto.receber` (ok ou recusado: nick inválido, lista desconhecida, nome de lista inválido), `voto.vincular` (votos de nick nunca visto
  contados no 1º login), `voto.expirar` (recompensas guardadas que venceram).
- `recompensa.voto`, `recompensa.sequencia`, `recompensa.festa`, `recompensa.festa-global`, `festa.votos`.
- `operacao.retomar` (conferência depois de uma queda) e equipe: `admin.painel`, `admin.recarregar`, `admin.festa`, `admin.testar`.

**Nada pago em dobro:** cada voto vira uma operação única do Core com id tirado do próprio voto (jogador + lista + horário); sequência e
festa também. A recompensa guardada só sai da lista quando a prova é gravada; depois de uma queda, o que não tiver prova fica **pendente
para a equipe** em `/auditoria` › Operações — nunca repetido nem desfeito sozinho.

**Modo seguro:** se o diário da auditoria parar de gravar, nenhuma recompensa é paga (as guardadas continuam guardadas), a festa daquele
momento não é paga e o teste/festa forçada ficam recusados; contagem, ranking, consultas e telas continuam. **Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumVotos/AAAA-MM-DD.jsonl`.

## Perguntas frequentes
- **Votei offline. Perdi a recompensa?** Não: o voto conta na hora e a recompensa sai quando você entrar.
- **Votei e nada aconteceu.** Confira se o JHS-Votifier recebeu o voto e se o nome da lista bate com `sites[].servico`.
- **Uma lista nova mandou voto.** Com `aceitarListaDesconhecida: true`, conta como `OutraLista`; cadastre-a depois pelo nome do log.
- **Quando acontece a festa?** A cada `festa.votosNecessarios` votos do servidor; o chat avisa quando faltar pouco.
- **O `/votosadmin testar` é recusado.** O teste entrega recompensa de verdade, por isso vem desligado; ligue `permitirTestes` só num
  servidor de testes.

## Histórico de versões
- **1.3.4** (23/12/2026) — `/votosadmin status` e `recarregar` nos dois idiomas (no idioma de quem pediu).
- **1.3.3** (23/12/2026) — textos e valores padrão neutros (sem o nome, site ou loja do servidor de origem — o seu vai no config e em `idiomas/`).
- **1.3.2** — opções editáveis no painel de configurações do ImperiumCore 1.4+.
- **1.3.1** — revisão de segurança: recompensa guardada só sai da lista quando a prova é gravada; economia conferida; teste só com
  `permitirTestes`.
- **1.3.0** — auditoria central do ImperiumCore, operação única em voto/sequência/festa, modo seguro, idioma por jogador e log técnico.
- **1.2.0** — telas (Votar, Ranking do mês, Admin) e entrada no Menu do Reino.
- **1.1.x** — espelho opcional no banco (MariaDB/MySQL) e correções.
- **1.0.0** — primeira versão: recompensas, voto offline, festa, sequência e ranking.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.md) | Chat e avisos entre o servidor e o Discord. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.md) | Comandos essenciais: economia, casas, warps, kits, punições. |
| <img src="../ImperiumLive/icone.png" alt="" width="32"> | [ImperiumLive](../ImperiumLive/README.md) | Migrado: agora vem dentro do ImperiumDiscord. |
| <img src="../ImperiumTempo/icone.png" alt="" width="32"> | [ImperiumTempo](../ImperiumTempo/README.md) | Ranking de tempo jogado, com prêmios. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.md) | VIP com prazo (LuckPerms). |
