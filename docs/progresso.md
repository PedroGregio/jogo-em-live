# Progresso

| Etapa | Situação |
|---|---|
| 0. Base: documentos, protocolo e agentes | Pronta |
| 1. Fila + ciclo, visual simples | Em andamento |
| 2. Conexão: tolerância, recarga, segunda aba | Pendente |
| 3. Primeira publicação (precisa do usuário: conta, cartão e login no Fly.io) | Pendente |
| 4. Visual e animações | Pendente |
| 5. Sons, confete, mudo e tela acesa | Pendente |
| 6. Validação final e nova publicação | Pendente |

## Pendências e observações
- Confirmar o preço da região de São Paulo antes de publicar.

## Próximo passo: etapa 1
Disparar `backend` e `frontend` em paralelo e depois `qa`. Nada de `server/`, `public/` ou `test/` existe ainda.

**backend:** `package.json` (scripts `start`, `test`, `test:e2e` = `playwright test -c test/playwright.config.js`), `server/game.js`, `server/arena.js`, `server/index.js`. Conexão fechada vale como saída imediata; tolerância, segunda aba e ping são da etapa 2.
Pronto quando, com durações curtas: ciclo completo repetido, vitória por pontos, saída em cada fase, inatividade de um e dos dois, dois travados, "again", mensagens inválidas sem efeito e o rival nunca enviado ao jogador em `match` e `suspense`.

**frontend:** `public/index.html`, `style.css`, `main.js`, com visual simples; sem tema, animações ou sons. Todas as telas da seção 3 e 4 do pedido: menu, fila ("Você é o 5º da fila", nome destacado, alternar fila e partida), aguardando, preparação, partida de jogador e de espectador, suspense, resultado com motivo e avisos. Setas, WASD e swipe. Peças como elementos por `tileId`. Timer vermelho nos últimos 15 s. `crypto.randomUUID` não existe em http fora de localhost: usar `crypto.getRandomValues`.
Pronto quando: todos os fluxos funcionam, sem rolagem na partida em 360×640, e nickname com HTML ou 25 emojis aparece como texto sem quebrar o layout.
