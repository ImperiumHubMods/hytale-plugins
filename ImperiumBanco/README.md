<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumBanco — banco pessoal com extrato, limite por rank e rendimento controlado

> Versão 1.2.3 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O Banco deixa o jogador **guardar dinheiro da carteira** numa conta só dele. O que está no banco **não aparece para ninguém**: rankings de
riqueza só enxergam a carteira.

A conta tem **extrato** (depósitos, saques, rendimento e ajustes da equipe), um **limite** que cresce com o rank (VIP ganha +50%) e um
**rendimento pequeno** por dia, travado para não inflar a economia: só sobre o menor saldo do dia, só para quem jogou naquele dia, com
teto por jogador e por servidor.

Tudo é feito numa tela própria (`/banco`), com botões de 10%, 25%, 50% e tudo, ou por comandos que aceitam valores como `10k`, `2.5mi`,
`25%`, `metade` e `tudo`.

## Recursos
- Tela com saldo no banco × carteira, barra do limite, botões rápidos, valor digitado e últimos movimentos.
- Valores flexíveis: `1000`, `1.500`, `1500.50`, `10k`, `2.5mi`, `25%`, `metade`, `tudo`.
- Limite por nível de permissão (o maior vale) e bônus VIP.
- Rendimento diário sobre o menor saldo do dia, com teto por jogador, teto do servidor (rateio proporcional) e saldo mínimo.
- Extrato com motivo nos ajustes da equipe.
- Segurança: fila única para todas as operações; a carteira só é cobrada se a conta for gravada (e vice-versa); arquivo por conta com
  troca atômica e `.bak`; conta ilegível fica travada.
- Nada pago em dobro: depósito, saque, rendimento e ajuste são operações únicas do ImperiumCore (queda do servidor não paga duas vezes).
- Cópia opcional do saldo e do extrato num banco MariaDB/MySQL (para mostrar no painel privado do jogador num site).
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
`/banco` abre a tela em abas:
- **Banco** — banco, carteira, limite do rank, barra de uso, atalhos 10%/25%/50%/tudo e um valor digitado para depositar ou sacar.
- **Extrato** — últimos 15 movimentos.
- **Admin** — com `imperiumbanco.admin` (`/bancoadm`): estado, recarregar, ver a conta de um jogador (escolhido numa lista dos online) e
  ajustar o saldo (com confirmação).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Dinheiro e comércio › Banco do Reino** e **Equipe › Banco (admin)**.

As telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu**
(só com o ImperiumEssentials) e **Fechar**. A tela usa o idioma do jogo de quem vê e nunca libera mais do que os comandos.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /banco | `/banco` | Abre a tela do banco | livre | Tela |
| depositar | `/banco depositar <valor>` | Guarda dinheiro da carteira no banco | livre | Chat |
| sacar | `/banco sacar <valor>` | Tira dinheiro do banco para a carteira | livre | Chat |
| saldo | `/banco saldo` | Saldo do banco, carteira e limite | livre | Chat |
| extrato | `/banco extrato` | Últimos movimentos | livre | Chat |

### Administração (`imperiumbanco.admin`; o console pode tudo)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /bancoadm | `/bancoadm` | Abre a aba Admin | `imperiumbanco.admin` | Tela |
| status | `/bancoadm status` | Situação, totais, rendimento e banco de dados | `imperiumbanco.admin` | Chat |
| recarregar | `/bancoadm recarregar` | Relê config, textos e contas | `imperiumbanco.admin` | Chat |
| ver | `/bancoadm ver <nick>` | Conta e extrato de um jogador | `imperiumbanco.admin` | Chat |
| ajustar | `/bancoadm ajustar <nick> <valor> <motivo>` | Ajusta o saldo (use `-` para tirar; motivo sem espaços; fica no extrato) | `imperiumbanco.admin` | Chat |
| fechar | `/bancoadm fechar` | Fecha o dia agora e paga o rendimento (só com `permitirTestes`, laboratório) | `imperiumbanco.admin` | Chat |
| teste | `/bancoadm teste <acao> <nick> <valor>` | Conta de teste (só com `permitirTestes`, laboratório) | `imperiumbanco.admin` | Chat |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumbanco.admin` | Administradores | `/bancoadm` e a aba Admin |
| `imperiumbanco.vip` | VIP | Limite +50% (nó e bônus configuráveis em `permissaoVip` e `bonusVip`) |
| `imperiumbanco.nivel.<classe>` | Grupo do rank | Limite daquele nível (padrão: `plebeu`, `militar`, `baixanobreza`, `clero`, `medianobreza`, `altanobreza`, `soberano`, `prestigio`) |

**Classes de rank padrão:** os níveis `plebeu`, `militar`… são as classes de rank de um servidor de exemplo. No seu servidor você pode
(a) dar esses nós aos seus grupos do LuckPerms, (b) trocar `niveis[]` pelos seus ranks — cada nível tem `permissao` (o nó), `nome`
(mostrado na tela) e `limite` —, por exemplo `{"permissao": "imperiumbanco.nivel.ferro", "nome": "Ferro", "limite": 50000}`, ou
(c) apagar a lista e usar só o `limitePadrao` para todos.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumBanco/config.json`. Recarregar: `/bancoadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&6Banco&8] &r` | Prefixo das mensagens no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso da virada do dia (rendimento) |
| `limitePadrao` | `10000` | Limite de quem não tem nenhum nó de nível |
| `niveis[]` | Plebeu 25 mil · Militar 100 mil · Baixa Nobreza 400 mil · Clero 1 mi · Média Nobreza 2,5 mi · Alta Nobreza 5 mi · Soberano 10 mi · Prestígio 10 mi | Níveis com `permissao`, `nome` e `limite` (o maior que o jogador tiver vale) |
| `permissaoVip` | `imperiumbanco.vip` | Nó do VIP |
| `bonusVip` | `0.5` | Bônus do VIP no limite (0,5 = +50%; 0–5) |
| `valorMinimo` | `1` | Menor depósito/saque |
| `segundosEntreOperacoes` | `2` | Espera entre duas operações do mesmo jogador (0–60) |
| `extratoMax` | `60` | Movimentos guardados por conta no disco (10–500) |
| `rendimento.ligado` | `true` | Liga o rendimento diário |
| `rendimento.taxaDia` | `0.001` | Fração do menor saldo do dia paga na virada (0,1% ao dia; máximo 1%) |
| `rendimento.tetoJogadorDia` | `250` | Teto de rendimento por jogador por dia |
| `rendimento.tetoServidorDia` | `15000` | Teto do servidor por dia (passou, todos recebem proporcionalmente menos) |
| `rendimento.saldoMinimo` | `1000` | Menor saldo do dia para render |
| `rendimento.exigeTerJogado` | `true` | Só rende para quem entrou no jogo naquele dia |
| `espelho.ligado` | `true` | Copia saldo e extrato para o banco de dados, **se houver conexão** (sem conexão, não faz nada) |
| `espelho.segundos` | `30` | Intervalo da cópia, em segundos (10–600) |
| `espelho.extratoMax` | `200` | Movimentos guardados por jogador no banco de dados (20–2000) |
| `banco` | vazio | Conexão MariaDB/MySQL própria (`host`, `porta`, `base`, `usuario`, `senha`); vazio = sem conexão própria |
| `usarBancoDaPonte` | `true` | Com `banco` vazio, usa a conexão do ImperiumPonte se ele estiver instalado |
| `permitirTestes` | `false` | Libera `/bancoadm fechar` e `/bancoadm teste` (só laboratório; deixe `false`) |

Dados: `dados/contas/<uuid>.json` (+ `.bak`) e `dados/estado.json`. Textos: `idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. A conexão
`banco` (tem senha) nunca aparece na tela; `permissaoVip` só muda com `imperiumcore.config.comandos`; a lista `niveis[]` aparece só para
leitura e se edita no arquivo.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumbanco`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/bancoadm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos:
- **Sem banco de dados (padrão de fábrica):** com `banco` vazio e sem o ImperiumPonte, nada tenta conectar. Contas, extrato, rendimento,
  telas e auditoria funcionam só com os arquivos da pasta do plugin.
- **Com banco MariaDB/MySQL:** o saldo e o extrato de cada conta são copiados para as tabelas `banco_conta` e `banco_extrato`, para
  mostrar no painel privado do próprio jogador num site (nunca num perfil público). O **arquivo continua sendo a fonte da verdade**:
  banco fora do ar = o jogo segue e a cópia é refeita quando ele voltar.

Para ligar: preencha `banco` (`host`, `porta`, `base`, `usuario`, `senha`) no `config.json` e crie as tabelas:

```sql
CREATE TABLE IF NOT EXISTS banco_conta (
  uuid CHAR(36) NOT NULL PRIMARY KEY, nick VARCHAR(16) NOT NULL,
  saldo DECIMAL(15,2) NOT NULL DEFAULT 0, limite DECIMAL(15,2) NOT NULL DEFAULT 0,
  rendido_total DECIMAL(15,2) NOT NULL DEFAULT 0, depositado_total DECIMAL(15,2) NOT NULL DEFAULT 0,
  sacado_total DECIMAL(15,2) NOT NULL DEFAULT 0, atualizado_em DATETIME NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS banco_extrato (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY, uuid CHAR(36) NOT NULL,
  tipo ENUM('DEPOSITO','SAQUE','RENDIMENTO','AJUSTE') NOT NULL, valor DECIMAL(15,2) NOT NULL,
  saldo_depois DECIMAL(15,2) NOT NULL, descricao VARCHAR(120) NOT NULL DEFAULT '', momento DATETIME NOT NULL,
  KEY ix_uuid (uuid, id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Sem as tabelas, o plugin avisa uma vez no log e só não copia. Para desligar: `espelho.ligado = false` (ou deixe `banco` vazio e
`usarBancoDaPonte = false`). O `/bancoadm status` e o log da partida dizem se há conexão.

## Sem banco / com banco (`banco.ligado`)
> (Vale a partir da próxima versão, a primeira do Histórico de versões.)
- **Sem banco — `"banco": { "ligado": false }` (padrão de fábrica):** tudo funciona só com os arquivos da pasta do plugin: dados, telas, rankings, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar.
- **Com banco — `"ligado": true`:** o saldo e o extrato de cada conta vai também para um banco MariaDB/MySQL (para um site ou painel). Use a conexão do próprio `banco` ou deixe-a vazia com `usarBancoDaPonte = true` para usar a do ImperiumPonte (se lá estiver `ligado: false`, não usa). O arquivo continua sendo a fonte da verdade; banco fora do ar = o jogo segue e a pendência é reenviada.
- **Atualizando de uma versão anterior:** sem a chave no `config.json`, o plugin decide uma vez na partida — liga se já havia conexão (aqui ou na Ponte), senão desliga — e grava o valor no arquivo. Nada muda para quem já usava banco.
- A chave fica só no arquivo (a tela Configurações do painel esconde a conexão inteira, que tem senha).

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.3` (1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **VaultUnlocked** + uma economia — a carteira do servidor (na prática necessário: sem economia, depósito e saque ficam recusados).
- **ImperiumEssentials** (1.4.2+) — aparece no **Menu do Reino** (categoria Dinheiro e comércio; o painel de ADM em Equipe), a tela ganha
  **Voltar ao menu** e é a economia com proteção contra pagamento em dobro.
- **EssentialsPlus** — pode ser a economia da carteira (pelo VaultUnlocked).
- **LuckPerms** — nós de nível e VIP, com autocompletar.
- **ImperiumPonte** — reaproveita a conexão de banco dele.

**Recomendados**
- **ImperiumRankup** (ranks que liberam limites maiores) · **ImperiumVip**.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` e `ImperiumBanco-1.2.3.jar` em `mods/`.
3. Instale VaultUnlocked e uma economia registrada nele (o ImperiumEssentials serve); LuckPerms recomendado.
4. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumBanco/`.
5. Ajuste os níveis aos ranks do seu servidor (veja "Classes de rank padrão") ou use só `limitePadrao`, dê `imperiumbanco.vip` ao VIP e
   `imperiumbanco.admin` à administração, e use `/bancoadm recarregar`.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` traz as telas e mensagens em inglês (as descrições
dos comandos no `/help`, chaves `cmd.*` e `arg.*`, ainda estão em português nesta versão). Para mudar um texto, edite a cópia que o
plugin cria em `mods/ImperiumHub_ImperiumBanco/idiomas/` e use `/bancoadm recarregar`. Cada jogador vê as telas no idioma do próprio
jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor). Chave que faltar cai no padrão. Para um idioma novo (ex.: `es-ES.lang`),
copie o `en-US.lang`, traduza e coloque na mesma pasta.

## Auditoria e logs
O banco grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do
Reino › Equipe):
- `dinheiro.banco.depositar` / `dinheiro.banco.sacar` — quem, valor, carteira e conta antes e depois, e o motivo de cada recusa (limite,
  carteira sem saldo, conta travada, pedido rápido demais, modo seguro…).
- `dinheiro.banco.rendimento` — cada crédito diário (conta, valor, dia, corte pelo teto do servidor).
- `dinheiro.banco.ajustar` — ajustes da equipe (quem, alvo, valor, motivo, antes/depois).
- `admin.conta.ver`, `admin.recarregar`, `admin.painel.abrir`, `admin.dia.fechar`, `admin.teste`, `banco.conta.travada`,
  `operacao.retomar`; mudanças de configuração pelo painel do Core.

**Nada pago em dobro:** depósito, saque, rendimento e ajuste são operações únicas do Core, gravadas como pendentes **antes** de mexer no
saldo; o id vai para o arquivo da conta junto com o lançamento. Clique duplo, dois admins ou reinício no meio → "pedido já registrado".
Depois de uma queda, o arquivo da conta decide; o que a carteira não confirmou fica **pendente para a equipe** em `/auditoria` ›
Operações — nunca repetido nem devolvido sozinho.

**Modo seguro:** se o diário da auditoria parar de gravar, o banco recusa saque e ajuste da equipe (com aviso) e adia o rendimento do dia
até o registro voltar; depósito, extrato, saldo e consultas continuam. **Log técnico:** avisos e erros em
`mods/ImperiumHub_ImperiumCore/logs/ImperiumBanco/AAAA-MM-DD.jsonl`.

O saldo da carteira em si é do provedor de economia; o banco registra o antes/depois que a carteira informou no momento.

## Perguntas frequentes
- **Outros jogadores veem quanto eu tenho no banco?** Não. Rankings só veem a carteira; no site (se houver), o extrato aparece só no seu
  próprio painel.
- **Depositei às 23h59 e saquei às 00h01. Rendeu?** Não. O rendimento é sobre o menor saldo do dia.
- **Meu rank caiu e o limite ficou menor. Perco o dinheiro?** Não. O que está guardado fica; só não entra mais.
- **E se a carteira recusar o saque?** O dinheiro volta para o banco e o movimento fica no extrato; resposta incerta fica pendente para a
  equipe.
- **Como desligo o rendimento?** `rendimento.ligado = false` e `/bancoadm recarregar` (ou pela tela de Configurações).
- **Os valores aparecem como "R$".** Nesta versão o símbolo da moeda é fixo; os valores em si seguem a economia do seu servidor.

## Histórico de versões
- **1.2.5** (23/12/2026) — banco OPCIONAL de verdade, centralizado no ImperiumCore 1.4.3 (exige Core 1.4.3+): chave `banco.ligado` (padrão de fábrica `false`; config antigo migra sozinho mantendo o que já usava) e nada do servidor de origem nos textos/padrões.
- **1.2.3** — opções editáveis no painel de configurações do ImperiumCore 1.4+.
- **1.2.2** — economia: só o código estável de recusa do ImperiumEssentials 1.4.3+ conta como "não pago"; o resto fica pendente para a equipe.
- **1.2.1** — revisão de segurança: depósito como operação única, ajuste identificado por conta + valor + motivo, economia conferida,
  ator real do botão de tela.
- **1.2.0** — auditoria central do ImperiumCore, operação única no saque, rendimento e ajustes, modo seguro, idioma por jogador e log técnico.
- **1.1.0** — telas em abas, painel de ADM em tela, entrada no Menu do Reino, textos pt-BR e en-US.
- **1.0.1** — revisão de segurança (fila única, validação de valores, teto por valor digitado).
- **1.0.0** — primeira versão.

## Licença
Todos os direitos reservados. Uso gratuito em qualquer servidor (inclusive com fins lucrativos); proibido revender, reenviar ou
redistribuir o plugin, modificado ou não. Texto completo em [LICENSE](../LICENSE).
