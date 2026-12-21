
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#f5f1e9">
<meta name="description" content="Kansai Travel Guide — Discover Kyoto and Osaka. Explore Japanese temples, autumn leaves, local food, culture and hidden gems.">
<title>Kansai Travel Guide | Explore Kyoto & Osaka, Japan</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --paper:#f5f1e9;
  --ink:#292b26;
  --muted:#77766e;
  --red:#a44232;
  --line:#ded7ca;
}
* { box-sizing:border-box; }
html { scroll-behavior:smooth; }
body {
  margin:0;
  background:var(--paper);
  color:var(--ink);
  font-family:'DM Sans',sans-serif;
}
a { color:inherit; text-decoration:none; }
img { display:block; width:100%; object-fit:cover; }

.topline { height:5px; background:var(--red); }
header {
  min-height:85px;
  padding:15px 7%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  border-bottom:1px solid var(--line);
  gap:20px;
}
.logo {
  font-family:'Playfair Display',serif;
  font-size:24px;
  white-space:nowrap;
}
.logo span { color:var(--red); }
nav {
  display:flex;
  gap:28px;
  font-size:11px;
  letter-spacing:1.5px;
  text-transform:uppercase;
}
nav a:hover { color:var(--red); }

.hero { padding:38px 7% 75px; }
.eyebrow {
  color:var(--red);
  font-size:10px;
  font-weight:700;
  letter-spacing:3px;
}
.hero-heading {
  display:flex;
  justify-content:space-between;
  align-items:end;
  gap:25px;
  margin:22px 0 32px;
}
h1 {
  margin:0;
  font-family:'Playfair Display',serif;
  font-size:clamp(47px,8vw,100px);
  line-height:1.02;
  font-weight:400;
  letter-spacing:-3px;
}
.hero-heading p {
  max-width:280px;
  color:var(--muted);
  font-size:13px;
  line-height:2;
}
.hero-photo {
  height:580px;
  position:relative;
  overflow:hidden;
  background:#4d4b40;
}
.hero-photo img {
  height:100%;
  object-position:center 52%;
}
.photo-overlay {
  position:absolute;
  inset:0;
  background:linear-gradient(0deg,rgba(0,0,0,.58),transparent 60%);
}
.photo-caption {
  position:absolute;
  bottom:35px;
  left:38px;
  color:white;
}
.photo-caption small {
  letter-spacing:3px;
  font-size:10px;
}
.photo-caption h2 {
  margin:12px 0 0;
  font-family:'Playfair Display',serif;
  font-weight:400;
  font-size:clamp(32px,5vw,60px);
  line-height:1.1;
}
.photo-index {
  position:absolute;
  right:30px;
  bottom:35px;
  color:white;
  font-size:10px;
  letter-spacing:2px;
}

.intro {
  padding:105px 12%;
  text-align:center;
}
.intro h2 {
  max-width:850px;
  margin:23px auto;
  font-family:'Playfair Display',serif;
  font-size:clamp(32px,5vw,57px);
  line-height:1.25;
  font-weight:400;
}
.intro p {
  max-width:580px;
  margin:auto;
  color:var(--muted);
  font-size:13px;
  line-height:2.1;
}

.section {
  padding:75px 7% 95px;
  border-top:1px solid var(--line);
}
.section-title {
  display:flex;
  justify-content:space-between;
  align-items:end;
  gap:20px;
  margin-bottom:38px;
}
.section-title h2 {
  margin:10px 0 0;
  font-family:'Playfair Display',serif;
  font-weight:400;
  font-size:clamp(37px,5vw,58px);
}
.section-title p {
  color:var(--muted);
  font-size:12px;
}
.cards {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:27px;
}
.card { min-width:0; }
.card-image {
  height:390px;
  overflow:hidden;
  background:#ddd;
}
.card-image img {
  height:100%;
  transition:transform .6s;
}
.card:hover img { transform:scale(1.04); }
.card-meta {
  display:flex;
  justify-content:space-between;
  margin-top:18px;
  color:var(--red);
  font-size:10px;
  letter-spacing:2px;
}
.card h3 {
  margin:8px 0;
  font-family:'Playfair Display',serif;
  font-weight:400;
  font-size:35px;
}
.card p {
  max-width:430px;
  color:var(--muted);
  font-size:13px;
  line-height:1.9;
}

.dark-section {
  background:#262a25;
  color:var(--paper);
  padding:85px 7%;
}
.dark-inner {
  display:grid;
  grid-template-columns:1.1fr .9fr;
  gap:65px;
  align-items:center;
}
.dark-inner img { height:470px; }
.dark-inner h2 {
  margin:20px 0;
  font-family:'Playfair Display',serif;
  font-size:clamp(42px,5vw,65px);
  line-height:1.12;
  font-weight:400;
}
.dark-inner p {
  color:#c9c7bd;
  font-size:13px;
  line-height:2.1;
  max-width:400px;
}
.dark-inner .eyebrow { color:#d68b70; }

.link {
  display:inline-block;
  margin-top:20px;
  padding-bottom:9px;
  border-bottom:1px solid var(--red);
  font-size:11px;
  letter-spacing:2px;
}

.journal {
  padding:90px 7%;
}
.journal-grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:25px;
  margin-top:38px;
}
.journal-card {
  padding-top:20px;
  border-top:1px solid var(--line);
}
.journal-card .num {
  color:var(--red);
  font-family:'Playfair Display',serif;
  font-size:32px;
}
.journal-card h3 {
  font-family:'Playfair Display',serif;
  font-size:24px;
  font-weight:400;
}
.journal-card p {
  color:var(--muted);
  font-size:12px;
  line-height:2;
}

footer {
  padding:55px 7% 25px;
  background:#262a25;
  color:var(--paper);
}
.footer-main {
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:25px;
}
.footer-main p {
  color:#c9c7bd;
  font-size:11px;
  letter-spacing:1.5px;
}
.footer-bottom {
  margin-top:40px;
  padding-top:20px;
  border-top:1px solid #55594f;
  color:#aaa99f;
  font-size:10px;
}

@media(max-width:700px) {
  header { padding:17px 5%; min-height:72px; }
  .logo { font-size:19px; }
  nav { gap:12px; font-size:9px; }
  .hero { padding:30px 5% 55px; }
  .hero-heading { display:block; }
  .hero-heading p { margin-top:20px; }
  .hero-photo { height:460px; }
  .photo-caption { left:20px; bottom:25px; }
  .photo-index { right:15px; bottom:20px; }
  .intro { padding:75px 7%; }
  .section { padding:60px 5%; }
  .section-title { display:block; }
  .cards { grid-template-columns:1fr; gap:40px; }
  .card-image { height:330px; }
  .card h3 { font-size:32px; }
  .dark-section { padding:65px 6%; }
  .dark-inner { grid-template-columns:1fr; gap:30px; }
  .dark-inner img { height:330px; }
  .journal { padding:65px 6%; }
  .journal-grid { grid-template-columns:1fr; gap:28px; }
  .footer-main { display:block; }
}
</style>
</head>

<body>
<div class="topline"></div>

<header>
  <a class="logo" href="#">Kansai Travel Guide<span>.</span></a>
  <nav>
    <a href="#kyoto">Kyoto</a>
    <a href="#osaka">Osaka</a>
    <a href="#guides">Travel Tips</a>
  </nav>
</header>

<main>
<section class="hero">
  <div class="eyebrow">EXPLORE WESTERN JAPAN</div>
  <div class="hero-heading">
    <h1>Discover<br>the Beauty<br>of Kansai.</h1>
    <p>From ancient temples and peaceful gardens to vibrant city streets and unforgettable food. Your journey through Kyoto and Osaka begins here.</p>
  </div>

  <div class="hero-photo">
    <img src="https://images.unsplash.com/photo-1493976040374-85c8e12f0c0e?auto=format&fit=crop&w=2000&q=85" alt="Traditional Kyoto scenery">
    <div class="photo-overlay"></div>
    <div class="photo-caption">
      <small>KYOTO · JAPAN</small>
      <h2>A journey through<br>timeless Japan.</h2>
    </div>
    <div class="photo-index">01 — KANSAI, JAPAN</div>
  </div>
</section>

<section class="intro">
  <div class="eyebrow">WELCOME TO KANSAI TRAVEL GUIDE</div>
  <h2>Experience Japan beyond the ordinary.</h2>
  <p>Discover the heart of Kansai with thoughtful travel guides, local food recommendations, cultural experiences and places worth remembering. Explore at your own pace and find your own side of Japan.</p>
</section>

<section class="section" id="kyoto">
  <div class="section-title">
    <div>
      <div class="eyebrow">01 — THE ANCIENT CAPITAL</div>
      <h2>Explore Kyoto</h2>
    </div>
    <p>Temples, traditions & quiet beauty.</p>
  </div>

  <div class="cards">
    <article class="card">
      <div class="card-image">
        <img src="https://images.unsplash.com/photo-1478436127897-769e1b3f0f36?auto=format&fit=crop&w=1100&q=85" alt="Japanese pagoda in Kyoto">
      </div>
      <div class="card-meta"><span>HISTORIC KYOTO</span><span>01</span></div>
      <h3>Temples & Traditions</h3>
      <p>Discover historic temples, traditional streets and the remarkable architecture that makes Kyoto unforgettable.</p>
    </article>

    <article class="card">
      <div class="card-image">
        <img src="https://images.unsplash.com/photo-1503899036084-c55cdd92da26?auto=format&fit=crop&w=1100&q=85" alt="Japanese scenery and city">
      </div>
      <div class="card-meta"><span>NATURE & SEASONS</span><span>02</span></div>
      <h3>Gardens & Seasons</h3>
      <p>Experience the changing seasons, peaceful gardens and beautiful landscapes surrounding the city.</p>
    </article>
  </div>
</section>

<section class="dark-section" id="osaka">
  <div class="dark-inner">
    <img src="https://images.unsplash.com/photo-1590559899731-a382839e5549?auto=format&fit=crop&w=1200&q=85" alt="Osaka city atmosphere">
    <div>
      <div class="eyebrow">02 — THE CITY OF ENERGY</div>
      <h2>Feel the spirit<br>of Osaka.</h2>
      <p>Bright lights, delicious street food and a city full of character. Explore Osaka's lively neighborhoods and discover why its food culture is loved around the world.</p>
      <a class="link" href="#guides">DISCOVER OSAKA →</a>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-title">
    <div>
      <div class="eyebrow">MORE OF KANSAI</div>
      <h2>Find Your Experience</h2>
    </div>
    <p>Culture, food & discovery.</p>
  </div>

  <div class="cards">
    <article class="card">
      <div class="card-image">
        <img src="https://images.unsplash.com/photo-1528360983277-13d401cdc186?auto=format&fit=crop&w=1100&q=85" alt="Japanese shrine architecture">
      </div>
      <div class="card-meta"><span>JAPANESE CULTURE</span><span>03</span></div>
      <h3>Culture & Heritage</h3>
      <p>Learn about Japanese customs, shrine visits, local traditions and the little details that enrich your trip.</p>
    </article>

    <article class="card">
      <div class="card-image">
        <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=1100&q=85" alt="Japanese food">
      </div>
      <div class="card-meta"><span>FOOD & DINING</span><span>04</span></div>
      <h3>Taste of Japan</h3>
      <p>Explore Japanese cuisine, local specialties, dining etiquette and memorable food experiences.</p>
    </article>
  </div>
</section>

<section class="journal" id="guides">
  <div class="eyebrow">PLAN YOUR JOURNEY</div>
  <h2 style="font-family:'Playfair Display',serif;font-weight:400;font-size:clamp(35px,5vw,55px);margin:12px 0;">Travel smarter. Explore deeper.</h2>

  <div class="journal-grid">
    <article class="journal-card">
      <div class="num">01</div>
      <h3>Travel Itineraries</h3>
      <p>Plan your days with practical routes and carefully selected places to visit.</p>
    </article>
    <article class="journal-card">
      <div class="num">02</div>
      <h3>Local Food Guides</h3>
      <p>Find delicious local specialties and understand Japanese dining culture.</p>
    </article>
    <article class="journal-card">
      <div class="num">03</div>
      <h3>Useful Travel Tips</h3>
      <p>Get helpful information about transport, customs and traveling around Kansai.</p>
    </article>
  </div>
</section>
</main>

<footer>
  <div class="footer-main">
    <a class="logo" href="#">Kansai Travel Guide<span>.</span></a>
    <p>DISCOVER KYOTO · OSAKA · JAPAN</p>
  </div>
  <div class="footer-bottom">
    © 2026 Kansai Travel Guide. Explore the beauty of Japan.
  </div>
</footer>

</body>
</html>
