![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumLive-1.0.4)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumlive)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumLive — câmera automática para transmissões ao vivo

> ⚠️ **Este plugin agora faz parte do ImperiumDiscord.** Tudo o que está descrito aqui vem dentro do **ImperiumDiscord 1.3.3** (ou mais novo) e
> este jar separado não recebe mais atualizações. Instale só o ImperiumDiscord e remova o `ImperiumLive` da pasta `mods/` — a configuração continua valendo.

> Versão 1.1.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O ImperiumLive transforma uma conta da equipe numa câmera de transmissão. Ao ligar, a conta entra no modo espectador nativo do Hytale (o mesmo do `/spectate`), fica invisível para os jogadores e passa a acompanhar, em terceira pessoa, um jogador sorteado. A cada intervalo (60 s por padrão) a câmera troca para outro jogador, se houver.

Quando não há ninguém para filmar, a câmera faz um passeio cinematográfico: uma volta suave em círculo em volta de um ponto central (configurável) ou um percurso pelos pontos marcados em jogo pela administração.

Na tela da conta da câmera aparece só o título "Assistindo: Fulano" (ou o título do passeio) — nunca coordenadas. Ao desligar, a conta volta exatamente para onde estava, então a live não serve de teleporte.

Qualquer jogador pode pedir para não aparecer na transmissão com `/live privacidade`. Equipe, contas em mundos bloqueados (por padrão os mundos cujo nome começa com `espacos`) e jogadores mortos ou espectando também nunca são filmados.

## Recursos
- Câmera em terceira pessoa presa ao jogador, usando o espectador nativo do jogo.
- Troca automática de jogador por tempo configurável; troca manual com `/live proximo`.
- Passeio cinematográfico em círculo (centro, raio, altura e duração configuráveis) ou por até 40 pontos marcados em jogo.
- Segue o alvo até outro mundo (só a conta da câmera viaja; o alvo nunca é mexido).
- Privacidade por jogador (`/live privacidade`) e permissão para esconder a equipe.
- Mundos bloqueados por prefixo de nome.
- Retorno automático ao ponto de origem ao desligar.
- Sessão gravada: se a conta cair ou o servidor reiniciar, a live volta sozinha 5 segundos depois de a conta entrar.

## Telas
O ImperiumLive não tem tela própria nem entrada no Menu do Reino: tudo é feito por comando no chat. Na conta da câmera aparece apenas o título na tela (nome de quem está sendo filmado ou o título do passeio), que pode ser desligado com `mostrarNome`.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/live` | `/live` | Sem permissão de equipe: mostra a explicação e se você está visível ou não para a live | livre | Chat |
| `/live privacidade` | `/live privacidade` | Liga/desliga "não quero aparecer na live" | livre | Chat |

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/live` | `/live` | Na própria conta: liga a câmera; de novo, desliga e volta ao lugar | `imperiumlive.usar` | Chat |
| `/live proximo` | `/live proximo` | Troca para o próximo jogador | `imperiumlive.usar` | Chat |
| `/live parar` | `/live parar` | Desliga a câmera e volta ao lugar de antes | `imperiumlive.usar` | Chat |
| `/live status` | `/live status` | Resumo do estado da live (também funciona no console) | `imperiumlive.usar` | Chat |
| `/live seguir` | `/live seguir <nick>` | Prende a câmera num jogador (respeita privacidade, equipe e mundos bloqueados) | `imperiumlive.admin` | Chat |
| `/live ponto add` | `/live ponto add` | Marca sua posição e direção atuais como ponto do passeio | `imperiumlive.admin` | Chat |
| `/live ponto lista` | `/live ponto lista` | Lista os pontos do passeio | `imperiumlive.admin` | Chat |
| `/live ponto limpar` | `/live ponto limpar` | Apaga os pontos (volta ao passeio em círculo) | `imperiumlive.admin` | Chat |
| `/live recarregar` | `/live recarregar` | Relê config e idiomas (também funciona no console) | `imperiumlive.admin` | Chat |

Pelo console, `/live` mostra o resumo do estado.

## Permissões
| Nó | Quem deve ter | O que libera | Pacote |
|---|---|---|---|
| `imperiumlive.usar` | Equipe / conta da câmera | Ligar, desligar, próximo, parar, status | moderador |
| `imperiumlive.admin` | Administração | Seguir jogador, pontos do passeio, recarregar | admin |
| `imperiumlive.oculto` | Equipe e conta da câmera | Nunca aparecer na live (o nome do nó pode ser trocado em `permissaoOculto`) | moderador |

`/live` (explicação) e `/live privacidade` são livres para todos.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumLive/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma das mensagens do plugin |
| `prefixo` | `&8[&dLive&8] &r` | Prefixo das mensagens no chat |
| `permissaoOculto` | `imperiumlive.oculto` | Quem tem esta permissão nunca é filmado |
| `segundosPorJogador` | `60` | Tempo em cada jogador antes de trocar (10–3600) |
| `mundosBloqueados` | `["espacos"]` | Mundos não filmados (vale o começo do nome) |
| `mostrarNome` | `true` | Mostra o título "Assistindo: Fulano" na tela da câmera |
| `voltarAoDesligar` | `true` | Ao desligar, a conta volta para onde estava |
| `passeio.ligado` | `true` | Liga o passeio quando não há ninguém para filmar |
| `passeio.mundo` | `default` | Mundo do passeio em círculo |
| `passeio.x` | `null` | Centro do passeio em círculo, X — vazio = spawn do mundo do passeio; para outro lugar, grave X, Y e Z |
| `passeio.y` | `null` | Centro do passeio em círculo, Y — vazio = spawn do mundo do passeio |
| `passeio.z` | `null` | Centro do passeio em círculo, Z — vazio = spawn do mundo do passeio |
| `passeio.raio` | `30` | Raio da volta (4–200) |
| `passeio.altura` | `18` | Altura da câmera acima do centro (-20–120) |
| `passeio.segundosVolta` | `48` | Duração de uma volta inteira (12–600) |
| `passeio.pontos` | `[]` | Pontos marcados com `/live ponto add` (mundo, x, y, z, yaw, pitch); com pontos, o passeio vai de um ao outro. Todos no mesmo mundo, até 40 |
| `passeio.segundosPorPonto` | `8` | Tempo entre pontos (2–120) |

De fábrica o passeio gira em volta do spawn do mundo `passeio.mundo` (`passeio.x/y/z` vazios). Para outro centro, grave os três números, ou marque pontos com `/live ponto add`.

Dados: `mods/ImperiumHub_ImperiumLive/dados/sessoes.json` (live ligada e lugar de volta) e `dados/nao-filmar.json` (quem pediu privacidade).
Recarregar: `/live recarregar`.

## Painel de configurações (ImperiumCore 1.4+)
O ImperiumLive registra a sua classe de config no painel do ImperiumCore. Com o **ImperiumCore 1.4+**, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): cada valor é conferido pela faixa da classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e a troca vai para a auditoria do Core. A opção `permissaoOculto` mexe com acesso e só pode ser trocada por quem também tem `imperiumcore.config.comandos`.

As permissões do plugin aparecem no catálogo `/permissoes` e no LuckPerms (`/lp tree imperiumlive`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/live recarregar` (o plugin funciona igual e só avisa no log que a tela não está disponível).

## Banco de dados (opcional)
O ImperiumLive funciona em dois modos:
- **Sem banco (padrão de fábrica):** tudo fica em arquivos JSON na pasta do plugin. Todas as funções funcionam.
- **Com banco MariaDB/MySQL:** com o **ImperiumCore 1.2.1+**, o plugin copia os seus dados (espelho) para a tabela `live_espelho` — útil para sites, painéis e backup. O **arquivo continua sendo a fonte da verdade**: o jogo nunca depende do banco. O que vai: `sessao` (live ligada e lugar de volta) e `nao_filmar` (quem pediu privacidade). Só o que mudou é gravado; o que sumiu do arquivo é apagado do banco. Banco fora: o jogo segue e a pendência é reenviada sozinha quando o banco volta.

O espelho **só liga** se existir o arquivo `mods/ImperiumHub_ImperiumCore/espelho.json` com os dados da conexão (`ligado`, `segundos`, `banco`: `host`, `porta`, `base`, `usuario`, `senha`). Sem esse arquivo, fica só no disco. O plugin não cria a tabela: crie-a no seu banco com este esquema:

```sql
CREATE TABLE IF NOT EXISTS live_espelho (
  tipo VARCHAR(32) NOT NULL, chave VARCHAR(120) NOT NULL, uuid CHAR(36) NULL, nick VARCHAR(32) NULL,
  dados LONGTEXT NOT NULL CHECK (JSON_VALID(dados)), hash CHAR(40) NOT NULL, atualizado_em DATETIME(3) NOT NULL,
  PRIMARY KEY (tipo, chave), KEY ix_uuid (uuid), KEY ix_atualizado (atualizado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Para desligar: `"ligado": false` no `espelho.json` (ou apague o arquivo). O log da partida diz se o espelho ligou.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado na 0.8.3) · Java 25.
- **ImperiumCore 1.2.1+** (1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **LuckPerms** — declarado só para ordem de carga; as permissões funcionam com qualquer sistema de permissões do servidor. Com o Core 1.4+, os nós aparecem no `/lp tree` e no editor web.
- **ImperiumCore 1.4+** — opções editáveis pela tela Configurações e permissões no catálogo `/permissoes`.

**Recomendados**
- **ImperiumEspaco** — os mundos privados dele começam com `espacos`, que já vem bloqueado na live.
- **LuckPerms** — para dar `imperiumlive.oculto` a um grupo inteiro da equipe de uma vez.

## Instalação
1. Pare o servidor.
2. Coloque o jar do ImperiumCore (1.2.1+) e o do ImperiumLive em `mods/`.
3. Suba o servidor (a pasta `mods/ImperiumHub_ImperiumLive/` é criada com o `config.json`).
4. Ajuste o centro do passeio (`passeio.mundo` e `passeio.x/y/z`) para o spawn do seu mapa, ou marque pontos com `/live ponto add`.
5. Dê `imperiumlive.usar`, `imperiumlive.admin` e `imperiumlive.oculto` à equipe e à conta da câmera.
6. Rode `/live recarregar`.

## Como traduzir
- Os textos ficam em `mods/ImperiumHub_ImperiumLive/idiomas/<idioma>.lang` (copiados do jar na primeira subida; editáveis). As chaves `cmd.*` e `arg.*` também são as descrições dos comandos no jogo.
- O idioma das mensagens é o do servidor, escolhido em `idioma` no config.
- Para um idioma novo, crie `idiomas/<codigo>.lang` (ex.: `es-ES.lang`) na mesma pasta; chave que faltar cai no padrão. Com o ImperiumCore 1.3+, `/imperiumcore idioma exportar` gera o modelo com todas as chaves e `/imperiumcore idioma conferir` aponta chaves faltando ou sobrando.
- O `en-US.lang` que vem no jar está completo em inglês (desde a 1.0.4); status, recarregar e pontos do passeio saem no idioma do jogo de quem vê, e o resto segue o `idioma` do config (ponha `"idioma": "en-US"` para tudo em inglês).
- O subtítulo mostrado na tela da câmera (chave `hud.sub`) vem como "Transmissão ao vivo": para pôr o nome do seu servidor, troque o texto dessa chave no seu `idiomas/<idioma>.lang` e rode `/live recarregar`.

## Auditoria e logs
- O log do servidor registra a partida (intervalo, tipo de passeio, sessões guardadas, quantos pediram privacidade), cada ponto de passeio marcado (quem, mundo e posição), a limpeza dos pontos, cada recarga e os erros com a causa.
- Com o ImperiumCore 1.4+, cada mudança de configuração feita pela tela vai para a auditoria central do Core (quem, opção, antes e depois).
- `/live status` mostra quem está com a live ligada, quem está sendo filmado e quantos jogadores estão fora da live.

## Perguntas frequentes
**A câmera pode ser usada para espiar a base de alguém?** Só quem tem `imperiumlive.usar` liga a câmera, e ao desligar a conta volta ao ponto de origem. Nenhuma coordenada é mostrada.

**Não quero aparecer na live. O que faço?** Digite `/live privacidade`. A câmera troca de alvo no segundo seguinte, e isso vale também para `/live seguir`.

**O que acontece se a conta da câmera cair?** A sessão fica gravada; quando a conta entrar de novo, a live volta sozinha 5 segundos depois.

**O passeio dá voltas no lugar errado.** O centro padrão é só um exemplo. Ajuste `passeio.x/y/z` e `passeio.mundo`, ou marque pontos com `/live ponto add`.

**Por que a câmera não troca de jogador?** Ela só troca se houver outro jogador que possa ser filmado (fora da equipe, sem privacidade, vivo e fora de mundos bloqueados).

**Tirei o plugin com a live ligada e a conta ficou em espectador.** Desligue a live antes de remover o plugin; se já removeu, saia do modo espectador com o `/spectate` do próprio jogo.

## Histórico de versões
- **1.1.1** (26/12/2026) — com o módulo desligado ou com erro, o `/live` responde "módulo desligado"; jar antigo conferido antes do setup. Vem no ImperiumDiscord 1.3.1.
- **1.1.0** (26/12/2026) — o Live agora vem **dentro do ImperiumDiscord 1.3.0** (módulo; não instale jar separado). Mesma pasta (`mods/ImperiumHub_ImperiumLive/`), mesmo config, comandos, permissões e textos; liga/desliga em `modulos.live.ligado` no config do ImperiumDiscord. Com o jar antigo instalado, o módulo espera você tirá-lo.
- **1.0.4** (23/12/2026) — centro do passeio vazio de fábrica (`passeio.x/y/z` = `null` → spawn do mundo do passeio); textos de status, recarregar e pontos no idioma de quem vê; `en-US.lang` traduzido de verdade.
- **1.0.3** (23/12/2026) — subtítulo da câmera (`hud.sub`) neutro de fábrica: "Transmissão ao vivo" (o nome do seu servidor vai em `idiomas/`).
- **1.0.2** (23/12/2026) — opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- **1.0.1** (22/12/2026) — espelho opcional dos dados em banco MariaDB/MySQL (ImperiumCore 1.2.1+).
- **1.0.0** (22/12/2026) — primeira versão: câmera espectadora nativa, troca automática, passeio cinematográfico, privacidade por jogador.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumDiscord/icone.png" alt="" width="32"> | [ImperiumDiscord](../ImperiumDiscord/README.md) | Chat e avisos entre o servidor e o Discord. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.md) | Hologramas com dados ao vivo e guia do servidor. |
| <img src="../ImperiumVotos/icone.png" alt="" width="32"> | [ImperiumVotos](../ImperiumVotos/README.md) | Recompensas por voto em listas de servidores. |
