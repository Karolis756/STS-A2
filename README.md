<!DOCTYPE html>
<html lang="lt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Testas</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 50px;
            background-color: #f5f5f5;
        }
        .test-container {
            background-color: #fff;
            padding: 20px;
            border-radius: 10px;
            max-width: 600px;
            margin: auto;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h2 {
            margin-bottom: 20px;
        }
        .answers label {
            display: block;
            margin: 10px 0;
        }
        button {
            margin-top: 20px;
            padding: 10px 20px;
            border: none;
            background-color: #007BFF;
            color: #fff;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background-color: #0056b3;
        }
        .result {
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <div class="test-container">
        <h2 id="question">Klausimas pasirodys čia</h2>
        <div class="answers">
            <label><input type="radio" name="answer" value="A"> A atsakymas</label>
            <label><input type="radio" name="answer" value="B"> B atsakymas</label>
            <label><input type="radio" name="answer" value="C"> C atsakymas</label>
            <label><input type="radio" name="answer" value="D"> D atsakymas</label>
        </div>
        <button id="nextBtn">Kitas</button>
        <div class="result" id="result"></div>
    </div>

    <script>
        const questions = [
            {
                question: "Kuris yra testinis klausimas?",
                answers: ["A atsakymas", "B atsakymas", "C atsakymas", "D atsakymas"],
                correct: "A"
            }
            // Vėliau čia bus 80 klausimų
        ];

        let currentQuestion = 0;
        let score = 0;

        const questionEl = document.getElementById("question");
        const answerEls = document.getElementsByName("answer");
        const nextBtn = document.getElementById("nextBtn");
        const resultEl = document.getElementById("result");

        function loadQuestion() {
            const q = questions[currentQuestion];
            questionEl.textContent = q.question;
            for (let i = 0; i < answerEls.length; i++) {
                answerEls[i].nextSibling.textContent = " " + q.answers[i];
                answerEls[i].checked = false;
            }
        }

        function getSelected() {
            let answer = undefined;
            for (const answerEl of answerEls) {
                if (answerEl.checked) {
                    answer = answerEl.value;
                }
            }
            return answer;
        }

        nextBtn.addEventListener("click", () => {
            const answer = getSelected();
            if (answer) {
                if (answer === questions[currentQuestion].correct) {
                    score++;
                }
                currentQuestion++;
                if (currentQuestion < questions.length) {
                    loadQuestion();
                } else {
                    resultEl.textContent = `Jūsų rezultatas: ${score} iš ${questions.length}`;
                    nextBtn.style.display = "none";
                }
            } else {
                alert("Pasirinkite atsakymą!");
            }
        });

        loadQuestion();
    </script>
</body>
</html>
