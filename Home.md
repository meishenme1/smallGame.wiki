
<!DOCTYPE html>
<html>
<head>
<title>猜数</title>
<style>
      html {
        font-family: sans-serif;
      }
      body {
        width: 50%;
        max-width: 800px;
        min-width: 480px;
        margin: 0 auto;
      }
      .lastResult {
        color: white;
        padding: 3px;
      }
    </style>
</head>
<body>
<h1>猜数字游戏</h1>
<p>我们会选一个1至100的数字。试试看能否在10次之内猜中它，当你提交答案时，会提醒你，你的答案太大，或太小。</p>
<div class="form">
<lable for="guessField">输入一个猜测：</label>
<input type="text" id="guessField"class="guessField" />
<input type="submit" class="guessSubmit" value="提交你的答案"/>
</div>
<div class="resultParas">
<p class="guesses"></p>
<p class="lastResult"></p>
<p class="lowOrHi"></p>
</div>
<script>
var randomNumber = parseInt(100 * Math.random());
var guesses = document.querySelector(".guesses");
var guessSubmit = document.querySelector(".guessSubmit");
var lastResult = document.querySelector(".lastResult");
var lowOrHi = document.querySelector(".lowOrHi");
var guessField = document.querySelector(".guessField");
var guessCount = 1, resetButton;

function checkGuess() {
   var userGuess = Number(guessField.value);
   if (guessCount === 1) {
        guesses.textContent = "之前的猜想:";
    }
    guesses.textContent += userGuess + " ";
    if (userGuess === randomNumber) {
       lastResult.textContent = "非常好！你猜中了！";
       lastResult.style.backgroundColor = "green";
       lowOrHi.textContent = " ";
       setGameOver();
    } else if (guessCount === 10) {
       lastResult.textContent = "！！！游戏结束！！！";
        setGameOver();
    } else {
        lastResult.textContent = "错误！";
        lastResult.style.backgroundColor = "red";
        if (userGuess < randomNumber) {
        lowOrHi.textContent = "太小了！";
        } else if (userGuess > randomNumber) {
        lowOrHi.textContent = "太大了！";
        }
   }
guessCount++;
guessField.value = "";
guessField.focus();
}
guessSubmit.addEventListener("click", checkGuess);
function setGameOver() {
    guessField.disabled = true;
    guessSubmit.disabled = true;
    resetButton = document.createElement("button");
    resetButton.textContent = "重新开始";
    document.body.appendChild(resetButton);
    resetButton.addEventListener("click", resetGame);
}
function resetGame() {
    guessCount = 1;
    var resetParas = document.querySelectorAll(".resultParas p");
    for (var i = 0 ; i < resetParas.length ; i++) {
       resetParas[i].textContent = " ";
    }
    resetButton.parentNode.removeChild(resetButton);
   guessField.disabled = false;
   guessSubmit.disabled = false;
   guessField.value = "";
   guessField.focus();
   lastResult.style.backgroundColor = "white";
   randomNumber = Math.floor(Math.random() * 100) +1;
}
</script>

</body>
</html>