<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ARAB SHADOW</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
        }
        .container {
            text-align: center;
            background: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            animation: fadeIn 1s ease-out;
        }
        .title {
            color: #6a0dad;
            font-size: 24px;
            margin-bottom: 20px;
        }
        .button {
            background-color: #6a0dad;
            color: white;
            border: none;
            border-radius: 5px;
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        .button:hover {
            background-color: #5a0a9d;
        }
        .maintenance {
            display: none;
            margin-top: 20px;
            font-size: 18px;
            color: #6a0dad;
        }
        .maintenance span {
            font-size: 24px;
            margin-right: 10px;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="title">ARAB SHADOW</div>
        <button class="button" onclick="showMaintenance()">الدخول إلى الخادم</button>
        <div class="maintenance" id="maintenance">
            <span>🛠️</span>قيد الصيانة
        </div>
    </div>

    <script>
        function showMaintenance() {
            document.getElementById('maintenance').style.display = 'block';
        }
    </script>
</body>
</html>