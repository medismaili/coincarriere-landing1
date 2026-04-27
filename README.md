<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>CoinCarrière - Recrutement en 24h</title>

  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

  <style>
    body{
      margin:0;
      font-family:Inter;
      background:#f6f8fb;
      color:#0f172a;
    }

    header{
      display:flex;
      align-items:center;
      justify-content:space-between;
      padding:20px 40px;
      background:white;
      position:sticky;
      top:0;
    }

    .logo{height:42px}

    .hero{
      padding:90px 20px;
      text-align:center;
      background:linear-gradient(135deg,#0077B6,#005f8a);
      color:white;
    }

    h1{
      font-size:38px;
      margin-bottom:15px;
      line-height:1.2;
    }

    .sub{
      font-size:18px;
      opacity:.9;
      margin-bottom:25px;
    }

    .btn{
      display:inline-block;
      padding:15px 30px;
      background:#b4dc02;
      color:#0f172a;
      font-weight:700;
      border-radius:10px;
      text-decoration:none;
      transition:.2s;
    }

    .btn:hover{transform:scale(1.05)}

    .section{
      max-width:1000px;
      margin:auto;
      padding:60px 20px;
      text-align:center;
    }

    .grid{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
      gap:15px;
      margin-top:25px;
    }

    .card{
      background:white;
      padding:20px;
      border-radius:12px;
      box-shadow:0 10px 30px rgba(0,0,0,.05);
    }

    .badge{
      display:inline-block;
      padding:6px 12px;
      background:#e8f5e9;
      color:#2e7d32;
      border-radius:20px;
      font-size:13px;
      margin-bottom:15px;
    }

    footer{
      text-align:center;
      padding:30px;
      background:#0f172a;
      color:white;
      margin-top:40px;
    }

    .small{
      opacity:.8;
      font-size:14px;
    }
  </style>
</head>

<body>

<header>
  <img src="logo.png" class="logo">
</header>

<!-- HERO -->
<div class="hero">
  <div class="badge">Plateforme de recrutement intelligente</div>

  <h1>Recrutez des téléconseillers qualifiés en 24h</h1>

  <div class="sub">
    Accédez instantanément aux meilleurs profils pour votre centre d’appel au Maroc
  </div>

  <a class="btn"
     href="https://coincarriere.com/register?type=company"
     onclick="fbq('track','Lead');">
     Trouver des candidats
  </a>
</div>

<!-- SOCIAL PROOF -->
<div class="section">
  <h2>Ils nous font confiance</h2>

  <div class="grid">
    <div class="card">⭐ 4.8/5 satisfaction</div>
    <div class="card">+200 recruteurs actifs</div>
    <div class="card">-60% temps de recrutement</div>
  </div>
</div>

<!-- BENEFITS -->
<div class="section">
  <h2>Pourquoi CoinCarrière ?</h2>

  <div class="grid">
    <div class="card">Recrutement en 24h</div>
    <div class="card">Candidats qualifiés</div>
    <div class="card">Réduction du turnover</div>
  </div>
</div>

<!-- PROCESS -->
<div class="section">
  <h2>Comment ça marche</h2>

  <div class="grid">
    <div class="card">1. Publiez votre besoin</div>
    <div class="card">2. Matching automatique</div>
    <div class="card">3. Recrutez rapidement</div>
  </div>
</div>

<!-- FINAL CTA -->
<div class="section">
  <h2>Prêt à recruter plus vite ?</h2>
  <p class="small">Commencez maintenant et recevez des candidats aujourd’hui</p>

  <a class="btn"
     href="https://coincarriere.com/register?type=company"
     onclick="fbq('track','Lead');">
     Commencer maintenant
  </a>
</div>

<footer>
  <img src="logo.png" class="logo">
  <p class="small">© 2026 CoinCarrière</p>
</footer>

</body>
</html>
