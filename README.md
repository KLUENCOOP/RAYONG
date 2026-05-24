
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RayongGo! - คู่มือนำเที่ยวและเจาะลึกจังหวัดระยอง</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts (Kanit & Sarabun) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700&family=Sarabun:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Leaflet CSS for Maps -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <!-- Leaflet JS -->
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <style>
        body {
            font-family: 'Sarabun', sans-serif;
        }
        h1, h2, h3, h4, h5, h6, .font-title {
            font-family: 'Kanit', sans-serif;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col">

    <!-- แถบนำทางหลัก (Navbar) -->
    <nav class="bg-white/90 backdrop-blur-md border-b border-slate-100 sticky top-0 z-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <!-- โลโก้คลิกเพื่อกลับหน้าแรก -->
                <div onclick="navigateTo('home')" class="flex items-center space-x-3 cursor-pointer">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-sky-500 to-emerald-400 flex items-center justify-center text-white shadow-md shadow-sky-100">
                        <i class="fa-solid fa-umbrella-beach text-lg"></i>
                    </div>
                    <div>
                        <span class="text-xl font-bold bg-gradient-to-r from-sky-600 to-emerald-600 bg-clip-text text-transparent font-title">RayongGo!</span>
                        <span class="text-[10px] block text-slate-400 tracking-wider font-title uppercase">Rayong Travel Guide</span>
                    </div>
                </div>
                <!-- ลิงก์นำทางหลัก -->
                <div class="hidden md:flex items-center space-x-6 text-sm font-medium text-slate-600">
                    <button onclick="navigateTo('home')" class="hover:text-sky-600 transition-colors">หน้าหลัก</button>
                    <button onclick="scrollToAttractions()" class="hover:text-sky-600 transition-colors">สถานที่ท่องเที่ยวทั้งหมด</button>
                    <button onclick="navigateTo('planner')" class="hover:text-sky-600 transition-colors bg-sky-50 text-sky-700 px-3 py-1.5 rounded-lg border border-sky-100"><i class="fa-solid fa-wand-magic-sparkles mr-1.5 animate-pulse"></i>วางแผนเที่ยวด้วย AI</button>
                </div>
                <!-- ปุ่มหัวใจรายการโปรด -->
                <div class="flex items-center space-x-2">
                    <button onclick="toggleFavoritesDrawer()" class="relative p-2.5 text-slate-500 hover:text-rose-500 hover:bg-rose-50 rounded-xl transition-all duration-200">
                        <i class="fa-regular fa-heart text-xl"></i>
                        <span id="fav-count" class="absolute -top-1 -right-1 bg-rose-500 text-white text-[10px] w-5 h-5 rounded-full flex items-center justify-center font-bold border-2 border-white scale-0 transition-transform duration-200">0</span>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- ================= PAGE 1: HOME PAGE ================= -->
    <div id="page-home" class="page-content">
        <!-- ฮีโร่แบนเนอร์ -->
        <header class="relative bg-slate-900 text-white py-20 md:py-32 overflow-hidden">
            <div class="absolute inset-0 z-0">
                <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1600&q=80" alt="[ภาพชายหาดเกาะเสม็ด จังหวัดระยอง]" class="w-full h-full object-cover opacity-40">
                <div class="absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-900/60 to-transparent"></div>
                <div class="absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-slate-50 to-transparent"></div>
            </div>

            <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold bg-sky-500/15 text-sky-300 border border-sky-400/30 mb-6 backdrop-blur-md">
                    <i class="fa-solid fa-location-dot"></i> ระยอง... เมืองชายฝั่งทะเลตะวันออก
                </span>
                <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight mb-6 font-title">
                    ระยอง ไม่ลองไม่รู้ <br>
                    <span class="bg-gradient-to-r from-sky-400 via-teal-300 to-emerald-400 bg-clip-text text-transparent">สัมผัสเสน่ห์ แหล่งพักผ่อนยอดนิยม</span>
                </h1>
                <p class="text-lg text-slate-200 max-w-2xl mx-auto mb-8 leading-relaxed">
                    คลิกเลือกสถานที่ท่องเที่ยวที่คุณสนใจด้านล่าง เพื่อเปิดหน้าต่างเจาะลึกข้อมูล ไฮไลท์ห้ามพลาด แผนที่นำทาง และกิจกรรมการท่องเที่ยวได้จริงทันที!
                </p>
                
                <!-- แถบค้นหาด่วน -->
                <div class="max-w-xl mx-auto bg-white/10 backdrop-blur-md p-2 rounded-2xl border border-white/20 shadow-2xl">
                    <div class="flex flex-col sm:flex-row gap-2">
                        <div class="flex-1 relative">
                            <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 text-slate-300"></i>
                            <input type="text" id="search-input" oninput="filterAttractions()" placeholder="ค้นหาจุดท่องเที่ยว เช่น เกาะเสม็ด, ทุ่งโปรงทอง..." class="w-full pl-11 pr-4 py-3 bg-white border-0 rounded-xl text-slate-800 placeholder-slate-400 focus:ring-2 focus:ring-sky-500 outline-none text-sm transition-all">
                        </div>
                    </div>
                </div>
            </div>
        </header>

        <!-- โซนรายการสถานที่ท่องเที่ยวหลัก -->
        <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 -mt-10 relative z-20">
            <!-- แท็บกรองประเภท -->
            <div id="attractions-anchor" class="bg-white p-4 rounded-2xl shadow-sm border border-slate-100 mb-8 flex flex-wrap gap-2 items-center justify-between">
                <div class="flex flex-wrap gap-1.5" id="category-container">
                    <!-- แสดงประเภทจาก JS -->
                </div>
                <div class="text-xs text-slate-400 font-medium px-2 py-1" id="results-count">
                    กำลังแสดง 8 สถานที่
                </div>
            </div>

            <!-- การ์ดกริดแสดงจุดท่องเที่ยว -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mb-16" id="attractions-grid">
                <!-- แสดงข้อมูลท่องเที่ยวจาก JS -->
            </div>

            <!-- แผนผังนำทางรวม (Travel Map Section) -->
            <div class="bg-white p-6 rounded-3xl border border-slate-100 shadow-sm mb-16">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
                    <div>
                        <h2 class="text-2xl font-bold font-title flex items-center gap-2 text-slate-900">
                            <i class="fa-solid fa-map-location-dot text-sky-500"></i> แผนที่ท่องเที่ยวมหัศจรรย์ระยอง
                        </h2>
                        <p class="text-slate-500 text-sm mt-1">คลิกที่พินแต่ละจุดบนแผนที่เพื่อดูชื่อสถานที่และกดเข้าไปดูรีวิวไฮไลท์เจาะลึกได้</p>
                    </div>
                </div>
                <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-inner h-[400px] z-10" id="main-map"></div>
            </div>
        </section>
    </div>

    <!-- ================= PAGE 2: ATTRACTION DETAIL PAGE ================= -->
    <div id="page-detail" class="page-content hidden bg-slate-50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <!-- ปุ่มย้อนกลับ -->
            <button onclick="navigateTo('home')" class="inline-flex items-center gap-2 text-sky-600 hover:text-sky-700 font-medium font-title mb-6 transition-colors">
                <i class="fa-solid fa-arrow-left"></i> กลับไปหน้าหลักสถานที่ท่องเที่ยว
            </button>

            <!-- แผงหัวเรื่องและภาพแบนเนอร์ยักษ์ -->
            <div class="bg-white rounded-3xl overflow-hidden border border-slate-100 shadow-sm mb-8">
                <div class="relative h-[300px] md:h-[500px]">
                    <img id="detail-hero-img" src="" alt="[ภาพประกอบขนาดใหญ่ของสถานที่ท่องเที่ยว]" class="w-full h-full object-cover">
                    <div class="absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-900/40 to-transparent"></div>
                    <div class="absolute bottom-6 left-6 right-6 text-white md:bottom-10 md:left-10">
                        <span id="detail-badge" class="bg-sky-500 text-white text-xs font-semibold px-3 py-1.5 rounded-lg mb-3 inline-block font-title">ประเภท</span>
                        <h2 id="detail-name" class="text-3xl md:text-5xl font-extrabold font-title mb-3">ชื่อสถานที่ท่องเที่ยว</h2>
                        <div class="flex flex-wrap items-center gap-4 text-sm text-slate-200">
                            <span class="flex items-center gap-1.5"><i class="fa-solid fa-star text-amber-400"></i> <strong id="detail-rating" class="text-white">4.8</strong> (คะแนนรวม)</span>
                            <span class="flex items-center gap-1.5"><i class="fa-regular fa-calendar text-slate-300"></i> ช่วงเวลาแนะนำ: <span id="detail-best-time" class="text-white">ตลอดปี</span></span>
                        </div>
                    </div>
                </div>

                <!-- แท็บเนื้อหาแยกตามสไตล์เว็บมืออาชีพ -->
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 p-6 md:p-10">
                    
                    <!-- ฝั่งซ้าย: ข้อมูลเนื้อหาและไฮไลท์เด็ด -->
                    <div class="lg:col-span-2 space-y-8">
                        <div>
                            <h3 class="text-xl font-bold font-title text-slate-900 border-b border-slate-100 pb-3 mb-4 flex items-center gap-2">
                                <i class="fa-solid fa-circle-info text-sky-500"></i> เกี่ยวกับสถานที่แห่งนี้
                            </h3>
                            <p id="detail-long-desc" class="text-slate-600 leading-relaxed text-base whitespace-pre-line">
                                ข้อมูลอย่างละเอียดของสถานที่นั้นๆ...
                            </p>
                        </div>

                        <div>
                            <h3 class="text-xl font-bold font-title text-slate-900 border-b border-slate-100 pb-3 mb-4 flex items-center gap-2">
                                <i class="fa-solid fa-landmark text-emerald-500"></i> ประวัติความเป็นมาและข้อมูลน่ารู้
                            </h3>
                            <p id="detail-history" class="text-slate-600 leading-relaxed text-sm bg-slate-50 p-4 rounded-2xl border border-slate-100">
                                ประวัติศาสตร์ที่น่าดึงดูดใจของสถานที่...
                            </p>
                        </div>

                        <div>
                            <h3 class="text-xl font-bold font-title text-slate-900 border-b border-slate-100 pb-3 mb-4 flex items-center gap-2">
                                <i class="fa-solid fa-circle-check text-indigo-500"></i> สิ่งที่ห้ามพลาดเมื่อมาเยือน (Highlights)
                            </h3>
                            <ul id="detail-highlights" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                <!-- จะเรนเดอร์โดย JS -->
                            </ul>
                        </div>

                        <div>
                            <h3 class="text-xl font-bold font-title text-slate-900 border-b border-slate-100 pb-3 mb-4 flex items-center gap-2">
                                <i class="fa-solid fa-compass text-amber-500"></i> กิจกรรมท่องเที่ยวแนะนำ
                            </h3>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-4" id="detail-activities">
                                <!-- รายการกิจกรรมแบบการ์ดย่อย -->
                            </div>
                        </div>
                    </div>

                    <!-- ฝั่งขวา: การเดินทาง พิกัดแผนที่ และข้อมูลการติดต่อ -->
                    <div class="space-y-6">
                        <!-- กล่องถูกใจ/แชร์และนำทาง -->
                        <div class="bg-slate-50 border border-slate-100 rounded-3xl p-6">
                            <h4 class="text-lg font-bold font-title text-slate-900 mb-4">ดำเนินการแผนท่องเที่ยว</h4>
                            <div class="flex flex-col gap-3">
                                <button id="detail-fav-btn" onclick="toggleFavoriteFromDetail()" class="w-full py-3 border border-slate-200 hover:border-rose-100 hover:bg-rose-50 hover:text-rose-600 text-slate-700 font-semibold rounded-2xl font-title flex items-center justify-center gap-2 transition">
                                    <i class="fa-regular fa-heart"></i> บันทึกในแพลนโปรด
                                </button>
                                <a id="detail-route-btn" href="#" target="_blank" class="w-full py-3 bg-sky-500 hover:bg-sky-600 text-white font-bold rounded-2xl font-title flex items-center justify-center gap-2 transition text-center shadow-md shadow-sky-500/10">
                                    <i class="fa-solid fa-location-arrow"></i> นำทางผ่าน Google Maps
                                </a>
                            </div>
                        </div>

                        <!-- การเดินทางโดยละเอียด -->
                        <div class="bg-white border border-slate-100 rounded-3xl p-6 shadow-sm">
                            <h4 class="text-lg font-bold font-title text-slate-900 mb-3 flex items-center gap-2">
                                <i class="fa-solid fa-route text-sky-500"></i> การเดินทางและการเข้าถึง
                            </h4>
                            <p id="detail-travel-info" class="text-slate-600 text-xs leading-relaxed">
                                รายละเอียดการขับรถหรือนั่งรถโดยสารมายังสถานที่นี้...
                            </p>
                        </div>

                        <!-- แผนที่พิกัดจริงแยกเฉพาะสถานที่ -->
                        <div class="bg-white border border-slate-100 rounded-3xl overflow-hidden p-2 shadow-sm">
                            <div class="h-64 rounded-2xl overflow-hidden z-10" id="detail-map-container"></div>
                        </div>

                        <!-- ข้อมูลติดต่อด่วน -->
                        <div class="bg-emerald-50/50 border border-emerald-100/60 rounded-3xl p-6 text-emerald-900">
                            <h4 class="text-sm font-bold font-title mb-1">ข้อมูลติดต่อสอบถามเพิ่มเติม</h4>
                            <p id="detail-contact" class="text-xs leading-relaxed text-emerald-800">
                                <i class="fa-solid fa-phone mr-1.5"></i> ททท. สำนักงานระยอง
                            </p>
                        </div>
                    </div>

                </div>
            </div>
        </div>
    </div>

    <!-- ================= PAGE 3: AI PLANNER PAGE ================= -->
    <div id="page-planner" class="page-content hidden bg-slate-50 py-10">
        <div class="max-w-4xl mx-auto px-4">
            <!-- ตู้วางแผนทริป AI -->
            <div class="bg-slate-900 rounded-3xl overflow-hidden text-white shadow-xl relative">
                <div class="absolute inset-0 bg-gradient-to-br from-indigo-950/40 via-sky-950/30 to-slate-900 pointer-events-none"></div>
                <div class="absolute -top-32 -right-32 w-96 h-96 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>

                <div class="relative p-8 md:p-12">
                    <div class="text-center mb-10">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 mb-4 font-title">
                            <i class="fa-solid fa-wand-magic-sparkles animate-pulse"></i> ขับเคลื่อนโดย Gemini AI 2.5
                        </span>
                        <h2 class="text-3xl md:text-4xl font-extrabold font-title tracking-tight text-white mb-3">วางแผนทริประยองด้วย AI ส่วนตัว</h2>
                        <p class="text-slate-300 text-sm md:text-base">แค่ระบุจำนวนวันและสไตล์การท่องเที่ยวที่คุณชอบ AI จะดีไซน์ทริปสุดพิเศษให้คุณทันที!</p>
                    </div>

                    <!-- ตัวกรอง -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
                        <div>
                            <label class="block text-xs text-slate-300 font-semibold mb-2 font-title uppercase tracking-wider">ต้องการไปเที่ยวกี่วัน?</label>
                            <select id="plan-days" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3.5 text-white text-sm focus:ring-2 focus:ring-sky-500 outline-none transition-all">
                                <option value="1 วัน (ไปเช้า-เย็นกลับ)">ทริป 1 วัน (ไปเช้า-เย็นกลับ)</option>
                                <option value="2 วัน 1 คืน" selected>ทริป 2 วัน 1 คืน (เสาร์-อาทิตย์)</option>
                                <option value="3 วัน 2 คืน">ทริป 3 วัน 2 คืน (พักผ่อนเต็มอิ่ม)</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs text-slate-300 font-semibold mb-2 font-title uppercase tracking-wider">สไตล์การท่องเที่ยวที่ใช่ตัวคุณ</label>
                            <select id="plan-style" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3.5 text-white text-sm focus:ring-2 focus:ring-sky-500 outline-none transition-all">
                                <option value="เน้นผจญภัย ธรรมชาติ ปืนเขา ล่องแก่ง เกาะ">ผจญภัย & ธรรมชาติ (Adventure & Island)</option>
                                <option value="เน้นพักผ่อนสบายๆ คาเฟ่ ถ่ายภาพ ทะเลชิลๆ ทานซีฟู้ด" selected>สายชิล ถ่ายรูปสวย คาเฟ่ & ซีฟู้ด</option>
                                <option value="เน้นศึกษาประวัติศาสตร์ ไหว้พระ ขอพร ชมเมืองเก่า ย่านชุมชนดั้งเดิม">วัฒนธรรม เมืองเก่า & สายบุญ</option>
                            </select>
                        </div>
                    </div>

                    <div class="mb-8">
                        <label class="block text-xs text-slate-300 font-semibold mb-2 font-title uppercase tracking-wider">ความต้องการเพิ่มเติมอื่นๆ (ถ้ามี)</label>
                        <input type="text" id="plan-custom" placeholder="เช่น ขอทริปเน้นอาหารทะเลสดๆ, ท่องเที่ยวสไตล์ครอบครัวพาเด็กๆ เที่ยว..." class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3.5 text-white text-sm focus:ring-2 focus:ring-sky-500 outline-none transition-all placeholder-slate-500">
                    </div>

                    <div class="text-center">
                        <button onclick="generateTripPlan()" id="btn-generate" class="inline-flex items-    <!-- Leaflet JS -->
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>
    <style>
        body {
            font-family: 'Sarabun', sans-serif;
        }
        h1, h2, h3, h4, h5, h6, .font-title {
            font-family: 'Kanit', sans-serif;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col">

    <!-- แถบนำทาง (Navbar) -->
    <nav class="bg-white/85 backdrop-blur-md border-b border-slate-100 sticky top-0 z-40 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <div class="flex items-center space-x-3">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-sky-500 to-emerald-400 flex items-center justify-center text-white shadow-md shadow-sky-100">
                        <i class="fa-solid fa-umbrella-beach text-lg"></i>
                    </div>
                    <div>
                        <span class="text-xl font-bold bg-gradient-to-r from-sky-600 to-emerald-600 bg-clip-text text-transparent font-title">RayongGo!</span>
                        <span class="text-[10px] block text-slate-400 tracking-wider font-title uppercase">Rayong Travel Guide</span>
                    </div>
                </div>
                <div class="hidden md:flex items-center space-x-6 text-sm font-medium text-slate-600">
                    <a href="#attractions" class="hover:text-sky-600 transition-colors">สถานที่ท่องเที่ยว</a>
                    <a href="#ai-planner" class="hover:text-sky-600 transition-colors bg-sky-50 text-sky-700 px-3 py-1.5 rounded-lg border border-sky-100"><i class="fa-solid fa-wand-magic-sparkles mr-1.5 animate-pulse"></i>วางแผนด้วย AI</a>
                    <a href="#travel-map" class="hover:text-sky-600 transition-colors">แผนที่นำทาง</a>
                </div>
                <!-- ปุ่มโปรดและตะกร้าท่องเที่ยวส่วนตัว -->
                <div class="flex items-center space-x-2">
                    <button onclick="toggleFavoritesDrawer()" class="relative p-2.5 text-slate-500 hover:text-rose-500 hover:bg-rose-50 rounded-xl transition-all duration-200">
                        <i class="fa-regular fa-heart text-xl"></i>
                        <span id="fav-count" class="absolute -top-1 -right-1 bg-rose-500 text-white text-[10px] w-5 h-5 rounded-full flex items-center justify-center font-bold border-2 border-white scale-0 transition-transform duration-200">0</span>
                    </button>
                    <button onclick="scrollToElement('ai-planner')" class="md:hidden bg-sky-500 text-white p-2.5 rounded-xl text-sm font-medium hover:bg-sky-600 transition-colors">
                        <i class="fa-solid fa-wand-magic-sparkles"></i>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- ฮีโร่แบนเนอร์ (Hero Banner) -->
    <header class="relative bg-slate-900 text-white py-24 md:py-36 overflow-hidden">
        <div class="absolute inset-0 z-0">
            <!-- ใช้ภาพแกลเลอรีเกาะเสม็ดระยองที่ถูกต้องและสวยงาม -->
            <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1600&q=80" alt="[ภาพชายหาดทะเลจังหวัดระยอง]" class="w-full h-full object-cover opacity-40 scale-105 transform transition duration-10000" onerror="this.src='https://images.unsplash.com/photo-1544735716-392fe2489ffa?auto=format&fit=crop&w=1600&q=80'">
            <div class="absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-900/60 to-transparent"></div>
            <div class="absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-slate-50 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold bg-sky-500/15 text-sky-300 border border-sky-400/30 mb-6 backdrop-blur-md">
                <i class="fa-solid fa-location-dot"></i> ภาคตะวันออก ประเทศไทย
            </span>
            <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight mb-6 font-title">
                ระยอง ไม่ลองไม่รู้ <br>
                <span class="bg-gradient-to-r from-sky-400 via-teal-300 to-emerald-400 bg-clip-text text-transparent">มหัศจรรย์เมืองชายฝั่งทะเลตะวันออก</span>
            </h1>
            <p class="text-lg text-slate-200 max-w-2xl mx-auto mb-10 leading-relaxed">
                สัมผัสทะเลสวย เกาะสวรรค์ ทุ่งโปรงทองอันตระการตา อาหารทะเลรสเลิศ และวิถีชีวิตดั้งเดิมที่ผสมผสานความร่วมสมัยได้อย่างลงตัว
            </p>
            
            <!-- แถบค้นหาด่วน -->
            <div class="max-w-xl mx-auto bg-white/10 backdrop-blur-md p-2 rounded-2xl border border-white/20 shadow-2xl">
                <div class="flex flex-col sm:flex-row gap-2">
                    <div class="flex-1 relative">
                        <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 text-slate-300"></i>
                        <input type="text" id="search-input" oninput="filterAttractions()" placeholder="ค้นหาสถานที่ เช่น เกาะเสม็ด, ทุ่งโปรงทอง..." class="w-full pl-11 pr-4 py-3 bg-white/90 border-0 rounded-xl text-slate-800 placeholder-slate-400 focus:ring-2 focus:ring-sky-500 outline-none text-sm transition-all">
                    </div>
                    <button onclick="scrollToElement('attractions')" class="bg-gradient-to-r from-sky-500 to-emerald-500 hover:from-sky-600 hover:to-emerald-600 text-white font-medium font-title px-6 py-3 rounded-xl shadow-lg shadow-sky-500/25 transition-all duration-300 whitespace-nowrap text-sm">
                        เริ่มค้นหาเลย
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- ส่วนเนื้อหาหลัก -->
    <main class="flex-grow max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 -mt-10 relative z-20">
        
        <!-- แท็บตัวเลือกหมวดหมู่ (Category Filter) -->
        <div id="attractions" class="bg-white p-4 rounded-2xl shadow-sm border border-slate-100 mb-12 flex flex-wrap gap-2 items-center justify-between">
            <div class="flex flex-wrap gap-1.5" id="category-container">
                <!-- เจนสไตล์จาก JS -->
            </div>
            <div class="text-xs text-slate-400 font-medium px-2 py-1 mt-2 lg:mt-0" id="results-count">
                กำลังแสดงทั้งหมด 8 สถานที่
            </div>
        </div>

        <!-- รายการสถานที่ท่องเที่ยว (Attraction Cards Grid) -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mb-20" id="attractions-grid">
            <!-- ไดนามิกสร้างการ์ดสถานที่ท่องเที่ยวจาก JS -->
        </div>

        <!-- แผนผังนำทางรวม (Travel Map Section) -->
        <section id="travel-map" class="mb-20 bg-white p-6 rounded-3xl border border-slate-100 shadow-sm">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
                <div>
                    <h2 class="text-2xl font-bold font-title flex items-center gap-2 text-slate-900">
                        <i class="fa-solid fa-map-location-dot text-sky-500"></i> แผนที่ท่องเที่ยวมหัศจรรย์ระยอง
                    </h2>
                    <p class="text-slate-500 text-sm mt-1">คลิกหมุดในแผนที่เพื่อค้นหาเส้นทางและการเดินทางไปยังจุดหมายได้อย่างสะดวกสบาย</p>
                </div>
                <div class="text-xs text-slate-400 bg-slate-50 px-3 py-1.5 rounded-xl border border-slate-100 self-start">
                    <i class="fa-solid fa-info-circle mr-1 text-sky-500"></i> ใช้พิกัดจริงของสถานที่
                </div>
            </div>
            <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-inner h-[450px] z-10" id="main-map"></div>
        </section>

        <!-- เครื่องมือวางแผนการเดินทางอัจฉริยะด้วย AI (Gemini AI Trip Planner) -->
        <section id="ai-planner" class="bg-slate-900 rounded-3xl overflow-hidden text-white shadow-xl relative mb-20">
            <div class="absolute inset-0 bg-gradient-to-br from-indigo-950/40 via-sky-950/30 to-slate-900 pointer-events-none"></div>
            <!-- ตกแต่งฉากหลังด้วยวงแหวนแสง -->
            <div class="absolute -top-32 -right-32 w-96 h-96 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute -bottom-32 -left-32 w-96 h-96 bg-sky-500/10 rounded-full blur-3xl pointer-events-none"></div>

            <div class="relative p-8 md:p-12">
                <div class="max-w-3xl mx-auto">
                    <div class="text-center mb-10">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 mb-4 font-title">
                            <i class="fa-solid fa-wand-magic-sparkles animate-pulse"></i> ขับเคลื่อนโดย Gemini AI 2.5
                        </span>
                        <h2 class="text-3xl md:text-4xl font-extrabold font-title tracking-tight text-white mb-3">วางแผนทริประยองด้วย AI ส่วนตัว</h2>
                        <p class="text-slate-300 text-sm md:text-base">แค่ระบุจำนวนวันและสไตล์การท่องเที่ยวที่คุณชอบ AI จะดีไซน์ทริปสุดพิเศษให้คุณทันที!</p>
                    </div>

                    <!-- ฟอร์มพารามิเตอร์ของทริป -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8">
                        <div>
                            <label class="block text-xs text-slate-300 font-semibold mb-2 font-title uppercase tracking-wider">ต้องการไปเที่ยวกี่วัน?</label>
                            <select id="plan-days" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3.5 text-white text-sm focus:ring-2 focus:ring-sky-500 outline-none transition-all">
                                <option value="1 วัน (ไปเช้า-เย็นกลับ)">ทริป 1 วัน (ไปเช้า-เย็นกลับ)</option>
                                <option value="2 วัน 1 คืน" selected>ทริป 2 วัน 1 คืน (เสาร์-อาทิตย์)</option>
                                <option value="3 วัน 2 คืน">ทริป 3 วัน 2 คืน (พักผ่อนเต็มอิ่ม)</option>
                                <option value="4 วันขึ้นไป">ทริปผจญภัยยาวๆ (4 วันขึ้นไป)</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs text-slate-300 font-semibold mb-2 font-title uppercase tracking-wider">สไตล์การท่องเที่ยวที่ใช่ตัวคุณ</label>
                            <select id="plan-style" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3.5 text-white text-sm focus:ring-2 focus:ring-sky-500 outline-none transition-all">
                                <option value="เน้นผจญภัย ธรรมชาติ ปืนเขา ล่องแก่ง เกาะ">ผจญภัย & ธรรมชาติ (Adventure & Island)</option>
                                <option value="เน้นพักผ่อนสบายๆ คาเฟ่ ถ่ายภาพ ทะเลชิลๆ ทานซีฟู้ด" selected>สายชิล ถ่ายรูปสวย คาเฟ่ & ซีฟู้ด</option>
                                <option value="เน้นศึกษาประวัติศาสตร์ ไหว้พระ ขอพร ชมเมืองเก่า ย่านชุมชนดั้งเดิม">วัฒนธรรม เมืองเก่า & สายบุญ</option>
                                <option value="ครอบครัวพาเด็กๆ/ผู้สูงอายุเที่ยว สบายตัว ปลอดภัย พักผ่อนหรูหรา">ทริปครอบครัวอบอุ่น (Family-friendly)</option>
                            </select>
                        </div>
                    </div>

                    <!-- ฟิลด์ระบุความต้องการเพิ่มเติม -->
                    <div class="mb-8">
                        <label class="block text-xs text-slate-300 font-semibold mb-2 font-title uppercase tracking-wider">ความต้องการเพิ่มเติมอื่นๆ (ถ้ามี)</label>
                        <input type="text" id="plan-custom" placeholder="เช่น ขอทริปประหยัด, อยากไปทานทุเรียน, ขอสไตล์ลุยๆ คนเดี่ยว..." class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3.5 text-white text-sm focus:ring-2 focus:ring-sky-500 outline-none transition-all placeholder-slate-500">
                    </div>

                    <!-- ปุ่มส่ง และ ลิสต์ผลลัพธ์ -->
                    <div class="text-center">
                        <button onclick="generateTripPlan()" id="btn-generate" class="inline-flex items-center gap-2 bg-gradient-to-r from-emerald-500 to-sky-500 hover:from-emerald-600 hover:to-sky-600 text-white font-bold font-title px-8 py-4 rounded-xl shadow-lg shadow-emerald-500/20 transition-all duration-300 transform active:scale-95">
                            <i class="fa-solid fa-wand-magic-sparkles"></i> สร้างแผนการเดินทางเฉพาะคุณ
                        </button>
                    </div>

                    <!-- พื้นที่แสดงผลการสปิน/สร้างแผนการเดินทาง -->
                    <div id="planner-output-container" class="mt-8 hidden">
                        <div class="bg-slate-950/60 border border-slate-800/80 rounded-2xl p-6 md:p-8 backdrop-blur-md relative">
                            <!-- ทูลบาร์ผลลัพธ์ -->
                            <div class="flex items-center justify-between border-b border-slate-800/80 pb-4 mb-4">
                                <span class="text-xs text-slate-400 font-semibold font-title tracking-widest uppercase"><i class="fa-solid fa-route mr-1.5 text-emerald-400"></i> แผนที่ออกแบบโดย AI</span>
                                <button onclick="copyItinerary()" class="text-slate-400 hover:text-white text-xs flex items-center gap-1 bg-slate-800/60 px-2.5 py-1.5 rounded-lg border border-slate-700 transition">
                                    <i class="fa-regular fa-copy"></i> คัดลอกแผนการเดินทาง
                                </button>
                            </div>

                            <!-- จุดโหลดข้อมูล (Loading indicator) -->
                            <div id="planner-loader" class="flex flex-col items-center justify-center py-12">
                                <div class="w-12 h-12 rounded-full border-4 border-emerald-500/20 border-t-emerald-400 animate-spin mb-4"></div>
                                <p class="text-sm text-slate-300">Gemini กำลังสรรหาสถานที่ที่ดีที่สุดและคำนวณแผนการเดินทางอันสมบูรณ์แบบเพื่อคุณ...</p>
                            </div>

                            <!-- ส่วนแสดงข้อความแผนการเดินทางจริง -->
                            <div id="planner-result-text" class="prose prose-invert max-w-none text-slate-200 text-sm leading-relaxed overflow-y-auto max-h-[500px] pr-2">
                                <!-- แผนการเดินทางแบบจัดเต็มจะโผล่ตรงนี้ -->
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>
    </main>

    <!-- หน้าต่างป๊อปอัปดูรายละเอียดเชิงลึก (Interactive Details Modal) -->
    <div id="details-modal" class="fixed inset-0 z-50 overflow-y-auto hidden" aria-labelledby="modal-title" role="dialog" aria-modal="true">
        <div class="flex items-end justify-center min-h-screen pt-4 px-4 pb-20 text-center sm:block sm:p-0">
            <!-- บล็อกหลังสีดำกระจก -->
            <div class="fixed inset-0 bg-slate-950/60 backdrop-blur-sm transition-opacity" onclick="closeDetailsModal()"></div>
            <span class="hidden sm:inline-block sm:align-middle sm:h-screen" aria-hidden="true">&#8203;</span>

            <!-- คอนเทนเนอร์โมดอลหลัก -->
            <div class="inline-block align-bottom bg-white rounded-t-3xl sm:rounded-3xl text-left overflow-hidden shadow-2xl transform transition-all sm:my-8 sm:align-middle sm:max-w-4xl sm:w-full border border-slate-100">
                <div class="relative">
                    <!-- แบนเนอร์ด้านบนโมดอล -->
                    <div class="h-64 sm:h-[350px] relative overflow-hidden">
                        <img id="modal-banner-img" src="" alt="[ภาพแบนเนอร์สถานที่ท่องเที่ยว]" class="w-full h-full object-cover">
                        <div class="absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-900/30 to-transparent"></div>
                        <button onclick="closeDetailsModal()" class="absolute top-4 right-4 bg-black/40 hover:bg-black/60 text-white w-10 h-10 rounded-full flex items-center justify-center transition backdrop-blur-md">
                            <i class="fa-solid fa-xmark text-lg"></i>
                        </button>
                        <!-- ชื่อสถานที่บนภาพ -->
                        <div class="absolute bottom-6 left-6 right-6">
                            <span id="modal-badge" class="inline-block bg-sky-500 text-white text-[10px] font-bold tracking-wider font-title uppercase px-2.5 py-1 rounded-md mb-2">ทะเลและเกาะ</span>
                            <h3 id="modal-name" class="text-2xl sm:text-4xl font-extrabold text-white font-title mb-2">ชื่อสถานที่ท่องเที่ยว</h3>
                            <div class="flex flex-wrap items-center gap-4 text-slate-200 text-xs sm:text-sm">
                                <span class="flex items-center gap-1.5"><i class="fa-solid fa-star text-amber-400"></i> <strong id="modal-rating">4.8</strong> (คะแนนรีวิว)</span>
                                <span class="flex items-center gap-1.5"><i class="fa-regular fa-clock text-slate-300"></i> <span id="modal-best-time">ตุลาคม - เมษายน</span></span>
                            </div>
                        </div>
                    </div>

                    <!-- แท็บเลือกหน้าข้อมูลย่อย (Tabs Navigation) -->
                    <div class="border-b border-slate-100 bg-slate-50 flex px-4 sm:px-6">
                        <button onclick="switchTab('about')" id="tab-about-btn" class="border-b-2 border-sky-500 text-sky-600 font-bold px-4 py-4 text-xs sm:text-sm font-title flex items-center gap-2 outline-none">
                            <i class="fa-regular fa-file-lines"></i> ข้อมูลทั่วไป & ไฮไลท์
                        </button>
                        <button onclick="switchTab('activities')" id="tab-activities-btn" class="border-b-2 border-transparent text-slate-500 hover:text-slate-800 font-medium px-4 py-4 text-xs sm:text-sm font-title flex items-center gap-2 outline-none">
                            <i class="fa-solid fa-compass"></i> กิจกรรมแนะนำ
                        </button>
                        <button onclick="switchTab('map')" id="tab-map-btn" class="border-b-2 border-transparent text-slate-500 hover:text-slate-800 font-medium px-4 py-4 text-xs sm:text-sm font-title flex items-center gap-2 outline-none">
                            <i class="fa-solid fa-map-location-dot"></i> การเดินทาง & แผนที่
                        </b
