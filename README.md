# engquiz- 
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grammar Galaxy - Interactive Quiz</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Fredoka for fun game titles, Inter for clean English text, Cairo for Arabic names -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;800&family=Fredoka:wght@500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Tone.js for procedural sound effects without external assets -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <!-- Canvas Confetti for celebration -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <style>
        body {
            font-family: 'Inter', sans-serif;
            background: radial-gradient(circle at top left, #1e1b4b, #0f172a, #020617);
            min-height: 100vh;
            color: #f8fafc;
            overflow-x: hidden;
        }

        .font-game {
            font-family: 'Fredoka', sans-serif;
        }

        .font-arabic {
            font-family: 'Cairo', sans-serif;
        }

        /* Animated Starfield Background */
        .stars-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            background-image: 
                radial-gradient(2px 2px at 20px 30px, #ffffff, rgba(0,0,0,0)),
                radial-gradient(2px 2px at 40px 70px, #a5b4fc, rgba(0,0,0,0)),
                radial-gradient(2px 2px at 50px 160px, #fbcfe8, rgba(0,0,0,0)),
                radial-gradient(2px 2px at 90px 40px, #ffffff, rgba(0,0,0,0)),
                radial-gradient(2px 2px at 130px 80px, #bae6fd, rgba(0,0,0,0)),
                radial-gradient(2px 2px at 160px 120px, #ffffff, rgba(0,0,0,0));
            background-repeat: repeat;
            background-size: 200px 200px;
            animation: twinkle 6s infinite alternate;
            opacity: 0.6;
        }

        @keyframes twinkle {
            0% { opacity: 0.4; transform: translateY(0px); }
            100% { opacity: 0.8; transform: translateY(-10px); }
        }

        /* Custom Glassmorphism Card */
        .glass-card {
            background: rgba(30, 41, 59, 0.75);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.12);
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
        }

        /* 3D Tactile Game Buttons */
        .btn-game {
            transition: all 0.15s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            top: 0;
        }

        .btn-game:active:not(:disabled) {
            top: 4px;
            box-shadow: none !important;
        }

        .btn-primary {
            background: linear-gradient(135deg, #6366f1 0%, #4f46e5 100%);
            box-shadow: 0 5px 0 #312e81, 0 10px 20px rgba(79, 70, 229, 0.4);
        }
        .btn-primary:hover:not(:disabled) {
            background: linear-gradient(135deg, #818cf8 0%, #6366f1 100%);
        }

        .btn-option {
            background: rgba(51, 65, 85, 0.8);
            border: 2px solid rgba(148, 163, 184, 0.2);
            box-shadow: 0 4px 0 rgba(15, 23, 42, 0.8);
        }
        .btn-option:hover:not(:disabled) {
            background: rgba(71, 85, 105, 0.95);
            border-color: #818cf8;
            transform: translateY(-2px);
        }

        /* Answer States */
        .option-correct {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%) !important;
            border-color: #6ee7b7 !important;
            box-shadow: 0 4px 0 #064e3b, 0 0 20px rgba(16, 185, 129, 0.5) !important;
            color: white !important;
        }

        .option-wrong {
            background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%) !important;
            border-color: #fca5a5 !important;
            box-shadow: 0 4px 0 #7f1d1d, 0 0 20px rgba(239, 68, 68, 0.4) !important;
            color: white !important;
            animation: shake 0.4s cubic-bezier(.36,.07,.19,.97) both;
        }

        @keyframes shake {
            10%, 90% { transform: translate3d(-2px, 0, 0); }
            20%, 80% { transform: translate3d(4px, 0, 0); }
            30%, 50%, 70% { transform: translate3d(-6px, 0, 0); }
            40%, 60% { transform: translate3d(6px, 0, 0); }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-8px); }
        }

        .animate-float {
            animation: float 3s ease-in-out infinite;
        }

        /* Pop-in animation for screens */
        .fade-in-up {
            animation: fadeInUp 0.4s ease-out forwards;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(15px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
    </style>
</head>
<body class="flex flex-col items-center justify-center p-4 sm:p-6 relative">

    <!-- Animated Background Stars -->
    <div class="stars-bg"></div>

    <!-- Top Sound Toggle Header -->
    <div class="w-full max-w-2xl flex justify-between items-center mb-4 z-10">
        <div class="flex items-center gap-2 bg-slate-800/80 px-3 py-1.5 rounded-full border border-slate-700">
            <span class="text-lg">🚀</span>
            <span class="font-game text-sm sm:text-base text-indigo-300 tracking-wide">Grammar Galaxy</span>
        </div>
        <button id="soundToggleBtn" onclick="toggleSound()" class="p-2.5 rounded-full bg-slate-800/80 hover:bg-slate-700 border border-slate-700 text-slate-200 transition flex items-center gap-2 text-sm" title="Toggle Sound">
            <span id="soundIcon">🔊</span>
            <span class="hidden sm:inline font-medium" id="soundLabel">Sound On</span>
        </button>
    </div>

    <!-- Main Game Container -->
    <main class="w-full max-w-2xl glass-card rounded-3xl p-6 sm:p-8 z-10 relative overflow-hidden">

        <!-- ==================== 1. START SCREEN ==================== -->
        <section id="startScreen" class="text-center py-4 fade-in-up">
            <div class="inline-block p-4 rounded-3xl bg-indigo-500/20 border border-indigo-400/30 mb-4 animate-float">
                <!-- Custom SVG Rocket Icon -->
                <svg class="w-16 h-16 text-indigo-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.13-.09-2.91a2.18 2.18 0 0 0-2.91-.09z"/>
                    <path d="m12 15-3-3a22 22 0 0 1 2-3.95A12.88 12.88 0 0 1 22 2c0 2.72-.78 7.5-6 11a22.35 22.35 0 0 1-4 2z"/>
                    <path d="M9 12H4s.55-3.03 2-4c1.62-1.08 5 0 5 0"/>
                    <path d="M12 15v5s3.03-.55 4-2c1.08-1.62 0-5 0-5"/>
                </svg>
            </div>

            <h1 class="font-game text-3xl sm:text-5xl font-bold bg-gradient-to-r from-indigo-300 via-purple-300 to-pink-300 bg-clip-text text-transparent mb-3">
                Comparatives & Superlatives
            </h1>
            <p class="text-slate-300 text-base sm:text-lg max-w-md mx-auto mb-6 leading-relaxed">
                Test your English grammar skills across <span class="text-indigo-300 font-semibold">15 exciting questions</span>. Build streaks to earn bonus points!
            </p>

            <!-- Game Features Pills -->
            <div class="flex flex-wrap justify-center gap-2 sm:gap-3 mb-8 text-xs sm:text-sm">
                <span class="px-3 py-1.5 rounded-full bg-slate-800/90 border border-slate-700 text-amber-300 flex items-center gap-1.5">
                    ⚡ 15 Questions
                </span>
                <span class="px-3 py-1.5 rounded-full bg-slate-800/90 border border-slate-700 text-emerald-300 flex items-center gap-1.5">
                    💡 Grammar Tips
                </span>
                <span class="px-3 py-1.5 rounded-full bg-slate-800/90 border border-slate-700 text-pink-300 flex items-center gap-1.5">
                    🔥 Streak Multiplier
                </span>
            </div>

            <button onclick="startGame()" class="btn-game btn-primary w-full sm:w-auto px-10 py-4 rounded-2xl font-game text-xl font-bold text-white tracking-wide cursor-pointer">
                Start Challenge 🚀
            </button>
        </section>

        <!-- ==================== 2. QUIZ GAME SCREEN ==================== -->
        <section id="quizScreen" class="hidden">
            <!-- Top HUD: Progress, Streak, Score -->
            <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
                <div class="flex items-center gap-2">
                    <span class="text-xs uppercase tracking-wider text-slate-400 font-semibold">Question</span>
                    <span id="questionCounter" class="font-game text-lg sm:text-xl font-bold text-white bg-slate-800 px-3 py-0.5 rounded-xl border border-slate-700">1 / 15</span>
                </div>

                <div class="flex items-center gap-3">
                    <!-- Streak Badge -->
                    <div id="streakBadge" class="flex items-center gap-1 bg-amber-500/20 border border-amber-500/40 text-amber-300 px-3 py-1 rounded-xl text-sm font-bold transition-transform">
                        <span>🔥</span>
                        <span id="streakCount">0</span>
                    </div>

                    <!-- Score Badge -->
                    <div class="flex items-center gap-1.5 bg-indigo-500/20 border border-indigo-500/40 text-indigo-200 px-3.5 py-1 rounded-xl text-sm sm:text-base font-bold">
                        <span>⭐</span>
                        <span id="scoreDisplay">0</span>
                    </div>
                </div>
            </div>

            <!-- Progress Bar -->
            <div class="w-full h-3 bg-slate-800 rounded-full overflow-hidden mb-6 p-0.5 border border-slate-700/70">
                <div id="progressBar" class="h-full bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 rounded-full transition-all duration-500 ease-out" style="width: 6.66%"></div>
            </div>

            <!-- Question Card -->
            <div id="questionCard" class="bg-slate-900/60 border border-slate-700/80 rounded-2xl p-5 sm:p-7 mb-6 text-center shadow-inner">
                <span class="inline-block text-xs font-semibold uppercase tracking-widest text-indigo-400 mb-2">Choose the correct form</span>
                <h2 id="questionText" class="text-xl sm:text-2xl md:text-3xl font-bold text-white leading-snug">
                    Ali is <span class="inline-block border-b-2 border-dashed border-indigo-400 px-4 text-indigo-300">______</span> than Omar.
                </h2>
            </div>

            <!-- Options Grid -->
            <div id="optionsContainer" class="grid grid-cols-1 gap-3.5 mb-5">
                <!-- Options injected dynamically via JS -->
            </div>

            <!-- Instant Feedback & Grammar Explanation Box -->
            <div id="feedbackBox" class="hidden rounded-2xl p-4 mb-5 border transition-all duration-300">
                <div class="flex items-start gap-3">
                    <div id="feedbackIcon" class="text-2xl mt-0.5">✅</div>
                    <div class="flex-1">
                        <h3 id="feedbackTitle" class="font-game font-bold text-lg">Awesome!</h3>
                        <p id="feedbackExplanation" class="text-sm text-slate-200 mt-0.5 leading-relaxed"></p>
                    </div>
                </div>
            </div>

            <!-- Next Question Button -->
            <div class="flex justify-end">
                <button id="nextBtn" onclick="nextQuestion()" class="hidden btn-game btn-primary w-full sm:w-auto px-8 py-3.5 rounded-2xl font-game text-lg font-bold text-white cursor-pointer flex items-center justify-center gap-2">
                    <span id="nextBtnText">Next Question</span>
                    <span>➔</span>
                </button>
            </div>
        </section>

        <!-- ==================== 3. END / RESULTS SCREEN ==================== -->
        <section id="endScreen" class="hidden text-center py-2 fade-in-up">
            <div class="text-5xl sm:text-6xl mb-3 animate-float" id="trophyEmoji">🏆</div>
            <h2 class="font-game text-3xl sm:text-4xl font-bold text-white mb-1" id="endTitle">Mission Complete!</h2>
            <p class="text-slate-300 text-sm sm:text-base mb-6" id="endSubtitle">You conquered the Grammar Galaxy!</p>

            <!-- Stats Grid -->
            <div class="grid grid-cols-3 gap-2.5 sm:gap-4 mb-6">
                <div class="bg-slate-800/80 border border-slate-700 rounded-2xl p-3 sm:p-4">
                    <div class="text-xs text-slate-400 uppercase font-semibold mb-1">Score</div>
                    <div id="finalScore" class="font-game text-xl sm:text-2xl font-bold text-indigo-300">0</div>
                </div>
                <div class="bg-slate-800/80 border border-slate-700 rounded-2xl p-3 sm:p-4">
                    <div class="text-xs text-slate-400 uppercase font-semibold mb-1">Correct</div>
                    <div id="finalCorrect" class="font-game text-xl sm:text-2xl font-bold text-emerald-400">0 / 15</div>
                </div>
                <div class="bg-slate-800/80 border border-slate-700 rounded-2xl p-3 sm:p-4">
                    <div class="text-xs text-slate-400 uppercase font-semibold mb-1">Best Streak</div>
                    <div id="finalStreak" class="font-game text-xl sm:text-2xl font-bold text-amber-400">0 🔥</div>
                </div>
            </div>

            <!-- Action Buttons (Play Again & Review Answers) -->
            <div class="flex flex-col sm:flex-row gap-3 justify-center mb-8">
                <button onclick="restartGame()" class="btn-game btn-primary px-7 py-3.5 rounded-2xl font-game text-lg font-bold text-white cursor-pointer">
                    Play Again 🔄
                </button>
                <button onclick="toggleReviewModal()" class="btn-game btn-option px-7 py-3.5 rounded-2xl font-game text-lg font-bold text-slate-200 cursor-pointer">
                    Review Answers 📋
                </button>
            </div>

            <!-- Review Answers Accordion (Hidden by default) -->
            <div id="reviewContainer" class="hidden text-left bg-slate-900/80 border border-slate-700 rounded-2xl p-4 mb-8 max-h-64 overflow-y-auto space-y-3">
                <!-- Populated dynamically -->
            </div>

            <!-- Special Dedication / Student Names Footer Card -->
            <div class="mt-4 pt-5 border-t border-slate-700/80">
                <div class="bg-gradient-to-r from-indigo-900/50 via-purple-900/50 to-pink-900/50 border border-indigo-400/30 rounded-2xl p-4 sm:p-5 shadow-lg">
                    <p class="text-xs uppercase tracking-widest text-indigo-300 font-semibold mb-2">✨ Prepared By / إعداد الطالبات ✨</p>
                    <div class="flex flex-wrap items-center justify-center gap-2 sm:gap-3 font-arabic text-lg sm:text-xl font-bold text-white" dir="rtl">
                        <span class="px-3.5 py-1 rounded-xl bg-white/10 border border-white/15 text-pink-200 shadow-sm">ريتال</span>
                        <span class="px-3.5 py-1 rounded-xl bg-white/10 border border-white/15 text-purple-200 shadow-sm">مروى</span>
                        <span class="px-3.5 py-1 rounded-xl bg-white/10 border border-white/15 text-indigo-200 shadow-sm">ميسان</span>
                        <span class="px-3.5 py-1 rounded-xl bg-white/10 border border-white/15 text-amber-200 shadow-sm">أسيل</span>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Subtle Persistent Footer Credit -->
    <footer class="mt-5 text-center text-xs sm:text-sm text-slate-400 z-10 font-arabic" dir="rtl">
        عمل الطالبات: <span class="text-indigo-300 font-semibold">ريتال ، مروى ، ميسان ، أسيل</span>
    </footer>

    <script>
        // ==========================================
        // 1. QUIZ DATA (All 15 Exact Questions)
        // ==========================================
        const quizData = [
            {
                id: 1,
                before: "Ali is",
                after: "than Omar.",
                options: [
                    { label: "A", text: "taller" },
                    { label: "B", text: "tallest" },
                    { label: "C", text: "more tall" }
                ],
                correctIndex: 0,
                explanation: "We use '-er' (taller) for short adjectives when comparing two people with 'than'."
            },
            {
                id: 2,
                before: "This book is",
                after: "than that one.",
                options: [
                    { label: "A", text: "cheap" },
                    { label: "B", text: "cheaper" },
                    { label: "C", text: "cheapest" }
                ],
                correctIndex: 1,
                explanation: "'Cheap' is a one-syllable adjective, so its comparative form before 'than' is 'cheaper'."
            },
            {
                id: 3,
                before: "Riyadh is one of",
                after: "cities in Saudi Arabia.",
                options: [
                    { label: "A", text: "bigger" },
                    { label: "B", text: "the biggest" },
                    { label: "C", text: "most big" }
                ],
                correctIndex: 1,
                explanation: "When comparing one city against all others in a group, we use the superlative 'the biggest'."
            },
            {
                id: 4,
                before: "Today is",
                after: "than yesterday.",
                options: [
                    { label: "A", text: "cold" },
                    { label: "B", text: "coldest" },
                    { label: "C", text: "colder" }
                ],
                correctIndex: 2,
                explanation: "Comparing two days ('Today' vs 'yesterday') requires the comparative form 'colder'."
            },
            {
                id: 5,
                before: "English is",
                after: "than I thought.",
                options: [
                    { label: "A", text: "easier" },
                    { label: "B", text: "easiest" },
                    { label: "C", text: "more easy" }
                ],
                correctIndex: 0,
                explanation: "For two-syllable adjectives ending in '-y' (easy), change 'y' to 'i' and add '-er' → 'easier'."
            },
            {
                id: 6,
                before: "She is",
                after: "student in the class.",
                options: [
                    { label: "A", text: "smarter" },
                    { label: "B", text: "the smartest" },
                    { label: "C", text: "most smart" }
                ],
                correctIndex: 1,
                explanation: "'In the class' indicates a group of three or more, so we use the superlative 'the smartest'."
            },
            {
                id: 7,
                before: "A car is",
                after: "than a bicycle.",
                options: [
                    { label: "A", text: "fast" },
                    { label: "B", text: "fastest" },
                    { label: "C", text: "faster" }
                ],
                correctIndex: 2,
                explanation: "Comparing two vehicles with 'than' uses the comparative form 'faster'."
            },
            {
                id: 8,
                before: "That was",
                after: "movie I have ever seen.",
                options: [
                    { label: "A", text: "the worst" },
                    { label: "B", text: "worse" },
                    { label: "C", text: "bad" }
                ],
                correctIndex: 0,
                explanation: "'Bad' is irregular: bad → worse → the worst. 'I have ever seen' calls for the superlative."
            },
            {
                id: 9,
                before: "My bag is",
                after: "expensive than yours.",
                options: [
                    { label: "A", text: "least" },
                    { label: "B", text: "less" },
                    { label: "C", text: "most" }
                ],
                correctIndex: 1,
                explanation: "'Less ... than' is the opposite of 'more ... than' when comparing two items."
            },
            {
                id: 10,
                before: "This test is",
                after: "than the first one.",
                options: [
                    { label: "A", text: "good" },
                    { label: "B", text: "best" },
                    { label: "C", text: "better" }
                ],
                correctIndex: 2,
                explanation: "'Good' is an irregular adjective. Its comparative form before 'than' is 'better'."
            },
            {
                id: 11,
                before: "Mount Everest is",
                after: "mountain in the world.",
                options: [
                    { label: "A", text: "the highest" },
                    { label: "B", text: "higher" },
                    { label: "C", text: "high" }
                ],
                correctIndex: 0,
                explanation: "Comparing Mount Everest to every mountain in the world requires the superlative 'the highest'."
            },
            {
                id: 12,
                before: "Winter is",
                after: "than summer.",
                options: [
                    { label: "A", text: "cool" },
                    { label: "B", text: "cooler" },
                    { label: "C", text: "coolest" }
                ],
                correctIndex: 1,
                explanation: "Comparing two seasons ('Winter' vs 'summer') uses the comparative 'cooler'."
            },
            {
                id: 13,
                before: "He bought",
                after: "phone in the store.",
                options: [
                    { label: "A", text: "the most expensive" },
                    { label: "B", text: "more expensive" },
                    { label: "C", text: "expensive" }
                ],
                correctIndex: 0,
                explanation: "Long adjectives (3+ syllables like 'expensive') form the superlative with 'the most'."
            },
            {
                id: 14,
                before: "Walking is",
                after: "than running.",
                options: [
                    { label: "A", text: "slow" },
                    { label: "B", text: "slowest" },
                    { label: "C", text: "slower" }
                ],
                correctIndex: 2,
                explanation: "Comparing two actions with 'than' uses the comparative form 'slower'."
            },
            {
                id: 15,
                before: "This is",
                after: "day of the week for me.",
                options: [
                    { label: "A", text: "better" },
                    { label: "B", text: "the best" },
                    { label: "C", text: "good" }
                ],
                correctIndex: 1,
                explanation: "Out of all 7 days of the week, we use the superlative of 'good', which is 'the best'."
            }
        ];

        // ==========================================
        // 2. GAME STATE & SOUND EFFECTS (Tone.js)
        // ==========================================
        let currentQuestionIndex = 0;
        let score = 0;
        let correctCount = 0;
        let streak = 0;
        let maxStreak = 0;
        let answered = false;
        let soundEnabled = true;
        let userHistory = [];

        // Initialize Tone.js Synths safely
        let synth = null;
        function initAudio() {
            try {
                if (!synth && typeof Tone !== 'undefined') {
                    synth = new Tone.PolySynth(Tone.Synth).toDestination();
                    synth.volume.value = -8;
                }
                if (Tone.context.state !== 'running') {
                    Tone.start();
                }
            } catch (e) {
                console.warn("Audio initialization skipped:", e);
            }
        }

        function playSound(type) {
            if (!soundEnabled) return;
            initAudio();
            if (!synth) return;

            try {
                const now = Tone.now();
                if (type === 'correct') {
                    synth.triggerAttackRelease(["C5", "E5", "G5"], "16n", now);
                    synth.triggerAttackRelease(["C6"], "8n", now + 0.1);
                } else if (type === 'wrong') {
                    synth.triggerAttackRelease(["E3", "Bb2"], "8n", now);
                } else if (type === 'click') {
                    synth.triggerAttackRelease(["G4"], "32n", now);
                } else if (type === 'win') {
                    synth.triggerAttackRelease(["C5"], "16n", now);
                    synth.triggerAttackRelease(["E5"], "16n", now + 0.1);
                    synth.triggerAttackRelease(["G5"], "16n", now + 0.2);
                    synth.triggerAttackRelease(["C6", "E6"], "4n", now + 0.3);
                }
            } catch (e) {
                // Ignore audio errors if blocked by browser policy
            }
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            const icon = document.getElementById('soundIcon');
            const label = document.getElementById('soundLabel');
            if (soundEnabled) {
                icon.textContent = '🔊';
                label.textContent = 'Sound On';
                playSound('click');
            } else {
                icon.textContent = '🔇';
                label.textContent = 'Muted';
            }
        }

        // ==========================================
        // 3. CORE GAMEPLAY FUNCTIONS
        // ==========================================
        function startGame() {
            playSound('click');
            currentQuestionIndex = 0;
            score = 0;
            correctCount = 0;
            streak = 0;
            maxStreak = 0;
            userHistory = [];

            document.getElementById('startScreen').classList.add('hidden');
            document.getElementById('endScreen').classList.add('hidden');
            document.getElementById('quizScreen').classList.remove('hidden');
            document.getElementById('quizScreen').classList.add('fade-in-up');

            updateHUD();
            renderQuestion();
        }

        function updateHUD() {
            document.getElementById('questionCounter').textContent = `${currentQuestionIndex + 1} / ${quizData.length}`;
            document.getElementById('scoreDisplay').textContent = score;
            document.getElementById('streakCount').textContent = streak;

            const progressPercent = ((currentQuestionIndex + 1) / quizData.length) * 100;
            document.getElementById('progressBar').style.width = `${progressPercent}%`;
        }

        function renderQuestion() {
            answered = false;
            const q = quizData[currentQuestionIndex];

            // Reset UI elements
            const feedbackBox = document.getElementById('feedbackBox');
            feedbackBox.classList.add('hidden');
            feedbackBox.className = 'hidden rounded-2xl p-4 mb-5 border transition-all duration-300';

            const nextBtn = document.getElementById('nextBtn');
            nextBtn.classList.add('hidden');

            // Update Question Text with styled blank
            const questionTextEl = document.getElementById('questionText');
            questionTextEl.innerHTML = `${q.before} <span id="blankSlot" class="inline-block border-b-2 border-dashed border-indigo-400 px-4 text-indigo-300 font-extrabold transition-all">______</span> ${q.after}`;

            // Render Option Buttons
            const optionsContainer = document.getElementById('optionsContainer');
            optionsContainer.innerHTML = '';

            q.options.forEach((opt, idx) => {
                const btn = document.createElement('button');
                btn.className = 'btn-game btn-option w-full text-left p-4 rounded-2xl flex items-center gap-4 cursor-pointer group';
                btn.id = `optBtn-${idx}`;
                btn.onclick = () => selectAnswer(idx);

                btn.innerHTML = `
                    <span class="w-10 h-10 rounded-xl bg-slate-900/80 border border-slate-600 flex items-center justify-center font-game font-bold text-indigo-300 group-hover:bg-indigo-600 group-hover:text-white group-hover:border-indigo-400 transition-colors shrink-0">
                        ${opt.label}
                    </span>
                    <span class="text-lg sm:text-xl font-semibold text-slate-100 flex-1">${opt.text}</span>
                    <span id="optStatus-${idx}" class="text-xl hidden"></span>
                `;
                optionsContainer.appendChild(btn);
            });

            updateHUD();
        }

        function selectAnswer(selectedIndex) {
            if (answered) return;
            answered = true;

            const q = quizData[currentQuestionIndex];
            const isCorrect = selectedIndex === q.correctIndex;
            const selectedOption = q.options[selectedIndex];
            const correctOption = q.options[q.correctIndex];

            // Disable all option buttons
            q.options.forEach((_, idx) => {
                const btn = document.getElementById(`optBtn-${idx}`);
                btn.disabled = true;
                btn.classList.remove('hover:-translate-y-0.5');
            });

            // Fill in the blank slot in the sentence
            const blankSlot = document.getElementById('blankSlot');
            blankSlot.textContent = correctOption.text;
            blankSlot.classList.remove('border-dashed', 'border-indigo-400', 'text-indigo-300');
            blankSlot.classList.add('border-solid', 'border-emerald-400', 'text-emerald-300', 'bg-emerald-500/10', 'rounded-lg', 'px-3');

            const feedbackBox = document.getElementById('feedbackBox');
            const feedbackIcon = document.getElementById('feedbackIcon');
            const feedbackTitle = document.getElementById('feedbackTitle');
            const feedbackExplanation = document.getElementById('feedbackExplanation');

            if (isCorrect) {
                playSound('correct');
                correctCount++;
                streak++;
                if (streak > maxStreak) maxStreak = streak;

                // Base 100 points + 20 points per streak level
                const pointsEarned = 100 + (streak - 1) * 20;
                score += pointsEarned;

                // Style selected button as correct
                const chosenBtn = document.getElementById(`optBtn-${selectedIndex}`);
                chosenBtn.classList.add('option-correct');
                const statusEl = document.getElementById(`optStatus-${selectedIndex}`);
                statusEl.textContent = '✅';
                statusEl.classList.remove('hidden');

                // Pop animation on streak badge
                const streakBadge = document.getElementById('streakBadge');
                streakBadge.classList.add('scale-125');
                setTimeout(() => streakBadge.classList.remove('scale-125'), 250);

                // Show positive feedback
                feedbackBox.classList.remove('hidden');
                feedbackBox.classList.add('bg-emerald-950/70', 'border-emerald-500/50', 'fade-in-up');
                feedbackIcon.textContent = '🎉';
                feedbackTitle.textContent = streak > 1 ? `Correct! +${pointsEarned} pts (${streak}x Streak!)` : `Correct! +${pointsEarned} pts`;
                feedbackTitle.className = 'font-game font-bold text-lg text-emerald-300';
                feedbackExplanation.textContent = q.explanation;

            } else {
                playSound('wrong');
                streak = 0;

                // Style selected button as wrong
                const chosenBtn = document.getElementById(`optBtn-${selectedIndex}`);
                chosenBtn.classList.add('option-wrong');
                const wrongStatus = document.getElementById(`optStatus-${selectedIndex}`);
                wrongStatus.textContent = '❌';
                wrongStatus.classList.remove('hidden');

                // Highlight the actual right answer
                const rightBtn = document.getElementById(`optBtn-${q.correctIndex}`);
                rightBtn.classList.add('option-correct');
                const rightStatus = document.getElementById(`optStatus-${q.correctIndex}`);
                rightStatus.textContent = '✅';
                rightStatus.classList.remove('hidden');

                // Show helpful explanation
                feedbackBox.classList.remove('hidden');
                feedbackBox.classList.add('bg-rose-950/70', 'border-rose-500/50', 'fade-in-up');
                feedbackIcon.textContent = '💡';
                feedbackTitle.textContent = `Not quite! The answer is "${correctOption.text}"`;
                feedbackTitle.className = 'font-game font-bold text-lg text-rose-300';
                feedbackExplanation.textContent = q.explanation;
            }

            // Record for review screen
            userHistory.push({
                questionNum: q.id,
                sentence: `${q.before} ${correctOption.text} ${q.after}`,
                userAnswer: `${selectedOption.label}) ${selectedOption.text}`,
                correctAnswer: `${correctOption.label}) ${correctOption.text}`,
                isCorrect
            });

            updateHUD();

            // Reveal Next Button
            const nextBtn = document.getElementById('nextBtn');
            const nextBtnText = document.getElementById('nextBtnText');
            nextBtnText.textContent = currentQuestionIndex === quizData.length - 1 ? 'See Final Results' : 'Next Question';
            nextBtn.classList.remove('hidden');
            nextBtn.classList.add('fade-in-up');
        }

        function nextQuestion() {
            playSound('click');
            currentQuestionIndex++;
            if (currentQuestionIndex < quizData.length) {
                renderQuestion();
            } else {
                showEndScreen();
            }
        }

        function showEndScreen() {
            playSound('win');
            document.getElementById('quizScreen').classList.add('hidden');
            const endScreen = document.getElementById('endScreen');
            endScreen.classList.remove('hidden');

            // Populate Final Stats
            document.getElementById('finalScore').textContent = score;
            document.getElementById('finalCorrect').textContent = `${correctCount} / ${quizData.length}`;
            document.getElementById('finalStreak').textContent = `${maxStreak} 🔥`;

            // Dynamic Rank Title based on performance
            const percentage = (correctCount / quizData.length) * 100;
            const trophyEmoji = document.getElementById('trophyEmoji');
            const endTitle = document.getElementById('endTitle');
            const endSubtitle = document.getElementById('endSubtitle');

            if (percentage === 100) {
                trophyEmoji.textContent = '👑';
                endTitle.textContent = 'Grammar Legend!';
                endSubtitle.textContent = 'Flawless victory! Every single answer was spot on!';
            } else if (percentage >= 80) {
                trophyEmoji.textContent = '🏆';
                endTitle.textContent = 'Stellar Job!';
                endSubtitle.textContent = 'You mastered Comparatives & Superlatives!';
            } else if (percentage >= 50) {
                trophyEmoji.textContent = '🌟';
                endTitle.textContent = 'Great Effort!';
                endSubtitle.textContent = 'Solid score! Review your answers and try for 15/15!';
            } else {
                trophyEmoji.textContent = '🚀';
                endTitle.textContent = 'Keep Practicing!';
                endSubtitle.textContent = 'Every mission makes you stronger. Give it another shot!';
            }

            // Build Answer Review List
            const reviewContainer = document.getElementById('reviewContainer');
            reviewContainer.innerHTML = userHistory.map(item => `
                <div class="p-3 rounded-xl border ${item.isCorrect ? 'bg-emerald-950/40 border-emerald-500/30' : 'bg-rose-950/40 border-rose-500/30'}">
                    <div class="flex items-center justify-between text-xs font-bold mb-1">
                        <span class="text-slate-400">Question #${item.questionNum}</span>
                        <span class="${item.isCorrect ? 'text-emerald-400' : 'text-rose-400'}">${item.isCorrect ? '✅ Correct' : '❌ Incorrect'}</span>
                    </div>
                    <p class="text-sm font-semibold text-white mb-1">${item.sentence}</p>
                    ${!item.isCorrect ? `<p class="text-xs text-rose-300">Your choice: <span class="line-through">${item.userAnswer}</span> • Correct: <span class="text-emerald-300 font-bold">${item.correctAnswer}</span></p>` : ''}
                </div>
            `).join('');

            // Trigger Confetti Celebration
            if (typeof confetti === 'function') {
                confetti({
                    particleCount: 90,
                    spread: 70,
                    origin: { y: 0.6 }
                });
            }
        }

        function toggleReviewModal() {
            playSound('click');
            const reviewContainer = document.getElementById('reviewContainer');
            reviewContainer.classList.toggle('hidden');
        }

        function restartGame() {
            document.getElementById('reviewContainer').classList.add('hidden');
            startGame();
        }
    </script>
</body>
</html>
```