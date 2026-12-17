<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Assembly Tool Making MES — Web Application</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@500;700;800&display=swap" rel="stylesheet">
    <script>
        // Konfigurasi Tailwind CSS untuk mode gelap berbasis class dan tipografi industri
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace']
                    },
                    colors: {
                        industrial: {
                            800: '#1e293b',
                            900: '#0f172a',
                            950: '#020617'
                        }
                    }
                }
            }
        };
    </script>
</head>
<body class="min-h-screen bg-slate-100 dark:bg-industrial-950 text-slate-900 dark:text-slate-100 font-sans antialiased">
    <!-- Header Utama & Navigasi Tab -->
    <header class="sticky top-0 z-30 bg-white/95 dark:bg-industrial-900/95 backdrop-blur border-b border-slate-200 dark:border-slate-800">
        <div class="max-w-[1600px] mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
            <div>
                <div class="flex items-center gap-2">
                    <span class="px-2 py-0.5 rounded-md text-[10px] font-mono font-extrabold uppercase bg-blue-600 text-white">MES</span>
                    <h1 class="text-base sm:text-lg font-extrabold tracking-tight">Assembly Tool Making</h1>
                </div>
                <p class="text-[11px] text-slate-500 dark:text-slate-400">
                    Finishing 1 &rarr; Spotting (Asai / Amino / Hyrotec) &rarr; Finishing 2 &rarr; Trial T0–T3 &bull; Shift 1 (07.30 - 16.30)
                </p>
            </div>

            <div class="flex flex-wrap items-center gap-2">
                <button type="button" onclick="openNewDieModal()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-blue-600 hover:bg-blue-700 text-white shadow-xs transition cursor-pointer">
                    + Input Die Baru
                </button>
                <button type="button" onclick="resetDemoData()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 dark:bg-industrial-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition cursor-pointer">
                    Reset Data
                </button>
                <button type="button" onclick="exportToCSV()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 dark:bg-industrial-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition cursor-pointer">
                    Export CSV
                </button>
                <button type="button" onclick="toggleTheme()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 dark:bg-industrial-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition cursor-pointer">
                    Tema
                </button>
            </div>
        </div>

        <nav class="max-w-[1600px] mx-auto px-4 sm:px-6 pb-3 flex items-center gap-2 overflow-x-auto">
            <button type="button" id="tab-tv" onclick="switchTab('tv')" class="tab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition cursor-pointer bg-blue-600 text-white">Monitor TV</button>
            <button type="button" id="tab-control" onclick="switchTab('control')" class="tab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 dark:bg-industrial-800">Control &amp; Antrean</button>
            <button type="button" id="tab-operator" onclick="switchTab('operator')" class="tab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 dark:bg-industrial-800">Operator Tablet</button>
            <button type="button" id="tab-machines" onclick="switchTab('machines')" class="tab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 dark:bg-industrial-800">Mesin Spotting</button>
            <button type="button" id="tab-trial" onclick="switchTab('trial')" class="tab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 dark:bg-industrial-800">Trial T0–T3</button>
            <button type="button" id="tab-matrix" onclick="switchTab('matrix')" class="tab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 dark:bg-industrial-800">Trial Matrix</button>
            <button type="button" id="tab-analytics" onclick="switchTab('analytics')" class="tab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 dark:bg-industrial-800">Analitik &amp; Laporan</button>
        </nav>
    </header>

    <main class="max-w-[1600px] mx-auto px-4 sm:px-6 py-5 space-y-5">
        <!-- Ringkasan KPI Utama -->
        <section class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
            <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800">
                <div class="text-[11px] font-bold text-slate-500 dark:text-slate-400">Total Proyek Die</div>
                <div id="kpi-total-dies" class="text-2xl font-mono font-extrabold mt-1">0</div>
            </div>
            <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800">
                <div class="text-[11px] font-bold text-slate-500 dark:text-slate-400">Sedang Spotting</div>
                <div id="kpi-spotting-count" class="text-2xl font-mono font-extrabold text-amber-600 dark:text-amber-400 mt-1">0</div>
            </div>
            <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800">
                <div class="text-[11px] font-bold text-slate-500 dark:text-slate-400">Fase Trial (T0–T3)</div>
                <div id="kpi-trial-count" class="text-2xl font-mono font-extrabold text-purple-600 dark:text-purple-400 mt-1">0</div>
            </div>
            <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800">
                <div class="text-[11px] font-bold text-slate-500 dark:text-slate-400">Rata-Rata Akurasi Trial</div>
                <div id="kpi-avg-accuracy" class="text-2xl font-mono font-extrabold text-blue-600 dark:text-blue-400 mt-1">0%</div>
            </div>
        </section>

        <!-- Tab 1: Monitor TV -->
        <section id="view-tv" class="space-y-4">
            <div class="p-4 rounded-2xl bg-slate-900 text-white border border-slate-800 flex flex-wrap items-center justify-between gap-3">
                <div>
                    <div class="flex items-center gap-2">
                        <span class="px-2 py-0.5 rounded-md text-[10px] font-mono font-extrabold uppercase bg-emerald-500 text-slate-950">Dedicated TV Wallboard</span>
                        <h2 class="text-sm sm:text-base font-extrabold tracking-wide uppercase">Live Shop Floor TV — Spotting &amp; Trial Board</h2>
                    </div>
                    <p class="text-xs text-slate-300 mt-1">Tampilan dinding pantau terpisah untuk supervisi real-time mesin spotting (Asai / Amino / Hyrotec) dan progres Trial T0–T3.</p>
                </div>
                <div class="flex items-center gap-3 text-xs font-mono">
                    <span class="px-3 py-1.5 rounded-xl bg-slate-800 border border-slate-700">SHIFT 1 • 07.30 - 16.30</span>
                    <span id="tv-live-clock" class="px-3 py-1.5 rounded-xl bg-blue-600 font-bold">--:--:--</span>
                </div>
            </div>
            <div id="tv-machines-grid" class="grid grid-cols-1 lg:grid-cols-3 gap-4"></div>
            <div id="tv-trial-board" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
        </section>

        <!-- Tab 2: Control & Antrean -->
        <section id="view-control" class="hidden space-y-4">
            <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 flex flex-wrap items-center justify-between gap-3">
                <div>
                    <h2 class="text-sm font-extrabold uppercase tracking-wider">Control &amp; Antrean Alur Kerja Die</h2>
                    <p class="text-xs text-slate-500 dark:text-slate-400">Kelola perpindahan tahap dari Finishing 1 &rarr; Spotting &rarr; Finishing 2 (Spotting Ulang / Siap Trial) &rarr; Trial T0–T3.</p>
                </div>
                <select id="control-stage-filter" onchange="renderControlKanban()" class="px-3 py-2 rounded-xl text-xs font-bold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                    <option value="ALL">Semua Mesin Spotting</option>
                    <option value="Mesin Asai">Mesin Asai (Small)</option>
                    <option value="Mesin Amino">Mesin Amino (Medium)</option>
                    <option value="Mesin Hyrotec">Mesin Hyrotec (Big)</option>
                </select>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-4">
                <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                    <div class="flex items-center justify-between">
                        <h3 class="text-xs font-extrabold uppercase">1. Finishing 1</h3>
                        <span id="count-f1" class="px-2 py-0.5 rounded-full text-xs font-mono font-bold bg-slate-100 dark:bg-industrial-800">0</span>
                    </div>
                    <div id="col-f1" class="space-y-2.5"></div>
                </div>
                <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                    <div class="flex items-center justify-between">
                        <h3 class="text-xs font-extrabold uppercase">2. Spotting</h3>
                        <span id="count-spotting" class="px-2 py-0.5 rounded-full text-xs font-mono font-bold bg-amber-100 text-amber-800 dark:bg-amber-950 dark:text-amber-300">0</span>
                    </div>
                    <div id="col-spotting" class="space-y-2.5"></div>
                </div>
                <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                    <div class="flex items-center justify-between">
                        <h3 class="text-xs font-extrabold uppercase">3. Finishing 2</h3>
                        <span id="count-f2" class="px-2 py-0.5 rounded-full text-xs font-mono font-bold bg-blue-100 text-blue-800 dark:bg-blue-950 dark:text-blue-300">0</span>
                    </div>
                    <div id="col-f2" class="space-y-2.5"></div>
                </div>
                <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                    <div class="flex items-center justify-between">
                        <h3 class="text-xs font-extrabold uppercase">4. Trial T0–T3</h3>
                        <span id="count-trial" class="px-2 py-0.5 rounded-full text-xs font-mono font-bold bg-purple-100 text-purple-800 dark:bg-purple-950 dark:text-purple-300">0</span>
                    </div>
                    <div id="col-trial" class="space-y-2.5"></div>
                </div>
            </div>
        </section>

        <!-- Tab 3: Operator Tablet (Dropdown + Hapus Operator) -->
        <section id="view-operator" class="hidden space-y-4">
            <div class="p-4 sm:p-5 rounded-2xl bg-white dark:bg-industrial-900 border-2 border-blue-500/30 dark:border-blue-400/20 space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 dark:border-slate-800 pb-3">
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="px-2 py-0.5 rounded-md text-[10px] font-mono font-extrabold uppercase bg-blue-600 text-white">Dedicated Tablet Console</span>
                            <h2 class="text-sm font-extrabold uppercase">Konsol Operator Tablet — Shift 1 &amp; Overtime</h2>
                        </div>
                        <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Pilih operator dari dropdown list, hapus nama operator yang tidak diperlukan, tambah operator baru, serta jalankan/jeda timer per Die.</p>
                    </div>
                    <div class="text-xs font-bold px-3 py-1.5 rounded-xl bg-blue-50 dark:bg-blue-950/50 text-blue-700 dark:text-blue-300">
                        Operator Aktif: <span id="op-active-label" class="font-extrabold">-</span>
                    </div>
                </div>

                <div class="flex flex-wrap items-center justify-between gap-3">
                    <div class="flex flex-wrap items-center gap-2 flex-1 min-w-[260px]">
                        <select id="op-dropdown" aria-label="Pilih Nama Operator" onchange="selectDropdownOperator(this.value)" class="min-w-[180px] px-3 py-2 rounded-xl text-xs font-bold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                        </select>
                        <button type="button" onclick="deleteSelectedOperator()" class="px-3 py-2 rounded-xl text-xs font-bold bg-rose-100 hover:bg-rose-200 text-rose-700 dark:bg-rose-950/60 dark:hover:bg-rose-900 dark:text-rose-300 transition cursor-pointer">
                            Hapus Operator
                        </button>
                        <input type="text" id="op-manual-name" onkeydown="handleOperatorInputKey(event)" placeholder="Tambah nama operator baru..." class="flex-1 min-w-[170px] px-3 py-2 rounded-xl text-xs font-semibold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                        <button type="button" onclick="applyManualOperator()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-blue-600 hover:bg-blue-700 text-white transition cursor-pointer">Tambah &amp; Pakai</button>
                    </div>
                    <select id="op-filter-machine" aria-label="Filter Mesin Spotting" onchange="renderOperatorTablet()" class="px-3 py-2 rounded-xl text-xs font-bold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                        <option value="ALL">Semua Mesin Spotting</option>
                        <option value="Mesin Asai">Mesin Asai</option>
                        <option value="Mesin Amino">Mesin Amino</option>
                        <option value="Mesin Hyrotec">Mesin Hyrotec</option>
                    </select>
                </div>

                <div id="op-quick-pills" class="flex flex-wrap gap-2"></div>
            </div>
            <div id="op-cards-grid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4"></div>
        </section>

        <!-- Tab 4: Mesin Spotting -->
        <section id="view-machines" class="hidden space-y-4">
            <div id="machines-focus-grid" class="grid grid-cols-1 lg:grid-cols-3 gap-4"></div>
        </section>

        <!-- Tab 5: Trial T0-T3 -->
        <section id="view-trial" class="hidden space-y-4">
            <div class="flex items-center justify-between gap-3">
                <h2 class="text-sm font-extrabold uppercase">Trial T0–T3 &amp; Akurasi (Mesin Homeline)</h2>
                <select id="trial-phase-filter" onchange="renderTrialTab()" class="px-3 py-2 rounded-xl text-xs font-bold bg-white dark:bg-industrial-900 border border-slate-300 dark:border-slate-700 outline-none">
                    <option value="ALL">Semua Fase (T0–T3)</option>
                    <option value="T0">Fase T0</option>
                    <option value="T1">Fase T1</option>
                    <option value="T2">Fase T2</option>
                    <option value="T3">Fase T3</option>
                </select>
            </div>
            <div id="trial-cards-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
        </section>

        <!-- Tab 6: Trial Matrix -->
        <section id="view-matrix" class="hidden space-y-4">
            <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 overflow-x-auto">
                <table class="w-full text-left text-xs border-collapse">
                    <thead>
                        <tr class="border-b border-slate-200 dark:border-slate-800 text-[11px] uppercase text-slate-500">
                            <th class="py-2.5 px-3">Kode Die</th>
                            <th class="py-2.5 px-3">Nama Part</th>
                            <th class="py-2.5 px-3">Mesin Homeline</th>
                            <th class="py-2.5 px-3">T0</th>
                            <th class="py-2.5 px-3">T1</th>
                            <th class="py-2.5 px-3">T2</th>
                            <th class="py-2.5 px-3">T3</th>
                            <th class="py-2.5 px-3">Loop</th>
                        </tr>
                    </thead>
                    <tbody id="trial-matrix-body" class="divide-y divide-slate-100 dark:divide-slate-800"></tbody>
                </table>
            </div>
        </section>

        <!-- Tab 7: Analitik & Laporan -->
        <section id="view-analytics" class="hidden space-y-4">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
                <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                    <h3 class="text-xs font-extrabold uppercase">Distribusi Beban Mesin Spotting</h3>
                    <div id="analytics-machine-bars" class="space-y-3"></div>
                </div>
                <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                    <h3 class="text-xs font-extrabold uppercase">Ringkasan Progres &amp; Akurasi Die</h3>
                    <div id="analytics-die-list" class="space-y-2"></div>
                </div>
            </div>
        </section>
    </main>

    <!-- Modal Input Die Baru -->
    <div id="modal-new-die" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="w-full max-w-xl rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-6 shadow-2xl max-h-[90vh] overflow-y-auto">
            <div class="flex items-center justify-between border-b border-slate-200 dark:border-slate-800 pb-3 mb-4">
                <div>
                    <h3 class="text-base font-extrabold">Input Proyek Die Baru</h3>
                    <p class="text-xs text-slate-500 dark:text-slate-400">Shift 1 (07.30 - 16.30) &bull; Routing otomatis ke mesin spotting</p>
                </div>
                <button type="button" onclick="closeNewDieModal()" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-slate-100 dark:bg-slate-800 cursor-pointer">Tutup</button>
            </div>

            <form id="form-new-die" onsubmit="submitNewDie(event)" class="space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold mb-1">Kode Die</label>
                        <input type="text" id="input-die-code" required placeholder="Contoh: DIE-PLR-B-01" class="w-full px-3 py-2 rounded-xl text-xs font-semibold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-bold mb-1">Nama Part</label>
                        <input type="text" id="input-part-name" required placeholder="Contoh: Center Pillar Inner" class="w-full px-3 py-2 rounded-xl text-xs font-semibold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold mb-1">Ukuran Die (Spotting)</label>
                        <select id="input-die-size" onchange="updateRoutingPreview()" class="w-full px-3 py-2 rounded-xl text-xs font-bold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                            <option value="Small">Small</option>
                            <option value="Medium" selected>Medium</option>
                            <option value="Big">Big</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold mb-1">Mesin Trial &amp; Homeline</label>
                        <select id="input-trial-homeline" onchange="updateRoutingPreview()" class="w-full px-3 py-2 rounded-xl text-xs font-bold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                            <option value="B1 Line">B1 Line</option>
                            <option value="B2 Line">B2 Line</option>
                            <option value="C1 line">C1 line</option>
                            <option value="C2 Line">C2 Line</option>
                            <option value="A1 Line">A1 Line</option>
                            <option value="A2 Line">A2 Line</option>
                            <option value="Transfer">Transfer</option>
                            <option value="500 T Hydraulic">500 T Hydraulic</option>
                            <option value="800 ton Hydraulic">800 ton Hydraulic</option>
                            <option value="1000 ton Hydraulic">1000 ton Hydraulic</option>
                            <option value="Mesin Amino">Mesin Amino</option>
                            <option value="Mesin Asai">Mesin Asai</option>
                            <option value="Mesin Hyrotec">Mesin Hyrotec</option>
                        </select>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold mb-1">PIC / Operator Utama</label>
                        <input type="text" id="input-pic-name" list="operator-datalist" required placeholder="Pilih atau ketik nama operator" class="w-full px-3 py-2 rounded-xl text-xs font-semibold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                        <datalist id="operator-datalist"></datalist>
                    </div>
                    <div>
                        <label class="block text-xs font-bold mb-1">Target Jam Kerja</label>
                        <input type="number" id="input-target-hours" min="1" value="24" class="w-full px-3 py-2 rounded-xl text-xs font-mono font-bold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold mb-1">Overtime Mulai</label>
                        <input type="text" id="input-ot-start" onchange="updateRoutingPreview()" placeholder="Contoh: 16.30" class="w-full px-3 py-2 rounded-xl text-xs font-mono bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-bold mb-1">Overtime Selesai</label>
                        <input type="text" id="input-ot-end" onchange="updateRoutingPreview()" placeholder="Contoh: 18.30" class="w-full px-3 py-2 rounded-xl text-xs font-mono bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                    </div>
                </div>

                <div class="p-3 rounded-xl bg-blue-50 dark:bg-blue-950/30 border border-blue-200 dark:border-blue-900 text-xs font-semibold text-blue-900 dark:text-blue-200">
                    <span id="routing-preview-text">Routing: Finishing 1 &rarr; Mesin Amino (Medium) &rarr; Finishing 2 &rarr; Trial T0–T3 (B1 Line)</span>
                </div>

                <div class="flex justify-end gap-2 pt-2">
                    <button type="button" onclick="closeNewDieModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-200 dark:bg-slate-800 cursor-pointer">Batal</button>
                    <button type="submit" class="px-5 py-2 rounded-xl text-xs font-bold bg-blue-600 hover:bg-blue-700 text-white cursor-pointer">Simpan Die</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Evaluasi Trial -->
    <div id="modal-trial-eval" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div id="trial-eval-content" class="w-full max-w-xl rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-6 shadow-2xl max-h-[90vh] overflow-y-auto"></div>
    </div>

    <!-- Modal Detail Die -->
    <div id="modal-die-detail" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div id="die-detail-content" class="w-full max-w-2xl rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-6 shadow-2xl max-h-[90vh] overflow-y-auto"></div>
    </div>

    <!-- Toast Notifikasi -->
    <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2"></div>

    <script>
        // Konstanta konfigurasi mesin spotting, mesin trial homeline, dan fase trial
        const STORAGE_KEY = 'assembly_tool_making_mes_v1';
        const SPOTTING_MACHINES = ['Mesin Asai', 'Mesin Amino', 'Mesin Hyrotec'];
        const HOMELINE_MACHINES = [
            'B1 Line', 'B2 Line', 'C1 line', 'C2 Line',
            'A1 Line', 'A2 Line', 'Transfer',
            '500 T Hydraulic', '800 ton Hydraulic', '1000 ton Hydraulic',
            'Mesin Amino', 'Mesin Asai', 'Mesin Hyrotec'
        ];
        const TRIAL_PHASES = ['T0', 'T1', 'T2', 'T3'];

        // Escaping aman untuk atribut HTML & string JS inline
        function escapeHtml(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        function escapeJsSingleQuote(str) {
            return String(str ?? '')
                .replace(/\\/g, '\\\\')
                .replace(/'/g, "\\'");
        }

        // Routing mesin spotting otomatis berdasarkan ukuran die
        function getSpottingMachineBySize(size) {
            if (size === 'Small') return 'Mesin Asai';
            if (size === 'Big') return 'Mesin Hyrotec';
            return 'Mesin Amino';
        }

        // Konversi string jam (misal "16.30" atau "16:30") ke menit sejak tengah malam
        function parseClockToMinutes(timeStr) {
            if (!timeStr || typeof timeStr !== 'string') return null;
            const clean = timeStr.trim().replace(':', '.');
            const parts = clean.split('.');
            if (parts.length < 2) return null;
            const hours = Number(parts[0]);
            const minutes = Number(parts[1]);
            if (Number.isNaN(hours) || Number.isNaN(minutes)) return null;
            if (hours < 0 || hours > 23 || minutes < 0 || minutes > 59) return null;
            return hours * 60 + minutes;
        }

        // Hitung selisih jam overtime dari waktu mulai ke waktu selesai
        function calculateOvertimeHours(startStr, endStr) {
            const startMin = parseClockToMinutes(startStr);
            const endMin = parseClockToMinutes(endStr);
            if (startMin === null || endMin === null) return 0;
            let diff = endMin - startMin;
            if (diff < 0) diff += 24 * 60;
            return Math.round((diff / 60) * 100) / 100;
        }

        // State utama aplikasi yang tersimpan di localStorage
        let appState = {
            activeTab: 'tv',
            selectedOperator: 'Budi Santoso',
            operators: ['Budi Santoso', 'Rudi Hartono', 'Agus Salim', 'Dedi Kurniawan'],
            dies: []
        };

        // Data awal contoh proyek die untuk seluruh alur kerja
        function getDefaultDies() {
            return [
                {
                    id: 'DIE-001',
                    code: 'DIE-FND-FRT-001',
                    partName: 'Front Fender Bracket LH',
                    size: 'Small',
                    spottingMachine: 'Mesin Asai',
                    homelineMachine: 'B1 Line',
                    pic: 'Budi Santoso',
                    targetHours: 18,
                    otStart: '16.30',
                    otEnd: '18.30',
                    stage: 'Spotting',
                    trialPhase: null,
                    accuracy: 0,
                    spottingCycle: 1,
                    loopCount: 0,
                    runStatus: 'running',
                    elapsedSeconds: 5420,
                    lastTick: Date.now(),
                    trialHistory: {},
                    logs: [
                        { time: '08:00', text: 'Finishing 1 selesai, masuk antrean Mesin Asai' },
                        { time: '09:15', text: 'Mulai spotting siklus #1 oleh Budi Santoso (OT 16.30–18.30)' }
                    ]
                },
                {
                    id: 'DIE-002',
                    code: 'DIE-PLR-B-204',
                    partName: 'Center Pillar Inner RH',
                    size: 'Medium',
                    spottingMachine: 'Mesin Amino',
                    homelineMachine: 'B2 Line',
                    pic: 'Dedi Kurniawan',
                    targetHours: 28,
                    otStart: '16.30',
                    otEnd: '17.30',
                    stage: 'Trial',
                    trialPhase: 'T1',
                    accuracy: 88,
                    spottingCycle: 2,
                    loopCount: 1,
                    runStatus: 'paused',
                    elapsedSeconds: 16800,
                    lastTick: Date.now(),
                    trialHistory: {
                        T0: { accuracy: 72, note: 'Draw depth sesuai spesifikasi', defect: 'None' },
                        T1: { accuracy: 88, note: 'Koreksi wrinkle radius & trim allowance', defect: 'Wrinkle' }
                    },
                    logs: [
                        { time: '08:30', text: 'Spotting siklus #2 selesai di Mesin Amino' },
                        { time: '11:00', text: 'Evaluasi Trial T1 di B2 Line — akurasi 88%' }
                    ]
                },
                {
                    id: 'DIE-003',
                    code: 'DIE-RF-PNL-309',
                    partName: 'Roof Panel Outer Main',
                    size: 'Big',
                    spottingMachine: 'Mesin Hyrotec',
                    homelineMachine: '1000 ton Hydraulic',
                    pic: 'Rudi Hartono',
                    targetHours: 36,
                    otStart: '16.30',
                    otEnd: '19.30',
                    stage: 'Trial',
                    trialPhase: 'T2',
                    accuracy: 95,
                    spottingCycle: 3,
                    loopCount: 2,
                    runStatus: 'running',
                    elapsedSeconds: 24300,
                    lastTick: Date.now(),
                    trialHistory: {
                        T0: { accuracy: 70, note: 'Initial form OK', defect: 'None' },
                        T1: { accuracy: 85, note: 'Perbaikan springback flange', defect: 'Springback' },
                        T2: { accuracy: 95, note: 'Fine tuning surface di 1000 ton Hydraulic', defect: 'Hard Contact' }
                    },
                    logs: [
                        { time: '07:45', text: 'Masuk Trial T2 pada 1000 ton Hydraulic' },
                        { time: '12:15', text: 'Akurasi meningkat menjadi 95%' }
                    ]
                },
                {
                    id: 'DIE-004',
                    code: 'DIE-CWL-TOP-112',
                    partName: 'Cowl Top Reinforcement',
                    size: 'Medium',
                    spottingMachine: 'Mesin Amino',
                    homelineMachine: 'A1 Line',
                    pic: 'Agus Salim',
                    targetHours: 22,
                    otStart: '',
                    otEnd: '',
                    stage: 'Finishing 2',
                    trialPhase: null,
                    accuracy: 75,
                    spottingCycle: 1,
                    loopCount: 1,
                    runStatus: 'idle',
                    elapsedSeconds: 9900,
                    lastTick: Date.now(),
                    trialHistory: {
                        T0: { accuracy: 75, note: 'Perlu koreksi trim line & kontak lokal', defect: 'Hard Contact' }
                    },
                    logs: [
                        { time: '10:20', text: 'Kembali dari Trial T0 ke Finishing 2 untuk koreksi' }
                    ]
                },
                {
                    id: 'DIE-005',
                    code: 'DIE-APR-FRT-055',
                    partName: 'Front Apron Upper Support',
                    size: 'Small',
                    spottingMachine: 'Mesin Asai',
                    homelineMachine: 'C1 line',
                    pic: 'Budi Santoso',
                    targetHours: 16,
                    otStart: '',
                    otEnd: '',
                    stage: 'Finishing 1',
                    trialPhase: null,
                    accuracy: 0,
                    spottingCycle: 1,
                    loopCount: 0,
                    runStatus: 'idle',
                    elapsedSeconds: 3200,
                    lastTick: Date.now(),
                    trialHistory: {},
                    logs: [
                        { time: '09:00', text: 'Proyek baru terdaftar di Finishing 1 (Routing: Mesin Asai / C1 line)' }
                    ]
                }
            ];
        }

        function resetDemoData() {
            appState.dies = getDefaultDies();
            appState.operators = ['Budi Santoso', 'Rudi Hartono', 'Agus Salim', 'Dedi Kurniawan'];
            appState.selectedOperator = appState.operators[0] || '';
            saveState();
            renderAllViews();
            showToast('Data proyek die & daftar operator berhasil direset');
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
            } catch (err) {
                console.warn('Gagal menyimpan state:', err);
            }
        }

        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (parsed && Array.isArray(parsed.dies) && parsed.dies.length > 0) {
                        const ops = Array.isArray(parsed.operators) ? parsed.operators : appState.operators;
                        const selected = typeof parsed.selectedOperator === 'string'
                            ? parsed.selectedOperator
                            : (ops[0] || '');
                        appState = {
                            ...appState,
                            ...parsed,
                            operators: ops,
                            selectedOperator: ops.includes(selected) ? selected : (ops[0] || '')
                        };
                        return;
                    }
                }
            } catch (err) {
                console.warn('Gagal memuat state:', err);
            }
            appState.dies = getDefaultDies();
        }

        function showToast(message) {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const toast = document.createElement('div');
            toast.className = 'px-4 py-2.5 rounded-xl bg-slate-900 dark:bg-blue-600 text-white text-xs font-bold shadow-lg border border-white/10';
            toast.textContent = message;
            container.appendChild(toast);
            setTimeout(() => {
                toast.remove();
            }, 2800);
        }

        function formatDuration(sec) {
            const total = Math.max(0, Math.floor(sec || 0));
            const h = String(Math.floor(total / 3600)).padStart(2, '0');
            const m = String(Math.floor((total % 3600) / 60)).padStart(2, '0');
            const s = String(total % 60).padStart(2, '0');
            return `${h}:${m}:${s}`;
        }

        function formatClockTime() {
            const now = new Date();
            return now.toTimeString().slice(0, 5);
        }

        function toggleTheme() {
            const html = document.documentElement;
            html.classList.toggle('dark');
            const isDark = html.classList.contains('dark');
            try {
                localStorage.setItem('atm_mes_theme', isDark ? 'dark' : 'light');
            } catch (_) {}
            showToast(isDark ? 'Mode Gelap aktif' : 'Mode Terang aktif');
        }

        function switchTab(tabName) {
            appState.activeTab = tabName;
            const tabs = ['tv', 'control', 'operator', 'machines', 'trial', 'matrix', 'analytics'];
            tabs.forEach((t) => {
                const sec = document.getElementById(`view-${t}`);
                const btn = document.getElementById(`tab-${t}`);
                if (sec) sec.classList.toggle('hidden', t !== tabName);
                if (btn) {
                    if (t === tabName) {
                        btn.className = 'tab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition cursor-pointer bg-blue-600 text-white shadow-xs';
                    } else {
                        btn.className = 'tab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition cursor-pointer bg-slate-100 dark:bg-industrial-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700';
                    }
                }
            });
            saveState();
            renderAllViews();
        }

        function syncOperatorDatalist() {
            const dl = document.getElementById('operator-datalist');
            if (!dl) return;
            dl.innerHTML = appState.operators
                .map((op) => `<option value="${escapeHtml(op)}"></option>`)
                .join('');
        }

        function openNewDieModal() {
            const modal = document.getElementById('modal-new-die');
            if (!modal) return;
            document.getElementById('form-new-die').reset();
            document.getElementById('input-target-hours').value = '24';
            const picInput = document.getElementById('input-pic-name');
            if (picInput && appState.selectedOperator) {
                picInput.value = appState.selectedOperator;
            }
            syncOperatorDatalist();
            updateRoutingPreview();
            modal.classList.remove('hidden');
        }

        function closeNewDieModal() {
            const modal = document.getElementById('modal-new-die');
            if (modal) modal.classList.add('hidden');
        }

        function updateRoutingPreview() {
            const size = document.getElementById('input-die-size')?.value || 'Medium';
            const homeline = document.getElementById('input-trial-homeline')?.value || 'B1 Line';
            const otStart = document.getElementById('input-ot-start')?.value || '';
            const otEnd = document.getElementById('input-ot-end')?.value || '';
            const machine = getSpottingMachineBySize(size);
            const otHours = calculateOvertimeHours(otStart, otEnd);
            const otLabel = otStart && otEnd ? ` • OT ${otStart}–${otEnd} (${otHours} jam)` : '';
            const el = document.getElementById('routing-preview-text');
            if (el) {
                el.textContent = `Routing: Finishing 1 → ${machine} (${size}) → Finishing 2 → Trial T0–T3 (${homeline})${otLabel}`;
            }
        }

        function submitNewDie(event) {
            event.preventDefault();
            const code = document.getElementById('input-die-code').value.trim().toUpperCase();
            const partName = document.getElementById('input-part-name').value.trim();
            const size = document.getElementById('input-die-size').value;
            const homelineMachine = document.getElementById('input-trial-homeline').value;
            const pic = document.getElementById('input-pic-name').value.trim();
            const targetHours = Number(document.getElementById('input-target-hours').value) || 24;
            const otStart = document.getElementById('input-ot-start').value;
            const otEnd = document.getElementById('input-ot-end').value;
            const spottingMachine = getSpottingMachineBySize(size);

            if (!code || !partName || !pic) return;

            if (!appState.operators.includes(pic)) {
                appState.operators.unshift(pic);
            }
            appState.selectedOperator = pic;

            const newDie = {
                id: `DIE-${Date.now().toString().slice(-5)}`,
                code,
                partName,
                size,
                spottingMachine,
                homelineMachine,
                pic,
                targetHours,
                otStart,
                otEnd,
                stage: 'Finishing 1',
                trialPhase: null,
                accuracy: 0,
                spottingCycle: 1,
                loopCount: 0,
                runStatus: 'idle',
                elapsedSeconds: 0,
                lastTick: Date.now(),
                trialHistory: {},
                logs: [
                    { time: formatClockTime(), text: `Die dibuat — masuk Finishing 1 (Routing Spotting: ${spottingMachine}, Trial: ${homelineMachine})` }
                ]
            };

            appState.dies.unshift(newDie);
            saveState();
            closeNewDieModal();
            renderAllViews();
            showToast(`Proyek ${code} ditambahkan (${spottingMachine})`);
        }

        function setDieRunStatus(dieId, status) {
            const die = appState.dies.find((d) => d.id === dieId);
            if (!die) return;
            die.runStatus = status;
            die.lastTick = Date.now();
            const label = status === 'running' ? 'Dimulai' : status === 'paused' ? 'Dijeda (Pause)' : 'Dihentikan';
            die.logs.unshift({ time: formatClockTime(), text: `${label} pada tahap ${die.stage}${die.trialPhase ? ` (${die.trialPhase})` : ''}` });
            saveState();
            renderAllViews();
            showToast(`${die.code}: ${label}`);
        }

        function advanceFromFinishing1(dieId) {
            const die = appState.dies.find((d) => d.id === dieId);
            if (!die) return;
            die.stage = 'Spotting';
            die.runStatus = 'idle';
            die.logs.unshift({ time: formatClockTime(), text: `Finishing 1 selesai → masuk antrean ${die.spottingMachine} (Siklus #${die.spottingCycle})` });
            saveState();
            renderAllViews();
            showToast(`${die.code} menuju ${die.spottingMachine}`);
        }

        function advanceFromSpotting(dieId) {
            const die = appState.dies.find((d) => d.id === dieId);
            if (!die) return;
            die.stage = 'Finishing 2';
            die.runStatus = 'idle';
            die.logs.unshift({ time: formatClockTime(), text: `Spotting #${die.spottingCycle} (${die.spottingMachine}) selesai → masuk Finishing 2` });
            saveState();
            renderAllViews();
            showToast(`${die.code} masuk Finishing 2`);
        }

        function decisionFromFinishing2(dieId, action) {
            const die = appState.dies.find((d) => d.id === dieId);
            if (!die) return;
            die.runStatus = 'idle';
            if (action === 're-spot') {
                die.spottingCycle += 1;
                die.loopCount += 1;
                die.stage = 'Spotting';
                die.logs.unshift({ time: formatClockTime(), text: `Finishing 2 keputusan: Spotting Ulang #${die.spottingCycle} di ${die.spottingMachine}` });
                showToast(`${die.code} kembali ke ${die.spottingMachine} (Siklus #${die.spottingCycle})`);
            } else {
                die.stage = 'Trial';
                die.trialPhase = die.trialPhase || 'T0';
                die.logs.unshift({ time: formatClockTime(), text: `Finishing 2 siap Trial → masuk fase ${die.trialPhase} (${die.homelineMachine})` });
                showToast(`${die.code} masuk Trial ${die.trialPhase}`);
            }
            saveState();
            renderAllViews();
        }

        function openTrialModal(dieId) {
            const die = appState.dies.find((d) => d.id === dieId);
            const modal = document.getElementById('modal-trial-eval');
            const box = document.getElementById('trial-eval-content');
            if (!die || !modal || !box) return;

            const currentPhase = die.trialPhase || 'T0';
            const existing = die.trialHistory?.[currentPhase] || { accuracy: die.accuracy || 70, note: '', defect: 'None' };

            box.innerHTML = `
                <div class="flex items-center justify-between border-b border-slate-200 dark:border-slate-800 pb-3">
                    <div>
                        <h3 class="text-base font-extrabold">Evaluasi Trial ${escapeHtml(currentPhase)} — ${escapeHtml(die.code)}</h3>
                        <p class="text-xs text-slate-500 dark:text-slate-400">${escapeHtml(die.partName)} • Mesin: ${escapeHtml(die.homelineMachine)}</p>
                    </div>
                    <button type="button" onclick="closeTrialModal()" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-slate-100 dark:bg-slate-800 cursor-pointer">Tutup</button>
                </div>

                <form onsubmit="saveTrialEvaluation(event, '${escapeJsSingleQuote(die.id)}')" class="space-y-4 mt-4">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-bold mb-1">Fase Trial</label>
                            <select id="trial-modal-phase" class="w-full px-3 py-2 rounded-xl text-xs font-bold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                                ${TRIAL_PHASES.map((p) => `<option value="${p}" ${p === currentPhase ? 'selected' : ''}>Fase ${p}</option>`).join('')}
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-bold mb-1">Jenis Defect / Temuan</label>
                            <select id="trial-modal-defect" class="w-full px-3 py-2 rounded-xl text-xs font-bold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                                <option value="None" ${existing.defect === 'None' ? 'selected' : ''}>Tidak Ada Defect (OK)</option>
                                <option value="Springback" ${existing.defect === 'Springback' ? 'selected' : ''}>Springback</option>
                                <option value="Wrinkle" ${existing.defect === 'Wrinkle' ? 'selected' : ''}>Wrinkle</option>
                                <option value="Crack" ${existing.defect === 'Crack' ? 'selected' : ''}>Crack</option>
                                <option value="Hard Contact" ${existing.defect === 'Hard Contact' ? 'selected' : ''}>Hard Contact</option>
                            </select>
                        </div>
                    </div>

                    <div>
                        <div class="flex items-center justify-between text-xs font-bold mb-1">
                            <span>Akurasi Produk / Dimensi (%)</span>
                            <span id="trial-acc-readout" class="font-mono text-sm text-blue-600 dark:text-blue-400">${Number(existing.accuracy) || 0}%</span>
                        </div>
                        <input type="range" id="trial-modal-accuracy" min="0" max="100" value="${Number(existing.accuracy) || 0}" oninput="document.getElementById('trial-acc-readout').textContent = this.value + '%'" class="w-full accent-blue-600 cursor-pointer">
                    </div>

                    <div>
                        <label class="block text-xs font-bold mb-1">Catatan Hasil Ukur &amp; Action Plan</label>
                        <textarea id="trial-modal-note" rows="3" placeholder="Tuliskan hasil pengukuran CMM / checking fixture atau koreksi..." class="w-full px-3 py-2 rounded-xl text-xs bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">${escapeHtml(existing.note || '')}</textarea>
                    </div>

                    <div>
                        <label class="block text-xs font-bold mb-1">Tindak Lanjut Setelah Trial</label>
                        <select id="trial-modal-next" class="w-full px-3 py-2 rounded-xl text-xs font-bold bg-slate-50 dark:bg-industrial-800 border border-slate-300 dark:border-slate-700 outline-none">
                            <option value="NEXT_PHASE">Lanjut ke Fase Trial Berikutnya (T0→T1→T2→T3 / Buy-Off)</option>
                            <option value="STAY_PHASE">Tetap di Fase Trial Ini (Trial Ulang)</option>
                            <option value="BACK_F2">Looping ke Finishing 2 (Koreksi Permukaan)</option>
                            <option value="BACK_SPOTTING">Looping ke Mesin Spotting (${escapeHtml(die.spottingMachine)})</option>
                        </select>
                    </div>

                    <div class="flex justify-end gap-2 pt-2">
                        <button type="button" onclick="closeTrialModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-200 dark:bg-slate-800 cursor-pointer">Batal</button>
                        <button type="submit" class="px-5 py-2 rounded-xl text-xs font-bold bg-blue-600 hover:bg-blue-700 text-white cursor-pointer">Simpan Evaluasi</button>
                    </div>
                </form>
            `;
            modal.classList.remove('hidden');
        }

        function closeTrialModal() {
            const modal = document.getElementById('modal-trial-eval');
            if (modal) modal.classList.add('hidden');
        }

        function saveTrialEvaluation(event, dieId) {
            event.preventDefault();
            const die = appState.dies.find((d) => d.id === dieId);
            if (!die) return;

            const phase = document.getElementById('trial-modal-phase').value;
            const defect = document.getElementById('trial-modal-defect').value;
            const accuracy = Number(document.getElementById('trial-modal-accuracy').value) || 0;
            const note = document.getElementById('trial-modal-note').value.trim();
            const nextAction = document.getElementById('trial-modal-next').value;

            die.trialPhase = phase;
            die.accuracy = accuracy;
            die.runStatus = 'idle';
            die.trialHistory = die.trialHistory || {};
            die.trialHistory[phase] = { accuracy, defect, note };

            let logMsg = `Trial ${phase} (${die.homelineMachine}) akurasi ${accuracy}% • Defect: ${defect}`;

            if (nextAction === 'NEXT_PHASE') {
                const idx = TRIAL_PHASES.indexOf(phase);
                if (idx >= 0 && idx < TRIAL_PHASES.length - 1) {
                    die.trialPhase = TRIAL_PHASES[idx + 1];
                    die.stage = 'Trial';
                    logMsg += ` → lanjut ke ${die.trialPhase}`;
                } else {
                    die.stage = 'Completed';
                    die.trialPhase = 'T3';
                    logMsg += ` → Buy-Off / Selesai (T3)`;
                }
            } else if (nextAction === 'BACK_F2') {
                die.stage = 'Finishing 2';
                die.loopCount += 1;
                logMsg += ` → kembali ke Finishing 2`;
            } else if (nextAction === 'BACK_SPOTTING') {
                die.stage = 'Spotting';
                die.spottingCycle += 1;
                die.loopCount += 1;
                logMsg += ` → kembali ke ${die.spottingMachine} (Siklus #${die.spottingCycle})`;
            } else {
                die.stage = 'Trial';
                logMsg += ` → tetap di ${phase}`;
            }

            die.logs.unshift({ time: formatClockTime(), text: logMsg });
            saveState();
            closeTrialModal();
            renderAllViews();
            showToast(`Evaluasi ${die.code} (${phase}: ${accuracy}%) tersimpan`);
        }

        function openDieDetail(dieId) {
            const die = appState.dies.find((d) => d.id === dieId);
            const modal = document.getElementById('modal-die-detail');
            const box = document.getElementById('die-detail-content');
            if (!die || !modal || !box) return;

            const otHours = calculateOvertimeHours(die.otStart, die.otEnd);
            const otText = die.otStart && die.otEnd ? `${die.otStart} – ${die.otEnd} (${otHours} jam)` : 'Tidak ada overtime';

            box.innerHTML = `
                <div class="flex items-start justify-between gap-3 border-b border-slate-200 dark:border-slate-800 pb-3">
                    <div>
                        <div class="text-xs font-mono font-bold text-blue-600 dark:text-blue-400">${escapeHtml(die.code)}</div>
                        <h3 class="text-lg font-extrabold">${escapeHtml(die.partName)}</h3>
                        <p class="text-xs text-slate-500 dark:text-slate-400">PIC: ${escapeHtml(die.pic)} • Ukuran: ${escapeHtml(die.size)} • Spotting: ${escapeHtml(die.spottingMachine)} • Trial: ${escapeHtml(die.homelineMachine)}</p>
                    </div>
                    <button type="button" onclick="closeDieDetail()" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 cursor-pointer">Tutup</button>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 my-4 text-xs">
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-industrial-800">
                        <div class="text-[10px] text-slate-500">Tahap Saat Ini</div>
                        <div class="font-extrabold mt-0.5">${escapeHtml(die.stage)}${die.trialPhase ? ` (${escapeHtml(die.trialPhase)})` : ''}</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-industrial-800">
                        <div class="text-[10px] text-slate-500">Akurasi Terakhir</div>
                        <div class="font-mono font-extrabold mt-0.5">${Number(die.accuracy) || 0}%</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-industrial-800">
                        <div class="text-[10px] text-slate-500">Siklus Spotting / Loop</div>
                        <div class="font-mono font-extrabold mt-0.5">#${die.spottingCycle} / ${die.loopCount}x</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-industrial-800">
                        <div class="text-[10px] text-slate-500">Waktu Kerja</div>
                        <div class="font-mono font-extrabold mt-0.5">${formatDuration(die.elapsedSeconds)}</div>
                    </div>
                </div>

                <div class="p-3 rounded-xl bg-blue-50/70 dark:bg-blue-950/20 border border-blue-200/70 dark:border-blue-800/40 text-xs mb-4">
                    <span class="font-bold">Shift 1 (07.30 - 16.30) • Overtime:</span> ${escapeHtml(otText)} • <span class="font-bold">Target:</span> ${Number(die.targetHours) || 24} jam
                </div>

                <h4 class="text-xs font-extrabold uppercase tracking-wider text-slate-500 mb-2">Riwayat Aktivitas &amp; Loop</h4>
                <div class="space-y-2 max-h-60 overflow-y-auto">
                    ${(die.logs || []).map((l) => `
                        <div class="p-2.5 rounded-xl bg-slate-50 dark:bg-industrial-800/70 text-xs flex items-start gap-2.5">
                            <span class="font-mono text-[11px] font-bold text-blue-600 dark:text-blue-400 shrink-0">${escapeHtml(l.time)}</span>
                            <span>${escapeHtml(l.text)}</span>
                        </div>
                    `).join('')}
                </div>
            `;
            modal.classList.remove('hidden');
        }

        function closeDieDetail() {
            const modal = document.getElementById('modal-die-detail');
            if (modal) modal.classList.add('hidden');
        }

        // Manajemen Operator: dropdown list, tambah, dan hapus operator
        function renderOperatorDropdown() {
            const selectEl = document.getElementById('op-dropdown');
            if (!selectEl) return;

            if (!Array.isArray(appState.operators) || appState.operators.length === 0) {
                selectEl.innerHTML = '<option value="">-- Belum ada operator --</option>';
                return;
            }

            selectEl.innerHTML = appState.operators
                .map((op) => {
                    const selected = op === appState.selectedOperator ? 'selected' : '';
                    return `<option value="${escapeHtml(op)}" ${selected}>${escapeHtml(op)}</option>`;
                })
                .join('');
        }

        function selectDropdownOperator(name) {
            appState.selectedOperator = name || '';
            saveState();
            renderOperatorTablet();
            if (name) {
                showToast(`Operator aktif: ${name}`);
            }
        }

        function deleteOperator(name) {
            if (!name) return;
            appState.operators = appState.operators.filter((op) => op !== name);
            if (appState.selectedOperator === name) {
                appState.selectedOperator = appState.operators[0] || '';
            }
            saveState();
            renderOperatorTablet();
            showToast(`Operator "${name}" dihapus dari daftar`);
        }

        function deleteSelectedOperator() {
            const selectEl = document.getElementById('op-dropdown');
            const targetName = selectEl?.value || appState.selectedOperator;
            if (!targetName) {
                showToast('Pilih nama operator terlebih dahulu');
                return;
            }
            deleteOperator(targetName);
        }

        function applyManualOperator() {
            const input = document.getElementById('op-manual-name');
            if (!input) return;
            const name = input.value.trim();
            if (!name) return;
            if (!appState.operators.includes(name)) {
                appState.operators.unshift(name);
            }
            appState.selectedOperator = name;
            input.value = '';
            saveState();
            renderOperatorTablet();
            showToast(`Operator aktif: ${name}`);
        }

        function handleOperatorInputKey(event) {
            if (event.key === 'Enter') {
                event.preventDefault();
                applyManualOperator();
            }
        }

        function selectQuickOperator(name) {
            appState.selectedOperator = name;
            saveState();
            renderOperatorTablet();
            showToast(`Operator aktif: ${name}`);
        }

        function renderKPI() {
            const total = appState.dies.length;
            const spotting = appState.dies.filter((d) => d.stage === 'Spotting').length;
            const trial = appState.dies.filter((d) => d.stage === 'Trial').length;
            const trialDies = appState.dies.filter((d) => d.stage === 'Trial' || d.stage === 'Completed');
            const avgAcc = trialDies.length > 0
                ? Math.round(trialDies.reduce((acc, d) => acc + (Number(d.accuracy) || 0), 0) / trialDies.length)
                : 0;

            const totalEl = document.getElementById('kpi-total-dies');
            const spottingEl = document.getElementById('kpi-spotting-count');
            const trialEl = document.getElementById('kpi-trial-count');
            const avgAccEl = document.getElementById('kpi-avg-accuracy');

            if (totalEl) totalEl.textContent = total;
            if (spottingEl) spottingEl.textContent = spotting;
            if (trialEl) trialEl.textContent = trial;
            if (avgAccEl) avgAccEl.textContent = `${avgAcc}%`;
        }

        function renderTVView() {
            const grid = document.getElementById('tv-machines-grid');
            const trialBoard = document.getElementById('tv-trial-board');
            const clockEl = document.getElementById('tv-live-clock');
            if (clockEl) {
                clockEl.textContent = new Date().toTimeString().slice(0, 8);
            }
            if (!grid || !trialBoard) return;

            grid.innerHTML = SPOTTING_MACHINES.map((machine) => {
                const list = appState.dies.filter((d) => d.spottingMachine === machine);
                const active = list.filter((d) => d.stage === 'Spotting');
                return `
                    <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                        <div class="flex items-center justify-between">
                            <h3 class="text-sm font-extrabold">${escapeHtml(machine)}</h3>
                            <span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-100 text-amber-800 dark:bg-amber-950 dark:text-amber-300">
                                ${active.length} Spotting Aktif
                            </span>
                        </div>
                        <div class="space-y-2">
                            ${list.length > 0 ? list.map((d) => `
                                <div onclick="openDieDetail('${escapeJsSingleQuote(d.id)}')" class="p-3 rounded-xl bg-slate-50 dark:bg-industrial-800/80 border border-slate-200/70 dark:border-slate-700/70 cursor-pointer hover:border-blue-500 transition">
                                    <div class="flex items-center justify-between text-xs">
                                        <span class="font-mono font-extrabold text-blue-600 dark:text-blue-400">${escapeHtml(d.code)}</span>
                                        <span class="font-mono font-bold">${formatDuration(d.elapsedSeconds)}</span>
                                    </div>
                                    <div class="text-xs font-bold mt-1">${escapeHtml(d.partName)}</div>
                                    <div class="flex items-center justify-between text-[11px] text-slate-500 dark:text-slate-400 mt-1.5">
                                        <span>${escapeHtml(d.stage)}${d.trialPhase ? ` (${escapeHtml(d.trialPhase)})` : ''} • Siklus #${d.spottingCycle}</span>
                                        <span class="font-semibold">${escapeHtml(d.pic)}</span>
                                    </div>
                                </div>
                            `).join('') : '<div class="text-xs text-slate-400 py-4 text-center">Belum ada die pada mesin ini</div>'}
                        </div>
                    </div>
                `;
            }).join('');

            const trialDies = appState.dies.filter((d) => d.stage === 'Trial' || d.stage === 'Completed');
            trialBoard.innerHTML = trialDies.length > 0 ? trialDies.map((d) => `
                <div onclick="openTrialModal('${escapeJsSingleQuote(d.id)}')" class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 cursor-pointer hover:border-purple-500 transition">
                    <div class="flex items-center justify-between text-xs">
                        <span class="font-mono font-extrabold">${escapeHtml(d.code)}</span>
                        <span class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-purple-100 text-purple-800 dark:bg-purple-950 dark:text-purple-300">${escapeHtml(d.trialPhase || 'T0')}</span>
                    </div>
                    <div class="text-xs font-bold mt-1 truncate">${escapeHtml(d.partName)}</div>
                    <div class="text-[11px] text-slate-500 dark:text-slate-400 mt-0.5">Homeline: ${escapeHtml(d.homelineMachine)}</div>
                    <div class="mt-3">
                        <div class="flex justify-between text-xs font-bold mb-1">
                            <span>Akurasi</span>
                            <span class="font-mono">${Number(d.accuracy) || 0}%</span>
                        </div>
                        <div class="w-full h-2 rounded-full bg-slate-200 dark:bg-slate-800 overflow-hidden">
                            <div class="h-full bg-purple-600 transition-all" style="width: ${Math.min(100, Math.max(0, Number(d.accuracy) || 0))}%"></div>
                        </div>
                    </div>
                </div>
            `).join('') : '';
        }

        function renderControlKanban() {
            const machineFilter = document.getElementById('control-stage-filter')?.value || 'ALL';
            const cols = {
                'Finishing 1': document.getElementById('col-f1'),
                'Spotting': document.getElementById('col-spotting'),
                'Finishing 2': document.getElementById('col-f2'),
                'Trial': document.getElementById('col-trial')
            };
            const counts = {
                'Finishing 1': document.getElementById('count-f1'),
                'Spotting': document.getElementById('count-spotting'),
                'Finishing 2': document.getElementById('count-f2'),
                'Trial': document.getElementById('count-trial')
            };

            Object.keys(cols).forEach((stage) => {
                const container = cols[stage];
                if (!container) return;
                const items = appState.dies.filter((d) => {
                    const matchStage = d.stage === stage || (stage === 'Trial' && d.stage === 'Completed');
                    const matchMachine = machineFilter === 'ALL' || d.spottingMachine === machineFilter;
                    return matchStage && matchMachine;
                });
                if (counts[stage]) counts[stage].textContent = items.length;

                container.innerHTML = items.length > 0 ? items.map((d) => {
                    const safeId = escapeJsSingleQuote(d.id);
                    let actionHtml = '';
                    if (d.stage === 'Finishing 1') {
                        actionHtml = `<button type="button" onclick="advanceFromFinishing1('${safeId}')" class="w-full py-1.5 rounded-lg text-[11px] font-bold bg-blue-600 hover:bg-blue-700 text-white cursor-pointer">Kirim ke ${escapeHtml(d.spottingMachine)} &rarr;</button>`;
                    } else if (d.stage === 'Spotting') {
                        actionHtml = `<button type="button" onclick="advanceFromSpotting('${safeId}')" class="w-full py-1.5 rounded-lg text-[11px] font-bold bg-amber-600 hover:bg-amber-700 text-white cursor-pointer">Selesai Spotting → Finishing 2</button>`;
                    } else if (d.stage === 'Finishing 2') {
                        actionHtml = `
                            <div class="grid grid-cols-2 gap-1.5">
                                <button type="button" onclick="decisionFromFinishing2('${safeId}', 're-spot')" class="py-1.5 rounded-lg text-[11px] font-bold bg-amber-100 text-amber-900 dark:bg-amber-950 dark:text-amber-300 cursor-pointer">Spotting Ulang</button>
                                <button type="button" onclick="decisionFromFinishing2('${safeId}', 'trial')" class="py-1.5 rounded-lg text-[11px] font-bold bg-purple-600 hover:bg-purple-700 text-white cursor-pointer">Siap Trial</button>
                            </div>
                        `;
                    } else {
                        actionHtml = `<button type="button" onclick="openTrialModal('${safeId}')" class="w-full py-1.5 rounded-lg text-[11px] font-bold bg-purple-600 hover:bg-purple-700 text-white cursor-pointer">Evaluasi Trial (${escapeHtml(d.trialPhase || 'T0')} • ${Number(d.accuracy) || 0}%)</button>`;
                    }

                    return `
                        <div class="p-3 rounded-xl bg-slate-50 dark:bg-industrial-800 border border-slate-200 dark:border-slate-700 space-y-2">
                            <div class="flex items-center justify-between">
                                <button type="button" onclick="openDieDetail('${safeId}')" class="font-mono text-xs font-extrabold text-blue-600 dark:text-blue-400 hover:underline cursor-pointer">${escapeHtml(d.code)}</button>
                                <span class="font-mono text-[11px] font-bold">${formatDuration(d.elapsedSeconds)}</span>
                            </div>
                            <div class="text-xs font-bold">${escapeHtml(d.partName)}</div>
                            <div class="text-[11px] text-slate-500 dark:text-slate-400">${escapeHtml(d.size)} • ${escapeHtml(d.spottingMachine)} • ${escapeHtml(d.homelineMachine)}</div>
                            <div class="flex items-center gap-1.5 pt-1">
                                <button type="button" onclick="setDieRunStatus('${safeId}', 'running')" class="flex-1 py-1 rounded-lg text-[11px] font-bold ${d.runStatus === 'running' ? 'bg-emerald-600 text-white' : 'bg-slate-200 dark:bg-slate-700'} cursor-pointer">Start</button>
                                <button type="button" onclick="setDieRunStatus('${safeId}', 'paused')" class="flex-1 py-1 rounded-lg text-[11px] font-bold ${d.runStatus === 'paused' ? 'bg-amber-500 text-white' : 'bg-slate-200 dark:bg-slate-700'} cursor-pointer">Pause</button>
                            </div>
                            ${actionHtml}
                        </div>
                    `;
                }).join('') : '<div class="text-xs text-slate-400 text-center py-8 border border-dashed border-slate-200 dark:border-slate-800 rounded-xl">Kosong</div>';
            });
        }

        function renderOperatorTablet() {
            const pillsBox = document.getElementById('op-quick-pills');
            const grid = document.getElementById('op-cards-grid');
            const activeLabel = document.getElementById('op-active-label');
            const machineFilter = document.getElementById('op-filter-machine')?.value || 'ALL';
            if (!pillsBox || !grid) return;

            renderOperatorDropdown();
            syncOperatorDatalist();

            if (activeLabel) {
                activeLabel.textContent = appState.selectedOperator || 'Belum Dipilih';
            }

            pillsBox.innerHTML = appState.operators.length > 0
                ? appState.operators.map((op) => {
                    const active = op === appState.selectedOperator;
                    const escapedJs = escapeJsSingleQuote(op);
                    return `
                        <div class="inline-flex items-center rounded-full text-xs font-bold overflow-hidden ${active ? 'bg-blue-600 text-white' : 'bg-slate-100 dark:bg-industrial-800 text-slate-700 dark:text-slate-300'}">
                            <button type="button" onclick="selectQuickOperator('${escapedJs}')" class="px-3 py-1 transition cursor-pointer hover:opacity-90">${escapeHtml(op)}</button>
                            <button type="button" onclick="deleteOperator('${escapedJs}')" title="Hapus ${escapeHtml(op)}" aria-label="Hapus ${escapeHtml(op)}" class="pr-2.5 pl-1 py-1 font-extrabold cursor-pointer ${active ? 'hover:text-rose-200' : 'hover:text-rose-600 dark:hover:text-rose-400'}">&times;</button>
                        </div>
                    `;
                }).join('')
                : '<span class="text-xs text-slate-400">Daftar operator kosong. Tambahkan nama baru di atas.</span>';

            const filtered = appState.dies.filter((d) => {
                if (machineFilter !== 'ALL' && d.spottingMachine !== machineFilter) return false;
                return true;
            });

            grid.innerHTML = filtered.map((d) => {
                const safeId = escapeJsSingleQuote(d.id);
                const otHours = calculateOvertimeHours(d.otStart, d.otEnd);
                const otBadge = d.otStart && d.otEnd ? `OT ${d.otStart}–${d.otEnd} (${otHours}j)` : 'Reguler Shift 1';
                return `
                    <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                        <div class="flex items-start justify-between gap-2">
                            <div>
                                <div class="font-mono text-xs font-extrabold text-blue-600 dark:text-blue-400">${escapeHtml(d.code)}</div>
                                <div class="text-sm font-extrabold">${escapeHtml(d.partName)}</div>
                            </div>
                            <span class="px-2.5 py-1 rounded-lg text-[11px] font-bold bg-slate-100 dark:bg-industrial-800">${escapeHtml(otBadge)}</span>
                        </div>

                        <div class="text-xs text-slate-500 dark:text-slate-400 flex flex-wrap gap-2">
                            <span>Tahap: <strong>${escapeHtml(d.stage)}${d.trialPhase ? ` (${escapeHtml(d.trialPhase)})` : ''}</strong></span>
                            <span>•</span>
                            <span>${escapeHtml(d.spottingMachine)}</span>
                            <span>•</span>
                            <span>PIC: <strong>${escapeHtml(d.pic)}</strong></span>
                        </div>

                        <div class="p-3 rounded-xl bg-slate-50 dark:bg-industrial-800 flex items-center justify-between">
                            <span class="text-xs font-bold">Timer</span>
                            <span class="font-mono text-lg font-extrabold">${formatDuration(d.elapsedSeconds)}</span>
                        </div>

                        <div class="grid grid-cols-2 gap-2">
                            <button type="button" onclick="setDieRunStatus('${safeId}', 'running')" class="py-2.5 rounded-xl text-xs font-extrabold bg-emerald-600 hover:bg-emerald-700 text-white cursor-pointer">Mulai / Start</button>
                            <button type="button" onclick="setDieRunStatus('${safeId}', 'paused')" class="py-2.5 rounded-xl text-xs font-extrabold bg-amber-500 hover:bg-amber-600 text-white cursor-pointer">Jeda / Pause</button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function renderMachinesFocusTab() {
            const grid = document.getElementById('machines-focus-grid');
            if (!grid) return;

            grid.innerHTML = SPOTTING_MACHINES.map((machine) => {
                const dies = appState.dies.filter((d) => d.spottingMachine === machine);
                const totalSec = dies.reduce((acc, d) => acc + (d.elapsedSeconds || 0), 0);
                return `
                    <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                        <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-800 pb-2.5">
                            <div>
                                <h3 class="text-sm font-extrabold">${escapeHtml(machine)}</h3>
                                <p class="text-[11px] text-slate-500">Total Akumulasi: <span class="font-mono font-bold">${formatDuration(totalSec)}</span></p>
                            </div>
                            <span class="px-2.5 py-1 rounded-full text-xs font-bold bg-blue-100 text-blue-700 dark:bg-blue-950 dark:text-blue-300">${dies.length} Die</span>
                        </div>
                        <div class="space-y-2">
                            ${dies.map((d) => `
                                <div class="p-3 rounded-xl bg-slate-50 dark:bg-industrial-800 flex items-center justify-between gap-2 text-xs">
                                    <div>
                                        <div class="font-mono font-bold">${escapeHtml(d.code)} — <span class="font-sans font-extrabold">${escapeHtml(d.partName)}</span></div>
                                        <div class="text-[11px] text-slate-500">${escapeHtml(d.stage)} • Siklus Spotting #${d.spottingCycle}</div>
                                    </div>
                                    <button type="button" onclick="openDieDetail('${escapeJsSingleQuote(d.id)}')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold bg-slate-200 dark:bg-slate-700 cursor-pointer">Detail</button>
                                </div>
                            `).join('') || '<div class="text-xs text-slate-400 py-4 text-center">Tidak ada die</div>'}
                        </div>
                    </div>
                `;
            }).join('');
        }

        function renderTrialTab() {
            const grid = document.getElementById('trial-cards-grid');
            const filter = document.getElementById('trial-phase-filter')?.value || 'ALL';
            if (!grid) return;

            const list = appState.dies.filter((d) => {
                const isTrial = d.stage === 'Trial' || d.stage === 'Completed' || Boolean(d.trialPhase);
                if (!isTrial) return false;
                if (filter !== 'ALL' && d.trialPhase !== filter) return false;
                return true;
            });

            grid.innerHTML = list.length > 0 ? list.map((d) => `
                <div class="p-4 rounded-2xl bg-white dark:bg-industrial-900 border border-slate-200 dark:border-slate-800 space-y-3">
                    <div class="flex items-center justify-between">
                        <span class="font-mono text-xs font-extrabold text-purple-600 dark:text-purple-400">${escapeHtml(d.code)}</span>
                        <span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-purple-100 text-purple-800 dark:bg-purple-950 dark:text-purple-300">${escapeHtml(d.trialPhase || 'T0')}</span>
                    </div>
                    <div>
                        <div class="text-sm font-extrabold">${escapeHtml(d.partName)}</div>
                        <div class="text-xs text-slate-500 dark:text-slate-400">Homeline: ${escapeHtml(d.homelineMachine)}</div>
                    </div>
                    <div>
                        <div class="flex justify-between text-xs font-bold mb-1">
                            <span>Akurasi Tercapai</span>
                            <span class="font-mono">${Number(d.accuracy) || 0}%</span>
                        </div>
                        <div class="w-full h-2.5 rounded-full bg-slate-200 dark:bg-slate-800 overflow-hidden">
                            <div class="h-full bg-purple-600" style="width: ${Math.min(100, Math.max(0, Number(d.accuracy) || 0))}%"></div>
                        </div>
                    </div>
                    <button type="button" onclick="openTrialModal('${escapeJsSingleQuote(d.id)}')" class="w-full py-2 rounded-xl text-xs font-bold bg-purple-600 hover:bg-purple-700 text-white cursor-pointer">
                        Input / Update Akurasi Trial
                    </button>
                </div>
            `).join('') : '<div class="col-span-full text-center text-xs text-slate-400 py-8">Belum ada data trial sesuai filter</div>';
        }

        function renderTrialMatrix() {
            const tbody = document.getElementById('trial-matrix-body');
            if (!tbody) return;

            tbody.innerHTML = appState.dies.map((d) => {
                const h = d.trialHistory || {};
                const cell = (phase) => h[phase]
                    ? `<span class="px-2 py-0.5 rounded-md font-mono font-bold bg-emerald-100 text-emerald-800 dark:bg-emerald-950 dark:text-emerald-300">${Number(h[phase].accuracy) || 0}%</span>`
                    : '<span class="text-slate-400">-</span>';
                return `
                    <tr>
                        <td class="py-2.5 px-3 font-mono font-bold">${escapeHtml(d.code)}</td>
                        <td class="py-2.5 px-3 font-semibold">${escapeHtml(d.partName)}</td>
                        <td class="py-2.5 px-3">${escapeHtml(d.homelineMachine)}</td>
                        <td class="py-2.5 px-3">${cell('T0')}</td>
                        <td class="py-2.5 px-3">${cell('T1')}</td>
                        <td class="py-2.5 px-3">${cell('T2')}</td>
                        <td class="py-2.5 px-3">${cell('T3')}</td>
                        <td class="py-2.5 px-3 font-mono font-bold">${d.loopCount}x</td>
                    </tr>
                `;
            }).join('');
        }

        function renderAnalytics() {
            const bars = document.getElementById('analytics-machine-bars');
            const list = document.getElementById('analytics-die-list');
            if (!bars || !list) return;

            const maxCount = Math.max(1, ...SPOTTING_MACHINES.map((m) => appState.dies.filter((d) => d.spottingMachine === m).length));
            bars.innerHTML = SPOTTING_MACHINES.map((m) => {
                const count = appState.dies.filter((d) => d.spottingMachine === m).length;
                const pct = Math.round((count / maxCount) * 100);
                return `
                    <div>
                        <div class="flex justify-between text-xs font-bold mb-1">
                            <span>${escapeHtml(m)}</span>
                            <span class="font-mono">${count} Die</span>
                        </div>
                        <div class="w-full h-2.5 rounded-full bg-slate-200 dark:bg-slate-800 overflow-hidden">
                            <div class="h-full bg-blue-600" style="width: ${pct}%"></div>
                        </div>
                    </div>
                `;
            }).join('');

            list.innerHTML = appState.dies.map((d) => `
                <div class="p-3 rounded-xl bg-slate-50 dark:bg-industrial-800 flex items-center justify-between text-xs">
                    <div>
                        <span class="font-mono font-bold">${escapeHtml(d.code)}</span> • <span>${escapeHtml(d.partName)}</span>
                        <div class="text-[11px] text-slate-500">${escapeHtml(d.stage)}${d.trialPhase ? ` (${escapeHtml(d.trialPhase)})` : ''} • Durasi ${formatDuration(d.elapsedSeconds)}</div>
                    </div>
                    <span class="font-mono font-extrabold text-blue-600 dark:text-blue-400">${Number(d.accuracy) || 0}%</span>
                </div>
            `).join('');
        }

        function exportToCSV() {
            const headers = ['Kode Die', 'Nama Part', 'Ukuran', 'Mesin Spotting', 'Mesin Trial Homeline', 'Tahap', 'Fase Trial', 'Akurasi (%)', 'Siklus Spotting', 'Loop', 'PIC', 'Overtime Mulai', 'Overtime Selesai', 'Jam OT'];
            const rows = appState.dies.map((d) => [
                d.code,
                d.partName,
                d.size,
                d.spottingMachine,
                d.homelineMachine,
                d.stage,
                d.trialPhase || '-',
                d.accuracy,
                d.spottingCycle,
                d.loopCount,
                d.pic,
                d.otStart || '-',
                d.otEnd || '-',
                calculateOvertimeHours(d.otStart, d.otEnd)
            ]);
            const csv = [headers, ...rows].map((r) => r.map((v) => `"${String(v).replace(/"/g, '""')}"`).join(',')).join('\n');
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'assembly_tool_making_report.csv';
            a.click();
            URL.revokeObjectURL(url);
            showToast('Laporan CSV berhasil diunduh');
        }

        function renderAllViews() {
            renderKPI();
            renderTVView();
            renderControlKanban();
            renderOperatorTablet();
            renderMachinesFocusTab();
            renderTrialTab();
            renderTrialMatrix();
            renderAnalytics();
        }

        // Loop timer real-time untuk proyek die yang berstatus running
        function startLiveTick() {
            setInterval(() => {
                const now = Date.now();
                let changed = false;
                appState.dies.forEach((d) => {
                    if (d.runStatus === 'running') {
                        const delta = Math.max(1, Math.floor((now - (d.lastTick || now)) / 1000));
                        d.elapsedSeconds = (d.elapsedSeconds || 0) + delta;
                        d.lastTick = now;
                        changed = true;
                    } else {
                        d.lastTick = now;
                    }
                });
                if (changed) {
                    renderKPI();
                    if (appState.activeTab === 'tv') renderTVView();
                    if (appState.activeTab === 'control') renderControlKanban();
                    if (appState.activeTab === 'operator') renderOperatorTablet();
                    if (appState.activeTab === 'machines') renderMachinesFocusTab();
                } else if (appState.activeTab === 'tv') {
                    const clockEl = document.getElementById('tv-live-clock');
                    if (clockEl) clockEl.textContent = new Date().toTimeString().slice(0, 8);
                }
            }, 1000);
        }

        function initApp() {
            try {
                const savedTheme = localStorage.getItem('atm_mes_theme');
                if (savedTheme === 'dark') {
                    document.documentElement.classList.add('dark');
                }
            } catch (_) {}

            loadState();
            switchTab(appState.activeTab || 'tv');
            startLiveTick();
        }

        // Jalankan aplikasi saat halaman siap
        window.addEventListener('DOMContentLoaded', initApp);
    </script>
</body>
</html>
