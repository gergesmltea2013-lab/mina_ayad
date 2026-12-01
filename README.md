```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>رفيقك اليومي الذكي</title>
    <!-- تحميل مكتبة Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- تحميل خطوط عربية واضحة ومريحة للعين -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Tajawal', 'Cairo', 'sans-serif'],
                        heading: ['Cairo', 'Tajawal', 'sans-serif'],
                    },
                    colors: {
                        offWhite: '#FAF8F5',
                        navyLight: '#2B4C7E',
                        navySoft: '#1E3A5F',
                        brownWarm: '#8C6239',
                        brownSand: '#D9C5B2',
                        brownCream: '#F4EDE4',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FAF8F5;
            color: #1E293B;
            overflow-x: hidden;
        }

        /* تأثير البطاقات القابلة للقلب 3D */
        .perspective-1000 {
            perspective: 1000px;
        }
        .transform-style-3d {
            transform-style: preserve-3d;
            transition: transform 0.65s cubic-bezier(0.4, 0.2, 0.2, 1);
        }
        .backface-hidden {
            backface-visibility: hidden;
            -webkit-backface-visibility: hidden;
        }
        .rotate-y-180 {
            transform: rotateY(180deg);
        }

        /* موجات الصوت المتحركة */
        @keyframes soundPulse {
            0%, 100% { transform: scaleY(0.45); }
            50% { transform: scaleY(1.35); }
        }
        .wave-bar {
            animation: soundPulse 0.7s infinite ease-in-out;
        }
        .wave-bar:nth-child(2) { animation-delay: 0.14s; }
        .wave-bar:nth-child(3) { animation-delay: 0.28s; }
        .wave-bar:nth-child(4) { animation-delay: 0.42s; }

        /* تنسيق الكلمات أثناء القراءة وحركة نقاط الكلام */
        .word-item {
            display: inline-block;
            padding: 2px 6px;
            margin: 0 1px;
            border-radius: 8px;
            transition: background-color 0.2s ease, color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
        }
        .word-item.active {
            background-color: #F4EDE4;
            color: #1E3A5F;
            font-weight: 800;
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 3px 10px rgba(140, 98, 57, 0.22);
            border-bottom: 2px solid #8C6239;
        }
        @keyframes dotBounce {
            0%, 100% { transform: translateY(0); opacity: 0.45; }
            50% { transform: translateY(-4px); opacity: 1; }
        }
        .speaking-dot {
            display: inline-block;
            width: 7px;
            height: 7px;
            border-radius: 9999px;
            background-color: #8C6239;
            animation: dotBounce 0.65s infinite ease-in-out;
        }
        .speaking-dot:nth-child(2) { animation-delay: 0.15s; }
        .speaking-dot:nth-child(3) { animation-delay: 0.3s; }

        /* ظهور ناعم للتبويبات */
        .fade-slide {
            animation: fadeSlideIn 0.35s ease-out;
        }
        @keyframes fadeSlideIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* قصاصات ونجوم الاحتفال بالتصفيق */
        @keyframes confettiDrop {
            0% { transform: translateY(-25px) rotate(0deg) scale(1); opacity: 1; }
            100% { transform: translateY(100vh) rotate(720deg) scale(0.75); opacity: 0; }
        }
        .confetti-item {
            position: fixed;
            top: -20px;
            z-index: 100;
            pointer-events: none;
            animation: confettiDrop 2.7s cubic-bezier(0.25, 0.46, 0.45, 0.94) forwards;
        }

        /* شريط تمرير أنيق للتبويبات على الشاشات الصغيرة */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between antialiased selection:bg-amber-200 selection:text-slate-900">

    <!-- طبقة الاحتفال والقصاصات -->
    <div id="confetti-layer" class="fixed inset-0 pointer-events-none z-50 overflow-hidden"></div>

    <!-- إشعار عائم مخصص -->
    <div id="toast-wrapper" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 pointer-events-none transition-all duration-300 opacity-0 translate-y-4 w-[92%] max-w-md">
        <div class="bg-[#1E3A5F] text-white px-5 py-3.5 rounded-2xl shadow-2xl flex items-center gap-3 text-sm sm:text-base font-bold border border-blue-400/30">
            <span id="toast-icon" class="text-xl shrink-0">✨</span>
            <span id="toast-text">تم التنفيذ بنجاح</span>
        </div>
    </div>

    <!-- =========================================================
         الشريط العلوي (Header)
         ========================================================= -->
    <header class="bg-white/95 backdrop-blur-md border-b border-[#D9C5B2]/70 sticky top-0 z-40 shadow-xs">
        <div class="max-w-5xl mx-auto px-4 py-3.5 flex items-center justify-between gap-2 sm:gap-4">
            <!-- اسم التطبيق والشعار -->
            <div class="flex items-center gap-3">
                <div class="w-11 h-11 sm:w-12 sm:h-12 rounded-2xl bg-gradient-to-br from-[#2B4C7E] to-[#1E3A5F] text-white flex items-center justify-center shadow-md shrink-0 border border-blue-300/30">
                    <span class="text-2xl">🌟</span>
                </div>
                <div>
                    <h1 id="header-app-title" class="font-heading font-extrabold text-lg sm:text-2xl text-[#1E3A5F] leading-tight">رفيقك اليومي الذكي</h1>
                    <p class="text-xs sm:text-sm text-[#8C6239] font-medium hidden sm:block">رفيقك اليومي للفائدة، التنظيم، والراحة</p>
                </div>
            </div>

            <!-- أزرار اختبار الصوت والقفل السري -->
            <div class="flex items-center gap-2 sm:gap-3">
                <!-- زر اختبار وتفعيل الصوت -->
                <button onclick="handleTestAudioButton()" id="audio-test-btn" class="px-3.5 py-2.5 rounded-2xl bg-[#F4EDE4] hover:bg-[#ebdccc] text-[#8C6239] border border-[#D9C5B2] font-extrabold text-xs sm:text-sm transition-all shadow-2xs active:scale-95 flex items-center gap-1.5">
                    <span id="audio-btn-icon" class="text-base">🔊</span>
                    <span id="audio-btn-label">اختبار الصوت</span>
                </button>

                <!-- زر القفل السري للمالك -->
                <button onclick="handleOwnerLockClick()" id="owner-lock-btn" title="لوحة تحكم المالك" class="px-3.5 py-2.5 rounded-2xl bg-[#2B4C7E] hover:bg-[#1E3A5F] text-white font-bold text-xs sm:text-sm transition-all shadow-sm active:scale-95 flex items-center gap-1.5">
                    <span id="lock-emoji" class="text-base">🔒</span>
                    <span id="lock-label" class="hidden md:inline">قفل المالك</span>
                </button>
            </div>
        </div>
    </header>

    <!-- =========================================================
         المحتوى الرئيسي
         ========================================================= -->
    <main class="flex-grow max-w-5xl w-full mx-auto px-4 py-6 space-y-6">

        <!-- بطاقة الترحيب الهادئة -->
        <section class="bg-gradient-to-l from-[#2B4C7E] to-[#1E3A5F] text-white rounded-3xl p-5 sm:p-7 shadow-md relative overflow-hidden">
            <div class="absolute -left-10 -bottom-10 w-44 h-44 bg-[#D9C5B2]/15 rounded-full blur-2xl pointer-events-none"></div>
            <div class="relative z-10 flex flex-col md:flex-row md:items-center justify-between gap-4">
                <div class="space-y-1.5">
                    <span class="inline-block text-xs font-bold bg-white/15 text-[#F4EDE4] border border-white/20 px-3 py-1 rounded-full">أهلاً بك في مساحتك اليومية</span>
                    <h2 id="welcome-banner-text" class="font-heading font-bold text-lg sm:text-2xl text-white leading-relaxed">
                        يومك أجمل مع خطوات بسيطة ومفيدة! استمتع بالحكايات الصوتية، قراراتك السريعة، ومؤقت العناية بأسنانك.
                    </h2>
                </div>
                <div class="bg-white/10 backdrop-blur-xs border border-white/15 rounded-2xl px-4 py-3 text-xs sm:text-sm text-blue-100 shrink-0 flex items-center gap-2.5">
                    <span class="text-2xl">🛡️</span>
                    <div>
                        <p class="font-bold text-amber-200">وضع العرض الآمن</p>
                        <p class="text-xs text-blue-100/90">الإعدادات محمية بقفل المالك</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- شريط تنبيه الخطوة التالية الذكي -->
        <section id="next-step-card" class="bg-[#F4EDE4] border-2 border-[#D9C5B2] rounded-3xl p-4 sm:p-5 shadow-2xs flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3.5 transition-all">
            <div class="flex items-center gap-3.5">
                <div class="w-11 h-11 rounded-2xl bg-[#8C6239] text-white flex items-center justify-center text-xl shrink-0 shadow-xs">🔔</div>
                <div>
                    <span class="text-xs font-extrabold text-[#8C6239] block">تنبيه الخطوة التالية الذكي</span>
                    <p id="next-step-message" class="text-sm sm:text-base font-bold text-slate-900 mt-0.5">
                        ابدأ بالاستماع لحكاية اليوم في القسم الأول واضغط "أتممت القراءة 👏" لتسمع التصفيق!
                    </p>
                </div>
            </div>
            <button onclick="triggerNextStepAction()" class="w-full sm:w-auto px-5 py-3 rounded-2xl bg-[#2B4C7E] hover:bg-[#1E3A5F] text-white text-sm font-bold shadow-xs transition shrink-0 flex items-center justify-center gap-2 active:scale-95">
                <span id="next-step-btn-text">انتقل الآن</span>
                <span>⬅️</span>
            </button>
        </section>

        <!-- =========================================================
             لوحة تحكم المالك (تظهر فقط عند إدخال الرقم السري الصحيح)
             ========================================================= -->
        <section id="owner-admin-panel" class="hidden bg-white border-2 border-[#8C6239] rounded-3xl p-5 sm:p-7 shadow-xl space-y-6 fade-slide">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-[#D9C5B2] pb-4">
                <div class="flex items-center gap-3">
                    <div class="w-11 h-11 rounded-2xl bg-[#8C6239] text-white flex items-center justify-center text-xl shadow-xs">🛠️</div>
                    <div>
                        <h3 class="font-heading font-extrabold text-xl text-[#1E3A5F]">لوحة تحكم المالك</h3>
                        <p class="text-xs sm:text-sm text-[#8C6239]">كل التعديلات تُحفظ تلقائياً في جهازك وتظهر للزوار فوراً.</p>
                    </div>
                </div>
                <button onclick="lockOwnerMode()" class="px-4 py-2.5 rounded-2xl bg-slate-800 hover:bg-slate-900 text-white text-xs sm:text-sm font-bold shadow-xs transition flex items-center gap-2">
                    <span>🔒</span>
                    <span>قفل لوحة المالك</span>
                </button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                <!-- تعديل العنوان ورسالة الترحيب -->
                <div class="bg-[#FAF8F5] p-4 sm:p-5 rounded-2xl border border-[#D9C5B2] space-y-3">
                    <h4 class="font-heading font-bold text-base text-[#1E3A5F]">✏️ تعديل النصوص الأساسية</h4>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">اسم التطبيق:</label>
                        <input type="text" id="edit-app-title" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white focus:border-[#2B4C7E] focus:outline-none text-sm font-bold">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 mb-1">رسالة الترحيب:</label>
                        <textarea id="edit-welcome-msg" rows="2" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white focus:border-[#2B4C7E] focus:outline-none text-sm"></textarea>
                    </div>
                    <button onclick="saveOwnerGeneralSettings()" class="w-full py-2.5 rounded-xl bg-[#2B4C7E] hover:bg-[#1E3A5F] text-white text-sm font-bold transition">حفظ التعديلات</button>
                </div>

                <!-- تغيير الرقم السري (مخفي تماماً مع زر مسح سريع) -->
                <div class="bg-[#FAF8F5] p-4 sm:p-5 rounded-2xl border border-[#D9C5B2] space-y-3 flex flex-col justify-between">
                    <div class="space-y-3">
                        <h4 class="font-heading font-bold text-base text-[#1E3A5F]">🔑 تغيير الرقم السري للمالك</h4>
                        <p class="text-xs text-slate-600">الرقم السري مخفي بنقاط لحمايتك، ويمكنك مسحه فوراً بضغطة زر.</p>
                        <div>
                            <label class="block text-xs font-bold text-slate-600 mb-1">الرقم السري الجديد:</label>
                            <div class="flex items-center gap-2">
                                <input type="password" id="new-owner-pin" autocomplete="new-password" inputmode="numeric" maxlength="10" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white focus:border-[#8C6239] focus:outline-none text-base font-mono tracking-widest select-none" placeholder="••••">
                                <button type="button" onclick="clearInputById('new-owner-pin')" title="مسح" class="px-3.5 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-700 text-sm font-bold shrink-0">✕</button>
                            </div>
                        </div>
                    </div>
                    <button onclick="updateOwnerPin()" class="w-full py-2.5 rounded-xl bg-[#8C6239] hover:bg-[#734f2c] text-white text-sm font-bold transition">تحديث الرقم السري</button>
                </div>

                <!-- إضافة حكاية ومعلومة جديدة -->
                <div class="bg-[#FAF8F5] p-4 sm:p-5 rounded-2xl border border-[#D9C5B2] space-y-3 md:col-span-2">
                    <h4 class="font-heading font-bold text-base text-[#1E3A5F]">📖 إضافة حكاية ومعلومة جديدة للقسم الأول</h4>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <input type="text" id="add-story-title" class="px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm" placeholder="عنوان الحكاية أو المعلومة">
                        <input type="text" id="add-story-question" class="px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm" placeholder="سؤال التفاعل السريع بعد القراءة">
                    </div>
                    <textarea id="add-story-body" rows="2" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm" placeholder="اكتب نص الحكاية هنا ليتم عرضه وقراءته بالصوت..."></textarea>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <input type="text" id="add-story-opt1" class="px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm" placeholder="الاختيار الصحيح">
                        <input type="text" id="add-story-opt2" class="px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm" placeholder="الاختيار الثاني">
                    </div>
                    <button onclick="addNewStoryItem()" class="w-full sm:w-auto px-6 py-2.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white text-sm font-bold transition">+ إضافة الحكاية الآن</button>
                </div>
            </div>
        </section>

        <!-- =========================================================
             شريط التبويبات الخمسة الكبيرة والواضحة
             ========================================================= -->
        <nav aria-label="أقسام التطبيق" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-3">
            <button onclick="openTab(1)" id="nav-tab-1" class="tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-right transition-all flex flex-col justify-between gap-2 shadow-2xs bg-white border-[#2B4C7E] ring-2 ring-[#2B4C7E]/20">
                <span class="text-2xl sm:text-3xl">📖</span>
                <div>
                    <h3 class="font-heading font-extrabold text-sm sm:text-base text-[#1E3A5F]">حكاية ومعلومة</h3>
                    <p class="text-xs text-slate-500">صوت وتصفيق</p>
                </div>
            </button>

            <button onclick="openTab(2)" id="nav-tab-2" class="tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-right transition-all flex flex-col justify-between gap-2 shadow-2xs bg-white border-[#D9C5B2]/80 hover:border-[#2B4C7E]/50">
                <span class="text-2xl sm:text-3xl">⚡</span>
                <div>
                    <h3 class="font-heading font-extrabold text-sm sm:text-base text-[#1E3A5F]">لوحة القرار</h3>
                    <p class="text-xs text-slate-500">خطة في 3 خطوات</p>
                </div>
            </button>

            <button onclick="openTab(3)" id="nav-tab-3" class="tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-right transition-all flex flex-col justify-between gap-2 shadow-2xs bg-white border-[#D9C5B2]/80 hover:border-[#2B4C7E]/50">
                <span class="text-2xl sm:text-3xl">✨</span>
                <div>
                    <h3 class="font-heading font-extrabold text-sm sm:text-base text-[#1E3A5F]">واجهة حية</h3>
                    <p class="text-xs text-slate-500">بطاقات متقلبة</p>
                </div>
            </button>

            <button onclick="openTab(4)" id="nav-tab-4" class="tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-right transition-all flex flex-col justify-between gap-2 shadow-2xs bg-white border-[#D9C5B2]/80 hover:border-[#2B4C7E]/50">
                <span class="text-2xl sm:text-3xl">🪥</span>
                <div>
                    <h3 class="font-heading font-extrabold text-sm sm:text-base text-[#1E3A5F]">غسيل الأسنان</h3>
                    <p class="text-xs text-slate-500">مؤقت دقيقتين</p>
                </div>
            </button>

            <button onclick="openTab(5)" id="nav-tab-5" class="tab-btn col-span-2 sm:col-span-1 p-3.5 sm:p-4 rounded-2xl border-2 text-right transition-all flex flex-col justify-between gap-2 shadow-2xs bg-white border-[#D9C5B2]/80 hover:border-[#2B4C7E]/50">
                <span class="text-2xl sm:text-3xl">📝</span>
                <div>
                    <h3 class="font-heading font-extrabold text-sm sm:text-base text-[#1E3A5F]">نوت صغير</h3>
                    <p class="text-xs text-slate-500">مفكرة سريعة</p>
                </div>
            </button>
        </nav>

        <!-- =========================================================
             التبويب 1: حكاية ومعلومة (قراءة صوتية + تظليل + تصفيق)
             ========================================================= -->
        <section id="tab-panel-1" class="fade-slide bg-white rounded-3xl border border-[#D9C5B2] p-5 sm:p-8 shadow-sm space-y-6">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
                <div>
                    <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-[#F4EDE4] text-[#8C6239]">القسم الأول • حكاية ومعلومة تفاعلية</span>
                    <h2 class="font-heading font-extrabold text-xl sm:text-2xl text-[#1E3A5F] mt-1.5">اقرأ واسمع واستمتع بالتشجيع</h2>
                </div>
                <div class="flex items-center gap-2">
                    <span id="story-index-badge" class="text-xs sm:text-sm font-extrabold text-[#2B4C7E] bg-blue-50 px-3.5 py-2 rounded-xl border border-blue-100">1 / 3</span>
                    <button onclick="nextStorySlide()" class="px-4 py-2 rounded-xl bg-[#F4EDE4] hover:bg-[#ebdccc] text-[#8C6239] text-xs sm:text-sm font-extrabold transition">
                        الحكاية التالية ⬅️
                    </button>
                </div>
            </div>

            <!-- بطاقة الحكاية -->
            <div class="bg-[#FAF8F5] rounded-3xl p-5 sm:p-7 border border-[#D9C5B2]/80 space-y-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div class="flex items-center gap-3.5">
                        <div id="story-icon" class="w-14 h-14 rounded-2xl bg-white shadow-xs border border-[#D9C5B2] flex items-center justify-center text-3xl shrink-0">💡</div>
                        <div>
                            <span id="story-tag" class="text-xs font-bold text-[#8C6239]">حكمة يومية</span>
                            <h3 id="story-heading" class="font-heading font-extrabold text-lg sm:text-2xl text-[#1E3A5F]">قاعدة الـ 5 دقائق الذهبية</h3>
                        </div>
                    </div>

                    <!-- أزرار الاستماع والإيقاف وإتمام القراءة -->
                    <div class="flex flex-wrap items-center gap-2.5">
                        <button onclick="startStorySpeech()" id="btn-listen-story" class="px-4 py-3 rounded-2xl bg-[#2B4C7E] hover:bg-[#1E3A5F] text-white text-sm font-bold shadow-sm transition flex items-center gap-2 active:scale-95">
                            <span>استمع للحكاية 🔊</span>
                            <div id="speech-wave-bars" class="hidden items-center gap-0.5 h-4">
                                <span class="w-1 h-3 bg-amber-300 rounded-full wave-bar"></span>
                                <span class="w-1 h-4 bg-amber-300 rounded-full wave-bar"></span>
                                <span class="w-1 h-2 bg-amber-300 rounded-full wave-bar"></span>
                                <span class="w-1 h-3 bg-amber-300 rounded-full wave-bar"></span>
                            </div>
                        </button>

                        <!-- مؤشر نقاط الكلام التفاعلي -->
                        <div id="speaking-dots-indicator" class="hidden items-center gap-1.5 px-3 py-2 rounded-2xl bg-white border border-[#D9C5B2] text-xs font-extrabold text-[#8C6239]">
                            <span>يتحدث الآن</span>
                            <span class="flex items-center gap-1">
                                <span class="speaking-dot"></span>
                                <span class="speaking-dot"></span>
                                <span class="speaking-dot"></span>
                            </span>
                        </div>

                        <button onclick="stopStorySpeech()" id="btn-stop-story" class="hidden px-4 py-3 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-bold shadow-sm transition flex items-center gap-1.5 active:scale-95">
                            <span>إيقاف ⏹️</span>
                        </button>

                        <button onclick="completeReadingWithApplause()" class="px-4 py-3 rounded-2xl bg-emerald-700 hover:bg-emerald-800 text-white text-sm font-bold shadow-sm transition flex items-center gap-1.5 active:scale-95">
                            <span>أتممت القراءة 👏</span>
                        </button>
                    </div>
                </div>

                <!-- نص الحكاية الكبير والمريح للقراءة مع تظليل كلمة بكلمة -->
                <div id="story-content-box" class="text-lg sm:text-xl text-slate-800 leading-loose font-medium bg-white p-5 sm:p-6 rounded-2xl border border-[#D9C5B2]/70 shadow-2xs">
                    لما تحس إن في مهمة تقيلة ومأجلها بقالك أيام، خد عهد مع نفسك إنك تشتغل عليها 5 دقايق بس! السر إن أصعب خطوة هي البداية، وبمجرد ما تعدي أول 5 دقايق مخك بيدخل في الجو ويكمل لوحده من غير ضغط.
                </div>

                <!-- لافتة الاحتفال والتصفيق -->
                <div id="story-applause-card" class="hidden bg-gradient-to-l from-emerald-700 to-teal-800 text-white p-4 sm:p-5 rounded-2xl shadow-md flex flex-wrap items-center justify-between gap-3 fade-slide">
                    <div class="flex items-center gap-3">
                        <span class="text-3xl sm:text-4xl">👏👏👏</span>
                        <div>
                            <h4 class="font-heading font-extrabold text-base sm:text-lg">رائع! أحسنت القراءة والاستماع</h4>
                            <p class="text-xs sm:text-sm text-emerald-100">تصفيق حار ليك على اهتمامك بتطوير نفسك كل يوم!</p>
                        </div>
                    </div>
                    <button onclick="playRealisticApplause()" class="px-4 py-2 rounded-xl bg-white/20 hover:bg-white/30 text-xs sm:text-sm font-bold">إعادة التصفيق 🎉</button>
                </div>

                <!-- سؤال التفاعل السريع -->
                <div class="bg-white rounded-2xl p-4 sm:p-5 border border-[#D9C5B2]/80 space-y-3">
                    <p id="story-quiz-question" class="font-heading font-bold text-base sm:text-lg text-[#1E3A5F]">
                        🎯 سؤال سريع: إيه أصعب مرحلة في إنجاز أي شغل مأجل؟
                    </p>
                    <div id="story-quiz-options" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                    <div id="story-quiz-feedback" class="hidden p-3.5 rounded-xl text-sm sm:text-base font-bold"></div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             التبويب 2: لوحة القرار السريع (3 أسئلة -> خطة عملية)
             ========================================================= -->
        <section id="tab-panel-2" class="hidden fade-slide bg-white rounded-3xl border border-[#D9C5B2] p-5 sm:p-8 shadow-sm space-y-6">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
                <div>
                    <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-[#F4EDE4] text-[#8C6239]">القسم الثاني • لوحة القرار السريع</span>
                    <h2 class="font-heading font-extrabold text-xl sm:text-2xl text-[#1E3A5F] mt-1.5">رتّب قرارك في 3 اختيارات بسيطة</h2>
                </div>
                <button onclick="resetDecisionBoard()" class="px-4 py-2 rounded-xl bg-[#FAF8F5] hover:bg-[#F4EDE4] text-[#8C6239] border border-[#D9C5B2] text-xs sm:text-sm font-bold transition">
                    🔄 إعادة الاختيار
                </button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <!-- سؤال 1 -->
                <div class="bg-[#FAF8F5] p-4 sm:p-5 rounded-2xl border border-[#D9C5B2]/80 space-y-3">
                    <span class="inline-block text-xs font-extrabold text-[#1E3A5F] bg-blue-100/80 px-3 py-1 rounded-lg">1. إيه أولويتك النهاردة؟</span>
                    <div class="space-y-2.5">
                        <button onclick="chooseDecision(1, 'budget', this)" class="dec-btn-1 w-full text-right p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-[#2B4C7E] text-sm sm:text-base font-bold transition">💰 ضبط المصاريف</button>
                        <button onclick="chooseDecision(1, 'focus', this)" class="dec-btn-1 w-full text-right p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-[#2B4C7E] text-sm sm:text-base font-bold transition">⏰ إنجاز المهام المتأخرة</button>
                        <button onclick="chooseDecision(1, 'idea', this)" class="dec-btn-1 w-full text-right p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-[#2B4C7E] text-sm sm:text-base font-bold transition">🚀 بدء فكرة أو مشروع</button>
                    </div>
                </div>

                <!-- سؤال 2 -->
                <div class="bg-[#FAF8F5] p-4 sm:p-5 rounded-2xl border border-[#D9C5B2]/80 space-y-3">
                    <span class="inline-block text-xs font-extrabold text-[#8C6239] bg-[#F4EDE4] px-3 py-1 rounded-lg">2. إيه وضعك الحالي؟</span>
                    <div class="space-y-2.5">
                        <button onclick="chooseDecision(2, 'busy', this)" class="dec-btn-2 w-full text-right p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-[#8C6239] text-sm sm:text-base font-bold transition">⚡ مضغوط ووقتي ضيق</button>
                        <button onclick="chooseDecision(2, 'calm', this)" class="dec-btn-2 w-full text-right p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-[#8C6239] text-sm sm:text-base font-bold transition">⚖️ متوازن وعاوز نظام</button>
                        <button onclick="chooseDecision(2, 'fresh', this)" class="dec-btn-2 w-full text-right p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-[#8C6239] text-sm sm:text-base font-bold transition">🌱 لسه في البداية</button>
                    </div>
                </div>

                <!-- سؤال 3 -->
                <div class="bg-[#FAF8F5] p-4 sm:p-5 rounded-2xl border border-[#D9C5B2]/80 space-y-3">
                    <span class="inline-block text-xs font-extrabold text-emerald-900 bg-emerald-100 px-3 py-1 rounded-lg">3. هدفك المباشر؟</span>
                    <div class="space-y-2.5">
                        <button onclick="chooseDecision(3, 'fast', this)" class="dec-btn-3 w-full text-right p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-emerald-700 text-sm sm:text-base font-bold transition">🎯 نتيجة سريعة اليوم</button>
                        <button onclick="chooseDecision(3, 'steady', this)" class="dec-btn-3 w-full text-right p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-emerald-700 text-sm sm:text-base font-bold transition">📅 عادة ثابتة مستمرة</button>
                        <button onclick="chooseDecision(3, 'safe', this)" class="dec-btn-3 w-full text-right p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-emerald-700 text-sm sm:text-base font-bold transition">🛡️ تجنب التشتت والخسارة</button>
                    </div>
                </div>
            </div>

            <!-- صندوق النتيجة -->
            <div class="bg-gradient-to-br from-[#2B4C7E] to-[#1E3A5F] text-white rounded-3xl p-6 shadow-md">
                <div id="decision-empty-state" class="text-center py-4 space-y-2">
                    <span class="text-4xl">🧭</span>
                    <h3 class="font-heading font-bold text-lg sm:text-xl text-[#F4EDE4]">اختر إجابة واحدة من كل عمود</h3>
                    <p class="text-sm text-blue-100">ستظهر لك خطتك العملية الجاهزة فوراً مع إمكانية نسخها بضغطة زر.</p>
                </div>

                <div id="decision-plan-result" class="hidden space-y-4 fade-slide">
                    <div class="flex flex-wrap items-center justify-between gap-3 border-b border-white/15 pb-3">
                        <h3 id="decision-plan-title" class="font-heading font-extrabold text-xl text-amber-200">✅ خطتك العملية المقترحة</h3>
                        <button onclick="copyGeneratedPlan()" class="px-4 py-2.5 rounded-xl bg-[#8C6239] hover:bg-[#a17244] text-white text-xs sm:text-sm font-bold shadow-xs transition flex items-center gap-1.5">
                            <span>📋</span>
                            <span>نسخ الخطة</span>
                        </button>
                    </div>
                    <ul id="decision-plan-list" class="space-y-2.5 text-base text-white"></ul>
                    <p id="decision-plan-note" class="bg-white/10 rounded-2xl p-3.5 text-sm text-amber-100 font-medium"></p>
                </div>
            </div>
        </section>

        <!-- =========================================================
             التبويب 3: واجهة بصرية حية (بطاقات ثلاثية الأبعاد)
             ========================================================= -->
        <section id="tab-panel-3" class="hidden fade-slide bg-white rounded-3xl border border-[#D9C5B2] p-5 sm:p-8 shadow-sm space-y-6">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
                <div>
                    <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-[#F4EDE4] text-[#8C6239]">القسم الثالث • واجهة بصرية حية</span>
                    <h2 class="font-heading font-extrabold text-xl sm:text-2xl text-[#1E3A5F] mt-1.5">المس البطاقات لاكتشاف أفكار يومية</h2>
                </div>
                <!-- عداد الإنجاز -->
                <div class="bg-[#FAF8F5] border border-[#D9C5B2] px-4 py-2.5 rounded-2xl flex items-center gap-3">
                    <span class="text-xs sm:text-sm font-bold text-[#8C6239]">إنجاز الاكتشاف:</span>
                    <div class="w-24 sm:w-32 h-3 bg-slate-200 rounded-full overflow-hidden">
                        <div id="live-cards-bar" class="h-full bg-gradient-to-l from-[#8C6239] to-[#2B4C7E] transition-all duration-500" style="width: 0%"></div>
                    </div>
                    <span id="live-cards-percent" class="text-xs sm:text-sm font-extrabold text-[#1E3A5F]">0%</span>
                </div>
            </div>

            <div id="live-cards-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
        </section>

        <!-- =========================================================
             التبويب 4: مؤقت غسيل الأسنان (دقيقتان / 4 مناطق)
             ========================================================= -->
        <section id="tab-panel-4" class="hidden fade-slide bg-white rounded-3xl border border-[#D9C5B2] p-5 sm:p-8 shadow-sm space-y-6">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
                <div>
                    <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-[#F4EDE4] text-[#8C6239]">القسم الرابع • صحتك في دقيقتين</span>
                    <h2 class="font-heading font-extrabold text-xl sm:text-2xl text-[#1E3A5F] mt-1.5">مؤقت غسيل الأسنان الذكي</h2>
                </div>
                <div id="brush-clock-text" class="font-mono font-extrabold text-3xl sm:text-4xl text-[#1E3A5F] bg-[#FAF8F5] px-5 py-2 rounded-2xl border-2 border-[#D9C5B2]">
                    02:00
                </div>
            </div>

            <!-- الرسم التوضيحي للمناطق الأربع -->
            <div class="bg-[#FAF8F5] rounded-3xl p-5 sm:p-6 border border-[#D9C5B2] space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <span class="text-sm font-bold text-slate-600">التوجيه الحالي:</span>
                    <span id="brush-current-guide" class="text-sm sm:text-base font-extrabold text-[#1E3A5F] bg-white px-4 py-1.5 rounded-full border border-[#D9C5B2] shadow-2xs">
                        اضغط ابدأ لتقسيم الدقيقتين على 4 جوانب (30 ثانية لكل جانب)
                    </span>
                </div>

                <!-- مخطط الفم 4 مناطق -->
                <div class="grid grid-cols-2 gap-3 sm:gap-4 max-w-2xl mx-auto pt-2">
                    <div id="mouth-quad-0" class="p-4 sm:p-5 rounded-2xl border-2 border-[#D9C5B2] bg-white text-center transition-all">
                        <span class="text-2xl sm:text-3xl block">🦷</span>
                        <span class="text-sm sm:text-base font-extrabold text-[#1E3A5F] block mt-1">1. علوي يمين</span>
                        <span class="text-xs text-slate-500">أول 30 ثانية</span>
                    </div>
                    <div id="mouth-quad-1" class="p-4 sm:p-5 rounded-2xl border-2 border-[#D9C5B2] bg-white text-center transition-all">
                        <span class="text-2xl sm:text-3xl block">🦷</span>
                        <span class="text-sm sm:text-base font-extrabold text-[#1E3A5F] block mt-1">2. علوي يسار</span>
                        <span class="text-xs text-slate-500">30 ثانية الثانية</span>
                    </div>
                    <div id="mouth-quad-2" class="p-4 sm:p-5 rounded-2xl border-2 border-[#D9C5B2] bg-white text-center transition-all">
                        <span class="text-2xl sm:text-3xl block">🦷</span>
                        <span class="text-sm sm:text-base font-extrabold text-[#1E3A5F] block mt-1">3. سفلي يمين</span>
                        <span class="text-xs text-slate-500">30 ثانية الثالثة</span>
                    </div>
                    <div id="mouth-quad-3" class="p-4 sm:p-5 rounded-2xl border-2 border-[#D9C5B2] bg-white text-center transition-all">
                        <span class="text-2xl sm:text-3xl block">🦷</span>
                        <span class="text-sm sm:text-base font-extrabold text-[#1E3A5F] block mt-1">4. سفلي يسار</span>
                        <span class="text-xs text-slate-500">آخر 30 ثانية</span>
                    </div>
                </div>

                <!-- شريط التقدم -->
                <div class="w-full h-3.5 bg-slate-200 rounded-full overflow-hidden max-w-2xl mx-auto">
                    <div id="brush-progress-fill" class="h-full bg-gradient-to-l from-[#8C6239] to-[#2B4C7E] transition-all duration-500" style="width: 0%"></div>
                </div>
            </div>

            <!-- أزرار التحكم -->
            <div class="flex flex-wrap items-center justify-center gap-3">
                <button onclick="toggleBrushCountdown()" id="brush-start-btn" class="px-7 py-3.5 rounded-2xl bg-[#2B4C7E] hover:bg-[#1E3A5F] text-white font-bold text-base shadow-md transition flex items-center gap-2 active:scale-95">
                    <span id="brush-play-icon">▶️</span>
                    <span id="brush-play-label">ابدأ الغسيل (دقيقتان)</span>
                </button>
                <button onclick="resetBrushCountdown()" class="px-6 py-3.5 rounded-2xl bg-[#F4EDE4] hover:bg-[#ebdccc] text-[#8C6239] border border-[#D9C5B2] font-bold text-base transition flex items-center gap-2">
                    <span>🔄</span>
                    <span>إعادة ضبط</span>
                </button>
            </div>
        </section>

        <!-- =========================================================
             التبويب 5: نوت صغير (مفكرة سريعة محفوظة محلياً)
             ========================================================= -->
        <section id="tab-panel-5" class="hidden fade-slide bg-white rounded-3xl border border-[#D9C5B2] p-5 sm:p-8 shadow-sm space-y-6">
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
                <div>
                    <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-[#F4EDE4] text-[#8C6239]">القسم الخامس • مفكرة يومية فورية</span>
                    <h2 class="font-heading font-extrabold text-xl sm:text-2xl text-[#1E3A5F] mt-1.5">نوت صغير لأفكارك ومهامك</h2>
                </div>
                <span id="notes-counter-pill" class="text-xs sm:text-sm font-extrabold text-[#1E3A5F] bg-[#FAF8F5] px-4 py-2 rounded-xl border border-[#D9C5B2]">0 ملاحظات</span>
            </div>

            <!-- مربع إضافة ملاحظة -->
            <div class="flex flex-col sm:flex-row gap-3">
                <input type="text" id="note-text-input" onkeydown="if(event.key==='Enter') saveNewNote()" class="flex-grow px-4 py-3.5 rounded-2xl border-2 border-[#D9C5B2] bg-[#FAF8F5] focus:bg-white focus:border-[#2B4C7E] focus:outline-none text-base" placeholder="اكتب ملاحظة سريعة، فكرة، أو تذكير ليومك...">
                <button onclick="saveNewNote()" class="px-6 py-3.5 rounded-2xl bg-[#8C6239] hover:bg-[#734f2c] text-white font-bold text-base shadow-sm transition shrink-0 active:scale-95">
                    + حفظ الملاحظة
                </button>
            </div>

            <!-- قائمة الملاحظات -->
            <div id="notes-items-list" class="space-y-3"></div>
        </section>

    </main>

    <!-- =========================================================
         التذييل (Footer)
         ========================================================= -->
    <footer class="bg-white border-t border-[#D9C5B2]/70 py-5 mt-8">
        <div class="max-w-5xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs sm:text-sm text-slate-600">
            <p class="font-bold text-[#1E3A5F]">رفيقك اليومي الذكي — تصميم عربي مريح وعملي للجميع</p>
            <p class="text-[#8C6239] font-medium">محمي بنظام قفل المالك • يعمل بكفاءة على الموبايل والكمبيوتر</p>
        </div>
    </footer>

    <!-- =========================================================
         نافذة الرقم السري للمالك (مخفية الرؤية تماماً بدون إظهار الرقم)
         ========================================================= -->
    <div id="owner-pin-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl border-2 border-[#D9C5B2] space-y-5 fade-slide">
            <div class="text-center space-y-2">
                <div class="w-16 h-16 rounded-2xl bg-[#F4EDE4] text-[#8C6239] mx-auto flex items-center justify-center text-3xl border border-[#D9C5B2]">🔐</div>
                <h3 class="font-heading font-extrabold text-xl text-[#1E3A5F]">دخول المالك المحمي</h3>
                <p class="text-xs sm:text-sm text-slate-600">أدخل الرقم السري الخاص بك لفتح صلاحيات التعديل. الرقم مخفي بنقاط لحمايتك.</p>
            </div>

            <div class="space-y-2.5">
                <div class="flex items-center gap-2">
                    <input type="password" id="owner-pin-field" autocomplete="off" inputmode="numeric" maxlength="10" onkeydown="if(event.key==='Enter') checkOwnerPin()" class="w-full text-center text-2xl font-mono tracking-[0.5em] py-3 rounded-2xl border-2 border-[#D9C5B2] focus:border-[#2B4C7E] focus:outline-none bg-[#FAF8F5] select-none" placeholder="••••">
                    <button type="button" onclick="clearInputById('owner-pin-field')" title="مسح" class="px-4 py-3.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-bold shrink-0">✕</button>
                </div>
                <p id="owner-pin-error" class="hidden text-center text-xs sm:text-sm font-bold text-rose-600">❌ الرقم السري غير صحيح، حاول مرة أخرى.</p>
            </div>

            <div class="grid grid-cols-2 gap-3">
                <button onclick="closeOwnerPinModal()" class="py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm transition">إلغاء</button>
                <button onclick="checkOwnerPin()" class="py-3 rounded-2xl bg-[#2B4C7E] hover:bg-[#1E3A5F] text-white font-bold text-sm shadow-md transition">فتح القفل</button>
            </div>
        </div>
    </div>

    <!-- =========================================================
         كود JavaScript الشامل (محرك الصوت، التصفيق، والتفاعل)
         ========================================================= -->
    <script>
        // 1. البيانات الافتراضية المخزنة في localStorage
        const STORAGE_KEY = 'smart_companion_v4_state';
        const NOTES_KEY = 'smart_companion_v4_notes';

        const INITIAL_DATA = {
            pin: '1234',
            appTitle: 'رفيقك اليومي الذكي',
            welcomeText: 'يومك أجمل مع خطوات بسيطة ومفيدة! استمتع بالحكايات الصوتية، قراراتك السريعة، ومؤقت العناية بأسنانك.',
            stories: [
                {
                    icon: '💡',
                    tag: 'حكمة يومية',
                    title: 'قاعدة الـ 5 دقائق الذهبية',
                    body: 'لما تحس إن في مهمة تقيلة ومأجلها بقالك أيام، خد عهد مع نفسك إنك تشتغل عليها 5 دقايق بس! السر إن أصعب خطوة هي البداية، وبمجرد ما تعدي أول 5 دقايق مخك بيدخل في الجو ويكمل لوحده من غير ضغط.',
                    question: '🎯 سؤال سريع: إيه أصعب مرحلة في إنجاز أي شغل مأجل؟',
                    options: ['أول 5 دقايق (البداية)', 'نهاية الشغل'],
                    correctIndex: 0,
                    reply: 'ممتاز! البداية هي مفتاح الإنجاز، وبعدها الأمور بتمشي بسلاسة.'
                },
                {
                    icon: '💰',
                    tag: 'ذكاء مالي',
                    title: 'قانون الـ 24 ساعة قبل الشراء',
                    body: 'لو شفت حاجة عجبتك أونلاين أو في محل وكنت مش عامل حسابها، استنى 24 ساعة بس قبل ما تشتريها. في أغلب المرات هتكتشف تاني يوم إنك مكنتش محتاجها فعلاً، وهتوفر فلوسك لحاجة أهم.',
                    question: '🎯 تفتكر الانتظار 24 ساعة بيساعد في إيه؟',
                    options: ['بيمنع الشراء المتسرع', 'بيزود سعر الحاجة'],
                    correctIndex: 0,
                    reply: 'صح 100%! التفكير الهادي دايماً بيحفظ ميزانيتك.'
                },
                {
                    icon: '🌱',
                    tag: 'تطوير مستمر',
                    title: 'قاعدة 1% تحسن كل يوم',
                    body: 'مش مطلوب منك تغير حياتك كلها في يوم واحد. لو حسنت عادة صغيرة في يومك بنسبة 1% بس زي قراءة صفحتين أو شرب كوباية مية زيادة، بعد شهور قليلة هتلاقي فرق مذهل في صحتك ونشاطك.',
                    question: '🎯 إيه سر النجاح الحقيقي في أي عادة؟',
                    options: ['خطوات بسيطة مستمرة', 'مجهود كبير يوم واحد وتوقف'],
                    correctIndex: 0,
                    reply: 'برافو عليك! الاستمرارية البسيطة بتصنع المعجزات.'
                }
            ],
            liveCards: [
                {
                    tag: 'تنظيم الوقت',
                    icon: '☀️',
                    bg: 'from-[#2B4C7E] to-[#1E3A5F]',
                    front: 'قاعدة أهم 3 مهام',
                    back: 'قبل النوم اكتب أهم 3 حاجات لازم تخلص بكرة بس. لما تنجزهم هتحس براحة ورضا حقيقي بدل زحمة القوايم الطويلة.'
                },
                {
                    tag: 'صحة ونشاط',
                    icon: '💧',
                    bg: 'from-[#8C6239] to-[#6b4929]',
                    front: 'كوباية مية أول الصبح',
                    back: 'شرب كوباية مية كبيرة أول ما تصحى من النوم بينشط المخ والدورة الدموية فوراً قبل القهوة أو الشاي.'
                },
                {
                    tag: 'إدارة المال',
                    icon: '🧮',
                    bg: 'from-emerald-800 to-teal-900',
                    front: 'تقسيمة 50 / 30 / 20',
                    back: 'قسّم دخلك ببساطة: 50% للأساسيات والبيت، 30% لالتزاماتك الشخصية، و20% للتحويش والطوارئ مهما كان المبلغ بسيط.'
                },
                {
                    tag: 'رسالة تحفيز',
                    icon: '🚀',
                    bg: 'from-slate-800 to-[#1E3A5F]',
                    front: 'ابدأ بالمتاح دلوقتي',
                    back: 'النجاح مش محتاج ظروف مثالية عشان تبدأ؛ ابدأ باللي في إيدك النهاردة والخطوات الجاية بتتفتح مع الحركة.'
                }
            ]
        };

        let state = loadState();
        let notes = loadNotes();
        let ownerUnlocked = false;
        let activeStoryIdx = 0;
        let flippedSet = new Set();
        let decisionChoice = { 1: null, 2: null, 3: null };
        let currentNextAction = () => openTab(1);

        // =========================================================
        // 2. محرك الصوت المتطور والمضمون 100% (Web Audio + Speech)
        // =========================================================
        let audioCtx = null;
        let audioReady = false;
        let cachedVoices = [];
        let isReadingNow = false;
        let highlightInterval = null;
        let acousticBeatInterval = null;
        let fallbackFinishTimeout = null;

        function unlockAudioEngine() {
            try {
                if (!audioCtx) {
                    const Ctx = window.AudioContext || window.webkitAudioContext;
                    if (Ctx) audioCtx = new Ctx();
                }
                if (audioCtx && audioCtx.state === 'suspended') {
                    audioCtx.resume();
                }
                if (audioCtx && !audioReady) {
                    // تشغيل نبضة صامتة قصيرة لفك حظر الصوت على هواتف iOS و Android
                    const buf = audioCtx.createBuffer(1, 1, 22050);
                    const src = audioCtx.createBufferSource();
                    src.buffer = buf;
                    src.connect(audioCtx.destination);
                    src.start(0);
                    audioReady = true;
                    markAudioActiveUI();
                }
            } catch (err) {
                console.warn('Audio unlock note:', err);
            }
            return audioCtx;
        }

        function markAudioActiveUI() {
            const btn = document.getElementById('audio-test-btn');
            const icon = document.getElementById('audio-btn-icon');
            const label = document.getElementById('audio-btn-label');
            if (!btn) return;
            btn.className = "px-3.5 py-2.5 rounded-2xl bg-emerald-50 hover:bg-emerald-100 text-emerald-900 border-2 border-emerald-400 font-extrabold text-xs sm:text-sm transition-all shadow-2xs active:scale-95 flex items-center gap-1.5";
            icon.textContent = "✅";
            label.textContent = "الصوت مفعّل";
        }

        // فك حظر الصوت تلقائياً مع أول لمسة أو ضغطة في أي مكان بالصفحة
        ['touchstart', 'pointerdown', 'click', 'keydown'].forEach(eventName => {
            window.addEventListener(eventName, () => {
                unlockAudioEngine();
                refreshSpeechVoices();
            }, { passive: true });
        });

        function handleTestAudioButton() {
            unlockAudioEngine();
            refreshSpeechVoices();
            playMusicalChime();
            showToast('الصوت مفعّل وجاهز بالكامل للتنبيهات والتصفيق! ✅', '🔊');
        }

        // نغمة موسيقية مزدوجة واضحة ومريحة
        function playMusicalChime(baseFreq = 587.33) {
            const ctx = unlockAudioEngine();
            if (!ctx) return;
            playSingleNote(baseFreq, 0.14, 0, 0.24);
            playSingleNote(baseFreq * 1.498, 0.22, 0.12, 0.26);
        }

        function playSingleNote(freq, duration = 0.15, delay = 0, volume = 0.22) {
            try {
                const ctx = unlockAudioEngine();
                if (!ctx) return;
                const start = ctx.currentTime + delay;
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(freq, start);
                gain.gain.setValueAtTime(0.001, start);
                gain.gain.exponentialRampToValueAtTime(volume, start + 0.015);
                gain.gain.exponentialRampToValueAtTime(0.001, start + duration);
                osc.connect(gain);
                gain.connect(ctx.destination);
                osc.start(start);
                osc.stop(start + duration + 0.02);
            } catch (e) {}
        }

        // صوت تصفيق جماعي قوي وواضح ومسموع جداً
        function playRealisticApplause() {
            try {
                const ctx = unlockAudioEngine();
                if (!ctx) return;

                const duration = 2.8;
                const sampleRate = ctx.sampleRate;
                const length = Math.floor(sampleRate * duration);
                const noiseBuffer = ctx.createBuffer(1, length, sampleRate);
                const data = noiseBuffer.getChannelData(0);

                // توليد ضوضاء دافئة غنية تحاكي صوت تصفيق الأيدي الواقعي
                let b0 = 0, b1 = 0, b2 = 0;
                for (let i = 0; i < length; i++) {
                    const white = Math.random() * 2 - 1;
                    b0 = 0.99765 * b0 + white * 0.0990460;
                    b1 = 0.96300 * b1 + white * 0.2965164;
                    b2 = 0.57000 * b2 + white * 1.0526913;
                    data[i] = (b0 + b1 + b2 + white * 0.1848) * 0.45;
                }

                // 28 نبضة تصفيق متتالية ومتداخلة مع نغمة احتفال مبهجة في البداية
                playSingleNote(523.25, 0.12, 0.0, 0.22);
                playSingleNote(659.25, 0.12, 0.09, 0.22);
                playSingleNote(783.99, 0.22, 0.18, 0.25);

                const totalClaps = 28;
                for (let i = 0; i < totalClaps; i++) {
                    const start = ctx.currentTime + (i * 0.082) + (Math.random() * 0.038);
                    const clapDuration = 0.095 + Math.random() * 0.045;

                    const src = ctx.createBufferSource();
                    src.buffer = noiseBuffer;

                    const filter = ctx.createBiquadFilter();
                    filter.type = 'bandpass';
                    filter.frequency.value = 950 + Math.random() * 850;
                    filter.Q.value = 1.0;

                    const gain = ctx.createGain();
                    const peakGain = 0.55 * (1 - (i / (totalClaps + 8)));
                    gain.gain.setValueAtTime(0.001, start);
                    gain.gain.exponentialRampToValueAtTime(Math.max(0.08, peakGain), start + 0.01);
                    gain.gain.exponentialRampToValueAtTime(0.001, start + clapDuration);

                    src.connect(filter);
                    filter.connect(gain);
                    gain.connect(ctx.destination);

                    src.start(start);
                    src.stop(start + clapDuration + 0.02);
                }
            } catch (e) {
                console.error('Applause sound error:', e);
            }
        }

        // تحميل الأصوات المتاحة على الجهاز
        function refreshSpeechVoices() {
            if (!('speechSynthesis' in window)) return [];
            const list = window.speechSynthesis.getVoices();
            if (list && list.length > 0) {
                cachedVoices = list;
            }
            return cachedVoices;
        }

        if ('speechSynthesis' in window) {
            refreshSpeechVoices();
            window.speechSynthesis.onvoiceschanged = refreshSpeechVoices;
        }

        // =========================================================
        // 3. إدارة الحالة والتخزين المحلي
        // =========================================================
        function loadState() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) return { ...INITIAL_DATA, ...JSON.parse(saved) };
            } catch (e) {}
            return JSON.parse(JSON.stringify(INITIAL_DATA));
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {}
        }

        function loadNotes() {
            try {
                const saved = localStorage.getItem(NOTES_KEY);
                return saved ? JSON.parse(saved) : [
                    { id: 101, text: 'شرب 8 كوبايات مية النهاردة 💧', date: 'اليوم' }
                ];
            } catch (e) {
                return [];
            }
        }

        function saveNotes() {
            try {
                localStorage.setItem(NOTES_KEY, JSON.stringify(notes));
            } catch (e) {}
        }

        // التهيئة عند فتح الصفحة
        window.onload = function () {
            applyMainTexts();
            renderCurrentStory();
            renderLiveCards();
            renderNotesList();
            refreshBrushUI();
            refreshSpeechVoices();
        };

        function applyMainTexts() {
            document.getElementById('header-app-title').textContent = state.appTitle;
            document.title = state.appTitle;
            document.getElementById('welcome-banner-text').textContent = state.welcomeText;
            document.getElementById('edit-app-title').value = state.appTitle;
            document.getElementById('edit-welcome-msg').value = state.welcomeText;
        }

        // إشعار عائم مخصص
        let toastTimeout;
        function showToast(message, icon = '✨') {
            const wrapper = document.getElementById('toast-wrapper');
            document.getElementById('toast-text').textContent = message;
            document.getElementById('toast-icon').textContent = icon;
            wrapper.classList.remove('opacity-0', 'translate-y-4');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                wrapper.classList.add('opacity-0', 'translate-y-4');
            }, 3200);
        }

        // تحديث تنبيه الخطوة التالية الذكي مع نغمة تنبيه
        function setNextStepBanner(msg, btnText, callbackFn, withSound = true) {
            document.getElementById('next-step-message').textContent = msg;
            document.getElementById('next-step-btn-text').textContent = btnText;
            currentNextAction = callbackFn;
            if (withSound) playMusicalChime(659.25);
        }

        function triggerNextStepAction() {
            unlockAudioEngine();
            if (typeof currentNextAction === 'function') currentNextAction();
        }

        // التنقل بين التبويبات الخمسة
        function openTab(tabNumber) {
            stopStorySpeech();
            for (let i = 1; i <= 5; i++) {
                const panel = document.getElementById(`tab-panel-${i}`);
                const btn = document.getElementById(`nav-tab-${i}`);
                if (i === tabNumber) {
                    panel.classList.remove('hidden');
                    btn.classList.add('border-[#2B4C7E]', 'ring-2', 'ring-[#2B4C7E]/20', 'bg-[#FAF8F5]');
                    btn.classList.remove('border-[#D9C5B2]/80', 'bg-white');
                } else {
                    panel.classList.add('hidden');
                    btn.classList.remove('border-[#2B4C7E]', 'ring-2', 'ring-[#2B4C7E]/20', 'bg-[#FAF8F5]');
                    btn.classList.add('border-[#D9C5B2]/80', 'bg-white');
                }
            }
        }

        // =========================================================
        // 4. التبويب 1: حكاية ومعلومة + قراءة صوتية + تصفيق
        // =========================================================
        // الحالة الصريحة للقراءة والمؤقت المستقل لتحريك الكلمات ونقاط الكلام
        const readingState = {
            active: false,
            wordIndex: 0,
            totalWords: 0,
            stepTimer: null,
            finishTimer: null,
            startedAt: 0
        };

        function setSpeakingDotsVisible(visible) {
            const dotsEl = document.getElementById('speaking-dots-indicator');
            if (!dotsEl) return;
            if (visible) {
                dotsEl.classList.remove('hidden');
                dotsEl.classList.add('flex');
            } else {
                dotsEl.classList.add('hidden');
                dotsEl.classList.remove('flex');
            }
        }

        function highlightWordAt(index) {
            const allWords = document.querySelectorAll('#story-content-box .word-item');
            allWords.forEach((el, idx) => {
                if (idx === index) {
                    el.classList.add('active');
                } else {
                    el.classList.remove('active');
                }
            });
        }

        function renderStoryWords(text) {
            const box = document.getElementById('story-content-box');
            const words = String(text || '').trim().split(/\s+/).filter(Boolean);
            readingState.totalWords = words.length;
            if (words.length === 0) {
                box.textContent = text;
                return;
            }
            box.innerHTML = words
                .map((word, idx) => `<span class="word-item" data-word-index="${idx}">${escapeHtml(word)}</span>`)
                .join(' ');
        }

        function renderCurrentStory() {
            const item = state.stories[activeStoryIdx];
            document.getElementById('story-index-badge').textContent = `${activeStoryIdx + 1} / ${state.stories.length}`;
            document.getElementById('story-icon').textContent = item.icon || '💡';
            document.getElementById('story-tag').textContent = item.tag || 'حكمة ومعلومة';
            document.getElementById('story-heading').textContent = item.title;
            renderStoryWords(item.body);
            document.getElementById('story-quiz-question').textContent = item.question;

            document.getElementById('story-applause-card').classList.add('hidden');
            const fb = document.getElementById('story-quiz-feedback');
            fb.classList.add('hidden');

            const optsDiv = document.getElementById('story-quiz-options');
            optsDiv.innerHTML = '';
            item.options.forEach((opt, i) => {
                const b = document.createElement('button');
                b.className = "p-4 rounded-2xl border-2 border-[#D9C5B2] hover:border-[#2B4C7E] bg-[#FAF8F5] hover:bg-blue-50/60 text-right font-bold text-sm sm:text-base text-slate-800 transition flex items-center justify-between";
                b.innerHTML = `<span>${escapeHtml(opt)}</span><span class="text-xs text-[#8C6239]">اختر</span>`;
                b.onclick = () => verifyStoryQuiz(i, b);
                optsDiv.appendChild(b);
            });
        }

        function verifyStoryQuiz(idx, btn) {
            unlockAudioEngine();
            const item = state.stories[activeStoryIdx];
            const fb = document.getElementById('story-quiz-feedback');
            fb.classList.remove('hidden', 'bg-emerald-50', 'text-emerald-900', 'bg-amber-50', 'text-amber-900');

            if (idx === item.correctIndex) {
                btn.classList.add('border-emerald-600', 'bg-emerald-50');
                fb.classList.add('bg-emerald-50', 'text-emerald-900');
                fb.textContent = `🎉 ${item.reply}`;
                completeReadingWithApplause();
            } else {
                btn.classList.add('border-amber-500', 'bg-amber-50');
                fb.classList.add('bg-amber-50', 'text-amber-900');
                fb.textContent = `💡 قريبة جداً! الإجابة الأدق هي: "${item.options[item.correctIndex]}".`;
                playSingleNote(330, 0.18);
            }
        }

        function nextStorySlide() {
            stopStorySpeech();
            activeStoryIdx = (activeStoryIdx + 1) % state.stories.length;
            renderCurrentStory();
        }

        // الاحتفال والتصفيق عند إتمام القراءة أو الاستماع
        function completeReadingWithApplause() {
            unlockAudioEngine();
            document.getElementById('story-applause-card').classList.remove('hidden');
            playRealisticApplause();
            spawnConfettiStars();
            showToast('برافو! أحسنت القراءة والاستماع 👏🎉', '👏');
            setNextStepBanner(
                'ممتاز! تحب دلوقتي ترتب أولويات يومك في لوحة القرار السريع؟',
                'افتح لوحة القرار',
                () => openTab(2),
                false
            );
        }

        function spawnConfettiStars() {
            const layer = document.getElementById('confetti-layer');
            const icons = ['👏', '⭐', '🎉', '✨', '🌟'];
            for (let i = 0; i < 26; i++) {
                const el = document.createElement('span');
                el.className = 'confetti-item text-2xl sm:text-3xl';
                el.textContent = icons[i % icons.length];
                el.style.left = `${Math.random() * 95}%`;
                el.style.animationDelay = `${Math.random() * 0.4}s`;
                layer.appendChild(el);
                setTimeout(() => el.remove(), 3000);
            }
        }

        // مؤقت مستقل مضمون لتحريك الكلمات (.word-item.active) ونقاط الكلام فوراً
        function startGuaranteedWordAnimation(words, stepIntervalMs, totalDurationMs) {
            clearInterval(readingState.stepTimer);
            clearTimeout(readingState.finishTimer);

            readingState.wordIndex = 0;
            readingState.totalWords = words.length;
            readingState.startedAt = Date.now();

            if (words.length > 0) {
                highlightWordAt(0);
            }

            readingState.stepTimer = setInterval(() => {
                if (!readingState.active || !isReadingNow) {
                    clearInterval(readingState.stepTimer);
                    return;
                }
                readingState.wordIndex++;
                if (readingState.wordIndex < readingState.totalWords) {
                    highlightWordAt(readingState.wordIndex);
                } else {
                    clearInterval(readingState.stepTimer);
                }
            }, stepIntervalMs);

            readingState.finishTimer = setTimeout(() => {
                if (readingState.active && isReadingNow) {
                    stopStorySpeech();
                    completeReadingWithApplause();
                }
            }, totalDurationMs);
        }

        // تشغيل قراءة الحكاية مع حركة فورية ومضمونة للكلمات ونقاط الكلام حتى لو تأخر speechSynthesis أو لم يطلق onboundary
        function startStorySpeech() {
            unlockAudioEngine();
            if (isReadingNow || readingState.active) {
                stopStorySpeech();
                return;
            }

            const item = state.stories[activeStoryIdx];
            const textToRead = `${item.title}. ${item.body}`;
            const words = String(item.body || '').trim().split(/\s+/).filter(Boolean);

            renderStoryWords(item.body);
            isReadingNow = true;
            readingState.active = true;

            // إظهار موجات الصوت ونقاط الكلام وزر الإيقاف فوراً
            document.getElementById('speech-wave-bars').classList.remove('hidden');
            document.getElementById('speech-wave-bars').classList.add('flex');
            document.getElementById('btn-stop-story').classList.remove('hidden');
            setSpeakingDotsVisible(true);

            // حساب سرعة التظليل المستقل بحيث يغطي النص بالكامل بسلاسة ووضوح
            const stepMs = 340;
            const totalDurationMs = Math.max(4500, words.length * stepMs + 500);
            startGuaranteedWordAnimation(words, stepMs, totalDurationMs);

            // محاولة تشغيل النطق الصوتي speechSynthesis دون تعطيل حركة الكلمات أو نقاط الكلام
            try {
                if ('speechSynthesis' in window) {
                    window.speechSynthesis.cancel();
                    const voices = refreshSpeechVoices();
                    const bestArabicVoice =
                        voices.find(v => v.lang && v.lang.toLowerCase().includes('ar-eg')) ||
                        voices.find(v => v.lang && v.lang.toLowerCase().includes('ar-sa')) ||
                        voices.find(v => v.lang && v.lang.toLowerCase().startsWith('ar'));

                    const utter = new SpeechSynthesisUtterance(textToRead);
                    utter.lang = bestArabicVoice ? bestArabicVoice.lang : 'ar-SA';
                    if (bestArabicVoice) utter.voice = bestArabicVoice;
                    utter.rate = 0.95;
                    utter.pitch = 1.0;
                    utter.volume = 1.0;

                    utter.onboundary = () => {
                        if (!readingState.active || !isReadingNow) return;
                        if (readingState.wordIndex + 1 < readingState.totalWords) {
                            readingState.wordIndex++;
                            highlightWordAt(readingState.wordIndex);
                        }
                    };

                    utter.onend = () => {
                        if (readingState.active && isReadingNow) {
                            stopStorySpeech();
                            completeReadingWithApplause();
                        }
                    };

                    utter.onerror = () => {
                        // يستمر المؤقت المستقل تلقائياً حتى لو فشل النطق أو تأخر
                    };

                    setTimeout(() => {
                        if (!readingState.active || !isReadingNow) return;
                        try {
                            window.speechSynthesis.speak(utter);
                        } catch (speakErr) {
                            console.warn('Speech speak fallback:', speakErr);
                        }
                    }, 50);
                }
            } catch (err) {
                console.warn('Speech synthesis error:', err);
            }
        }

        function stopStorySpeech() {
            isReadingNow = false;
            readingState.active = false;
            readingState.wordIndex = 0;

            clearInterval(readingState.stepTimer);
            clearTimeout(readingState.finishTimer);
            clearInterval(highlightInterval);
            clearInterval(acousticBeatInterval);
            clearTimeout(fallbackFinishTimeout);

            try {
                if ('speechSynthesis' in window) {
                    window.speechSynthesis.cancel();
                }
            } catch (e) {}

            document.querySelectorAll('#story-content-box .word-item.active').forEach(el => {
                el.classList.remove('active');
            });

            setSpeakingDotsVisible(false);
            document.getElementById('speech-wave-bars').classList.add('hidden');
            document.getElementById('speech-wave-bars').classList.remove('flex');
            document.getElementById('btn-stop-story').classList.add('hidden');
        }

        // =========================================================
        // 5. التبويب 2: لوحة القرار السريع
        // =========================================================
        function chooseDecision(qNum, val, btn) {
            unlockAudioEngine();
            decisionChoice[qNum] = val;
            playSingleNote(440 + qNum * 70, 0.11);

            document.querySelectorAll(`.dec-btn-${qNum}`).forEach(el => {
                el.classList.remove('bg-[#2B4C7E]', 'text-white', 'border-[#2B4C7E]');
                el.classList.add('bg-white', 'text-slate-800', 'border-slate-200');
            });
            btn.classList.remove('bg-white', 'text-slate-800', 'border-slate-200');
            btn.classList.add('bg-[#2B4C7E]', 'text-white', 'border-[#2B4C7E]');

            if (decisionChoice[1] && decisionChoice[2] && decisionChoice[3]) {
                buildDecisionOutput();
            }
        }

        function buildDecisionOutput() {
            const { 1: topic, 2: status, 3: goal } = decisionChoice;
            let title = '';
            let items = [];
            let note = '';

            if (topic === 'budget') {
                title = '✅ خطة ضبط المصاريف والميزانية';
                items = [
                    '1️⃣ اكتب المصاريف الأساسية الثابتة للشهر في ورقة واحدة دلوقتي.',
                    status === 'busy' ? '2️⃣ وقّف أي مشتريات غير ضرورية لمدة أسبوع واحد لحد ما الميزانية تستقر.' : '2️⃣ حدد مبلغ ثابت للأسبوع في ظرف منفصل والتزم بيه.',
                    goal === 'safe' ? '3️⃣ اعزل 10% من دخلك أول ما يوصلك للادخار والطوارئ.' : '3️⃣ راجع مصاريف آخر 3 أيام واحذف أكبر بند بيستهلك فلوس بدون داعي.'
                ];
                note = '💡 نصيحة: كتابة المصروفات اليومية بتوفر عليك أكتر من 20% من دخلك تلقائياً.';
            } else if (topic === 'focus') {
                title = '✅ خطة إنجاز المهام وفك الزحمة';
                items = [
                    '1️⃣ اختار أهم مهمة واحدة بس لو خلصتها النهاردة هتحس براحة كبيرة.',
                    status === 'busy' ? '2️⃣ افصل إشعارات الموبايل 40 دقيقة وركز في المهمة دي وبس.' : '2️⃣ قسّم يومك لـ 3 فترات واضحة وكل فترة ليها هدف واحد محدد.',
                    goal === 'fast' ? '3️⃣ ابدأ بأول 5 دقايق فوراً عشان تكسر حاجز التأجيل.' : '3️⃣ خصص 15 دقيقة بالليل لترتيب مهام تاني يوم.'
                ];
                note = '💡 نصيحة: التركيز في مهمة واحدة لحد ما تخلص أسرع بكتير من فتح 5 حاجات سوا.';
            } else {
                title = '✅ خطة الانطلاق في فكرتك الجديدة';
                items = [
                    '1️⃣ لخّص فكرتك في 3 سطور: المشكلة اللي بتحلها، مين هيستفيد، وأول خطوة.',
                    status === 'fresh' ? '2️⃣ اعمل نموذج تجريبي بسيط بأقل تكلفة واعرضه على 5 أشخاص.' : '2️⃣ حدد أكبر عقبة واقفة قدامك دلوقتي واكتب أبسط حل ليها.',
                    goal === 'safe' ? '3️⃣ ما تصرفش مبالغ كبيرة في البداية قبل ما تتأكد من احتياج الناس.' : '3️⃣ نفذ خطوة عملية النهاردة حتى لو مكالمة أو كتابة مسودة.'
                ];
                note = '💡 نصيحة: البداية البسيطة السريعة دايماً بتغلب التخطيط الطويل بدون تنفيذ.';
            }

            document.getElementById('decision-empty-state').classList.add('hidden');
            document.getElementById('decision-plan-result').classList.remove('hidden');
            document.getElementById('decision-plan-title').textContent = title;
            document.getElementById('decision-plan-note').textContent = note;
            document.getElementById('decision-plan-list').innerHTML = items.map(x => `<li class="bg-white/10 p-3.5 rounded-2xl border border-white/15">${x}</li>`).join('');

            playMusicalChime(587.33);
            setNextStepBanner(
                'خطتك جاهزة! سجّل أهم خطوة منها في النوت الصغير عشان متنسهاش.',
                'افتح النوت الصغير',
                () => openTab(5),
                false
            );
        }

        function resetDecisionBoard() {
            decisionChoice = { 1: null, 2: null, 3: null };
            [1, 2, 3].forEach(n => {
                document.querySelectorAll(`.dec-btn-${n}`).forEach(el => {
                    el.classList.remove('bg-[#2B4C7E]', 'text-white', 'border-[#2B4C7E]');
                    el.classList.add('bg-white', 'text-slate-800', 'border-slate-200');
                });
            });
            document.getElementById('decision-empty-state').classList.remove('hidden');
            document.getElementById('decision-plan-result').classList.add('hidden');
        }

        function copyGeneratedPlan() {
            const title = document.getElementById('decision-plan-title').textContent;
            const steps = Array.from(document.querySelectorAll('#decision-plan-list li')).map(li => li.textContent).join('\n');
            const note = document.getElementById('decision-plan-note').textContent;
            const full = `${title}\n\n${steps}\n\n${note}\n— ${state.appTitle}`;

            const ta = document.createElement('textarea');
            ta.value = full;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
            showToast('تم نسخ خطتك بنجاح! 📋', '✅');
        }

        // =========================================================
        // 6. التبويب 3: واجهة بصرية حية (بطاقات 3D)
        // =========================================================
        function renderLiveCards() {
            const grid = document.getElementById('live-cards-container');
            grid.innerHTML = '';

            state.liveCards.forEach((c, idx) => {
                const cardWrap = document.createElement('div');
                cardWrap.className = 'perspective-1000 h-60 cursor-pointer select-none';
                cardWrap.onclick = () => flipOneCard(idx, cardWrap);

                cardWrap.innerHTML = `
                    <div class="card-flip-inner relative w-full h-full transform-style-3d rounded-3xl shadow-md">
                        <div class="backface-hidden absolute inset-0 rounded-3xl bg-gradient-to-br ${c.bg} text-white p-5 flex flex-col justify-between border border-white/15">
                            <div class="flex items-center justify-between">
                                <span class="text-xs font-bold bg-white/15 px-3 py-1 rounded-full">${escapeHtml(c.tag)}</span>
                                <span class="text-2xl">${c.icon}</span>
                            </div>
                            <div class="space-y-1">
                                <h3 class="font-heading font-extrabold text-lg sm:text-xl leading-snug">${escapeHtml(c.front)}</h3>
                                <p class="text-xs text-white/80">👆 المس لقلب البطاقة</p>
                            </div>
                        </div>

                        <div class="backface-hidden rotate-y-180 absolute inset-0 rounded-3xl bg-[#F4EDE4] border-2 border-[#8C6239] text-slate-900 p-5 flex flex-col justify-between">
                            <div class="flex items-center justify-between border-b border-[#D9C5B2] pb-2">
                                <span class="text-xs font-extrabold text-[#8C6239]">${escapeHtml(c.tag)}</span>
                                <span class="text-lg">${c.icon}</span>
                            </div>
                            <p class="text-sm sm:text-base font-bold text-slate-800 leading-relaxed my-auto">${escapeHtml(c.back)}</p>
                            <span class="text-xs text-[#2B4C7E] font-bold text-left">↩️ المس للرجوع</span>
                        </div>
                    </div>
                `;
                grid.appendChild(cardWrap);
            });
            updateLiveCardsBar();
        }

        function flipOneCard(idx, wrap) {
            unlockAudioEngine();
            const inner = wrap.querySelector('.card-flip-inner');
            inner.classList.toggle('rotate-y-180');
            flippedSet.add(idx);
            playSingleNote(587.33, 0.1);
            updateLiveCardsBar();

            if (flippedSet.size === state.liveCards.length) {
                setNextStepBanner(
                    'رائع! اكتشفت كل البطاقات. حان وقت العناية بأسنانك في مؤقت الدقيقتين!',
                    'افتح مؤقت الأسنان',
                    () => openTab(4)
                );
            }
        }

        function updateLiveCardsBar() {
            const total = state.liveCards.length || 1;
            const pct = Math.round((flippedSet.size / total) * 100);
            document.getElementById('live-cards-bar').style.width = `${pct}%`;
            document.getElementById('live-cards-percent').textContent = `${pct}%`;
        }

        // =========================================================
        // 7. التبويب 4: مؤقت غسيل الأسنان (120 ثانية / 4 جوانب)
        // =========================================================
        const MOUTH_GUIDES = [
            '1. نظّف الفك العلوي اليمين بحركات دائرية لطيفة (30 ثانية)',
            '2. انتقل الآن إلى الفك العلوي اليسار (30 ثانية)',
            '3. انتقل الآن إلى الفك السفلي اليمين (30 ثانية)',
            '4. أخيراً نظّف الفك السفلي اليسار (30 ثانية)'
        ];

        let brushSecondsLeft = 120;
        let brushTimerId = null;
        let currentSpokenQuad = -1;

        function toggleBrushCountdown() {
            unlockAudioEngine();
            if (brushTimerId) {
                clearInterval(brushTimerId);
                brushTimerId = null;
                document.getElementById('brush-play-icon').textContent = '▶️';
                document.getElementById('brush-play-label').textContent = 'استكمال الغسيل';
                return;
            }

            if (brushSecondsLeft <= 0) {
                brushSecondsLeft = 120;
                currentSpokenQuad = -1;
            }

            document.getElementById('brush-play-icon').textContent = '⏸️';
            document.getElementById('brush-play-label').textContent = 'إيقاف مؤقت';
            refreshBrushUI();

            brushTimerId = setInterval(() => {
                brushSecondsLeft--;
                refreshBrushUI();

                if (brushSecondsLeft <= 0) {
                    clearInterval(brushTimerId);
                    brushTimerId = null;
                    document.getElementById('brush-play-icon').textContent = '▶️';
                    document.getElementById('brush-play-label').textContent = 'ابدأ مرة أخرى';
                    document.getElementById('brush-current-guide').textContent = '🎉 أحسنت! أتممت دقيقتين غسيل أسنان بنجاح';
                    playRealisticApplause();
                    spawnConfettiStars();
                    showToast('عاش! أسنانك نظيفة ومنتعشة 🦷👏', '🎉');
                    setNextStepBanner(
                        'ممتاز! سجّل تذكيرك أو مهامك القادمة في النوت الصغير.',
                        'افتح النوت الصغير',
                        () => openTab(5),
                        false
                    );
                }
            }, 1000);
        }

        function resetBrushCountdown() {
            if (brushTimerId) {
                clearInterval(brushTimerId);
                brushTimerId = null;
            }
            brushSecondsLeft = 120;
            currentSpokenQuad = -1;
            document.getElementById('brush-play-icon').textContent = '▶️';
            document.getElementById('brush-play-label').textContent = 'ابدأ الغسيل (دقيقتان)';
            document.getElementById('brush-current-guide').textContent = 'اضغط ابدأ لتقسيم الدقيقتين على 4 جوانب (30 ثانية لكل جانب)';
            refreshBrushUI(true);
        }

        function refreshBrushUI(isReset = false) {
            const m = String(Math.floor(brushSecondsLeft / 60)).padStart(2, '0');
            const s = String(brushSecondsLeft % 60).padStart(2, '0');
            document.getElementById('brush-clock-text').textContent = `${m}:${s}`;

            const elapsed = 120 - brushSecondsLeft;
            const pct = Math.min(100, Math.round((elapsed / 120) * 100));
            document.getElementById('brush-progress-fill').style.width = `${pct}%`;

            const activeQuad = isReset || brushSecondsLeft === 120
                ? -1
                : Math.min(3, Math.floor(elapsed / 30));

            for (let q = 0; q < 4; q++) {
                const box = document.getElementById(`mouth-quad-${q}`);
                const spans = box.querySelectorAll('span');
                if (q === activeQuad && brushSecondsLeft > 0) {
                    box.className = 'p-4 sm:p-5 rounded-2xl border-2 border-[#2B4C7E] bg-[#2B4C7E] text-white text-center shadow-md scale-[1.03] transition-all';
                    spans[1].className = 'text-sm sm:text-base font-extrabold text-amber-200 block mt-1';
                    spans[2].className = 'text-xs text-blue-100';
                } else if (activeQuad > q || brushSecondsLeft === 0) {
                    box.className = 'p-4 sm:p-5 rounded-2xl border-2 border-emerald-500 bg-emerald-50 text-center transition-all';
                    spans[1].className = 'text-sm sm:text-base font-extrabold text-emerald-900 block mt-1';
                    spans[2].className = 'text-xs text-emerald-700';
                } else {
                    box.className = 'p-4 sm:p-5 rounded-2xl border-2 border-[#D9C5B2] bg-white text-center transition-all';
                    spans[1].className = 'text-sm sm:text-base font-extrabold text-[#1E3A5F] block mt-1';
                    spans[2].className = 'text-xs text-slate-500';
                }
            }

            if (activeQuad >= 0 && brushSecondsLeft > 0) {
                document.getElementById('brush-current-guide').textContent = MOUTH_GUIDES[activeQuad];
                if (activeQuad !== currentSpokenQuad) {
                    currentSpokenQuad = activeQuad;
                    playMusicalChime(523.25 + activeQuad * 55);
                }
            }
        }

        // =========================================================
        // 8. التبويب 5: نوت صغير (مفكرة سريعة)
        // =========================================================
        function saveNewNote() {
            unlockAudioEngine();
            const input = document.getElementById('note-text-input');
            const val = input.value.trim();
            if (!val) {
                showToast('اكتب ملاحظتك أولاً قبل الحفظ.', '✍️');
                return;
            }

            const timeStr = new Date().toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' });
            notes.unshift({ id: Date.now(), text: val, date: timeStr });
            saveNotes();
            renderNotesList();
            input.value = '';
            playSingleNote(659.25, 0.12);
            showToast('تم حفظ الملاحظة بنجاح! 📝', '✅');
        }

        function removeNoteById(id) {
            notes = notes.filter(n => n.id !== id);
            saveNotes();
            renderNotesList();
            showToast('تم حذف الملاحظة.', '🗑️');
        }

        function renderNotesList() {
            const container = document.getElementById('notes-items-list');
            document.getElementById('notes-counter-pill').textContent = `${notes.length} ملاحظات`;

            if (notes.length === 0) {
                container.innerHTML = `<div class="text-center py-8 text-sm text-slate-500 bg-[#FAF8F5] rounded-2xl border border-dashed border-[#D9C5B2]">لا توجد ملاحظات محفوظة حالياً.. اكتب أول فكرة في الخانة أعلاه!</div>`;
                return;
            }

            container.innerHTML = notes.map(n => `
                <div class="flex items-center justify-between gap-3 bg-[#FAF8F5] hover:bg-[#F4EDE4]/70 border border-[#D9C5B2] px-4 py-3.5 rounded-2xl transition">
                    <div class="space-y-0.5">
                        <p class="text-base font-bold text-slate-900 break-words">${escapeHtml(n.text)}</p>
                        <span class="text-xs text-[#8C6239] font-medium">🕒 ${escapeHtml(n.date)}</span>
                    </div>
                    <button onclick="removeNoteById(${n.id})" title="حذف الملاحظة" class="w-9 h-9 rounded-xl bg-white hover:bg-rose-50 text-slate-500 hover:text-rose-600 border border-[#D9C5B2] flex items-center justify-center text-sm font-bold shrink-0 transition">✕</button>
                </div>
            `).join('');
        }

        function escapeHtml(str) {
            return String(str).replace(/[&<>"']/g, ch => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[ch]));
        }

        // =========================================================
        // 9. نظام قفل المالك بالرقم السري (1234 مخفي تماماً)
        // =========================================================
        function clearInputById(id) {
            const field = document.getElementById(id);
            if (field) {
                field.value = '';
                field.focus();
            }
        }

        function handleOwnerLockClick() {
            unlockAudioEngine();
            if (ownerUnlocked) {
                document.getElementById('owner-admin-panel').scrollIntoView({ behavior: 'smooth' });
            } else {
                const modal = document.getElementById('owner-pin-modal');
                const field = document.getElementById('owner-pin-field');
                field.value = '';
                document.getElementById('owner-pin-error').classList.add('hidden');
                modal.classList.remove('hidden');
                modal.classList.add('flex');
                setTimeout(() => field.focus(), 100);
            }
        }

        function closeOwnerPinModal() {
            const modal = document.getElementById('owner-pin-modal');
            document.getElementById('owner-pin-field').value = '';
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function checkOwnerPin() {
            const field = document.getElementById('owner-pin-field');
            const entered = field.value.trim();
            field.value = '';

            if (entered === state.pin) {
                ownerUnlocked = true;
                closeOwnerPinModal();
                syncOwnerPanelUI();
                playMusicalChime(587.33);
                showToast('تم فتح قفل المالك بنجاح! 🔓', '✅');
            } else {
                document.getElementById('owner-pin-error').classList.remove('hidden');
                playSingleNote(220, 0.22);
            }
        }

        function lockOwnerMode() {
            ownerUnlocked = false;
            clearInputById('owner-pin-field');
            clearInputById('new-owner-pin');
            syncOwnerPanelUI();
            showToast('تم قفل لوحة المالك بأمان 🔒', '🛡️');
        }

        function syncOwnerPanelUI() {
            const panel = document.getElementById('owner-admin-panel');
            const lockEmoji = document.getElementById('lock-emoji');
            const lockLabel = document.getElementById('lock-label');

            if (ownerUnlocked) {
                panel.classList.remove('hidden');
                lockEmoji.textContent = '🔓';
                lockLabel.textContent = 'لوحة المالك';
            } else {
                panel.classList.add('hidden');
                lockEmoji.textContent = '🔒';
                lockLabel.textContent = 'قفل المالك';
            }
        }

        function saveOwnerGeneralSettings() {
            if (!ownerUnlocked) return;
            const titleVal = document.getElementById('edit-app-title').value.trim();
            const welcomeVal = document.getElementById('edit-welcome-msg').value.trim();
            if (titleVal) state.appTitle = titleVal;
            if (welcomeVal) state.welcomeText = welcomeVal;
            saveState();
            applyMainTexts();
            showToast('تم حفظ التعديلات بنجاح!', '✅');
        }

        function updateOwnerPin() {
            if (!ownerUnlocked) return;
            const newPin = document.getElementById('new-owner-pin').value.trim();
            if (newPin.length < 4) {
                showToast('الرقم السري يجب أن يكون 4 أرقام على الأقل.', '⚠️');
                return;
            }
            state.pin = newPin;
            saveState();
            document.getElementById('new-owner-pin').value = '';
            showToast('تم تحديث الرقم السري بنجاح! 🔑', '✅');
        }

        function addNewStoryItem() {
            if (!ownerUnlocked) return;
            const title = document.getElementById('add-story-title').value.trim();
            const body = document.getElementById('add-story-body').value.trim();
            const question = document.getElementById('add-story-question').value.trim() || '🎯 سؤال سريع: ما رأيك في هذه المعلومة؟';
            const opt1 = document.getElementById('add-story-opt1').value.trim() || 'مفيدة جداً وسأطبقها';
            const opt2 = document.getElementById('add-story-opt2').value.trim() || 'تحتاج إلى وقت';

            if (!title || !body) {
                showToast('يرجى كتابة عنوان الحكاية ونصها أولاً.', '⚠️');
                return;
            }

            state.stories.push({
                icon: '🌟',
                tag: 'إضافة المالك',
                title,
                body,
                question,
                options: [opt1, opt2],
                correctIndex: 0,
                reply: 'أحسنت الاختيار! بالتوفيق دائماً.'
            });

            saveState();
            activeStoryIdx = state.stories.length - 1;
            renderCurrentStory();

            document.getElementById('add-story-title').value = '';
            document.getElementById('add-story-body').value = '';
            document.getElementById('add-story-question').value = '';
            document.getElementById('add-story-opt1').value = '';
            document.getElementById('add-story-opt2').value = '';

            showToast('تمت إضافة الحكاية الجديدة بنجاح! 📖', '🎉');
        }
    </script>
</body>
</html>
```
