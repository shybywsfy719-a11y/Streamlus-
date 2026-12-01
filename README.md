<!DOCTYPE html>
<html lang="ar" dir="rtl" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ستريم بلس | منصة الرياضة والأفلام والكرتون</title>
    <!-- استيراد خط تجوال العربي العصري -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800;900&display=swap" rel="stylesheet">
    <!-- مكتبة أيقونات FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- إطار عمل Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Tajawal', 'sans-serif'],
                    },
                    colors: {
                        darkBg: '#090b10',
                        cardBg: '#131722',
                        accentRed: '#e50914',
                        accentGreen: '#10b981',
                        kidsBlue: '#0ea5e9',
                        kidsYellow: '#f59e0b'
                    }
                }
            }
        }
    </script>
    <style>
        /* تخصيص شريط التمرير ليكون أنيقاً ومخفياً في القوائم الأفقية */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #090b10;
        }
        ::-webkit-scrollbar-thumb {
            background: #262d3d;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #e50914;
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* تأثير التدرج على البانر الرئيسي */
        .hero-gradient {
            background: linear-gradient(to top, #090b10 10%, rgba(9, 11, 16, 0.7) 50%, rgba(9, 11, 16, 0.2) 100%),
                        linear-gradient(to left, #090b10 15%, rgba(9, 11, 16, 0.4) 60%, transparent 100%);
        }
        /* تأثير النبض للبث المباشر */
        @keyframes pulse-live {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.5; transform: scale(1.15); }
        }
        .live-dot {
            animation: pulse-live 1.5s infinite ease-in-out;
        }
        /* انتقالات ناعمة لوضع الأطفال */
        body {
            transition: background-color 0.4s ease, color 0.4s ease;
        }
    </style>
</head>
<body class="bg-darkBg text-gray-100 font-sans antialiased selection:bg-accentRed selection:text-white pb-20 md:pb-8">

    <!-- ================= الشريط العلوي (Navbar) ================= -->
    <header id="navbar" class="fixed top-0 w-full z-40 transition-all duration-300 bg-gradient-to-b from-black/90 to-transparent backdrop-blur-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 md:h-20 gap-4">
                
                <!-- الشعار + القائمة الرئيسية -->
                <div class="flex items-center gap-8">
                    <!-- الشعار -->
                    <a href="#" onclick="switchTab('home')" class="flex items-center gap-2 group">
                        <div id="logo-icon" class="w-10 h-10 rounded-xl bg-gradient-to-tr from-accentRed to-orange-500 flex items-center justify-center shadow-lg shadow-red-600/30 group-hover:scale-105 transition-transform">
                            <i class="fa-solid fa-play text-white text-lg ml-0.5"></i>
                        </div>
                        <span class="text-2xl font-black tracking-tight bg-clip-text text-transparent bg-gradient-to-l from-white to-gray-400">
                            ستريم<span id="logo-accent" class="text-accentRed">بلس</span>
                        </span>
                    </a>

                    <!-- روابط التنقل لسطح المكتب -->
                    <nav id="desktop-nav" class="hidden md:flex items-center gap-1 bg-white/5 p-1 rounded-2xl border border-white/10">
                        <button onclick="switchTab('home')" data-tab="home" class="nav-btn active px-4 py-2 rounded-xl text-sm font-bold transition-all bg-accentRed text-white shadow-md">
                            الرئيسية
                        </button>
                        <button onclick="switchTab('sports')" data-tab="sports" class="nav-btn px-4 py-2 rounded-xl text-sm font-bold text-gray-300 hover:text-white hover:bg-white/5 transition-all flex items-center gap-2">
                            <span>الرياضة</span>
                            <span class="w-2 h-2 rounded-full bg-accentGreen live-dot"></span>
                        </button>
                        <button onclick="switchTab('movies')" data-tab="movies" class="nav-btn px-4 py-2 rounded-xl text-sm font-bold text-gray-300 hover:text-white hover:bg-white/5 transition-all">
                            الأفلام
                        </button>
                        <button onclick="switchTab('series')" data-tab="series" class="nav-btn px-4 py-2 rounded-xl text-sm font-bold text-gray-300 hover:text-white hover:bg-white/5 transition-all">
                            المسلسلات
                        </button>
                        <button onclick="switchTab('cartoon')" data-tab="cartoon" class="nav-btn px-4 py-2 rounded-xl text-sm font-bold text-gray-300 hover:text-white hover:bg-white/5 transition-all">
                            الكرتون
                        </button>
                        <button onclick="switchTab('mylist')" data-tab="mylist" class="nav-btn px-4 py-2 rounded-xl text-sm font-bold text-gray-300 hover:text-white hover:bg-white/5 transition-all flex items-center gap-1.5">
                            <span>قائمتي</span>
                            <span id="mylist-badge" class="bg-white/20 text-xs px-1.5 py-0.5 rounded-full">0</span>
                        </button>
                    </nav>
                </div>

                <!-- أدوات البحث ووضع الأطفال -->
                <div class="flex items-center gap-3">
                    <!-- شريط البحث الحي -->
                    <div class="relative flex items-center">
                        <input type="text" id="search-input" onkeyup="handleSearch(this.value)" placeholder="ابحث عن فيلم، مباراة، أنمي..." 
                            class="w-36 sm:w-56 lg:w-64 bg-white/10 border border-white/15 text-sm text-white placeholder-gray-400 rounded-full py-2 pr-9 pl-4 focus:outline-none focus:w-48 sm:focus:w-72 focus:border-accentRed focus:bg-cardBg transition-all">
                        <i class="fa-solid fa-magnifying-glass text-gray-400 absolute right-3.5 text-sm pointer-events-none"></i>
                        <button id="clear-search" onclick="clearSearch()" class="hidden absolute left-3 text-gray-400 hover:text-white text-xs">
                            <i class="fa-solid fa-xmark"></i>
                        </button>
                    </div>

                    <!-- زر تبديل وضع الأطفال (Kids Mode Toggle) -->
                    <button id="kids-mode-btn" onclick="toggleKidsMode()" title="تفعيل وضع الأطفال الآمن"
                        class="flex items-center gap-2 px-3.5 py-2 rounded-full bg-gradient-to-r from-sky-500/20 to-amber-500/20 border border-sky-400/30 hover:border-sky-400 text-sky-300 font-bold text-xs sm:text-sm transition-all shadow-sm">
                        <i class="fa-solid fa-child-reaching text-base text-amber-400"></i>
                        <span class="hidden sm:inline" id="kids-btn-text">وضع الأطفال</span>
                    </button>
                </div>

            </div>
        </div>
    </header>

    <!-- ================= المحتوى الرئيسي ================= -->
    <main id="main-content" class="min-h-screen">

        <!-- قسم نتائج البحث (يظهر فقط عند الكتابة في البحث) -->
        <section id="search-results-section" class="hidden pt-28 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
            <div class="flex items-center justify-between mb-6">
                <h2 class="text-2xl font-bold flex items-center gap-2">
                    <i class="fa-solid fa-search text-accentRed"></i>
                    <span>نتائج البحث عن: <span id="search-query-display" class="text-accentRed"></span></span>
                </h2>
                <button onclick="clearSearch()" class="text-sm text-gray-400 hover:text-white bg-white/5 px-3 py-1.5 rounded-lg">إغلاق البحث</button>
            </div>
            <div id="search-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-4 sm:gap-6"></div>
        </section>

        <!-- حاوية العرض الديناميكي للأقسام -->
        <div id="dynamic-view">
            
            <!-- 1. البانر الرئيسي المتحرك (Hero Slider) -->
            <section id="hero-section" class="relative w-full h-[75vh] md:h-[85vh] overflow-hidden">
                <!-- صورة الخلفية -->
                <img id="hero-bg" src="https://images.unsplash.com/photo-1574629810360-7efbbe195018?auto=format&fit=crop&w=1920&q=80" 
                     alt="Hero Banner" class="w-full h-full object-cover object-center transition-all duration-700 scale-105">
                
                <!-- طبقة التدرج اللوني -->
                <div class="absolute inset-0 hero-gradient"></div>

                <!-- محتوى البانر -->
                <div class="absolute inset-0 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col justify-end pb-16 md:pb-24">
                    <div class="max-w-2xl space-y-4">
                        <!-- شارة التصنيف -->
                        <div class="flex items-center gap-3">
                            <span id="hero-badge" class="px-3 py-1 rounded-full text-xs font-extrabold bg-accentGreen text-black flex items-center gap-1.5 shadow-lg">
                                <span class="w-2 h-2 rounded-full bg-black live-dot"></span> مباشر الآن
                            </span>
                            <span id="hero-meta" class="text-sm font-medium text-gray-300 bg-white/10 backdrop-blur-md px-3 py-1 rounded-full">
                                دوري أبطال أوروبا • 4K Ultra HD
                            </span>
                        </div>

                        <!-- العنوان -->
                        <h1 id="hero-title" class="text-3xl sm:text-5xl md:text-6xl font-black text-white leading-tight drop-shadow-lg">
                            ريال مدريد ضد مانشستر سيتي
                        </h1>

                        <!-- الوصف -->
                        <p id="hero-desc" class="text-gray-300 text-sm sm:text-base md:text-lg line-clamp-2 leading-relaxed">
                            قمة كروية نارية في ربع نهائي دوري الأبطال بتعليق عربي حصري وجودة بث فائقة بدون تقطيع مع استوديو تحليلي متكامل.
                        </p>

                        <!-- أزرار التفاعل -->
                        <div class="flex flex-wrap items-center gap-3 pt-2">
                            <button id="hero-play-btn" onclick="playCurrentHero()" class="px-6 sm:px-8 py-3.5 rounded-xl bg-accentRed hover:bg-red-700 text-white font-bold text-sm sm:text-base flex items-center gap-2.5 shadow-lg shadow-red-600/30 transition-all transform hover:scale-105">
                                <i class="fa-solid fa-play"></i>
                                <span>مشاهدة الآن</span>
                            </button>
                            <button id="hero-list-btn" onclick="toggleHeroMyList()" class="px-5 py-3.5 rounded-xl bg-white/15 hover:bg-white/25 backdrop-blur-md text-white font-bold text-sm sm:text-base flex items-center gap-2 border border-white/10 transition-all">
                                <i class="fa-solid fa-plus"></i>
                                <span>أضف لقائمتي</span>
                            </button>
                        </div>
                    </div>

                    <!-- مؤشرات التنقل بين شرائح البانر -->
                    <div id="hero-dots" class="flex items-center gap-2 mt-8">
                        <!-- يتم توليدها عبر JS -->
                    </div>
                </div>
            </section>

            <!-- 2. شريط المباريات المباشرة وجدول اليوم (يظهر في الرئيسية وقسم الرياضة) -->
            <section id="sports-ticker-section" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 -mt-8 relative z-20 mb-10">
                <div class="bg-cardBg/90 backdrop-blur-xl border border-white/10 rounded-2xl p-4 sm:p-5 shadow-2xl">
                    <div class="flex items-center justify-between mb-4">
                        <div class="flex items-center gap-2.5">
                            <span class="w-3 h-3 rounded-full bg-accentGreen live-dot"></span>
                            <h2 class="text-lg sm:text-xl font-extrabold text-white">مباريات اليوم والبث المباشر</h2>
                        </div>
                        <button onclick="switchTab('sports')" class="text-xs sm:text-sm text-accentGreen hover:underline font-bold">
                            جدول المباريات الكامل <i class="fa-solid fa-arrow-left mr-1"></i>
                        </button>
                    </div>
                    
                    <!-- بطاقات المباريات الأفقية -->
                    <div id="matches-row" class="flex gap-4 overflow-x-auto no-scrollbar pb-2">
                        <!-- يتم توليد المباريات هنا -->
                    </div>
                </div>
            </section>

            <!-- 3. حاوية صفوف المحتوى (الأفلام، المسلسلات، الكرتون) -->
            <div id="rows-container" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
                <!-- يتم توليد الصفوف والبطاقات ديناميكياً عبر JavaScript -->
            </div>

        </div>
    </main>

    <!-- ================= شريط التنقل السفلي للهواتف (Mobile Bottom Nav) ================= -->
    <nav id="mobile-nav" class="md:hidden fixed bottom-0 inset-x-0 bg-cardBg/95 backdrop-blur-lg border-t border-white/10 z-40 px-2 py-1.5">
        <div class="flex items-center justify-around">
            <button onclick="switchTab('home')" data-tab="home" class="mobile-nav-btn active flex flex-col items-center gap-1 p-2 text-accentRed">
                <i class="fa-solid fa-house text-lg"></i>
                <span class="text-[11px] font-bold">الرئيسية</span>
            </button>
            <button onclick="switchTab('sports')" data-tab="sports" class="mobile-nav-btn flex flex-col items-center gap-1 p-2 text-gray-400">
                <div class="relative">
                    <i class="fa-solid fa-futbol text-lg"></i>
                    <span class="w-2 h-2 rounded-full bg-accentGreen absolute -top-0.5 -right-1 live-dot"></span>
                </div>
                <span class="text-[11px] font-bold">الرياضة</span>
            </button>
            <button onclick="switchTab('movies')" data-tab="movies" class="mobile-nav-btn flex flex-col items-center gap-1 p-2 text-gray-400">
                <i class="fa-solid fa-film text-lg"></i>
                <span class="text-[11px] font-bold">أفلام</span>
            </button>
            <button onclick="switchTab('series')" data-tab="series" class="mobile-nav-btn flex flex-col items-center gap-1 p-2 text-gray-400">
                <i class="fa-solid fa-tv text-lg"></i>
                <span class="text-[11px] font-bold">مسلسلات</span>
            </button>
            <button onclick="switchTab('cartoon')" data-tab="cartoon" class="mobile-nav-btn flex flex-col items-center gap-1 p-2 text-gray-400">
                <i class="fa-solid fa-wand-magic-sparkles text-lg"></i>
                <span class="text-[11px] font-bold">كرتون</span>
            </button>
            <button onclick="switchTab('mylist')" data-tab="mylist" class="mobile-nav-btn flex flex-col items-center gap-1 p-2 text-gray-400">
                <i class="fa-solid fa-bookmark text-lg"></i>
                <span class="text-[11px] font-bold">قائمتي</span>
            </button>
        </div>
    </nav>

    <!-- ================= نافذة مشغل الفيديو التفاعلي (Video Player Modal) ================= -->
    <div id="player-modal" class="fixed inset-0 z-50 hidden bg-black/95 backdrop-blur-md flex items-center justify-center p-2 sm:p-6">
        <div class="bg-cardBg border border-white/15 rounded-2xl w-full max-w-5xl overflow-hidden shadow-2xl animate-fade-in">
            
            <!-- رأس النافذة -->
            <div class="flex items-center justify-between px-4 sm:px-6 py-3.5 border-b border-white/10 bg-black/40">
                <div class="flex items-center gap-3">
                    <span id="player-badge" class="px-2.5 py-0.5 rounded-md text-xs font-bold bg-accentRed text-white">فيلم</span>
                    <h3 id="player-title" class="font-bold text-base sm:text-lg text-white truncate">عنوان المحتوى</h3>
                </div>
                <button onclick="closePlayer()" class="w-9 h-9 rounded-full bg-white/10 hover:bg-accentRed text-white flex items-center justify-center transition-colors">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>

            <!-- شاشة العرض التفاعلية -->
            <div class="relative aspect-video bg-black group overflow-hidden select-none">
                <!-- خلفية تحاكي الفيديو -->
                <img id="player-poster-bg" src="" alt="Video Preview" class="w-full h-full object-cover opacity-60 transition-transform duration-1000">
                
                <!-- تأثير شاشة البث -->
                <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-transparent to-black/40 flex flex-col justify-between p-4 sm:p-6">
                    
                    <!-- معلومات البث العلوية داخل المشغل -->
                    <div class="flex items-center justify-between">
                        <div class="flex items-center gap-2 bg-black/60 backdrop-blur-md px-3 py-1.5 rounded-lg border border-white/10">
                            <span id="stream-indicator" class="w-2.5 h-2.5 rounded-full bg-accentGreen live-dot"></span>
                            <span id="stream-status-text" class="text-xs font-bold text-gray-200">جاري التشغيل • سيرفر رئيسي فائق السرعة</span>
                        </div>
                        <div class="bg-black/60 backdrop-blur-md px-3 py-1 rounded-lg border border-white/10 text-xs font-mono text-accentGreen" id="current-quality-display">
                            1080p FHD
                        </div>
                    </div>

                    <!-- زر التشغيل/الإيقاف المركزي -->
                    <div class="flex items-center justify-center">
                        <button id="center-play-btn" onclick="togglePlayPause()" class="w-16 h-16 sm:w-20 sm:h-20 rounded-full bg-accentRed/90 hover:bg-accentRed text-white flex items-center justify-center shadow-2xl shadow-red-600/50 transition-transform transform hover:scale-110">
                            <i id="center-play-icon" class="fa-solid fa-pause text-2xl sm:text-3xl"></i>
                        </button>
                    </div>

                    <!-- شريط التحكم السفلي للمشغل -->
                    <div class="space-y-3">
                        <!-- شريط التقدم الوهمي -->
                        <div class="w-full bg-white/20 h-1.5 rounded-full overflow-hidden cursor-pointer" onclick="seekDemo(event)">
                            <div id="video-progress" class="bg-accentRed h-full w-1/3 rounded-full relative transition-all duration-300"></div>
                        </div>

                        <!-- أزرار التحكم (الصوت، الجودة، الترجمة، ملء الشاشة) -->
                        <div class="flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm">
                            <div class="flex items-center gap-4">
                                <button onclick="togglePlayPause()" class="text-white hover:text-accentRed transition-colors">
                                    <i id="bottom-play-icon" class="fa-solid fa-pause text-base"></i>
                                </button>
                                <button onclick="toggleMute()" class="text-white hover:text-accentRed transition-colors">
                                    <i id="volume-icon" class="fa-solid fa-volume-high text-base"></i>
                                </button>
                                <span id="time-display" class="text-gray-300 font-mono text-xs">34:15 / 01:58:00</span>
                            </div>

                            <!-- خيارات الجودة والصوت -->
                            <div class="flex items-center gap-2 sm:gap-3">
                                <!-- اختيار اللغة / التعليق -->
                                <select id="audio-select" onchange="changeAudioTrack(this.value)" class="bg-white/10 border border-white/20 text-white rounded-lg px-2.5 py-1 text-xs focus:outline-none">
                                    <option value="العربية (تعليق/دبلجة)" class="bg-cardBg">الصوت: العربية</option>
                                    <option value="الإنجليزية (الأصلية)" class="bg-cardBg">الصوت: الإنجليزية</option>
                                    <option value="ترجمة عربية" class="bg-cardBg">ترجمة: العربية</option>
                                </select>

                                <!-- اختيار الجودة -->
                                <select id="quality-select" onchange="changeQuality(this.value)" class="bg-white/10 border border-white/20 text-white rounded-lg px-2.5 py-1 text-xs focus:outline-none">
                                    <option value="4K Ultra HD" class="bg-cardBg">جودة 4K</option>
                                    <option value="1080p FHD" selected class="bg-cardBg">جودة 1080p</option>
                                    <option value="720p HD" class="bg-cardBg">جودة 720p</option>
                                    <option value="480p SD" class="bg-cardBg">توفير البيانات 480p</option>
                                </select>
                            </div>
                        </div>
                    </div>

                </div>
            </div>

            <!-- تفاصيل أسفل المشغل -->
            <div class="p-4 sm:p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-cardBg">
                <div class="space-y-1">
                    <div class="flex items-center gap-3 text-xs sm:text-sm text-gray-400">
                        <span id="player-rating" class="text-amber-400 font-bold"><i class="fa-solid fa-star"></i> 9.2</span>
                        <span>•</span>
                        <span id="player-year">2025</span>
                        <span>•</span>
                        <span id="player-genre">أكشن، مغامرة</span>
                    </div>
                    <p id="player-desc" class="text-gray-300 text-xs sm:text-sm max-w-3xl leading-relaxed">
                        وصف المحتوى يظهر هنا بشكل تفصيلي.
                    </p>
                </div>
                <button id="modal-mylist-btn" onclick="toggleModalMyList()" class="shrink-0 px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs sm:text-sm font-bold flex items-center justify-center gap-2 transition-all">
                    <i class="fa-solid fa-bookmark"></i>
                    <span>حفظ في قائمتي</span>
                </button>
            </div>

        </div>
    </div>

    <!-- إشعار منبثق (Toast Notification) بديل لـ alert() -->
    <div id="toast" class="fixed bottom-20 md:bottom-8 left-1/2 -translate-x-1/2 z-50 bg-white text-black px-5 py-3 rounded-full shadow-2xl font-bold text-sm flex items-center gap-2.5 transition-all duration-300 opacity-0 pointer-events-none translate-y-4">
        <i id="toast-icon" class="fa-solid fa-circle-check text-accentGreen text-lg"></i>
        <span id="toast-msg">تمت الإضافة إلى قائمتي</span>
    </div>

    <!-- ================= كود الجافاسكريبت والبيانات التفاعلية ================= -->
    <script>
        // 1. قاعدة بيانات المحتوى (Mock Data) للتعلم والتجربة
        const mediaDatabase = [
            // --- قسم الرياضة ---
            {
                id: 'sp1',
                title: 'ريال مدريد ضد مانشستر سيتي',
                category: 'sports',
                subCategory: 'دوري أبطال أوروبا',
                isLive: true,
                time: 'مباشر • الدقيقة 68 (2 - 2)',
                rating: 'مباشر 4K',
                year: '2026',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1574629810360-7efbbe195018?auto=format&fit=crop&w=800&q=80',
                desc: 'مواجهة نارية في ربع نهائي دوري أبطال أوروبا على ملعب سانتياغو برنابيو بتعليق عربي حصري.'
            },
            {
                id: 'sp2',
                title: 'ليفربول ضد أرسنال',
                category: 'sports',
                subCategory: 'الدوري الإنجليزي الممتاز',
                isLive: true,
                time: 'مباشر • الشوط الأول (1 - 0)',
                rating: 'مباشر HD',
                year: '2026',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=800&q=80',
                desc: 'صراع صدارة الدوري الإنجليزي الممتاز في قمة كروية منتظرة على ملعب أنفيلد.'
            },
            {
                id: 'sp3',
                title: 'الهلال ضد النصر - ديربي الرياض',
                category: 'sports',
                subCategory: 'دوري روشن السعودي',
                isLive: false,
                time: 'اليوم • 21:00 بتوقيت مكة',
                rating: 'قريباً',
                year: '2026',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1518605368461-1ee7e3380115?auto=format&fit=crop&w=800&q=80',
                desc: 'ديربي العاصمة الكبير في قمة الجولة من دوري روشن السعودي للمحترفين.'
            },
            {
                id: 'sp4',
                title: 'برشلونة ضد بايرن ميونخ',
                category: 'sports',
                subCategory: 'دوري أبطال أوروبا',
                isLive: false,
                time: 'غداً • 22:00',
                rating: 'قريباً',
                year: '2026',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1431324155629-1a6deb1dec8d?auto=format&fit=crop&w=800&q=80',
                desc: 'لقاء كلاسيكي أوروبي يجمع بين العملاق الكتالوني والعملاق البافاري.'
            },

            // --- قسم الأفلام ---
            {
                id: 'mv1',
                title: 'كثيب: الجزء الثاني (Dune)',
                category: 'movies',
                subCategory: 'خيال علمي • مغامرة',
                isLive: false,
                rating: '8.9',
                year: '2024',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1534447677768-be436bb09401?auto=format&fit=crop&w=800&q=80',
                desc: 'يتحد بول أتريدس مع تشاني والفريمن في رحلة انتقام ضد المتآمرين الذين دمروا عائلته.'
            },
            {
                id: 'mv2',
                title: 'حارس الظلام: المدينة المفقودة',
                category: 'movies',
                subCategory: 'أكشن • إثارة',
                isLive: false,
                rating: '8.4',
                year: '2025',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1509347528160-9a9e33742cdb?auto=format&fit=crop&w=800&q=80',
                desc: 'في مدينة تغرق في الفوضى، يخرج بطل غامض من الظلال لإعادة العدالة وكشف أسرار الماضي.'
            },
            {
                id: 'mv3',
                title: 'ما وراء النجوم (Interstellar)',
                category: 'movies',
                subCategory: 'خيال علمي • دراما',
                isLive: false,
                rating: '9.4',
                year: '2023',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?auto=format&fit=crop&w=800&q=80',
                desc: 'فريق من المستكشفين يسافر عبر ثقب دودي في الفضاء في محاولة لضمان بقاء البشرية.'
            },
            {
                id: 'mv4',
                title: 'السباق الأخير',
                category: 'movies',
                subCategory: 'رياضة • أكشن',
                isLive: false,
                rating: '8.1',
                year: '2025',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1568605117036-5fe5e7bab0b7?auto=format&fit=crop&w=800&q=80',
                desc: 'سائق سباقات معتزل يعود إلى الحلبة لخوض التحدي الأصعب في مسيرته المهنية.'
            },

            // --- قسم المسلسلات ---
            {
                id: 'sr1',
                title: 'سادة التنانين (الموسم 2)',
                category: 'series',
                subCategory: 'فانتازيا • دراما',
                isLive: false,
                rating: '9.1',
                year: '2025',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=800&q=80',
                desc: 'صراع الممالك العظمى يشتعل من جديد مع ظهور تنانين أسطورية تغير موازين القوى.'
            },
            {
                id: 'sr2',
                title: 'الشفرة السرية',
                category: 'series',
                subCategory: 'غموض • جريمة',
                isLive: false,
                rating: '8.7',
                year: '2025',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=800&q=80',
                desc: 'محقق ذكي يطارد مجموعة من قراصنة الإنترنت الذين يهددون البنية التحتية العالمية.'
            },
            {
                id: 'sr3',
                title: 'ظلال الصحراء',
                category: 'series',
                subCategory: 'تاريخي • مغامرة',
                isLive: false,
                rating: '8.8',
                year: '2024',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1509316785289-025f5b846b35?auto=format&fit=crop&w=800&q=80',
                desc: 'ملحمة تاريخية تروي قصة رحالة عربي يجوب القارات بحثاً عن الكنز المفقود.'
            },
            {
                id: 'sr4',
                title: 'المستشفى المركزي',
                category: 'series',
                subCategory: 'دراما • طبي',
                isLive: false,
                rating: '8.3',
                year: '2025',
                isKids: false,
                image: 'https://images.unsplash.com/photo-1519494026892-80bbd2d6fd0d?auto=format&fit=crop&w=800&q=80',
                desc: 'قصص إنسانية مؤثرة وتحديات يومية يواجهها الأطباء في قسم الطوارئ.'
            },

            // --- قسم الكرتون والأنمي ---
            {
                id: 'ct1',
                title: 'مغامرات الفضاء الصغير',
                category: 'cartoon',
                subCategory: 'كرتون • مدبلج للعربية',
                isLive: false,
                rating: '9.5',
                year: '2025',
                isKids: true,
                image: 'https://images.unsplash.com/photo-1618336753974-aae8e04506aa?auto=format&fit=crop&w=800&q=80',
                desc: 'رحلة ممتعة ومليئة بالضحك لرائد فضاء صغير وصديقه الروبوت في استكشاف الكواكب الملونة.'
            },
            {
                id: 'ct2',
                title: 'أسطورة محاربي النينجا',
                category: 'cartoon',
                subCategory: 'أنمي • أكشن',
                isLive: false,
                rating: '9.3',
                year: '2025',
                isKids: true,
                image: 'https://images.unsplash.com/photo-1578632767115-351597cf2477?auto=format&fit=crop&w=800&q=80',
                desc: 'شاب طموح يتدرب ليصبح أقوى مقاتل في قريته ويحمي أصدقاءه من قوى الشر.'
            },
            {
                id: 'ct3',
                title: 'جزيرة الديناصورات المرحة',
                category: 'cartoon',
                subCategory: 'كرتون عائلي • مدبلج',
                isLive: false,
                rating: '8.9',
                year: '2024',
                isKids: true,
                image: 'https://images.unsplash.com/photo-1560972550-aba3456b5564?auto=format&fit=crop&w=800&q=80',
                desc: 'مجموعة من الديناصورات اللطيفة تخوض مغامرات تعليمية شيقة في الغابة السحرية.'
            },
            {
                id: 'ct4',
                title: 'أبطال الكرة الخارقون',
                category: 'cartoon',
                subCategory: 'أنمي رياضي • مدبلج',
                isLive: false,
                rating: '9.0',
                year: '2025',
                isKids: true,
                image: 'https://images.unsplash.com/photo-1551958219-acbc608c6377?auto=format&fit=crop&w=800&q=80',
                desc: 'فريق كرة قدم مدرسي يسعى للفوز بالبطولة الوطنية بمهارات مذهلة وروح الفريق الواحد.'
            }
        ];

        // 2. حالة التطبيق (App State)
        let currentTab = 'home';
        let isKidsMode = false;
        let myList = ['mv1', 'ct1']; // عناصر افتراضية في القائمة
        let heroIndex = 0;
        let currentHeroItems = [];
        let activeModalItem = null;
        let isPlaying = true;
        let isMuted = false;

        // 3. تهيئة التطبيق عند التحميل
        document.addEventListener('DOMContentLoaded', () => {
            updateMyListBadge();
            renderApp();
            // تغيير تلقائي للبانر الرئيسي كل 6 ثوانٍ
            setInterval(() => {
                if (currentTab === 'home' && document.getElementById('search-results-section').classList.contains('hidden')) {
                    heroIndex = (heroIndex + 1) % currentHeroItems.length;
                    updateHeroBanner();
                }
            }, 6000);
        });

        // 4. تبديل الأقسام (Tabs Navigation)
        function switchTab(tab) {
            currentTab = tab;
            clearSearch(false); // إغلاق البحث إن وجد

            // تحديث أزرار سطح المكتب
            document.querySelectorAll('.nav-btn').forEach(btn => {
                if (btn.dataset.tab === tab) {
                    btn.classList.add(isKidsMode ? 'bg-kidsBlue' : 'bg-accentRed', 'text-white', 'shadow-md');
                    btn.classList.remove('text-gray-300', 'hover:bg-white/5');
                } else {
                    btn.classList.remove('bg-accentRed', 'bg-kidsBlue', 'text-white', 'shadow-md');
                    btn.classList.add('text-gray-300', 'hover:bg-white/5');
                }
            });

            // تحديث أزرار الهواتف
            document.querySelectorAll('.mobile-nav-btn').forEach(btn => {
                if (btn.dataset.tab === tab) {
                    btn.classList.add(isKidsMode ? 'text-kidsBlue' : 'text-accentRed');
                    btn.classList.remove('text-gray-400');
                } else {
                    btn.classList.remove('text-accentRed', 'text-kidsBlue');
                    btn.classList.add('text-gray-400');
                }
            });

            window.scrollTo({ top: 0, behavior: 'smooth' });
            renderApp();
        }

        // 5. تفعيل/إلغاء وضع الأطفال (Kids Mode)
        function toggleKidsMode() {
            isKidsMode = !isKidsMode;
            const btn = document.getElementById('kids-mode-btn');
            const btnText = document.getElementById('kids-btn-text');
            const logoIcon = document.getElementById('logo-icon');
            const logoAccent = document.getElementById('logo-accent');

            if (isKidsMode) {
                // تغيير الثيم إلى ألوان الأطفال المبهجة
                document.body.style.backgroundColor = '#0b1528';
                btn.className = 'flex items-center gap-2 px-3.5 py-2 rounded-full bg-kidsYellow text-black font-extrabold text-xs sm:text-sm transition-all shadow-lg shadow-amber-500/30';
                btnText.textContent = 'خروج من وضع الأطفال';
                logoIcon.className = 'w-10 h-10 rounded-xl bg-gradient-to-tr from-kidsBlue to-kidsYellow flex items-center justify-center shadow-lg';
                logoAccent.className = 'text-kidsYellow';
                showToast('تم تفعيل وضع الأطفال الآمن (الكرتون والأنمي فقط)', 'fa-child-reaching', 'text-kidsBlue');
                switchTab('cartoon');
            } else {
                // العودة للوضع الليلي السينمائي
                document.body.style.backgroundColor = '#090b10';
                btn.className = 'flex items-center gap-2 px-3.5 py-2 rounded-full bg-gradient-to-r from-sky-500/20 to-amber-500/20 border border-sky-400/30 hover:border-sky-400 text-sky-300 font-bold text-xs sm:text-sm transition-all shadow-sm';
                btnText.textContent = 'وضع الأطفال';
                logoIcon.className = 'w-10 h-10 rounded-xl bg-gradient-to-tr from-accentRed to-orange-500 flex items-center justify-center shadow-lg shadow-red-600/30';
                logoAccent.className = 'text-accentRed';
                showToast('تمت العودة إلى الوضع العام', 'fa-check-circle', 'text-accentGreen');
                switchTab('home');
            }
        }

        // 6. رسم واجهة التطبيق بناءً على القسم المختار
        function renderApp() {
            const heroSection = document.getElementById('hero-section');
            const sportsTicker = document.getElementById('sports-ticker-section');
            const rowsContainer = document.getElementById('rows-container');
            rowsContainer.innerHTML = '';

            // تصفية البيانات إذا كان وضع الأطفال مفعلاً
            const availableData = isKidsMode 
                ? mediaDatabase.filter(item => item.isKids) 
                : mediaDatabase;

            // إعداد البانر الرئيسي
            if (currentTab === 'home' || currentTab === 'cartoon') {
                heroSection.classList.remove('hidden');
                currentHeroItems = isKidsMode 
                    ? availableData 
                    : [mediaDatabase[0], mediaDatabase[4], mediaDatabase[8], mediaDatabase[12]];
                heroIndex = 0;
                updateHeroBanner();
            } else {
                heroSection.classList.add('hidden');
            }

            // إعداد شريط المباريات
            if (!isKidsMode && (currentTab === 'home' || currentTab === 'sports')) {
                sportsTicker.classList.remove('hidden');
                if (currentTab === 'sports') {
                    sportsTicker.classList.remove('-mt-8');
                    sportsTicker.classList.add('pt-24');
                } else {
                    sportsTicker.classList.add('-mt-8');
                    sportsTicker.classList.remove('pt-24');
                }
                renderMatchesRow();
            } else {
                sportsTicker.classList.add('hidden');
            }

            // إضافة مسافة علوية إذا كان البانر مخفياً
            if (heroSection.classList.contains('hidden') && sportsTicker.classList.contains('hidden')) {
                rowsContainer.classList.add('pt-28');
            } else {
                rowsContainer.classList.remove('pt-28');
            }

            // بناء الصفوف حسب التبويب
            if (currentTab === 'home') {
                if (isKidsMode) {
                    rowsContainer.appendChild(createCategoryRow('أحدث مغامرات الكرتون والأنمي', availableData, 'fa-wand-magic-sparkles text-kidsYellow'));
                } else {
                    rowsContainer.appendChild(createCategoryRow('أحدث الأفلام السينمائية', mediaDatabase.filter(i => i.category === 'movies'), 'fa-film text-accentRed'));
                    rowsContainer.appendChild(createCategoryRow('مسلسلات حصرية الأكثر مشاهدة', mediaDatabase.filter(i => i.category === 'series'), 'fa-tv text-purple-400'));
                    rowsContainer.appendChild(createCategoryRow('عالم الكرتون والأنمي', mediaDatabase.filter(i => i.category === 'cartoon'), 'fa-wand-magic-sparkles text-kidsBlue'));
                }
            } 
            else if (currentTab === 'sports') {
                const sportsItems = mediaDatabase.filter(i => i.category === 'sports');
                rowsContainer.appendChild(createCategoryGrid('القنوات الرياضية والبث المباشر', sportsItems, 'fa-trophy text-accentGreen'));
            }
            else if (currentTab === 'movies') {
                const movies = availableData.filter(i => i.category === 'movies');
                rowsContainer.appendChild(createCategoryGrid('مكتبة الأفلام', movies, 'fa-film text-accentRed'));
            }
            else if (currentTab === 'series') {
                const series = availableData.filter(i => i.category === 'series');
                rowsContainer.appendChild(createCategoryGrid('المسلسلات الدرامية والخيالية', series, 'fa-tv text-purple-400'));
            }
            else if (currentTab === 'cartoon') {
                const cartoons = availableData.filter(i => i.category === 'cartoon');
                rowsContainer.appendChild(createCategoryGrid('عالم الكرتون والأنمي الممتع', cartoons, 'fa-wand-magic-sparkles text-kidsYellow'));
            }
            else if (currentTab === 'mylist') {
                const savedItems = availableData.filter(i => myList.includes(i.id));
                if (savedItems.length === 0) {
                    rowsContainer.innerHTML = `
                        <div class="text-center py-20 bg-cardBg/50 rounded-3xl border border-white/5">
                            <i class="fa-regular fa-bookmark text-5xl text-gray-600 mb-4"></i>
                            <h3 class="text-xl font-bold text-white mb-2">قائمتك فارغة حالياً</h3>
                            <p class="text-gray-400 text-sm mb-6">اضغط على زر (+) في أي فيلم أو مباراة لحفظها ومشاهدتها لاحقاً.</p>
                            <button onclick="switchTab('home')" class="px-6 py-2.5 rounded-xl bg-accentRed text-white font-bold text-sm">استكشف المحتوى</button>
                        </div>
                    `;
                } else {
                    rowsContainer.appendChild(createCategoryGrid('قائمتي المفضلة', savedItems, 'fa-bookmark text-amber-400'));
                }
            }
        }

        // 7. تحديث البانر الرئيسي (Hero Banner)
        function updateHeroBanner() {
            const item = currentHeroItems[heroIndex];
            if (!item) return;

            document.getElementById('hero-bg').src = item.image;
            document.getElementById('hero-title').textContent = item.title;
            document.getElementById('hero-desc').textContent = item.desc;
            document.getElementById('hero-meta').textContent = `${item.subCategory} • ${item.year}`;

            const badge = document.getElementById('hero-badge');
            if (item.isLive) {
                badge.className = 'px-3 py-1 rounded-full text-xs font-extrabold bg-accentGreen text-black flex items-center gap-1.5 shadow-lg';
                badge.innerHTML = `<span class="w-2 h-2 rounded-full bg-black live-dot"></span> مباشر الآن`;
            } else {
                badge.className = 'px-3 py-1 rounded-full text-xs font-extrabold bg-accentRed text-white flex items-center gap-1.5 shadow-lg';
                badge.innerHTML = `<i class="fa-solid fa-fire"></i> مميز`;
            }

            // تحديث زر "أضف لقائمتي" في البانر
            const listBtn = document.getElementById('hero-list-btn');
            const isSaved = myList.includes(item.id);
            listBtn.innerHTML = isSaved 
                ? `<i class="fa-solid fa-check text-accentGreen"></i><span>في قائمتي</span>`
                : `<i class="fa-solid fa-plus"></i><span>أضف لقائمتي</span>`;

            // تحديث النقاط السفلية
            const dotsContainer = document.getElementById('hero-dots');
            dotsContainer.innerHTML = currentHeroItems.map((_, idx) => `
                <button onclick="setHeroSlide(${idx})" class="h-1.5 rounded-full transition-all duration-300 ${idx === heroIndex ? 'w-8 bg-accentRed' : 'w-2 bg-white/40 hover:bg-white/70'}"></button>
            `).join('');
        }

        function setHeroSlide(idx) {
            heroIndex = idx;
            updateHeroBanner();
        }

        function playCurrentHero() {
            openPlayer(currentHeroItems[heroIndex]);
        }

        function toggleHeroMyList() {
            toggleMyList(currentHeroItems[heroIndex].id);
            updateHeroBanner();
        }

        // 8. رسم شريط المباريات المباشرة
        function renderMatchesRow() {
            const container = document.getElementById('matches-row');
            const matches = mediaDatabase.filter(i => i.category === 'sports');

            container.innerHTML = matches.map(match => `
                <div onclick='openPlayer(${JSON.stringify(match).replace(/'/g, "&#39;")})' 
                     class="min-w-[270px] sm:min-w-[300px] bg-darkBg/90 hover:bg-white/5 border ${match.isLive ? 'border-accentGreen/40' : 'border-white/10'} rounded-xl p-3.5 cursor-pointer transition-all group flex flex-col justify-between gap-3">
                    <div class="flex items-center justify-between text-xs">
                        <span class="text-gray-400 font-medium">${match.subCategory}</span>
                        ${match.isLive 
                            ? `<span class="px-2 py-0.5 rounded bg-accentGreen/20 text-accentGreen font-bold flex items-center gap-1.5"><span class="w-1.5 h-1.5 rounded-full bg-accentGreen live-dot"></span>مباشر</span>`
                            : `<span class="px-2 py-0.5 rounded bg-white/10 text-gray-300">${match.time}</span>`
                        }
                    </div>
                    <div class="flex items-center justify-between">
                        <h4 class="font-bold text-sm sm:text-base text-white group-hover:text-accentGreen transition-colors">${match.title}</h4>
                        <div class="w-8 h-8 rounded-full bg-white/10 group-hover:bg-accentGreen group-hover:text-black flex items-center justify-center transition-colors shrink-0">
                            <i class="fa-solid fa-play text-xs"></i>
                        </div>
                    </div>
                    <div class="text-[11px] text-gray-400 border-t border-white/5 pt-2 flex items-center justify-between">
                        <span>${match.time}</span>
                        <span class="text-accentGreen font-bold">شاهد البث <i class="fa-solid fa-tv mr-1"></i></span>
                    </div>
                </div>
            `).join('');
        }

        // 9. إنشاء صف أفقي للمحتوى (Horizontal Row)
        function createCategoryRow(title, items, iconClass) {
            const section = document.createElement('section');
            section.className = 'space-y-4';
            section.innerHTML = `
                <div class="flex items-center justify-between">
                    <h3 class="text-lg sm:text-2xl font-extrabold text-white flex items-center gap-2.5">
                        <i class="fa-solid ${iconClass}"></i>
                        <span>${title}</span>
                    </h3>
                </div>
                <div class="flex gap-4 sm:gap-5 overflow-x-auto no-scrollbar pb-4 pt-1">
                    ${items.map(item => createCardHTML(item, 'min-w-[160px] sm:min-w-[210px]')).join('')}
                </div>
            `;
            return section;
        }

        // 10. إنشاء شبكة عرض كاملة لقسم محدد (Grid View)
        function createCategoryGrid(title, items, iconClass) {
            const section = document.createElement('section');
            section.className = 'space-y-6';
            section.innerHTML = `
                <div class="flex items-center justify-between border-b border-white/10 pb-4">
                    <h2 class="text-xl sm:text-3xl font-black text-white flex items-center gap-3">
                        <i class="fa-solid ${iconClass}"></i>
                        <span>${title}</span>
                    </h2>
                    <span class="text-xs sm:text-sm text-gray-400 bg-white/5 px-3 py-1 rounded-full">${items.length} عنصر</span>
                </div>
                <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-4 sm:gap-6">
                    ${items.map(item => createCardHTML(item, 'w-full')).join('')}
                </div>
            `;
            return section;
        }

        // 11. قالب بطاقة الفيلم / المسلسل / الكرتون (Card Component)
        function createCardHTML(item, widthClass) {
            const isSaved = myList.includes(item.id);
            return `
                <div class="${widthClass} group relative bg-cardBg rounded-2xl overflow-hidden border border-white/5 hover:border-white/25 transition-all duration-300 hover:-translate-y-1.5 shadow-lg">
                    <!-- صورة البوستر -->
                    <div class="relative aspect-[2/3] overflow-hidden cursor-pointer" onclick='openPlayer(${JSON.stringify(item).replace(/'/g, "&#39;")})'>
                        <img src="${item.image}" alt="${item.title}" loading="lazy" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500">
                        
                        <!-- طبقة تظليل عند التمرير -->
                        <div class="absolute inset-0 bg-gradient-to-t from-cardBg via-black/20 to-transparent opacity-80 group-hover:opacity-95 transition-opacity"></div>

                        <!-- شارة التقييم أو البث المباشر -->
                        <div class="absolute top-2.5 right-2.5 flex items-center gap-1.5">
                            ${item.isLive 
                                ? `<span class="px-2 py-0.5 rounded-md text-[11px] font-ex
