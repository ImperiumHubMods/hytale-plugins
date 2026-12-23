<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumVip — Passe VIP com prazo no LuckPerms, avisos, bônus, tag no chat e vagas reservadas

> Versão 1.2.2 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Transforma um grupo do LuckPerms (padrão `vip`) num **Passe VIP com prazo**. Dar o Passe de novo **soma** os dias ao prazo que já existe; quando o prazo acaba, o LuckPerms tira o grupo e as vantagens (as permissões que moram no grupo) somem sozinhas. Funciona com o jogador offline.

O jogador vê a situação com `/vip`: até quando vai o Passe, quantos dias faltam e a lista de vantagens. Ele recebe avisos alguns dias antes de vencer (3 e 1 dia no padrão) e quando acaba, com título na tela. A cada Passe recebido há um **bônus de boas-vindas** (comandos de console configuráveis); se o jogador estiver offline, o bônus fica guardado para o próximo login.

No chat, a expansão do PlaceholderAPI `imperiumvip` põe uma **tag VIP** e uma cor de mensagem. Com o servidor quase cheio, as últimas vagas ficam **reservadas** para VIP e equipe.

## Recursos
- Prazo por nó temporário do LuckPerms (soma ao comprar de novo); VIP dado à mão sem prazo é tratado como permanente e não é mexido.
- Tetos de dias por comando e acumulado (protege contra digitação errada).
- **Nada em dobro:** cada dar, tirar e bônus é uma operação única do ImperiumCore; o mesmo pedido `loja-…` não soma duas vezes e o mesmo `estorno-…` não tira duas vezes.
- Bônus ao receber (online na hora, offline no próximo login); estorno cancela o bônus que ainda não saiu.
- Avisos antes de vencer e ao acabar, com título na tela; comandos ao terminar (opcional).
- Placeholders: `%imperiumvip_tag%`, `%imperiumvip_cor%`, `%imperiumvip_ativo%`, `%imperiumvip_dias%`, `%imperiumvip_ate%`.
- Vagas reservadas antes da entrada do jogador.
- Histórico por jogador (quem deu/tirou, dias, motivo).
- API pública (`br.com.imperiumhub.vip.ApiVip.expira(uuid)` / `ativo(uuid)`) para outros plugins.

## Telas
- **`/vip`** abre a tela do Passe: situação (ativo até quando, dias restantes, permanente ou sem Passe), as vantagens e o botão **"Ver link da loja"** (manda o link clicável no chat). `/vip vantagens` continua no chat.
- **`/vipadm`** (equipe) abre o painel: VIPs ativos, escolher o jogador (online ou pelo nick), ver situação e histórico, e **Dar** (7/30/90 dias), **Tirar** (7/30 dias) ou **Remover** — com motivo obrigatório e confirmação; aba **Saúde** (registro de auditoria, pendências e últimos erros).
- **Com o ImperiumEssentials:** Menu do Reino (`/painel`) › **Meu perfil › Passe VIP** e **Equipe › Passe VIP (equipe)**; o cartão do jogador mostra os dias de Passe e ganha o selo "vence em N d" na última semana; as telas ganham **Voltar** e **Menu do Reino**.
- `"tela": false` no config volta ao texto no chat.

## Comandos
### Jogadores (livres)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /vip (apelido `/passevip`) | `/vip` | Situação do seu Passe e vantagens | nenhuma | Tela |
| /vip vantagens | `/vip vantagens` | Só a lista de vantagens | nenhuma | Chat |

### Administração (`imperiumvip.admin`; o console pode tudo)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| vipadm | `/vipadm` | Abre o painel da equipe | imperiumvip.admin | Tela |
| status | `/vipadm status` | Resumo do plugin | imperiumvip.admin | Chat |
| recarregar | `/vipadm recarregar` | Relê config e textos | imperiumvip.admin | Chat |
| saude | `/vipadm saude` | Registro de auditoria, operações pendentes e últimos avisos/erros | imperiumvip.admin | Chat |
| lista | `/vipadm lista` | Lista os VIPs (até 30) | imperiumvip.admin | Chat |
| ver | `/vipadm ver <nick>` | Situação, concessões, bônus pendente e últimos eventos | imperiumvip.admin | Chat |
| dar | `/vipadm dar <nick> <dias> <motivo>` | Soma dias ao Passe (motivo começando com `loja` dá o bônus) | imperiumvip.admin | Chat |
| tirar | `/vipadm tirar <nick> <dias> <motivo>` | Tira dias do Passe | imperiumvip.admin | Chat |
| remover | `/vipadm remover <nick>` | Remove o Passe com prazo | imperiumvip.admin | Chat |

`<nick>` também aceita o UUID. `<motivo>` sem espaços, só `A–Z a–z 0–9 _ . -`, até 60 caracteres. Uma loja externa pode entregar pelo console com `vipadm dar {uuid} {dias} loja-{pedido}` (e estornar com `vipadm tirar … estorno-{pedido}`).

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumvip.admin` | Administradores | Todo o `/vipadm` |
| `imperiumvip.vaga` | Grupo VIP e equipe | Entrar nas vagas reservadas (nó configurável em `vagas.permissao`) |

O Passe em si é o **grupo do LuckPerms** (`group.vip` no padrão), dado pelo plugin com prazo: ponha nele as permissões das vantagens.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumVip/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `idiomaDoJogador` | `true` | Cada jogador vê no idioma do próprio jogo; `false` = todos no `idioma` |
| `prefixo` | `&8[&e✦ VIP&8] &r` | Prefixo das mensagens |
| `fusoHorario` | `America/Sao_Paulo` | Fuso das datas — **ponha o fuso do seu servidor** |
| `grupo` | `vip` | Grupo do LuckPerms que é o Passe |
| `loja` | endereço da loja do autor | Endereço mostrado no `/vip` e no aviso de servidor cheio — **troque pelo seu** (veja abaixo) |
| `tela` | `true` | `/vip` e `/vipadm` abrem a tela; `false` = texto no chat |
| `diasMaxPorComando` | `400` | Teto de dias por comando (1–3650) |
| `diasMaxAcumulado` | `1100` | Teto do prazo acumulado |
| `avisarDiasAntes` | `[3, 1]` | Dias antes do fim em que avisa (1–60) |
| `minutosVerificar` | `5` | Intervalo da verificação (1–60; só muda reiniciando) |
| `comandosAoReceber` | `lootbox givekey {nick} lendaria 1` | Comandos de console ao receber o Passe (`{nick}`, `{uuid}`) |
| `comandosAoTerminar` | vazio | Comandos de console quando o Passe acaba |
| `vagas.ativo` | `true` | Liga as vagas reservadas |
| `vagas.reservadas` | `5` | Vagas do máximo do servidor só para VIP/equipe (0–50) |
| `vagas.permissao` | `imperiumvip.vaga` | Nó que também entra nas vagas |
| `chat.tag` | `<#FFD700><bold>[✦ VIP]</bold></#FFD700> ` | Valor de `%imperiumvip_tag%` |
| `chat.corVip` | `#FFF3B0` | Valor de `%imperiumvip_cor%` para VIP |
| `chat.corNormal` | `#AAAAAA` | Valor de `%imperiumvip_cor%` para os demais |
| `vantagens` | lista de textos | Texto das vantagens no `/vip` — **ajuste ao que o seu grupo VIP dá** |

**Antes de abrir o servidor, troque estes padrões (vieram do servidor do autor):**
- `loja` — o padrão aponta para a loja do site do autor. Ponha o endereço da sua loja (sem `https://`) ou deixe vazio.
- `vantagens` — a lista padrão descreve as vantagens do servidor do autor (kit VIP, Passe do Reino, frascos, túmulo, cargo no Discord…). Reescreva com o que o seu grupo `vip` realmente dá.
- `comandosAoReceber` — o padrão dá 1 chave `lendaria` do Better LootBox; troque pela sua caixa ou esvazie.
- Texto de servidor cheio — nesta versão a mensagem `vagas.cheio` cita o nome do servidor do autor. Edite essa chave em `mods/ImperiumHub_ImperiumVip/idiomas/pt-BR.lang` e `en-US.lang` e use `/vipadm recarregar`.

Dados: `dados/vip.json` (com `.bak`; ilegível não é sobrescrito). A verdade do prazo é sempre o LuckPerms. Recarregar: `/vipadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`), com conferência pela própria classe de config, cópia `.bak`, recarga automática e registro na auditoria. Opções que rodam comando ou concedem acesso (`comandosAoReceber`, `comandosAoTerminar`, `grupo`, `vagas.permissao`) só mudam com `imperiumcore.config.comandos`; `minutosVerificar` só vale reiniciando. As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/vipadm recarregar`.

## Banco de dados (opcional)
- **Sem banco (só arquivos):** tudo funciona — prazo (no LuckPerms), avisos, bônus, tag, vagas, telas e auditoria. O `dados/vip.json` é a fonte da verdade do histórico.
- **Com banco MariaDB/MySQL** (espelho do ImperiumCore 1.2.1+): tabela `vip_espelho` com a ficha de cada jogador (prazo visto, avisos, bônus pendentes, histórico), para um site ou painel ler. Só o que mudou é gravado; banco fora → a pendência é reenviada quando ele voltar.
- **Padrão de fábrica:** o espelho usa `mods/ImperiumHub_ImperiumCore/espelho.json`; sem esse arquivo (e sem a ImperiumPonte configurada) **não há banco**. Para desligar de vez: `"ligado": false` no `espelho.json`.
- A tabela precisa ser criada antes com o script `espelho.sql` do autor (ajuste nome da base e usuário ao seu servidor).

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.3.2+** (1.4+ para a tela de Configurações).
- **LuckPerms** — declarado como opcional no manifest, mas **na prática necessário**: o Passe mora nele; sem ele o Passe não pode ser dado nem tirado.

**Integra com (opcional — funciona sem)**
- **PlaceholderAPI** — tag e cor do VIP no chat de qualquer plugin que resolva placeholders.
- **EssentialsPlus** — formato do chat com os placeholders do VIP.
- **ImperiumEssentials** — Passe no Menu do Reino (Meu perfil e Equipe), dias no cartão do jogador, selo de vencimento e navegação Voltar/Menu do Reino.
- **Better LootBox** — chave de boas-vindas do bônus padrão.
- **ImperiumPonte** — entrega automática de compras de uma loja web pelo console (`vipadm dar … loja-<pedido>`).

**Recomendados**
- LuckPerms + PlaceholderAPI; ImperiumEssentials para o menu unificado.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.3.2+), LuckPerms e `ImperiumVip-1.2.2.jar` em `mods/` (PlaceholderAPI se quiser a tag no chat).
3. Crie o grupo `vip` no LuckPerms com as permissões das vantagens; dê `imperiumvip.vaga` ao `vip` e à equipe.
4. Ponha `%imperiumvip_tag%` no formato do chat (ex.: EssentialsPlus).
5. Suba o servidor, ajuste `loja`, `vantagens` e `comandosAoReceber` no `config.json` e use `/vipadm recarregar`.

Desfazer: tirar o jar **e** os placeholders do formato do chat (senão aparecem crus). Os prazos já dados continuam no LuckPerms até vencer.

## Como traduzir
Os textos ficam em `Server/Languages/<idioma>/imperiumvip.lang` dentro do jar (pt-BR padrão, en-US **completo**) e são copiados para `mods/ImperiumHub_ImperiumVip/idiomas/`, onde você pode editar (chave que faltar vem do jar). Cada jogador vê no idioma do jogo dele: pt* → pt-BR, en* → en-US, e também idiomas da comunidade (ex.: es-ES) sem recompilar.

Idioma novo, passo a passo (permissão `imperiumcore.admin`):
1. `/imperiumcore idioma exportar ImperiumVip` — grava `idiomas/_modelo.lang` com todas as chaves.
2. Copie para `mods/ImperiumHub_ImperiumVip/idiomas/<codigo>.lang` (ex.: `es-ES.lang`) e traduza o que vem depois do `=`, mantendo `{{marcadores}}`, os códigos `&` e `\n`.
3. `/imperiumcore idioma conferir ImperiumVip es-ES` — mostra chaves faltando/sobrando e marcadores diferentes.
4. Reinicie o servidor. Limite: as descrições dos comandos no `/help` só existem em pt-BR e en-US.

## Auditoria e logs
Tudo vai para a **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`):

| Tipo | Quando | O que guarda |
|---|---|---|
| `vip.dar` / `vip.tirar` | dar/tirar dias (tela, comando, console ou loja) | quem, alvo uuid+nick, dias, motivo, grupo, prazo antes/depois, id da operação; recusas com o motivo |
| `vip.remover` | remover o Passe | quem, alvo, prazo antes, bônus cancelados |
| `vip.expirar` | o prazo acabou (online ou offline) | alvo, comandos rodados ao terminar |
| `vip.bonus` | bônus de boas-vindas entregue | alvo, nº do bônus, comandos, id da operação |
| `admin.recarregar`, `admin.painel.abrir`, `admin.saude.ver` | ações da equipe | quem e onde |
| `operacao.retomar` | conferência depois de uma queda | decisão (concluída / desfeita / equipe) |

- **Nada em dobro (operação única):** cada dar, tirar e bônus grava "pendente" antes de mexer no LuckPerms e "concluída" depois. A escrita no LuckPerms leva uma marca da operação, que é a prova usada para concluir depois de falha ou queda; sem certeza, a operação fica pendente para a equipe em `/auditoria` › Operações. Clique duplo, dois admins, fila reenviando ou queda no meio nunca entregam duas vezes.
- **Modo seguro:** se o registro de auditoria parar de gravar, o que CRIA valor (dar/estender o Passe, bônus) é recusado, com aviso; o que TIRA benefício (fim do Passe, estorno) sempre aplica e fica registrado.
- **Log técnico:** `mods/ImperiumHub_ImperiumCore/logs/ImperiumVip/AAAA-MM-DD.jsonl`, com o id da operação.
- **Aba Saúde** do `/vipadm` (e `/vipadm saude`): registro funcionando ou modo seguro, fila, banco, pendências e últimos avisos/erros — detalhes só com `imperiumcore.auditoria`.

## Perguntas frequentes
- **Comprei de novo, perdi os dias que tinha?** Não: os dias novos somam ao prazo atual.
- **Ganhei o Passe offline. E o bônus?** Fica guardado e é entregue no próximo login.
- **O servidor estava cheio e eu entrei.** Com o Passe ativo (ou `imperiumvip.vaga`), você usa as vagas reservadas.
- **Dei VIP com `lp ... parent add vip` e o plugin diz "permanente".** Sem prazo, o plugin não mexe.
- **A loja entregou duas vezes o mesmo pedido?** Não soma: o mesmo `loja-<pedido>` responde "já entregue".
- **Dois admins clicaram "Dar 30 dias" juntos.** Só um vale; o repetido responde "pedido repetido — nada mudou". Para dar de novo de propósito, mude o motivo ou espere ~2 minutos.
- **"Registro de auditoria indisponível: ação bloqueada".** É o modo seguro do ImperiumCore: dar o Passe e o bônus ficam bloqueados até o registro voltar (veja a aba Saúde).

## Histórico de versões
- **1.2.3** (23/12/2026) — textos e valores padrão neutros (sem o nome, site ou loja do servidor de origem — o seu vai no config e em `idiomas/`).
- **1.2.2** (23/12/2026) — `config.json` editável pela tela de Configurações do ImperiumCore 1.4+.
- **1.2.1** (23/12/2026) — revisão de segurança: marca da operação no LuckPerms nunca apagada, desfazer só com prova, bônus só sai com a operação concluída; exige ImperiumCore 1.3.2+.
- **1.2.0** (23/12/2026) — auditoria central do ImperiumCore, operação única em dar/tirar/bônus, modo seguro, idiomas da comunidade, aba Saúde.
- **1.1.0** (23/12/2026) — telas do `/vip` e do `/vipadm`, entrada no Menu do Reino, dois idiomas, autocompletar de nick.
- **1.0.2** (22/12/2026) — espelho opcional no banco (`vip_espelho`).
- **1.0.1** (22/12/2026) — correções de uma revisão de segurança independente.
- **1.0.0** (22/12/2026) — primeira versão: Passe VIP com prazo no LuckPerms, avisos, bônus, tag e vagas.

## Licença
Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
