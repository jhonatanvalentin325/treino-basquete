index.html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SkyHoop - Login</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>SkyHoop</h1>
        <h2>Faça login para acessar os treinos</h2>
        <input type="text" id="username" placeholder="Usuário">
        <input type="password" id="password" placeholder="Senha">
        <button onclick="login()">Entrar</button>
        <p id="error"></p>
    </div>
    <script src="script.js"></script>
</body>
</html>

treino.html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SkyHoop - Treino</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Treinos de Impulsão</h1>

        <div class="exercise">
            <h2>Box Jump</h2>
            <video src="videos/boxjump.mp4" controls></video>
            <button onclick="markDone(this)">Concluído</button>
        </div>

        <div class="exercise">
            <h2>Jump Squat</h2>
            <video src="videos/jumpsquat.mp4" controls></video>
            <button onclick="markDone(this)">Concluído</button>
        </div>

        <div class="exercise">
            <h2>Lunge Jump</h2>
            <video src="videos/lungejump.mp4" controls></video>
            <button onclick="markDone(this)">Concluído</button>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>

style.css
body {
    font-family: Arial, sans-serif;
    background-color: #000;
    color: #fff;
    margin: 0;
    padding: 0;
}

.container {
    max-width: 600px;
    margin: 50px auto;
    text-align: center;
}

input {
    display: block;
    width: 80%;
    padding: 10px;
    margin: 10px auto;
    border: 2px solid #fff;
    border-radius: 5px;
    background-color: #111;
    color: #fff;
}

button {
    padding: 10px 20px;
    margin: 10px;
    border: none;
    background-color: #e50914;
    color: #fff;
    cursor: pointer;
    font-size: 16px;
    border-radius: 5px;
}

button:hover {
    background-color: #b0070f;
}

.exercise {
    margin: 20px 0;
}

video {
    width: 100%;
    border: 2px solid #fff;
    border-radius: 10px;
}

script.js
// Login simples
function login() {
    const user = document.getElementById('username').value;
    const pass = document.getElementById('password').value;
    const error = document.getElementById('error');

    // Usuário e senha padrão (você pode alterar)
    if(user === "aluno" && pass === "1234") {
        window.location.href = "treino.html";
    } else {
        error.textContent = "Usuário ou senha incorretos!";
    }
}

// Marcar exercício como concluído
function markDone(button) {
    button.textContent = "Concluído ✔";
    button.disabled = true;
}
