<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Game Pembangunan Kota</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            color: #334155;
            flex-direction: column;
            gap: 1rem;
        }
        canvas {
            background-color: #e2e8f0;
            border: 2px solid #94a3b8;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            border-radius: 0.5rem;
            cursor: crosshair;
        }
        .info-box {
            position: absolute;
            background-color: rgba(255, 255, 255, 0.9);
            border: 1px solid #cbd5e1;
            padding: 8px;
            border-radius: 0.5rem;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            pointer-events: none;
            z-index: 1000;
            min-width: 150px;
            transition: opacity 0.2s ease-in-out;
        }
    </style>
</head>
<body class="bg-gray-100 p-8 flex flex-col items-center justify-center">

    <div class="text-center mb-4">
        <h1 class="text-3xl font-bold mb-2">Simulasi Kota 2D Sederhana</h1>
        <p class="text-gray-600">Tekan 'M' untuk Pindah, 'B' untuk Bangun, 'X' untuk Hancurkan. Gunakan panah atau WASD untuk bergerak.</p>
    </div>

    <div class="relative w-full max-w-4xl flex justify-center">
        <canvas id="gameCanvas" width="800" height="600" class="w-full h-auto max-w-full"></canvas>
        <div id="infoBox" class="info-box hidden opacity-0"></div>
    </div>

    <div id="statusPanel" class="w-full max-w-4xl text-lg text-center font-bold mb-4 p-2 bg-slate-200 rounded-lg shadow-inner">
        Uang: <span id="moneyDisplay">1000</span>
    </div>

    <div class="mt-4 flex flex-col sm:flex-row gap-2 flex-wrap justify-center">
        <button id="modeButton" class="px-4 py-2 bg-blue-500 text-white font-bold rounded-lg shadow-md hover:bg-blue-600 transition-colors">Mode: Pindah</button>
        <button id="houseButton" class="px-4 py-2 bg-green-500 text-white font-bold rounded-lg shadow-md hover:bg-green-600 transition-colors">Bangun Rumah (H)</button>
        <button id="parkButton" class="px-4 py-2 bg-purple-500 text-white font-bold rounded-lg shadow-md hover:bg-purple-600 transition-colors">Bangun Taman (P)</button>
        <button id="storeButton" class="px-4 py-2 bg-amber-500 text-white font-bold rounded-lg shadow-md hover:bg-amber-600 transition-colors">Bangun Toko (T)</button>
        <button id="destroyButton" class="px-4 py-2 bg-red-500 text-white font-bold rounded-lg shadow-md hover:bg-red-600 transition-colors">Hancurkan (X)</button>
    </div>

    <script>
        // Mendapatkan elemen canvas dan konteks gambar 2D
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const infoBox = document.getElementById('infoBox');
        const moneyDisplay = document.getElementById('moneyDisplay');

        // Menyesuaikan ukuran canvas agar responsif
        function resizeCanvas() {
            canvas.width = Math.min(800, window.innerWidth - 40);
            canvas.height = canvas.width * 0.75;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        // Variabel-variabel game
        const gridSize = 40;
        let mapOffset = { x: 0, y: 0 };
        const buildings = [];
        let mode = 'move'; // 'move', 'build', atau 'destroy'
        let buildingType = 'house';

        // Sistem mata uang
        let money = 1000;
        let lastIncomeTime = Date.now();
        const incomeInterval = 3000; // Pendapatan setiap 3 detik

        // Biaya dan Pendapatan Bangunan
        const buildingStats = {
            house: { cost: 100, income: 10 },
            park: { cost: 50, income: 0 },
            store: { cost: 200, income: 0 } // Pendapatan toko akan dihitung dari profitabilitas
        };

        // Objek pemain
        const player = {
            x: 0,
            y: 0,
            width: gridSize * 0.7,
            height: gridSize * 0.7,
            speed: 5,
            color: '#ef4444' // Merah
        };

        // Fungsi untuk memperbarui tampilan uang
        function updateMoneyDisplay() {
            moneyDisplay.textContent = money;
        }

        // Fungsi untuk menggambar kotak bergaris (grid)
        function drawGrid() {
            ctx.strokeStyle = '#94a3b8';
            ctx.lineWidth = 1;
            const screenGridSizeX = Math.ceil(canvas.width / gridSize) + 1;
            const screenGridSizeY = Math.ceil(canvas.height / gridSize) + 1;

            // Menggambar garis vertikal
            for (let x = 0; x < screenGridSizeX; x++) {
                const drawX = (x * gridSize) - (mapOffset.x % gridSize);
                ctx.beginPath();
                ctx.moveTo(drawX, 0);
                ctx.lineTo(drawX, canvas.height);
                ctx.stroke();
            }

            // Menggambar garis horizontal
            for (let y = 0; y < screenGridSizeY; y++) {
                const drawY = (y * gridSize) - (mapOffset.y % gridSize);
                ctx.beginPath();
                ctx.moveTo(0, drawY);
                ctx.lineTo(canvas.width, drawY);
                ctx.stroke();
            }
        }

        // Fungsi untuk menggambar bangunan
        function drawBuildings() {
            buildings.forEach(building => {
                const drawX = building.x - mapOffset.x;
                const drawY = building.y - mapOffset.y;

                if (drawX + gridSize < 0 || drawX > canvas.width || drawY + gridSize < 0 || drawY > canvas.height) {
                    return; // Lewati jika di luar layar
                }

                ctx.fillStyle = building.color;
                ctx.fillRect(drawX, drawY, gridSize, gridSize);
                ctx.strokeStyle = '#334155';
                ctx.strokeRect(drawX, drawY, gridSize, gridSize);
            });
        }
        
        // Fungsi untuk menghitung kebutuhan warga berdasarkan bangunan di sekitarnya
        function calculateNeeds() {
            buildings.forEach(building => {
                const nearbyBuildings = buildings.filter(b => {
                    const distanceX = Math.abs(building.x - b.x);
                    const distanceY = Math.abs(building.y - b.y);
                    return b.id !== building.id && distanceX <= gridSize * 3 && distanceY <= gridSize * 3;
                });
                
                // Logika untuk rumah
                if (building.type === 'house') {
                    const nearbyParks = nearbyBuildings.filter(b => b.type === 'park').length;
                    building.needs.happiness = Math.min(100, Math.floor(nearbyParks * 15 + 50));
                }
                
                // Logika untuk toko
                if (building.type === 'store') {
                    const nearbyHouses = nearbyBuildings.filter(b => b.type === 'house').length;
                    building.needs.profitability = Math.min(100, nearbyHouses * 20); // Setiap rumah meningkatkan profitabilitas 20%
                }
            });
        }

        // Fungsi untuk menggambar pemain
        function drawPlayer() {
            const playerScreenX = player.x - mapOffset.x;
            const playerScreenY = player.y - mapOffset.y;
            ctx.fillStyle = player.color;
            ctx.fillRect(playerScreenX, playerScreenY, player.width, player.height);
        }

        // Fungsi untuk menangani input keyboard
        let keys = {};
        document.addEventListener('keydown', (e) => {
            keys[e.key] = true;
            // Mengubah mode dengan tombol 'M', 'B', atau 'X'
            if (e.key.toLowerCase() === 'm') {
                mode = 'move';
                updateModeButton();
                updateAllButtons();
            }
            if (e.key.toLowerCase() === 'b') {
                mode = 'build';
                updateModeButton();
                updateAllButtons();
            }
            if (e.key.toLowerCase() === 'x') {
                mode = 'destroy';
                updateModeButton();
                updateAllButtons();
            }
            // Mengganti jenis bangunan dengan 'H', 'P', dan 'T' hanya di mode 'build'
            if (mode === 'build' && e.key.toLowerCase() === 'h') {
                buildingType = 'house';
                updateBuildingButtons();
            }
            if (mode === 'build' && e.key.toLowerCase() === 'p') {
                buildingType = 'park';
                updateBuildingButtons();
            }
            if (mode === 'build' && e.key.toLowerCase() === 't') {
                buildingType = 'store';
                updateBuildingButtons();
            }
        });
        document.addEventListener('keyup', (e) => {
            keys[e.key] = false;
        });

        // Fungsi untuk memperbarui posisi pemain dan peta
        function update() {
            // Gerakan pemain hanya jika mode 'move'
            if (mode === 'move') {
                let moveX = 0;
                let moveY = 0;
                if (keys['ArrowUp'] || keys['w']) moveY -= player.speed;
                if (keys['ArrowDown'] || keys['s']) moveY += player.speed;
                if (keys['ArrowLeft'] || keys['a']) moveX -= player.speed;
                if (keys['ArrowRight'] || keys['d']) moveX += player.speed;

                // Pergerakan peta berdasarkan posisi pemain
                const playerScreenX = player.x - mapOffset.x;
                const playerScreenY = player.y - mapOffset.y;

                const edgeBuffer = 200; // Jarak dari tepi layar untuk menggeser peta

                if (playerScreenX + moveX < edgeBuffer) mapOffset.x -= player.speed;
                if (playerScreenX + moveX > canvas.width - edgeBuffer) mapOffset.x += player.speed;
                if (playerScreenY + moveY < edgeBuffer) mapOffset.y -= player.speed;
                if (playerScreenY + moveY > canvas.height - edgeBuffer) mapOffset.y += player.speed;
                
                player.x += moveX;
                player.y += moveY;

                // Memastikan pemain tidak keluar dari batas "dunia" yang besar
                const worldSize = 5000;
                player.x = Math.max(0, Math.min(worldSize - player.width, player.x));
                player.y = Math.max(0, Math.min(worldSize - player.height, player.y));
            }

            // Menghitung pendapatan
            const now = Date.now();
            if (now - lastIncomeTime > incomeInterval) {
                let totalIncome = 0;
                buildings.forEach(b => {
                    if (b.type === 'house') {
                        totalIncome += buildingStats.house.income;
                    } else if (b.type === 'store') {
                        // Toko mendapatkan pendapatan berdasarkan profitabilitas
                        totalIncome += Math.floor(buildingStats.store.cost * (b.needs.profitability / 100));
                    }
                });
                money += totalIncome;
                lastIncomeTime = now;
                updateMoneyDisplay();
            }
        }

        // Fungsi untuk menggambar ulang semua elemen game
        function draw() {
            ctx.fillStyle = '#f8fafc'; // Latar belakang abu-abu muda
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            drawGrid();
            drawBuildings();
            drawPlayer();

            // Tampilkan info box jika pemain berada di atas bangunan
            const playerTileX = Math.floor(player.x / gridSize);
            const playerTileY = Math.floor(player.y / gridSize);
            let buildingFound = null;
            buildings.forEach(b => {
                if (Math.floor(b.x / gridSize) === playerTileX && Math.floor(b.y / gridSize) === playerTileY) {
                    buildingFound = b;
                }
            });

            if (buildingFound) {
                let infoText = `
                    <h3 class="font-bold text-lg mb-1">${buildingFound.name}</h3>
                    <p>Posisi: (${Math.floor(buildingFound.x/gridSize)}, ${Math.floor(buildingFound.y/gridSize)})</p>
                `;
                if (buildingFound.type === 'house') {
                    infoText += `<p>Kebahagiaan Warga: ${buildingFound.needs.happiness}%</p>`;
                } else if (buildingFound.type === 'store') {
                    infoText += `<p>Profitabilitas: ${buildingFound.needs.profitability}%</p>`;
                }

                infoBox.innerHTML = infoText;
                infoBox.style.left = `${(player.x - mapOffset.x) + player.width + 10}px`;
                infoBox.style.top = `${(player.y - mapOffset.y) - infoBox.offsetHeight}px`;
                infoBox.classList.remove('hidden');
                infoBox.classList.add('opacity-100');
            } else {
                infoBox.classList.remove('opacity-100');
                infoBox.classList.add('hidden');
            }
        }

        // Loop utama game
        function gameLoop() {
            update();
            draw();
            requestAnimationFrame(gameLoop);
        }
        gameLoop();

        // Tangani klik mouse untuk mode 'build' dan 'destroy'
        canvas.addEventListener('click', (e) => {
            const rect = canvas.getBoundingClientRect();
            const scaleX = canvas.width / rect.width;
            const scaleY = canvas.height / rect.height;
            const mouseX = (e.clientX - rect.left) * scaleX;
            const mouseY = (e.clientY - rect.top) * scaleY;
            const tileX = Math.floor((mouseX + mapOffset.x) / gridSize);
            const tileY = Math.floor((mouseY + mapOffset.y) / gridSize);

            if (mode === 'build') {
                const existingBuilding = buildings.find(b =>
                    Math.floor(b.x / gridSize) === tileX && Math.floor(b.y / gridSize) === tileY
                );

                const cost = buildingStats[buildingType].cost;
                if (!existingBuilding && money >= cost) {
                    const newBuilding = {
                        id: Date.now(),
                        x: tileX * gridSize,
                        y: tileY * gridSize,
                        type: buildingType,
                        name: buildingType === 'house' ? 'Rumah' : (buildingType === 'park' ? 'Taman' : 'Toko'),
                        color: buildingType === 'house' ? '#fde047' : (buildingType === 'park' ? '#22c55e' : '#f59e0b'),
                        cost: cost,
                        needs: buildingType === 'house' ? { happiness: 0 } : (buildingType === 'store' ? { profitability: 0 } : {})
                    };
                    
                    money -= cost;
                    buildings.push(newBuilding);
                    calculateNeeds(); // Hitung ulang kebutuhan setelah membangun
                    updateMoneyDisplay();
                } else if (existingBuilding) {
                    // Tampilkan pesan jika sudah ada bangunan di sana
                    infoBox.innerHTML = `<p class="text-red-500">Sudah ada bangunan di sini!</p>`;
                    infoBox.classList.remove('hidden');
                    infoBox.classList.add('opacity-100');
                    setTimeout(() => infoBox.classList.remove('opacity-100'), 1000);
                } else if (money < cost) {
                    // Tampilkan pesan jika uang tidak cukup
                    infoBox.innerHTML = `<p class="text-red-500">Uang tidak cukup! Biaya: ${cost}</p>`;
                    infoBox.classList.remove('hidden');
                    infoBox.classList.add('opacity-100');
                    setTimeout(() => infoBox.classList.remove('opacity-100'), 1000);
                }
            } else if (mode === 'destroy') {
                const buildingIndex = buildings.findIndex(b =>
                    Math.floor(b.x / gridSize) === tileX && Math.floor(b.y / gridSize) === tileY
                );

                if (buildingIndex !== -1) {
                    const destroyedBuilding = buildings.splice(buildingIndex, 1)[0];
                    money += destroyedBuilding.cost * 0.5; // Kembalikan 50% biaya saat dihancurkan
                    calculateNeeds(); // Hitung ulang kebutuhan setelah menghancurkan
                    updateMoneyDisplay();
                }
            }
        });

        // Tangani tombol UI
        const modeButton = document.getElementById('modeButton');
        const houseButton = document.getElementById('houseButton');
        const parkButton = document.getElementById('parkButton');
        const storeButton = document.getElementById('storeButton');
        const destroyButton = document.getElementById('destroyButton');

        // Fungsi untuk menonaktifkan semua tombol kecuali tombol mode utama
        function disableAllButtons() {
            const allButtons = [houseButton, parkButton, storeButton, destroyButton];
            allButtons.forEach(btn => btn.classList.add('bg-gray-400', 'pointer-events-none'));
        }

        // Fungsi untuk mengaktifkan semua tombol pembangunan
        function enableBuildButtons() {
            houseButton.classList.remove('bg-gray-400', 'pointer-events-none');
            parkButton.classList.remove('bg-gray-400', 'pointer-events-none');
            storeButton.classList.remove('bg-gray-400', 'pointer-events-none');
        }

        // Fungsi untuk mengupdate tampilan semua tombol
        function updateAllButtons() {
            disableAllButtons();
            
            if (mode === 'move') {
                // Semua tombol non-aktif
            } else if (mode === 'build') {
                enableBuildButtons();
                updateBuildingButtons();
            } else if (mode === 'destroy') {
                // Hanya tombol hancurkan yang aktif
                destroyButton.classList.remove('bg-gray-400', 'pointer-events-none');
            }
        }

        function updateModeButton() {
            if (mode === 'move') {
                modeButton.textContent = 'Mode: Pindah';
                modeButton.classList.remove('bg-red-500', 'bg-purple-500');
                modeButton.classList.add('bg-blue-500');
            } else if (mode === 'build') {
                modeButton.textContent = 'Mode: Bangun';
                modeButton.classList.remove('bg-blue-500', 'bg-purple-500');
                modeButton.classList.add('bg-red-500');
            } else if (mode === 'destroy') {
                modeButton.textContent = 'Mode: Hancurkan';
                modeButton.classList.remove('bg-blue-500', 'bg-red-500');
                modeButton.classList.add('bg-purple-500');
            }
        }
        
        function updateBuildingButtons() {
            houseButton.classList.remove('bg-green-500', 'bg-gray-400');
            parkButton.classList.remove('bg-purple-500', 'bg-gray-400');
            storeButton.classList.remove('bg-amber-500', 'bg-gray-400');

            if (buildingType === 'house') {
                houseButton.classList.add('bg-green-500');
                parkButton.classList.add('bg-gray-400');
                storeButton.classList.add('bg-gray-400');
            } else if (buildingType === 'park') {
                houseButton.classList.add('bg-gray-400');
                parkButton.classList.add('bg-purple-500');
                storeButton.classList.add('bg-gray-400');
            } else if (buildingType === 'store') {
                houseButton.classList.add('bg-gray-400');
                parkButton.classList.add('bg-gray-400');
                storeButton.classList.add('bg-amber-500');
            }
        }

        // Event listeners untuk tombol
        modeButton.addEventListener('click', () => {
            if (mode === 'move') mode = 'build';
            else if (mode === 'build') mode = 'destroy';
            else if (mode === 'destroy') mode = 'move';
            
            updateModeButton();
            updateAllButtons();
        });

        houseButton.addEventListener('click', () => {
            mode = 'build';
            buildingType = 'house';
            updateModeButton();
            updateAllButtons();
        });
        parkButton.addEventListener('click', () => {
            mode = 'build';
            buildingType = 'park';
            updateModeButton();
            updateAllButtons();
        });
        storeButton.addEventListener('click', () => {
            mode = 'build';
            buildingType = 'store';
            updateModeButton();
            updateAllButtons();
        });
        destroyButton.addEventListener('click', () => {
            mode = 'destroy';
            updateModeButton();
            updateAllButtons();
        });

        updateMoneyDisplay();
        updateModeButton();
        updateAllButtons();
        
    </script>
</body>
</html>
