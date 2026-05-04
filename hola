<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Carta para ti</title>

<style>
    body {
        margin: 0;
        height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);
        font-family: Arial, sans-serif;
    }

    .container {
        text-align: center;
    }

    button {
        padding: 15px 30px;
        font-size: 18px;
        border: none;
        border-radius: 10px;
        background-color: #ff4b5c;
        color: white;
        cursor: pointer;
        transition: 0.3s;
    }

    button:hover {
        background-color: #ff1e3c;
    }

    .carta {
        margin-top: 20px;
        width: 300px;
        padding: 20px;
        background: white;
        border-radius: 15px;
        box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        display: none;
        animation: abrir 1s ease forwards;
    }

    @keyframes abrir {
        from {
            transform: scale(0.5);
            opacity: 0;
        }
        to {
            transform: scale(1);
            opacity: 1;
        }
    }

    h2 {
        color: #ff4b5c;
    }

    p {
        color: #333;
    }
</style>
</head>

<body>

<div class="container">
    <button onclick="abrirCarta()">Abrir carta 💌</button>

    <div class="carta" id="carta">
        <h2>Para ti ❤️</h2>
        <p>
            No sé en qué momento te volviste tan importante para mí,
pero desde que llegaste, todo tiene un brillo diferente.

Hay algo en ti que me da calma y, al mismo tiempo,
hace que mi corazón se acelere sin razón.
Tu sonrisa, tu forma de ser… todo en ti tiene algo especial
que me atrapa más de lo que imaginas.

A veces no hacen falta muchas palabras para explicar lo que siento,
porque simplemente aparece cuando pienso en ti.
Y si hay algo que tengo claro, es que me encanta coincidir contigo en este mundo.

Gracias por existir, por ser tú…
y por convertir lo cotidiano en algo tan bonito.

Con cariño,
alguien que piensa mucho en ti ❤️
        
        </p>
        <p>
            Con cariño, <br> Juan(osito) 💕
        </p>
    </div>
</div>

<script>
    function abrirCarta() {
        document.getElementById("carta").style.display = "block";
    }
</script>

</body>
</html>
