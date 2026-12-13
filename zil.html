<!DOCTYPE html>
<html lang="tr" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Atakum MTAL 11-B | Zil ve Ders Takip</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-950 text-slate-100 font-sans antialiased min-h-screen selection:bg-indigo-500/30 selection:text-indigo-200 flex flex-col">

    <!-- Üst Bilgi Çubuğu (Header) -->
    <header class="border-b border-slate-800/80 bg-slate-900/70 backdrop-blur-md sticky top-0 z-30">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-3">
            <!-- Okul ve Sınıf Bilgisi -->
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-500 to-blue-600 flex items-center justify-center shadow-lg shadow-indigo-500/20 shrink-0">
                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M14.857 17.082a23.848 23.848 0 005.454-1.31A8.967 8.967 0 0118 9.75v-.7V9A6 6 0 006 9v.75a8.967 8.967 0 01-2.312 6.022c1.733.64 3.56 1.085 5.455 1.31m5.714 0a24.255 24.255 0 01-5.714 0m5.714 0a3 3 0 11-5.714 0" />
                    </svg>
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="font-extrabold text-sm sm:text-base tracking-tight text-white">Atakum MTAL</h1>
                        <span class="px-2 py-0.5 text-xs font-bold rounded-md bg-indigo-500/20 text-indigo-300 border border-indigo-500/30">11-B</span>
                    </div>
                    <p class="text-xs text-slate-400 font-medium" id="istanbul-date-label">Yükleniyor...</p>
                </div>
            </div>

            <!-- Sağ Kontroller: Canlı Saat, Zil Sesi & Test Modu -->
            <div class="flex items-center gap-2 sm:gap-3 ml-auto">
                <!-- Zil Sesi Aç/Kapat -->
                <button id="sound-toggle-btn" type="button" title="Zil Sesi Bildirimi"
                    class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-800/90 hover:bg-slate-800 border border-slate-700/80 text-xs font-semibold text-slate-300 transition active:scale-95">
                    <svg id="sound-icon-off" class="w-4 h-4 text-slate-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M17.25 9.75L19.5 12m0 0l2.25 2.25M19.5 12l2.25-2.25M19.5 12l-2.25 2.25m-10.5-6l4.72-4.72a.75.75 0 011.28.53v15.88a.75.75 0 01-1.28.53l-4.72-4.72H4.51c-.88 0-1.704-.507-1.938-1.354A9.01 9.01 0 012.25 12c0-.83.112-1.633.322-2.396C2.806 8.756 3.63 8.25 4.51 8.25H6.75z" />
                    </svg>
                    <svg id="sound-icon-on" class="w-4 h-4 text-emerald-400 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19.114 5.636a9 9 0 010 12.728M16.463 8.288a5.25 5.25 0 010 7.424M6.75 8.25l4.72-4.72a.75.75 0 011.28.53v15.88a.75.75 0 01-1.28.53l-4.72-4.72H4.51c-.88 0-1.704-.507-1.938-1.354A9.01 9.01 0 012.25 12c0-.83.112-1.633.322-2.396C2.806 8.756 3.63 8.25 4.51 8.25H6.75z" />
                    </svg>
                    <span id="sound-label" class="hidden sm:inline">Zil Kapalı</span>
                </button>

                <!-- Test / Simülasyon Butonu -->
                <button id="sim-toggle-btn" type="button"
                    class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-800/90 hover:bg-slate-800 border border-slate-700/80 text-xs font-semibold text-slate-300 transition active:scale-95">
                    <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 11-18 0 9 9 0 0118 0z" />
                    </svg>
                    <span>Test Modu</span>
                </button>

                <!-- İstanbul Canlı Saati -->
                <div class="px-3 py-1.5 rounded-xl bg-slate-900 border border-slate-800 flex items-center gap-2">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    <span id="istanbul-clock" class="font-mono font-bold text-sm sm:text-base text-white tracking-wider">--:--:--</span>
                </div>
            </div>
        </div>

        <!-- Açılır Test / Simülasyon Paneli -->
        <div id="sim-panel" class="hidden border-t border-slate-800 bg-slate-900/95 px-4 sm:px-6 py-3">
            <div class="max-w-5xl mx-auto flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
                <div class="flex items-center gap-2 text-xs text-amber-300 font-medium">
                    <span class="px-2 py-0.5 rounded bg-amber-500/20 border border-amber-500/30 font-bold uppercase tracking-wider">Simülasyon</span>
                    <span>Okul saatleri dışındayken sistemi test etmek için senaryo seç:</span>
                </div>
                <div class="flex flex-wrap items-center gap-2 w-full sm:w-auto">
                    <select id="sim-day" class="bg-slate-800 border border-slate-700 text-slate-100 text-xs rounded-lg px-2.5 py-2 focus:outline-none focus:border-indigo-500">
                        <option value="Pazartesi">Pazartesi</option>
                        <option value="Salı">Salı</option>
                        <option value="Çarşamba">Çarşamba</option>
                        <option value="Perşembe">Perşembe</option>
                        <option value="Cuma">Cuma</option>
                        <option value="Cumartesi">Cumartesi</option>
                    </select>
                    <input id="sim-time" type="time" value="08:25" step="1"
                        class="bg-slate-800 border border-slate-700 text-slate-100 text-xs font-mono rounded-lg px-2.5 py-1.5 focus:outline-none focus:border-indigo-500">
                    <button id="sim-apply-btn" type="button"
                        class="px-3 py-2 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-xs transition active:scale-95">
                        Uygula
                    </button>
                    <button id="sim-reset-btn" type="button"
                        class="px-3 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 font-semibold text-xs border border-slate-700 transition active:scale-95">
                        Gerçek Saate Dön
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Ana İçerik -->
    <main class="max-w-5xl mx-auto w-full px-4 sm:px-6 py-6 sm:py-8 flex-1 flex flex-col gap-6 sm:gap-8">

        <!-- HERO KARTI: Canlı Geri Sayım ve Durum -->
        <section id="hero-card" class="relative overflow-hidden rounded-3xl border border-indigo-500/30 bg-gradient-to-br from-slate-900 via-slate-900 to-indigo-950/50 p-6 sm:p-8 shadow-2xl transition-all duration-500">
            <!-- Dekoratif Arka Plan Işığı -->
            <div id="hero-glow" class="pointer-events-none absolute -top-24 -right-24 w-72 h-72 rounded-full bg-indigo-500/15 blur-3xl transition-colors duration-500"></div>

            <div class="relative z-10 flex flex-col lg:flex-row lg:items-center justify-between gap-6">
                <!-- Sol Taraf: Durum Rozeti, Başlık ve Açıklama -->
                <div class="space-y-3 max-w-xl">
                    <div class="flex flex-wrap items-center gap-2">
                        <span id="status-badge" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-extrabold uppercase tracking-wider bg-indigo-500/20 text-indigo-300 border border-indigo-500/30">
                            <span id="status-dot" class="w-2 h-2 rounded-full bg-indigo-400 animate-ping"></span>
                            <span id="status-badge-text">HESAPLANIYOR</span>
                        </span>
                        <span id="period-pill" class="px-2.5 py-1 rounded-full text-xs font-semibold bg-slate-800/90 text-slate-300 border border-slate-700/80">
                            --
                        </span>
                    </div>

                    <h2 id="main-title" class="text-2xl sm:text-4xl font-black tracking-tight text-white leading-tight">
                        Ders Bilgisi Yükleniyor...
                    </h2>

                    <div id="lesson-meta" class="flex flex-wrap items-center gap-x-3 gap-y-1.5 text-sm text-slate-300 font-medium">
                        <span id="meta-room" class="flex items-center gap-1.5">
                            <svg class="w-4 h-4 text-slate-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 11-6 0 3 3 0 016 0z" />
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1115 0z" />
                            </svg>
                            <span>--</span>
                        </span>
                        <span id="meta-interval" class="flex items-center gap-1.5 font-mono text-xs bg-slate-800/80 px-2.5 py-1 rounded-lg border border-slate-700/60 text-slate-300">
                            --:-- - --:--
                        </span>
                    </div>
                </div>

                <!-- Sağ Taraf: Dev Geri Sayım Sayacı -->
                <div class="flex flex-col items-start lg:items-end justify-center bg-slate-950/60 border border-slate-800/90 rounded-2xl px-5 py-4 sm:px-7 sm:py-5 shrink-0">
                    <span id="countdown-caption" class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-1">
                        ZİLİN ÇALMASINA KALAN
                    </span>
                    <div id="countdown-timer" class="font-mono font-extrabold text-5xl sm:text-6xl lg:text-7xl tracking-tight text-white tabular-nums">
                        00:00
                    </div>
                    <div id="next-event-box" class="mt-2.5 flex items-center gap-1.5 text-xs sm:text-sm font-semibold text-indigo-300">
                        <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3" />
                        </svg>
                        <span id="next-event-text">Sonraki: --</span>
                    </div>
                </div>
            </div>

            <!-- İlerleme Çubuğu (Progress Bar) -->
            <div id="progress-wrapper" class="relative z-10 mt-6 pt-4 border-t border-slate-800/80">
                <div class="flex items-center justify-between text-xs font-semibold text-slate-400 mb-2">
                    <span id="progress-start-label">Başlangıç: --:--</span>
                    <span id="progress-percent-label" class="font-mono text-slate-300">%0</span>
                    <span id="progress-end-label">Bitiş: --:--</span>
                </div>
                <div class="w-full h-3 rounded-full bg-slate-800/90 overflow-hidden p-0.5">
                    <div id="progress-bar" class="h-full rounded-full bg-gradient-to-r from-indigo-500 to-blue-400 transition-all duration-500" style="width: 0%"></div>
                </div>
            </div>
        </section>

        <!-- GÜNLÜK DERS PROGRAMI BÖLÜMÜ -->
        <section class="space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                    <h3 class="text-lg sm:text-xl font-extrabold text-white tracking-tight">Haftalık Ders Programı</h3>
                    <p class="text-xs sm:text-sm text-slate-400">Gün seçerek tüm ders ve teneffüs saatlerini inceleyebilirsin.</p>
                </div>

                <!-- Gün Seçici Sekmeler -->
                <div id="day-tabs" class="flex items-center gap-1.5 bg-slate-900 p-1.5 rounded-2xl border border-slate-800 overflow-x-auto">
                    <button data-day="Pazartesi" class="day-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap">Pazartesi</button>
                    <button data-day="Salı" class="day-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap">Salı</button>
                    <button data-day="Çarşamba" class="day-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap">Çarşamba</button>
                    <button data-day="Perşembe" class="day-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap">Perşembe</button>
                    <button data-day="Cuma" class="day-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap">Cuma</button>
                </div>
            </div>

            <!-- Ders Kartları Listesi -->
            <div id="timetable-list" class="grid grid-cols-1 gap-2.5">
                <!-- JavaScript ile dinamik olarak doldurulacak -->
            </div>
        </section>
    </main>

    <!-- Alt Bilgi (Footer) -->
    <footer class="border-t border-slate-900 py-5 px-4 text-center text-xs text-slate-500">
        Atakum Mesleki ve Teknik Anadolu Lisesi • 11-B Sınıfı Zil ve Ders Takip Sistemi • İstanbul Saati (<span class="font-mono text-slate-400">Europe/Istanbul</span>)
    </footer>

    <!-- Bildirim Toast Mesajı -->
    <div id="toast-box" class="fixed bottom-5 right-5 z-50 hidden items-center gap-2.5 px-4 py-3 rounded-2xl bg-slate-800 border border-slate-700 text-slate-100 text-xs sm:text-sm font-semibold shadow-2xl">
        <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
        <span id="toast-text">Bildirim</span>
    </div>

    <script>
        /**
         * 1. SABİT ZİL ÇİZELGESİ (Pazartesi - Cuma)
         * Her blok başlangıç ve bitiş saatini (HH:MM) ve türünü tutar.
         */
        const BELL_TIMELINE = [
            { type: 'lesson', period: 1, label: '1. Ders', start: '08:00', end: '08:40' },
            { type: 'break',  period: 1, label: '1. Teneffüs (15 dk)', start: '08:40', end: '08:55' },
            { type: 'lesson', period: 2, label: '2. Ders', start: '08:55', end: '09:35' },
            { type: 'break',  period: 2, label: '2. Teneffüs (5 dk)', start: '09:35', end: '09:40' },
            { type: 'lesson', period: 3, label: '3. Ders', start: '09:40', end: '10:20' },
            { type: 'break',  period: 3, label: '3. Teneffüs (10 dk)', start: '10:20', end: '10:30' },
            { type: 'lesson', period: 4, label: '4. Ders', start: '10:30', end: '11:10' },
            { type: 'break',  period: 4, label: '4. Teneffüs (10 dk)', start: '11:10', end: '11:20' },
            { type: 'lesson', period: 5, label: '5. Ders', start: '11:20', end: '12:00' },
            { type: 'lunch',  period: 5, label: 'Öğle Arası (60 dk)', start: '12:00', end: '13:00' },
            { type: 'lesson', period: 6, label: '6. Ders', start: '13:00', end: '13:40' },
            { type: 'break',  period: 6, label: '6. Teneffüs (10 dk)', start: '13:40', end: '13:50' },
            { type: 'lesson', period: 7, label: '7. Ders', start: '13:50', end: '14:30' },
            { type: 'break',  period: 7, label: '7. Teneffüs (10 dk)', start: '14:30', end: '14:40' },
            { type: 'lesson', period: 8, label: '8. Ders', start: '14:40', end: '15:20' },
            { type: 'break',  period: 8, label: '8. Teneffüs (10 dk)', start: '15:20', end: '15:30' },
            { type: 'lesson', period: 9, label: '9. Ders', start: '15:30', end: '16:10' }
        ];

        /**
         * 2. 11-B SINIFI HAFTALIK DERS PROGRAMI VERİSİ
         */
        const SCHEDULE_DATA = {
            'Pazartesi': [
                { code: 'TEMAT',  name: 'Temel Matematik', room: 'YEMEK3' },
                { code: 'TEMAT',  name: 'Temel Matematik', room: 'YEMEK3' },
                { code: 'DİNK',   name: 'Din Kültürü ve Ahlak Bilgisi', room: 'YEMEK3' },
                { code: 'DİNK',   name: 'Din Kültürü ve Ahlak Bilgisi', room: 'YEMEK3' },
                { code: 'SAĞBİL', name: 'Sağlık Bilgisi ve Trafik Kültürü', room: 'YEMEK3' },
                { code: 'TDE-11', name: 'Türk Dili ve Edebiyatı', room: 'YEMEK3' },
                { code: 'TDE-11', name: 'Türk Dili ve Edebiyatı', room: 'YEMEK3' },
                { code: 'TARH',   name: 'Tarih', room: 'YEMEK3' },
                { code: 'TARH',   name: 'Tarih', room: 'YEMEK3' }
            ],
            'Salı': [
                { code: 'YDİL11', name: 'İngilizce', room: 'YEMEK3' },
                { code: 'YDİL11', name: 'İngilizce', room: 'YEMEK3' },
                { code: 'TDE-11', name: 'Türk Dili ve Edebiyatı', room: 'YEMEK3' },
                { code: 'TDE-11', name: 'Türk Dili ve Edebiyatı', room: 'YEMEK3' },
                { code: 'DMKRSİ', name: 'Demokrasi ve İnsan Hakları', room: 'YEMEK3' },
                { code: 'FELS',   name: 'Felsefe', room: 'YEMEK3' },
                { code: 'FELS',   name: 'Felsefe', room: 'YEMEK3' },
                { code: 'BED',    name: 'Beden Eğitimi ve Spor', room: '' },
                { code: 'BED',    name: 'Beden Eğitimi ve Spor', room: '' }
            ],
            'Çarşamba': [
                { code: 'WEBTAB', name: 'Web Tabanlı Uygulama Geliştirme', room: 'BİLLB2,BİL' },
                { code: 'WEBTAB', name: 'Web Tabanlı Uygulama Geliştirme', room: 'BİLLB2,BİL' },
                { code: 'WEBTAB', name: 'Web Tabanlı Uygulama Geliştirme', room: 'BİLLB2,BİL' },
                { code: 'WEBTAB', name: 'Web Tabanlı Uygulama Geliştirme', room: 'BİLLB2,BİL' },
                { code: 'WEBTAB', name: 'Web Tabanlı Uygulama Geliştirme', room: 'BİLLB2,BİL' },
                { code: 'WEBTAB', name: 'Web Tabanlı Uygulama Geliştirme', room: 'BİLLB2,BİL' },
                { code: 'WEBTAB', name: 'Web Tabanlı Uygulama Geliştirme', room: 'BİLLB2,BİL' },
                { code: 'WEBTAB', name: 'Web Tabanlı Uygulama Geliştirme', room: 'BİLLB2,BİL' },
                { code: 'WEBTAB', name: 'Web Tabanlı Uygulama Geliştirme', room: 'BİLLB2,BİL' }
            ],
            'Perşembe': [
                { code: 'SCPROG', name: 'Seçmeli Programlama', room: 'BİLLB2,BİL' },
                { code: 'SCPROG', name: 'Seçmeli Programlama', room: 'BİLLB2,BİL' },
                { code: 'SCPROG', name: 'Seçmeli Programlama', room: 'BİLLB2,BİL' },
                { code: 'DÜTAS',  name: 'Seçmeli Dijital Tasarım', room: 'BİLLB2,BİL' },
                { code: 'DÜTAS',  name: 'Seçmeli Dijital Tasarım', room: 'BİLLB2,BİL' },
                { code: 'MBİLUY', name: 'Mobil Uygulamalar', room: 'BİLLB2,BİL' },
                { code: 'MBİLUY', name: 'Mobil Uygulamalar', room: 'BİLLB2,BİL' },
                { code: 'MBİLUY', name: 'Mobil Uygulamalar', room: 'BİLLB2,BİL' },
                { code: 'MBİLUY', name: 'Mobil Uygulamalar', room: 'BİLLB2,BİL' }
            ],
            'Cuma': [
                { code: 'SOSYME', name: 'Seçmeli Sosyal Medya', room: 'BİLLB2,BİL' },
                { code: 'SOSYME', name: 'Seçmeli Sosyal Medya', room: 'BİLLB2,BİL' },
                { code: 'SBLOKZ', name: 'Seçmeli Blok Zincir', room: 'BİLLB1,BİL' },
                { code: 'SBLOKZ', name: 'Seçmeli Blok Zincir', room: 'BİLLB1,BİL' },
                { code: 'GRFKCA', name: 'Grafik ve Canlandırma', room: 'BİLLB1,BİL' },
                { code: 'GRFKCA', name: 'Grafik ve Canlandırma', room: 'BİLLB1,BİL' },
                { code: 'GRFKCA', name: 'Grafik ve Canlandırma', room: 'BİLLB1,BİL' },
                { code: 'GRFKCA', name: 'Grafik ve Canlandırma', room: 'BİLLB1,BİL' },
                { code: 'REH',    name: 'Rehberlik ve Yönlendirme', room: 'BİLLB1,BİL' }
            ]
        };

        const WEEKDAYS_TR = ['Pazar', 'Pazartesi', 'Salı', 'Çarşamba', 'Perşembe', 'Cuma', 'Cumartesi'];
        const SCHOOL_DAYS = ['Pazartesi', 'Salı', 'Çarşamba', 'Perşembe', 'Cuma'];

        // Uygulama Durum Değişkenleri
        let selectedTabDay = 'Pazartesi';
        let userManuallySelectedTab = false;
        let soundEnabled = false;
        let lastStateKey = null;

        // Simülasyon Modu Durumu
        let simState = {
            active: false,
            dayName: 'Pazartesi',
            startSeconds: 8 * 3600 + 25 * 60,
            startedAtMs: 0
        };

        /**
         * "HH:MM" biçimindeki saati gün başından itibaren saniyeye çevirir.
         */
        function timeToSeconds(hhmm) {
            const [h, m] = hhmm.split(':').map(Number);
            return h * 3600 + m * 60;
        }

        /**
         * Saniyeyi "DK:SN" veya gerekirse "SA:DK:SN" olarak formatlar.
         */
        function formatCountdown(totalSec) {
            const safeSec = Math.max(0, Math.floor(totalSec));
            const hours = Math.floor(safeSec / 3600);
            const minutes = Math.floor((safeSec % 3600) / 60);
            const seconds = safeSec % 60;

            const pad = (n) => String(n).padStart(2, '0');
            if (hours > 0) {
                return `${pad(hours)}:${pad(minutes)}:${pad(seconds)}`;
            }
            return `${pad(minutes)}:${pad(seconds)}`;
        }

        /**
         * Cihaz saatinden bağımsız olarak Europe/Istanbul zaman dilimindeki
         * güncel gün, saat, dakika, saniye ve tarih metnini döndürür.
         */
        function getIstanbulNow() {
            if (simState.active) {
                const elapsedSec = Math.floor((Date.now() - simState.startedAtMs) / 1000);
                const totalSec = (simState.startSeconds + elapsedSec) % 86400;
                const h = Math.floor(totalSec / 3600);
                const m = Math.floor((totalSec % 3600) / 60);
                const s = totalSec % 60;
                const pad = (n) => String(n).padStart(2, '0');
                return {
                    dayName: simState.dayName,
                    hours: h,
                    minutes: m,
                    seconds: s,
                    totalSeconds: totalSec,
                    clockStr: `${pad(h)}:${pad(m)}:${pad(s)}`,
                    dateStr: `${simState.dayName} (Test Simülasyonu)`
                };
            }

            const now = new Date();
            const parts = new Intl.DateTimeFormat('en-GB', {
                timeZone: 'Europe/Istanbul',
                weekday: 'short',
                year: 'numeric',
                month: '2-digit',
                day: '2-digit',
                hour: '2-digit',
                minute: '2-digit',
                second: '2-digit',
                hour12: false
            }).formatToParts(now);

            const map = {};
            parts.forEach(p => { map[p.type] = p.value; });

            const weekdayMap = {
                'Sun': 'Pazar',
                'Mon': 'Pazartesi',
                'Tue': 'Salı',
                'Wed': 'Çarşamba',
                'Thu': 'Perşembe',
                'Fri': 'Cuma',
                'Sat': 'Cumartesi'
            };

            const dayName = weekdayMap[map.weekday] || 'Pazartesi';
            const hours = parseInt(map.hour, 10) % 24;
            const minutes = parseInt(map.minute, 10);
            const seconds = parseInt(map.second, 10);

            const fullDateTr = new Intl.DateTimeFormat('tr-TR', {
                timeZone: 'Europe/Istanbul',
                day: 'numeric',
                month: 'long',
                year: 'numeric',
                weekday: 'long'
            }).format(now);

            return {
                dayName,
                hours,
                minutes,
                seconds,
                totalSeconds: hours * 3600 + minutes * 60 + seconds,
                clockStr: `${map.hour}:${map.minute}:${map.second}`,
                dateStr: fullDateTr
            };
        }

        /**
         * Web Audio API kullanarak harici ses dosyasına ihtiyaç duymadan
         * yumuşak bir okul zili melodisi çalar.
         */
        function playSchoolBellChime() {
            if (!soundEnabled) return;
            try {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                const ctx = new AudioCtx();
                const notes = [523.25, 659.25, 783.99, 1046.50]; // C5 - E5 - G5 - C6
                notes.forEach((freq, idx) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(freq, ctx.currentTime + idx * 0.18);
                    gain.gain.setValueAtTime(0.001, ctx.currentTime + idx * 0.18);
                    gain.gain.exponentialRampToValueAtTime(0.15, ctx.currentTime + idx * 0.18 + 0.04);
                    gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + idx * 0.18 + 0.65);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(ctx.currentTime + idx * 0.18);
                    osc.stop(ctx.currentTime + idx * 0.18 + 0.7);
                });
            } catch (err) {
                console.warn('Ses çalınamadı:', err);
            }
        }

        /**
         * Kısa bildirim balonu gösterir.
         */
        function showToast(msg) {
            const box = document.getElementById('toast-box');
            const text = document.getElementById('toast-text');
            text.textContent = msg;
            box.classList.remove('hidden');
            box.classList.add('flex');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => {
                box.classList.add('hidden');
                box.classList.remove('flex');
            }, 3000);
        }

        /**
         * Bir sonraki okul gününün adını döndürür.
         */
        function getNextSchoolDay(currentDayName) {
            const idx = WEEKDAYS_TR.indexOf(currentDayName);
            for (let offset = 1; offset <= 7; offset++) {
                const candidate = WEEKDAYS_TR[(idx + offset) % 7];
                if (SCHOOL_DAYS.includes(candidate)) {
                    return { dayName: candidate, daysAhead: offset };
                }
            }
            return { dayName: 'Pazartesi', daysAhead: 1 };
        }

        /**
         * O anki İstanbul saatine göre mevcut okul durumunu hesaplar.
         */
        function computeCurrentStatus(nowInfo) {
            const { dayName, totalSeconds } = nowInfo;
            const isWeekend = !SCHOOL_DAYS.includes(dayName);
            const firstBellSec = timeToSeconds('08:00');
            const lastBellSec = timeToSeconds('16:10');

            // 1. Hafta sonu durumu (Cumartesi / Pazar)
            if (isWeekend) {
                const next = getNextSchoolDay(dayName);
                const firstLesson = SCHEDULE_DATA[next.dayName][0];
                const remainingSec = (next.daysAhead * 86400 - totalSeconds) + firstBellSec;
                return {
                    mode: 'weekend',
                    stateKey: `weekend-${dayName}`,
                    badgeText: 'HAFTA SONU',
                    periodPill: `${dayName} • Tatil`,
                    title: 'İyi Tatiller! Okul Kapalı',
                    room: `İlk Ders (${next.dayName}): ${firstLesson.name}`,
                    interval: '08:00',
                    caption: `${next.dayName.toUpperCase()} İLK ZİLE KALAN`,
                    remainingSec,
                    nextText: `Sonraki: ${next.dayName} 1. Ders (${firstLesson.name})`,
                    showProgress: false,
                    activePeriod: null,
                    activeBlockType: null
                };
            }

            // 2. Hafta içi okul başlamadan önce (00:00 - 08:00)
            if (totalSeconds < firstBellSec) {
                const firstLesson = SCHEDULE_DATA[dayName][0];
                const remainingSec = firstBellSec - totalSeconds;
                return {
                    mode: 'before_school',
                    stateKey: `before-${dayName}`,
                    badgeText: 'OKUL BAŞLAMADI',
                    periodPill: `${dayName} • Sabah`,
                    title: `1. Ders: ${firstLesson.name}`,
                    room: firstLesson.room ? `Derslik: ${firstLesson.room}` : firstLesson.code,
                    interval: '08:00 - 08:40',
                    caption: 'İLK ZİLİN ÇALMASINA KALAN',
                    remainingSec,
                    nextText: `08:00'de ${firstLesson.name} başlıyor`,
                    showProgress: false,
                    activePeriod: null,
                    activeBlockType: null
                };
            }

            // 3. Hafta içi okul bittikten sonra (16:10 - 23:59)
            if (totalSeconds >= lastBellSec) {
                const next = getNextSchoolDay(dayName);
                const nextFirstLesson = SCHEDULE_DATA[next.dayName][0];
                const remainingSec = (next.daysAhead * 86400 - totalSeconds) + firstBellSec;
                return {
                    mode: 'after_school',
                    stateKey: `after-${dayName}`,
                    badgeText: 'OKUL BİTTİ',
                    periodPill: `${dayName} • Çıkış Yapıldı`,
                    title: 'Bugünkü Dersler Tamamlandı',
                    room: `Sonraki (${next.dayName}): ${nextFirstLesson.name}`,
                    interval: '16:10 Çıkış',
                    caption: `${next.dayName.toUpperCase()} İLK ZİLE KALAN`,
                    remainingSec,
                    nextText: `Sonraki: ${next.dayName} 1. Ders (${nextFirstLesson.name})`,
                    showProgress: false,
                    activePeriod: null,
                    activeBlockType: null
                };
            }

            // 4. Okul saatleri içinde (08:00 - 16:10 arası)
            const dayLessons = SCHEDULE_DATA[dayName];
            for (let i = 0; i < BELL_TIMELINE.length; i++) {
                const block = BELL_TIMELINE[i];
                const startSec = timeToSeconds(block.start);
                const endSec = timeToSeconds(block.end);

                if (totalSeconds >= startSec && totalSeconds < endSec) {
                    const remainingSec = endSec - totalSeconds;
                    const durationSec = endSec - startSec;
                    const elapsedSec = totalSeconds - startSec;
                    const progressPct = Math.min(100, Math.max(0, (elapsedSec / durationSec) * 100));

                    if (block.type === 'lesson') {
                        const lesson = dayLessons[block.period - 1];
                        const nextBlock = BELL_TIMELINE[i + 1];
                        const nextText = nextBlock
                            ? `Sonraki: ${nextBlock.label}`
                            : 'Sonraki: Okul Çıkışı (16:10)';

                        return {
                            mode: 'in_class',
                            stateKey: `${dayName}-lesson-${block.period}`,
                            badgeText: 'DERSTESİNİZ',
                            periodPill: `${block.period}. Ders / 9`,
                            title: lesson.name,
                            room: lesson.room ? `Derslik: ${lesson.room} (${lesson.code})` : `Ders Kodu: ${lesson.code}`,
                            interval: `${block.start} - ${block.end}`,
                            caption: 'DERSİN BİTMESİNE KALAN',
                            remainingSec,
                            nextText,
                            showProgress: true,
                            startLabel: block.start,
                            endLabel: block.end,
                            progressPct,
                            activePeriod: block.period,
                            activeBlockType: 'lesson'
                        };
                    } else {
                        // Teneffüs veya Öğle Arası
                        const nextLessonIndex = block.period; // 0-tabanlı olarak bir sonraki dersin indeksi
                        const upcomingLesson = dayLessons[nextLessonIndex];
                        const isLunch = block.type === 'lunch';

                        return {
                            mode: isLunch ? 'lunch' : 'break',
                            stateKey: `${dayName}-${block.type}-${block.period}`,
                            badgeText: isLunch ? 'ÖĞLE ARASI' : 'TENEFFÜS',
                            periodPill: block.label,
                            title: `Sıradaki: ${upcomingLesson.name}`,
                            room: upcomingLesson.room ? `Derslik: ${upcomingLesson.room} (${upcomingLesson.code})` : `Ders Kodu: ${upcomingLesson.code}`,
                            interval: `${block.start} - ${block.end}`,
                            caption: isLunch ? 'ÖĞLE ARASI BİTİMİNE KALAN' : 'TENEFFÜSÜN BİTMESİNE KALAN',
                            remainingSec,
                            nextText: `${block.end}'de ${nextLessonIndex + 1}. Ders (${upcomingLesson.code}) başlıyor`,
                            showProgress: true,
                            startLabel: block.start,
                            endLabel: block.end,
                            progressPct,
                            activePeriod: nextLessonIndex + 1,
                            activeBlockType: 'break'
                        };
                    }
                }
            }

            return null;
        }

        /**
         * Hero alanının temasını (Derste -> İndigo/Mavi, Teneffüs -> Zümrüt Yeşili,
         * Öğle Arası -> Amber/Turuncu, Okul Dışı -> Slate) günceller.
         */
        function applyHeroTheme(mode) {
            const heroCard = document.getElementById('hero-card');
            const heroGlow = document.getElementById('hero-glow');
            const badge = document.getElementById('status-badge');
            const dot = document.getElementById('status-dot');
            const nextBox = document.getElementById('next-event-box');
            const progressBar = document.getElementById('progress-bar');

            // Temizle
            heroCard.className = 'relative overflow-hidden rounded-3xl border p-6 sm:p-8 shadow-2xl transition-all duration-500';
            heroGlow.className = 'pointer-events-none absolute -top-24 -right-24 w-72 h-72 rounded-full blur-3xl transition-colors duration-500';
            badge.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-extrabold uppercase tracking-wider border';
            dot.className = 'w-2 h-2 rounded-full animate-ping';
            nextBox.className = 'mt-2.5 flex items-center gap-1.5 text-xs sm:text-sm font-semibold';
            progressBar.className = 'h-full rounded-full transition-all duration-500';

            if (mode === 'in_class') {
                heroCard.classList.add('border-indigo-500/35', 'bg-gradient-to-br', 'from-slate-900', 'via-slate-900', 'to-indigo-950/60');
                heroGlow.classList.add('bg-indigo-500/20');
                badge.classList.add('bg-indigo-500/20', 'text-indigo-300', 'border-indigo-500/35');
                dot.classList.add('bg-indigo-400');
                nextBox.classList.add('text-indigo-300');
                progressBar.classList.add('bg-gradient-to-r', 'from-indigo-500', 'to-blue-400');
            } else if (mode === 'break') {
                heroCard.classList.add('border-emerald-500/35', 'bg-gradient-to-br', 'from-slate-900', 'via-slate-900', 'to-emerald-950/50');
                heroGlow.classList.add('bg-emerald-500/20');
                badge.classList.add('bg-emerald-500/20', 'text-emerald-300', 'border-emerald-500/35');
                dot.classList.add('bg-emerald-400');
                nextBox.classList.add('text-emerald-300');
                progressBar.classList.add('bg-gradient-to-r', 'from-emerald-500', 'to-teal-400');
            } else if (mode === 'lunch') {
                heroCard.classList.add('border-amber-500/35', 'bg-gradient-to-br', 'from-slate-900', 'via-slate-900', 'to-amber-950/50');
                heroGlow.classList.add('bg-amber-500/20');
                badge.classList.add('bg-amber-500/20', 'text-amber-300', 'border-amber-500/35');
                dot.classList.add('bg-amber-400');
                nextBox.classList.add('text-amber-300');
                progressBar.classList.add('bg-gradient-to-r', 'from-amber-500', 'to-orange-400');
            } else {
                heroCard.classList.add('border-slate-800', 'bg-gradient-to-br', 'from-slate-900', 'to-slate-900/90');
                heroGlow.classList.add('bg-slate-600/10');
                badge.classList.add('bg-slate-800', 'text-slate-300', 'border-slate-700');
                dot.classList.add('bg-slate-400');
                nextBox.classList.add('text-slate-300');
                progressBar.classList.add('bg-slate-600');
            }
        }

        /**
         * Seçili güne ait ders programını ve aradaki teneffüs/öğle arası bilgilerini render eder.
         */
        function renderTimetable(dayToRender, activeDayName, status) {
            const listEl = document.getElementById('timetable-list');
            const lessons = SCHEDULE_DATA[dayToRender] || [];
            const lessonBlocks = BELL_TIMELINE.filter(b => b.type === 'lesson');

            // Gün sekmesi butonlarını güncelle
            document.querySelectorAll('.day-tab').forEach(btn => {
                const d = btn.getAttribute('data-day');
                if (d === dayToRender) {
                    btn.className = 'day-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap bg-indigo-600 text-white shadow-lg shadow-indigo-600/25';
                } else {
                    btn.className = 'day-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition whitespace-nowrap text-slate-400 hover:text-white hover:bg-slate-800/70';
                }
            });

            let html = '';
            lessons.forEach((lesson, idx) => {
                const periodNum = idx + 1;
                const block = lessonBlocks[idx];
                const isToday = dayToRender === activeDayName;
                const isCurrentLesson = isToday && status && status.activeBlockType === 'lesson' && status.activePeriod === periodNum;
                const isUpcomingLesson = isToday && status && status.activeBlockType === 'break' && status.activePeriod === periodNum;

                let cardStyle = 'border-slate-800/90 bg-slate-900/60 hover:bg-slate-900';
                let badgeHtml = '';

                if (isCurrentLesson) {
                    cardStyle = 'border-indigo-500/60 bg-indigo-950/35 shadow-lg shadow-indigo-500/10';
                    badgeHtml = `<span class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold uppercase tracking-wider bg-indigo-500 text-white animate-pulse">ŞU AN</span>`;
                } else if (isUpcomingLesson) {
                    cardStyle = 'border-emerald-500/50 bg-emerald-950/25';
                    badgeHtml = `<span class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold uppercase tracking-wider bg-emerald-500/20 text-emerald-300 border border-emerald-500/40">SIRADAKİ</span>`;
                }

                html += `
                    <div class="rounded-2xl border ${cardStyle} p-4 transition flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div class="flex items-center gap-3.5">
                            <div class="w-10 h-10 rounded-xl ${isCurrentLesson ? 'bg-indigo-600 text-white' : 'bg-slate-800 text-slate-300'} font-mono font-extrabold text-sm flex items-center justify-center shrink-0">
                                ${periodNum}
                            </div>
                            <div>
                                <div class="flex flex-wrap items-center gap-2">
                                    <span class="font-bold text-sm sm:text-base text-white">${lesson.name}</span>
                                    <span class="px-2 py-0.5 rounded-md text-[11px] font-mono font-bold bg-slate-800 text-slate-300 border border-slate-700/80">${lesson.code}</span>
                                    ${badgeHtml}
                                </div>
                                ${lesson.room ? `
                                <div class="flex flex-wrap items-center gap-2 mt-1 text-xs text-slate-400 font-medium">
                                    <span>Yer: <strong class="text-slate-300 font-semibold">${lesson.room}</strong></span>
                                </div>` : ''}
                            </div>
                        </div>

                        <div class="flex items-center justify-between sm:justify-end gap-3 pl-13 sm:pl-0 border-t sm:border-t-0 border-slate-800/70 pt-2 sm:pt-0">
                            <span class="font-mono text-xs sm:text-sm font-bold ${isCurrentLesson ? 'text-indigo-300' : 'text-slate-300'} bg-slate-950/70 px-3 py-1.5 rounded-xl border border-slate-800">
                                ${block.start} - ${block.end}
                            </span>
                        </div>
                    </div>
                `;

                // 5. dersten sonra Öğle Arası ayırıcısı göster
                if (periodNum === 5) {
                    const isLunchNow = isToday && status && status.mode === 'lunch';
                    html += `
                        <div class="rounded-xl border ${isLunchNow ? 'border-amber-500/50 bg-amber-950/30 text-amber-200' : 'border-slate-800/60 bg-slate-900/30 text-slate-400'} px-4 py-2.5 flex items-center justify-between text-xs font-semibold">
                            <div class="flex items-center gap-2">
                                <span class="w-2 h-2 rounded-full ${isLunchNow ? 'bg-amber-400 animate-ping' : 'bg-amber-500/60'}"></span>
                                <span>Öğle Arası (60 Dakika)</span>
                            </div>
                            <span class="font-mono">12:00 - 13:00</span>
                        </div>
                    `;
                }
            });

            listEl.innerHTML = html;
        }

        /**
         * Her saniye çalışan ana güncelleme döngüsü.
         */
        let lastRenderedSignature = '';
        function tick() {
            const nowInfo = getIstanbulNow();

            // Üst saat ve tarih güncellemesi
            document.getElementById('istanbul-clock').textContent = nowInfo.clockStr;
            document.getElementById('istanbul-date-label').textContent = nowInfo.dateStr;

            // Mevcut durumu hesapla
            const status = computeCurrentStatus(nowInfo);
            if (!status) return;

            // Durum değiştiyse (ör. ders bitti teneffüse geçildi) zil çal
            if (lastStateKey !== null && lastStateKey !== status.stateKey) {
                playSchoolBellChime();
                showToast(`Durum değişti: ${status.badgeText}`);
            }
            lastStateKey = status.stateKey;

            // Kullanıcı manuel sekme seçmediyse aktif okul gününü otomatik seç
            if (!userManuallySelectedTab) {
                selectedTabDay = SCHOOL_DAYS.includes(nowInfo.dayName) ? nowInfo.dayName : 'Pazartesi';
            }

            // Hero içeriğini güncelle
            applyHeroTheme(status.mode);
            document.getElementById('status-badge-text').textContent = status.badgeText;
            document.getElementById('period-pill').textContent = status.periodPill;
            document.getElementById('main-title').textContent = status.title;
            document.querySelector('#meta-room span').textContent = status.room;
            document.getElementById('meta-interval').textContent = status.interval;

            document.getElementById('countdown-caption').textContent = status.caption;
            document.getElementById('countdown-timer').textContent = formatCountdown(status.remainingSec);
            document.getElementById('next-event-text').textContent = status.nextText;

            const progressWrapper = document.getElementById('progress-wrapper');
            if (status.showProgress) {
                progressWrapper.classList.remove('hidden');
                document.getElementById('progress-start-label').textContent = `Başlangıç: ${status.startLabel}`;
                document.getElementById('progress-end-label').textContent = `Bitiş: ${status.endLabel}`;
                document.getElementById('progress-percent-label').textContent = `%${Math.round(status.progressPct)}`;
                document.getElementById('progress-bar').style.width = `${status.progressPct}%`;
            } else {
                progressWrapper.classList.add('hidden');
            }

            // Ders listesini sadece durum veya seçili sekme değiştiğinde yeniden çiz
            const renderSignature = `${selectedTabDay}|${nowInfo.dayName}|${status.stateKey}`;
            if (renderSignature !== lastRenderedSignature) {
                renderTimetable(selectedTabDay, nowInfo.dayName, status);
                lastRenderedSignature = renderSignature;
            }
        }

        // Olay Dinleyicileri (Event Listeners)
        document.addEventListener('DOMContentLoaded', () => {
            // Gün sekmeleri tıklama
            document.querySelectorAll('.day-tab').forEach(btn => {
                btn.addEventListener('click', () => {
                    selectedTabDay = btn.getAttribute('data-day');
                    userManuallySelectedTab = true;
                    lastRenderedSignature = '';
                    tick();
                });
            });

            // Zil Sesi Aç/Kapat butonu
            const soundBtn = document.getElementById('sound-toggle-btn');
            soundBtn.addEventListener('click', () => {
                soundEnabled = !soundEnabled;
                document.getElementById('sound-icon-off').classList.toggle('hidden', soundEnabled);
                document.getElementById('sound-icon-on').classList.toggle('hidden', !soundEnabled);
                document.getElementById('sound-label').textContent = soundEnabled ? 'Zil Açık' : 'Zil Kapalı';
                if (soundEnabled) {
                    playSchoolBellChime();
                    showToast('Zil sesi bildirimi açıldı');
                } else {
                    showToast('Zil sesi kapatıldı');
                }
            });

            // Test / Simülasyon Paneli Aç/Kapat
            const simToggleBtn = document.getElementById('sim-toggle-btn');
            const simPanel = document.getElementById('sim-panel');
            simToggleBtn.addEventListener('click', () => {
                simPanel.classList.toggle('hidden');
            });

            // Simülasyonu Uygula
            document.getElementById('sim-apply-btn').addEventListener('click', () => {
                const chosenDay = document.getElementById('sim-day').value;
                const chosenTime = document.getElementById('sim-time').value || '08:25';
                const parts = chosenTime.split(':').map(Number);
                const sec = (parts[0] || 0) * 3600 + (parts[1] || 0) * 60 + (parts[2] || 0);

                simState = {
                    active: true,
                    dayName: chosenDay,
                    startSeconds: sec,
                    startedAtMs: Date.now()
                };
                userManuallySelectedTab = false;
                lastRenderedSignature = '';
                tick();
                showToast(`Simülasyon aktif: ${chosenDay} ${chosenTime}`);
            });

            // Gerçek İstanbul Saatine Dön
            document.getElementById('sim-reset-btn').addEventListener('click', () => {
                simState.active = false;
                userManuallySelectedTab = false;
                lastRenderedSignature = '';
                tick();
                showToast('Gerçek İstanbul saatine dönüldü');
            });

            // İlk çalıştırma ve 1 saniyelik döngü
            tick();
            setInterval(tick, 1000);
        });
    </script>
</body>
</html>
