# Pixel · Chat de personagens

App de chat com personagens fictícios: explore, converse e crie os seus (nome, foto, personalidade e aparência). Interface escura, feita para celular. É um site estático (HTML, CSS e JS puros), sem build.

## Arquivos

- `index.html`: o app inteiro.
- `config.js`: onde você coloca a URL do backend.
- `backend/worker.js`: exemplo de backend (Cloudflare Workers) que chama a API do Claude.

## Publicar no GitHub Pages

1. Crie um repositório e envie estes arquivos.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. O app abre em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

Sem o passo seguinte, tudo funciona (explorar, criar, abrir conversas), mas os personagens não respondem.

## Ativar as respostas da IA

O GitHub Pages só hospeda arquivos estáticos, e uma chave de API colocada no `index.html` ficaria visível para qualquer pessoa. Por isso as chamadas passam por um backend seu:

1. Crie uma conta na Cloudflare e um Worker novo com o conteúdo de `backend/worker.js`.
2. Em **Settings → Variables**, adicione `ANTHROPIC_API_KEY` (como segredo) e `ALLOWED_ORIGIN` com `https://SEU-USUARIO.github.io`.
3. Copie a URL do Worker e coloque em `config.js`:

   ```js
   window.CHAT_API_URL = 'https://seu-worker.seu-usuario.workers.dev';
   ```
4. Envie o `config.js` atualizado para o GitHub.

O backend recebe `{ "prompt": "..." }` e devolve `{ "text": "..." }`, então você pode trocar o Worker por qualquer outro serviço (Vercel, Netlify, servidor próprio) que siga o mesmo formato. Considere adicionar limite de uso por IP, já que cada mensagem consome créditos da sua conta.

## Dados

Personagens e conversas ficam no `localStorage` do navegador de cada pessoa. Não há contas nem sincronização entre aparelhos.

## Segurança

O prompt enviado à IA inclui regras para bloquear conteúdo sexual com menores, incentivo a autolesão e instruções de violência real. Se for abrir o app ao público, vale revisar essas regras e adicionar moderação no backend.
