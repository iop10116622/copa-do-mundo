<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal Copa do Mundo 2026</title>
    
    <style>
        header {
            background-color: #183C63;
            color: #FFFFFF;
            text-align: center;
            max-width: 800px;
            margin: 0 auto;            
            padding: 16px;             
        }

        main {
            background-color: #FFFFFF;
            color: #183C63;
            max-width: 800px;
            margin: 0 auto;            
            padding: 16px;             
            display: flex;
            align-items: center;       
            gap: 20px;                 
        }

        img {
            width: 80px;               
            height: 80px;              
        }

        .artigo-autor {
            font-weight: bold;         
        }

        button {
            background-color: #f0f0f0;
            border: 1px solid #183C63;
            padding: 8px 12px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1rem;
            margin-top: 10px;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        button:hover {
            background-color: #e0e0e0;
        }
    </style>
</head>
<body>

    <header>
        <h1>Diário da Copa do Mundo</h1>
        <p>Análises, placares e tudo o que acontece no maior espetáculo do futebol.</p>
    </header>

    <main>
        <img src="copa-2026.png" alt="Logotipo conceitual da Copa do Mundo de 2026: a taça dourada brilhante centralizada com os anos e elementos gráficos das bandeiras dos países sedes.">
        
        <div>
            <h2>Os favoritos ao título deste ano</h2>
            <p class="artigo-autor">Por: Marcelo Paludetto</p>
            <p>A competição começou com tudo! As principais seleções do mundo já estão em campo, e a disputa pela taça promete ser uma das mais acirradas dos últimos tempos. Quem você acha que leva o título?</p>
            
            <button>❤️ <span>0</span></button>
        </div>
    </main>

    <script>
        const botao = document.querySelector("button");

        botao.addEventListener("click", botaoClicado);

        function botaoClicado() {
            console.log("fui clicado");
            
            let texto = botao.querySelector("span");
            texto.textContent++;
        }
    </script>

</body>
</html>
