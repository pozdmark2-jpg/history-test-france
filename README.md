[index (2).html](https://github.com/user-attachments/files/23395720/index.2.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Тест по истории: Начало Французской революции</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            line-height: 1.6;
            background-color: #f5f5f5;
        }
        .container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h1 {
            color: #2c3e50;
            text-align: center;
            border-bottom: 2px solid #3498db;
            padding-bottom: 10px;
        }
        .question {
            margin-bottom: 25px;
            padding: 15px;
            background-color: #f9f9f9;
            border-radius: 5px;
            border-left: 4px solid #3498db;
        }
        .options {
            margin-left: 20px;
        }
        .option {
            margin: 8px 0;
        }
        .submit-btn {
            display: block;
            width: 200px;
            margin: 30px auto;
            padding: 12px;
            background-color: #3498db;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        .submit-btn:hover {
            background-color: #2980b9;
        }
        .result {
            text-align: center;
            font-size: 18px;
            margin-top: 20px;
            padding: 15px;
            border-radius: 5px;
            display: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Тест по "Началу Французской революции"</h1>
        
        <form id="quiz-form">
            <div class="question">
                <b>1. Что третье сословие требовало на Генеральных штатах в 1789 году?</b>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q1a" name="q1" value="a">
                        <label for="q1a">а) Вернуть королю всю полноту власти</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q1b" name="q1" value="b">
                        <label for="q1b">б) Объявить войну Англии</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q1c" name="q1" value="c">
                        <label for="q1c">в) Уравнять свои права с дворянством и духовенством</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q1d" name="q1" value="d">
                        <label for="q1d">г) Увеличить налоги для бедных</label>
                    </div>
                </div>
            </div>

            <div class="question">
                <b>2. Какое событие произошло 14 июля 1789 года и стало символом начала революции?</b>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q2a" name="q2" value="a">
                        <label for="q2a">а) Принятие Декларации прав человека</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q2b" name="q2" value="b">
                        <label for="q2b">б) Побег короля из Парижа</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q2c" name="q2" value="c">
                        <label for="q2c">в) Казнь короля</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q2d" name="q2" value="d">
                        <label for="q2d">г) Взятие Бастилии</label>
                    </div>
                </div>
            </div>

            <div class="question">
                <b>3. Какой главный документ был принят в августе 1789 года и провозглашал основные права и свободы?</b>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q3a" name="q3" value="a">
                        <label for="q3a">а) «Великая хартия вольностей»</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q3b" name="q3" value="b">
                        <label for="q3b">б) «Коммунистический манифест»</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q3c" name="q3" value="c">
                        <label for="q3c">в) «Декларация прав человека и гражданина»</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q3d" name="q3" value="d">
                        <label for="q3d">г) «Кодекс Наполеона»</label>
                    </div>
                </div>
            </div>

            <div class="question">
                <b>4. Что стало причиной «Похода женщин на Версаль» в октябре 1789 года?</b>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q4a" name="q4" value="a">
                        <label for="q4a">а) Король пригласил их на бал</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q4b" name="q4" value="b">
                        <label for="q4b">б) Женщины требовали права голосовать</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q4c" name="q4" value="c">
                        <label for="q4c">в) Острая нехватка хлеба в Париже и высокие цены</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q4d" name="q4" value="d">
                        <label for="q4d">г) Женщины хотели освободить арестованных дворян</label>
                    </div>
                </div>
            </div>

            <div class="question">
                <b>5. Чем закончилась попытка короля Людовика XVI бежать из Франции в 1791 году?</b>
                <div class="options">
                    <div class="option">
                        <input type="radio" id="q5a" name="q5" value="a">
                        <label for="q5a">а) Он успешно скрылся в Австрии</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q5b" name="q5" value="b">
                        <label for="q5b">б) Народ поддержал его побег</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q5c" name="q5" value="c">
                        <label for="q5c">в) Он отрёкся от престола прямо в дороге</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="q5d" name="q5" value="d">
                        <label for="q5d">г) Его поймали в городке Варенн и вернули в Париж</label>
                    </div>
                </div>
            </div>

            <button type="button" class="submit-btn" onclick="checkAnswers()">Проверить ответы</button>
        </form>

        <div id="result" class="result"></div>
    </div>

    <script>
        function checkAnswers() {
            // Правильные ответы
            const correctAnswers = {
                q1: 'c',
                q2: 'd',
                q3: 'c',
                q4: 'c',
                q5: 'd'
            };
            
            let score = 0;
            const totalQuestions = Object.keys(correctAnswers).length;
            
            // Проверяем каждый вопрос
            for (let i = 1; i <= totalQuestions; i++) {
                const questionName = 'q' + i;
                const selectedOption = document.querySelector(`input[name="${questionName}"]:checked`);
                
                if (selectedOption && selectedOption.value === correctAnswers[questionName]) {
                    score++;
                }
            }
            
            // Показываем результат
            const resultElement = document.getElementById('result');
            resultElement.style.display = 'block';
            
            if (score === totalQuestions) {
                resultElement.innerHTML = `<p style="background-color: #d4edda; color: #155724;">Отлично! Вы ответили правильно на все вопросы! (${score}/${totalQuestions})</p>`;
            } else if (score >= totalQuestions / 2) {
                resultElement.innerHTML = `<p style="background-color: #fff3cd; color: #856404;">Хорошо! Вы ответили правильно на ${score} из ${totalQuestions} вопросов.</p>`;
            } else {
                resultElement.innerHTML = `<p style="background-color: #f8d7da; color: #721c24;">Попробуйте еще раз. Вы ответили правильно только на ${score} из ${totalQuestions} вопросов.</p>`;
            }
            
            // Прокручиваем страницу к результату
            resultElement.scrollIntoView({ behavior: 'smooth' });
        }
    </script>
</body>
</html>
