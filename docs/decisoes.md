# Decisões

## Do usuário
| Decisão | Motivo ou detalhe |
|---|---|
| Expulso por inatividade vai direto ao menu, com aviso | Só o vencedor vê os botões do resultado |
| Queda de conexão tem 5 s de tolerância, com o relógio correndo | Oscilações são comuns no celular. Clicar em "Sair" é derrota imediata |
| Dois tabuleiros travados encerram a partida na hora | Os pontos não podem mais mudar |
| Mesmo tabuleiro inicial e mesma sequência de sorteio | Reduz a influência da sorte |
| Suspense de 3 s e resultado de 7 s sempre | Inclusive em saída, inatividade e partida sem vencedor |
| Nicknames repetidos e de qualquer conteúdo | Cada um vê o próprio nome destacado |
| Um jogador por navegador; a segunda aba só assiste | Aba anônima ou outro aparelho contornam, e isso é aceito |
| No celular, botão alterna fila e partida; no computador, lado a lado | Pouco espaço na tela |
| Visual de programa de auditório | Combina com plateia, suspense e confete |
| Até 200 pessoas, hospedagem paga barata | |

## Do plano aprovado
| Decisão | Motivo |
|---|---|
| Node + `ws`, sem framework, build ou banco | Solução mais simples que atende aos requisitos. Reiniciar o servidor perde a fila e a partida |
| Fly.io em São Paulo, exatamente uma máquina sempre ligada | Resposta rápida no Brasil. Duas máquinas criariam duas arenas |
| Sons por Web Audio, confete em canvas | Sem arquivos nem licenças |
| Rival não aparece para o jogador durante a partida | O servidor nem envia o placar ou tabuleiro dele |
| Ao vencer a tolerância de um, se o outro também está desconectado, não há vencedor | Caso "ambos saem" |
| Fim do tempo com alguém ainda na tolerância: valem os pontos | A pessoa ainda não saiu |
| Preparação cancelada: quem ficou volta ao 1º lugar e nova rodada começa se houver 2 | |
| "Jogar novamente" entra na fila na hora; a próxima rodada espera o fim dos 7 s | |
| Manter a tela acesa na fila e no jogo | Tela bloqueada derruba a conexão e tira da fila |
| O jogo continua após a peça 2048 | |
