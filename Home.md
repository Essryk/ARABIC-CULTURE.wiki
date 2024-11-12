Welcome to the ARABIC-CULTURE wiki!
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>اختبار الثقافة العربية</title>
</head>
<body>
    <h1>اختبار الثقافة العربية</h1>
    <h2>أي من النقوش التراثية أدناه تمثل القط العسيري؟</h2>

    <form id="quiz">
        <div>
            <input type="radio" id="option1" name="answer" value="صحيح">
            <label for="option1"><img src="file-TFcN72Qs8DCzHBfojzIgXexv" alt="نقش 1" style="width:200px; height:auto;"></label>
        </div>
        <div>
            <input type="radio" id="option2" name="answer" value="خطأ">
            <label for="option2"><img src="file-OAQY5lGxExc98JzWld9sKxYh" alt="نقش 2" style="width:200px; height:auto;"></label>
        </div>
        <div>
            <input type="radio" id="option3" name="answer" value="خطأ">
            <label for="option3"><img src="file-B4Y3cDELyHzU5ItSkX1YH9op" alt="نقش 3" style="width:200px; height:auto;"></label>
        </div>

        <button type="button" onclick="checkAnswer()">تحقق من الإجابة</button>
    </form>

    <p id="result"></p>

    <script>
        function checkAnswer() {
            const answer = document.querySelector('input[name="answer"]:checked').value;
            const result = document.getElementById("result");
            if (answer === "صحيح") {
                result.textContent = "إجابة صحيحة! هذا هو القط العسيري.";
            } else {
                result.textContent = "إجابة خاطئة. حاول مرة أخرى!";
            }
        }
    </script>
</body>
</html>
