<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shia Kidz - Explore & Learn</title>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Nastaliq+Urdu:wght@400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --main-bg: #e0f7fa; /* Light Cyan */
            --primary-blue: #0288d1;
            --accent-purple: #7b1fa2;
            --sunny-yellow: #ffeb3b;
            --grass-green: #4caf50;
            --white: #ffffff;
        }

        body {
            font-family: 'Noto Nastaliq Urdu', serif;
            background: linear-gradient(135deg, #e0f7fa 0%, #ffffff 100%);
            margin: 0;
            padding: 0;
            color: #2c3e50;
            min-height: 100vh;
        }

        header {
            background: var(--primary-blue);
            color: white;
            padding: 30px 20px;
            text-align: center;
            border-bottom-left-radius: 40px;
            border-bottom-right-radius: 40px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }

        h1 { margin: 0; font-size: 2.5rem; text-shadow: 2px 2px var(--accent-purple); }

        .container {
            padding: 20px;
            max-width: 500px;
            margin: auto;
        }

        /* Animated Section Card */
        .card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border-radius: 25px;
            margin-bottom: 20px;
            border: 3px solid transparent;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            overflow: hidden;
            box-shadow: 0 8px 15px rgba(0,0,0,0.05);
        }

        .card:hover {
            transform: scale(1.05) rotate(1deg);
            border-color: var(--primary-blue);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }

        .card-header {
            display: flex;
            align-items: center;
            padding: 20px;
            cursor: pointer;
        }

        .icon-box {
            width: 70px;
            height: 70px;
            background: var(--sunny-yellow);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-left: 15px;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.1);
        }

        .icon-box img {
            width: 50px;
            height: 50px;
            object-fit: contain;
            animation: float 3s ease-in-out infinite;
        }

        .title {
            font-size: 1.4rem;
            font-weight: bold;
            color: var(--primary-blue);
        }

        /* Smooth Content Reveal */
        .content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s ease-out;
            background: #f9f9f9;
            padding: 0 20px;
        }

        .content.open {
            max-height: 1000px; /* Large enough for content */
            padding: 20px;
        }

        .content img {
            width: 100%;
            border-radius: 20px;
            margin-bottom: 15px;
            border: 2px solid #ddd;
        }

        /* Floating Animation */
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-8px); }
        }

        /* Footer Dua Box */
        .dua-container {
            background: linear-gradient(45deg, #7b1fa2, #0288d1);
            color: white;
            padding: 25px;
            border-radius: 30px;
            text-align: center;
            margin-top: 30px;
            position: relative;
        }

        .dua-container h2 { margin-top: 0; color: var(--sunny-yellow); }

        .btn-play {
            background: var(--sunny-yellow);
            border: none;
            padding: 10px 25px;
            border-radius: 50px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }
    </style>
</head>
<body>

<header>
    <h1>✨ شیعہ کڈز ✨</h1>
    <p>تعلیم، تربیت اور پیارے قصے</p>
</header>

<div class="container">

    <!-- Card 1 -->
    <div class="card">
        <div class="card-header" onclick="toggle(this)">
            <div class="icon-box">
                <img src="images/usool-icon.png" alt="Icon">
            </div>
            <div class="title">اصولِ دین</div>
        </div>
        <div class="content">
            <img src="images/usool-tree.png" alt="Usool Tree">
            <p><strong>بچوں!</strong> ہمارے دین کی جڑیں 5 ہیں: توحید، عدالت، نبوت، امامت اور قیامت۔</p>
        </div>
    </div>

    <!-- Card 2 -->
    <div class="card">
        <div class="card-header" onclick="toggle(this)">
            <div class="icon-box" style="background: var(--grass-green);">
                <img src="images/wazu-icon.png" alt="Icon">
            </div>
            <div class="title">وضو کا طریقہ</div>
        </div>
        <div class="content">
            <p>آئیں دیکھیں وضو کیسے کرتے ہیں:</p>
            <img src="images/wazu-steps.png" alt="Wazu">
        </div>
    </div>

    <!-- Card 3 -->
    <div class="card">
        <div class="card-header" onclick="toggle(this)">
            <div class="icon-box" style="background: #ff7043;">
                <img src="images/imams-icon.png" alt="Icon">
            </div>
            <div class="title">12 پیارے امام (ع)</div>
        </div>
        <div class="content">
            <img src="images/imams-list.png" alt="Imams">
            <p>ہمارے بارہ امام ہدایت کے روشن ستارے ہیں۔</p>
        </div>
    </div>

    <!-- Dua Box -->
    <div class="dua-container">
        <h2>🤲 دعائے سلامتی</h2>
        <p>اللہم کن لولیک الحجۃ ابن الحسن...</p>
        <button class="btn-play">▶️ دعا سنیں</button>
    </div>

</div>

<script>
    function toggle(header) {
        const content = header.nextElementSibling;
        const allContents = document.querySelectorAll('.content');
        
        // Close others
        allContents.forEach(c => {
            if (c !== content) c.classList.remove('open');
        });

        // Toggle current
        content.classList.toggle('open');
    }
</script>

</body>
</html>
