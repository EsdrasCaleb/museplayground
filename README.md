# SINAL MORTO

Protótipo jogável de horror sci-fi em primeira pessoa, procedural e em arquivo único.

Você acorda a bordo da nave de pesquisa **Argos-9**. Explore ponte, enfermaria, alojamentos, engenharia, laboratório, armazém e corredores gerados proceduralmente; recupere registros; evite olhar para a Presença; e purgue o núcleo na ponte.

Se morrer, você acorda como outro tripulante em outro local. A nave permanece a mesma: registros encontrados continuam encontrados e corpos — inclusive o seu — permanecem onde caíram.

## Como jogar

Abra `index.html` em um navegador moderno. Não há build nem dependências externas.

### Desktop
- **WASD / setas:** mover e virar
- **Mouse:** olhar (clique para capturar o mouse)
- **E:** interagir com portas, notas, computadores, áudios e console
- **Shift:** correr
- **M:** ligar/desligar som
- **ESC:** liberar o mouse / pausar

### Mobile
- **Joystick virtual:** mover
- **Arrastar na tela:** olhar
- **INTERAGIR:** usar porta/objeto próximo

## Objetivo

1. Recupere pelo menos **6 dos 8 registros**.
2. Volte à **ponte de comando**.
3. Use o **console de purga**.
4. Recuperar os 8 registros muda o texto final.

## Tecnologia

- HTML/CSS/JavaScript vanilla, sem framework e sem assets externos.
- Raycasting em Canvas 2D com texturas e sprites gerados proceduralmente no código.
- Layout procedural com salas conectadas, corredores em L, portas duplas deslizantes e scanner de áreas descobertas.
- Áudio 100% sintetizado com WebAudio: zumbido da nave, passos, portas, rádio, sussurros, impactos metálicos, faíscas e batimento cardíaco.
- Funciona offline depois de baixar o arquivo e é adequado para upload HTML5 no itch.io.

## Publicação no itch.io

Envie `sinal-morto-itch.zip`, que contém `index.html` na raiz. No itch.io, marque o projeto como **HTML** e habilite a opção de reproduzir no navegador.

## Limitações do protótipo

- Sprites são billboards geométricos, não modelos 3D.
- A Presença é um evento de horror por proximidade/olhar, não uma IA inimiga complexa.
- O scanner mostra apenas áreas já descobertas.
- Não há salvamento entre sessões; cada nova nave gera outro layout.
