
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>¿Me perdonas?</title>

<style>
body {
    background: #ffe6eb;
    font-family: Arial, sans-serif;
    text-align: center;
    padding-top: 80px;
    overflow: hidden;
}

h1 {
    color: #d6336c;
    font-size: 30px;
}

button {
    padding: 14px 25px;
    border: none;
    border-radius: 12px;
    font-size: 18px;
    cursor: pointer;
    margin: 10px;
}

#siButton {
    background: #ff4d88;
    color: white;
}

#noButton {
    background: #777;
    color: white;
    position: absolute;
}

#messages {
    display: none;
    margin-top: 30px;
    color: #d6336c;
    font-size: 23px;
    font-weight: bold;
}

.message {
    margin: 18px;
}
</style>
</head>

<body>

<h1 id="title">¿Me perdonas o en la vida?</h1>

<div id="buttons">
    <button id="siButton" onclick="showMessages()">Sí ❤️</button>
    <button id="noButton" onmouseover="moveNoButton()"
    onclick="moveNoButton()">Nunca en la vida</button>
</div>

<div id="messages">
    <p class="message">Por eso te amo ❤️</p>
    <p class="message">En la vida lo vuelvo a hacer 🥺</p>
    <p class="message">¿Llamada? 📞</p>
</div>

<script>
function moveNoButton() {
    const button = document.getElementById("noButton");

    const maxX = window.innerWidth - button.offsetWidth;
    const maxY = window.innerHeight - button.offsetHeight;

    const x = Math.random() * maxX;
    const y = Math.random() * maxY;

    button.style.left = x + "px";
    button.style.top = y + "px";
}

function showMessages() {
    document.getElementById("title").style.display = "none";
    document.getElementById("buttons").style.display = "none";
    document.getElementById("messages").style.display = "block";
}
</script>

</body>
</html>
