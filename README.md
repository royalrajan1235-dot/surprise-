# surprise-
this is the surprise gift for my friend 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Special Surprise for Minakshi ❤️</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Poppins:wght@300;400;500;600&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --gold: #e8c46b;
  --light-gold: #ffe9a6;
  --black: #080808;
}

body {
  background: var(--black);
  color: white;
  font-family: 'Poppins', sans-serif;
  min-height: 100vh;
  overflow-x: hidden;
}

#stars {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.star {
  position: absolute;
  background: var(--light-gold);
  border-radius: 50%;
  animation: twinkle 3s infinite alternate;
}

@keyframes twinkle {
  from { opacity: .15; transform: scale(.7); }
  to { opacity: .9; transform: scale(1.5); }
}

.music {
  position: fixed;
  top: 18px;
  right: 18px;
  z-index: 10;
  border: 1px solid #b99546;
  color: var(--gold);
  background: #17130c;
  padding: 10px 15px;
  border-radius: 25px;
  cursor: pointer;
}

.container {
  position: relative;
  z-index: 1;
  width: min(600px, 92%);
  min-height: 100vh;
  margin: auto;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 90px 12px 40px;
}

.screen {
  width: 100%;
  display: none;
  animation: appear 1s ease;
}

.screen.active {
  display: block;
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(25px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.eyebrow {
  color: var(--gold);
  letter-spacing: 4px;
  font-size: 11px;
  text-transform: uppercase;
  margin-bottom: 22px;
}

h1, h2 {
  font-family: 'Cormorant Garamond', serif;
  color: var(--light-gold);
  font-weight: 500;
}

h1 {
  font-size: clamp(42px, 10vw, 65px);
  line-height: 1.1;
}

h2 {
  font-size: clamp(34px, 8vw, 48px);
  margin-bottom: 20px;
}

p {
  color: #d2d0cb;
  font-size: 14px;
  line-height: 2;
  margin: 18px 0;
}

.gold {
  color: var(--gold);
}

button {
  font-family: 'Poppins', sans-serif;
}

.main-btn {
  margin-top: 28px;
  padding: 14px 28px;
  border: 0;
  border-radius: 30px;
  background: linear-gradient(120deg, #a87920, #ffe9a6, #b98b32);
  color: #171006;
  font-weight: 600;
  cursor: pointer;
  transition: .3s;
}

.main-btn:hover {
  transform: scale(1.06);
  box-shadow: 0 0 25px #c9a44870;
}

.secondary-btn {
  background: transparent;
  color: var(--gold);
  border: 1px solid #b99546;
  margin: 10px;
}

.gift {
  font-size: 105px;
  margin: 25px auto;
  cursor: pointer;
  display: inline-block;
  animation: bounce 1.8s infinite;
}

@keyframes bounce {
  50% { transform: translateY(-15px) rotate(4deg); }
}

.letter {
  border: 1px solid #b99546;
  background: linear-gradient(145deg, #17140e, #0c0b09);
  border-radius: 15px;
  padding: 28px 23px;
  margin-top: 25px;
  box-shadow: 0 0 30px #d1a74715;
}

.letter p {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px;
  line-height: 1.8;
}

.heart {
  font-size: 40px;
  color: var(--gold);
  animation: heartbeat 1.5s infinite;
  display: inline-block;
}

@keyframes heartbeat {
  50% { transform: scale(1.2); }
}

.choice {
  display: block;
  width: 100%;
  max-width: 340px;
  margin: 12px auto;
  padding: 13px;
  border: 1px solid #b99546;
  background: #17130c;
  color: var(--light-gold);
  border-radius: 25px;
  cursor: pointer;
}

.choice:hover {
  background: #443317;
}

#response {
  color: var(--gold);
  margin-top: 20px;
  min-height: 55px;
}

.footer {
  color: #777;
  font-size: 11px;
  margin-top: 35px;
}

#confetti {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 5;
}

.confetti-piece {
  position: absolute;
  top: -15px;
  animation: fall 4s linear forwards;
}

@keyframes fall {
  to {
    transform: translateY(110vh) rotate(720deg);
    opacity: 0;
  }
}
 

.photo-gallery {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
  margin: 30px auto;
}

.photo-gallery img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  border: 2px solid #d5ae56;
  border-radius: 12px;
  padding: 5px;
  background: #17130c;
  transition: .4s;
}

.photo-gallery img:hover {
  transform: scale(1.05) rotate(-2deg);
  box-shadow: 0 0 25px #d5ae5680;
}

.photo-gallery img:first-child {
  grid-column: span 2;
  height: 280px;
}


</style>
</head>

<body>

<div id="stars"></div>
<div id="confetti"></div>

<button class="music" onclick="toggleMusic()" id="musicBtn">
  ♫ Music: OFF
</button>

<!-- Add soft-instrumental.mp3 in this same folder -->
<audio id="music" loop>
  <source src="soft-instrumental.mp3" type="audio/mpeg">
</audio>

<main class="container">

<!-- SCREEN 1 -->
<section class="screen active" id="screen1">
  <div class="eyebrow">A little something for you</div>

  <h1>Hello,<br><span class="gold">Minakshi!</span></h1>

  <p>
    Before the new year begins,<br>
    I have prepared something special for you.
    <br><br>
    It's not an ordinary New Year wish.
    It's a little surprise from someone
    who is happy to know you.
  </p>

  <button class="main-btn" onclick="nextScreen(2)">
    Begin Your Surprise ✨
  </button>

  <div class="footer">Made with a little effort by Rajan</div>
</section>


<!-- SCREEN 2 -->
<section class="screen" id="screen2">

  <div class="eyebrow">Something is waiting for you</div>

  <h2>A Little Mystery 🎁</h2>

  <p>
    Sometimes the best surprises come
    in the smallest packages.
    <br><br>
    Are you curious to see what's inside?
  </p>

  <div class="gift" onclick="nextScreen('gallery')">🎁</div>

  <p class="gold">Tap the gift box to open it</p>

</section>

<!-- MINAKSHI PHOTO GALLERY -->

<section class="screen" id="gallery">

  <div class="eyebrow">A little photo collection</div>

  <h2>Beautiful Moments ✨</h2>

  <p>
    A little gallery for someone
    who deserves a special smile.
  </p>

  <div class="photo-gallery">

    <img src="minakshi1.jpg" alt="minakshi1 ">

    <img src="minakshi2.jpg" alt="minakshi2 ">

    <img src="minakshi3.jpg" alt="minakshi3 ">
    
    <img src="minakshi4.jpg" alt="minakshi4 ">
    
    <img src="minakshi5.jpg" alt="minakshi5 ">
   
    <img src="minakshi6.jpg" alt="minakshi6 ">

    <img src="minakshi7.jpg" alt="minakshi7 ">

  </div>

  <button class="main-btn" onclick="nextScreen(3)">
    Continue ❤️
  </button>

</section>


<!-- SCREEN 3 -->
<section class="screen" id="screen3">

  <div class="eyebrow">A few words from my heart</div>

  <h2>Dear Minakshi ❤️</h2>

  <div class="letter">

    <p>
      It's funny how life introduces us
      to new people unexpectedly.
      <br><br>

      We have known each other for only
      a few days, but I'm genuinely glad
      that we got connected.
      <br><br>

      I don't know what the future holds,
      but I hope our connection brings
      lots of happiness, laughter,
      trust and beautiful memories.
      <br><br>

      Some people bring new opportunities,
      some bring new smiles, and some
      make ordinary days a little more special.
      <br><br>

      I'm happy that I got the chance
      to know you.
    </p>

    <div class="heart">♥</div>

    <p class="gold">From Rajan</p>

  </div>

  <button class="main-btn" onclick="nextScreen(4)">
    There's Something More... ❤️
  </button>

</section>


<!-- SCREEN 4 -->
<section class="screen" id="screen4">

  <div class="eyebrow">One little honest thought</div>

  <h2>Something I Want To Tell You...</h2>

  <div class="letter">
    <p>
      Minakshi, I think you're someone
      I'd genuinely like to know better.
      <br><br>

      I have started developing a little
      special feeling for you.
      <br><br>

      I don't want to rush anything or
      make you uncomfortable.
      <br><br>

      I just wanted to be honest about
      what I feel.
    </p>
  </div>

  <button class="main-btn" onclick="nextScreen(5)">
    One Last Question ❤️
  </button>

</section>


<!-- SCREEN 5 -->
<section class="screen" id="screen5">

  <div class="eyebrow">No pressure, just honesty</div>

  <h2>Minakshi, Would You Like...</h2>

  <p>
    To give us a chance to know each other
    a little more, and see where this
    connection goes?
  </p>

  <button class="choice" onclick="answer(1)">
    ❤️ Yes, let's see where it goes
  </button>

  <button class="choice" onclick="answer(2)">
    😊 I need some time
  </button>

  <button class="choice" onclick="answer(3)">
    🤝 I'd prefer to stay friends
  </button>

  <p id="response"></p>

  <button class="main-btn" onclick="nextScreen(6)">
    Continue to New Year ✨
  </button>

</section>


<!-- SCREEN 6 -->
<section class="screen" id="screen6">

  <div class="eyebrow">A new chapter begins</div>

  <h1>Happy New Year<br><span class="gold">2027!</span></h1>

  <p>
    New year. New dreams. New memories.
    <br><br>

    I hope this year brings you
    happiness, confidence and success.
    <br><br>

    And hopefully, we will create
    something amazing together.
  </p>

  <div class="letter">
    <h2 style="font-size:35px">
      Friendship 🤝 Dreams
    </h2>

    <p>
      Here's to our new friendship,
      our future business partnership,
      crazy ideas and unforgettable memories.
    </p>

    <p class="gold">
      Wishing you the best, Minakshi!
    </p>
  </div>

  <div class="heart">♥</div>

  <p class="gold">With best wishes, Rajan</p>

</section>

</main>

<script>

// CREATE STARS
for (let i = 0; i < 100; i++) {
  const star = document.createElement("span");
  star.className = "star";
  star.style.left = Math.random() * 100 + "%";
  star.style.top = Math.random() * 100 + "%";
  star.style.width = (1 + Math.random() * 3) + "px";
  star.style.height = star.style.width;
  star.style.animationDelay = Math.random() * 3 + "s";
  document.getElementById("stars").appendChild(star);
}

// SCREEN NAVIGATION
function nextScreen(number) {
  document.querySelectorAll(".screen").forEach(screen => {
    screen.classList.remove("active");
  });

  document.getElementById(
    typeof number === "string" ? number : "screen" + number
  ).classList.add("active");

  window.scrollTo({top: 0, behavior: "smooth"});
}
// MUSIC
let musicPlaying = false;

async function toggleMusic() {
  const music = document.getElementById("music");
  const button = document.getElementById("musicBtn");

  if (!musicPlaying) {
    try {
      await music.play();
      musicPlaying = true;
      button.innerHTML = "♫ Music: ON";
    } catch (error) {
      button.innerHTML = "♫ Add music file";
      alert("Please add soft-instrumental.mp3 to the website folder.");
    }
  } else {
    music.pause();
    musicPlaying = false;
    button.innerHTML = "♫ Music: OFF";
  }
}

// ANSWER
function answer(choice) {

  const response = document.getElementById("response");

  if (choice === 1) {
    response.innerHTML =
      "That makes me smile! Let's take things slowly and enjoy knowing each other. ❤️";
  }

  if (choice === 2) {
    response.innerHTML =
      "Of course! Take all the time you need. No pressure at all. 😊";
  }

  if (choice === 3) {
    response.innerHTML =
      "I respect that completely. Your friendship matters too. 🤝";
  }
}

// CELEBRATION
function celebration() {

  const symbols = ["✨", "💛", "🎉", "♥", "✦"];

  for (let i = 0; i < 100; i++) {

    setTimeout(() => {

      const piece = document.createElement("span");

      piece.className = "confetti-piece";
      piece.innerHTML =
        symbols[Math.floor(Math.random() * symbols.length)];

      piece.style.left = Math.random() * 100 + "vw";
      piece.style.fontSize =
        (12 + Math.random() * 22) + "px";

      piece.style.animationDuration =
        (2 + Math.random() * 3) + "s";

      document.getElementById("confetti")
        .appendChild(piece);

      setTimeout(() => piece.remove(), 5000);

    }, i * 35);
  }
}

</script>

</body>
</html>
