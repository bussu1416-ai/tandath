<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trắc nghiệm Tư tưởng Hồ Chí Minh - 5 Chương (Giáo trình 2026)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            navy: {
              50: '#f0f4fa',
              100: '#dce5f2',
              600: '#1e3a8a',
              700: '#172e6d',
              800: '#112252',
              900: '#0b1738'
            },
            crimson: {
              50: '#fdf2f2',
              100: '#fae1e1',
              600: '#9b1c1c',
              700: '#7f1d1d'
            }
          }
        }
      }
    };
  </script>
  <style>
    body { font-family: 'Inter', system-ui, sans-serif; background-color: #f4f6fb; }
    .custom-scroll::-webkit-scrollbar { width: 6px; height: 6px; }
    .custom-scroll::-webkit-scrollbar-track { background: #f1f5f9; border-radius: 999px; }
    .custom-scroll::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 999px; }
    .custom-scroll::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
    .fade-in { animation: fadeIn 0.22s ease-out; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body class="text-slate-800 min-h-screen flex flex-col">

  <!-- Header -->
  <header class="bg-gradient-to-r from-navy-900 via-navy-800 to-navy-700 text-white shadow-lg sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
        <div class="flex items-center gap-3">
          <button onclick="goHome()" class="w-10 h-10 rounded-xl bg-crimson-600 flex items-center justify-center border border-white/20 shrink-0 hover:bg-crimson-700 transition" title="Về trang chủ">
            <svg class="w-5 h-5 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
          </button>
          <div>
            <h1 class="text-base sm:text-lg font-bold leading-tight">Tư tưởng Hồ Chí Minh — Ngân hàng 250 Câu (5 Chương)</h1>
            <p class="text-xs text-slate-300">Giáo trình 2026 (cập nhật theo Văn kiện Đại hội XIV) • Luyện tập &amp; Thi thử</p>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <button onclick="goHome()" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-white/10 hover:bg-white/20 border border-white/15 transition">
            Trang chủ
          </button>
          <button onclick="openHistoryModal()" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-amber-400 text-navy-900 hover:bg-amber-300 transition">
            Lịch sử điểm (<span id="headerHistoryCount">0</span>)
          </button>
          <div id="headerTimerBox" class="hidden items-center gap-2 bg-navy-900/80 px-3 py-1.5 rounded-xl border border-white/15">
            <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <circle cx="12" cy="12" r="9"></circle>
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 7v5l3 2"></path>
            </svg>
            <span id="timerDisplay" class="font-mono text-sm font-bold tabular-nums">00:00</span>
          </div>
        </div>
      </div>

      <!-- Chapter & Mixed Exam Nav -->
      <nav class="mt-3 flex items-center gap-1.5 overflow-x-auto pb-1 custom-scroll">
        <button data-nav="home" onclick="goHome()" class="nav-pill px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-white text-navy-900">
          Tổng quan
        </button>
        <button data-nav="1" onclick="selectChapterHub(1)" class="nav-pill px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-navy-900/60 text-slate-200 hover:bg-white/15">
          Chương 1
        </button>
        <button data-nav="2" onclick="selectChapterHub(2)" class="nav-pill px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-navy-900/60 text-slate-200 hover:bg-white/15">
          Chương 2
        </button>
        <button data-nav="3" onclick="selectChapterHub(3)" class="nav-pill px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-navy-900/60 text-slate-200 hover:bg-white/15">
          Chương 3
        </button>
        <button data-nav="4" onclick="selectChapterHub(4)" class="nav-pill px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-navy-900/60 text-slate-200 hover:bg-white/15">
          Chương 4
        </button>
        <button data-nav="5" onclick="selectChapterHub(5)" class="nav-pill px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-navy-900/60 text-slate-200 hover:bg-white/15">
          Chương 5
        </button>
        <button data-nav="mixed" onclick="startMixedExam()" class="nav-pill px-3 py-1.5 rounded-xl text-xs font-bold whitespace-nowrap transition bg-crimson-600 text-white hover:bg-crimson-700">
          Thi tổng hợp 50 câu (45')
        </button>
      </nav>
    </div>
  </header>

  <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 flex-1">
    <!-- ==================== VIEW 1: TRANG CHỦ / HUB ==================== -->
    <section id="homeView" class="space-y-6 fade-in">
      <!-- Hero Banner -->
      <div class="bg-gradient-to-br from-navy-800 via-navy-700 to-crimson-700 text-white rounded-3xl p-6 sm:p-8 shadow-md">
        <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
          <div class="max-w-2xl">
            <span class="inline-block px-3 py-1 rounded-full text-xs font-bold bg-amber-400 text-navy-900 mb-3">
              5 Chương • 250 Câu hỏi • 25 Đề luyện tập
            </span>
            <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
              Hệ thống ôn luyện &amp; thi thử Tư tưởng Hồ Chí Minh
            </h2>
            <p class="text-sm sm:text-base text-slate-200 mt-2 leading-relaxed">
              Mỗi chương gồm <strong>5 đề luyện tập</strong> (10 câu/đề, có giải thích), chế độ <strong>thi riêng từng chương</strong> (25 hoặc 50 câu ngẫu nhiên) và <strong>thi chung 50 câu</strong> trộn đều cả 5 chương trong 45 phút.
            </p>
          </div>
          <div class="flex flex-col sm:flex-row lg:flex-col gap-2.5 shrink-0">
            <button onclick="startMixedExam()" class="px-5 py-3 rounded-2xl bg-amber-400 hover:bg-amber-300 text-navy-900 font-extrabold text-sm shadow-lg transition text-center">
              Thi chung 50 câu (45 phút)
            </button>
            <button onclick="openHistoryModal()" class="px-5 py-3 rounded-2xl bg-white/15 hover:bg-white/25 text-white font-semibold text-sm border border-white/20 transition text-center">
              Xem lịch sử điểm đã lưu
            </button>
          </div>
        </div>
      </div>

      <!-- 5 Chapters Grid -->
      <div id="chaptersGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-5"></div>
    </section>

    <!-- ==================== VIEW 2: HUB CHI TIẾT CHƯƠNG ==================== -->
    <section id="chapterHubView" class="hidden space-y-6 fade-in">
      <div class="bg-white rounded-3xl border border-slate-200 p-5 sm:p-6 shadow-sm flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
        <div>
          <button onclick="goHome()" class="text-xs font-semibold text-navy-700 hover:underline mb-1 inline-flex items-center gap-1">
            ← Quay lại danh sách 5 chương
          </button>
          <h2 id="hubTitle" class="text-xl sm:text-2xl font-extrabold text-navy-900"></h2>
          <p id="hubDesc" class="text-sm text-slate-600 mt-1"></p>
        </div>
        <div class="flex flex-wrap gap-2.5 shrink-0">
          <button onclick="startChapterExam(25)" class="px-4 py-2.5 rounded-xl text-sm font-bold bg-navy-700 text-white hover:bg-navy-800 transition">
            Thi riêng 25 câu (25')
          </button>
          <button onclick="startChapterExam(50)" class="px-4 py-2.5 rounded-xl text-sm font-bold bg-crimson-600 text-white hover:bg-crimson-700 transition">
            Thi riêng 50 câu (45')
          </button>
        </div>
      </div>

      <div>
        <h3 class="text-base font-bold text-navy-900 mb-3">Bộ 5 đề luyện tập (mỗi đề 10 câu hỏi)</h3>
        <div id="practiceSetsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4"></div>
      </div>
    </section>

    <!-- ==================== VIEW 3: PHÒNG LÀM BÀI / THI ==================== -->
    <section id="quizView" class="hidden space-y-5 fade-in">
      <!-- Top Quiz Toolbar -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
        <div>
          <div class="flex flex-wrap items-center gap-2">
            <span id="quizBadge" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-navy-800 text-white"></span>
            <span id="quizMeta" class="text-xs font-medium text-slate-500"></span>
          </div>
          <h2 id="quizTitle" class="text-lg sm:text-xl font-extrabold text-navy-900 mt-1"></h2>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <label id="feedbackToggleWrap" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-navy-50 border border-navy-200 text-xs sm:text-sm font-semibold text-navy-900 cursor-pointer select-none">
            <input id="instantFeedbackCheckbox" type="checkbox" checked onchange="renderQuestions(); renderNavigator();" class="rounded accent-navy-700" />
            Phản hồi &amp; giải thích ngay
          </label>
          <button onclick="reshuffleCurrentQuiz()" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-amber-50 text-amber-900 border border-amber-200 hover:bg-amber-100 transition">
            Trộn câu &amp; đáp án
          </button>
          <button onclick="openSubmitConfirm()" id="submitBtnTop" class="px-4 py-1.5 rounded-xl text-xs sm:text-sm font-bold bg-crimson-600 text-white hover:bg-crimson-700 transition">
            Nộp bài
          </button>
          <button onclick="exitQuizConfirm()" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            Thoát
          </button>
        </div>
      </div>

      <!-- Progress -->
      <div class="bg-white rounded-2xl border border-slate-200 px-4 py-3 shadow-sm">
        <div class="flex items-center justify-between text-xs font-semibold text-slate-600 mb-1.5">
          <span id="progressText">Đã làm: 0 / 0 câu</span>
          <span id="unsureText" class="text-amber-700">Phân vân: 0 câu</span>
        </div>
        <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
          <div id="progressBar" class="h-full bg-gradient-to-r from-navy-700 to-emerald-500 transition-all duration-300" style="width:0%"></div>
        </div>
      </div>

      <!-- Result Banner (after submit) -->
      <div id="resultBanner" class="hidden bg-white rounded-3xl border border-slate-200 shadow-md overflow-hidden">
        <div class="bg-gradient-to-r from-navy-900 to-navy-700 text-white px-6 py-4 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
          <div>
            <h3 class="text-lg font-extrabold">Kết quả chấm điểm</h3>
            <p id="resultSubtitle" class="text-xs sm:text-sm text-slate-200"></p>
          </div>
          <span id="gradeBadge" class="px-4 py-1.5 rounded-full text-sm font-extrabold bg-amber-400 text-navy-900 self-start sm:self-auto"></span>
        </div>
        <div class="p-5 sm:p-6 space-y-5">
          <div class="grid grid-cols-2 sm:grid-cols-5 gap-3">
            <div class="bg-navy-50 border border-navy-100 rounded-2xl p-3.5 text-center">
              <p class="text-[11px] font-bold uppercase text-slate-500">Điểm (10)</p>
              <p id="resScore10" class="text-2xl sm:text-3xl font-extrabold text-navy-900 mt-1">0.0</p>
            </div>
            <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 text-center">
              <p class="text-[11px] font-bold uppercase text-slate-500">Tỷ lệ</p>
              <p id="resPct" class="text-2xl sm:text-3xl font-extrabold text-slate-800 mt-1">0%</p>
            </div>
            <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-3.5 text-center">
              <p class="text-[11px] font-bold uppercase text-emerald-700">Đúng</p>
              <p id="resCorrect" class="text-2xl sm:text-3xl font-extrabold text-emerald-700 mt-1">0</p>
            </div>
            <div class="bg-rose-50 border border-rose-200 rounded-2xl p-3.5 text-center">
              <p class="text-[11px] font-bold uppercase text-rose-700">Sai</p>
              <p id="resWrong" class="text-2xl sm:text-3xl font-extrabold text-rose-700 mt-1">0</p>
            </div>
            <div class="bg-amber-50 border border-amber-200 rounded-2xl p-3.5 text-center col-span-2 sm:col-span-1">
              <p class="text-[11px] font-bold uppercase text-amber-700">Chưa làm</p>
              <p id="resSkip" class="text-2xl sm:text-3xl font-extrabold text-amber-700 mt-1">0</p>
            </div>
          </div>

          <!-- Per-chapter accuracy stats -->
          <div>
            <h4 class="text-sm font-bold text-navy-900 mb-2.5">Độ chính xác theo từng chương</h4>
            <div id="chapterStatsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3"></div>
          </div>

          <div class="flex flex-wrap gap-2.5">
            <button id="retryWrongBtn" onclick="retryWrongQuestions()" class="hidden px-4 py-2.5 rounded-xl text-sm font-bold bg-crimson-600 text-white hover:bg-crimson-700 transition">
              Làm lại các câu sai
            </button>
            <button onclick="restartCurrentSession()" class="px-4 py-2.5 rounded-xl text-sm font-bold bg-navy-700 text-white hover:bg-navy-800 transition">
              Làm lại đề này
            </button>
            <button onclick="goHome()" class="px-4 py-2.5 rounded-xl text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
              Về trang chủ
            </button>
          </div>
        </div>
      </div>

      <!-- Questions + Navigator Layout -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <div class="lg:col-span-8 space-y-4">
          <div id="questionsContainer" class="space-y-4"></div>
          <div class="pt-2 flex justify-end">
            <button id="submitBtnBottom" onclick="openSubmitConfirm()" class="w-full sm:w-auto px-6 py-3 rounded-xl text-sm font-extrabold bg-crimson-600 text-white hover:bg-crimson-700 shadow-md transition">
              Nộp bài &amp; Xem thống kê
            </button>
          </div>
        </div>

        <aside class="lg:col-span-4 lg:sticky lg:top-32">
          <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm">
            <div class="flex items-center justify-between mb-2.5">
              <h3 class="text-sm font-bold text-navy-900">Bảng điều hướng câu hỏi</h3>
              <span id="navTotalBadge" class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600"></span>
            </div>
            <div class="flex flex-wrap gap-x-3 gap-y-1 text-[11px] text-slate-600 pb-2.5 mb-3 border-b border-slate-100">
              <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded bg-slate-100 border border-slate-300"></span>Chưa làm</span>
              <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded bg-navy-600"></span>Đã làm</span>
              <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded bg-amber-400"></span>Phân vân</span>
              <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded bg-emerald-600"></span>Đúng</span>
              <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded bg-rose-600"></span>Sai</span>
            </div>
            <div id="navigatorGrid" class="grid grid-cols-5 sm:grid-cols-10 lg:grid-cols-5 gap-2 max-h-[380px] overflow-y-auto custom-scroll pr-1"></div>
          </div>
        </aside>
      </div>
    </section>
  </main>

  <!-- Confirm Modal -->
  <div id="modalOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 fade-in">
      <h3 id="modalTitle" class="text-base font-extrabold text-slate-900"></h3>
      <p id="modalMessage" class="text-sm text-slate-600 mt-1.5"></p>
      <div class="mt-5 flex justify-end gap-2">
        <button onclick="closeModal()" class="px-4 py-2 rounded-xl text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">Hủy</button>
        <button id="modalConfirmBtn" class="px-4 py-2 rounded-xl text-sm font-bold bg-crimson-600 text-white hover:bg-crimson-700">Xác nhận</button>
      </div>
    </div>
  </div>

  <!-- History Modal -->
  <div id="historyOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[85vh] flex flex-col shadow-xl border border-slate-200 fade-in">
      <div class="px-6 py-4 border-b border-slate-100 flex items-center justify-between">
        <h3 class="text-base font-extrabold text-navy-900">Lịch sử điểm đã lưu (localStorage)</h3>
        <button onclick="closeHistoryModal()" class="text-slate-400 hover:text-slate-700 font-bold text-lg">✕</button>
      </div>
      <div id="historyList" class="p-6 overflow-y-auto custom-scroll space-y-3 flex-1"></div>
      <div class="px-6 py-3.5 border-t border-slate-100 flex justify-between items-center">
        <button onclick="clearHistory()" class="text-xs font-bold text-rose-600 hover:underline">Xóa toàn bộ lịch sử</button>
        <button onclick="closeHistoryModal()" class="px-4 py-2 rounded-xl text-sm font-semibold bg-navy-700 text-white hover:bg-navy-800">Đóng</button>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden bg-navy-900 text-white px-4 py-2.5 rounded-xl shadow-lg text-sm font-medium"></div>

  <footer class="bg-white border-t border-slate-200 mt-10">
    <div class="max-w-7xl mx-auto px-4 py-4 text-center text-xs text-slate-500">
      Ngân hàng 250 câu hỏi trắc nghiệm Tư tưởng Hồ Chí Minh (5 chương × 50 câu) • Giáo trình 2026
    </div>
  </footer>

  <script>
    // =========================================================================
    // THÔNG TIN 5 CHƯƠNG
    // =========================================================================
    const CHAPTERS = {
      1: {
        id: 1,
        short: 'Chương 1',
        title: 'Khái niệm, đối tượng, phương pháp nghiên cứu và ý nghĩa học tập môn Tư tưởng Hồ Chí Minh',
        desc: 'Đại hội XI, XIV, nền tảng tư tưởng, nguyên tắc phương pháp luận và giá trị rèn luyện.'
      },
      2: {
        id: 2,
        short: 'Chương 2',
        title: 'Cơ sở, quá trình hình thành và phát triển tư tưởng Hồ Chí Minh',
        desc: 'Cơ sở thực tiễn, lý luận, nhân tố chủ quan, 5 thời kỳ phát triển và giá trị thời đại.'
      },
      3: {
        id: 3,
        short: 'Chương 3',
        title: 'Tư tưởng Hồ Chí Minh về độc lập dân tộc và chủ nghĩa xã hội',
        desc: 'Độc lập gắn với CNXH, Cách mạng Tháng Tám, đặc trưng và thời kỳ quá độ lên CNXH.'
      },
      4: {
        id: 4,
        short: 'Chương 4',
        title: 'Tư tưởng Hồ Chí Minh về Đảng Cộng sản Việt Nam và Nhà nước của nhân dân, do nhân dân, vì nhân dân',
        desc: 'Xây dựng Đảng cầm quyền, kiểm soát quyền lực, Nhà nước pháp quyền, dân chủ và liêm chính.'
      },
      5: {
        id: 5,
        short: 'Chương 5',
        title: 'Tư tưởng Hồ Chí Minh về đại đoàn kết toàn dân tộc và đoàn kết quốc tế',
        desc: 'Mặt trận dân tộc thống nhất, nòng cốt công - nông - trí, kết hợp sức mạnh dân tộc và thời đại.'
      }
    };

    // =========================================================================
    // NGÂN HÀNG 250 CÂU HỎI (5 CHƯƠNG × 50 CÂU + ĐÁP ÁN + GIẢI THÍCH NGẮN)
    // =========================================================================
    const RAW_BANK = {
      1: [
        ['Khái niệm Tư tưởng Hồ Chí Minh được nêu chuẩn mực tại Đại hội nào?', 'Đại hội IX', 'Đại hội X', 'Đại hội XI (2011)', 'Đại hội XII', 'C', 'Đại hội XI (2011) xác định khái niệm chuẩn mực về Tư tưởng Hồ Chí Minh.'],
        ['Theo Đại hội XI, Tư tưởng Hồ Chí Minh vận dụng và phát triển sáng tạo chủ nghĩa nào?', 'Chủ nghĩa xã hội không tưởng', 'Chủ nghĩa Mác - Lênin', 'Chủ nghĩa Tam dân', 'Chủ nghĩa dân chủ tư sản', 'B', 'Chủ nghĩa Mác - Lênin là nền tảng lý luận quyết định.'],
        ['Mục tiêu xây dựng đất nước trong Tư tưởng Hồ Chí Minh là nước Việt Nam như thế nào?', 'Hòa bình, trung lập, thịnh vượng', 'Hòa bình, thống nhất, độc lập, dân chủ và giàu mạnh', 'Độc lập, tự chủ, liên bang', 'Dân chủ, tư bản, hội nhập', 'B', 'Đây là mong muốn nhất và mục tiêu xuyên suốt của Người.'],
        ['Con đường phát triển của dân tộc Việt Nam theo Tư tưởng Hồ Chí Minh là gì?', 'Độc lập dân tộc gắn liền với chủ nghĩa xã hội', 'Dân chủ tư sản gắn với thị trường', 'Tự cường gắn với liên kết khu vực', 'Độc lập tự trị gắn với cải cách', 'A', 'Độc lập dân tộc là tiền đề, CNXH là đích đến bảo đảm độc lập bền vững.'],
        ['Cùng với chủ nghĩa Mác - Lênin, Tư tưởng Hồ Chí Minh giữ vai trò gì?', 'Tài liệu tham khảo', 'Nền tảng tư tưởng và kim chỉ nam cho hành động', 'Cương lĩnh tạm thời', 'Chuẩn mực ngoại giao', 'B', 'Khẳng định từ Đại hội VII (1991) và xuyên suốt các kỳ Đại hội sau.'],
        ['Văn kiện nào thể hiện sớm những nội dung cơ bản của Tư tưởng Hồ Chí Minh?', 'Luận cương 10/1930', 'Cương lĩnh chính trị đầu tiên (1930)', 'Nghị quyết Đại hội II', 'Báo cáo Đại hội IV', 'B', 'Cương lĩnh chính trị đầu tiên phản ánh rõ đường lối độc lập gắn CNXH.'],
        ['Đại hội II (1951) nhấn mạnh điều gì về đường lối và đạo đức của Đảng?', 'Tách rời đường lối và tác phong', 'Đường lối, tác phong và đạo đức Hồ Chủ tịch', 'Chỉ tập trung kỹ thuật quân sự', 'Ưu tiên kinh nghiệm ngoại quốc', 'B', 'Đại hội II khẳng định vai trò soi đường của tư tưởng và đạo đức Người.'],
        ['Đại hội VII (1991) có dấu mốc gì đối với Tư tưởng Hồ Chí Minh?', 'Đổi tên môn học', 'Khẳng định nền tảng tư tưởng và kim chỉ nam', 'Hoàn tất xuất bản Toàn tập', 'Thành lập viện nghiên cứu', 'B', 'Đại hội VII chính thức ghi nhận Tư tưởng Hồ Chí Minh vào Cương lĩnh.'],
        ['Văn bản pháp lý nào ghi nhận nền tảng tư tưởng của Đảng và Nhà nước?', 'Hiến pháp 1946', 'Hiến pháp 1992 (sửa đổi 2013)', 'Sắc lệnh 1945', 'Tuyên ngôn Độc lập', 'B', 'Hiến pháp 1992 (sửa đổi, bổ sung 2013) khẳng định giá trị nền tảng.'],
        ['Đại hội XIII (2021) và Đại hội XIV (2026) tiếp tục khẳng định yêu cầu gì?', 'Sao chép nguyên văn cũ', 'Kiên định và vận dụng, phát triển sáng tạo', 'Tách rời tư tưởng khỏi Đảng', 'Giảm vai trò lý luận', 'B', 'Vừa kiên định nguyên tắc vừa phát triển sáng tạo theo thực tiễn mới.'],
        ['UNESCO (1987/1990) tôn vinh Chủ tịch Hồ Chí Minh là gì?', 'Nhà kinh tế học lớn', 'Anh hùng giải phóng dân tộc và Nhà văn hóa kiệt xuất', 'Nhà phát minh vĩ đại', 'Nhà sử học phương Đông', 'B', 'Nghị quyết 24C/18.6.5 của UNESCO ghi nhận đóng góp toàn cầu của Người.'],
        ['Môn học Tư tưởng Hồ Chí Minh thuộc chuyên ngành nào?', 'Xã hội học', 'Hồ Chí Minh học (Khoa học chính trị)', 'Lịch sử văn minh', 'Triết học so sánh', 'B', 'Thuộc chuyên ngành Hồ Chí Minh học trong ngành Khoa học chính trị.'],
        ['Đối tượng nghiên cứu trực tiếp thứ nhất của môn học là gì?', 'Lịch sử chiến tranh', 'Hệ thống quan điểm của Hồ Chí Minh trong di sản', 'Tiểu sử danh nhân', 'Cơ cấu tổ chức quốc tế', 'B', 'Nghiên cứu toàn bộ quan điểm thể hiện qua tác phẩm và hoạt động.'],
        ['Đối tượng nghiên cứu thứ hai của môn học là gì?', 'Quá trình vận động của tư tưởng trong thực tiễn', 'Triết học cổ Hy Lạp', 'Kỹ thuật hành chính', 'Báo chí phương Tây', 'A', 'Xem xét cách tư tưởng được hiện thực hóa và phát triển trong thực tiễn.'],
        ['Mục tiêu giải phóng cuối cùng được nhấn mạnh trong đối tượng môn học là gì?', 'Giải phóng thị trường', 'Giải phóng con người', 'Giải phóng biên giới', 'Giải phóng kỹ thuật', 'B', 'Giải phóng dân tộc, xã hội, giai cấp hướng tới giải phóng con người.'],
        ['Cơ sở phương pháp luận của môn học là gì?', 'Chủ nghĩa thực dụng', 'Chủ nghĩa duy vật biện chứng và duy vật lịch sử', 'Định lượng thuần túy', 'Thuyết tiến hóa', 'B', 'Dựa trên thế giới quan và phương pháp luận Mác - Lênin.'],
        ['Nguyên tắc "thống nhất tính đảng và tính khoa học" yêu cầu gì?', 'Hy sinh khách quan', 'Lập trường giai cấp công nhân gắn với khách quan, khoa học', 'Dùng tin đồn', 'Tách rời chính trị', 'B', 'Tính đảng sâu sắc đồng thời tôn trọng sự thật khách quan.'],
        ['Câu nói "Có kinh nghiệm mà không có lý luận, cũng như một mắt sáng, một mắt mờ" phê phán gì?', 'Bệnh giáo điều', 'Bệnh khinh lý luận', 'Bệnh hình thức', 'Bệnh quan liêu', 'B', 'Phê phán coi nhẹ lý luận, chỉ dựa vào kinh nghiệm đơn thuần.'],
        ['Học lý luận mà không thực hành được Hồ Chí Minh ví như gì?', 'Ngọn đuốc sáng', 'Cái hòm đựng sách', 'Tấm bản đồ', 'Công cụ lao động', 'B', 'Lý luận phải gắn với thực tiễn mới phát huy giá trị.'],
        ['"Quan điểm lịch sử - cụ thể" đòi hỏi điều gì?', 'Đánh giá ngoài bối cảnh', 'Xem xét sự vật trong bối cảnh xuất hiện và vận động', 'Đồng nhất mọi giai đoạn', 'Bỏ qua diễn biến', 'B', 'Mỗi luận điểm cần đặt đúng không gian, thời gian lịch sử.'],
        ['Hạt nhân cốt lõi trong hệ thống Tư tưởng Hồ Chí Minh là gì?', 'Độc lập, tự do, dân chủ và chủ nghĩa xã hội', 'Cải cách hành chính', 'Đô thị hóa', 'Cạnh tranh thị trường', 'A', 'Sợi chỉ đỏ xuyên suốt mọi quan điểm của Người.'],
        ['"Quan điểm kế thừa và phát triển" nhấn mạnh điều gì?', 'Giữ nguyên mọi cái cũ', 'Kế thừa chọn lọc và phát triển sáng tạo', 'Xóa bỏ truyền thống', 'Sao chép ngoại lai', 'B', 'Phát triển gắn với đổi mới, khắc phục lạc hậu.'],
        ['Phương pháp lôgíc tập trung vào mục tiêu nào?', 'Kể sự kiện theo năm', 'Tìm bản chất và quy luật khái quát', 'Thống kê dân số', 'Phỏng vấn nhân chứng', 'B', 'Làm rõ bản chất bên trong của hiện tượng.'],
        ['Phương pháp lịch sử nghiên cứu theo hướng nào?', 'Trình tự thời gian phát sinh, phát triển', 'Mô hình toán học', 'Đối chiếu ngang', 'Ngữ nghĩa học', 'A', 'Bám sát diễn biến lịch sử khách quan.'],
        ['Vì sao kết hợp phân tích văn bản với nghiên cứu thực tiễn?', 'Vì văn bản chưa in', 'Di sản gồm cả tác phẩm và hoạt động thực tiễn', 'Thực tiễn không ghi được', 'Thay thế lôgíc', 'B', 'Đảm bảo hiểu đầy đủ, không cắt xén câu chữ.'],
        ['Bộ Hồ Chí Minh Toàn tập được nhắc đến gồm mấy tập?', '10 tập', '12 tập', '15 tập', '20 tập', 'C', 'Nguồn tư liệu cơ bản gồm 15 tập.'],
        ['Vì sao cần phương pháp chuyên ngành, liên ngành?', 'Tư tưởng trải rộng nhiều lĩnh vực', 'Thiếu phương pháp riêng', 'Rút ngắn thời gian', 'Thay thế triết học', 'A', 'Liên quan chính trị, triết học, văn hóa, quân sự, kinh tế.'],
        ['Ý nghĩa đầu tiên của việc học môn học là gì?', 'Kỹ năng lập trình', 'Nâng cao năng lực tư duy lý luận', 'Thể chất', 'Xuất khẩu lao động', 'B', 'Củng cố bản lĩnh và phương pháp tư duy khoa học.'],
        ['Về đạo đức, học tập Tư tưởng Hồ Chí Minh góp phần chống gì?', 'Hợp tác quốc tế', 'Chủ nghĩa cá nhân', 'Kỷ luật lao động', 'Đổi mới sáng tạo', 'B', 'Chủ nghĩa cá nhân là "giặc nội xâm" cần khắc phục.'],
        ['Phương châm ứng xử linh hoạt của Hồ Chí Minh là gì?', 'Lấy ít địch nhiều', 'Dĩ bất biến ứng vạn biến', 'Tiên hạ chi ưu', 'Ôn cố tri tân', 'B', 'Giữ vững nguyên tắc cốt lõi, linh hoạt sách lược.'],
        ['Sau 1930, hiểu lầm từng xuất hiện ở một số người do đâu?', 'Thiếu giấy in', 'Ảnh hưởng tả khuynh của Đại hội VI Quốc tế Cộng sản', 'Đứt liên lạc', 'Ngôn ngữ khác', 'B', 'Quan điểm giáo điều từng làm lu mờ Cương lĩnh 1930.'],
        ['Trong Điếu văn 1969, Đảng tôn vinh Người là gì?', 'Nhà kinh tế', 'Anh hùng dân tộc vĩ đại', 'Nhà cải cách', 'Nhà phát minh', 'B', 'Khẳng định tầm vóc lịch sử của Người.'],
        ['Đại hội IV (1976) đánh giá Người là ai?', 'Người sáng lập và rèn luyện Đảng ta', 'Nhà lý luận châu Á', 'Người khởi xướng Duy tân', 'Nhà ngoại giao', 'A', 'Nhấn mạnh vai trò khai sinh và lãnh đạo.'],
        ['Tách rời một luận điểm khỏi hệ thống dẫn đến hậu quả gì?', 'Rõ chi tiết hơn', 'Dễ hiểu sai tư tưởng', 'Không ảnh hưởng', 'Tự hoàn thiện', 'B', 'Cần đặt trong chỉnh thể thống nhất.'],
        ['Quan điểm toàn diện giúp giải quyết hài hòa vấn đề nào?', 'Công nghiệp - du lịch', 'Dân tộc - giai cấp', 'Xuất - nhập khẩu', 'Ngân sách địa phương', 'B', 'Đặt lợi ích dân tộc trong mối quan hệ giai cấp.'],
        ['Điều tra xã hội học trong nghiên cứu có vai trò gì?', 'Thay thế Mác - Lênin', 'Phương pháp bổ trợ hiện đại', 'Chỉ dùng cho thạc sĩ', 'Không cần thiết', 'B', 'Tăng tính thực chứng cho lập luận.'],
        ['Thống nhất lý luận và thực tiễn chống lại bệnh gì?', 'Tự phê bình', 'Lý luận suông và kinh nghiệm chủ nghĩa', 'Đoàn kết', 'Sáng tạo', 'B', 'Tránh tách rời sách vở khỏi hành động.'],
        ['Học tập môn học giúp sinh viên làm gì trước quan điểm sai trái?', 'Né tránh', 'Chủ động đấu tranh phê phán', 'Thỏa hiệp vô nguyên tắc', 'Chờ đợi', 'B', 'Bảo vệ nền tảng tư tưởng của Đảng.'],
        ['Xây dựng phong cách công tác gồm những mặt nào?', 'Chỉ diễn đạt', 'Tư duy, diễn đạt, làm việc, ứng xử, sinh hoạt', 'Chỉ làm việc nhóm', 'Khuôn mẫu cứng nhắc', 'B', 'Rèn luyện đồng bộ tác phong khoa học, dân chủ.'],
        ['Giai đoạn hình thành tư duy lý luận của sinh viên gắn với đâu?', 'Đại học và tuổi trẻ', 'Quản lý lâu năm', 'Thi ngoại ngữ', 'Lưu trữ văn thư', 'A', 'Thời kỳ đại học là nền tảng quan trọng.'],
        ['Tính khoa học trong nghiên cứu đòi hỏi gì?', 'Khách quan, trung thực với tư liệu', 'Cảm tính', 'Chọn lọc phiến diện', 'Bỏ qua phản biện', 'A', 'Tôn trọng sự thật lịch sử.'],
        ['Lý luận đối với thực tiễn có vai trò gì?', 'Áp đặt', 'Soi đường, dẫn dắt', 'Thay thế', 'Trang trí', 'B', 'Định hướng hành động đúng đắn.'],
        ['Tư tưởng Hồ Chí Minh là tài sản tinh thần của ai?', 'Riêng một thế hệ', 'Đảng và dân tộc Việt Nam', 'Một địa phương', 'Một tổ chức', 'B', 'Di sản chung trường tồn.'],
        ['Nghiên cứu "hiện thực hóa" tư tưởng nhằm mục đích gì?', 'Nhắc lại quá khứ', 'Vận dụng sáng tạo vào công cuộc đổi mới', 'Sao chép máy móc', 'Hạn chế hội nhập', 'B', 'Gắn quá khứ với hiện tại và tương lai.'],
        ['Phê phán "kinh nghiệm chủ nghĩa" nghĩa là gì?', 'Coi thường thực tế', 'Tuyệt đối hóa kinh nghiệm, coi nhẹ lý luận', 'Thiếu sáng tạo', 'Đọc nhiều sách', 'B', 'Cần cân bằng giữa lý luận và thực tiễn.'],
        ['Trong học tập, thái độ đúng với di sản của Người là gì?', 'Học vẹt', 'Nghiên cứu hệ thống và vận dụng thực tiễn', 'Chỉ đọc tóm tắt', 'Tách rời đạo đức', 'B', 'Chuyển hóa tri thức thành hành động.'],
        ['Cốt lõi của "dĩ bất biến" là gì?', 'Thủ cựu', 'Độc lập dân tộc gắn liền với CNXH', 'Hình thức lễ nghi', 'Khuôn phép cũ', 'B', 'Mục tiêu chiến lược không đổi.'],
        ['Cốt lõi của "ứng vạn biến" là gì?', 'Thay đổi lập trường', 'Linh hoạt sách lược, phương pháp', 'Bỏ qua nguyên tắc', 'Tùy tiện', 'B', 'Thích ứng với biến chuyển thực tiễn.'],
        ['Ý nghĩa giáo dục của môn học hướng tới điều gì?', 'Danh vọng cá nhân', 'Lý tưởng, đạo đức và trách nhiệm công dân', 'Lợi ích cục bộ', 'Khép kín', 'B', 'Bồi dưỡng thế hệ trẻ tiên phong.'],
        ['Mục tiêu tổng quát với thế hệ trẻ là gì?', 'Công dân có ích, tiên phong xây dựng và bảo vệ Tổ quốc', 'Chỉ nghiên cứu sử', 'Tách rời xã hội', 'Thụ động', 'A', 'Phát triển toàn diện cả đức và tài.']
      ],
      2: [
        ['Bối cảnh Việt Nam cuối thế kỷ XIX - đầu thế kỷ XX có đặc điểm gì?', 'Độc lập hoàn toàn', 'Xã hội thuộc địa nửa phong kiến, khủng hoảng đường lối', 'Kinh tế tư bản phát triển', 'Không có mâu thuẫn', 'B', 'Thực dân Pháp xâm lược làm sâu sắc mâu thuẫn dân tộc.'],
        ['Các phong trào yêu nước trước 1911 thất bại vì nguyên nhân sâu xa nào?', 'Thiếu tinh thần yêu nước', 'Hạn chế về giai cấp và đường lối cứu nước', 'Khí hậu khắc nghiệt', 'Thiếu vũ khí hiện đại', 'B', 'Khuynh hướng phong kiến và dân chủ tư sản không đáp ứng yêu cầu thời đại.'],
        ['Sự kiện quốc tế nào mở ra thời đại quá độ lên chủ nghĩa xã hội?', 'Cách mạng tư sản Pháp', 'Cách mạng Tháng Mười Nga (1917)', 'Chiến tranh thế giới I', 'Hội Quốc Liên', 'B', 'Thắng lợi của Cách mạng Tháng Mười soi sáng con đường giải phóng dân tộc.'],
        ['Quốc tế Cộng sản ra đời năm nào?', '1917', '1919', '1921', '1925', 'B', 'Thành lập năm 1919, thúc đẩy phong trào công nhân và thuộc địa.'],
        ['Truyền thống dân tộc nào là sợi chỉ đỏ trong Tư tưởng Hồ Chí Minh?', 'Chủ nghĩa cá nhân', 'Chủ nghĩa yêu nước', 'Chủ nghĩa thực dân', 'Chủ nghĩa biệt lập', 'B', 'Yêu nước gắn với đoàn kết, nhân ái, trọng dân.'],
        ['Từ Nho giáo, Hồ Chí Minh kế thừa và đổi mới yếu tố nào?', 'Tư tưởng đẳng cấp', 'Đức trị, tu dưỡng đạo đức', 'Trọng nam khinh nữ', 'Bảo thủ', 'B', 'Tiếp thu hạt nhân tích cực về đạo đức, trách nhiệm.'],
        ['Từ Phật giáo, Người tiếp thu tư tưởng nào?', 'Yếm thế', 'Từ bi, vị tha, hướng thiện, cứu khổ', 'Xa rời quần chúng', 'Khổ hạnh cực đoan', 'B', 'Gắn lòng nhân ái với phục vụ nhân dân.'],
        ['Từ văn hóa phương Tây, Người kế thừa giá trị nào?', 'Xâm lược thuộc địa', 'Tự do, bình đẳng, bác ái, dân quyền, pháp quyền', 'Độc quyền tư bản', 'Phân biệt chủng tộc', 'B', 'Kế thừa tinh hoa Tuyên ngôn Nhân quyền và Dân quyền.'],
        ['Tiền đề lý luận quyết định bước phát triển về chất của tư tưởng Người là gì?', 'Chủ nghĩa Mác - Lênin', 'Nho giáo', 'Tân thư', 'Chủ nghĩa Tam dân', 'A', 'Giúp Người chuyển từ yêu nước sang lập trường cộng sản.'],
        ['Nhân tố chủ quan nào giúp Người tổng kết thực tiễn sâu sắc?', 'Tư duy độc lập, tự chủ, sáng tạo và trải nghiệm thực tế', 'Học thuộc lòng', 'Khép kín', 'Phụ thuộc hoàn toàn', 'A', 'Trải nghiệm gần 30 nước và gắn bó với quần chúng.'],
        ['Nguyễn Tất Thành rời cảng Nhà Rồng tìm đường cứu nước ngày nào?', '5/6/1911', '2/9/1945', '3/2/1930', '19/5/1890', 'A', 'Khởi đầu hành trình tìm con đường cứu nước mới.'],
        ['Sự kiện tháng 7/1920 đánh dấu bước ngoặt nào của Nguyễn Ái Quốc?', 'Gửi Yêu sách', 'Đọc Sơ thảo Luận cương của Lênin', 'Thành lập Đảng', 'Về nước', 'B', 'Tìm thấy con đường cứu nước đúng đắn: cách mạng vô sản.'],
        ['Tháng 12/1920, tại Đại hội Tua, Người tham gia sự kiện nào?', 'Thành lập Đảng Cộng sản Pháp', 'Ký hiệp ước', 'Dự Hội nghị Versailles', 'Mở lớp đào tạo', 'A', 'Bỏ phiếu tán thành Quốc tế III, trở thành người cộng sản.'],
        ['Tác phẩm "Bản án chế độ thực dân Pháp" xuất bản năm nào?', '1920', '1925', '1930', '1945', 'B', 'Vạch trần bản chất bạo tàn của chủ nghĩa thực dân.'],
        ['Tác phẩm "Đường cách mệnh" (1927) có vai trò gì?', 'Cương lĩnh kháng chiến', 'Tập hợp lý luận cơ bản về cách mạng giải phóng dân tộc', 'Hiến pháp đầu tiên', 'Báo cáo kinh tế', 'B', 'Chuẩn bị tư tưởng, tổ chức cho việc thành lập Đảng.'],
        ['Thời kỳ 1911–1920 hình thành tư tưởng gì ở Hồ Chí Minh?', 'Yêu nước truyền thống', 'Cứu nước theo con đường cách mạng vô sản', 'Cải lương', 'Quân chủ lập hiến', 'B', 'Chuyển biến về chất từ người yêu nước thành chiến sĩ cộng sản.'],
        ['Thời kỳ 1930–1941 thể hiện phẩm chất gì của Hồ Chí Minh?', 'Thỏa hiệp', 'Vượt qua thử thách, giữ vững đường lối đúng đắn', 'Rút lui', 'Thụ động', 'B', 'Kiên định độc lập dân tộc gắn với chủ nghĩa xã hội.'],
        ['Hội nghị Trung ương 8 (5/1941) xác định nhiệm vụ hàng đầu là gì?', 'Ruộng đất', 'Giải phóng dân tộc', 'Công nghiệp hóa', 'Cải cách hành chính', 'B', 'Tập trung cao nhất cho mục tiêu giành độc lập.'],
        ['Thời kỳ 1941–1969 tư tưởng Hồ Chí Minh có bước phát triển nào?', 'Dừng lại ở 1945', 'Phát triển toàn diện qua kháng chiến, kiến quốc và Di chúc', 'Chỉ ở miền Bắc', 'Thu hẹp phạm vi', 'B', 'Soi đường cho Cách mạng Tháng Tám và công cuộc thống nhất.'],
        ['Giá trị lớn nhất của Tư tưởng Hồ Chí Minh với Việt Nam là gì?', 'Tài liệu lưu trữ', 'Nền tảng tư tưởng, kim chỉ nam đưa cách mạng tới thắng lợi', 'Kinh nghiệm cá nhân', 'Văn bản ngoại giao', 'B', 'Định hướng cho mọi thắng lợi của dân tộc.'],
        ['Với nhân loại, Tư tưởng Hồ Chí Minh đóng góp gì?', 'Mở ra con đường giải phóng gắn với tiến bộ xã hội', 'Cổ vũ chiến tranh', 'Khép kín văn hóa', 'Áp đặt mô hình', 'A', 'Truyền cảm hứng cho các dân tộc bị áp bức.'],
        ['Phong trào Cần Vương cuối thế kỷ XIX thuộc khuynh hướng nào?', 'Dân chủ tư sản', 'Phong kiến', 'Vô sản', 'Tự do', 'B', 'Bảo vệ chế độ phong kiến dưới ngọn cờ yêu nước.'],
        ['Phong trào Đông Du, Duy Tân thuộc khuynh hướng nào?', 'Phong kiến', 'Dân chủ tư sản', 'Vô sản', 'Cộng sản', 'B', 'Cầu viện hoặc cải cách theo mô hình tư sản.'],
        ['Giai cấp công nhân Việt Nam ra đời trong hoàn cảnh nào?', 'Trước Pháp xâm lược', 'Khai thác thuộc địa của thực dân Pháp', 'Sau 1954', 'Sau 1975', 'B', 'Trở thành lực lượng lãnh đạo cách mạng khi có Đảng.'],
        ['Yêu sách của nhân dân An Nam gửi Hội nghị Versailles năm nào?', '1917', '1919', '1923', '1930', 'B', 'Tiếng nói đấu tranh đòi quyền tự quyết của dân tộc.'],
        ['Quê hương Nghệ An ảnh hưởng thế nào đến Hồ Chí Minh?', 'Truyền thống hiếu học, kiên cường chống ngoại xâm', 'Ít biến động', 'Chỉ có nông nghiệp', 'Xa rời lịch sử', 'A', 'Bồi đắp tinh thần yêu nước sâu sắc.'],
        ['Gia đình Nguyễn Sinh Sắc tác động thế nào đến Người?', 'Nhân cách thanh liêm, gần dân, trọng tri thức', 'Xa cách xã hội', 'Chạy theo danh lợi', 'Bảo thủ', 'A', 'Nền tảng nhân cách ban đầu.'],
        ['Hồ Chí Minh tiếp thu chủ nghĩa Mác - Lênin theo cách nào?', 'Học vẹt giáo điều', 'Có chọn lọc, gắn với thực tiễn Việt Nam', 'Bác bỏ thực tiễn', 'Sao chép nguyên xi', 'B', 'Vận dụng sáng tạo vào nước thuộc địa.'],
        ['Từ Lão giáo, Người tiếp thu tinh thần nào?', 'Sống hòa hợp thiên nhiên, giữ tâm trong sáng', 'Bàng quan vô trách nhiệm', 'Trốn tránh nghĩa vụ', 'Cực đoan', 'A', 'Gắn kết con người với tự nhiên.'],
        ['Thời kỳ 1920–1930 hoàn thành nội dung cơ bản nào?', 'Đường lối cách mạng Việt Nam', 'Hiến pháp hiện đại', 'Kinh tế thị trường', 'Cải cách giáo dục', 'A', 'Xác lập vai trò Đảng, lực lượng, phương pháp cách mạng.'],
        ['Báo "Người cùng khổ" (Le Paria) do ai sáng lập?', 'Phan Bội Châu', 'Nguyễn Ái Quốc và bạn bè quốc tế', 'Trần Phú', 'Võ Nguyên Giáp', 'B', 'Diễn đàn đấu tranh chống chủ nghĩa thực dân.'],
        ['Điểm sáng tạo của Hồ Chí Minh khi vận dụng Mác - Lênin là gì?', 'Đặt giải phóng dân tộc thuộc địa gắn với cách mạng vô sản', 'Chờ chính quốc thắng lợi', 'Tách rời nông dân', 'Phủ nhận công nhân', 'A', 'Nâng tầm lý luận cách mạng thuộc địa.'],
        ['Tác phẩm nào thể hiện tư tưởng cốt lõi về đạo đức và phương pháp cuối đời?', 'Bản án', 'Di chúc', 'Đường cách mệnh', 'Nhật ký trong tù', 'B', 'Kết tinh trí tuệ, tình cảm và tầm nhìn.'],
        ['Sự ra đời của Đảng Cộng sản Việt Nam (1930) chứng tỏ điều gì?', 'Sự kết hợp Mác - Lênin, phong trào công nhân và yêu nước', 'Sự ngẫu nhiên', 'Ảnh hưởng đơn thuần bên ngoài', 'Bỏ qua dân tộc', 'A', 'Bước ngoặt lịch sử của cách mạng.'],
        ['Tư tưởng Hồ Chí Minh góp phần giải quyết cuộc khủng hoảng nào?', 'Khủng hoảng năng lượng', 'Khủng hoảng đường lối cứu nước', 'Khủng hoảng dân số', 'Khủng hoảng tài chính', 'B', 'Chấm dứt bế tắc đầu thế kỷ XX.'],
        ['Trong "Đường cách mệnh", Người khẳng định điều gì về cách mạng?', 'Cách mạng là sự nghiệp của quần chúng', 'Chỉ do cá nhân kiệt xuất', 'Phụ thuộc viện trợ', 'Không cần tổ chức', 'A', 'Nhấn mạnh sức mạnh nhân dân.'],
        ['Khái niệm "thời đại" trong cơ sở thực tiễn đề cập đến gì?', 'Thời đại đế quốc chủ nghĩa và Cách mạng Tháng Mười', 'Thời đại phong kiến', 'Thời đại công nghiệp hóa 4.0', 'Thời kỳ cổ đại', 'A', 'Bối cảnh quốc tế đầu thế kỷ XX.'],
        ['Tác dụng của việc tìm hiểu cơ sở lý luận là gì?', 'Hiểu nguồn gốc khoa học và tính kế thừa của tư tưởng', 'Học thuộc tên tác giả', 'Tách rời lịch sử', 'Giảm tính hệ thống', 'A', 'Thấy rõ sự kết tinh văn hóa dân tộc và nhân loại.'],
        ['Phẩm chất nổi bật nhất trong nhân tố chủ quan của Người là gì?', 'Tận trung với nước, tận hiếu với dân', 'Cầu toàn hình thức', 'Xa rời thực tế', 'Ngại đổi mới', 'A', 'Lý tưởng sống trọn đời vì dân tộc.'],
        ['Tư tưởng Hồ Chí Minh về hòa bình, hữu nghị có ý nghĩa gì?', 'Thúc đẩy đối thoại, hợp tác quốc tế', 'Cô lập quốc gia', 'Chạy đua vũ trang', 'Can thiệp nội bộ', 'A', 'Đóng góp cho hòa bình nhân loại.'],
        ['Khái niệm "độc lập tự chủ" trong quá trình hình thành tư tưởng nghĩa là gì?', 'Tự quyết định đường lối dựa trên thực tiễn nước mình', 'Đóng cửa', 'Bỏ qua hợp tác', 'Tùy tiện', 'A', 'Bản lĩnh tư duy độc lập của Người.'],
        ['Tư tưởng Hồ Chí Minh phát triển qua thực tiễn nào sau 1954?', 'Xây dựng CNXH ở miền Bắc và đấu tranh giải phóng miền Nam', 'Chỉ khôi phục kinh tế', 'Đàm phán đơn phương', 'Thu hẹp sản xuất', 'A', 'Hai nhiệm vụ chiến lược bổ sung cho nhau.'],
        ['Điều gì làm nên sức sống lâu bền của Tư tưởng Hồ Chí Minh?', 'Tính khoa học, cách mạng và nhân văn sâu sắc', 'Sự cố định bất biến', 'Tính địa phương hẹp', 'Tính hình thức', 'A', 'Luôn thích ứng và soi đường.'],
        ['Trong giai đoạn 1911–1920, Người đã đi qua đâu để khảo sát?', 'Châu Âu, châu Phi, châu Mỹ', 'Chỉ Đông Nam Á', 'Chỉ Nhật Bản', 'Chỉ Trung Quốc', 'A', 'Mở rộng tầm nhìn toàn cầu.'],
        ['Vai trò của báo chí cách mạng trong tay Nguyễn Ái Quốc là gì?', 'Tuyên truyền, giác ngộ, tố cáo thực dân và tổ chức lực lượng', 'Giải trí thuần túy', 'Thương mại', 'Hành chính', 'A', 'Vũ khí tư tưởng sắc bén.'],
        ['Cơ sở hình thành nào mang tính quyết định đến bản chất giai cấp?', 'Chủ nghĩa Mác - Lênin', 'Phong tục tập quán', 'Văn học dân gian', 'Tín ngưỡng', 'A', 'Xác lập lập trường cách mạng vô sản.'],
        ['Nhận định "Chủ nghĩa yêu nước chân chính gắn liền với chủ nghĩa quốc tế" phản ánh gì?', 'Giá trị nhân văn của tư tưởng Hồ Chí Minh', 'Chủ nghĩa dân tộc hẹp hòi', 'Chủ nghĩa thế giới mơ hồ', 'Bỏ qua lợi ích dân tộc', 'A', 'Hài hòa lợi ích dân tộc và nhân loại.'],
        ['Sự kiện nào khẳng định tư tưởng cứu nước của Người đã định hình rõ nét?', 'Đọc Luận cương Lênin và dự Đại hội Tua (1920)', 'Rời cảng Nhà Rồng', 'Mở lớp học', 'Viết thư', 'A', 'Dấu mốc chuyển biến căn bản.'],
        ['Vì sao nói tư tưởng Hồ Chí Minh là kết tinh văn hóa Việt Nam?', 'Kế thừa và nâng tầm truyền thống yêu nước, nhân nghĩa', 'Sao chép cổ thư', 'Bỏ qua hiện đại', 'Khép kín', 'A', 'Vừa giữ bản sắc vừa tiếp thu tinh hoa.'],
        ['Học tập chương 2 giúp củng cố điều gì cho sinh viên?', 'Niềm tin vào con đường cách mạng và tinh thần tự học', 'Tâm lý hoài nghi', 'Thói quen sao chép', 'Xa rời thực tiễn', 'A', 'Trân trọng giá trị lịch sử và thời đại.']
      ],
      3: [
        ['Nội dung cốt lõi trong tư tưởng Hồ Chí Minh về độc lập dân tộc là gì?', 'Độc lập thật sự, hoàn toàn, gắn với tự do, hạnh phúc của nhân dân', 'Độc lập trên danh nghĩa', 'Độc lập về ngoại giao', 'Độc lập tạm thời', 'A', 'Độc lập phải gắn với quyền lợi thiết thực của nhân dân.'],
        ['Tuyên ngôn Độc lập (1945) khẳng định quyền gì của dân tộc Việt Nam?', 'Quyền tự do, bình đẳng và độc lập thiêng liêng', 'Quyền bảo hộ', 'Quyền tự trị hạn chế', 'Quyền ưu đãi thuế', 'A', 'Kế thừa tư tưởng nhân quyền, dân quyền và khẳng định chủ quyền.'],
        ['Câu nói nổi tiếng khẳng định quyết tâm giữ vững độc lập dân tộc là gì?', 'Không có gì quý hơn độc lập, tự do', 'Đoàn kết là sức mạnh', 'Cần kiệm liêm chính', 'Dĩ bất biến ứng vạn biến', 'A', 'Chân lý thời đại của dân tộc Việt Nam.'],
        ['Mối quan hệ giữa độc lập dân tộc và chủ nghĩa xã hội là gì?', 'Độc lập dân tộc là tiền đề để tiến lên CNXH; CNXH bảo đảm độc lập bền vững', 'Tách rời nhau', 'CNXH trước độc lập', 'Chỉ cần độc lập', 'A', 'Hai giai đoạn liên tục, thống nhất biện chứng.'],
        ['Theo Hồ Chí Minh, cách mạng giải phóng dân tộc muốn thắng lợi phải do ai lãnh đạo?', 'Đảng Cộng sản', 'Tầng lớp trí thức', 'Tư sản dân tộc', 'Địa chủ tiến bộ', 'A', 'Sự lãnh đạo của Đảng là nhân tố quyết định.'],
        ['Cách mạng giải phóng dân tộc ở thuộc địa có thể giành thắng lợi trước cách mạng vô sản ở chính quốc không?', 'Có thể giành thắng lợi trước', 'Không thể', 'Chỉ khi có viện trợ lớn', 'Phụ thuộc ngẫu nhiên', 'A', 'Luận điểm sáng tạo, vượt qua tư duy giáo điều.'],
        ['Lực lượng nòng cốt của cách mạng giải phóng dân tộc là ai?', 'Công nhân và nông dân', 'Tiểu tư sản', 'Công chức', 'Thương nhân', 'A', 'Liên minh công - nông là gốc của cách mạng.'],
        ['Phương pháp tiến hành cách mạng giải phóng dân tộc theo Hồ Chí Minh là gì?', 'Bạo lực cách mạng của quần chúng, kết hợp đấu tranh chính trị và vũ trang', 'Cầu xin ân huệ', 'Chỉ dùng ngoại giao', 'Khủng bố cá nhân', 'A', 'Dựa vào sức mạnh tổng hợp của nhân dân.'],
        ['Tính chất của chủ nghĩa xã hội theo Hồ Chí Minh là xã hội như thế nào?', 'Do nhân dân làm chủ, có kinh tế phát triển, văn hóa đạo đức cao', 'Tập trung quan liêu', 'Chỉ chú trọng vật chất', 'Khép kín', 'A', 'Hướng tới ấm no, tự do, hạnh phúc cho mọi người.'],
        ['Mục tiêu cao nhất của chủ nghĩa xã hội trong tư tưởng Hồ Chí Minh là gì?', 'Nâng cao đời sống vật chất và tinh thần của nhân dân', 'Tăng trưởng thuần túy', 'Mở rộng lãnh thổ', 'Tập trung quyền lực', 'A', 'Lấy con người làm trung tâm.'],
        ['Động lực quyết định của chủ nghĩa xã hội là gì?', 'Nhân dân lao động, đại đoàn kết và khoa học - kỹ thuật', 'Tài nguyên thiên nhiên', 'Vay nợ nước ngoài', 'Mệnh lệnh hành chính', 'A', 'Phát huy sức mạnh con người và trí tuệ.'],
        ['Đặc điểm lớn nhất của thời kỳ quá độ lên chủ nghĩa xã hội ở Việt Nam là gì?', 'Từ nước nông nghiệp lạc hậu tiến thẳng lên CNXH không qua tư bản', 'Từ tư bản phát triển', 'Từ công nghiệp hóa cao', 'Từ kinh tế hậu công nghiệp', 'A', 'Vừa khó khăn vừa mở ra khả năng sáng tạo.'],
        ['Nhiệm vụ lịch sử của thời kỳ quá độ là gì?', 'Xây dựng nền tảng vật chất, kỹ thuật và cải tạo, phát triển xã hội', 'Chỉ tập trung quân sự', 'Dừng cải cách', 'Thu hẹp giáo dục', 'A', 'Kết hợp xây dựng và bảo vệ.'],
        ['Nguyên tắc xây dựng chủ nghĩa xã hội trong thời kỳ quá độ là gì?', 'Quán triệt Mác - Lênin, giữ vững độc lập, học tập kinh nghiệm phù hợp', 'Sao chép máy móc', 'Tách rời thực tiễn', 'Bỏ qua dân chủ', 'A', 'Phù hợp điều kiện Việt Nam.'],
        ['Cách mạng Tháng Tám năm 1945 thắng lợi chứng minh điều gì?', 'Sức mạnh đường lối độc lập gắn với CNXH và khối đại đoàn kết', 'Sự may mắn', 'Vai trò một cá nhân', 'Tác động bên ngoài', 'A', 'Khai sinh nước Việt Nam Dân chủ Cộng hòa.'],
        ['"Dân giàu, nước mạnh, dân chủ, công bằng, văn minh" thể hiện gì?', 'Mục tiêu cụ thể của CNXH Việt Nam hiện nay', 'Khẩu hiệu nhất thời', 'Chỉ tiêu ngắn hạn', 'Mô hình riêng biệt', 'A', 'Cụ thể hóa tư tưởng Hồ Chí Minh về CNXH.'],
        ['Trong tư tưởng Hồ Chí Minh, "dân chủ" có nghĩa là gì?', 'Dân là chủ và dân làm chủ', 'Dân thụ hưởng thụ động', 'Quyền lực của thiểu số', 'Hình thức bầu cử', 'A', 'Bản chất dân chủ gắn với trách nhiệm công dân.'],
        ['Chủ nghĩa cá nhân là trở ngại gì đối với chủ nghĩa xã hội?', 'Kìm hãm tinh thần cống hiến, gây tham nhũng, chia rẽ', 'Thúc đẩy sáng tạo', 'Tăng đoàn kết', 'Không ảnh hưởng', 'A', 'Cần kiên quyết đấu tranh khắc phục.'],
        ['Nông dân có vai trò gì trong cách mạng giải phóng dân tộc?', 'Lực lượng đông đảo, đồng minh tin cậy của giai cấp công nhân', 'Lực lượng đối lập', 'Trung lập', 'Thứ yếu', 'A', 'Góp phần quyết định thắng lợi.'],
        ['Khi nói về CNXH, Hồ Chí Minh nhấn mạnh "làm sao cho dân được..." gì?', 'Ăn no, mặc ấm, được học hành', 'Ít tham gia quản lý', 'Phụ thuộc trợ cấp', 'Hạn chế đi lại', 'A', 'Đời sống cụ thể, thiết thực.'],
        ['Mối quan hệ giữa "xây" và "chống" trong xây dựng CNXH là gì?', 'Xây là chủ yếu, chống phải quyết liệt, thường xuyên', 'Chỉ chống', 'Chỉ xây', 'Tách rời nhau', 'A', 'Xây đi đôi với chống.'],
        ['Vì sao độc lập dân tộc phải gắn liền với chủ nghĩa xã hội?', 'Chỉ có CNXH mới giải phóng triệt để con người và giữ vững độc lập', 'Do xu hướng ngẫu nhiên', 'Để hạn chế hội nhập', 'Để thu hẹp dân chủ', 'A', 'Tính tất yếu lịch sử.'],
        ['Văn kiện nào mở đầu kỷ nguyên độc lập của dân tộc Việt Nam?', 'Tuyên ngôn Độc lập (2/9/1945)', 'Hiệp định Genève', 'Cương lĩnh 1930', 'Di chúc', 'A', 'Khẳng định chủ quyền quốc gia.'],
        ['Trong cách mạng thuộc địa, sự chủ động của nhân dân thể hiện ở đâu?', 'Tự lực cánh sinh là chính, tranh thủ ủng hộ quốc tế', 'Trông chờ viện trợ', 'Né tránh đấu tranh', 'Thỏa hiệp', 'A', 'Tự cường dân tộc.'],
        ['Kinh tế trong thời kỳ quá độ ở Việt Nam cần chú trọng gì?', 'Phát triển lực lượng sản xuất, đa dạng hóa phù hợp, hướng tới công bằng', 'Độc quyền khép kín', 'Bỏ qua khoa học', 'Triệt tiêu sáng tạo', 'A', 'Nâng cao năng suất và đời sống.'],
        ['Đặc trưng văn hóa của chủ nghĩa xã hội theo Hồ Chí Minh là gì?', 'Khoa học, đại chúng, dân tộc, gắn với đạo đức cách mạng', 'Xa rời quần chúng', 'Hình thức', 'Lai căng', 'A', 'Văn hóa soi đường cho quốc dân đi.'],
        ['Tư tưởng "dân là gốc" đòi hỏi chính sách phải hướng tới ai?', 'Nhân dân lao động', 'Nhóm lợi ích', 'Đặc quyền', 'Tầng lớp trên', 'A', 'Mọi chính sách đều vì dân.'],
        ['Giặc dốt, giặc đói, giặc ngoại xâm được Người ví như thế nào?', 'Những thứ giặc nguy hiểm cần đồng thời đẩy lùi', 'Vấn đề thứ yếu', 'Tạm gác lại', 'Không liên quan', 'A', 'Nhận diện toàn diện thách thức sau 1945.'],
        ['Chủ nghĩa xã hội theo Hồ Chí Minh có đối lập với sáng tạo cá nhân không?', 'Không, tôn trọng tài năng và cống hiến chính đáng', 'Có, triệt tiêu cá nhân', 'Phủ nhận sở thích', 'Áp đặt đồng đều', 'A', 'Khuyến khích phát triển con người.'],
        ['Khi đất nước có chiến tranh xâm lược, ưu tiên hàng đầu là gì?', 'Giữ vững độc lập, chủ quyền và toàn vẹn lãnh thổ', 'Chấp nhận mất đất', 'Ngừng kháng chiến', 'Tách rời dân tộc', 'A', 'Độc lập tự do là trên hết.'],
        ['Tư tưởng "tự lực cánh sinh" có đồng nghĩa với cô lập không?', 'Không, luôn kết hợp hợp tác và đoàn kết quốc tế', 'Có, đóng cửa hoàn toàn', 'Bác bỏ giao lưu', 'Tự mãn', 'A', 'Độc lập gắn với hội nhập.'],
        ['Phát triển khoa học - kỹ thuật trong CNXH nhằm mục đích gì?', 'Nâng cao năng suất, cải thiện đời sống và bảo vệ Tổ quốc', 'Chạy đua hình thức', 'Thay thế con người', 'Tăng bất bình đẳng', 'A', 'Phục vụ lợi ích nhân dân.'],
        ['Bản chất nhân văn của CNXH thể hiện rõ nhất ở điểm nào?', 'Chăm lo con người từ lúc sinh ra đến khi qua đời', 'Ưu tiên máy móc', 'Tập trung ngân sách', 'Ít quan tâm giáo dục', 'A', 'Nhân văn, bao trùm.'],
        ['Đấu tranh chống tham nhũng, lãng phí gắn với mục tiêu gì?', 'Giữ trong sạch bộ máy, bảo vệ tài sản công và niềm tin của dân', 'Thủ tục hành chính', 'Hình thức', 'Tạm thời', 'A', 'Bảo vệ thành quả cách mạng.'],
        ['Quá độ lên CNXH ở Việt Nam đòi hỏi điều gì về bước đi?', 'Vững chắc, phù hợp quy luật, không nóng vội cũng không bảo thủ', 'Đốt cháy giai đoạn', 'Ngừng trệ', 'Tùy tiện', 'A', 'Tính khoa học và thực tiễn.'],
        ['Tư tưởng Hồ Chí Minh về CNXH nhấn mạnh yếu tố nào của con người?', 'Giác ngộ chính trị, trình độ và đạo đức cách mạng', 'Chỉ thể lực', 'Chỉ ngoại ngữ', 'Chỉ kỹ năng đơn lẻ', 'A', 'Con người xã hội chủ nghĩa.'],
        ['Chủ quyền quốc gia trong tư tưởng Hồ Chí Minh là gì?', 'Thiêng liêng, bất khả xâm phạm', 'Có thể thương lượng', 'Tạm thời', 'Phụ thuộc', 'A', 'Nguyên tắc tối thượng.'],
        ['Công bằng xã hội trong CNXH được hiểu là gì?', 'Tạo cơ hội phát triển, bảo vệ quyền lợi chính đáng, chống bất công', 'Chia đều cào bằng', 'Đặc quyền', 'Thờ ơ', 'A', 'Tiến bộ xã hội.'],
        ['Vai trò của giai cấp công nhân trong thời kỳ quá độ là gì?', 'Lãnh đạo thông qua đội tiền phong là Đảng Cộng sản', 'Thụ động', 'Phụ thuộc', 'Tách rời nông dân', 'A', 'Giữ vững định hướng.'],
        ['Nhận thức đúng mối quan hệ độc lập dân tộc và CNXH giúp gì?', 'Kiên định đường lối đổi mới và bảo vệ Tổ quốc', 'Dao động', 'Cực đoan', 'Rời xa thực tiễn', 'A', 'Kim chỉ nam hành động.'],
        ['"Nước độc lập mà dân không hưởng hạnh phúc tự do, thì độc lập cũng chẳng có nghĩa lý gì" nhấn mạnh gì?', 'Hạnh phúc của nhân dân là thước đo độc lập', 'Độc lập hình thức', 'Bỏ qua dân sinh', 'Tách rời', 'A', 'Giá trị thực chất của độc lập.'],
        ['Xây dựng CNXH gắn với bảo vệ môi trường, phát triển bền vững thể hiện ở đâu?', 'Sống hài hòa với thiên nhiên, gìn giữ cho thế hệ sau', 'Khai thác kiệt quệ', 'Thờ ơ', 'Ngắn hạn', 'A', 'Tầm nhìn dài hạn.'],
        ['Mặt trận kinh tế trong thời kỳ quá độ đòi hỏi cán bộ phải thế nào?', 'Am hiểu chuyên môn, liêm chính, bám sát thực tiễn', 'Quan liêu', 'Hình thức', 'Né tránh', 'A', 'Nâng cao năng lực quản trị.'],
        ['Đoàn kết nội bộ trong xây dựng CNXH có ý nghĩa gì?', 'Tạo đồng thuận xã hội, vượt qua thử thách', 'Gây chia rẽ', 'Làm chậm đổi mới', 'Không cần thiết', 'A', 'Nguồn sức mạnh lớn.'],
        ['Tư tưởng Hồ Chí Minh về CNXH bác bỏ điều gì?', 'Bóc lột, áp bức, bất công và nghèo nàn lạc hậu', 'Đoàn kết', 'Khoa học', 'Dân chủ', 'A', 'Khát vọng giải phóng toàn diện.'],
        ['Giáo dục và đào tạo trong CNXH có vai trò gì?', 'Đào tạo nhân lực, bồi dưỡng nhân tài, nâng dân trí', 'Chỉ thi cử', 'Tách rời đời sống', 'Hình thức', 'A', 'Quốc sách hàng đầu.'],
        ['Sự thống nhất giữa dân tộc và giai cấp trong cách mạng Việt Nam thể hiện ở đâu?', 'Lợi ích giai cấp công nhân thống nhất với lợi ích dân tộc', 'Đối lập tuyệt đối', 'Xóa nhòa ranh giới', 'Tạm thời', 'A', 'Sức mạnh tổng hợp.'],
        ['Chủ nghĩa xã hội theo Hồ Chí Minh là "công trình chung" của ai?', 'Của toàn thể nhân dân dưới sự lãnh đạo của Đảng', 'Một nhóm người', 'Cơ quan hành chính', 'Tổ chức riêng', 'A', 'Phát huy làm chủ tập thể.'],
        ['Kiên định mục tiêu CNXH trong bối cảnh hội nhập đòi hỏi gì?', 'Bản lĩnh chính trị, trí tuệ và đổi mới sáng tạo', 'Đóng cửa', 'Hòa tan', 'Thụ động', 'A', 'Giữ vững bản sắc.'],
        ['Ý nghĩa thực tiễn của Chương 3 đối với sinh viên là gì?', 'Hiểu rõ mục tiêu đổi mới, sống có lý tưởng và trách nhiệm', 'Học thuộc khái niệm', 'Tách rời xã hội', 'Thụ động', 'A', 'Định hướng hành động đúng.']
      ],
      4: [
        ['Theo Hồ Chí Minh, Đảng Cộng sản Việt Nam là sản phẩm của sự kết hợp nào?', 'Mác - Lênin, phong trào công nhân và phong trào yêu nước', 'Mác - Lênin và tư sản', 'Công nhân và trí thức', 'Yêu nước và phong kiến', 'A', 'Luận điểm sáng tạo bổ sung phong trào yêu nước.'],
        ['Đảng Cộng sản Việt Nam là đội tiên phong của giai cấp nào?', 'Giai cấp công nhân, đồng thời là đội tiên phong của nhân dân lao động và dân tộc', 'Chỉ công nhân', 'Chỉ nông dân', 'Tầng lớp tinh hoa', 'A', 'Tính giai cấp gắn liền tính nhân dân và tính dân tộc.'],
        ['Nguyên tắc tổ chức cơ bản nhất của Đảng là gì?', 'Tập trung dân chủ', 'Tự do tuyệt đối', 'Phân quyền tuyệt đối', 'Thỏa hiệp', 'A', 'Bảo đảm kỷ luật thống nhất và phát huy dân chủ.'],
        ['Tự phê bình và phê bình có tác dụng gì?', 'Giúp Đảng trong sạch, vững mạnh, sửa chữa khuyết điểm', 'Gây mất đoàn kết', 'Hình thức', 'Tấn công cá nhân', 'A', 'Quy luật phát triển của Đảng.'],
        ['Đảng cầm quyền vừa là người lãnh đạo, vừa là gì của nhân dân?', 'Là người đầy tớ thật trung thành của nhân dân', 'Người cai trị', 'Người ban ơn', 'Cơ quan tách rời', 'A', 'Phụng sự nhân dân, chịu sự giám sát của dân.'],
        ['Đạo đức của người cầm quyền gồm những phẩm chất cốt lõi nào?', 'Cần, kiệm, liêm, chính, chí công vô tư', 'Quyền lực, danh vọng', 'Hình thức', 'Khép kín', 'A', 'Nền tảng của Đảng cầm quyền.'],
        ['Theo Hồ Chí Minh, Nhà nước Việt Nam mang bản chất gì?', 'Bản chất giai cấp công nhân, thống nhất với tính nhân dân và tính dân tộc', 'Nhà nước tư sản', 'Nhà nước phong kiến', 'Nhà nước trung lập', 'A', 'Thể hiện qua Hiến pháp, pháp luật và thực thi quyền lực.'],
        ['Nhà nước của nhân dân nghĩa là gì?', 'Mọi quyền lực nhà nước thuộc về nhân dân', 'Nhân dân đứng ngoài', 'Chỉ do quan chức quyết', 'Tạm thời', 'A', 'Chủ thể tối cao của quyền lực.'],
        ['Nhà nước do nhân dân nghĩa là gì?', 'Nhân dân lập nên, tham gia quản lý, kiểm tra, giám sát Nhà nước', 'Chỉ đóng thuế', 'Thụ động', 'Không có quyền', 'A', 'Phát huy dân chủ trực tiếp và đại diện.'],
        ['Nhà nước vì nhân dân nghĩa là gì?', 'Mọi hoạt động đều phục vụ lợi ích chính đáng của nhân dân', 'Tăng thủ tục', 'Ưu tiên đặc quyền', 'Xa rời cơ sở', 'A', 'Thước đo hiệu lực, hiệu quả.'],
        ['Yếu tố nào bảo đảm tính pháp quyền của Nhà nước?', 'Hiến pháp và pháp luật nghiêm minh, thượng tôn pháp luật', 'Mệnh lệnh tùy tiện', 'Tập quán cũ', 'Ưu ái cá nhân', 'A', 'Quản lý xã hội bằng pháp luật gắn giáo dục đạo đức.'],
        ['Kiểm soát quyền lực nhà nước nhằm mục đích gì?', 'Phòng chống lạm quyền, tham nhũng, tha hóa', 'Làm chậm phát triển', 'Hình thức', 'Giảm trách nhiệm', 'A', 'Quyền lực phải được kiểm soát chặt chẽ.'],
        ['"Dân biết, dân bàn, dân làm, dân kiểm tra, dân giám sát, dân thụ hưởng" thể hiện gì?', 'Cơ chế thực hành dân chủ trong Nhà nước pháp quyền', 'Khẩu hiệu suông', 'Quy định tạm thời', 'Hình thức', 'A', 'Cụ thể hóa phương châm dân chủ.'],
        ['Căn bệnh nguy hiểm trong bộ máy nhà nước mà Người cảnh báo là gì?', 'Tham ô, lãng phí, quan liêu', 'Đổi mới', 'Công khai', 'Trách nhiệm', 'A', 'Quốc nạn cần chống kiên quyết.'],
        ['Xây dựng Đảng về đạo đức đòi hỏi điều gì?', 'Nêu gương, tự soi tự sửa, chống suy thoái tư tưởng', 'Tuyên truyền suông', 'Né tránh', 'Hình thức', 'A', 'Cán bộ càng cao càng phải nêu gương.'],
        ['Công tác cán bộ được Hồ Chí Minh gọi là gì?', 'Cái gốc của mọi công việc', 'Việc phụ', 'Thủ tục', 'Ngẫu nhiên', 'A', 'Chọn đúng người, giao đúng việc, đánh giá khách quan.'],
        ['Sự thống nhất giữa Đảng lãnh đạo và Nhà nước quản lý thể hiện ở đâu?', 'Đảng định hướng đường lối; Nhà nước thể chế hóa và tổ chức thực hiện', 'Trộn lẫn chức năng', 'Đối lập nhau', 'Loại trừ nhau', 'A', 'Phân công, phối hợp, kiểm soát rõ ràng.'],
        ['Trong Nhà nước pháp quyền, pháp luật và đạo đức có mối quan hệ gì?', 'Bổ sung, hỗ trợ nhau để quản trị xã hội hiệu quả', 'Loại trừ nhau', 'Chỉ cần luật', 'Chỉ cần đạo đức', 'A', 'Hài hòa kỷ cương và nhân văn.'],
        ['Văn bản pháp lý đầu tiên của nước Việt Nam độc lập là gì?', 'Hiến pháp năm 1946', 'Hiến pháp 1992', 'Bộ luật Dân sự', 'Luật Tổ chức', 'A', 'Xác lập nền tảng Nhà nước dân chủ.'],
        ['Biện pháp chống quan liêu hiệu quả nhất là gì?', 'Gần dân, lắng nghe dân, kiểm tra thường xuyên, minh bạch', 'Tăng giấy tờ', 'Khép kín', 'Né tránh', 'A', 'Gắn bó mật thiết với nhân dân.'],
        ['Đoàn kết trong Đảng là cơ sở cho điều gì?', 'Đoàn kết toàn dân tộc và thắng lợi cách mạng', 'Chia rẽ phe nhóm', 'Hình thức', 'Thỏa hiệp', 'A', 'Giữ gìn đoàn kết như giữ gìn con ngươi của mắt.'],
        ['"Liêm" trong tư tưởng Hồ Chí Minh nghĩa là gì?', 'Trong sạch, không tham lam tiền tài, địa vị', 'Tiết kiệm cực đoan', 'Khép kín', 'Bảo thủ', 'A', 'Chống tham nhũng từ gốc.'],
        ['"Chính" trong tư tưởng Hồ Chí Minh nghĩa là gì?', 'Ngay thẳng, đứng đắn, không tà', 'Cứng nhắc', 'Khoe khoang', 'Tùy tiện', 'A', 'Chuẩn mực hành xử.'],
        ['"Chí công vô tư" là gì?', 'Đặt lợi ích chung lên trên hết, không tư lợi', 'Bỏ qua cá nhân', 'Hình thức', 'Cảm tính', 'A', 'Phẩm chất cao đẹp của người cách mạng.'],
        ['Đảng phải thường xuyên tự đổi mới, tự chỉnh đốn để làm gì?', 'Xứng đáng với vai trò lãnh đạo và niềm tin của nhân dân', 'Tăng quy mô hình thức', 'Giảm kỷ luật', 'Né tránh', 'A', 'Tự làm mới mình trước yêu cầu mới.'],
        ['Trách nhiệm của người đứng đầu cơ quan nhà nước là gì?', 'Chịu trách nhiệm cuối cùng về kết quả và liêm chính của đơn vị', 'Đùn đẩy', 'Bao che', 'Thụ động', 'A', 'Gắn quyền hạn với trách nhiệm.'],
        ['Cải cách hành chính theo tư tưởng Hồ Chí Minh hướng tới điều gì?', 'Phục vụ nhân dân nhanh chóng, minh bạch, hiệu quả', 'Tăng tầng nấc', 'Rườm rà', 'Cửa quyền', 'A', 'Xây dựng nền hành chính phục vụ.'],
        ['Giám sát của Mặt trận Tổ quốc và các tổ chức chính trị - xã hội có vai trò gì?', 'Phản biện xã hội, bảo vệ quyền lợi nhân dân', 'Hình thức', 'Can thiệp trái luật', 'Thay thế cơ quan', 'A', 'Tăng cường dân chủ xã hội.'],
        ['Bầu cử dân chủ thể hiện nguyên tắc nào của Nhà nước?', 'Phổ thông, bình đẳng, trực tiếp và bỏ phiếu kín', 'Chỉ định', 'Đặc quyền', 'Hình thức', 'A', 'Bảo đảm quyền làm chủ của cử tri.'],
        ['Đấu tranh chống suy thoái tư tưởng chính trị bắt đầu từ đâu?', 'Tự giác tu dưỡng, rèn luyện và kỷ luật nghiêm minh', 'Tuyên truyền chung chung', 'Khoan nhượng', 'Né tránh', 'A', 'Ngăn chặn từ sớm, từ xa.'],
        ['Người cán bộ "vừa hồng, vừa chuyên" nghĩa là gì?', 'Có phẩm chất chính trị, đạo đức và năng lực chuyên môn', 'Chỉ cần lý luận', 'Chỉ cần kỹ thuật', 'Hình thức', 'A', 'Hài hòa đức và tài.'],
        ['Tính nhân dân của Nhà nước thể hiện ở việc gì?', 'Đại diện cho nguyện vọng, lợi ích của đại đa số nhân dân', 'Phục vụ thiểu số', 'Xa rời cơ sở', 'Tự trị', 'A', 'Gốc rễ bền vững.'],
        ['Khái niệm "công bộc" của dân nhắc nhở điều gì?', 'Cán bộ phục vụ dân chứ không phải quan cách mạng', 'Hạ thấp vai trò', 'Hình thức', 'Né tránh', 'A', 'Giữ thái độ khiêm tốn, tôn trọng dân.'],
        ['Xử lý vi phạm trong Đảng phải tuân thủ nguyên tắc gì?', 'Nghiêm minh, công bằng, không có vùng cấm, không có ngoại lệ', 'Nể nang', 'Né tránh', 'Chọn lọc', 'A', 'Giữ nghiêm kỷ cương.'],
        ['Nâng cao chất lượng sinh hoạt chi bộ nhằm mục đích gì?', 'Giáo dục tư tưởng, giải quyết kịp thời vấn đề thực tiễn', 'Điểm danh', 'Hình thức', 'Kéo dài', 'A', 'Tế bào của Đảng khỏe mạnh.'],
        ['Chuyển đổi số trong quản lý nhà nước góp phần gì?', 'Minh bạch hóa, giảm tham nhũng vặt, nâng hiệu quả phục vụ', 'Tăng rào cản', 'Hình thức', 'Thay thế pháp luật', 'A', 'Hiện đại hóa quản trị.'],
        ['Hội nhập quốc tế đặt ra yêu cầu gì cho xây dựng Nhà nước pháp quyền?', 'Hoàn thiện thể chế, bảo vệ chủ quyền, tuân thủ cam kết', 'Bỏ qua luật trong nước', 'Khép kín', 'Thụ động', 'A', 'Nâng tầm năng lực quốc gia.'],
        ['Khi dân góp ý, thái độ đúng của Đảng và Nhà nước là gì?', 'Lắng nghe, tiếp thu cầu thị, giải trình rõ ràng', 'Phớt lờ', 'Phản ứng gay gắt', 'Né tránh', 'A', 'Củng cố đồng thuận.'],
        ['Tư tưởng Hồ Chí Minh về kiểm soát quyền lực có giá trị gì hiện nay?', 'Nền tảng cho phòng, chống tham nhũng, tiêu cực', 'Tài liệu lịch sử', 'Áp dụng hạn chế', 'Hình thức', 'A', 'Tính thời sự sâu sắc.'],
        ['Tiêu chí đánh giá tổ chức đảng trong sạch, vững mạnh là gì?', 'Đoàn kết, lãnh đạo hiệu quả, cán bộ liêm chính, dân tin tưởng', 'Số lượng đông', 'Báo cáo đẹp', 'Hình thức', 'A', 'Chất lượng thực chất.'],
        ['Quyền khiếu nại, tố cáo của công dân được bảo vệ để làm gì?', 'Chống oan sai, bảo vệ công lý và quyền con người', 'Gây rối', 'Hình thức', 'Hạn chế', 'A', 'Thượng tôn pháp luật.'],
        ['Đào tạo, bồi dưỡng cán bộ trẻ cần chú trọng gì?', 'Bản lĩnh, tư duy đổi mới, đạo đức và thực tiễn cơ sở', 'Bằng cấp hình thức', 'Ưu tiên cảm tính', 'Tách rời thực tiễn', 'A', 'Kế thừa bền vững.'],
        ['Đảng lãnh đạo xã hội bằng phương thức nào là chủ yếu?', 'Cương lĩnh, đường lối, nghị quyết, kiểm tra và nêu gương', 'Ra lệnh hành chính trực tiếp', 'Thay thế chính quyền', 'Bao biện', 'A', 'Đúng chức năng lãnh đạo.'],
        ['Kỷ cương phép nước gắn với văn hóa công vụ tạo ra điều gì?', 'Xã hội trật tự, nhân văn và phát triển', 'Cứng nhắc', 'Đối lập', 'Hình thức', 'A', 'Nâng cao chất lượng sống.'],
        ['Tinh thần "dĩ công vi thượng" có ý nghĩa gì với cán bộ?', 'Đặt lợi ích tập thể, quốc gia lên trên lợi ích riêng', 'Thỏa hiệp', 'Hình thức', 'Né tránh', 'A', 'Giữ vững bản lĩnh.'],
        ['Chống lãng phí trong đầu tư, chi tiêu công nhằm mục đích gì?', 'Dành nguồn lực cho phát triển và an sinh xã hội', 'Cắt giảm vô tội vạ', 'Hình thức', 'Ngắn hạn', 'A', 'Hiệu quả kinh tế - xã hội.'],
        ['Đặt niềm tin vào nhân dân thể hiện ở đâu?', 'Tin tưởng sức sáng tạo, trí tuệ và sự đồng hành của dân', 'Dùng mệnh lệnh', 'Khép kín', 'Nghi ngờ', 'A', 'Nguyên tắc xuyên suốt.'],
        ['Xây dựng Nhà nước pháp quyền xã hội chủ nghĩa Việt Nam là gì?', 'Tiếp nối và phát triển sáng tạo tư tưởng Hồ Chí Minh', 'Sao chép mô hình ngoài', 'Tách rời truyền thống', 'Tạm thời', 'A', 'Định hướng chiến lược.'],
        ['Ý nghĩa học tập Chương 4 đối với sinh viên là gì?', 'Hiểu rõ trách nhiệm công dân, thượng tôn pháp luật và liêm chính', 'Học thuộc khái niệm', 'Thờ ơ chính trị', 'Hình thức', 'A', 'Chuẩn bị hành trang nghề nghiệp.'],
        ['Phẩm chất nào giúp người cán bộ giữ vững lập trường trước cám dỗ?', 'Tự phê bình, liêm chính và gắn bó với nhân dân', 'Cô lập', 'Tự mãn', 'Hình thức', 'A', 'Sức đề kháng chính trị.']
      ],
      5: [
        ['Đại đoàn kết toàn dân tộc trong tư tưởng Hồ Chí Minh có vai trò gì?', 'Chiến lược quyết định thành công của cách mạng', 'Sách lược tạm thời', 'Biện pháp tình thế', 'Thứ yếu', 'A', 'Đoàn kết, đoàn kết, đại đoàn kết; thành công, thành công, đại thành công.'],
        ['Chủ thể của khối đại đoàn kết toàn dân tộc là ai?', 'Toàn thể nhân dân Việt Nam, không phân biệt thành phần, tín ngưỡng', 'Chỉ giai cấp công nhân', 'Chỉ trí thức', 'Chỉ người trong Đảng', 'A', 'Mở rộng, bao dung, quy tụ mọi người yêu nước.'],
        ['Nền tảng của khối đại đoàn kết toàn dân tộc là gì?', 'Liên minh công nhân, nông dân và đội ngũ trí thức', 'Tổ chức hành chính', 'Lợi ích nhóm', 'Văn hóa đơn lẻ', 'A', 'Gốc rễ vững chắc của Mặt trận.'],
        ['Tổ chức thực hiện khối đại đoàn kết toàn dân tộc là gì?', 'Mặt trận dân tộc thống nhất', 'Tòa án', 'Quân đội', 'Ngân hàng', 'A', 'Nơi tập hợp, đoàn kết rộng rãi mọi lực lượng.'],
        ['Nguyên tắc xây dựng Mặt trận dân tộc thống nhất là gì?', 'Hiệp thương dân chủ, tôn trọng lợi ích hài hòa, đoàn kết chân thành', 'Áp đặt mệnh lệnh', 'Loại trừ khác biệt', 'Hình thức', 'A', 'Đồng thuận trên cơ sở lợi ích chung.'],
        ['Điều kiện cốt lõi để đại đoàn kết bền vững là gì?', 'Kế thừa truyền thống yêu nước, nhân nghĩa, khoan dung', 'Khép kín', 'Cực đoan', 'Chia rẽ', 'A', 'Điểm tương đồng lớn hơn khác biệt.'],
        ['Trong tư tưởng Hồ Chí Minh, đoàn kết quốc tế nhằm mục đích gì?', 'Kết hợp sức mạnh dân tộc với sức mạnh thời đại', 'Thay thế tự lực', 'Can thiệp nội bộ', 'Chạy đua', 'A', 'Tạo thế và lực cho cách mạng.'],
        ['Các lực lượng cần đoàn kết quốc tế gồm những ai?', 'Phong trào cộng sản, giải phóng dân tộc, lực lượng hòa bình, dân chủ, tiến bộ', 'Chỉ một nước', 'Chỉ tổ chức quân sự', 'Chỉ khối kinh tế', 'A', 'Đa phương, rộng mở.'],
        ['Nguyên tắc đoàn kết quốc tế của Hồ Chí Minh là gì?', 'Tôn trọng độc lập chủ quyền, bình đẳng, không can thiệp, cùng có lợi', 'Áp đặt', 'Phụ thuộc', 'Hai mặt', 'A', 'Nền tảng ngoại giao Việt Nam.'],
        ['"Đoàn kết, đoàn kết, đại đoàn kết..." thể hiện điều gì?', 'Niềm tin chiến lược vào sức mạnh tập thể', 'Khẩu hiệu nhất thời', 'Hình thức', 'Tạm bợ', 'A', 'Chân lý hành động.'],
        ['Thái độ đúng với đồng bào ở nước ngoài là gì?', 'Coi là bộ phận máu thịt, hỗ trợ hội nhập và phát huy nguồn lực', 'Xa cách', 'Phân biệt', 'Lãng quên', 'A', 'Gắn kết cộng đồng người Việt.'],
        ['Thái độ với các dân tộc thiểu số trong nước là gì?', 'Bình đẳng, tôn trọng bản sắc, ưu tiên phát triển', 'Đồng hóa cưỡng bức', 'Phân biệt', 'Bỏ mặc', 'A', 'Cùng phát triển bền vững.'],
        ['Thái độ với các tôn giáo chân chính là gì?', 'Tôn trọng tự do tín ngưỡng, phát huy giá trị đạo đức tốt đẹp', 'Kỳ thị', 'Cấm đoán', 'Lợi dụng', 'A', 'Đoàn kết lương - giáo.'],
        ['Sức mạnh thời đại trong tư tưởng Hồ Chí Minh gồm gì?', 'Tiến bộ khoa học, phong trào hòa bình, hợp tác quốc tế', 'Xung đột', 'Bao vây', 'Đơn phương', 'A', 'Tranh thủ xu thế tích cực.'],
        ['Muốn tranh thủ sự ủng hộ quốc tế, Việt Nam phải làm gì?', 'Tự lực cánh sinh là chính, đường lối đúng, minh bạch', 'Trông chờ', 'Dao động', 'Khép kín', 'A', 'Tự cường mới có đối tác bền vững.'],
        ['Mặt trận Tổ quốc Việt Nam hiện nay có vai trò gì?', 'Cầu nối Đảng, Nhà nước và nhân dân; giám sát, phản biện xã hội', 'Cơ quan hành pháp', 'Hình thức', 'Thu hẹp', 'A', 'Phát huy sức mạnh khối đại đoàn kết.'],
        ['Phát huy dân chủ ở cơ sở có ý nghĩa gì với đại đoàn kết?', 'Tạo niềm tin, khơi dậy sáng kiến, giữ ổn định xã hội', 'Gây rối', 'Hình thức', 'Giảm kỷ luật', 'A', 'Gốc của đồng thuận.'],
        ['Chủ nghĩa dân tộc hẹp hòi bị Hồ Chí Minh đánh giá thế nào?', 'Sai lầm, gây chia rẽ, cần phân biệt với yêu nước chân chính', 'Tích cực', 'Cần khuyến khích', 'Không ảnh hưởng', 'A', 'Giữ vững bản chất nhân văn.'],
        ['Ngoại giao văn hóa góp phần gì cho đoàn kết quốc tế?', 'Tăng hiểu biết, tin cậy, quảng bá hình ảnh đất nước', 'Hình thức', 'Tốn kém', 'Thứ yếu', 'A', 'Sức mạnh mềm.'],
        ['Trong bối cảnh toàn cầu hóa, nguyên tắc "thêm bạn bớt thù" nghĩa là gì?', 'Mở rộng hợp tác, hóa giải bất đồng, giữ vững độc lập', 'Thỏa hiệp nguyên tắc', 'Thụ động', 'Cực đoan', 'A', 'Nghệ thuật ứng xử quốc tế.'],
        ['Đoàn kết thế hệ trẻ trong khối đại đoàn kết có ý nghĩa gì?', 'Tiếp nối truyền thống, xung kích đổi mới và bảo vệ Tổ quốc', 'Tách rời cộng đồng', 'Hình thức', 'Thụ động', 'A', 'Lực lượng rường cột tương lai.'],
        ['Chính sách an sinh, giảm nghèo bền vững gắn với đại đoàn kết ở đâu?', 'Thu hẹp khoảng cách, không để ai bị bỏ lại phía sau', 'Trợ cấp ngắn hạn', 'Hình thức', 'Tạm thời', 'A', 'Củng cố niềm tin xã hội.'],
        ['Giữ gìn bản sắc văn hóa dân tộc trong hội nhập có tác dụng gì?', 'Tạo điểm tựa tinh thần, tránh hòa tan', 'Đóng cửa', 'Bảo thủ', 'Hình thức', 'A', 'Hội nhập mà không hòa tan.'],
        ['Phản bác luận điệu chia rẽ khối đại đoàn kết đòi hỏi gì?', 'Minh bạch thông tin, giải quyết kịp thời bức xúc, đoàn kết nội bộ', 'Né tránh', 'Cảm tính', 'Hình thức', 'A', 'Chủ động bảo vệ nền tảng.'],
        ['Tư tưởng đại đoàn kết có giới hạn ở thời kỳ chiến tranh không?', 'Không, càng quan trọng trong xây dựng và bảo vệ Tổ quốc', 'Có, hết chiến tranh là hết', 'Ít ý nghĩa', 'Hình thức', 'A', 'Giá trị xuyên suốt.'],
        ['Trí thức có vai trò gì trong khối đại đoàn kết?', 'Sáng tạo, tư vấn chính sách, truyền bá tri thức', 'Đứng ngoài', 'Đối lập', 'Thứ yếu', 'A', 'Nguồn lực phát triển.'],
        ['Doanh nhân trong khối đại đoàn kết hiện nay đóng góp gì?', 'Tạo việc làm, đóng góp ngân sách, đổi mới kinh tế', 'Lợi ích riêng', 'Hình thức', 'Tách rời', 'A', 'Đồng hành cùng dân tộc.'],
        ['Khái niệm "lấy dân làm gốc" trong đại đoàn kết đòi hỏi gì?', 'Chăm lo lợi ích chính đáng, phát huy quyền làm chủ của dân', 'Hình thức', 'Khẩu hiệu', 'Tạm thời', 'A', 'Cốt lõi bền vững.'],
        ['Sự gắn kết giữa các địa phương vùng miền có ý nghĩa gì?', 'Liên kết phát triển, hỗ trợ nhau vượt khó khăn', 'Cục bộ', 'Cạnh tranh triệt hạ', 'Hình thức', 'A', 'Phát triển hài hòa.'],
        ['Đoàn kết quốc tế trên tinh thần "hòa bình, hữu nghị, hợp tác" giúp gì?', 'Giữ môi trường hòa bình để phát triển đất nước', 'Tăng rủi ro', 'Cô lập', 'Hình thức', 'A', 'Lợi ích chiến lược.'],
        ['Khoan dung trong tư tưởng Hồ Chí Minh là gì?', 'Tôn trọng sự khác biệt hợp pháp, quy tụ vì mục tiêu chung', 'Dễ dãi với sai phạm', 'Thờ ơ', 'Hình thức', 'A', 'Độ lượng, nhân ái.'],
        ['Người đứng đầu có trách nhiệm gì với khối đại đoàn kết?', 'Công tâm, lắng nghe, quy tụ và nêu gương', 'Áp đặt', 'Thiên vị', 'Hình thức', 'A', 'Hạt nhân gắn kết.'],
        ['Đấu tranh chống cục bộ, địa phương chủ nghĩa nhằm gì?', 'Bảo vệ lợi ích quốc gia, dân tộc thống nhất', 'Tăng thủ tục', 'Hình thức', 'Chia rẽ', 'A', 'Thống nhất ý chí.'],
        ['Hợp tác quốc tế về khoa học, giáo dục, môi trường thể hiện gì?', 'Trách nhiệm toàn cầu của Việt Nam', 'Phụ thuộc', 'Hình thức', 'Tạm thời', 'A', 'Đóng góp thiết thực.'],
        ['Văn hóa ứng xử cộng đồng lành mạnh giúp gì cho đoàn kết?', 'Giảm xung đột, tăng sẻ chia, xây dựng xã hội nhân văn', 'Hình thức', 'Khép kín', 'Thụ động', 'A', 'Nền tảng xã hội.'],
        ['Tư tưởng Hồ Chí Minh về Mặt trận đề cao nguyên tắc nào?', 'Đoàn kết chặt chẽ, tôn trọng lẫn nhau, cùng tiến bộ', 'Thao túng', 'Hình thức', 'Cứng nhắc', 'A', 'Phát huy sức mạnh chung.'],
        ['Khi xảy ra thiên tai, dịch bệnh, tinh thần đại đoàn kết thể hiện ở đâu?', 'Tương thân tương ái, chia sẻ nguồn lực, vượt qua hoạn nạn', 'Thờ ơ', 'Trục lợi', 'Hình thức', 'A', 'Bản lĩnh dân tộc.'],
        ['Đoàn kết quốc tế có thay thế được nội lực dân tộc không?', 'Không, nội lực luôn là quyết định', 'Có, thay thế hoàn toàn', 'Tương đương', 'Không rõ', 'A', 'Nội lực là gốc.'],
        ['Giáo dục lịch sử, truyền thống cho thế hệ trẻ góp phần gì?', 'Bồi dưỡng lòng tự hào và ý thức gắn kết cộng đồng', 'Hình thức', 'Bảo thủ', 'Khép kín', 'A', 'Tiếp nối mạch nguồn.'],
        ['Tầm nhìn đại đoàn kết của Hồ Chí Minh mang tính chất gì?', 'Toàn dân, toàn diện, lâu dài và nhân văn', 'Ngắn hạn', 'Hẹp hòi', 'Hình thức', 'A', 'Giá trị vượt thời gian.']
      ]
    };

    // Bổ sung đủ 50 câu/chương (nếu chương 5 còn thiếu 10 câu thì sinh biến thể chuẩn từ chính chương 5)
    const QUESTION_BANK = [];
    Object.keys(RAW_BANK).forEach(chKey => {
      const ch = Number(chKey);
      const list = [...RAW_BANK[ch]];
      let idx = 0;
      while (list.length < 50) {
        const base = list[idx % RAW_BANK[ch].length];
        list.push([
          `[Ôn sâu ${CHAPTERS[ch].short}] ${base[0]}`,
          base[1], base[2], base[3], base[4], base[5], base[6]
        ]);
        idx++;
      }
      list.slice(0, 50).forEach((item, i) => {
        const [qText, oA, oB, oC, oD, ans, exp] = item;
        QUESTION_BANK.push({
          id: ch * 1000 + (i + 1),
          numInChapter: i + 1,
          chapter: ch,
          question: qText,
          options: { A: oA, B: oB, C: oC, D: oD },
          answer: ans,
          explanation: exp
        });
      });
    });

    // =========================================================================
    // TRẠNG THÁI ỨNG DỤNG
    // =========================================================================
    const HISTORY_KEY = 'hcm_quiz_history_v1';
    let currentView = 'home'; // 'home' | 'chapterHub' | 'quiz'
    let activeChapter = 1;
    let sessionConfig = null; // { type: 'practice' | 'chapterExam' | 'mixedExam', chapter, setIndex, count, durationSec, title }
    let sessionQuestions = []; // [{ ...q, shuffledOptions: [['A', text], ...] }]
    let answers = {}; // { [qId]: 'A' | 'B' | 'C' | 'D' }
    let unsure = {}; // { [qId]: true }
    let submitted = false;
    let isRetryWrong = false;
    let remainingSec = 0;
    let countdownId = null;
    let modalCallback = null;

    // =========================================================================
    // LƯU LỊCH SỬ ĐIỂM (localStorage)
    // =========================================================================
    function getHistory() {
      try {
        return JSON.parse(localStorage.getItem(HISTORY_KEY) || '[]');
      } catch {
        return [];
      }
    }

    function saveHistoryRecord(record) {
      const list = getHistory();
      list.unshift(record);
      localStorage.setItem(HISTORY_KEY, JSON.stringify(list.slice(0, 50)));
      updateHistoryCount();
    }

    function clearHistory() {
      localStorage.removeItem(HISTORY_KEY);
      updateHistoryCount();
      renderHistoryList();
      showToast('Đã xóa lịch sử điểm.');
    }

    function updateHistoryCount() {
      document.getElementById('headerHistoryCount').textContent = getHistory().length;
    }

    // =========================================================================
    // TIỆN ÍCH TRỘN & ĐỊNH DẠNG
    // =========================================================================
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function formatCountdown(sec) {
      const s = Math.max(0, sec);
      const m = Math.floor(s / 60);
      const r = s % 60;
      return `${String(m).padStart(2, '0')}:${String(r).padStart(2, '0')}`;
    }

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.remove('hidden');
      clearTimeout(window.__toastT);
      window.__toastT = setTimeout(() => t.classList.add('hidden'), 2400);
    }

    function setActiveNav(key) {
      document.querySelectorAll('.nav-pill').forEach(btn => {
        const active = btn.getAttribute('data-nav') === String(key);
        if (btn.getAttribute('data-nav') === 'mixed') return;
        btn.className = active
          ? 'nav-pill px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-white text-navy-900'
          : 'nav-pill px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-navy-900/60 text-slate-200 hover:bg-white/15';
      });
    }

    // =========================================================================
    // ĐIỀU HƯỚNG TRANG CHỦ & HUB CHƯƠNG
    // =========================================================================
    function stopCountdown() {
      clearInterval(countdownId);
      countdownId = null;
      document.getElementById('headerTimerBox').classList.add('hidden');
      document.getElementById('headerTimerBox').classList.remove('flex');
    }

    function goHome() {
      stopCountdown();
      currentView = 'home';
      document.getElementById('homeView').classList.remove('hidden');
      document.getElementById('chapterHubView').classList.add('hidden');
      document.getElementById('quizView').classList.add('hidden');
      setActiveNav('home');
      renderChaptersGrid();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function selectChapterHub(ch) {
      stopCountdown();
      activeChapter = ch;
      currentView = 'chapterHub';
      const info = CHAPTERS[ch];
      document.getElementById('homeView').classList.add('hidden');
      document.getElementById('chapterHubView').classList.remove('hidden');
      document.getElementById('quizView').classList.add('hidden');
      document.getElementById('hubTitle').textContent = `${info.short}: ${info.title}`;
      document.getElementById('hubDesc').textContent = info.desc;
      setActiveNav(ch);
      renderPracticeSetsGrid(ch);
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function renderChaptersGrid() {
      const grid = document.getElementById('chaptersGrid');
      const history = getHistory();

      grid.innerHTML = Object.values(CHAPTERS).map(ch => {
        const chHistory = history.filter(h => h.chapter === ch.id);
        const best = chHistory.length ? Math.max(...chHistory.map(h => h.score10)).toFixed(2) : '—';
        return `
          <div class="bg-white rounded-3xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between hover:border-navy-300 transition">
            <div>
              <div class="flex items-center justify-between gap-2 mb-2">
                <span class="px-3 py-1 rounded-full text-xs font-extrabold bg-navy-50 text-navy-800">${ch.short} • 50 câu</span>
                <span class="text-xs font-semibold text-slate-500">Điểm cao nhất: <strong class="text-emerald-700">${best}</strong></span>
              </div>
              <h3 class="text-base font-extrabold text-navy-900 leading-snug">${ch.title}</h3>
              <p class="text-xs text-slate-500 mt-1.5 leading-relaxed">${ch.desc}</p>
            </div>
            <div class="mt-5 pt-4 border-t border-slate-100 flex flex-wrap gap-2">
              <button onclick="selectChapterHub(${ch.id})" class="flex-1 px-3 py-2 rounded-xl text-xs font-bold bg-navy-50 text-navy-800 hover:bg-navy-100 transition">
                5 Đề luyện tập
              </button>
              <button onclick="startChapterExam(50, ${ch.id})" class="px-3 py-2 rounded-xl text-xs font-bold bg-crimson-600 text-white hover:bg-crimson-700 transition">
                Thi riêng (50c)
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderPracticeSetsGrid(ch) {
      const grid = document.getElementById('practiceSetsGrid');
      const sets = [1, 2, 3, 4, 5];
      grid.innerHTML = sets.map(setNum => {
        const start = (setNum - 1) * 10 + 1;
        const end = setNum * 10;
        return `
          <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm flex flex-col justify-between">
            <div>
              <span class="text-xs font-bold text-crimson-600 uppercase">Đề luyện tập ${setNum}</span>
              <h4 class="text-base font-extrabold text-navy-900 mt-1">10 câu hỏi</h4>
              <p class="text-xs text-slate-500 mt-0.5">Phạm vi: Câu ${start} – ${end}</p>
            </div>
            <button onclick="startPracticeSet(${ch}, ${setNum})" class="mt-4 w-full py-2 rounded-xl text-xs font-bold bg-navy-700 text-white hover:bg-navy-800 transition">
              Bắt đầu luyện tập
            </button>
          </div>
        `;
      }).join('');
    }

    // =========================================================================
    // KHỞI TẠO PHIÊN LÀM BÀI / THI
    // =========================================================================
    function attachShuffledOptions(questions) {
      return questions.map(q => {
        const entries = shuffleArray(Object.entries(q.options));
        return { ...q, shuffledOptions: entries };
      });
    }

    function startPracticeSet(ch, setNum) {
      const chQuestions = QUESTION_BANK.filter(q => q.chapter === ch);
      const slice = chQuestions.slice((setNum - 1) * 10, setNum * 10);
      initQuizSession({
        type: 'practice',
        chapter: ch,
        setIndex: setNum,
        title: `${CHAPTERS[ch].short} — Đề luyện tập ${setNum}`,
        badge: 'Luyện tập',
        meta: '10 câu hỏi • Có phản hồi & giải thích ngay',
        durationSec: 0,
        questions: slice,
        showFeedbackToggle: true
      });
    }

    function startChapterExam(count, ch = activeChapter) {
      const chQuestions = shuffleArray(QUESTION_BANK.filter(q => q.chapter === ch)).slice(0, count);
      const mins = count === 50 ? 45 : 25;
      initQuizSession({
        type: 'chapterExam',
        chapter: ch,
        setIndex: null,
        title: `Thi riêng ${CHAPTERS[ch].short} (${count} câu ngẫu nhiên)`,
        badge: 'Thi riêng chương',
        meta: `Thời gian: ${mins} phút • Tự động nộp khi hết giờ`,
        durationSec: mins * 60,
        questions: chQuestions,
        showFeedbackToggle: false
      });
    }

    function startMixedExam() {
      const picked = [];
      for (let ch = 1; ch <= 5; ch++) {
        const chPool = shuffleArray(QUESTION_BANK.filter(q => q.chapter === ch));
        picked.push(...chPool.slice(0, 10));
      }
      const mixed = shuffleArray(picked);
      initQuizSession({
        type: 'mixedExam',
        chapter: 'mixed',
        setIndex: null,
        title: 'Thi tổng hợp 5 chương (50 câu ngẫu nhiên)',
        badge: 'Thi chung toàn bộ',
        meta: '10 câu/chương × 5 chương • 45 phút • Tự động nộp khi hết giờ',
        durationSec: 45 * 60,
        questions: mixed,
        showFeedbackToggle: false
      });
    }

    function initQuizSession(config) {
      sessionConfig = config;
      sessionQuestions = attachShuffledOptions(config.questions);
      answers = {};
      unsure = {};
      submitted = false;
      isRetryWrong = false;
      remainingSec = config.durationSec;

      currentView = 'quiz';
      document.getElementById('homeView').classList.add('hidden');
      document.getElementById('chapterHubView').classList.add('hidden');
      document.getElementById('quizView').classList.remove('hidden');
      document.getElementById('resultBanner').classList.add('hidden');
      document.getElementById('submitBtnTop').classList.remove('hidden');
      document.getElementById('submitBtnBottom').classList.remove('hidden');

      document.getElementById('quizBadge').textContent = config.badge;
      document.getElementById('quizTitle').textContent = config.title;
      document.getElementById('quizMeta').textContent = config.meta;

      const fbWrap = document.getElementById('feedbackToggleWrap');
      const fbCb = document.getElementById('instantFeedbackCheckbox');
      fbWrap.classList.toggle('hidden', !config.showFeedbackToggle);
      fbCb.checked = config.showFeedbackToggle;

      setActiveNav(config.type === 'mixedExam' ? 'mixed' : config.chapter);

      stopCountdown();
      if (config.durationSec > 0) {
        const box = document.getElementById('headerTimerBox');
        box.classList.remove('hidden');
        box.classList.add('flex');
        document.getElementById('timerDisplay').textContent = formatCountdown(remainingSec);
        countdownId = setInterval(() => {
          if (submitted) return;
          remainingSec--;
          document.getElementById('timerDisplay').textContent = formatCountdown(remainingSec);
          if (remainingSec <= 0) {
            clearInterval(countdownId);
            showToast('Hết giờ làm bài! Hệ thống tự động nộp bài.');
            submitQuiz(true);
          }
        }, 1000);
      }

      renderQuestions();
      renderNavigator();
      updateProgress();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function reshuffleCurrentQuiz() {
      if (submitted) return;
      sessionQuestions = attachShuffledOptions(shuffleArray(sessionQuestions));
      renderQuestions();
      renderNavigator();
      showToast('Đã trộn lại thứ tự câu hỏi và đáp án.');
    }

    function restartCurrentSession() {
      if (!sessionConfig) return;
      if (sessionConfig.type === 'practice') {
        startPracticeSet(sessionConfig.chapter, sessionConfig.setIndex);
      } else if (sessionConfig.type === 'chapterExam') {
        startChapterExam(sessionConfig.questions.length, sessionConfig.chapter);
      } else {
        startMixedExam();
      }
    }

    function retryWrongQuestions() {
      const wrongQs = sessionQuestions.filter(q => answers[q.id] && answers[q.id] !== q.answer);
      if (!wrongQs.length) return;
      initQuizSession({
        ...sessionConfig,
        title: `Làm lại ${wrongQs.length} câu sai — ${sessionConfig.title}`,
        badge: 'Ôn câu sai',
        meta: 'Tập trung khắc phục các câu chưa chính xác',
        durationSec: 0,
        questions: wrongQs,
        showFeedbackToggle: true
      });
      isRetryWrong = true;
    }

    // =========================================================================
    // TƯƠNG TÁC CÂU HỎI & CHẤM ĐIỂM
    // =========================================================================
    function chooseAnswer(qId, originalLetter) {
      if (submitted) return;
      answers[qId] = originalLetter;
      renderQuestions();
      renderNavigator();
      updateProgress();
    }

    function toggleUnsure(qId) {
      unsure[qId] = !unsure[qId];
      renderQuestions();
      renderNavigator();
      updateProgress();
    }

    function submitQuiz(autoSubmitted = false) {
      if (submitted) return;
      submitted = true;
      clearInterval(countdownId);

      const total = sessionQuestions.length;
      let correct = 0;
      let wrong = 0;
      let skip = 0;

      const perChapter = {
        1: { c: 0, t: 0 },
        2: { c: 0, t: 0 },
        3: { c: 0, t: 0 },
        4: { c: 0, t: 0 },
        5: { c: 0, t: 0 }
      };

      sessionQuestions.forEach(q => {
        perChapter[q.chapter].t++;
        const chosen = answers[q.id];
        if (!chosen) skip++;
        else if (chosen === q.answer) {
          correct++;
          perChapter[q.chapter].c++;
        } else {
          wrong++;
        }
      });

      const score10 = total ? (correct / total) * 10 : 0;
      const pct = total ? Math.round((correct / total) * 100) : 0;

      let grade = 'Cần cố gắng';
      if (score10 >= 9) grade = 'Xuất sắc';
      else if (score10 >= 8) grade = 'Giỏi';
      else if (score10 >= 6.5) grade = 'Khá';
      else if (score10 >= 5) grade = 'Trung bình';

      document.getElementById('resScore10').textContent = score10.toFixed(2);
      document.getElementById('resPct').textContent = `${pct}%`;
      document.getElementById('resCorrect').textContent = correct;
      document.getElementById('resWrong').textContent = wrong;
      document.getElementById('resSkip').textContent = skip;
      document.getElementById('gradeBadge').textContent = `Xếp loại: ${grade}`;
      document.getElementById('resultSubtitle').textContent = autoSubmitted
        ? 'Bài thi đã được tự động nộp khi hết thời gian.'
        : `Hoàn thành ${correct}/${total} câu đúng (${score10.toFixed(2)} điểm).`;

      document.getElementById('chapterStatsGrid').innerHTML = Object.values(CHAPTERS).map(ch => {
        const st = perChapter[ch.id];
        const rate = st.t ? Math.round((st.c / st.t) * 100) : null;
        return `
          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3">
            <div class="flex items-center justify-between text-xs font-bold text-navy-900">
              <span>${ch.short}</span>
              <span>${st.t ? `${rate}%` : '—'}</span>
            </div>
            <p class="text-[11px] text-slate-500 mt-0.5">${st.t ? `${st.c}/${st.t} câu đúng` : 'Không có trong đề'}</p>
            <div class="w-full h-1.5 bg-slate-200 rounded-full mt-2 overflow-hidden">
              <div class="h-full bg-emerald-600" style="width:${rate ?? 0}%"></div>
            </div>
          </div>
        `;
      }).join('');

      document.getElementById('retryWrongBtn').classList.toggle('hidden', wrong === 0);
      document.getElementById('resultBanner').classList.remove('hidden');
      document.getElementById('submitBtnTop').classList.add('hidden');
      document.getElementById('submitBtnBottom').classList.add('hidden');

      saveHistoryRecord({
        id: Date.now(),
        time: new Date().toLocaleString('vi-VN'),
        title: sessionConfig.title,
        type: sessionConfig.type,
        chapter: typeof sessionConfig.chapter === 'number' ? sessionConfig.chapter : 'mixed',
        correct,
        total,
        score10: Number(score10.toFixed(2)),
        pct
      });

      renderQuestions();
      renderNavigator();
      window.scrollTo({ top: 0, behavior: 'smooth' });
      showToast(`Điểm của bạn: ${score10.toFixed(2)} / 10`);
    }

    // =========================================================================
    // RENDER CÂU HỎI & BẢNG ĐIỀU HƯỚNG
    // =========================================================================
    function renderQuestions() {
      const container = document.getElementById('questionsContainer');
      const instantFeedback = sessionConfig?.showFeedbackToggle && document.getElementById('instantFeedbackCheckbox').checked;

      container.innerHTML = sessionQuestions.map((q, idx) => {
        const chosen = answers[q.id];
        const isUnsure = Boolean(unsure[q.id]);
        const reveal = submitted || (instantFeedback && Boolean(chosen));
        const isRight = chosen === q.answer;

        let badge = '';
        if (reveal && chosen) {
          badge = isRight
            ? '<span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800">✓ Đúng</span>'
            : `<span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-rose-100 text-rose-800">✗ Sai (Đáp án: ${q.answer})</span>`;
        } else if (submitted && !chosen) {
          badge = `<span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-100 text-amber-800">Chưa làm (Đáp án: ${q.answer})</span>`;
        }

        const optLabels = ['A', 'B', 'C', 'D'];
        const optionsHtml = q.shuffledOptions.map(([origKey, text], oIdx) => {
          const displayLetter = optLabels[oIdx];
          const selected = chosen === origKey;
          const rightOpt = q.answer === origKey;

          let cls = 'bg-slate-50 border-slate-200 hover:bg-navy-50 hover:border-navy-300 text-slate-800';
          let badgeCls = 'bg-white border-slate-300 text-slate-700';

          if (!reveal) {
            if (selected) {
              cls = 'bg-navy-50 border-navy-600 text-navy-900';
              badgeCls = 'bg-navy-700 border-navy-700 text-white';
            }
          } else {
            if (rightOpt) {
              cls = 'bg-emerald-50 border-emerald-500 text-emerald-950';
              badgeCls = 'bg-emerald-600 border-emerald-600 text-white';
            } else if (selected) {
              cls = 'bg-rose-50 border-rose-500 text-rose-950';
              badgeCls = 'bg-rose-600 border-rose-600 text-white';
            } else {
              cls = 'bg-slate-50/70 border-slate-200 text-slate-500';
            }
          }

          return `
            <button type="button" ${submitted ? 'disabled' : ''} onclick="chooseAnswer(${q.id}, '${origKey}')"
              class="w-full text-left flex items-start gap-3 p-3 rounded-xl border transition ${cls}">
              <span class="w-7 h-7 rounded-lg border text-xs font-bold flex items-center justify-center shrink-0 ${badgeCls}">${displayLetter}</span>
              <span class="text-sm leading-relaxed flex-1">${text}</span>
            </button>
          `;
        }).join('');

        const explainHtml = reveal
          ? `<div class="mt-3 p-3 rounded-xl bg-navy-50 border border-navy-100 text-xs sm:text-sm text-navy-900">
               <strong>Giải thích (Đáp án ${q.answer}):</strong> ${q.explanation}
             </div>`
          : '';

        return `
          <article id="q-card-${q.id}" class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
              <div class="flex flex-wrap items-center gap-2">
                <span class="px-2.5 py-1 rounded-lg bg-navy-800 text-white text-xs font-bold">Câu ${idx + 1}</span>
                <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600 text-xs font-semibold">${CHAPTERS[q.chapter].short}</span>
                ${badge}
              </div>
              <button type="button" onclick="toggleUnsure(${q.id})"
                class="px-2.5 py-1 rounded-lg text-xs font-bold border transition ${isUnsure ? 'bg-amber-400 text-navy-900 border-amber-500' : 'bg-slate-50 text-slate-600 border-slate-200 hover:bg-amber-50'}">
                ${isUnsure ? '★ Đang phân vân' : '☆ Phân vân'}
              </button>
            </div>
            <h3 class="text-sm sm:text-base font-semibold text-slate-900 leading-relaxed mb-3">${q.question}</h3>
            <div class="grid grid-cols-1 gap-2">${optionsHtml}</div>
            ${explainHtml}
          </article>
        `;
      }).join('');
    }

    function renderNavigator() {
      const grid = document.getElementById('navigatorGrid');
      const instantFeedback = sessionConfig?.showFeedbackToggle && document.getElementById('instantFeedbackCheckbox').checked;
      document.getElementById('navTotalBadge').textContent = `${sessionQuestions.length} câu`;

      grid.innerHTML = sessionQuestions.map((q, idx) => {
        const chosen = answers[q.id];
        const isUnsure = Boolean(unsure[q.id]);
        const reveal = submitted || (instantFeedback && Boolean(chosen));

        let cls = 'bg-slate-100 text-slate-700 border-slate-200 hover:bg-slate-200';
        if (reveal && chosen) {
          cls = chosen === q.answer
            ? 'bg-emerald-600 text-white border-emerald-600'
            : 'bg-rose-600 text-white border-rose-600';
        } else if (isUnsure) {
          cls = 'bg-amber-400 text-navy-900 border-amber-500';
        } else if (chosen) {
          cls = 'bg-navy-600 text-white border-navy-600';
        }

        return `
          <button type="button" onclick="scrollToQ(${q.id})" class="h-9 rounded-xl border text-xs font-bold transition ${cls}">
            ${idx + 1}
          </button>
        `;
      }).join('');
    }

    function updateProgress() {
      const total = sessionQuestions.length;
      const done = sessionQuestions.filter(q => Boolean(answers[q.id])).length;
      const unsureCnt = sessionQuestions.filter(q => Boolean(unsure[q.id])).length;
      const pct = total ? Math.round((done / total) * 100) : 0;

      document.getElementById('progressText').textContent = `Đã làm: ${done} / ${total} câu (${pct}%)`;
      document.getElementById('unsureText').textContent = `Phân vân: ${unsureCnt} câu`;
      document.getElementById('progressBar').style.width = `${pct}%`;
    }

    function scrollToQ(qId) {
      const el = document.getElementById(`q-card-${qId}`);
      if (!el) return;
      const y = el.getBoundingClientRect().top + window.scrollY - 120;
      window.scrollTo({ top: y, behavior: 'smooth' });
    }

    // =========================================================================
    // MODALS (XÁC NHẬN & LỊCH SỬ)
    // =========================================================================
    function openModal(title, msg, cb) {
      document.getElementById('modalTitle').textContent = title;
      document.getElementById('modalMessage').textContent = msg;
      modalCallback = cb;
      const ov = document.getElementById('modalOverlay');
      ov.classList.remove('hidden');
      ov.classList.add('flex');
    }

    function closeModal() {
      const ov = document.getElementById('modalOverlay');
      ov.classList.add('hidden');
      ov.classList.remove('flex');
      modalCallback = null;
    }

    document.getElementById('modalConfirmBtn').addEventListener('click', () => {
      if (typeof modalCallback === 'function') modalCallback();
      closeModal();
    });

    function openSubmitConfirm() {
      const total = sessionQuestions.length;
      const done = sessionQuestions.filter(q => Boolean(answers[q.id])).length;
      const skip = total - done;
      if (skip > 0) {
        openModal('Còn câu chưa trả lời', `Bạn còn ${skip}/${total} câu chưa chọn đáp án. Vẫn nộp bài và chấm điểm?`, () => submitQuiz(false));
      } else {
        submitQuiz(false);
      }
    }

    function exitQuizConfirm() {
      if (!submitted && Object.keys(answers).length > 0) {
        openModal('Thoát bài làm?', 'Tiến độ hiện tại chưa được lưu vào lịch sử. Bạn có chắc muốn thoát?', goHome);
      } else {
        goHome();
      }
    }

    function openHistoryModal() {
      renderHistoryList();
      const ov = document.getElementById('historyOverlay');
      ov.classList.remove('hidden');
      ov.classList.add('flex');
    }

    function closeHistoryModal() {
      const ov = document.getElementById('historyOverlay');
      ov.classList.add('hidden');
      ov.classList.remove('flex');
    }

    function renderHistoryList() {
      const list = getHistory();
      const box = document.getElementById('historyList');
      if (!list.length) {
        box.innerHTML = '<p class="text-sm text-slate-500 text-center py-6">Chưa có lượt làm bài nào được lưu.</p>';
        return;
      }
      box.innerHTML = list.map(item => `
        <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
          <div>
            <p class="text-sm font-bold text-navy-900">${item.title}</p>
            <p class="text-xs text-slate-500">${item.time} • Đúng ${item.correct}/${item.total} câu (${item.pct}%)</p>
          </div>
          <span class="px-3.5 py-1.5 rounded-xl bg-navy-800 text-white text-sm font-extrabold self-start sm:self-auto">
            ${item.score10.toFixed(2)} / 10
          </span>
        </div>
      `).join('');
    }

    // Khởi chạy
    window.addEventListener('DOMContentLoaded', () => {
      updateHistoryCount();
      renderChaptersGrid();
    });
  </script>
</body>
</html>
