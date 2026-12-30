<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Catch the Star</title>
  <style>
    body { background: #1e1b4b; color: white; font-family: Arial; text-align: center; }
    #box { position: relative; width: 90%; max-width: 500px; height: 350px;
           margin: 20px auto; border: 3px solid #facc15; }
    #star { position: absolute; left: 45%; top: 40%; font-size: 40px;
            cursor: pointer; display: none; user-select: none; }
    button { font-size: 20px; padding: 10px 24px; }
  </style>
</head>
<body>
  <h1>Catch the Star!</h1>
  <p>Score: <span id="score">0</span> | Time: <span id="time">20</span></p>
  <button id="start" onclick="startGame()">Start</button>
  <div id="box"><span id="star" onclick="catchStar()">⭐</span></div>

  <script>
    let score = 0;
    let time = 20;
    const star = document.getElementById("star");

    function show(id, value) {
      document.getElementById(id).innerText = value;
    }

    function moveStar() {
      star.style.left = Math.random() * 85 + "%";
      star.style.top = Math.random() * 80 + "%";
    }

    function catchStar() {
      score = score + 1;
      show("score", score);
      moveStar();
    }

    function startGame() {
      score = 0;
      time = 20;
      show("score", score);
      show("time", time);
      document.getElementById("start").disabled = true;
      star.style.display = "block";
      moveStar();

      const timer = setInterval(function () {
        time = time - 1;
        show("time", time);
        if (time === 0) {
          clearInterval(timer);
          star.style.display = "none";
          document.getElementById("start").disabled = false;
          alert("Time up! Your score: " + score);
        }
      }, 1000);
    }
  </script>
</body>
</html>
