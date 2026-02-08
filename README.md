# timer
It is simple timer for any given daily tasks.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Simple Timer</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0f172a;
      color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .timer-box {
      background: #020617;
      padding: 30px;
      border-radius: 12px;
      text-align: center;
      width: 300px;
    }

    h1 {
      margin-bottom: 20px;
    }

    input {
      width: 80px;
      padding: 8px;
      font-size: 16px;
      text-align: center;
      margin-bottom: 15px;
    }

    .time {
      font-size: 48px;
      margin: 20px 0;
    }

    button {
      padding: 10px 15px;
      margin: 5px;
      font-size: 14px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
    }

    .start { background: #22c55e; }
    .pause { background: #facc15; }
    .reset { background: #ef4444; }

    button:hover {
      opacity: 0.85;
    }
  </style>
</head>
<body>

  <div class="timer-box">
    <h1>Timer</h1>

    <input type="number" id="minutesInput" placeholder="Minutes" min="1">
    
    <div class="time" id="display">00:00</div>

    <div>
      <button class="start" onclick="startTimer()">Start</button>
      <button class="pause" onclick="pauseTimer()">Pause</button>
      <button class="reset" onclick="resetTimer()">Reset</button>
    </div>
  </div>

  <script>
    let time = 0;
    let interval = null;

    function updateDisplay() {
      let minutes = Math.floor(time / 60);
      let seconds = time % 60;
      document.getElementById("display").textContent =
        String(minutes).padStart(2, "0") + ":" + String(seconds).padStart(2, "0");
    }

    function startTimer() {
      if (interval) return;

      if (time === 0) {
        const minutesInput = document.getElementById("minutesInput").value;
        if (!minutesInput) return;
        time = minutesInput * 60;
      }

      interval = setInterval(() => {
        if (time <= 0) {
          clearInterval(interval);
          interval = null;
          alert("Time's up!");
          return;
        }
        time--;
        updateDisplay();
      }, 1000);
    }

    function pauseTimer() {
      clearInterval(interval);
      interval = null;
    }

    function resetTimer() {
      clearInterval(interval);
      interval = null;
      time = 0;
      updateDisplay();
      document.getElementById("minutesInput").value = "";
    }

    updateDisplay();
  </script>

</body>
</html>
