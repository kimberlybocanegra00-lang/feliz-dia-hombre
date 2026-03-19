<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Feliz Día del Hombre</title>
<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: #0d2b52;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        flex-direction: column;
    }

    #boton {
        background: #e8e0c8;
        border: none;
        padding: 20px 40px;
        border-radius: 20px;
        font-size: 20px;
        color: #1b2a4a;
        cursor: pointer;
    }

    #mensaje {
        display: none;
        text-align: center;
        color: #f3c6ff;
        margin-top: 20px;
    }

    .flores {
        margin-top: 20px;
        font-size: 50px;
    }
</style>
</head>

<body>

<button id="boton" onclick="mostrar()">apreta aquí</button>

<div id="mensaje">
    <h1>Feliz 19 de marzo 💙</h1>
    <h2>Feliz Día del Hombre, mi amor</h2>
    <p>
        Gracias por ser tan especial, por cuidarme, hacerme reír  
        y estar siempre para mí.  
        Eres mi persona favorita 🫶
    </p>
    <div class="flores">🌹🚗💙</div>
</div>

<script>
function mostrar() {
    document.getElementById("boton").style.display = "none";
    document.getElementById("mensaje").style.display = "block";
}
</script>

</body>
</html>
