# Voxelia

Sandbox voxel em primeira pessoa que roda inteiro no navegador, num único arquivo HTML (Three.js), no computador e no celular.

**Jogar:** https://fabiomarcos2058-ship-it.github.io/voxelia/

- Mundos infinitos com biomas, cavernas, rios, vilas, templos e minas
- Sobrevivência, Criativo e Aventura; mais de 260 itens com receitas
- Clima, agricultura, criação de animais, aldeões com trocas, mapa do mundo
- **Multijogador online** com até 8 pessoas, pelo Firebase
- **Skins do Minecraft** (PNG 64×64 ou 64×32) e **conta com Google** (nome único, skin na conta) — v3.3
- **Comandos** no chat: `/gamemode c`, `/give @s diamond 64`, `/tp`, `/time set night`, `/weather`, `/summon`, `/fill`… (`/help`)
- Os mundos ficam salvos no próprio navegador (e podem ser exportados em arquivo)

## Comandos

Abra o chat com **T**, **Enter** ou **/** (no celular, 💬) e digite. Sugestões aparecem enquanto digita
(**Tab** completa, **↑/↓** repete comandos anteriores). Itens aceitam o id do Minecraft (`diamond`,
`minecraft:oak_planks`) ou o nome em português sem acento (`picareta_de_ferro`). Na sala, só o anfitrião
usa os comandos que mudam o jogo, e pode mirar nos amigos (`/give Beto emerald 5`, `@a`, `@s`, `@r`).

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

As salas passam pelo Firebase (Realtime Database + login anônimo, projeto `voxelia-502e2`): o
banco funciona como um correio entre o anfitrião e os amigos, então funciona em qualquer rede.
Se o Firebase não estiver disponível, o jogo tenta a conexão direta entre os aparelhos (WebRTC,
pela biblioteca PeerJS); para redes que bloqueiam essa conexão dá para colar um servidor TURN em
**Multijogador → Rede avançada** no formato `turn:endereço:porta|usuário|senha`.

As regras de segurança do banco estão no tutorial de configuração do Firebase.

### Limites

- Criaturas, plantações e fornalhas só andam na área que o anfitrião tem carregada (perto dele).
  Um amigo que vai para longe constrói e quebra normalmente, mas lá não aparecem criaturas.
- O mundo não fica salvo no aparelho do amigo; para levar uma cópia, use Exportar/Importar.
- Se duas pessoas mexerem no mesmo pedaço muito longe do anfitrião ao mesmo tempo, vale a última mudança.

O jogo todo está em `index.html`. O endereço antigo (`voxeliacomInventario.html`) redireciona para ele.

## Conquistas e mods (v3.4)

- **Conquistas:** 32 conquistas (madeira, ferro, diamante, combate, criação de animais, trocas, viagens, multijogador e mais). Um aviso aparece na tela ao ganhar. Ficam guardadas no aparelho e abrem pelo menu inicial ou pela pausa. No modo Criativo quase nada conta.
- **Mods:** aba pronta e ainda vazia. Um mod se registra com `Voxelia.registerMod({ id, name, version, author, description, enable(api), disable() })` e pode ser ativado ou desativado na aba.

## Lista de servidores (v3.4)

Quem abre a sala (via Firebase) aparece sozinho na lista **Servidores abertos** da tela Multijogador, com nome do mundo, anfitrião, jogadores e modo. Os outros tocam em **Entrar**, sem digitar código. A entrada some quando a sala fecha ou o anfitrião cai, e é renovada a cada 30 s. No menu de pausa, o botão **Na lista de servidores** liga e desliga isso (a sala continua com o código). Exige a regra `lista` nas regras do Realtime Database (veja o tutorial).

## Shader bonito e blocos distantes (v3.5)
- **Shader bonito** (Opções): sombras com o tom do céu, sombras de nuvens passando (só no PC), névoa atmosférica que esquenta perto do sol, brilho do sol e ondas na água, cores mais vivas e vinheta suave.
- **Blocos distantes suaves** (Opções): mipmaps + anisotropia, então os blocos de longe deixam de cintilar; as folhas não somem à distância.
- Os dois podem ser desligados nas Opções se pesarem no aparelho.
