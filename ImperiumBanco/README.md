![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumBanco-1.2.6)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumbanco)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumBanco — banco pessoal com extrato, limite por rank e rendimento controlado

> Versão 1.2.6 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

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
- Limite por nível de permissão (o maior vale) e bônus VIP. Subiu de nível e baixou depois? O que está guardado fica; só não entra mais.
- Rendimento diário sobre o menor saldo do dia, com teto por jogador, teto do servidor (rateio proporcional) e saldo mínimo.
- Extrato com motivo nos ajustes da equipe.
- Segurança: fila única para todas as operações; a carteira só é cobrada se a conta for gravada (e vice-versa); arquivo por conta com
  troca atômica e `.bak`; conta ilegível fica travada e nunca é sobrescrita.
- Nada pago em dobro: depósito, saque, rendimento e ajuste são operações únicas do ImperiumCore (queda do servidor não paga duas vezes).
- Banco de dados opcional (MariaDB/MySQL), desligado de fábrica: cópia do saldo e do extrato para mostrar no painel privado do jogador
  num site.
- Todas as opções do `config.json` editáveis dentro do jogo pelo painel de configurações do ImperiumCore.

## Telas
`/banco` abre a tela em abas:
- **Banco** — banco, carteira, limite do rank, barra de uso, atalhos 10%/25%/50%/tudo e um valor digitado para depositar ou sacar.
- **Extrato** — últimos 15 movimentos.
- **Admin** — com `imperiumbanco.admin` (`/bancoadm`): estado, recarregar, ver a conta de um jogador (escolhido numa lista dos online) e
  ajustar o saldo (com confirmação).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Dinheiro e comércio › Banco do Reino** e **Equipe › Banco (admin)**.

As telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu**
(só com o ImperiumEssentials) e **Fechar**; ação perigosa pede **Confirmar/Cancelar**. A tela usa o idioma do jogo de quem vê e nunca
libera mais do que os comandos. No console, `/banco` mostra o resumo em texto.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /banco | `/banco` | Abre a tela do banco | livre | Tela |
| depositar | `/banco depositar <valor>` | Guarda dinheiro da carteira no banco | livre | Chat |
| sacar | `/banco sacar <valor>` | Tira dinheiro do banco para a carteira | livre | Chat |
| saldo | `/banco saldo` | Banco, carteira, limite, nível e previsão do rendimento | livre | Chat |
| extrato | `/banco extrato` | Últimos 10 movimentos | livre | Chat |

### Administração (`imperiumbanco.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /bancoadm | `/bancoadm` | Abre a aba Admin | `imperiumbanco.admin` | Tela |
| status | `/bancoadm status` | Situação, totais, rendimento e banco de dados | `imperiumbanco.admin` | Chat |
| recarregar | `/bancoadm recarregar` | Relê config, textos e contas | `imperiumbanco.admin` | Chat |
| ver | `/bancoadm ver <nick>` | Conta e extrato de um jogador (aceita nick ou UUID) | `imperiumbanco.admin` | Chat |
| ajustar | `/bancoadm ajustar <nick> <valor> <motivo>` | Ajusta o saldo (use `-` para tirar; motivo sem espaços; fica no extrato) | `imperiumbanco.admin` | Chat |
| fechar | `/bancoadm fechar` | Fecha o dia agora e paga o rendimento (só com `permitirTestes`) | `imperiumbanco.admin` | Chat |
| teste | `/bancoadm teste <depositar\|sacar\|marcar\|dar\|carteira> <nick> <valor>` | Conta de teste sem jogador (só com `permitirTestes`) | `imperiumbanco.admin` | Chat |

`fechar` e `teste` são ferramentas de teste: ficam recusados enquanto `permitirTestes` for `false` (o padrão). O ajuste é identificado
por conta + valor + motivo: para repetir um ajuste igual, use outro motivo.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumbanco.admin` | Administradores | `/bancoadm` e a aba Admin |
| `imperiumbanco.vip` | VIP | Limite +50% (nó e bônus configuráveis em `permissaoVip` e `bonusVip`) |
| `imperiumbanco.nivel.<classe>` | Grupo do rank | Limite daquele nível (padrão: `iniciante`, `aprendiz`, `veterano`, `elite`, `mestre`, `heroi`, `lenda`, `prestigio`) |
| `imperium.ver-invisiveis` | Equipe | Ver jogadores invisíveis (/vanish do EssentialsPlus) nas sugestões de nick e nas listas de escolher jogador (nó comum a todos os plugins Imperium) |

**Níveis de exemplo:** os níveis `iniciante`, `aprendiz`… vêm só como exemplo. No seu servidor você pode (a) dar esses nós aos seus grupos do
LuckPerms, (b) trocar `niveis[]` pelos seus ranks — cada nível tem `permissao` (o nó), `nome` (mostrado na tela) e `limite` —, por
exemplo `{"permissao": "imperiumbanco.nivel.ferro", "nome": "Ferro", "limite": 50000}`, ou (c) apagar a lista e usar só o
`limitePadrao` para todos.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumBanco/config.json`. Recarregar: `/bancoadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `prefixo` | `&8[&6Banco&8] &r` | Prefixo das mensagens no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso da virada do dia (rendimento) |
| `limitePadrao` | `10000` | Limite de quem não tem nenhum nó de nível |
| `niveis[]` | Iniciante 25 mil · Aprendiz 100 mil · Veterano 400 mil · Elite 1 mi · Mestre 2,5 mi · Herói 5 mi · Lenda 10 mi · Prestígio 10 mi | Níveis com `permissao`, `nome` e `limite` (o maior que o jogador tiver vale) |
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
| `banco.ligado` | `false` | Liga o banco de dados (veja "Banco de dados (opcional)") |
| `banco.host`, `porta`, `base`, `usuario`, `senha` | vazio, `3306` | Conexão MariaDB/MySQL (só usada com `banco.ligado = true`) |
| `espelho.ligado` | `true` | Com o banco ligado, copia saldo e extrato para ele |
| `espelho.segundos` | `30` | Intervalo da cópia, em segundos (10–600) |
| `espelho.extratoMax` | `200` | Movimentos guardados por jogador no banco de dados (20–2000) |
| `usarBancoDaPonte` | `true` | Com a conexão do `banco` vazia, tenta uma conexão compartilhada de uso interno; sem ela, não faz nada. Pode deixar `false` |
| `permitirTestes` | `false` | Libera `/bancoadm fechar` e `/bancoadm teste` (só para testes; deixe `false`) |

Dados: `dados/contas/<uuid>.json` (+ `.bak`) e `dados/estado.json`. Textos: `idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o ImperiumCore (1.4.3+, já exigido), todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino ›
Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é
conferido pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria.
O bloco `banco` (tem senha) e o `usarBancoDaPonte` nunca aparecem na tela — mudam só no arquivo; `permissaoVip` só muda com
`imperiumcore.config.comandos`; a lista `niveis[]` se edita no arquivo.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumbanco`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Se preferir, edite o `config.json` e use `/bancoadm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos por `banco.ligado`:
- **Sem banco — `"banco": { "ligado": false }` (padrão de fábrica):** tudo funciona só com os arquivos da pasta do plugin: contas,
  extrato, rendimento, telas, operação única e auditoria (diário local do ImperiumCore). Nada tenta conectar.
- **Com banco — `"ligado": true` + conexão:** além dos arquivos, o saldo e o extrato de cada conta são copiados para as tabelas
  `banco_conta` e `banco_extrato` de um MariaDB/MySQL, para mostrar no painel privado do próprio jogador num site (nunca num perfil
  público). O **arquivo continua sendo a fonte da verdade**: banco fora do ar = o jogo segue e a cópia é refeita quando ele voltar.
  O que muda: só essa cópia para o site; o jogo funciona igual nos dois modos.

**Para ligar:** no `config.json`, ponha `"ligado": true` e preencha `host`, `porta`, `base`, `usuario` e `senha` dentro de `banco`, e
use `/bancoadm recarregar`. O plugin **não cria as tabelas**: o esquema vem no pacote de download e é este:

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

Sem as tabelas, o plugin avisa no log e só não copia. **Para desligar:** `"ligado": false` (ou só `espelho.ligado = false`). O
`/bancoadm status` e o log da partida dizem se o banco está ligado.

**Atualizando de uma versão anterior:** sem a chave `banco.ligado` no arquivo, o plugin decide uma vez na partida — liga se já havia
conexão preenchida, senão desliga — e grava o valor no `config.json`. Nada muda para quem já usava banco.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.4.3`.

**Integra com (opcional — funciona sem)**
- **VaultUnlocked** + uma economia — a carteira do servidor (na prática necessário: sem economia, depósito e saque ficam recusados).
- **ImperiumEssentials** (1.4.2+) — aparece no **Menu do Reino** (categoria Dinheiro e comércio; o painel de ADM em Equipe), a tela ganha
  **Voltar ao menu** e pode ser a economia da carteira (pelo VaultUnlocked).
- **EssentialsPlus** — pode ser a economia da carteira (pelo VaultUnlocked); jogadores em /vanish ficam fora das sugestões de nick.
- **LuckPerms** — nós de nível e VIP, com autocompletar.

**Recomendados**
- **ImperiumRankup** (ranks que liberam limites maiores) · **ImperiumVip**.

## Não use junto com

Nenhum conflito conhecido com mods de terceiros até esta versão. Achou um? Abra uma issue no GitHub.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore` (1.4.3+) e `ImperiumBanco-1.2.5.jar` em `mods/`.
3. Instale VaultUnlocked e uma economia registrada nele (o ImperiumEssentials serve); LuckPerms recomendado.
4. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumBanco/` (banco de dados desligado).
5. Ajuste os níveis aos ranks do seu servidor (veja "Níveis de exemplo") ou use só `limitePadrao`, dê `imperiumbanco.vip` ao VIP e
   `imperiumbanco.admin` à administração, e use `/bancoadm recarregar`.

Desfazer: tirar o jar. O dinheiro guardado fica nos arquivos das contas (`dados/contas/`): antes de tirar de vez, peça para os jogadores
sacarem ou devolva os saldos pela sua economia (`/bancoadm ver <nick>` mostra quanto cada um tem).

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo (telas, mensagens e descrições dos comandos). Na primeira partida o plugin copia os dois para
`mods/ImperiumHub_ImperiumBanco/idiomas/`; edite a cópia e use `/bancoadm recarregar`. Chave que faltar vem do arquivo original. Telas e
respostas seguem o idioma do jogo de quem recebe (pt → pt-BR, en → en-US; outro → o padrão do servidor). Outros idiomas sem recompilar:
`/imperiumcore idioma exportar ImperiumBanco` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` → traduza depois do `=` →
`/imperiumcore idioma conferir ImperiumBanco <codigo>` → reinicie.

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
Depois de uma queda, o arquivo da conta decide; o que a carteira não confirmou (resposta vazia ou erro da economia) fica **pendente para
a equipe** em `/auditoria` › Operações — nunca repetido nem devolvido sozinho. Só uma recusa clara da economia conta como "nada mexido".

**Modo seguro:** se o diário da auditoria parar de gravar, o banco recusa saque e ajuste da equipe (com aviso) e adia o rendimento do dia
até o registro voltar; depósito, extrato, saldo e consultas continuam.

**Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumBanco/AAAA-MM-DD.jsonl`.

O saldo da carteira em si é do provedor de economia; o banco registra o antes/depois que a carteira informou no momento.

## Perguntas frequentes
- **Outros jogadores veem quanto eu tenho no banco?** Não. Rankings só veem a carteira; no site (se houver banco de dados), o extrato
  aparece só no seu próprio painel.
- **Preciso de banco de dados?** Não. De fábrica ele vem desligado e tudo funciona com arquivos.
- **Depositei às 23h59 e saquei às 00h01. Rendeu?** Não. O rendimento é sobre o menor saldo do dia.
- **Meu rank caiu e o limite ficou menor. Perco o dinheiro?** Não. O que está guardado fica; só não entra mais.
- **E se a carteira recusar o saque?** O dinheiro volta para o banco e o movimento fica no extrato; resposta incerta fica pendente para a
  equipe.
- **Como desligo o rendimento?** `rendimento.ligado = false` e `/bancoadm recarregar` (ou pela tela de Configurações).
- **Os valores aparecem como "R$".** Nesta versão o símbolo da moeda é fixo; os valores em si seguem a economia do seu servidor.

## Histórico de versões
- **1.2.6** (23/12/2026) — moeda do servidor pelo ImperiumCore 1.4.4+ (antes "R$" fixo); `/bancoadm status` e `recarregar` no idioma de quem pede; níveis de fábrica de exemplo (`iniciante`…`lenda`, `prestigio`).
- **1.2.5** (23/12/2026) — banco de dados opcional de verdade (exige ImperiumCore 1.4.3+): chave `banco.ligado`, desligada de fábrica;
  config antigo migra sozinho mantendo o que já usava; textos e padrões neutros.
- **1.2.3** — opções editáveis no painel de configurações do ImperiumCore 1.4+.
- **1.2.2** — economia: só a recusa explícita do ImperiumEssentials 1.4.3+ conta como "não pago"; o resto fica pendente para a equipe.
- **1.2.1** — revisão de segurança: depósito como operação única, ajuste identificado por conta + valor + motivo, economia conferida,
  ator real do botão de tela.
- **1.2.0** — auditoria central do ImperiumCore, operação única no saque, rendimento e ajustes, modo seguro, idioma por jogador e log técnico.
- **1.1.0** — telas em abas, painel de ADM em tela, entrada no Menu do Reino, textos pt-BR e en-US.
- **1.0.1** — revisão de segurança (fila única, validação de valores, teto por valor digitado).
- **1.0.0** — primeira versão.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode
configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório
oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.md) | Armazém virtual do clã no terreno. |
| <img src="../ImperiumEssentials/icone.png" alt="" width="32"> | [ImperiumEssentials](../ImperiumEssentials/README.md) | Comandos essenciais: economia, casas, warps, kits, punições. |
| <img src="../ImperiumGeradores/icone.png" alt="" width="32"> | [ImperiumGeradores](../ImperiumGeradores/README.md) | Geradores de drops de criaturas, sem lag. |
| <img src="../ImperiumMercador/icone.png" alt="" width="32"> | [ImperiumMercador](../ImperiumMercador/README.md) | Baú que vende sozinho pelo preço da loja. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.md) | VIP com prazo (LuckPerms). |
