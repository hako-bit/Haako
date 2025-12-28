<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>آية الكرسي</title>
    <link href="https://fonts.googleapis.com/css2?family=Amiri&display=swap" rel="stylesheet">
    <style>
        body {
            background-color: #1c1a16;
            background-image: url("https://www.transparenttextures.com/patterns/arabesque.png");
            background-repeat: repeat;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            font-family: 'Amiri', serif;
        }

        .frame {
            position: relative;
            padding: 50px;
            max-width: 600px;
            text-align: center;
            background: #fdf6e3;
            border-radius: 18px;
            box-shadow:
                0 0 30px rgba(212,175,55,0.6),
                0 0 50px rgba(0,0,0,0.7);
        }

        /* الإطار الخارجي */
        .frame::before {
            content: "";
            position: absolute;
            inset: -15px;
            border: 6px solid #d4af37;
            border-radius: 22px;
            box-shadow: 0 0 20px rgba(212,175,55,0.8);
        }

        /* الإطار الداخلي */
        .frame::after {
            content: "";
            position: absolute;
            inset: 10px;
            border: 2px solid #c9a227;
            border-radius: 14px;
            pointer-events: none;
        }

        h1 {
            color: #8b4513;
            font-size: 2.5em;
            margin-bottom: 20px;
            text-shadow:
                0 0 8px rgba(212,175,55,0.8),
                0 0 16px rgba(212,175,55,0.6);
        }

        p {
            font-size: 1.8em;
            line-height: 1.9;
            color: #222;
        }
    </style>
</head>
<body>
    <div class="frame">
        <h1>بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</h1>

        <p>
            اللَّهُ لَا إِلَٰهَ إِلَّا هُوَ الْحَيُّ الْقَيُّومُ ۚ
            لَا تَأْخُذُهُ سِنَةٌ وَلَا نَوْمٌ ۚ
            لَهُ مَا فِي السَّمَاوَاتِ وَمَا فِي الْأَرْضِ ۗ
            مَنْ ذَا الَّذِي يَشْفَعُ عِنْدَهُ إِلَّا بِإِذْنِهِ ۚ
            يَعْلَمُ مَا بَيْنَ أَيْدِيهِمْ وَمَا خَلْفَهُمْ ۖ
            وَلَا يُحِيطُونَ بِشَيْءٍ مِنْ عِلْمِهِ إِلَّا بِمَا شَاءَ ۚ
            وَسِعَ كُرْسِيُّهُ السَّمَاوَاتِ وَالْأَرْضَ ۖ
            وَلَا يَئُودُهُ حِفْظُهُمَا ۚ
            وَهُوَ الْعَلِيُّ الْعَظِيمُ
        </p>

        <h1 style="margin-top: 25px;">صَدَقَ اللَّهُ الْعَظِيمُ</h1>
    </div>
</body>
</html>
