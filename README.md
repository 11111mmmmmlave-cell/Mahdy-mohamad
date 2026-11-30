```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مهدي محمد | تجربة رقمية جوهرية</title>
  
  <!-- استيراد خطوط عربية عصرية: Cairo و Tajawal -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
  
  <!-- استيراد مكتبة Tailwind CSS للتنسيق المتجاوب -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- استيراد مكتبة Lucide للأيقونات العصرية -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <style>
    /* تعريف المتغيرات اللونية للوضع الزمردي الفاتح (الافتراضي) والداكن الفخم */
    :root {
      --bg-gradient-start: #ecfdf5;
      --bg-gradient-mid: #d1fae5;
      --bg-gradient-end: #a7f3d0;
      --card-bg: rgba(255, 255, 255, 0.88);
      --card-border: rgba(16, 185, 129, 0.25);
      --text-primary: #064e3b;
      --text-secondary: #047857;
      --text-muted: #374151;
      --accent-primary: #059669;
      --accent-hover: #047857;
      --accent-soft: #d1fae5;
      --shadow-glow: 0 20px 40px -15px rgba(5, 150, 105, 0.2);
      --nav-bg: rgba(255, 255, 255, 0.8);
    }

    /* نمط الأخضر الملكي الداكن (Dark Emerald Luxury) */
    body.dark-emerald {
      --bg-gradient-start: #022c22;
      --bg-gradient-mid: #064e3b;
      --bg-gradient-end: #022c22;
      --card-bg: rgba(6, 78, 59, 0.65);
      --card-border: rgba(52, 211, 153, 0.25);
      --text-primary: #ecfdf5;
      --text-secondary: #6ee7b7;
      --text-muted: #d1fae5;
      --accent-primary: #10b981;
      --accent-hover: #34d399;
      --accent-soft: rgba(16, 185, 129, 0.2);
      --shadow-glow: 0 20px 40px -15px rgba(0, 0, 0, 0.5);
      --nav-bg: rgba(2, 44, 34, 0.85);
    }

    * {
      box-sizing: border-box;
      transition: background-color 0.4s ease, color 0.3s ease, border-color 0.3s ease, transform 0.3s ease;
    }

    body {
      font-family: 'Tajawal', 'Cairo', sans-serif;
      background: linear-gradient(135deg, var(--bg-gradient-start) 0%, var(--bg-gradient-mid) 50%, var(--bg-gradient-end) 100%);
      background-attachment: fixed;
      color: var(--text-primary);
      min-height: 100vh;
      overflow-x: hidden;
    }

    h1, h2, h3, h4, .font-cairo {
      font-family: 'Cairo', sans-serif;
    }

    /* تصميم البطاقات الزجاجية الفاخرة */
    .gem-card {
      background: var(--card-bg);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid var(--card-border);
      box-shadow: var(--shadow-glow);
      border-radius: 1.5rem;
    }

    .gem-card:hover {
      transform: translateY(-6px);
      border-color: var(--accent-primary);
    }

    /* شريط التنقل الزجاجي */
    .glass-nav {
      background: var(--nav-bg);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border-bottom: 1px solid var(--card-border);
    }

    /* تأثير زر التفاعل الرئيسي */
    .btn-emerald {
      background: linear-gradient(135deg, #059669 0%, #10b981 100%);
      color: #ffffff;
      box-shadow: 0 10px 20px -5px rgba(16, 185, 129, 0.4);
    }

    .btn-emerald:hover {
      background: linear-gradient(135deg, #047857 0%, #059669 100%);
      transform: translateY(-2px);
      box-shadow: 0 14px 25px -5px rgba(16, 185, 129, 0.55);
    }

    /* حركة ناعمة للنافذة المنبثقة */
    @keyframes modalFadeIn {
      from {
        opacity: 0;
        transform: scale(0.92) translateY(15px);
      }
      to {
        opacity: 1;
        transform: scale(1) translateY(0);
      }
    }

    .modal-animate {
      animation: modalFadeIn 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* تنسيق التوسيع السلس لبطاقات الأسئلة/المعلومات */
    .accordion-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s cubic-bezier(0.4, 0, 0.2, 1), padding 0.3s ease;
    }

    .accordion-item.active .accordion-content {
      max-height: 250px;
    }

    .accordion-item.active .accordion-icon {
      transform: rotate(180deg);
    }
  </style>
</head>
<body class="antialiased selection:bg-emerald-500 selection:text-white">

  <!-- الشريط العلوي للتنقل -->
  <header class="glass-nav sticky top-0 z-40">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-4 flex flex-wrap items-center justify-between gap-4">
      <!-- الشعار -->
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-emerald-500 to-teal-700 flex items-center justify-center text-white shadow-lg">
          <i data-lucide="gem" class="w-6 h-6"></i>
        </div>
        <div>
          <span class="font-cairo font-extrabold text-xl tracking-tight block leading-none">مهدي محمد</span>
          <span class="text-xs opacity-75 font-medium">زاوية سلطان • جوهر التصميم</span>
        </div>
      </div>

      <!-- روابط التنقل -->
      <nav class="hidden md:flex items-center gap-7 font-semibold text-sm">
        <a href="#welcome-section" class="hover:text-emerald-500 transition">الترحيب</a>
        <a href="#gems-section" class="hover:text-emerald-500 transition">بطاقات المعرفة</a>
        <a href="#stats-section" class="hover:text-emerald-500 transition">الإحصائيات</a>
        <a href="#expandable-section" class="hover:text-emerald-500 transition">تفاصيل جوهرية</a>
      </nav>

      <!-- زر تبديل درجة اللون الأخضر -->
      <button id="themeToggleBtn" onclick="toggleEmeraldTheme()" class="flex items-center gap-2 px-4 py-2.5 rounded-2xl font-bold text-sm border border-emerald-500/30 bg-emerald-500/10 hover:bg-emerald-500/20 cursor-pointer">
        <i id="themeIcon" data-lucide="moon" class="w-4 h-4 text-emerald-500"></i>
        <span id="themeLabel">الوضع الزمردي الداكن</span>
      </button>
    </div>
  </header>

  <!-- المحتوى الرئيسي -->
  <main class="max-w-6xl mx-auto px-4 sm:px-6 py-10 space-y-16">

    <!-- 1. قسم الترحيب التفاعلي المباشر -->
    <section id="welcome-section" class="gem-card p-8 sm:p-12 relative overflow-hidden">
      <!-- لمسة ديكورية خلفية -->
      <div class="absolute -top-24 -left-24 w-64 h-64 rounded-full bg-emerald-400/20 blur-3xl pointer-events-none"></div>
      <div class="absolute -bottom-24 -right-24 w-64 h-64 rounded-full bg-teal-500/20 blur-3xl pointer-events-none"></div>

      <div class="relative z-10 max-w-3xl mx-auto text-center space-y-6">
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full text-xs font-bold bg-emerald-500/15 text-emerald-600 dark:text-emerald-300 border border-emerald-500/20">
          <i data-lucide="sparkles" class="w-4 h-4"></i>
          <span>الموقع الرسمي لـ مهدي محمد • زاوية سلطان</span>
        </div>

        <!-- العنوان الترحيبي المتغير حسب إدخال المستخدم -->
        <h1 id="dynamicGreeting" class="font-cairo font-extrabold text-3xl sm:text-5xl leading-tight">
          أهلاً بك في موقع مهدي محمد
        </h1>

        <p class="text-base sm:text-lg opacity-85 leading-relaxed max-w-2xl mx-auto">
          من قلب <strong class="text-emerald-600 dark:text-emerald-300 font-bold">زاوية سلطان</strong>، نرحب بك في المنصة الرقمية لـ <strong class="text-emerald-600 dark:text-emerald-300 font-bold">مهدي محمد</strong>. اكتب اسمك في الحقل أدناه ليرحب بك الموقع فوراً، واستكشف البطاقات التفاعلية المصممة لعرض المعلومات بأسلوب بصري أنيق.
        </p>

        <!-- حقل الإدخال التفاعلي -->
        <div class="max-w-md mx-auto pt-2">
          <div class="flex flex-col sm:flex-row gap-3">
            <div class="relative flex-1">
              <i data-lucide="user" class="w-5 h-5 absolute right-4 top-1/2 -translate-y-1/2 text-emerald-600"></i>
              <input 
                type="text" 
                id="userNameInput" 
                placeholder="اكتب اسمك هنا..." 
                oninput="updateGreeting()"
                class="w-full pr-12 pl-4 py-3.5 rounded-2xl bg-white/80 dark:bg-emerald-950/60 border border-emerald-500/30 focus:outline-none focus:ring-2 focus:ring-emerald-500 text-emerald-950 dark:text-emerald-50 placeholder-emerald-700/50 dark:placeholder-emerald-300/50 font-medium"
              />
            </div>
            <button onclick="celebrateUser()" class="btn-emerald px-6 py-3.5 rounded-2xl font-bold flex items-center justify-center gap-2 cursor-pointer">
              <span>تأكيد الترحيب</span>
              <i data-lucide="check-circle-2" class="w-5 h-5"></i>
            </button>
          </div>
          <!-- رسالة الحالة التفاعلية -->
          <p id="greetingStatus" class="text-xs font-semibold text-emerald-600 dark:text-emerald-300 mt-3 h-5 transition-opacity"></p>
        </div>
      </div>
    </section>

    <!-- 2. قسم البطاقات الجوهرية التفاعلية (تفتح نافذة منبثقة بمعلومات تفصيلية) -->
    <section id="gems-section" class="space-y-8">
      <div class="text-center space-y-2">
        <h2 class="font-cairo font-bold text-2xl sm:text-3xl">الركائز الجوهرية التفاعلية</h2>
        <p class="opacity-80 text-sm sm:text-base">اضغط على أي بطاقة لاستعراض المعلومات التفصيلية داخل نافذة العرض</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <!-- البطاقة الأولى -->
        <div onclick="openInfoModal(0)" class="gem-card p-7 cursor-pointer group flex flex-col justify-between">
          <div class="space-y-4">
            <div class="w-14 h-14 rounded-2xl bg-emerald-500/15 flex items-center justify-center text-emerald-600 dark:text-emerald-300 group-hover:scale-110 transition">
              <i data-lucide="leaf" class="w-7 h-7"></i>
            </div>
            <h3 class="font-cairo font-bold text-xl">التوازن البصري والهدوء</h3>
            <p class="text-sm opacity-80 leading-relaxed">
              يعكس اللون الأخضر الزمردي التناغم والوضوح الذهني، مما يمنح الزائر تجربة تصفح مريحة وجذابة.
            </p>
          </div>
          <div class="pt-6 mt-6 border-t border-emerald-500/15 flex items-center justify-between text-sm font-bold text-emerald-600 dark:text-emerald-300">
            <span>اكتشف التفاصيل</span>
            <i data-lucide="arrow-left" class="w-4 h-4 group-hover:-translate-x-1 transition"></i>
          </div>
        </div>

        <!-- البطاقة الثانية -->
        <div onclick="openInfoModal(1)" class="gem-card p-7 cursor-pointer group flex flex-col justify-between">
          <div class="space-y-4">
            <div class="w-14 h-14 rounded-2xl bg-teal-500/15 flex items-center justify-center text-teal-600 dark:text-teal-300 group-hover:scale-110 transition">
              <i data-lucide="cpu" class="w-7 h-7"></i>
            </div>
            <h3 class="font-cairo font-bold text-xl">التفاعل الذكي الفوري</h3>
            <p class="text-sm opacity-80 leading-relaxed">
              برمجة متقنة بلغة JavaScript تستجيب لكل نقرة وإدخال بسلاسة فائقة ودون إعادة تحميل الصفحة.
            </p>
          </div>
          <div class="pt-6 mt-6 border-t border-emerald-500/15 flex items-center justify-between text-sm font-bold text-emerald-600 dark:text-emerald-300">
            <span>اكتشف التفاصيل</span>
            <i data-lucide="arrow-left" class="w-4 h-4 group-hover:-translate-x-1 transition"></i>
          </div>
        </div>

        <!-- البطاقة الثالثة -->
        <div onclick="openInfoModal(2)" class="gem-card p-7 cursor-pointer group flex flex-col justify-between">
          <div class="space-y-4">
            <div class="w-14 h-14 rounded-2xl bg-green-500/15 flex items-center justify-center text-green-600 dark:text-green-300 group-hover:scale-110 transition">
              <i data-lucide="diamond" class="w-7 h-7"></i>
            </div>
            <h3 class="font-cairo font-bold text-xl">الهيكل الجوهري المرن</h3>
            <p class="text-sm opacity-80 leading-relaxed">
              تصميم متجاوب يتكيف مع شاشات الهواتف الذكية والأجهزة اللوحية والحواسيب بنفس الدقة والأناقة.
            </p>
          </div>
          <div class="pt-6 mt-6 border-t border-emerald-500/15 flex items-center justify-between text-sm font-bold text-emerald-600 dark:text-emerald-300">
            <span>اكتشف التفاصيل</span>
            <i data-lucide="arrow-left" class="w-4 h-4 group-hover:-translate-x-1 transition"></i>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. قسم عداد الإحصائيات التفاعلي -->
    <section id="stats-section" class="gem-card p-8 sm:p-10">
      <div class="flex flex-col sm:flex-row items-center justify-between gap-4 mb-8">
        <div>
          <h2 class="font-cairo font-bold text-2xl">مؤشرات الأداء والحيوية</h2>
          <p class="text-sm opacity-80">أرقام تتحرك ديناميكياً وتستجيب لتفاعلك</p>
        </div>
        <button onclick="animateCounters(true)" class="px-4 py-2 rounded-xl text-sm font-bold bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-700 dark:text-emerald-300 flex items-center gap-2 cursor-pointer">
          <i data-lucide="refresh-cw" class="w-4 h-4"></i>
          <span>إعادة تنشيط العداد</span>
        </button>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-6 text-center">
        <div class="p-5 rounded-2xl bg-emerald-500/10 border border-emerald-500/15">
          <div class="font-cairo font-extrabold text-3xl sm:text-4xl text-emerald-600 dark:text-emerald-300 counter" data-target="100">0</div>
          <div class="text-xs sm:text-sm font-bold mt-1 opacity-80">% توافق عربي RTL</div>
        </div>
        <div class="p-5 rounded-2xl bg-emerald-500/10 border border-emerald-500/15">
          <div class="font-cairo font-extrabold text-3xl sm:text-4xl text-emerald-600 dark:text-emerald-300 counter" data-target="4">0</div>
          <div class="text-xs sm:text-sm font-bold mt-1 opacity-80">ميزات تفاعلية ذكية</div>
        </div>
        <div class="p-5 rounded-2xl bg-emerald-500/10 border border-emerald-500/15">
          <div id="interactionCount" class="font-cairo font-extrabold text-3xl sm:text-4xl text-emerald-600 dark:text-emerald-300">1</div>
          <div class="text-xs sm:text-sm font-bold mt-1 opacity-80">تفاعلاتك في الجلسة</div>
        </div>
        <div class="p-5 rounded-2xl bg-emerald-500/10 border border-emerald-500/15">
          <div class="font-cairo font-extrabold text-3xl sm:text-4xl text-emerald-600 dark:text-emerald-300 counter" data-target="24">0</div>
          <div class="text-xs sm:text-sm font-bold mt-1 opacity-80">قيراط من الأناقة</div>
        </div>
      </div>
    </section>

    <!-- 4. قسم بطاقات المعلومات القابلة للتوسيع (Accordion) -->
    <section id="expandable-section" class="max-w-3xl mx-auto space-y-6">
      <div class="text-center space-y-2">
        <h2 class="font-cairo font-bold text-2xl sm:text-3xl">معلومات قابلة للتوسيع</h2>
        <p class="text-sm opacity-80">انقر على أي عنوان لفتح التفاصيل المخفية بسلاسة</p>
      </div>

      <div class="space-y-4">
        <!-- عنصر 1 -->
        <div class="gem-card accordion-item overflow-hidden">
          <button onclick="toggleAccordion(this)" class="w-full p-6 text-right flex items-center justify-between gap-4 font-cairo font-bold text-lg cursor-pointer">
            <span class="flex items-center gap-3">
              <i data-lucide="palette" class="w-5 h-5 text-emerald-500"></i>
              لماذا تم اختيار تدرجات اللون الأخضر الزمردي؟
            </span>
            <i data-lucide="chevron-down" class="w-5 h-5 text-emerald-500 accordion-icon transition-transform duration-300"></i>
          </button>
          <div class="accordion-content px-6">
            <p class="pb-6 text-sm sm:text-base opacity-85 leading-relaxed border-t border-emerald-500/15 pt-4">
              يرمز اللون الأخضر الزمردي إلى النمو، الثقة، والفخامة الهادئة. الدمج بين الخلفيات الزجاجية الشفافة والظلال الناعمة يعطي إحساساً بالعمق الجوهري ويجعل المحتوى العربي واضحاً ومريحاً للعين لفترات طويلة.
            </p>
          </div>
        </div>

        <!-- عنصر 2 -->
        <div class="gem-card accordion-item overflow-hidden">
          <button onclick="toggleAccordion(this)" class="w-full p-6 text-right flex items-center justify-between gap-4 font-cairo font-bold text-lg cursor-pointer">
            <span class="flex items-center gap-3">
              <i data-lucide="code-2" class="w-5 h-5 text-emerald-500"></i>
              كيف تعمل التفاعلات داخل هذا الملف؟
            </span>
            <i data-lucide="chevron-down" class="w-5 h-5 text-emerald-500 accordion-icon transition-transform duration-300"></i>
          </button>
          <div class="accordion-content px-6">
            <p class="pb-6 text-sm sm:text-base opacity-85 leading-relaxed border-t border-emerald-500/15 pt-4">
              يعتمد الموقع على JavaScript النقي لإدارة حالة الصفحة: من تحديث الترحيب لحظياً أثناء الكتابة، إلى تبديل متغيرات CSS اللونية بين الوضع النهاري والليلي، وحساب عدد تفاعلاتك وعرض النوافذ المنبثقة.
            </p>
          </div>
        </div>

        <!-- عنصر 3 -->
        <div class="gem-card accordion-item overflow-hidden">
          <button onclick="toggleAccordion(this)" class="w-full p-6 text-right flex items-center justify-between gap-4 font-cairo font-bold text-lg cursor-pointer">
            <span class="flex items-center gap-3">
              <i data-lucide="rocket" class="w-5 h-5 text-emerald-500"></i>
              كيف يمكنك تطوير هذا الموقع مستقبلاً؟
            </span>
            <i data-lucide="chevron-down" class="w-5 h-5 text-emerald-500 accordion-icon transition-transform duration-300"></i>
          </button>
          <div class="accordion-content px-6">
            <p class="pb-6 text-sm sm:text-base opacity-85 leading-relaxed border-t border-emerald-500/15 pt-4">
              يمكنك بسهولة استبدال النصوص والبطاقات بمحتوى مشروعك الخاص، أو إضافة نموذج تواصل، أو ربطه بقاعدة بيانات لعرض منتجاتك أو مقالاتك مع الحفاظ على نفس الهوية البصرية الخضراء.
            </p>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- تذييل الصفحة -->
  <footer class="mt-16 border-t border-emerald-500/20 py-8 text-center text-sm opacity-80">
    <div class="max-w-6xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-4">
      <p class="font-semibold">مهدي محمد — زاوية سلطان | جميع الحقوق محفوظة &copy; 2026</p>
      <div class="flex items-center gap-2 text-emerald-600 dark:text-emerald-300 font-bold">
        <i data-lucide="sparkles" class="w-4 h-4"></i>
        <span>HTML5 • CSS3 • JavaScript</span>
      </div>
    </div>
  </footer>

  <!-- النافذة المنبثقة التفاعلية (Modal) لعرض تفاصيل البطاقات -->
  <div id="infoModal" onclick="closeModalOnBackdrop(event)" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-sm">
    <div class="gem-card modal-animate max-w-lg w-full p-7 sm:p-8 relative bg-white dark:bg-emerald-950 border-2 border-emerald-500/40">
      <!-- زر الإغلاق -->
      <button onclick="closeInfoModal()" class="absolute top-5 left-5 w-9 h-9 rounded-full bg-emerald-500/15 hover:bg-emerald-500/30 flex items-center justify-center text-emerald-700 dark:text-emerald-200 cursor-pointer">
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>

      <!-- محتوى النافذة الديناميكي -->
      <div class="space-y-4">
        <div id="modalBadge" class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-bold bg-emerald-500/15 text-emerald-600 dark:text-emerald-300">
          تفاصيل جوهرية
        </div>
        <h3 id="modalTitle" class="font-cairo font-extrabold text-2xl">عنوان البطاقة</h3>
        <p id="modalDescription" class="text-sm sm:text-base opacity-90 leading-relaxed">
          وصف تفصيلي يظهر هنا...
        </p>
        
        <!-- قائمة نقاط إضافية داخل النافذة -->
        <div class="p-4 rounded-2xl bg-emerald-500/10 border border-emerald-500/20 space-y-2">
          <h4 class="font-cairo font-bold text-sm text-emerald-700 da
