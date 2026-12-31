# Futebol Arena Pro 5v5

Jogo de futebol 5 contra 5 que roda direto no navegador, no computador ou no celular. Não precisa instalar nada.

**Jogar:** https://rafaelwaynne.github.io/futebol-arena-pro/

Também dá para baixar o `index.html` e abrir com dois cliques.

## O que tem

- 1 jogador contra a IA (fácil, médio ou difícil) ou 2 jogadores no mesmo teclado
- Campeonato mata-mata com 8 times, pênaltis no empate e taça
- Online com um amigo, cada um no seu aparelho, por código de sala
- 8 times para escolher, mais um time criado por você
- Chute com força e mira, passe na direção que você aponta
- Narração de gol, com a voz em português do aparelho
- Perfil com foto e apelido, guardados só no aparelho
- Botões da tela que você arrasta e redimensiona (menu, Ajustar botões da tela)
- Mensagens prontas e emojis entre os jogadores no online, com opção de silenciar
- Gol de ouro, replay dos gols e estatísticas da partida

## Controles

| Ação | Jogador 1 | Jogador 2 |
| --- | --- | --- |
| Mover | W A S D | Setas |
| Passar | Z ou J | K |
| Chutar | X ou Espaço | L |
| Correr | Shift esquerdo | ; ou Shift direito |
| Trocar jogador | Q ou Tab | . |
| Roubar a bola | E ou C | M |

Para chutar, segure o botão: quanto mais tempo, mais forte. O direcional escolhe o canto. Com a barra no vermelho, a bola pode ir por cima do gol.

Esc abre o menu e pausa (no online a partida continua). No celular, use os botões da tela, de preferência com o aparelho deitado.

## Como funciona o online

Toque em **Convidar amigo pelo WhatsApp**: o jogo cria a sala e abre o WhatsApp com o convite pronto. Depois volte para o jogo.

Quem cria a sala roda a partida, e os dois aparelhos se conectam direto um ao outro (WebRTC). O encontro pelo código usa o serviço público gratuito do [PeerJS](https://peerjs.com) (licença MIT), incluído em `peerjs.min.js`. Não há conta nem conversa digitada: as mensagens são frases prontas. Como a conexão é direta, os aparelhos trocam o endereço de rede entre si, então jogue só com quem você conhece.

Projeto de fã, sem vínculo com os clubes e seleções citados.
