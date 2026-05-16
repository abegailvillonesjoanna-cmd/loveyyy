<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>For My Loveyy ❤</title>

<!-- Google Font -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&family=Great+Vibes&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Poppins',sans-serif;
    background: linear-gradient(135deg,#ffb6c1,#ffc0cb,#ffe4e1);
    overflow-x:hidden;
    min-height:100vh;
    color:white;
}

/* Floating Hearts */
.hearts span{
    position:absolute;
    bottom:-50px;
    color:rgba(255,255,255,0.7);
    animation:float 10s linear infinite;
    font-size:20px;
}

@keyframes float{
    0%{
        transform:translateY(0) rotate(0deg);
        opacity:0;
    }
    30%{
        opacity:1;
    }
    100%{
        transform:translateY(-110vh) rotate(360deg);
        opacity:0;
    }
}

/* PASSWORD SCREEN */
#lockScreen{
    position:fixed;
    inset:0;
    background:linear-gradient(135deg,#ff5f9e,#ff85b3);
    display:flex;
    justify-content:center;
    align-items:center;
    z-index:999;
}

.lock-box{
    background:rgba(255,255,255,0.15);
    padding:40px;
    border-radius:25px;
    backdrop-filter:blur(10px);
    text-align:center;
    box-shadow:0 0 25px rgba(0,0,0,0.2);
    width:320px;
}

.lock-box h1{
    font-family:'Great Vibes',cursive;
    font-size:50px;
    margin-bottom:10px;
}

.lock-box p{
    margin-bottom:20px;
}

.lock-box input{
    width:100%;
    padding:12px;
    border:none;
    border-radius:12px;
    outline:none;
    margin-bottom:15px;
    text-align:center;
    font-size:16px;
}

.lock-box button{
    background:white;
    color:#ff4f8b;
    border:none;
    padding:12px 25px;
    border-radius:12px;
    cursor:pointer;
    font-weight:bold;
    transition:0.3s;
}

.lock-box button:hover{
    transform:scale(1.05);
}

/* MAIN CONTENT */
.container{
    display:none;
    padding:40px 20px;
    text-align:center;
}

.title{
    font-family:'Great Vibes',cursive;
    font-size:70px;
    margin-bottom:20px;
    text-shadow:0 0 15px rgba(255,255,255,0.5);
}

/* PUZZLE PHOTO */
.puzzle{
    width:320px;
    height:320px;
    margin:30px auto;
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:8px;
}

.piece{
    background-image:url('https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2?q=80&w=1200&auto=format&fit=crop');
    background-size:320px 320px;
    border:3px solid rgba(255,255,255,0.5);
    border-radius:15px;
    transition:0.4s;
}

.piece:hover{
    transform:scale(1.05) rotate(2deg);
}

.p1{ background-position:0 0; }
.p2{ background-position:-160px 0; }
.p3{ background-position:0 -160px; }
.p4{ background-position:-160px -160px; }

/* LETTER */
.letter{
    max-width:850px;
    margin:auto;
    background:rgba(255,255,255,0.15);
    padding:40px;
    border-radius:25px;
    backdrop-filter:blur(10px);
    line-height:2;
    font-size:18px;
    box-shadow:0 0 25px rgba(0,0,0,0.15);
}

.letter h2{
    font-family:'Great Vibes',cursive;
    font-size:55px;
    margin-bottom:20px;
}

.footer{
    margin-top:30px;
    font-size:20px;
    font-weight:600;
}

/* MUSIC BUTTON */
.music-btn{
    margin-top:25px;
    background:white;
    color:#ff4f8b;
    border:none;
    padding:12px 25px;
    border-radius:15px;
    cursor:pointer;
    font-weight:bold;
    transition:0.3s;
}

.music-btn:hover{
    transform:scale(1.08);
}

/* Responsive */
@media(max-width:600px){

    .title{
        font-size:50px;
    }

    .letter{
        padding:25px;
        font-size:16px;
    }

    .puzzle{
        width:260px;
        height:260px;
    }

    .piece{
        background-size:260px 260px;
    }

    .p2{ background-position:-130px 0; }
    .p3{ background-position:0 -130px; }
    .p4{ background-position:-130px -130px; }
}
</style>
</head>

<body>

<!-- Floating Hearts -->
<div class="hearts">
    <span style="left:10%; animation-delay:0s;">❤</span>
    <span style="left:20%; animation-delay:2s;">💕</span>
    <span style="left:35%; animation-delay:4s;">❤</span>
    <span style="left:50%; animation-delay:1s;">💖</span>
    <span style="left:65%; animation-delay:5s;">❤</span>
    <span style="left:80%; animation-delay:3s;">💕</span>
</div>

<!-- PASSWORD SCREEN -->
<div id="lockScreen">
    <div class="lock-box">
        <h1>Hi Loveyy ❤</h1>
        <p>Enter our secret password ✨</p>

        <input type="password" id="password" placeholder="Enter Password">

        <button onclick="checkPassword()">Unlock ❤</button>
    </div>
</div>

<!-- MAIN CONTENT -->
<div class="container" id="mainContent">

    <div class="title">Complete The Puzzle First ❤</div>

    <!-- PUZZLE GAME -->
    <div class="puzzle" id="puzzleGame">
        <div class="piece p1" draggable="true"></div>
        <div class="piece p2" draggable="true"></div>
        <div class="piece p3" draggable="true"></div>
        <div class="piece p4" draggable="true"></div>
    </div>

    <p style="margin-top:15px; font-size:18px;">
        Arrange the puzzle correctly to unlock the letter 💕
    </p>

    <!-- LOVE LETTER -->
    <div class="letter">
        <h2>Dear Loveyy ❤</h2>

        <p>
        Ga try ko ug html unta sakto ni unta pd ma appreciate nimo kay kung dili ako ni e delete HAHAHAHA.
        Bitaw uyyy, unsaon man nako ni pag say kasi I'm not really good with words,
        pero gusto lang jud nako iingon nga sorry sa tanan.
        </p>

        <p>
        Kanang masuko ko ug kalit na walay reason usahay, pero kabalo ka?
        I really care about you so much.
        Last night kato nananghid ka sa akoa,
        I realized how much I truly love and value you.
        </p>

        <p>
        Maybe lahi lang akong love language nga usahay lisod sabton,
        pero please know nga genuine tanan ako ge pakita sa imo.
        I didn’t even ask kung kinsa imong kauban,
        kay I trust you with all my heart.
        </p>

        <p>
        Every second with you feels special,
        and every memory we create becomes my favorite treasure.
        Thank you for loving me,
        understanding me,
        and staying beside me always.
        </p>

        <p>
        No matter what happens,
        I promise to always care for you,
        support you,
        and choose you every single day.
        </p>

        <p>
        You are the most beautiful chapter of my life,
        and I never want our story to end.
        </p>

        <div class="footer">
            I LOVE YOU SO MUCHHHHH ❤ <br>
            MWAAAAA I ALWAYS CARE BABYYY 💕
        </div>

        <button class="music-btn" onclick="toggleMusic()">
            ▶ Play Our Song
        </button>

    </div>
</div>

<!-- MUSIC -->
<audio id="bgMusic" loop>
    <source src="mymusic.mp3" type="audio/mp3">
</audio>

<script>
// CHANGE THIS PASSWORD
const secretPassword = "joseph";

function checkPassword(){
    const input = document.getElementById("password").value;

    if(input === secretPassword){
        document.getElementById("lockScreen").style.display = "none";
        document.getElementById("mainContent").style.display = "block";
    }else{
        alert("Wrong password babyyy 😭");
    }
}

// MUSIC
const music = document.getElementById("bgMusic");
let playing = false;

function toggleMusic(){
    if(!playing){
        music.play();
        playing = true;
        document.querySelector(".music-btn").innerHTML = "⏸ Pause Music";
    }else{
        music.pause();
        playing = false;
        document.querySelector(".music-btn").innerHTML = "▶ Play Our Song";
    }
}
</script>

</body>
</html>
