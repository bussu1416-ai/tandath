<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Đấu trường Tư tưởng Hồ Chí Minh — 1500 Câu • Leo Rank</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            navy: { 50:'#f0f4fa',100:'#dce5f2',200:'#b9cbe5',600:'#1e3a8a',700:'#172e6d',800:'#112252',900:'#0b1738' },
            crimson: { 50:'#fdf2f2',100:'#fae1e1',200:'#f4c7c7',600:'#9b1c1c',700:'#7f1d1d',800:'#651616' }
          }
        }
      }
    };
  </script>
  <style>
    body { font-family:'Inter',system-ui,sans-serif; background-color:#f3f6fb; }
    .custom-scroll::-webkit-scrollbar{width:6px;height:6px}
    .custom-scroll::-webkit-scrollbar-track{background:#f1f5f9;border-radius:999px}
    .custom-scroll::-webkit-scrollbar-thumb{background:#cbd5e1;border-radius:999px}
    .fade-in{animation:fadeIn .28s ease-out}
    @keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
    .nav-btn{display:inline-flex;align-items:center;gap:6px;padding:6px 12px;border-radius:12px;font-size:12px;font-weight:700;color:#cbd5e1;white-space:nowrap;transition:all .15s;cursor:pointer}
    .nav-btn:hover{background:rgba(255,255,255,.12);color:#fff}
    .nav-btn.active{background:#fbbf24;color:#0b1738}
    .pu-btn{display:inline-flex;align-items:center;gap:5px;padding:6px 10px;border-radius:10px;font-size:12px;font-weight:800;background:#fff;border:1px solid #fcd34d;color:#92400e;transition:all .15s;cursor:pointer}
    .pu-btn:hover{background:#fef3c7}
    .pu-btn:disabled{opacity:.45;cursor:not-allowed}
    .rank-shine{background-size:200% 100%;animation:shine 3s linear infinite}
    @keyframes shine{to{background-position:-200% 0}}
    .pop{animation:pop .5s cubic-bezier(.2,1.6,.4,1)}
    @keyframes pop{0%{transform:scale(.6);opacity:0}100%{transform:scale(1);opacity:1}}
  </style>
</head>
<body class="text-slate-800 min-h-screen flex flex-col">

  <!-- ================= HEADER ================= -->
  <header class="bg-gradient-to-r from-navy-900 via-navy-800 to-navy-700 text-white shadow-lg sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <button onclick="goHome()" class="flex items-center gap-2.5 text-left group">
          <div class="w-10 h-10 rounded-xl bg-crimson-600 flex items-center justify-center shadow-inner border border-white/20 shrink-0 group-hover:scale-105 transition">
            <svg class="w-6 h-6 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
          </div>
          <div>
            <h1 class="text-sm sm:text-base font-extrabold leading-tight tracking-tight">Đấu trường Tư tưởng Hồ Chí Minh</h1>
            <p class="text-[11px] sm:text-xs text-slate-300 mt-0.5">1.500 câu • 6 chương • 30 ải • 150 bộ đề • Leo rank đến Chiến Tướng</p>
          </div>
        </button>

        <nav class="order-3 w-full sm:order-2 sm:w-auto flex items-center gap-1 overflow-x-auto custom-scroll">
          <button data-nav="home" onclick="goHome()" class="nav-btn active">🏠 Trang chủ</button>
          <button data-nav="leaderboard" onclick="openLeaderboard()" class="nav-btn">🏆 Xếp hạng</button>
          <button data-nav="shop" onclick="openShop()" class="nav-btn">🛒 Cửa hàng</button>
          <button data-nav="profile" onclick="openProfile()" class="nav-btn">👤 Hồ sơ</button>
        </nav>

        <div class="order-2 sm:order-3 flex items-center gap-2">
          <button id="headerHomeBtn" onclick="goHome()" class="hidden inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-semibold bg-white/10 hover:bg-white/20 border border-white/15 transition">← Trang chủ</button>
          <button id="accountChip" onclick="openProfile()" class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 border border-white/15 transition text-xs font-bold">
            <span id="accRankIcon">🌱</span>
            <span id="accName" class="max-w-[90px] truncate">Khách</span>
            <span id="accRP" class="text-amber-300 font-mono text-[11px]">0 RP</span>
          </button>
          <div id="headerTimerWrap" class="hidden items-center gap-2 bg-navy-900/80 px-3 py-1.5 rounded-xl border border-white/15">
            <span id="timerDisplay" class="font-mono text-sm font-bold tabular-nums tracking-wider">45:00</span>
            <button id="timerPauseBtn" onclick="toggleTimer()" title="Tạm dừng / Tiếp tục" class="ml-0.5 p-0.5 rounded hover:bg-white/15 text-slate-200 hover:text-white transition">
              <svg id="pauseSvg" class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zM7 8a1 1 0 012 0v4a1 1 0 11-2 0V8zm5-1a1 1 0 00-1 1v4a1 1 0 102 0V8a1 1 0 00-1-1z" clip-rule="evenodd"/></svg>
              <svg id="playSvg" class="w-4 h-4 hidden" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd"/></svg>
            </button>
          </div>
        </div>
      </div>

      <div id="headerProgressWrap" class="hidden mt-2.5">
        <div class="flex items-center justify-between text-[11px] sm:text-xs text-slate-200 mb-1">
          <span id="quizTitleHeader" class="font-semibold truncate pr-2">Đang làm bài</span>
          <span id="progressText" class="font-mono shrink-0">0/10 (0%)</span>
        </div>
        <div class="w-full h-1.5 bg-navy-900/80 rounded-full overflow-hidden">
          <div id="progressBar" class="h-full bg-gradient-to-r from-amber-400 to-emerald-400 transition-all duration-300 rounded-full" style="width:0%;"></div>
        </div>
      </div>
    </div>
  </header>

  <!-- ================= VIEW: HOME ================= -->
  <main id="viewHome" data-view class="max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 flex-1 fade-in">
    <section class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-navy-900 via-navy-800 to-crimson-800 text-white shadow-xl p-6 sm:p-8 mb-6 border border-white/10">
      <div class="absolute -right-12 -top-12 w-56 h-56 rounded-full bg-amber-400/10 blur-2xl pointer-events-none"></div>
      <div class="absolute -left-12 -bottom-16 w-64 h-64 rounded-full bg-crimson-600/25 blur-2xl pointer-events-none"></div>
      <div class="relative z-10 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
        <div class="max-w-2xl">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/15 backdrop-blur text-amber-300 text-xs font-bold uppercase tracking-wider mb-3 border border-white/10">
            <span>★ Mùa giải 2026 • 1.500 câu • 6 chương • 30 ải</span>
          </div>
          <h2 class="text-2xl sm:text-3xl lg:text-4xl font-extrabold tracking-tight leading-tight">Leo Rank Tư tưởng Hồ Chí Minh</h2>
          <p class="text-sm sm:text-base text-slate-200 mt-2.5 leading-relaxed">
            Vượt <strong>30 ải</strong> qua <strong>150 bộ đề</strong> để leo hạng:
            <strong class="text-amber-300">Đồng → Bạc → Vàng → Bạch Kim → Kim Cương → Cao Thủ</strong>.
            Hoàn thành cả 6 chương mở khóa <strong>Đề tổng hợp</strong> để lên <strong class="text-rose-300">Chiến Tướng</strong>, chinh phục <strong>Đề siêu cấp 100 câu</strong> để thành <strong class="text-fuchsia-300">Huyền Thoại</strong>.
          </p>
          <div class="flex flex-wrap items-center gap-3 mt-5">
            <button onclick="continueJourney()" class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-2xl bg-amber-400 hover:bg-amber-300 text-navy-900 font-extrabold text-sm sm:text-base shadow-lg hover:shadow-xl transition active:scale-[0.98]">▶ Tiếp tục hành trình</button>
            <button onclick="scrollToChapters()" class="inline-flex items-center gap-2 px-4 py-3 rounded-2xl bg-white/10 hover:bg-white/20 text-white font-semibold text-sm border border-white/15 transition">📚 Chọn chương</button>
            <button onclick="openLeaderboard()" class="inline-flex items-center gap-2 px-4 py-3 rounded-2xl bg-white/10 hover:bg-white/20 text-white font-semibold text-sm border border-white/15 transition">🏆 Bảng xếp hạng</button>
          </div>
        </div>
        <div id="heroRankCard" class="shrink-0 lg:w-80"></div>
      </div>
    </section>

    <section id="homeStats" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 mb-8"></section>

    <section class="mb-8">
      <div class="mb-3">
        <h3 class="text-xl font-extrabold text-navy-900">🏅 Hành trình leo rank</h3>
        <p class="text-sm text-slate-500">Làm xong Chương 1 → Đồng • Hoàn thành đủ 6 chương → Cao Thủ • Vượt Đề tổng hợp → Chiến Tướng • Vượt Đề siêu cấp → Huyền Thoại</p>
      </div>
      <div id="rankLadder" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-9 gap-2.5"></div>
    </section>

    <section id="chaptersSection" class="mb-10">
      <div class="mb-4">
        <h3 class="text-xl font-extrabold text-navy-900">📚 6 Chương — 30 Ải — 150 Bộ đề</h3>
        <p class="text-sm text-slate-500 mt-0.5">Mỗi chương 250 câu chia 5 ải; mỗi ải gồm 5 bộ đề (10 câu) và 1 cửa ải “Vượt ải”. Vượt ải mới mở khóa ải kế tiếp.</p>
      </div>
      <div id="chaptersGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4"></div>
    </section>

    <section class="mb-10">
      <div class="mb-4">
        <h3 class="text-xl font-extrabold text-navy-900">⚔️ Đấu trường xếp hạng</h3>
        <p class="text-sm text-slate-500 mt-0.5">Chỉ mở khóa khi đủ điều kiện — đây là nơi quyết định thứ hạng cao nhất.</p>
      </div>
      <div id="arenaGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <section id="historySection" class="bg-white rounded-3xl shadow-sm border border-slate-200/90 p-5 sm:p-6">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
        <div>
          <h3 class="text-lg font-extrabold text-navy-900">Lịch sử làm bài gần đây</h3>
          <p class="text-xs sm:text-sm text-slate-500">Tự động lưu trên trình duyệt của bạn bằng localStorage.</p>
        </div>
        <button onclick="confirmClearHistory()" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-rose-50 text-slate-600 hover:text-rose-700 border border-slate-200 hover:border-rose-200 transition">Xóa lịch sử</button>
      </div>
      <div id="historyContainer" class="overflow-x-auto"></div>
    </section>
  </main>

  <!-- ================= VIEW: CHAPTER ================= -->
  <main id="viewChapter" data-view class="hidden max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 flex-1 fade-in">
    <div class="flex items-center justify-between gap-2 mb-3">
      <button onclick="goHome()" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-white border border-slate-200 hover:bg-slate-50 text-navy-800 transition">← Trang chủ</button>
      <button onclick="openLeaderboard()" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-white border border-slate-200 hover:bg-slate-50 text-navy-800 transition">🏆 Xếp hạng</button>
    </div>
    <div id="chapterHeader" class="mb-6"></div>
    <div id="stagesContainer" class="space-y-4"></div>
  </main>

  <!-- ================= VIEW: QUIZ ================= -->
  <main id="viewQuiz" data-view class="hidden max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-5 sm:py-6 flex-1 fade-in">
    <div class="bg-white rounded-2xl shadow-sm border border-slate-200/90 p-3.5 sm:p-4 mb-4 flex flex-col md:flex-row md:items-center md:justify-between gap-3">
      <div>
        <div class="flex flex-wrap items-center gap-2">
          <span id="quizModeBadge" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-crimson-100 text-crimson-700">Thi thử</span>
          <span id="quizCountBadge" class="text-xs font-semibold text-slate-500">10 câu hỏi</span>
          <span id="retryTag" class="hidden px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-100 text-amber-800">Đang làm lại câu sai</span>
        </div>
        <h2 id="quizMainTitle" class="text-base sm:text-lg font-extrabold text-navy-900 mt-1">Tiêu đề bài thi</h2>
      </div>
      <div class="flex flex-wrap items-center gap-2">
        <label id="instantToggleWrap" class="hidden inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-navy-50 border border-navy-100 text-xs font-semibold text-navy-800 cursor-pointer select-none">
          <input id="instantFeedbackToggle" type="checkbox" checked onchange="toggleInstantFeedback()" class="rounded text-navy-700 focus:ring-navy-500" />
          Hiện đáp án ngay
        </label>
        <button id="submitTopBtn" onclick="openSubmitModal()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-crimson-600 hover:bg-crimson-700 text-white shadow-sm transition">✓ Nộp bài</button>
      </div>
    </div>

    <div id="powerupBar" class="mb-5 bg-gradient-to-r from-amber-50 to-orange-50 border border-amber-200 rounded-2xl p-3 flex flex-wrap items-center gap-2">
      <span class="text-xs font-extrabold text-amber-800 uppercase tracking-wider">⚡ Siêu cấp</span>
      <span class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-white border border-amber-200 text-xs font-bold text-amber-800">💡 50:50 ×<span id="puFiftyCount">0</span></span>
      <button onclick="useTime()" class="pu-btn">⏱️ +30 giây ×<span id="puTimeCount">0</span></button>
      <button onclick="useX2()" class="pu-btn">⚡ x2 RP ×<span id="puX2Count">0</span></button>
      <span id="puHint" class="text-[11px] text-amber-700 ml-auto">Mua thêm vật phẩm tại 🛒 Cửa hàng</span>
    </div>

    <section id="resultBanner" class="hidden fade-in mb-6 bg-white rounded-3xl shadow-md border border-slate-200 overflow-hidden">
      <div class="bg-gradient-to-r from-navy-900 via-navy-800 to-navy-700 px-5 sm:px-6 py-4 text-white flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
        <div>
          <h3 class="text-lg sm:text-xl font-extrabold">Kết quả bài làm</h3>
          <p id="resultSubtext" class="text-xs sm:text-sm text-slate-200 mt-0.5"></p>
        </div>
        <span id="gradeBadge" class="inline-flex items-center px-4 py-1.5 rounded-full text-sm font-bold bg-amber-400 text-navy-900 shadow-sm self-start sm:self-auto">Xếp loại: --</span>
      </div>
      <div class="p-5 sm:p-6">
        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3">
          <div class="bg-navy-50 border border-navy-100 rounded-2xl p-3.5 text-center"><p class="text-[11px] font-semibold text-slate-500 uppercase tracking-wider">Điểm hệ 10</p><p id="resScoreTen" class="text-3xl font-extrabold text-navy-800 mt-1">0.0</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 text-center"><p class="text-[11px] font-semibold text-slate-500 uppercase tracking-wider">Phần trăm</p><p id="resPercent" class="text-2xl sm:text-3xl font-extrabold text-slate-800 mt-1">0%</p></div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-3.5 text-center"><p class="text-[11px] font-semibold text-emerald-700 uppercase tracking-wider">Số câu đúng</p><p id="resCorrect" class="text-2xl sm:text-3xl font-extrabold text-emerald-700 mt-1">0</p></div>
          <div class="bg-rose-50 border border-rose-200 rounded-2xl p-3.5 text-center"><p class="text-[11px] font-semibold text-rose-700 uppercase tracking-wider">Số câu sai</p><p id="resWrong" class="text-2xl sm:text-3xl font-extrabold text-rose-700 mt-1">0</p></div>
          <div class="bg-amber-50 border border-amber-200 rounded-2xl p-3.5 text-center"><p class="text-[11px] font-semibold text-amber-700 uppercase tracking-wider">Chưa làm</p><p id="resUnanswered" class="text-2xl sm:text-3xl font-extrabold text-amber-700 mt-1">0</p></div>
          <div class="bg-indigo-50 border border-indigo-200 rounded-2xl p-3.5 text-center"><p class="text-[11px] font-semibold text-indigo-700 uppercase tracking-wider">Thời gian</p><p id="resTime" class="text-2xl sm:text-3xl font-extrabold text-indigo-800 mt-1 font-mono">00:00</p></div>
        </div>

        <div id="rewardPanel" class="mt-5 hidden"></div>

        <div class="mt-6">
          <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-3">Thống kê độ chính xác theo từng chương</h4>
          <div id="chapterBreakdown" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-2.5"></div>
        </div>

        <div class="mt-6 pt-5 border-t border-slate-100 flex flex-wrap items-center justify-between gap-3">
          <div class="inline-flex bg-slate-100 p-1 rounded-xl">
            <button id="reviewAllBtn" onclick="setReviewFilter('all')" class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-white text-navy-900 shadow-xs transition">Xem tất cả câu</button>
            <button id="reviewWrongBtn" onclick="setReviewFilter('wrong')" class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold text-slate-600 hover:text-slate-900 transition">Chỉ câu sai / chưa làm</button>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button id="retryWrongBtn" onclick="retryWrongQuestions()" class="hidden inline-flex items-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-crimson-600 hover:bg-crimson-700 text-white shadow-sm transition">↻ Làm lại các câu sai</button>
            <button onclick="goHome()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-navy-700 hover:bg-navy-800 text-white transition">Về Trang chủ</button>
          </div>
        </div>
      </div>
    </section>

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      <div class="lg:col-span-8 space-y-4">
        <div id="questionsContainer" class="space-y-4"></div>
        <div id="bottomSubmitBar" class="pt-2 pb-6 flex flex-col sm:flex-row items-center justify-between gap-3">
          <p id="bottomStatusText" class="text-sm text-slate-600 font-medium">Đã chọn 0 / 0 câu hỏi.</p>
          <button onclick="openSubmitModal()" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3 rounded-2xl text-sm sm:text-base font-bold bg-crimson-600 hover:bg-crimson-700 text-white shadow-md transition">Nộp bài &amp; Tính điểm</button>
        </div>
      </div>

      <aside class="lg:col-span-4 lg:sticky lg:top-28">
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200/90 p-4 sm:p-5">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-sm sm:text-base font-extrabold text-navy-900">Bảng điều hướng</h3>
            <span id="navBadgeCount" class="text-xs font-bold px-2.5 py-1 rounded-full bg-navy-50 text-navy-700">0 câu</span>
          </div>
          <div class="flex flex-wrap items-center gap-x-3 gap-y-1.5 text-[11px] text-slate-600 mb-3 pb-3 border-b border-slate-100">
            <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-slate-100 border border-slate-300"></span> Chưa làm</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-navy-700"></span> Đã chọn</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-amber-400"></span> Phân vân</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-emerald-600"></span> Đúng</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-rose-600"></span> Sai</span>
          </div>
          <div id="navigatorGrid" class="grid grid-cols-5 sm:grid-cols-10 lg:grid-cols-5 gap-2 max-h-[380px] overflow-y-auto custom-scroll pr-1"></div>
          <div class="mt-4 pt-3 border-t border-slate-100 grid grid-cols-3 gap-2 text-center">
            <div class="bg-slate-50 rounded-xl p-2"><p class="text-[10px] font-bold uppercase text-slate-400">Đã làm</p><p id="sideAnswered" class="text-base font-extrabold text-navy-700">0</p></div>
            <div class="bg-slate-50 rounded-xl p-2"><p class="text-[10px] font-bold uppercase text-slate-400">Phân vân</p><p id="sideFlagged" class="text-base font-extrabold text-amber-600">0</p></div>
            <div class="bg-slate-50 rounded-xl p-2"><p class="text-[10px] font-bold uppercase text-slate-400">Chưa làm</p><p id="sideRemaining" class="text-base font-extrabold text-slate-600">0</p></div>
          </div>
        </div>
      </aside>
    </div>
  </main>

  <!-- ================= VIEW: LEADERBOARD ================= -->
  <main id="viewLeaderboard" data-view class="hidden max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 flex-1 fade-in">
    <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
      <div>
        <h2 class="text-2xl font-extrabold text-navy-900">🏆 Bảng xếp hạng</h2>
        <p class="text-sm text-slate-500">Xếp theo RP tích lũy. Đăng ký tài khoản để tên của bạn xuất hiện trên bảng.</p>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="openServerConfig()" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-white border border-slate-200 hover:bg-slate-50 text-navy-800 transition">⚙️ Máy chủ</button>
        <button onclick="goHome()" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-white border border-slate-200 hover:bg-slate-50 text-navy-800 transition">← Trang chủ</button>
      </div>
    </div>
    <div class="flex items-center gap-1 bg-slate-100 p-1 rounded-xl w-fit mb-4">
      <button id="lbTabLocal" onclick="switchLbTab('local')" class="px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-white text-navy-900 shadow-xs transition">💻 Máy này</button>
      <button id="lbTabServer" onclick="switchLbTab('server')" class="px-4 py-1.5 rounded-lg text-xs sm:text-sm font-semibold text-slate-600 transition">🌐 Máy chủ</button>
    </div>
    <div id="lbContent" class="bg-white rounded-3xl border border-slate-200 shadow-sm p-4 sm:p-6"></div>
  </main>

  <!-- ================= VIEW: SHOP ================= -->
  <main id="viewShop" data-view class="hidden max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 flex-1 fade-in">
    <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
      <div>
        <h2 class="text-2xl font-extrabold text-navy-900">🛒 Cửa hàng Siêu cấp &amp; Thành tựu</h2>
        <p class="text-sm text-slate-500">Dùng <strong>Xu</strong> nhận được từ vượt ải, thăng hạng để mua vật phẩm hỗ trợ.</p>
      </div>
      <div class="flex items-center gap-2">
        <span id="shopCoins" class="px-3 py-1.5 rounded-xl bg-amber-100 text-amber-800 text-sm font-extrabold border border-amber-200">🪙 0 xu</span>
        <button onclick="goHome()" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-white border border-slate-200 hover:bg-slate-50 text-navy-800 transition">← Trang chủ</button>
      </div>
    </div>
    <div id="shopGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-8"></div>
    <div>
      <h3 class="text-xl font-extrabold text-navy-900 mb-3">🎖️ Bộ sưu tập thành tựu</h3>
      <div id="achieveList" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"></div>
    </div>
  </main>

  <!-- ================= VIEW: PROFILE ================= -->
  <main id="viewProfile" data-view class="hidden max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 flex-1 fade-in">
    <div id="profileContent"></div>
  </main>

  <!-- ================= MODAL: GENERIC ================= -->
  <div id="modalOverlay" class="fixed inset-0 bg-slate-900/55 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 fade-in border border-slate-200">
      <div class="flex items-start gap-3">
        <div class="w-10 h-10 rounded-xl bg-crimson-50 text-crimson-600 flex items-center justify-center shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z" /></svg>
        </div>
        <div>
          <h3 id="modalTitle" class="text-base font-extrabold text-slate-900">Xác nhận</h3>
          <p id="modalMessage" class="text-sm text-slate-600 mt-1 leading-relaxed"></p>
        </div>
      </div>
      <div class="mt-6 flex items-center justify-end gap-2.5">
        <button onclick="closeModal()" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition">Hủy</button>
        <button id="modalConfirmBtn" class="px-4 py-2 rounded-xl text-sm font-bold text-white bg-crimson-600 hover:bg-crimson-700 shadow-sm transition">Xác nhận</button>
      </div>
    </div>
  </div>

  <!-- ================= MODAL: AUTH ================= -->
  <div id="authOverlay" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-3xl shadow-2xl max-w-md w-full p-6 fade-in border border-slate-200 my-6">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-extrabold text-navy-900">👤 Tài khoản học viên</h3>
        <button onclick="closeAuth()" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold">✕</button>
      </div>
      <div class="grid grid-cols-2 gap-1 bg-slate-100 p-1 rounded-xl mb-4">
        <button id="authTabRegister" onclick="setAuthTab('register')" class="py-1.5 rounded-lg text-sm font-bold bg-white text-navy-900 shadow-xs">Đăng ký</button>
        <button id="authTabLogin" onclick="setAuthTab('login')" class="py-1.5 rounded-lg text-sm font-semibold text-slate-600">Đăng nhập</button>
      </div>
      <div id="authRegisterForm" class="space-y-2.5">
        <label class="block text-xs font-bold text-slate-600">Tên học viên (hiển thị trên BXH)</label>
        <input id="regName" maxlength="24" placeholder="VD: Nguyễn Văn A" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-navy-200 outline-none" />
        <label class="block text-xs font-bold text-slate-600">Email</label>
        <input id="regEmail" type="email" placeholder="vd@gmail.com" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-navy-200 outline-none" />
        <label class="block text-xs font-bold text-slate-600">Mật khẩu (≥ 4 ký tự)</label>
        <input id="regPass" type="password" placeholder="••••••" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-navy-200 outline-none" />
        <p class="text-[11px] text-slate-500 leading-relaxed pt-1">Khi đăng ký, thông tin tài khoản sẽ được gửi tới <strong>máy chủ</strong> (nếu đã cấu hình) hoặc mở sẵn thư Gmail gửi về <strong>bussulol1407@gmail.com</strong>. Tiến độ đang chơi với tư cách Khách sẽ được chuyển sang tài khoản mới.</p>
        <button onclick="doRegister()" class="w-full py-2.5 rounded-xl text-sm font-extrabold bg-navy-700 hover:bg-navy-800 text-white shadow-sm transition">🚀 Đăng ký &amp; Gửi thông tin</button>
      </div>
      <div id="authLoginForm" class="hidden space-y-2.5">
        <label class="block text-xs font-bold text-slate-600">Tên đăng nhập hoặc Email</label>
        <input id="loginName" placeholder="Tên học viên / email" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-navy-200 outline-none" />
        <label class="block text-xs font-bold text-slate-600">Mật khẩu</label>
        <input id="loginPass" type="password" placeholder="••••••" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-navy-200 outline-none" />
        <button onclick="doLogin()" class="w-full py-2.5 rounded-xl text-sm font-extrabold bg-crimson-600 hover:bg-crimson-700 text-white shadow-sm transition">Đăng nhập</button>
        <p class="text-[11px] text-slate-500">Tài khoản được lưu trên trình duyệt này (localStorage).</p>
      </div>
      <p id="authMsg" class="text-xs mt-3 font-semibold"></p>
    </div>
  </div>

  <!-- ================= MODAL: SERVER CONFIG ================= -->
  <div id="serverOverlay" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-3xl shadow-2xl max-w-2xl w-full p-6 fade-in border border-slate-200 my-6 max-h-[92vh] overflow-y-auto custom-scroll">
      <div class="flex items-center justify-between mb-3">
        <h3 class="text-lg font-extrabold text-navy-900">⚙️ Cấu hình máy chủ (tùy chọn)</h3>
        <button onclick="closeServerConfig()" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold">✕</button>
      </div>
      <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-3">Dán URL Web App của Google Apps Script (miễn phí) hoặc API của bạn để nhận <strong>đăng ký tài khoản</strong>, <strong>cập nhật điểm</strong> và trả về <strong>bảng xếp hạng</strong>. Nếu chưa cấu hình, ứng dụng sẽ mở Gmail soạn sẵn thư gửi về <strong>bussulol1407@gmail.com</strong>.</p>
      <div class="flex flex-col sm:flex-row gap-2 mb-2">
        <input id="serverUrlInput" placeholder="https://script.google.com/macros/s/.../exec" class="flex-1 px-3 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-navy-200 outline-none" />
        <div class="flex gap-2">
          <button onclick="saveServerUrl()" class="px-4 py-2 rounded-xl text-xs font-bold bg-navy-700 hover:bg-navy-800 text-white transition">Lưu URL</button>
          <button onclick="testServer()" class="px-4 py-2 rounded-xl text-xs font-bold bg-emerald-600 hover:bg-emerald-700 text-white transition">Kiểm tra</button>
          <button onclick="clearServerUrl()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-rose-50 text-slate-700 transition">Xóa</button>
        </div>
      </div>
      <p id="serverMsg" class="text-xs font-semibold text-slate-600 mb-3"></p>
      <details class="bg-slate-50 rounded-2xl border border-slate-200 p-3 mb-3">
        <summary class="cursor-pointer text-sm font-bold text-navy-900">📜 Hướng dẫn tạo máy chủ miễn phí bằng Google Apps Script (nhận email về Gmail của bạn)</summary>
        <ol class="list-decimal ml-5 mt-2 space-y-1 text-xs text-slate-600 leading-relaxed">
          <li>Mở <strong>Google Sheets</strong> → tạo bảng tính mới → menu <strong>Tiện ích mở rộng (Extensions) → Apps Script</strong>.</li>
          <li>Xóa hết mã mặc định, dán toàn bộ đoạn mã bên dưới rồi bấm <strong>Lưu</strong>.</li>
          <li>Bấm <strong>Triển khai (Deploy) → Triển khai mới (New deployment) → Loại: Ứng dụng web (Web app)</strong>.</li>
          <li>Chọn <strong>Thực thi bởi: Tôi (Me)</strong> và <strong>Ai có quyền truy cập: Bất kỳ ai (Anyone)</strong> → Triển khai → cấp quyền.</li>
          <li>Sao chép URL kết thúc bằng <strong>/exec</strong> → dán vào ô URL ở trên → bấm <strong>Lưu URL</strong>.</li>
        </ol>
        <pre id="appsScriptCode" class="mt-3 p-3 rounded-xl bg-navy-900 text-emerald-200 text-[10px] sm:text-[11px] whitespace-pre-wrap break-all max-h-64 overflow-y-auto custom-scroll"></pre>
        <button onclick="copyAppsScript()" class="mt-2 px-3 py-1.5 rounded-lg text-xs font-bold bg-navy-700 hover:bg-navy-800 text-white transition">📋 Sao chép mã Apps Script</button>
      </details>
      <div class="flex flex-wrap items-center gap-2">
        <button onclick="syncPending()" class="px-4 py-2 rounded-xl text-xs font-bold bg-amber-400 hover:bg-amber-300 text-navy-900 transition">🔄 Đồng bộ dữ liệu đang chờ (<span id="pendingCount">0</span>)</button>
        <button onclick="openGmailLatest()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition">✉️ Mở thư đăng ký gần nhất qua Gmail</button>
      </div>
    </div>
  </div>

  <!-- ================= MODAL: RANK UP ================= -->
  <div id="rankUpOverlay" class="fixed inset-0 bg-slate-900/70 backdrop-blur-xs z-[60] hidden items-center justify-center p-4">
    <div class="bg-gradient-to-br from-navy-900 via-navy-800 to-crimson-800 text-white rounded-3xl p-8 text-center max-w-sm w-full border border-amber-400/40 shadow-2xl pop">
      <div id="rankUpIcon" class="text-6xl mb-2">🥉</div>
      <p class="text-amber-300 text-xs font-extrabold uppercase tracking-widest">Thăng hạng!</p>
      <h3 id="rankUpTitle" class="text-3xl font-extrabold mt-1">Đồng</h3>
      <p id="rankUpDesc" class="text-sm text-slate-200 mt-3 leading-relaxed"></p>
      <button onclick="closeRankUp()" class="mt-6 px-6 py-2.5 rounded-2xl bg-amber-400 hover:bg-amber-300 text-navy-900 font-extrabold text-sm transition">Tuyệt vời! 🎉</button>
    </div>
  </div>

  <div id="toast" class="fixed bottom-5 right-5 z-[70] hidden bg-navy-900 text-white px-4 py-2.5 rounded-xl shadow-lg text-sm font-medium border border-white/15 fade-in max-w-xs"></div>

  <footer class="bg-white border-t border-slate-200 mt-10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 text-center text-xs text-slate-500">
      Hệ thống ôn tập trắc nghiệm <strong>Tư tưởng Hồ Chí Minh (Giáo trình 2026)</strong> • 6 Chương • 1.500 Câu hỏi • 30 Ải • Leo Rank
    </div>
  </footer>

  <!-- MÃ GOOGLE APPS SCRIPT (dùng cho nút Sao chép) -->
  <script type="text/plain" id="appsScriptSrc">
/**
 * MÁY CHỦ MIỄN PHÍ CHO ỨNG DỤNG "TTHCM 1500 - LEO RANK"
 * 1) Tạo Google Sheets moi -> Extensions -> Apps Script -> dán toàn bộ mã này.
 * 2) Deploy -> New deployment -> Web app:
 *      Execute as: Me   |   Who has access: Anyone
 * 3) Copy URL kết thúc bằng /exec -> dán vào ô "URL máy chủ" trong ứng dụng.
 * Mỗi đăng ký/cập nhật điểm sẽ: gửi email về ADMIN_EMAIL + ghi vào sheet TTHCM_Accounts.
 * Bảng xếp hạng: gọi GET <URL>?action=leaderboard
 */
const ADMIN_EMAIL = 'bussulol1407@gmail.com';
const SHEET_NAME = 'TTHCM_Accounts';

function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents);
    const isReg = data.type === 'register';
    const subject = (isReg ? '[TTHCM 1500] Đăng ký mới: ' : '[TTHCM 1500] Cập nhật điểm: ') + (data.name || 'Học viên');
    const lines = Object.keys(data).map(function (k) {
      return k + ': ' + (typeof data[k] === 'object' ? JSON.stringify(data[k]) : data[k]);
    });
    MailApp.sendEmail(ADMIN_EMAIL, subject, lines.join('\n'));
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    if (ss) {
      const sh = ss.getSheetByName(SHEET_NAME) || ss.insertSheet(SHEET_NAME);
      if (sh.getLastRow() === 0) sh.appendRow(['Thời gian', 'Loại', 'Tên', 'Email', 'Rank', 'RP', 'Xu', 'JSON']);
      sh.appendRow([new Date(), data.type || '', data.name || '', data.email || '', data.rank || '', data.rp || 0, data.coins || 0, JSON.stringify(data)]);
    }
    return ContentService.createTextOutput(JSON.stringify({ ok: true })).setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ ok: false, error: String(err) })).setMimeType(ContentService.MimeType.JSON);
  }
}

function doGet(e) {
  try {
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const sh = ss ? ss.getSheetByName(SHEET_NAME) : null;
    const players = {};
    if (sh && sh.getLastRow() > 1) {
      const rows = sh.getDataRange().getValues().slice(1);
      rows.forEach(function (r) {
        try {
          const d = JSON.parse(r[7]);
          if (!d.email) return;
          const key = String(d.email).toLowerCase();
          if (!players[key] || (d.rp || 0) >= (players[key].rp || 0)) {
            players[key] = { name: d.name || 'Học viên', email: key, rp: d.rp || 0, coins: d.coins || 0, rank: d.rank || '', chapters: d.chapters || 0 };
          }
        } catch (x) {}
      });
    }
    return ContentService.createTextOutput(JSON.stringify({ ok: true, players: Object.values(players) })).setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ ok: false, error: String(err) })).setMimeType(ContentService.MimeType.JSON);
  }
}
  </script>

  <script>
  'use strict';
  // =====================================================================
  // NGÂN HÀNG CÂU HỎI GỐC (CORE): 250 câu gốc (5 chương) + 50 câu Chương 6
  // Định dạng: [câu hỏi, A, B, C, D, đáp án, giải thích]
  // =====================================================================
  const CORE_Q = {};
  CORE_Q[1] = [
    ['Khái niệm "Tư tưởng Hồ Chí Minh" được nêu chuẩn mực tại Đại hội đại biểu toàn quốc lần thứ mấy của Đảng?', 'Đại hội IX (2001)', 'Đại hội X (2006)', 'Đại hội XI (2011)', 'Đại hội XIII (2021)', 'C', 'Đại hội XI (2011) đưa ra định nghĩa chuẩn mực, toàn diện nhất về Tư tưởng Hồ Chí Minh.'],
    ['Theo khái niệm tại Đại hội XI, Tư tưởng Hồ Chí Minh là kết quả vận dụng và phát triển sáng tạo chủ nghĩa nào?', 'Chủ nghĩa xã hội không tưởng', 'Chủ nghĩa Mác - Lênin', 'Chủ nghĩa Tam dân', 'Chủ nghĩa dân chủ tư sản', 'B', 'Chủ nghĩa Mác - Lênin được Hồ Chí Minh vận dụng và phát triển sáng tạo vào điều kiện Việt Nam.'],
    ['Giá trị cơ bản nhất trong quá trình hình thành và phát triển tư tưởng Hồ Chí Minh là gì?', 'Truyền thống nhân nghĩa phương Đông', 'Chủ nghĩa Mác - Lênin', 'Văn hóa khai sáng phương Tây', 'Kinh nghiệm cải cách cận đại', 'B', 'Chủ nghĩa Mác - Lênin giữ vai trò cơ sở lý luận quyết định bản chất khoa học, cách mạng.'],
    ['Mục tiêu xây dựng đất nước trong Tư tưởng Hồ Chí Minh là nước Việt Nam như thế nào?', 'Hòa bình, trung lập, thịnh vượng, hiện đại', 'Hòa bình, thống nhất, độc lập, dân chủ và giàu mạnh', 'Độc lập, tự chủ, liên bang, phát triển', 'Dân chủ, tư bản, hội nhập, bền vững', 'B', 'Đây là mục tiêu xuyên suốt được Người khẳng định cả trong Di chúc.'],
    ['Con đường phát triển của dân tộc Việt Nam theo Tư tưởng Hồ Chí Minh là gì?', 'Độc lập dân tộc gắn liền với chủ nghĩa xã hội', 'Dân chủ tư sản gắn với kinh tế thị trường', 'Tự cường dân tộc gắn với liên kết khu vực', 'Độc lập tự trị gắn với cải cách hành chính', 'A', 'Độc lập dân tộc gắn liền với chủ nghĩa xã hội là sợi chỉ đỏ xuyên suốt cách mạng Việt Nam.'],
    ['Cùng với chủ nghĩa Mác - Lênin, Tư tưởng Hồ Chí Minh giữ vai trò gì đối với Đảng ta?', 'Nguồn tư liệu tham khảo lịch sử', 'Nền tảng tư tưởng và kim chỉ nam cho hành động', 'Cương lĩnh tạm thời cho từng giai đoạn', 'Chuẩn mực ngoại giao khu vực', 'B', 'Khẳng định từ Đại hội VII (1991) và các kỳ Đại hội tiếp theo.'],
    ['Văn kiện nào ngay từ khi ra đời đã thể hiện những nội dung cơ bản của Tư tưởng Hồ Chí Minh?', 'Luận cương chính trị tháng 10/1930', 'Cương lĩnh chính trị đầu tiên của Đảng', 'Nghị quyết Đại hội II', 'Báo cáo chính trị Đại hội IV', 'B', 'Cương lĩnh chính trị đầu tiên (2/1930) do Nguyễn Ái Quốc soạn thảo.'],
    ['Vì sao nhận thức về Tư tưởng Hồ Chí Minh từng có sự hiểu chưa đúng từ một bộ phận đầu những năm 1930?', 'Thiếu tư liệu lưu trữ ở trong nước', 'Chịu ảnh hưởng quan điểm tả khuynh của Đại hội VI Quốc tế Cộng sản (1928)', 'Chưa có sự thống nhất về ngôn ngữ chính trị', 'Do gián đoạn liên lạc với các nước láng giềng', 'B', 'Khuynh hướng "tả" khuynh nhấn mạnh đấu tranh giai cấp hơn nhiệm vụ giải phóng dân tộc.'],
    ['Đại hội nào của Đảng (2/1951) nêu đường lối, tác phong và đạo đức của Đảng là đường lối, tác phong và đạo đức Hồ Chủ tịch?', 'Đại hội I', 'Đại hội II', 'Đại hội III', 'Đại hội V', 'B', 'Đại hội đại biểu toàn quốc lần thứ II (2/1951).'],
    ['Trong Điếu văn ngày 2/9/1969, Ban Chấp hành Trung ương Đảng tôn vinh Chủ tịch Hồ Chí Minh là gì?', 'Nhà tư tưởng lỗi lạc của phương Đông', 'Anh hùng dân tộc vĩ đại', 'Kiến trúc sư nền dân chủ mới', 'Nhà cải cách xã hội kiệt xuất', 'B', 'Điếu văn tôn vinh Người là "Anh hùng dân tộc vĩ đại".'],
    ['Đại hội IV (12/1976) đánh giá Chủ tịch Hồ Chí Minh là ai?', 'Người sáng lập và rèn luyện Đảng ta, khai sinh nước Việt Nam Dân chủ Cộng hòa', 'Nhà lý luận kinh tế chính trị hàng đầu châu Á', 'Người khởi xướng phong trào Duy tân', 'Đại biểu duy nhất của phong trào thuộc địa', 'A', 'Đại hội IV khẳng định công lao sáng lập Đảng và khai sinh nước VNDCCH.'],
    ['Đại hội VII (1991) có mốc ý nghĩa nào nổi bật đối với Tư tưởng Hồ Chí Minh?', 'Lần đầu tiên đưa tên Người vào Di chúc', 'Khẳng định lấy chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh làm nền tảng tư tưởng, kim chỉ nam', 'Đổi tên môn học thành Hồ Chí Minh học', 'Hoàn tất việc xuất bản Toàn tập', 'B', 'Đại hội VII là cột mốc lịch sử khẳng định vai trò nền tảng tư tưởng.'],
    ['Văn bản pháp lý nào ghi nhận chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh là nền tảng tư tưởng của Đảng lãnh đạo Nhà nước?', 'Hiến pháp năm 1946', 'Hiến pháp năm 1992 (sửa đổi, bổ sung năm 2013)', 'Sắc lệnh Tổng tuyển cử năm 1945', 'Tuyên ngôn Độc lập năm 1945', 'B', 'Ghi nhận trong Cương lĩnh và Hiến pháp 1992 (sửa đổi 2013).'],
    ['Đại hội XIII (2021) khẳng định quan điểm chỉ đạo nào?', 'Kiên định và vận dụng, phát triển sáng tạo chủ nghĩa Mác - Lênin, tư tưởng Hồ Chí Minh', 'Chỉ kế thừa nguyên văn các luận điểm trước 1945', 'Tách rời tư tưởng khỏi công tác xây dựng Đảng', 'Ưu tiên lý luận quốc tế hơn thực tiễn trong nước', 'A', 'Kiên định đi đôi với vận dụng và phát triển sáng tạo.'],
    ['Theo giáo trình tái bản năm 2026, quan điểm kiên định và phát triển sáng tạo tiếp tục được khẳng định ở đại hội nào?', 'Đại hội XII', 'Đại hội XIV (2026)', 'Đại hội X', 'Đại hội VIII', 'B', 'Đại hội XIV (2026) tiếp tục khẳng định nền tảng tư tưởng của Đảng.'],
    ['Nghị quyết UNESCO 24C/18.6.5 tôn vinh Chủ tịch Hồ Chí Minh với danh xưng gì?', 'Nhà chính trị học và Anh hùng dân tộc', 'Anh hùng giải phóng dân tộc và Nhà văn hóa kiệt xuất của Việt Nam', 'Danh nhân hòa bình và Nhà giáo dục thế giới', 'Chiến sĩ quốc tế và Nhà sử học lớn', 'B', 'UNESCO vinh danh năm 1987 nhân dịp kỷ niệm 100 năm Ngày sinh (1990).'],
    ['Môn học Tư tưởng Hồ Chí Minh thuộc nội dung của chuyên ngành nào?', 'Xã hội học đại cương', 'Hồ Chí Minh học (trong ngành Khoa học chính trị)', 'Lịch sử văn minh thế giới', 'Triết học so sánh', 'B', 'Thuộc chuyên ngành Hồ Chí Minh học.'],
    ['Đối tượng nghiên cứu trực tiếp thứ nhất của môn học là gì?', 'Toàn bộ lịch sử chiến tranh thế giới', 'Toàn bộ những quan điểm của Hồ Chí Minh thể hiện trong di sản của Người', 'Tiểu sử các nhà lãnh đạo tiền bối', 'Cơ cấu tổ chức của các đoàn thể quốc tế', 'B', 'Bao gồm hệ thống quan điểm toàn diện trong di sản Hồ Chí Minh.'],
    ['Di sản thể hiện quan điểm của Hồ Chí Minh bao gồm những kênh nào?', 'Chỉ các văn bản hành chính Chính phủ', 'Bài nói, bài viết, hoạt động cách mạng và cuộc sống hằng ngày của Người', 'Các công trình nghiên cứu sau năm 1975', 'Hồi ký của các học giả nước ngoài', 'B', 'Di sản gồm cả văn bản lẫn thực tiễn hoạt động và đời sống.'],
    ['Đối tượng nghiên cứu thứ hai của môn học là gì?', 'Quá trình hệ thống quan điểm của Hồ Chí Minh vận động trong thực tiễn', 'Các học thuyết triết học cổ Hy Lạp', 'Kỹ thuật soạn thảo nghị quyết', 'Lịch sử báo chí phương Tây', 'A', 'Nghiên cứu sự hiện thực hóa tư tưởng trong thực tiễn cách mạng Việt Nam.'],
    ['"Hiện thực hóa hệ thống quan điểm của Hồ Chí Minh" trong thực tiễn gắn liền với yêu cầu nào?', 'Sao chép rập khuôn mọi giải pháp cũ', 'Luôn vận dụng và phát triển sáng tạo trong những điều kiện mới', 'Hạn chế điều chỉnh theo bối cảnh quốc tế', 'Tách rời lý luận khỏi phong trào quần chúng', 'B', 'Đòi hỏi tư duy sáng tạo, không giáo điều.'],
    ['Mục tiêu giải phóng cuối cùng được nhấn mạnh khi xác định đối tượng nghiên cứu là gì?', 'Giải phóng kinh tế thị trường', 'Giải phóng con người', 'Giải phóng biên giới hành chính', 'Giải phóng kỹ thuật quân sự', 'B', 'Giải phóng dân tộc, giai cấp, xã hội và cuối cùng là giải phóng con người.'],
    ['Việc gắn lý luận với thực tiễn khi nghiên cứu đối tượng môn học nhằm mục đích gì?', 'Chỉ để minh họa cho các trích dẫn', 'Hiểu đúng bản chất tư tưởng và năng lực vận dụng vào phát triển đất nước', 'Thay thế các môn khoa học chuyên ngành', 'Giảm nhẹ yêu cầu kiểm tra đánh giá', 'B', 'Nhằm chuyển hóa nhận thức thành năng lực hành động.'],
    ['Cơ sở phương pháp luận của việc nghiên cứu Tư tưởng Hồ Chí Minh là gì?', 'Chủ nghĩa thực dụng hiện đại', 'Chủ nghĩa duy vật biện chứng và chủ nghĩa duy vật lịch sử Mác - Lênin', 'Phương pháp định lượng thuần túy', 'Thuyết tiến hóa xã hội', 'B', 'Cơ sở phương pháp luận Mác - Lênin.'],
    ['Nguyên tắc "thống nhất tính đảng và tính khoa học" đòi hỏi điều gì?', 'Hy sinh tính khách quan vì tuyên truyền', 'Đứng trên lập trường giai cấp công nhân, quan điểm Mác - Lênin đồng thời bảo đảm khách quan, khoa học', 'Chỉ sử dụng tài liệu phi chính thống', 'Tách rời lập trường chính trị khỏi học thuật', 'B', 'Kết hợp chặt chẽ giữa lập trường cách mạng và sự thật khách quan.'],
    ['Theo Hồ Chí Minh, "lý luận như cái kim chỉ nam" có nghĩa là gì?', 'Lý luận thay thế mọi hành động thực tế', 'Lý luận chỉ phương hướng cho công việc thực tế', 'Lý luận chỉ dành cho nghiên cứu hàn lâm', 'Lý luận không cần kiểm chứng qua thực tế', 'B', 'Không có lý luận thì lúng túng như nhắm mắt mà đi.'],
    ['Câu nói nào của Hồ Chí Minh phê phán bệnh "khinh lý luận"?', '"Dĩ bất biến ứng vạn biến"', '"Có kinh nghiệm mà không có lý luận, cũng như một mắt sáng, một mắt mờ"', '"Đoàn kết là sức mạnh"', '"Không có gì quý hơn độc lập, tự do"', 'B', 'Phê phán thái độ chỉ dựa vào kinh nghiệm mà coi nhẹ lý luận.'],
    ['Nếu xem hàng ngàn quyển lý luận mà không đem ra thực hành, Hồ Chí Minh ví như gì?', 'Một ngọn đuốc sáng', 'Một cái hòm đựng sách', 'Một tấm bản đồ mới', 'Một công cụ lao động', 'B', 'Phê phán căn bệnh "lý luận suông".'],
    ['Bản chất của nguyên tắc "thống nhất lý luận và thực tiễn" là gì?', 'Tuyệt đối hóa lý luận', 'Tuyệt đối hóa kinh nghiệm thực tiễn', 'Sự thống nhất biện chứng, không tách rời tuyệt đối hai mặt', 'Tách riêng hẳn hai mảng để đánh giá độc lập', 'C', 'Lý luận và thực tiễn luôn bổ sung và kiểm chứng lẫn nhau.'],
    ['"Quan điểm lịch sử - cụ thể" yêu cầu người nghiên cứu làm gì?', 'Đánh giá mọi luận điểm bên ngoài bối cảnh thời đại', 'Xem xét sự vật, hiện tượng trong mối liên hệ lịch sử, quá trình xuất hiện và phát triển', 'Chỉ tập trung vào các sự kiện diễn ra trong một năm', 'Đồng nhất mọi giai đoạn lịch sử', 'B', 'Đặt quan điểm của Người vào đúng hoàn cảnh ra đời của nó.'],
    ['Hạt nhân cốt lõi gắn kết các yếu tố trong hệ thống Tư tưởng Hồ Chí Minh là gì?', 'Tư tưởng độc lập, tự do, dân chủ và chủ nghĩa xã hội', 'Tư tưởng cải cách hành chính', 'Tư tưởng phát triển đô thị', 'Tư tưởng cạnh tranh thị trường', 'A', 'Độc lập, tự do, dân chủ và CNXH là hạt nhân xuyên suốt.'],
    ['Nếu tách rời một yếu tố khỏi hệ thống theo "quan điểm toàn diện và hệ thống" sẽ dẫn đến hậu quả gì?', 'Làm rõ hơn chi tiết kỹ thuật', 'Dễ hiểu sai Tư tưởng Hồ Chí Minh', 'Không ảnh hưởng đến nhận thức chung', 'Tự động hoàn thiện phương pháp luận', 'B', 'Phải đặt từng luận điểm trong chỉnh thể hệ thống.'],
    ['Quan điểm toàn diện và hệ thống chỉ dẫn giải quyết hài hòa mối quan hệ trọng yếu nào?', 'Giữa công nghiệp nặng và du lịch', 'Giữa vấn đề dân tộc và vấn đề giai cấp qua các thời kỳ', 'Giữa xuất khẩu và nhập khẩu', 'Giữa trung ương và địa phương trong tài chính', 'B', 'Nhận diện đúng trọng điểm giải quyết giữa dân tộc và giai cấp.'],
    ['Theo "quan điểm kế thừa và phát triển", quá trình phát triển là gì?', 'Giữ nguyên mọi hình thức cũ', 'Khẳng định cái mới, phủ định cái cũ, giải phóng mọi ràng buộc lạc hậu', 'Loại bỏ hoàn toàn truyền thống dân tộc', 'Chỉ tiếp nhận yếu tố từ bên ngoài', 'B', 'Kế thừa có chọn lọc và phát triển sáng tạo trong điều kiện mới.'],
    ['Phương pháp lôgíc tập trung vào mục tiêu nào?', 'Kể lại sự kiện theo thứ tự năm tháng', 'Tìm ra bản chất vốn có của sự vật, hiện tượng và khái quát thành lý luận', 'Thống kê dân số theo vùng miền', 'Phỏng vấn sâu các nhân chứng', 'B', 'Khám phá quy luật và bản chất của tư tưởng.'],
    ['Phương pháp lịch sử nghiên cứu sự vật, hiện tượng theo hướng nào?', 'Trình tự thời gian, quá trình phát sinh, phát triển đến hệ quả', 'Mô hình hóa toán học', 'Đối chiếu ngang giữa các ngành khoa học', 'Phân tích ngữ nghĩa văn bản', 'A', 'Bám sát diễn biến thời gian và bối cảnh lịch sử.'],
    ['Vì sao phải kết hợp phân tích văn bản với nghiên cứu hoạt động thực tiễn của Hồ Chí Minh?', 'Vì di sản của Người không chỉ nằm ở tác phẩm mà còn ở thực tiễn chỉ đạo và đời sống', 'Vì các bài viết chưa được xuất bản', 'Vì thực tiễn không thể ghi chép', 'Để thay thế phương pháp lôgíc', 'A', 'Hồ Chí Minh nói đi đôi với làm.'],
    ['Bộ sách "Hồ Chí Minh: Toàn tập" được nhắc đến trong chương 1 gồm mấy tập?', '10 tập', '12 tập', '15 tập', '20 tập', 'C', 'Bộ Hồ Chí Minh: Toàn tập (NXB Chính trị quốc gia Sự thật) gồm 15 tập.'],
    ['Vì sao cần sử dụng phương pháp chuyên ngành, liên ngành khi nghiên cứu Tư tưởng Hồ Chí Minh?', 'Vì tư tưởng của Người thể hiện qua nhiều lĩnh vực như chính trị, triết học, kinh tế, quân sự, văn hóa', 'Vì môn học không có phương pháp luận riêng', 'Để rút ngắn thời lượng giảng dạy', 'Để thay thế chủ nghĩa duy vật lịch sử', 'A', 'Tính đa lĩnh vực của di sản Hồ Chí Minh đòi hỏi cách tiếp cận liên ngành.'],
    ['Các thao tác phân tích, tổng hợp, so sánh, điều tra xã hội học có vai trò gì?', 'Là những phương pháp bổ trợ, hiện đại hóa trình độ khoa học của nghiên cứu', 'Là cơ sở thế giới quan thay thế Mác - Lênin', 'Chỉ dùng khi viết luận văn thạc sĩ', 'Không áp dụng cho sinh viên', 'A', 'Nâng cao tính khoa học và hiện đại cho nghiên cứu.'],
    ['Ý nghĩa thứ nhất của việc học tập môn Tư tưởng Hồ Chí Minh là gì?', 'Rèn luyện kỹ năng lập trình', 'Góp phần nâng cao năng lực tư duy lý luận', 'Thay thế giáo dục thể chất', 'Định hướng xuất khẩu lao động', 'B', 'Trang bị thế giới quan, phương pháp luận và tư duy lý luận.'],
    ['Năng lực tư duy lý luận giúp sinh viên chủ động làm gì trước các quan điểm sai trái?', 'Phớt lờ và không tham gia tranh luận', 'Tích cực, chủ động đấu tranh phê phán để bảo vệ nền tảng tư tưởng', 'Chấp nhận mọi luồng ý kiến', 'Trì hoãn việc tìm hiểu pháp luật', 'B', 'Tăng khả năng phản biện và "đề kháng" tư tưởng.'],
    ['Mong muốn cuối cùng của Hồ Chí Minh được trích dẫn ở phần ý nghĩa môn học hướng tới điều gì?', 'Xây dựng một nước Việt Nam hòa bình, thống nhất, độc lập, dân chủ và giàu mạnh', 'Mở rộng liên minh quân sự khu vực', 'Tập trung phát triển một ngành kinh tế', 'Giảm vai trò giáo dục đại học', 'A', 'Và góp phần xứng đáng vào sự nghiệp cách mạng thế giới.'],
    ['Về mặt đạo đức, học tập Tư tưởng Hồ Chí Minh góp phần chống lại điều gì?', 'Tinh thần hợp tác quốc tế', 'Chủ nghĩa cá nhân', 'Ý thức kỷ luật lao động', 'Đổi mới sáng tạo', 'B', 'Bồi dưỡng đạo đức cách mạng, chống chủ nghĩa cá nhân.'],
    ['Nghiên cứu môn học giúp sinh viên củng cố niềm tin khoa học gắn liền với điều gì?', 'Tâm lý thụ động, chờ đợi', 'Trau dồi tình cảm cách mạng, bồi dưỡng lòng yêu nước', 'Xu hướng biệt lập xã hội', 'Chủ nghĩa hình thức', 'B', 'Kết hợp giữa niềm tin lý trí và tình cảm cách mạng.'],
    ['Nội dung nào thuộc ý nghĩa "xây dựng, rèn luyện phương pháp và phong cách công tác"?', 'Rèn phong cách tư duy, diễn đạt, làm việc, ứng xử, sinh hoạt phù hợp hoàn cảnh', 'Bắt buộc áp dụng một khuôn mẫu duy nhất', 'Hạn chế tự học và trao đổi nhóm', 'Tách rời nhân cách khỏi nghề nghiệp', 'A', 'Học tập phong cách toàn diện của Chủ tịch Hồ Chí Minh.'],
    ['Phương châm hành động của Hồ Chí Minh được nêu ở mục rèn luyện phong cách công tác là gì?', '"Lấy ít địch nhiều"', '"Dĩ bất biến ứng vạn biến"', '"Tiên hạ chi ưu"', '"Ôn cố tri tân"', 'B', 'Giữ vững nguyên tắc (bất biến) nhưng linh hoạt về sách lược (vạn biến).'],
    ['Việc vận dụng ý nghĩa chương 1 ở sinh viên đại học thể hiện rõ nhất ở đâu?', 'Học vẹt khái niệm để đối phó thi cử', 'Gắn tri thức nền tảng với tư duy phản biện, trách nhiệm công dân và thực tiễn nghề nghiệp', 'Chỉ đọc phần câu hỏi cuối chương', 'Tách rời đạo đức công vụ khỏi chuyên môn', 'B', 'Hướng tới năng lực toàn diện cả "đức" và "tài".'],
    ['Sự hình thành năng lực tư duy lý luận của sinh viên qua môn học gắn chặt với yếu tố nào?', 'Giai đoạn nghiên cứu ở trường đại học gắn với tuổi trẻ', 'Kinh nghiệm quản lý doanh nghiệp lâu năm', 'Các kỳ thi ngoại ngữ quốc tế', 'Hoạt động lưu trữ văn thư', 'A', 'Thời kỳ sinh viên là giai đoạn vàng định hình nhân cách và tư duy.'],
    ['Mục tiêu tổng quát của việc học tập môn Tư tưởng Hồ Chí Minh đối với thế hệ trẻ là gì?', 'Trở thành công dân có ích, tiên phong trong xây dựng và bảo vệ Tổ quốc', 'Chỉ nghiên cứu lịch sử cận đại', 'Thay thế vai trò tổ chức xã hội', 'Duy trì lối sống khép kín', 'A', 'Hoàn thiện nhân cách công dân Việt Nam thời đại mới.']
  ];
  CORE_Q[2] = [
    ['Cuối thế kỷ XIX - đầu thế kỷ XX, sau khi Pháp xâm lược, xã hội Việt Nam trở thành xã hội gì?', 'Thuộc địa thuần túy', 'Thuộc địa và phong kiến', 'Phong kiến độc lập', 'Tư bản chủ nghĩa phụ thuộc', 'B', 'Chính sách "chia để trị" của Pháp biến nước ta thành xã hội thuộc địa và phong kiến.'],
    ['Mâu thuẫn cơ bản và chủ yếu nhất trong xã hội Việt Nam thuộc địa là gì?', 'Mâu thuẫn giữa tư sản và công nhân', 'Mâu thuẫn giữa toàn thể dân tộc Việt Nam với chủ nghĩa đế quốc xâm lược và tay sai', 'Mâu thuẫn giữa địa chủ và phú nông', 'Mâu thuẫn giữa thành thị và nông thôn', 'B', 'Mâu thuẫn dân tộc là mâu thuẫn bao trùm, cấp bách nhất.'],
    ['Phong trào Cần Vương cuối thế kỷ XIX đi theo khuynh hướng cứu nước nào?', 'Dân chủ tư sản', 'Phong kiến', 'Vô sản', 'Cải lương hòa bình', 'B', 'Cần Vương mang ý thức hệ phong kiến "giúp vua cứu nước".'],
    ['Các phong trào Đông Du, Duy Tân, Đông Kinh nghĩa thục đầu thế kỷ XX theo khuynh hướng nào?', 'Phong kiến', 'Dân chủ tư sản', 'Vô sản', 'Xã hội chủ nghĩa', 'B', 'Tiêu biểu là Phan Bội Châu và Phan Châu Trinh.'],
    ['Điểm chung của các phong trào yêu nước cuối thế kỷ XIX - đầu XX ở Việt Nam là gì?', 'Đều thành công rực rỡ', 'Lần lượt thất bại, đẩy cách mạng vào khủng hoảng đường lối cứu nước', 'Đều dựa vào giai cấp công nhân', 'Đều do Đảng Cộng sản lãnh đạo', 'B', 'Lịch sử đặt ra yêu cầu bức thiết tìm con đường cứu nước mới.'],
    ['Giai cấp nào ra đời từ các cuộc khai thác thuộc địa của Pháp và sớm trở thành lực lượng tiên phong?', 'Giai cấp tư sản dân tộc', 'Giai cấp công nhân Việt Nam', 'Tầng lớp tiểu tư sản', 'Địa chủ phong kiến mới', 'B', 'Giai cấp công nhân có khả năng tiếp nhận chủ nghĩa Mác - Lênin.'],
    ['Sự kiện quốc tế năm 1917 mở ra thời đại mới quá độ từ chủ nghĩa tư bản lên chủ nghĩa xã hội là gì?', 'Cách mạng Tân Hợi', 'Cách mạng Tháng Mười Nga', 'Công xã Paris', 'Chiến tranh thế giới thứ nhất kết thúc', 'B', 'Cách mạng Tháng Mười Nga mở ra con đường giải phóng cho các dân tộc thuộc địa.'],
    ['Quốc tế Cộng sản (Quốc tế III) do V.I. Lênin sáng lập vào năm nào?', '1917', '1918', '1919', '1920', 'C', 'Thành lập tháng 3/1919 tại Matxcơva.'],
    ['Chủ nghĩa tư bản chuyển sang giai đoạn đế quốc chủ nghĩa cuối thế kỷ XIX làm gay gắt mâu thuẫn nào?', 'Giữa các nước phong kiến', 'Giữa các dân tộc thuộc địa với chủ nghĩa đế quốc', 'Giữa nông nghiệp và thủ công nghiệp', 'Giữa tôn giáo phương Đông và phương Tây', 'B', 'Thúc đẩy phong trào giải phóng dân tộc phát triển mạnh mẽ.'],
    ['Giá trị truyền thống nào là "sợi chỉ đỏ" xuyên suốt lịch sử dân tộc và tư tưởng Hồ Chí Minh?', 'Chủ nghĩa yêu nước', 'Tinh thần thương mại', 'Truyền thống du mục', 'Tư tưởng khép kín', 'A', 'Chủ nghĩa yêu nước là động lực tinh thần lớn nhất của dân tộc Việt Nam.'],
    ['Trong các nguồn gốc lý luận, Hồ Chí Minh tiếp thu yếu tố tích cực nào của Nho giáo?', 'Tư tưởng phân biệt đẳng cấp', 'Triết lý hành động, tu dưỡng đạo đức, đề cao văn hóa, lễ giáo', 'Trọng nam khinh nữ', 'Trung quân mù quáng', 'B', 'Tiếp thu có chọn lọc và cải biến theo tinh thần cách mạng.'],
    ['Yếu tố tích cực nào của Phật giáo được Hồ Chí Minh kế thừa?', 'Chủ nghĩa bi quan yếm thế', 'Tư tưởng vị tha, từ bi bác ái, cứu khổ cứu nạn, nếp sống giản dị, chăm làm điều thiện', 'Xa lánh đời sống xã hội', 'Tin vào định mệnh thần bí', 'B', 'Đạo Phật gần gũi với tinh thần nhân ái của nhân dân Việt Nam.'],
    ['Hồ Chí Minh tiếp thu yếu tố nào từ Lão giáo (Đạo giáo)?', 'Sống hòa hợp với thiên nhiên, ít màng danh lợi, thoát khỏi ràng buộc vòng danh lợi', 'Tư tưởng thần bí bùa chú', 'Thái độ thụ động tuyệt đối', 'Phủ nhận vai trò lao động', 'A', 'Thể hiện rõ trong lối sống thanh cao, giản dị của Người.'],
    ['Học thuyết chính trị phương Đông cận đại nào có ảnh hưởng nhất định đến tư tưởng Hồ Chí Minh?', 'Chủ nghĩa Tam dân của Tôn Trung Sơn', 'Học thuyết Pháp gia', 'Thuyết chính danh', 'Thuyết âm dương ngũ hành', 'A', 'Dân tộc độc lập, dân quyền tự do, dân sinh hạnh phúc.'],
    ['Từ văn hóa phương Tây, Hồ Chí Minh kế thừa các giá trị cốt lõi nào?', 'Tự do, bình đẳng, bác ái, nhân quyền, dân quyền và pháp quyền', 'Chủ nghĩa thực dân mới', 'Chủ nghĩa cá nhân cực đoan', 'Tư tưởng độc quyền tư bản', 'A', 'Người tiếp thu tinh thần khai sáng, Tuyên ngôn Độc lập Mỹ 1776 và Tuyên ngôn Nhân quyền Pháp 1789.'],
    ['Tiền đề lý luận nào giữ vai trò quan trọng nhất, quyết định bản chất cách mạng và khoa học của tư tưởng Hồ Chí Minh?', 'Truyền thống dân tộc', 'Tinh hoa văn hóa phương Đông', 'Tinh hoa văn hóa phương Tây', 'Chủ nghĩa Mác - Lênin', 'D', 'Chủ nghĩa Mác - Lênin tạo nên bước phát triển về chất.'],
    ['Hồ Chí Minh coi chủ nghĩa Mác - Lênin là gì đối với cách mạng Việt Nam?', 'Học thuyết chỉ dùng ở châu Âu', '"Cẩm nang thần kỳ" và là "cái kim chỉ nam" cho hành động', 'Tài liệu tham khảo lịch sử', 'Bộ quy tắc lễ nghi', 'B', 'Vận dụng sáng tạo chứ không rập khuôn giáo điều.'],
    ['Nhân tố chủ quan nổi bật nhất trong phẩm chất của Hồ Chí Minh là gì?', 'Lý tưởng cao cả, tư duy độc lập - tự chủ - sáng tạo, tận trung với nước, tận hiếu với dân', 'Xuất thân từ gia đình quý tộc giàu có', 'Được đào tạo tại trường quân sự hoàng gia', 'Chỉ hoạt động trong nước', 'A', 'Kết hợp phẩm chất đạo đức lớn và bản lĩnh tư duy độc lập.'],
    ['Hồ Chí Minh đã đi qua, sống và hoạt động thực tiễn ở khoảng bao nhiêu quốc gia trên thế giới?', 'Gần 10 quốc gia', 'Gần 30 quốc gia', 'Hơn 80 quốc gia', 'Chỉ 3 quốc gia', 'B', 'Trải nghiệm quốc tế phong phú giúp Người tổng kết sâu sắc thực tiễn thế giới.'],
    ['Quá trình hình thành và phát triển tư tưởng Hồ Chí Minh được chia thành mấy thời kỳ?', '3 thời kỳ', '4 thời kỳ', '5 thời kỳ', '6 thời kỳ', 'C', 'Trước 1911; 1911–1920; 1920–1930; 1930–1941; 1941–1969.'],
    ['Thời kỳ trước năm 1911 của Hồ Chí Minh mang nội dung chính là gì?', 'Hình thành tư tưởng yêu nước và chí hướng tìm đường cứu nước mới', 'Hình thành hệ thống quan điểm cơ bản về cách mạng Việt Nam', 'Trực tiếp lãnh đạo kháng chiến chống Pháp', 'Tổng kết thực tiễn xây dựng CNXH', 'A', 'Từ quê hương Nghệ An, gia đình, trường học và tham gia phong trào chống thuế 1908.'],
    ['Nguyễn Tất Thành ra đi tìm đường cứu nước từ cảng Nhà Rồng vào ngày tháng năm nào?', '19/5/1890', '05/6/1911', '18/6/1919', '03/2/1930', 'B', 'Ngày 5/6/1911, Người lên tàu Amiral Latouche-Tréville rời bến Nhà Rồng.'],
    ['Sự kiện nào đánh dấu Nguyễn Ái Quốc bước đầu bước lên vũ đài chính trị quốc tế năm 1919?', 'Đọc Sơ thảo Luận cương của Lênin', 'Gửi Bản Yêu sách của nhân dân An Nam tới Hội nghị Vécxây (18/6/1919)', 'Thành lập Hội Việt Nam Cách mạng Thanh niên', 'Viết tác phẩm Đường cách mệnh', 'B', 'Bản Yêu sách gồm 8 điểm đòi quyền tự do, dân chủ, bình đẳng cho nhân dân An Nam.'],
    ['Nguyễn Ái Quốc đọc "Sơ thảo lần thứ nhất những luận cương về vấn đề dân tộc và vấn đề thuộc địa" của Lênin vào thời gian nào?', 'Tháng 6/1919', 'Tháng 7/1920', 'Tháng 12/1920', 'Tháng 2/1930', 'B', 'Tháng 7/1920 trên báo Nhân Đạo (L\'Humanité), tạo bước ngoặt quyết định.'],
    ['Tại Đại hội Tua (12/1920), Nguyễn Ái Quốc đã có quyết định lịch sử nào?', 'Gia nhập Đảng Xã hội Pháp', 'Bỏ phiếu tán thành Quốc tế III và tham gia sáng lập Đảng Cộng sản Pháp', 'Ký hiệp ước thương mại với Pháp', 'Trở về nước ngay lập tức', 'B', 'Đánh dấu sự chuyển biến từ người yêu nước thành người cộng sản đầu tiên của Việt Nam.'],
    ['Thời kỳ 1911 - 1920 có ý nghĩa gì đối với tư tưởng Hồ Chí Minh?', 'Hình thành tư tưởng cứu nước, giải phóng dân tộc theo con đường cách mạng vô sản', 'Hoàn chỉnh đường lối xây dựng kinh tế thị trường', 'Vượt qua thử thách tả khuynh', 'Soạn thảo Di chúc lịch sử', 'A', 'Tìm thấy con đường cứu nước đúng đắn: cách mạng vô sản.'],
    ['Thời kỳ 1920 - 1930 được xác định là thời kỳ gì?', 'Hình thành tư tưởng yêu nước sơ khai', 'Hình thành những nội dung cơ bản tư tưởng về cách mạng Việt Nam', 'Tiếp tục phát triển trong kháng chiến chống Mỹ', 'Chỉ hoạt động báo chí tại Pháp', 'B', 'Chuẩn bị về tư tưởng, chính trị và tổ chức cho sự ra đời của Đảng.'],
    ['Tác phẩm nào của Nguyễn Ái Quốc xuất bản năm 1925 tố cáo tội ác của thực dân Pháp?', 'Đường cách mệnh', 'Bản án chế độ thực dân Pháp', 'Nhật ký trong tù', 'Tuyên ngôn Độc lập', 'B', 'Xuất bản lần đầu bằng tiếng Pháp tại Paris năm 1925.'],
    ['Tổ chức tiền thân của Đảng Cộng sản Việt Nam do Nguyễn Ái Quốc thành lập tháng 6/1925 là gì?', 'Tân Việt Cách mạng Đảng', 'Hội Việt Nam Cách mạng Thanh niên', 'Việt Nam Quốc dân Đảng', 'Đông Dương Cộng sản Liên đoàn', 'B', 'Thành lập tại Quảng Châu (Trung Quốc).'],
    ['Tác phẩm "Đường cách mệnh" (1927) tập hợp nội dung từ đâu?', 'Các bài giảng tại lớp huấn luyện cán bộ cách mạng ở Quảng Châu', 'Các lá thư gửi gia đình', 'Các bài thơ sáng tác ở Pác Bó', 'Các nghị quyết của Quốc hội khóa I', 'A', 'Là cuốn sách lý luận cách mạng đầu tiên của Việt Nam.'],
    ['Văn kiện nào do Nguyễn Ái Quốc soạn thảo đầu năm 1930 đánh dấu sự hình thành cơ bản tư tưởng về cách mạng Việt Nam?', 'Cương lĩnh chính trị đầu tiên của Đảng', 'Luận cương chính trị tháng 10/1930', 'Chỉ thị Nhật - Pháp bắn nhau', 'Lời kêu gọi toàn quốc kháng chiến', 'A', 'Thông qua tại Hội nghị thành lập Đảng (đầu năm 1930).'],
    ['Thời kỳ 1930 - 1941 là thời kỳ gì trong quá trình phát triển tư tưởng Hồ Chí Minh?', 'Hình thành tư tưởng yêu nước', 'Vượt qua thử thách, giữ vững đường lối, phương pháp cách mạng đúng đắn, sáng tạo', 'Kháng chiến toàn quốc chống Pháp', 'Xây dựng CNXH ở miền Bắc', 'B', 'Người vượt qua khó khăn, giam cầm và sự hiểu lầm của một số đồng chí chịu ảnh hưởng tả khuynh.'],
    ['Hội nghị Trung ương 8 (tháng 5/1941) do Nguyễn Ái Quốc chủ trì đã quyết định thay đổi chiến lược nào?', 'Đặt nhiệm vụ giải phóng dân tộc lên hàng đầu, tạm gác khẩu hiệu cách mạng ruộng đất', 'Phát động tổng tiến công miền Nam', 'Thành lập Nhà nước cộng hòa', 'Ký Hiệp định Giơnevơ', 'A', 'Khẳng định lại đúng đắn tinh thần Cương lĩnh chính trị đầu tiên (1930).'],
    ['Tổ chức mặt trận nào được thành lập theo sáng kiến của Nguyễn Ái Quốc tại Hội nghị Trung ương 8 (5/1941)?', 'Mặt trận Dân chủ Đông Dương', 'Mặt trận Việt Nam Độc lập Đồng minh (Việt Minh)', 'Mặt trận Tổ quốc Việt Nam', 'Hội Liên hiệp quốc dân Việt Nam', 'B', 'Việt Minh là ngọn cờ đoàn kết toàn dân làm nên Cách mạng Tháng Tám 1945.'],
    ['Nguyễn Ái Quốc về nước trực tiếp lãnh đạo cách mạng tại Pác Bó (Cao Bằng) vào thời gian nào?', 'Ngày 28/1/1941', 'Ngày 19/8/1945', 'Ngày 2/9/1945', 'Ngày 19/12/1946', 'A', 'Sau đúng 30 năm bôn ba tìm đường cứu nước.'],
    ['Thời kỳ 1941 - 1969 là thời kỳ gì?', 'Tư tưởng Hồ Chí Minh tiếp tục phát triển, soi đường cho sự nghiệp cách mạng của Đảng và nhân dân', 'Tìm đường cứu nước mới', 'Chưa hình thành đường lối cách mạng', 'Hoạt động bí mật ở nước ngoài', 'A', 'Gắn liền với Cách mạng Tháng Tám, kháng chiến chống Pháp, chống Mỹ và xây dựng CNXH.'],
    ['Sự kiện ngày 2/9/1945 tại Quảng trường Ba Đình khẳng định điều gì?', 'Nước Việt Nam Dân chủ Cộng hòa ra đời qua Tuyên ngôn Độc lập', 'Kết thúc kháng chiến chống Pháp', 'Thống nhất đất nước', 'Bắt đầu công cuộc đổi mới', 'A', 'Mở ra kỷ nguyên độc lập, tự do cho dân tộc Việt Nam.'],
    ['"Lời kêu gọi toàn quốc kháng chiến" (19/12/1946) của Chủ tịch Hồ Chí Minh nêu rõ đường lối nào?', 'Toàn dân, toàn diện, trường kỳ và tự lực cánh sinh', 'Chỉ đấu tranh ngoại giao', 'Chỉ dựa vào quân đội chính quy', 'Đánh nhanh thắng nhanh trong 1 tháng', 'A', 'Phát huy sức mạnh chiến tranh nhân dân.'],
    ['Trong kháng chiến chống Mỹ, chân lý bất hủ nào được Chủ tịch Hồ Chí Minh khẳng định ngày 17/7/1966?', '"Không có gì quý hơn độc lập, tự do"', '"Dĩ bất biến ứng vạn biến"', '"Học nữa, học mãi"', '"Cần, kiệm, liêm, chính"', 'A', 'Trở thành hiệu triệu thiêng liêng của cả dân tộc.'],
    ['Tác phẩm "Di chúc" của Chủ tịch Hồ Chí Minh được Người bắt đầu viết từ năm nào?', '1960', '1965', '1968', '1969', 'B', 'Người bắt đầu viết từ tháng 5/1965 và bổ sung đến năm 1969.'],
    ['Đâu là giá trị lớn nhất của tư tưởng Hồ Chí Minh đối với cách mạng Việt Nam?', 'Đưa cách mạng giải phóng dân tộc đến thắng lợi và mở ra kỷ nguyên độc lập gắn với CNXH', 'Chỉ có ý nghĩa trong văn học', 'Chỉ áp dụng cho giai đoạn 1930-1945', 'Là tài liệu ngoại giao thuần túy', 'A', 'Tài sản tinh thần vô giá của dân tộc Việt Nam.'],
    ['Đối với sự phát triển tiến bộ của nhân loại, tư tưởng Hồ Chí Minh có đóng góp gì nổi bật?', 'Góp phần mở ra con đường giải phóng dân tộc gắn với tiến bộ xã hội cho các nước thuộc địa', 'Cổ vũ chạy đua vũ trang', 'Phủ nhận luật pháp quốc tế', 'Khuyến khích chủ nghĩa biệt lập', 'A', 'Truyền cảm hứng đấu tranh vì độc lập, dân chủ, hòa bình và công lý.'],
    ['Quê hương Nghệ An ảnh hưởng thế nào đến tư tưởng Hồ Chí Minh?', 'Vùng đất giàu truyền thống yêu nước, hiếu học, cần cù, chịu thương chịu khó', 'Trung tâm công nghiệp lớn nhất thế giới', 'Khu vực không chịu ách đô hộ', 'Nơi khởi nguồn văn minh phương Tây', 'A', 'Truyền thống quê hương hun đúc nhân cách và chí hướng của Người.'],
    ['Phong trào chống thuế ở Trung Kỳ mà Nguyễn Tất Thành tham gia diễn ra vào năm nào?', '1905', '1908', '1911', '1914', 'B', 'Năm 1908 tại Huế, giúp Người hiểu sâu hơn nỗi khổ của nhân dân và bản chất thực dân.'],
    ['Từ "Bản án chế độ thực dân Pháp", Nguyễn Ái Quốc vạch trần bản chất gì của chủ nghĩa thực dân?', 'Coi nhân dân thuộc địa như công cụ bóc lột tàn bạo dưới chiêu bài "khai hóa văn minh"', 'Chính sách giúp đỡ vô tư', 'Cơ chế hợp tác bình đẳng', 'Mô hình tự trị tiến bộ', 'A', 'Vũ khí lý luận sắc bén tố cáo chủ nghĩa thực dân.'],
    ['Trong quá trình tìm đường cứu nước, nhận định của Nguyễn Ái Quốc về Cách mạng tư sản Mỹ và Pháp là gì?', 'Là những cuộc cách mạng "chưa đến nơi" vì công nông vẫn khổ và còn áp bức thuộc địa', 'Là hình mẫu hoàn hảo tuyệt đối cho Việt Nam', 'Không có bất kỳ giá trị nào', 'Là cách mạng vô sản triệt để', 'A', 'Viết trong tác phẩm Đường cách mệnh (1927).'],
    ['Tháng 10/1930, Ban Chấp hành Trung ương lâm thời đổi tên Đảng thành gì?', 'Đảng Lao động Việt Nam', 'Đảng Cộng sản Đông Dương', 'Đảng Cộng sản Việt Nam', 'Liên đoàn Cộng sản', 'B', 'Hội nghị Trung ương tháng 10/1930 quyết định đổi tên.'],
    ['Giai đoạn 1954 - 1969, cách mạng Việt Nam dưới sự lãnh đạo của Đảng và Bác Hồ thực hiện đồng thời hai nhiệm vụ chiến lược nào?', 'Xây dựng CNXH ở miền Bắc và cách mạng dân tộc dân chủ nhân dân ở miền Nam', 'Kháng chiến chống Pháp và cải cách ruộng đất ở miền Nam', 'Chỉ phát triển nông nghiệp toàn quốc', 'Chờ đợi tổng tuyển cử mà không chuẩn bị lực lượng', 'A', 'Hai nhiệm vụ chiến lược có mối quan hệ mật thiết, thúc đẩy nhau.'],
    ['Ý nghĩa của việc Nguyễn Ái Quốc chọn con đường cách mạng vô sản là gì?', 'Chấm dứt cuộc khủng hoảng đường lối cứu nước kéo dài nhiều thập kỷ ở Việt Nam', 'Phục hồi chế độ phong kiến độc lập', 'Đưa Việt Nam lệ thuộc vào các nước tư bản', 'Tách Việt Nam khỏi phong trào thế giới', 'A', 'Mở ra bước ngoặt vĩ đại của lịch sử dân tộc.'],
    ['Tập thơ nào của Hồ Chí Minh sáng tác trong thời gian bị giam giữ tại Quảng Tây (Trung Quốc) từ 1942 - 1943?', 'Nhật ký trong tù', 'Việt Bắc', 'Từ ấy', 'Bình Ngô đại cáo', 'A', 'Gồm hơn 130 bài thơ chữ Hán thể hiện tinh thần thép và nhân ái cao đẹp.']
  ];
  CORE_Q[3] = [
    ['Theo Hồ Chí Minh, "độc lập, tự do" là quyền gì của tất cả các dân tộc trên thế giới?', 'Quyền tạm thời do nước lớn ban phát', 'Quyền thiêng liêng, bất khả xâm phạm', 'Đặc quyền riêng của các nước phát triển', 'Mục tiêu không thể thực hiện', 'B', 'Tất cả các dân tộc sinh ra đều có quyền bình đẳng, quyền sống, quyền sung sướng và tự do.'],
    ['Quan điểm cốt lõi của Hồ Chí Minh về "độc lập thật sự, hoàn toàn và triệt để" là gì?', 'Chỉ cần có quốc kỳ và quốc ca', 'Phải được thực hiện trên tất cả các lĩnh vực chính trị, kinh tế, văn hóa, quân sự, ngoại giao', 'Phụ thuộc kinh tế vào nước ngoài nhưng độc lập hình thức', 'Giữ nguyên bộ máy cai trị cũ', 'B', 'Độc lập giả hiệu không đem lại tự do, hạnh phúc thực sự cho nhân dân.'],
    ['Theo Hồ Chí Minh, nếu nước độc lập mà dân không hưởng hạnh phúc, tự do thì độc lập ấy thế nào?', 'Vẫn đạt mục tiêu tối cao', 'Chẳng có nghĩa lý gì', 'Chỉ là vấn đề của tương lai xa', 'Không liên quan đến chính quyền', 'B', 'Độc lập dân tộc phải gắn liền với tự do, cơm no, áo ấm và hạnh phúc của nhân dân.'],
    ['Mối quan hệ giữa "độc lập dân tộc" và "thống nhất, toàn vẹn lãnh thổ" theo Hồ Chí Minh là gì?', '"Nước Việt Nam là một, dân tộc Việt Nam là một"', 'Có thể chia cắt lâu dài để phát triển riêng', 'Thống nhất không quan trọng bằng kinh tế', 'Tùy thuộc vào thỏa thuận nước ngoài', 'A', 'Sông có thể cạn, núi có thể mòn, song chân lý đó không bao giờ thay đổi.'],
    ['Muốn thắng lợi, cách mạng giải phóng dân tộc ở Việt Nam phải đi theo con đường nào?', 'Con đường cách mạng phong kiến', 'Con đường cách mạng tư sản', 'Con đường cách mạng vô sản', 'Con đường cải lương hòa bình', 'C', '"Muốn cứu nước và giải phóng dân tộc không có con đường nào khác con đường cách mạng vô sản".'],
    ['Trong điều kiện của một nước thuộc địa, ai là người lãnh đạo cách mạng giải phóng dân tộc?', 'Giai cấp địa chủ yêu nước', 'Đảng Cộng sản - đội tiên phong của giai cấp công nhân', 'Tầng lớp tư sản dân tộc', 'Tổ chức phi chính phủ quốc tế', 'B', 'Cách mạng muốn thành công trước hết phải có Đảng cách mệnh.'],
    ['Lực lượng của cách mạng giải phóng dân tộc theo Hồ Chí Minh là gì?', 'Chỉ gồm giai cấp công nhân', 'Toàn dân tộc (nền tảng là liên minh công - nông)', 'Chỉ gồm trí thức thành thị', 'Chỉ gồm lực lượng quân đội chuyên nghiệp', 'B', '"Cách mệnh là việc chung cả dân chúng chứ không phải việc một hai người".'],
    ['Luận điểm sáng tạo độc đáo nào của Hồ Chí Minh về mối quan hệ giữa cách mạng thuộc địa và cách mạng vô sản ở chính quốc?', 'Cách mạng thuộc địa phải hoàn toàn thụ động chờ chính quốc thắng trước', 'Cách mạng thuộc địa cần chủ động, sáng tạo, có thể giành thắng lợi trước cách mạng ở chính quốc', 'Hai cuộc cách mạng không có liên hệ gì', 'Chỉ chính quốc mới đủ sức giải phóng thuộc địa', 'B', 'Đây là cống hiến lý luận đặc sắc bổ sung vào chủ nghĩa Mác - Lênin.'],
    ['Hồ Chí Minh ví chủ nghĩa tư bản đế quốc như con vật gì có hai cái vòi?', 'Con mãng xà', 'Con đỉa hai vòi', 'Con bạch tuộc', 'Con rết khổng lồ', 'B', 'Một vòi bám vào giai cấp vô sản chính quốc, một vòi bám vào nhân dân thuộc địa.'],
    ['Cách mạng giải phóng dân tộc phải được tiến hành bằng phương pháp nào?', 'Thương lượng hòa bình vô điều kiện', 'Bạo lực cách mạng của quần chúng (kết hợp đấu tranh chính trị và vũ trang)', 'Ám sát cá nhân', 'Đình công lẻ tẻ', 'B', 'Chống lại bạo lực phản cách mạng bằng bạo lực cách mạng của quần chúng.'],
    ['Theo Hồ Chí Minh, "cách mạng là gì"?', 'Là phá cái cũ đổi ra cái mới, phá cái xấu đổi ra cái tốt', 'Là giữ nguyên trật tự cũ', 'Là tranh giành quyền lực cá nhân', 'Là cải tiến kỹ thuật nhỏ lẻ', 'A', 'Nêu trong tác phẩm Đường cách mệnh (1927).'],
    ['Mục tiêu cao nhất của chủ nghĩa xã hội theo cách diễn đạt giản dị của Hồ Chí Minh là gì?', 'Xã hội không còn nhà nước ngay lập tức', 'Không ngừng nâng cao đời sống vật chất và tinh thần của nhân dân', 'Xóa bỏ mọi hoạt động thương mại', 'Đạt tốc độ đô thị hóa 100%', 'B', '"Làm cho dân giàu, nước mạnh", ai cũng có cơm ăn, áo mặc, ai cũng được học hành.'],
    ['Về mặt chính trị, xã hội xã hội chủ nghĩa là xã hội như thế nào?', 'Xã hội do dân làm chủ', 'Xã hội do quý tộc cai trị', 'Xã hội do tập đoàn tư bản chi phối', 'Xã hội không có pháp luật', 'A', 'Mọi quyền lợi, quyền lực đều thuộc về nhân dân.'],
    ['Về mặt kinh tế, xã hội xã hội chủ nghĩa có đặc trưng gì?', 'Kinh tế hoàn toàn tự cung tự cấp', 'Nền kinh tế phát triển cao dựa trên lực lượng sản xuất hiện đại và chế độ công hữu về tư liệu sản xuất chủ yếu', 'Chỉ phát triển nông nghiệp lạc hậu', 'Dựa hoàn toàn vào viện trợ nước ngoài', 'B', 'Phát triển sản xuất đi đôi với công bằng xã hội.'],
    ['Về văn hóa, đạo đức và quan hệ xã hội, CNXH mang đặc trưng nào?', 'Không còn người bóc lột người; có trình độ cao về văn hóa, đạo đức; quan hệ công bằng, hợp lý', 'Phân hóa giàu nghèo cực đoan', 'Xóa bỏ truyền thống dân tộc', 'Phủ nhận vai trò giáo dục', 'A', 'Xây dựng con người xã hội chủ nghĩa có đức, có tài.'],
    ['Theo Hồ Chí Minh, chủ thể xây dựng chủ nghĩa xã hội là ai?', 'Chỉ các cơ quan nhà nước', 'Chủ nghĩa xã hội là công trình tập thể của nhân dân dưới sự lãnh đạo của Đảng', 'Chỉ tầng lớp trí thức', 'Các chuyên gia nước ngoài', 'B', 'Nhân dân là chủ và làm chủ sự nghiệp xây dựng CNXH.'],
    ['Trong mục tiêu kinh tế của CNXH ở Việt Nam, ngành nào được xác định là "gốc" và ngành nào là "chốt"?', 'Công nghiệp là gốc, nông nghiệp là chốt', 'Nông nghiệp và công nghiệp phát triển, trong đó kinh tế quốc doanh giữ vai trò chủ đạo', 'Chỉ tập trung dịch vụ du lịch', 'Chỉ phát triển tiểu thủ công nghiệp', 'B', 'Kết hợp chặt chẽ nông nghiệp, công nghiệp, thương nghiệp và các thành phần kinh tế.'],
    ['Động lực quan trọng nhất, quyết định nhất để xây dựng chủ nghĩa xã hội là gì?', 'Nguồn vốn vay nước ngoài', 'Nội lực, trực tiếp là động lực con người (phát huy lợi ích và quyền làm chủ của nhân dân)', 'Tài nguyên khoáng sản thô', 'Sự bảo hộ của các nước lớn', 'B', 'Đoàn kết, phát huy năng lực sáng tạo của con người lao động.'],
    ['Những trở lực kìm hãm công cuộc xây dựng CNXH theo Hồ Chí Minh là gì?', '"Giặc nội xâm" gồm tham ô, lãng phí, quan liêu và chủ nghĩa cá nhân', 'Khoa học công nghệ tiên tiến', 'Hợp tác quốc tế bình đẳng', 'Phê bình và tự phê bình', 'A', 'Chủ nghĩa cá nhân là kẻ thù nguy hiểm của chủ nghĩa xã hội.'],
    ['Hồ Chí Minh xác định đặc điểm lớn nhất của thời kỳ quá độ lên CNXH ở Việt Nam là gì?', 'Từ một nước tư bản phát triển đi lên', 'Từ một nước nông nghiệp lạc hậu tiến thẳng lên CNXH, không kinh qua giai đoạn phát triển tư bản chủ nghĩa', 'Từ một nước công nghiệp nặng phát triển', 'Có sẵn nền kinh tế thị trường hoàn chỉnh', 'B', 'Đây là đặc điểm chi phối toàn bộ nội dung, bước đi thời kỳ quá độ.'],
    ['Tính chất của thời kỳ quá độ lên CNXH ở Việt Nam theo Hồ Chí Minh là gì?', 'Ngắn gọn và dễ dàng', 'Lâu dài, khó khăn, gian khổ và phức tạp', 'Chỉ diễn ra trong 5 năm', 'Tự động thành công không cần đấu tranh', 'B', 'Vì phải cải biến sâu sắc xã hội cũ về mọi mặt.'],
    ['Phương châm bước đi xây dựng CNXH trong thời kỳ quá độ là gì?', 'Làm ồ ạt, nóng vội theo ý muốn chủ quan', 'Tiến dần từng bước vững chắc, thận trọng, không nóng vội chủ quan duy ý chí', 'Bắt chước rập khuôn mô hình nước ngoài', 'Chờ nước ngoài làm hộ', 'B', '"Đi bước nào vững chắc bước ấy".'],
    ['Nguyên tắc xây dựng CNXH đầu tiên trong thời kỳ quá độ là gì?', 'Quán triệt các nguyên lý cơ bản của chủ nghĩa Mác - Lênin, vận dụng sáng tạo vào Việt Nam', 'Loại bỏ hoàn toàn kinh tế tư nhân ngay lập tức', 'Chỉ ưu tiên xây dựng nhà cao tầng', 'Đóng cửa giao lưu quốc tế', 'A', 'Mác - Lênin là nền tảng lý luận, kết hợp giữ vững độc lập dân tộc.'],
    ['Nội dung "xây đi đôi với chống" trong thời kỳ quá độ có nghĩa là gì?', 'Chỉ tập trung phá bỏ cái cũ', 'Xây dựng các nhân tố mới, tích cực đồng thời kiên quyết chống lại các yếu tố tiêu cực, lạc hậu, tham nhũng', 'Chống mọi yếu tố nước ngoài', 'Chỉ xây dựng kinh tế mà bỏ qua đạo đức', 'B', 'Kết hợp chặt chẽ giữa xây và chống để bảo vệ thành quả cách mạng.'],
    ['Trong mối quan hệ giữa độc lập dân tộc và CNXH, độc lập dân tộc giữ vai trò gì?', 'Là hệ quả cuối cùng', 'Là cơ sở, tiền đề để tiến lên chủ nghĩa xã hội', 'Không liên quan đến CNXH', 'Trái ngược với CNXH', 'B', 'Không có độc lập dân tộc thì không thể xây dựng CNXH.'],
    ['Chủ nghĩa xã hội giữ vai trò gì đối với độc lập dân tộc?', 'Là điều kiện để bảo đảm nền độc lập dân tộc vững chắc', 'Làm suy yếu độc lập dân tộc', 'Chỉ là khái niệm hình thức', 'Thay thế lòng yêu nước', 'A', 'CNXH giúp đất nước giàu mạnh, nhân dân ấm no, đủ sức bảo vệ độc lập.'],
    ['Điều kiện tiên quyết để bảo đảm độc lập dân tộc gắn liền với CNXH ở Việt Nam là gì?', 'Phải bảo đảm vai trò lãnh đạo tuyệt đối của Đảng Cộng sản', 'Phải dựa hoàn toàn vào liên minh quân sự', 'Phải xóa bỏ vai trò Nhà nước', 'Phải thu hẹp khối đại đoàn kết', 'A', 'Cùng với củng cố khối đại đoàn kết dân tộc và đoàn kết quốc tế.'],
    ['Theo Hồ Chí Minh, muốn xây dựng CNXH, trước hết cần có những con người như thế nào?', 'Con người giàu có về tài sản', 'Những con người xã hội chủ nghĩa', 'Con người chỉ biết làm việc máy móc', 'Con người khép kín', 'B', 'Con người có tư tưởng làm chủ, đạo đức cần kiệm liêm chính, có tri thức và sức khỏe.'],
    ['Hồ Chí Minh định nghĩa chủ nghĩa xã hội một cách mộc mạc: "Nói một cách tóm tắt, mộc mạc, chủ nghĩa xã hội trước hết nhằm..." điều gì?', 'Làm cho nhân dân lao động thoát nạn bần cùng, làm cho mọi người có công ăn việc làm, được ấm no và sống một đời hạnh phúc', 'Đạt doanh thu xuất khẩu cao nhất khu vực', 'Xóa bỏ mọi khác biệt văn hóa', 'Chuyển toàn bộ dân cư lên thành phố', 'A', 'Cách diễn đạt dễ hiểu, gần gũi với mọi tầng lớp nhân dân.'],
    ['Trong thời kỳ quá độ, Hồ Chí Minh chủ trương sử dụng các biện pháp gì?', 'Kết hợp cải tạo xã hội cũ với xây dựng xã hội mới, coi xây dựng là chủ chốt và lâu dài', 'Chỉ dùng biện pháp hành chính cưỡng chế', 'Chỉ dựa vào sự tự phát', 'Xóa bỏ ngay lập tức mọi thành phần kinh tế', 'A', 'Đem tài dân, sức dân, của dân làm lợi cho dân.'],
    ['Trong quan điểm về lực lượng cách mạng giải phóng dân tộc, ai là "gốc của cách mạng"?', 'Tư sản và địa chủ', 'Công nhân và nông dân (công nông là gốc cách mệnh)', 'Chỉ học trò và nhà buôn', 'Lính đánh thuê', 'B', 'Giai cấp công nhân và nông dân bị áp bức nặng nề nhất nên có tinh thần cách mạng triệt để nhất.'],
    ['Khi nói về bạo lực cách mạng, Hồ Chí Minh luôn nhấn mạnh quan điểm gì?', 'Ưu tiên hòa bình, nhưng khi địch quyết cướp nước ta thì phải dùng bạo lực cách mạng của quần chúng để tự vệ', 'Chỉ thích dùng chiến tranh', 'Từ bỏ đấu tranh ngoại giao', 'Bỏ qua lực lượng chính trị', 'A', 'Thể hiện tinh thần nhân đạo và yêu chuộng hòa bình của Người.'],
    ['Độc lập dân tộc gắn liền với chủ nghĩa xã hội đòi hỏi phải chống khuynh hướng sai lầm nào hiện nay?', 'Dao động, xa rời mục tiêu độc lập dân tộc hoặc giáo điều trong xây dựng CNXH', 'Đổi mới sáng tạo', 'Hội nhập quốc tế chủ động', 'Phát triển kinh tế xanh', 'A', 'Giữ vững kiên định mục tiêu đồng thời linh hoạt biện pháp.'],
    ['Yếu tố nào thuộc hệ động lực bên trong để xây dựng CNXH?', 'Lợi ích của dân, dân chủ của dân, sức mạnh đoàn kết toàn dân', 'Khí hậu nhiệt đới', 'Viện trợ quân sự', 'Thị trường chứng khoán quốc tế', 'A', 'Phát huy mạnh mẽ tính tích cực chính trị - xã hội của nhân dân.'],
    ['Theo Hồ Chí Minh, "đoàn kết với các dân tộc khác" trong sự nghiệp giải phóng dân tộc là để làm gì?', 'Chống kẻ thù chung là chủ nghĩa đế quốc xâm lược', 'Phụ thuộc vào nước khác', 'Mở rộng lãnh thổ', 'Tạo thế đối đầu dân tộc', 'A', 'Tinh thần quốc tế vô sản trong sáng.'],
    ['Trong tác phẩm nào Hồ Chí Minh khẳng định: "Cả thế giới chỉ có hai thứ người: người bóc lột và người bị bóc lột"?', 'Đường cách mệnh', 'Bản án chế độ thực dân Pháp', 'Sửa đổi lối làm việc', 'Đời sống mới', 'B', 'Giúp nhận diện rõ bản chất của chủ nghĩa thực dân.'],
    ['Mục tiêu về văn hóa trong xây dựng CNXH theo Hồ Chí Minh là gì?', 'Xây dựng nền văn hóa có tính chất dân tộc, khoa học và đại chúng', 'Sao chép hoàn toàn văn hóa ngoại lai', 'Duy trì các hủ tục lạc hậu', 'Chỉ phục vụ giới thượng lưu', 'A', 'Văn hóa soi đường cho quốc dân đi.'],
    ['Hồ Chí Minh khuyên cán bộ trong xây dựng kinh tế cần thực hiện phương châm gì?', 'Thực hành tiết kiệm, chống tham ô, lãng phí', 'Chi tiêu không cần kế hoạch', 'Chạy theo thành tích hình thức', 'Trông chờ ỷ lại vào cấp trên', 'A', 'Tiết kiệm là quốc sách để tích lũy xây dựng CNXH.'],
    ['Để xây dựng thành công CNXH, Hồ Chí Minh coi trọng việc học tập kinh nghiệm các nước anh em theo tinh thần nào?', 'Học tập có chọn lọc, sáng tạo, không áp dụng máy móc', 'Sao chép nguyên xi 100%', 'Từ chối mọi kinh nghiệm nước ngoài', 'Chỉ học một nước duy nhất', 'A', 'Vì điều kiện lịch sử - xã hội mỗi nước khác nhau.'],
    ['Trong quan điểm của Hồ Chí Minh, "dân là chủ" nghĩa là gì?', 'Xác định vị thế, quyền lực tối cao của nhân dân trong xã hội', 'Người dân chỉ làm theo mệnh lệnh', 'Dân không có quyền giám sát', 'Chỉ quan chức mới có quyền làm chủ', 'A', 'Kết hợp chặt chẽ giữa "dân là chủ" (vị thế) và "dân làm chủ" (năng lực, quyền hạn thực thi).'],
    ['Vận dụng tư tưởng Hồ Chí Minh về độc lập dân tộc và CNXH trong công cuộc đổi mới hiện nay cần làm gì?', 'Kiên định mục tiêu độc lập dân tộc và CNXH, phát huy dân chủ XHCN', 'Từ bỏ định hướng xã hội chủ nghĩa', 'Tự cô lập khỏi thế giới', 'Giảm vai trò quản lý của Nhà nước', 'A', 'Là bài học lớn hàng đầu của Đảng ta.'],
    ['Vì sao Hồ Chí Minh coi học trò, nhà buôn, điền chủ nhỏ cũng có thể tham gia cách mạng giải phóng dân tộc?', 'Vì họ cũng bị thực dân áp bức và có tinh thần yêu nước', 'Vì họ là giai cấp lãnh đạo', 'Vì họ không có lợi ích kinh tế', 'Vì họ ở nước ngoài', 'A', 'Đoàn kết rộng rãi mọi lực lượng yêu nước.'],
    ['Chính sách nào của thực dân Pháp chứng minh chúng không hề "khai hóa văn minh"?', 'Mở nhà tù nhiều hơn trường học, đầu độc dân ta bằng rượu cồn và thuốc phiện', 'Xây dựng hệ thống giáo dục miễn phí toàn dân', 'Khuyến khích tự do ngôn luận', 'Bảo vệ công nghiệp bản địa', 'A', 'Được nêu rất đanh thép trong Tuyên ngôn Độc lập 1945.'],
    ['Theo Hồ Chí Minh, CNXH có mâu thuẫn với tôn giáo lành mạnh không?', 'Hoàn toàn không; đồng bào lương và giáo đều đoàn kết xây dựng đất nước', 'Luôn bài trừ mọi tôn giáo', 'Bắt buộc người dân bỏ tín ngưỡng', 'Phân biệt đối xử theo tôn giáo', 'A', 'Tôn trọng quyền tự do tín ngưỡng và không tín ngưỡng của nhân dân.'],
    ['Nhiệm vụ của "mở rộng quan hệ hợp tác kinh tế với các nước" trong thời kỳ quá độ nhằm mục đích gì?', 'Tranh thủ vốn, khoa học kỹ thuật, kinh nghiệm quản lý để phát triển đất nước', 'Làm mất độc lập tự chủ', 'Bán hết tài nguyên thô', 'Phụ thuộc chính trị', 'A', 'Kết hợp nội lực là chính với ngoại lực là quan trọng.'],
    ['Quan điểm "giữ vững độc lập, tự chủ" trong xây dựng CNXH gắn liền với thái độ nào?', 'Tự lực cánh sinh, dựa vào sức mình là chính', 'Trông chờ viện trợ hoàn toàn', 'Từ chối hợp tác quốc tế', 'Thỏa hiệp về chủ quyền', 'A', '"Một dân tộc không tự lực cánh sinh mà cứ ngồi chờ dân tộc khác giúp đỡ thì không xứng đáng được độc lập".'],
    ['Tại sao Hồ Chí Minh nói "cách mạng giải phóng dân tộc cần tiến hành chủ động, sáng tạo"?', 'Vì nhân dân thuộc địa có tiềm năng cách mạng to lớn, chủ nghĩa đế quốc yếu nhất ở thuộc địa', 'Vì không cần liên hệ với phong trào thế giới', 'Vì có thể thắng mà không cần Đảng lãnh đạo', 'Vì chính quốc không bao giờ có cách mạng', 'A', 'Phát huy tính tích cực chủ động của nhân dân Việt Nam.'],
    ['Hình thức bạo lực cách mạng trong Cách mạng Tháng Tám 1945 mang nét đặc sắc nào?', 'Tổng khởi nghĩa của quần chúng với lực lượng chính trị là chủ yếu, kết hợp lực lượng vũ trang', 'Chỉ đấu tranh nghị trường', 'Chỉ giao tranh xe tăng trên biên giới', 'Nhận chuyển giao quyền lực từ thực dân', 'A', 'Giành chính quyền nhanh gọn, ít đổ máu.'],
    ['Mục tiêu cao cả cuối cùng của độc lập dân tộc gắn liền với CNXH theo Hồ Chí Minh là gì?', 'Giải phóng hoàn toàn con người, đem lại hạnh phúc trọn vẹn cho mọi người dân', 'Trở thành cường quốc quân sự xâm chiếm', 'Chỉ phát triển nhóm lợi ích nhỏ', 'Duy trì sự chênh lệch vùng miền', 'A', 'Tính nhân văn sâu sắc của tư tưởng Hồ Chí Minh.'],
    ['Bài học quan trọng nhất để bảo vệ thành quả độc lập dân tộc và CNXH trong thời đại hội nhập là gì?', 'Tăng cường xây dựng, chỉnh đốn Đảng trong sạch, vững mạnh và củng cố niềm tin của nhân dân', 'Thu hẹp giáo dục lý luận chính trị', 'Hạn chế ứng dụng công nghệ', 'Bỏ qua an ninh quốc phòng', 'A', 'Sức mạnh của lòng dân là thành trì vững chắc nhất.']
  ];
  CORE_Q[4] = [
    ['Theo Hồ Chí Minh, Đảng Cộng sản Việt Nam ra đời là sự kết hợp của những yếu tố nào?', 'Chủ nghĩa Mác - Lênin và phong trào công nhân', 'Chủ nghĩa Mác - Lênin, phong trào công nhân và phong trào yêu nước', 'Phong trào yêu nước và tư tưởng phong kiến', 'Chủ nghĩa Tam dân và phong trào nông dân', 'B', 'Yếu tố "phong trào yêu nước" là sáng tạo độc đáo của Hồ Chí Minh phù hợp với Việt Nam.'],
    ['Vai trò lãnh đạo của Đảng Cộng sản Việt Nam đối với cách mạng được Hồ Chí Minh khẳng định như thế nào?', 'Là nhân tố hàng đầu quyết định mọi thắng lợi của cách mạng Việt Nam', 'Chỉ là một tổ chức tư vấn xã hội', 'Chỉ có vai trò trong thời kỳ kháng chiến', 'Có thể thay thế bằng các hội nghề nghiệp', 'A', '"Trước hết phải có đảng cách mệnh...".'],
    ['Trong Di chúc, Hồ Chí Minh khẳng định Đảng ta phải xứng đáng là gì?', '"Đảng ta là đạo đức, là văn minh"', 'Tổ chức hành chính quyền lực', 'Cơ quan kinh doanh nhà nước', 'Một tổ chức từ thiện tôn giáo', 'A', 'Khẳng định bản chất cao đẹp, trong sạch và tiên phong của Đảng.'],
    ['Đảng "là đạo đức" thể hiện ở điểm cốt lõi nào?', 'Mục đích hoạt động duy nhất của Đảng là vì lợi ích của dân tộc, giai cấp công nhân và nhân dân', 'Cán bộ đảng viên được hưởng đặc quyền đặc lợi', 'Chỉ quan tâm đến lợi ích riêng của tổ chức', 'Đặt quyền lực lên trên đạo đức', 'A', 'Không có lợi ích nào khác ngoài lợi ích của Tổ quốc và nhân dân.'],
    ['Đảng "là văn minh" thể hiện ở nội dung nào?', 'Đảng tiêu biểu cho lương tâm, trí tuệ và danh dự của dân tộc; hoạt động trong khuôn khổ Hiến pháp và pháp luật', 'Đứng trên Hiến pháp và pháp luật', 'Từ chối tri thức khoa học nhân loại', 'Chỉ dựa vào thói quen cũ', 'A', 'Đội ngũ đảng viên gương mẫu cả về trí tuệ, đạo đức và phong cách.'],
    ['Nguyên tắc tổ chức cơ bản nhất trong hoạt động của Đảng theo Hồ Chí Minh là gì?', 'Tập trung dân chủ', 'Cá nhân độc đoán quyết định tất cả', 'Dân chủ vô tổ chức', 'Thỏa hiệp không nguyên tắc', 'A', 'Tập trung trên nền tảng dân chủ, dân chủ dưới sự chỉ đạo tập trung.'],
    ['Nguyên tắc "tập thể lãnh đạo, cá nhân phụ trách" nhằm khắc phục hai căn bệnh nào?', 'Độc đoán chuyên quyền và dựa dẫm, ỷ lại, không dám chịu trách nhiệm', 'Tiết kiệm và cần cù', 'Ham học hỏi và khiêm tốn', 'Đoàn kết và kỷ luật', 'A', 'Tập thể phát huy trí tuệ chung, cá nhân bảo đảm rõ trách nhiệm.'],
    ['Hồ Chí Minh coi nguyên tắc nào là "thang thuốc tốt nhất" để làm cho phần tốt trong mỗi tổ chức nảy nở và phần xấu mất dần đi?', 'Tự phê bình và phê bình', 'Khen thưởng dàn trải', 'Che giấu khuyết điểm', 'Kỷ luật hành chính nặng nề', 'A', 'Phải tiến hành thường xuyên như "rửa mặt hằng ngày".'],
    ['Khi tiến hành tự phê bình và phê bình, Hồ Chí Minh căn dặn điều gì?', 'Phải thẳng thắn, trung thực, kiên quyết, có tình đồng chí thương yêu lẫn nhau', 'Nể nang, dĩ hòa vi quý', 'Đả kích, trù dập cá nhân', 'Chỉ phê bình cấp dưới mà bỏ qua cấp trên', 'A', 'Mục đích để sửa chữa khuyết điểm và giúp nhau tiến bộ.'],
    ['Nguyên tắc kỷ luật của Đảng theo Hồ Chí Minh là gì?', 'Kỷ luật nghiêm minh, tự giác', 'Kỷ luật miễn trừ cho cán bộ cấp cao', 'Kỷ luật lỏng lẻo', 'Kỷ luật cưỡng bức mù quáng', 'A', 'Mọi đảng viên đều bình đẳng trước kỷ luật Đảng và pháp luật Nhà nước.'],
    ['Trong Di chúc, điều đầu tiên Hồ Chí Minh căn dặn về Đảng là gì?', 'Giữ gìn sự đoàn kết thống nhất trong Đảng như giữ gìn con ngươi của mắt mình', 'Mở rộng trụ sở làm việc', 'Tăng biên chế hành chính', 'Giảm số lượng đảng viên trẻ', 'A', 'Đoàn kết là sức mạnh vô địch của Đảng.'],
    ['Theo Hồ Chí Minh, "cán bộ là cái gốc của mọi công việc", vì vậy công việc gốc của Đảng là gì?', 'Huấn luyện cán bộ', 'Tăng thu ngân sách', 'Xây dựng nhà máy', 'Mở rộng ngoại giao', 'A', '"Muôn việc thành công hoặc thất bại đều do cán bộ tốt hoặc kém".'],
    ['Người cán bộ cách mạng phải vừa có "đức" vừa có "tài", trong đó yếu tố nào là gốc?', 'Đức (đạo đức cách mạng)', 'Bằng cấp nước ngoài', 'Tuổi đời cao', 'Tài sản riêng', 'A', '"Có tài mà không có đức là người vô dụng, có đức mà không có tài thì làm việc gì cũng khó".'],
    ['Nhà nước Việt Nam theo tư tưởng Hồ Chí Minh là Nhà nước của ai?', 'Của giai cấp tư sản', 'Của nhân dân, do nhân dân và vì nhân dân', 'Của tầng lớp quan liêu', 'Của một nhóm lợi ích nhỏ', 'B', 'Đây là bản chất dân chủ sâu sắc của Nhà nước ta.'],
    ['Nội hàm "Nhà nước của nhân dân" được Hồ Chí Minh xác định thế nào?', 'Tất cả quyền lực trong Nhà nước và trong xã hội đều thuộc về nhân dân', 'Quyền lực thuộc về một cá nhân', 'Nhân dân chỉ đóng thuế', 'Cán bộ là "quan cách mạng"', 'A', 'Ghi nhận tại Điều 1 Hiến pháp 1946 và các Hiến pháp sau này.'],
    ['Trong Nhà nước của nhân dân, cán bộ, công chức nhà nước có vị thế gì?', 'Là ông chủ tối cao', 'Là công bộc, là đầy tớ thật trung thành của nhân dân', 'Là người đứng trên pháp luật', 'Là tầng lớp đặc quyền', 'B', '"Dân là chủ, Chính phủ là đầy tớ".'],
    ['Nội hàm "Nhà nước do nhân dân" thể hiện ở điểm nào?', 'Do nhân dân lập nên qua bầu cử, do nhân dân nuôi dưỡng, ủng hộ và kiểm soát, giám sát', 'Do nước ngoài thành lập hộ', 'Nhân dân không có quyền bãi miễn đại biểu', 'Không cần thông qua Quốc hội', 'A', 'Nhân dân tham gia trực tiếp và gián tiếp vào quản lý Nhà nước.'],
    ['Nội hàm "Nhà nước vì nhân dân" đòi hỏi điều gì?', 'Mọi chủ trương, chính sách đều phải phục vụ lợi ích thiết thực của nhân dân', 'Lấy lợi ích cá nhân của cán bộ làm trung tâm', 'Chỉ quan tâm đến khu vực đô thị', 'Thu thuế cao bất hợp lý', 'A', '"Việc gì lợi cho dân ta phải hết sức làm, việc gì hại đến dân ta phải hết sức tránh".'],
    ['Chế độ dân chủ trong Nhà nước Việt Nam mang bản chất giai cấp nào?', 'Giai cấp công nhân', 'Giai cấp tư sản', 'Giai cấp phong kiến', 'Phi giai cấp', 'A', 'Bản chất giai cấp công nhân thống nhất với tính nhân dân và tính dân tộc.'],
    ['Hồ Chí Minh đề cập đến hai hình thức dân chủ nào?', 'Dân chủ trực tiếp và dân chủ gián tiếp (dân chủ đại diện)', 'Dân chủ phong kiến và tư sản', 'Dân chủ tuyệt đối và vô chính phủ', 'Dân chủ nội bộ và ngoại giao', 'A', 'Kết hợp cả quyền dân chủ trực tiếp và qua Quốc hội, HĐND.'],
    ['Tư tưởng Hồ Chí Minh về "Nhà nước pháp quyền" đòi hỏi điều gì?', 'Quản lý xã hội bằng Hiến pháp và pháp luật (thượng tôn pháp luật)', 'Quản lý bằng mệnh lệnh tùy tiện', 'Pháp luật chỉ áp dụng với dân thường', 'Không cần cơ quan tư pháp độc lập', 'A', 'Nhà nước hợp hiến, hợp pháp ngay từ đầu.'],
    ['Chỉ 1 ngày sau khi đọc Tuyên ngôn Độc lập (3/9/1945), Hồ Chí Minh đề nghị nhiệm vụ cấp bách nào để xây dựng Nhà nước hợp hiến?', 'Tổ chức sớm nhất cuộc Tổng tuyển cử với chế độ phổ thông đầu phiếu để lập Quốc hội và Hiến pháp', 'Mở rộng quân đội xâm lăng', 'Vay nợ nước ngoài', 'Hoãn bầu cử 10 năm', 'A', 'Tổng tuyển cử lịch sử diễn ra ngày 6/1/1946.'],
    ['Hiến pháp đầu tiên của nước Việt Nam Dân chủ Cộng hòa được Quốc hội thông qua năm nào?', '1945', '1946', '1954', '1959', 'B', 'Ngày 9/11/1946, do chính Chủ tịch Hồ Chí Minh làm Trưởng ban soạn thảo.'],
    ['Trong Nhà nước pháp quyền nhân nghĩa theo Hồ Chí Minh, pháp luật phải mang tính chất gì?', 'Vừa nghiêm minh, vừa nhân văn, khuyến khích cái thiện và bảo vệ con người', 'Khắc nghiệt, tàn bạo', 'Thiên vị người có tiền', 'Cứng nhắc, bất biến', 'A', '"Pháp quyền nhân nghĩa" là nét đặc sắc trong tư tưởng Hồ Chí Minh.'],
    ['Hồ Chí Minh chỉ ra 3 "căn bệnh" tiêu cực lớn (giặc nội xâm) cần kiên quyết phòng chống trong bộ máy Nhà nước là gì?', 'Tham ô, lãng phí, quan liêu', 'Hiếu học, cần cù, giản dị', 'Đoàn kết, kỷ luật, trung thực', 'Nhanh nhẹn, linh hoạt, sáng tạo', 'A', 'Ba căn bệnh này làm mất uy tín Đảng và Nhà nước với nhân dân.'],
    ['Vì sao Hồ Chí Minh coi "tham ô, lãng phí, quan liêu" là "giặc nội xâm"?', 'Vì chúng phá hoại tài sản công, làm tha hóa cán bộ và gây nguy hại từ bên trong không kém giặc ngoại xâm', 'Vì chúng do quân đội nước ngoài điều khiển', 'Vì chỉ xảy ra trong thời chiến', 'Vì không có luật xử lý', 'A', 'Người yêu cầu kiên quyết trừng trị kẻ tham ô, kể cả cán bộ cao cấp.'],
    ['Hồ Chí Minh yêu cầu xây dựng đội ngũ cán bộ, công chức Nhà nước theo tiêu chuẩn nào?', 'Tuyệt đối trung thành với cách mạng, có năng lực, gần dân, trọng dân, cần kiệm liêm chính', 'Chỉ cần nói giỏi', 'Lạm dụng quyền lực cá nhân', 'Xa rời quần chúng', 'A', 'Phải biết lắng nghe và chịu sự kiểm tra của nhân dân.'],
    ['Để kiểm soát quyền lực nhà nước hiệu quả, Hồ Chí Minh đề cao vai trò của ai?', 'Phát huy vai trò kiểm soát của Đảng, các cơ quan nhà nước và trực tiếp là sự giám sát của nhân dân', 'Chỉ để người đứng đầu tự kiểm tra', 'Không cần kiểm soát quyền lực', 'Che giấu hoạt động công quyền', 'A', 'Quyền lực không được kiểm soát dễ dẫn đến lạm quyền, tha hóa.'],
    ['Tư tưởng Hồ Chí Minh về mối quan hệ giữa "Đảng lãnh đạo" và "Nhà nước quản lý" là gì?', 'Đảng lãnh đạo bằng đường lối, chủ trương; Nhà nước thể chế hóa thành pháp luật và tổ chức thực hiện', 'Đảng làm thay mọi việc hành chính của Nhà nước', 'Nhà nước hoạt động tách rời định hướng của Đảng', 'Hai tổ chức đối lập nhau', 'A', 'Nhân dân làm chủ thông qua cơ chế Đảng lãnh đạo, Nhà nước quản lý.'],
    ['Câu nói "Đảng ta không phải trên trời sa xuống. Nó ở trong xã hội mà ra" nhằm nhắc nhở điều gì?', 'Đảng phải luôn gắn bó mật thiết với nhân dân và không ngừng tự chỉnh đốn để chống thói hư tật xấu', 'Đảng không cần kỷ luật', 'Đảng chấp nhận mọi tiêu cực xã hội', 'Đảng tách khỏi quần chúng', 'A', 'Mỗi cán bộ đều chịu tác động của xã hội nên phải tu dưỡng thường xuyên.'],
    ['Theo Hồ Chí Minh, "dân chủ" có nghĩa cốt lõi là gì?', 'Để cho dân được mở miệng, được phát biểu, đóng góp ý kiến và tham gia việc nước', 'Muốn làm gì thì làm không cần luật pháp', 'Chỉ người giàu mới có tiếng nói', 'Im lặng nghe theo cấp trên', 'A', 'Dân chủ phải đi đôi với kỷ cương, pháp luật.'],
    ['Căn bệnh nào trong bộ máy nhà nước dẫn đến việc "dân khó chịu, việc trì trệ, không sát thực tế"?', 'Bệnh quan liêu', 'Tinh thần phụng sự', 'Đạo đức khiêm tốn', 'Lối sống giản dị', 'A', 'Quan liêu là mảnh đất nuôi dưỡng tham ô và lãng phí.'],
    ['Hồ Chí Minh chủ trương xử lý vụ án tham ô của cán bộ cấp cao (ví dụ vụ Trần Dụ Châu năm 1950) như thế nào?', 'Kiên quyết xử lý nghiêm minh theo pháp luật để giữ kỷ cương và lòng tin của dân', 'Bao che nội bộ', 'Chuyển công tác khác', 'Chỉ nhắc nhở riêng', 'A', 'Thể hiện tinh thần "thượng tôn pháp luật", không có vùng cấm.'],
    ['Thế nào là "Đảng cầm quyền" theo tư tưởng Hồ Chí Minh?', 'Đảng nắm chính quyền để phụng sự nhân dân, xây dựng đất nước, không phải để cai trị dân', 'Đảng nắm quyền để hưởng đặc lợi', 'Cán bộ đứng ngoài luật pháp', 'Đảng không cần lắng nghe dân', 'A', 'Cầm quyền là trách nhiệm nặng nề trước lịch sử và nhân dân.'],
    ['Đảng viên phải đi trước trong công việc nào?', '"Đảng viên đi trước, làng nước theo sau" trong gian khổ, hy sinh và lao động cống hiến', 'Đi trước trong nhận quyền lợi cá nhân', 'Đùn đẩy việc khó cho quần chúng', 'Tránh xa nơi khó khăn', 'A', 'Gương mẫu thực tiễn là sức thuyết phục lớn nhất.'],
    ['Mối quan hệ giữa "Đức trị" và "Pháp trị" trong quản lý Nhà nước theo Hồ Chí Minh là gì?', 'Kết hợp nhuần nhuyễn giữa giáo dục đạo đức (đức trị) và thực thi nghiêm minh pháp luật (pháp trị)', 'Chỉ dùng đạo đức, bỏ pháp luật', 'Chỉ dùng hình phạt, bỏ giáo dục', 'Loại trừ lẫn nhau', 'A', 'Đạo đức nâng đỡ pháp luật, pháp luật bảo vệ đạo đức.'],
    ['Theo Hồ Chí Minh, "đoàn kết, thống nhất trong Đảng" cần dựa trên cơ sở nào?', 'Dựa trên chủ nghĩa Mác - Lênin, cương lĩnh, đường lối và điều lệ Đảng', 'Dựa trên tình cảm cá nhân, phe phái', 'Dựa trên lợi ích nhóm', 'Dựa trên sự thỏa hiệp vô nguyên tắc', 'A', 'Đoàn kết có nguyên tắc chứ không phải "dĩ hòa vi quý".'],
    ['Trong công tác xây dựng Đảng, Hồ Chí Minh đặc biệt lưu ý tránh căn bệnh nào khi đánh giá cán bộ?', 'Hẹp hòi, thành kiến, bè phái, gia đình trị', 'Công tâm, khách quan', 'Trọng dụng người tài', 'Đánh giá qua thực tiễn', 'A', 'Phải biết "dụng nhân như dụng mộc".'],
    ['Chức năng cơ bản của Nhà nước Việt Nam trong thời kỳ đổi mới theo vận dụng tư tưởng Hồ Chí Minh là gì?', 'Xây dựng Nhà nước pháp quyền XHCN của nhân dân, do nhân dân, vì nhân dân', 'Thu hẹp quyền làm chủ của nhân dân', 'Bỏ qua cải cách hành chính', 'Tập trung quan liêu bao cấp', 'A', 'Gắn liền với phòng chống tham nhũng, lãng phí, tiêu cực.'],
    ['Yêu cầu cải cách hành chính theo tư tưởng Hồ Chí Minh hướng tới điều gì?', 'Bộ máy tinh gọn, hiệu lực, hiệu quả, minh bạch, gần dân và phục vụ dân tốt nhất', 'Tăng thêm nhiều tầng nấc trung gian', 'Gây phiền hà cho người dân', 'Giấu kín thủ tục hành chính', 'A', 'Tạo thuận lợi tối đa cho nhân dân và doanh nghiệp.'],
    ['Hồ Chí Minh yêu cầu cán bộ cơ quan Nhà nước phải thực hiện 4 phẩm chất đạo đức cách mạng nào?', 'Cần, kiệm, liêm, chính (và chí công vô tư)', 'Tham, sân, si, mạn', 'Kiêu ngạo, tự mãn, bảo thủ, trì trệ', 'Tùy tiện, hời hợt, hình thức, xa dân', 'A', 'Là chuẩn mực đạo đức nền tảng của người cán bộ.'],
    ['Trong bầu cử Quốc hội khóa I (1946), quyền bầu cử được trao cho ai?', 'Mọi công dân Việt Nam từ 18 tuổi trở lên, không phân biệt nam nữ, giàu nghèo, tôn giáo, dân tộc', 'Chỉ nam giới có tài sản', 'Chỉ cán bộ nhà nước', 'Chỉ người biết chữ Pháp', 'A', 'Thể hiện tinh thần dân chủ tiến bộ vượt thời đại.'],
    ['Khi Nhà nước có sai sót, khuyết điểm, thái độ đúng đắn của chính quyền theo Hồ Chí Minh là gì?', 'Thành khẩn nhận lỗi trước dân, công khai sửa chữa khuyết điểm', 'Đổ lỗi cho nhân dân', 'Che giấu thông tin', 'Phạt người góp ý', 'A', 'Sửa sai để ngày càng tốt hơn và giữ vững niềm tin của dân.'],
    ['Vì sao Hồ Chí Minh nói "Mỗi đảng viên và cán bộ phải thật sự thấm nhuần đạo đức cách mạng"?', 'Vì Đảng cầm quyền rất dễ phát sinh nguy cơ thoái hóa, biến chất nếu không rèn luyện thường xuyên', 'Vì đạo đức chỉ dùng cho tuyên truyền', 'Vì không cần năng lực chuyên môn', 'Vì chỉ cần rèn luyện lúc trẻ', 'A', 'Ghi rõ trong Di chúc năm 1969.'],
    ['Nguyên tắc "thường xuyên tự chỉnh đốn Đảng" nhằm mục đích gì?', 'Làm cho Đảng luôn trong sạch, vững mạnh, đủ sức lãnh đạo trong từng giai đoạn mới', 'Tạo ra mâu thuẫn nội bộ', 'Loại bỏ hoàn toàn thế hệ trẻ', 'Giảm uy tín của Đảng', 'A', 'Xây dựng, chỉnh đốn Đảng là nhiệm vụ then chốt, thường xuyên.'],
    ['Trong công việc, Hồ Chí Minh khuyên cán bộ phải có phong cách gì với nhân dân?', 'Gần dân, hiểu dân, trọng dân, học dân và có trách nhiệm với dân', 'Quan cách, hách dịch, xa rời dân', 'Đứng trên cao ra lệnh', 'Phớt lờ kiến nghị của dân', 'A', '"Trong bầu trời không gì quý bằng nhân dân".'],
    ['Mục tiêu cao nhất của việc kiểm soát quyền lực nhà nước là gì?', 'Ngăn chặn tha hóa quyền lực, bảo vệ quyền và lợi ích hợp pháp của nhân dân', 'Kìm hãm sự phát triển kinh tế', 'Làm suy yếu hiệu lực quản lý', 'Tạo thêm thủ tục rườm rà', 'A', 'Bảo đảm quyền lực luôn phục vụ đúng mục đích.'],
    ['Câu nói "Dễ trăm lần không dân cũng chịu, khó vạn lần dân liệu cũng xong" nhấn mạnh điều gì?', 'Sức mạnh vô địch của nhân dân và vai trò quyết định của quần chúng', 'Nhà nước không cần quản lý', 'Cán bộ không cần kế hoạch', 'Chỉ cần làm theo số đông tự phát', 'A', 'Quần chúng nhân dân là người sáng tạo ra lịch sử.'],
    ['Theo Hồ Chí Minh, "chí công vô tư" trong hoạt động của Đảng và Nhà nước nghĩa là gì?', 'Lo trước thiên hạ, vui sau thiên hạ; đặt lợi ích chung của đất nước, nhân dân lên trên hết', 'Làm việc chỉ vì lợi ích cá nhân', 'Ưu ái người thân quen', 'Né tránh trách nhiệm', 'A', 'Là đỉnh cao của đạo đức cách mạng.'],
    ['Vận dụng tư tưởng Hồ Chí Minh vào xây dựng Đảng và Nhà nước hiện nay đòi hỏi ưu tiên nhiệm vụ nào?', 'Tiếp tục đẩy mạnh phòng chống tham nhũng, lãng phí, tiêu cực gắn với xây dựng Nhà nước pháp quyền XHCN', 'Giảm sự giám sát của nhân dân', 'Tách rời Đảng khỏi quần chúng', 'Bỏ qua chuyển đổi số hành chính', 'A', 'Củng cố niềm tin vững chắc của nhân dân vào Đảng và chế độ.']
  ];
  CORE_Q[5] = [
    ['Hồ Chí Minh khẳng định đại đoàn kết toàn dân tộc có vai trò gì trong sự nghiệp cách mạng?', 'Là vấn đề có ý nghĩa chiến lược, quyết định thành công của cách mạng', 'Chỉ là thủ đoạn tập hợp lực lượng tạm thời', 'Chỉ cần thiết trong thời chiến', 'Không cần thiết trong thời bình', 'A', 'Đoàn kết là sức mạnh, là điểm mẹ, điểm này mà thực hiện tốt thì đẻ ra con cháu đều tốt.'],
    ['Câu nói nổi tiếng nào của Hồ Chí Minh tổng kết vai trò quyết định của đoàn kết?', '"Đoàn kết, đoàn kết, đại đoàn kết. Thành công, thành công, đại thành công"', '"Học nữa, học mãi"', '"Tiên học lễ, hậu học văn"', '"Cần cù bù thông minh"', 'A', 'Khẩu hiệu hành động bất hủ của cách mạng Việt Nam.'],
    ['Theo Hồ Chí Minh, "lực lượng" của khối đại đoàn kết toàn dân tộc bao gồm ai?', 'Chỉ giai cấp công nhân', 'Toàn thể nhân dân Việt Nam không phân biệt giai cấp, dân tộc, tôn giáo, đảng phái, kể cả kiều bào ở nước ngoài', 'Chỉ người theo một tôn giáo nhất định', 'Chỉ công dân sống ở trong nước', 'B', 'Ai có tài, có đức, có sức, có lòng phụng sự Tổ quốc và phục vụ nhân dân thì ta đoàn kết.'],
    ['Nền tảng (hạt nhân) của khối đại đoàn kết toàn dân tộc theo Hồ Chí Minh là gì?', 'Liên minh công nhân - nông dân - trí thức', 'Liên minh tư sản - địa chủ', 'Tầng lớp thương nhân giàu có', 'Chỉ đội ngũ trí thức', 'A', 'Liên minh công - nông - trí thức làm nền tảng vững chắc dưới sự lãnh đạo của Đảng.'],
    ['Điều kiện hàng đầu để xây dựng khối đại đoàn kết toàn dân tộc là gì?', 'Lấy lợi ích tối cao của dân tộc và quyền lợi cơ bản của nhân dân làm điểm tương đồng', 'Đồng nhất tuyệt đối mọi ý kiến cá nhân', 'Xóa bỏ sự khác biệt văn hóa', 'Dựa trên lợi ích nhóm nhỏ', 'A', '"Cầu đồng tồn dị" — tìm điểm chung, tôn trọng khác biệt.'],
    ['Trong xây dựng khối đại đoàn kết, thái độ cần có đối với những người từng lầm đường lạc lối là gì?', 'Khoan dung, độ lượng, trân trọng phần thiện dù nhỏ nhất để cảm hóa, lôi kéo họ về phía cách mạng', 'Định kiến, cô lập suốt đời', 'Trừng phạt nặng nề mọi trường hợp', 'Phớt lờ không quan tâm', 'A', 'Thể hiện chủ nghĩa nhân văn cao cả của Hồ Chí Minh.'],
    ['Hồ Chí Minh ví "bàn tay có ngón ngắn ngón dài" nhằm nhắc nhở điều gì?', 'Phải có lòng khoan dung, độ lượng với con người, biết chấp nhận sự khác biệt vì mục tiêu chung', 'Phải ép mọi người giống hệt nhau', 'Nên loại bỏ người yếu thế', 'Chỉ đoàn kết với người hoàn hảo', 'A', 'Ngắn dài đều họp nhau lại nơi bàn tay.'],
    ['Hình thức tổ chức của khối đại đoàn kết toàn dân tộc theo Hồ Chí Minh là gì?', 'Mặt trận dân tộc thống nhất', 'Công ty cổ phần nhà nước', 'Hội đồng tôn giáo quốc gia', 'Câu lạc bộ học thuật', 'A', 'Ngày nay là Mặt trận Tổ quốc Việt Nam.'],
    ['Nguyên tắc tổ chức và hoạt động cơ bản của Mặt trận dân tộc thống nhất là gì?', 'Hiệp thương dân chủ', 'Áp đặt mệnh lệnh hành chính', 'Bỏ phiếu tuyệt đối cưỡng ép', 'Phân chia quyền lực theo tài sản', 'A', 'Mọi vấn đề đều đưa ra bàn bạc dân chủ, tự nguyện và thống nhất hành động.'],
    ['Vai trò của Đảng Cộng sản Việt Nam trong Mặt trận dân tộc thống nhất là gì?', 'Vừa là thành viên, vừa là lực lượng lãnh đạo Mặt trận', 'Đứng hoàn toàn bên ngoài Mặt trận', 'Thay thế mọi tổ chức thành viên', 'Không chịu trách nhiệm trước Mặt trận', 'A', 'Đảng lãnh đạo bằng thuyết phục, nêu gương và sự tín nhiệm.'],
    ['Hoạt động đoàn kết trong Mặt trận phải mang tính chất gì?', 'Đoàn kết chặt chẽ, lâu dài, chân thành, thân ái giúp đỡ nhau cùng tiến bộ', 'Đoàn kết hình thức, một chiều', 'Đoàn kết nhất thời theo vụ việc', 'Đoàn kết ép buộc', 'A', 'Vừa đoàn kết vừa đấu tranh phê bình thân ái để cùng tiến bộ.'],
    ['Tổ chức Mặt trận dân tộc thống nhất đầu tiên ở Việt Nam thành lập tháng 11/1930 là gì?', 'Hội Phản đế đồng minh', 'Mặt trận Việt Minh', 'Mặt trận Liên Việt', 'Mặt trận Tổ quốc Việt Nam', 'A', 'Nay là ngày truyền thống Mặt trận Tổ quốc Việt Nam (18/11).'],
    ['Mặt trận dân tộc thống nhất năm 1941 mang tên gì?', 'Mặt trận Việt Minh (Việt Nam Độc lập Đồng minh)', 'Mặt trận Dân chủ', 'Hội Phản đế', 'Mặt trận Giải phóng miền Nam', 'A', 'Góp phần trực tiếp vào thắng lợi Cách mạng Tháng Tám 1945.'],
    ['Mặt trận được thành lập năm 1955 tại miền Bắc và hợp nhất toàn quốc năm 1977 mang tên gì?', 'Mặt trận Tổ quốc Việt Nam', 'Mặt trận Liên Việt', 'Mặt trận Dân tộc', 'Hội Liên hiệp', 'A', 'Ngôi nhà chung của khối đại đoàn kết toàn dân tộc.'],
    ['Theo Hồ Chí Minh, "đại đoàn kết" không chỉ là khẩu hiệu mà phải là gì?', 'Phải là mục tiêu, nhiệm vụ hàng đầu của cách mạng, thấm sâu vào mọi chủ trương, chính sách', 'Chỉ dùng khi tổ chức lễ kỷ niệm', 'Chỉ dành riêng cho Mặt trận lo', 'Chỉ áp dụng cho nông thôn', 'A', 'Muốn có đại đoàn kết phải làm tốt công tác dân vận.'],
    ['Phương thức xây dựng khối đại đoàn kết theo Hồ Chí Minh là gì?', 'Làm tốt công tác vận động quần chúng (dân vận); thành lập đoàn thể quần chúng; tập hợp trong Mặt trận', 'Chỉ ban hành văn bản từ trên xuống', 'Hạn chế tiếp xúc với dân', 'Dựa vào mệnh lệnh cưỡng chế', 'A', '"Lực lượng của dân rất to. Việc dân vận rất quan trọng".'],
    ['Theo Hồ Chí Minh, đoàn kết quốc tế nhằm mục đích chiến lược nào?', 'Kết hợp sức mạnh dân tộc với sức mạnh thời đại, tạo sức mạnh tổng hợp cho cách mạng', 'Phụ thuộc hoàn toàn vào nước ngoài', 'Tự cô lập để tránh ảnh hưởng', 'Can thiệp vào công việc nội bộ nước khác', 'A', 'Là nhân tố quan trọng đưa cách mạng Việt Nam đến thắng lợi.'],
    ['Hồ Chí Minh xác định cách mạng Việt Nam là một bộ phận của lực lượng nào?', 'Của cách mạng thế giới', 'Của khối thuộc địa cũ', 'Của một liên minh quân sự khép kín', 'Của thị trường độc quyền', 'A', 'Củng cố mối quan hệ gắn bó giữa Việt Nam và phong trào tiến bộ toàn cầu.'],
    ['Lực lượng đoàn kết quốc tế trong tư tưởng Hồ Chí Minh gồm 3 dòng thác nào?', 'Phong trào cộng sản và công nhân quốc tế; phong trào giải phóng dân tộc; các lực lượng hòa bình, dân chủ và tiến bộ trên thế giới', 'Chỉ các nước châu Á', 'Chỉ các nước có cùng biên giới', 'Chỉ các tổ chức tài chính quốc tế', 'A', 'Tạo nên mặt trận nhân dân thế giới rộng lớn ủng hộ Việt Nam.'],
    ['Nguyên tắc quan trọng nhất trong đoàn kết quốc tế theo Hồ Chí Minh là gì?', 'Đoàn kết trên cơ sở thống nhất mục tiêu và lợi ích; có lý, có tình', 'Chấp nhận đánh đổi chủ quyền để được giúp đỡ', 'Chạy theo lợi ích ích kỷ nước lớn', 'Can thiệp nội bộ đối tác', 'A', 'Vừa bảo vệ lợi ích chính đáng của dân tộc, vừa tôn trọng lợi ích các nước bạn.'],
    ['Nguyên tắc "độc lập, tự chủ" trong đoàn kết quốc tế thể hiện ở câu nói nào?', 'Tự lực cánh sinh, dựa vào sức mình là chính; có độc lập tự chủ mới đoàn kết quốc tế bền vững', 'Hoàn toàn ỷ lại vào viện trợ', 'Từ chối mọi sự ủng hộ quốc tế', 'Theo đuôi nước lớn', 'A', 'Muốn người ta giúp mình thì trước hết mình phải tự giúp lấy mình.'],
    ['Thế nào là đoàn kết "có lý, có tình" theo Hồ Chí Minh?', 'Tuân thủ các nguyên tắc cơ bản của chủ nghĩa Mác - Lênin, luật pháp quốc tế (có lý) và tôn trọng, thông cảm, thủy chung (có tình)', 'Chỉ dựa vào cảm tính cá nhân', 'Chỉ dùng áp lực kinh tế', 'Phớt lờ công pháp quốc tế', 'A', 'Giúp hóa giải bất đồng và giữ vững tình hữu nghị lâu dài.'],
    ['Chính sách đối ngoại hòa bình của Hồ Chí Minh thể hiện rõ qua tuyên bố nào?', '"Làm bạn với tất cả mọi nước dân chủ và không gây thù oán với một ai"', 'Đóng cửa biên giới với phương Tây', 'Chỉ kết giao với một nước duy nhất', 'Duy trì đối đầu lâu dài', 'A', 'Là nền tảng của đường lối ngoại giao Việt Nam hiện đại.'],
    ['Trong thời kỳ kháng chiến, "ngoại giao" được Hồ Chí Minh xác định là một mặt trận nào?', 'Mặt trận hỗ trợ đắc lực cho mặt trận quân sự và chính trị', 'Không có vai trò thực tế', 'Có thể thay thế hoàn toàn quốc phòng', 'Chỉ hoạt động sau khi hết chiến tranh', 'A', 'Kết hợp "vừa đánh vừa đàm" rất linh hoạt.'],
    ['Hồ Chí Minh chủ trương đoàn kết đặc biệt với hai nước láng giềng nào trên bán đảo Đông Dương?', 'Lào và Campuchia', 'Thái Lan và Singapore', 'Malaysia và Indonesia', 'Philippines và Brunei', 'A', 'Tình đoàn kết thủy chung, gắn bó keo sơn Việt - Lào - Campuchia.'],
    ['Trong đấu tranh chống thực dân Pháp và đế quốc Mỹ, Hồ Chí Minh luôn phân biệt rõ điều gì?', 'Phân biệt rõ chính quyền hiếu chiến xâm lược với nhân dân lao động yêu chuộng hòa bình ở chính quốc', 'Đồng nhất toàn bộ người dân nước đó là kẻ thù', 'Chống lại tất cả người nước ngoài', 'Không cho phép tiếp xúc ngoại giao', 'A', 'Nhờ đó Việt Nam tranh thủ được sự ủng hộ mạnh mẽ của nhân dân Pháp và Mỹ.'],
    ['Câu nói "Giúp bạn là tự giúp mình" thể hiện tinh thần gì trong đoàn kết quốc tế?', 'Tinh thần quốc tế vô sản trong sáng, gắn bó lợi ích dân tộc với nghĩa vụ quốc tế', 'Can thiệp vụ lợi', 'Chiếm đóng lãnh thổ bạn', 'Bán vũ khí kiếm lời', 'A', 'Thể hiện sự chí nghĩa, chí tình của Việt Nam.'],
    ['Trong công cuộc đổi mới hiện nay, việc vận dụng tư tưởng đại đoàn kết toàn dân tộc đặt trọng tâm vào việc gì?', 'Khơi dậy khát vọng phát triển đất nước phồn vinh, hạnh phúc, lấy lợi ích dân tộc - nhân dân làm điểm tương đồng', 'Phân biệt vùng miền', 'Hạn chế vai trò kiều bào', 'Thu hẹp các tổ chức xã hội', 'A', 'Phát huy tối đa sức mạnh của cộng đồng người Việt trong và ngoài nước.'],
    ['Hồ Chí Minh gọi cộng đồng người Việt Nam ở nước ngoài (kiều bào) là gì?', 'Một bộ phận không tách rời của cộng đồng dân tộc Việt Nam', 'Người xa lạ không còn liên quan', 'Đối tượng cần cảnh giác', 'Không có quyền đóng góp xây dựng nước', 'A', 'Luôn trân trọng và tạo điều kiện để kiều bào hướng về Tổ quốc.'],
    ['Vì sao phải coi trọng "tự lực cánh sinh" trước khi tranh thủ "ngoại lực"?', 'Vì nội lực là nhân tố quyết định trực tiếp, ngoại lực chỉ phát huy hiệu quả thông qua nội lực', 'Vì ngoại lực không có giá trị', 'Vì nước ta không cần công nghệ thế giới', 'Vì hội nhập gây mất bản sắc', 'A', 'Chủ động nội lực giúp hội nhập vững vàng, không bị hòa tan.'],
    ['Đường lối đối ngoại Việt Nam hiện nay kế thừa tư tưởng Hồ Chí Minh là gì?', 'Độc lập, tự chủ, hòa bình, hữu nghị, hợp tác và phát triển; đa phương hóa, đa dạng hóa', 'Liên minh quân sự với một nước lớn để chống nước khác', 'Đóng cửa hạn chế thương mại', 'Phụ thuộc hoàn toàn vào khu vực', 'A', 'Việt Nam là bạn, là đối tác tin cậy và thành viên có trách nhiệm của cộng đồng quốc tế.'],
    ['Hồ Chí Minh khẳng định "cần phải giữ gìn sự đoàn kết lương - giáo" nghĩa là gì?', 'Đoàn kết chặt chẽ giữa đồng bào không theo đạo và đồng bào theo tôn giáo', 'Chỉ đoàn kết một tôn giáo', 'Tách biệt khu dân cư theo tôn giáo', 'Phân biệt trong tuyển dụng cán bộ', 'A', 'Tôn trọng tự do tín ngưỡng, cùng chung tay xây dựng Tổ quốc.'],
    ['Trong tư tưởng Hồ Chí Minh, "đoàn kết các dân tộc thiểu số" đòi hỏi điều gì?', 'Bình đẳng, đoàn kết, tôn trọng bản sắc văn hóa và giúp nhau cùng phát triển', 'Đồng hóa văn hóa các dân tộc nhỏ', 'Bỏ mặc vùng sâu vùng xa', 'Chỉ đầu tư ở đồng bằng', 'A', '54 dân tộc anh em đều là con cháu một nhà.'],
    ['Khái niệm "Mặt trận" trong tư tưởng Hồ Chí Minh đòi hỏi phương châm làm việc nào?', 'Lấy dân làm gốc, thuyết phục, vận động chứ không mệnh lệnh, gò ép', 'Áp đặt chỉ tiêu cứng nhắc', 'Hoạt động bí mật xa rời dân', 'Chỉ họp mặt hình thức', 'A', 'Phải để mỗi người dân thấy rõ lợi ích và trách nhiệm của mình.'],
    ['Nhân tố nào giúp Việt Nam biến từ "nhỏ thắng lớn, yếu thắng mạnh" trong các cuộc kháng chiến?', 'Biết phát huy sức mạnh đại đoàn kết toàn dân tộc kết hợp sức mạnh thời đại', 'Chỉ dựa vào vũ khí hiện đại nhất', 'Nhờ địa hình rộng lớn', 'Do đối phương tự rút lui vô điều kiện', 'A', 'Sức mạnh tổng hợp của chiến tranh nhân dân và sự ủng hộ quốc tế.'],
    ['Hồ Chí Minh dặn cán bộ làm công tác dân vận phải thực hiện điều gì?', 'Óc nghĩ, mắt trông, tai nghe, chân đi, miệng nói, tay làm', 'Chỉ ngồi phòng giấy viết báo cáo', 'Chỉ gửi tin nhắn chỉ đạo', 'Phớt lờ tâm tư quần chúng', 'A', 'Trích trong tác phẩm "Dân vận" (1949).'],
    ['Tác phẩm "Dân vận" nổi tiếng của Chủ tịch Hồ Chí Minh đăng báo Sự thật vào năm nào?', '1945', '1949', '1954', '1960', 'B', 'Ngày 15/10/1949 với bút danh X.Y.Z.'],
    ['Trong bài báo "Dân vận", Hồ Chí Minh kết luận câu nổi tiếng nào?', '"Dân vận khéo thì việc gì cũng thành công"', '"Chỉ cần luật nghiêm là xong"', '"Dân tự biết làm không cần vận động"', '"Cán bộ cấp cao mới làm dân vận"', 'A', 'Dân vận kém thì việc gì cũng kém.'],
    ['Thách thức lớn đối với khối đại đoàn kết toàn dân tộc hiện nay cần chủ động đấu tranh là gì?', 'Âm mưu "diễn biến hòa bình" kích động chia rẽ dân tộc, tôn giáo, phá hoại khối đoàn kết', 'Tăng cường giao lưu văn hóa', 'Phát triển kinh tế tư nhân', 'Hội nhập khoa học công nghệ', 'A', 'Phải nâng cao cảnh giác và củng cố lòng dân.'],
    ['Vì sao Hồ Chí Minh coi "đoàn kết" là phẩm chất đạo đức của người cách mạng?', 'Vì người cách mạng phải biết đặt lợi ích chung lên trên lợi ích riêng, yêu thương đồng chí, đồng bào', 'Vì chỉ cần nói về đoàn kết', 'Vì đoàn kết không đòi hỏi sự hy sinh', 'Vì cá nhân đơn lẻ mạnh hơn tập thể', 'A', 'Tinh thần tập thể và nhân ái là nền tảng của đoàn kết bền vững.'],
    ['Ngoại giao "cây tre Việt Nam" hiện nay kế thừa yếu tố nào từ tư tưởng Hồ Chí Minh?', 'Gốc vững (lợi ích dân tộc, độc lập tự chủ), thân chắc (bản lĩnh), cành uyển chuyển (sách lược mềm dẻo)', 'Cứng nhắc không thương lượng', 'Mềm yếu không có nguyên tắc', 'Hoàn toàn đóng cửa', 'A', 'Chính là tinh thần "Dĩ bất biến ứng vạn biến" của Người.'],
    ['Theo Hồ Chí Minh, để đoàn kết quốc tế lâu dài, ta phải chống lại khuynh hướng sai lầm nào?', 'Chủ nghĩa sô-vanh nước lớn và chủ nghĩa dân tộc hẹp hòi vị kỷ', 'Tinh thần hữu nghị bình đẳng', 'Hợp tác đôi bên cùng có lợi', 'Tôn trọng chủ quyền quốc gia', 'A', 'Giữ vững tinh thần quốc tế trong sáng, thủy chung.'],
    ['Trong tư tưởng Hồ Chí Minh, ai là người đại diện tiêu biểu cho khối liên minh quốc tế chống chủ nghĩa thực dân?', 'Giai cấp vô sản và nhân dân các dân tộc bị áp bức trên toàn thế giới', 'Các tập đoàn độc quyền xuyên quốc gia', 'Giới quý tộc châu Âu', 'Các tổ chức đánh thuê', 'A', 'Liên minh chiến lược của phong trào giải phóng dân tộc và công nhân quốc tế.'],
    ['Ý nghĩa của việc "đoàn kết với nhân dân yêu chuộng hòa bình thế giới" đối với Việt Nam hiện nay là gì?', 'Giữ vững môi trường hòa bình, ổn định để phát triển đất nước và nâng cao vị thế quốc tế', 'Tạo thêm xung đột biên giới', 'Phụ thuộc chính trị', 'Hạn chế xuất khẩu', 'A', 'Kết hợp ngoại giao nhà nước với đối ngoại nhân dân.'],
    ['Trong mối quan hệ với các nước khác, Hồ Chí Minh nhấn mạnh nguyên tắc "bình đẳng, cùng có lợi" nghĩa là gì?', 'Không nước nào được áp đặt ý chí hay xâm phạm chủ quyền nước khác; hợp tác hai bên đều phát triển', 'Nước lớn luôn đúng', 'Chấp nhận thiệt thòi vĩnh viễn', 'Từ bỏ lợi ích quốc gia', 'A', 'Phù hợp với Hiến chương Liên hợp quốc và luật pháp quốc tế.'],
    ['Động lực tinh thần lớn nhất giúp quy tụ đồng bào trong và ngoài nước hướng về Tổ quốc là gì?', 'Lòng yêu nước, tự hào dân tộc và mong muốn đất nước giàu mạnh, hạnh phúc', 'Sự cưỡng ép hành chính', 'Lợi ích vật chất ngắn hạn', 'Tâm lý sợ hãi', 'A', 'Chủ nghĩa yêu nước là mẫu số chung lớn nhất của mọi người Việt Nam.'],
    ['Hồ Chí Minh khuyên thanh niên, sinh viên đóng góp gì vào khối đại đoàn kết và hội nhập quốc tế?', 'Học tập giỏi, rèn luyện đạo đức, sống nhân ái, lan tỏa hình ảnh tốt đẹp về con người Việt Nam ra thế giới', 'Thờ ơ với cộng đồng', 'Khép kín không học ngoại ngữ', 'Phê phán thiếu xây dựng trên mạng', 'A', 'Thế hệ trẻ là cầu nối tương lai của dân tộc với thế giới.'],
    ['Câu nói "Bốn phương vô sản đều là anh em" của Hồ Chí Minh thể hiện điều gì?', 'Tình đoàn kết quốc tế vô sản rộng lớn, vượt qua ranh giới địa lý và màu da', 'Tư tưởng phân biệt chủng tộc', 'Chủ nghĩa biệt lập quốc gia', 'Chính sách khép kín', 'A', 'Kết nối sức mạnh cách mạng toàn cầu.'],
    ['Để Mặt trận Tổ quốc phát huy tốt vai trò hiện nay, yếu tố cốt lõi là gì?', 'Tăng cường giám sát, phản biện xã hội thực chất và bảo vệ quyền lợi hợp pháp của nhân dân', 'Thu hẹp thành viên tham gia', 'Hoạt động hành chính đơn thuần', 'Ngừng lắng nghe ý kiến cơ sở', 'A', 'Gắn bó mật thiết giữa Đảng, Nhà nước và nhân dân.'],
    ['Tổng kết toàn bộ môn học, nguồn sức mạnh vĩ đại nhất xuyên suốt cả 5 chương Tư tưởng Hồ Chí Minh là gì?', 'Độc lập dân tộc gắn liền với CNXH, Đảng trong sạch vững mạnh, Nhà nước của dân và sức mạnh đại đoàn kết toàn dân tộc kết hợp sức mạnh thời đại', 'Chỉ phát triển một ngành kinh tế', 'Phụ thuộc vào nước ngoài', 'Tách rời lý luận khỏi thực tiễn', 'A', 'Hệ thống quan điểm toàn diện, khoa học và cách mạng mãi mãi soi đường cho cách mạng Việt Nam.']
  ];
  // ===================== CHƯƠNG 6 (BỔ SUNG MỚI): VĂN HÓA, ĐẠO ĐỨC, CON NGƯỜI =====================
  CORE_Q[6] = [
    ['Hồ Chí Minh trình bày định nghĩa văn hóa trong phần mở đầu tác phẩm nào?', 'Nhật ký trong tù (1943)', 'Đường cách mệnh (1927)', 'Đời sống mới (1947)', 'Sửa đổi lối làm việc (1947)', 'A', 'Năm 1943, ở phần đầu Nhật ký trong tù, Người viết: "Vì lẽ sinh tồn cũng như mục đích của cuộc sống..."'],
    ['Theo định nghĩa của Hồ Chí Minh, "toàn bộ những sáng tạo và phát minh đó tức là..." gì?', 'Văn hóa', 'Văn minh', 'Khoa học', 'Nghệ thuật', 'A', '"Toàn bộ những sáng tạo và phát minh đó tức là văn hóa."'],
    ['Hồ Chí Minh tiếp cận văn hóa theo mấy nghĩa?', 'Hai nghĩa: nghĩa rộng và nghĩa hẹp', 'Ba nghĩa: rộng, hẹp và chuyên ngành', 'Chỉ một nghĩa duy nhất', 'Bốn nghĩa khác nhau', 'A', 'Theo nghĩa rộng và theo nghĩa hẹp.'],
    ['Theo Hồ Chí Minh, văn hóa theo nghĩa rộng là gì?', 'Tổng hợp mọi phương thức sinh hoạt cùng với biểu hiện của nó mà loài người sản sinh ra nhằm thích ứng những nhu cầu đời sống và đòi hỏi của sự sinh tồn', 'Chỉ là văn học, nghệ thuật', 'Chỉ là giáo dục và khoa học', 'Là hệ thống pháp luật của nhà nước', 'A', 'Định nghĩa rộng của Người bao quát mọi lĩnh vực đời sống.'],
    ['Theo nghĩa hẹp, văn hóa là gì?', 'Những giá trị về tư tưởng, đạo đức, lối sống, truyền thống, phong tục, tập quán của con người và xã hội', 'Toàn bộ của cải vật chất của xã hội', 'Hệ thống cơ quan hành chính nhà nước', 'Các công trình kiến trúc tiêu biểu', 'A', 'Nghĩa hẹp gắn với đời sống tinh thần.'],
    ['Chức năng nào sau đây là một chức năng của văn hóa theo Hồ Chí Minh?', 'Bồi dưỡng năng lực và phẩm chất con người', 'Sản xuất vật chất trực tiếp', 'Quản lý hành chính nhà nước', 'Tổ chức lực lượng vũ trang', 'A', 'Văn hóa góp phần bồi dưỡng năng lực, phẩm chất con người; mở mang dân trí, nâng cao dân khí.'],
    ['Câu nói "Văn hóa soi đường cho quốc dân đi" được Hồ Chí Minh nêu tại sự kiện nào?', 'Hội nghị Văn hóa toàn quốc lần thứ nhất (24/11/1946)', 'Đại hội Văn hóa toàn quốc năm 1948', 'Hội nghị Trung ương 8 (1941)', 'Đại hội Đảng lần thứ II (1951)', 'A', 'Tại Hội nghị Văn hóa toàn quốc lần thứ nhất, Hà Nội.'],
    ['Nền văn hóa Việt Nam theo tư tưởng Hồ Chí Minh phải mang ba tính chất nào?', 'Tính dân tộc, tính khoa học, tính đại chúng', 'Tính hiện đại, tính truyền thống, tính quốc tế', 'Tính giai cấp, tính đảng, tính nhân dân', 'Tính chính trị, tính kinh tế, tính xã hội', 'A', 'Dân tộc - khoa học - đại chúng là ba tính chất của nền văn hóa mới.'],
    ['Năm 1946, Hồ Chí Minh nêu "Năm điểm lớn" trong xây dựng nền văn hóa Việt Nam gồm những nội dung nào?', 'Tâm lý, luân lý, xã hội, chính trị, kinh tế', 'Kinh tế, quân sự, ngoại giao, giáo dục, y tế', 'Đạo đức, pháp luật, khoa học, tôn giáo, nghệ thuật', 'Văn học, nghệ thuật, báo chí, xuất bản, giáo dục', 'A', 'Đây là "Năm điểm lớn" Người nêu trong thư gửi Hội nghị Văn hóa toàn quốc (1946).'],
    ['Trong "Năm điểm lớn" (1946), "xây dựng tâm lý" là xây dựng tinh thần gì?', 'Tinh thần độc lập, tự cường', 'Tinh thần quốc tế vô sản', 'Tinh thần cần, kiệm, liêm, chính', 'Tinh thần hiếu học', 'A', 'Xây dựng tâm lý: tinh thần độc lập, tự cường.'],
    ['Trong "Năm điểm lớn", "xây dựng luân lý" được Hồ Chí Minh xác định là gì?', 'Biết hy sinh mình, làm lợi cho quần chúng', 'Tôn trọng pháp luật', 'Học tập suốt đời', 'Đoàn kết quốc tế', 'A', 'Xây dựng luân lý: biết hy sinh mình, làm lợi cho quần chúng.'],
    ['Trong "Năm điểm lớn", nội dung "mọi sự nghiệp có liên quan đến phúc lợi của nhân dân trong xã hội" thuộc điểm nào?', 'Xây dựng xã hội', 'Xây dựng chính trị', 'Xây dựng kinh tế', 'Xây dựng tâm lý', 'A', 'Xây dựng xã hội: mọi sự nghiệp có liên quan đến phúc lợi của nhân dân trong xã hội.'],
    ['Trong "Năm điểm lớn", "xây dựng chính trị" được Hồ Chí Minh xác định là gì?', 'Dân quyền', 'Chủ quyền quốc gia', 'Quyền lập pháp', 'Quyền tư pháp', 'A', 'Xây dựng chính trị: dân quyền.'],
    ['Câu nói "Văn hóa nghệ thuật cũng là một mặt trận, anh chị em là chiến sĩ trên mặt trận ấy" được Hồ Chí Minh gửi đến ai?', 'Các họa sĩ nhân dịp Triển lãm hội họa (1951)', 'Các nhà văn tại Đại hội Văn nghệ toàn quốc', 'Các nhạc sĩ kháng chiến', 'Các nhà báo', 'A', 'Trích "Thư gửi các họa sĩ nhân dịp Triển lãm hội họa năm 1951".'],
    ['Tác phẩm "Đời sống mới" (1947) của Hồ Chí Minh được viết với bút danh nào?', 'Tân Sinh', 'X.Y.Z.', 'Trần Lực', 'Lê Quyết Thắng', 'A', 'Người ký bút danh Tân Sinh.'],
    ['"Đời sống mới" theo Hồ Chí Minh gồm những nội dung nào?', 'Đạo đức mới, lối sống mới, nếp sống mới', 'Văn hóa mới, kinh tế mới, chính trị mới', 'Tư tưởng mới, hành động mới, phong trào mới', 'Học tập mới, lao động mới, giải trí mới', 'A', 'Ba nội dung: đạo đức mới, lối sống mới, nếp sống mới.'],
    ['Trong Di chúc, Hồ Chí Minh khẳng định Đảng ta phải là gì?', '"Đảng ta là đạo đức, là văn minh"', '"Đảng ta là trí tuệ, là sức mạnh"', '"Đảng ta là người lãnh đạo duy nhất"', '"Đảng ta là tổ chức quần chúng"', 'A', 'Đây cũng là định hướng xây dựng văn hóa Đảng.'],
    ['Theo Hồ Chí Minh, vị trí của đạo đức đối với người cách mạng là gì?', 'Là cái gốc, là nền tảng', 'Là phương tiện phụ', 'Là mục tiêu cuối cùng', 'Là công cụ chính trị', 'A', 'Người cách mạng phải có đạo đức cách mạng làm nền tảng.'],
    ['Câu nói "Có tài mà không có đức là người vô dụng, có đức mà không có tài thì làm việc gì cũng khó" nhấn mạnh điều gì?', 'Sự thống nhất giữa đức và tài, trong đó đức là gốc', 'Tài quan trọng hơn đức', 'Đức không cần thiết', 'Chỉ cần tài để làm việc', 'A', 'Đức và tài phải kết hợp; đức là gốc.'],
    ['Tác phẩm "Đạo đức cách mạng" (1958) của Hồ Chí Minh ký bút danh gì?', 'Trần Lực', 'Tân Sinh', 'X.Y.Z.', 'Lê Quyết Thắng', 'A', 'Người ký bút danh Trần Lực.'],
    ['Theo Hồ Chí Minh, đạo đức cách mạng là đạo đức của giai cấp nào?', 'Giai cấp công nhân (đạo đức vô sản)', 'Giai cấp tư sản', 'Giai cấp nông dân', 'Tầng lớp trí thức', 'A', 'Đạo đức cách mạng là đạo đức vô sản, mang tính nhân dân và dân tộc sâu sắc.'],
    ['Bốn phẩm chất đạo đức cơ bản của người cách mạng theo Hồ Chí Minh là gì?', 'Trung với nước, hiếu với dân; cần, kiệm, liêm, chính, chí công vô tư; thương yêu con người, sống có tình nghĩa; tinh thần quốc tế trong sáng', 'Nhân, nghĩa, lễ, trí', 'Dũng, trí, nhân, tín', 'Cần cù, tiết kiệm, sáng tạo, kỷ luật', 'A', 'Đây là bốn phẩm chất đạo đức cách mạng cơ bản.'],
    ['Nội dung "trung với nước, hiếu với dân" được Hồ Chí Minh kế thừa và cải biến từ truyền thống nào?', 'Trung quân, ái quốc của Nho giáo', 'Từ bi, bác ái của Phật giáo', 'Vô vi của Lão giáo', 'Dân chủ tư sản phương Tây', 'A', 'Trung với nước chứ không phải "trung với vua"; hiếu với dân.'],
    ['Theo Hồ Chí Minh, "cần" nghĩa là gì?', 'Siêng năng, chăm chỉ, cố gắng dẻo dai, làm việc có kế hoạch và hiệu quả', 'Chi tiêu tiết kiệm', 'Không tham của công', 'Thẳng thắn, đứng đắn', 'A', 'Cần là siêng năng, chăm chỉ, cố gắng dẻo dai.'],
    ['Theo Hồ Chí Minh, "kiệm" nghĩa là gì?', 'Tiết kiệm công sức, thì giờ, tiền của, không xa xỉ, hoang phí', 'Không tham lam', 'Làm việc chăm chỉ', 'Trung thành tuyệt đối', 'A', 'Kiệm là tiết kiệm, không xa xỉ, không hoang phí.'],
    ['Theo Hồ Chí Minh, "liêm" nghĩa là gì?', 'Luôn tôn trọng, giữ gìn của công và của dân, không xâm phạm một đồng xu, hạt thóc của Nhà nước, của nhân dân', 'Sống tiết kiệm', 'Làm việc có kế hoạch', 'Thẳng thắn, không tà', 'A', 'Liêm là trong sạch, không tham lam của công của dân.'],
    ['Theo Hồ Chí Minh, "chính" nghĩa là gì?', 'Không tà, thẳng thắn, đứng đắn, đúng với chính nghĩa', 'Siêng năng, chăm chỉ', 'Tiết kiệm của công', 'Không sợ khó khăn', 'A', 'Chính là không tà, thẳng thắn, đứng đắn.'],
    ['Hồ Chí Minh giải thích "chí công vô tư" là gì?', 'Lo trước thiên hạ, vui sau thiên hạ; đặt lợi ích chung lên trên lợi ích riêng', 'Làm việc hết mình không nghỉ ngơi', 'Chỉ lo cho gia đình mình', 'Không nhận bất cứ phần thưởng nào', 'A', 'Chí công vô tư là đỉnh cao của đạo đức cách mạng.'],
    ['Theo Hồ Chí Minh, "thương yêu con người" đòi hỏi thái độ gì với "phần tốt" và "phần xấu" trong mỗi con người?', 'Làm cho phần tốt nảy nở, phần xấu bị tiêu diệt dần', 'Chỉ nhìn thấy phần xấu', 'Bỏ mặc con người', 'Trừng phạt nghiêm khắc mọi lỗi lầm', 'A', 'Mỗi người đều có cái thiện và cái ác; cách mạng phải hướng con người tới cái thiện.'],
    ['"Tinh thần quốc tế trong sáng" theo Hồ Chí Minh thể hiện qua câu nói nào?', '"Bốn phương vô sản đều là anh em"', '"Không có gì quý hơn độc lập, tự do"', '"Dĩ bất biến ứng vạn biến"', '"Cần, kiệm, liêm, chính"', 'A', 'Tinh thần quốc tế vô sản trong sáng, thủy chung với bạn bè khắp năm châu.'],
    ['Nguyên tắc đầu tiên trong rèn luyện đạo đức cách mạng theo Hồ Chí Minh là gì?', 'Nói đi đôi với làm, nêu gương về đạo đức', 'Xây đi đôi với chống', 'Tu dưỡng đạo đức suốt đời', 'Phê bình thẳng thắn', 'A', 'Ba nguyên tắc: nói đi đôi với làm - nêu gương; xây đi đôi với chống; tu dưỡng đạo đức suốt đời.'],
    ['Nguyên tắc "xây đi đôi với chống" trong rèn luyện đạo đức nghĩa là gì?', 'Xây dựng đạo đức cách mạng đồng thời chống chủ nghĩa cá nhân và các biểu hiện tiêu cực', 'Chỉ chống mà không xây', 'Chỉ xây mà không chống', 'Chống mọi người xung quanh', 'A', 'Xây cái tốt, chống cái xấu là hai mặt của một quá trình.'],
    ['Vì sao Hồ Chí Minh khẳng định phải "tu dưỡng đạo đức suốt đời"?', 'Vì đạo đức cách mạng không phải tự nhiên mà có, phải rèn luyện bền bỉ hằng ngày', 'Vì chỉ cần rèn luyện khi còn trẻ', 'Vì đạo đức không thể học được', 'Vì đã có pháp luật thay thế', 'A', '"Đạo đức cách mạng không phải trên trời sa xuống..."'],
    ['Hình ảnh "ngọc càng mài càng sáng, vàng càng luyện càng trong" được Hồ Chí Minh dùng để nói về điều gì?', 'Sự rèn luyện đạo đức bền bỉ hằng ngày', 'Giá trị của kim loại quý', 'Sự cần thiết của lao động chân tay', 'Vai trò của giáo dục', 'A', 'Người ví đạo đức cách mạng như ngọc, như vàng phải mài luyện mới sáng trong.'],
    ['Bài báo "Nâng cao đạo đức cách mạng, quét sạch chủ nghĩa cá nhân" được Hồ Chí Minh viết năm nào?', '1969', '1958', '1947', '1951', 'A', 'Tháng 3/1969, trên báo Nhân dân.'],
    ['Hồ Chí Minh gọi chủ nghĩa cá nhân là gì?', '"Một thứ vi trùng rất độc" — kẻ thù của đạo đức cách mạng', 'Một đức tính cần phát huy', 'Một phong trào tiến bộ', 'Một học thuyết khoa học', 'A', 'Chủ nghĩa cá nhân là kẻ thù hung ác của đạo đức cách mạng.'],
    ['Theo Hồ Chí Minh, con người giữ vị trí như thế nào?', '"Con người là vốn quý nhất", là nhân tố quyết định thắng lợi', 'Là lực lượng sản xuất thứ yếu', 'Là phương tiện của cách mạng', 'Là đối tượng bị quản lý', 'A', 'Con người vừa là mục tiêu, vừa là động lực của cách mạng.'],
    ['Câu nói "Vì lợi ích mười năm thì phải trồng cây, vì lợi ích trăm năm thì phải trồng người" được Hồ Chí Minh nêu năm nào?', '1959', '1945', '1965', '1969', 'A', 'Năm 1959, Người nêu luận điểm nổi tiếng về "trồng người".'],
    ['Chiến lược "trồng người" theo Hồ Chí Minh là sự nghiệp của ai?', 'Toàn Đảng, toàn dân, của cả hệ thống chính trị', 'Chỉ của ngành giáo dục', 'Chỉ của gia đình', 'Chỉ của thanh niên', 'A', 'Sự nghiệp trồng người là sự nghiệp của toàn Đảng, toàn dân.'],
    ['Hồ Chí Minh khẳng định: "Muốn xây dựng chủ nghĩa xã hội, trước hết cần có..." gì?', 'Những con người xã hội chủ nghĩa', 'Nguồn vốn lớn', 'Khoa học kỹ thuật hiện đại', 'Cơ sở vật chất đầy đủ', 'A', 'Con người xã hội chủ nghĩa là nhân tố quyết định.'],
    ['Con người xã hội chủ nghĩa theo Hồ Chí Minh cần có những phẩm chất cơ bản nào?', 'Có đạo đức xã hội chủ nghĩa, có tri thức và có sức khỏe', 'Có tiền bạc, có quyền lực, có danh tiếng', 'Có bằng cấp, có chức vụ, có địa vị', 'Có ngoại hình, có tài ăn nói, có quan hệ', 'A', 'Kết hợp đức, trí, thể.'],
    ['Hồ Chí Minh dùng cặp khái niệm nào để nói về sự thống nhất giữa đức và tài của người cán bộ?', '"Hồng" và "chuyên"', '"Nhân" và "nghĩa"', '"Trí" và "dũng"', '"Tâm" và "tài"', 'A', '"Hồng" là đức, "chuyên" là tài — phải kết hợp chặt chẽ.'],
    ['Câu nói "Thanh niên là rường cột của nước nhà" thể hiện sự quan tâm của Hồ Chí Minh đối với lực lượng nào?', 'Thanh niên', 'Nông dân', 'Công nhân', 'Trí thức', 'A', 'Thanh niên là lực lượng kế cận, là tương lai của đất nước.'],
    ['Trong Di chúc, Hồ Chí Minh căn dặn: "Bồi dưỡng thế hệ cách mạng cho đời sau là một việc rất quan trọng và rất..." gì?', 'cần thiết', 'khó khăn', 'tốn kém', 'lâu dài', 'A', '"...là một việc rất quan trọng và rất cần thiết."'],
    ['Hồ Chí Minh dạy: "Học để làm việc, làm người, làm cán bộ. Học để phụng sự..." ai?', 'Đoàn thể, giai cấp và nhân dân, Tổ quốc và nhân loại', 'Riêng bản thân và gia đình', 'Cấp trên và chính quyền', 'Các tổ chức quốc tế', 'A', 'Mục đích học tập gắn với phụng sự Tổ quốc, nhân dân.'],
    ['Nguyên lý giáo dục nào được Hồ Chí Minh coi trọng?', 'Học đi đôi với hành, giáo dục kết hợp với lao động sản xuất, nhà trường gắn liền với xã hội', 'Chỉ học lý thuyết', 'Chỉ học trong nhà trường', 'Học càng nhiều càng tốt', 'A', 'Lý luận gắn liền với thực tiễn.'],
    ['Trong tư tưởng Hồ Chí Minh về con người, con người vừa là gì?', 'Vừa là chủ thể vừa là khách thể của quá trình cách mạng', 'Chỉ là công cụ của cách mạng', 'Chỉ là mục tiêu của cách mạng', 'Chỉ là sản phẩm của tự nhiên', 'A', 'Con người đồng thời sáng tạo và hưởng thụ thành quả cách mạng.'],
    ['Theo Hồ Chí Minh, ai là người sáng tạo ra lịch sử?', 'Nhân dân lao động', 'Các vĩ nhân', 'Giai cấp thống trị', 'Tầng lớp trí thức', 'A', 'Quần chúng nhân dân là người sáng tạo ra lịch sử.'],
    ['Hồ Chí Minh kêu gọi tinh thần học tập suốt đời bằng câu nói nào của Lênin?', '"Học nữa, học mãi"', '"Vô sản tất cả các nước đoàn kết lại"', '"Lý luận như cái kim chỉ nam"', '"Tiên học lễ, hậu học văn"', 'A', 'Người nhắc lại lời Lênin: "Học nữa, học mãi".'],
    ['Theo Hồ Chí Minh, văn hóa có vai trò gì đối với sự phát triển đất nước?', 'Văn hóa là nền tảng tinh thần, là động lực và mục tiêu của sự phát triển', 'Văn hóa chỉ phục vụ giải trí', 'Văn hóa tách rời kinh tế', 'Văn hóa chỉ dành cho giới trí thức', 'A', 'Văn hóa soi đường cho quốc dân đi.']
  ];
  // =====================================================================
  // DỮ LIỆU SINH CÂU HỎI (1.200 CÂU) — 5 DẠNG DỮ LIỆU
  // PAIRS: [chương, nhóm(kn|tp|sk), thuật ngữ, mô tả] -> 2 câu/cặp
  // =====================================================================
  const PAIRS = [
    // ---------- CHƯƠNG 1 (60 cặp) ----------
    [1,'kn','Tư tưởng Hồ Chí Minh','Hệ thống quan điểm toàn diện và sâu sắc về những vấn đề cơ bản của cách mạng Việt Nam; kết quả vận dụng và phát triển sáng tạo chủ nghĩa Mác - Lênin'],
    [1,'kn','Nền tảng tư tưởng và kim chỉ nam cho hành động','Vai trò của chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh đối với Đảng ta'],
    [1,'kn','Tính đảng','Yêu cầu đứng vững trên lập trường giai cấp công nhân, bảo vệ lợi ích của giai cấp công nhân và nhân dân lao động'],
    [1,'kn','Tính khoa học','Yêu cầu bảo đảm tính khách quan, trung thực, phản ánh đúng quy luật vận động của sự vật, hiện tượng'],
    [1,'kn','Thống nhất lý luận và thực tiễn','Nguyên tắc đòi hỏi lý luận phải xuất phát từ thực tiễn, được thực tiễn kiểm nghiệm và bổ sung'],
    [1,'kn','Quan điểm lịch sử - cụ thể','Nguyên tắc xem xét sự vật, hiện tượng trong bối cảnh lịch sử cụ thể, gắn với quá trình phát sinh và phát triển của nó'],
    [1,'kn','Quan điểm toàn diện và hệ thống','Nguyên tắc xem xét sự vật trong chỉnh thể, trong mối liên hệ biện chứng giữa các yếu tố'],
    [1,'kn','Quan điểm kế thừa và phát triển','Nguyên tắc khẳng định cái mới, phủ định cái cũ, kế thừa có chọn lọc và phát triển sáng tạo'],
    [1,'kn','Phương pháp lôgíc','Cách nghiên cứu nhằm tìm ra bản chất, quy luật vốn có của sự vật, hiện tượng và khái quát thành lý luận'],
    [1,'kn','Phương pháp lịch sử','Cách nghiên cứu theo trình tự thời gian, quá trình phát sinh, phát triển của sự vật, hiện tượng'],
    [1,'kn','Chủ nghĩa duy vật biện chứng và chủ nghĩa duy vật lịch sử','Cơ sở thế giới quan và phương pháp luận của việc nghiên cứu Tư tưởng Hồ Chí Minh'],
    [1,'kn','Năng lực tư duy lý luận','Yếu tố được nâng cao qua việc học tập môn Tư tưởng Hồ Chí Minh, giúp nhận thức đúng và cải tạo thế giới'],
    [1,'kn','Giải phóng con người','Mục tiêu cuối cùng của cách mạng theo tư tưởng Hồ Chí Minh'],
    [1,'kn','Độc lập dân tộc gắn liền với chủ nghĩa xã hội','Con đường phát triển của dân tộc Việt Nam theo tư tưởng Hồ Chí Minh'],
    [1,'kn','Hạt nhân cốt lõi của Tư tưởng Hồ Chí Minh','Tư tưởng độc lập, tự do, dân chủ và chủ nghĩa xã hội gắn kết chặt chẽ với nhau'],
    [1,'kn','Nước Việt Nam hòa bình, thống nhất, độc lập, dân chủ và giàu mạnh','Mục tiêu xây dựng đất nước được Hồ Chí Minh nêu trong Di chúc'],
    [1,'kn','Chủ nghĩa Mác - Lênin','Học thuyết được Hồ Chí Minh vận dụng và phát triển sáng tạo, quyết định bản chất khoa học, cách mạng của tư tưởng Người'],
    [1,'kn','Hồ Chí Minh học','Chuyên ngành khoa học chính trị nghiên cứu hệ thống quan điểm của Hồ Chí Minh'],
    [1,'kn','Di sản của Hồ Chí Minh','Toàn bộ bài viết, bài nói, hoạt động cách mạng và cuộc sống hằng ngày của Người'],
    [1,'kn','Hiện thực hóa hệ thống quan điểm','Quá trình tư tưởng Hồ Chí Minh vận động trong thực tiễn cách mạng Việt Nam'],
    [1,'kn','“Dĩ bất biến ứng vạn biến”','Phương châm hành động: giữ vững nguyên tắc, linh hoạt về sách lược'],
    [1,'kn','“Kim chỉ nam cho hành động”','Cách Hồ Chí Minh ví von vai trò của lý luận đối với công việc thực tế'],
    [1,'kn','“Lý luận suông”','Căn bệnh của người chỉ học lý luận mà không đem ra thực hành'],
    [1,'kn','“Khinh lý luận”','Căn bệnh của người chỉ dựa vào kinh nghiệm, coi nhẹ lý luận'],
    [1,'kn','Phương pháp chuyên ngành và liên ngành','Cách tiếp cận cần thiết vì tư tưởng Hồ Chí Minh thể hiện trên nhiều lĩnh vực chính trị, triết học, kinh tế, quân sự, văn hóa'],
    [1,'kn','Phân tích, tổng hợp, so sánh, điều tra xã hội học','Các phương pháp bổ trợ giúp nâng cao tính khoa học của việc nghiên cứu'],
    [1,'kn','Nguyên tắc thống nhất tính đảng và tính khoa học','Nguyên tắc đòi hỏi vừa đứng vững trên lập trường giai cấp công nhân, vừa bảo đảm tính khách quan khoa học'],
    [1,'kn','Tư tưởng Hồ Chí Minh là tài sản tinh thần vô cùng to lớn và quý giá','Đánh giá của Đảng về giá trị của hệ thống quan điểm Hồ Chí Minh đối với dân tộc'],
    [1,'kn','“Mãi mãi soi đường cho sự nghiệp cách mạng của nhân dân ta giành thắng lợi”','Khẳng định của Đảng về giá trị bền vững của Tư tưởng Hồ Chí Minh'],
    [1,'kn','Phương pháp luận','Hệ thống các nguyên tắc, quan điểm chỉ đạo việc nghiên cứu, nhận thức và hoạt động thực tiễn'],
    [1,'kn','Đối tượng nghiên cứu của môn học','Hệ thống quan điểm của Hồ Chí Minh và quá trình vận động của chúng trong thực tiễn'],
    [1,'kn','Tính thực tiễn','Yêu cầu xuất phát từ thực tiễn cách mạng Việt Nam, phản ánh đúng quy luật và phục vụ thực tiễn'],
    [1,'kn','Bảo vệ nền tảng tư tưởng của Đảng','Nhiệm vụ đấu tranh phê phán các quan điểm sai trái, thù địch mà sinh viên cần chủ động tham gia'],
    [1,'tp','Cương lĩnh chính trị đầu tiên của Đảng','Văn kiện (2/1930) do Nguyễn Ái Quốc soạn thảo, thể hiện những nội dung cơ bản của tư tưởng Hồ Chí Minh'],
    [1,'tp','Điếu văn của Ban Chấp hành Trung ương Đảng (2/9/1969)','Văn kiện tôn vinh Chủ tịch Hồ Chí Minh là “Anh hùng dân tộc vĩ đại”'],
    [1,'tp','Nghị quyết UNESCO 24C/18.6.5','Văn bản (1987) tôn vinh Hồ Chí Minh là “Anh hùng giải phóng dân tộc, Nhà văn hóa kiệt xuất của Việt Nam”'],
    [1,'tp','Hồ Chí Minh: Toàn tập','Bộ sách gồm 15 tập, công bố toàn bộ di sản của Người'],
    [1,'tp','Hiến pháp năm 1992 (sửa đổi, bổ sung năm 2013)','Văn bản pháp lý ghi nhận chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh là nền tảng tư tưởng của Đảng lãnh đạo Nhà nước'],
    [1,'tp','Văn kiện Đại hội XI','Văn kiện (2011) khẳng định Tư tưởng Hồ Chí Minh là tài sản tinh thần vô cùng to lớn và quý giá của Đảng và dân tộc ta'],
    [1,'tp','Văn kiện Đại hội VII','Văn kiện (1991) khẳng định lấy chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh làm nền tảng tư tưởng, kim chỉ nam cho hành động'],
    [1,'tp','Văn kiện Đại hội XIII','Văn kiện (2021) khẳng định kiên định và vận dụng, phát triển sáng tạo chủ nghĩa Mác - Lênin, tư tưởng Hồ Chí Minh'],
    [1,'tp','Văn kiện Đại hội IV','Văn kiện (12/1976) đánh giá Chủ tịch Hồ Chí Minh là người sáng lập và rèn luyện Đảng ta, khai sinh nước Việt Nam Dân chủ Cộng hòa'],
    [1,'tp','Văn kiện Đại hội II','Văn kiện (2/1951) nêu đường lối, tác phong và đạo đức của Đảng là đường lối, tác phong và đạo đức Hồ Chủ tịch'],
    [1,'tp','Văn kiện Đại hội XIV (2026)','Văn kiện tiếp tục khẳng định nền tảng tư tưởng của Đảng theo giáo trình tái bản năm 2026'],
    [1,'tp','Luận cương chính trị tháng 10/1930','Văn kiện của Hội nghị Trung ương lâm thời, chịu ảnh hưởng của khuynh hướng tả khuynh'],
    [1,'tp','Văn kiện Đại hội IX','Văn kiện (2001) tiếp tục khẳng định chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh là nền tảng tư tưởng, kim chỉ nam cho hành động'],
    [1,'tp','Chỉ thị 05-CT/TW của Bộ Chính trị','Văn bản (2016) về đẩy mạnh học tập và làm theo tư tưởng, đạo đức, phong cách Hồ Chí Minh'],
    [1,'sk','Đảng Cộng sản Việt Nam','Tổ chức chính trị lãnh đạo cách mạng, lấy chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh làm nền tảng tư tưởng'],
    [1,'sk','UNESCO','Tổ chức quốc tế đã thông qua nghị quyết vinh danh Hồ Chí Minh năm 1987'],
    [1,'sk','Quốc tế Cộng sản','Tổ chức quốc tế của giai cấp công nhân, có nghị quyết tả khuynh năm 1928 ảnh hưởng đến nhận thức về tư tưởng Hồ Chí Minh ở một bộ phận đầu những năm 1930'],
    [1,'sk','Hội nghị thành lập Đảng (đầu năm 1930)','Hội nghị thông qua Cương lĩnh chính trị đầu tiên do Nguyễn Ái Quốc soạn thảo'],
    [1,'sk','Đại hội đại biểu toàn quốc lần thứ XI','Đại hội (2011) đưa ra định nghĩa chuẩn mực, toàn diện nhất về Tư tưởng Hồ Chí Minh'],
    [1,'sk','Đại hội đại biểu toàn quốc lần thứ VII','Đại hội (1991) khẳng định lấy chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh làm nền tảng tư tưởng, kim chỉ nam cho hành động'],
    [1,'sk','Đại hội đại biểu toàn quốc lần thứ II','Đại hội (1951) nêu đường lối, tác phong và đạo đức của Đảng là đường lối, tác phong và đạo đức Hồ Chủ tịch'],
    [1,'sk','Đại hội đại biểu toàn quốc lần thứ IV','Đại hội (1976) đánh giá Chủ tịch Hồ Chí Minh là người sáng lập và rèn luyện Đảng ta, khai sinh nước Việt Nam Dân chủ Cộng hòa'],
    [1,'sk','Đại hội đại biểu toàn quốc lần thứ XIII','Đại hội (2021) khẳng định kiên định và vận dụng, phát triển sáng tạo chủ nghĩa Mác - Lênin, tư tưởng Hồ Chí Minh'],
    [1,'sk','Đại hội đại biểu toàn quốc lần thứ XIV','Đại hội (2026) tiếp tục khẳng định nền tảng tư tưởng của Đảng theo giáo trình tái bản năm 2026'],
    [1,'sk','Cuộc vận động học tập và làm theo tư tưởng, đạo đức, phong cách Hồ Chí Minh','Phong trào do Bộ Chính trị phát động từ năm 2016 theo Chỉ thị 05-CT/TW'],
    [1,'sk','Ban Chấp hành Trung ương Đảng','Cơ quan lãnh đạo cao nhất của Đảng giữa hai kỳ Đại hội'],
    [1,'sk','Ban Tuyên giáo Trung ương','Cơ quan tham mưu của Đảng về công tác tư tưởng, lý luận, tuyên truyền'],
    // ---------- CHƯƠNG 2 (60 cặp) ----------
    [2,'kn','Chủ nghĩa yêu nước','Giá trị truyền thống là sợi chỉ đỏ xuyên suốt lịch sử dân tộc, nguồn gốc đầu tiên của tư tưởng Hồ Chí Minh'],
    [2,'kn','Xã hội thuộc địa và phong kiến','Tính chất xã hội Việt Nam sau khi thực dân Pháp xâm lược cuối thế kỷ XIX'],
    [2,'kn','Mâu thuẫn dân tộc','Mâu thuẫn bao trùm, chủ yếu nhất trong xã hội Việt Nam thuộc địa'],
    [2,'kn','Giai cấp công nhân Việt Nam','Giai cấp ra đời từ các cuộc khai thác thuộc địa của Pháp, sớm trở thành lực lượng tiên phong'],
    [2,'kn','Cách mạng Tháng Mười Nga','Sự kiện năm 1917 mở ra thời đại mới quá độ từ chủ nghĩa tư bản lên chủ nghĩa xã hội'],
    [2,'kn','Khuynh hướng phong kiến','Khuynh hướng của phong trào Cần Vương cuối thế kỷ XIX'],
    [2,'kn','Khuynh hướng dân chủ tư sản','Khuynh hướng của các phong trào Đông Du, Duy Tân, Đông Kinh nghĩa thục đầu thế kỷ XX'],
    [2,'kn','Nho giáo','Học thuyết Hồ Chí Minh tiếp thu triết lý hành động, tu dưỡng đạo đức, đề cao văn hóa, lễ giáo'],
    [2,'kn','Phật giáo','Tôn giáo Hồ Chí Minh kế thừa tư tưởng vị tha, từ bi bác ái, cứu khổ cứu nạn, nếp sống giản dị'],
    [2,'kn','Lão giáo','Học thuyết Hồ Chí Minh tiếp thu tư tưởng sống hòa hợp với thiên nhiên, ít màng danh lợi'],
    [2,'kn','Chủ nghĩa Tam dân','Học thuyết chính trị phương Đông cận đại của Tôn Trung Sơn có ảnh hưởng đến tư tưởng Hồ Chí Minh'],
    [2,'kn','Các giá trị tự do, bình đẳng, bác ái, nhân quyền, dân quyền, pháp quyền','Giá trị cốt lõi Hồ Chí Minh kế thừa từ văn hóa phương Tây'],
    [2,'kn','Nhân tố chủ quan','Phẩm chất lý tưởng cao cả, tư duy độc lập - tự chủ - sáng tạo, tận trung với nước, tận hiếu với dân'],
    [2,'kn','Trải nghiệm thực tiễn phong phú','Nhân tố được hình thành khi Người đi qua, sống và hoạt động ở gần 30 quốc gia'],
    [2,'kn','Thời kỳ trước năm 1911','Giai đoạn hình thành tư tưởng yêu nước và chí hướng tìm đường cứu nước mới'],
    [2,'kn','Thời kỳ 1911 - 1920','Giai đoạn hình thành tư tưởng cứu nước, giải phóng dân tộc theo con đường cách mạng vô sản'],
    [2,'kn','Thời kỳ 1920 - 1930','Giai đoạn hình thành những nội dung cơ bản của tư tưởng về cách mạng Việt Nam'],
    [2,'kn','Thời kỳ 1930 - 1941','Giai đoạn vượt qua thử thách, giữ vững đường lối, phương pháp cách mạng đúng đắn, sáng tạo'],
    [2,'kn','Thời kỳ 1941 - 1969','Giai đoạn tư tưởng Hồ Chí Minh tiếp tục phát triển, soi đường cho sự nghiệp cách mạng của Đảng và nhân dân'],
    [2,'kn','Đường lối toàn dân, toàn diện, trường kỳ và tự lực cánh sinh','Đường lối kháng chiến nêu trong Lời kêu gọi toàn quốc kháng chiến (19/12/1946)'],
    [2,'kn','“Không có gì quý hơn độc lập, tự do”','Chân lý bất hủ Chủ tịch Hồ Chí Minh khẳng định ngày 17/7/1966'],
    [2,'kn','“Cách mệnh là việc chung cả dân chúng chứ không phải việc một hai người”','Luận điểm về lực lượng của cách mạng giải phóng dân tộc'],
    [2,'kn','Con đỉa hai vòi','Hình ảnh Hồ Chí Minh dùng để ví chủ nghĩa tư bản đế quốc'],
    [2,'kn','“Chưa đến nơi”','Nhận định của Nguyễn Ái Quốc về Cách mạng tư sản Mỹ và Pháp'],
    [2,'kn','Cương lĩnh chính trị đầu tiên','Văn kiện đánh dấu sự hình thành cơ bản tư tưởng về cách mạng Việt Nam'],
    [2,'kn','Pác Bó','Nơi Nguyễn Ái Quốc về nước trực tiếp lãnh đạo cách mạng ngày 28/1/1941'],
    [2,'kn','Hai nhiệm vụ chiến lược (1954 - 1969)','Xây dựng CNXH ở miền Bắc và cách mạng dân tộc dân chủ nhân dân ở miền Nam'],
    [2,'kn','Phong trào chống thuế ở Trung Kỳ','Phong trào Nguyễn Tất Thành tham gia tại Huế năm 1908'],
    [2,'kn','Quê hương Nghệ An','Vùng đất giàu truyền thống yêu nước, hiếu học, cần cù, chịu thương chịu khó'],
    [2,'kn','Phan Bội Châu và Phan Châu Trinh','Những nhà yêu nước tiêu biểu của khuynh hướng dân chủ tư sản đầu thế kỷ XX'],
    [2,'kn','Phong trào Cần Vương','Phong trào yêu nước cuối thế kỷ XIX mang ý thức hệ phong kiến “giúp vua cứu nước”'],
    [2,'kn','Bến Nhà Rồng','Nơi Nguyễn Tất Thành ra đi tìm đường cứu nước ngày 5/6/1911'],
    [2,'kn','Chủ nghĩa đế quốc','Giai đoạn phát triển của chủ nghĩa tư bản cuối thế kỷ XIX làm gay gắt mâu thuẫn thuộc địa'],
    [2,'kn','Tinh hoa văn hóa nhân loại','Nguồn gốc lý luận gồm văn hóa phương Đông và phương Tây mà Người tiếp thu có chọn lọc'],
    [2,'kn','Truyền thống đoàn kết, nhân nghĩa của dân tộc','Giá trị truyền thống tốt đẹp góp phần hình thành tư tưởng Hồ Chí Minh bên cạnh chủ nghĩa yêu nước'],
    [2,'kn','“Khai hóa văn minh”','Chiêu bài của thực dân Pháp bị vạch trần bản chất bóc lột trong Bản án chế độ thực dân Pháp'],
    [2,'kn','Cuộc kháng chiến chống thực dân Pháp','Cuộc kháng chiến bắt đầu bằng Lời kêu gọi toàn quốc kháng chiến ngày 19/12/1946'],
    [2,'kn','Cuộc kháng chiến chống đế quốc Mỹ','Cuộc kháng chiến gắn với chân lý “Không có gì quý hơn độc lập, tự do”'],
    [2,'kn','Tầng lớp tiểu tư sản','Tầng lớp trí thức, học sinh, nhà buôn nhỏ có tinh thần yêu nước, có thể tham gia cách mạng'],
    [2,'kn','“Cẩm nang thần kỳ”','Cách Hồ Chí Minh gọi chủ nghĩa Mác - Lênin'],
    [2,'kn','Chủ nghĩa thực dân','Hệ thống áp bức mà Người tố cáo trong các tác phẩm viết ở Pháp giai đoạn 1920 - 1925'],
    [2,'kn','Cách mạng vô sản','Con đường cứu nước Nguyễn Ái Quốc lựa chọn sau khi đọc Luận cương của Lênin'],
    [2,'kn','Giải phóng dân tộc','Nhiệm vụ được Hội nghị Trung ương 8 (1941) đặt lên hàng đầu'],
    [2,'kn','Tư duy độc lập, tự chủ, sáng tạo','Phẩm chất nổi bật của Hồ Chí Minh trong quá trình hoạt động thực tiễn tìm đường cứu nước'],
    [2,'tp','Bản Yêu sách của nhân dân An Nam','Văn bản gồm 8 điểm do Nguyễn Ái Quốc gửi tới Hội nghị Vécxây ngày 18/6/1919'],
    [2,'tp','Bản án chế độ thực dân Pháp','Tác phẩm xuất bản năm 1925 tố cáo tội ác của thực dân Pháp'],
    [2,'tp','Đường cách mệnh','Tác phẩm (1927) tập hợp các bài giảng tại lớp huấn luyện cán bộ cách mạng ở Quảng Châu'],
    [2,'tp','Nhật ký trong tù','Tập thơ hơn 130 bài chữ Hán sáng tác trong thời gian bị giam giữ tại Quảng Tây (1942 - 1943)'],
    [2,'tp','Di chúc','Văn kiện Người bắt đầu viết tháng 5/1965 và bổ sung đến năm 1969'],
    [2,'tp','Sơ thảo Luận cương về vấn đề dân tộc và vấn đề thuộc địa','Văn kiện của Lênin đăng trên báo Nhân Đạo tháng 7/1920, mở ra bước ngoặt trong nhận thức của Nguyễn Ái Quốc'],
    [2,'tp','Tuyên ngôn Độc lập','Văn kiện khai sinh nước Việt Nam Dân chủ Cộng hòa, đọc tại Quảng trường Ba Đình ngày 2/9/1945'],
    [2,'sk','Quốc tế Cộng sản','Tổ chức do V.I. Lênin sáng lập tháng 3/1919 tại Mátxcơva'],
    [2,'sk','Hội Việt Nam Cách mạng Thanh niên','Tổ chức tiền thân của Đảng do Nguyễn Ái Quốc thành lập tháng 6/1925 tại Quảng Châu'],
    [2,'sk','Mặt trận Việt Minh','Tổ chức mặt trận thành lập theo sáng kiến của Nguyễn Ái Quốc tại Hội nghị Trung ương 8 (5/1941)'],
    [2,'sk','Đại hội Tua','Đại hội đảng Xã hội Pháp tháng 12/1920 nơi Nguyễn Ái Quốc bỏ phiếu tán thành Quốc tế III'],
    [2,'sk','Hội nghị Trung ương 8','Hội nghị tháng 5/1941 do Nguyễn Ái Quốc chủ trì, quyết định đặt nhiệm vụ giải phóng dân tộc lên hàng đầu'],
    [2,'sk','Đảng Cộng sản Đông Dương','Tên Đảng được Hội nghị Trung ương tháng 10/1930 quyết định đổi thành'],
    [2,'sk','Hội nghị Vécxây','Hội nghị hòa bình ở Pháp năm 1919 nơi Nguyễn Ái Quốc gửi Bản Yêu sách tới'],
    [2,'sk','Cách mạng Tháng Tám 1945','Sự kiện thành công sau Hội nghị Trung ương 8 và việc thành lập Việt Minh'],
    [2,'sk','Báo Nhân Đạo (L\'Humanité)','Tờ báo đăng Sơ thảo Luận cương của Lênin mà Nguyễn Ái Quốc đọc tháng 7/1920'],
    // ---------- CHƯƠNG 3 (60 cặp) ----------
    [3,'kn','Độc lập, tự do','Quyền thiêng liêng, bất khả xâm phạm của tất cả các dân tộc trên thế giới'],
    [3,'kn','Độc lập thật sự, hoàn toàn và triệt để','Độc lập trên tất cả các lĩnh vực chính trị, kinh tế, văn hóa, quân sự, ngoại giao'],
    [3,'kn','Chủ nghĩa xã hội','Điều kiện bảo đảm nền độc lập dân tộc vững chắc'],
    [3,'kn','Xã hội xã hội chủ nghĩa','Xã hội do dân làm chủ, kinh tế phát triển cao, không còn người bóc lột người'],
    [3,'kn','Xã hội do dân làm chủ','Đặc trưng chính trị - xã hội của chủ nghĩa xã hội'],
    [3,'kn','Nền kinh tế phát triển cao dựa trên lực lượng sản xuất hiện đại và chế độ công hữu về tư liệu sản xuất chủ yếu','Đặc trưng kinh tế của chủ nghĩa xã hội'],
    [3,'kn','Không còn người bóc lột người','Đặc trưng về văn hóa, đạo đức và quan hệ xã hội của chủ nghĩa xã hội'],
    [3,'kn','Nhân dân','Chủ thể xây dựng chủ nghĩa xã hội, là công trình tập thể dưới sự lãnh đạo của Đảng'],
    [3,'kn','Nội lực, trực tiếp là động lực con người','Động lực quyết định nhất để xây dựng chủ nghĩa xã hội'],
    [3,'kn','“Giặc nội xâm”','Tham ô, lãng phí, quan liêu và chủ nghĩa cá nhân'],
    [3,'kn','Thời kỳ quá độ lên chủ nghĩa xã hội','Thời kỳ lâu dài, khó khăn, gian khổ và phức tạp'],
    [3,'kn','Đặc điểm lớn nhất của thời kỳ quá độ ở Việt Nam','Từ một nước nông nghiệp lạc hậu tiến thẳng lên CNXH, không kinh qua giai đoạn phát triển tư bản chủ nghĩa'],
    [3,'kn','Bạo lực cách mạng','Kết hợp đấu tranh chính trị và đấu tranh vũ trang của quần chúng'],
    [3,'kn','Con đường cách mạng vô sản','Con đường duy nhất đúng để giải phóng dân tộc Việt Nam'],
    [3,'kn','Đảng Cộng sản','Người lãnh đạo cách mạng giải phóng dân tộc trong điều kiện nước thuộc địa'],
    [3,'kn','Toàn dân tộc','Lực lượng của cách mạng giải phóng dân tộc, nền tảng là liên minh công - nông'],
    [3,'kn','Công nhân và nông dân','“Gốc của cách mạng” theo quan điểm Hồ Chí Minh về lực lượng cách mạng'],
    [3,'kn','Cách mạng thuộc địa','Có thể chủ động, sáng tạo và giành thắng lợi trước cách mạng ở chính quốc'],
    [3,'kn','“Phá cái cũ đổi ra cái mới, phá cái xấu đổi ra cái tốt”','Cách Hồ Chí Minh định nghĩa về cách mạng'],
    [3,'kn','“Đi bước nào vững chắc bước ấy”','Phương châm tiến dần từng bước trong thời kỳ quá độ'],
    [3,'kn','Xây đi đôi với chống','Nguyên tắc kết hợp xây dựng nhân tố mới và chống yếu tố tiêu cực, lạc hậu'],
    [3,'kn','Mục tiêu cao nhất của chủ nghĩa xã hội','Không ngừng nâng cao đời sống vật chất và tinh thần của nhân dân'],
    [3,'kn','“Làm cho dân giàu, nước mạnh”','Cách Hồ Chí Minh diễn đạt mục tiêu của chủ nghĩa xã hội'],
    [3,'kn','“Ai cũng có cơm ăn, áo mặc, ai cũng được học hành”','Ước vọng của Hồ Chí Minh về chủ nghĩa xã hội'],
    [3,'kn','“Sông có thể cạn, núi có thể mòn, song chân lý đó không bao giờ thay đổi”','Khẳng định tính bất di bất dịch của chân lý: Nước Việt Nam là một, dân tộc Việt Nam là một'],
    [3,'kn','“Nước Việt Nam là một, dân tộc Việt Nam là một”','Chân lý về mối quan hệ giữa độc lập dân tộc và thống nhất, toàn vẹn lãnh thổ'],
    [3,'kn','Thống nhất, toàn vẹn lãnh thổ','Nội dung không thể tách rời của độc lập dân tộc'],
    [3,'kn','Tự lực cánh sinh','Thái độ giữ vững độc lập, tự chủ trong xây dựng chủ nghĩa xã hội'],
    [3,'kn','Hợp tác quốc tế','Mở rộng quan hệ kinh tế với các nước nhằm tranh thủ vốn, khoa học kỹ thuật, kinh nghiệm quản lý'],
    [3,'kn','Chủ nghĩa cá nhân','Trở lực, kẻ thù nguy hiểm của chủ nghĩa xã hội'],
    [3,'kn','Học tập kinh nghiệm các nước anh em','Phải có chọn lọc, sáng tạo, không áp dụng máy móc'],
    [3,'kn','“Đem tài dân, sức dân, của dân làm lợi cho dân”','Phương châm Hồ Chí Minh nêu về huy động nguồn lực nhân dân'],
    [3,'kn','Độc lập dân tộc','Cơ sở, tiền đề để tiến lên chủ nghĩa xã hội'],
    [3,'kn','Thực hành tiết kiệm','Phương châm cán bộ cần thực hiện trong xây dựng kinh tế, chống tham ô, lãng phí'],
    [3,'kn','Kết hợp cải tạo xã hội cũ với xây dựng xã hội mới','Biện pháp được Hồ Chí Minh chủ trương trong thời kỳ quá độ, coi xây dựng là chủ chốt và lâu dài'],
    [3,'kn','Bước đi, biện pháp xây dựng chủ nghĩa xã hội','Phải xuất phát từ đặc điểm, điều kiện thực tế của Việt Nam'],
    [3,'kn','Đoàn kết quốc tế','Nhân tố góp phần kết hợp sức mạnh dân tộc với sức mạnh thời đại'],
    [3,'kn','Tư bản chủ nghĩa','Giai đoạn phát triển mà Việt Nam không kinh qua khi tiến lên chủ nghĩa xã hội'],
    [3,'kn','Nông nghiệp lạc hậu','Xuất phát điểm của Việt Nam khi bước vào thời kỳ quá độ'],
    [3,'kn','Lợi ích của dân','Một trong những yếu tố thuộc hệ động lực bên trong để xây dựng chủ nghĩa xã hội'],
    [3,'kn','Dân chủ của dân','Yếu tố thuộc hệ động lực bên trong, phát huy quyền làm chủ của nhân dân'],
    [3,'kn','Sức mạnh đoàn kết toàn dân','Yếu tố thuộc hệ động lực bên trong để xây dựng chủ nghĩa xã hội'],
    [3,'kn','Ngoại lực','Nhân tố quan trọng nhưng chỉ phát huy hiệu quả thông qua nội lực'],
    [3,'kn','Xây dựng con người xã hội chủ nghĩa','Yêu cầu được Hồ Chí Minh đặt ra trước hết để xây dựng chủ nghĩa xã hội'],
    [3,'kn','Kinh tế quốc doanh','Thành phần kinh tế giữ vai trò chủ đạo trong mục tiêu kinh tế của chủ nghĩa xã hội'],
    [3,'tp','Tuyên ngôn Độc lập','Văn kiện (2/9/1945) khẳng định quyền bình đẳng, quyền sống, quyền sung sướng và quyền tự do của các dân tộc'],
    [3,'tp','Lời kêu gọi toàn quốc kháng chiến','Văn kiện (19/12/1946) nêu đường lối toàn dân, toàn diện, trường kỳ, tự lực cánh sinh'],
    [3,'tp','Di chúc','Văn kiện (1969) nêu mục tiêu xây dựng nước Việt Nam hòa bình, thống nhất, độc lập, dân chủ và giàu mạnh'],
    [3,'tp','Cương lĩnh chính trị đầu tiên của Đảng','Văn kiện (1930) xác định con đường cách mạng vô sản, độc lập dân tộc gắn với chủ nghĩa xã hội'],
    [3,'tp','Văn kiện Đại hội XIII','Văn kiện (2021) khẳng định kiên định mục tiêu độc lập dân tộc và chủ nghĩa xã hội'],
    [3,'tp','Chương trình của Mặt trận Việt Minh','Văn kiện (1941) nêu rõ mục tiêu giành độc lập dân tộc'],
    [3,'tp','Bản án chế độ thực dân Pháp','Tác phẩm (1925) vạch trần chính sách “khai hóa văn minh” giả hiệu'],
    [3,'sk','Cách mạng Tháng Tám 1945','Tổng khởi nghĩa của quần chúng giành chính quyền, lực lượng chính trị là chủ yếu'],
    [3,'sk','Mặt trận Việt Minh','Tổ chức đoàn kết toàn dân làm nên Cách mạng Tháng Tám'],
    [3,'sk','Hội nghị Trung ương 8 (5/1941)','Hội nghị khẳng định lại tinh thần đúng đắn của Cương lĩnh chính trị đầu tiên (1930)'],
    [3,'sk','Chiến dịch Hồ Chí Minh','Chiến dịch giải phóng miền Nam, thống nhất đất nước năm 1975'],
    [3,'sk','Hiệp định Giơnevơ (1954)','Hiệp định lập lại hòa bình ở Đông Dương, kết thúc kháng chiến chống Pháp'],
    [3,'sk','Đại hội đại biểu toàn quốc lần thứ VI (1986)','Đại hội khởi xướng công cuộc đổi mới đất nước'],
    [3,'sk','Đại hội đại biểu toàn quốc lần thứ XIII (2021)','Đại hội khẳng định kiên định mục tiêu độc lập dân tộc và chủ nghĩa xã hội'],
    [3,'sk','Quốc hội khóa I (1946)','Quốc hội đầu tiên của nước Việt Nam Dân chủ Cộng hòa'],
    // ---------- CHƯƠNG 4 (60 cặp) ----------
    [4,'kn','Phong trào yêu nước','Yếu tố được Hồ Chí Minh bổ sung vào quy luật thành lập Đảng Cộng sản Việt Nam bên cạnh chủ nghĩa Mác - Lênin và phong trào công nhân'],
    [4,'kn','Chủ nghĩa Mác - Lênin','Yếu tố đầu tiên trong quy luật thành lập Đảng Cộng sản Việt Nam'],
    [4,'kn','Phong trào công nhân','Yếu tố thứ hai trong quy luật thành lập Đảng, cùng với chủ nghĩa Mác - Lênin và phong trào yêu nước'],
    [4,'kn','“Đảng ta là đạo đức, là văn minh”','Khẳng định của Hồ Chí Minh trong Di chúc về bản chất cao đẹp của Đảng'],
    [4,'kn','Tập trung dân chủ','Nguyên tắc tổ chức cơ bản nhất trong hoạt động của Đảng'],
    [4,'kn','Tập thể lãnh đạo, cá nhân phụ trách','Nguyên tắc nhằm khắc phục độc đoán chuyên quyền và dựa dẫm, ỷ lại'],
    [4,'kn','Tự phê bình và phê bình','“Thang thuốc tốt nhất” làm cho phần tốt trong mỗi tổ chức nảy nở'],
    [4,'kn','Kỷ luật nghiêm minh, tự giác','Nguyên tắc kỷ luật của Đảng theo Hồ Chí Minh'],
    [4,'kn','Đoàn kết thống nhất trong Đảng','Phải giữ gìn như giữ gìn con ngươi của mắt mình'],
    [4,'kn','Huấn luyện cán bộ','Công việc được Hồ Chí Minh coi là “cái gốc” của Đảng'],
    [4,'kn','Đức','Yếu tố được coi là gốc trong quan hệ giữa đức và tài của người cán bộ cách mạng'],
    [4,'kn','Nhà nước của nhân dân, do nhân dân, vì nhân dân','Bản chất dân chủ sâu sắc của Nhà nước Việt Nam theo tư tưởng Hồ Chí Minh'],
    [4,'kn','Nhà nước của nhân dân','Tất cả quyền lực trong Nhà nước và trong xã hội đều thuộc về nhân dân'],
    [4,'kn','Công bộc','Vị thế của cán bộ, công chức trong Nhà nước của nhân dân: “đầy tớ thật trung thành của nhân dân”'],
    [4,'kn','Nhà nước do nhân dân','Do nhân dân lập nên qua bầu cử, nuôi dưỡng, ủng hộ, kiểm soát và giám sát'],
    [4,'kn','Nhà nước vì nhân dân','Mọi chủ trương, chính sách đều phải phục vụ lợi ích thiết thực của nhân dân'],
    [4,'kn','Dân chủ trực tiếp','Hình thức nhân dân trực tiếp bàn bạc, quyết định công việc của Nhà nước và xã hội'],
    [4,'kn','Dân chủ gián tiếp (dân chủ đại diện)','Hình thức nhân dân thực hiện quyền làm chủ qua Quốc hội, Hội đồng nhân dân'],
    [4,'kn','Nhà nước pháp quyền','Nhà nước quản lý xã hội bằng Hiến pháp và pháp luật, thượng tôn pháp luật'],
    [4,'kn','Pháp quyền nhân nghĩa','Nét đặc sắc: pháp luật vừa nghiêm minh, vừa nhân văn, bảo vệ con người'],
    [4,'kn','Nhà nước hợp hiến','Nhà nước được thành lập theo Hiến pháp, pháp luật sau Tổng tuyển cử'],
    [4,'kn','Tham ô','Một trong ba căn bệnh “giặc nội xâm” làm mất uy tín Đảng và Nhà nước'],
    [4,'kn','Bệnh quan liêu','Căn bệnh dẫn đến “dân khó chịu, việc trì trệ, không sát thực tế”'],
    [4,'kn','Đức trị','Giáo dục đạo đức để cảm hóa con người trong quản lý Nhà nước'],
    [4,'kn','Pháp trị','Thực thi nghiêm minh pháp luật trong quản lý Nhà nước'],
    [4,'kn','Đảng cầm quyền','Đảng nắm chính quyền để phụng sự nhân dân, xây dựng đất nước, không phải để cai trị dân'],
    [4,'kn','“Đảng viên đi trước, làng nước theo sau”','Tinh thần gương mẫu trong gian khổ, hy sinh và lao động cống hiến'],
    [4,'kn','Đảng lãnh đạo','Đảng định hướng bằng đường lối, chủ trương'],
    [4,'kn','Nhà nước quản lý','Nhà nước thể chế hóa đường lối của Đảng thành pháp luật và tổ chức thực hiện'],
    [4,'kn','“Dân là chủ”','Xác định vị thế, quyền lực tối cao của nhân dân trong xã hội'],
    [4,'kn','“Dân làm chủ”','Năng lực, quyền hạn thực thi quyền làm chủ của nhân dân'],
    [4,'kn','Chí công vô tư','“Lo trước thiên hạ, vui sau thiên hạ”, đặt lợi ích chung lên trên hết'],
    [4,'kn','Cần, kiệm, liêm, chính','Bốn phẩm chất đạo đức cách mạng Hồ Chí Minh yêu cầu cán bộ Nhà nước thực hiện'],
    [4,'kn','Kiểm soát quyền lực','Yêu cầu phát huy vai trò của Đảng, Nhà nước và sự giám sát của nhân dân'],
    [4,'kn','Cải cách hành chính','Hướng tới bộ máy tinh gọn, hiệu lực, hiệu quả, minh bạch, gần dân'],
    [4,'kn','“Đảng ta không phải trên trời sa xuống”','Nhắc nhở Đảng phải luôn gắn bó mật thiết với nhân dân và không ngừng tự chỉnh đốn'],
    [4,'kn','Xây dựng, chỉnh đốn Đảng','Nhiệm vụ then chốt, thường xuyên để Đảng luôn trong sạch, vững mạnh'],
    [4,'kn','“Dân chủ”','Để cho dân được mở miệng, được phát biểu, đóng góp ý kiến và tham gia việc nước'],
    [4,'kn','“Dụng nhân như dụng mộc”','Cách Hồ Chí Minh nói về việc trọng dụng, đánh giá cán bộ đúng tài năng'],
    [4,'kn','“Trong bầu trời không gì quý bằng nhân dân”','Quan điểm đề cao nhân dân của Hồ Chí Minh'],
    [4,'kn','“Dễ trăm lần không dân cũng chịu, khó vạn lần dân liệu cũng xong”','Câu nói nhấn mạnh sức mạnh và vai trò quyết định của quần chúng'],
    [4,'kn','“Việc gì lợi cho dân ta phải hết sức làm, việc gì hại đến dân ta phải hết sức tránh”','Tư tưởng “Nhà nước vì nhân dân”'],
    [4,'kn','“Dân là chủ, Chính phủ là đầy tớ”','Cách Hồ Chí Minh diễn đạt mối quan hệ giữa nhân dân và Chính phủ'],
    [4,'kn','“Muôn việc thành công hoặc thất bại đều do cán bộ tốt hoặc kém”','Lời căn dặn về việc thành công hay thất bại đều phụ thuộc vào cán bộ tốt hay kém'],
    [4,'kn','“Cán bộ là cái gốc của mọi công việc”','Khẳng định vai trò gốc rễ của đội ngũ cán bộ đối với mọi công việc'],
    [4,'tp','Hiến pháp năm 1946','Hiến pháp đầu tiên do Quốc hội thông qua ngày 9/11/1946, do Chủ tịch Hồ Chí Minh làm Trưởng ban soạn thảo'],
    [4,'tp','Hiến pháp năm 1992 (sửa đổi, bổ sung năm 2013)','Văn bản pháp lý ghi nhận Nhà nước pháp quyền XHCN của nhân dân, do nhân dân, vì nhân dân'],
    [4,'tp','Sửa đổi lối làm việc','Tác phẩm (1947) của Hồ Chí Minh bàn về xây dựng Đảng, công tác cán bộ và đạo đức cách mạng'],
    [4,'tp','Di chúc','Văn kiện căn dặn giữ gìn sự đoàn kết thống nhất trong Đảng như giữ gìn con ngươi của mắt mình'],
    [4,'tp','Nghị quyết Trung ương 4 khóa XII','Nghị quyết (2016) về tăng cường xây dựng, chỉnh đốn Đảng; ngăn chặn, đẩy lùi sự suy thoái về tư tưởng chính trị, đạo đức, lối sống'],
    [4,'tp','Sắc lệnh số 14-SL về Tổng tuyển cử','Văn bản ngày 8/9/1945 đặt cơ sở pháp lý cho cuộc Tổng tuyển cử bầu Quốc hội khóa I'],
    [4,'tp','Văn kiện Đại hội XII','Văn kiện (2016) về đẩy mạnh xây dựng, chỉnh đốn Đảng; phòng, chống suy thoái tư tưởng chính trị, đạo đức, lối sống'],
    [4,'tp','Văn kiện Đại hội XIII','Văn kiện (2021) nhấn mạnh xây dựng, chỉnh đốn Đảng và hệ thống chính trị trong sạch, vững mạnh'],
    [4,'sk','Quốc hội','Cơ quan quyền lực nhà nước cao nhất, do nhân dân bầu ra'],
    [4,'sk','Chính phủ','Cơ quan hành chính nhà nước cao nhất, là “đầy tớ thật trung thành của nhân dân”'],
    [4,'sk','Đảng Cộng sản Việt Nam','Đội tiên phong của giai cấp công nhân, đồng thời là đội tiên phong của nhân dân lao động và của dân tộc Việt Nam'],
    [4,'sk','Hội đồng nhân dân','Cơ quan quyền lực nhà nước ở địa phương, do nhân dân địa phương bầu ra'],
    [4,'sk','Tòa án nhân dân','Cơ quan xét xử, bảo vệ công lý, quyền lợi của nhân dân'],
    [4,'sk','Ủy ban nhân dân','Cơ quan chấp hành của Hội đồng nhân dân, cơ quan hành chính nhà nước ở địa phương'],
    [4,'sk','Viện kiểm sát nhân dân','Cơ quan thực hành quyền công tố và kiểm sát hoạt động tư pháp'],
  ];

  // TIMELINE: [chương, sự kiện, thời gian] -> 2 câu/mốc
  const TIMELINE = [
    // ---------- CHƯƠNG 1 (20 mốc) ----------
    [1,'Cương lĩnh chính trị đầu tiên của Đảng ra đời','Đầu năm 1930'],
    [1,'Đại hội đại biểu toàn quốc lần thứ II của Đảng','Tháng 2/1951'],
    [1,'Ban Chấp hành Trung ương Đảng đọc Điếu văn tôn vinh Chủ tịch Hồ Chí Minh','2/9/1969'],
    [1,'Đại hội đại biểu toàn quốc lần thứ IV của Đảng','Tháng 12/1976'],
    [1,'UNESCO thông qua Nghị quyết 24C/18.6.5 vinh danh Hồ Chí Minh','Năm 1987'],
    [1,'UNESCO tổ chức kỷ niệm 100 năm Ngày sinh Chủ tịch Hồ Chí Minh','Năm 1990'],
    [1,'Đại hội đại biểu toàn quốc lần thứ VII của Đảng','Tháng 6/1991'],
    [1,'Đại hội đại biểu toàn quốc lần thứ IX của Đảng','Tháng 4/2001'],
    [1,'Đại hội đại biểu toàn quốc lần thứ X của Đảng','Tháng 4/2006'],
    [1,'Đại hội đại biểu toàn quốc lần thứ XI của Đảng','Tháng 1/2011'],
    [1,'Quốc hội thông qua Hiến pháp sửa đổi, bổ sung','Tháng 11/2013'],
    [1,'Đại hội đại biểu toàn quốc lần thứ XIII của Đảng','Tháng 1/2021'],
    [1,'Đại hội đại biểu toàn quốc lần thứ XIV của Đảng','Năm 2026'],
    [1,'Đại hội VI Quốc tế Cộng sản','Năm 1928'],
    [1,'Đại hội đại biểu toàn quốc lần thứ VI của Đảng (khởi xướng đổi mới)','Tháng 12/1986'],
    [1,'Ngày Quốc khánh nước Việt Nam Dân chủ Cộng hòa','2/9/1945'],
    [1,'Chiến dịch Hồ Chí Minh giải phóng miền Nam, thống nhất đất nước','30/4/1975'],
    [1,'Chiến thắng Điện Biên Phủ','7/5/1954'],
    [1,'Đại hội đại biểu toàn quốc lần thứ III của Đảng','Tháng 9/1960'],
    [1,'Đại hội đại biểu toàn quốc lần thứ VIII của Đảng','Tháng 6/1996'],
    // ---------- CHƯƠNG 2 (20 mốc) ----------
    [2,'Nguyễn Tất Thành ra đi tìm đường cứu nước tại bến Nhà Rồng','5/6/1911'],
    [2,'Nguyễn Ái Quốc gửi Bản Yêu sách của nhân dân An Nam tới Hội nghị Vécxây','18/6/1919'],
    [2,'Nguyễn Ái Quốc đọc Sơ thảo Luận cương của Lênin trên báo Nhân Đạo','Tháng 7/1920'],
    [2,'Nguyễn Ái Quốc bỏ phiếu tán thành Quốc tế III tại Đại hội Tua','Tháng 12/1920'],
    [2,'Hội Việt Nam Cách mạng Thanh niên được thành lập tại Quảng Châu','Tháng 6/1925'],
    [2,'Tác phẩm Đường cách mệnh được xuất bản','Năm 1927'],
    [2,'Hội nghị thành lập Đảng Cộng sản Việt Nam','Đầu năm 1930'],
    [2,'Hội nghị Trung ương lâm thời đổi tên Đảng thành Đảng Cộng sản Đông Dương','Tháng 10/1930'],
    [2,'Nguyễn Ái Quốc về nước tại Pác Bó (Cao Bằng)','28/1/1941'],
    [2,'Hội nghị Trung ương 8 do Nguyễn Ái Quốc chủ trì','Tháng 5/1941'],
    [2,'Nguyễn Ái Quốc bị chính quyền Tưởng Giới Thạch bắt giữ ở Quảng Tây','Tháng 8/1942'],
    [2,'Chủ tịch Hồ Chí Minh đọc Tuyên ngôn Độc lập tại Quảng trường Ba Đình','2/9/1945'],
    [2,'Chủ tịch Hồ Chí Minh ra Lời kêu gọi toàn quốc kháng chiến','19/12/1946'],
    [2,'Chiến thắng Điện Biên Phủ','7/5/1954'],
    [2,'Chủ tịch Hồ Chí Minh bắt đầu viết Di chúc','Tháng 5/1965'],
    [2,'Chủ tịch Hồ Chí Minh khẳng định chân lý “Không có gì quý hơn độc lập, tự do”','17/7/1966'],
    [2,'Chủ tịch Hồ Chí Minh qua đời','2/9/1969'],
    [2,'Cách mạng Tháng Tám thành công, nước Việt Nam Dân chủ Cộng hòa ra đời','Tháng 8/1945'],
    [2,'Phong trào chống thuế ở Trung Kỳ','Năm 1908'],
    [2,'Tác phẩm Bản án chế độ thực dân Pháp xuất bản tại Paris','Năm 1925'],
    // ---------- CHƯƠNG 3 (20 mốc) ----------
    [3,'Cách mạng Tháng Mười Nga thắng lợi','Năm 1917'],
    [3,'Quốc tế Cộng sản được thành lập','Tháng 3/1919'],
    [3,'Tổng khởi nghĩa giành chính quyền ở Hà Nội','19/8/1945'],
    [3,'Chính phủ lâm thời nước Việt Nam Dân chủ Cộng hòa được thành lập','28/8/1945'],
    [3,'Tổng tuyển cử bầu Quốc hội khóa I','6/1/1946'],
    [3,'Quốc hội khóa I bầu Hồ Chí Minh làm Chủ tịch Chính phủ liên hiệp kháng chiến','2/3/1946'],
    [3,'Hiệp định Sơ bộ Pháp - Việt được ký kết','6/3/1946'],
    [3,'Hiến pháp đầu tiên của nước Việt Nam Dân chủ Cộng hòa được Quốc hội thông qua','9/11/1946'],
    [3,'Chiến dịch Việt Bắc Thu - Đông thắng lợi','Năm 1947'],
    [3,'Chiến dịch Biên giới Thu - Đông thắng lợi','Năm 1950'],
    [3,'Hiệp định Giơnevơ được ký kết','21/7/1954'],
    [3,'Chiến thắng “Điện Biên Phủ trên không”','Tháng 12/1972'],
    [3,'Hiệp định Paris về chấm dứt chiến tranh, lập lại hòa bình ở Việt Nam được ký kết','27/1/1973'],
    [3,'Tổng tuyển cử bầu Quốc hội chung của cả nước','25/4/1976'],
    [3,'Quốc hội chung quyết định tên nước là Cộng hòa xã hội chủ nghĩa Việt Nam','2/7/1976'],
    [3,'Việt Nam trở thành thành viên Liên hợp quốc','20/9/1977'],
    [3,'Việt Nam trở thành thành viên ASEAN','28/7/1995'],
    [3,'Việt Nam gia nhập Tổ chức Thương mại Thế giới (WTO)','11/1/2007'],
    [3,'Việt Nam đảm nhiệm vai trò Chủ tịch ASEAN','Năm 2010'],
    [3,'Đại hội đồng Liên hợp quốc thông qua Tuyên ngôn Nhân quyền thế giới','10/12/1948'],
    // ---------- CHƯƠNG 4 (20 mốc) ----------
    [4,'Đảng Cộng sản Việt Nam được thành lập','3/2/1930'],
    [4,'Đại hội đại biểu toàn quốc lần thứ I của Đảng','Tháng 3/1935'],
    [4,'Sắc lệnh số 14-SL về Tổng tuyển cử được ký','8/9/1945'],
    [4,'Phiên họp đầu tiên của Chính phủ lâm thời','3/9/1945'],
    [4,'Hồ Chí Minh được bầu làm Chủ tịch Đảng Lao động Việt Nam','Tháng 2/1951'],
    [4,'Hiến pháp năm 1959 được Quốc hội thông qua','Năm 1959'],
    [4,'Hiến pháp năm 1980 được Quốc hội thông qua','Năm 1980'],
    [4,'Hiến pháp năm 1992 được Quốc hội thông qua','Năm 1992'],
    [4,'Luật Khiếu nại, tố cáo được Quốc hội thông qua','Năm 1998'],
    [4,'Luật Mặt trận Tổ quốc Việt Nam được Quốc hội thông qua','Năm 1999'],
    [4,'Luật Tổ chức Chính phủ được Quốc hội thông qua','Năm 2001'],
    [4,'Luật Tổ chức Viện kiểm sát nhân dân được Quốc hội thông qua','Năm 2002'],
    [4,'Luật Phòng, chống tham nhũng đầu tiên được Quốc hội thông qua','Năm 2005'],
    [4,'Đề án 30 về đơn giản hóa thủ tục hành chính được triển khai','Năm 2007'],
    [4,'Luật Cán bộ, công chức được Quốc hội thông qua','Năm 2008'],
    [4,'Luật Thực hành tiết kiệm, chống lãng phí được Quốc hội thông qua','Năm 2013'],
    [4,'Luật Tổ chức Tòa án nhân dân được Quốc hội thông qua','Năm 2014'],
    [4,'Luật Tổ chức chính quyền địa phương được Quốc hội thông qua','Năm 2015'],
    [4,'Hội nghị Trung ương 4 khóa XII ban hành Nghị quyết về xây dựng, chỉnh đốn Đảng','Tháng 10/2016'],
    [4,'Luật Phòng, chống tham nhũng (sửa đổi) được Quốc hội thông qua','Năm 2018'],
  ];

  // CLOZE: [chương, câu có ___, đáp án, [3 đáp án nhiễu], nguồn] -> 1 câu/mục
  const CLOZE = [
    // ---------- CHƯƠNG 1 (15 câu) ----------
    [1,'Tư tưởng Hồ Chí Minh là kết quả của sự vận dụng và phát triển ___ chủ nghĩa Mác - Lênin vào điều kiện cụ thể của nước ta','sáng tạo',['nguyên bản','giáo điều','máy móc'],'khái niệm Tư tưởng Hồ Chí Minh (Đại hội XI)'],
    [1,'Tư tưởng Hồ Chí Minh là hệ thống quan điểm toàn diện và ___ về những vấn đề cơ bản của cách mạng Việt Nam','sâu sắc',['giản đơn','ngắn gọn','hời hợt'],'khái niệm Tư tưởng Hồ Chí Minh'],
    [1,'Tư tưởng Hồ Chí Minh là tài sản tinh thần vô cùng to lớn và quý giá của Đảng và dân tộc ta, mãi mãi ___ cho sự nghiệp cách mạng của nhân dân ta giành thắng lợi','soi đường',['che chắn','thay thế','điều khiển'],'Văn kiện Đại hội XI'],
    [1,'Chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh là ___ tư tưởng và kim chỉ nam cho hành động của Đảng','nền tảng',['phương tiện','công cụ','động lực'],'Văn kiện Đại hội VII'],
    [1,'Có kinh nghiệm mà không có lý luận, cũng như một mắt sáng, một mắt ___','mờ',['đau','nhắm','kém'],'Hồ Chí Minh'],
    [1,'Lý luận như cái ___ cho hành động','kim chỉ nam',['bánh lái','ngọn đèn','tấm bản đồ'],'Hồ Chí Minh'],
    [1,'Nếu xem hàng ngàn quyển lý luận mà không đem ra thực hành thì cũng như một cái hòm ___','đựng sách',['chứa vàng','đầy của','đựng bạc'],'Hồ Chí Minh'],
    [1,'Hồ Chí Minh: Toàn tập gồm ___ tập','15',['10','12','20'],'NXB Chính trị quốc gia Sự thật'],
    [1,'Phương pháp luận của việc nghiên cứu Tư tưởng Hồ Chí Minh là chủ nghĩa duy vật ___ và chủ nghĩa duy vật lịch sử','biện chứng',['siêu hình','thực dụng','duy tâm'],'Giáo trình'],
    [1,'Dĩ bất biến ứng ___','vạn biến',['càn khôn','vô thường','nhất quán'],'Hồ Chí Minh'],
    [1,'Cương lĩnh chính trị đầu tiên của Đảng được thông qua tại Hội nghị thành lập Đảng vào ___ năm 1930','đầu',['giữa','cuối','tháng 10'],'Giáo trình'],
    [1,'Đại hội VII (1991) khẳng định: lấy chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh làm nền tảng tư tưởng, ___ cho hành động','kim chỉ nam',['ngọn đuốc','la bàn','ánh sáng'],'Văn kiện Đại hội VII'],
    [1,'Theo Hồ Chí Minh, “không có lý luận thì lúng túng như nhắm mắt mà ___”','đi',['chạy','ngủ','đứng'],'Hồ Chí Minh'],
    [1,'Đại hội XI (2011) đưa ra định nghĩa ___ về Tư tưởng Hồ Chí Minh','chuẩn mực',['sơ khai','đầu tiên','tạm thời'],'Văn kiện Đại hội XI'],
    [1,'Việc nghiên cứu Tư tưởng Hồ Chí Minh phải gắn lý luận với ___','thực tiễn',['cảm xúc','truyền thống','danh tiếng'],'Giáo trình'],
    // ---------- CHƯƠNG 2 (15 câu) ----------
    [2,'Sau khi Pháp xâm lược, xã hội Việt Nam trở thành xã hội ___ và phong kiến','thuộc địa',['tư bản','dân chủ','công nghiệp'],'Giáo trình'],
    [2,'Mâu thuẫn cơ bản và chủ yếu nhất trong xã hội Việt Nam thuộc địa là mâu thuẫn ___','dân tộc',['giai cấp','tôn giáo','vùng miền'],'Giáo trình'],
    [2,'Chủ nghĩa yêu nước là giá trị truyền thống được xem là “sợi chỉ đỏ” ___ lịch sử dân tộc','xuyên suốt',['chấm dứt','bên lề','thoáng qua'],'Giáo trình'],
    [2,'Hồ Chí Minh ví chủ nghĩa tư bản đế quốc như con ___ có hai vòi','đỉa',['rắn','bạch tuộc','rết'],'Giáo trình'],
    [2,'Muốn cứu nước và giải phóng dân tộc không có con đường nào khác con đường cách mạng ___','vô sản',['tư sản','phong kiến','cải lương'],'Đường cách mệnh'],
    [2,'Cách mệnh là việc chung cả ___ chứ không phải việc một hai người','dân chúng',['công chức','trí thức','quan lại'],'Đường cách mệnh'],
    [2,'Nguyễn Ái Quốc đã bỏ phiếu tán thành Quốc tế III và tham gia sáng lập Đảng Cộng sản Pháp tại Đại hội ___','Tua',['Vécxây','Quảng Châu','Mátxcơva'],'Giáo trình'],
    [2,'Sau đúng ___ năm bôn ba tìm đường cứu nước, Nguyễn Ái Quốc về nước tại Pác Bó','30',['20','25','35'],'Giáo trình'],
    [2,'Hội nghị Trung ương 8 (5/1941) đặt nhiệm vụ ___ dân tộc lên hàng đầu','giải phóng',['cải cách ruộng đất','công nghiệp hóa','hiện đại hóa'],'Giáo trình'],
    [2,'Lời kêu gọi toàn quốc kháng chiến (19/12/1946) nêu đường lối toàn dân, toàn diện, ___ và tự lực cánh sinh','trường kỳ',['nhanh chóng','ngắn ngày','tức thời'],'Lời kêu gọi toàn quốc kháng chiến'],
    [2,'Chủ tịch Hồ Chí Minh khẳng định: “Không có gì quý hơn độc lập, ___”','tự do',['hòa bình','cơm no','áo ấm'],'Lời kêu gọi (17/7/1966)'],
    [2,'Tư tưởng Hồ Chí Minh được hình thành và phát triển qua ___ thời kỳ lớn','năm',['ba','bốn','sáu'],'Giáo trình'],
    [2,'Tác phẩm Đường cách mệnh được xuất bản năm ___','1927',['1925','1930','1945'],'Giáo trình'],
    [2,'Theo Nguyễn Ái Quốc, Cách mạng tư sản Mỹ và Pháp là những cuộc cách mạng “___ đến nơi”','chưa',['đã','sắp','không'],'Đường cách mệnh'],
    [2,'Giai cấp ___ Việt Nam ra đời từ các cuộc khai thác thuộc địa của Pháp, sớm trở thành lực lượng tiên phong','công nhân',['tư sản','địa chủ','nông dân'],'Giáo trình'],
    // ---------- CHƯƠNG 3 (15 câu) ----------
    [3,'Theo Hồ Chí Minh, độc lập, tự do là quyền ___ của tất cả các dân tộc trên thế giới','thiêng liêng, bất khả xâm phạm',['tạm thời','do nước lớn ban phát','hình thức'],'Giáo trình'],
    [3,'Nếu nước độc lập mà dân không hưởng hạnh phúc, tự do thì độc lập ấy chẳng có ___ gì','nghĩa lý',['giá trị kinh tế','tác dụng quân sự','ý nghĩa ngoại giao'],'Hồ Chí Minh'],
    [3,'“Nước Việt Nam là một, dân tộc Việt Nam là một. Sông có thể cạn, núi có thể mòn, song ___ đó không bao giờ thay đổi”','chân lý',['lời thề','khẩu hiệu','truyền thuyết'],'Hồ Chí Minh'],
    [3,'Theo Hồ Chí Minh, cách mạng giải phóng dân tộc cần được tiến hành chủ động, ___','sáng tạo',['thụ động','chờ đợi','phụ thuộc'],'Giáo trình'],
    [3,'Cách mạng giải phóng dân tộc phải sử dụng phương pháp ___ cách mạng của quần chúng','bạo lực',['giáo dục','thương lượng','ngoại giao'],'Giáo trình'],
    [3,'Xã hội xã hội chủ nghĩa là xã hội do ___ làm chủ','dân',['quan chức','quý tộc','tư bản'],'Giáo trình'],
    [3,'Mục tiêu cao nhất của chủ nghĩa xã hội là không ngừng nâng cao đời sống ___ và tinh thần của nhân dân','vật chất',['chính trị','tôn giáo','quân sự'],'Giáo trình'],
    [3,'Hồ Chí Minh nói: “Nói một cách tóm tắt, mộc mạc, chủ nghĩa xã hội trước hết nhằm làm cho nhân dân lao động thoát nạn ___”','bần cùng',['mù chữ','bệnh tật','chiến tranh'],'Hồ Chí Minh'],
    [3,'Đặc điểm lớn nhất của thời kỳ quá độ lên CNXH ở Việt Nam là từ một nước nông nghiệp ___ tiến thẳng lên CNXH','lạc hậu',['hiện đại','công nghiệp','giàu có'],'Giáo trình'],
    [3,'Thời kỳ quá độ lên CNXH ở Việt Nam là thời kỳ ___, khó khăn, gian khổ và phức tạp','lâu dài',['ngắn ngủi','dễ dàng','đơn giản'],'Giáo trình'],
    [3,'Phương châm “đi bước nào ___ bước ấy” thể hiện sự thận trọng, không nóng vội trong thời kỳ quá độ','vững chắc',['nhanh','đẹp','xa'],'Giáo trình'],
    [3,'Trong xây dựng chủ nghĩa xã hội phải “xây đi đôi với ___”','chống',['chờ','giữ','nhìn'],'Giáo trình'],
    [3,'Động lực quyết định nhất để xây dựng chủ nghĩa xã hội là nội lực, trực tiếp là động lực ___','con người',['vốn','tài nguyên','công nghệ'],'Giáo trình'],
    [3,'Chủ nghĩa ___ là kẻ thù nguy hiểm của chủ nghĩa xã hội','cá nhân',['tập thể','yêu nước','quốc tế'],'Giáo trình'],
    [3,'Cán bộ trong xây dựng kinh tế phải thực hành tiết kiệm, chống ___ và lãng phí','tham ô',['chăm chỉ','cần cù','sáng tạo'],'Giáo trình'],
  ];

  // STATEMENTS: [chương, nhận định, 1=đúng/0=sai, giải thích] -> 1 câu/mục
  const STATEMENTS = [
    // ---------- CHƯƠNG 1 (15 nhận định: 8 đúng, 7 sai) ----------
    [1,'Đại hội XI (2011) là đại hội đưa ra định nghĩa chuẩn mực, toàn diện nhất về Tư tưởng Hồ Chí Minh.',1,'Đại hội XI (2011) đưa ra định nghĩa chuẩn mực về Tư tưởng Hồ Chí Minh.'],
    [1,'Tư tưởng Hồ Chí Minh là kết quả của sự vận dụng và phát triển sáng tạo chủ nghĩa Mác - Lênin.',1,'Đây là nội dung trong khái niệm Tư tưởng Hồ Chí Minh tại Đại hội XI.'],
    [1,'Chủ nghĩa Mác - Lênin giữ vai trò quyết định bản chất khoa học và cách mạng của Tư tưởng Hồ Chí Minh.',1,'Chủ nghĩa Mác - Lênin là cơ sở lý luận quyết định bản chất tư tưởng Người.'],
    [1,'Đại hội VII (1991) khẳng định lấy chủ nghĩa Mác - Lênin và tư tưởng Hồ Chí Minh làm nền tảng tư tưởng, kim chỉ nam cho hành động.',1,'Đây là cột mốc quan trọng của Đại hội VII (1991).'],
    [1,'Cơ sở phương pháp luận của việc nghiên cứu Tư tưởng Hồ Chí Minh là chủ nghĩa duy vật biện chứng và chủ nghĩa duy vật lịch sử.',1,'Đúng theo nội dung giáo trình.'],
    [1,'Nguyên tắc thống nhất lý luận và thực tiễn đòi hỏi lý luận phải được kiểm nghiệm qua thực tiễn.',1,'Thực tiễn là tiêu chuẩn kiểm nghiệm lý luận.'],
    [1,'Mục tiêu cuối cùng của cách mạng theo Tư tưởng Hồ Chí Minh là giải phóng con người.',1,'Giải phóng dân tộc, giai cấp, xã hội và cuối cùng là giải phóng con người.'],
    [1,'Học tập môn Tư tưởng Hồ Chí Minh góp phần nâng cao năng lực tư duy lý luận cho sinh viên.',1,'Đây là ý nghĩa đầu tiên của môn học.'],
    [1,'Tư tưởng Hồ Chí Minh được Đảng ta chính thức khẳng định là nền tảng tư tưởng lần đầu tiên tại Đại hội VI (1986).',0,'Sự khẳng định chính thức lần đầu tại Đại hội VII (1991), không phải Đại hội VI.'],
    [1,'Cương lĩnh chính trị đầu tiên của Đảng được thông qua tại Đại hội đại biểu toàn quốc lần thứ II (1951).',0,'Cương lĩnh chính trị đầu tiên được thông qua tại Hội nghị thành lập Đảng đầu năm 1930.'],
    [1,'Đại hội IV (1976) là đại hội đưa ra định nghĩa chuẩn mực về Tư tưởng Hồ Chí Minh.',0,'Đại hội XI (2011) mới đưa ra định nghĩa chuẩn mực; Đại hội IV đánh giá công lao của Người.'],
    [1,'Theo Hồ Chí Minh, có kinh nghiệm mà không có lý luận cũng như “một cái hòm đựng sách”.',0,'Người ví “một mắt sáng, một mắt mờ”; “hòm đựng sách” là để phê phán lý luận suông.'],
    [1,'Nguyên tắc thống nhất tính đảng và tính khoa học cho phép hy sinh tính khách quan vì mục tiêu tuyên truyền.',0,'Nguyên tắc này đòi hỏi bảo đảm cả lập trường giai cấp công nhân lẫn tính khách quan khoa học.'],
    [1,'Bộ Hồ Chí Minh: Toàn tập gồm 10 tập.',0,'Bộ Toàn tập gồm 15 tập.'],
    [1,'Quan điểm toàn diện và hệ thống yêu cầu tách rời từng yếu tố để nghiên cứu độc lập.',0,'Phải đặt từng yếu tố trong chỉnh thể hệ thống, không tách rời.'],
    // ---------- CHƯƠNG 2 (15 nhận định: 8 đúng, 7 sai) ----------
    [2,'Cương lĩnh chính trị đầu tiên của Đảng (1930) đánh dấu sự hình thành cơ bản tư tưởng Hồ Chí Minh về cách mạng Việt Nam.',1,'Đúng theo giáo trình.'],
    [2,'Nguyễn Ái Quốc đọc Sơ thảo Luận cương của Lênin vào tháng 7/1920.',1,'Đăng trên báo Nhân Đạo tháng 7/1920.'],
    [2,'Thời kỳ 1911 - 1920 là thời kỳ hình thành tư tưởng cứu nước theo con đường cách mạng vô sản.',1,'Đúng theo giáo trình.'],
    [2,'Hội nghị Trung ương 8 (5/1941) quyết định đặt nhiệm vụ giải phóng dân tộc lên hàng đầu.',1,'Tạm gác khẩu hiệu cách mạng ruộng đất.'],
    [2,'Chủ nghĩa Mác - Lênin giữ vai trò quyết định bản chất cách mạng, khoa học của tư tưởng Hồ Chí Minh.',1,'Đây là tiền đề lý luận quan trọng nhất.'],
    [2,'Nhân tố chủ quan là một trong những nhân tố quyết định sự hình thành tư tưởng Hồ Chí Minh.',1,'Phẩm chất cá nhân, tư duy độc lập sáng tạo...'],
    [2,'Nguyễn Ái Quốc về nước tại Pác Bó (Cao Bằng) ngày 28/1/1941.',1,'Sau 30 năm bôn ba.'],
    [2,'Tác phẩm “Đường cách mệnh” xuất bản năm 1927.',1,'Tập hợp bài giảng ở Quảng Châu.'],
    [2,'Nguyễn Tất Thành ra đi tìm đường cứu nước vào ngày 19/5/1890.',0,'Ngày 5/6/1911; 19/5/1890 là ngày sinh của Người.'],
    [2,'Hội Việt Nam Cách mạng Thanh niên được thành lập năm 1930.',0,'Thành lập tháng 6/1925 tại Quảng Châu.'],
    [2,'Thời kỳ 1920 - 1930 là thời kỳ tư tưởng Hồ Chí Minh tiếp tục phát triển trong kháng chiến chống Mỹ.',0,'Đây là thời kỳ hình thành những nội dung cơ bản của tư tưởng về cách mạng Việt Nam.'],
    [2,'Hội nghị Trung ương 8 (5/1941) chủ trương tạm gác nhiệm vụ giải phóng dân tộc để tập trung cách mạng ruộng đất.',0,'Ngược lại: đặt giải phóng dân tộc lên hàng đầu, tạm gác cách mạng ruộng đất.'],
    [2,'Theo Hồ Chí Minh, chủ nghĩa Mác - Lênin chỉ phù hợp với châu Âu, không dùng được ở phương Đông.',0,'Người vận dụng sáng tạo chủ nghĩa Mác - Lênin vào Việt Nam.'],
    [2,'Di chúc của Chủ tịch Hồ Chí Minh được viết hoàn chỉnh trong một lần duy nhất năm 1969.',0,'Người bắt đầu viết tháng 5/1965 và bổ sung đến năm 1969.'],
    [2,'Nguyễn Ái Quốc gửi Bản Yêu sách gồm 8 điểm tới Hội nghị Vécxây năm 1920.',0,'Gửi ngày 18/6/1919.'],
    // ---------- CHƯƠNG 3 (15 nhận định: 8 đúng, 7 sai) ----------
    [3,'Độc lập dân tộc là cơ sở, tiền đề để tiến lên chủ nghĩa xã hội.',1,'Không có độc lập dân tộc thì không thể xây dựng chủ nghĩa xã hội.'],
    [3,'Chủ nghĩa xã hội là điều kiện bảo đảm cho nền độc lập dân tộc vững chắc.',1,'CNXH giúp đất nước giàu mạnh, nhân dân ấm no, đủ sức bảo vệ độc lập.'],
    [3,'Cách mạng giải phóng dân tộc muốn thắng lợi phải đi theo con đường cách mạng vô sản.',1,'Đây là kết luận của Hồ Chí Minh.'],
    [3,'Hồ Chí Minh khẳng định cách mạng thuộc địa có thể giành thắng lợi trước cách mạng ở chính quốc.',1,'Luận điểm sáng tạo bổ sung vào chủ nghĩa Mác - Lênin.'],
    [3,'Thời kỳ quá độ lên CNXH ở Việt Nam là thời kỳ lâu dài, khó khăn, gian khổ và phức tạp.',1,'Phải cải biến sâu sắc xã hội cũ về mọi mặt.'],
    [3,'Mục tiêu cao nhất của chủ nghĩa xã hội là không ngừng nâng cao đời sống vật chất và tinh thần của nhân dân.',1,'Đây là mục tiêu xuyên suốt.'],
    [3,'Bạo lực cách mạng theo Hồ Chí Minh là bạo lực của quần chúng, kết hợp đấu tranh chính trị và vũ trang.',1,'Chống lại bạo lực phản cách mạng bằng bạo lực cách mạng.'],
    [3,'Đặc điểm lớn nhất của thời kỳ quá độ ở Việt Nam là từ một nước nông nghiệp lạc hậu tiến thẳng lên chủ nghĩa xã hội.',1,'Không kinh qua giai đoạn phát triển tư bản chủ nghĩa.'],
    [3,'Theo Hồ Chí Minh, độc lập dân tộc chỉ cần được thực hiện trên lĩnh vực chính trị.',0,'Độc lập phải thật sự, hoàn toàn và triệt để trên tất cả các lĩnh vực.'],
    [3,'Hồ Chí Minh khẳng định cách mạng thuộc địa phải chờ cách mạng ở chính quốc thắng lợi trước rồi mới tiến hành.',0,'Cách mạng thuộc địa có thể chủ động, sáng tạo và thắng lợi trước.'],
    [3,'Theo Hồ Chí Minh, động lực quan trọng nhất để xây dựng CNXH là nguồn vốn vay nước ngoài.',0,'Động lực quyết định là nội lực, trực tiếp là động lực con người.'],
    [3,'Thời kỳ quá độ lên CNXH ở Việt Nam có tính chất ngắn gọn và dễ dàng.',0,'Lâu dài, khó khăn, gian khổ và phức tạp.'],
    [3,'Hồ Chí Minh chủ trương làm ồ ạt, nóng vội để nhanh chóng tiến lên chủ nghĩa xã hội.',0,'Người chủ trương tiến dần từng bước vững chắc, không nóng vội chủ quan.'],
    [3,'Theo Hồ Chí Minh, chủ nghĩa cá nhân là động lực của chủ nghĩa xã hội.',0,'Chủ nghĩa cá nhân là kẻ thù nguy hiểm, là trở lực của CNXH.'],
    [3,'Hồ Chí Minh cho rằng cách mạng giải phóng dân tộc chỉ do giai cấp công nhân thực hiện.',0,'Lực lượng là toàn dân tộc, nền tảng là liên minh công - nông.'],
  ];

  // QUICK: [chương, câu hỏi, A, B, C, D, đáp án, giải thích] -> 1 câu/mục
  const QUICK = [
    // ---------- CHƯƠNG 1 (10 câu) ----------
    [1,'Theo Đại hội XI, Tư tưởng Hồ Chí Minh là một hệ thống quan điểm toàn diện và sâu sắc về vấn đề gì?','Những vấn đề cơ bản của cách mạng Việt Nam','Toàn bộ lịch sử dân tộc Việt Nam','Kinh nghiệm xây dựng chủ nghĩa xã hội ở châu Âu','Các vấn đề văn hóa phương Đông','A','Là hệ thống quan điểm về những vấn đề cơ bản của cách mạng Việt Nam.'],
    [1,'Theo Đại hội XI, Tư tưởng Hồ Chí Minh “mãi mãi soi đường cho...” điều gì?','Sự nghiệp cách mạng của nhân dân ta giành thắng lợi','Công cuộc đổi mới của các nước xã hội chủ nghĩa','Sự nghiệp giáo dục của thế hệ trẻ','Phong trào giải phóng dân tộc ở châu Phi','A','Khẳng định giá trị bền vững, soi đường của Tư tưởng Hồ Chí Minh.'],
    [1,'Sinh viên A cho rằng chỉ cần học thuộc lòng khái niệm Tư tưởng Hồ Chí Minh là đủ. Cách học nào phù hợp với ý nghĩa môn học hơn?','Gắn lý luận với thực tiễn, rèn luyện tư duy phản biện và phẩm chất đạo đức','Chỉ ghi nhớ để đối phó kỳ thi','Không cần liên hệ thực tế','Chỉ đọc giáo trình một lần','A','Môn học hướng tới năng lực vận dụng và rèn luyện toàn diện.'],
    [1,'Khi đánh giá một luận điểm của Hồ Chí Minh, người nghiên cứu cần tránh sai lầm nào?','Lấy tiêu chuẩn hiện nay áp đặt máy móc cho bối cảnh lịch sử quá khứ','Đặt luận điểm vào bối cảnh lịch sử cụ thể','Xem xét trong mối liên hệ toàn diện','Kế thừa có chọn lọc và phát triển sáng tạo','A','Trái với quan điểm lịch sử - cụ thể.'],
    [1,'“Nền tảng tư tưởng” của Đảng được hiểu là gì?','Hệ thống lý luận định hướng nhận thức và hành động của Đảng','Tên gọi của một cơ quan nghiên cứu','Quy định về tổ chức bộ máy','Ngân sách hoạt động tư tưởng','A','Nền tảng tư tưởng là cơ sở lý luận của đường lối, chủ trương.'],
    [1,'Nội dung nào KHÔNG thuộc đối tượng nghiên cứu của môn Tư tưởng Hồ Chí Minh?','Toàn bộ lịch sử phong trào công nhân thế giới','Hệ thống quan điểm của Hồ Chí Minh trong di sản của Người','Quá trình vận động của hệ thống quan điểm ấy trong thực tiễn','Sự thể hiện tư tưởng của Người trong đời sống hằng ngày','A','Môn học nghiên cứu hệ thống quan điểm của Hồ Chí Minh và quá trình vận động của nó.'],
    [1,'Việc nghiên cứu Tư tưởng Hồ Chí Minh phải kết hợp phương pháp lôgíc với phương pháp nào?','Phương pháp lịch sử','Phương pháp thực nghiệm','Phương pháp thống kê','Phương pháp mô hình hóa','A','Hai phương pháp này bổ trợ cho nhau.'],
    [1,'Nội dung nào là ý nghĩa của việc học tập môn Tư tưởng Hồ Chí Minh đối với sinh viên?','Bồi dưỡng phẩm chất đạo đức cách mạng, rèn luyện bản lĩnh chính trị','Bảo đảm đầu ra ngoại ngữ','Thay thế các học phần chuyên ngành','Miễn trừ kiểm tra cuối kỳ','A','Góp phần rèn luyện đạo đức, phẩm chất, bản lĩnh chính trị.'],
    [1,'Theo giáo trình, “tính đảng” trong nghiên cứu Tư tưởng Hồ Chí Minh gắn với lập trường của giai cấp nào?','Giai cấp công nhân','Giai cấp tư sản','Giai cấp địa chủ','Tầng lớp tiểu tư sản','A','Đứng vững trên lập trường giai cấp công nhân và quan điểm Mác - Lênin.'],
    [1,'“Tư tưởng Hồ Chí Minh là kết quả của sự vận dụng và phát triển sáng tạo chủ nghĩa Mác - Lênin vào điều kiện cụ thể của nước ta” nói về điều gì?','Nguồn gốc, bản chất của Tư tưởng Hồ Chí Minh','Tên gọi của môn học','Phương pháp giảng dạy môn học','Lịch sử hình thành Hồ Chí Minh học','A','Đây là một nội dung trong khái niệm Tư tưởng Hồ Chí Minh.'],
    // ---------- CHƯƠNG 2 (10 câu) ----------
    [2,'Nguyễn Tất Thành lấy tên gọi nào khi hoạt động ở nước ngoài và gửi Bản Yêu sách tới Hội nghị Vécxây?','Nguyễn Ái Quốc','Hồ Chí Minh','Văn Ba','Lý Thụy','A','Từ năm 1919 Người dùng tên Nguyễn Ái Quốc.'],
    [2,'Hồ Chí Minh sinh ngày tháng năm nào và tại đâu?','19/5/1890, tại Kim Liên, Nam Đàn, Nghệ An','2/9/1945, tại Hà Nội','5/6/1911, tại Sài Gòn','19/5/1890, tại Huế','A','Người sinh ngày 19/5/1890 tại làng Kim Liên, huyện Nam Đàn, tỉnh Nghệ An.'],
    [2,'Tên khai sinh của Hồ Chí Minh là gì?','Nguyễn Sinh Cung','Nguyễn Tất Thành','Nguyễn Ái Quốc','Lý Thụy','A','Nguyễn Sinh Cung là tên khai sinh; Nguyễn Tất Thành là tên dùng khi dạy học ở trường Dục Thanh.'],
    [2,'Nguyễn Tất Thành từng dạy học tại ngôi trường nào trước khi ra đi tìm đường cứu nước?','Trường Dục Thanh (Phan Thiết)','Trường Quốc học Huế','Trường Đông Kinh nghĩa thục','Trường Bưởi (Hà Nội)','A','Người dạy học tại trường Dục Thanh (Phan Thiết) năm 1910.'],
    [2,'Hồ Chí Minh từng theo học ngôi trường nào tại Huế?','Trường Quốc học Huế','Trường Bưởi','Trường Dục Thanh','Trường Chasseloup-Laubat','A','Người từng học tại Trường Quốc học Huế.'],
    [2,'Vì sao Nguyễn Tất Thành chọn sang Pháp trước tiên khi ra đi tìm đường cứu nước?','Vì muốn tìm hiểu bản chất thật sự của “tự do, bình đẳng, bác ái” và kẻ đang cai trị dân tộc mình','Vì được Chính phủ Pháp mời sang học','Vì gia đình định cư ở Pháp','Vì có sẵn tàu buôn của gia đình','A','Người muốn “xem nước Pháp và các nước khác” rồi trở về giúp đồng bào.'],
    [2,'“Lời kêu gọi toàn quốc kháng chiến” được Chủ tịch Hồ Chí Minh viết vào thời điểm nào?','Đêm 19/12/1946','Đêm 2/9/1945','Đêm 7/5/1954','Đêm 30/4/1975','A','Đêm 19/12/1946, tại Hà Nội.'],
    [2,'Hội nghị Trung ương 8 (5/1941) đã thành lập tổ chức nào?','Mặt trận Việt Minh','Hội Việt Nam Cách mạng Thanh niên','Mặt trận Liên Việt','Hội Phản đế đồng minh','A','Mặt trận Việt Nam Độc lập Đồng minh (Việt Minh).'],
    [2,'Sự kiện nào đánh dấu thắng lợi kết thúc cuộc kháng chiến chống thực dân Pháp (1946 - 1954)?','Chiến thắng Điện Biên Phủ và Hiệp định Giơnevơ năm 1954','Cách mạng Tháng Tám năm 1945','Chiến dịch Hồ Chí Minh năm 1975','Hội nghị Trung ương 8 năm 1941','A','Chiến thắng Điện Biên Phủ (7/5/1954) và Hiệp định Giơnevơ kết thúc kháng chiến chống Pháp.'],
    [2,'Câu nói nào của Hồ Chí Minh thể hiện rõ nhất tinh thần “đem sức ta mà tự giải phóng cho ta”?','“Cách mệnh là việc chung cả dân chúng chứ không phải việc một hai người”','“Không có gì quý hơn độc lập, tự do”','“Dĩ bất biến ứng vạn biến”','“Cần, kiệm, liêm, chính”','A','Khẳng định vai trò của toàn dân trong sự nghiệp cách mạng.'],
    // ---------- CHƯƠNG 3 (10 câu) ----------
    [3,'Vì sao Hồ Chí Minh gọi chủ nghĩa đế quốc là “con đỉa hai vòi”?','Vì nó hút máu nhân dân thuộc địa và giai cấp vô sản chính quốc','Vì nó có hai quân đội','Vì nó dùng hai thứ tiếng','Vì nó chiếm hai châu lục','A','Một vòi bám vào giai cấp vô sản chính quốc, một vòi bám vào nhân dân thuộc địa.'],
    [3,'Trong tác phẩm nào Hồ Chí Minh khẳng định “Muốn cứu nước và giải phóng dân tộc không có con đường nào khác con đường cách mạng vô sản”?','Đường cách mệnh','Bản án chế độ thực dân Pháp','Nhật ký trong tù','Di chúc','A','Trong tác phẩm Đường cách mệnh (1927).'],
    [3,'Nền kinh tế xã hội chủ nghĩa theo Hồ Chí Minh dựa trên chế độ sở hữu nào là chủ yếu?','Công hữu về tư liệu sản xuất chủ yếu','Tư hữu về tư liệu sản xuất','Sở hữu hoàn toàn của nước ngoài','Sở hữu của tầng lớp quý tộc','A','Chế độ công hữu về tư liệu sản xuất chủ yếu.'],
    [3,'Theo Hồ Chí Minh, xã hội xã hội chủ nghĩa là xã hội do ai làm chủ?','Nhân dân','Giai cấp tư sản','Tầng lớp quý tộc','Bộ máy quan liêu','A','Xã hội do dân làm chủ.'],
    [3,'Vì sao Hồ Chí Minh chủ trương “xây đi đôi với chống” trong thời kỳ quá độ?','Vì xây dựng CNXH đồng thời phải đấu tranh chống các yếu tố tiêu cực, lạc hậu','Vì muốn phá bỏ mọi thành tựu cũ','Vì không cần xây dựng nhân tố mới','Vì muốn hạn chế hợp tác quốc tế','A','Xây dựng nhân tố mới gắn với chống yếu tố tiêu cực, lạc hậu.'],
    [3,'Theo Hồ Chí Minh, phải làm gì để giữ vững độc lập, tự chủ trong xây dựng CNXH?','Tự lực cánh sinh, dựa vào sức mình là chính','Trông chờ hoàn toàn vào viện trợ','Từ chối mọi hợp tác quốc tế','Thỏa hiệp về chủ quyền','A','Tự lực cánh sinh, dựa vào sức mình là chính.'],
    [3,'“Sông có thể cạn, núi có thể mòn, song chân lý đó không bao giờ thay đổi” — “chân lý đó” là gì?','Nước Việt Nam là một, dân tộc Việt Nam là một','Nước Việt Nam sẽ giàu mạnh nhất châu Á','Mọi người đều có ruộng cày','Cách mạng sẽ thắng lợi trong một tháng','A','Chân lý về sự thống nhất, toàn vẹn của đất nước.'],
    [3,'Theo Hồ Chí Minh, trong chủ nghĩa xã hội “ai cũng có...” gì?','Cơm ăn, áo mặc, ai cũng được học hành','Xe hơi, nhà lầu, ai cũng có tiền','Ruộng đất, nhà máy, ai cũng làm chủ riêng','Quyền lực, chức tước, ai cũng làm quan','A','Mục tiêu giản dị, thiết thực của chủ nghĩa xã hội.'],
    [3,'Việc Hồ Chí Minh yêu cầu kiên quyết trừng trị tham ô thể hiện điều gì?','Tinh thần thượng tôn pháp luật và quyết tâm bảo vệ thành quả cách mạng','Sự bao che nội bộ','Sự nương nhẹ với cán bộ cấp cao','Sự thờ ơ với tài sản công','A','Không có vùng cấm, kiên quyết giữ kỷ cương.'],
    [3,'Hồ Chí Minh đánh giá thời kỳ quá độ lên CNXH ở Việt Nam là “một cuộc cách mạng...” gì?','“Khó khăn và phức tạp, lâu dài và gian khổ”','“Dễ dàng và ngắn gọn”','“Không cần đấu tranh”','“Chỉ trong vài năm”','A','Người ví đó là “cuộc cách mạng khó khăn và phức tạp, lâu dài và gian khổ”.'],
  ];
  const $=i=>document.getElementById(i),esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const load=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d}catch(e){return d}},save=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const shuf=a=>{a=[...a];for(let i=a.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[a[i],a[j]]=[a[j],a[i]]}return a};
const CH=[1,2,3,4,5,6],BANK={};CH.forEach(c=>BANK[c]=[]);
const add=(c,q,right,wrong,e)=>BANK[c].push({c,q,o:[right,...wrong],e});
CH.forEach(c=>(CORE_Q[c]||[]).forEach(r=>{const o=r.slice(1,5),k='ABCD'.indexOf(r[5]);add(c,r[0],o[k],o.filter((_,i)=>i!==k),r[6])}));
// Sinh 2 chiều từ các cặp và mốc thời gian
function pairQs(list,f,g){list.forEach(p=>{const c=p[0],[a,b]=p.slice(-2);[[1,f,a,b],[0,g,b,a]].forEach(([fw,t,key,ans])=>{const i=fw?p.length-1:p.length-2;const pool=[...new Set(list.filter(x=>x!==p&&x[0]===c&&(p.length<4||x[1]===p[1])).map(x=>x[fw?x.length-1:x.length-2]))].filter(v=>v!==ans);add(c,t(key),ans,shuf(pool).slice(0,3),a+' — '+b)})})}
pairQs(PAIRS,a=>'Nội dung nào tương ứng với: “'+a+'”?',b=>'Mô tả sau ứng với đối tượng nào: “'+b+'”?');
pairQs(TIMELINE,a=>'Mốc thời gian của sự kiện: “'+a+'”?',b=>'Sự kiện nào gắn với mốc “'+b+'”?');
CLOZE.forEach(r=>add(r[0],'Điền vào chỗ trống: '+r[1],r[2],r[3],'Nguồn: '+r[4]));
STATEMENTS.forEach(r=>add(r[0],'Đúng hay sai: '+r[1],r[2]?'Đúng':'Sai',[r[2]?'Sai':'Đúng'],r[3]));
QUICK.forEach(r=>add(r[0],r[1],r[2],r.slice(3,6),r[7]));
const TOTAL=CH.reduce((s,c)=>s+BANK[c].length,0);
const nSets=c=>Math.ceil(BANK[c].length/10),nStage=c=>Math.min(5,nSets(c));
const stageSets=(c,s)=>{const n=nSets(c),k=nStage(c);return [...Array(n).keys()].slice(Math.floor(s*n/k),Math.floor((s+1)*n/k))};
const setQs=(c,i)=>{const n=nSets(c);return BANK[c].filter((_,j)=>j%n===i)};

const fresh=()=>({rp:0,coins:100,passed:{},hist:[],inv:{fifty:3,time:3,x2:1},final:0,ultra:0});
let user=load('tt_user',null),users=load('tt_users',{}),S=load('tt_s_'+(user||'guest'),null)||fresh(),Q=null,tick=null;
const persist=()=>{save('tt_s_'+(user||'guest'),S);header()};
const chDone=c=>nStage(c)>0&&[...Array(nStage(c)).keys()].every(s=>S.passed[c+'-'+s]);
const RANKS=[['🌱','Tân binh'],['🥉','Đồng'],['🥈','Bạc'],['🥇','Vàng'],['💠','Bạch Kim'],['💎','Kim Cương'],['👑','Cao Thủ'],['⚔️','Chiến Tướng'],['🐉','Huyền Thoại']];
const rank=()=>S.ultra?8:S.final?7:CH.filter(chDone).length;
function header(){$('accRankIcon').textContent=RANKS[rank()][0];$('accName').textContent=user?users[user].name:'Khách';$('accRP').textContent=S.rp+' RP'}
function toast(m){const t=$('toast');t.textContent=m;t.classList.remove('hidden');setTimeout(()=>t.classList.add('hidden'),2500)}
function view(v){if(v!=='Quiz'){clearInterval(tick);Q=null}document.querySelectorAll('[data-view]').forEach(e=>e.classList.toggle('hidden',e.id!=='view'+v));
 ['headerProgressWrap','headerTimerWrap'].forEach(i=>{$(i).classList.toggle('hidden',v!=='Quiz');});$('headerTimerWrap').classList.toggle('flex',v==='Quiz');$('headerHomeBtn').classList.toggle('hidden',v==='Home');
 document.querySelectorAll('[data-nav]').forEach(b=>b.classList.toggle('active',b.dataset.nav===v.toLowerCase()));header();scrollTo(0,0)}
function modal(msg,fn){$('modalMessage').textContent=msg;$('modalOverlay').classList.replace('hidden','flex');$('modalConfirmBtn').onclick=()=>{closeModal();fn()}}
const closeModal=()=>$('modalOverlay').classList.replace('flex','hidden');
const leave=fn=>Q&&!Q.done?modal('Thoát sẽ mất bài đang làm. Tiếp tục?',fn):fn();
const card=(title,sub,btn,act,off)=>`<div class="bg-white rounded-2xl border border-slate-200 p-4"><h4 class="font-extrabold text-navy-900">${title}</h4><p class="text-xs text-slate-500 my-2">${sub}</p><button class="pu-btn" ${off?'disabled':''} onclick="${act}">${btn}</button></div>`;

function goHome(){leave(()=>{view('Home');const r=rank();
 $('heroRankCard').innerHTML=`<div class="rounded-2xl bg-white/10 p-5 text-center"><div class="text-5xl">${RANKS[r][0]}</div><b class="text-xl">${RANKS[r][1]}</b><p>${S.rp} RP • ${S.coins} xu</p></div>`;
 $('homeStats').innerHTML=[['Câu hỏi',TOTAL],['Ải đã vượt',Object.keys(S.passed).length],['Chương xong',CH.filter(chDone).length+'/6'],['Lượt làm',S.hist.length],['RP',S.rp],['Xu',S.coins]].map(x=>`<div class="bg-white rounded-2xl border p-3 text-center"><p class="text-xs text-slate-500">${x[0]}</p><b class="text-xl">${x[1]}</b></div>`).join('');
 $('rankLadder').innerHTML=RANKS.map((x,i)=>`<div class="rounded-xl border p-2 text-center text-xs font-bold ${i<=r?'bg-amber-100 border-amber-300':'bg-white'}">${x[0]}<br>${x[1]}</div>`).join('');
 $('chaptersGrid').innerHTML=CH.map(c=>card('Chương '+c,BANK[c].length+' câu • '+nStage(c)+' ải'+(chDone(c)?' • ✅':''),'Vào chương',`openChapter(${c})`)).join('');
 const all=CH.every(chDone);
 $('arenaGrid').innerHTML=card('⚔️ Đề tổng hợp','50 câu, đạt ≥ 80%. Cần xong 6 chương.','Thi','startArena(0)',!all)+card('🐉 Đề siêu cấp','100 câu, đạt ≥ 90%. Cần vượt đề tổng hợp.','Thi','startArena(1)',!S.final);
 $('historyContainer').innerHTML=S.hist.length?'<table class="w-full text-sm">'+S.hist.map(h=>`<tr class="border-t"><td class="py-1">${esc(h.t)}</td><td>${h.ok}/${h.n}</td><td>${esc(h.d)}</td></tr>`).join('')+'</table>':'<p class="text-sm text-slate-500">Chưa có lượt làm bài.</p>'})}
function openChapter(c){view('Chapter');$('chapterHeader').innerHTML=`<h2 class="text-2xl font-extrabold">Chương ${c}</h2>`;
 $('stagesContainer').innerHTML=[...Array(nStage(c)).keys()].map(s=>{const lock=s&&!S.passed[c+'-'+(s-1)];return `<div class="bg-white rounded-2xl border p-4"><b>Ải ${s+1} ${S.passed[c+'-'+s]?'✅':lock?'🔒':''}</b><div class="flex flex-wrap gap-2 mt-2">`+stageSets(c,s).map(i=>`<button class="pu-btn" ${lock?'disabled':''} onclick="startSet(${c},${i})">Bộ đề ${i+1}</button>`).join('')+`<button class="pu-btn" ${lock?'disabled':''} onclick="startStage(${c},${s})">🚩 Vượt ải (đạt 80%)</button></div></div>`}).join('')}
const startSet=(c,i)=>start(`Chương ${c} • Bộ đề ${i+1}`,setQs(c,i));
const startStage=(c,s)=>start(`Chương ${c} • Vượt ải ${s+1}`,shuf(stageSets(c,s).flatMap(i=>setQs(c,i))).slice(0,20),{key:c+'-'+s,need:.8});
const startArena=u=>start(u?'Đề siêu cấp':'Đề tổng hợp',shuf(CH.flatMap(c=>BANK[c])).slice(0,u?100:50),{arena:u?'ultra':'final',need:u?.9:.8});
function continueJourney(){for(const c of CH)for(let s=0;s<nStage(c);s++)if(!S.passed[c+'-'+s])return openChapter(c);goHome()}
const scrollToChapters=()=>$('chaptersSection').scrollIntoView({behavior:'smooth'});

function start(title,qs,meta={}){view('Quiz');Q={title,meta,qs:qs.map(q=>({...q,opts:q.o.length===2?['Đúng','Sai']:shuf(q.o),sel:null,cut:[],flag:0})),left:qs.length*45,used:0,pause:0,done:0,x2:1,filter:'all',instant:!meta.need};
 $('quizMainTitle').textContent=$('quizTitleHeader').textContent=title;$('quizCountBadge').textContent=qs.length+' câu hỏi';$('quizModeBadge').textContent=meta.need?'Thi vượt':'Luyện tập';
 $('instantToggleWrap').classList.toggle('hidden',!!meta.need);$('instantFeedbackToggle').checked=Q.instant;
 ['resultBanner','retryTag'].forEach(i=>$(i).classList.add('hidden'));['powerupBar','submitTopBtn','bottomSubmitBar'].forEach(i=>$(i).classList.remove('hidden'));
 clearInterval(tick);tick=setInterval(()=>{if(Q.pause||Q.done)return;Q.left--;Q.used++;clock();if(Q.left<=0)submit()},1000);clock();draw()}
const fmt=s=>String(s/60|0).padStart(2,'0')+':'+String(s%60).padStart(2,'0');
const clock=()=>$('timerDisplay').textContent=fmt(Q.left);
function toggleTimer(){if(!Q)return;Q.pause^=1;$('pauseSvg').classList.toggle('hidden',!!Q.pause);$('playSvg').classList.toggle('hidden',!Q.pause);$('questionsContainer').style.visibility=Q.pause?'hidden':''}
function draw(){const n=Q.qs.length,a=Q.qs.filter(q=>q.sel!==null).length,f=Q.qs.filter(q=>q.flag).length;
 $('questionsContainer').innerHTML=Q.qs.map((q,i)=>{const show=Q.done||(Q.instant&&q.sel!==null);if(Q.done&&Q.filter==='wrong'&&q.sel===q.o[0])return'';
 return `<div id="q${i}" class="bg-white rounded-2xl border p-4 mb-3"><div class="flex justify-between gap-2"><b>Câu ${i+1}. ${esc(q.q)}</b><span class="shrink-0"><button onclick="flag(${i})">${q.flag?'🚩':'⚑'}</button>${Q.done?'':` <button class="pu-btn" onclick="fifty(${i})">50:50</button>`}</span></div>`+q.opts.map((o,k)=>q.cut.includes(o)?'':`<button onclick="pick(${i},${k})" class="block w-full text-left mt-2 p-2.5 rounded-xl border text-sm ${show&&o===q.o[0]?'bg-emerald-100 border-emerald-500':show&&o===q.sel?'bg-rose-100 border-rose-500':o===q.sel?'bg-navy-100 border-navy-600':''}">${'ABCD'[k]}. ${esc(o)}</button>`).join('')+(show?`<p class="text-xs text-slate-600 mt-2">💡 ${esc(q.e)}</p>`:'')+'</div>'}).join('');
 $('navigatorGrid').innerHTML=Q.qs.map((q,i)=>`<button class="w-8 h-8 m-0.5 rounded text-xs border ${q.flag?'bg-amber-200':q.sel!==null?'bg-navy-200':'bg-white'}" onclick="document.getElementById('q${i}')?.scrollIntoView({block:'center'})">${i+1}</button>`).join('');
 $('navBadgeCount').textContent=a+'/'+n;$('sideAnswered').textContent=a;$('sideFlagged').textContent=f;$('sideRemaining').textContent=n-a;$('bottomStatusText').textContent=`Đã làm ${a}/${n} câu`;
 $('progressText').textContent=`${a}/${n} (${Math.round(a/n*100)}%)`;$('progressBar').style.width=a/n*100+'%';
 $('puFiftyCount').textContent=S.inv.fifty;$('puTimeCount').textContent=S.inv.time;$('puX2Count').textContent=S.inv.x2}
function pick(i,k){const q=Q.qs[i];if(Q.done||Q.pause||(Q.instant&&q.sel!==null))return;q.sel=q.opts[k];draw()}
const flag=i=>{Q.qs[i].flag^=1;draw()};
function toggleInstantFeedback(){Q.instant=$('instantFeedbackToggle').checked;draw()}
function use(k){if(!Q||Q.done||!S.inv[k]){toast('Không dùng được. Hãy mua thêm ở Cửa hàng.');return 0}S.inv[k]--;persist();return 1}
function fifty(i){const q=Q.qs[i];if(q.opts.length<4||q.cut.length||q.sel!==null||!use('fifty'))return;q.cut=shuf(q.opts.filter(o=>o!==q.o[0])).slice(0,2);draw()}
function useTime(){if(use('time')){Q.left+=30;clock();draw()}}
function useX2(){if(Q&&Q.x2===1&&use('x2')){Q.x2=2;draw();toast('Đã bật x2 RP')}}
function openSubmitModal(){const m=Q.qs.filter(q=>q.sel===null).length;modal(m?`Còn ${m} câu chưa làm. Vẫn nộp?`:'Nộp bài?',submit)}
function submit(){if(!Q||Q.done)return;closeModal();Q.done=1;clearInterval(tick);
 const n=Q.qs.length,ok=Q.qs.filter(q=>q.sel===q.o[0]).length,un=Q.qs.filter(q=>q.sel===null).length,p=ok/n,m=Q.meta,pass=m.need&&p>=m.need,old=rank();
 if(pass){if(m.key)S.passed[m.key]=1;else S[m.arena]=1}
 const rp=Q.retry?0:(ok*10+(pass?50:0))*Q.x2,coin=Q.retry?0:ok*2;S.rp+=rp;S.coins+=coin;
 S.hist.unshift({t:Q.title,ok,n,d:new Date().toLocaleString('vi-VN')});S.hist=S.hist.slice(0,20);persist();
 if(user&&url()&&rp)send({type:'score',name:users[user].name,email:user,rp:S.rp,coins:S.coins,rank:RANKS[rank()][1]});
 Object.entries({resScoreTen:(p*10).toFixed(1),resPercent:Math.round(p*100)+'%',resCorrect:ok,resWrong:n-ok-un,resUnanswered:un,resTime:fmt(Q.used),resultSubtext:Q.title,gradeBadge:m.need?(pass?'Đạt ✅':'Chưa đạt'):'Xếp loại: '+(p>=.8?'Giỏi':p>=.65?'Khá':p>=.5?'Trung bình':'Yếu')}).forEach(([k,v])=>$(k).textContent=v);
 $('rewardPanel').classList.remove('hidden');$('rewardPanel').innerHTML=`<b>+${rp} RP • +${coin} xu</b>`;
 $('chapterBreakdown').innerHTML=CH.map(c=>{const l=Q.qs.filter(q=>q.c===c);return l.length?`<div class="border rounded-xl p-2 text-sm">Chương ${c}: ${l.filter(q=>q.sel===q.o[0]).length}/${l.length}</div>`:''}).join('');
 $('resultBanner').classList.remove('hidden');['powerupBar','submitTopBtn','bottomSubmitBar'].forEach(i=>$(i).classList.add('hidden'));draw();scrollTo(0,0);
 if(rank()>old){const r=RANKS[rank()];$('rankUpIcon').textContent=r[0];$('rankUpTitle').textContent=r[1];$('rankUpDesc').textContent='Bạn đã lên hạng mới.';$('rankUpOverlay').classList.replace('hidden','flex')}}
const closeRankUp=()=>$('rankUpOverlay').classList.replace('flex','hidden');
function setReviewFilter(f){Q.filter=f;draw()}
function retryWrongQuestions(){const w=Q.qs.filter(q=>q.sel!==q.o[0]);if(!w.length)return toast('Không có câu sai 🎉');start('Làm lại câu sai',w);Q.retry=1;$('retryTag').classList.remove('hidden')}
const confirmClearHistory=()=>modal('Xóa toàn bộ lịch sử?',()=>{S.hist=[];persist();goHome()});

const url=()=>load('tt_url',''),pend=()=>load('tt_pend',[]);
function openLeaderboard(){leave(()=>{view('Leaderboard');switchLbTab('local')})}
const rankOf=d=>d.ultra?8:d.final?7:CH.filter(c=>[...Array(nStage(c)).keys()].every(s=>(d.passed||{})[c+'-'+s])).length;
function lbRows(list,meName){
 const all=list.map(p=>({...p,rp:+p.rp||0,title:p.rank||'Tân binh'})).sort((a,b)=>b.rp-a.rp||a.name.localeCompare(b.name,'vi'));
 const icon=t=>(RANKS.find(r=>r[1]===t)||RANKS[0])[0],isMe=p=>p.me;
 const top=all.slice(0,10),max=top[0]?.rp||1;
 const podium=[1,0,2].filter(i=>top[i]).map(i=>{const p=top[i];return `<div class="rounded-2xl border-2 text-center p-3 ${['bg-amber-100 border-amber-400 pt-7','bg-slate-100 border-slate-300','bg-orange-100 border-orange-300'][i]}"><div class="text-3xl">${['🥇','🥈','🥉'][i]}</div><b class="block truncate">${esc(p.name)}${isMe(p)?' (bạn)':''}</b><p class="text-xs">${icon(p.title)} ${esc(p.title)}</p><p class="font-extrabold text-navy-800">${p.rp} RP</p></div>`}).join('');
 const row=(p,i)=>`<div class="rounded-xl border p-3 mb-2 ${isMe(p)?'bg-amber-50 border-amber-400':'bg-white'}"><div class="flex justify-between gap-2 text-sm"><b class="truncate">#${i+1} ${icon(p.title)} ${esc(p.name)}${isMe(p)?' (bạn)':''}</b><span class="font-mono shrink-0">${p.rp} RP</span></div><div class="h-1.5 bg-slate-100 rounded-full mt-2"><div class="h-full bg-amber-400 rounded-full" style="width:${p.rp/max*100}%"></div></div></div>`;
 const mine=all.findIndex(isMe);
 return `<h3 class="text-lg font-extrabold mb-3">🏆 Top 10 người xuất sắc nhất</h3>`+(top.length?`<div class="grid grid-cols-3 gap-2 items-end mb-4">${podium}</div>`+top.slice(3).map((p,i)=>row(p,i+3)).join('')+(mine>9?'<p class="text-xs my-2">Vị trí của bạn</p>'+row(all[mine],mine):''):'<p>Chưa có dữ liệu.</p>')
}
async function switchLbTab(t){const box=$('lbContent');
 ['local','server'].forEach(k=>{const e=$(k==='local'?'lbTabLocal':'lbTabServer');e.classList.toggle('bg-amber-400',k===t);e.classList.toggle('text-navy-900',k===t)});
 if(t==='local'){const one=(k,name)=>{const d=load('tt_s_'+k,null)||fresh();return{name,rp:d.rp,rank:RANKS[rankOf(d)][1],me:k===(user||'guest')}};
  const l=Object.keys(users).map(e=>one(e,users[e].name));if(!user||load('tt_s_guest',null))l.push(one('guest','Khách'));return box.innerHTML=lbRows(l)}
 if(!url())return box.textContent='Chưa cấu hình máy chủ. Bảng xếp hạng chung cần máy chủ Google Apps Script.';box.textContent='Đang tải…';
 try{const d=await(await fetch(url()+'?action=leaderboard')).json();box.innerHTML=lbRows(d.players.map(p=>({...p,me:!!user&&String(p.email).toLowerCase()===user})))}catch(e){box.textContent='Không kết nối được máy chủ.'}}
function openShop(){leave(()=>{view('Shop');$('shopCoins').textContent=S.coins;$('achieveList').innerHTML=RANKS.slice(1,rank()+1).map(r=>`<div>${r[0]} ${r[1]}</div>`).join('')||'Chưa có thành tích.';
 $('shopGrid').innerHTML=[['fifty','💡 50:50',40],['time','⏱️ +30 giây',30],['x2','⚡ x2 RP',100]].map(([k,n,c])=>card(n,`Đang có ${S.inv[k]} • giá ${c} xu`,'Mua',`buy('${k}',${c})`,S.coins<c)).join('')})}
function buy(k,c){if(S.coins<c)return;S.coins-=c;S.inv[k]++;persist();openShop()}
function openProfile(){leave(()=>{view('Profile');$('profileContent').innerHTML=`<div class="bg-white rounded-2xl border p-6"><h3 class="text-xl font-extrabold">${esc(user?users[user].name:'Khách')}</h3><p class="my-2">${RANKS[rank()].join(' ')} • ${S.rp} RP • ${S.coins} xu</p><button class="pu-btn" onclick="${user?'logout()':'openAuth()'}">${user?'Đăng xuất':'Đăng ký / Đăng nhập'}</button> <button class="pu-btn" onclick="openServerConfig()">⚙️ Máy chủ</button></div>`})}
const openAuth=()=>$('authOverlay').classList.replace('hidden','flex'),closeAuth=()=>$('authOverlay').classList.replace('flex','hidden');
function setAuthTab(t){$('authRegisterForm').classList.toggle('hidden',t!=='register');$('authLoginForm').classList.toggle('hidden',t!=='login')}
const hash=s=>{let h=5381;for(const c of s)h=(h*33^c.charCodeAt(0))>>>0;return h};
function enter(e){user=e;save('tt_user',e);S=load('tt_s_'+(e||'guest'),null)||fresh();closeAuth();header();openProfile()}
const mail=d=>open('https://mail.google.com/mail/?view=cm&to=bussulol1407@gmail.com&su='+encodeURIComponent('[TTHCM] Đăng ký: '+d.name)+'&body='+encodeURIComponent(JSON.stringify(d)));
async function send(d){try{const r=await(await fetch(url(),{method:'POST',body:JSON.stringify(d)})).json();return r.ok}catch(e){return false}}
async function doRegister(){const name=$('regName').value.trim(),email=$('regEmail').value.trim().toLowerCase(),pw=$('regPass').value;
 if(!name||!/.+@.+\..+/.test(email)||pw.length<4)return $('authMsg').textContent='Thông tin chưa hợp lệ.';if(users[email])return $('authMsg').textContent='Email đã đăng ký.';
 users[email]={name,h:hash(pw)};save('tt_users',users);save('tt_s_'+email,S);localStorage.removeItem('tt_s_guest');
 const d={type:'register',name,email,rp:S.rp,coins:S.coins,rank:RANKS[rank()][1]};save('tt_last',d);enter(email);
 if(!url())mail(d);else if(!await send(d))save('tt_pend',[...pend(),d])}
function doLogin(){const v=$('loginName').value.trim().toLowerCase(),e=Object.keys(users).find(k=>k===v||users[k].name.toLowerCase()===v);
 if(!e||users[e].h!==hash($('loginPass').value))return $('authMsg').textContent='Sai tài khoản hoặc mật khẩu.';enter(e)}
const logout=()=>enter(null);
function openServerConfig(){$('serverUrlInput').value=url();$('pendingCount').textContent=pend().length;$('appsScriptCode').textContent=$('appsScriptSrc').textContent;$('serverOverlay').classList.replace('hidden','flex')}
const closeServerConfig=()=>$('serverOverlay').classList.replace('flex','hidden');
function saveServerUrl(){save('tt_url',$('serverUrlInput').value.trim());$('serverMsg').textContent='Đã lưu.'}
function clearServerUrl(){save('tt_url','');$('serverUrlInput').value='';$('serverMsg').textContent='Đã xóa.'}
async function testServer(){try{const d=await(await fetch(url()+'?action=leaderboard')).json();$('serverMsg').textContent=d.ok?'Kết nối tốt ✅':'Máy chủ báo lỗi.'}catch(e){$('serverMsg').textContent='Không kết nối được.'}}
async function syncPending(){const rest=[];for(const d of pend())if(!await send(d))rest.push(d);save('tt_pend',rest);$('pendingCount').textContent=rest.length}
const copyAppsScript=()=>navigator.clipboard.writeText($('appsScriptSrc').textContent).then(()=>toast('Đã sao chép'));
const openGmailLatest=()=>{const d=load('tt_last',null);d?mail(d):toast('Chưa có đăng ký.')};
goHome();

  </script>
<script>(function(){const w=document.createTreeWalker(document.body,4);let n;while(n=w.nextNode())if(n.parentNode.tagName!=='SCRIPT')n.nodeValue=n.nodeValue.replace(/1\.500|1\.500/g,TOTAL.toLocaleString('vi-VN')).replace(/150 [Bb]ộ đề/g,CH.reduce((a,c)=>a+nSets(c),0)+' bộ đề').replace(/30 [Ảả]i/g,CH.reduce((a,c)=>a+nStage(c),0)+' ải');document.title=document.title.replace('1500',TOTAL)})()</script>
</body>
</html>
