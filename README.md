# senhass
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerador de Senhas</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h1>🔐 Gerador de Senhas</h1>

    <input type="text" id="senha" readonly>

    <div class="opcoes">
        <label>Tamanho:
            <input type="number" id="tamanho" min="4" max="50" value="12">
        </label>

        <label><input type="checkbox" id="maiusculas" checked> Letras maiúsculas</label>
        <label><input type="checkbox" id="minusculas" checked> Letras minúsculas</label>
        <label><input type="checkbox" id="numeros" checked> Números</label>
        <label><input type="checkbox" id="simbolos" checked> Símbolos</label>
    </div>

    <button onclick="gerarSenha()">Gerar Senha</button>
    <button onclick="copiarSenha()">Copiar</button>
</div>

<script src="script.js"></script>

</body>
</html>
body{
    margin:0;
    font-family:Arial, Helvetica, sans-serif;
    background:#1f2937;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.container{
    background:#fff;
    padding:30px;
    border-radius:12px;
    width:350px;
    box-shadow:0 10px 20px rgba(0,0,0,.3);
}

h1{
    text-align:center;
}

input[type=text]{
    width:100%;
    padding:10px;
    font-size:18px;
    margin-bottom:20px;
    box-sizing:border-box;
}

.opcoes{
    display:flex;
    flex-direction:column;
    gap:10px;
    margin-bottom:20px;
}

button{
    width:100%;
    padding:12px;
    margin-top:10px;
    border:none;
    background:#2563eb;
    color:white;
    font-size:16px;
    border-radius:8px;
    cursor:pointer;
}

button:hover{
    background:#1d4ed8;
}
function gerarSenha(){

    const tamanho = document.getElementById("tamanho").value;

    let caracteres = "";

    if(document.getElementById("maiusculas").checked){
        caracteres += "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    }

    if(document.getElementById("minusculas").checked){
        caracteres += "abcdefghijklmnopqrstuvwxyz";
    }

    if(document.getElementById("numeros").checked){
        caracteres += "0123456789";
    }

    if(document.getElementById("simbolos").checked){
        caracteres += "!@#$%&*()-_=+?";
    }

    if(caracteres.length === 0){
        alert("Selecione pelo menos uma opção.");
        return;
    }

    let senha = "";

    for(let i=0;i<tamanho;i++){
        const indice = Math.floor(Math.random() * caracteres.length);
        senha += caracteres[indice];
    }

    document.getElementById("senha").value = senha;
}

function copiarSenha(){

    const campo = document.getElementById("senha");

    if(campo.value === ""){
        return;
    }

    navigator.clipboard.writeText(campo.value);

    alert("Senha copiada!");
}
