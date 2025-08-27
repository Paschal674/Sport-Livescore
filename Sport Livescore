<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sport Tribune Live Scores</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f8f8f8;
      margin: 0;
      padding: 20px;
    }
    h1 {
      text-align: center;
      color: #222;
    }
    .match {
      background: #fff;
      margin: 10px 0;
      padding: 15px;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .teams {
      font-weight: bold;
      font-size: 18px;
    }
    .score {
      font-size: 16px;
      color: #444;
    }
  </style>
</head>
<body>
  <h1>Live Football Scores</h1>
  <div id="scores">Loading live matches...</div>

  <script>
    async function loadScores() {
      try {
        const response = await fetch("https://v3.football.api-sports.io/fixtures?live=all", {
          method: "GET",
          headers: {
            "x-apisports-key": "56fb27537946e0b0da9cdebe180d4b71"
          }
        });

        const data = await response.json();
        const matches = data.response;
        const container = document.getElementById("scores");
        container.innerHTML = "";

        if (matches.length === 0) {
          container.innerHTML = "<p>No live matches right now.</p>";
          return;
        }

        matches.forEach(match => {
          const div = document.createElement("div");
          div.className = "match";
          div.innerHTML = `
            <div class="teams">${match.teams.home.name} vs ${match.teams.away.name}</div>
            <div class="score">${match.goals.home} - ${match.goals.away}</div>
            <div>Status: ${match.fixture.status.long}</div>
          `;
          container.appendChild(div);
        });

      } catch (err) {
        document.getElementById("scores").innerHTML = "Error loading scores.";
        console.error(err);
      }
    }

    loadScores();
    setInterval(loadScores, 60000); // refresh every 1 min
  </script>
</body>
</html>
