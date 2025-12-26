<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Horror Mobile - Escuridão</title>
    <script src="https://cdn.jsdelivr.net/npm/phaser@3.55.2/dist/phaser.min.js"></script>
    <style>
        body { margin: 0; background: #000; overflow: hidden; }
        canvas { display: block; margin: 0 auto; }
    </style>
</head>
<body>

<script>
const config = {
    type: Phaser.AUTO,
    width: 800,
    height: 450,
    physics: {
        default: 'arcade',
        arcade: { gravity: { y: 0 } }
    },
    scene: {
        preload: preload,
        create: create,
        update: update
    }
};

const game = new Phaser.Game(config);
let player;
let monster;
let light;
let mask;

function preload() {
    // Substitua as URLs por assets reais para um visual melhor
    this.load.image('floor', 'https://labs.phaser.io/assets/skies/space3.png'); // Fundo escuro
    this.load.image('ghost', 'https://labs.phaser.io/assets/sprites/ghost.png');
}

function create() {
    // 1. Cenário
    let bg = this.add.tileSprite(400, 225, 800, 450, 'floor').setAlpha(0.2);

    // 2. Jogador (Invisível, ele é a lanterna)
    player = this.physics.add.sprite(100, 225, 'ghost').setScale(0.5).setAlpha(0);
    
    // 3. Monstro (Aparece raramente)
    monster = this.physics.add.sprite(700, 225, 'ghost').setTint(0xff0000).setAlpha(0);

    // 4. Efeito de Lanterna (Máscara de Luz)
    const spotlight = this.make.graphics();
    spotlight.fillStyle(0xffffff);
    spotlight.fillCircle(0, 0, 120); // Tamanho do foco da lanterna
    
    mask = spotlight.createGeometryMask();
    bg.setMask(mask);
    monster.setMask(mask);

    // 5. Controles de Toque para Celular
    this.input.on('pointermove', function (pointer) {
        player.x = pointer.x;
        player.y = pointer.y;
        spotlight.x = pointer.x;
        spotlight.y = pointer.y;
    });

    // Loop de susto (Jump scare aleatório)
    this.time.addEvent({
        delay: 5000,
        callback: () => {
            if (Math.random() > 0.7) {
                monster.x = player.x + Phaser.Math.Between(-100, 100);
                monster.y = player.y + Phaser.Math.Between(-100, 100);
                monster.setAlpha(1);
                this.cameras.main.shake(200, 0.05);
                
                // Esconde o monstro depois de 0.5 segundos
                this.time.delayedCall(500, () => monster.setAlpha(0));
            }
        },
        loop: true
    });
}

function update() {
    // O monstro persegue lentamente o brilho da lanterna
    this.physics.moveToObject(monster, player, 40);
}
</script>

</body>
</html>
