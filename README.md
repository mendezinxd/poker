# Texas Hold'em Online

Jogo de poker Texas Hold'em (torneio Sit & Go) para jogar com amigos pelo navegador, sem instalar nada e sem criar contas. Roda em hospedagem gratuita (GitHub Pages).

## Como funciona

- Quem cria a sala é o **anfitrião**. O navegador dele embaralha, distribui e coordena a mesa.
- Os amigos entram pelo link da sala (ou digitando o código de 6 letras).
- A conexão entre os navegadores é direta (WebRTC), com a biblioteca PeerJS. O servidor gratuito do PeerJS só apresenta os navegadores uns aos outros.
- Lugares vazios são ocupados por bots.
- Também dá para jogar sozinho contra os bots, sem internet de outros jogadores.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O jogo completo |
| `peerjs.min.js` | Biblioteca de conexão PeerJS 1.5.5 (licença MIT) |
| `PEERJS-LICENSE.txt` | Licença da PeerJS |
| `README.md` | Este arquivo |

## Publicar no GitHub Pages (cerca de 10 minutos)

1. Crie uma conta gratuita em https://github.com (se ainda não tiver).
2. Clique em **New repository** (botão verde ou no "+" do canto superior direito).
   - Nome sugerido: `poker`
   - Marque **Public**
   - Clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file** (ou **Add file → Upload files**).
4. Arraste os 4 arquivos desta pasta (`index.html`, `peerjs.min.js`, `PEERJS-LICENSE.txt`, `README.md`) e clique em **Commit changes**.
5. Vá em **Settings → Pages** (menu lateral).
   - Em **Source**, escolha **Deploy from a branch**.
   - Em **Branch**, escolha **main** e a pasta **/ (root)**. Clique em **Save**.
6. Aguarde 1 a 2 minutos e recarregue a página de Settings → Pages. Vai aparecer o endereço do jogo, no formato:
   `https://SEU-USUARIO.github.io/poker/`

## Jogar com os amigos

1. Abra o endereço do jogo e clique em **JOGAR COM AMIGOS**.
2. Digite seu nome e clique em **CRIAR SALA**.
3. Clique em **Copiar** e mande o link para os amigos (WhatsApp, por exemplo).
4. Cada amigo abre o link, digita o nome e clica em **ENTRAR**.
5. Quando todos aparecerem na lista, escolha os lugares na mesa, as fichas e a velocidade dos blinds, e clique em **COMEÇAR PARTIDA**.

## Bom saber

- **O anfitrião precisa ficar com o jogo aberto.** Se ele fechar a aba ou perder a internet, a partida termina para todos.
- **Se um convidado sair ou cair,** os outros continuam: as jogadas dele passam a ser automáticas (passa quando pode, senão desiste).
- **Cada jogador tem 20 segundos por jogada.** Quem não jogar a tempo passa ou desiste automaticamente.
- **Até 9 lugares na mesa.** Como o anfitrião se conecta com cada convidado, mesas de até 6 pessoas reais são as mais estáveis.
- **Redes corporativas ou muito restritas** podem bloquear a conexão direta. Em casa ou no celular costuma funcionar normalmente.
- **Cartas escondidas:** todos os navegadores calculam a mesa juntos, então alguém com conhecimento técnico conseguiria espiar as cartas pelas ferramentas de desenvolvedor. É um jogo para amigos de confiança.
- **Atualizar o jogo:** substitua o `index.html` no repositório (Add file → Upload files) e o site atualiza em 1 a 2 minutos.

## Teste local (para quem desenvolve)

Abrir `index.html?net=local` em várias abas do mesmo navegador (servido por um servidor local, por exemplo `python3 -m http.server`) simula a sala sem internet, usando BroadcastChannel no lugar do PeerJS.
