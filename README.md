<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ірпінський ліцей №2</title>

    <style>
        body {
            margin: 0;
            font-family: "Segoe UI", sans-serif;
            background: linear-gradient(135deg, #a9c9ff 0%, #ffbbec 100%);
            color: #333;
        }

        header {
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(6px);
            padding: 20px;
            text-align: center;
            font-size: 32px;
            font-weight: bold;
            color: #2a4fa3;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        .container {
            width: 90%;
            max-width: 1000px;
            margin: 40px auto;
        }

        .card {
            background: white;
            border-radius: 16px;
            padding: 25px;
            margin-bottom: 30px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.12);
            animation: fadeIn 1s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to   { opacity: 1; transform: translateY(0); }
        }

        h2 {
            color: #2a4fa3;
            text-align: center;
            margin-top: 0;
        }

        img {
            width: 100%;
            border-radius: 14px;
            box-shadow: 0 6px 16px rgba(0,0,0,0.2);
            margin-top: 15px;
            transition: 0.3s;
        }

        img:hover {
            transform: scale(1.02);
            box-shadow: 0 10px 22px rgba(0,0,0,0.25);
        }

        footer {
            text-align: center;
            padding: 15px;
            background: rgba(255,255,255,0.6);
            margin-top: 40px;
            backdrop-filter: blur(5px);
        }
    </style>
</head>

<body>

<header>Ірпінський ліцей №2</header>

<div class="container">

    <div class="card">
        <h2>Про навчальний заклад</h2>
        <p style="font-size: 18px;">
            Ірпінський ліцей №2 — сучасний та прогресивний навчальний заклад, що має багаторічну історію,
            сильний педагогічний колектив і комфортне освітнє середовище для учнів.
        </p>
    </div>

    <div class="card">
        <h2>Фото будівлі ліцею</h2>
        <img src="photo1.jpg" alt="Будівля Ірпінського ліцею №2">
    </div>

    <div class="card">
        <h2>Фото учня / креатив</h2>
        <img src="photo2.jpg" alt="Фото учня">
    </div>

</div>

<footer>
    © 2025 Ірпінський ліцей №2 — навчання, розвиток, майбутнє
</footer>

</body>
</html>
