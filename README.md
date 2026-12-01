<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GeoDraft Studio | Jasa Profesional AutoCAD & Pemetaan QGIS</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            navy: {
              950: '#060B19',
              900: '#0B132B',
              800: '#1C2541',
              700: '#2A365B',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Pola grid blueprint halus untuk nuansa teknik/engineering */
    .bg-blueprint {
      background-color: #060B19;
      background-image: 
        linear-gradient(to right, rgba(6, 182, 212, 0.06) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(6, 182, 212, 0.06) 1px, transparent 1px),
        linear-gradient(to right, rgba(16, 185, 129, 0.03) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(16, 185, 129, 0.03) 1px, transparent 1px);
      background-size: 64px 64px, 64px 64px, 16px 16px, 16px 16px;
    }

    .glass-card {
      background: rgba(28, 37, 65, 0.45);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    .glass-card:hover {
      border-color: rgba(6, 182, 212, 0.4);
      box-shadow: 0 10px 30px -10px rgba(6, 182, 212, 0.15);
    }

    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #060B19;
    }
    ::-webkit-scrollbar-thumb {
      background: #1C2541;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #06b6d4;
    }
  </style>
</head>
<body class="bg-blueprint text-slate-200 font-sans antialiased selection:bg-cyan-500 selection:text-navy-950 overflow-x-hidden">

  <!-- Toast Notification (Pengganti alert) -->
  <div id="toast-notification" class="fixed bottom-5 right-5 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
    <div class="bg-slate-900 border border-cyan-500/50 text-slate-100 px-5 py-3.5 rounded-xl shadow-2xl flex items-center gap-3">
      <span id="toast-icon" class="text-cyan-400">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
      </span>
      <p id="toast-message" class="text-sm font-medium">Pesan notifikasi</p>
    </div>
  </div>

  <!-- Navbar -->
  <header class="fixed top-0 left-0 right-0 z-40 bg-navy-950/80 backdrop-blur-md border-b border-slate-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 md:h-20">
        <!-- Brand Logo -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-500 to-emerald-500 p-0.5 shadow-lg shadow-cyan-500/20 group-hover:scale-105 transition-transform">
            <div class="w-full h-full bg-navy-950 rounded-[10px] flex items-center justify-center">
              <svg class="w-6 h-6 text-cyan-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7"></path>
              </svg>
            </div>
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight text-white block leading-none">GeoDraft<span class="text-cyan-400">.Studio</span></span>
            <span class="font-mono text-[10px] text-emerald-400 tracking-widest uppercase">CAD &amp; GIS Engineering</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-300">
          <a href="#layanan" class="hover:text-cyan-400 transition-colors">Layanan</a>
          <a href="#portofolio" class="hover:text-cyan-400 transition-colors">Portofolio</a>
          <a href="#alur-kerja" class="hover:text-cyan-400 transition-colors">Alur Kerja</a>
          <a href="#paket-harga" class="hover:text-cyan-400 transition-colors">Estimasi Harga</a>
        </nav>

        <!-- CTA Desktop & Mobile Toggle -->
        <div class="flex items-center gap-3">
          <a href="#kalkulator" class="hidden sm:inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 hover:from-cyan-400 hover:to-emerald-400 text-navy-950 font-semibold text-sm shadow-lg shadow-cyan-500/20 transition-all">
            <span>Hitung Estimasi</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>
          </a>
          <button id="mobile-menu-btn" aria-label="Buka Menu" class="md:hidden p-2.5 rounded-xl bg-slate-800/80 text-slate-200 hover:text-cyan-400 border border-slate-700">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Navigation Dropdown -->
    <div id="mobile-menu" class="hidden md:hidden bg-navy-900 border-b border-slate-800 px-4 pt-2 pb-5 space-y-2">
      <a href="#layanan" class="mobile-link block px-4 py-2.5 rounded-lg text-slate-300 hover:bg-slate-800 hover:text-cyan-400 font-medium">Layanan Utama</a>
      <a href="#portofolio" class="mobile-link block px-4 py-2.5 rounded-lg text-slate-300 hover:bg-slate-800 hover:text-cyan-400 font-medium">Galeri Portofolio</a>
      <a href="#alur-kerja" class="mobile-link block px-4 py-2.5 rounded-lg text-slate-300 hover:bg-slate-800 hover:text-cyan-400 font-medium">Alur Kerja</a>
      <a href="#paket-harga" class="mobile-link block px-4 py-2.5 rounded-lg text-slate-300 hover:bg-slate-800 hover:text-cyan-400 font-medium">Paket &amp; Harga</a>
      <a href="#kalkulator" class="mobile-link block px-4 py-3 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 text-navy-950 font-bold text-center mt-2">Konsultasi &amp; Estimasi Proyek</a>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="relative pt-28 pb-20 md:pt-36 md:pb-28 overflow-hidden">
    <!-- Decorative Glow -->
    <div class="absolute top-20 left-1/4 w-96 h-96 bg-cyan-500/10 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute bottom-10 right-1/4 w-96 h-96 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
      <div class="grid lg:grid-cols-12 gap-12 items-center">
        <!-- Left Content -->
        <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-900/90 border border-cyan-500/30 text-cyan-400 text-xs font-mono">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            <span>PRESISI MILIMETER • STANDAR SNI &amp; GEOSPASIAL</span>
          </div>

          <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold text-white tracking-tight leading-[1.15]">
            Solusi Drafting <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-emerald-400">AutoCAD</span> &amp; Pemetaan <span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-400 to-cyan-400">QGIS</span> Profesional
          </h1>

          <p class="text-slate-300 text-base sm:text-lg max-w-2xl mx-auto lg:mx-0 leading-relaxed">
            Wujudkan gambar kerja konstruksi (DED &amp; Shop Drawing), digitasi raster ke DWG, hingga analisis spasial SIG, ekstraksi kontur DEM, dan layout peta tematik berstandar industri dengan akurasi tinggi dan pengerjaan tepat waktu.
          </p>

          <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
            <a href="#kalkulator" class="w-full sm:w-auto px-7 py-4 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 hover:from-cyan-400 hover:to-emerald-400 text-navy-950 font-bold text-base shadow-xl shadow-cyan-500/20 flex items-center justify-center gap-2 transition-all transform hover:-translate-y-0.5">
              <span>Konsultasi &amp; Pesan Jasa</span>
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path></svg>
            </a>
            <a href="#portofolio" class="w-full sm:w-auto px-7 py-4 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white font-semibold text-base border border-slate-700 hover:border-cyan-500/50 flex items-center justify-center gap-2 transition-all">
              <span>Lihat Portofolio</span>
              <svg class="w-5 h-5 text-cyan-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
            </a>
          </div>

          <!-- Technical Metrics -->
          <div class="grid grid-cols-3 gap-4 pt-6 border-t border-slate-800/80 max-w-lg mx-auto lg:mx-0">
            <div>
              <p class="text-2xl sm:text-3xl font-extrabold text-white font-mono">150+</p>
              <p class="text-xs text-slate-400 mt-1">Proyek Selesai</p>
            </div>
            <div>
              <p class="text-2xl sm:text-3xl font-extrabold text-cyan-400 font-mono">0.01<span class="text-sm">mm</span></p>
              <p class="text-xs text-slate-400 mt-1">Toleransi CAD</p>
            </div>
            <div>
              <p class="text-2xl sm:text-3xl font-extrabold text-emerald-400 font-mono">24<span class="text-sm">Jam</span></p>
              <p class="text-xs text-slate-400 mt-1">Opsi Express</p>
            </div>
          </div>
        </div>

        <!-- Right Blueprint Visual Mockup -->
        <div class="lg:col-span-5">
          <div class="glass-card rounded-2xl p-4 sm:p-5 relative shadow-2xl">
            <!-- Header Window -->
            <div class="flex items-center justify-between pb-3 mb-3 border-b border-slate-700/70">
              <div class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-full bg-rose-500/80"></span>
                <span class="w-3 h-3 rounded-full bg-amber-500/80"></span>
                <span class="w-3 h-3 rounded-full bg-emerald-500/80"></span>
                <span class="ml-2 font-mono text-xs text-slate-400">SITE_PLAN_&_TOPOGRAPHY_V2.DWG</span>
              </div>
              <span class="font-mono text-[11px] px-2 py-0.5 rounded bg-cyan-500/10 text-cyan-400 border border-cyan-500/30">UTM 50S</span>
            </div>

            <!-- Interactive SVG Blueprint Schematic -->
            <div class="relative rounded-xl bg-navy-950 border border-slate-800 overflow-hidden aspect-[4/3] flex items-center justify-center p-4">
              <svg viewBox="0 0 400 300" class="w-full h-full">
                <!-- Grid Lines -->
                <defs>
                  <pattern id="smallGrid" width="20" height="20" patternUnits="userSpaceOnUse">
                    <path d="M 20 0 L 0 0 0 20" fill="none" stroke="#1e293b" stroke-width="0.6"/>
                  </pattern>
                </defs>
                <rect width="400" height="300" fill="url(#smallGrid)" />

                <!-- Contour Lines (QGIS DEM representation) -->
                <path d="M 20 240 Q 110 190 180 230 T 370 210" fill="none" stroke="#10b981" stroke-width="1.2" stroke-dasharray="4 3" opacity="0.7"/>
                <path d="M 30 265 Q 130 215 210 250 T 380 240" fill="none" stroke="#10b981" stroke-width="1.2" opacity="0.85"/>
                <path d="M 10 285 Q 140 245 230 275 T 390 265" fill="none" stroke="#10b981" stroke-width="1" opacity="0.5"/>
                <text x="295" y="205" fill="#10b981" font-family="monospace" font-size="8">ELV +42.50m</text>
                <text x="305" y="234" fill="#10b981" font-family="monospace" font-size="8">ELV +40.00m</text>

                <!-- Structural Building Footprint (AutoCAD representation) -->
                <rect x="75" y="55" width="220" height="115" fill="rgba(6, 182, 212, 0.08)" stroke="#06b6d4" stroke-width="2"/>
                <rect x="85" y="65" width="95" height="95" fill="none" stroke="#38bdf8" stroke-width="1"/>
                <rect x="190" y="65" width="95" height="50" fill="none" stroke="#38bdf8" stroke-width="1"/>
                <rect x="190" y="122" width="95" height="38" fill="none" stroke="#38bdf8" stroke-width="1"/>

                <!-- Structural Columns -->
                <rect x="72" y="52" width="6" height="6" fill="#06b6d4"/>
                <rect x="182" y="52" width="6" height="6" fill="#06b6d4"/>
                <rect x="292" y="52" width="6" height="6" fill="#06b6d4"/>
                <rect x="72" y="167" width="6" height="6" fill="#06b6d4"/>
                <rect x="182" y="167" width="6" height="6" fill="#06b6d4"/>
                <rect x="292" y="167" width="6" height="6" fill="#06b6d4"/>

                <!-- Dimension Lines -->
                <line x1="75" y1="35" x2="295" y2="35" stroke="#94a3b8" stroke-width="1"/>
                <line x1="75" y1="30" x2="75" y2="45" stroke="#94a3b8" stroke-width="1"/>
                <line x1="295" y1="30" x2="295" y2="45" stroke="#94a3b8" stroke-width="1"/>
                <rect x="155" y="27" width="60" height="14" fill="#060B19"/>
                <text x="185" y="37" fill="#e2e8f0" font-family="monospace" font-size="9" text-anchor="middle">22,000 mm</text>

                <!-- Vertical Dimension -->
                <line x1="52" y1="55" x2="52" y2="170" stroke="#94a3b8" stroke-width="1"/>
                <line x1="47" y1="55" x2="62" y2="55" stroke="#94a3b8" stroke-width="1"/>
                <line x1="47" y1="170" x2="62" y2="170" stroke="#94a3b8" stroke-width="1"/>
                <text x="44" y="115" fill="#e2e8f0" font-family="monospace" font-size="9" text-anchor="middle" transform="rotate(-90 44 115)">11,500 mm</text>

                <!-- North Arrow & Coordinate Marker -->
                <g transform="translate(350, 42)">
                  <circle cx="0" cy="0" r="16" fill="none" stroke="#475569" stroke-width="1"/>
                  <polygon points="0,-12 4,4 0,0 -4,4" fill="#06b6d4"/>
                  <text x="0" y="-19" fill="#06b6d4" font-family="monospace" font-size="9" text-anchor="middle">N</text>
                </g>
              </svg>

              <!-- Floating Coordinate Badge -->
              <div class="absolute bottom-3 left-3 bg-navy-900/90 border border-slate-700 px-3 py-1.5 rounded-lg font-mono text-[11px] text-slate-300">
                X: 517420.84 | Y: 9944120.12 | Z: +41.2m
              </div>
            </div>

            <!-- Footer Status Bar -->
            <div class="mt-3 flex flex-wrap items-center justify-between gap-2 text-xs font-mono text-slate-400">
              <span class="flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-cyan-400"></span> DWG / DXF / PDF</span>
              <span class="flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-emerald-400"></span> SHP / GeoTIFF / QGZ</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Layanan Utama Section -->
  <section id="layanan" class="py-20 bg-navy-900/60 border-y border-slate-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <span class="font-mono text-xs uppercase tracking-widest text-cyan-400 bg-cyan-500/10 border border-cyan-500/20 px-3 py-1 rounded-full">Spesialisasi Teknis</span>
        <h2 class="text-3xl sm:text-4xl font-bold text-white mt-4">Layanan Utama AutoCAD &amp; QGIS</h2>
        <p class="text-slate-400 mt-3 text-base">Kami menggabungkan ketelitian gambar teknik rekayasa sipil-arsitektur dengan kecerdasan analisis geospasial untuk mendukung keputusan proyek Anda.</p>
      </div>

      <div class="grid lg:grid-cols-2 gap-8">
        <!-- Card 1: AutoCAD Engineering -->
        <div class="glass-card rounded-2xl p-6 sm:p-8 transition-all duration-300 relative overflow-hidden group">
          <div class="absolute top-0 right-0 w-32 h-32 bg-cyan-500/10 rounded-bl-full -mr-6 -mt-6 transition-transform group-hover:scale-110"></div>
          
          <div class="flex items-center gap-4 mb-6">
            <div class="w-14 h-14 rounded-2xl bg-cyan-500/15 border border-cyan-500/30 flex items-center justify-center text-cyan-400 shrink-0">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"></path>
              </svg>
            </div>
            <div>
              <span class="font-mono text-xs text-cyan-400 uppercase tracking-wider">2D/3D CAD Drafting</span>
              <h3 class="text-2xl font-bold text-white">Jasa Drafting AutoCAD</h3>
            </div>
          </div>

          <p class="text-slate-300 text-sm leading-relaxed mb-6">
            Penyusunan gambar teknik terstruktur dengan manajemen layer rapi, standar notasi dimensi SNI/ISO, siap cetak maupun siap eksekusi lapangan.
          </p>

          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-navy-950/70 border border-slate-800">
              <h4 class="font-semibold text-white text-sm flex items-center gap-2">
                <span class="text-cyan-400 font-mono">01.</span> Gambar Kerja Arsitektur &amp; Sipil (DED)
              </h4>
              <p class="text-xs text-slate-400 mt-1">Denah layout, tampak, potongan melintang/memanjang, rencana pondasi, struktur beton/baja, hingga detail penulangan.</p>
            </div>

            <div class="p-4 rounded-xl bg-navy-950/70 border border-slate-800">
              <h4 class="font-semibold text-white text-sm flex items-center gap-2">
                <span class="text-cyan-400 font-mono">02.</span> Shop Drawing &amp; As-Built Drawing
              </h4>
              <p class="text-xs text-slate-400 mt-1">Gambar kerja detail pelaksanaan kontraktor di lapangan serta gambar rekaman akhir terbangun sesuai kondisi aktual proyek.</p>
            </div>

            <div class="p-4 rounded-xl bg-navy-950/70 border border-slate-800">
              <h4 class="font-semibold text-white text-sm flex items-center gap-2">
                <span class="text-cyan-400 font-mono">03.</span> Digitasi Raster / PDF / Sketsa ke DWG
              </h4>
              <p class="text-xs text-slate-400 mt-1">Konversi gambar hasil scan biru (blueprint), file PDF, atau sketsa tangan menjadi file vektor CAD (.DWG/.DXF) berskala akurat.</p>
            </div>

            <div class="p-4 rounded-xl bg-navy-950/70 border border-slate-800">
              <h4 class="font-semibold text-white text-sm flex items-center gap-2">
                <span class="text-cyan-400 font-mono">04.</span> Site Plan Kawasan &amp; MEP Dasar
              </h4>
              <p class="text-xs text-slate-400 mt-1">Perencanaan tapak perumahan/industri, jalur drainase, jaringan jalan, serta skematik instalasi mekanikal, elektrikal, dan plumbing.</p>
            </div>
          </div>

          <div class="mt-6 pt-5 border-t border-slate-800 flex items-center justify-between">
            <span class="font-mono text-xs text-slate-400">Output: .DWG, .DXF, .PDF (A1/A3)</span>
            <button onclick="selectServiceAndScroll('AutoCAD - Gambar Kerja DED')" class="text-sm font-semibold text-cyan-400 hover:text-cyan-300 flex items-center gap-1">
              <span>Pesan Layanan Ini</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path></svg>
            </button>
          </div>
        </div>

        <!-- Card 2: QGIS Geospatial -->
        <div class="glass-card rounded-2xl p-6 sm:p-8 transition-all duration-300 relative overflow-hidden group">
          <div class="absolute top-0 right-0 w-32 h-32 bg-emerald-500/10 rounded-bl-full -mr-6 -mt-6 transition-transform group-hover:scale-110"></div>
          
          <div class="flex items-center gap-4 mb-6">
            <div class="w-14 h-14 rounded-2xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400 shrink-0">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
              </svg>
            </div>
            <div>
              <span class="font-mono text-xs text-emerald-400 uppercase tracking-wider">GIS &amp; Spatial Analysis</span>
              <h3 class="text-2xl font-bold text-white">Jasa Pemetaan QGIS</h3>
            </div>
          </div>

          <p class="text-slate-300 text-sm leading-relaxed mb-6">
            Pengolahan data geospasial, georeferencing citra satelit/drone, pemodelan elevasi digital, serta penyajian peta kartografi informatif sesuai kaidah BIG.
          </p>

          <div class="space-y-4">
            <div class="p-4 rounded-xl bg-navy-950/70 border border-slate-800">
              <h4 class="font-semibold text-white text-sm flex items-center gap-2">
                <span class="text-emerald-400 font-mono">01.</span> Pemetaan SIG &amp; Digitasi Citra Satelit
              </h4>
              <p class="text-xs text-slate-400 mt-1">Georeferencing, digitasi persil lahan, batas administrasi, jaringan jalan, sungai, serta manajemen database atribut Shapefile (.SHP).</p>
            </div>

            <div class="p-4 rounded-xl bg-navy-950/70 border border-slate-800">
              <h4 class="font-semibold text-white text-sm flex items-center gap-2">
                <span class="text-emerald-400 font-mono">02.</span> Analisis Spasial &amp; Kesesuaian Lahan
              </h4>
              <p class="text-xs text-slate-400 mt-1">Overlay multi-kriteria (skoring), analisis buffer, analisis jaringan, pemetaan tutupan lahan (land use), dan zona rawan bencana.</p>
            </div>

            <div class="p-4 rounded-xl bg-navy-950/70 border border-slate-800">
              <h4 class="font-semibold text-white text-sm flex items-center gap-2">
                <span class="text-emerald-400 font-mono">03.</span> Pengolahan DEM, Kontur &amp; Kemiringan Lereng
              </h4>
              <p class="text-xs text-slate-400 mt-1">Ekstraksi garis kontur dari DEMNAS/SRTM/Drone Lidar, pembuatan peta kelerengan (slope), hillshade, dan analisis DAS (watershed).</p>
            </div>

            <div class="p-4 rounded-xl bg-navy-950/70 border border-slate-800">
              <h4 class="font-semibold text-white text-sm flex items-center gap-2">
                <span class="text-emerald-400 font-mono">04.</span> Layout Peta Tematik Profesional
              </h4>
              <p class="text-xs text-slate-400 mt-1">Desain layout peta lengkap dengan grid koordinat UTM/Geografis, inset lokasi, legenda presisi, dan skala grafis resolusi tinggi.</p>
            </div>
          </div>

          <div class="mt-6 pt-5 border-t border-slate-800 flex items-center justify-between">
            <span class="font-mono text-xs text-slate-400">Output: .SHP, .GeoJSON, .TIFF, .PDF</span>
            <button onclick="selectServiceAndScroll('QGIS - Peta Tematik & Analisis Spasial')" class="text-sm font-semibold text-emerald-400 hover:text-emerald-300 flex items-center gap-1">
              <span>Pesan Layanan Ini</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path></svg>
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Galeri Portofolio Interaktif -->
  <section id="portofolio" class="py-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
        <div>
          <span class="font-mono text-xs uppercase tracking-widest text-emerald-400 bg-emerald-500/10 border border-emerald-500/20 px-3 py-1 rounded-full">Studi Kasus &amp; Hasil Kerja</span>
          <h2 class="text-3xl sm:text-4xl font-bold text-white mt-4">Portofolio Proyek Terpilih</h2>
          <p class="text-slate-400 mt-2 max-w-xl text-sm sm:text-base">Eksplorasi contoh output gambar teknik AutoCAD dan pemetaan geospasial QGIS yang telah kami selesaikan.</p>
        </div>

        <!-- Filter Buttons -->
        <div class="inline-flex p-1.5 rounded-xl bg-navy-900 border border-slate-800 self-start md:self-auto" role="tablist">
          <button data-filter="all" class="filter-btn active px-4 py-2 rounded-lg text-sm font-semibold bg-cyan-500 text-navy-950 transition-all">
            Semua (6)
          </button>
          <button data-filter="autocad" class="filter-btn px-4 py-2 rounded-lg text-sm font-semibold text-slate-300 hover:text-white transition-all">
            AutoCAD (3)
          </button>
          <button data-filter="qgis" class="filter-btn px-4 py-2 rounded-lg text-sm font-semibold text-slate-300 hover:text-white transition-all">
            QGIS (3)
          </button>
        </div>
      </div>

      <!-- Portfolio Grid -->
      <div id="portfolio-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Items rendered by JavaScript for clean filtering & modal detail -->
      </div>
    </div>
  </section>

  <!-- Keunggulan & Alur Kerja -->
  <section id="alur-kerja" class="py-20 bg-navy-900/60 border-y border-slate-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Keunggulan -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6 mb-20">
        <div class="p-6 rounded-2xl bg-navy-950/80 border border-slate-800">
          <div class="w-11 h-11 rounded-xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center mb-4">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
          </div>
          <h3 class="text-white font-bold text-lg">Akurasi Tinggi</h3>
          <p class="text-slate-400 text-sm mt-2">Skala presisi, manajemen layer terstandar, dan sistem koordinat proyeksi (UTM/WGS84) yang tervalidasi.</p>
        </div>

        <div class="p-6 rounded-2xl bg-navy-950/80 border border-slate-800">
          <div class="w-11 h-11 rounded-xl bg-emerald-500/10 text-emerald-400 flex items-center justify-center mb-4">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
          </div>
          <h3 class="text-white font-bold text-lg">Tepat Waktu</h3>
          <p class="text-slate-400 text-sm mt-2">Komitmen timeline jelas untuk mengejar deadline tender proyek, sidang akademik, maupun laporan instansi.</p>
        </div>

        <div class="p-6 rounded-2xl bg-navy-950/80 border border-slate-800">
          <div class="w-11 h-11 rounded-xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center mb-4">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path></svg>
          </div>
          <h3 class="text-white font-bold text-lg">Gratis Revisi Minor</h3>
          <p class="text-slate-400 text-sm mt-2">Setiap paket pengerjaan dilengkapi kuota revisi untuk memastikan hasil akhir 100% sesuai ekspektasi Anda.</p>
        </div>

        <div class="p-6 rounded-2xl bg-navy-950/80 border border-slate-800">
          <div class="w-11 h-11 rounded-xl bg-emerald-500/10 text-emerald-400 flex items-center justify-center mb-4">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path></svg>
          </div>
          <h3 class="text-white font-bold text-lg">Kerahasiaan Data</h3>
          <p class="text-slate-400 text-sm mt-2">Dokumen teknis, koordinat lahan, dan master file proyek klien dijaga kerahasiaannya secara profesional.</p>
        </div>
      </div>

      <!-- Alur Kerja -->
      <div class="text-center max-w-2xl mx-auto mb-12">
        <span class="font-mono text-xs uppercase tracking-widest text-cyan-400">Workflow Sistematis</span>
        <h2 class="text-2xl sm:text-3xl font-bold text-white mt-2">4 Langkah Mudah Pemesanan</h2>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <div class="relative p-6 rounded-2xl glass-card">
          <span class="font-mono text-3xl font-extrabold text-cyan-500/30">01</span>
          <h4 class="text-white font-bold mt-2">Kirim Brief &amp; Data</h4>
          <p class="text-slate-400 text-sm mt-1">Kirimkan sketsa, PDF, koordinat CSV/GPX, atau rincian kebutuhan peta/gambar via WhatsApp.</p>
        </div>
        <div class="relative p-6 rounded-2xl glass-card">
          <span class="font-mono text-3xl font-extrabold text-cyan-500/30">02</span>
          <h4 class="text-white font-bold mt-2">Penawaran &amp; Timeline</h4>
          <p class="text-slate-400 text-sm mt-1">Kami menganalisis tingkat kerumitan dan mengirimkan rincian biaya serta estimasi waktu selesai.</p>
        </div>
        <div class="relative p-6 rounded-2xl glass-card">
          <span class="font-mono text-3xl font-extrabold text-emerald-500/30">03</span>
          <h4 class="text-white font-bold mt-2">Proses Drafting / SIG</h4>
          <p class="text-slate-400 text-sm mt-1">Pengerjaan dimulai dengan update progres berkala (preview PDF/PNG) untuk pengecekan awal.</p>
        </div>
        <div class="relative p-6 rounded-2xl glass-card">
          <span class="font-mono text-3xl font-extrabold text-emerald-500/30">04</span>
          <h4 class="text-white font-bold mt-2">Revisi &amp; Serah File Master</h4>
          <p class="text-slate-400 text-sm mt-1">Setelah finalisasi, seluruh file sumber (.DWG, .SHP, .QGZ) dan PDF siap cetak dikirimkan lengkap.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Paket & Estimasi Harga -->
  <section id="paket-harga" class="py-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-14">
        <span class="font-mono text-xs uppercase tracking-widest text-emerald-400 bg-emerald-500/10 border border-emerald-500/20 px-3 py-1 rounded-full">Transparansi Biaya</span>
        <h2 class="text-3xl sm:text-4xl font-bold text-white mt-4">Paket Layanan &amp; Estimasi Harga</h2>
        <p class="text-slate-400 mt-3 text-sm sm:text-base">Harga fleksibel menyesuaikan luas area, jumlah lembar kerja, serta tingkat detail teknis proyek Anda.</p>
      </div>

      <div class="grid md:grid-cols-3 gap-8 items-stretch">
        <!-- Paket 1 -->
        <div class="glass-card rounded-2xl p-6 sm:p-8 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between">
              <span class="font-mono text-xs text-cyan-400 uppercase font-semibold">Paket Basic / Satuan</span>
              <span class="text-xs px-2.5 py-1 rounded-full bg-slate-800 text-slate-300">Cepat</span>
            </div>
            <h3 class="text-xl font-bold text-white mt-3">Redraw CAD / Peta Tunggal</h3>
            <div class="mt-4 flex items-baseline gap-1">
              <span class="text-sm text-slate-400">Mulai</span>
              <span class="text-3xl font-extrabold text-white font-mono">Rp 150.000</span>
              <span class="text-xs text-slate-400">/ lembar atau peta</span>
            </div>
            <p class="text-slate-400 text-sm mt-3">Cocok untuk tugas akhir, digitasi sketsa sederhana, atau pembuatan 1 layout peta tematik dasar.</p>

            <ul class="mt-6 space-y-3 text-sm text-slate-300">
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-cyan-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Digitasi PDF/Sketsa ke AutoCAD DWG (1-2 lembar)</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-cyan-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Atau 1 Layout Peta Tematik QGIS (Administrasi/Lokasi)</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-cyan-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>File Master (.DWG / .SHP) + PDF Siap Cetak</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-cyan-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Gratis 2x Revisi Minor</span>
              </li>
            </ul>
          </div>

          <button onclick="applyPackage('Paket Basic / Satuan')" class="mt-8 w-full py-3 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-sm border border-slate-700 transition-colors">
            Pilih Paket Basic
          </button>
        </div>

        <!-- Paket 2 (Featured) -->
        <div class="rounded-2xl p-6 sm:p-8 bg-gradient-to-b from-navy-800 to-navy-950 border-2 border-cyan-500/70 shadow-2xl shadow-cyan-500/10 flex flex-col justify-between relative">
          <div class="absolute -top-3.5 left-1/2 -translate-x-1/2 px-3.5 py-1 rounded-full bg-gradient-to-r from-cyan-500 to-emerald-500 text-navy-950 font-bold text-xs uppercase tracking-wider">
            Paling Diminati
          </div>

          <div>
            <div class="flex items-center justify-between">
              <span class="font-mono text-xs text-emerald-400 uppercase font-semibold">Paket Profesional</span>
              <span class="text-xs px-2.5 py-1 rounded-full bg-cyan-500/15 text-cyan-300 border border-cyan-500/30">Best Value</span>
            </div>
            <h3 class="text-xl font-bold text-white mt-3">DED Lengkap / Analisis Spasial</h3>
            <div class="mt-4 flex items-baseline gap-1">
              <span class="text-sm text-slate-400">Mulai</span>
              <span class="text-3xl font-extrabold text-white font-mono">Rp 750.000</span>
              <span class="text-xs text-slate-400">/ paket proyek</span>
            </div>
            <p class="text-slate-300 text-sm mt-3">Ideal untuk konsultan perencana, kontraktor, survei lahan, maupun penyusunan dokumen teknis komprehensif.</p>

            <ul class="mt-6 space-y-3 text-sm text-slate-200">
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Paket Gambar DED / Shop Drawing (5–15 lembar terstruktur)</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Atau Paket QGIS: DEM, Kontur, Slope &amp; 3-5 Peta Tematik</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Integrasi Data CAD ke GIS (DWG &harr; SHP)</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Etiket / Kop Gambar Custom Perusahaan Anda</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Gratis 4x Revisi &amp; Konsultasi Prioritas</span>
              </li>
            </ul>
          </div>

          <button onclick="applyPackage('Paket Profesional (DED / Analisis Spasial)')" class="mt-8 w-full py-3.5 px-4 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 hover:from-cyan-400 hover:to-emerald-400 text-navy-950 font-bold text-sm shadow-lg shadow-cyan-500/20 transition-all">
            Pilih Paket Profesional
          </button>
        </div>

        <!-- Paket 3 -->
        <div class="glass-card rounded-2xl p-6 sm:p-8 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between">
              <span class="font-mono text-xs text-emerald-400 uppercase font-semibold">Custom / Korporat</span>
              <span class="text-xs px-2.5 py-1 rounded-full bg-slate-800 text-slate-300">Skala Besar</span>
            </div>
            <h3 class="text-xl font-bold text-white mt-3">Proyek Kawasan &amp; Tender</h3>
            <div class="mt-4 flex items-baseline gap-1">
              <span class="text-3xl font-extrabold text-white font-mono">Custom</span>
              <span class="text-xs text-slate-400">/ sesuai RAB &amp; volume</span>
            </div>
            <p class="text-slate-400 text-sm mt-3">Solusi lengkap untuk pemetaan kawasan industri, pertambangan, perkebunan, infrastruktur jalan, atau dokumen tender.</p>

            <ul class="mt-6 space-y-3 text-sm text-slate-300">
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-cyan-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Full Set DED Sipil/Arsitektur + As-Built Proyek</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-cyan-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Pengolahan Orthomosaic Drone &amp; Topografi Luas</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-cyan-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Penyusunan Geodatabase &amp; Laporan Teknis Spasial</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-cyan-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                <span>Dukungan NDA (Non-Disclosure Agreement)</span>
              </li>
            </ul>
          </div>

          <button onclick="applyPackage('Paket Custom / Proyek Korporat')" class="mt-8 w-full py-3 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-sm border border-slate-700 transition-colors">
            Diskusikan Kebutuhan
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- Kalkulator Estimasi & Form Pemesanan WhatsApp -->
  <section id="kalkulator" class="py-20 bg-navy-900/80 border-t border-slate-800">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="glass-card rounded-3xl p-6 sm:p-10 border border-cyan-500/30 shadow-2xl">
        <div class="text-center max-w-2xl mx-auto mb-10">
          <span class="font-mono text-xs uppercase tracking-widest text-cyan-400">Simulasi Biaya &amp; Order Langsung</span>
          <h2 class="text-2xl sm:text-3xl font-bold text-white mt-2">Kalkulator Estimasi &amp; Konsultasi WhatsApp</h2>
          <p class="text-slate-400 text-sm mt-2">Hitung perkiraan biaya proyek Anda secara instan, lalu kirimkan rincian brief langsung ke WhatsApp tim engineer kami.</p>
        </div>

        <form id="order-form" class="grid lg:grid-cols-12 gap-8">
          <!-- Left Inputs -->
          <div class="lg:col-span-7 space-y-5">
            <div class="grid sm:grid-cols-2 gap-4">
              <div>
                <label for="client-name" class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">Nama / Instansi *</label>
                <input type="text" id="client-name" required placeholder="Contoh: Budi / PT Konstruksi Jaya" class="w-full px-4 py-3 rounded-xl bg-navy-950 border border-slate-700 text-white placeholder-slate-500 focus:outline-none focus:border-cyan-400 text-sm">
              </div>
              <div>
                <label for="service-category" class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">Jenis Layanan Utama *</label>
                <select id="service-category" class="w-full px-4 py-3 rounded-xl bg-navy-950 border border-slate-700 text-white focus:outline-none focus:border-cyan-400 text-sm">
                  <option value="AutoCAD - Digitasi / Redraw DWG" data-rate="150000" data-unit="lembar">AutoCAD - Digitasi / Redraw DWG</option>
                  <option value="AutoCAD - Gambar Kerja DED" data-rate="225000" data-unit="lembar">AutoCAD - Gambar Kerja DED</option>
                  <option value="AutoCAD - Shop / As-Built Drawing" data-rate="250000" data-unit="lembar">AutoCAD - Shop / As-Built Drawing</option>
                  <option value="QGIS - Layout Peta Tematik" data-rate="175000" data-unit="peta">QGIS - Layout Peta Tematik</option>
                  <option value="QGIS - Kontur / DEM / Kemiringan Lereng" data-rate="300000" data-unit="area/peta">QGIS - Kontur / DEM / Lereng</option>
                  <option value="QGIS - Analisis Spasial & Overlay" data-rate="350000" data-unit="paket peta">QGIS - Analisis Spasial &amp; Overlay</option>
                  <option value="Integrasi AutoCAD + QGIS" data-rate="400000" data-unit="paket">Integrasi AutoCAD + QGIS</option>
                </select>
              </div>
            </div>

            <div class="grid sm:grid-cols-2 gap-4">
              <div>
                <label for="quantity-input" class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">
                  Jumlah (<span id="unit-label">lembar</span>)
                </label>
                <input type="number" id="quantity-input" min="1" max="200" value="3" class="w-full px-4 py-3 rounded-xl bg-navy-950 border border-slate-700 text-white font-mono focus:outline-none focus:border-cyan-400 text-sm">
              </div>
              <div>
                <label for="complexity-level" class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">Tingkat Kompleksitas</label>
                <select id="complexity-level" class="w-full px-4 py-3 rounded-xl bg-navy-950 border border-slate-700 text-white focus:outline-none focus:border-cyan-400 text-sm">
                  <option value="1">Standar (Data siap olah)</option>
                  <option value="1.3">Menengah (Detail struktural / multi-layer)</option>
                  <option value="1.6">Kompleks (Kawasan luas / analisis berat)</option>
                </select>
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">Kecepatan Pengerjaan</label>
              <div class="grid grid-cols-2 gap-3">
                <label class="cursor-pointer">
                  <input type="radio" name="urgency" value="1" checked class="peer sr-only">
                  <div class="p-3 rounded-xl bg-navy-950 border border-slate-700 peer-checked:border-cyan-400 peer-checked:bg-cyan-500/10 text-center transition-all">
                    <span class="block text-sm font-semibold text-white">Reguler (3–5 Hari)</span>
                    <span class="block text-xs text-slate-400 font-mono">Tarif Normal</span>
                  </div>
                </label>
                <label class="cursor-pointer">
                  <input type="radio" name="urgency" value="1.35" class="peer sr-only">
                  <div class="p-3 rounded-xl bg-navy-950 border border-slate-700 peer-checked:border-emerald-400 peer-checked:bg-emerald-500/10 text-center transition-all">
                    <span class="block text-sm font-semibold text-white">Express (24–48 Jam)</span>
                    <span class="block text-xs text-emerald-400 font-mono">+35% Prioritas</span>
                  </div>
                </label>
              </div>
            </div>

            <div>
              <label for="project-notes" class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">Deskripsi Singkat Proyek / Spesifikasi</label>
              <textarea id="project-notes" rows="3" placeholder="Jelaskan kebutuhan Anda (misal: redraw denah ruko 2 lantai dari PDF ke DWG, atau pembuatan peta kontur & kelerengan luas 50 Ha di Kalimantan Timur)..." class="w-full px-4 py-3 rounded-xl bg-navy-950 border border-slate-700 text-white placeholder-slate-500 focus:outline-none focus:border-cyan-400 text-sm"></textarea>
            </div>
          </div>

          <!-- Right Summary Box -->
          <div class="lg:col-span-5 flex flex-col justify-between p-6 rounded-2xl bg-navy-950 border border-slate-800">
            <div>
              <div class="flex items-center justify-between pb-4 border-b border-slate-800">
                <span class="font-mono text-xs text-slate-400 uppercase">Ringkasan Estimasi</span>
                <span class="px-2.5 py-0.5 rounded bg-emerald-500/10 text-emerald-400 font-mono text-xs">Real-time</span>
              </div>

              <div class="py-6 space-y-3 text-sm">
                <div class="flex justify-between text-slate-400">
                  <span>Layanan:</span>
                  <span id="summary-service" class="text-slate-200 font-medium text-right max-w-[60%]">AutoCAD - Digitasi / Redraw DWG</span>
                </div>
                <div class="flex justify-between text-slate-400">
                  <span>Volume:</span>
                  <span id="summary-qty" class="text-slate-200 font-mono">3 lembar</span>
                </div>
                <div class="flex justify-between text-slate-400">
                  <span>Kompleksitas &amp; Tempo:</span>
                  <span id="summary-multiplier" class="text-slate-200 font-mono">Standar • Reguler</span>
                </div>
              </div>

              <div class="p-4 rounded-xl bg-slate-900/90 border border-cyan-500/20">
                <span class="text-xs text-slate-400 block">Perkiraan Total Biaya:</span>
                <span id="estimated-price" class="text-2xl sm:text-3xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-emerald-400 font-mono mt-1 block">
                  Rp 450.000
                </span>
                <span class="text-[11px] text-slate-500 mt-1 block">*Estimasi awal. Harga final dikonfirmasi setelah review file brief.</span>
              </div>
            </div>

            <div class="mt-6 space-y-3">
              <button type="submit" class="w-full py-4 px-5 rounded-xl bg-gradient-to-r from-emerald-500 to-cyan-500 hover:from-emerald-400 hover:to-cyan-400 text-navy-950 font-bold text-sm sm:text-base shadow-lg shadow-emerald-500/20 flex items-center justify-center gap-2.5 transition-all">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/></svg>
                <span>Kirim Estimasi ke WhatsApp</span>
              </button>

              <button type="button" id="copy-brief-btn" class="w-full py-2.5 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-300 font-medium text-xs border border-slate-700 transition-colors">
                Salin Teks Ringkasan Brief
              </button>
            </div>
          </div>
        </form>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-navy-950 border-t border-slate-800/80 py-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row items-center justify-between gap-6">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-cyan-500 to-emerald-500 p-0.5">
            <div class="w-full h-full bg-navy-950 rounded-[10px] flex items-center justify-center">
              <span class="font-mono font-bold text-cyan-400 text-sm">GD</span>
            </div>
          </div>
          <div>
            <span class="font-bold text-white block leading-none">GeoDraft.Studio</span>
            <span class="text-xs text-slate-500">Jasa Drafting AutoCAD &amp; Pemetaan Spasial QGIS</span>
          </div>
        </div>

        <div class="flex flex-wrap justify-center gap-6 text-xs font-mono text-slate-400">
          <span>FORMAT: .DWG • .DXF • .SHP • .TIFF • .PDF</span>
          <span>•</span>
          <span>MELAYANI SELURUH INDONESIA (REMOTE / ONLINE)</span>
        </div>

        <p class="text-xs text-slate-500">&copy; 2026 GeoDraft Studio. Hak Cipta Dilindungi.</p>
      </div>
    </div>
  </footer>

  <!-- Modal Detail Portofolio -->
  <div id="portfolio-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-navy-950/85 backdrop-blur-sm">
    <div class="bg-navy-900 border border-slate-700 rounded-2xl max-w-2xl w-full overflow-hidden shadow-2xl transform transition-all">
      <div class="flex items-center justify-between px-6 py-4 border-b border-slate-800">
        <span id="modal-category" class="font-mono text-xs px-2.5 py-1 rounded bg-cyan-500/15 text-cyan-400">AutoCAD</span>
        <button id="close-modal-btn" aria-label="Tutup Modal" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
        </button>
      </div>
      <div class="p-6 space-y-5">
        <div id="modal-visual" class="rounded-xl overflow-hidden border border-slate-800 bg-navy-950 aspect-video flex items-center justify-center">
          <!-- Visual injected dynamically -->
        </div>
        <div>
          <h3 id="modal-title" class="text-xl font-bold text-white">Judul Proyek</h3>
          <p id="modal-desc" class="text-slate-300 text-sm mt-2 leading-relaxed">Deskripsi lengkap proyek.</p>
        </div>
        <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 pt-2 border-t border-slate-800 text-xs">
          <div>
            <span class="text-slate-500 block">Software</span>
            <span id="modal-software" class="text-slate-200 font-mono font-semibold">AutoCAD 2024</span>
          </div>
          <div>
            <span class="text-slate-500 block">Deliverables</span>
            <span id="modal-output" class="text-slate-200 font-mono font-semibold">.DWG, .PDF</span>
          </div>
          <div>
            <span class="text-slate-500 block">Durasi Pengerjaan</span>
            <span id="modal-duration" class="text-emerald-400 font-mono font-semibold">3 Hari Kerja</span>
          </div>
        </div>
        <div class="pt-2 flex justify-end gap-3">
          <button id="modal-order-btn" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 text-navy-950 font-bold text-sm">
            Pesan Proyek Serupa
          </button>
        </div>
      </div>
    </div>
  </div>

  <script>
    // Konfigurasi Nomor WhatsApp Tujuan (Ganti dengan nomor WA bisnis Anda, format 628xxx)
    const WHATSAPP_NUMBER = "6281234567890";

    // Data Portofolio dengan Ilustrasi SVG Teknis Tajam (Tanpa bergantung gambar eksternal)
    const portfolioItems = [
      {
        id: 1,
        category: "autocad",
        categoryLabel: "AutoCAD",
        title: "DED Struktur & Arsitektur Gudang Logistik",
        shortDesc: "Gambar kerja lengkap denah pondasi tiang pancang, detail kuda-kuda baja WF, tampak, dan potongan melintang.",
        fullDesc: "Penyusunan paket Detailed Engineering Design (DED) untuk bangunan gudang logistik bentang lebar 24x48 meter. Mencakup pembagian layer standar konstruksi, tabel pembesian, detail sambungan pelat buhul baja, serta layout siap cetak skala 1:100 dan 1:20.",
        software: "AutoCAD 2024",
        output: "DWG, PDF (A1)",
        duration: "4 Hari Kerja",
        serviceTag: "AutoCAD - Gambar Kerja DED",
        svgGraphic: `
          <svg viewBox="0 0 400 240" class="w-full h-full bg-[#060B19]">
            <defs><pattern id="g1" width="20" height="20" patternUnits="userSpaceOnUse"><path d="M 20 0 L 0 0 0 20" fill="none" stroke="#162038" stroke-width="0.7"/></pattern></defs>
            <rect width="400" height="240" fill="url(#g1)"/>
            <polygon points="50,110 200,45 350,110 350,195 50,195" fill="rgba(6,182,212,0.08)" stroke="#06b6d4" stroke-width="2"/>
            <line x1="50" y1="110" x2="350" y2="110" stroke="#38bdf8" stroke-width="1.5"/>
            <line x1="200" y1="45" x2="200" y2="195" stroke="#38bdf8" stroke-width="1" stroke-dasharray="5 3"/>
            <line x1="125" y1="77" x2="125" y2="195" stroke="#0284c7" stroke-width="1"/>
            <line x1="275" y1="77" x2="275" y2="195" stroke="#0284c7" stroke-width="1"/>
            <line x1="125" y1="110" x2="200" y2="45" stroke="#38bdf8" stroke-width="1"/>
            <line x1="275" y1="110" x2="200" y2="45" stroke="#38bdf8" stroke-width="1"/>
            <text x="200" y="218" fill="#94a3b8" font-family="monospace" font-size="10" text-anchor="middle">POTONGAN MELINTANG RANGKA BAJA WF 300</text>
          </svg>
        `
      },
      {
        id: 2,
        category: "qgis",
        categoryLabel: "QGIS",
        title: "Analisis Kontur DEM & Kemiringan Lereng (Slope)",
        shortDesc: "Ekstraksi garis kontur interval 2 meter dari DEMNAS dan klasifikasi kelas kelerengan untuk perencanaan tapak.",
        fullDesc: "Pengolahan data Digital Elevation Model (DEM) seluas 350 Hektar untuk studi kelayakan lahan. Menghasilkan peta garis kontur mayor-minor, peta hillshade 3D, serta klasifikasi kemiringan lereng (0-8%, 8-15%, 15-25%, >25%) sesuai pedoman tata ruang.",
        software: "QGIS 3.34 LTR",
        output: "SHP, GeoTIFF, PDF A2",
        duration: "2 Hari Kerja",
        serviceTag: "QGIS - Kontur / DEM / Kemiringan Lereng",
        svgGraphic: `
          <svg viewBox="0 0 400 240" class="w-full h-full bg-[#060B19]">
            <rect width="400" height="240" fill="#071318"/>
            <ellipse cx="210" cy="120" rx="150" ry="85" fill="rgba(16,185,129,0.08)" stroke="#10b981" stroke-width="1.2"/>
            <ellipse cx="215" cy="120" rx="115" ry="62" fill="rgba(16,185,129,0.12)" stroke="#34d399" stroke-width="1.4"/>
            <ellipse cx="220" cy="118" rx="80" ry="40" fill="rgba(245,158,11,0.15)" stroke="#fbbf24" stroke-width="1.4"/>
            <ellipse cx="225" cy="116" rx="42" ry="20" fill="rgba(244,63,94,0.2)" stroke="#fb7185" stroke-width="1.5"/>
            <text x="225" y="119" fill="#fda4af" font-family="monospace" font-size="8" text-anchor="middle">+145m</text>
            <text x="115" y="120" fill="#34d399" font-family="monospace" font-size="8">+110m</text>
            <text x="200" y="222" fill="#94a3b8" font-family="monospace" font-size="10" text-anchor="middle">INTERVAL KONTUR 2.0M • PROYEKSI UTM ZONE 50S</text>
          </svg>
        `
      },
      {
        id: 3,
        category: "autocad",
        categoryLabel: "AutoCAD",
        title: "Digitasi Blueprint Lama & Redraw Site Plan Perumahan",
        shortDesc: "Konversi hasil scan cetak biru (raster) menjadi master file vektor DWG lengkap dengan perhitungan luas kavling.",
        fullDesc: "Menyalin ulang dokumen scan gambar lama beresolusi rendah menjadi file AutoCAD bersih dengan polyline tertutup untuk otomatisasi tabel luas masing-masing blok kavling, fasilitas umum, dan jaringan jalan lingkungan.",
        software: "AutoCAD 2024",
        output: "DWG, DXF, CSV Luasan",
        duration: "3 Hari Kerja",
        serviceTag: "AutoCAD - Digitasi / Redraw DWG",
        svgGraphic: `
          <svg viewBox="0 0 400 240" class="w-full h-full bg-[#060B19]">
            <defs><pattern id="g2" width="16" height="16" patternUnits="userSpaceOnUse"><path d="M 16 0 L 0 0 0 16" fill="none" stroke="#162038" stroke-width="0.6"/></pattern></defs>
            <rect width="400" height="240" fill="url(#g2)"/>
            <rect x="45" y="35" width="310" height="160" fill="none" stroke="#06b6d4" stroke-width="1.8"/>
            <rect x="60" y="50" width="55" height="45" fill="rgba(6,182,212,0.12)" stroke="#38bdf8" stroke-width="1"/>
            <rect x="120" y="50" width="55" height="45" fill="rgba(6,182,212,0.12)" stroke="#38bdf8" stroke-width="1"/>
            <rect x="180" y="50" width="55" height="45" fill="rgba(6,182,212,0.12)" stroke="#38bdf8" stroke-width="1"/>
            <rect x="240" y="50" width="100" height="45" fill="rgba(16,185,129,0.12)" stroke="#10b981" stroke-width="1"/>
            <line x1="45" y1="115" x2="355" y2="115" stroke="#94a3b8" stroke-width="1" stroke-dasharray="6 4"/>
            <rect x="60" y="135" width="85" height="45" fill="rgba(6,182,212,0.12)" stroke="#38bdf8" stroke-width="1"/>
            <rect x="155" y="135" width="85" height="45" fill="rgba(6,182,212,0.12)" stroke="#38bdf8" stroke-width="1"/>
            <rect x="250" y="135" width="90" height="45" fill="rgba(6,182,212,0.12)" stroke="#38bdf8" stroke-width="1"/>
            <text x="290" y="76" fill="#34d399" font-family="monospace" font-size="8" text-anchor="middle">RTH / TAMAN</text>
            <text x="200" y="218" fill="#94a3b8" font-family="monospace" font-size="10" text-anchor="middle">MASTER SITE PLAN KAVELING SKALA 1:500</text>
          </svg>
        `
      },
      {
        id: 4,
        category: "qgis",
        categoryLabel: "QGIS",
        title: "Peta Tutupan Lahan & Overlay Kesesuaian Ruang",
        shortDesc: "Interpretasi citra satelit resolusi tinggi dan analisis tumpang susun (overlay) kawasan budidaya.",
        fullDesc: "Digitasi on-screen penggunaan lahan eksisting (permukiman, perkebunan, badan air, semak belukar) dilengkapi kalkulasi luas per kelas tutupan lahan dan layout kartografi standar instansi pemerintah.",
        software: "QGIS 3.34 + Semi-Automatic Plugin",
        output: "SHP, Geopackage, PDF A1",
        duration: "3 Hari Kerja",
        serviceTag: "QGIS - Analisis Spasial & Overlay",
        svgGraphic: `
          <svg viewBox="0 0 400 240" class="w-full h-full bg-[#060B19]">
            <polygon points="40,40 190,30 220,120 90,140" fill="rgba(16,185,129,0.22)" stroke="#10b981" stroke-width="1.5"/>
            <polygon points="190,30 350,45 330,150 220,120" fill="rgba(6,182,212,0.22)" stroke="#06b6d4" stroke-width="1.5"/>
            <polygon points="90,140 220,120 330,150 290,195 70,190" fill="rgba(245,158,11,0.18)" stroke="#f59e0b" stroke-width="1.5"/>
            <path d="M 30 105 Q 180 95 365 130" fill="none" stroke="#38bdf8" stroke-width="3" opacity="0.8"/>
            <rect x="275" y="20" width="105" height="58" rx="6" fill="#0B132B" stroke="#334155"/>
            <circle cx="288" cy="34" r="4" fill="#10b981"/><text x="298" y="37" fill="#cbd5e1" font-family="monospace" font-size="8">Vegetasi Rapat</text>
            <circle cx="288" cy="49" r="4" fill="#06b6d4"/><text x="298" y="52" fill="#cbd5e1" font-family="monospace" font-size="8">Area Budidaya</text>
            <circle cx="288" cy="64" r="4" fill="#f59e0b"/><text x="298" y="67" fill="#cbd5e1" font-family="monospace" font-size="8">Lahan Terbuka</text>
            <text x="200" y="222" fill="#94a3b8" font-family="monospace" font-size="10" text-anchor="middle">PETA TEMATIK PENGGUNAAN LAHAN &amp; DAS</text>
          </svg>
        `
      },
      {
        id: 5,
        category: "autocad",
        categoryLabel: "AutoCAD",
        title: "Shop Drawing & As-Built Saluran Drainase U-Ditch",
        shortDesc: "Gambar kerja detail pelaksanaan saluran drainase kawasan industri beserta profil memanjang (long section).",
        fullDesc: "Pembuatan gambar pelaksanaan lapangan (Shop Drawing) jaringan drainase beton pracetak U-Ditch lengkap dengan elevasi dasar saluran (invert level), kemiringan aliran, detail bak kontrol, dan gorong-gorong box culvert.",
        software: "AutoCAD Civil / 2D",
        output: "DWG, PDF (A3)",
        duration: "3 Hari Kerja",
        serviceTag: "AutoCAD - Shop / As-Built Drawing",
        svgGraphic: `
          <svg viewBox="0 0 400 240" class="w-full h-full bg-[#060B19]">
            <defs><pattern id="g3" width="20" height="20" patternUnits="userSpaceOnUse"><path d="M 20 0 L 0 0 0 20" fill="none" stroke="#162038" stroke-width="0.7"/></pattern></defs>
            <rect width="400" height="240" fill="url(#g3)"/>
            <!-- U-Ditch Cross Section -->
            <polygon points="120,50 145,50 145,145 255,145 255,50 280,50 280,175 120,175" fill="rgba(6,182,212,0.18)" stroke="#06b6d4" stroke-width="2"/>
            <line x1="145" y1="95" x2="255" y2="95" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="4 2"/>
            <text x="200" y="88" fill="#38bdf8" font-family="monospace" font-size="8" text-anchor="middle">MUKA AIR RENCANA</text>
            <line x1="120" y1="35" x2="280" y2="35" stroke="#94a3b8" stroke-width="1"/>
            <text x="200" y="30" fill="#e2e8f0" font-family="monospace" font-size="9" text-anchor="middle">1200 mm</text>
            <text x="200" y="218" fill="#94a3b8" font-family="monospace" font-size="10" text-anchor="middle">DETAIL POTONGAN SALURAN U-DITCH 80x100</text>
          </svg>
        `
      },
      {
        id: 6,
        category: "qgis",
        categoryLabel: "QGIS",
        title: "Layout Peta Jaringan Infrastruktur & Buffer Radius",
        shortDesc: "Pemetaan titik koordinat GPS lapangan, analisis jangkauan radius (buffer), dan penyajian peta aksesibilitas.",
        fullDesc: "Pengolahan data koordinat survei GPS/CSV ke dalam sistem informasi geografis untuk analisis jangkauan layanan radius 500m, 1km, dan 3km beserta inset peta kabupaten/provinsi.",
        software: "QGIS 3.34 LTR",
        output: "SHP, KML/KMZ, PNG/PDF",
        duration: "2 Hari Kerja",
        serviceTag: "QGIS - Layout Peta Tematik",
        svgGraphic: `
          <svg viewBox="0 0 400 240" class="w-full h-full bg-[#060B19]">
            <circle cx="200" cy="115" r="85" fill="rgba(6,182,212,0.06)" stroke="#06b6d4" stroke-width="1" stroke-dasharray="4 3"/>
            <circle cx="200" cy="115" r="55" fill="rgba(16,185,129,0.1)" stroke="#10b981" stroke-width="1.2"/>
            <circle cx="200" cy="115" r="28" fill="rgba(16,185,129,0.2)" stroke="#34d399" stroke-width="1.5"/>
            <circle cx="200" cy="115" r="4" fill="#fff"/>
            <line x1="60" y1="165" x2="340" y2="65" stroke="#f59e0b" stroke-width="1.5"/>
            <circle cx="135" cy="138" r="3.5" fill="#fbbf24"/>
            <circle cx="268" cy="91" r="3.5" fill="#fbbf24"/>
            <text x="200" y="222" fill="#94a3b8" font-family="monospace" font-size="10" text-anchor="middle">ANALISIS MULTI-RING BUFFER (500M - 1500M)</text>
          </svg>
        `
      }
    ];

    // Render Portofolio
    const portfolioGrid = document.getElementById('portfolio-grid');
    function renderPortfolio(filter = 'all') {
      portfolioGrid.innerHTML = '';
      const filtered = filter === 'all' 
        ? portfolioItems 
        : portfolioItems.filter(item => item.category === filter);

      filtered.forEach(item => {
        const badgeColor = item.category === 'autocad' 
          ? 'bg-cyan-500/15 text-cyan-400 border-cyan-500/30' 
          : 'bg-emerald-500/15 text-emerald-400 border-emerald-500/30';

        const card = document.createElement('div');
        card.className = 'glass-card rounded-2xl overflow-hidden flex flex-col justify-between group transition-all duration-300';
        card.innerHTML = `
          <div>
            <div class="relative aspect-[16/10] bg-navy-950 border-b border-slate-800 overflow-hidden">
              ${item.svgGraphic}
              <span class="absolute top-3 left-3 font-mono text-[11px] px-2.5 py-1 rounded-lg border ${badgeColor} backdrop-blur-md">
                ${item.categoryLabel}
              </span>
            </div>
            <div class="p-5">
              <h3 class="text-lg font-bold text-white group-hover:text-cyan-400 transition-colors">${item.title}</h3>
              <p class="text-slate-400 text-sm mt-2 line-clamp-2">${item.shortDesc}</p>
            </div>
          </div>
          <div class="px-5 pb-5 pt-2 flex items-center justify-between border-t border-slate-800/60">
            <span class="font-mono text-xs text-slate-400">${item.output}</span>
            <button onclick="openPortfolioModal(${item.id})" class="text-xs font-semibold text-cyan-400 hover:text-cyan-300 flex items-center gap-1 py-1.5 px-2.5 rounded-lg bg-cyan-500/10 hover:bg-cyan-500/20 transition-colors">
              <span>Detail</span>
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path></svg>
            </button>
          </div>
        `;
        portfolioGrid.appendChild(card);
      });
    }

    // Filter Tab Event Listeners
    const filterButtons = document.querySelectorAll('.filter-btn');
    filterButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        filterButtons.forEach(b => {
          b.classList.remove('active', 'bg-cyan-500', 'text-navy-950');
          b.classList.add('text-slate-300');
        });
        btn.classList.add('active', 'bg-cyan-500', 'text-navy-950');
        btn.classList.remove('text-slate-300');
        renderPortfolio(btn.dataset.filter);
      });
    });

    // Modal Logic
    const modal = document.getElementById('portfolio-modal');
    const closeModalBtn = document.getElementById('close-modal-btn');
    let currentModalServiceTag = '';

    function openPortfolioModal(id) {
      const item = portfolioItems.find(p => p.id === id);
      if (!item) return;

      document.getElementById('modal-category').textContent = item.categoryLabel;
      document.getElementById('modal-visual').innerHTML = item.svgGraphic;
      document.getElementById('modal-title').textContent = item.title;
      document.getElementById('modal-desc').textContent = item.fullDesc;
      document.getElementById('modal-software').textContent = item.software;
      document.getElementById('modal-output').textContent = item.output;
      document.getElementById('modal-duration').textContent = item.duration;
      currentModalServiceTag = item.serviceTag;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closePortfolioModal() {
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    closeModalBtn.addEventListener('click', closePortfolioModal);
    modal.addEventListener('click', (e) => {
      if (e.target === modal) closePortfolioModal();
    });

    document.getElementById('modal-order-btn').addEventListener('click', () => {
      closePortfolioModal();
      selectServiceAndScroll(currentModalServiceTag);
    });

    // Helper Toast Notification
    function showToast(message) {
      const toast = document.getElementById('toast-notification');
      document.getElementById('toast-message').textContent = message;
      toast.classList.remove('translate-y-24', 'opacity-0');
      setTimeout(() => {
        toast.classList.add('translate-y-24', 'opacity-0');
      }, 3200);
    }

    // Kalkulator Estimasi Harga
    const serviceSelect = document.getElementById('service-category');
    const qtyInput = document.getElementById('quantity-input');
    const complexitySelect = document.getElementById('complexity-level');
    const urgencyRadios = document.querySelectorAll('input[name="urgency"]');
    const unitLabel = document.getElementById('unit-label');

    function formatRupiah(number) {
      return 'Rp ' + Math.round(number).toLocaleString('id-ID');
    }

    function calculateEstimate() {
      const selectedOption = serviceSelect.options[serviceSelect.selectedIndex];
      const baseRate = parseFloat(selectedOption.dataset.rate) || 150000;
      const unit = selectedOption.dataset.unit || 'lembar';
      const qty = Math.max(1, parseInt(qtyInput.value) || 1);
      const complexity = parseFloat(complexitySelect.value) || 1;
      
      let urgency = 1;
      urgencyRadios.forEach(r => { if (r.checked) urgency = parseFloat(r.value); });

      // Diskon volume otomatis jika jumlah >= 10
      const volumeDiscount = qty >= 10 ? 0.9 : 1;
      const total = baseRate * qty * complexity * urgency * volumeDiscount;

      unitLabel.textContent = unit;
      document.getElementById('summary-service').textContent = selectedOption.value;
      document.getElementById('summary-qty').textContent = `${qty} ${unit}${qty >= 10 ? ' (Diskon 10%)' : ''}`;
      
      const compText = complexity === 1 ? 'Standar' : (complexity === 1.3 ? 'Menengah' : 'Kompleks');
      const urgText = urgency === 1 ? 'Reguler' : 'Express';
      document.getElementById('summary-multiplier').textContent = `${compText} • ${urgText}`;
      document.getElementById('estimated-price').textContent = formatRupiah(total);

      return {
        service: selectedOption.value,
        qty: `${qty} ${unit}`,
        tier: `${compText} (${urgText})`,
        totalFormatted: formatRupiah(total)
      };
    }

    [serviceSelect, qtyInput, complexitySelect].forEach(el => {
      el.addEventListener('change', calculateEstimate);
      el.addEventListener('input', calculateEstimate);
    });
    urgencyRadios.forEach(r => r.addEventListener('change', calculateEstimate));

    // Navigasi Cepat ke Form Kalkulator
    function selectServiceAndScroll(serviceValue) {
      for (let i = 0; i < serviceSelect.options.length; i++) {
        if (serviceSelect.options[i].value === serviceValue) {
          serviceSelect.selectedIndex = i;
          break;
        }
      }
      calculateEstimate();
      document.getElementById('kalkulator').scrollIntoView({ behavior: 'smooth' });
      showToast('Layanan dipilih pada kalkulator estimasi.');
    }

    function applyPackage(packageName) {
      const notes = document.getElementById('project-notes');
      notes.value = `Tertarik dengan ${packageName}. Mohon info jadwal dan pengiriman file brief.`;
      document.getElementById('kalkulator').scrollIntoView({ behavior: 'smooth' });
      showToast(`${packageName} ditambahkan ke catatan.`);
    }

    // Build Pesan WhatsApp
    function buildOrderMessage() {
      const name = document.getElementById('client-name').value.trim() || 'Calon Klien';
      const notes = document.getElementById('project-notes').value.trim() || '-';
      const est = calculateEstimate();

      return `Halo *GeoDraft Studio*, saya ingin konsultasi & memesan jasa teknis:\n\n` +
             `• *Nama/Instansi:* ${name}\n` +
             `• *Layanan:* ${est.service}\n` +
             `• *Volume:* ${est.qty}\n` +
             `• *Kategori:* ${est.tier}\n` +
             `• *Estimasi Web:* ${est.totalFormatted}\n` +
             `• *Catatan Proyek:* ${notes}\n\n` +
             `Mohon arahan untuk pengiriman data/sketsa awal. Terima kasih.`;
    }

    // Submit Form ke WhatsApp
    document.getElementById('order-form').addEventListener('submit', function(e) {
      e.preventDefault();
      const message = buildOrderMessage();
      const waUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
      showToast('Membuka WhatsApp untuk mengirim pesanan...');
      window.open(waUrl, '_blank', 'noopener,noreferrer');
    });

    // Salin Ringkasan Brief (Menggunakan execCommand sesuai kompatibilitas iframe)
    document.getElementById('copy-brief-btn').addEventListener('click', () => {
      const text = buildOrderMessage().replace(/\*/g, '');
      const tempTextarea = document.createElement('textarea');
      tempTextarea.value = text;
      document.body.appendChild(tempTextarea);
      tempTextarea.select();
      try {
        document.execCommand('copy');
        showToast('Ringkasan brief berhasil disalin ke clipboard!');
      } catch (err) {
        showToast('Gagal menyalin teks.');
      }
      document.body.removeChild(tempTextarea);
    });

    // Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });
    document.querySelectorAll('.mobile-link').forEach(link => {
      link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
    });

    // Init awal
    renderPortfolio('all');
    calculateEstimate();
  </script>
</body>
</html>
