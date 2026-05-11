<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Juego de Carreras</title>
<style>
body{
    margin:0;
    overflow:hidden;
    background:#222;
}
#game{
    width:400px;
    height:600px;
    background:#555;
    margin:auto;
    position:relative;
    overflow:hidden;
    border:5px solid white;
}
.line{
    width:10px;
    height:100px;
    background:white;
    position:absolute;
    left:195px;
}
.car{
    width:50px;
    height:100px;
    background:red;
    position:absolute;
    bottom:20px;
    left:175px;
    border-radius:10px;
}
.enemy{
    width:50px;
    height:100px;
    background:yellow;
    position:absolute;
    top:-120px;
    left:175px;
    border-radius:10px;
}
h1{
    color:white;
    text-align:center;
}
</style>
</head>
<body>

<h1>🏎️ Juego de Carreras</h1>

<div id="game">
    <div class="car" id="player"></div>
    <div class="enemy" id="enemy"></div>
</div>

<script>
const player = document.getElementById("player");
const enemy = document.getElementById("enemy");

let playerX = 175;
let enemyY = -120;
let enemyX = Math.floor(Math.random()*350);

document.addEventListener("keydown",(e)=>{
    if(e.key==="ArrowLeft" && playerX > 0){
        playerX -= 25;
    }
    if(e.key==="ArrowRight" && playerX < 350){
        playerX += 25;
    }
    player.style.left = playerX + "px";
});

function gameLoop(){
    enemyY += 5;

    if(enemyY > 600){
        enemyY = -120;
        enemyX = Math.floor(Math.random()*350);
        enemy.style.left = enemyX + "px";
    }

    enemy.style.top = enemyY + "px";

    // Colisión
    if(
        enemyY > 480 &&
        enemyX < playerX + 50 &&
        enemyX + 50 > playerX
    ){
        alert("💥 GAME OVER");
        location.reload();
    }

    requestAnimationFrame(gameLoop);
}

gameLoop();
</script>

</body>
</html>
