# pray
index 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مغامرة ناصر في مدينة الصلاة</title>
  <!-- خط عربي واضح ومناسب للأطفال -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800;900&display=swap" rel="stylesheet">
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            tajawal: ['Tajawal', 'sans-serif'],
          },
          colors: {
            desert: '#FFF7E8',
            palm: '#15803D',
            skyCity: '#0EA5E9',
            goldStar: '#F59E0B',
            royalTeal: '#0F766E',
          }
        }
      }
    }
  </script>
  <style>
    body {
      font-family: 'Tajawal', sans-serif;
      background: linear-gradient(135deg, #E0F2FE 0%, #FEF3C7 50%, #DCFCE7 100%);
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* حركات بصرية مبهجة */
    @keyframes floatSoft {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .animate-float {
      animation: floatSoft 3s ease-in-out infinite;
    }

    @keyframes popIn {
      0% { transform: scale(0.85); opacity: 0; }
      70% { transform: scale(1.04); opacity: 1; }
      100% { transform: scale(1); opacity: 1; }
    }
    .animate-pop {
      animation: popIn 0.35s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes pulseUrgent {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.08); }
    }
    .urgent-timer {
      animation: pulseUrgent 0.8s ease-in-out infinite;
      color: #DC2626 !important;
      border-color: #EF4444 !important;
      background-color: #FEE2E2 !important;
    }

    /* أزرار اللعبة المجسمة */
    .game-btn {
      transition: all 0.15s ease;
      box-shadow: 0 5px 0 rgba(0,0,0,0.18);
    }
    .game-btn:active:not(:disabled) {
      transform: translateY(3px);
      box-shadow: 0 2px 0 rgba(0,0,0,0.18);
    }
    .game-btn:disabled {
      opacity: 0.55;
      cursor: not-allowed;
      box-shadow: none;
    }

    /* جزيئات الاحتفال */
    .confetti {
      position: fixed;
      width: 10px;
      height: 14px;
      top: -20px;
      z-index: 9999;
      pointer-events: none;
      animation: fall linear forwards;
    }
    @keyframes fall {
      to {
        transform: translateY(105vh) rotate(720deg);
      }
    }

    /* خريطة المدينة التفاعلية */
    .city-node {
      transition: all 0.3s ease;
    }
    .city-node.active {
      transform: scale(1.18);
      box-shadow: 0 0 0 6px rgba(245, 158, 11, 0.35);
    }
    .city-node.done {
      background-color: #16A34A;
      color: white;
      border-color: #DCFCE7;
    }
  </style>
</head>
<body class="text-slate-800 select-none">

  <!-- حاوية التطبيق الرئيسية -->
  <div id="app" class="max-w-5xl mx-auto px-3 sm:px-6 py-4 sm:py-6">

    <!-- الشريط العلوي: العنوان + زر الصوت + زر المساعدة -->
    <header class="flex flex-wrap items-center justify-between gap-3 bg-white/90 backdrop-blur-md rounded-3xl p-3 sm:p-4 shadow-lg border-2 border-amber-200 mb-5">
      <div class="flex items-center gap-3">
        <!-- شعار مصغر لشخصية ناصر بالصورة المرفقة -->
        <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl overflow-hidden bg-amber-50 flex items-center justify-center shadow-inner border-2 border-white shrink-0">
          <img src="GEM_PHOTO_065F708E-F0BD-4917-A0B8-0892539CB38B_L0_001_114AED7D-157E-43B0-92EE-95E96FCEE454_IMG_5832.jpeg" alt="ناصر" class="w-full h-full object-cover object-top" onerror="this.src='https://placehold.co/80x80/FEF3C7/92400E?text=ناصر'" />
        </div>
        <div>
          <h1 class="text-lg sm:text-2xl font-black text-teal-800 leading-tight">مغامرة ناصر في مدينة الصلاة</h1>
          <p class="text-xs sm:text-sm text-slate-600 font-medium">درس تعليم الصلاة للصف الأول • تحدي 5 دقائق نحو رحلة الحديقة 🌳</p>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <button id="soundToggleBtn" onclick="toggleSound()" class="game-btn bg-amber-100 hover:bg-amber-200 text-amber-900 font-bold px-3 py-2 rounded-2xl border-2 border-amber-300 text-sm flex items-center gap-1.5">
          <span id="soundIcon">🔊</span>
          <span class="hidden sm:inline">الصوت</span>
        </button>
        <button id="homeBtn" onclick="showSetupScreen()" class="hidden game-btn bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold px-3 py-2 rounded-2xl border-2 border-slate-300 text-sm">
          🏠 الرئيسية
        </button>
      </div>
    </header>

    <!-- =========================================================
         الشاشة 1: شاشة البداية وإعداد اللعب الجماعي
         ========================================================= -->
    <section id="setupScreen" class="animate-pop space-y-5">
      <div class="bg-white/95 rounded-3xl p-5 sm:p-8 shadow-xl border-2 border-sky-200">
        <div class="grid md:grid-cols-12 gap-6 items-center">
          <!-- تعريف بالبطل ناصر والقصة -->
          <div class="md:col-span-5 flex flex-col items-center text-center bg-gradient-to-b from-sky-50 to-emerald-50 rounded-3xl p-5 border-2 border-emerald-200">
            <div class="animate-float mb-3">
              <!-- صورة البطل ناصر المرفقة -->
              <img src="GEM_PHOTO_065F708E-F0BD-4917-A0B8-0892539CB38B_L0_001_114AED7D-157E-43B0-92EE-95E96FCEE454_IMG_5832.jpeg" alt="البطل ناصر" class="w-36 h-44 sm:w-44 sm:h-52 object-cover object-top rounded-3xl shadow-lg border-4 border-white" onerror="this.src='https://placehold.co/160x200/FEF3C7/92400E?text=ناصر'" />
            </div>
            <h2 class="text-xl font-black text-emerald-800 mb-1">مرحباً بكم مع ناصر! 👋</h2>
            <p class="text-sm text-slate-700 leading-relaxed">
              ناصر شاب عربي عمره <strong>10 سنوات</strong>، ينطلق داخل <strong>المدينة</strong> ليتعلم أحكام <strong>الصلاة</strong> معكم!
              أجيبوا بسرعة وإتقان خلال <strong>5 دقائق</strong> لتجمعوا النقاط والشارات وتصلوا إلى مكافأة <strong>رحلة الحديقة 🌳🎡</strong>!
            </p>
            <div class="mt-4 flex flex-wrap justify-center gap-2 text-xs font-bold">
              <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full">⏱️ 5 دقائق</span>
              <span class="bg-sky-100 text-sky-800 px-3 py-1 rounded-full">🏆 لوحة ترتيب</span>
              <span class="bg-emerald-100 text-emerald-800 px-3 py-1 rounded-full">🧰 3 أدوات مساعدة</span>
            </div>
          </div>

          <!-- إعداد اللاعبين / الفرق الجماعية -->
          <div class="md:col-span-7 space-y-4">
            <div>
              <h3 class="text-lg font-black text-slate-800 mb-2">👥 اللعب الجماعي (أدخل أسماء اللاعبين أو الفرق):</h3>
              <p class="text-sm text-slate-600 mb-3">يمكنكم اللعب كـ <strong>لاعب واحد</strong> أو حتى <strong>4 لاعبين/فرق</strong> تتنافس معاً على شاشة واحدة!</p>
              <div id="playersInputs" class="grid sm:grid-cols-2 gap-3">
                <!-- يتم توليدها بواسطة JS -->
              </div>
              <div class="flex flex-wrap gap-2 mt-3">
                <button onclick="addPlayerField()" id="addPlayerBtn" class="game-btn bg-sky-100 hover:bg-sky-200 text-sky-800 font-bold text-sm px-4 py-2 rounded-2xl border-2 border-sky-300">
                  ➕ إضافة لاعب / فريق
                </button>
                <button onclick="removePlayerField()" id="removePlayerBtn" class="game-btn bg-rose-50 hover:bg-rose-100 text-rose-700 font-bold text-sm px-4 py-2 rounded-2xl border-2 border-rose-200">
                  ➖ إزالة
                </button>
              </div>
            </div>

            <!-- ملخص أسس التلعيب السبعة -->
            <div class="bg-amber-50 rounded-2xl p-3.5 border border-amber-200">
              <p class="text-xs font-bold text-amber-900 mb-2">✨ تضم اللعبة أسس التلعيب السبعة:</p>
              <div class="flex flex-wrap gap-1.5 text-xs font-bold text-slate-700">
                <span class="bg-white px-2.5 py-1 rounded-xl border border-amber-200">1. النقاط</span>
                <span class="bg-white px-2.5 py-1 rounded-xl border border-amber-200">2. المستويات</span>
                <span class="bg-white px-2.5 py-1 rounded-xl border border-amber-200">3. الشارات</span>
                <span class="bg-white px-2.5 py-1 rounded-xl border border-amber-200">4. لوحة الترتيب</span>
                <span class="bg-white px-2.5 py-1 rounded-xl border border-amber-200">5. التحديات</span>
                <span class="bg-white px-2.5 py-1 rounded-xl border border-amber-200">6. التصحيح الفوري</span>
                <span class="bg-white px-2.5 py-1 rounded-xl border border-amber-200">7. التقدم المرئي</span>
              </div>
            </div>

            <button onclick="startGame()" class="w-full game-btn bg-gradient-to-l from-emerald-600 to-teal-600 hover:from-emerald-500 hover:to-teal-500 text-white text-xl font-black py-4 rounded-3xl border-2 border-emerald-300 shadow-lg">
              🚀 ابدأ مغامرة ناصر الآن!
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         الشاشة 2: شاشة اللعب النشط
         ========================================================= -->
    <section id="gameScreen" class="hidden space-y-4">

      <!-- شريط الحالة: المؤقت + المستوى + الدور الحالي + النقاط -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3">
        <!-- المؤقت التنازلي 5 دقائق -->
        <div id="timerBox" class="bg-white rounded-2xl p-3 shadow-md border-2 border-sky-200 flex items-center justify-between">
          <div>
            <div class="text-xs font-bold text-slate-500">الوقت المتبقي</div>
            <div id="timerDisplay" class="text-2xl font-black text-sky-700 tabular-nums">05:00</div>
          </div>
          <span class="text-3xl">⏱️</span>
        </div>

        <!-- المستوى الحالي -->
        <div class="bg-white rounded-2xl p-3 shadow-md border-2 border-purple-200 flex items-center justify-between">
          <div>
            <div class="text-xs font-bold text-slate-500">المستوى</div>
            <div id="levelDisplay" class="text-xl font-black text-purple-700">1 • سهل</div>
          </div>
          <span class="text-3xl">📈</span>
        </div>

        <!-- الدور الحالي -->
        <div class="bg-white rounded-2xl p-3 shadow-md border-2 border-amber-300 flex items-center justify-between">
          <div class="min-w-0">
            <div class="text-xs font-bold text-slate-500">دور البطل</div>
            <div id="currentPlayerName" class="text-lg font-black text-amber-700 truncate">فريق الصقور</div>
          </div>
          <span class="text-3xl">🙋‍♂️</span>
        </div>

        <!-- نقاط الفريق/اللاعب الحالي -->
        <div class="bg-white rounded-2xl p-3 shadow-md border-2 border-emerald-200 flex items-center justify-between">
          <div>
            <div class="text-xs font-bold text-slate-500">النقاط</div>
            <div id="currentPlayerScore" class="text-2xl font-black text-emerald-700 tabular-nums">0</div>
          </div>
          <span class="text-3xl">⭐</span>
        </div>
      </div>

      <!-- خريطة التقدم المرئي داخل المدينة نحو رحلة الحديقة -->
      <div class="bg-white/95 rounded-3xl p-4 shadow-md border-2 border-emerald-200">
        <div class="flex items-center justify-between mb-2">
          <h3 class="text-sm font-black text-emerald-800">🗺️ رحلة ناصر داخل المدينة نحو الحديقة:</h3>
          <span id="progressText" class="text-xs font-bold text-slate-600 bg-slate-100 px-3 py-1 rounded-full">السؤال 1 من 12</span>
        </div>
        <!-- شريط التقدم العام -->
        <div class="relative w-full h-3 bg-slate-200 rounded-full overflow-hidden mb-3">
          <div id="cityProgressBar" class="h-full bg-gradient-to-l from-emerald-500 via-sky-500 to-amber-400 transition-all duration-500" style="width: 8%"></div>
        </div>
        <!-- محطات المدينة -->
        <div id="cityStops" class="flex items-center justify-between gap-1 overflow-x-auto pb-1">
          <!-- يتم توليد المحطات عبر JS -->
        </div>
      </div>

      <!-- المحتوى الرئيسي: بطاقة السؤال + لوحة الترتيب والشارات -->
      <div class="grid lg:grid-cols-12 gap-4 items-start">

        <!-- بطاقة السؤال والأدوات المساعدة -->
        <div class="lg:col-span-8 bg-white rounded-3xl p-5 sm:p-6 shadow-xl border-2 border-sky-200 relative overflow-hidden">
          <!-- شريط علوي للبطاقة -->
          <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
            <span id="questionCategoryBadge" class="bg-sky-100 text-sky-800 text-xs sm:text-sm font-black px-3 py-1 rounded-full border border-sky-200">
              🕌 محطة المسجد
            </span>
            <span id="questionDifficultyBadge" class="bg-emerald-100 text-emerald-800 text-xs sm:text-sm font-bold px-3 py-1 rounded-full">
              +10 نقاط
            </span>
          </div>

          <!-- نص السؤال -->
          <h2 id="questionText" class="text-xl sm:text-2xl font-black text-slate-800 leading-snug mb-5">
            جاري تحميل السؤال...
          </h2>

          <!-- صندوق التلميح (يظهر عند استخدام أداة التلميح) -->
          <div id="hintBox" class="hidden mb-4 bg-amber-50 border-2 border-amber-300 text-amber-900 rounded-2xl p-3 text-sm font-bold flex items-start gap-2 animate-pop">
            <span class="text-xl">💡</span>
            <span id="hintText"></span>
          </div>

          <!-- الخيارات -->
          <div id="optionsContainer" class="grid sm:grid-cols-2 gap-3 mb-5">
            <!-- يتم توليد الأزرار عبر JS -->
          </div>

          <!-- شريط التغذية الراجعة والتصحيح الفوري -->
          <div id="feedbackBox" class="hidden rounded-2xl p-4 border-2 mb-4 animate-pop">
            <div class="flex items-start justify-between gap-3">
              <div class="flex items-start gap-2.5">
                <span id="feedbackIcon" class="text-3xl leading-none">✅</span>
                <div>
                  <h4 id="feedbackTitle" class="font-black text-lg"></h4>
                  <p id="feedbackMessage" class="text-sm font-medium mt-0.5"></p>
                </div>
              </div>
              <button id="nextQuestionBtn" onclick="nextQuestion()" class="game-btn bg-teal-600 hover:bg-teal-500 text-white font-black px-5 py-2.5 rounded-2xl shrink-0">
                التالي ⬅️
              </button>
            </div>
          </div>

          <!-- عناصر المساعدة لناصر (الأدوات) -->
          <div class="border-t-2 border-slate-100 pt-4">
            <div class="text-xs font-bold text-slate-500 mb-2">🧰 أدوات ناصر المساعدة (لكل فريق/مغامرة):</div>
            <div class="flex flex-wrap gap-2">
              <button id="toolHintBtn" onclick="useHintTool()" class="game-btn bg-amber-100 hover:bg-amber-200 text-amber-900 font-bold text-sm px-3.5 py-2 rounded-2xl border-2 border-amber-300 flex items-center gap-1.5">
                💡 تلميح (<span id="hintCount">2</span>)
              </button>
              <button id="toolFiftyBtn" onclick="useFiftyTool()" class="game-btn bg-purple-100 hover:bg-purple-200 text-purple-900 font-bold text-sm px-3.5 py-2 rounded-2xl border-2 border-purple-300 flex items-center gap-1.5">
                ✂️ حذف إجابتين (<span id="fiftyCount">2</span>)
              </button>
              <button id="toolFreezeBtn" onclick="useFreezeTool()" class="game-btn bg-cyan-100 hover:bg-cyan-200 text-cyan-900 font-bold text-sm px-3.5 py-2 rounded-2xl border-2 border-cyan-300 flex items-center gap-1.5">
                ❄️ تجميد الوقت 15ث (<span id="freezeCount">1</span>)
              </button>
            </div>
          </div>
        </div>

        <!-- العمود الجانبي: لوحة الترتيب + الشارات المكتسبة -->
        <aside class="lg:col-span-4 space-y-4">
          <!-- لوحة الترتيب الحية -->
          <div class="bg-white rounded-3xl p-4 shadow-lg border-2 border-amber-200">
            <h3 class="text-base font-black text-amber-800 flex items-center gap-2 mb-3">
              <span>🏆</span> لوحة الترتيب الحية
            </h3>
            <div id="liveLeaderboard" class="space-y-2">
              <!-- يتم تحديثها عبر JS -->
            </div>
          </div>

          <!-- الشارات والإنجازات -->
          <div class="bg-white rounded-3xl p-4 shadow-lg border-2 border-emerald-200">
            <h3 class="text-base font-black text-emerald-800 flex items-center gap-2 mb-3">
              <span>🏅</span> شارات الإنجاز
            </h3>
            <div id="badgesList" class="grid grid-cols-2 gap-2">
              <!-- يتم تحديثها عبر JS -->
            </div>
          </div>
        </aside>
      </div>
    </section>

    <!-- =========================================================
         الشاشة 3: شاشة النهاية ومكافأة رحلة الحديقة
         ========================================================= -->
    <section id="resultScreen" class="hidden animate-pop">
      <div class="bg-white/95 rounded-3xl p-6 sm:p-8 shadow-2xl border-4 border-emerald-300 text-center space-y-5">
        <div id="resultIcon" class="text-6xl sm:text-7xl animate-float">🌳🎉</div>
        <div>
          <h2 id="resultTitle" class="text-2xl sm:text-4xl font-black text-emerald-800 mb-2">
            مبروك! فزتم برحلة إلى الحديقة!
          </h2>
          <p id="resultSubtitle" class="text-base sm:text-lg text-slate-600 font-bold">
            أتمّ ناصر ورفاقه مغامرة مدينة الصلاة بنجاح!
          </p>
        </div>

        <!-- الترتيب النهائي -->
        <div class="max-w-xl mx-auto bg-amber-50 rounded-3xl p-4 sm:p-5 border-2 border-amber-200 text-right">
          <h3 class="text-lg font-black text-amber-900 mb-3 text-center">🏆 الترتيب النهائي للأبطال</h3>
          <div id="finalLeaderboard" class="space-y-2.5"></div>
        </div>

        <!-- بطاقة مكافأة رحلة الحديقة -->
        <div id="parkRewardCard" class="max-w-xl mx-auto bg-gradient-to-l from-emerald-600 to-teal-600 text-white rounded-3xl p-5 shadow-lg border-2 border-emerald-200">
          <div class="text-3xl mb-1">🎟️🌳🎡</div>
          <div class="text-xl font-black">تذكرة مكافأة: رحلة إلى الحديقة!</div>
          <div id="parkRewardText" class="text-sm text-emerald-100 mt-1 font-medium">
            يستحق الأبطال رحلة ممتعة في الحديقة لتميزهم في تعلم الصلاة!
          </div>
        </div>

        <div class="flex flex-wrap justify-center gap-3 pt-2">
          <button onclick="restartSamePlayers()" class="game-btn bg-emerald-600 hover:bg-emerald-500 text-white text-lg font-black px-8 py-3.5 rounded-3xl border-2 border-emerald-300">
            🔄 العبوا مرة أخرى
          </button>
          <button onclick="showSetupScreen()" class="game-btn bg-slate-100 hover:bg-slate-200 text-slate-800 text-lg font-black px-8 py-3.5 rounded-3xl border-2 border-slate-300">
            👥 تعديل الفرق
          </button>
        </div>
      </div>
    </section>

  </div>

  <!-- =========================================================
       الشيفرة البرمجية للعبة (المنطق + الصوت + التلعيب)
       ========================================================= -->
  <script>
    /* ===========================
       1. بنك أسئلة تعليم الصلاة للصف الأول (متدرج الصعوبة)
       =========================== */
    const QUESTIONS = [
      // المستوى 1: سهل (الأساسيات)
      {
        level: 1,
        levelLabel: 'سهل',
        points: 10,
        stop: 'البيت',
        stopIcon: '🏠',
        category: 'بداية الصلاة',
        q: 'كم عدد الصلوات المفروضة في اليوم والليلة؟',
        options: ['3 صلوات', '5 صلوات', '4 صلوات', '6 صلوات'],
        answer: 1,
        hint: 'تذكّر عدد أصابع اليد الواحدة! الفجر، الظهر، العصر، المغرب، العشاء.',
        explain: 'أحسنت! الصلوات المفروضة هي 5 صلوات: الفجر، الظهر، العصر، المغرب، والعشاء.'
      },
      {
        level: 1,
        levelLabel: 'سهل',
        points: 10,
        stop: 'الميضأة',
        stopIcon: '💧',
        category: 'شروط الصلاة',
        q: 'ماذا يجب أن نفعل قبل أن نبدأ بالصلاة؟',
        options: ['نأكل كثيراً', 'نتوضأ', 'نلعب بالكرة', 'ننام'],
        answer: 1,
        hint: 'نستخدم الماء النظيف ليكون جسمنا طاهراً قبل الوقوف بين يدي الله.',
        explain: 'ممتاز! الوضوء شرط أساسي قبل الصلاة لتكون صلاتنا صحيحة ومقبولة.'
      },
      {
        level: 1,
        levelLabel: 'سهل',
        points: 10,
        stop: 'الشارع',
        stopIcon: '🛣️',
        category: 'اتجاه الصلاة',
        q: 'إلى أي جهة نتجه عندما نصلي؟',
        options: ['القبلة (الكعبة المشرفة)', 'المدرسة', 'السوق', 'أي جهة'],
        answer: 0,
        hint: 'المكان المقدس الموجود في مكة المكرمة.',
        explain: 'رائع! نستقبل القبلة وهي الكعبة المشرفة في مكة المكرمة.'
      },
      {
        level: 1,
        levelLabel: 'سهل',
        points: 10,
        stop: 'البقالة',
        stopIcon: '🏪',
        category: 'تكبيرة الإحرام',
        q: 'ماذا نقول عند بداية الصلاة عندما نرفع أيدينا؟',
        options: ['شكراً لك', 'الله أكبر', 'صباح الخير', 'الحمد لله فقط'],
        answer: 1,
        hint: 'تُسمّى تكبيرة الإحرام.',
        explain: 'أبدعت! نبدأ الصلاة بقول: (الله أكبر) وتُسمى تكبيرة الإحرام.'
      },

      // المستوى 2: متوسط (عدد الركعات والأفعال)
      {
        level: 2,
        levelLabel: 'متوسط',
        points: 20,
        stop: 'المدرسة',
        stopIcon: '🏫',
        category: 'عدد الركعات',
        q: 'كم عدد ركعات صلاة الفجر؟',
        options: ['ركعة واحدة', 'ركعتان', '3 ركعات', '4 ركعات'],
        answer: 1,
        hint: 'هي أقصر صلاة مفروضة في الصباح الباكر.',
        explain: 'بطل! صلاة الفجر ركعتان فقط.'
      },
      {
        level: 2,
        levelLabel: 'متوسط',
        points: 20,
        stop: 'المكتبة',
        stopIcon: '📚',
        category: 'أفعال الصلاة',
        q: 'ما السورة التي نقرؤها في كل ركعة من الصلاة؟',
        options: ['سورة الفاتحة', 'سورة الناس فقط', 'سورة الفلق فقط', 'لا نقرأ شيئاً'],
        answer: 0,
        hint: 'تبدأ بـ: (الحمد لله رب العالمين).',
        explain: 'أحسنت! قراءة سورة الفاتحة ركن في كل ركعة.'
      },
      {
        level: 2,
        levelLabel: 'متوسط',
        points: 20,
        stop: 'المسجد',
        stopIcon: '🕌',
        category: 'أذكار الصلاة',
        q: 'ماذا نقول عندما نركع في الصلاة؟',
        options: ['سبحان ربي الأعلى', 'سبحان ربي العظيم', 'السلام عليكم', 'الله أكبر فقط'],
        answer: 1,
        hint: 'نقولها ثلاث مرات وفيها كلمة (العظيم).',
        explain: 'صحيح! في الركوع نقول: (سبحان ربي العظيم) ثلاث مرات.'
      },
      {
        level: 2,
        levelLabel: 'متوسط',
        points: 20,
        stop: 'الساحة',
        stopIcon: '⛲',
        category: 'أذكار الصلاة',
        q: 'ماذا نقول عندما نسجد في الصلاة؟',
        options: ['سبحان ربي الأعلى', 'سبحان ربي العظيم', 'بسم الله', 'جزاك الله خيراً'],
        answer: 0,
        hint: 'عندما ننخفض برأسنا إلى الأرض، نصف الله بـ (الأعلى).',
        explain: 'ممتاز! في السجود نقول: (سبحان ربي الأعلى) ثلاث مرات.'
      },

      // المستوى 3: بطل المدينة (تحدي متقدم)
      {
        level: 3,
        levelLabel: 'تحدي البطل',
        points: 30,
        stop: 'المتحف',
        stopIcon: '🏛️',
        category: 'عدد الركعات',
        q: 'كم عدد ركعات صلاة المغرب؟',
        options: ['ركعتان', '3 ركعات', '4 ركعات', '5 ركعات'],
        answer: 1,
        hint: 'هي الصلاة الوحيدة التي عدد ركعاتها فردي (3).',
        explain: 'يا سلام! صلاة المغرب 3 ركعات.'
      },
      {
        level: 3,
        levelLabel: 'تحدي البطل',
        points: 30,
        stop: 'البرج',
        stopIcon: '🗼',
        category: 'عدد الركعات',
        q: 'أي من هذه الصلوات عدد ركعاتها 4 ركعات؟',
        options: ['الفجر', 'المغرب', 'الظهر', 'لا شيء مما سبق'],
        answer: 2,
        hint: 'الظهر والعصر والعشاء كلها 4 ركعات.',
        explain: 'رائع جداً! صلاة الظهر (وكذلك العصر والعشاء) 4 ركعات.'
      },
      {
        level: 3,
        levelLabel: 'تحدي البطل',
        points: 30,
        stop: 'الجسر',
        stopIcon: '🌉',
        category: 'ختام الصلاة',
        q: 'كيف ننهي صلاتنا في آخر ركعة؟',
        options: ['نقف ونجري', 'نسلّم يميناً ويساراً', 'نتكلم مع صديقنا', 'نرفع أيدينا فقط'],
        answer: 1,
        hint: 'نقول: (السلام عليكم ورحمة الله) يميناً ويساراً.',
        explain: 'مبدع! نختم الصلاة بالتسليم يميناً ويساراً: (السلام عليكم ورحمة الله).'
      },
      {
        level: 3,
        levelLabel: 'تحدي البطل',
        points: 30,
        stop: 'الحديقة',
        stopIcon: '🌳',
        category: 'سؤال رحلة الحديقة',
        q: 'ماذا يقول المصلي عندما يرفع رأسه من الركوع؟',
        options: ['سمع الله لمن حمده', 'سبحان ربي الأعلى', 'أستغفر الله', 'السلام عليكم'],
        answer: 0,
        hint: 'وبعد أن يعتدل يقول: ربنا ولك الحمد.',
        explain: 'مبروك! يقول: (سمع الله لمن حمده) ثم (ربنا ولك الحمد). وصلتم إلى الحديقة!'
      }
    ];

    /* ===========================
       2. حالة اللعبة العامة
       =========================== */
    let players = [];
    let currentPlayerIndex = 0;
    let currentQuestionIndex = 0;
    let totalSeconds = 300; // 5 دقائق بالضبط
    let timerInterval = null;
    let isTimerFrozen = false;
    let freezeTimeout = null;
    let soundEnabled = true;
    let questionLocked = false;

    // الأدوات المساعدة المشتركة
    let tools = { hint: 2, fifty: 2, freeze: 1 };

    // شارات الإنجاز
    let badges = [
      { id: 'first', title: 'أول إجابة', icon: '🌟', earned: false },
      { id: 'streak3', title: '3 صحيحات متتالية', icon: '🔥', earned: false },
      { id: 'level2', title: 'بطل المستوى 2', icon: '🚀', earned: false },
      { id: 'park', title: 'مفتاح الحديقة', icon: '🌳', earned: false },
    ];
    let currentStreak = 0;

    // أسماء افتراضية جاهزة للعب الجماعي
    const DEFAULT_TEAM_NAMES = ['فريق الصقور', 'فريق النجوم', 'فريق الأبطال', 'فريق الغيوم'];

    /* ===========================
       3. المؤثرات الصوتية المدمجة (Web Audio API - بدون روابط خارجية)
       =========================== */
    let audioCtx = null;
    function getAudioCtx() {
      if (!audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        if (AudioContext) audioCtx = new AudioContext();
      }
      return audioCtx;
    }

    function playTone(freq, duration = 0.15, type = 'sine', delay = 0) {
      if (!soundEnabled) return;
      try {
        const ctx = getAudioCtx();
        if (!ctx) return;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, ctx.currentTime + delay);
        gain.gain.setValueAtTime(0.14, ctx.currentTime + delay);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + delay + duration);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(ctx.currentTime + delay);
        osc.stop(ctx.currentTime + delay + duration);
      } catch (e) { /* تجاهل أخطاء الصوت في المتصفحات المقيدة */ }
    }

    function sfxCorrect() {
      playTone(523.25, 0.12, 'triangle', 0);
      playTone(659.25, 0.12, 'triangle', 0.1);
      playTone(783.99, 0.25, 'triangle', 0.2);
    }
    function sfxWrong() {
      playTone(260, 0.18, 'sawtooth', 0);
      playTone(195, 0.28, 'sawtooth', 0.16);
    }
    function sfxTool() {
      playTone(600, 0.1, 'sine', 0);
      playTone(900, 0.16, 'sine', 0.08);
    }
    function sfxWin() {
      [523, 659, 784, 1046].forEach((f, i) => playTone(f, 0.25, 'triangle', i * 0.12));
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      document.getElementById('soundIcon').textContent = soundEnabled ? '🔊' : '🔇';
    }

    /* ===========================
       4. إدارة شاشة الإعداد واللعب الجماعي
       =========================== */
    let inputNames = ['فريق الصقور', 'فريق النجوم'];

    function renderPlayerInputs() {
      const container = document.getElementById('playersInputs');
      container.innerHTML = '';
      inputNames.forEach((name, idx) => {
        const div = document.createElement('div');
        div.className = 'flex items-center gap-2 bg-slate-50 border-2 border-slate-200 rounded-2xl px-3 py-2 focus-within:border-sky-400';
        div.innerHTML = `
          <span class="w-8 h-8 rounded-xl bg-teal-600 text-white font-black text-sm flex items-center justify-center shrink-0">${idx + 1}</span>
          <input type="text" value="${name}" maxlength="20"
            oninput="inputNames[${idx}] = this.value"
            placeholder="اسم اللاعب أو الفريق"
            class="w-full bg-transparent outline-none font-bold text-slate-800 text-sm sm:text-base" />
        `;
        container.appendChild(div);
      });
      document.getElementById('addPlayerBtn').disabled = inputNames.length >= 4;
      document.getElementById('removePlayerBtn').disabled = inputNames.length <= 1;
    }

    function addPlayerField() {
      if (inputNames.length < 4) {
        inputNames.push(DEFAULT_TEAM_NAMES[inputNames.length] || `لاعب ${inputNames.length + 1}`);
        renderPlayerInputs();
      }
    }
    function removePlayerField() {
      if (inputNames.length > 1) {
        inputNames.pop();
        renderPlayerInputs();
      }
    }

    function showSetupScreen() {
      stopTimer();
      document.getElementById('setupScreen').classList.remove('hidden');
      document.getElementById('gameScreen').classList.add('hidden');
      document.getElementById('resultScreen').classList.add('hidden');
      document.getElementById('homeBtn').classList.add('hidden');
      renderPlayerInputs();
    }

    function startGame() {
      // تجهيز اللاعبين
      players = inputNames.map((raw, i) => ({
        id: i,
        name: (raw || '').trim() || DEFAULT_TEAM_NAMES[i] || `لاعب ${i + 1}`,
        score: 0,
        correct: 0,
        wrong: 0
      }));
      resetMatchState();
    }

    function restartSamePlayers() {
      players.forEach(p => { p.score = 0; p.correct = 0; p.wrong = 0; });
      resetMatchState();
    }

    function resetMatchState() {
      currentPlayerIndex = 0;
      currentQuestionIndex = 0;
      totalSeconds = 300;
      isTimerFrozen = false;
      currentStreak = 0;
      questionLocked = false;
      tools = { hint: 2, fifty: 2, freeze: 1 };
      badges.forEach(b => b.earned = false);

      document.getElementById('setupScreen').classList.add('hidden');
      document.getElementById('resultScreen').classList.add('hidden');
      document.getElementById('gameScreen').classList.remove('hidden');
      document.getElementById('homeBtn').classList.remove('hidden');

      updateToolButtons();
      renderCityStops();
      renderBadges();
      renderLeaderboard();
      loadQuestion();
      startTimer();
    }

    /* ===========================
       5. المؤقت التنازلي (5 دقائق)
       =========================== */
    function startTimer() {
      stopTimer();
      updateTimerUI();
      timerInterval = setInterval(() => {
        if (isTimerFrozen) return;
        totalSeconds--;
        updateTimerUI();
        if (totalSeconds <= 0) {
          stopTimer();
          endGame(true);
        }
      }, 1000);
    }

    function stopTimer() {
      if (timerInterval) clearInterval(timerInterval);
      timerInterval = null;
      if (freezeTimeout) clearTimeout(freezeTimeout);
    }

    function updateTimerUI() {
      const m = String(Math.floor(totalSeconds / 60)).padStart(2, '0');
      const s = String(totalSeconds % 60).padStart(2, '0');
      const display = document.getElementById('timerDisplay');
      const box = document.getElementById('timerBox');
      display.textContent = `${m}:${s}`;

      if (isTimerFrozen) {
        box.classList.add('border-cyan-400', 'bg-cyan-50');
        display.classList.add('text-cyan-700');
      } else {
        box.classList.remove('border-cyan-400', 'bg-cyan-50');
        display.classList.remove('text-cyan-700');
      }

      if (totalSeconds <= 30 && !isTimerFrozen) {
        box.classList.add('urgent-timer');
      } else {
        box.classList.remove('urgent-timer');
      }
    }

    /* ===========================
       6. خريطة المدينة والشارات ولوحة الترتيب
       =========================== */
    function renderCityStops() {
      const container = document.getElementById('cityStops');
      container.innerHTML = '';
      QUESTIONS.forEach((item, idx) => {
        const node = document.createElement('div');
        let classes = 'city-node flex flex-col items-center min-w-[46px] p-1.5 rounded-2xl border-2 text-center ';
        if (idx < currentQuestionIndex) {
          classes += 'done';
        } else if (idx === currentQuestionIndex) {
          classes += 'active bg-amber-100 border-amber-400 text-amber-900';
        } else {
          classes += 'bg-slate-50 border-slate-200 text-slate-500';
        }
        node.className = classes;
        node.innerHTML = `
          <span class="text-lg leading-none">${item.stopIcon}</span>
          <span class="text-[10px] font-bold mt-1 whitespace-nowrap">${item.stop}</span>
        `;
        container.appendChild(node);
      });

      const percent = Math.round(((currentQuestionIndex) / QUESTIONS.length) * 100);
      document.getElementById('cityProgressBar').style.width = `${Math.max(8, percent)}%`;
      document.getElementById('progressText').textContent = `السؤال ${Math.min(currentQuestionIndex + 1, QUESTIONS.length)} من ${QUESTIONS.length}`;
    }

    function renderLeaderboard() {
      const sorted = [...players].sort((a, b) => b.score - a.score);
      const container = document.getElementById('liveLeaderboard');
      container.innerHTML = '';
      sorted.forEach((p, rank) => {
        const isTurn = p.id === players[currentPlayerIndex].id;
        const medal = rank === 0 ? '🥇' : rank === 1 ? '🥈' : rank === 2 ? '🥉' : '🏅';
        const row = document.createElement('div');
        row.className = `flex items-center justify-between p-2.5 rounded-2xl border-2 transition-all ${
          isTurn ? 'bg-amber-50 border-amber-400 scale-[1.02]' : 'bg-slate-50 border-slate-100'
        }`;
        row.innerHTML = `
          <div class="flex items-center gap-2 min-w-0">
            <span class="text-lg">${medal}</span>
            <span class="font-bold text-sm truncate ${isTurn ? 'text-amber-900' : 'text-slate-700'}">${p.name}</span>
          </div>
          <span class="font-black text-emerald-700 bg-white px-2.5 py-0.5 rounded-xl border border-emerald-200 text-sm tabular-nums">${p.score}</span>
        `;
        container.appendChild(row);
      });
    }

    function renderBadges() {
      const container = document.getElementById('badgesList');
      container.innerHTML = '';
      badges.forEach(b => {
        const el = document.createElement('div');
        el.className = `rounded-2xl p-2 text-center border-2 transition-all ${
          b.earned
            ? 'bg-emerald-50 border-emerald-300 text-emerald-900 animate-pop'
            : 'bg-slate-50 border-slate-100 text-slate-400 opacity-60 grayscale'
        }`;
        el.innerHTML = `
          <div class="text-2xl">${b.icon}</div>
          <div class="text-[11px] font-black mt-0.5 leading-tight">${b.title}</div>
        `;
        container.appendChild(el);
      });
    }

    function unlockBadge(id) {
      const b = badges.find(x => x.id === id);
      if (b && !b.earned) {
        b.earned = true;
        renderBadges();
      }
    }

    /* ===========================
       7. عرض السؤال والتصحيح الفوري
       =========================== */
    function loadQuestion() {
      questionLocked = false;
      const qData = QUESTIONS[currentQuestionIndex];
      const activePlayer = players[currentPlayerIndex];

      // تحديث الرأس
      document.getElementById('levelDisplay').textContent = `${qData.level} • ${qData.levelLabel}`;
      document.getElementById('currentPlayerName').textContent = activePlayer.name;
      document.getElementById('currentPlayerScore').textContent = activePlayer.score;
      document.getElementById('questionCategoryBadge').textContent = `${qData.stopIcon} محطة ${qData.stop} • ${qData.category}`;
      document.getElementById('questionDifficultyBadge').textContent = `+${qData.points} نقاط`;
      document.getElementById('questionText').textContent = qData.q;

      // إخفاء التلميح والتغذية الراجعة
      document.getElementById('hintBox').classList.add('hidden');
      document.getElementById('feedbackBox').classList.add('hidden');

      // توليد الخيارات
      const optContainer = document.getElementById('optionsContainer');
      optContainer.innerHTML = '';
      const letters = ['أ', 'ب', 'ج', 'د'];
      qData.options.forEach((optText, idx) => {
        const btn = document.createElement('button');
        btn.id = `optBtn-${idx}`;
        btn.onclick = () => selectAnswer(idx);
        btn.className = 'game-btn w-full text-right bg-sky-50 hover:bg-sky-100 text-slate-800 font-bold text-base sm:text-lg p-4 rounded-2xl border-2 border-sky-200 flex items-center gap-3';
        btn.innerHTML = `
          <span class="w-8 h-8 rounded-xl bg-white text-sky-700 font-black text-sm flex items-center justify-center border border-sky-200 shrink-0">${letters[idx]}</span>
          <span>${optText}</span>
        `;
        optContainer.appendChild(btn);
      });

      renderCityStops();
      renderLeaderboard();
      updateToolButtons();
    }

    function selectAnswer(chosenIndex) {
      if (questionLocked) return;
      questionLocked = true;

      const qData = QUESTIONS[currentQuestionIndex];
      const activePlayer = players[currentPlayerIndex];
      const isCorrect = chosenIndex === qData.answer;

      // تعطيل كل الأزرار وإبراز الصحيح والخطأ
      qData.options.forEach((_, idx) => {
        const btn = document.getElementById(`optBtn-${idx}`);
        btn.disabled = true;
        if (idx === qData.answer) {
          btn.className = 'w-full text-right bg-emerald-100 text-emerald-900 font-black text-base sm:text-lg p-4 rounded-2xl border-2 border-emerald-500 flex items-center gap-3';
        } else if (idx === chosenIndex && !isCorrect) {
          btn.className = 'w-full text-right bg-rose-100 text-rose-900 font-black text-base sm:text-lg p-4 rounded-2xl border-2 border-rose-500 flex items-center gap-3';
        }
      });

      const fbBox = document.getElementById('feedbackBox');
      const fbIcon = document.getElementById('feedbackIcon');
      const fbTitle = document.getElementById('feedbackTitle');
      const fbMsg = document.getElementById('feedbackMessage');

      if (isCorrect) {
        sfxCorrect();
        activePlayer.score += qData.points;
        activePlayer.correct++;
        currentStreak++;
        spawnConfetti(18);

        // فتح الشارات
        unlockBadge('first');
        if (currentStreak >= 3) unlockBadge('streak3');
        if (qData.level >= 2) unlockBadge('level2');
        if (currentQuestionIndex === QUESTIONS.length - 1) unlockBadge('park');

        fbBox.className = 'rounded-2xl p-4 border-2 border-emerald-400 bg-emerald-50 text-emerald-900 mb-4 animate-pop';
        fbIcon.textContent = '🎉';
        fbTitle.textContent = `إجابة صحيحة يا بطل! (+${qData.points} نقاط)`;
        fbMsg.textContent = qData.explain;
      } else {
        sfxWrong();
        activePlayer.wrong++;
        currentStreak = 0;

        fbBox.className = 'rounded-2xl p-4 border-2 border-rose-300 bg-rose-50 text-rose-900 mb-4 animate-pop';
        fbIcon.textContent = '💡';
        fbTitle.textContent = 'حاول مرة أخرى في المعلومة القادمة! (التصحيح الفوري)';
        fbMsg.textContent = qData.explain;
      }

      document.getElementById('currentPlayerScore').textContent = activePlayer.score;
      document.getElementById('nextQuestionBtn').textContent =
        currentQuestionIndex === QUESTIONS.length - 1 ? 'عرض النتيجة والحديقة 🌳' : 'التالي ⬅️';
      fbBox.classList.remove('hidden');
      renderLeaderboard();
    }

    function nextQuestion() {
      currentQuestionIndex++;
      if (currentQuestionIndex >= QUESTIONS.length) {
        endGame(false);
        return;
      }
      // تبديل الدور بين اللاعبين/الفرق في اللعب الجماعي
      currentPlayerIndex = (currentPlayerIndex + 1) % players.length;
      loadQuestion();
    }

    /* ===========================
       8. الأدوات المساعدة لناصر
       =========================== */
    function updateToolButtons() {
      document.getElementById('hintCount').textContent = tools.hint;
      document.getElementById('fiftyCount').textContent = tools.fifty;
      document.getElementById('freezeCount').textContent = tools.freeze;

      document.getElementById('toolHintBtn').disabled = tools.hint <= 0 || questionLocked;
      document.getElementById('toolFiftyBtn').disabled = tools.fifty <= 0 || questionLocked;
      document.getElementById('toolFreezeBtn').disabled = tools.freeze <= 0 || isTimerFrozen;
    }

    function useHintTool() {
      if (tools.hint <= 0 || questionLocked) return;
      tools.hint--;
      sfxTool();
      document.getElementById('hintText').textContent = QUESTIONS[currentQuestionIndex].hint;
      document.getElementById('hintBox').classList.remove('hidden');
      updateToolButtons();
    }

    function useFiftyTool() {
      if (tools.fifty <= 0 || questionLocked) return;
      tools.fifty--;
      sfxTool();
      const correctIdx = QUESTIONS[currentQuestionIndex].answer;
      const wrongIndices = [0, 1, 2, 3].filter(i => i !== correctIdx);
      // إزالة إجابتين خاطئتين عشوائياً
      wrongIndices.sort(() => Math.random() - 0.5).slice(0, 2).forEach(idx => {
        const btn = document.getElementById(`optBtn-${idx}`);
        if (btn) {
          btn.disabled = true;
          btn.classList.add('opacity-25', 'line-through');
        }
      });
      updateToolButtons();
    }

    function useFreezeTool() {
      if (tools.freeze <= 0 || isTimerFrozen) return;
      tools.freeze--;
      isTimerFrozen = true;
      sfxTool();
      updateTimerUI();
      updateToolButtons();
      freezeTimeout = setTimeout(() => {
        isTimerFrozen = false;
        updateTimerUI();
        updateToolButtons();
      }, 15000);
    }

    /* ===========================
       9. شاشة النهاية ومكافأة رحلة الحديقة
       =========================== */
    function endGame(timeUp) {
      stopTimer();
      sfxWin();
      spawnConfetti(45);

      document.getElementById('gameScreen').classList.add('hidden');
      document.getElementById('resultScreen').classList.remove('hidden');

      const sorted = [...players].sort((a, b) => b.score - a.score);
      const winner = sorted[0];

      document.getElementById('resultIcon').textContent = timeUp ? '⏱️🌳' : '🌳🎉';
      document.getElementById('resultTitle').textContent = timeUp
        ? 'انتهت الـ 5 دقائق! أحسنتم المحاولة!'
        : `مبروك لـ (${winner.name})! فزتم برحلة للحديقة!`;
      document.getElementById('resultSubtitle').textContent = timeUp
        ? `جمع الأبطال نقاطاً رائعة، والمركز الأول من نصيب ${winner.name}.`
        : 'أتمّ ناصر والأبطال جميع محطات مدينة الصلاة بتفوّق وإبداع!';

      const finalBoard = document.getElementById('finalLeaderboard');
      finalBoard.innerHTML = '';
      sorted.forEach((p, idx) => {
        const medal = idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : '🏅';
        const div = document.createElement('div');
        div.className = `flex items-center justify-between p-3 rounded-2xl border-2 ${
          idx === 0 ? 'bg-amber-100 border-amber-400' : 'bg-white border-amber-200'
        }`;
        div.innerHTML = `
          <div class="flex items-center gap-2.5">
            <span class="text-2xl">${medal}</span>
            <div>
              <div class="font-black text-slate-800">${p.name}</div>
              <div class="text-xs text-slate-600 font-bold">صحيحة: ${p.correct} • أخطاء: ${p.wrong}</div>
            </div>
          </div>
          <div class="text-xl font-black text-emerald-700">${p.score} نقطة</div>
        `;
        finalBoard.appendChild(div);
      });

      document.getElementById('parkRewardText').textContent =
        `يستحق البطل (${winner.name}) وجميع المشاركين تهنئة كبيرة ورحلة ممتعة في الحديقة لتفوّقهم في درس الصلاة!`;
    }

    /* ===========================
       10. مؤثر قصاصات الاحتفال (Confetti)
       =========================== */
    function spawnConfetti(count = 20) {
      const colors = ['#F59E0B', '#10B981', '#0EA5E9', '#EC4899', '#8B5CF6'];
      for (let i = 0; i < count; i++) {
        const piece = document.createElement('div');
        piece.className = 'confetti';
        piece.style.left = `${Math.random() * 100}vw`;
        piece.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
        piece.style.animationDuration = `${1.8 + Math.random() * 1.8}s`;
        piece.style.borderRadius = Math.random() > 0.5 ? '50%' : '3px';
        document.body.appendChild(piece);
        setTimeout(() => piece.remove(), 3600);
      }
    }

    // تشغيل شاشة البداية عند التحميل
    window.addEventListener('DOMContentLoaded', () => {
      renderPlayerInputs();
    });
  </script>
</body>
</html>