# Nevil-Bdayy
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Bhalu ❤️</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Segoe UI',sans-serif;
}

body{
background:linear-gradient(135deg,#ffdde1,#ee9ca7);
overflow-x:hidden;
color:white;
text-align:center;
}

.section{
min-height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
padding:30px;
}

.hidden{
display:none;
}

button{
padding:15px 30px;
border:none;
border-radius:30px;
font-size:18px;
cursor:pointer;
margin-top:20px;
background:white;
color:#ff5e88;
font-weight:bold;
}

.card{
max-width:850px;
background:rgba(255,255,255,0.15);
backdrop-filter:blur(10px);
padding:30px;
border-radius:25px;
line-height:1.9;
}

h1{
font-size:3rem;
margin-bottom:20px;
}

h2{
margin-bottom:20px;
}

.heart{
position:fixed;
font-size:20px;
animation:float 6s linear infinite;
z-index:-1;
}

@keyframes float{
from{
transform:translateY(100vh);
opacity:1;
}
to{
transform:translateY(-100px);
opacity:0;
}
}

.envelope{
font-size:120px;
cursor:pointer;
transition:0.4s;
}

.envelope:hover{
transform:scale(1.1);
}

.firework{
position:fixed;
font-size:25px;
animation:boom 2s linear forwards;
}

@keyframes boom{
0%{
transform:scale(0);
opacity:1;
}
100%{
transform:scale(4);
opacity:0;
}
}
</style>
</head>

<body>

<div class="section" id="page1">
<div class="envelope" onclick="openLetter()">💌</div>
<h2>Hey Bhalu 🐻❤️</h2>
<p>Someone has a special surprise for you...</p>
<p>Tap the envelope ✨</p>
</div>

<div class="section hidden" id="page2">
<div class="card">
<h1>🎂 Happy Birthday Bhalu ❤️</h1>

<p>
Today is all about celebrating the amazing person you are.
</p>

<p>
May your day be filled with happiness,
laughter, good food, and everything that makes you smile.
</p>

<button onclick="nextPage(3)">Continue ➜</button>
</div>
</div>

<div class="section hidden" id="page3">
<div class="card">
<h1>🌷 Why You're Special</h1>

<p>❤️ You're calm when life gets messy.</p>
<p>❤️ You're ambitious and work hard for your dreams.</p>
<p>❤️ You understand me without judging me.</p>
<p>❤️ You never pressure me and always respect my situation.</p>
<p>❤️ You make ordinary conversations feel special.</p>
<p>❤️ And even when you're being a little khadus, you're still the cutest. 🤭</p>

<button onclick="nextPage(4)">Continue ➜</button>
</div>
</div>

<div class="section hidden" id="page4">
<div class="card">
<h1>💕 A Note From Me</h1>

<p>
Dear Bhalu,
</p>

<p>
I don't know if you realize how much you've come to mean to me.
</p>

<p>
There are days when I randomly remember our conversations and smile.
There are days when I miss you a little extra.
And there are days when I simply feel grateful that life introduced me to you.
</p>

<p>
Thank you for making me feel special,
understood and cared for.
</p>

<p>
You have a beautiful heart and I hope you never lose that softness.
</p>

<p>
No matter where life takes us,
I'll always wish the best for you.
</p>

<button onclick="showSecret()">Open Secret Message ⭐</button>
</div>
</div>

<div class="section hidden" id="page5">
<div class="card">
<h1>⭐ Secret Message ⭐</h1>

<p>
No matter how busy life gets,
never forget that there's someone cheering for you,
someone proud of you,
and someone wishing the best for you.
</p>

<h2>❤️ Happy Birthday Bhalu ❤️</h2>

<p>— MOHIKA 🤍</p>

<button onclick="finalPage()">Final Surprise 🎆</button>
</div>
</div>

<div class="section hidden" id="page6">
<div class="card">
<h1>🎆 Happy Birthday Bhalu 🐻❤️</h1>

<p>
Out of all the people in the world,
I'm really glad life introduced me to you.
</p>

<h2>
Thank you for making me feel special every day.
</h2>

<h1>❤️❤️❤️</h1>
</div>
</div>

<script>

function openLetter(){
document.getElementById("page1").classList.add("hidden");
document.getElementById("page2").classList.remove("hidden");
}

function nextPage(page){
for(let i=2;i<=6;i++){
document.getElementById("page"+i).classList.add("hidden");
}
document.getElementById("page"+page).classList.remove("hidden");
}

function showSecret(){
nextPage(5);
}

function finalPage(){
nextPage(6);

setInterval(()=>{
let fire=document.createElement("div");
fire.className="firework";
fire.innerHTML="🎆";
fire.style.left=Math.random()*100+"vw";
fire.style.top=Math.random()*100+"vh";
document.body.appendChild(fire);

setTimeout(()=>{
fire.remove();
},2000);

},300);
}

function createHeart(){
let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(Math.random()*20+15)+"px";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},6000);
}

setInterval(createHeart,300);

</script>

</body>
</html>
