<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Умный калькулятор с распознаванием</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d);
            color: white;
            min-height: 100vh;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .container {
            max-width: 800px;
            width: 100%;
            background: rgba(0, 0, 0, 0.7);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            padding: 20px;
        }
        
        header {
            text-align: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 2px solid #fdbb2d;
        }
        
        h1 {
            font-size: 2.2rem;
            margin-bottom: 10px;
            background: linear-gradient(to right, #fdbb2d, #b21f1f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .subtitle {
            font-size: 1.1rem;
            opacity: 0.8;
        }
        
        .calculator-container {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 20px;
        }
        
        .manual-calc, .photo-calc {
            flex: 1;
            min-width: 300px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 20px;
        }
        
        h2 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: #fdbb2d;
            text-align: center;
        }
        
        .display {
            width: 100%;
            padding: 15px;
            font-size: 1.5rem;
            background: rgba(0, 0, 0, 0.5);
            border: 1px solid #fdbb2d;
            border-radius: 8px;
            color: white;
            text-align: right;
            margin-bottom: 15px;
        }
        
        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin-bottom: 15px;
        }
        
        button {
            padding: 15px;
            font-size: 1.2rem;
            background: linear-gradient(135deg, #1a2a6c, #2a3a8c);
            border: none;
            border-radius: 8px;
            color: white;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        button:hover {
            background: linear-gradient(135deg, #2a3a8c, #3a4a9c);
            transform: scale(1.05);
        }
        
        .operator {
            background: linear-gradient(135deg, #b21f1f, #d13c3c);
        }
        
        .operator:hover {
            background: linear-gradient(135deg, #d13c3c, #e15959);
        }
        
        .equals {
            background: linear-gradient(135deg, #fdbb2d, #ffcc44);
            color: #1a2a6c;
            grid-column: span 2;
        }
        
        .equals:hover {
            background: linear-gradient(135deg, #ffcc44, #ffdd66);
        }
        
        .clear {
            background: linear-gradient(135deg, #6c1a2a, #8c2a3a);
        }
        
        .clear:hover {
            background: linear-gradient(135deg, #8c2a3a, #9c3a4a);
        }
        
        .upload-area {
            border: 2px dashed #fdbb2d;
            border-radius: 10px;
            padding: 30px;
            text-align: center;
            margin-bottom: 15px;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .upload-area:hover {
            background: rgba(253, 187, 45, 0.1);
        }
        
        .upload-icon {
            font-size: 3rem;
            margin-bottom: 10px;
            color: #fdbb2d;
        }
        
        #cameraView {
            width: 100%;
            border-radius: 10px;
            margin-bottom: 15px;
            display: none;
        }
        
        .camera-controls {
            display: flex;
            gap: 10px;
            margin-bottom: 15px;
        }
        
        .camera-btn {
            flex: 1;
            padding: 10px;
        }
        
        .result {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            min-height: 60px;
        }
        
        .history {
            margin-top: 20px;
            padding: 15px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
        }
        
        .history h3 {
            margin-bottom: 10px;
            color: #fdbb2d;
        }
        
        .history-item {
            padding: 8px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .history-item:last-child {
            border-bottom: none;
        }
        
        @media (max-width: 768px) {
            .calculator-container {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Умный калькулятор</h1>
            <p class="subtitle">Решает примеры вручную и по фотографии</p>
        </header>
        
        <div class="calculator-container">
            <div class="manual-calc">
                <h2>Ручной ввод</h2>
                <input type="text" class="display" id="display" readonly placeholder="0">
                <div class="buttons">
                    <button class="clear" onclick="clearDisplay()">C</button>
                    <button class="clear" onclick="deleteLast()">⌫</button>
                    <button class="operator" onclick="appendToDisplay('/')">/</button>
                    <button class="operator" onclick="appendToDisplay('*')">×</button>
                    
                    <button onclick="appendToDisplay('7')">7</button>
                    <button onclick="appendToDisplay('8')">8</button>
                    <button onclick="appendToDisplay('9')">9</button>
                    <button class="operator" onclick="appendToDisplay('-')">-</button>
                    
                    <button onclick="appendToDisplay('4')">4</button>
                    <button onclick="appendToDisplay('5')">5</button>
                    <button onclick="appendToDisplay('6')">6</button>
                    <button class="operator" onclick="appendToDisplay('+')">+</button>
                    
                    <button onclick="appendToDisplay('1')">1</button>
                    <button onclick="appendToDisplay('2')">2</button>
                    <button onclick="appendToDisplay('3')">3</button>
                    <button class="operator" onclick="appendToDisplay('(')">(</button>
                    
                    <button onclick="appendToDisplay('0')">0</button>
                    <button onclick="appendToDisplay('.')">.</button>
                    <button class="operator" onclick="appendToDisplay(')')">)</button>
                    <button class="equals" onclick="calculate()">=</button>
                </div>
            </div>
            
            <div class="photo-calc">
                <h2>Решение по фото</h2>
                <div class="upload-area" id="uploadArea">
                    <div class="upload-icon">📷</div>
                    <p>Перетащите сюда изображение или нажмите для загрузки</p>
                    <p style="font-size: 0.8rem; opacity: 0.7;">Или используйте камеру</p>
                </div>
                
                <input type="file" id="fileInput" accept="image/*" style="display: none;">
                
                <div class="camera-controls">
                    <button class="camera-btn" id="startCamera">Включить камеру</button>
                    <button class="camera-btn" id="capturePhoto" style="display: none;">Сфотографировать</button>
                </div>
                
                <video id="cameraView" autoplay playsinline></video>
                <canvas id="photoCanvas" style="display: none;"></canvas>
                
                <button onclick="processImage()" style="width: 100%; margin-bottom: 15px;">Распознать и решить</button>
                
                <div class="result" id="photoResult">
                    Результат появится здесь после распознавания
                </div>
            </div>
        </div>
        
        <div class="history">
            <h3>История вычислений</h3>
            <div id="historyList"></div>
        </div>
    </div>

    <script>
        // Элементы DOM
        const display = document.getElementById('display');
        const fileInput = document.getElementById('fileInput');
        const uploadArea = document.getElementById('uploadArea');
        const cameraView = document.getElementById('cameraView');
        const startCamera = document.getElementById('startCamera');
        const capturePhoto = document.getElementById('capturePhoto');
        const photoCanvas = document.getElementById('photoCanvas');
        const photoResult = document.getElementById('photoResult');
        const historyList = document.getElementById('historyList');
        
        let stream = null;
        let currentImage = null;
        
        // История вычислений
        let calculationHistory = [];
        
        // ===== РУЧНОЙ КАЛЬКУЛЯТОР =====
        
        // Добавление символа на дисплей
        function appendToDisplay(value) {
            if (display.value === '0' && value !== '.') {
                display.value = value;
            } else {
                display.value += value;
            }
        }
        
        // Очистка дисплея
        function clearDisplay() {
            display.value = '0';
        }
        
        // Удаление последнего символа
        function deleteLast() {
            if (display.value.length > 1) {
                display.value = display.value.slice(0, -1);
            } else {
                display.value = '0';
            }
        }
        
        // Вычисление выражения
        function calculate() {
            try {
                // Заменяем символы для корректного вычисления
                let expression = display.value.replace(/×/g, '*').replace(/÷/g, '/');
                
                // Безопасное вычисление с проверкой на допустимые символы
                if (/^[0-9+\-*/().\s]+$/.test(expression)) {
                    const result = eval(expression);
                    const calculation = `${display.value} = ${result}`;
                    
                    // Добавляем в историю
                    addToHistory(calculation);
                    
                    // Показываем результат
                    display.value = result;
                } else {
                    throw new Error('Недопустимые символы в выражении');
                }
            } catch (error) {
                display.value = 'Ошибка';
                setTimeout(() => {
                    display.value = '0';
                }, 1500);
            }
        }
        
        // Добавление в историю
        function addToHistory(calculation) {
            calculationHistory.unshift(calculation);
            if (calculationHistory.length > 10) {
                calculationHistory.pop();
            }
            updateHistoryDisplay();
        }
        
        // Обновление отображения истории
        function updateHistoryDisplay() {
            historyList.innerHTML = '';
            calculationHistory.forEach(item => {
                const div = document.createElement('div');
                div.className = 'history-item';
                div.textContent = item;
                historyList.appendChild(div);
            });
        }
        
        // ===== РАБОТА С ИЗОБРАЖЕНИЯМИ =====
        
        // Обработка перетаскивания файлов
        uploadArea.addEventListener('dragover', (e) => {
            e.preventDefault();
            uploadArea.style.background = 'rgba(253, 187, 45, 0.2)';
        });
        
        uploadArea.addEventListener('dragleave', () => {
            uploadArea.style.background = '';
        });
        
        uploadArea.addEventListener('drop', (e) => {
            e.preventDefault();
            uploadArea.style.background = '';
            
            if (e.dataTransfer.files.length) {
                handleImageFile(e.dataTransfer.files[0]);
            }
        });
        
        // Обработка клика по области загрузки
        uploadArea.addEventListener('click', () => {
            fileInput.click();
        });
        
        // Обработка выбора файла
        fileInput.addEventListener('change', (e) => {
            if (e.target.files.length) {
                handleImageFile(e.target.files[0]);
            }
        });
        
        // Обработка файла изображения
        function handleImageFile(file) {
            if (!file.type.match('image.*')) {
                photoResult.innerHTML = '<div style="color: #ff6b6b;">Пожалуйста, выберите изображение</div>';
                return;
            }
            
            const reader = new FileReader();
            reader.onload = (e) => {
                currentImage = e.target.result;
                photoResult.innerHTML = `Изображение загружено. Нажмите "Распознать и решить"`;
            };
            reader.readAsDataURL(file);
        }
        
        // Запуск камеры
        startCamera.addEventListener('click', async () => {
            try {
                stream = await navigator.mediaDevices.getUserMedia({ video: true });
                cameraView.srcObject = stream;
                cameraView.style.display = 'block';
                startCamera.style.display = 'none';
                capturePhoto.style.display = 'block';
            } catch (error) {
                photoResult.innerHTML = '<div style="color: #ff6b6b;">Не удалось получить доступ к камере</div>';
            }
        });
        
        // Снимок с камеры
        capturePhoto.addEventListener('click', () => {
            const context = photoCanvas.getContext('2d');
            photoCanvas.width = cameraView.videoWidth;
            photoCanvas.height = cameraView.videoHeight;
            context.drawImage(cameraView, 0, 0);
            
            currentImage = photoCanvas.toDataURL('image/png');
            photoResult.innerHTML = `Фото сделано. Нажмите "Распознать и решить"`;
            
            // Останавливаем камеру
            if (stream) {
                stream.getTracks().forEach(track => track.stop());
                cameraView.style.display = 'none';
                startCamera.style.display = 'block';
                capturePhoto.style.display = 'none';
            }
        });
        
        // Обработка изображения (распознавание и решение)
        function processImage() {
            if (!currentImage) {
                photoResult.innerHTML = '<div style="color: #ff6b6b;">Сначала загрузите изображение или сделайте фото</div>';
                return;
            }
            
            // В реальном приложении здесь будет вызов API для распознавания текста
            // Для демонстрации используем эмуляцию
            
            photoResult.innerHTML = 'Распознавание...';
            
            // Эмуляция обработки
            setTimeout(() => {
                // В реальном приложении здесь будет результат распознавания
                // Для демонстрации генерируем случайный пример
                const examples = [
                    "15 + 27 = 42",
                    "8 × 7 = 56",
                    "100 ÷ 5 = 20",
                    "45 - 18 = 27",
                    "12 × 12 = 144"
                ];
                
                const randomExample = examples[Math.floor(Math.random() * examples.length)];
                photoResult.innerHTML = `<strong>Распознано:</strong> ${randomExample}`;
                
                // Добавляем в историю
                addToHistory(randomExample);
            }, 2000);
        }
        
        // Инициализация
        updateHistoryDisplay();
    </script>
</body>
</html>
