**fullname**
Nguyen Quoc Khanh
**GitHub user name**
251020901256
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Giới thiệu các ca sĩ</title>

    <style>
        body{
            margin:0;
            font-family:Arial, sans-serif;
            background:linear-gradient(to right,#6a11cb,#2575fc);
            color:white;
        }

        header{
            text-align:center;
            padding:30px;
            background:rgba(0,0,0,0.2);
        }

        h1{
            margin:0;
        }

        .container{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
            gap:20px;
            padding:30px;
        }

        .card{
            background:white;
            color:#333;
            border-radius:15px;
            padding:20px;
            text-align:center;
            box-shadow:0 5px 15px rgba(0,0,0,0.3);
            transition:0.3s;
        }

        .card:hover{
            transform:translateY(-8px);
        }

        .card h2{
            color:#2575fc;
        }

        footer{
            text-align:center;
            padding:20px;
            background:rgba(0,0,0,0.2);
        }
    </style>
</head>

<body>

<header>
    <h1>🎤 Giới thiệu các ca sĩ nổi tiếng</h1>
    <p>Danh sách một số ca sĩ Việt Nam</p>
</header>

<div class="container">

    <div class="card">
        <h2>Sơn Tùng M-TP</h2>
        <p>Ca sĩ, nhạc sĩ nổi tiếng với nhiều bản hit.</p>
    </div>

    <div class="card">
        <h2>Đen</h2>
        <p>Rapper được yêu thích với phong cách gần gũi.</p>
    </div>

    <div class="card">
        <h2>Noo Phước Thịnh</h2>
        <p>Ca sĩ nhạc Pop sở hữu nhiều ca khúc nổi tiếng.</p>
    </div>

    <div class="card">
        <h2>Hòa Minzy</h2>
        <p>Nữ ca sĩ có giọng hát nội lực và giàu cảm xúc.</p>
    </div>

    <div class="card">
        <h2>ERIK</h2>
        <p>Ca sĩ trẻ với nhiều ca khúc được yêu thích.</p>
    </div>

    <div class="card">
        <h2>AMEE</h2>
        <p>Nữ ca sĩ trẻ nổi bật với phong cách đáng yêu.</p>
    </div>

</div>

<footer>
    © 2026 - Website giới thiệu các ca sĩ
</footer>

</body>
</html>
