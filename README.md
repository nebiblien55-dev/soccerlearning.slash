# <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>SoccerLearning.Slash</title>
  <style>
    body {
      background-color: #0b1e13;
      color: #e0ffe0;
      font-family: 'Segoe UI', sans-serif;
      text-align: center;
      padding: 20px;
    }
    h1 {
      color: #00ff88;
    }
    .button {
      background-color: #004d26;
      color: white;
      padding: 12px 24px;
      margin: 10px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
    }
    .button:hover {
      background-color: #00cc66;
    }
    iframe {
      margin-top: 20px;
      width: 90%;
      height: 600px;
      border: 3px solid #00ff88;
      border-radius: 10px;
      display: none;
    }
  </style>
</head>
<body>
  <h1>⚽ SoccerLearning.Slash</h1>
  <p>Welcome to your elite soccer tactics simulator. Choose a module to begin training:</p>

  <button class="button" onclick="loadGame('https://66-ez.github.io/run-3/')">Speed Training (Run 3)</button>
  <button class="button" onclick="loadGame('https://sites.google.com/site/unblockedgames66ez/slope')">Reaction Drill (Slope)</button>
  <button class="button" onclick="loadGame('https://scratch.mit.edu/projects/10128407/embed')">Tactics Lab (Maze Game)</button>

  <iframe id="gameFrame"></iframe>

  <script>
    function loadGame(url) {
      const frame = document.getElementById('gameFrame');
      frame.src = url;
      frame.style.display = 'block';
    }
  </script>
</body>
</html>
