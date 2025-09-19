# Good-job-
Pelajaran Bahasa Indonesia 
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Game Olimpiade Bahasa Indonesia</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: #f0f4f7;
      color: #333;
    }
    #game-container {
      max-width: 600px;
      margin: 40px auto;
      background: #fff;
      padding: 20px;
      border-radius: 15px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    button {
      display: block;
      width: 100%;
      margin: 10px 0;
      padding: 10px;
      font-size: 16px;
      border-radius: 10px;
      border: none;
      cursor: pointer;
      background: #3498db;
      color: #fff;
      transition: 0.2s;
    }
    button:hover {
      background: #2980b9;
    }
    .correct { background: #2ecc71 !important; }
    .wrong { background: #e74c3c !important; }
    #timer {
      font-size: 18px;
      font-weight: bold;
      margin: 10px 0;
      color: #e67e22;
    }
  </style>
</head>
<body>
  <div id="game-container">
    <h1>Olimpiade Bahasa Indonesia</h1>
    <div id="quiz">
      <p id="question">Klik Mulai untuk memulai game!</p>
      <div id="options"></div>
      <p id="timer"></p>
      <button id="start-btn">Mulai Game</button>
    </div>
    <p id="score"></p>
  </div>

  <script>
    const questions = [
      {
        q: "Kata baku dari 'ijin' adalah ....",
        options: ["Ijin", "Izin", "Izinn", "Izyen"],
        answer: 1
      },
      {
        q: "Antonim kata 'eksplisit' adalah ....",
        options: ["Nyata", "Tersembunyi", "Terang", "Jelas"],
        answer: 1
      },
      {
        q: "Kalimat efektif ditandai oleh ....",
        options: ["Indah dan panjang", "Ringkas, padat, jelas", "Mengandung majas", "Banyak kata sulit"],
        answer: 1
      },
      {
        q: "Kalimat majemuk setara adalah ....",
        options: ["Saya belajar keras agar lulus.", "Ayah membaca koran dan ibu menonton televisi.", "Ia menangis karena sedih.", "Mereka pulang meskipun hujan."],
        answer: 1
      }
    ];

    let currentQuestion = 0;
    let score = 0;
    let timer;
    let timeLeft = 30;

    const questionEl = document.getElementById("question");
    const optionsEl = document.getElementById("options");
    const scoreEl = document.getElementById("score");
    const startBtn = document.getElementById("start-btn");
    const timerEl = document.getElementById("timer");

    const soundCorrect = new Audio("https://www.soundjay.com/buttons/sounds/button-4.mp3");
    const soundWrong = new Audio("https://www.soundjay.com/buttons/sounds/button-10.mp3");

    function loadQuestion() {
      clearInterval(timer);
      timeLeft = 30;
      timerEl.textContent = `Waktu: ${timeLeft} detik`;
      timer = setInterval(() => {
        timeLeft--;
        timerEl.textContent = `Waktu: ${timeLeft} detik`;
        if (timeLeft <= 0) {
          clearInterval(timer);
          currentQuestion++;
          if (currentQuestion < questions.length) {
            loadQuestion();
          } else {
            endGame();
          }
        }
      }, 1000);

      const q = questions[currentQuestion];
      questionEl.textContent = q.q;
      optionsEl.innerHTML = "";
      q.options.forEach((opt, index) => {
        const btn = document.createElement("button");
        btn.textContent = opt;
        btn.onclick = () => checkAnswer(index, btn);
        optionsEl.appendChild(btn);
      });
    }

    function checkAnswer(selected, btn) {
      clearInterval(timer);
      const correctIndex = questions[currentQuestion].answer;
      if (selected === correctIndex) {
        score++;
        btn.classList.add("correct");
        soundCorrect.play();
      } else {
        btn.classList.add("wrong");
        soundWrong.play();
      }
      setTimeout(() => {
        currentQuestion++;
        if (currentQuestion < questions.length) {
          loadQuestion();
        } else {
          endGame();
        }
      }, 1000);
    }

    function endGame() {
      questionEl.textContent = "Game selesai!";
      optionsEl.innerHTML = "";
      timerEl.textContent = "";
      scoreEl.textContent = `Skor akhir kamu: ${score} dari ${questions.length}`;
      startBtn.style.display = "block";
      startBtn.textContent = "Main Lagi";
    }

    startBtn.addEventListener("click", () => {
      score = 0;
      currentQuestion = 0;
      startBtn.style.display = "none";
      scoreEl.textContent = "";
      loadQuestion();
    });
  </script>
</body>
</html>
