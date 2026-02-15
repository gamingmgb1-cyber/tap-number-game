# tap-number-game

<!DOCTYPE html>
<html lang="en">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Number Rush</title>

<style>
body{
  font-family: Arial;
  text-align:center;
  margin:0;
  background:#f2f2f2;
}

.neon{
  background:#000;
  color:#39ff14;
}

.box{
  display:inline-block;
  padding:18px;
  margin:10px;
  background:#fff;
  border-radius:12px;
  font-size:24px;
  min-width:60px;
}

button{
  padding:10px 15px;
  border:none;
  border-radius:8px;
  margin:5px;
}

#timer{font-size:18px;}
a{color:blue;text-decoration:none;font-weight:bold;}
</style>
</head>

<body>

<h2>Number Rush</h2>
<h3 id="question">Pick the Boss Number 👑</h3>

<p id="timer">Time: 15</p>
<p>Coins: <span id="coins">0</span></p>

<div id="game"></div>

<h3>Themes</h3>
<button onclick="buyTheme('neon',100)">Neon Theme (100 Coins)</button>

<p style="margin-top:15px;">
📩 <a href="mailto:gamingmgb1@gmail.co?subject=Game Feedback - Number Rush">
Feedback
</a>
</p>

<p>Create by <b>MayurMGB</b></p>

<!-- ADS -->
<script async data-cfasync="false"
src="https://pl28676165.effectivegatecpm.com/f2fe930e6dc382da14d118778cc7073d/invoke.js">
</script>
<div id="container-f2fe930e6dc382da14d118778cc7073d"></div>

<script>
let coins = 0;
let time = 15;
let correct = 0;
let timer;

function startGame(){
  document.getElementById("game").innerHTML="";
  document.getElementById("question").innerText="Pick the Boss Number 👑";
  time = 15;

  let nums=[];
  for(let i=0;i<4;i++){
    nums.push(Math.floor(Math.random()*96480)+10);
  }
  correct=Math.max(...nums);

  nums.forEach(n=>{
    let d=document.createElement("div");
    d.className="box";
    d.innerText=n;
    d.onclick=()=>check(n);
    document.getElementById("game").appendChild(d);
  });

  clearInterval(timer);
  timer=setInterval(()=>{
    time--;
    document.getElementById("timer").innerText="Time: "+time;
    if(time===0) gameOver();
  },1000);
}

function check(n){
  if(n===correct){
    coins+=10;
    document.getElementById("coins").innerText=coins;
    startGame();
  }else{
    gameOver();
  }
}

function gameOver(){
  clearInterval(timer);
  alert("Game Over!");
  startGame();
}

function buyTheme(theme,cost){
  if(coins>=cost){
    coins-=cost;
    document.body.className=theme;
    document.getElementById("coins").innerText=coins;
  }else{
    alert("Not enough coins!");
  }
}

startGame();
</script>

</body>
</html>