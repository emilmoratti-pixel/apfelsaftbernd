<!DOCTYPE html>

<html lang="de">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Emil1608 | Gaming & Twitch</title>

<style>

:root {

  --bg: #0d0815;

  --panel: #181027;

  --purple: #a855f7;

  --pink: #d946ef;

  --text: #f7f1ff;

  --muted: #b9a9ca;

}

* {

  box-sizing: border-box;

}

html {

  scroll-behavior: smooth;

}

body {

  margin: 0;

  background: radial-gradient(

    ellipse at 50% 0%,

    #32124f 0%,

    #160d24 38%,

    var(--bg) 75%

  );

  color: var(--text);

  font-family: Inter, Segoe UI, Arial, sans-serif;

  overflow-x: hidden;

}

body:before {

  content: "";

  position: fixed;

  inset: 0;

  pointer-events: none;

  opacity: .22;

  background-image:

    linear-gradient(#ffffff08 1px, transparent 1px),

    linear-gradient(90deg, #ffffff08 1px, transparent 1px);

  background-size: 42px 42px;

}

nav {

  position: sticky;

  top: 0;

  z-index: 5;

  display: flex;

  justify-content: space-between;

  align-items: center;

  padding: 17px clamp(20px, 7vw, 100px);

  background: #10091ddd;

  backdrop-filter: blur(14px);

  border-bottom: 1px solid #ffffff12;

}

.logo {

  font-weight: 900;

  letter-spacing: 1px;

}

.logo span {

  color: var(--purple);

}

nav a {

  color: var(--muted);

  text-decoration: none;

  font-size: 14px;

  margin-left: 22px;

}

nav a:hover {

  color: white;

}

main {

  width: min(1080px, 90%);

  margin: auto;

}

.hero {

  min-height: 690px;

  display: grid;

  grid-template-columns: 1.05fr .95fr;

  align-items: center;

  gap: 35px;

  padding: 70px 0 80px;

}

.eyebrow {

  display: inline-flex;

  align-items: center;

  gap: 9px;

  padding: 8px 13px;

  border: 1px solid #a855f766;

  border-radius: 30px;

  background: #a855f718;

  color: #dfbaff;

  font-size: 12px;

  letter-spacing: 1.6px;

  text-transform: uppercase;

}

.dot {

  width: 8px;

  height: 8px;

  border-radius: 50%;

  background: #a855f7;

  box-shadow: 0 0 13px #a855f7;

}

h1 {

  font-size: clamp(48px, 7vw, 82px);

  line-height: .98;

  margin: 24px 0 18px;

  letter-spacing: -3px;

}

h1 span {

  color: var(--purple);

  text-shadow: 0 0 30px #a855f766;

}

.lead {

  font-size: 18px;

  line-height: 1.7;

  color: var(--muted);

  max-width: 510px;

}

.actions {

  display: flex;

  flex-wrap: wrap;

  gap: 13px;

  margin-top: 30px;

}

.btn {

  display: inline-block;

  padding: 14px 21px;

  border-radius: 12px;

  text-decoration: none;

  font-weight: 800;

  transition: .2s;

}

.primary {

  background: linear-gradient(110deg, #9333ea, #c026d3);

  color: white;

  box-shadow: 0 8px 28px #a855f744;

}

.secondary {

  border: 1px solid #ffffff2c;

  color: white;

  background: #ffffff08;

}

.btn:hover {

  transform: translateY(-3px);

  filter: brightness(1.12);

}

.avatar-wrap {

  position: relative;

  display: grid;

  place-items: center;

  min-height: 430px;

}

.glow {

  position: absolute;

  width: 330px;

  height: 330px;

  background: #a855f7;

  filter: blur(100px);

  opacity: .28;

  border-radius: 50%;

}

.avatar-card {

  position: relative;

  width: min(100%, 390px);

  padding: 22px;

  border: 1px solid #c084fc55;

  border-radius: 28px;

  background: linear-gradient(145deg, #28143e, #130d20);

  box-shadow: 0 25px 80px #0008, 0 0 45px #a855f722;

  transform: rotate(2deg);

}

.avatar-card svg {

  display: block;

  width: 100%;

  height: auto;

  filter: drop-shadow(0 12px 20px #0008);

}

.avatar-caption {

  text-align: center;

  margin-top: 12px;

  color: #d9b8ff;

  font-size: 13px;

  letter-spacing: 2px;

  font-weight: 800;

}

section {

  padding: 65px 0;

}

.section-tag {

  color: #c084fc;

  font-size: 12px;

  font-weight: 900;

  letter-spacing: 2.5px;

  text-transform: uppercase;

}

h2 {

  font-size: clamp(30px, 5vw, 46px);

  margin: 12px 0 14px;

  letter-spacing: -1.5px;

}

.section-intro {

  color: var(--muted);

  line-height: 1.7;

  max-width: 650px;

}

.grid {

  display: grid;

  grid-template-columns: repeat(3, 1fr);

  gap: 17px;

  margin-top: 30px;

}

.card {

  padding: 24px;

  border: 1px solid #ffffff14;

  border-radius: 18px;

  background: linear-gradient(145deg, #211431, #140e1e);

  transition: .22s;

}

.card:hover {

  transform: translateY(-5px);

  border-color: #a855f777;

  box-shadow: 0 12px 35px #0005;

}

.game-icon {

  font-size: 31px;

}

.card h3 {

  margin: 15px 0 8px;

}

.card p {

  margin: 0;

  color: var(--muted);

  line-height: 1.6;

  font-size: 14px;

}

.twitch {

  margin: 25px 0 70px;

  padding: 35px;

  border-radius: 24px;

  border: 1px solid #b66cff66;

  background: linear-gradient(110deg, #351653, #1c102a 70%);

  display: flex;

  justify-content: space-between;

  align-items: center;

  gap: 20px;

}

.twitch p {

  margin: 7px 0 0;

  color: #d3c1e3;

}

.twitch h2 {

  margin: 0;

}

footer {

  border-top: 1px solid #ffffff16;

  text-align: center;

  padding: 28px 15px;

  color: #8f7da2;

  font-size: 13px;

}

@media(max-width:760px) {

  nav {

    padding: 15px 5%;

  }

  nav a {

    margin-left: 12px;

    font-size: 12px;

  }

  .hero {

    grid-template-columns: 1fr;

    padding-top: 55px;

    gap: 10px;

  }

  .avatar-wrap {

    min-height: 350px;

  }

  .avatar-card {

    width: min(85%, 340px);

  }

  .grid {

    grid-template-columns: 1fr;

  }

  .twitch {

    align-items: flex-start;

    flex-direction: column;

  }

  .lead {

    font-size: 16px;

  }

}

</style>

</head>

<body>

<nav>

  <div class="logo">EMIL<span>1608</span></div>

  <div>

    <a href="#about">Über mich</a>

    <a href="#games">Games</a>

    <a href="#twitch">Twitch</a>

  </div>

</nav>

<main>

<section class="hero" id="top">

  <div>

    <div class="eyebrow">

      <span class="dot"></span>

      GAMING • STREAMING • FUN

    </div>

    <h1>

      Hey, ich bin<br>

      <span>Emil1608</span>

    </h1>

    <p class="lead">

      Willkommen auf meiner Gaming-Seite!

      Hier dreht sich alles um Games, coole Momente

      und jede Menge Spaß. Schau dich um und finde

      heraus, was ich zocke.

    </p>

    <div class="actions">

      <a class="btn primary"

      href="https://www.twitch.tv/apfelsaftbernd"

      target="_blank">

        ▶ Mein Twitch

      </a>

      <a class="btn secondary" href="#games">

        Meine Games ↓

      </a>

    </div>

  </div>

  <div class="avatar-wrap">

    <div class="glow"></div>

    <div class="avatar-card">

      <!-- Minecraft Patrick Pixel-Figur -->

      <svg viewBox="0 0 320 360">

        <defs>

          <linearGradient id="bg" x2="0" y2="1">

            <stop stop-color="#4c1d75"/>

            <stop offset="1" stop-color="#21102f"/>

          </linearGradient>

        </defs>

        <rect x="12" y="12" width="296" height="336"

        rx="18" fill="url(#bg)"/>

        <g opacity=".25" fill="#e9d5ff">

          <rect x="35" y="45" width="8" height="8"/>

          <rect x="270" y="70" width="7" height="7"/>

          <rect x="55" y="270" width="6" height="6"/>

          <rect x="252" y="285" width="9" height="9"/>

        </g>

        <rect x="91" y="58" width="138" height="112"

        fill="#f58aa8"/>

        <rect x="78" y="82" width="13" height="66"

        fill="#f58aa8"/>

        <rect x="229" y="82" width="13" height="66"

        fill="#f58aa8"/>

        <rect x="111" y="78" width="22" height="28"

        fill="#fff5df"/>

        <rect x="187" y="78" width="22" height="28"

        fill="#fff5df"/>

        <rect x="119" y="88" width="10" height="14"

        fill="#5b3b76"/>

        <rect x="195" y="88" width="10" height="14"

        fill="#5b3b76"/>

        <rect x="143" y="122" width="35" height="8"

        fill="#9d315d"/>

        <rect x="120" y="170" width="80" height="16"

        fill="#e66f95"/>

        <rect x="91" y="186" width="138" height="72"

        fill="#70b85b"/>

        <rect x="91" y="186" width="138" height="13"

        fill="#4d9144"/>

        <rect x="110" y="213" width="18" height="15"

        fill="#d9a83d"/>

        <rect x="189" y="233" width="19" height="15"

        fill="#d9a83d"/>

        <rect x="105" y="258" width="42" height="48"

        fill="#f58aa8"/>

        <rect x="173" y="258" width="42" height="48"

        fill="#f58aa8"/>

        <rect x="96" y="302" width="58" height="18"

        fill="#f3d9e3"/>

        <rect x="166" y="302" width="58" height="18"

        fill="#f3d9e3"/>

        <rect x="86" y="320" width="78" height="12"

        fill="#fff"/>

        <rect x="156" y="320" width="78" height="12"

        fill="#fff"/>

        <rect x="59" y="185" width="32" height="73"

        fill="#f58aa8"/>

        <rect x="229" y="185" width="32" height="73"

        fill="#f58aa8"/>

        <rect x="59" y="246" width="32" height="18"

        fill="#e66f95"/>

        <rect x="229" y="246" width="32" height="18"

        fill="#e66f95"/>

        <path d="M160 35l8 13 15 2-11 10 3 15-15-8-14 8 3-15-11-10 15-2z"

        fill="#e9c5ff"/>

      </svg>

      <div class="avatar-caption">

        PIXEL PLAYER • EMIL1608

      </div>

    </div>

  </div>

</section>

<section id="about">

  <div class="section-tag">01 / ÜBER MICH</div>

  <h2>Games, Spaß & gute Laune.</h2>

  <p class="section-intro">

    Ich spiele viele verschiedene Spiele –

    mal kreativ, mal chaotisch und manchmal

    einfach komplett verrückt. Es gibt immer

    etwas Neues auszuprobieren. Das Wichtigste:

    gemeinsam Spaß haben!

  </p>

</section>

<section id="games">

  <div class="section-tag">02 / WAS ICH SPIELE</div>

  <h2>Meine Games</h2>

  <p class="section-intro">

    Diese Spiele gehören zu meinen Favoriten.

    Und das ist noch lange nicht alles –

    ich spiele auch viele weitere Games!

  </p>

  <div class="grid">

    <article class="card">

      <div class="game-icon">⛏️</div>

      <h3>Minecraft</h3>

      <p>

        Welten bauen, Abenteuer erleben

        und zusammen jede Menge entdecken.

      </p>

    </article>

    <article class="card">

      <div class="game-icon">🚀</div>

      <h3>Among Us</h3>

      <p>

        Verdächtige finden, Aufgaben erledigen

        und herausfinden, wem man trauen kann.

      </p>

    </article>

    <article class="card">

      <div class="game-icon">🎨</div>

      <h3>Gartic Phone</h3>

      <p>

        Zeichnen, raten und über die

        verrücktesten Ergebnisse lachen.

      </p>

    </article>

    <article class="card">

      <div class="game-icon">🎮</div>

      <h3>Und vieles mehr</h3>

      <p>

        Ich probiere gerne neue Spiele aus.

        Langweilig wird es also nicht!

      </p>

    </article>

    <article class="card">

      <div class="game-icon">👾</div>

      <h3>Gemeinsam zocken</h3>

      <p>

        Am besten sind Games, bei denen man

        zusammen spielen und Spaß haben kann.

      </p>

    </article>

    <article class="card">

      <div class="game-icon">✨</div>

      <h3>Neue Abenteuer</h3>

      <p>

        Immer offen für neue Spiele,

        lustige Runden und besondere

        Gaming-Momente.

      </p>

    </article>

  </div>

</section>

<section id="twitch">

  <div class="twitch">

    <div>

      <div class="section-tag">03 / FINDE MICH LIVE</div>

      <h2>Ab auf Twitch!</h2>

      <p>

        Schau vorbei auf twitch.tv/apfelsaftbernd

      </p>

    </div>

    <a class="btn primary"

    href="https://www.twitch.tv/apfelsaftbernd"

    target="_blank">

      Twitch öffnen ↗

    </a>

  </div>

</section>

</main>

<footer>

  © 2026 Emil1608 · Mit 💜 für Gaming gemacht

</footer>

</body>

</html>
