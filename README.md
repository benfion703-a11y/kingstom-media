
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090909">
<title>KINGSTOM MEDIA</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090909;color:white;font-family:Arial,sans-serif}
header{padding:25px 18px;background:#111;text-align:center;border-bottom:1px solid #b89445}
h1{color:#d6ad55;letter-spacing:4px;margin:5px}
header p{color:#aaa;margin-bottom:0}
nav{display:flex;overflow-x:auto;gap:25px;padding:18px;background:#151515;white-space:nowrap}
nav a{color:#d6ad55;text-decoration:none;font-weight:bold}
main{padding:20px}
h2{color:#d6ad55;margin-top:28px}
.hero{padding:30px 20px;background:linear-gradient(120deg,#302516,#111);border:1px solid #6f5629;border-radius:14px}
.hero h2{margin-top:0;font-size:25px}
.hero p{color:#ddd}
.section{margin-bottom:30px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.poster{background:#181818;border:1px solid #493b22;border-radius:10px;overflow:hidden}
.poster img{width:100%;height:210px;object-fit:cover;display:block}
.poster p{padding:8px;margin:0;color:#d6ad55;font-weight:bold}
.note{color:#888;font-size:13px}
footer{text-align:center;padding:25px;color:#777;border-top:1px solid #333}
</style>
</head>
<body>
<header>
<h1>👑 KINGSTOM MEDIA</h1>
<p>Votre univers cinéma à la maison</p>
</header>

<nav>
<a href="#films">Films</a>
<a href="#series">Séries</a>
<a href="#musique">Musique</a>
<a href="#photos">Photos</a>
<a href="#favoris">Favoris</a>
</nav>

<main>
<div class="hero">
<h2>Bienvenue chez vous</h2>
<p>Votre cinéma personnel, dans une seule application.</p>
<strong>🎬 KINGSTOM MEDIA</strong>
</div>

<section class="section" id="films">
<h2>🎬 Films</h2>
<div class="grid">
<div class="poster">
<img src="https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?w=500" alt="Cinéma">
<p>Ma bibliothèque de films</p>
</div>
<div class="poster">
<img src="https://images.unsplash.com/photo-1440404653325-ab127d49abc1?w=500" alt="Projecteur">
<p>À découvrir</p>
</div>
</div>
</section>

<section class="section" id="series">
<h2>📺 Séries</h2>
<div class="grid">
<div class="poster">
<img src="https://images.unsplash.com/photo-1517604931442-7e0c8ed2963c?w=500" alt="Écran">
<p>Ma bibliothèque de séries</p>
</div>
<div class="poster">
<img src="https://images.unsplash.com/photo-1478720568477-152d9b164e26?w=500" alt="Salle de cinéma">
<p>Mes épisodes</p>
</div>
</div>
</section>

<section class="section" id="favoris">
<h2>⭐ Favoris</h2>
<p class="note">Tes films et séries préférés apparaîtront ici.</p>
</section>

<section class="section" id="musique">
<h2>🎵 Musique</h2>
<p class="note">Ta bibliothèque musicale arrivera ici.</p>
</section>

<section class="section" id="photos">
<h2>📸 Photos</h2>
<p class="note">Tes albums personnels arriveront ici.</p>
</section>
</main>

<footer>👑 KINGSTOM MEDIA · CINÉMA À LA MAISON</footer>
</body>
</html>
