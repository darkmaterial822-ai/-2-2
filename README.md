# -2-2
танки 2д
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>3D Войнушка - Кросс-платформенная</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; touch-action: manipulation; }
        
        body {
            overflow: hidden;
            font-family: 'Arial', sans-serif;
            background: #000;
            color: white;
            -webkit-tap-highlight-color: transparent;
            -webkit-user-select: none;
            user-select: none;
        }
        
        #startScreen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, #001122, #003344);
            z-index: 1000;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
        }
        
        #startTitle {
            font-size: clamp(24px, 8vw, 48px);
            color: #00ff00;
            margin-bottom: 20px;
            text-shadow: 0 0 15px #00ff00;
            padding: 10px;
        }
        
        .menu-btn {
            padding: clamp(12px, 4vw, 20px) clamp(20px, 8vw, 50px);
            font-size: clamp(16px, 5vw, 24px);
            background: linear-gradient(45deg, #00aa00, #007700);
            color: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            margin: 10px;
            transition: all 0.3s;
            min-width: min(200px, 60vw);
            display: block;
        }
        
        .menu-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 0 15px #00ff00;
        }
        
        #settingsScreen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.95);
            z-index: 1100;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .settings-group {
            background: rgba(0, 50, 100, 0.5);
            border-radius: 15px;
            padding: 20px;
            margin: 15px 0;
            width: min(500px, 90vw);
        }
        
        .settings-title {
            color: #00ff00;
            font-size: 22px;
            margin-bottom: 15px;
            text-align: center;
        }
        
        .setting-item {
            margin: 15px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .setting-label {
            font-size: 18px;
            color: #ccc;
        }
        
        .setting-select {
            padding: 8px 15px;
            background: #333;
            color: white;
            border: 2px solid #00aa00;
            border-radius: 8px;
            font-size: 16px;
            min-width: 150px;
        }
        
        #gameCanvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: none;
            z-index: 1;
            image-rendering: pixelated;
        }
        
        #ui {
            position: absolute;
            top: 10px;
            left: 10px;
            color: white;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
            z-index: 100;
            background: rgba(0, 0, 0, 0.7);
            padding: 10px;
            border-radius: 8px;
            border: 2px solid #00ff00;
            display: none;
            font-size: clamp(12px, 3vw, 16px);
        }
        
        .ui-value {
            font-size: clamp(16px, 4vw, 20px);
            font-weight: bold;
            color: #ffffff;
            margin: 3px 0;
        }
        
        #mobileControls {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 30vh;
            z-index: 50;
            display: none;
            touch-action: none;
        }
        
        .joystick-area {
            position: absolute;
            bottom: 20px;
            left: 20px;
            width: 120px;
            height: 120px;
            background: rgba(0, 0, 0, 0.5);
            border-radius: 50%;
            border: 2px solid #00ff00;
        }
        
        .joystick {
            position: absolute;
            width: 60px;
            height: 60px;
            background: rgba(0, 255, 0, 0.7);
            border-radius: 50%;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            transition: transform 0.1s;
        }
        
        .action-buttons {
            position: absolute;
            bottom: 30px;
            right: 30px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        
        .action-btn {
            width: 70px;
            height: 70px;
            background: rgba(255, 0, 0, 0.7);
            border-radius: 50%;
            border: 2px solid #ff0000;
            color: white;
            font-size: 24px;
            display: flex;
            justify-content: center;
            align-items: center;
            touch-action: none;
        }
        
        .shoot-btn {
            background: rgba(255, 255, 0, 0.7);
            border-color: #ffff00;
        }
        
        .reload-btn {
            background: rgba(0, 255, 255, 0.7);
            border-color: #00ffff;
            font-size: 20px;
        }
        
        #crosshair {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: #00ff00;
            font-size: clamp(20px, 6vw, 30px);
            pointer-events: none;
            z-index: 100;
            display: none;
        }
        
        #message {
            position: absolute;
            top: 30%;
            left: 50%;
            transform: translateX(-50%);
            color: #ffff00;
            font-size: clamp(16px, 5vw, 24px);
            text-align: center;
            z-index: 100;
            background: rgba(0,0,0,0.7);
            padding: 15px;
            border-radius: 10px;
            display: none;
            max-width: 90%;
        }
        
        #controls {
            position: absolute;
            bottom: 10px;
            left: 50%;
            transform: translateX(-50%);
            color: #aaa;
            font-size: clamp(10px, 2.5vw, 14px);
            z-index: 100;
            background: rgba(0,0,0,0.8);
            padding: 10px;
            border-radius: 8px;
            border: 1px solid #444;
            text-align: center;
            display: none;
            max-width: 90%;
        }
        
        #pauseMenu {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.9);
            z-index: 1000;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        
        #error {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: #ff0000;
            font-size: clamp(14px, 4vw, 18px);
            background: rgba(0,0,0,0.9);
            padding: 20px;
            border-radius: 10px;
            border: 2px solid #ff0000;
            z-index: 2000;
            display: none;
            text-align: center;
            max-width: 80%;
        }
        
        .progress-bar {
            width: min(300px, 80vw);
            height: 20px;
            background: #333;
            border-radius: 10px;
            margin: 20px auto;
            overflow: hidden;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #00ff00, #00aa00);
            width: 0%;
            transition: width 0.3s;
        }
        
        #loadingText {
            font-size: clamp(14px, 4vw, 18px);
            color: #00ff00;
            margin-top: 10px;
        }
        
        /* Адаптивные стили */
        @media (max-width: 768px) {
            .joystick-area {
                width: 100px;
                height: 100px;
                bottom: 15px;
                left: 15px;
            }
            
            .joystick {
                width: 50px;
                height: 50px;
            }
            
            .action-btn {
                width: 60px;
                height: 60px;
                font-size: 20px;
            }
            
            .action-buttons {
                bottom: 20px;
                right: 20px;
                gap: 10px;
            }
        }
        
        @media (max-width: 480px) {
            .joystick-area {
                width: 80px;
                height: 80px;
            }
            
            .joystick {
                width: 40px;
                height: 40px;
            }
            
            .action-btn {
                width: 50px;
                height: 50px;
                font-size: 18px;
            }
            
            #ui {
                padding: 8px;
                top: 5px;
                left: 5px;
            }
        }
        
        /* Эффекты для кнопок */
        .btn-pressed {
            transform: scale(0.9);
            opacity: 0.8;
        }
    </style>
</head>
<body>
    <!-- Стартовый экран -->
    <div id="startScreen">
        <div id="startTitle">🎮 3D ВОЙНУШКА 🎮</div>
        <div style="margin: 10px; font-size: clamp(14px, 4vw, 18px); color: #ccc; max-width: 600px;">
            <p>Умные враги, стрельба, поддержка ПК и мобильных!</p>
        </div>
        
        <div class="progress-bar" id="loadingBar">
            <div class="progress-fill" id="loadingProgress"></div>
        </div>
        <div id="loadingText">Готово к запуску</div>
        
        <div style="margin: 20px;">
            <button class="menu-btn" onclick="startGame()">▶ НАЧАТЬ ИГРУ</button>
            <button class="menu-btn" onclick="showSettings()">⚙ НАСТРОЙКИ</button>
            <button class="menu-btn" onclick="showInstructions()">📖 ИНСТРУКЦИЯ</button>
        </div>
        
        <div style="margin-top: 20px; color: #888; font-size: clamp(12px, 3vw, 16px);">
            <p>Адаптировано для ПК и мобильных устройств</p>
        </div>
    </div>
    
    <!-- Экран настроек -->
    <div id="settingsScreen">
        <div style="font-size: clamp(20px, 6vw, 32px); color: #00ff00; margin-bottom: 20px;">НАСТРОЙКИ</div>
        
        <div class="settings-group">
            <div class="settings-title">Управление</div>
            <div class="setting-item">
                <div class="setting-label">Тип управления:</div>
                <select class="setting-select" id="controlType">
                    <option value="auto">Автоматически</option>
                    <option value="pc">ПК (Клавиатура+Мышь)</option>
                    <option value="mobile">Мобильное (Сенсорное)</option>
                </select>
            </div>
            <div class="setting-item">
                <div class="setting-label">Чувствительность:</div>
                <select class="setting-select" id="sensitivity">
                    <option value="low">Низкая</option>
                    <option value="medium" selected>Средняя</option>
                    <option value="high">Высокая</option>
                </select>
            </div>
            <div class="setting-item">
                <div class="setting-label">Автострельба:</div>
                <select class="setting-select" id="autoFire">
                    <option value="on">Включена</option>
                    <option value="off">Выключена</option>
                </select>
            </div>
        </div>
        
        <div class="settings-group">
            <div class="settings-title">Сложность</div>
            <div class="setting-item">
                <div class="setting-label">Уровень сложности:</div>
                <select class="setting-select" id="difficulty">
                    <option value="easy">Легкая</option>
                    <option value="normal" selected>Нормальная</option>
                    <option value="hard">Сложная</option>
                </select>
            </div>
            <div class="setting-item">
                <div class="setting-label">Количество врагов:</div>
                <select class="setting-select" id="enemyCount">
                    <option value="few">Мало</option>
                    <option value="normal" selected>Нормально</option>
                    <option value="many">Много</option>
                </select>
            </div>
        </div>
        
        <div class="settings-group">
            <div class="settings-title">Графика</div>
            <div class="setting-item">
                <div class="setting-label">Качество:</div>
                <select class="setting-select" id="graphics">
                    <option value="low">Низкое</option>
                    <option value="medium" selected>Среднее</option>
                    <option value="high">Высокое</option>
                </select>
            </div>
            <div class="setting-item">
                <div class="setting-label">Эффекты частиц:</div>
                <select class="setting-select" id="particles">
                    <option value="on" selected>Включены</option>
                    <option value="off">Выключены</option>
                </select>
            </div>
        </div>
        
        <div style="margin-top: 30px; display: flex; gap: 20px;">
            <button class="menu-btn" onclick="saveSettings()">💾 СОХРАНИТЬ</button>
            <button class="menu-btn" onclick="hideSettings()">✖ ЗАКРЫТЬ</button>
        </div>
    </div>
    
    <!-- Игровые элементы -->
    <canvas id="gameCanvas"></canvas>
    
    <div id="ui">
        <div>❤ <span class="ui-value" id="health">100</span></div>
        <div>🎯 <span class="ui-value" id="ammo">30</span></div>
        <div>👾 <span class="ui-value" id="enemies">0</span></div>
        <div>⭐ <span class="ui-value" id="score">0</span></div>
    </div>
    
    <!-- Мобильное управление -->
    <div id="mobileControls">
        <div class="joystick-area">
            <div class="joystick" id="joystick"></div>
        </div>
        <div class="action-buttons">
            <div class="action-btn shoot-btn" id="shootBtn">⚡</div>
            <div class="action-btn reload-btn" id="reloadBtn">R</div>
            <div class="action-btn" id="jumpBtn" style="background: rgba(0,255,255,0.7); border-color: #00ffff;">↑</div>
        </div>
    </div>
    
    <div id="crosshair">+</div>
    <div id="message"></div>
    <div id="controls"></div>
    
    <!-- Меню паузы -->
    <div id="pauseMenu">
        <div style="font-size: clamp(24px, 8vw, 48px); color: #00ff00; margin-bottom: 30px;">ПАУЗА</div>
        <button class="menu-btn" onclick="resumeGame()">▶ ПРОДОЛЖИТЬ</button>
        <button class="menu-btn" onclick="restartGame()">🔄 ЗАНОВО</button>
        <button class="menu-btn" onclick="exitToMenu()">🏠 В МЕНЮ</button>
    </div>
    
    <div id="error">
        <div id="errorText"></div>
        <button class="menu-btn" id="retryButton" style="margin-top: 15px;">ПОВТОРИТЬ</button>
    </div>

    <script>
        // Глобальные переменные
        let game = null;
        let settings = {
            controlType: 'auto',
            sensitivity: 'medium',
            autoFire: 'on',
            difficulty: 'normal',
            enemyCount: 'normal',
            graphics: 'medium',
            particles: 'on'
        };
        
        // Определение устройства
        const isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);
        
        // Сохранение настроек
        function saveSettings() {
            settings.controlType = document.getElementById('controlType').value;
            settings.sensitivity = document.getElementById('sensitivity').value;
            settings.autoFire = document.getElementById('autoFire').value;
            settings.difficulty = document.getElementById('difficulty').value;
            settings.enemyCount = document.getElementById('enemyCount').value;
            settings.graphics = document.getElementById('graphics').value;
            settings.particles = document.getElementById('particles').value;
            
            localStorage.setItem('warGameSettings', JSON.stringify(settings));
            showMessage('Настройки сохранены!', 2000);
            hideSettings();
        }
        
        // Загрузка настроек
        function loadSettings() {
            const saved = localStorage.getItem('warGameSettings');
            if (saved) {
                settings = JSON.parse(saved);
            }
            
            // Установка значений в форму
            document.getElementById('controlType').value = settings.controlType;
            document.getElementById('sensitivity').value = settings.sensitivity;
            document.getElementById('autoFire').value = settings.autoFire;
            document.getElementById('difficulty').value = settings.difficulty;
            document.getElementById('enemyCount').value = settings.enemyCount;
            document.getElementById('graphics').value = settings.graphics;
            document.getElementById('particles').value = settings.particles;
            
            // Автоматическое определение управления
            if (settings.controlType === 'auto') {
                settings.controlType = isMobile ? 'mobile' : 'pc';
            }
        }
        
        // Показ настроек
        function showSettings() {
            loadSettings();
            document.getElementById('settingsScreen').style.display = 'flex';
        }
        
        function hideSettings() {
            document.getElementById('settingsScreen').style.display = 'none';
        }
        
        // Инструкция
        function showInstructions() {
            const controlsPC = `Управление на ПК:
• WASD - движение
• Мышь - вращение камеры
• ЛКМ - стрельба
• R - перезарядка
• ПРОБЕЛ - прыжок
• SHIFT - бег
• ESC - пауза`;

            const controlsMobile = `Управление на телефоне:
• Джойстик слева - движение
• Кнопка ⚡ - стрельба
• Кнопка R - перезарядка
• Кнопка ↑ - прыжок
• Двойной тап - пауза`;

            alert(isMobile ? controlsMobile : controlsPC);
        }
        
        // Запуск игры
        function startGame() {
            const loadingProgress = document.getElementById('loadingProgress');
            const loadingText = document.getElementById('loadingText');
            
            loadingProgress.style.width = '0%';
            loadingText.textContent = 'Загрузка...';
            
            const loadInterval = setInterval(() => {
                const currentWidth = parseInt(loadingProgress.style.width);
                if (currentWidth < 100) {
                    loadingProgress.style.width = (currentWidth + 10) + '%';
                    if (currentWidth === 30) loadingText.textContent = 'Настройка управления...';
                    if (currentWidth === 60) loadingText.textContent = 'Генерация врагов...';
                    if (currentWidth === 90) loadingText.textContent = 'Запуск...';
                } else {
                    clearInterval(loadInterval);
                    
                    // Скрываем стартовый экран
                    document.getElementById('startScreen').style.display = 'none';
                    
                    // Показываем игровые элементы
                    document.getElementById('gameCanvas').style.display = 'block';
                    document.getElementById('ui').style.display = 'block';
                    document.getElementById('crosshair').style.display = 'block';
                    document.getElementById('controls').style.display = 'block';
                    
                    // Настройка управления
                    if (settings.controlType === 'mobile') {
                        document.getElementById('mobileControls').style.display = 'block';
                        document.getElementById('controls').textContent = 'Двойной тап для паузы';
                    } else {
                        document.getElementById('controls').textContent = 'ESC - пауза | WASD - движение | Мышь - вращение | ЛКМ - стрельба';
                    }
                    
                    // Запускаем игру
                    try {
                        game = new WarGame();
                        document.getElementById('gameCanvas').focus();
                    } catch (error) {
                        console.error('Ошибка запуска:', error);
                        showError('Ошибка запуска: ' + error.message);
                    }
                }
            }, 100);
        }
        
        // Игровые функции
        function resumeGame() {
            if (game) game.togglePause();
        }
        
        function restartGame() {
            if (game) {
                game.destroy();
                startGame();
            }
        }
        
        function exitToMenu() {
            if (game) {
                game.destroy();
                game = null;
            }
            document.getElementById('pauseMenu').style.display = 'none';
            document.getElementById('startScreen').style.display = 'flex';
            document.getElementById('gameCanvas').style.display = 'none';
            document.getElementById('ui').style.display = 'none';
            document.getElementById('crosshair').style.display = 'none';
            document.getElementById('controls').style.display = 'none';
            document.getElementById('mobileControls').style.display = 'none';
        }
        
        function showError(message) {
            document.getElementById('errorText').textContent = message;
            document.getElementById('error').style.display = 'block';
        }
        
        // Загрузка настроек при старте
        loadSettings();
        
        // Кнопка повтора
        document.getElementById('retryButton').addEventListener('click', function() {
            document.getElementById('error').style.display = 'none';
            location.reload();
        });
        
        // Основной игровой класс
        class WarGame {
            constructor() {
                this.canvas = document.getElementById('gameCanvas');
                this.ctx = this.canvas.getContext('2d');
                this.resizeCanvas();
                
                // Загрузка настроек
                this.controlType = settings.controlType;
                this.sensitivity = this.getSensitivityValue();
                this.autoFire = settings.autoFire === 'on';
                this.graphicsQuality = settings.graphics;
                this.particlesEnabled = settings.particles === 'on';
                
                // Настройки сложности
                this.setDifficulty();
                
                // Игровые переменные
                this.score = 0;
                this.health = 100;
                this.maxHealth = 100;
                this.ammo = 30;
                this.maxAmmo = 30;
                this.enemiesCount = this.getEnemyCount();
                this.killed = 0;
                this.gameOver = false;
                this.paused = false;
                
                // Объекты игры
                this.player = this.createPlayer();
                this.enemies = [];
                this.bullets = [];
                this.enemyBullets = [];
                this.walls = [];
                this.particles = [];
                
                // Управление
                this.keys = {};
                this.mouse = {
                    x: this.canvas.width / 2,
                    y: this.canvas.height / 2,
                    down: false
                };
                
                // Мобильное управление
                this.touch = {
                    joystick: { x: 0, y: 0, active: false },
                    shoot: false,
                    reload: false,
                    jump: false
                };
                
                this.joystickArea = document.querySelector('.joystick-area');
                this.joystick = document.getElementById('joystick');
                this.shootBtn = document.getElementById('shootBtn');
                this.reloadBtn = document.getElementById('reloadBtn');
                this.jumpBtn = document.getElementById('jumpBtn');
                
                // Инициализация
                this.createWalls();
                this.spawnEnemies();
                this.setupControls();
                this.updateUI();
                this.gameLoop();
                
                // Сообщение о запуске
                this.showMessage(this.controlType === 'mobile' ? 
                    'Используйте джойстик для движения' : 
                    'Используйте WASD для движения', 3000);
            }
            
            resizeCanvas() {
                this.canvas.width = window.innerWidth;
                this.canvas.height = window.innerHeight;
            }
            
            getSensitivityValue() {
                switch(settings.sensitivity) {
                    case 'low': return 0.5;
                    case 'high': return 2.0;
                    default: return 1.0;
                }
            }
            
            setDifficulty() {
                switch(settings.difficulty) {
                    case 'easy':
                        this.enemyHealth = 80;
                        this.enemyDamage = 5;
                        this.enemySpeed = 1.5;
                        this.enemyFireRate = 1500;
                        this.enemyAccuracy = 0.7;
                        this.playerSpeed = 6;
                        break;
                    case 'hard':
                        this.enemyHealth = 120;
                        this.enemyDamage = 12;
                        this.enemySpeed = 2.5;
                        this.enemyFireRate = 800;
                        this.enemyAccuracy = 0.9;
                        this.playerSpeed = 4.5;
                        break;
                    default:
                        this.enemyHealth = 100;
                        this.enemyDamage = 8;
                        this.enemySpeed = 2.0;
                        this.enemyFireRate = 1200;
                        this.enemyAccuracy = 0.8;
                        this.playerSpeed = 5.0;
                }
            }
            
            getEnemyCount() {
                switch(settings.enemyCount) {
                    case 'few': return 8;
                    case 'many': return 15;
                    default: return 12;
                }
            }
            
            createPlayer() {
                return {
                    x: this.canvas.width / 2,
                    y: this.canvas.height / 2,
                    size: 20,
                    angle: 0,
                    speed: this.playerSpeed,
                    health: this.health,
                    maxHealth: this.maxHealth,
                    ammo: this.ammo,
                    maxAmmo: this.maxAmmo,
                    lastShot: 0,
                    shotDelay: 200,
                    invincible: 0,
                    reloading: false
                };
            }
            
            createWalls() {
                // Создаем границы
                this.walls.push({ x: 0, y: 0, width: this.canvas.width, height: 20 }); // Верх
                this.walls.push({ x: 0, y: this.canvas.height - 20, width: this.canvas.width, height: 20 }); // Низ
                this.walls.push({ x: 0, y: 0, width: 20, height: this.canvas.height }); // Лево
                this.walls.push({ x: this.canvas.width - 20, y: 0, width: 20, height: this.canvas.height }); // Право
                
                // Создаем случайные препятствия
                for (let i = 0; i < 15; i++) {
                    const size = 40 + Math.random() * 60;
                    this.walls.push({
                        x: 100 + Math.random() * (this.canvas.width - 200 - size),
                        y: 100 + Math.random() * (this.canvas.height - 200 - size),
                        width: size,
                        height: size,
                        color: `rgb(${100 + Math.random() * 100}, ${100 + Math.random() * 100}, ${100 + Math.random() * 100})`
                    });
                }
            }
            
            spawnEnemies() {
                for (let i = 0; i < this.enemiesCount; i++) {
                    this.spawnEnemy();
                }
            }
            
            spawnEnemy() {
                let x, y, valid = false;
                let attempts = 0;
                
                while (!valid && attempts < 50) {
                    x = 100 + Math.random() * (this.canvas.width - 200);
                    y = 100 + Math.random() * (this.canvas.height - 200);
                    
                    const distToPlayer = Math.sqrt(
                        Math.pow(x - this.player.x, 2) + 
                        Math.pow(y - this.player.y, 2)
                    );
                    
                    if (distToPlayer > 200) {
                        valid = true;
                        
                        // Проверяем, не внутри стены
                        for (const wall of this.walls) {
                            if (x > wall.x && x < wall.x + wall.width &&
                                y > wall.y && y < wall.y + wall.height) {
                                valid = false;
                                break;
                            }
                        }
                    }
                    attempts++;
                }
                
                if (valid) {
                    const enemy = {
                        x: x,
                        y: y,
                        size: 18,
                        color: '#ff3300',
                        health: this.enemyHealth,
                        maxHealth: this.enemyHealth,
                        damage: this.enemyDamage,
                        speed: this.enemySpeed * (0.8 + Math.random() * 0.4),
                        angle: 0,
                        lastShot: 0,
                        shotDelay: this.enemyFireRate,
                        state: 'patrol',
                        patrolTarget: { x: x, y: y },
                        lastStateChange: 0,
                        type: Math.random() > 0.7 ? 'sniper' : 'soldier'
                    };
                    
                    this.enemies.push(enemy);
                }
            }
            
            setupControls() {
                // Ресайз окна
                window.addEventListener('resize', () => this.resizeCanvas());
                
                // PC управление
                if (this.controlType === 'pc') {
                    this.setupPCControls();
                }
                
                // Мобильное управление
                if (this.controlType === 'mobile') {
                    this.setupMobileControls();
                }
                
                // Общие обработчики
                document.addEventListener('keydown', (e) => {
                    const key = e.key.toLowerCase();
                    this.keys[key] = true;
                    
                    if (key === 'r') {
                        this.reload();
                    }
                    if (key === 'escape') {
                        this.togglePause();
                    }
                    if (key === ' ') {
                        this.jump();
                    }
                });
                
                document.addEventListener('keyup', (e) => {
                    this.keys[e.key.toLowerCase()] = false;
                });
            }
            
            setupPCControls() {
                // Мышь
                this.canvas.addEventListener('mousemove', (e) => {
                    const rect = this.canvas.getBoundingClientRect();
                    this.mouse.x = e.clientX - rect.left;
                    this.mouse.y = e.clientY - rect.top;
                    
                    this.player.angle = Math.atan2(
                        this.mouse.y - this.player.y,
                        this.mouse.x - this.player.x
                    );
                });
                
                this.canvas.addEventListener('mousedown', (e) => {
                    if (e.button === 0) {
                        this.mouse.down = true;
                        this.shoot();
                        
                        if (this.autoFire) {
                            this.shootInterval = setInterval(() => {
                                if (this.mouse.down && !this.gameOver && !this.paused) {
                                    this.shoot();
                                }
                            }, this.player.shotDelay);
                        }
                    }
                });
                
                this.canvas.addEventListener('mouseup', (e) => {
                    if (e.button === 0) {
                        this.mouse.down = false;
                        if (this.shootInterval) clearInterval(this.shootInterval);
                    }
                });
            }
            
            setupMobileControls() {
                // Джойстик
                let joystickStartX = 0;
                let joystickStartY = 0;
                
                this.joystickArea.addEventListener('touchstart', (e) => {
                    e.preventDefault();
                    const rect = this.joystickArea.getBoundingClientRect();
                    joystickStartX = rect.left + rect.width / 2;
                    joystickStartY = rect.top + rect.height / 2;
                    this.touch.joystick.active = true;
                });
                
                document.addEventListener('touchmove', (e) => {
                    if (!this.touch.joystick.active) return;
                    
                    e.preventDefault();
                    const touch = e.touches[0];
                    
                    let dx = touch.clientX - joystickStartX;
                    let dy = touch.clientY - joystickStartY;
                    const distance = Math.sqrt(dx * dx + dy * dy);
                    const maxDistance = 40;
                    
                    if (distance > maxDistance) {
                        dx = (dx / distance) * maxDistance;
                        dy = (dy / distance) * maxDistance;
                    }
                    
                    this.touch.joystick.x = dx / maxDistance;
                    this.touch.joystick.y = dy / maxDistance;
                    
                    // Обновляем позицию джойстика
                    this.joystick.style.transform = `translate(${dx}px, ${dy}px)`;
                });
                
                document.addEventListener('touchend', (e) => {
                    this.touch.joystick.active = false;
                    this.touch.joystick.x = 0;
                    this.touch.joystick.y = 0;
                    this.joystick.style.transform = 'translate(-50%, -50%)';
                });
                
                // Кнопки действий
                const setupButton = (button, action) => {
                    button.addEventListener('touchstart', (e) => {
                        e.preventDefault();
                        this.touch[action] = true;
                        button.classList.add('btn-pressed');
                        
                        if (action === 'shoot') this.shoot();
                        if (action === 'reload') this.reload();
                        if (action === 'jump') this.jump();
                    });
                    
                    button.addEventListener('touchend', (e) => {
                        e.preventDefault();
                        this.touch[action] = false;
                        button.classList.remove('btn-pressed');
                    });
                };
                
                setupButton(this.shootBtn, 'shoot');
                setupButton(this.reloadBtn, 'reload');
                setupButton(this.jumpBtn, 'jump');
                
                // Двойной тап для паузы
                let lastTap = 0;
                this.canvas.addEventListener('touchend', (e) => {
                    e.preventDefault();
                    const currentTime = new Date().getTime();
                    const tapLength = currentTime - lastTap;
                    
                    if (tapLength < 500 && tapLength > 0) {
                        this.togglePause();
                    }
                    lastTap = currentTime;
                });
                
                // Поворот к касанию
                this.canvas.addEventListener('touchmove', (e) => {
                    if (e.touches.length === 1 && !this.touch.joystick.active) {
                        const rect = this.canvas.getBoundingClientRect();
                        const touch = e.touches[0];
                        this.mouse.x = touch.clientX - rect.left;
                        this.mouse.y = touch.clientY - rect.top;
                        
                        this.player.angle = Math.atan2(
                            this.mouse.y - this.player.y,
                            this.mouse.x - this.player.x
                        );
                    }
                });
            }
            
            update() {
                if (this.gameOver || this.paused) return;
                
                this.updatePlayer();
                this.updateEnemies();
                this.updateBullets();
                this.updateEnemyBullets();
                this.updateParticles();
                
                // Проверка завершения уровня
                if (this.enemies.length === 0 && !this.gameOver) {
                    this.nextLevel();
                }
            }
            
            updatePlayer() {
                if (this.player.invincible > 0) {
                    this.player.invincible--;
                }
                
                if (this.player.reloading) {
                    this.player.reloadTimer--;
                    if (this.player.reloadTimer <= 0) {
                        this.player.ammo = this.player.maxAmmo;
                        this.player.reloading = false;
                        this.updateUI();
                    }
                }
                
                // Движение
                let dx = 0, dy = 0;
                const speed = this.player.speed;
                
                if (this.controlType === 'pc') {
                    if (this.keys['w'] || this.keys['ц']) dy -= speed;
                    if (this.keys['s'] || this.keys['ы']) dy += speed;
                    if (this.keys['a'] || this.keys['ф']) dx -= speed;
                    if (this.keys['d'] || this.keys['в']) dx += speed;
                } else if (this.controlType === 'mobile') {
                    dx = this.touch.joystick.x * speed;
                    dy = this.touch.joystick.y * speed;
                }
                
                // Автострельба для мобильных
                if (this.controlType === 'mobile' && this.autoFire && this.touch.shoot) {
                    this.shoot();
                }
                
                // Сохраняем старую позицию
                const oldX = this.player.x;
                const oldY = this.player.y;
                
                // Пробное перемещение
                this.player.x += dx;
                this.player.y += dy;
                
                // Проверка коллизий со стенами
                for (const wall of this.walls) {
                    if (this.checkCollision(this.player, wall)) {
                        this.player.x = oldX;
                        this.player.y = oldY;
                        break;
                    }
                }
                
                // Границы экрана
                this.player.x = Math.max(this.player.size, Math.min(this.canvas.width - this.player.size, this.player.x));
                this.player.y = Math.max(this.player.size, Math.min(this.canvas.height - this.player.size, this.player.y));
            }
            
            updateEnemies() {
                for (let i = this.enemies.length - 1; i >= 0; i--) {
                    const enemy = this.enemies[i];
                    
                    // Расстояние до игрока
                    const dx = this.player.x - enemy.x;
                    const dy = this.player.y - enemy.y;
                    const dist = Math.sqrt(dx * dx + dy * dy);
                    
                    // ИИ врага
                    if (dist < 400) { // Дистанция обнаружения
                        // Преследование
                        if (dist > 150) {
                            enemy.x += (dx / dist) * enemy.speed;
                            enemy.y += (dy / dist) * enemy.speed;
                        }
                        
                        // Стрельба
                        const now = Date.now();
                        if (dist < 300 && now - enemy.lastShot > enemy.shotDelay) {
                            this.enemyShoot(enemy);
                            enemy.lastShot = now;
                        }
                        
                        // Поворот к игроку
                        enemy.angle = Math.atan2(dy, dx);
                        
                        // Проверка коллизий
                        this.checkEnemyCollision(enemy);
                    } else {
                        // Патрулирование
                        if (enemy.state !== 'patrol' || Date.now() - enemy.lastStateChange > 5000) {
                            enemy.state = 'patrol';
                            enemy.lastStateChange = Date.now();
                            enemy.patrolTarget = {
                                x: enemy.x + (Math.random() * 200 - 100),
                                y: enemy.y + (Math.random() * 200 - 100)
                            };
                        }
                        
                        // Движение к точке патрулирования
                        const pdx = enemy.patrolTarget.x - enemy.x;
                        const pdy = enemy.patrolTarget.y - enemy.y;
                        const pdist = Math.sqrt(pdx * pdx + pdy * pdy);
                        
                        if (pdist > 10) {
                            enemy.x += (pdx / pdist) * enemy.speed * 0.5;
                            enemy.y += (pdy / pdist) * enemy.speed * 0.5;
                            enemy.angle = Math.atan2(pdy, pdx);
                        }
                    }
                    
                    // Обновление массива
                    this.enemies[i] = enemy;
                }
            }
            
            enemyShoot(enemy) {
                // Точность стрельбы в зависимости от типа врага
                let accuracy = this.enemyAccuracy;
                if (enemy.type === 'sniper') accuracy = 0.95;
                
                // Добавляем случайность в прицеливание
                const angleVariation = (1 - accuracy) * Math.PI / 4;
                const finalAngle = enemy.angle + (Math.random() * 2 - 1) * angleVariation;
                
                this.enemyBullets.push({
                    x: enemy.x + Math.cos(enemy.angle) * 20,
                    y: enemy.y + Math.sin(enemy.angle) * 20,
                    angle: finalAngle,
                    speed: 8,
                    size: 6,
                    color: '#ff0000',
                    life: 150,
                    damage: enemy.damage,
                    owner: enemy
                });
                
                // Эффект выстрела
                this.createParticles(
                    enemy.x + Math.cos(enemy.angle) * 15,
                    enemy.y + Math.sin(enemy.angle) * 15,
                    3, '#ff5500'
                );
            }
            
            checkEnemyCollision(enemy) {
                for (const wall of this.walls) {
                    if (this.checkCollision(enemy, wall)) {
                        const pushX = enemy.x - (wall.x + wall.width/2);
                        const pushY = enemy.y - (wall.y + wall.height/2);
                        const pushDist = Math.sqrt(pushX * pushX + pushY * pushY);
                        
                        if (pushDist > 0) {
                            enemy.x += (pushX / pushDist) * 3;
                            enemy.y += (pushY / pushDist) * 3;
                        }
                        break;
                    }
                }
            }
            
            updateBullets() {
                for (let i = this.bullets.length - 1; i >= 0; i--) {
                    const bullet = this.bullets[i];
                    
                    bullet.x += Math.cos(bullet.angle) * bullet.speed;
                    bullet.y += Math.sin(bullet.angle) * bullet.speed;
                    bullet.life--;
                    
                    // Проверка попадания во врагов
                    for (let j = this.enemies.length - 1; j >= 0; j--) {
                        const enemy = this.enemies[j];
                        const dx = bullet.x - enemy.x;
                        const dy = bullet.y - enemy.y;
                        const dist = Math.sqrt(dx * dx + dy * dy);
                        
                        if (dist < bullet.size + enemy.size) {
                            // Попадание
                            enemy.health -= 25;
                            this.createParticles(enemy.x, enemy.y, 5, '#ffff00');
                            
                            if (enemy.health <= 0) {
                                // Уничтожение врага
                                this.createParticles(enemy.x, enemy.y, 15, '#ff5500');
                                this.enemies.splice(j, 1);
                                this.killed++;
                                this.score += 100;
                                this.enemiesCount--;
                            }
                            
                            this.bullets.splice(i, 1);
                            this.updateUI();
                            break;
                        }
                    }
                    
                    // Столкновение со стенами
                    if (i < this.bullets.length) {
                        for (const wall of this.walls) {
                            if (bullet.x > wall.x && bullet.x < wall.x + wall.width &&
                                bullet.y > wall.y && bullet.y < wall.y + wall.height) {
                                this.bullets.splice(i, 1);
                                this.createParticles(bullet.x, bullet.y, 3, '#ff8800');
                                break;
                            }
                        }
                    }
                    
                    // Удаление старых пуль
                    if (i < this.bullets.length && bullet.life <= 0) {
                        this.bullets.splice(i, 1);
                    }
                }
            }
            
            updateEnemyBullets() {
                for (let i = this.enemyBullets.length - 1; i >= 0; i--) {
                    const bullet = this.enemyBullets[i];
                    
                    bullet.x += Math.cos(bullet.angle) * bullet.speed;
                    bullet.y += Math.sin(bullet.angle) * bullet.speed;
                    bullet.life--;
                    
                    // Проверка попадания в игрока
                    const dx = bullet.x - this.player.x;
                    const dy = bullet.y - this.player.y;
                    const dist = Math.sqrt(dx * dx + dy * dy);
                    
                    if (dist < bullet.size + this.player.size && this.player.invincible === 0) {
                        this.player.health -= bullet.damage;
                        this.player.invincible = 30;
                        this.createParticles(this.player.x, this.player.y, 10, '#ff0000');
                        this.enemyBullets.splice(i, 1);
                        
                        if (this.player.health <= 0) {
                            this.endGame(false);
                        }
                        
                        this.updateUI();
                    }
                    
                    // Столкновение со стенами
                    if (i < this.enemyBullets.length) {
                        for (const wall of this.walls) {
                            if (bullet.x > wall.x && bullet.x < wall.x + wall.width &&
                                bullet.y > wall.y && bullet.y < wall.y + wall.height) {
                                this.enemyBullets.splice(i, 1);
                                this.createParticles(bullet.x, bullet.y, 3, '#ff5500');
                                break;
                            }
                        }
                    }
                    
                    // Удаление старых пуль
                    if (i < this.enemyBullets.length && bullet.life <= 0) {
                        this.enemyBullets.splice(i, 1);
                    }
                }
            }
            
            updateParticles() {
                if (!this.particlesEnabled) return;
                
                for (let i = this.particles.length - 1; i >= 0; i--) {
                    const p = this.particles[i];
                    
                    p.x += p.vx;
                    p.y += p.vy;
                    p.vy += 0.1;
                    p.life--;
                    
                    if (p.life <= 0) {
                        this.particles.splice(i, 1);
                    }
                }
            }
            
            shoot() {
                if (this.gameOver || this.paused || this.player.ammo <= 0 || this.player.reloading) return;
                
                this.player.ammo--;
                
                this.bullets.push({
                    x: this.player.x + Math.cos(this.player.angle) * 25,
                    y: this.player.y + Math.sin(this.player.angle) * 25,
                    angle: this.player.angle,
                    speed: 15,
                    size: 5,
                    color: '#ffff00',
                    life: 120,
                    damage: 25
                });
                
                this.createParticles(
                    this.player.x + Math.cos(this.player.angle) * 20,
                    this.player.y + Math.sin(this.player.angle) * 20,
                    5, '#ffff00'
                );
                
                this.updateUI();
            }
            
            reload() {
                if (this.gameOver || this.paused || this.player.reloading) return;
                
                this.player.reloading = true;
                this.player.reloadTimer = 60; // 1 секунда при 60 FPS
                this.showMessage("ПЕРЕЗАРЯДКА...", 1000);
            }
            
            jump() {
                this.createParticles(this.player.x, this.player.y, 10, '#00ffff');
            }
            
            createParticles(x, y, count, color) {
                if (!this.particlesEnabled) return;
                
                for (let i = 0; i < count; i++) {
                    this.particles.push({
                        x: x,
                        y: y,
                        vx: Math.random() * 4 - 2,
                        vy: Math.random() * 4 - 2,
                        size: Math.random() * 3 + 1,
                        color: color,
                        life: 20 + Math.random() * 20
                    });
                }
            }
            
            checkCollision(obj1, obj2) {
                const dx = obj1.x - (obj2.x + obj2.width/2);
                const dy = obj1.y - (obj2.y + obj2.height/2);
                const distance = Math.sqrt(dx * dx + dy * dy);
                
                return distance < obj1.size + Math.min(obj2.width, obj2.height)/2;
            }
            
            nextLevel() {
                this.enemiesCount = this.getEnemyCount();
                this.spawnEnemies();
                this.showMessage(`ВОЛНА ${Math.floor(this.killed/this.getEnemyCount()) + 1}`, 2000);
                
                // Восстанавливаем здоровье
                this.player.health = Math.min(this.player.maxHealth, this.player.health + 20);
                this.player.ammo = this.player.maxAmmo;
                this.updateUI();
            }
            
            updateUI() {
                document.getElementById('health').textContent = Math.max(0, this.player.health);
                document.getElementById('ammo').textContent = this.player.reloading ? '...' : this.player.ammo;
                document.getElementById('enemies').textContent = this.enemies.length;
                document.getElementById('score').textContent = this.score;
                
                // Цвет здоровья
                const healthEl = document.getElementById('health');
                if (this.player.health > 60) {
                    healthEl.style.color = '#00ff00';
                } else if (this.player.health > 30) {
                    healthEl.style.color = '#ffff00';
                } else {
                    healthEl.style.color = '#ff0000';
                }
            }
            
            showMessage(text, duration = 2000) {
                const messageEl = document.getElementById('message');
                messageEl.textContent = text;
                messageEl.style.display = 'block';
                
                setTimeout(() => {
                    messageEl.style.display = 'none';
                }, duration);
            }
            
            togglePause() {
                this.paused = !this.paused;
                if (this.paused) {
                    document.getElementById('pauseMenu').style.display = 'flex';
                } else {
                    document.getElementById('pauseMenu').style.display = 'none';
                }
            }
            
            endGame(isVictory) {
                this.gameOver = true;
                
                setTimeout(() => {
                    const restart = confirm(
                        `Игра окончена!\n` +
                        `Убито врагов: ${this.killed}\n` +
                        `Счет: ${this.score}\n\n` +
                        `Начать заново?`
                    );
                    
                    if (restart) {
                        this.destroy();
                        startGame();
                    }
                }, 1000);
            }
            
            draw() {
                // Очистка canvas
                this.ctx.fillStyle = '#001122';
                this.ctx.fillRect(0, 0, this.canvas.width, this.canvas.height);
                
                // Рисуем стены
                for (const wall of this.walls) {
                    this.ctx.fillStyle = wall.color || '#666666';
                    this.ctx.fillRect(wall.x, wall.y, wall.width, wall.height);
                    
                    // Тень
                    this.ctx.strokeStyle = '#000000';
                    this.ctx.lineWidth = 2;
                    this.ctx.strokeRect(wall.x, wall.y, wall.width, wall.height);
                }
                
                // Рисуем врагов
                for (const enemy of this.enemies) {
                    this.ctx.save();
                    this.ctx.translate(enemy.x, enemy.y);
                    this.ctx.rotate(enemy.angle);
                    
                    // Тело врага
                    this.ctx.fillStyle = enemy.color;
                    this.ctx.beginPath();
                    this.ctx.moveTo(enemy.size, 0);
                    this.ctx.lineTo(-enemy.size, -enemy.size/2);
                    this.ctx.lineTo(-enemy.size, enemy.size/2);
                    this.ctx.closePath();
                    this.ctx.fill();
                    
                    // Обводка
                    this.ctx.strokeStyle = '#000000';
                    this.ctx.lineWidth = 2;
                    this.ctx.stroke();
                    
                    // Прицел снайпера
                    if (enemy.type === 'sniper') {
                        this.ctx.fillStyle = '#000000';
                        this.ctx.fillRect(enemy.size * 0.7, -1, 5, 2);
                    }
                    
                    this.ctx.restore();
                    
                    // Полоска здоровья
                    const healthPercent = enemy.health / enemy.maxHealth;
                    this.ctx.fillStyle = '#000000';
                    this.ctx.fillRect(enemy.x - 15, enemy.y - enemy.size - 10, 30, 5);
                    
                    if (healthPercent > 0.5) {
                        this.ctx.fillStyle = '#00ff00';
                    } else if (healthPercent > 0.25) {
                        this.ctx.fillStyle = '#ffff00';
                    } else {
                        this.ctx.fillStyle = '#ff0000';
                    }
                    this.ctx.fillRect(enemy.x - 14, enemy.y - enemy.size - 9, 28 * healthPercent, 3);
                }
                
                // Рисуем пули врагов
                for (const bullet of this.enemyBullets) {
                    this.ctx.fillStyle = bullet.color;
                    this.ctx.beginPath();
                    this.ctx.arc(bullet.x, bullet.y, bullet.size, 0, Math.PI * 2);
                    this.ctx.fill();
                    
                    // Свечение
                    this.ctx.shadowColor = bullet.color;
                    this.ctx.shadowBlur = 10;
                    this.ctx.fill();
                    this.ctx.shadowBlur = 0;
                }
                
                // Рисуем пули игрока
                for (const bullet of this.bullets) {
                    this.ctx.fillStyle = bullet.color;
                    this.ctx.beginPath();
                    this.ctx.arc(bullet.x, bullet.y, bullet.size, 0, Math.PI * 2);
                    this.ctx.fill();
                }
                
                // Рисуем частицы
                for (const p of this.particles) {
                    this.ctx.fillStyle = p.color;
                    this.ctx.globalAlpha = p.life / 40;
                    this.ctx.beginPath();
                    this.ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                    this.ctx.fill();
                }
                this.ctx.globalAlpha = 1;
                
                // Рисуем игрока
                this.ctx.save();
                this.ctx.translate(this.player.x, this.player.y);
                this.ctx.rotate(this.player.angle);
                
                // Тело игрока
                this.ctx.fillStyle = '#0066ff';
                this.ctx.beginPath();
                this.ctx.moveTo(this.player.size, 0);
                this.ctx.lineTo(-this.player.size, -this.player.size/2);
                this.ctx.lineTo(-this.player.size, this.player.size/2);
                this.ctx.closePath();
                this.ctx.fill();
                
                // Обводка игрока
                this.ctx.strokeStyle = '#ffffff';
                this.ctx.lineWidth = 2;
                this.ctx.stroke();
                
                // Мигание при неуязвимости
                if (this.player.invincible > 0 && this.player.invincible % 10 < 5) {
                    this.ctx.strokeStyle = '#ffff00';
                    this.ctx.lineWidth = 3;
                    this.ctx.stroke();
                }
                
                // Прицел на игроке
                this.ctx.fillStyle = '#00ff00';
                this.ctx.beginPath();
                this.ctx.arc(this.player.size * 0.7, 0, 3, 0, Math.PI * 2);
                this.ctx.fill();
                
                this.ctx.restore();
                
                // Мигание при низком здоровье
                if (this.player.health < 30) {
                    const blink = Math.sin(Date.now() / 100) > 0;
                    if (blink) {
                        this.ctx.fillStyle = 'rgba(255, 0, 0, 0.3)';
                        this.ctx.fillRect(0, 0, this.canvas.width, this.canvas.height);
                    }
                }
                
                // Полоска здоровья игрока в углу
                const healthPercent = this.player.health / this.player.maxHealth;
                this.ctx.fillStyle = '#000000';
                this.ctx.fillRect(10, 10, 200, 20);
                this.ctx.fillStyle = healthPercent > 0.5 ? '#00ff00' : healthPercent > 0.25 ? '#ffff00' : '#ff0000';
                this.ctx.fillRect(12, 12, 196 * healthPercent, 16);
                
                // Полоска патронов
                const ammoPercent = this.player.reloading ? 0 : this.player.ammo / this.player.maxAmmo;
                this.ctx.fillStyle = '#000000';
                this.ctx.fillRect(10, 40, 150, 15);
                this.ctx.fillStyle = this.player.reloading ? '#ff8800' : '#ffff00';
                this.ctx.fillRect(12, 42, 146 * ammoPercent, 11);
                
                // Текст перезарядки
                if (this.player.reloading) {
                    this.ctx.fillStyle = '#ffff00';
                    this.ctx.font = 'bold 16px Arial';
                    this.ctx.fillText('ПЕРЕЗАРЯДКА', 170, 55);
                }
            }
            
            gameLoop() {
                if (!this.gameOver) {
                    this.update();
                    this.draw();
                }
                
                requestAnimationFrame(() => this.gameLoop());
            }
            
            destroy() {
                if (this.shootInterval) clearInterval(this.shootInterval);
                this.enemies = [];
                this.bullets = [];
                this.enemyBullets = [];
                this.particles = [];
            }
        }
        
        // Блокировка контекстного меню
        document.addEventListener('contextmenu', function(e) {
            e.preventDefault();
        });
        
        // Предупреждение при закрытии
        window.addEventListener('beforeunload', function(e) {
            if (game && !game.gameOver) {
                e.preventDefault();
                e.returnValue = 'Игра еще не завершена. Вы уверены, что хотите уйти?';
            }
        });
        
        // Автоматический фокус на canvas
        document.getElementById('gameCanvas').addEventListener('click', function() {
            this.focus();
        });
        
        // Адаптация для мобильных
        if (isMobile) {
            // Убираем hover эффекты на мобильных
            document.querySelectorAll('.menu-btn').forEach(btn => {
                btn.style.cursor = 'default';
            });
            
            // Предотвращаем масштабирование при двойном тапе
            let lastTouchEnd = 0;
            document.addEventListener('touchend', function(event) {
                const now = (new Date()).getTime();
                if (now - lastTouchEnd <= 300) {
                    event.preventDefault();
                }
                lastTouchEnd = now;
            }, false);
        }
    </script>
</body>
</html>
