
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CINEMAX | Premium Movie Experience</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Poppins:wght@300;400;500;600;700;800&display=swap');

:root {
  --bg: #080910;
  --panel: #11131f;
  --red: #e50935;
  --gold: #f5bc55;
  --text: #ffffff;
  --muted: #a1a4b5;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'Poppins', sans-serif;
  overflow-x: hidden;
}

button, input { font: inherit; }
button { cursor: pointer; }
a { color: inherit; text-decoration: none; }

body::before {
  content: "";
  position: fixed;
  inset: 0;
  background:
    radial-gradient(circle at 10% 10%, #32101f55, transparent 35%),
    radial-gradient(circle at 90% 80%, #171c4855, transparent 35%);
  pointer-events: none;
  z-index: -1;
}

/* NAVIGATION */

header {
  height: 76px;
  padding: 0 6%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #080910eF;
  backdrop-filter: blur(18px);
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 1000;
  border-bottom: 1px solid #ffffff12;
}

.logo {
  font-family: Orbitron, sans-serif;
  font-size: 25px;
  font-weight: 900;
  letter-spacing: 2px;
  color: white;
}

.logo span { color: var(--red); }

.nav-links {
  display: flex;
  gap: 27px;
  align-items: center;
}

.nav-links button {
  background: none;
  border: none;
  color: #bbb;
  font-size: 13px;
  transition: .3s;
}

.nav-links button:hover,
.nav-links button.active {
  color: white;
}

.nav-links button.active::after {
  content: "";
  display: block;
  height: 2px;
  background: var(--red);
  margin-top: 5px;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 15px;
}

.search-box {
  display: flex;
  align-items: center;
  background: #1b1d29;
  border: 1px solid #ffffff18;
  border-radius: 25px;
  padding: 9px 14px;
  width: 190px;
}

.search-box input {
  width: 100%;
  color: white;
  background: transparent;
  outline: none;
  border: none;
  font-size: 12px;
}

.search-box span { color: var(--gold); }

.watch-nav {
  border: 1px solid #e5093555;
  color: white;
  background: #e5093519;
  border-radius: 20px;
  padding: 9px 14px;
  font-size: 12px;
}

.menu-toggle {
  display: none;
  color: white;
  background: none;
  border: none;
  font-size: 25px;
}

/* PAGES */

.page {
  display: none;
  min-height: 100vh;
  padding-top: 76px;
  animation: pageIn .5s ease;
}

.page.active { display: block; }

@keyframes pageIn {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

/* HERO */

.hero {
  min-height: 650px;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
  padding: 60px 8%;
  background:
    linear-gradient(90deg, #080910 0%, #080910e8 37%, #08091055 70%, #08091022),
    linear-gradient(0deg, #080910 0%, transparent 35%),
    url("https://images.unsplash.com/photo-1534447677768-be436bb09401?w=1800") center/cover;
}

.hero-content {
  max-width: 650px;
  position: relative;
  z-index: 2;
  animation: heroIn 1s ease;
}

@keyframes heroIn {
  from { opacity: 0; transform: translateX(-50px); }
  to { opacity: 1; transform: translateX(0); }
}

.tag {
  display: inline-block;
  background: #e5093520;
  border: 1px solid #e5093570;
  color: #ff657f;
  padding: 7px 14px;
  border-radius: 30px;
  font-size: 11px;
  letter-spacing: 2px;
  margin-bottom: 20px;
}

.hero h1 {
  font-family: Orbitron, sans-serif;
  font-size: clamp(40px, 7vw, 75px);
  line-height: 1.1;
  margin-bottom: 20px;
  text-shadow: 0 8px 35px #000;
}

.hero h1 span {
  color: var(--gold);
}

.hero p {
  color: #c7c7d2;
  line-height: 1.8;
  font-size: 14px;
  max-width: 520px;
  margin-bottom: 24px;
}

.meta {
  display: flex;
  gap: 16px;
  align-items: center;
  flex-wrap: wrap;
  color: #ddd;
  font-size: 12px;
  margin-bottom: 25px;
}

.rating { color: var(--gold); }

.btn {
  border: none;
  padding: 13px 22px;
  border-radius: 5px;
  font-weight: 600;
  font-size: 13px;
  transition: .3s;
}

.btn-primary {
  background: var(--red);
  color: white;
  box-shadow: 0 7px 25px #e5093544;
}

.btn-secondary {
  background: #ffffff19;
  border: 1px solid #ffffff40;
  color: white;
  margin-left: 10px;
  backdrop-filter: blur(10px);
}

.btn:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 30px #e5093555;
}

/* GENERAL SECTIONS */

.section {
  padding: 45px 6%;
}

.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  margin-bottom: 25px;
}

.section-heading h2 {
  font-size: 23px;
  font-weight: 600;
}

.section-heading h2 span { color: var(--red); }

.section-heading small {
  color: var(--muted);
  font-size: 11px;
}

/* MOVIE CARDS */

.movie-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 23px;
}

.movie-card {
  position: relative;
  cursor: pointer;
  transition: .4s;
  perspective: 1000px;
  min-width: 0;
}

.poster {
  height: 285px;
  border-radius: 12px;
  overflow: hidden;
  position: relative;
  background: #191b2b;
  box-shadow: 0 10px 30px #0008;
  transform-style: preserve-3d;
  transition: transform .4s, box-shadow .4s;
}

.poster img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .6s;
}

.movie-card:hover .poster {
  transform: rotateY(-7deg) rotateX(4deg) scale(1.04);
  box-shadow: 0 20px 45px #e5093530;
}

.movie-card:hover .poster img { transform: scale(1.1); }

.poster::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(0deg, #000c, transparent 55%);
}

.poster-label {
  position: absolute;
  z-index: 2;
  top: 12px;
  left: 12px;
  background: var(--red);
  color: white;
  font-size: 9px;
  padding: 5px 9px;
  border-radius: 4px;
}

.save-btn {
  position: absolute;
  z-index: 4;
  right: 12px;
  top: 12px;
  width: 31px;
  height: 31px;
  border-radius: 50%;
  border: 1px solid #ffffff55;
  background: #0008;
  color: white;
  font-size: 17px;
}

.save-btn.saved { color: #ff315a; }

.poster-bottom {
  position: absolute;
  z-index: 3;
  bottom: 14px;
  left: 13px;
  font-size: 11px;
  font-weight: 600;
}

.movie-info { padding: 12px 2px; }

.movie-info h3 {
  font-size: 13px;
  margin-bottom: 5px;
}

.movie-info p {
  font-size: 10px;
  color: var(--muted);
}

.movie-info .rating { float: right; }

/* FILTERS */

.filters {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 28px;
}

.filter-btn {
  background: #171925;
  color: #aaa;
  border: 1px solid #ffffff18;
  padding: 9px 17px;
  border-radius: 25px;
  font-size: 11px;
}

.filter-btn.active,
.filter-btn:hover {
  background: var(--red);
  color: white;
  border-color: var(--red);
}

.page-title {
  padding: 50px 6% 25px;
}

.page-title h1 {
  font-family: Orbitron, sans-serif;
  font-size: 35px;
  margin-bottom: 10px;
}

.page-title p { color: var(--muted); font-size: 13px; }

/* CATEGORY CARDS */

.category-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
}

.category-card {
  min-height: 160px;
  border-radius: 12px;
  border: 1px solid #ffffff20;
  padding: 25px;
  display: flex;
  flex-direction: column;
  justify-content: end;
  background: linear-gradient(135deg, #35203e, #121525);
  transition: .4s;
  cursor: pointer;
}

.category-card:nth-child(2) { background: linear-gradient(135deg,#244052,#11131f); }
.category-card:nth-child(3) { background: linear-gradient(135deg,#59302a,#11131f); }
.category-card:nth-child(4) { background: linear-gradient(135deg,#4a3d21,#11131f); }
.category-card:nth-child(5) { background: linear-gradient(135deg,#292b5c,#11131f); }
.category-card:nth-child(6) { background: linear-gradient(135deg,#15443c,#11131f); }
.category-card:nth-child(7) { background: linear-gradient(135deg,#49213b,#11131f); }
.category-card:nth-child(8) { background: linear-gradient(135deg,#353535,#11131f); }

.category-card:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 15px 35px #0008;
}

.category-card h3 { font-size: 19px; }
.category-card p { color: #bbb; font-size: 11px; margin-top: 6px; }

/* MODAL */

.modal {
  display: none;
  position: fixed;
  z-index: 2000;
  inset: 0;
  background: #000d;
  backdrop-filter: blur(12px);
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.modal.show { display: flex; }

.modal-content {
  background: #151725;
  border: 1px solid #ffffff22;
  border-radius: 17px;
  width: min(780px, 100%);
  overflow: hidden;
  position: relative;
  animation: modalIn .35s ease;
}

@keyframes modalIn {
  from { transform: scale(.9) translateY(30px); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

.modal-body {
  display: grid;
  grid-template-columns: 250px 1fr;
  gap: 25px;
  padding: 25px;
}

.modal-body img {
  width: 100%;
  height: 340px;
  object-fit: cover;
  border-radius: 10px;
}

.modal-text { align-self: center; }

.modal-text h2 {
  font-family: Orbitron, sans-serif;
  font-size: 23px;
  margin-bottom: 12px;
}

.modal-text p {
  color: #bbb;
  font-size: 12px;
  line-height: 1.9;
  margin: 15px 0;
}

.close-modal {
  position: absolute;
  z-index: 5;
  right: 14px;
  top: 12px;
  background: #ffffff20;
  border: none;
  color: white;
  font-size: 23px;
  width: 35px;
  height: 35px;
  border-radius: 50%;
}

/* TRAILER */

.trailer-box {
  height: 430px;
  border-radius: 15px;
  background:
    linear-gradient(0deg,#080910cc,#08091044),
    url("https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?w=1400") center/cover;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.play-circle {
  border: 2px solid white;
  background: #e50935dd;
  color: white;
  width: 75px;
  height: 75px;
  border-radius: 50%;
  font-size: 27px;
  margin-bottom: 18px;
  transition: .3s;
}

.play-circle:hover { transform: scale(1.15); }

.trailer-box h2 {
  font-family: Orbitron, sans-serif;
  font-size: 30px;
}

.trailer-box p { color: #ccc; font-size: 12px; margin-top: 10px; }

/* EMPTY STATE */

.empty {
  grid-column: 1/-1;
  padding: 80px 20px;
  text-align: center;
  color: #aaa;
}

.empty div { font-size: 45px; margin-bottom: 15px; }

/* FOOTER */

footer {
  padding: 45px 6%;
  margin-top: 40px;
  background: #10121d;
  border-top: 1px solid #ffffff12;
}

.footer-content {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 25px;
}

footer p {
  color: #888;
  font-size: 11px;
  margin-top: 10px;
}

.footer-links {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  font-size: 12px;
  color: #bbb;
}

/* TOAST */

.toast {
  position: fixed;
  bottom: 25px;
  right: 25px;
  background: #202334;
  border: 1px solid #ffffff30;
  padding: 13px 22px;
  border-radius: 8px;
  z-index: 3000;
  transform: translateY(100px);
  opacity: 0;
  transition: .3s;
  font-size: 12px;
}

.toast.show {
  transform: translateY(0);
  opacity: 1;
}

/* RESPONSIVE */

@media(max-width:1050px) {
  .movie-grid { grid-template-columns: repeat(4,1fr); }
  .poster { height: 270px; }
  .nav-links { gap: 15px; }
}

@media(max-width:760px) {
  header { padding: 0 4%; }
  .menu-toggle { display: block; }
  .nav-links {
    display: none;
    position: absolute;
    top: 76px;
    left: 0;
    width: 100%;
    background: #11131f;
    padding: 22px;
    flex-direction: column;
    align-items: stretch;
  }
  .nav-links.open { display: flex; }
  .nav-links button { text-align: left; padding: 8px; }
  .header-right { gap: 7px; }
  .search-box { width: 130px; }
  .watch-nav { padding: 8px; }
  .movie-grid { grid-template-columns: repeat(2,minmax(0,1fr)); gap: 16px; }
  .poster { height: 250px; }
  .hero { min-height: 570px; padding: 50px 6%; }
  .hero h1 { font-size: 43px; }
  .category-grid { grid-template-columns: repeat(2,1fr); }
  .modal-body { grid-template-columns: 1fr; max-height: 85vh; overflow-y: auto; }
  .modal-body img { height: 230px; object-position: center 35%; }
  .section { padding: 35px 4%; }
}

@media(max-width:400px) {
  .logo { font-size: 19px; }
  .search-box { width: 105px; }
  .watch-nav { font-size: 10px; }
  .poster { height: 215px; }
}
</style>
</head>

<body>

<header>
  <a href="#home" class="logo">CINE<span>MAX</span></a>

  <nav class="nav-links" id="navLinks">
    <button class="active" data-page="home">HOME</button>
    <button data-page="movies">MOVIES</button>
    <button data-page="series">SERIES</button>
    <button data-page="genres">GENRES</button>
    <button data-page="trailers">TRAILERS</button>
  </nav>

  <div class="header-right">
    <div class="search-box">
      <span>⌕</span>
      <input type="search" id="searchInput" placeholder="Search movies...">
    </div>
    <button class="watch-nav" data-page="watchlist">♥ <span id="watchCount">0</span></button>
    <button class="menu-toggle" id="menuToggle">☰</button>
  </div>
</header>

<!-- HOME PAGE -->

<main>

<section class="page active" id="home">

  <div class="hero">
    <div class="hero-content">
      <div class="tag">✦ CINEMAX ORIGINAL EXPERIENCE</div>
      <h1>BEYOND<br><span>THE STARS</span></h1>

      <div class="meta">
        <span class="rating">★ 9.2 / 10</span>
        <span>2026</span>
        <span>SCI-FI</span>
        <span>2h 18m</span>
      </div>

      <p>
        Enter a world beyond imagination. Explore incredible cinematic
        adventures, legendary heroes and unforgettable stories.
      </p>

      <button class="btn btn-primary" onclick="openMovie(1)">▶ EXPLORE MOVIE</button>
      <button class="btn btn-secondary" onclick="goPage('movies')">EXPLORE ALL</button>
    </div>
  </div>

  <div class="section">
    <div class="section-heading">
      <h2>Trending <span>Now</span></h2>
      <small>POPULAR THIS WEEK</small>
    </div>
    <div class="movie-grid" id="trendingGrid"></div>
  </div>

  <div class="section">
    <div class="section-heading">
      <h2>Top <span>Rated</span></h2>
      <small>FAN FAVOURITES</small>
    </div>
    <div class="movie-grid" id="topGrid"></div>
  </div>

  <div class="section">
    <div class="section-heading">
      <h2>Explore <span>Categories</span></h2>
    </div>
    <div class="category-grid" id="homeCategories"></div>
  </div>
</section>

<!-- MOVIES PAGE -->

<section class="page" id="movies">
  <div class="page-title">
    <h1>EXPLORE MOVIES</h1>
    <p>Discover your next favourite cinematic experience.</p>
  </div>

  <div class="section">
    <div class="filters" id="movieFilters"></div>
    <div class="movie-grid" id="allMovies"></div>
  </div>
</section>

<!-- SERIES PAGE -->

<section class="page" id="series">
  <div class="page-title">
    <h1>WEB <span style="color:var(--red)">SERIES</span></h1>
    <p>Discover amazing episodic stories and adventures.</p>
  </div>

  <div class="section">
    <div class="movie-grid" id="seriesGrid"></div>
  </div>
</section>

<!-- GENRES PAGE -->

<section class="page" id="genres">
  <div class="page-title">
    <h1>EXPLORE GENRES</h1>
    <p>Choose a genre and discover your next movie.</p>
  </div>
  <div class="section">
    <div class="category-grid" id="genreGrid"></div>
    <br><br>
    <div class="section-heading">
      <h2>Selected <span>Movies</span></h2>
    </div>
    <div class="movie-grid" id="genreMovies"></div>
  </div>
</section>

<!-- TRAILERS PAGE -->

<section class="page" id="trailers">
  <div class="page-title">
    <h1>MOVIE <span style="color:var(--red)">TRAILERS</span></h1>
    <p>Explore cinematic previews and movie experiences.</p>
  </div>

  <div class="section">
    <div class="trailer-box">
      <button class="play-circle" onclick="showToast('Add your YouTube trailer URL to enable playback.')">▶</button>
      <h2>CINEMATIC UNIVERSE</h2>
      <p>Experience the next generation of cinema.</p>
    </div>
    <br><br>
    <div class="section-heading">
      <h2>Featured <span>Movies</span></h2>
    </div>
    <div class="movie-grid" id="trailerGrid"></div>
  </div>
</section>

<!-- WATCHLIST PAGE -->

<section class="page" id="watchlist">
  <div class="page-title">
    <h1>MY <span style="color:var(--red)">WATCHLIST</span></h1>
    <p>Your personal collection of favourite movies.</p>
  </div>
  <div class="section">
    <div class="movie-grid" id="watchGrid"></div>
  </div>
</section>

</main>

<!-- MOVIE DETAIL POPUP -->

<div class="modal" id="movieModal">
  <div class="modal-content">
    <button class="close-modal" onclick="closeModal()">×</button>
    <div class="modal-body">
      <img id="modalImage" src="" alt="Movie poster">
      <div class="modal-text">
        <div class="tag">CINEMAX FEATURED</div>
        <h2 id="modalTitle">MOVIE TITLE</h2>
        <div class="meta">
          <span class="rating" id="modalRating">★ 9.0</span>
          <span id="modalYear">2026</span>
          <span id="modalGenre">ACTION</span>
        </div>
        <p id="modalDescription"></p>
        <button class="btn btn-primary" id="modalSave">♥ ADD TO WATCHLIST</button>
        <button class="btn btn-secondary" onclick="closeModal()">CLOSE</button>
      </div>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<footer>
  <div class="footer-content">
    <div>
      <div class="logo">CINE<span>MAX</span></div>
      <p>Your ultimate destination for cinematic entertainment.</p>
      <p>Demo website. Movie information and images are illustrative.</p>
    </div>
    <div class="footer-links">
      <a href="#home">Home</a>
      <a href="#movies">Movies</a>
      <a href="#series">Series</a>
      <a href="#genres">Genres</a>
      <a href="#watchlist">Watchlist</a>
    </div>
  </div>
  <p style="text-align:center;margin-top:35px">
    © 2026 CINEMAX. Created with HTML, CSS & JavaScript.
  </p>
</footer>

<script>

/* MOVIE DATABASE */

const movies = [
  {
    id:1, title:"Interstellar", genre:"Sci-Fi",
    year:2024, rating:"9.2", type:"movie",
    image:"https://images.unsplash.com/photo-1534447677768-be436bb09401?w=600",
    description:"A breathtaking journey through space, time and the mysteries of the universe."
  },
  {
    id:2, title:"The Dark Knight", genre:"Action",
    year:2023, rating:"9.0", type:"movie",
    image:"https://images.unsplash.com/photo-1519608487953-e999c86e7455?w=600",
    description:"A dark cinematic adventure about courage, justice and extraordinary challenges."
  },
  {
    id:3, title:"Avatar World", genre:"Fantasy",
    year:2025, rating:"8.9", type:"movie",
    image:"https://images.unsplash.com/photo-1511497584788-876760111969?w=600",
    description:"Explore a visually stunning world filled with nature, mystery and adventure."
  },
  {
    id:4, title:"The Last Mission", genre:"Action",
    year:2025, rating:"8.7", type:"movie",
    image:"https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=600",
    description:"An unforgettable action adventure where every decision matters."
  },
  {
    id:5, title:"Lost Galaxy", genre:"Sci-Fi",
    year:2024, rating:"8.8", type:"movie",
    image:"https://images.unsplash.com/photo-1462331940025-496dfbfc7564?w=600",
    description:"A mysterious journey across distant galaxies and unknown civilizations."
  },
  {
    id:6, title:"Shadow Hunter", genre:"Thriller",
    year:2023, rating:"8.5", type:"movie",
    image:"https://images.unsplash.com/photo-1518709268805-4e9042af9f23?w=600",
    description:"A thrilling mystery filled with suspense and unexpected discoveries."
  },
  {
    id:7, title:"Kingdom Rise", genre:"Fantasy",
    year:2025, rating:"8.6", type:"movie",
    image:"https://images.unsplash.com/photo-1519681393784-d120267933ba?w=600",
    description:"A magical kingdom faces its greatest challenge in this fantasy adventure."
  },
  {
    id:8, title:"Deep Ocean", genre:"Adventure",
    year:2024, rating:"8.4", type:"movie",
    image:"https://images.unsplash.com/photo-1518837695005-2083093ee35b?w=600",
    description:"Discover the hidden mysteries of the world's deepest oceans."
  },
  {
    id:9, title:"Silent Night", genre:"Horror",
    year:2025, rating:"8.1", type:"movie",
    image:"https://images.unsplash.com/photo-1509248961158-e54f6934749c?w=600",
    description:"A suspenseful supernatural mystery in an isolated location."
  },
  {
    id:10, title:"Golden Future", genre:"Drama",
    year:2024, rating:"8.3", type:"movie",
    image:"https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=600",
    description:"A moving story about dreams, friendship and new beginnings."
  },
  {
    id:11, title:"Jungle Quest", genre:"Adventure",
    year:2025, rating:"8.6", type:"movie",
    image:"https://images.unsplash.com/photo-1448375240586-882707db888b?w=600",
    description:"An exciting expedition through a mysterious jungle."
  },
  {
    id:12, title:"Red Horizon", genre:"Thriller",
    year:2024, rating:"8.2", type:"movie",
    image:"https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=600",
    description:"A gripping story about survival and unexpected revelations."
  },
  {
    id:13, title:"Cosmic Legends", genre:"Sci-Fi",
    year:2025, rating:"9.1", type:"series",
    image:"https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=600",
    description:"A science fiction series exploring the unknown reaches of space."
  },
  {
    id:14, title:"Mystic Valley", genre:"Fantasy",
    year:2025, rating:"8.7", type:"series",
    image:"https://images.unsplash.com/photo-1473448912268-2022ce9509d8?w=600",
    description:"A fantasy series filled with magical landscapes and mysterious characters."
  },
  {
    id:15, title:"City Secrets", genre:"Thriller",
    year:2024, rating:"8.4", type:"series",
    image:"https://images.unsplash.com/photo-1519608487953-e999c86e7455?w=600",
    description:"A gripping city mystery told across multiple episodes."
  },
  {
    id:16, title:"Ocean Empire", genre:"Adventure",
    year:2025, rating:"8.9", type:"series",
    image:"https://images.unsplash.com/photo-1500375592092-40eb2168fd21?w=600",
    description:"A spectacular adventure into the unexplored ocean."
  }
];

const genres = [
  "Action","Sci-Fi","Fantasy","Adventure",
  "Thriller","Horror","Drama","Romance"
];

let selectedGenre = "All";
let currentMovie = null;

let watchlist = JSON.parse(localStorage.getItem("cinemaxWatchlist") || "[]");

/* NAVIGATION */

function goPage(page) {
  document.querySelectorAll(".page").forEach(p => p.classList.remove("active"));

  const target = document.getElementById(page);
  if (!target) return;

  target.classList.add("active");

  document.querySelectorAll(".nav-links button").forEach(btn => {
    btn.classList.toggle("active", btn.dataset.page === page);
  });

  document.getElementById("navLinks").classList.remove("open");

  if(page === "watchlist") renderWatchlist();

  window.scrollTo({top:0,behavior:"smooth"});
}

document.querySelectorAll("[data-page]").forEach(btn => {
  btn.addEventListener("click", () => goPage(btn.dataset.page));
});

function handleHash() {
  const page = location.hash.replace("#","") || "home";
  if(document.getElementById(page)) goPage(page);
}

window.addEventListener("hashchange", handleHash);

document.querySelectorAll(".nav-links button, .watch-nav").forEach(btn => {
  btn.addEventListener("click", () => {
    const page = btn.dataset.page;
    if(page) location.hash = page;
  });
});

document.getElementById("menuToggle").onclick = () => {
  document.getElementById("navLinks").classList.toggle("open");
};

/* MOVIE CARD DESIGN */

function movieCard(movie) {
  const saved = watchlist.includes(movie.id);

  return `
    <div class="movie-card">
      <div class="poster" onclick="openMovie(${movie.id})">
        <img src="${movie.image}" alt="${movie.title}" loading="lazy">
        <span class="poster-label">${movie.type === "series" ? "SERIES" : "FEATURED"}</span>
        <div class="poster-bottom">▶ VIEW DETAILS</div>
      </div>
      <button class="save-btn ${saved ? "saved" : ""}"
        onclick="toggleWatchlist(${movie.id},event)"
        aria-label="Toggle watchlist">
        ${saved ? "♥" : "＋"}
      </button>
      <div class="movie-info" onclick="openMovie(${movie.id})">
        <h3>${movie.title} <span class="rating">★ ${movie.rating}</span></h3>
        <p>${movie.year} • ${movie.genre}</p>
      </div>
    </div>
  `;
}

function renderMovies(target, list) {
  const element = document.getElementById(target);
  if(!element) return;

  if(list.length === 0) {
    element.innerHTML = `<div class="empty"><div>🎬</div><h3>No movies found</h3><p>Try another search or category.</p></div>`;
    return;
  }

  element.innerHTML = list.map(movieCard).join("");
}

/* HOME */

function renderHome() {
  renderMovies("trendingGrid", movies.slice(0,5));
  renderMovies("topGrid", [...movies].sort((a,b) => b.rating-a.rating).slice(0,5));

  document.getElementById("homeCategories").innerHTML =
    genres.slice(0,8).map((genre,index) => `
      <div class="category-card" onclick="selectGenre('${genre}')">
        <h3>${genre}</h3>
        <p>Explore ${genre} movies →</p>
      </div>
    `).join("");
}

/* ALL MOVIES */

function renderFilters() {
  document.getElementById("movieFilters").innerHTML =
    ["All",...genres].map(g => `
      <button class="filter-btn ${selectedGenre === g ? "active" : ""}"
        onclick="filterMovies('${g}')">${g}</button>
    `).join("");
}

function filterMovies(genre) {
  selectedGenre = genre;
  renderFilters();

  const list = genre === "All"
    ? movies.filter(m => m.type === "movie")
    : movies.filter(m => m.type === "movie" && m.genre === genre);

  renderMovies("allMovies", list);
}

function selectGenre(genre) {
  selectedGenre = genre;
  location.hash = "movies";
  filterMovies(genre);
}

/* SERIES */

function renderSeries() {
  renderMovies("seriesGrid", movies.filter(m => m.type === "series"));
}

/* GENRES */

function renderGenres() {
  document.getElementById("genreGrid").innerHTML =
    genres.map(g => `
      <div class="category-card" onclick="showGenreMovies('${g}')">
        <h3>${g}</h3>
        <p>Discover ${g} entertainment →</p>
      </div>
    `).join("");

  renderMovies("genreMovies", movies);
}

function showGenreMovies(genre) {
  const list = movies.filter(m => m.genre === genre);
  renderMovies("genreMovies", list);
  document.getElementById("genreMovies").scrollIntoView({behavior:"smooth"});
}

/* TRAILERS */

function renderTrailers() {
  renderMovies("trailerGrid", movies.slice(0,8));
}

/* WATCHLIST */

function saveWatchlist() {
  localStorage.setItem("cinemaxWatchlist", JSON.stringify(watchlist));
  document.getElementById("watchCount").textContent = watchlist.length;
}

function toggleWatchlist(id,event) {
  if(event) event.stopPropagation();

  if(watchlist.includes(id)) {
    watchlist = watchlist.filter(x => x !== id);
    showToast("Removed from your watchlist");
  } else {
    watchlist.push(id);
    showToast("Added to your watchlist ♥");
  }

  saveWatchlist();

  renderHome();
  filterMovies(selectedGenre);
  renderSeries();
  renderTrailers();
  renderGenres();

  if(document.getElementById("watchlist").classList.contains("active")) {
    renderWatchlist();
  }

  if(currentMovie && currentMovie.id === id) {
    updateModalSave();
  }
}

function renderWatchlist() {
  const list = movies.filter(m => watchlist.includes(m.id));
  renderMovies("watchGrid", list);
}

/* MOVIE DETAILS */

function openMovie(id) {
  const movie = movies.find(m => m.id === id);
  if(!movie) return;

  currentMovie = movie;

  document.getElementById("modalImage").src = movie.image;
  document.getElementById("modalTitle").textContent = movie.title;
  document.getElementById("modalRating").textContent = "★ " + movie.rating;
  document.getElementById("modalYear").textContent = movie.year;
  document.getElementById("modalGenre").textContent = movie.genre;
  document.getElementById("modalDescription").textContent = movie.description;

  updateModalSave();

  document.getElementById("movieModal").classList.add("show");
  document.body.style.overflow = "hidden";
}

function updateModalSave() {
  if(!currentMovie) return;

  const btn = document.getElementById("modalSave");
  const saved = watchlist.includes(currentMovie.id);

  btn.textContent = saved ? "♥ REMOVE FROM WATCHLIST" : "♥ ADD TO WATCHLIST";

  btn.onclick = () => toggleWatchlist(currentMovie.id);
}

function closeModal() {
  document.getElementById("movieModal").classList.remove("show");
  document.body.style.overflow = "";
}

document.getElementById("movieModal").addEventListener("click",e => {
  if(e.target.id === "movieModal") closeModal();
});

document.addEventListener("keydown",e => {
  if(e.key === "Escape") closeModal();
});

/* SEARCH */

document.getElementById("searchInput").addEventListener("input",function() {
  const value = this.value.toLowerCase().trim();

  if(!value) return;

  location.hash = "movies";

  const results = movies.filter(m =>
    m.title.toLowerCase().includes(value) ||
    m.genre.toLowerCase().includes(value) ||
    m.year.toString().includes(value)
  );

  selectedGenre = "All";
  renderFilters();
  renderMovies("allMovies", results);
});

/* TOAST */

let toastTimer;

function showToast(message) {
  const toast = document.getElementById("toast");
  toast.textContent = message;
  toast.classList.add("show");

  clearTimeout(toastTimer);

  toastTimer = setTimeout(() => {
    toast.classList.remove("show");
  },2500);
}

/* START WEBSITE */

function init() {
  saveWatchlist();
  renderHome();
  renderFilters();
  filterMovies("All");
  renderSeries();
  renderGenres();
  renderTrailers();

  const page = location.hash.replace("#","") || "home";
  goPage(document.getElementById(page) ? page : "home");
}

init();

</script>

</body>
</html>
