# -...
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>신비로운 타로 월드</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+KR:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto+Serif+KR', serif;
            background: linear-gradient(135deg, #0f172a 0%, #1e1b4b 100%);
            color: #e2e8f0;
        }
        .tarot-card {
            perspective: 1000px;
            width: 160px;
            height: 280px;
            cursor: pointer;
        }
        .tarot-card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            text-align: center;
            transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
            transform-style: preserve-3d;
        }
        .tarot-card.flipped .tarot-card-inner {
            transform: rotateY(180deg);
        }
        .tarot-card-front, .tarot-card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            border-radius: 0.75rem;
            border: 2px solid #6366f1;
        }
        .tarot-card-back {
            background: #1e1b4b url('https://www.transparenttextures.com/patterns/dark-matter.png');
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 0 15px rgba(99, 102, 241, 0.3);
        }
        .tarot-card-front {
            background: #fff;
            color: #1e1b4b;
            transform: rotateY(180deg);
            display: flex;
            flex-direction: column;
            padding: 1rem;
        }
        .shuffling {
            animation: shuffle 0.5s infinite;
        }
        @keyframes shuffle {
            0% { transform: translate(0, 0); }
            25% { transform: translate(10px, -5px) rotate(2deg); }
            50% { transform: translate(-10px, 5px) rotate(-2deg); }
            75% { transform: translate(5px, 5px) rotate(1deg); }
            100% { transform: translate(0, 0); }
        }
        .glass-panel {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center py-12 px-4">

    <div class="max-w-4xl w-full text-center mb-12">
        <h1 class="text-5xl font-bold text-indigo-300 mb-4 drop-shadow-lg">✨ 신비로운 타로 월드</h1>
        <p class="text-indigo-100 text-lg opacity-80">마음을 가라앉히고, 오늘의 운명을 확인해보세요.</p>
    </div>

    <!-- Step 1: Category Selection -->
    <div id="step-category" class="grid grid-cols-2 md:grid-cols-4 gap-4 w-full max-w-4xl">
        <button onclick="selectCategory('연애운')" class="glass-panel p-6 rounded-2xl hover:bg-indigo-900/40 transition group">
            <span class="text-4xl block mb-2 group-hover:scale-110 transition">❤️</span>
            <span class="font-bold">연애운</span>
        </button>
        <button onclick="selectCategory('직장운')" class="glass-panel p-6 rounded-2xl hover:bg-indigo-900/40 transition group">
            <span class="text-4xl block mb-2 group-hover:scale-110 transition">💼</span>
            <span class="font-bold">직장운</span>
        </button>
        <button onclick="selectCategory('재물운')" class="glass-panel p-6 rounded-2xl hover:bg-indigo-900/40 transition group">
            <span class="text-4xl block mb-2 group-hover:scale-110 transition">💰</span>
            <span class="font-bold">재물운</span>
        </button>
        <button onclick="selectCategory('총운')" class="glass-panel p-6 rounded-2xl hover:bg-indigo-900/40 transition group">
            <span class="text-4xl block mb-2 group-hover:scale-110 transition">🌟</span>
            <span class="font-bold">총운</span>
        </button>
    </div>

    <!-- Step 2: Card Selection -->
    <div id="step-draw" class="hidden flex flex-col items-center">
        <h2 id="draw-title" class="text-2xl font-bold mb-8 text-indigo-200"></h2>
        <div id="deck" class="flex justify-center items-center h-80 w-full relative mb-12">
            <!-- Shuffling Cards will be here -->
        </div>
        <p class="text-indigo-300 animate-pulse">가장 마음이 끌리는 카드를 선택하세요</p>
    </div>

    <!-- Step 3: Result Analysis -->
    <div id="step-result" class="hidden w-full max-w-2xl bg-white/5 p-8 rounded-3xl glass-panel relative overflow-hidden">
        <div id="capture-area" class="p-4">
            <div class="flex flex-col md:flex-row gap-8 items-center md:items-start mb-8">
                <div id="result-card-container" class="tarot-card flipped">
                    <div class="tarot-card-inner">
                        <div class="tarot-card-front shadow-2xl">
                            <div id="result-card-emoji" class="text-6xl my-4">🃏</div>
                            <h3 id="result-card-name" class="text-xl font-bold mb-2">카드 이름</h3>
                            <div class="text-xs uppercase tracking-widest text-indigo-500 font-bold border-t pt-2">Major Arcana</div>
                        </div>
                    </div>
                </div>
                <div class="flex-1 text-left">
                    <div id="result-tag" class="inline-block px-3 py-1 bg-indigo-600 text-xs rounded-full mb-2">연애운</div>
                    <h2 id="result-summary" class="text-3xl font-bold text-white mb-4">운명적인 만남의 시작</h2>
                    <div id="result-description" class="text-indigo-100 leading-relaxed space-y-4 text-lg">
                        <!-- Description text goes here -->
                    </div>
                </div>
            </div>
            <div class="border-t border-white/10 pt-6 mt-6 flex justify-between items-center">
                <div class="text-sm text-indigo-400 italic">"운명은 정해진 것이 아니라 만들어가는 것입니다."</div>
                <div class="text-xs opacity-50">Tarot World AI Interpretation</div>
            </div>
        </div>
        
        <div class="flex gap-4 mt-8">
            <button onclick="resetGame()" class="flex-1 py-4 bg-indigo-800 hover:bg-indigo-700 text-white rounded-xl transition font-bold">다시 보기</button>
            <button onclick="saveResult()" class="flex-1 py-4 bg-white text-indigo-900 hover:bg-gray-100 rounded-xl transition font-bold">결과 저장하기</button>
        </div>
    </div>

    <script>
        const cards = [
            { name: "바보 (The Fool)", emoji: "🤡", meaning: "새로운 시작, 자유로움, 모험, 순수성", detail: "당신 앞에는 무궁무진한 가능성이 열려 있습니다. 두려움 없이 발을 내딛으세요." },
            { name: "마법사 (The Magician)", emoji: "🪄", meaning: "창의성, 의지, 능력, 실현", detail: "모든 준비는 끝났습니다. 당신의 능력을 믿고 계획을 행동으로 옮기세요." },
            { name: "고위 여사제 (The High Priestess)", emoji: "🌙", meaning: "직관, 신비, 내면의 목소리", detail: "지혜가 필요한 시기입니다. 겉모습보다 직관과 꿈의 메시지에 귀를 기울이세요." },
            { name: "여황제 (The Empress)", emoji: "👑", meaning: "풍요, 모성, 자연, 번영", detail: "당신의 삶에 풍요로움이 찾아옵니다. 사랑과 물질적 안정을 누릴 준비를 하세요." },
            { name: "황제 (The Emperor)", emoji: "⚔️", meaning: "권위, 구조, 안정, 리더십", detail: "질서와 안정이 중요한 시점입니다. 확고한 의지로 상황을 통제하고 이끌어 가세요." },
            { name: "교황 (The Hierophant)", emoji: "⛪", meaning: "전통, 교육, 영적 지혜", detail: "전통적인 가치나 멘토의 조언이 큰 힘이 될 것입니다. 배움에 열중하세요." },
            { name: "연인 (The Lovers)", emoji: "💖", meaning: "사랑, 조화, 관계, 선택", detail: "중요한 선택의 기로에 있습니다. 가슴이 시키는 대로, 진심을 다해 선택하세요." },
            { name: "전차 (The Chariot)", emoji: "🏇", meaning: "승리, 결단력, 전진, 성공", detail: "장애물을 극복하고 나아갈 힘이 있습니다. 목표를 향해 끝까지 집중력을 잃지 마세요." },
            { name: "정의 (Justice)", emoji: "⚖️", meaning: "공정함, 진실, 인과응보", detail: "객관적인 판단이 필요한 시기입니다. 당신의 행동에 대한 공정한 보상이 따를 것입니다." },
            { name: "은둔자 (The Hermit)", emoji: "🕯️", meaning: "성찰, 고독, 내면의 탐구", detail: "잠시 멈춰 서서 스스로를 돌아보세요. 해답은 당신의 내면에 이미 존재합니다." },
            { name: "운명의 수레바퀴 (Wheel of Fortune)", emoji: "🎡", meaning: "변화, 행운, 전환점", detail: "거스를 수 없는 변화의 흐름이 시작됩니다. 행운의 기회를 놓치지 마세요." },
            { name: "힘 (Strength)", emoji: "🦁", meaning: "용기, 부드러운 힘, 인내", detail: "강압적인 힘보다는 인내와 부드러움이 상황을 해결하는 열쇠가 됩니다." },
            { name: "절제 (Temperance)", emoji: "🍶", meaning: "균형, 조화, 인내, 평화", detail: "극단보다는 중도를 지키세요. 서로 다른 것들을 잘 섞어 조화를 이루는 지혜가 필요합니다." },
            { name: "별 (The Star)", emoji: "⭐", meaning: "희망, 영감, 치유, 평온", detail: "어둠 속에서 빛나는 별처럼 당신의 꿈이 실현될 징조입니다. 긍정의 힘을 믿으세요." },
            { name: "태양 (The Sun)", emoji: "☀️", meaning: "기쁨, 성공, 활력, 긍정", detail: "당신의 앞길이 환하게 밝아집니다. 최고의 성공과 에너지가 당신과 함께할 것입니다." },
            { name: "심판 (Judgement)", emoji: "🎺", meaning: "부활, 소명, 결단, 보상", detail: "과거의 노력에 대한 결과가 나타납니다. 새로운 삶으로 나아갈 두 번째 기회가 찾아옵니다." },
            { name: "세계 (The World)", emoji: "🌍", meaning: "완성, 성취, 여정의 끝", detail: "하나의 주기가 완성되었습니다. 성공적인 마무리와 함께 새로운 차원으로 도약하세요." }
        ];

        const interpretations = {
            "연애운": ["새로운 인연의 시작이 보입니다.", "서로의 진심을 확인하는 시간을 가지세요.", "과거의 아픔을 딛고 성숙한 사랑을 할 때입니다.", "상대방에 대한 배려가 깊어지는 시기입니다."],
            "직장운": ["승진이나 프로젝트의 성공이 예상됩니다.", "주변 동료와의 협동이 중요한 성과를 낼 것입니다.", "새로운 기술을 배우거나 이직의 기회가 올 수 있습니다.", "당신의 능력을 인정받는 결정적인 순간이 옵니다."],
            "재물운": ["예상치 못한 보너스나 수익이 기대됩니다.", "투자보다는 저축과 관리가 필요한 시점입니다.", "막혔던 자금 흐름이 원활하게 풀릴 것입니다.", "지출 관리에 유의하면 큰 부를 쌓을 기초가 마련됩니다."],
            "총운": ["모든 일이 순조롭게 풀리는 하루입니다.", "자신감을 가지고 계획했던 일을 실행하세요.", "주변의 도움으로 어려운 난관을 극복할 것입니다.", "오늘은 당신이 주인공이 되는 날입니다."]
        };

        let selectedCategory = "";

        function selectCategory(cat) {
            selectedCategory = cat;
            document.getElementById('step-category').classList.add('hidden');
            document.getElementById('step-draw').classList.remove('hidden');
            document.getElementById('draw-title').innerText = `${cat}에 집중하며 카드를 섞고 있습니다...`;
            
            initDeck();
        }

        function initDeck() {
            const deck = document.getElementById('deck');
            deck.innerHTML = '';
            
            // Create 3 overlapping cards for shuffle effect
            for(let i=0; i<5; i++) {
                const card = document.createElement('div');
                card.className = `tarot-card absolute shuffling`;
                card.style.left = `calc(50% - 80px + ${i*2}px)`;
                card.style.top = `${i*2}px`;
                card.innerHTML = `
                    <div class="tarot-card-inner">
                        <div class="tarot-card-back">
                            <div class="w-12 h-20 border border-indigo-400/30 rounded flex items-center justify-center">
                                <div class="text-2xl opacity-20">✨</div>
                            </div>
                        </div>
                    </div>
                `;
                deck.appendChild(card);
            }

            setTimeout(() => {
                deck.innerHTML = '';
                // Spread out 3 selectable cards
                const positions = [-180, 0, 180];
                positions.forEach((pos, idx) => {
                    const card = document.createElement('div');
                    card.className = `tarot-card absolute transition-all duration-500 hover:-translate-y-4`;
                    card.style.left = `calc(50% - 80px + ${pos}px)`;
                    card.innerHTML = `
                        <div class="tarot-card-inner">
                            <div class="tarot-card-back">
                                <div class="w-12 h-20 border border-indigo-400 rounded flex items-center justify-center">
                                    <div class="text-2xl">🔮</div>
                                </div>
                            </div>
                        </div>
                    `;
                    card.onclick = () => revealCard();
                    deck.appendChild(card);
                });
                document.getElementById('draw-title').innerText = `${selectedCategory}에 대한 답을 줄 카드를 하나 선택하세요.`;
            }, 2000);
        }

        function revealCard() {
            const randomCard = cards[Math.floor(Math.random() * cards.length)];
            const randomInterp = interpretations[selectedCategory][Math.floor(Math.random() * interpretations[selectedCategory].length)];
            
            document.getElementById('result-card-emoji').innerText = randomCard.emoji;
            document.getElementById('result-card-name').innerText = randomCard.name;
            document.getElementById('result-tag').innerText = selectedCategory;
            document.getElementById('result-summary').innerText = randomInterp;
            
            document.getElementById('result-description').innerHTML = `
                <p><strong>카드 키워드:</strong> ${randomCard.meaning}</p>
                <p>${randomCard.detail}</p>
                <p class="pt-4 border-t border-white/5 font-light">지금 이 카드가 당신에게 온 것은 우연이 아닙니다. ${selectedCategory}의 흐름에서 ${randomCard.name}는 당신이 현재 가진 에너지가 ${randomCard.meaning}와 깊게 연결되어 있음을 암시합니다.</p>
            `;

            document.getElementById('step-draw').classList.add('hidden');
            document.getElementById('step-result').classList.remove('hidden');
        }

        function resetGame() {
            document.getElementById('step-result').classList.add('hidden');
            document.getElementById('step-category').classList.remove('hidden');
        }

        function saveResult() {
            const captureArea = document.getElementById('capture-area');
            html2canvas(captureArea, {
                backgroundColor: '#1e1b4b',
                scale: 2
            }).then(canvas => {
                const link = document.createElement('a');
                link.download = `나의_타로운세_${new Date().toLocaleDateString()}.png`;
                link.href = canvas.toDataURL();
                link.click();
            });
        }
    </script>
</body>
</html>
