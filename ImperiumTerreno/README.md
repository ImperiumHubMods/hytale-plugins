![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumTerreno-1.5.1)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumterreno)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumTerreno — opções avançadas para o terreno do clã

> Versão 1.5.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Dá ao dono de um clã (do **ImperiumClas** ou do **SimpleClaims**) opções avançadas que valem no terreno inteiro do clã, todas numa tela (`/terreno`): voar
dentro do terreno, mensagens e título de entrada e saída, aviso quando alguém de fora entra, terreno fechado para visitantes, lista de
bloqueados e expulsão, monstros que não nascem, monstro que não machuca, sem dano de queda, vida e vigor voltando aos poucos, e
**hora e clima próprios** só para quem está dentro (o mundo segue igual para os outros).

Também cria **subdivisões** com acesso separado (privadas, ou com acesso só ali) e permite **vender ou alugar acesso** ao terreno ou
a uma subdivisão por dinheiro e por dias, com uma taxa que fica com o servidor. O acesso vence sozinho.

Cada opção pede uma permissão, assim o dono do servidor decide o que cada rank ou VIP libera. Só o dono do clã (ou a equipe) muda as
opções.

## Recursos
- Voo no próprio terreno (dono, ou clã e aliados), com queda protegida ao sair; não mexe no `/fly` da equipe nem no modo criativo.
- Mensagens de entrada/saída (`%nome%`, `%dono%`, `%cla%`), título na tela e aviso ao dono.
- Terreno fechado, bloqueio de jogadores e expulsão imediata (membros do clã e equipe não podem ser bloqueados).
- Sem monstros de nascimento natural (geradores, ovos e eventos continuam), monstro sem dano, sem dano de queda, regeneração de vida e vigor.
- Hora e clima por jogador, usando os pacotes de "override" do próprio jogo.
- Pacote do construtor (VIP): clã voa, sem queda, meio-dia e sol.
- Subdivisões em caixa (ponto 1 e ponto 2), privadas ou com lista de acesso.
- Venda/aluguel de acesso `visita`, `baus` ou `construir`, com taxa, teto diário por clã, oferta "travada" por 2 minutos na compra e
  estorno se algo falhar. Nunca cobra nem paga em dobro (operação única do ImperiumCore).
- Compatível com o voo liberado pelo servidor que o HyAntiCheat reconhece.
- Tela própria com o requisito de cada opção; textos editáveis e traduzíveis.
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
`/terreno` abre a tela em abas:
- **Opções** — liga/desliga cada opção mostrando o requisito (permissão), hora e clima.
- **Mensagens** — entrada, saída e título, com Salvar.
- **Visitantes** — bloqueados com Desbloquear; bloquear e expulsar por nick.
- **Subdivisões** — marcar os cantos onde você está, criar, privada/aberta, apagar, dar/tirar acesso.
- **Venda** — pôr à venda, parar, revogar acessos.
- **Aqui** — o terreno onde você está e a compra de acesso (sem clã, a tela abre nesta aba).
- **Admin** — com `imperiumterreno.admin` (mesmo painel do `/terrenoadm`).

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Terrenos e casas › Terreno do clã** (jogador) e **Equipe › Terrenos (admin)**.
Vender, comprar, bloquear, expulsar, apagar e revogar pedem confirmação na própria tela.

As telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu**
(só com o ImperiumEssentials) e **Fechar**. A tela usa o idioma do jogo de quem vê (pt-BR ou en-US; outro = o padrão do servidor).
As permissões são as mesmas dos comandos de chat — a tela nunca libera mais.

## Comandos
### Jogadores (livres; cada ação confere no servidor se você é dono do clã e tem a permissão da opção)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /terreno | `/terreno` | Abre a tela do terreno do seu clã | livre | Tela |
| opcoes | `/terreno opcoes` | Abre a tela das opções | livre | Tela |
| info | `/terreno info` | Mostra as opções ligadas no terreno onde você está | livre | Chat |
| opcao | `/terreno opcao <id>` | Liga/desliga uma opção (`voo`, `voomembros`, `avisar`, `visitantes`, `criaturas`, `semdanomonstro`, `semqueda`, `regeneracao`, `vigor`, `construtor`) | `imperiumterreno.opcao.<id>` | Chat |
| entrada / saida / titulo | `/terreno entrada <texto\|limpar>` (idem `saida`, `titulo`) | Mensagem de entrada, de saída ou título | `imperiumterreno.opcao.mensagens` / `.titulo` | Chat |
| hora / clima | `/terreno hora <nome\|normal>` · `/terreno clima <nome\|normal>` | Hora ou clima fixo para quem está dentro | `imperiumterreno.opcao.horaclima` | Chat |
| bloquear / desbloquear | `/terreno bloquear <nick>` · `/terreno desbloquear <nick>` | Lista de bloqueados | bloquear: `imperiumterreno.opcao.visitantes`; desbloquear: ser dono | Chat |
| expulsar | `/terreno expulsar <nick>` | Tira o jogador do terreno agora | `imperiumterreno.opcao.visitantes` | Chat |
| sub ponto1 / ponto2 | `/terreno sub ponto1` · `/terreno sub ponto2` | Marca os cantos da subdivisão onde você está | livre | Chat |
| sub criar / apagar | `/terreno sub criar <nome>` · `/terreno sub apagar <nome>` | Cria ou apaga a subdivisão | criar: `imperiumterreno.opcao.subdivisoes`; apagar: ser dono | Chat |
| sub privada | `/terreno sub privada <nome>` | Alterna subdivisão privada (nem o clã mexe) | ser dono | Chat |
| sub dar / tirar | `/terreno sub dar <nome> <nick>` · `/terreno sub tirar <nome> <nick>` | Acesso só naquela subdivisão | ser dono | Chat |
| sub lista | `/terreno sub lista` | Lista as subdivisões | livre | Chat |
| vender | `/terreno vender <visita\|baus\|construir> <preco> <dias> [--sub=nome]` | Põe acesso à venda/aluguel | `imperiumterreno.opcao.vender` | Chat |
| pararvenda | `/terreno pararvenda` | Tira a oferta | ser dono | Chat |
| comprar | `/terreno comprar` | Mostra (e trava por 2 min) a oferta do terreno onde você está | livre | Chat |
| comprar confirmar | `/terreno comprar confirmar` | Paga e recebe o acesso, se a oferta for a mesma que você viu | livre | Chat |
| revogar | `/terreno revogar <nick>` | Tira um acesso vendido | ser dono | Chat |

### Administração (`imperiumterreno.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| status | `/terrenoadm status` | Resumo (economia, ImperiumVip, dados, contadores) | `imperiumterreno.admin` | Chat |
| recarregar | `/terrenoadm recarregar` | Relê config e idiomas | `imperiumterreno.admin` | Chat |
| ver | `/terrenoadm ver <nick\|clã>` | Opções e acessos vendidos do clã (pelo nick de um membro ou pelo nome do clã) | `imperiumterreno.admin` | Chat |
| teste | `/terrenoadm teste <acao> <args>` | Testes sem cliente (só com `permitirTestes` ligado) | `imperiumterreno.admin` | Chat |

## Permissões
| Nó | Pacote | Quem deve ter | O que libera |
|---|---|---|---|
| `imperiumterreno.opcao.voo` | jogador | Ranks escolhidos | Voo do dono no terreno |
| `imperiumterreno.opcao.voomembros` | jogador | Ranks escolhidos | Clã e aliados voam no terreno |
| `imperiumterreno.opcao.mensagens` | jogador | Ranks escolhidos | Mensagens de entrada/saída |
| `imperiumterreno.opcao.titulo` | jogador | Ranks escolhidos | Título de entrada |
| `imperiumterreno.opcao.avisar` | jogador | Ranks escolhidos | Aviso ao dono quando alguém de fora entra |
| `imperiumterreno.opcao.visitantes` | jogador | Ranks escolhidos | Terreno fechado, bloquear e expulsar |
| `imperiumterreno.opcao.criaturas` | jogador | Ranks escolhidos | Sem monstros nascendo |
| `imperiumterreno.opcao.semdanomonstro` | jogador | Ranks escolhidos | Monstro não machuca |
| `imperiumterreno.opcao.semqueda` | jogador | Ranks escolhidos | Sem dano de queda |
| `imperiumterreno.opcao.regeneracao` | jogador | Ranks escolhidos | Vida voltando aos poucos |
| `imperiumterreno.opcao.vigor` | jogador | Ranks escolhidos | Vigor voltando aos poucos |
| `imperiumterreno.opcao.horaclima` | jogador | Ranks escolhidos | Hora e clima próprios |
| `imperiumterreno.opcao.construtor` | vip | VIP | Pacote do construtor |
| `imperiumterreno.opcao.subdivisoes` | jogador | Ranks escolhidos | Criar subdivisões |
| `imperiumterreno.opcao.vender` | jogador | Ranks escolhidos | Vender/alugar acesso |
| `imperiumterreno.admin` | admin | Administradores | `/terrenoadm`, aba Admin e editar qualquer clã |

Os nós de cada opção são configuráveis em `permissoes` (vazio = livre para todo dono de clã).

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumTerreno/config.json`. Recarregar: `/terrenoadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor (quem joga em outro idioma vê o dele, se existir) |
| `prefixo` | `&8[&2Terreno&8] &r` | Prefixo das mensagens no chat |
| `fusoHorario` | `America/Sao_Paulo` | Fuso usado para virar o dia do teto diário de vendas |
| `permissoes` | `imperiumterreno.opcao.<id>` para cada opção | Nó exigido por opção (vazio = livre para todo dono de clã) |
| `msChecagem` | `1000` | Intervalo da checagem de entrada/saída, em ms (250–5000) |
| `segundosConforto` | `5` | Ciclo da vida/vigor de conforto, em segundos (1–60) |
| `vidaPorCiclo` | `3` | Vida devolvida por ciclo (0–20) |
| `vigorPorCiclo` | `10` | Vigor devolvido por ciclo (0–50) |
| `segundosQuedaSegura` | `12` | Segundos sem dano de queda ao sair voando do terreno (0–60) |
| `maxTexto` | `120` | Tamanho máximo das mensagens (10–200) |
| `maxBloqueados` | `30` | Jogadores bloqueados por clã (0–200) |
| `maxSubdivisoes` | `12` | Subdivisões por clã (0–100) |
| `maxLadoSubdivisao` | `96` | Maior lado de uma subdivisão, em blocos (2–512) |
| `maxPorSubdivisao` | `12` | Jogadores com acesso por subdivisão (1–100) |
| `horas` | `manha` 7, `meiodia` 12, `tarde` 17, `noite` 21, `meianoite` 0 | Nomes aceitos em `/terreno hora` → hora do dia (0–24) |
| `climas` | `sol`, `vagalumes`, `nublado`, `neblina`, `chuva`, `tempestade`, `neve`, `aurora` | Nomes aceitos em `/terreno clima` → id do clima do jogo |
| `venda.ligada` | `true` | Liga a venda/aluguel de acesso |
| `venda.taxa` | `0.10` | Fração de cada venda que fica com o servidor (0–0,9) |
| `venda.precoMinimo` | `100` | Preço mínimo de uma oferta |
| `venda.precoMaximo` | `1000000` | Preço máximo de uma oferta |
| `venda.diasMaximo` | `30` | Prazo máximo do acesso, em dias (1–365) |
| `venda.maxAcessos` | `20` | Acessos vendidos ativos por clã (0–200) |
| `venda.tetoDiaCla` | `200000` | Quanto um clã pode receber por dia com vendas |
| `permitirTestes` | `false` | Libera `/terrenoadm teste` (só para testar; deixe `false`) |

Valores fora da faixa são ajustados para o limite mais próximo. Dados: `dados/terrenos.json` (gravação atômica + `.bak`).
Textos: `idiomas/pt-BR.lang` e `idiomas/en-US.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria. Opções
que concedem acesso (como os nós em `permissoes`) só mudam com `imperiumcore.config.comandos`.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumterreno`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/terrenoadm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos (`dados/terrenos.json`). Opções, venda de acesso, telas e auditoria funcionam
  normalmente.
- **Com banco MariaDB/MySQL:** o ImperiumCore copia (espelha) as opções de cada clã para a tabela `terreno_espelho`, para um site,
  painel ou backup. O **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do banco. Só o que mudou é gravado, numa
  thread própria; se o banco cair, a pendência é reenviada sozinha quando ele voltar.

Para ligar: crie o arquivo `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true`, `"segundos"` e o bloco `"banco"`
(`host`, `porta`, `base`, `usuario`, `senha`) e crie a tabela no seu banco:

```sql
CREATE TABLE IF NOT EXISTS terreno_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Para desligar: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.5.5`.
- **Uma fonte de terrenos e clãs:** o **ImperiumClas** `>=1.6.1` (recomendado) **ou** o **SimpleClaims**. Sem nenhum dos dois,
  não há terreno para configurar e a venda de acesso é recusada.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** (1.4.2+) — aparece no **Menu do Reino** (categoria Terrenos e casas; o painel de ADM em Equipe) e a tela ganha
  **Voltar ao menu**; também é a economia com proteção contra pagamento em dobro e respeita o `/fly` da equipe.
- **VaultUnlocked** — economia da venda/aluguel de acesso (sem economia, a venda fica parada; o resto funciona).
- **EssentialsPlus** — respeita o `/fly` da equipe dado por ele.
- **LuckPerms** — permissões por rank e autocompletar dos nós.
- **ImperiumVip** — confere se o VIP do dono está ativo para o pacote do construtor.
- **HyAntiCheat** — o voo dado pelo plugin é o voo oficial do jogo, reconhecido sem configuração.

**Recomendados**
- **ImperiumArmazem** (estoque do clã no mesmo terreno) e **ImperiumEspaco**.

## Não use junto com

Nenhum conflito conhecido com mods de terceiros até esta versão. Achou um? Abra uma issue no GitHub.

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumCore`, o `ImperiumClas` (ou o `SimpleClaims`) e o `ImperiumTerreno` em `mods/`. Para vender acesso, instale também o VaultUnlocked
   e uma economia (o ImperiumEssentials serve).
3. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumTerreno/`.
4. Dê as permissões `imperiumterreno.opcao.*` aos ranks que devem ter cada opção e `imperiumterreno.admin` à administração.
5. Ajuste as opções pela tela de Configurações (Core 1.4+) ou no `config.json` + `/terrenoadm recarregar`.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` vem completo. Para mudar um texto, edite a cópia que o
plugin cria em `mods/ImperiumHub_ImperiumTerreno/idiomas/` e use `/terrenoadm recarregar`. Cada jogador vê as telas e respostas no
idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor); `status`, `recarregar` e `/terrenoadm ver` da equipe
também. Chave que faltar cai no padrão. Para um idioma novo
(ex.: `es-ES.lang`), copie o `en-US.lang`, traduza e coloque na mesma pasta.

## Auditoria e logs
O plugin grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`,
Menu do Reino › Equipe). Todo efeito tem quem fez, o clã, a posição quando há, o antes/depois e o motivo de cada recusa:
- **Opções e textos:** `terreno.opcao`, `terreno.texto`, `terreno.horaclima`.
- **Visitantes:** `terreno.bloquear` / `terreno.desbloquear`, `terreno.expulsar` (origem e destino), `teleporte.terreno.barrado`.
- **Subdivisões:** `terreno.sub.ponto`, `terreno.sub.criar` / `terreno.sub.apagar` (com a área), `terreno.sub.privada`,
  `terreno.sub.dar` / `terreno.sub.tirar`, `terreno.regra.negado`.
- **Venda/aluguel:** `terreno.venda.ofertar` / `terreno.venda.parar`, `terreno.acesso.comprar` (preço, taxa e saldos antes/depois),
  `dinheiro.terreno.venda`, `dinheiro.terreno.estorno`, `terreno.acesso.revogar`, `terreno.acesso.encerrar`.
- **Voo e equipe:** `terreno.voo.ligar` / `terreno.voo.desligar`, `admin.*`; mudanças de configuração pelo painel do Core.

**Compra sem cobrança nem pagamento em dobro:** cada compra é uma operação única do Core (id fixo), numa fila única; o comprador paga, o
acesso e a prova são gravados juntos no arquivo, e o dono recebe por um crédito com referência única (nunca duas vezes). Se algo falha
no meio, a operação fica **pendente para a equipe** em `/auditoria` › Operações — nunca repetida nem desfeita sozinha. Depois de uma
queda, a partida confere as pendências antes de aceitar compras novas.

**Modo seguro:** se o diário da auditoria parar de gravar, compras e pagamentos esperam (com aviso); opções, subdivisões e telas
continuam. **Log técnico:** avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumTerreno/AAAA-MM-DD.jsonl`.

Não é registrado por este plugin: criar/apagar o terreno e convidar/expulsar membros do clã (são do ImperiumClas ou do SimpleClaims); hora/clima aplicados,
vida/vigor de conforto, monstros barrados e danos cancelados ficam só nos contadores do `/terrenoadm status`.

## Perguntas frequentes
- **Não consigo mudar uma opção.** Só o dono do clã muda, e ele precisa da permissão daquela opção.
- **Saí voando do terreno e não morri.** O voo desliga ao sair e a queda fica protegida por `segundosQuedaSegura` (12 s).
- **Os monstros continuam aparecendo.** A opção tira só monstros de nascimento natural; geradores, ovos e eventos continuam.
- **O dono mudou o preço enquanto eu comprava?** A compra só é paga se a oferta for igual à que você viu no `/terreno comprar`.
- **O acesso que comprei sumiu.** Ele venceu (prazo em dias) ou o dono revogou.
- **A venda não aparece.** Falta uma economia (VaultUnlocked + economia) ou `venda.ligada` está `false`.
- **Os valores aparecem como "R$".** Nesta versão o símbolo da moeda é fixo; os valores seguem a economia do seu servidor.
- **Vou desinstalar.** Acessos vendidos continuam como aliados na fonte de terrenos (ImperiumClas ou SimpleClaims) até vencerem ou serem revogados; revogue antes.

## Histórico de versões
- **1.5.1** (27/12/2026) — com o núcleo do ImperiumClas desligado, o acesso vendido não é mais apagado sem ser revogado (a fonte responde "não sei"). Exige ImperiumClas 1.6.1+ como fonte.
- **1.5.0** (27/12/2026) — acesso vendido atravessa a migração do SimpleClaims (id `sc-<id>`) e só é limpo com a fonte confirmando; cobrança pela economia segura do ImperiumCore (preço inteiro, mostrado = cobrado); permissões registradas no boot e coluna Pacote. Exige ImperiumCore 1.5.5+.
- **1.4.0** (27/12/2026) — vira módulo do sistema ImperiumClas: o SimpleClaims deixa de ser obrigatório (com o ImperiumClas 1.4.0 o terreno, os clãs e o acesso vendido vêm do núcleo próprio dele; com o SimpleClaims instalado tudo continua igual).
- **1.3.0** (26/12/2026) — preço da venda de acesso sempre inteiro; o valor mostrado é o cobrado.
- **1.2.4** (23/12/2026) — moeda do servidor pelo ImperiumCore 1.4.4+ (antes "R$" fixo, também no preço da venda de acesso); textos de requisito sem as classes do servidor de origem.
- **1.2.3** (23/12/2026) — versão de publicação (sem mudança de funcionamento).
- **1.2.2** — `status`, `recarregar` e `/terrenoadm ver` da equipe no idioma de quem pede (pt-BR/en-US).
- **1.2.1** — opções editáveis no painel de configurações do ImperiumCore 1.4+.
- **1.2.0** — auditoria central do ImperiumCore, compra de acesso por operação única (sem cobrança/pagamento em dobro), modo seguro,
  idioma por jogador e log técnico.
- **1.1.0** — telas em abas no molde padrão, painel de ADM em tela, entrada no Menu do Reino, textos pt-BR e en-US.
- **1.0.x** — correções de segurança e espelho opcional no banco (MariaDB/MySQL).
- **1.0.0** — primeira versão: opções do terreno, subdivisões e venda/aluguel de acesso.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumArmazem/icone.png" alt="" width="32"> | [ImperiumArmazem](../ImperiumArmazem/README.md) | Armazém virtual do clã no terreno. |
| <img src="../ImperiumClas/icone.png" alt="" width="32"> | [ImperiumClas](../ImperiumClas/README.md) | Guerra de clãs. |
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.md) | Teleporte aleatório seguro por nível. |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.md) | Túmulo com os itens ao morrer. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.md) | VIP com prazo (LuckPerms). |
