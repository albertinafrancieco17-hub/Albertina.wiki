Welcome to the Albertina wiki!

HTML

<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Escola Nossa Esperança</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #f0f4f8;
            color: #222;
        }

        header {
            background: #075985;
            color: white;
            text-align: center;
            padding: 25px;
        }

        nav {
            background: #0369a1;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 10px;
            font-weight: bold;
        }

        section {
            background: white;
            margin: 20px;
            padding: 20px;
            border-radius: 10px;
        }

        h2 {
            color: #075985;
        }

        input, select, button {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
            box-sizing: border-box;
        }

        button {
            background: #075985;
            color: white;
            border: none;
            cursor: pointer;
        }

        footer {
            background: #075985;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

    <header>
        <h1>Escola Nossa Esperança</h1>
        <p>Educação para um futuro melhor!</p>
    </header>

    <nav>
        <a href="#inicio">Início</a>
        <a href="#inscricao">Inscrição</a>
        <a href="#presenca">Presença Online</a>
        <a href="#contacto">Contacto</a>
    </nav>

    <section id="inicio">
        <h2>Bem-vindo à nossa escola</h2>
        <p>
        </p>
        <p>
        </p>
    </section>

    <section id="inscricao">
        <h2>Inscrição do Ano Lectivo</h2>
        <p>Preencha os campos abaixo para iniciar a inscrição.</p>

        <form id="formulario">
            <label>Nome completo do aluno:</label>
            <input type="text" id="nome" required>

            <label>Data de nascimento:</label>
            <input type="date" id="data" required>

            <label>Classe pretendida:</label>
            <select id="classe" required>
                <option value="">Escolha a classe</option>
                <option>Iniciação</option>
                <option>1.ª Classe</option>
                <option>2.ª Classe</option>
                <option>3.ª Classe</option>
                <option>4.ª Classe</option>
                <option>5.ª Classe</option>
                <option>6.ª Classe</option>
                <option>7.ª Classe</option>
                <option>8.ª Classe</option>
                <option>9.ª Classe</option>
                <option>10.ª Classe</option>
                <option>11.ª Classe</option>
                <option>12.ª Classe</option>
            </select>

            <label>Nome do encarregado de educação:</label>
            <input type="text" id="encarregado" required>

            <label>Telefone do encarregado:</label>
            <input type="tel" id="telefone" required>

            <button type="submit">Iniciar inscrição</button>
        </form>

        <p id="mensagem"></p>
    </section>

    <section id="presenca">
        <h2>A escola precisa de presença online?</h2>

        <p><strong>Resposta: SIM!</strong></p>

        <p>A presença online é importante porque permite:</p>

        <ul>
            <li>Divulgar as inscrições do ano lectivo.</li>
            <li>Informar os pais sobre os documentos necessários.</li>
            <li>Publicar os prazos e as datas importantes.</li>
            <li>Facilitar o contacto com a escola.</li>
            <li>Dar a conhecer a escola a mais pessoas.</li>
        </ul>

        <p>
            <strong>Conclusão:</strong> 
        </p>
    </section>

    <section id="contacto">
        <h2>Contacto</h2>
        <p>Instituição: Escola Nossa Esperança</p>
        <p>Localização: Angola</p>
        <p>Telefone: Contacte a secretaria da escola.</p>
        <p>Nota: Actualize estes dados com os contactos oficiais.</p>
    </section>

    <footer>
        <p>&copy; 2026 Escola Nossa Esperança</p>
    </footer>

    <script>
        document.getElementById("formulario")
        .addEventListener("submit", function(event) {
            event.preventDefault();

            document.getElementById("mensagem").textContent =;
        });
    </script>

</body>
</html>
