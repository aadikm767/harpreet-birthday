# harpreet-birthday
# Wishing-you-happy-birthday

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Bhonduu 🐼</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
 <style>
    :root {
        --primary: #ff0080;
        --secondary: #7928ca;
        --accent: #00dfd8;
        --glass: rgba(255, 255, 255, 0.15);
    }

    body, html {
        margin: 0; padding: 0;
        min-height: 100vh;
        font-family: 'Poppins', sans-serif;
        /* Crazy Animated Background */
        background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
        background-size: 400% 400%;
        animation: gradientBG 15s ease infinite;
        color: white;
        overflow-x: hidden;
    }

    @keyframes gradientBG {
        0% { background-position: 0% 50%; }
        50% { background-position: 100% 50%; }
        100% { background-position: 0% 50%; }
    }

    /* Glassmorphism Container */
    .letter-container, .page {
        background: var(--glass);
        backdrop-filter: blur(15px);
        -webkit-backdrop-filter: blur(15px);
        border: 1px solid rgba(255, 255, 255, 0.2);
        border-radius: 25px;
        box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
    }

    /* Floating & Pulsing Panda Image */
    .bhondu-img { 
        width: 80%;
        max-width: 280px;
        border-radius: 50%; /* Circular for a modern look */
        border: 4px solid var(--accent);
        box-shadow: 0 0 20px var(--accent);
        animation: crazyPulse 3s infinite alternate;
    }

    @keyframes crazyPulse {
        0% { transform: scale(1) rotate(0deg); filter: hue-rotate(0deg); }
        100% { transform: scale(1.1) rotate(5deg); filter: hue-rotate(90deg); }
    }

    /* Cyberpunk Buttons */
    button {
        background: linear-gradient(45deg, var(--primary), var(--secondary));
        border: none;
        padding: 15px 40px;
        color: white;
        text-transform: uppercase;
        letter-spacing: 2px;
        font-weight: bold;
        border-radius: 50px;
        cursor: pointer;
        transition: 0.4s;
        box-shadow: 0 5px 15px rgba(0,0,0,0.3);
    }

    button:hover {
        letter-spacing: 5px;
        transform: translateY(-5px);
        box-shadow: 0 0 30px var(--primary);
    }

    /* Input Styling */
    input {
        background: rgba(255,255,255,0.1);
        border: 2px solid var(--accent);
        color: white;
        text-align: center;
    }

    /* Page Transitions */
    .active { 
        display: flex; 
        animation: slideIn 0.6s cubic-bezier(0.68, -0.55, 0.27, 1.55); 
    }

    @keyframes slideIn {
        from { transform: scale(0.5) rotate(15deg); opacity: 0; }
        to { transform: scale(1) rotate(0deg); opacity: 1; }
    }
</style>
</head>
<body>

    <audio id="bg-music" loop>
        <source src="https://www.image2url.com/r2/default/audio/1776595072381-84f4eea9-8bdd-4f8d-8d0d-b333df818616.wav" type="audio/mpeg">
    </audio>

    <div class="animation-overlay" id="anime"></div>

    <div class="page active" id="page1">
        <h1>For My Bhonduu... 🐼</h1>
        <img src="https://i.postimg.cc/DyvVSk8V/Whats-App-Image-2026-04-19-at-13-46-16.jpg" class="bhondu-img" alt="Bhondu">
        <div style="width: 100%;">
            <input type="password" id="pass" placeholder="Secret code is 'panda'...">
            <br>
            <button onclick="checkPassword()">Unlock My Heart 🔑</button>
        </div>
    </div>

    <div class="page" id="page2">
        <h1>Happy Birthday Pyaaari! 🎂</h1>
        <img src="https://i.postimg.cc/gcKQFS45/Whats-App-Image-2026-04-19-at-13-51-57.jpg" class="collage-img" alt="Collage">
        <button onclick="nextPage(3)">See More ❤️</button>
    </div>

    <div class="page" id="page3">
        <h1 id="gift-msg">You have a gift!</h1>
        <div class="gift-box" id="box" onclick="openGift()">🎁</div>
        <div id="gift-content" style="display:none;">
            <img src="https://i.postimg.cc/cHS9Pwnz/Whats-App-Image-2026-04-17-at-14-28-08.jpg" class="bhondu-img" alt="Surprise">
            <p style="font-size: 1.2rem; color: var(--dark-pink); font-weight: 600;">The cutest face in the world! ✨</p>
            <button onclick="nextPage(4)">Continue...</button>
        </div>
    </div>

    <div class="page" id="page4">
        <img src="https://i.postimg.cc/Y28ny4C0/Whats-App-Image-2026-04-17-at-14-29-00.jpg" class="bhondu-img" alt="Beauty">
        <div class="letter-container" style="border: none; background: none; box-shadow: none;">
            <p class="hindi-text">"आपका व्यक्तित्व उस अलौकिक आभा के समान है, जो बिना किसी श्रृंगार के भी मन को मुग्ध कर लेती है। आपकी सादगी ही आपका वास्तविक सौंदर्य है।"</p>
        </div>
        <button onclick="nextPage(5)">Finally, My Letter ✉️</button>
    </div>

    <div class="page" id="page5">
        <div class="letter-container">
            <p style="color: var(--dark-pink); font-size: 1.2rem;"><strong>Happy Birthday Bhonduuuu! 🥳</strong></p>
            <p>Tumhe pata hai na ki tum mere liye kitni special ho? Tum thodi si buddhu ho thodi si ziddi bhi 😝 lekin jaisi bhi ho... <strong>Bestest Ever</strong> ho!</p>
            <p>I promise ki main hamesha tumahre saath khada raunga, tumhari saari baate sunne ke liye aur tumhe har mushkil mein sambhalne ke liye. Bas aise hi hasti rehna, kyunki tumhari smile hi mera din banati hai.</p>
            <p>Stay the same, my favorite. ✨🥹🎈</p>
        </div>
        <button onclick="location.reload()">Replay the Magic 🔄</button>
    </div>

    <script>
        function checkPassword() {
            const p = document.getElementById('pass').value;
            const music = document.getElementById('bg-music'); // Get audio element

            if(p.toLowerCase() === "panda") {
                // Play music when the button is clicked
                music.play().catch(e => console.log("Audio play failed:", e));
                nextPage(2);
            } else {
                alert("Wrong password! Hint: It's a cute animal... panda 🐼");
            }
        }

        function nextPage(num) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            const next = document.getElementById('page' + num);
            next.classList.add('active');
            window.scrollTo(0, 0);
        }

        function openGift() {
            document.getElementById('box').style.display = 'none';
            document.getElementById('gift-msg').innerText = "Surprise for You!";
            document.getElementById('gift-content').style.display = 'block';
        }

        function createEmoji() {
            const emojis = ['❤️', '🐼', '💖', '✨', '🌸', '🐾'];
            const e = document.createElement('div');
            e.innerHTML = emojis[Math.floor(Math.random() * emojis.length)];
            e.style.position = 'fixed';
            e.style.left = Math.random() * 100 + 'vw';
            e.style.top = '110vh';
            e.style.fontSize = Math.random() * 20 + 15 + 'px';
            e.style.opacity = '0.8';
            e.style.transition = 'transform 6s linear, opacity 6s';
            e.style.zIndex = '100';
            document.getElementById('anime').appendChild(e);

            setTimeout(() => {
                e.style.transform = `translateY(-125vh) rotate(${Math.random() * 360}deg)`;
                e.style.opacity = '0';
            }, 100);

            setTimeout(() => e.remove(), 6500);
        }
        setInterval(createEmoji, 500);
    </script>
</body>
</html>
