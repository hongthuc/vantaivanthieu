<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Vận Tải Văn Thiệu - Thuê Xe Tải Chở Đồ, Chuyển Trọ, Chuyển Nhà Đà Nẵng | vantaivanthieu.com</title>
    <meta name="description" content="Vận tải Văn Thiệu Đà Nẵng chuyên cho thuê xe tải chở đồ 500kg - 2 tấn, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, văn phòng, bốc xếp tháo lắp nội thất. Hotline: 0905.696.408.">

    <!-- Meta Open Graph & Thumbnail Logo khi chia sẻ đường link website -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://vantaivanthieu.com/">
    <meta property="og:title" content="Vận Tải Văn Thiệu - Dịch Vụ Xe Tải & Chuyển Trọ Trọn Gói Đà Nẵng">
    <meta property="og:description" content="Thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển nhà chung cư, chuyển văn phòng, bốc xếp tháo lắp nội thất tại Đà Nẵng. Hotline: 0905.696.408.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1fgUJ69bEnXMYEvkPoNiz0XnXktjQ5_39=w1000">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Vận Tải Văn Thiệu - vantaivanthieu.com">
    <meta name="twitter:description" content="Dịch vụ xe tải chở đồ, chuyển trọ trọn gói, chuyển nhà uy tín tại Sơn Trà, Đà Nẵng. Hotline: 0905.696.408.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1fgUJ69bEnXMYEvkPoNiz0XnXktjQ5_39=w1000">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1fgUJ69bEnXMYEvkPoNiz0XnXktjQ5_39=w256">

    <!-- Google Fonts: Inter (Chuẩn hiển thị tiếng Việt sắc nét) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        // Cấu hình bảng màu đồng bộ theo nhận diện thương hiệu Vận Tải (Xanh Navy đậm & Cam Vận Tải)
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0E3A8A',      // Xanh dương đậm chủ đạo
                            dark: '#09255B',         // Xanh navy nền đậm
                            light: '#EEF4FF',        // Xanh nhạt nền phụ
                            accent: '#E85D04',       // Cam nổi bật điểm nhấn
                            accentHover: '#CC4E00',  // Cam đậm khi hover
                            sale: '#D92626',         // Đỏ chuẩn Flatsome cho giá & giảm giá
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Thiết lập chống tràn viền & lệch phải tuyệt đối trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #FFFFFF;
            color: #222222;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, điện thoại căn giữa chuẩn */
        .vt-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .vt-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Tỷ lệ khung Banner: Điện thoại chuẩn tỷ lệ 300x250, Máy tính chuẩn tỷ lệ 1920x1000 */
        .hero-banner-frame {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
        }
        @media (min-width: 768px) {
            .hero-banner-frame {
                aspect-ratio: 1920 / 1000;
                max-height: 760px;
            }
        }

        /* Hiệu ứng trượt mượt cho Banner Slider */
        .banner-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
            will-change: transform;
        }
        .banner-slide {
            min-width: 100%;
            width: 100%;
            height: 100%;
            flex-shrink: 0;
            position: relative;
        }

        /* Tiêu đề danh mục chuẩn Flatsome (đường kẻ mảnh hai bên) */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E5E7EB;
            margin-bottom: 16px;
        }
        .flatsome-section-title h2 {
            position: relative;
            padding-bottom: 8px;
            margin-bottom: -2px;
            border-bottom: 2px solid #0E3A8A;
        }

        /* Dropdown menu trên máy tính */
        .desktop-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }
        .desktop-dropdown:hover .desktop-dropdown-menu,
        .desktop-dropdown:focus-within .desktop-dropdown-menu,
        .desktop-dropdown.is-open .desktop-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Hiệu ứng nhấp nháy nhẹ cho cụm nút liên hệ nổi */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(232, 93, 4, 0.45); }
            50% { box-shadow: 0 0 0 8px rgba(232, 93, 4, 0); }
        }
        .hotline-pulse {
            animation: softPulse 2s infinite;
        }

        /* Ẩn thanh cuộn phụ trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG GỌN GÀNG, KHÔNG NÚT GỌI NGAY) ==================== -->
    <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">

        <!-- HÀNG 1: Logo gọn nhỏ (Trái) + Ô Tìm Kiếm (Giữa) + Giỏ Dịch Vụ (Phải) -->
        <div class="vt-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-4 w-full">

                <!-- Nút mở menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo Vận Tải Văn Thiệu (Chỉnh gọn nhỏ lại) -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
                    <img
                        src="https://lh3.googleusercontent.com/d/1fgUJ69bEnXMYEvkPoNiz0XnXktjQ5_39=w400"
                        alt="Logo Vận Tải Văn Thiệu"
                        data-drive-id="1fgUJ69bEnXMYEvkPoNiz0XnXktjQ5_39"
                        data-fallback="VAN THIEU"
                        onerror="handleDriveImgError(this)"
                        class="h-9 sm:h-10 md:h-11 w-auto max-w-[120px] sm:max-w-[150px] object-contain rounded"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm md:text-base font-extrabold text-brand-primary tracking-tight whitespace-nowrap">VẬN TẢI VĂN THIỆU</span>
                        <span class="text-[11px] text-slate-500 font-medium whitespace-nowrap">vantaivanthieu.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm dịch vụ / loại xe -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-3">
                    <div class="relative flex items-center w-full">
                        <input
                            id="searchInput"
                            type="text"
                            placeholder="Tìm xe tải 500kg, 1 tấn, chuyển trọ..."
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 flex items-center justify-center bg-brand-primary hover:bg-brand-dark text-white rounded-md transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
                            </svg>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng / Giỏ đặt dịch vụ chuẩn Flatsome -->
                <button id="openCartBtn" type="button"
                    class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-lg border border-slate-200 hover:border-brand-primary text-brand-primary hover:bg-brand-light transition shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                    </svg>
                    <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ dịch vụ</span>
                    <span id="cartCountBadge"
                        class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold text-white bg-brand-accent rounded-full">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG 2: Thanh Danh Mục (Chữ nhỏ gọn, viết liền 1 hàng không xuống dòng, có nút Dropdown) -->
        <nav aria-label="Danh mục chính" class="bg-brand-primary text-white border-t border-blue-900/40 w-full">
            <div class="vt-container">

                <!-- DANH MỤC TRÊN MÁY TÍNH (1 hàng liền mạch, chữ nhỏ gọn, dropdown mượt) -->
                <ul class="hidden lg:flex items-center justify-center flex-nowrap gap-1 xl:gap-3 py-0 w-full">
                    <li class="shrink-0">
                        <a href="#trang-chu"
                           class="inline-flex items-center px-3 py-2.5 text-[12.5px] xl:text-[13px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-white/10 transition rounded">
                            TRANG CHỦ
                        </a>
                    </li>

                    <!-- Dropdown DỊCH VỤ -->
                    <li class="relative desktop-dropdown shrink-0">
                        <button type="button" onclick="toggleDesktopDropdown(this)"
                            class="inline-flex items-center gap-1 px-3 py-2.5 text-[12.5px] xl:text-[13px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-white/10 transition rounded">
                            <span>DỊCH VỤ</span>
                            <svg class="w-3.5 h-3.5 opacity-85" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </button>
                        <div class="desktop-dropdown-menu absolute left-0 top-full pt-1 w-72 z-50">
                            <ul class="bg-white text-slate-700 rounded-lg shadow-xl border border-slate-200 py-1.5 text-[13px]">
                                <li><a href="#dich-vu" onclick="filterServices('thue-xe')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary font-medium transition">Thuê xe tải chở đồ</a></li>
                                <li><a href="#dich-vu" onclick="filterServices('chuyen-tro')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary font-medium transition">Chuyển trọ trọn gói (A-Z)</a></li>
                                <li><a href="#dich-vu" onclick="filterServices('sinh-vien')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary font-medium transition">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                                <li><a href="#dich-vu" onclick="filterServices('chuyen-nha')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary font-medium transition">Chuyển nhà / Căn hộ chung cư</a></li>
                                <li><a href="#dich-vu" onclick="filterServices('van-phong')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary font-medium transition">Chuyển văn phòng nhỏ</a></li>
                                <li><a href="#dich-vu" onclick="filterServices('boc-xep')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary font-medium transition">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                            </ul>
                        </div>
                    </li>

                    <!-- Dropdown BẢNG GIÁ -->
                    <li class="relative desktop-dropdown shrink-0">
                        <button type="button" onclick="toggleDesktopDropdown(this)"
                            class="inline-flex items-center gap-1 px-3 py-2.5 text-[12.5px] xl:text-[13px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-white/10 transition rounded">
                            <span>BẢNG GIÁ</span>
                            <svg class="w-3.5 h-3.5 opacity-85" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </button>
                        <div class="desktop-dropdown-menu absolute left-0 top-full pt-1 w-80 z-50">
                            <ul class="bg-white text-slate-700 rounded-lg shadow-xl border border-slate-200 py-1.5 text-[13px]">
                                <li><a href="#bang-gia" onclick="switchPriceTab('tab-xe')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary font-medium transition">Bảng giá thuê xe theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn...)</a></li>
                                <li><a href="#bang-gia" onclick="switchPriceTab('tab-tro')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary font-medium transition">Bảng giá gói chuyển trọ trọn gói</a></li>
                                <li><a href="#bang-gia" onclick="switchPriceTab('tab-phuphi')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary font-medium transition">Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu)</a></li>
                            </ul>
                        </div>
                    </li>

                    <li class="shrink-0">
                        <a href="#quy-trinh"
                           class="inline-flex items-center px-3 py-2.5 text-[12.5px] xl:text-[13px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-white/10 transition rounded">
                            QUY TRÌNH
                        </a>
                    </li>

                    <li class="shrink-0">
                        <a href="#tin-tuc"
                           class="inline-flex items-center px-3 py-2.5 text-[12.5px] xl:text-[13px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-white/10 transition rounded">
                            TIN TỨC
                        </a>
                    </li>

                    <li class="shrink-0">
                        <a href="#lien-he"
                           class="inline-flex items-center px-3 py-2.5 text-[12.5px] xl:text-[13px] font-semibold tracking-wide uppercase whitespace-nowrap hover:bg-white/10 transition rounded">
                            LIÊN HỆ
                        </a>
                    </li>
                </ul>

                <!-- THANH DANH MỤC GỌN TRÊN ĐIỆN THOẠI (Có nút Dropdown nhanh cho Dịch vụ & Bảng giá) -->
                <div class="lg:hidden flex items-center justify-between gap-1 py-1.5 w-full">
                    <div class="flex items-center gap-1 overflow-x-auto no-scrollbar w-full">
                        <a href="#trang-chu" class="px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Trang chủ</a>
                        <button type="button" onclick="toggleMobileQuickDropdown('mobileServiceDrop')"
                            class="inline-flex items-center gap-0.5 px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">
                            Dịch vụ
                            <svg class="w-3 h-3" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </button>
                        <button type="button" onclick="toggleMobileQuickDropdown('mobilePriceDrop')"
                            class="inline-flex items-center gap-0.5 px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">
                            Bảng giá
                            <svg class="w-3 h-3" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </button>
                        <a href="#quy-trinh" class="px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Quy trình</a>
                        <a href="#tin-tuc" class="px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Tin tức</a>
                        <a href="#lien-he" class="px-2 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Liên hệ</a>
                    </div>
                </div>
            </div>

            <!-- Dropdown nhanh DỊCH VỤ trên điện thoại -->
            <div id="mobileServiceDrop" class="hidden lg:hidden bg-white text-slate-800 border-t border-slate-200 shadow-lg">
                <ul class="divide-y divide-slate-100 text-xs">
                    <li><a href="#dich-vu" onclick="filterServices('thue-xe'); closeAllMobileDropdowns();" class="block px-4 py-2.5 font-medium hover:bg-brand-light">Thuê xe tải chở đồ</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('chuyen-tro'); closeAllMobileDropdowns();" class="block px-4 py-2.5 font-medium hover:bg-brand-light">Chuyển trọ trọn gói (A-Z)</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('sinh-vien'); closeAllMobileDropdowns();" class="block px-4 py-2.5 font-medium hover:bg-brand-light">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('chuyen-nha'); closeAllMobileDropdowns();" class="block px-4 py-2.5 font-medium hover:bg-brand-light">Chuyển nhà / Căn hộ chung cư</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('van-phong'); closeAllMobileDropdowns();" class="block px-4 py-2.5 font-medium hover:bg-brand-light">Chuyển văn phòng nhỏ</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('boc-xep'); closeAllMobileDropdowns();" class="block px-4 py-2.5 font-medium hover:bg-brand-light">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                </ul>
            </div>

            <!-- Dropdown nhanh BẢNG GIÁ trên điện thoại -->
            <div id="mobilePriceDrop" class="hidden lg:hidden bg-white text-slate-800 border-t border-slate-200 shadow-lg">
                <ul class="divide-y divide-slate-100 text-xs">
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-xe'); closeAllMobileDropdowns();" class="block px-4 py-2.5 font-medium hover:bg-brand-light">Bảng giá thuê xe theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn...)</a></li>
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-tro'); closeAllMobileDropdowns();" class="block px-4 py-2.5 font-medium hover:bg-brand-light">Bảng giá gói chuyển trọ trọn gói</a></li>
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-phuphi'); closeAllMobileDropdowns();" class="block px-4 py-2.5 font-medium hover:bg-brand-light">Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu)</a></li>
                </ul>
            </div>
        </nav>
    </header>

    <!-- ==================== DRAWER MENU ĐIỆN THOẠI (CÓ DROPDOWN) ==================== -->
    <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer"
        class="fixed top-0 left-0 h-full w-[82%] max-w-[300px] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
            <span class="text-sm font-bold tracking-wide uppercase">Danh mục Vận Tải Văn Thiệu</span>
            <button id="closeDrawerBtn" type="button" aria-label="Đóng menu" class="p-1 rounded hover:bg-white/15">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm">
            <a href="#trang-chu" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">TRANG CHỦ</a>

            <!-- Accordion DỊCH VỤ -->
            <div>
                <button type="button" onclick="toggleDrawerSub('drawerServiceSub', this)"
                    class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">
                    <span>DỊCH VỤ</span>
                    <svg class="w-4 h-4 transition-transform duration-200" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <ul id="drawerServiceSub" class="hidden bg-slate-50 text-xs text-slate-700 divide-y divide-slate-100">
                    <li><a href="#dich-vu" onclick="filterServices('thue-xe'); closeMobileDrawer();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Thuê xe tải chở đồ</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('chuyen-tro'); closeMobileDrawer();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Chuyển trọ trọn gói (A-Z)</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('sinh-vien'); closeMobileDrawer();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('chuyen-nha'); closeMobileDrawer();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Chuyển nhà / Căn hộ chung cư</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('van-phong'); closeMobileDrawer();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Chuyển văn phòng nhỏ</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('boc-xep'); closeMobileDrawer();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                </ul>
            </div>

            <!-- Accordion BẢNG GIÁ -->
            <div>
                <button type="button" onclick="toggleDrawerSub('drawerPriceSub', this)"
                    class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">
                    <span>BẢNG GIÁ</span>
                    <svg class="w-4 h-4 transition-transform duration-200" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <ul id="drawerPriceSub" class="hidden bg-slate-50 text-xs text-slate-700 divide-y divide-slate-100">
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-xe'); closeMobileDrawer();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Bảng giá thuê xe theo tải trọng</a></li>
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-tro'); closeMobileDrawer();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Bảng giá gói chuyển trọ trọn gói</a></li>
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-phuphi'); closeMobileDrawer();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Phụ phí (phí chờ, đi tỉnh, lên lầu)</a></li>
                </ul>
            </div>

            <a href="#quy-trinh" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">QUY TRÌNH</a>
            <a href="#tin-tuc" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">TIN TỨC</a>
            <a href="#lien-he" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">LIÊN HỆ</a>
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-primary">Vận Tải Văn Thiệu Đà Nẵng</p>
            <p>101 Ngô Trí Hòa, Sơn Trà, Đà Nẵng</p>
            <p>Hotline / Zalo: <a href="tel:0905696408" class="font-bold text-brand-accent">0905.696.408</a></p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH TRANG CHỦ ==================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (PC: 1920x1000, MOBILE: 300x250, TỰ TRƯỢT 3 GIÂY) -->
        <section class="vt-container pt-2 pb-4 md:pt-3 md:pb-6">
            <div id="heroSlider" class="hero-banner-frame rounded-xl shadow-md bg-brand-dark select-none">
                <div id="bannerTrack" class="banner-track">

                    <!-- BANNER 1: Dịch vụ xe tải chở đồ & chuyển trọ trọn gói -->
                    <div class="banner-slide">
                        <img
                            src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w1920"
                            alt="Vận Tải Văn Thiệu - Cho thuê xe tải chở đồ Đà Nẵng"
                            data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                            data-fallback="VAN TAI VAN THIEU"
                            onerror="handleDriveImgError(this)"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                        >
                        <!-- Lớp phủ màu đậm giúp chữ nổi bật và rõ ràng tuyệt đối -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#071A42]/92 via-[#0A255B]/84 to-[#071A42]/75"></div>

                        <!-- Nội dung chữ cách xa viền banner, đảm bảo nằm trọn bên trong trên cả Mobile 300x250 & PC 1920x1000 -->
                        <div class="relative z-10 h-full w-full flex items-center justify-center px-9 py-6 sm:px-14 md:px-20 lg:px-28">
                            <div class="w-full max-w-4xl text-center md:text-left space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[11px] sm:text-xs md:text-sm font-bold tracking-widest uppercase text-amber-400">
                                    VẬN TẢI VĂN THIỆU ĐÀ NẴNG
                                </p>
                                <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight drop-shadow">
                                    THUÊ XE TẢI CHỞ ĐỒ &amp; CHUYỂN TRỌ TRỌN GÓI
                                </h1>
                                <p class="text-[11px] sm:text-sm md:text-lg text-slate-100 leading-relaxed max-w-2xl mx-auto md:mx-0">
                                    Xe tải 500kg – 2 tấn có mặt sau 15 phút. Bốc xếp, tháo lắp nội thất cẩn thận, báo giá minh bạch không phát sinh.
                                </p>
                                <div class="pt-1 sm:pt-2 flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                    <a href="#bao-gia-nhanh"
                                        class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide bg-brand-accent hover:bg-brand-accentHover text-white rounded-lg shadow-lg transition">
                                        Nhận báo giá ngay
                                    </a>
                                    <a href="#bang-gia"
                                        class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide bg-white/15 hover:bg-white/25 text-white border border-white/50 rounded-lg transition">
                                        Xem bảng giá
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2: Chuyển nhà chung cư, chuyển phòng trọ sinh viên giá rẻ -->
                    <div class="banner-slide">
                        <img
                            src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w1920"
                            alt="Chuyển trọ sinh viên giá rẻ & chuyển nhà trọn gói Đà Nẵng"
                            data-drive-id="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                            data-fallback="CHUYEN TRO TRON GOI"
                            onerror="handleDriveImgError(this)"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                        >
                        <!-- Lớp phủ màu đậm tương đồng để đọc rõ chữ trên mọi kích thước -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#081C44]/92 via-[#0C2B69]/84 to-[#081C44]/75"></div>

                        <div class="relative z-10 h-full w-full flex items-center justify-center px-9 py-6 sm:px-14 md:px-20 lg:px-28">
                            <div class="w-full max-w-4xl text-center md:text-left space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[11px] sm:text-xs md:text-sm font-bold tracking-widest uppercase text-amber-400">
                                    PHỤC VỤ 24/7 TẠI ĐÀ NẴNG &amp; ĐI TỈNH
                                </p>
                                <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight drop-shadow">
                                    CHUYỂN TRỌ SINH VIÊN &amp; CHUYỂN NHÀ A–Z
                                </h2>
                                <p class="text-[11px] sm:text-sm md:text-lg text-slate-100 leading-relaxed max-w-2xl mx-auto md:mx-0">
                                    Hỗ trợ đóng gói, tháo lắp giường tủ, bưng bê lên lầu an toàn. Ưu đãi tiết kiệm đến 20% cho sinh viên &amp; hộ gia đình.
                                </p>
                                <div class="pt-1 sm:pt-2 flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                    <a href="#dich-vu"
                                        class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide bg-brand-accent hover:bg-brand-accentHover text-white rounded-lg shadow-lg transition">
                                        Xem dịch vụ
                                    </a>
                                    <a href="tel:0905696408"
                                        class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide bg-white/15 hover:bg-white/25 text-white border border-white/50 rounded-lg transition">
                                        Hotline: 0905.696.408
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng Trái / Phải đặt sát mép ngoài, không đè chữ -->
                <button id="prevSlideBtn" type="button" aria-label="Banner trước"
                    class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-accent text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                    </svg>
                </button>
                <button id="nextSlideBtn" type="button" aria-label="Banner sau"
                    class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-accent text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                    </svg>
                </button>

                <!-- Dấu chấm chỉ báo slide -->
                <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" data-slide-dot="0" aria-label="Slide 1"
                        class="banner-dot w-6 h-1.5 rounded-full bg-brand-accent transition-all"></button>
                    <button type="button" data-slide-dot="1" aria-label="Slide 2"
                        class="banner-dot w-2.5 h-1.5 rounded-full bg-white/60 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- SECTION 2: DANH MỤC DỊCH VỤ CHÍNH (GỌN GÀNG, CHỮ NHỎ CHUẨN FLATSOME) -->
        <section class="vt-container py-3 md:py-5">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary tracking-wide">Danh mục dịch vụ</h2>
                <button type="button" onclick="filterServices('all')" class="text-xs font-semibold text-brand-accent hover:underline pb-2">
                    Xem tất cả
                </button>
            </div>

            <!-- 6 Danh mục dịch vụ hiển thị 2 cột trên điện thoại, 3 cột tablet, 6 cột máy tính -->
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5 sm:gap-3">
                <button type="button" onclick="filterServices('thue-xe')" data-cat-btn="thue-xe"
                    class="cat-card group text-left bg-white border border-slate-200 hover:border-brand-primary rounded-lg overflow-hidden shadow-sm transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w600"
                             alt="Thuê xe tải chở đồ" data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I" data-fallback="THUE XE TAI"
                             onerror="handleDriveImgError(this)"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 text-center">
                        <h3 class="text-[12px] sm:text-[12.5px] font-semibold text-slate-800 group-hover:text-brand-primary leading-snug break-words">
                            Thuê xe tải chở đồ
                        </h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('chuyen-tro')" data-cat-btn="chuyen-tro"
                    class="cat-card group text-left bg-white border border-slate-200 hover:border-brand-primary rounded-lg overflow-hidden shadow-sm transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w600"
                             alt="Chuyển trọ trọn gói (A-Z)" data-drive-id="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0" data-fallback="CHUYEN TRO A-Z"
                             onerror="handleDriveImgError(this)"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 text-center">
                        <h3 class="text-[12px] sm:text-[12.5px] font-semibold text-slate-800 group-hover:text-brand-primary leading-snug break-words">
                            Chuyển trọ trọn gói (A-Z)
                        </h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('sinh-vien')" data-cat-btn="sinh-vien"
                    class="cat-card group text-left bg-white border border-slate-200 hover:border-brand-primary rounded-lg overflow-hidden shadow-sm transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt=w600"
                             alt="Chuyển phòng trọ sinh viên (Giá rẻ)" data-drive-id="1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt" data-fallback="TRO SINH VIEN"
                             onerror="handleDriveImgError(this)"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 text-center">
                        <h3 class="text-[12px] sm:text-[12.5px] font-semibold text-slate-800 group-hover:text-brand-primary leading-snug break-words">
                            Chuyển phòng trọ sinh viên (Giá rẻ)
                        </h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('chuyen-nha')" data-cat-btn="chuyen-nha"
                    class="cat-card group text-left bg-white border border-slate-200 hover:border-brand-primary rounded-lg overflow-hidden shadow-sm transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n=w600"
                             alt="Chuyển nhà / Căn hộ chung cư" data-drive-id="1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n" data-fallback="CHUYEN NHA"
                             onerror="handleDriveImgError(this)"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 text-center">
                        <h3 class="text-[12px] sm:text-[12.5px] font-semibold text-slate-800 group-hover:text-brand-primary leading-snug break-words">
                            Chuyển nhà / Căn hộ chung cư
                        </h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('van-phong')" data-cat-btn="van-phong"
                    class="cat-card group text-left bg-white border border-slate-200 hover:border-brand-primary rounded-lg overflow-hidden shadow-sm transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN=w600"
                             alt="Chuyển văn phòng nhỏ" data-drive-id="14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN" data-fallback="VAN PHONG"
                             onerror="handleDriveImgError(this)"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 text-center">
                        <h3 class="text-[12px] sm:text-[12.5px] font-semibold text-slate-800 group-hover:text-brand-primary leading-snug break-words">
                            Chuyển văn phòng nhỏ
                        </h3>
                    </div>
                </button>

                <button type="button" onclick="filterServices('boc-xep')" data-cat-btn="boc-xep"
                    class="cat-card group text-left bg-white border border-slate-200 hover:border-brand-primary rounded-lg overflow-hidden shadow-sm transition">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D=w600"
                             alt="Dịch vụ bốc xếp / Tháo lắp nội thất" data-drive-id="1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D" data-fallback="BOC XEP"
                             onerror="handleDriveImgError(this)"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="p-2 text-center">
                        <h3 class="text-[12px] sm:text-[12.5px] font-semibold text-slate-800 group-hover:text-brand-primary leading-snug break-words">
                            Dịch vụ bốc xếp / Tháo lắp nội thất
                        </h3>
                    </div>
                </button>
            </div>
        </section>

        <!-- SECTION 3: SẢN PHẨM / GÓI DỊCH VỤ CHUẨN FLATSOME (2 CỘT MOBILE, % GIẢM GIÁ GÓC TRÁI TRÊN) -->
        <section id="dich-vu" class="bg-slate-50 border-y border-slate-200/80 py-6 md:py-8">
            <div class="vt-container">
                <div class="flatsome-section-title flex-wrap gap-2">
                    <h2 id="serviceSectionHeading" class="text-sm sm:text-base font-bold uppercase text-brand-primary tracking-wide">
                        Dịch vụ vận chuyển &amp; Thuê xe tải
                    </h2>
                    <div class="flex items-center gap-2 pb-2">
                        <span id="serviceResultCount" class="text-xs text-slate-500"></span>
                        <button id="resetFilterBtn" type="button" onclick="filterServices('all')"
                            class="hidden text-xs font-semibold text-brand-accent hover:underline">
                            Hiện tất cả
                        </button>
                    </div>
                </div>

                <!-- Bộ lọc nhanh gọn nhẹ chuẩn Flatsome -->
                <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-3 mb-2">
                    <button type="button" onclick="filterServices('all')" data-pill="all"
                        class="filter-pill px-3 py-1.5 text-xs font-semibold rounded-full bg-brand-primary text-white whitespace-nowrap shrink-0 transition">
                        Tất cả
                    </button>
                    <button type="button" onclick="filterServices('thue-xe')" data-pill="thue-xe"
                        class="filter-pill px-3 py-1.5 text-xs font-semibold rounded-full bg-white border border-slate-300 text-slate-700 hover:border-brand-primary whitespace-nowrap shrink-0 transition">
                        Thuê xe tải chở đồ
                    </button>
                    <button type="button" onclick="filterServices('chuyen-tro')" data-pill="chuyen-tro"
                        class="filter-pill px-3 py-1.5 text-xs font-semibold rounded-full bg-white border border-slate-300 text-slate-700 hover:border-brand-primary whitespace-nowrap shrink-0 transition">
                        Chuyển trọ trọn gói
                    </button>
                    <button type="button" onclick="filterServices('sinh-vien')" data-pill="sinh-vien"
                        class="filter-pill px-3 py-1.5 text-xs font-semibold rounded-full bg-white border border-slate-300 text-slate-700 hover:border-brand-primary whitespace-nowrap shrink-0 transition">
                        Trọ sinh viên giá rẻ
                    </button>
                    <button type="button" onclick="filterServices('chuyen-nha')" data-pill="chuyen-nha"
                        class="filter-pill px-3 py-1.5 text-xs font-semibold rounded-full bg-white border border-slate-300 text-slate-700 hover:border-brand-primary whitespace-nowrap shrink-0 transition">
                        Chuyển nhà / Chung cư
                    </button>
                    <button type="button" onclick="filterServices('van-phong')" data-pill="van-phong"
                        class="filter-pill px-3 py-1.5 text-xs font-semibold rounded-full bg-white border border-slate-300 text-slate-700 hover:border-brand-primary whitespace-nowrap shrink-0 transition">
                        Chuyển văn phòng nhỏ
                    </button>
                    <button type="button" onclick="filterServices('boc-xep')" data-pill="boc-xep"
                        class="filter-pill px-3 py-1.5 text-xs font-semibold rounded-full bg-white border border-slate-300 text-slate-700 hover:border-brand-primary whitespace-nowrap shrink-0 transition">
                        Bốc xếp / Tháo lắp
                    </button>
                </div>

                <!-- Lưới sản phẩm dịch vụ: 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
                <div id="serviceProductGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                    <!-- Nội dung được render tự động qua JavaScript để đồng bộ tìm kiếm, lọc và giỏ hàng -->
                </div>
            </div>
        </section>

        <!-- SECTION 4: BẢNG GIÁ CHI TIẾT (3 TAB CHUẨN UX BUILDER FLATSOME) -->
        <section id="bang-gia" class="vt-container py-7 md:py-10">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary tracking-wide">Bảng giá dịch vụ Vận Tải Văn Thiệu</h2>
            </div>

            <!-- Nút chuyển đổi 3 nhóm bảng giá -->
            <div class="flex flex-wrap gap-2 mb-4">
                <button type="button" data-price-tab="tab-xe" onclick="switchPriceTab('tab-xe')"
                    class="price-tab-btn px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-lg bg-brand-primary text-white transition">
                    Bảng giá thuê xe theo tải trọng
                </button>
                <button type="button" data-price-tab="tab-tro" onclick="switchPriceTab('tab-tro')"
                    class="price-tab-btn px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
                    Bảng giá gói chuyển trọ trọn gói
                </button>
                <button type="button" data-price-tab="tab-phuphi" onclick="switchPriceTab('tab-phuphi')"
                    class="price-tab-btn px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
                    Phụ phí (phí chờ, đi tỉnh, lên lầu)
                </button>
            </div>

            <!-- TAB 1: Bảng giá thuê xe theo tải trọng -->
            <div id="tab-xe" class="price-tab-panel bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm">
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-brand-primary text-white">
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Loại xe tải</th>
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Kích thước thùng (D×R×C)</th>
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Giá nội thành (&lt;10km)</th>
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Km tiếp theo</th>
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Phù hợp vận chuyển</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-brand-light/40">
                                <td class="px-3 py-3 font-bold text-brand-primary">Xe tải 500kg</td>
                                <td class="px-3 py-3">2.1m × 1.3m × 1.3m</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">250.000đ – 300.000đ</td>
                                <td class="px-3 py-3">12.000đ/km</td>
                                <td class="px-3 py-3 text-slate-600">Chuyển trọ sinh viên, ít đồ, kiệt nhỏ</td>
                            </tr>
                            <tr class="hover:bg-brand-light/40 bg-slate-50/60">
                                <td class="px-3 py-3 font-bold text-brand-primary">Xe tải 1 tấn</td>
                                <td class="px-3 py-3">3.0m × 1.6m × 1.6m</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">350.000đ – 420.000đ</td>
                                <td class="px-3 py-3">14.000đ/km</td>
                                <td class="px-3 py-3 text-slate-600">Phòng trọ đầy đủ tủ lạnh, máy giặt, nệm</td>
                            </tr>
                            <tr class="hover:bg-brand-light/40">
                                <td class="px-3 py-3 font-bold text-brand-primary">Xe tải 1.5 tấn</td>
                                <td class="px-3 py-3">3.5m × 1.7m × 1.7m</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">450.000đ – 550.000đ</td>
                                <td class="px-3 py-3">15.000đ/km</td>
                                <td class="px-3 py-3 text-slate-600">Căn hộ 1–2 PN, chở hàng đại lý, nội thất</td>
                            </tr>
                            <tr class="hover:bg-brand-light/40 bg-slate-50/60">
                                <td class="px-3 py-3 font-bold text-brand-primary">Xe tải 2 tấn</td>
                                <td class="px-3 py-3">4.2m × 1.8m × 1.8m</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">550.000đ – 680.000đ</td>
                                <td class="px-3 py-3">18.000đ/km</td>
                                <td class="px-3 py-3 text-slate-600">Chuyển nhà nguyên căn, văn phòng, đi tỉnh</td>
                            </tr>
                            <tr class="hover:bg-brand-light/40">
                                <td class="px-3 py-3 font-bold text-brand-primary">Xe tải 2.5 tấn – 3.5 tấn</td>
                                <td class="px-3 py-3">4.3m – 5.2m × 1.9m × 1.9m</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">700.000đ – 950.000đ</td>
                                <td class="px-3 py-3">20.000đ/km</td>
                                <td class="px-3 py-3 text-slate-600">Hàng số lượng lớn, kho xưởng, liên tỉnh</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- TAB 2: Bảng giá gói chuyển trọ trọn gói -->
            <div id="tab-tro" class="price-tab-panel hidden bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm">
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-brand-primary text-white">
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Gói chuyển trọ</th>
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Hạng mục bao gồm</th>
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Loại xe sử dụng</th>
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Giá trọn gói tham khảo</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-brand-light/40">
                                <td class="px-3 py-3 font-bold text-brand-primary">Gói Sinh Viên Tiết Kiệm</td>
                                <td class="px-3 py-3 text-slate-600">Xe tải + Tài xế hỗ trợ sắp xếp đồ gọn lên thùng xe</td>
                                <td class="px-3 py-3">Xe 500kg</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">290.000đ – 380.000đ</td>
                            </tr>
                            <tr class="hover:bg-brand-light/40 bg-slate-50/60">
                                <td class="px-3 py-3 font-bold text-brand-primary">Gói Trọ Trọn Gói Tiêu Chuẩn</td>
                                <td class="px-3 py-3 text-slate-600">Xe tải + 2 nhân viên bốc xếp tận phòng 2 đầu + bọc màng PE</td>
                                <td class="px-3 py-3">Xe 1 tấn</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">550.000đ – 750.000đ</td>
                            </tr>
                            <tr class="hover:bg-brand-light/40">
                                <td class="px-3 py-3 font-bold text-brand-primary">Gói Trọn Gói A–Z Tháo Lắp</td>
                                <td class="px-3 py-3 text-slate-600">Đóng gói, tháo lắp giường tủ/máy giặt, bốc xếp &amp; sắp đặt phòng mới</td>
                                <td class="px-3 py-3">Xe 1.5 tấn</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">750.000đ – 1.200.000đ</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- TAB 3: Phụ phí minh bạch -->
            <div id="tab-phuphi" class="price-tab-panel hidden bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm">
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-brand-primary text-white">
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Loại phụ phí</th>
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Đơn giá áp dụng</th>
                                <th class="px-3 py-3 font-semibold whitespace-nowrap">Ghi chú minh bạch</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-brand-light/40">
                                <td class="px-3 py-3 font-bold text-brand-primary">Phí chờ xe</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">60.000đ – 80.000đ / giờ</td>
                                <td class="px-3 py-3 text-slate-600">Miễn phí 45 phút đầu chờ bốc xếp đồ đạc</td>
                            </tr>
                            <tr class="hover:bg-brand-light/40 bg-slate-50/60">
                                <td class="px-3 py-3 font-bold text-brand-primary">Phí đi tỉnh (Quảng Nam, Huế, Quảng Ngãi...)</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">12.000đ – 18.000đ / km</td>
                                <td class="px-3 py-3 text-slate-600">Giảm đến 50% cước chiều về khi đi 2 chiều trong ngày</td>
                            </tr>
                            <tr class="hover:bg-brand-light/40">
                                <td class="px-3 py-3 font-bold text-brand-primary">Phí bưng bê lên lầu (không thang máy)</td>
                                <td class="px-3 py-3 font-bold text-brand-sale">50.000đ – 100.000đ / tầng</td>
                                <td class="px-3 py-3 text-slate-600">Báo trước rõ ràng theo khối lượng đồ nặng &amp; độ sâu kiệt</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- SECTION 5: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN (4 BƯỚC ĐƠN GIẢN CHUẨN UX BUILDER) -->
        <section id="quy-trinh" class="bg-brand-light/60 border-y border-slate-200 py-7 md:py-10">
            <div class="vt-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary tracking-wide">
                        Quy trình đặt xe &amp; Vận chuyển
                    </h2>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm flex flex-col gap-2">
                        <div class="w-9 h-9 rounded-full bg-brand-primary text-white font-bold text-sm flex items-center justify-center">01</div>
                        <h3 class="text-sm font-bold text-slate-800">Tiếp nhận thông tin</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Khách hàng gọi <strong>0905.696.408</strong>, nhắn Zalo hoặc gửi form báo giá với địa điểm đi – đến và danh sách đồ đạc.
                        </p>
                    </div>
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm flex flex-col gap-2">
                        <div class="w-9 h-9 rounded-full bg-brand-primary text-white font-bold text-sm flex items-center justify-center">02</div>
                        <h3 class="text-sm font-bold text-slate-800">Tư vấn xe &amp; Báo giá chốt</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Tư vấn tải trọng xe tiết kiệm nhất (500kg – 2 tấn), báo giá trọn gói rõ ràng trước khi xe xuất bến.
                        </p>
                    </div>
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm flex flex-col gap-2">
                        <div class="w-9 h-9 rounded-full bg-brand-primary text-white font-bold text-sm flex items-center justify-center">03</div>
                        <h3 class="text-sm font-bold text-slate-800">Đóng gói &amp; Vận chuyển</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Xe có mặt đúng giờ, đội ngũ tháo lắp nội thất, bọc lót cẩn thận và vận chuyển an toàn đến địa chỉ mới.
                        </p>
                    </div>
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm flex flex-col gap-2">
                        <div class="w-9 h-9 rounded-full bg-brand-accent text-white font-bold text-sm flex items-center justify-center">04</div>
                        <h3 class="text-sm font-bold text-slate-800">Nghiệm thu &amp; Thanh toán</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Sắp đặt đồ theo yêu cầu, khách hàng kiểm tra nguyên vẹn tài sản rồi mới tiến hành thanh toán đúng báo giá.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 6: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
        <section id="bao-gia-nhanh" class="vt-container py-7 md:py-10">
            <div class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
                <div class="grid grid-cols-1 lg:grid-cols-12">
                    <!-- Cột thông tin hỗ trợ -->
                    <div class="lg:col-span-5 bg-brand-primary text-white p-5 sm:p-7 flex flex-col justify-between gap-4">
                        <div class="space-y-3">
                            <h2 class="text-lg sm:text-xl font-extrabold uppercase tracking-wide">
                                Form yêu cầu &amp; Báo giá nhanh
                            </h2>
                            <p class="text-xs sm:text-sm text-blue-100 leading-relaxed">
                                Điền nhanh thông tin tuyến đường và dịch vụ cần thuê, đội ngũ Vận Tải Văn Thiệu sẽ liên hệ báo giá chính xác chỉ sau 3 phút.
                            </p>
                            <ul class="space-y-2 text-xs sm:text-sm pt-2">
                                <li class="flex items-start gap-2">
                                    <span class="text-amber-400 font-bold">✓</span>
                                    <span>Xe luôn sẵn tại Sơn Trà, Hải Châu, Thanh Khê, Liên Chiểu, Cẩm Lệ, Ngũ Hành Sơn</span>
                                </li>
                                <li class="flex items-start gap-2">
                                    <span class="text-amber-400 font-bold">✓</span>
                                    <span>Hỗ trợ bốc xếp, tháo lắp giường tủ, máy lạnh chuyên nghiệp</span>
                                </li>
                                <li class="flex items-start gap-2">
                                    <span class="text-amber-400 font-bold">✓</span>
                                    <span>Báo giá rõ ràng 1 lần, không phát sinh chi phí ẩn</span>
                                </li>
                            </ul>
                        </div>
                        <div class="pt-4 border-t border-white/20 text-xs sm:text-sm space-y-1">
                            <p class="text-blue-200">Địa chỉ bãi xe &amp; văn phòng:</p>
                            <p class="font-semibold">101 Ngô Trí Hòa, Sơn Trà, Đà Nẵng</p>
                            <p class="text-blue-200 pt-1">Hotline / Zalo hỗ trợ 24/7:</p>
                            <a href="tel:0905696408" class="text-lg font-extrabold text-amber-400 hover:underline">0905.696.408</a>
                        </div>
                    </div>

                    <!-- Cột biểu mẫu báo giá -->
                    <div class="lg:col-span-7 p-5 sm:p-7">
                        <form id="quoteForm" class="space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="Ví dụ: 0905..."
                                        class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Chọn dịch vụ cần thuê</label>
                                    <select id="qService"
                                        class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ</option>
                                        <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                                        <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                                        <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                                        <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                                        <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qTruck" class="block text-xs font-semibold text-slate-700 mb-1">Loại xe dự kiến</label>
                                    <select id="qTruck"
                                        class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Xe tải 500kg">Xe tải 500kg</option>
                                        <option value="Xe tải 1 tấn">Xe tải 1 tấn</option>
                                        <option value="Xe tải 1.5 tấn">Xe tải 1.5 tấn</option>
                                        <option value="Xe tải 2 tấn">Xe tải 2 tấn</option>
                                        <option value="Cần tư vấn chọn xe phù hợp">Cần tư vấn chọn xe phù hợp</option>
                                    </select>
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qFrom" class="block text-xs font-semibold text-slate-700 mb-1">Địa chỉ điểm đi</label>
                                    <input id="qFrom" type="text" placeholder="Ví dụ: Sơn Trà, Đà Nẵng"
                                        class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="qTo" class="block text-xs font-semibold text-slate-700 mb-1">Địa chỉ điểm đến</label>
                                    <input id="qTo" type="text" placeholder="Ví dụ: Hải Châu, Đà Nẵng"
                                        class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú đồ đạc &amp; thời gian chuyển</label>
                                <textarea id="qNote" rows="3" placeholder="Ví dụ: 1 tủ lạnh, 1 máy giặt, 5 thùng đồ, tầng 2 không thang máy..."
                                    class="w-full p-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                            </div>

                            <!-- Thông báo kết quả gửi form -->
                            <div id="quoteSuccessBox" class="hidden p-3.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm"></div>

                            <button type="submit"
                                class="w-full sm:w-auto px-7 py-2.5 bg-brand-accent hover:bg-brand-accentHover text-white text-sm font-bold uppercase tracking-wide rounded-lg shadow transition">
                                Gửi yêu cầu báo giá
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 7: DANH MỤC CÁC BÀI VIẾT TIN TỨC TRANG CHỦ -->
        <section id="tin-tuc" class="bg-slate-50 border-t border-slate-200 py-7 md:py-10">
            <div class="vt-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary tracking-wide">
                        Tin tức &amp; Kinh nghiệm vận chuyển
                    </h2>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <!-- Bài viết 1 -->
                    <article class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76=w800"
                                 alt="Kinh nghiệm chuyển phòng trọ sinh viên Đà Nẵng tiết kiệm"
                                 data-drive-id="1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76"
                                 data-fallback="TIN TUC 1"
                                 onerror="handleDriveImgError(this)"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-300">
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between gap-2">
                            <div class="space-y-1.5">
                                <span class="text-[11px] text-slate-400 font-medium">Kinh nghiệm chuyển trọ</span>
                                <h3 class="text-sm font-bold text-slate-800 hover:text-brand-primary leading-snug">
                                    Kinh nghiệm chuyển phòng trọ sinh viên Đà Nẵng tiết kiệm, không phát sinh chi phí
                                </h3>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    Hướng dẫn phân loại đồ đạc gọn gàng, chọn khung giờ xe chạy thuận tiện và đặt xe tải 500kg phù hợp giúp tiết kiệm đến 30% chi phí.
                                </p>
                            </div>
                            <button type="button" onclick="openArticleModal(0)"
                                class="self-start text-xs font-bold text-brand-primary hover:text-brand-accent pt-1">
                                Đọc chi tiết →
                            </button>
                        </div>
                    </article>

                    <!-- Bài viết 2 -->
                    <article class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0=w800"
                                 alt="Cách chọn xe tải 500kg, 1 tấn, 1.5 tấn, 2 tấn phù hợp"
                                 data-drive-id="1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0"
                                 data-fallback="TIN TUC 2"
                                 onerror="handleDriveImgError(this)"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-300">
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between gap-2">
                            <div class="space-y-1.5">
                                <span class="text-[11px] text-slate-400 font-medium">Tư vấn thuê xe tải</span>
                                <h3 class="text-sm font-bold text-slate-800 hover:text-brand-primary leading-snug">
                                    Cách chọn tải trọng xe tải 500kg, 1 tấn, 1.5 tấn, 2 tấn đúng nhu cầu chuyển nhà
                                </h3>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    Biết rõ kích thước thùng xe và lượng đồ thực tế giúp bạn chở hết chỉ trong 1 chuyến, tránh lãng phí thời gian và tiền thuê xe.
                                </p>
                            </div>
                            <button type="button" onclick="openArticleModal(1)"
                                class="self-start text-xs font-bold text-brand-primary hover:text-brand-accent pt-1">
                                Đọc chi tiết →
                            </button>
                        </div>
                    </article>

                    <!-- Bài viết 3 -->
                    <article class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt=w800"
                                 alt="Lưu ý khi tháo lắp nội thất và đóng gói đồ điện tử dễ vỡ"
                                 data-drive-id="1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt"
                                 data-fallback="TIN TUC 3"
                                 onerror="handleDriveImgError(this)"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-300">
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between gap-2">
                            <div class="space-y-1.5">
                                <span class="text-[11px] text-slate-400 font-medium">Mẹo đóng gói an toàn</span>
                                <h3 class="text-sm font-bold text-slate-800 hover:text-brand-primary leading-snug">
                                    Lưu ý quan trọng khi đóng gói tủ lạnh, máy giặt và tháo lắp nội thất gỗ
                                </h3>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    Cách xả nước máy giặt, cố định cửa tủ lạnh và đánh dấu ốc vít tủ quần áo để đảm bảo thiết bị luôn an toàn tuyệt đối khi di chuyển.
                                </p>
                            </div>
                            <button type="button" onclick="openArticleModal(2)"
                                class="self-start text-xs font-bold text-brand-primary hover:text-brand-accent pt-1">
                                Đọc chi tiết →
                            </button>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- SECTION 8: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
        <section id="lien-he" class="vt-container py-7 md:py-10">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary tracking-wide">
                    Bản đồ chỉ đường &amp; Fanpage Vận Tải Văn Thiệu
                </h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Bản đồ Google Map: 101 Ngô Trí Hòa, Sơn Trà, Đà Nẵng -->
                <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
                        <div>
                            <h3 class="text-sm font-bold text-brand-primary">Bản đồ Google Maps – Vận Tải Văn Thiệu</h3>
                            <p class="text-xs text-slate-500">101 Ngô Trí Hòa, Sơn Trà, Đà Nẵng</p>
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=101+Ng%C3%B4+Tr%C3%AD+H%C3%B2a,+S%C6%A1n+Tr%C3%A0,+%C4%90%C3%A0+N%E1%BA%B5ng"
                           target="_blank" rel="noopener noreferrer"
                           class="px-3 py-1.5 text-xs font-semibold bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white rounded-lg transition whitespace-nowrap">
                            Mở chỉ đường
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[340px] bg-slate-100">
                        <iframe
                            title="Google Map Vận Tải Văn Thiệu - 101 Ngô Trí Hòa, Sơn Trà, Đà Nẵng"
                            src="https://maps.google.com/maps?q=101+Ng%C3%B4+Tr%C3%AD+H%C3%B2a,+S%C6%A1n+Tr%C3%A0,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                            allowfullscreen>
                        </iframe>
                    </div>
                </div>

                <!-- Fanpage Facebook chính thức hiển thị ngay ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
                        <div>
                            <h3 class="text-sm font-bold text-brand-primary">Fanpage Facebook Chính Thức</h3>
                            <p class="text-xs text-slate-500">Cập nhật hình ảnh thực tế &amp; ưu đãi hàng ngày</p>
                        </div>
                        <a href="https://www.facebook.com/profile.php?id=61579944452073"
                           target="_blank" rel="noopener noreferrer"
                           class="px-3 py-1.5 text-xs font-semibold bg-[#1877F2] hover:bg-[#145DBF] text-white rounded-lg transition whitespace-nowrap">
                            Theo dõi Page
                        </a>
                    </div>

                    <!-- Khung thẻ Fanpage kết hợp Embed Facebook Page Plugin -->
                    <div class="p-4 flex-1 flex flex-col justify-between gap-3 bg-slate-50">
                        <div class="bg-white border border-slate-200 rounded-lg p-3.5 flex items-center gap-3 shadow-sm">
                            <img src="https://lh3.googleusercontent.com/d/1fgUJ69bEnXMYEvkPoNiz0XnXktjQ5_39=w300"
                                 alt="Avatar Fanpage Vận Tải Văn Thiệu"
                                 data-drive-id="1fgUJ69bEnXMYEvkPoNiz0XnXktjQ5_39"
                                 data-fallback="VAN THIEU"
                                 onerror="handleDriveImgError(this)"
                                 class="w-12 h-12 rounded-full object-contain border border-slate-200 bg-white p-0.5 shrink-0">
                            <div class="min-w-0 flex-1">
                                <p class="text-sm font-bold text-slate-900 truncate">Vận Tải Văn Thiệu - Đà Nẵng</p>
                                <p class="text-xs text-slate-500 truncate">Thuê xe tải chở đồ · Chuyển trọ trọn gói</p>
                                <p class="text-[11px] text-[#1877F2] font-semibold mt-0.5">Hotline / Zalo: 0905.696.408</p>
                            </div>
                        </div>

                        <!-- Facebook Page Plugin Iframe -->
                        <div class="w-full h-[185px] rounded-lg overflow-hidden border border-slate-200 bg-white">
                            <iframe
                                title="Fanpage Facebook Vận Tải Văn Thiệu"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61579944452073&tabs=timeline&width=420&height=185&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-full border-0"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>

                        <div class="grid grid-cols-2 gap-2">
                            <a href="https://www.facebook.com/profile.php?id=61579944452073" target="_blank" rel="noopener noreferrer"
                                class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#145DBF] text-white text-xs font-semibold transition">
                                Xem Fanpage
                            </a>
                            <a href="https://zalo.me/0905696408" target="_blank" rel="noopener noreferrer"
                                class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#0068FF] hover:bg-[#0053CC] text-white text-xs font-semibold transition">
                                Nhắn Zalo Ngay
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER GỌN ĐẸP CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-slate-200 pt-8 pb-20 lg:pb-8 w-full">
        <div class="vt-container">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 pb-6 border-b border-white/15">
                <!-- Cột 1: Thông tin thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://lh3.googleusercontent.com/d/1fgUJ69bEnXMYEvkPoNiz0XnXktjQ5_39=w300"
                             alt="Logo Vận Tải Văn Thiệu"
                             data-drive-id="1fgUJ69bEnXMYEvkPoNiz0XnXktjQ5_39"
                             data-fallback="VAN THIEU"
                             onerror="handleDriveImgError(this)"
                             class="h-10 w-auto bg-white rounded p-1 object-contain">
                        <div>
                            <p class="text-sm font-extrabold text-white uppercase">Vận Tải Văn Thiệu</p>
                            <p class="text-xs text-blue-200">vantaivanthieu.com</p>
                        </div>
                    </div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                        Đơn vị chuyên cho thuê xe tải chở đồ, chuyển trọ sinh viên giá rẻ, chuyển nhà trọn gói A–Z, chuyển văn phòng và bốc xếp tháo lắp nội thất uy tín tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Thông tin liên hệ -->
                <div class="space-y-2 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-2">Thông tin liên hệ</h4>
                    <p><strong class="text-white">Địa chỉ:</strong> 101 Ngô Trí Hòa, Sơn Trà, Đà Nẵng</p>
                    <p><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0905696408" class="text-amber-400 font-bold hover:underline">0905.696.408</a></p>
                    <p><strong class="text-white">Website:</strong> vantaivanthieu.com</p>
                    <p><strong class="text-white">Giờ phục vụ:</strong> 24/7 (Kể cả Chủ Nhật &amp; Ngày Lễ)</p>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div class="space-y-2 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-2">Dịch vụ nổi bật</h4>
                    <ul class="space-y-1.5 text-slate-300">
                        <li><a href="#dich-vu" onclick="filterServices('thue-xe')" class="hover:text-amber-400 transition">• Thuê xe tải chở đồ 500kg – 2 tấn</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('chuyen-tro')" class="hover:text-amber-400 transition">• Chuyển trọ trọn gói (A-Z)</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('sinh-vien')" class="hover:text-amber-400 transition">• Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('chuyen-nha')" class="hover:text-amber-400 transition">• Chuyển nhà / Căn hộ chung cư</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('boc-xep')" class="hover:text-amber-400 transition">• Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-slate-400">
                <p>© 2026 Vận Tải Văn Thiệu (vantaivanthieu.com). Bảo lưu mọi quyền.</p>
                <p>101 Ngô Trí Hòa, Sơn Trà, Đà Nẵng — Hotline: 0905.696.408</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CỤM NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
    <div class="fixed right-3 bottom-4 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=61579944452073" target="_blank" rel="noopener noreferrer"
            aria-label="Facebook Vận Tải Văn Thiệu"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#145DBF] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24">
                <path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24h11.495v-9.294H9.691V11.08h3.13V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/>
            </svg>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905696408" target="_blank" rel="noopener noreferrer"
            aria-label="Nhắn Zalo 0905.696.408"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0053CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Hotline nổi bật -->
        <a href="tel:0905696408"
            aria-label="Gọi Hotline 0905.696.408"
            class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full shadow-xl px-3.5 py-2.5 transition">
            <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24">
                <path d="M6.62 10.79a15.053 15.053 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.57 3.58.57a1 1 0 011 1V20a1 1 0 01-1 1C10.61 21 3 13.39 3 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.46.57 3.58a1 1 0 01-.24 1.01l-2.21 2.2z"/>
            </svg>
            <span class="text-xs font-extrabold tracking-wide whitespace-nowrap">0905.696.408</span>
        </a>
    </div>

    <!-- ==================== MODAL GIỎ DỊCH VỤ (CHUẨN FLATSOME CART DRAWER) ==================== -->
    <div id="cartModal" class="fixed inset-0 z-50 hidden">
        <div class="absolute inset-0 bg-black/50" onclick="closeCartModal()"></div>
        <div class="absolute right-0 top-0 h-full w-full max-w-md bg-white shadow-2xl flex flex-col">
            <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
                <h3 class="text-sm font-bold uppercase tracking-wide">Giỏ dịch vụ dự kiến</h3>
                <button type="button" onclick="closeCartModal()" aria-label="Đóng giỏ hàng" class="p-1 rounded hover:bg-white/15">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
            <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
                <div class="flex items-center justify-between text-sm">
                    <span class="font-semibold text-slate-700">Tổng ước tính:</span>
                    <span id="cartTotalPrice" class="text-base font-extrabold text-brand-sale">0đ</span>
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <a href="#bao-gia-nhanh" onclick="prefillQuoteFromCart()"
                        class="text-center py-2.5 px-3 bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-bold uppercase rounded-lg transition">
                        Đặt xe / Báo giá
                    </a>
                    <a href="tel:0905696408"
                        class="text-center py-2.5 px-3 bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase rounded-lg transition">
                        Gọi 0905.696.408
                    </a>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL XEM CHI TIẾT BÀI VIẾT TIN TỨC ==================== -->
    <div id="articleModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5">
        <div class="absolute inset-0 bg-black/60" onclick="closeArticleModal()"></div>
        <div class="relative z-10 bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
            <div class="sticky top-0 bg-white border-b border-slate-200 px-4 py-3 flex items-center justify-between gap-2">
                <h3 id="articleModalTitle" class="text-sm sm:text-base font-bold text-brand-primary"></h3>
                <button type="button" onclick="closeArticleModal()" aria-label="Đóng bài viết" class="p-1.5 rounded-lg hover:bg-slate-100">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div id="articleModalBody" class="p-4 sm:p-5 space-y-3 text-xs sm:text-sm text-slate-700 leading-relaxed"></div>
        </div>
    </div>

    <!-- THÔNG BÁO TOAST NHẸ KHI THÊM DỊCH VỤ -->
    <div id="toastNotice"
        class="fixed left-1/2 -translate-x-1/2 bottom-20 z-50 hidden bg-slate-900 text-white text-xs font-semibold px-4 py-2.5 rounded-lg shadow-xl">
    </div>

    <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
    <script>
        /* =========================================================
           1. XỬ LÝ FALLBACK ẢNH GOOGLE DRIVE ĐẢM BẢO KHÔNG VỠ ẢNH
           ========================================================= */
        function handleDriveImgError(img) {
            try {
                const step = parseInt(img.getAttribute('data-err-step') || '0', 10);
                const driveId = img.getAttribute('data-drive-id');
                const fallbackText = img.getAttribute('data-fallback') || 'VAN TAI VAN THIEU';

                if (step === 0 && driveId) {
                    img.setAttribute('data-err-step', '1');
                    img.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w1000`;
                } else if (step === 1) {
                    img.setAttribute('data-err-step', '2');
                    img.src = `https://placehold.co/600x450/0E3A8A/FFFFFF?text=${encodeURIComponent(fallbackText)}`;
                }
            } catch (e) {
                console.error('Lỗi tải ảnh dự phòng:', e);
            }
        }

        /* =========================================================
           2. DỮ LIỆU DỊCH VỤ / SẢN PHẨM CHUẨN THEME FLATSOME
           ========================================================= */
        const servicesData = [
            {
                id: 'xe-500kg',
                category: 'thue-xe',
                categoryLabel: 'Thuê xe tải chở đồ',
                name: 'Thuê xe tải 500kg chở đồ nội thành Đà Nẵng',
                price: 250000,
                originalPrice: 300000,
                discount: 17,
                driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                fallback: 'XE TAI 500KG'
            },
            {
                id: 'xe-1tan',
                category: 'thue-xe',
                categoryLabel: 'Thuê xe tải chở đồ',
                name: 'Thuê xe tải 1 tấn thùng kín chở hàng & đồ đạc',
                price: 350000,
                originalPrice: 420000,
                discount: 17,
                driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                fallback: 'XE TAI 1 TAN'
            },
            {
                id: 'xe-15tan',
                category: 'thue-xe',
                categoryLabel: 'Thuê xe tải chở đồ',
                name: 'Thuê xe tải 1.5 tấn chở đồ chuyển nhà, hàng hóa',
                price: 450000,
                originalPrice: 550000,
                discount: 18,
                driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                fallback: 'XE TAI 1.5 TAN'
            },
            {
                id: 'xe-2tan',
                category: 'thue-xe',
                categoryLabel: 'Thuê xe tải chở đồ',
                name: 'Thuê xe tải 2 tấn chở hàng nội thành & đi tỉnh',
                price: 550000,
                originalPrice: 680000,
                discount: 19,
                driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                fallback: 'XE TAI 2 TAN'
            },
            {
                id: 'tro-tron-goi-az',
                category: 'chuyen-tro',
                categoryLabel: 'Chuyển trọ trọn gói (A-Z)',
                name: 'Chuyển trọ trọn gói (A-Z) bao xe & bốc xếp 2 đầu',
                price: 550000,
                originalPrice: 680000,
                discount: 19,
                driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
                fallback: 'CHUYEN TRO A-Z'
            },
            {
                id: 'tro-sinh-vien',
                category: 'sinh-vien',
                categoryLabel: 'Chuyển phòng trọ sinh viên',
                name: 'Chuyển phòng trọ sinh viên (Giá rẻ) xe 500kg',
                price: 290000,
                originalPrice: 350000,
                discount: 17,
                driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
                fallback: 'TRO SINH VIEN'
            },
            {
                id: 'chuyen-nha-chung-cu',
                category: 'chuyen-nha',
                categoryLabel: 'Chuyển nhà / Chung cư',
                name: 'Chuyển nhà / Căn hộ chung cư trọn gói Đà Nẵng',
                price: 1200000,
                originalPrice: 1500000,
                discount: 20,
                driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
                fallback: 'CHUYEN NHA'
            },
            {
                id: 'chuyen-van-phong',
                category: 'van-phong',
                categoryLabel: 'Chuyển văn phòng nhỏ',
                name: 'Chuyển văn phòng nhỏ, bàn ghế & thiết bị công ty',
                price: 1550000,
                originalPrice: 1950000,
                discount: 21,
                driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
                fallback: 'VAN PHONG NHO'
            },
            {
                id: 'boc-xep-noi-that',
                category: 'boc-xep',
                categoryLabel: 'Bốc xếp / Tháo lắp',
                name: 'Dịch vụ bốc xếp hàng hóa & tháo lắp nội thất giường tủ',
                price: 300000,
                originalPrice: 380000,
                discount: 21,
                driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
                fallback: 'BOC XEP'
            },
            {
                id: 'tro-tron-goi-thao-lap',
                category: 'chuyen-tro',
                categoryLabel: 'Chuyển trọ trọn gói (A-Z)',
                name: 'Chuyển trọ trọn gói kèm tháo lắp tủ, máy giặt, nệm',
                price: 750000,
                originalPrice: 900000,
                discount: 17,
                driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
                fallback: 'CHUYEN TRO THAO LAP'
            },
            {
                id: 'tro-sv-boc-xep',
                category: 'sinh-vien',
                categoryLabel: 'Chuyển phòng trọ sinh viên',
                name: 'Chuyển trọ sinh viên trọn gói hỗ trợ bốc xếp lên lầu',
                price: 420000,
                originalPrice: 500000,
                discount: 16,
                driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
                fallback: 'TRO SV BOC XEP'
            },
            {
                id: 'thao-lap-may-lanh',
                category: 'boc-xep',
                categoryLabel: 'Bốc xếp / Tháo lắp',
                name: 'Tháo lắp tủ gỗ, giường, kệ bàn & bọc màng PE chống trầy',
                price: 350000,
                originalPrice: 450000,
                discount: 22,
                driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
                fallback: 'THAO LAP NOI THAT'
            }
        ];

        /* =========================================================
           3. DỮ LIỆU BÀI VIẾT TIN TỨC CHI TIẾT
           ========================================================= */
        const articlesData = [
            {
                title: 'Kinh nghiệm chuyển phòng trọ sinh viên Đà Nẵng tiết kiệm, không phát sinh chi phí',
                driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
                content: `
                    <p>Khi chuyển phòng trọ tại Đà Nẵng, các bạn sinh viên thường gặp khó khăn trong việc đóng gói và tìm xe tải vào được các kiệt nhỏ. Vận Tải Văn Thiệu chia sẻ 4 mẹo nhỏ giúp bạn chuyển trọ nhẹ nhàng và tiết kiệm tối đa:</p>
                    <ul class="list-disc pl-5 space-y-1.5">
                        <li><strong>Đóng gói trước theo thùng carton hoặc bao tải dứa:</strong> Gom quần áo, sách vở, đồ bếp riêng biệt để khi xe tới có thể bốc xếp nhanh trong 15 phút, tránh phí chờ.</li>
                        <li><strong>Chụp ảnh đồ đạc gửi qua Zalo 0905.696.408:</strong> Nhân viên sẽ chọn đúng cỡ xe 500kg hoặc 1 tấn vừa đủ 1 chuyến, không phải đi 2 lượt tốn kém.</li>
                        <li><strong>Kiểm tra đường kiệt &amp; chỗ đậu xe:</strong> Báo trước khoảng cách từ phòng ra điểm đậu xe tải để đội ngũ chuẩn bị xe đẩy hàng hỗ trợ.</li>
                        <li><strong>Chốt giá trọn gói ngay từ đầu:</strong> Hỏi rõ phí bưng bê lên lầu (nếu có) để yên tâm tuyệt đối khi thanh toán.</li>
                    </ul>
                `
            },
            {
                title: 'Cách chọn tải trọng xe tải 500kg, 1 tấn, 1.5 tấn, 2 tấn đúng nhu cầu chuyển nhà',
                driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
                content: `
                    <p>Việc chọn đúng loại xe tải giúp bảo vệ đồ đạc không bị chèn ép và tối ưu chi phí vận chuyển:</p>
                    <ul class="list-disc pl-5 space-y-1.5">
                        <li><strong>Xe tải 500kg (thùng dài ~2.1m):</strong> Rất linh hoạt đi vào ngõ hẹp, phù hợp phòng trọ sinh viên ít đồ, 1 tủ lạnh mini và vài thùng đồ.</li>
                        <li><strong>Xe tải 1 tấn (thùng dài ~3.0m):</strong> Phù hợp phòng trọ lớn hoặc căn hộ studio có đầy đủ máy giặt, tủ lạnh lớn, nệm, bàn học.</li>
                        <li><strong>Xe tải 1.5 tấn (thùng dài ~3.5m):</strong> Lý tưởng cho căn hộ chung cư 1–2 phòng ngủ, chở sofa, giường tủ đã tháo rời.</li>
                        <li><strong>Xe tải 2 tấn (thùng dài ~4.2m):</strong> Phù hợp chuyển nhà nguyên căn, văn phòng nhỏ hoặc chở hàng hóa đi các tỉnh miền Trung.</li>
                    </ul>
                `
            },
            {
                title: 'Lưu ý quan trọng khi đóng gói tủ lạnh, máy giặt và tháo lắp nội thất gỗ',
                driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
                content: `
                    <p>Thiết bị điện lạnh và nội thất gỗ công nghiệp là những món đồ dễ hư hại nhất nếu vận chuyển sai cách:</p>
                    <ul class="list-disc pl-5 space-y-1.5">
                        <li><strong>Tủ lạnh:</strong> Rút điện trước 4–6 tiếng để xả đá hoàn toàn, lấy hết khay kính ra bọc riêng, giữ tủ đứng thẳng trên xe tải.</li>
                        <li><strong>Máy giặt:</strong> Xả sạch nước tồn trong ống thoát, buộc cố định dây điện và ống cấp nước gọn gàng vào thân máy.</li>
                        <li><strong>Tủ quần áo &amp; giường gỗ:</strong> Nên tháo rời đúng khớp, bọc màng PE chống trầy các góc cạnh và gom toàn bộ ốc vít vào túi zip dán kèm trên thân tủ.</li>
                    </ul>
                    <p>Nếu cần đội thợ hỗ trợ trọn gói từ A–Z, liên hệ ngay <strong>Vận Tải Văn Thiệu – 0905.696.408</strong> để được phục vụ tận nơi.</p>
                `
            }
        ];

        /* =========================================================
           4. RENDER DANH SÁCH SẢN PHẨM CHUẨN FLATSOME
           ========================================================= */
        let currentCategory = 'all';
        let currentKeyword = '';
        let cart = [];

        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + 'đ';
        }

        function renderServices() {
            const grid = document.getElementById('serviceProductGrid');
            const countEl = document.getElementById('serviceResultCount');
            const resetBtn = document.getElementById('resetFilterBtn');
            if (!grid) return;

            const filtered = servicesData.filter(item => {
                const matchCat = currentCategory === 'all' || item.category === currentCategory;
                const matchKw = !currentKeyword ||
                    item.name.toLowerCase().includes(currentKeyword) ||
                    item.categoryLabel.toLowerCase().includes(currentKeyword);
                return matchCat && matchKw;
            });

            countEl.textContent = `Hiển thị ${filtered.length} gói dịch vụ`;
            resetBtn.classList.toggle('hidden', currentCategory === 'all' && !currentKeyword);

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-2 md:col-span-3 lg:col-span-4 bg-white border border-slate-200 rounded-xl p-6 text-center space-y-2">
                        <p class="text-sm font-semibold text-slate-700">Không tìm thấy gói dịch vụ phù hợp với từ khóa "${currentKeyword}".</p>
                        <button type="button" onclick="resetSearchAndFilter()" class="px-4 py-2 text-xs font-bold bg-brand-primary text-white rounded-lg">
                            Xem toàn bộ dịch vụ
                        </button>
                    </div>`;
                return;
            }

            grid.innerHTML = filtered.map(item => `
                <article class="bg-white border border-slate-200 hover:border-brand-primary/60 rounded-lg overflow-hidden shadow-sm hover:shadow-md transition flex flex-col justify-between">
                    <div>
                        <!-- Ảnh sản phẩm + % giảm giá ở góc trái bên trên chuẩn theme Flatsome -->
                        <div class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <span class="absolute top-2 left-2 z-10 inline-flex items-center justify-center min-w-[38px] h-[24px] px-1.5 rounded-full bg-brand-sale text-white text-[11px] font-bold shadow">
                                -${item.discount}%
                            </span>
                            <img
                                src="https://lh3.googleusercontent.com/d/${item.driveId}=w600"
                                alt="${item.name}"
                                data-drive-id="${item.driveId}"
                                data-fallback="${item.fallback}"
                                onerror="handleDriveImgError(this)"
                                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            >
                        </div>

                        <!-- Thông tin sản phẩm chữ nhỏ chuẩn Flatsome, không tràn hay mất chữ trên 2 cột mobile -->
                        <div class="p-2.5 sm:p-3 space-y-1">
                            <p class="text-[10px] sm:text-[11px] uppercase tracking-wide text-slate-400 font-medium break-words">
                                ${item.categoryLabel}
                            </p>
                            <h3 class="text-[12.5px] sm:text-[13.5px] font-medium text-slate-800 leading-snug break-words whitespace-normal">
                                ${item.name}
                            </h3>
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 pt-1">
                                <span class="text-[11px] sm:text-xs text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
                                <span class="text-[13px] sm:text-[15px] font-bold text-brand-sale">${formatVND(item.price)}</span>
                            </div>
                        </div>
                    </div>

                    <!-- Nút thêm vào giỏ đặt dịch vụ -->
                    <div class="px-2.5 pb-2.5 sm:px-3 sm:pb-3 pt-1">
                        <button type="button" onclick="addToCart('${item.id}')"
                            class="w-full py-1.5 sm:py-2 px-2 text-[11px] sm:text-xs font-bold uppercase tracking-wide bg-brand-primary hover:bg-brand-accent text-white rounded-md transition">
                            Đặt dịch vụ
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function filterServices(cat) {
            currentCategory = cat;
            // Cập nhật trạng thái nút pill lọc nhanh
            document.querySelectorAll('.filter-pill').forEach(btn => {
                const isActive = btn.getAttribute('data-pill') === cat;
                btn.className = isActive
                    ? 'filter-pill px-3 py-1.5 text-xs font-semibold rounded-full bg-brand-primary text-white whitespace-nowrap shrink-0 transition'
                    : 'filter-pill px-3 py-1.5 text-xs font-semibold rounded-full bg-white border border-slate-300 text-slate-700 hover:border-brand-primary whitespace-nowrap shrink-0 transition';
            });
            renderServices();
        }

        function resetSearchAndFilter() {
            currentCategory = 'all';
            currentKeyword = '';
            const searchInput = document.getElementById('searchInput');
            if (searchInput) searchInput.value = '';
            filterServices('all');
        }

        /* =========================================================
           5. BANNER SLIDER TỰ TRƯỢT SANG PHẢI MỖI 3 GIÂY
           ========================================================= */
        let currentSlide = 0;
        const totalSlides = 2;
        let bannerInterval = null;
        let touchStartX = 0;

        function updateBannerUI() {
            const track = document.getElementById('bannerTrack');
            if (!track) return;
            track.style.transform = `translateX(-${currentSlide * 100}%)`;

            document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('w-2.5', 'bg-white/60');
                    dot.classList.add('w-6', 'bg-brand-accent');
                } else {
                    dot.classList.remove('w-6', 'bg-brand-accent');
                    dot.classList.add('w-2.5', 'bg-white/60');
                }
            });
        }

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            updateBannerUI();
        }

        function startBannerAutoSlide() {
            stopBannerAutoSlide();
            // Tự động trượt sang banner kế tiếp sau đúng 3 giây (3000ms)
            bannerInterval = setInterval(() => {
                goToSlide(currentSlide + 1);
            }, 3000);
        }

        function stopBannerAutoSlide() {
            if (bannerInterval) {
                clearInterval(bannerInterval);
                bannerInterval = null;
            }
        }

        /* =========================================================
           6. XỬ LÝ GIỎ DỊCH VỤ, BẢNG GIÁ, MENU DROPDOWN & MODAL
           ========================================================= */
        function addToCart(serviceId) {
            const item = servicesData.find(s => s.id === serviceId);
            if (!item) return;

            const existing = cart.find(c => c.id === serviceId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...item, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${item.name}" vào giỏ dịch vụ`);
        }

        function changeCartQty(serviceId, delta) {
            const idx = cart.findIndex(c => c.id === serviceId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            if (badge) badge.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalPrice);

            if (!container) return;
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 space-y-2">
                        <p class="text-sm font-semibold text-slate-600">Chưa có dịch vụ nào trong giỏ.</p>
                        <p class="text-xs text-slate-400">Hãy chọn gói xe tải hoặc dịch vụ chuyển trọ bạn cần để ước tính chi phí.</p>
                    </div>`;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex items-center gap-3 p-2.5 bg-slate-50 border border-slate-200 rounded-lg">
                    <img src="https://lh3.googleusercontent.com/d/${item.driveId}=w200"
                         alt="${item.name}"
                         data-drive-id="${item.driveId}"
                         data-fallback="${item.fallback}"
                         onerror="handleDriveImgError(this)"
                         class="w-14 h-12 rounded object-cover shrink-0">
                    <div class="min-w-0 flex-1">
                        <p class="text-xs font-semibold text-slate-800 leading-snug">${item.name}</p>
                        <p class="text-xs font-bold text-brand-sale mt-0.5">${formatVND(item.price)}</p>
                    </div>
                    <div class="flex items-center gap-1 shrink-0">
                        <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 bg-white text-xs font-bold">-</button>
                        <span class="w-5 text-center text-xs font-semibold">${item.qty}</span>
                        <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 bg-white text-xs font-bold">+</button>
                    </div>
                </div>
            `).join('');
        }

        function openCartModal() {
            document.getElementById('cartModal').classList.remove('hidden');
            updateCartUI();
        }

        function closeCartModal() {
            document.getElementById('cartModal').classList.add('hidden');
        }

        function prefillQuoteFromCart() {
            closeCartModal();
            const noteField = document.getElementById('qNote');
            if (noteField && cart.length > 0) {
                const summary = cart.map(c => `${c.name} (x${c.qty})`).join('; ');
                noteField.value = `Yêu cầu dịch vụ đã chọn: ${summary}`;
            }
        }

        function switchPriceTab(tabId) {
            document.querySelectorAll('.price-tab-panel').forEach(panel => {
                panel.classList.toggle('hidden', panel.id !== tabId);
            });
            document.querySelectorAll('.price-tab-btn').forEach(btn => {
                const active = btn.getAttribute('data-price-tab') === tabId;
                btn.className = active
                    ? 'price-tab-btn px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-lg bg-brand-primary text-white transition'
                    : 'price-tab-btn px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-lg bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
            });
        }

        function toggleDesktopDropdown(btn) {
            const parent = btn.closest('.desktop-dropdown');
            const isAlreadyOpen = parent.classList.contains('is-open');
            document.querySelectorAll('.desktop-dropdown').forEach(el => el.classList.remove('is-open'));
            if (!isAlreadyOpen) parent.classList.add('is-open');
        }

        function toggleMobileQuickDropdown(id) {
            const target = document.getElementById(id);
            const others = ['mobileServiceDrop', 'mobilePriceDrop'].filter(x => x !== id);
            others.forEach(o => {
                const el = document.getElementById(o);
                if (el) el.classList.add('hidden');
            });
            if (target) target.classList.toggle('hidden');
        }

        function closeAllMobileDropdowns() {
            ['mobileServiceDrop', 'mobilePriceDrop'].forEach(id => {
                const el = document.getElementById(id);
                if (el) el.classList.add('hidden');
            });
        }

        function openMobileDrawer() {
            document.getElementById('mobileDrawerBackdrop').classList.remove('hidden');
            document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
        }

        function closeMobileDrawer() {
            document.getElementById('mobileDrawerBackdrop').classList.add('hidden');
            document.getElementById('mobileDrawer').classList.add('-translate-x-full');
        }

        function toggleDrawerSub(subId, btn) {
            const sub = document.getElementById(subId);
            const icon = btn.querySelector('svg');
            if (sub) sub.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
        }

        function openArticleModal(idx) {
            const article = articlesData[idx];
            if (!article) return;
            document.getElementById('articleModalTitle').textContent = article.title;
            document.getElementById('articleModalBody').innerHTML = `
                <img src="https://lh3.googleusercontent.com/d/${article.driveId}=w900"
                     alt="${article.title}"
                     data-drive-id="${article.driveId}"
                     data-fallback="TIN TUC"
                     onerror="handleDriveImgError(this)"
                     class="w-full max-h-64 object-cover rounded-lg mb-3">
                ${article.content}
            `;
            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        let toastTimer = null;
        function showToast(msg) {
            const toast = document.getElementById('toastNotice');
            if (!toast) return;
            toast.textContent = msg;
            toast.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => toast.classList.add('hidden'), 2600);
        }

        /* =========================================================
           7. KHỞI TẠO SỰ KIỆN KHI TẢI TRANG HOÀN TẤT
           ========================================================= */
        window.addEventListener('DOMContentLoaded', () => {
            renderServices();
            updateCartUI();
            startBannerAutoSlide();

            // Nút điều hướng banner
            document.getElementById('prevSlideBtn').addEventListener('click', () => {
                goToSlide(currentSlide - 1);
                startBannerAutoSlide();
            });
            document.getElementById('nextSlideBtn').addEventListener('click', () => {
                goToSlide(currentSlide + 1);
                startBannerAutoSlide();
            });
            document.querySelectorAll('.banner-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    goToSlide(parseInt(dot.getAttribute('data-slide-dot'), 10));
                    startBannerAutoSlide();
                });
            });

            // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
            const heroSlider = document.getElementById('heroSlider');
            heroSlider.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
                stopBannerAutoSlide();
            }, { passive: true });
            heroSlider.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 35) {
                    goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                }
                startBannerAutoSlide();
            }, { passive: true });

            // Mở / đóng drawer mobile & giỏ dịch vụ
            document.getElementById('mobileMenuBtn').addEventListener('click', openMobileDrawer);
            document.getElementById('closeDrawerBtn').addEventListener('click', closeMobileDrawer);
            document.getElementById('mobileDrawerBackdrop').addEventListener('click', closeMobileDrawer);
            document.getElementById('openCartBtn').addEventListener('click', openCartModal);

            // Đóng dropdown khi bấm ra ngoài
            document.addEventListener('click', e => {
                if (!e.target.closest('.desktop-dropdown')) {
                    document.querySelectorAll('.desktop-dropdown').forEach(el => el.classList.remove('is-open'));
                }
            });

            // Xử lý tìm kiếm trên header
            document.getElementById('headerSearchForm').addEventListener('submit', e => {
                e.preventDefault();
                currentKeyword = (document.getElementById('searchInput').value || '').trim().toLowerCase();
                renderServices();
                document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
            });

            // Xử lý Form yêu cầu báo giá trang chủ
            document.getElementById('quoteForm').addEventListener('submit', e => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                const service = document.getElementById('qService').value;
                const truck = document.getElementById('qTruck').value;
                const box = document.getElementById('quoteSuccessBox');

                box.innerHTML = `
                    <p class="font-bold">Cảm ơn ${name}! Yêu cầu báo giá của bạn đã được ghi nhận.</p>
                    <p class="mt-1">Dịch vụ: <strong>${service}</strong> (${truck}) — SĐT liên hệ: <strong>${phone}</strong>.</p>
                    <p class="mt-1">Nhân viên Vận Tải Văn Thiệu sẽ gọi lại trong ít phút hoặc bạn có thể gọi trực tiếp <a href="tel:0905696408" class="underline font-bold">0905.696.408</a>.</p>
                `;
                box.classList.remove('hidden');
                e.target.reset();
            });
        });
    </script>
</body>
</html>
