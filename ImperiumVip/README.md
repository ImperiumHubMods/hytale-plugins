![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumVip-1.2.4)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumvip)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumVip — Passe VIP com prazo no LuckPerms, avisos, bônus, tag no chat e vagas reservadas

> Versão 1.2.4 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Transforma um grupo do LuckPerms (padrão `vip`) num **Passe VIP com prazo**. Dar o Passe de novo **soma** os dias ao prazo que já
existe; quando o prazo acaba, o LuckPerms tira o grupo e as vantagens (as permissões que moram no grupo) somem sozinhas. Funciona com
o jogador offline.

O jogador vê a situação com `/vip`: até quando vai o Passe, quantos dias faltam e a lista de vantagens. Ele recebe avisos alguns dias
antes de vencer (3 e 1 dia no padrão) e quando acaba, com título na tela. Cada Passe vindo de uma compra (motivo `loja-…`) dá um
**bônus de boas-vindas** (comandos de console configuráveis); se o jogador estiver offline, o bônus fica guardado para o próximo login.

No chat, a expansão do PlaceholderAPI `imperiumvip` põe uma **tag VIP** e uma cor de mensagem. Com o servidor quase cheio, as últimas
vagas ficam **reservadas** para VIP e equipe.

## Recursos
- Prazo por nó temporário do LuckPerms (soma ao dar de novo); VIP dado à mão sem prazo é tratado como permanente e não é mexido.
- Tetos de dias por comando e acumulado (protege contra digitação errada).
- **Nada em dobro:** cada dar, tirar e bônus é uma operação única do ImperiumCore, com uma marca gravada no próprio LuckPerms; o mesmo
  pedido `loja-…` não soma duas vezes e o mesmo `estorno-…` não tira duas vezes.
- Bônus ao receber (online na hora, offline no próximo login); estorno cancela um bônus que ainda não saiu.
- Avisos antes de vencer e ao acabar, com título na tela; comandos ao terminar (opcional).
- Placeholders: `%imperiumvip_tag%`, `%imperiumvip_cor%`, `%imperiumvip_ativo%`, `%imperiumvip_dias%`, `%imperiumvip_ate%`.
- Vagas reservadas, decididas antes de o jogador entrar.
- Histórico por jogador (quem deu/tirou, dias, motivo).
- API pública (`br.com.imperiumhub.vip.ApiVip.expira(uuid)` / `ativo(uuid)`) para outros plugins.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/vip` — **Passe VIP**: situação (ativo até quando, dias restantes, permanente ou sem Passe), as vantagens e o botão **Ver link da
  loja** (manda o link no chat; só aparece com `loja` preenchida). `/vip vantagens` continua no chat.
- `/vipadm` — **painel da equipe**, com as abas **Jogadores** (VIPs ativos, escolher o jogador online ou pelo nick, situação e
  histórico; **Dar** 7/30/90 dias, **Tirar** 7/30 dias ou **Remover**, com motivo obrigatório e confirmação) e **Saúde** (registro de
  auditoria, pendências e últimos avisos/erros; detalhes só com `imperiumcore.auditoria`).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Meu perfil › Passe VIP** e **Equipe › Passe VIP (equipe)**. O cartão do
jogador mostra os dias de Passe e ganha o selo "vence em N d" na última semana.

As telas seguem o molde padrão das telas Imperium: caminho no topo, abas, **Voltar**, **Voltar ao menu** (só com o ImperiumEssentials)
e **Fechar**; ação perigosa pede **Confirmar/Cancelar**. A tela chama o mesmo serviço do comando e usa o idioma do jogo de quem vê.
`"tela": false` no config volta ao texto no chat.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /vip (apelido `/passevip`) | `/vip` | Situação do seu Passe e vantagens | livre | Tela |
| vantagens | `/vip vantagens` | Só a lista de vantagens | livre | Chat |

### Administração (`imperiumvip.admin`; o console pode tudo)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /vipadm | `/vipadm` | Abre o painel da equipe | `imperiumvip.admin` | Tela |
| status | `/vipadm status` | Resumo do plugin | `imperiumvip.admin` | Chat |
| recarregar | `/vipadm recarregar` | Relê config e textos | `imperiumvip.admin` | Chat |
| saude | `/vipadm saude` | Registro de auditoria, operações pendentes e últimos avisos/erros | `imperiumvip.admin` | Chat |
| lista | `/vipadm lista` | Lista os VIPs (até 30) | `imperiumvip.admin` | Chat |
| ver | `/vipadm ver <nick>` | Situação, concessões, bônus pendente e últimos eventos | `imperiumvip.admin` | Chat |
| dar | `/vipadm dar <nick> <dias> <motivo>` | Soma dias ao Passe (motivo começando com `loja` dá o bônus) | `imperiumvip.admin` | Chat |
| tirar | `/vipadm tirar <nick> <dias> <motivo>` | Tira dias do Passe | `imperiumvip.admin` | Chat |
| remover | `/vipadm remover <nick>` | Remove o Passe com prazo (cancela bônus pendentes) | `imperiumvip.admin` | Chat |

`<nick>` também aceita o UUID. `<motivo>` sem espaços, só `A–Z a–z 0–9 _ . -`, até 60 caracteres. Uma loja externa pode entregar pelo
console com `vipadm dar {uuid} {dias} loja-{pedido}` e estornar com `vipadm tirar {uuid} {dias} estorno-{pedido}`; se a entrega
falhar (LuckPerms fora, teto, VIP permanente), o comando termina com erro para a fila da loja tentar de novo.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumvip.admin` | Administradores | Todo o `/vipadm` |
| `imperiumvip.vaga` | Grupo VIP e equipe | Entrar nas vagas reservadas (nó configurável em `vagas.permissao`) |

O Passe em si é o **grupo do LuckPerms** (`vip` no padrão), dado pelo plugin com prazo: ponha nele as permissões das vantagens.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumVip/config.json`. Recarregar: `/vipadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `idiomaDoJogador` | `true` | Cada jogador vê no idioma do próprio jogo; `false` = todos no `idioma` |
| `prefixo` | `&8[&e✦ VIP&8] &r` | Prefixo das mensagens |
| `fusoHorario` | `America/Sao_Paulo` | Fuso das datas — ponha o fuso do seu servidor |
| `grupo` | `vip` | Grupo do LuckPerms que é o Passe |
| `loja` | vazio | Endereço da sua loja (sem `https://`), mostrado no `/vip`, nos avisos e no aviso de servidor cheio |
| `tela` | `true` | `/vip` e `/vipadm` abrem a tela; `false` = texto no chat |
| `diasMaxPorComando` | `400` | Teto de dias por comando (1–3650) |
| `diasMaxAcumulado` | `1100` | Teto do prazo acumulado (no mínimo o teto por comando; até 36500) |
| `avisarDiasAntes` | `[3, 1]` | Dias antes do fim em que avisa (1–60) |
| `minutosVerificar` | `5` | Intervalo da verificação dos VIPs online (1–60; só muda reiniciando) |
| `comandosAoReceber` | vazio (exemplo: `lootbox givekey {nick} lendaria 1`) | Comandos de console a cada Passe de compra (`{nick}`, `{uuid}`) |
| `comandosAoTerminar` | vazio | Comandos de console quando o Passe acaba |
| `vagas.ativo` | `true` | Liga as vagas reservadas |
| `vagas.reservadas` | `5` | Vagas do máximo do servidor só para VIP/equipe (0–50) |
| `vagas.permissao` | `imperiumvip.vaga` | Nó que também entra nas vagas |
| `chat.tag` | `<#FFD700><bold>[✦ VIP]</bold></#FFD700> ` | Valor de `%imperiumvip_tag%` |
| `chat.corVip` | `#FFF3B0` | Valor de `%imperiumvip_cor%` para VIP |
| `chat.corNormal` | `#AAAAAA` | Valor de `%imperiumvip_cor%` para os demais |
| `vantagens` | lista de exemplo | Texto das vantagens no `/vip` |

**Ajuste antes de abrir o servidor:**
- `loja` — ponha o endereço da sua loja ou deixe vazio (aí o link não aparece).
- `vantagens` — a lista de fábrica é só um exemplo genérico (tag, vaga reservada). Reescreva com o que o seu grupo
  `vip` realmente dá.
- `comandosAoReceber` — vazio de fábrica (1.2.4); exemplo: `lootbox givekey {nick} lendaria 1` dá 1 chave do Better LootBox.

Dados: `dados/vip.json` (com `.bak`; ilegível não é sobrescrito). A verdade do prazo é sempre o LuckPerms. Textos:
`idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. Opções que
rodam comando ou concedem acesso (`comandosAoReceber`, `comandosAoTerminar`, `grupo`, `vagas.permissao`) só mudam com
`imperiumcore.config.comandos`; `minutosVerificar` só vale reiniciando.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumvip`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/vipadm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos (`dados/vip.json`) e o prazo no LuckPerms. Passe, avisos, bônus, tag, vagas,
  telas e auditoria funcionam normalmente.
- **Com banco MariaDB/MySQL:** o ImperiumCore copia (espelha) a ficha de cada jogador (prazo visto, avisos, bônus pendentes, histórico)
  para a tabela `vip_espelho`, para um site, painel ou backup. O **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do
  banco. Só o que mudou é gravado; se o banco cair, a pendência é reenviada sozinha quando ele voltar.

Para ligar: crie `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true`, `"segundos"` e o bloco `"banco"` (`host`, `porta`,
`base`, `usuario`, `senha`) e crie a tabela no seu banco (o plugin não cria a tabela sozinho):

```sql
CREATE TABLE IF NOT EXISTS vip_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Para desligar: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.2` (1.4+ para o painel de configurações).
- **LuckPerms** — declarado como opcional, mas **na prática necessário**: o Passe mora nele; sem ele o Passe não pode ser dado nem
  tirado.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** — Passe no Menu do Reino (Meu perfil e Equipe), dias no cartão do jogador, selo de vencimento e **Voltar ao
  menu** nas telas.
- **PlaceholderAPI** — tag e cor do VIP no chat de qualquer plugin que resolva placeholders.
- **EssentialsPlus** — formato do chat com os placeholders do VIP.
- **Better LootBox** — chave do bônus de boas-vindas padrão.

**Recomendados**
- LuckPerms + PlaceholderAPI · uma loja que rode comandos de console para entregar o Passe automaticamente · ImperiumTumulo (baú de
  casa como vantagem VIP).

## Não use junto com

Nenhum conflito conhecido com mods de terceiros até esta versão. Achou um? Abra uma issue no GitHub.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.3.2+), LuckPerms e `ImperiumVip-1.2.3.jar` em `mods/` (PlaceholderAPI se quiser a tag no chat).
3. Crie o grupo `vip` no LuckPerms com as permissões das vantagens; dê `imperiumvip.vaga` ao `vip` e à equipe e `imperiumvip.admin` à
   equipe.
4. Ponha `%imperiumvip_tag%` no formato do chat (ex.: EssentialsPlus).
5. Suba o servidor e ajuste `loja`, `vantagens` e `comandosAoReceber` pela tela de Configurações (Core 1.4+) ou no `config.json` +
   `/vipadm recarregar`.

Desfazer: tirar o jar **e** os placeholders do formato do chat (senão aparecem crus). Os prazos já dados continuam no LuckPerms até
vencer (`lp user <nick> parent removetemp vip` para tirar antes).

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Na primeira partida o plugin copia os dois para `mods/ImperiumHub_ImperiumVip/idiomas/`; edite a cópia e
use `/vipadm recarregar`. Chave que faltar vem do arquivo original. Telas, respostas e avisos seguem o idioma do jogo de quem recebe
(pt → pt-BR, en → en-US). Outros idiomas sem recompilar (ImperiumCore 1.3.1+): `/imperiumcore idioma exportar ImperiumVip` → copie
`idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` → `/imperiumcore idioma conferir ImperiumVip <codigo>` →
reinicie. As descrições dos comandos no `/help` só existem em pt-BR e en-US.

## Auditoria e logs
O Passe grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu
do Reino › Equipe):
- `vip.dar` / `vip.tirar` — quem (tela, comando, console ou loja), alvo, dias, motivo, grupo, prazo antes/depois, id da operação;
  recusas com o motivo.
- `vip.remover` (prazo antes, bônus cancelados), `vip.expirar` (online ou offline, comandos ao terminar), `vip.bonus` (nº do bônus,
  comandos, id da operação).
- Equipe: `admin.recarregar`, `admin.painel.abrir`, `admin.saude.ver`; `operacao.retomar` na conferência depois de uma queda.

**Nada entregue em dobro:** cada dar, tirar e bônus é uma operação única do Core, gravada como pendente **antes** de mexer no
LuckPerms. A escrita no LuckPerms leva uma marca da operação, que é a prova usada para concluir depois de uma falha ou queda; sem
certeza, a operação fica **pendente para a equipe** em `/auditoria` › Operações — nunca repetida nem desfeita sozinha. Clique duplo,
dois admins juntos ou a fila da loja reenviando respondem "pedido repetido — nada mudou". Para dar de novo de propósito, mude o motivo
ou espere uns 2 minutos.

**Modo seguro:** se o diário da auditoria parar de gravar, o que cria valor (dar/estender o Passe, bônus) é recusado, com aviso a quem
pediu e à equipe; o que tira benefício (fim do Passe, estorno) sempre aplica e fica registrado.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumVip/AAAA-MM-DD.jsonl`, com o id da operação. Comando
de bônus que estourou o tempo aparece como `[INCERTO] … — confira à mão` e não é repetido.

## Perguntas frequentes
- **Comprei de novo, perdi os dias que tinha?** Não: os dias novos somam ao prazo atual.
- **Ganhei o Passe offline. E o bônus?** Fica guardado e é entregue no próximo login.
- **Dei o Passe pela equipe e não veio bônus.** O bônus só sai com motivo começando com `loja` (compra).
- **O servidor estava cheio e eu entrei.** Com o Passe ativo (ou `imperiumvip.vaga`), você usa as vagas reservadas.
- **Dei VIP com `lp ... parent add vip` e o plugin diz "permanente".** Sem prazo, o plugin não mexe.
- **A loja entregou duas vezes o mesmo pedido?** Não soma: o mesmo `loja-<pedido>` responde "já entregue".
- **"Registro de auditoria indisponível: ação bloqueada".** É o modo seguro do ImperiumCore: dar o Passe e o bônus ficam bloqueados até
  o registro voltar (veja a aba Saúde).
- **O chat mostra `%imperiumvip_tag%` cru.** Falta o PlaceholderAPI, ou o jar foi tirado sem limpar o formato do chat.

## Histórico de versões
- **1.2.4** (23/12/2026) — moeda do ImperiumCore 1.4.4; status, recarregar e lista do ADM nos dois idiomas; `vantagens` de exemplo genérico e `comandosAoReceber` vazio de fábrica.
- **1.2.3** (23/12/2026) — textos e valores padrão neutros: `loja` vazia de fábrica e aviso de servidor cheio sem o nome do servidor de
  origem.
- **1.2.2** — opções editáveis no painel de configurações do ImperiumCore 1.4+.
- **1.2.1** — revisão de segurança: marca da operação no LuckPerms nunca apagada, desfazer só com prova, bônus só sai da fila com a
  operação concluída; exige ImperiumCore 1.3.2+.
- **1.2.0** — auditoria central do ImperiumCore, operação única em dar/tirar/bônus, modo seguro, idiomas da comunidade, log técnico e
  aba Saúde.
- **1.1.0** — telas do `/vip` e do `/vipadm`, entrada no Menu do Reino, textos pt-BR e en-US, autocompletar de nick.
- **1.0.1–1.0.2** — correções de revisão de segurança (pedido da loja nunca soma duas vezes) e espelho opcional no banco.
- **1.0.0** — primeira versão.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode
configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório
oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumBanco/icone.png" alt="" width="32"> | [ImperiumBanco](../ImperiumBanco/README.md) | Banco do jogador, com extrato e rendimento diário. |
| <img src="../ImperiumEspaco/icone.png" alt="" width="32"> | [ImperiumEspaco](../ImperiumEspaco/README.md) | Migrado: agora vem dentro do ImperiumPortal. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.md) | Comandos essenciais: economia, casas, warps, kits, punições. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.md) | Itens VIP especiais presos ao dono. |
| <img src="../ImperiumTerreno/icone.png" alt="" width="32"> | [ImperiumTerreno](../ImperiumTerreno/README.md) | Opções extras para terrenos (SimpleClaims). |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.md) | Recompensas por voto em listas de servidores. |
