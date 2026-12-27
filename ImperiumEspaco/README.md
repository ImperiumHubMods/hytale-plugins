![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumEspaco-1.2.3)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumespaco)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumEspaco — ilha privada para cada jogador, num mundo à parte

> ⚠️ **Este plugin agora faz parte do ImperiumPortal.** Tudo o que está descrito aqui vem dentro do **ImperiumPortal 2.4.2** (ou mais novo) e
> este jar separado não recebe mais atualizações. Instale só o ImperiumPortal e remova o `ImperiumEspaco` da pasta `mods/` — a configuração continua valendo.

> Versão 1.3.0 (módulo do ImperiumPortal 2.3.0) · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz

O ImperiumEspaco dá a cada jogador autorizado (por exemplo, quem tem VIP) uma **ilha só dele**, de 64×64 blocos por padrão, num **mundo separado e vazio**. As ilhas ficam a 1.024 blocos uma da outra, então ninguém vê o vizinho.

No mundo dos espaços **não há PvP, criaturas nascendo nem dano de queda**, e o dia é fixo. Só o dono e os **convidados** constroem; fora das ilhas ninguém constrói. O dono pode **abrir o espaço para visitas** (visitante só olha).

Para não pesar no servidor, o mundo dos espaços é **descarregado** quando fica vazio por alguns minutos e só volta a carregar quando alguém entra. A ilha é criada na primeira vez que o jogador vai ao seu espaço.

## Recursos

- Ilha própria criada automaticamente (tamanho, camadas do chão, borda e muda configuráveis).
- Mundo à parte, vazio, sem PvP, sem criaturas, sem dano de queda.
- Convites (até 10 por espaço, configurável) e espaço aberto a visitas.
- Volta para onde o jogador estava ao sair.
- Quem cai no vazio ou sai da ilha é trazido de volta; quem entra numa ilha sem acesso é retirado.
- Mundo descarregado quando vazio (desempenho).
- Ilha construída **uma vez só**, mesmo com clique duplo ou queda do servidor no meio.
- Sem a permissão (ex.: VIP acabou), o espaço fica guardado e volta quando a permissão voltar.
- Telas para o jogador e para a equipe, nos idiomas pt-BR e en-US (cada um vê no idioma do próprio jogo).

## Telas

- **Espaço Privado** — `/espaco` (ou `/espaco menu`); no Menu do Reino: **Terrenos e casas › Espaço Privado**. Abas: **Meu espaço** (situação, Ir/Criar, Sair, abrir/fechar a visitas, convidar, convidados com Remover — com confirmação) e **Visitar** (espaços em que você é convidado ou que estão abertos, e visitar pelo nick do dono).
- **Espaços (admin)** — `/espacoadm`; no Menu do Reino: **Equipe › Espaços (admin)** (permissão `imperiumespaco.admin`). Estado, recarregar, ver/ir/apagar o espaço de um jogador (escolhido numa lista) e carregar/descarregar o mundo.

As telas seguem o molde padrão das telas Imperium: caminho no topo (Menu › Mod › Aba), abas, **Voltar**, **Início**, **Voltar ao menu** (só com o ImperiumEssentials) e **Fechar**. Ação perigosa (tirar convite, apagar espaço) pede **confirmação** na própria tela, e a confirmação executa exatamente o que mostrou. A tela nunca libera mais que o comando. Ficam só no chat os comandos de teste (`simular`, `teste`, `testerepetir`).

## Comandos

### Jogadores

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/espaco` | `/espaco` | Abre a tela do seu espaço | livre (para ter um espaço: `imperiumespaco.usar`) | Tela |
| `/espaco menu` | `/espaco menu` | Abre a tela do seu espaço | livre | Tela |
| `/espaco ir` | `/espaco ir` | Vai ao seu espaço (cria a ilha na 1ª vez) | `imperiumespaco.usar` (configurável em `permissao`) | Chat |
| `/espaco sair` | `/espaco sair` | Sai do mundo dos espaços e volta para onde estava | livre | Chat |
| `/espaco convidar` | `/espaco convidar <nick>` | Convida um jogador (pode entrar e construir); Tab sugere nicks | livre (precisa ter um espaço) | Chat |
| `/espaco remover` | `/espaco remover <nick>` | Tira o convite | livre (precisa ter um espaço) | Chat |
| `/espaco visitar` | `/espaco visitar <nick>` | Visita o espaço de quem te convidou ou que está aberto | livre | Chat |
| `/espaco membros` | `/espaco membros` | Seus convidados e os espaços em que você é convidado | livre | Chat |
| `/espaco publico` | `/espaco publico` | Abre/fecha o espaço para visitas | livre (precisa ter um espaço) | Chat |
| `/espaco info` | `/espaco info` | Informações do seu espaço | livre | Chat |

### Administração

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/espacoadm` | `/espacoadm` | Abre a tela de administração | `imperiumespaco.admin` | Tela |
| `/espacoadm status` | `/espacoadm status` | Espaços criados e estado do mundo | `imperiumespaco.admin` | Chat |
| `/espacoadm recarregar` | `/espacoadm recarregar` | Relê config, textos e espaços | `imperiumespaco.admin` | Chat |
| `/espacoadm ver` | `/espacoadm ver <nick>` | Espaço de um jogador | `imperiumespaco.admin` | Chat |
| `/espacoadm ir` | `/espacoadm ir <nick>` | Vai ao espaço de um jogador (a equipe entra em qualquer um) | `imperiumespaco.admin` | Chat |
| `/espacoadm apagar` | `/espacoadm apagar <nick>` | Apaga o registro do espaço (a ilha fica no mundo) | `imperiumespaco.admin` | Chat |
| `/espacoadm carregar` | `/espacoadm carregar` | Carrega o mundo dos espaços agora | `imperiumespaco.admin` | Chat |
| `/espacoadm descarregar` | `/espacoadm descarregar` | Descarrega o mundo agora (só vazio) | `imperiumespaco.admin` | Chat |
| `/espacoadm simular` | `/espacoadm simular <nick> <dono> <ação>` | Teste de acesso: `ver` sempre; `convidar`, `remover` e `publico` só com `permitirTestes` | `imperiumespaco.admin` | Chat |
| `/espacoadm teste` | `/espacoadm teste <nick>` | Só para teste (`permitirTestes`): cria o espaço e a ilha de um dono de teste | `imperiumespaco.admin` | Chat |
| `/espacoadm testerepetir` | `/espacoadm testerepetir <nick>` | Só para teste (`permitirTestes`): pede de novo a ilha já construída com o mesmo id — prova que nada é posto em dobro | `imperiumespaco.admin` | Chat |

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumespaco.usar` | VIP (ou quem você quiser) | Ter um espaço e ir até ele (o nó pode ser trocado na chave `permissao`) |
| `imperiumespaco.admin` | Administradores | `/espacoadm` (tela e subcomandos), entrar em qualquer espaço e a opção "Espaços (admin)" no Menu do Reino |

Os demais comandos de jogador são livres (convidado e visitante não precisam de permissão).

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumEspaco/config.json` (criado no primeiro início). Recarregar: `/espacoadm recarregar`. Mudar mundo, distância ou tamanho depois de criar espaços só vale para os novos.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor para os textos do plugin |
| `prefixo` | `&8[&dEspaço&8] &r` | Prefixo das mensagens no chat |
| `mundo` | `espacos` | Nome do mundo dos espaços (minúsculas, números e `_`, 3 a 32) |
| `tamanho` | `64` | Lado da ilha em blocos (par, 16 a 256) |
| `distancia` | `1024` | Distância entre os centros das ilhas (mínimo tamanho + 256, até 8192) |
| `colunas` | `32` | Ilhas por linha da grade |
| `altura` | `100` | Altura do chão da ilha |
| `alturaConstrucao` | `96` | Quanto dá para construir acima do chão |
| `profundidade` | `24` | Quanto dá para cavar abaixo do chão |
| `camadas` | `Soil_Grass, Soil_Dirt, Soil_Dirt, Rock_Stone, Rock_Stone` | Camadas do chão, de cima para baixo (até 8) |
| `borda` | `Rock_Stone_Brick` | Bloco da borda (vazio = sem borda) |
| `muda` | `Plant_Sapling_Oak` | Muda no centro (vazio = nenhuma) |
| `maxMembros` | `10` | Convidados por espaço (0 a 50) |
| `permissao` | `imperiumespaco.usar` | Permissão para ter um espaço |
| `minutosDescarregar` | `3` | Minutos com o mundo vazio para descarregar (0 = nunca) |
| `segundosVigia` | `2` | Intervalo da conferência de quem caiu no vazio ou saiu da ilha |
| `segundosEspera` | `1` | Espera antes do teleporte (deixa a ilha carregar) |
| `permitirTestes` | `false` | Só para teste: libera `teste`, `testerepetir` e as ações de `simular` que mexem em convites |

Dados: `dados/espacos.json` (espaços, convidados e pontos de volta).

**Textos do seu servidor:** algumas mensagens padrão chamam o acesso de "Passe VIP" e indicam o comando `/vip` (ex.: `erro.sem-vip`, `tela.sem-vip`). Se o seu servidor usa outro nome ou outro comando, troque esses textos em `idiomas/pt-BR.lang` e `idiomas/en-US.lang` e use `/espacoadm recarregar`.

## Painel de configurações (ImperiumCore 1.4+)

Com o ImperiumCore 1.4 ou mais novo, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pela faixa da classe de config, o arquivo anterior vira `.bak`, o plugin é recarregado na hora e a troca vai para a auditoria. A opção `permissao` (concede acesso) só muda com `imperiumcore.config.comandos`.

As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edita-se o `config.json` e usa-se `/espacoadm recarregar`.

## Banco de dados (opcional)

O Espaço funciona nos dois modos:

- **Sem banco (padrão de fábrica):** tudo fica em `dados/espacos.json`. Todas as funções funcionam — espaços, convites, visitas, telas e auditoria.
- **Com banco MariaDB/MySQL:** o ImperiumCore copia (espelha) os dados para a tabela `espaco_espelho` — útil para mostrar em um site ou painel. O arquivo continua sendo a fonte da verdade: o jogo nunca depende do banco. O que vai: `espaco` (cada espaço: dono, convidados, aberto ou não) e `volta` (onde o jogador estava antes de entrar). Só o que mudou é gravado, numa thread própria; banco fora do ar = a pendência fica guardada e é reenviada sozinha quando ele volta.

O espelho só liga se existir `mods/ImperiumHub_ImperiumCore/espelho.json` com `"ligado": true` e o bloco `banco` (endereço, porta, base, usuário e senha do **seu** banco). Sem esse arquivo, fica só no disco (uma linha no log). Para desligar, `"ligado": false` ou apague o arquivo. O plugin não cria a tabela sozinho; crie no seu banco:

```sql
CREATE TABLE IF NOT EXISTS espaco_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), testado na 0.8.3 · Java 25.
- **ImperiumCore 1.3.3+** (auditoria, operação única, idiomas e log técnico; 1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials 1.4.2+** — com ele, aparece no Menu do Reino (categoria Terrenos e casas; a da equipe em Equipe) e as telas ganham **Voltar ao menu**. Sem ele, tudo funciona igual pelos comandos.
- **ImperiumVip** — diz se o dono de um espaço ainda tem VIP quando ele está fora do jogo (sem ele, vale a permissão de quando o dono esteve online).
- **LuckPerms** — dá a permissão `imperiumespaco.usar` ao grupo VIP (ou a quem você quiser).
- **EssentialsPlus** — jogador invisível (`/vanish`) não aparece nas listas e sugestões de nick.

**Recomendados**
- **ImperiumTerreno** (proteção de terreno no mundo principal) e **ImperiumArmazem** (armazém) — completam a categoria Terrenos e casas.

## Instalação

1. Pare o servidor.
2. Copie `ImperiumCore` (1.3.3+) e `ImperiumEspaco-1.2.2.jar` para a pasta `mods/`.
3. Suba o servidor; o `config.json` é criado.
4. Dê `imperiumespaco.usar` ao grupo que pode ter espaço e `imperiumespaco.admin` à equipe.
5. Ajuste tamanho e aparência da ilha antes de os jogadores criarem espaços e use `/espacoadm recarregar`.

## Como traduzir

Os textos ficam em `mods/ImperiumHub_ImperiumEspaco/idiomas/` (`pt-BR.lang` padrão, `en-US.lang` completo). Cada jogador vê telas e mensagens no idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor). Para outro idioma, crie `idiomas/<código>.lang` (ex.: `es-ES.lang`) com as mesmas chaves — sem recompilar; chave que faltar cai no padrão. Com o ImperiumCore, `/imperiumcore idioma exportar` gera o arquivo modelo e `/imperiumcore idioma conferir` aponta chaves faltando ou sobrando. Depois, `/espacoadm recarregar`.

## Auditoria e logs

O plugin grava na **auditoria central do ImperiumCore** (consulta em `/auditoria` ou Menu do Reino › Equipe):
- `teleporte.espaco.ir` / `.visitar` / `.admin` / `.sair` / `.vigia` — idas e voltas com origem e destino, e recusas com o motivo (sem convite, sem permissão, dono sem VIP…).
- `espaco.criar`, `espaco.ilha.construir` (onde, blocos postos, camadas, borda, muda), `espaco.convidar`, `espaco.desconvidar`, `espaco.publico`, `espaco.apagar`, `espaco.expulsar` e `protecao.barrar` (bloco protegido, no máximo um registro a cada 2 s por jogador).
- Ações da equipe (`admin.*`) e do sistema (`mundo.espacos.carregar` / `descarregar`).

**Nada em dobro:** a ilha é construída por **operação única** do Core, com a prova gravada no próprio `espacos.json`. Clique duplo, dois pedidos ou reinício no meio não põem blocos de novo; se o servidor cair no meio, a operação aparece como pendente para a equipe em `/auditoria` › Operações. Com o diário da auditoria parado (modo seguro), criar espaço e construir ilha ficam recusados; ir, sair, visitar e convidar continuam. O plugin não paga nem cobra nada.

**Log técnico:** avisos e erros vão para `mods/ImperiumHub_ImperiumCore/logs/ImperiumEspaco/AAAA-MM-DD.jsonl`, com o id da operação para ligar o erro ao que o jogador fez.

## Perguntas frequentes

**Meu VIP acabou. Perdi a ilha?** Não. Ela fica guardada; você só não entra até ter a permissão de novo.

**Visitantes podem quebrar coisas?** Não. Visitante só olha; só o dono e os convidados constroem.

**O mundo dos espaços pesa no servidor?** Ele só fica carregado com alguém dentro e é descarregado depois de `minutosDescarregar` vazio.

**Mudei o tamanho da ilha. As antigas mudam?** Não; só as ilhas criadas depois.

**Caí da ilha. E agora?** Você é trazido de volta automaticamente.

**Apaguei o espaço de um jogador. A ilha some?** Não: só o registro é apagado. Se ele criar de novo, nasce outra ilha.

## Histórico de versões
- **1.3.0** (26/12/2026) — vira módulo do ImperiumPortal 2.3.0; ilha protegida também contra balde, colheita, girar, montar, empurrar e explosão.
- **1.2.3** (23/12/2026) — moeda do ImperiumCore 1.4.4 (sem "R$" fixo no código).

- **1.2.2** (23/12/2026) — aviso de licença (`LICENSE.txt`, pt/en) dentro do jar; nada muda no jogo.
- **1.2.1** — opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- **1.2.0** — auditoria central (teleportes, criar, ilha, convites, visitas, ações da equipe), ilha por operação única com retomada segura, modo seguro, idioma por jogador e log técnico.
- **1.1.0** — telas no molde padrão (jogador e equipe), `/espaco` abre a tela, opções no Menu do Reino, escolha do jogador numa lista e sugestão de nicks.
- **1.0.2** — cópia opcional dos dados em banco MariaDB/MySQL (espelho do ImperiumCore).
- **1.0.1** — revisão de segurança: quem entra numa ilha sem acesso (por teleporte de outro mod, convite tirado, VIP acabou) é retirado na hora; `/espacoadm simular`.
- **1.0.0** — primeira versão: ilha privada num mundo à parte, convites, visitas e mundo que descarrega quando vazio.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumPortal/icone.png" alt="" width="32"> | [ImperiumPortal](../ImperiumPortal/README.md) | Teleporte aleatório seguro por nível. |
| <img src="../ImperiumReliquias/icone.png" alt="" width="32"> | [ImperiumReliquias](../ImperiumReliquias/README.md) | Itens VIP especiais presos ao dono. |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.md) | Túmulo com os itens ao morrer. |
| <img src="../ImperiumVip/icone.png" alt="" width="32"> | [ImperiumVip](../ImperiumVip/README.md) | VIP com prazo (LuckPerms). |
