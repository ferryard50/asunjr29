
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Joker Roma - Imperial Deluxe Edition</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700;900&family=Poppins:wght@300;400;600&display=swap');

        :root {
            --gold: #ffd700;
            --roman-red: #8b0000;
        }

        body {
            background: radial-gradient(circle at center, #2d0000 0%, #000000 100%);
            color: white;
            font-family: 'Poppins', sans-serif;
            min-height: 100vh;
            overflow-x: hidden;
            display: flex;
            flex-direction: column;
            align-items: center;
            touch-action: manipulation;
        }

        .font-roman { font-family: 'Cinzel', serif; }

        .canvas-wrapper {
            position: relative;
            background: #000;
            border: 4px solid #b8860b;
            border-radius: 12px;
            box-shadow: 0 0 50px rgba(0,0,0,0.9), inset 0 0 30px rgba(255, 215, 0, 0.15);
            overflow: hidden;
            width: 100%;
            max-width: 900px;
            aspect-ratio: 900 / 480;
        }

        .btn-gold {
            background: linear-gradient(180deg, #ffe066 0%, #b8860b 50%, #8b6508 100%);
            color: #1a1000;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5), inset 0 2px 2px rgba(255,255,255,0.6);
            transition: all 0.1s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .btn-gold:active:not(:disabled) { transform: scale(0.92); }
        .btn-gold:disabled { filter: grayscale(1) opacity-0.4; cursor: not-allowed; }

        .coin-particle {
            position: fixed;
            width: 20px;
            height: 20px;
            background: radial-gradient(circle, #ffe066 0%, #b8860b 100%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 1000;
            animation: fall 1.2s cubic-bezier(0.25, 0.46, 0.45, 0.94) forwards;
            border: 1px solid #7a5a07;
        }

        @keyframes fall {
            0% { transform: translateY(-50px) rotate(0deg) scale(1); opacity: 1; }
            100% { transform: translateY(110vh) rotate(720deg) scale(0.5); opacity: 0; }
        }

        .glow-text { text-shadow: 0 0 15px rgba(255, 215, 0, 0.7), 0 0 5px rgba(255, 255, 255, 0.3); }
        
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #1a1a1a; }
        ::-webkit-scrollbar-thumb { background: #b8860b; border-radius: 10px; }
    </style>
</head>
<body class="p-2 md:p-6 select-none">

    <header class="w-full max-w-5xl flex flex-wrap justify-between items-center gap-4 mb-6 p-4 bg-zinc-900/90 rounded-2xl border border-white/10 backdrop-blur-xl shadow-2xl">
        <div class="flex items-center gap-3">
            <div class="w-12 h-12 bg-gradient-to-tr from-yellow-700 to-yellow-300 rounded-lg flex items-center justify-center shadow-lg border border-yellow-500/50">
                <i data-lucide="shield" class="text-black w-7 h-7"></i>
            </div>
            <div class="hidden sm:block">
                <h1 class="text-xl font-roman font-bold text-yellow-500 glow-text">ROMA IMPERIAL</h1>
                <p class="text-[8px] tracking-[0.3em] text-gray-400 font-bold uppercase">Engine v4.0 Deluxe</p>
            </div>
        </div>

        <div class="flex gap-3">
            <div class="bg-black/80 border border-yellow-600/40 rounded-xl px-4 py-2 min-w-[130px] shadow-inner">
                <div class="text-[9px] text-yellow-500 font-bold uppercase flex justify-between items-center">
                    Saldo <i data-lucide="coins" size="10"></i>
                </div>
                <div id="balance-display" class="text-xl font-roman font-bold text-white tracking-wide">5,000</div>
            </div>
            <div class="bg-black/80 border border-blue-600/40 rounded-xl px-4 py-2 min-w-[110px] shadow-inner">
                <div class="text-[9px] text-blue-400 font-bold uppercase flex justify-between items-center">
                    Menang <i data-lucide="trophy" size="10"></i>
                </div>
                <div id="last-win-display" class="text-xl font-roman font-bold text-blue-200">0</div>
            </div>
        </div>
    </header>

    <main class="w-full max-w-5xl">
        <div class="canvas-wrapper mb-6 relative group">
            <canvas id="slotCanvas" width="900" height="480" class="w-full h-auto block"></canvas>
            
            <div id="win-overlay" class="absolute inset-0 flex items-center justify-center pointer-events-none opacity-0 transition-all duration-700 scale-150 z-50">
                <div class="text-center bg-black/60 backdrop-blur-md p-10 rounded-3xl border-2 border-yellow-500/50">
                    <h2 class="text-6xl md:text-8xl font-roman font-black text-yellow-500 glow-text italic leading-none">BIG WIN!</h2>
                    <p id="win-amount-text" class="text-4xl md:text-6xl font-bold text-white mt-4 drop-shadow-lg">0</p>
                </div>
            </div>

            <div id="no-balance-msg" class="absolute inset-0 bg-black/80 flex flex-col items-center justify-center opacity-0 pointer-events-none transition-opacity duration-300 z-40">
                <p class="text-yellow-500 font-roman text-2xl mb-4">Saldo Tidak Cukup</p>
                <button onclick="toggleModal('deposit-modal', true)" class="px-6 py-2 bg-yellow-600 text-black font-bold rounded-lg uppercase text-sm">Isi Ulang Gratis</button>
            </div>
        </div>

        <div class="bg-zinc-900/95 p-4 md:p-6 rounded-[2.5rem] border-t-4 border-yellow-600 shadow-2xl">
            <div class="grid grid-cols-3 md:grid-cols-5 gap-6 items-center">
                
                <div class="col-span-1 flex flex-col items-center gap-2">
                    <span class="text-[10px] text-zinc-500 font-black uppercase tracking-widest">Total Bet</span>
                    <div class="flex items-center bg-black/50 rounded-2xl border border-zinc-700 p-1.5 w-full justify-between">
                        <button onclick="changeBet(-10)" class="w-10 h-10 rounded-xl bg-zinc-800 hover:bg-zinc-700 flex items-center justify-center transition"><i data-lucide="minus" size="16"></i></button>
                        <span id="bet-display" class="px-2 font-roman font-bold text-yellow-500 text-lg">10</span>
                        <button onclick="changeBet(10)" class="w-10 h-10 rounded-xl bg-zinc-800 hover:bg-zinc-700 flex items-center justify-center transition"><i data-lucide="plus" size="16"></i></button>
                    </div>
                </div>

                <div class="hidden md:flex col-span-1 flex-col items-center gap-3">
                    <button id="turbo-btn" onclick="toggleTurbo()" class="w-full text-[11px] py-2 rounded-xl border border-zinc-700 font-black transition flex items-center justify-center gap-2 bg-zinc-800/50">
                        <i data-lucide="zap" size="12"></i> TURBO: <span id="turbo-status" class="text-zinc-500">OFF</span>
                    </button>
                    <button id="auto-btn" onclick="toggleAuto()" class="w-full text-[11px] py-2 rounded-xl border border-zinc-700 font-black transition flex items-center justify-center gap-2 bg-zinc-800/50">
                        <i data-lucide="repeat" size="12"></i> AUTO: <span id="auto-status" class="text-zinc-500">OFF</span>
                    </button>
                </div>

                <div class="col-span-1 flex justify-center">
                    <button id="spin-btn" onclick="handleSpin()" class="btn-gold w-24 h-24 md:w-32 md:h-32 rounded-full flex flex-col items-center justify-center border-[6px] border-black/30 group active:scale-90">
                        <i data-lucide="refresh-cw" id="spin-icon" class="w-10 h-10 md:w-12 md:h-12 mb-1 transition-transform duration-300"></i>
                        <span class="text-[10px] md:text-xs font-black uppercase tracking-tighter">Mulai Spin</span>
                    </button>
                </div>

                <div class="col-span-1 flex flex-col items-center gap-3">
                    <button onclick="toggleModal('info-modal', true)" class="w-12 h-12 rounded-2xl bg-zinc-800 border border-zinc-700 flex items-center justify-center shadow-lg hover:bg-zinc-700 transition">
                        <i data-lucide="book-open" size="20" class="text-yellow-500"></i>
                    </button>
                    <button class="md:hidden text-[9px] font-bold text-zinc-500 uppercase">Paytable</button>
                </div>

                <div class="col-span-3 md:col-span-1 flex md:flex-col gap-3 mt-4 md:mt-0">
                    <button onclick="toggleModal('deposit-modal', true)" class="flex-1 bg-emerald-800 hover:bg-emerald-700 border-b-4 border-emerald-950 px-4 py-3 rounded-2xl text-[10px] font-black uppercase flex items-center justify-center gap-2 transition active:border-b-0 active:translate-y-1">
                        <i data-lucide="plus-circle" size="16"></i> Isi Saldo
                    </button>
                    <button onclick="resetGame()" class="flex-1 bg-zinc-800 hover:bg-zinc-700 border-b-4 border-zinc-950 px-4 py-3 rounded-2xl text-[10px] font-black uppercase flex items-center justify-center gap-2 transition active:border-b-0 active:translate-y-1">
                        <i data-lucide="rotate-ccw" size="16"></i> Reset Game
                    </button>
                </div>
            </div>
        </div>
    </main>

    <!-- Paytable Modal -->
    <div id="info-modal" class="hidden fixed inset-0 z-[100] bg-black/95 backdrop-blur-xl flex items-center justify-center p-6">
        <div class="bg-zinc-900 border-t-4 border-yellow-500 w-full max-w-md rounded-[2rem] p-8 shadow-2xl">
            <h3 class="text-3xl font-roman text-yellow-500 mb-6 text-center tracking-widest">TABEL PEMBAYARAN</h3>
            <div class="space-y-3">
                <div class="flex items-center justify-between p-3 bg-zinc-800/50 rounded-xl">
                    <div class="flex items-center gap-3"><span class="text-3xl">🏛️</span> <span class="font-bold">Coliseum</span></div>
                    <span class="text-yellow-500 font-roman">x500</span>
                </div>
                <div class="flex items-center justify-between p-3 bg-zinc-800/50 rounded-xl">
                    <div class="flex items-center gap-3"><span class="text-3xl">🦁</span> <span class="font-bold">Lion Roma</span></div>
                    <span class="text-yellow-500 font-roman">x200</span>
                </div>
                <div class="flex items-center justify-between p-3 bg-zinc-800/50 rounded-xl">
                    <div class="flex items-center gap-3"><span class="text-3xl">⚔️</span> <span class="font-bold">Dual Blade</span></div>
                    <span class="text-yellow-500 font-roman">x100</span>
                </div>
                <div class="flex items-center justify-between p-3 bg-zinc-800/50 rounded-xl">
                    <div class="flex items-center gap-3"><span class="text-3xl">🛡️</span> <span class="font-bold">Royal Shield</span></div>
                    <span class="text-yellow-500 font-roman">x50</span>
                </div>
                <div class="mt-6 p-4 border border-zinc-800 rounded-2xl text-[10px] text-zinc-400 italic space-y-2">
                    <p>* Joker 🃏 menggantikan semua simbol.</p>
                    <p>* Kemenangan dihitung dari paling kiri ke kanan.</p>
                </div>
            </div>
            <button onclick="toggleModal('info-modal', false)" class="w-full mt-8 py-3 bg-zinc-800 hover:bg-zinc-700 rounded-xl text-xs font-black uppercase">Tutup Tabel</button>
        </div>
    </div>

    <!-- Deposit Modal -->
    <div id="deposit-modal" class="hidden fixed inset-0 z-[100] bg-black/90 backdrop-blur-md flex items-center justify-center p-6">
        <div class="bg-zinc-900 border-t-4 border-emerald-500 w-full max-w-sm rounded-[2rem] p-8 shadow-2xl">
            <h3 class="text-2xl font-roman text-emerald-400 mb-2 text-center">REFILL SALDO</h3>
            <p class="text-[10px] text-zinc-500 text-center mb-6 italic">Hanya simulasi.</p>
            <div class="grid gap-4">
                <button onclick="refill(5000)" class="p-4 bg-zinc-800 rounded-2xl hover:bg-zinc-700 flex justify-between items-center transition">
                    <span class="font-bold">5,000 Saldo</span>
                    <span class="bg-emerald-500/10 text-emerald-400 text-[10px] px-2 py-1 rounded-lg">GRATIS</span>
                </button>
                <button onclick="refill(20000)" class="p-4 bg-zinc-800 rounded-2xl hover:bg-zinc-700 flex justify-between items-center transition">
                    <span class="font-bold">20,000 Saldo</span>
                    <span class="bg-emerald-500/10 text-emerald-400 text-[10px] px-2 py-1 rounded-lg">GRATIS</span>
                </button>
            </div>
            <button onclick="toggleModal('deposit-modal', false)" class="w-full mt-8 py-2 text-zinc-500 hover:text-white uppercase text-[10px] font-black transition">Batalkan</button>
        </div>
    </div>

    <script>
        lucide.createIcons();

        const canvas = document.getElementById('slotCanvas');
        const ctx = canvas.getContext('2d');
        const SYMBOLS_DATA = {
            '🏛️': { val: 500, weight: 1 },
            '🦁': { val: 200, weight: 2 },
            '⚔️': { val: 100, weight: 4 },
            '🛡️': { val: 50,  weight: 6 },
            '🏺': { val: 25,  weight: 8 },
            '🍇': { val: 15,  weight: 12 },
            '💎': { val: 10,  weight: 15 }
        };
        const SYMBOL_KEYS = Object.keys(SYMBOLS_DATA);
        const WILD = '🃏';
        const REEL_COUNT = 5;
        const ROW_COUNT = 3;
        const REEL_WIDTH = canvas.width / REEL_COUNT;
        const SYMBOL_HEIGHT = canvas.height / ROW_COUNT;

        const PAYLINES = [
            [1, 1, 1, 1, 1], // Horizontal Tengah
            [0, 0, 0, 0, 0], // Atas
            [2, 2, 2, 2, 2], // Bawah
            [0, 1, 2, 1, 0], // V
            [2, 1, 0, 1, 2], // V Terbalik
            [0, 0, 1, 2, 2], // Tangga
            [2, 2, 1, 0, 0], // Tangga Kebalik
            [1, 0, 1, 2, 1], // Zigzag
            [1, 2, 1, 0, 1]  // Zigzag Kebalik
        ];

        let state = {
            balance: parseInt(localStorage.getItem('roma_balance')) || 5000,
            bet: 10,
            isSpinning: false,
            isAuto: false,
            isTurbo: false,
            lastWin: 0,
            reels: []
        };

        // Init Reels
        function initReels() {
            state.reels = [];
            for (let i = 0; i < REEL_COUNT; i++) {
                state.reels.push({
                    x: i * REEL_WIDTH,
                    symbols: Array.from({length: 15}, () => getRandomSymbol()),
                    offset: 0,
                    speed: 0,
                    targetOffset: 0,
                    spinning: false
                });
            }
        }

        function getRandomSymbol() {
            if (Math.random() < 0.05) return WILD;
            const pool = [];
            SYMBOL_KEYS.forEach(k => {
                for(let i=0; i<SYMBOLS_DATA[k].weight; i++) pool.push(k);
            });
            return pool[Math.floor(Math.random() * pool.length)];
        }

        function spawnCoins() {
            for (let i = 0; i < 20; i++) {
                const coin = document.createElement('div');
                coin.className = 'coin-particle';
                coin.style.left = Math.random() * 100 + 'vw';
                coin.style.animationDelay = (Math.random() * 0.5) + 's';
                document.body.appendChild(coin);
                setTimeout(() => coin.remove(), 2000);
            }
        }

        function toggleModal(id, show) {
            document.getElementById(id).classList.toggle('hidden', !show);
        }

        function updateUI() {
            document.getElementById('balance-display').innerText = state.balance.toLocaleString();
            document.getElementById('bet-display').innerText = state.bet.toLocaleString();
            document.getElementById('last-win-display').innerText = state.lastWin.toLocaleString();
            localStorage.setItem('roma_balance', state.balance);
            
            const spinBtn = document.getElementById('spin-btn');
            const spinIcon = document.getElementById('spin-icon');
            
            if (state.isSpinning) {
                spinIcon.classList.add('animate-spin');
                spinBtn.disabled = true;
            } else {
                spinIcon.classList.remove('animate-spin');
                spinBtn.disabled = false;
            }

            const noBalance = document.getElementById('no-balance-msg');
            if (state.balance < state.bet && !state.isSpinning) {
                noBalance.style.opacity = '1';
                noBalance.style.pointerEvents = 'auto';
            } else {
                noBalance.style.opacity = '0';
                noBalance.style.pointerEvents = 'none';
            }
        }

        function changeBet(amt) {
            if (state.isSpinning) return;
            const next = state.bet + amt;
            if (next >= 10 && next <= 1000) {
                state.bet = next;
                updateUI();
            }
        }

        function toggleTurbo() {
            state.isTurbo = !state.isTurbo;
            document.getElementById('turbo-status').innerText = state.isTurbo ? 'ON' : 'OFF';
            document.getElementById('turbo-status').className = state.isTurbo ? 'text-yellow-400' : 'text-zinc-500';
        }

        function toggleAuto() {
            state.isAuto = !state.isAuto;
            document.getElementById('auto-status').innerText = state.isAuto ? 'ON' : 'OFF';
            document.getElementById('auto-status').className = state.isAuto ? 'text-yellow-400' : 'text-zinc-500';
            if (state.isAuto && !state.isSpinning) handleSpin();
        }

        function refill(amt) {
            state.balance += amt;
            updateUI();
            toggleModal('deposit-modal', false);
        }

        function resetGame() {
            if (state.isSpinning) return;
            state.balance = 5000;
            state.lastWin = 0;
            updateUI();
        }

        async function handleSpin() {
            if (state.isSpinning || state.balance < state.bet) return;

            state.isSpinning = true;
            state.balance -= state.bet;
            state.lastWin = 0;
            updateUI();

            const spinDuration = state.isTurbo ? 300 : 1200;
            const stopDelay = state.isTurbo ? 50 : 200;

            state.reels.forEach((reel, i) => {
                reel.spinning = true;
                reel.speed = state.isTurbo ? 80 : 45;
                
                setTimeout(() => {
                    reel.targetOffset = Math.ceil(reel.offset / SYMBOL_HEIGHT) * SYMBOL_HEIGHT;
                    reel.spinning = false;
                }, spinDuration + (i * stopDelay));
            });

            checkSpinEnd();
        }

        function checkSpinEnd() {
            const stillSpinning = state.reels.some(r => r.spinning || r.speed > 0);
            if (stillSpinning) {
                requestAnimationFrame(checkSpinEnd);
            } else {
                calculateWins();
                state.isSpinning = false;
                updateUI();
                if (state.isAuto) setTimeout(handleSpin, 1000);
            }
        }

        function calculateWins() {
            const grid = [];
            fo
