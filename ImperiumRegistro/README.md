<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumRegistro — registro de blocos, baús e itens com rollback, backup de inventário e telas

Saiba quem quebrou, colocou, tirou do baú ou matou — e desfaça com prévia. Guarda cópias do inventário (os dados dos itens,
não uma imagem) na morte, ao sair, no teleporte e a cada N minutos, e devolve sem duplicar. Tudo com telas, em português e
inglês, e funciona sozinho.

## O que faz
- Registra: colocar/quebrar blocos (jogador, criatura, explosão), fogo e líquidos que destroem, itens que entram e saem de
  baús e bancadas, itens jogados/pegos, portas/alavancas/botões, mortes (causa e matador), entrada/saída/troca de mundo, chat
  e comandos (com os argumentos sensíveis escondidos).
- Inspetor, pesquisa com filtros, desfazer/refazer com prévia e confirmação, e "desfazer este rollback".
- Backup de inventário com devolução de tudo, de alguns itens ou num baú.

## Recursos que fazem diferença
- **Nenhum rastro perdido:** diário local só de acréscimo, gravado em disco a cada 250 ms, com número sequencial e corrente
  de hashes — qualquer linha alterada ou apagada aparece no `/registroadm conferir`. Banco MariaDB opcional com reenvio
  automático quando ele volta.
- **Sem duplicação:** cada devolução/rollback é uma operação única gravada antes de entregar; repetir, clicar duas vezes,
  dois admins ou reiniciar no meio nunca entregam duas vezes. Itens entregues levam uma marca invisível de origem.
- **Rollback de roubo de baú do jeito certo:** devolve ao baú tirando do inventário do ladrão (online); nunca recria item
  sozinho; tirar 10 e devolver 4 conta como roubo de 6. O que não dá para provar fica para a equipe decidir, com tudo registrado.
- **Modo seguro:** se o disco falhar, as ações que mexem em itens/blocos ficam bloqueadas até voltar.

## Telas (`/registro` ou Menu do Reino › Equipe)
Inspetor · Pesquisar (filtros por botões, resultados paginados, detalhe e "ir até lá") · Desfazer/Refazer (assistente:
o quê → onde → quando → quem → prévia → confirmar) · Inventários (backups por jogador e motivo, item a item, devolver tudo,
devolver marcados, entregar no baú) · Estatísticas (saúde, volume por dia, maiores autores, operações pendentes, últimos
avisos) · Configuração (o que registrar, cópia periódica).

## Comandos
| Comando | O que faz |
|---|---|
| `/registro` (`/reg`) | abre a tela |
| `/registro inspetor` | liga/desliga o inspetor |
| `/registro pesquisar u:jogador t:2h r:10 a:quebrar b:bloco` | pesquisa |
| `/registro pagina [n]`, `/registro perto [raio]` | próxima página; o que houve perto |
| `/registro desfazer <filtro>`, `/registro refazer <filtro>` | prévia (nada muda) |
| `/registro confirmar <id>` | executa exatamente a prévia |
| `/registro inventario <nick>`, `ver <id>`, `backup <nick>`, `devolver <id> [slots]`, `bau <id> <mundo x y z>` | backups de inventário |
| `/registroadm estado`, `conferir`, `operacoes`, `operacao <id> concluida\|desfeita <motivo>`, `reabrir`, `idioma`, `recarregar` | administração |

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumregistro.usar` | Equipe | Abrir a tela `/registro` (Menu do Reino › Equipe) |
| `imperiumregistro.inspetor` | Equipe | Modo inspetor: clicar num bloco ou baú e ver quem mexeu |
| `imperiumregistro.pesquisar` | Equipe | Pesquisar o histórico (jogador, área, período, tipo de ação) |
| `imperiumregistro.desfazer` | Moderação | Desfazer (rollback) mudanças numa área limitada pelo raio máximo |
| `imperiumregistro.desfazer.global` | Administração | Desfazer no servidor inteiro (sem raio) |
| `imperiumregistro.inventario` | Moderação | Ver os backups de inventário dos jogadores |
| `imperiumregistro.inventario.devolver` | Moderação | Devolver um backup de inventário ao jogador |
| `imperiumregistro.inventario.redevolver` | Administração | Reabrir e devolver de novo um backup já usado |
| `imperiumregistro.admin` | Administração | Status, recarregar e a tela de Configuração do plugin |
| `imperiumregistro.admin.decidir` | Administração | Decidir uma operação que ficou inconclusiva (concluir ou desfazer) |

## Configuração
`config.json`: idioma, banco (opcional; nasce desligado), o que registrar (por tipo, mundos e blocos ignorados), backups
(intervalo, morte, saída, teleporte, troca de mundo, quantos guardar), limites do rollback (raio máximo, máximo de mudanças),
retenção. A tela Configuração muda os principais.

## Compatibilidade e recomendações
- **Exigências:** Hytale 0.8.x. Nada mais.
- **Integra com (opcional):** ImperiumCore 1.3+ (banco e auditoria central: as operações aparecem lá e sessão/comandos ficam
  com ele), ImperiumEssentials 1.3+ (entrada no Menu do Reino).
- **Recomendados:** MariaDB para servidores grandes (pesquisa rápida e estatísticas). Sem banco, tudo funciona com o diário.
- Pode rodar ao lado do CoreProtect (usa `/registro`, não `/co`).

## Como traduzir
`/registroadm idioma exportar es-ES` → traduza `idiomas/modelo-es-ES.lang` → renomeie para `es-ES.lang` →
`/registroadm recarregar` → `/registroadm idioma conferir es-ES`. Cada jogador vê no idioma do cliente dele.

## Auditoria e logs
Diário com corrente de hashes (`diario/`), operações (`operacoes.jsonl`), log técnico por dia (`logs/`, com nível, evento e
id de correlação), últimos avisos na tela Estatísticas e no `/registroadm estado`.

## O que o Hytale ainda não permite registrar
Líquido de balde, crescimento de plantas, pistões, funis mexendo em baús sem jogador olhando, recolhimento automático de
itens do chão (só o "pegar" com a tecla) e texto de placas. Quando o jogo expuser, entram.

## Perguntas frequentes
- **Desfazer pode apagar construção de outro jogador?** Não: cada bloco só volta se ainda estiver como o registro deixou;
  se alguém mexeu depois, é pulado e contado como conflito.
- **E se o servidor cair no meio de uma devolução?** Na volta, o Registro confere a marca dos itens: entregue → concluída;
  não começou → desfeita; dúvida → fica reservada e a equipe decide. Nunca entrega de novo sozinho.
- **Funciona sem banco?** Sim (modo arquivo).

## Histórico de versões
- **1.0.1** — registrar, inspecionar, pesquisar e estatísticas; desfazer/refazer e devolução de inventário desligados por padrão (voltam na 1.1); diário mais resistente (linha quebrada, UTF-8 inválido, escrita parcial).
- **1.0.0** — primeira versão: registro, inspetor, pesquisa, desfazer/refazer com prévia, backup e devolução de inventário,
  telas, pt-BR e en-US.
