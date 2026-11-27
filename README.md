# Voxelia

Sandbox voxel em primeira pessoa que roda inteiro no navegador, num único arquivo HTML (Three.js), no computador e no celular.

**Jogar:** https://fabiomarcos2058-ship-it.github.io/voxelia/

- Mundos infinitos com biomas, cavernas, rios, vilas, templos e minas
- Sobrevivência, Criativo e Aventura; mais de 260 itens com receitas
- Clima, agricultura, criação de animais, aldeões com trocas, mapa do mundo
- **Multijogador online** com até 8 pessoas (v3.1)
- Os mundos ficam salvos no próprio navegador (e podem ser exportados em arquivo)

## Jogar com amigos

1. Quem tem o mundo entra nele, pausa e toca em **👥 Abrir para amigos**.
2. Aparece um código de 6 letras. Mande o código ou o link do botão **Copiar convite**
   (ele abre o jogo já entrando na sala: `.../voxelia/?sala=CÓDIGO`).
3. Os amigos abrem o site, vão em **Multijogador**, escolhem nome e cor e digitam o código.

O aparelho de quem abriu a sala é o anfitrião: o mundo fica salvo só nele, e ele guarda o
inventário e a posição de cada amigo para quando voltarem. A sala fica aberta enquanto o
anfitrião estiver no mundo (mesmo com o jogo pausado). No painel da pausa ele vê o ping,
expulsa jogadores, liga ou desliga o combate entre jogadores e fecha a sala.

Na partida: **T** ou **Enter** abre a conversa (no celular, o botão 💬).

O que é compartilhado: blocos, itens no chão, criaturas (bater, alimentar, tosquiar, negociar),
flechas e ovos, baús e fornalhas (uma pessoa por vez), hora, clima, dormir (a noite passa quando
todos estão na cama) e mortes.

### Como funciona a conexão

Não há servidor do jogo: os aparelhos se ligam direto (WebRTC, pela biblioteca PeerJS). O
servidor público do PeerJS só apresenta os aparelhos um ao outro. Algumas redes (de celular,
escolas, empresas) bloqueiam a conexão direta; nesse caso dá para colar um servidor TURN em
**Multijogador → Rede avançada** no formato `turn:endereço:porta|usuário|senha`.

### Limites

- Criaturas, plantações e fornalhas só andam na área que o anfitrião tem carregada (perto dele).
  Um amigo que vai para longe constrói e quebra normalmente, mas lá não aparecem criaturas.
- O mundo não fica salvo no aparelho do amigo; para levar uma cópia, use Exportar/Importar.
- Se duas pessoas mexerem no mesmo pedaço muito longe do anfitrião ao mesmo tempo, vale a última mudança.

O jogo todo está em `index.html`. O endereço antigo (`voxeliacomInventario.html`) redireciona para ele.
