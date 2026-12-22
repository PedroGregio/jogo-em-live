# Arena 2048

Site de 2048 um contra um, em tempo real, com uma única arena global: 2 jogam por 60 s, os demais assistem ou esperam na fila. Foco no celular, na vertical.

## Leia antes de continuar
- `docs/progresso.md`: o que está pronto, em andamento e pendente
- `docs/protocolo.md`: mensagens, fases, regras e quem edita cada arquivo
- `docs/decisoes.md`: decisões e motivos

## Comandos
- `npm start`: servidor em http://localhost:3000 (`PORT` muda a porta)
- `npm test`: regras, fila, ciclo e servidor
- `npm run test:e2e`: navegador (Playwright)

## Convenções
- Node 24, JavaScript puro (ES modules), sem build nem framework. `ws` é a única dependência de produção.
- O servidor decide tudo; o cliente só envia ações e desenha o estado.
- Código e identificadores em inglês; textos da interface e documentos em português do Brasil.
- Texto de usuário entra na página só por `textContent`.

## Forma de trabalho
- O Claude principal planeja, delega, revisa e documenta; não escreve código de funcionalidade.
- Agentes em `.claude/agents/`: `backend`, `frontend`, `qa`. Cada um edita só os próprios arquivos.
- Uma etapa termina com o QA aprovando, `docs/progresso.md` atualizado e um commit local. Push e publicação só com autorização do usuário.
