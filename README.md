# Ola.-Salih
مشروع مهارات رقميه 
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>موقع عُلا</title>

  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;700&display=swap" rel="stylesheet">

  <style>
    :root{
      --pink-light: #ffd6e6;
      --navy: #052743;
      --accent: #ffb3cf;
      --radius: 14px;
    }

    *{box-sizing:border-box;margin:0;padding:0;font-family:"Tajawal",sans-serif;}
    body{
      background: linear-gradient(180deg,var(--pink-light),#fff);
      color:var(--navy);
      padding:20px;
      display:flex;
      justify-content:center;
    }

    .container{
      width:100%;
      max-width:800px;
      background:white;
      border-radius:20px;
      box-shadow:0 8px 30px rgba(5,39,67,0.12);
      overflow:hidden;
    }

    header{
      background:linear-gradient(90deg,var(--pink-light),var(--accent));
      padding:22px;
      text-align:center;
    }
    header h1{font-size:26px;font-weight:700;color:var(--navy);}
    header p{margin-top:6px;font-size:15px;color:var(--navy);opacity:0.8}

    .section{
      padding:20px;
      border-bottom:1px solid #eee;
    }
    .section h2{
      margin-bottom:10px;
      font-size:20px;
      font-weight:700;
      color:var(--navy);
    }
    .section p{
      line-height:1.7;
      color:#4a5568;
    }

    .card{
      background:#fff7fb;
      padding:15px;
      border-radius:14px;
      margin-top:12px;
      box-shadow:0 4px 12px rgba(5,39,67,0.08);
    }

    footer{
      padding:18px;
      text-align:center;
      background:#fff3fa;
      color:#6b7785;
      font-size:14px;
    }
  </style>
</head>

<body>
  <div class="container">
