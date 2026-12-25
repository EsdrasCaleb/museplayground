# SINAL MORTO

Protótipo jogável de horror sci-fi em primeira pessoa, procedural e em arquivo único.

Você acorda a bordo da nave de pesquisa **Argos-9**. Explore ponte, enfermaria, alojamentos, engenharia, laboratório, armazém e corredores gerados proceduralmente; recupere registros; fuja da Presença — ou resista quando ela agarrar você — e purgue o núcleo na ponte.

Se morrer, você acorda como outro tripulante em outro local. A nave permanece a mesma: registros encontrados continuam encontrados e corpos — inclusive o seu — permanecem onde caíram.

## Como jogar

Abra `index.html` em um navegador moderno. Não há build nem dependências externas.

### Desktop
- **WASD / setas:** mover e virar
- **Mouse:** olhar (clique para capturar o mouse)
- **E:** interagir com portas, notas, computadores, áudios e console; aperte repetidamente para resistir quando agarrado
- **Shift:** correr (consome fôlego)
- **M:** ligar/desligar som
- **ESC:** liberar o mouse / pausar

### Mobile
- **Joystick virtual:** mover
- **Arrastar na tela:** olhar
- **INTERAGIR / RESISTIR:** usar porta/objeto próximo; toque repetidamente para se soltar da Presença

## Presença, vida e resistência

- A barra de **integridade** mostra sua vida; abaixo de 38 ela pulsa e a tela ganha vinheta vermelha e batimento mais rápido.
- A barra de **fôlego** limita corrida e resistência. Sem fôlego, você ainda pode lutar, mas com menos força.
- A Presença aparece de relance como uma silhueta alta, hesita sob olhar direto à distância, persegue quando chega perto e tenta agarrar você.
- Agarrado, sua integridade cai rapidamente. Aperte **E** repetidamente no desktop ou **RESISTIR** no mobile para encher a barra de resistência e se soltar.
- Depois de escapar, corra e quebre a linha de visão: distância e perda de contato fazem a Presença desistir por um tempo.
- A trilha ambiente é dinâmica e sintetizada: drones graves desafinados, cordas dissonantes, respiração/ruído e pulso subgrave aumentam com proximidade, perseguição, agarramento e vida baixa.

## Objetivo

1. Recupere pelo menos **6 dos 8 registros**.
2. Volte à **ponte de comando**.
3. Use o **console de purga**.
4. Recuperar os 8 registros muda o texto final.

## Tecnologia

- HTML/CSS/JavaScript vanilla, sem framework e sem assets externos.
- Raycasting em Canvas 2D com texturas e sprites gerados proceduralmente no código.
- Layout procedural com salas conectadas, corredores em L, portas duplas deslizantes e scanner de áreas descobertas.
- Áudio 100% sintetizado com WebAudio: trilha dinâmica de drones/cordas dissonantes que escala com perigo e vida baixa, além de zumbido da nave, passos, portas, rádio, sussurros, impactos, faíscas e batimento.
- Funciona offline depois de baixar o arquivo e é adequado para upload HTML5 no itch.io.

## Publicação no itch.io

Envie `sinal-morto-itch.zip`, que contém `index.html` na raiz. No itch.io, marque o projeto como **HTML** e habilite a opção de reproduzir no navegador.

## Limitações do protótipo

- Sprites são billboards geométricos, não modelos 3D.
- A Presença usa comportamento simples de espreita/perseguição/agarramento, não uma IA inimiga complexa.
- O scanner mostra apenas áreas já descobertas.
- Não há salvamento entre sessões; cada nova nave gera outro layout.
