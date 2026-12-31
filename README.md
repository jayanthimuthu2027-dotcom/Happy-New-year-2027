
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy New Year 2027 🎉</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(180deg, #050014, #170044, #30005c);
    color: white;
    min-height: 100vh;
    overflow-x: hidden;
    text-align: center;
}

.stars {
    position: fixed;
    inset: 0;
    pointer-events: none;
}

.star {
    position: absolute;
    width: 3px;
    height: 3px;
    background: white;
    border-radius: 50%;
    animation: twinkle 2s infinite alternate;
}

@keyframes twinkle {
    from { opacity: 0.2; }
    to { opacity: 1; }
}

.container {
    position: relative;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 25px;
}

.subtitle {
    color: #d5bfff;
    letter-spacing: 4px;
    font-size: 14px;
}

h1 {
    font-size: clamp(35px, 8vw, 65px);
    margin-top: 20px;
    text-shadow: 0 0 20px #ff55ee;
}

.year {
    font-size: clamp(75px, 18vw, 140px);
    font-weight: 900;
    background: linear-gradient(90deg, #ffe88a, #ff7ce5, #7deaff);
    color: transparent;
    background-clip: text;
    animation: glow 2s infinite alternate;
}

@keyframes glow {
    from { filter: drop-shadow(0 0 10px #ff7ce5); }
    to { filter: drop-shadow(0 0 35px #ffe88a); }
}

.message {
    font-size: 18px;
    line-height: 1.8;
    color: #e8dfff;
    margin: 20px 0;
}

button {
    border: none;
    padding: 16px 28px;
    border-radius: 50px;
    background: linear-gradient(90deg, #ff42bd, #8754ff);
    color: white;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 0 25px #c75aff;
    margin-top: 20px;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.08);
}

#wish {
    display: none;
    margin-top: 30px;
    animation: reveal 1s ease;
}

#wish h2 {
    color: #ffe68b;
    font-size: 30px;
    margin-bottom: 20px;
}

@keyframes reveal {
    from {
        opacity: 0;
        transform: translateY(40px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.confetti {
    position: fixed;
    top: -20px;
    width: 10px;
    height: 15px;
    animation: fall 5s linear forwards;
    pointer-events: none;
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(720deg);
    }
}

footer {
    margin-top: 40px;
    font-size: 12px;
    color: #b9a8e8;
}
</style>
</head>

<body>

<div class="stars" id="stars"></div>

<div class="container">

    <p class="subtitle">A NEW BEGINNING • A NEW DREAM</p>

    <h1>HAPPY NEW YEAR</h1>

    <div class="year">2027</div>

    <p class="message">
        A brand new year is waiting for you!<br>
        New hopes, new dreams, new happiness<br>
        and beautiful memories ahead. ✨
    </p>

    <button onclick="showWish()">
        🎁 CLICK FOR YOUR SURPRISE
    </button>

    <div id="wish">

        <h2>🎉 Happy New Year 2027! 🎉</h2>

        <p class="message">
            May this New Year bring you<br>
            endless happiness, peaceful moments,<br>
            success in everything you do,<br>
            and love that fills your heart. ❤️<br><br>

            Forget the worries of yesterday.<br>
            Welcome the beautiful possibilities of tomorrow.<br><br>

            Keep smiling. Keep shining.<br>
            Have an amazing year ahead! 💖
        </p>

        <button onclick="shareWish()">
            📲 SHARE THIS WISH
        </button>

    </div>

    <footer>
        Made with ❤️ to spread happiness
    </footer>

</div>

<script>

// Create beautiful stars
for (let i = 0; i < 120; i++) {
    let star = document.createElement("div");
    star.className = "star";

    star.style.left = Math.random() * 100 + "%";
    star.style.top = Math.random() * 100 + "%";
    star.style.animationDelay = Math.random() * 3 + "s";

    document.getElementById("stars").appendChild(star);
}

// Confetti animation
function createConfetti() {

    let colors = [
        "#ff4fca",
        "#ffe66d",
        "#65eaff",
        "#9d72ff",
        "#7dffb3"
    ];

    for (let i = 0; i < 150; i++) {

        let piece = document.createElement("div");
        piece.className = "confetti";

        piece.style.left = Math.random() * 100 + "vw";

        piece.style.background =
            colors[Math.floor(Math.random() * colors.length)];

        piece.style.animationDuration =
            (3 + Math.random() * 5) + "s";

        document.body.appendChild(piece);

        setTimeout(() => piece.remove(), 8000);
    }
}

// Surprise button
function showWish() {

    document.getElementById("wish").style.display = "block";

    createConfetti();

}

// WhatsApp share
function shareWish() {

    let message =
        "🎉 Happy New Year 2027! 🎉\n\n" +
        "May this year bring you endless happiness, " +
        "love, success and beautiful memories! ❤️\n\n" +
        "Have an amazing year ahead! ✨\n\n" +
        window.location.href;

    let url =
        "https://wa.me/?text=" + encodeURIComponent(message);

    window.open(url, "_blank");

}

</script>

</body>
</html>
