<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mental Math Trainer</title>
    <style>
        body {
            font-family: system-ui, -apple-system, sans-serif;
            background-color: #f4f4f9;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .card {
            background: white;
            padding: 2rem;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            text-align: center;
            width: 320px;
        }
        .problem {
            font-size: 2.5rem;
            font-weight: bold;
            margin: 1rem 0;
            color: #333;
        }
        input[type="number"] {
            font-size: 1.5rem;
            width: 80%;
            padding: 8px;
            text-align: center;
            border: 2px solid #ccc;
            border-radius: 6px;
            outline: none;
        }
        input[type="number"]:focus {
            border-color: #007bff;
        }
        .feedback {
            font-weight: bold;
            height: 24px;
            margin-top: 10px;
        }
        .correct { color: #28a745; }
        .incorrect { color: #dc3545; }
        .stats {
            display: flex;
            justify-content: space-between;
            margin-bottom: 1rem;
            font-weight: bold;
            color: #666;
        }
        button {
            margin-top: 1rem;
            padding: 8px 16px;
            font-size: 1rem;
            cursor: pointer;
            border: none;
            background-color: #007bff;
            color: white;
            border-radius: 6px;
        }
    </style>
</head>
<body>

<div class="card">
    <div class="stats">
        <span>Time: <span id="timer">120</span>s</span>
        <span>Score: <span id="score">0</span></span>
    </div>

    <div class="problem" id="problem">Loading...</div>

    <input type="number" id="answer-input" placeholder="Answer" autofocus autocomplete="off" />

    <div class="feedback" id="feedback"></div>

    <button onclick="resetGame()">Restart Game</button>
</div>

<script>
    let score = 0;
    let timeLeft = 120;
    let timerInterval = null;
    let currentAnswer = null;

    function generateProblem() {
        const categories = ["same_tens_end_5", "square_end_5", "add_sub_3digit", "multiply_11_2digit", "multiply_11_3digit"];
        const category = categories[Math.floor(Math.random() * categories.length)];

        if (category === "same_tens_end_5" || category === "square_end_5") {
            const tens = Math.floor(Math.random() * 9) + 1;
            const num = tens * 10 + 5;
            currentAnswer = num * num;
            return `${num} × ${num}`;
        } else if (category === "add_sub_3digit") {
            const isSub = Math.random() < 0.5;
            let n1 = Math.floor(Math.random() * 900) + 100;
            let n2 = Math.floor(Math.random() * 900) + 100;
            if (isSub) {
                const max = Math.max(n1, n2);
                const min = Math.min(n1, n2);
                currentAnswer = max - min;
                return `${max} - ${min}`;
            }
            currentAnswer = n1 + n2;
            return `${n1} + ${n2}`;
        } else if (category === "multiply_11_2digit") {
            const num = Math.floor(Math.random() * 90) + 10;
            currentAnswer = 11 * num;
            return `11 × ${num}`;
        } else {
            const num = Math.floor(Math.random() * 900) + 100;
            currentAnswer = 11 * num;
            return `11 × ${num}`;
        }
    }

    function nextQuestion() {
        document.getElementById("problem").innerText = generateProblem();
        const input = document.getElementById("answer-input");
        input.value = "";
        input.focus();
    }

    document.getElementById("answer-input").addEventListener("input", function(e) {
        const userVal = parseInt(e.target.value, 10);
        const feedback = document.getElementById("feedback");

        if (userVal === currentAnswer) {
            score++;
            document.getElementById("score").innerText = score;
            feedback.innerText = "Correct!";
            feedback.className = "feedback correct";
            nextQuestion();
        }
    });

    function startTimer() {
        clearInterval(timerInterval);
        timerInterval = setInterval(() => {
            timeLeft--;
            document.getElementById("timer").innerText = timeLeft;
            if (timeLeft <= 0) {
                clearInterval(timerInterval);
                document.getElementById("answer-input").disabled = true;
                document.getElementById("feedback").innerText = `Time's up! Final score: ${score}`;
                document.getElementById("feedback").className = "feedback";
            }
        }, 1000);
    }

    function resetGame() {
        score = 0;
        timeLeft = 120;
        document.getElementById("score").innerText = score;
        document.getElementById("timer").innerText = timeLeft;
        document.getElementById("feedback").innerText = "";
        document.getElementById("answer-input").disabled = false;
        startTimer();
        nextQuestion();
    }

    window.onload = resetGame;
</script>

</body>
</html>
