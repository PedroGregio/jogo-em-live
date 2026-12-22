# Protocolo e contratos

Fonte da verdade entre `server/`, `public/` e `test/`. Só o Claude principal edita este arquivo; quem precisar de mudança pede a ele.

## Arquivos por agente
| Agente | Edita |
|---|---|
| backend | `server/`, `package.json`, `package-lock.json`, `Dockerfile`, `.dockerignore`, `fly.toml` |
| frontend | `public/` |
| qa | `test/` (inclui a configuração do Playwright) |
| principal | `CLAUDE.md`, `docs/`, `.claude/agents/`, `.gitignore` |

## Fases
`waiting → prep → match → suspense → result → waiting`

| Fase | Duração | Fim |
|---|---|---|
| `waiting` | sem limite | 2 ou mais na fila: os 2 primeiros saem da fila e viram os jogadores |
| `prep` | 10 s | tempo → `match`. Se alguém sair → `waiting`, e quem ficou volta ao 1º lugar |
| `match` | 60 s | tempo, dois travados, saída ou inatividade → `suspense` |
| `suspense` | 3 s | tempo → `result` |
| `result` | 7 s | tempo → `waiting`; quem não escolheu volta ao menu |

## Conexão
WebSocket em `/ws`, mensagens JSON com o campo `type`. O cliente envia `hello` primeiro; antes disso o servidor não envia nada e ignora o resto. Depois do `hello`, o servidor responde `you`, `state` e `queue`.

## Cliente → servidor
| Mensagem | Efeito |
|---|---|
| `{type:"hello", browserId, tabId}` | Identifica. `browserId` fica no `localStorage`, `tabId` no `sessionStorage`; ambos são UUID, secretos, nunca repassados a outros |
| `{type:"join", nick}` | Entra no fim da fila. Só com papel `idle` e `canJoin` |
| `{type:"leave"}` | Sai da fila, preparação, partida ou resultado, na hora |
| `{type:"move", dir}` | `up`, `down`, `left` ou `right`. Só jogador, em `match`. Mesmo sem mover peças, reinicia a inatividade |
| `{type:"again"}` | Só com `canAgain`. Vai para o fim da fila com o mesmo nickname |

Mensagem inválida, fora de hora ou de quem não tem o papel é ignorada, sem derrubar o servidor. Limites: 1 KB por mensagem; mais de 30 mensagens por segundo por conexão são descartadas.

## Servidor → cliente
**`you`**, individual, a cada mudança:
```
{type:"you", id, role, nick, canJoin, canAgain}
```
- `role`: `idle` (menu ou espectador), `queued` ou `player` (de `prep` até `result`, enquanto não sair).
- `id`: id público da participação atual, ou `null` em `idle`. Cada entrada na fila gera um id novo.
- `canJoin`: falso para quem já participa e para a segunda aba do mesmo navegador.
- `canAgain`: verdadeiro só em `result`, para participante que ainda está presente.

**`state`**, a cada mudança de fase e na conexão:
```
{type:"state", phase, msLeft, players:[{id, nick, board?}], result?}
board  = {tiles:[[tileId, value, cell], ...], score, stuck}
result = {outcome, winnerId, reason}
```
- `msLeft`: tempo restante da fase em ms, `null` em `waiting`. O cliente conta a partir dele com `performance.now()`.
- `players`: vazio em `waiting`, 2 itens nas outras fases.
- `board`: a partir de `match`. Em `match` e `suspense`, um jogador recebe **só o próprio**; os demais recebem os dois. Em `result`, todos recebem os dois.
- `result`: só na fase `result`. `outcome`: `win`, `draw` ou `none`. `winnerId` é `null` se não for `win`. `reason`: `time` (tempo ou dois travados), `left` (saída ou queda) ou `idle` (inatividade).
- `cell`: 0 a 15, por linhas, a partir do canto superior esquerdo.

**`board`**, a cada movimento que altera o tabuleiro (para o rival, não é enviado):
```
{type:"board", id, tiles, gone:[[tileId, cell], ...], spawned, score, stuck}
```
- `tiles`: tabuleiro completo após o movimento. Na fusão, uma peça mantém o id com o valor dobrado e a outra vai para `gone`, com a célula até onde desliza.
- `spawned`: id da peça nova.

**`queue`**, a cada mudança da fila: `{type:"queue", entries:[{id, nick}, ...]}`. Só quem espera, em ordem; não inclui os 2 jogadores.

**`notice`**: `{type:"notice", code, nick?}`
| `code` | Para quem | Quando |
|---|---|---|
| `bad_nick` | quem enviou | nickname recusado |
| `other_tab` | quem enviou | outra aba do navegador já participa |
| `kicked_idle` | o expulso | inatividade; chega junto do `you` com `idle` |
| `round_cancelled` | todos | alguém saiu na preparação; `nick` é de quem saiu |
| `replaced` | aba antiga | outra conexão assumiu o lugar. O servidor fecha com o código 4001 e o cliente não reconecta |

## Regras
- **Fusão:** 2048 clássico; cada peça se funde no máximo uma vez por movimento, e o valor formado soma aos pontos.
- **Sorteio:** 2 peças iniciais; peça nova com valor 2 (90%) ou 4 (10%). Mesma semente para os dois jogadores, com contagem separada. Movimento que não altera o tabuleiro não consome sorteio. A semente nunca sai do servidor.
- **Inatividade:** 15 s sem `move`, contados do início da partida. Os dois são avaliados no mesmo instante: ambos inativos → `none`. Tabuleiro travado não é expulso.
- **Saída na partida:** o outro vence, independentemente dos pontos.
- **Suspense e resultado:** o resultado já está definido; sair não o altera.
- **Nickname:** remover espaços das pontas; 1 a 25 grafemas (`Intl.Segmenter`); no máximo 300 unidades UTF-16; recusar caracteres de controle e nomes sem nada visível.
- **Queda (etapa 2):** 5 s para voltar, mantendo lugar e papel, com os relógios correndo. Vencido o prazo, vale como saída. Na partida, se o outro também estiver desconectado nesse instante → `none`. Se o tempo acabar durante a tolerância, valem os pontos.
- **Abas (etapa 2):** mesmo `browserId` e mesmo `tabId` retomam o lugar e derrubam a conexão antiga (`replaced`). Com `tabId` diferente, só retomam se a original estiver desconectada; senão, a aba só assiste.
- **Queda silenciosa (etapa 2):** ping a cada 2,5 s; sem resposta até o ping seguinte, a conexão é encerrada.

Na etapa 1, conexão fechada vale como saída imediata.

## Interface do servidor para testes
`server/index.js` exporta `createServer({port, durations, seed})`, que devolve uma Promise de `{port, close()}`. `port: 0` escolhe uma porta livre. `durations`, em ms, aceita `prep`, `match`, `suspense`, `result`, `idle`, `grace` e `heartbeat`, com os valores acima como padrão. `seed` torna o sorteio repetível. Executado diretamente, o arquivo sobe na `PORT` ou 3000.

`server/arena.js` não usa rede nem relógio próprio: recebe a função de tempo e avança por `tick()`, para testes com tempo simulado.
