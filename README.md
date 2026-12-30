# SPACE JANITOR

Horror sci-fi em primeira pessoa no navegador, com **Three.js** e modelos do **Kenney Space Station Kit**.

Você é **Elias**, zelador da nave geracional **Argos-9**. Como os outros zeladores, você acorda, cumpre suas tarefas por um tempo e volta a dormir. A IA da nave, **ARGOS**, saúda você pelo nome e marca cada tarefa no mapa. O problema: nem toda tarefa faz sentido. Às vezes é só consertar a cápsula; às vezes você chega lá e a cápsula está destruída, sumiu, já foi consertada por você ontem, ou está respirando. Aí você **reporta** e a nave muda a ordem.

O turno começa calmo, com a nave aparentemente normal e a iluminação chapada de trabalho. Aos poucos, coisas acontecem: um surto degrada a luz, um barulho estranho, a ARGOS chamando você pelo nome errado, uma porta abrindo sozinha, um corpo no caminho — e, raramente, uma sombra. Dá para ver de relance, fugir, quebrar a linha de visão e, se ele agarrar você, **resistir**. Se você cair, acorda em outro canto para retomar o turno. Preste atenção nos corpos que encontrar pelo caminho — e no que a ARGOS deixa escapar. Os **surrogates** são os corpos robóticos prateados: há poucos restos de outros Elias pela nave no início, e outros podem aparecer pelo caminho, e quando você morre, o seu corpo fica exatamente onde caiu. Ao reviver, o caminho de volta costuma passar por ele.

## Loop do jogo

1. A nave dá uma tarefa de zeladoria e marca o local no mapa/minimapa.
2. Vá até lá seguindo o marcador.
3. Se der para executar: **segure E** (ou o botão) por 3 segundos.
4. Se for impossível: aperte **E** para reportar à nave.
5. Depois de 7 tarefas (executadas ou reportadas), a nave pede a tarefa final na ponte.
6. Se morrer, você acorda em outro canto e retoma o turno — muitas vezes perto de onde caiu. Passe pelo seu corpo, examine e lembre como foi.
7. Examine os restos de outros Elias com **E**: fragmentos de gravação, logs da ARGOS, marcas de garra indicando perigo, mãos apontando o caminho e, às vezes, uma ferramenta ou bateria ainda útil. O HUD conta quantos restos você encontrou.

## Controles

### Desktop
- **W/S:** andar para frente/trás · **A/D:** mover lateralmente (strafe)
- **Setas ←/→:** virar · **Mouse:** olhar (clique para capturar)
- **E:** segurar para executar tarefa; apertar para reportar; apertar num terminal para falar com a ARGOS; apertar perto de um corpo prateado para examinar os restos; apertar repetidamente para resistir quando agarrado
- **Shift:** correr (consome fôlego)
- **M:** som ligado/desligado · **ESC:** liberar o mouse

### Mobile e gamepad
- **Joystick virtual ou analógico:** ↑/↓ anda para frente/trás, **←/→ vira a câmera** (não move lateralmente)
- **Arrastar:** olhar
- **INTERAGIR / RESISTIR** (ou botão principal do gamepad): segurar para executar, tocar para reportar, tocar repetidamente para se soltar

## Sistemas

- Barra de **integridade** (vida) e de **fôlego**; vida baixa pulsa, avermelha a tela e acelera o coração. Longe do perigo, a integridade se recupera devagar até 60.
- **Trilha dinâmica sintetizada** em clima *Alien*: drones graves desafinados, cordas dissonantes, respiração e pulso subgrave que sobem com proximidade, perseguição, agarramento e vida baixa.
- **Presença visível**: aparece de relance, hesita sob olhar direto à distância, persegue pela última posição conhecida, abre caminho pelos corredores e agarra de perto.
- **Diretor de eventos**: a cada 15 segundos, um dado de 6% decide se algo acontece; a cada falha a chance sobe +5% (teto de 90%, nunca 100%) e reseta para 6% quando um evento ocorre — em média um evento por minuto, sem virar frenesi. Se nenhum evento tiver acontecido até a sexta tarefa, um é forçado antes da missão final. Eventos: surto de luz (degrada a iluminação de forma cada vez mais permanente), sombra de relance ou perseguição rara, encontrar um Elias morto, desmaiar e acordar em outro canto, barulhos estranhos, ARGOS errando nome/data, porta abrindo sozinha, flutuação de gravidade e troca silenciosa de tarefa. A suspeita escala com eventos e tarefas; no começo, a ARGOS é só uma chefe de turno normal e a primeira tarefa sempre é executável.
- Tarefas executáveis e impossíveis (mais prováveis no início), diálogos da nave que vão vazando pistas sobre a verdadeira natureza do turno.
- **Restos de surrogates**: 2 corpos de Elias anteriores pré-espalhados, e outros podem surgir como evento (danos variados: corpo inteiro, braço arrancado, só peças), examináveis com fragmentos de lore e loot único (integridade, fôlego, ferramenta ou bônus de resistência). Seu próprio corpo permanece onde você morreu, examinável com a memória da morte e da última tarefa; reaproximar-se dele pela primeira vez dispara glitch, surto e um deslize da ARGOS —  Restos aparecem no minimapa (prateados; o seu, vermelho).
- Nave com o dobro da área (grade 42×31): ponte, enfermaria, alojamentos, engenharia, laboratório, armazém, observação, comunicações e hidroponia, ligados por corredores. Portas com moldura `wall-door` + painel duplo cobrindo todo o vão, deslizando lateralmente ao abrir.

## Como rodar / publicar

Abra `index.html` em um navegador moderno (ele carrega `game.js`, que já traz Three.js e os modelos embutidos em base64 — nenhum arquivo binário solto, tudo texto). Para o itch.io, suba `space-janitor-itch.zip` como jogo HTML5.

## Créditos e licença dos assets

- Modelos 3D: **Space Station Kit**, de [Kenney](https://kenney.nl/assets/space-station-kit) (também em https://kenney-assets.itch.io/space-station-kit), licença **CC0 1.0 Universal** — uso pessoal, educacional e comercial permitido, sem atribuição obrigatória. Crédito dado com prazer.
- Engine: [Three.js](https://threejs.org) (MIT).
- Áudio: sintetizado em tempo real via WebAudio, nenhum arquivo externo.

## Geometria e colisão

As paredes são montadas por aresta entre piso e parede (sem vãos nos cantos), as portas ficam na linha da parede com batente, folha que preenche toda a abertura e encaixes curvos `wall-corner-round` do Kenney nos batentes e cantos das salas. Tubos e displays ficam encostados na parede. Móveis, contêineres, portas fechadas, paredes e restos de surrogates têm colisão — não dá mais para atravessar cadeiras, mesas, camas ou portas.

## Paleta de cores

Teoria das cores aplicada a uma nave misteriosa: base **análoga azul-cinza/ardósia** (paredes, piso, teto, névoa e HUD em cinzas azulados dessaturados, `#93a7bc` sobre `#0d1420`), porta em **gunmetal** (`#39434f`, sem o verde que destoava), acento **complementar âmbar** contido (`#e8b45a`/`#ffb36b` em luzes quentes, molduras e marcador), **ciano** só como emissivo pequeno (terminais, janelinhas da porta, nome da ARGOS) e **vermelho reservado ao perigo** (integridade, olhos da Presença, núcleos dos surrogates). O começo é calmo e legível; cada surto degrada a luz para o escuro azulado.

## Terminais

Cada sala tem um terminal interativo (**E**): status da nave, registros de turno, pistas de lore e distância da tarefa atual. Depois de encontrar pelo menos um corpo de Elias, o terminal ganha a opção **perguntar à ARGOS sobre os corpos** — ela nega, e a pergunta provoca um pico/surto de luz ou o aparecimento da criatura (cooldown de 2 minutos para não farmar).
