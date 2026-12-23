<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Cây Cảnh Công Trình Đà Nẵng | Thiết Kế &amp; Thi Công Cảnh Quan - caycanhdanang.com</title>
    <meta name="description" content="Cây Cảnh Công Trình Đà Nẵng (caycanhdanang.com) - Chuyên thiết kế, thi công cảnh quan, cung cấp cây xanh công trình, cây bóng mát, thảm cỏ và chăm sóc cây xanh định kỳ tại Đà Nẵng. Hotline: 0935.718.939.">

    <!-- Ảnh thumbnail là logo trang web khi chia sẻ link trên Facebook / Zalo -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="caycanhdanang.com">
    <meta property="og:title" content="Cây Cảnh Công Trình Đà Nẵng - Thiết Kế &amp; Thi Công Cảnh Quan Chuyên Nghiệp">
    <meta property="og:description" content="Chuyên cung cấp cây công trình, cây bóng mát, thảm cỏ, thiết kế &amp; thi công sân vườn, resort, khu công nghiệp tại Đà Nẵng. Địa chỉ: 44 Lê Thanh Nghị, Hòa Cường, Đà Nẵng. Hotline: 0935.718.939.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1DcWjaUX3cnn7MNuPgoeuhQ2IezkxLyOb=w1000">
    <meta property="og:image:alt" content="Logo Cây Cảnh Công Trình Đà Nẵng">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1DcWjaUX3cnn7MNuPgoeuhQ2IezkxLyOb=w1000">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1DcWjaUX3cnn7MNuPgoeuhQ2IezkxLyOb=w256">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Inter chuẩn hiện đại & dễ đọc chuẩn Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome 6 cho icon sắc nét -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Cấu hình màu sắc chủ đạo đồng bộ theo tông xanh thiên nhiên của Logo Cây Cảnh -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f1f8f2',
                            100: '#dcf0df',
                            200: '#bce0c2',
                            300: '#8ec998',
                            400: '#5cae6b',
                            500: '#359047',
                            600: '#257335',
                            700: '#1b5e20', // Xanh lá đậm chủ đạo theo logo
                            800: '#164b1b',
                            900: '#123d17',
                        },
                        accent: {
                            500: '#d97706',
                            600: '#b45309',
                        }
                    }
                }
            }
        };
    </script>

    <style>
        /* Đảm bảo box-sizing chuẩn và triệt tiêu tuyệt đối lỗi tràn viền ngang / lệch phải */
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
            color: #262626;
            background-color: #ffffff;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .site-wrap {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .site-wrap {
                width: 98%;
                max-width: 98vw;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Kiểu tiêu đề Section chuẩn Flatsome UX Builder (dễ tái tạo bằng element Section Title) */
        .flatsome-title-wrap {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin-bottom: 18px;
        }
        .flatsome-title-wrap::before,
        .flatsome-title-wrap::after {
            content: "";
            flex: 1;
            height: 2px;
            background-color: #e5e7eb;
        }
        .flatsome-title-text {
            font-size: 15px;
            font-weight: 700;
            text-transform: uppercase;
            color: #1b5e20;
            letter-spacing: 0.03em;
            text-align: center;
            white-space: nowrap;
            padding: 4px 14px;
            border: 1.5px solid #1b5e20;
            border-radius: 6px;
            background-color: #ffffff;
        }
        @media (min-width: 640px) {
            .flatsome-title-text {
                font-size: 17px;
                padding: 5px 18px;
            }
        }

        /* Dropdown menu chuẩn Flatsome trên máy tính */
        .nav-item {
            position: relative;
        }
        .nav-dropdown {
            display: none;
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 270px;
            background: #ffffff;
            border: 1px solid #e5e7eb;
            border-top: 2px solid #1b5e20;
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(0, 0, 0, 0.12);
            z-index: 60;
            padding: 8px 0;
        }
        .nav-item:hover > .nav-dropdown {
            display: block;
        }

        /* Badge % giảm giá góc trái bên trên chuẩn theme Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 40px;
            height: 40px;
            border-radius: 9999px;
            background-color: #d26e4b;
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(0,0,0,0.18);
            line-height: 1;
        }

        /* Ẩn thanh cuộn nhưng vẫn vuốt mượt cho thanh tab danh mục trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi */
        @keyframes pulseRing {
            0% { transform: scale(1); opacity: 0.65; }
            70% { transform: scale(1.32); opacity: 0; }
            100% { transform: scale(1.32); opacity: 0; }
        }
        .contact-pulse::before {
            content: "";
            position: absolute;
            inset: 0;
            border-radius: 9999px;
            background: inherit;
            z-index: -1;
            animation: pulseRing 2s cubic-bezier(0.24, 0, 0.38, 1) infinite;
        }

        /* Transition banner slider */
        .banner-slide {
            position: absolute;
            inset: 0;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease-in-out;
        }
        .banner-slide.active {
            position: relative;
            opacity: 1;
            visibility: visible;
        }
    </style>
</head>
<body class="bg-white text-neutral-800">

    <!-- ===================================================================== -->
    <!-- HEADER CHUẨN FLATSOME: HÀNG 1 (LOGO + TÌM KIẾM + GIỎ HÀNG)            -->
    <!-- KHÔNG ĐỂ NÚT GỌI NGAY TRÊN HEADER ĐỂ TRÁNH TRÀN VIỀN                  -->
    <!-- ===================================================================== -->
    <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">
        <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng -->
        <div class="site-wrap py-2 sm:py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobile-menu-open" type="button" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-brand-700 hover:bg-brand-50 flex-shrink-0 transition">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo gọn nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 group">
                    <img
                        src="https://lh3.googleusercontent.com/d/1DcWjaUX3cnn7MNuPgoeuhQ2IezkxLyOb=w400"
                        data-drive-id="1DcWjaUX3cnn7MNuPgoeuhQ2IezkxLyOb"
                        alt="Logo Cây Cảnh Công Trình Đà Nẵng"
                        class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[160px] object-contain rounded-md"
                        onerror="handleImgError(this, 'Logo')">
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-xs md:text-sm font-extrabold text-brand-700 uppercase tracking-tight">Cây Cảnh Công Trình</span>
                        <span class="text-[11px] font-medium text-gray-500">caycanhdanang.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm sản phẩm / dịch vụ -->
                <div class="flex-1 max-w-xl mx-1 sm:mx-4">
                    <form id="header-search-form" class="relative flex items-center w-full">
                        <input
                            id="header-search-input"
                            type="text"
                            placeholder="Tìm cây công trình, thảm cỏ, dịch vụ..."
                            class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand-700 focus:bg-white transition">
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-700 text-white flex items-center justify-center hover:bg-brand-800 transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                </div>

                <!-- Nút Giỏ hàng -->
                <button id="cart-open-btn" type="button" aria-label="Mở giỏ hàng"
                    class="relative flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-brand-700 text-brand-700 hover:bg-brand-700 hover:text-white transition flex-shrink-0">
                    <i class="fa-solid fa-cart-shopping text-sm"></i>
                    <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
                    <span id="cart-count-badge"
                        class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold bg-brand-700 text-white rounded-full">0</span>
                </button>
            </div>
        </div>

        <!-- Hàng dưới (Máy tính): Thanh danh mục 1 hàng duy nhất, chữ nhỏ gọn, không xuống dòng -->
        <nav class="hidden lg:block bg-brand-700 text-white border-t border-brand-800">
            <div class="site-wrap">
                <ul class="flex items-center justify-center flex-nowrap gap-x-1 xl:gap-x-3 h-10 text-[12.5px] xl:text-[13px] font-semibold uppercase tracking-tight">
                    <li class="nav-item flex-shrink-0">
                        <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:bg-brand-800 rounded transition">Trang chủ</a>
                    </li>
                    <li class="nav-item flex-shrink-0">
                        <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:bg-brand-800 rounded transition">Giới thiệu</a>
                    </li>
                    <!-- Dropdown Dịch vụ -->
                    <li class="nav-item flex-shrink-0">
                        <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:bg-brand-800 rounded transition">
                            <span>Dịch vụ</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown text-neutral-800 normal-case font-normal">
                            <a href="#dich-vu" onclick="filterServices('thiet-ke')" class="block px-4 py-2 text-xs font-semibold text-brand-700 hover:bg-brand-50">Thiết kế cảnh quan</a>
                            <a href="#dich-vu" onclick="filterServices('thi-cong')" class="block px-4 py-2 text-xs font-semibold text-brand-700 hover:bg-brand-50">Thi công cây xanh &amp; Cảnh quan</a>
                            <a href="#dich-vu" onclick="filterServices('cung-cap')" class="block px-4 py-2 text-xs font-semibold text-brand-700 hover:bg-brand-50">Cung cấp cây xanh &amp; Vật tư</a>
                            <a href="#dich-vu" onclick="filterServices('cham-soc')" class="block px-4 py-2 text-xs font-semibold text-brand-700 hover:bg-brand-50">Chăm sóc &amp; Bảo dưỡng định kỳ</a>
                        </div>
                    </li>
                    <!-- Dropdown Dự án đã thi công -->
                    <li class="nav-item flex-shrink-0">
                        <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:bg-brand-800 rounded transition">
                            <span>Dự án đã thi công</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown text-neutral-800 normal-case font-normal">
                            <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-50 hover:text-brand-700">Khu công nghiệp &amp; Nhà máy</a>
                            <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-50 hover:text-brand-700">Resort, Khách sạn &amp; Nhà hàng</a>
                            <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-50 hover:text-brand-700">Đô thị, Công viên &amp; Đường phố</a>
                            <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-50 hover:text-brand-700">Biệt thự &amp; Sân vườn tư nhân</a>
                        </div>
                    </li>
                    <!-- Dropdown Sản phẩm -->
                    <li class="nav-item flex-shrink-0">
                        <a href="#san-pham" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:bg-brand-800 rounded transition">
                            <span>Sản phẩm</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown text-neutral-800 normal-case font-normal">
                            <a href="#san-pham" onclick="filterProducts('cay-bong-mat')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-50 hover:text-brand-700">Cây bóng mát / Cây công trình</a>
                            <a href="#san-pham" onclick="filterProducts('cay-bui')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-50 hover:text-brand-700">Cây bụi / Cây trồng viền</a>
                            <a href="#san-pham" onclick="filterProducts('cay-noi-that')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-50 hover:text-brand-700">Cây nội thất / Cây văn phòng</a>
                            <a href="#san-pham" onclick="filterProducts('co-cong-trinh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-50 hover:text-brand-700">Các loại cỏ công trình</a>
                        </div>
                    </li>
                    <li class="nav-item flex-shrink-0">
                        <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:bg-brand-800 rounded transition">Tin tức</a>
                    </li>
                    <li class="nav-item flex-shrink-0">
                        <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 whitespace-nowrap hover:bg-brand-800 rounded transition">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục nhanh gọn trên điện thoại (trượt ngang mượt, không tràn viền) -->
        <div class="lg:hidden bg-brand-700 text-white border-t border-brand-800">
            <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1.5 text-[11.5px] font-semibold">
                <a href="#trang-chu" class="px-2.5 py-1 rounded-full bg-brand-800 whitespace-nowrap flex-shrink-0">Trang chủ</a>
                <a href="#gioi-thieu" class="px-2.5 py-1 rounded-full hover:bg-brand-800 whitespace-nowrap flex-shrink-0">Giới thiệu</a>
                <a href="#dich-vu" class="px-2.5 py-1 rounded-full hover:bg-brand-800 whitespace-nowrap flex-shrink-0">Dịch vụ</a>
                <a href="#du-an" class="px-2.5 py-1 rounded-full hover:bg-brand-800 whitespace-nowrap flex-shrink-0">Dự án</a>
                <a href="#san-pham" class="px-2.5 py-1 rounded-full hover:bg-brand-800 whitespace-nowrap flex-shrink-0">Sản phẩm</a>
                <a href="#tin-tuc" class="px-2.5 py-1 rounded-full hover:bg-brand-800 whitespace-nowrap flex-shrink-0">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1 rounded-full hover:bg-brand-800 whitespace-nowrap flex-shrink-0">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- MOBILE MENU DRAWER (GỌN ĐẸP, ĐẦY ĐỦ DANH MỤC CON)                     -->
    <!-- ===================================================================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-[70] hidden"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-[80] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 bg-brand-50">
            <div class="flex items-center gap-2">
                <img src="https://lh3.googleusercontent.com/d/1DcWjaUX3cnn7MNuPgoeuhQ2IezkxLyOb=w256" alt="Logo" class="h-8 w-auto object-contain rounded" onerror="handleImgError(this, 'Logo')">
                <span class="text-xs font-bold text-brand-700 uppercase">Danh mục</span>
            </div>
            <button id="mobile-menu-close" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white text-gray-600 flex items-center justify-center border border-gray-200">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2 px-3 space-y-1 text-sm">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-700">Trang chủ</a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-700">Giới thiệu</a>

            <!-- Accordion Dịch vụ -->
            <div class="border-t border-gray-100 pt-1">
                <button type="button" onclick="toggleMobileSub('sub-dichvu')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-700">
                    <span>Dịch vụ</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="sub-dichvu" class="hidden pl-4 pb-1 space-y-1 text-xs text-gray-600">
                    <a href="#dich-vu" onclick="filterServices('thiet-ke'); closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Thiết kế cảnh quan</a>
                    <a href="#dich-vu" onclick="filterServices('thi-cong'); closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Thi công cây xanh &amp; Cảnh quan</a>
                    <a href="#dich-vu" onclick="filterServices('cung-cap'); closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Cung cấp cây xanh &amp; Vật tư</a>
                    <a href="#dich-vu" onclick="filterServices('cham-soc'); closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Chăm sóc &amp; Bảo dưỡng định kỳ</a>
                </div>
            </div>

            <!-- Accordion Dự án -->
            <div class="border-t border-gray-100 pt-1">
                <button type="button" onclick="toggleMobileSub('sub-duan')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-700">
                    <span>Dự án đã thi công</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="sub-duan" class="hidden pl-4 pb-1 space-y-1 text-xs text-gray-600">
                    <a href="#du-an" onclick="closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Khu công nghiệp &amp; Nhà máy</a>
                    <a href="#du-an" onclick="closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Resort, Khách sạn &amp; Nhà hàng</a>
                    <a href="#du-an" onclick="closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Đô thị, Công viên &amp; Đường phố</a>
                    <a href="#du-an" onclick="closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Biệt thự &amp; Sân vườn tư nhân</a>
                </div>
            </div>

            <!-- Accordion Sản phẩm -->
            <div class="border-t border-gray-100 pt-1">
                <button type="button" onclick="toggleMobileSub('sub-sanpham')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-700">
                    <span>Sản phẩm</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="sub-sanpham" class="hidden pl-4 pb-1 space-y-1 text-xs text-gray-600">
                    <a href="#san-pham" onclick="filterProducts('cay-bong-mat'); closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Cây bóng mát / Cây công trình</a>
                    <a href="#san-pham" onclick="filterProducts('cay-bui'); closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Cây bụi / Cây trồng viền</a>
                    <a href="#san-pham" onclick="filterProducts('cay-noi-that'); closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Cây nội thất / Cây văn phòng</a>
                    <a href="#san-pham" onclick="filterProducts('co-cong-trinh'); closeMobileMenu()" class="block py-1.5 hover:text-brand-700">• Các loại cỏ công trình</a>
                </div>
            </div>

            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 border-t border-gray-100 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-700">Tin tức</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 border-t border-gray-100 rounded-lg font-semibold text-gray-800 hover:bg-brand-50 hover:text-brand-700">Liên hệ</a>
        </div>
        <div class="p-3 bg-brand-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
            <p class="font-semibold text-brand-700"><i class="fa-solid fa-phone mr-1.5"></i>0935.718.939</p>
            <p><i class="fa-solid fa-location-dot mr-1.5 text-brand-700"></i>44 Lê Thanh Nghị, Hòa Cường, Đà Nẵng</p>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- MAIN CONTENT                                                          -->
    <!-- ===================================================================== -->
    <main id="trang-chu" class="w-full">

        <!-- ================================================================= -->
        <!-- 1. HERO BANNER SLIDER TỰ TRƯỢT 3 GIÂY (CHỮ CÁCH XA VIỀN, KHÔNG CẮT) -->
        <!-- ================================================================= -->
        <section class="w-full pt-2 sm:pt-3 pb-4">
            <div class="site-wrap">
                <div id="hero-slider" class="relative w-full rounded-xl overflow-hidden shadow-md bg-brand-900">
                    <!-- Slide 1 -->
                    <div class="banner-slide active w-full min-h-[270px] sm:min-h-[370px] lg:min-h-[450px] flex items-center">
                        <img
                            src="https://lh3.googleusercontent.com/d/15wKCupAhZYRd5XDrUzPB3-XlI07cpmgs=w1600"
                            data-drive-id="15wKCupAhZYRd5XDrUzPB3-XlI07cpmgs"
                            alt="Thiết kế và thi công cảnh quan Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover"
                            onerror="handleImgError(this, 'Cảnh Quan Đà Nẵng')">
                        <div class="absolute inset-0 bg-gradient-to-r from-brand-900/85 via-brand-900/65 to-black/35"></div>
                        <div class="relative z-10 w-full px-11 sm:px-16 md:px-20 py-10 sm:py-14">
                            <div class="max-w-2xl text-white">
                                <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-brand-200 mb-2">Cây Cảnh Công Trình Đà Nẵng</p>
                                <h1 class="text-lg sm:text-3xl lg:text-4xl font-extrabold leading-snug mb-2.5 sm:mb-4">
                                    Thiết Kế &amp; Thi Công Cảnh Quan Cây Xanh Chuyên Nghiệp
                                </h1>
                                <p class="text-xs sm:text-sm lg:text-base text-gray-100 leading-relaxed mb-4 sm:mb-6">
                                    Kiến tạo không gian xanh bền vững cho biệt thự, resort, nhà máy, công viên và đô thị tại Đà Nẵng &amp; khu vực Miền Trung.
                                </p>
                                <div class="flex flex-wrap items-center gap-2.5">
                                    <a href="#form-bao-gia" class="inline-block px-4 sm:px-6 py-2 sm:py-2.5 bg-brand-500 hover:bg-brand-600 text-white text-xs sm:text-sm font-semibold rounded-lg shadow transition">
                                        Nhận báo giá ngay
                                    </a>
                                    <a href="#san-pham" class="inline-block px-4 sm:px-6 py-2 sm:py-2.5 bg-white/95 hover:bg-white text-brand-800 text-xs sm:text-sm font-semibold rounded-lg shadow transition">
                                        Xem sản phẩm
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Slide 2 -->
                    <div class="banner-slide w-full min-h-[270px] sm:min-h-[370px] lg:min-h-[450px] flex items-center">
                        <img
                            src="https://lh3.googleusercontent.com/d/1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe=w1600"
                            data-drive-id="1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe"
                            alt="Cung cấp cây xanh công trình và thảm cỏ"
                            class="absolute inset-0 w-full h-full object-cover"
                            onerror="handleImgError(this, 'Cây Công Trình')">
                        <div class="absolute inset-0 bg-gradient-to-r from-brand-900/85 via-brand-900/65 to-black/35"></div>
                        <div class="relative z-10 w-full px-11 sm:px-16 md:px-20 py-10 sm:py-14">
                            <div class="max-w-2xl text-white">
                                <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-brand-200 mb-2">Vườn Ươm Cây Xanh Giá Tận Gốc</p>
                                <h2 class="text-lg sm:text-3xl lg:text-4xl font-extrabold leading-snug mb-2.5 sm:mb-4">
                                    Cung Cấp Cây Bóng Mát, Cây Công Trình &amp; Thảm Cỏ Số Lượng Lớn
                                </h2>
                                <p class="text-xs sm:text-sm lg:text-base text-gray-100 leading-relaxed mb-4 sm:mb-6">
                                    Đa dạng chủng loại: Bàng Đài Loan, Giáng Hương, Lát Hoa, Cỏ Nhung Nhật, Cỏ Lá Gừng... Giao trồng tận nơi, bảo hành sống khỏe.
                                </p>
                                <div class="flex flex-wrap items-center gap-2.5">
                                    <a href="#san-pham" class="inline-block px-4 sm:px-6 py-2 sm:py-2.5 bg-brand-500 hover:bg-brand-600 text-white text-xs sm:text-sm font-semibold rounded-lg shadow transition">
                                        Khám phá vườn cây
                                    </a>
                                    <a href="#dich-vu" class="inline-block px-4 sm:px-6 py-2 sm:py-2.5 bg-white/95 hover:bg-white text-brand-800 text-xs sm:text-sm font-semibold rounded-lg shadow transition">
                                        Dịch vụ thi công
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Slide 3 -->
                    <div class="banner-slide w-full min-h-[270px] sm:min-h-[370px] lg:min-h-[450px] flex items-center">
                        <img
                            src="https://lh3.googleusercontent.com/d/1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h=w1600"
                            data-drive-id="1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h"
                            alt="Thiết kế sân vườn biệt thự hồ cá Koi Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover"
                            onerror="handleImgError(this, 'Sân Vườn Biệt Thự')">
                        <div class="absolute inset-0 bg-gradient-to-r from-brand-900/85 via-brand-900/65 to-black/35"></div>
                        <div class="relative z-10 w-full px-11 sm:px-16 md:px-20 py-10 sm:py-14">
                            <div class="max-w-2xl text-white">
                                <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-brand-200 mb-2">Dịch Vụ Trọn Gói Tại Đà Nẵng</p>
                                <h2 class="text-lg sm:text-3xl lg:text-4xl font-extrabold leading-snug mb-2.5 sm:mb-4">
                                    Sân Vườn Biệt Thự, Hồ Cá Koi &amp; Chăm Sóc Bảo Dưỡng Định Kỳ
                                </h2>
                                <p class="text-xs sm:text-sm lg:text-base text-gray-100 leading-relaxed mb-4 sm:mb-6">
                                    Đội ngũ kỹ sư cảnh quan giàu kinh nghiệm, khảo sát tận nơi miễn phí, tối ưu chi phí và tiến độ thi công cho mọi công trình.
                                </p>
                                <div class="flex flex-wrap items-center gap-2.5">
                                    <a href="#du-an" class="inline-block px-4 sm:px-6 py-2 sm:py-2.5 bg-brand-500 hover:bg-brand-600 text-white text-xs sm:text-sm font-semibold rounded-lg shadow transition">
                                        Xem dự án thực tế
                                    </a>
                                    <a href="#lien-he" class="inline-block px-4 sm:px-6 py-2 sm:py-2.5 bg-white/95 hover:bg-white text-brand-800 text-xs sm:text-sm font-semibold rounded-lg shadow transition">
                                        Liên hệ tư vấn
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút điều hướng Trái / Phải gọn sát mép không che chữ -->
                    <button id="banner-prev" type="button" aria-label="Slide trước"
                        class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-700 text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                    </button>
                    <button id="banner-next" type="button" aria-label="Slide tiếp theo"
                        class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-700 text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo Slide -->
                    <div id="banner-dots" class="absolute bottom-3 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" data-slide="0" aria-label="Slide 1" class="w-6 h-2 rounded-full bg-white transition-all"></button>
                        <button type="button" data-slide="1" aria-label="Slide 2" class="w-2 h-2 rounded-full bg-white/50 transition-all"></button>
                        <button type="button" data-slide="2" aria-label="Slide 3" class="w-2 h-2 rounded-full bg-white/50 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 2. GIỚI THIỆU (UX BUILDER 2-COLUMN SIMPLE ROW)                    -->
        <!-- ================================================================= -->
        <section id="gioi-thieu" class="py-6 sm:py-8 bg-brand-50/60 border-y border-gray-100">
            <div class="site-wrap">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title-text">Giới thiệu</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center bg-white p-4 sm:p-6 rounded-xl border border-gray-200/80 shadow-sm">
                    <div class="lg:col-span-5">
                        <div class="overflow-hidden rounded-lg border border-gray-100 aspect-[16/10]">
                            <img
                                src="https://lh3.googleusercontent.com/d/13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc=w1000"
                                data-drive-id="13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc"
                                alt="Cây Cảnh Công Trình Đà Nẵng"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'Giới thiệu')">
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-3 text-sm text-gray-700 leading-relaxed">
                        <h3 class="text-base sm:text-xl font-bold text-brand-700">Cây Cảnh Công Trình Đà Nẵng — caycanhdanang.com</h3>
                        <p>
                            Chúng tôi là đơn vị chuyên sâu trong lĩnh vực <strong>thiết kế cảnh quan, thi công cây xanh công trình, cung cấp cây bóng mát, thảm cỏ và dịch vụ chăm sóc bảo dưỡng cây xanh định kỳ</strong> tại thành phố Đà Nẵng và các tỉnh miền Trung.
                        </p>
                        <p>
                            Với hệ thống vườn ươm chủ động nguồn cây khỏe mạnh, đa dạng kích thước cùng đội ngũ kỹ thuật viên giàu kinh nghiệm thực tế, <strong>caycanhdanang.com</strong> cam kết mang đến giải pháp không gian xanh thẩm mỹ, đúng tiến độ và tối ưu ngân sách cho khách hàng.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                            <div class="bg-brand-50 rounded-lg p-3 text-center border border-brand-100">
                                <div class="text-lg font-extrabold text-brand-700">10+</div>
                                <div class="text-[11px] text-gray-600 font-medium">Năm kinh nghiệm</div>
                            </div>
                            <div class="bg-brand-50 rounded-lg p-3 text-center border border-brand-100">
                                <div class="text-lg font-extrabold text-brand-700">350+</div>
                                <div class="text-[11px] text-gray-600 font-medium">Công trình hoàn thiện</div>
                            </div>
                            <div class="bg-brand-50 rounded-lg p-3 text-center border border-brand-100">
                                <div class="text-lg font-extrabold text-brand-700">100%</div>
                                <div class="text-[11px] text-gray-600 font-medium">Cây khỏe đúng chuẩn</div>
                            </div>
                            <div class="bg-brand-50 rounded-lg p-3 text-center border border-brand-100">
                                <div class="text-lg font-extrabold text-brand-700">24/7</div>
                                <div class="text-[11px] text-gray-600 font-medium">Tư vấn &amp; Bảo hành</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 3. DỊCH VỤ (4 NHÓM CHÍNH - 10 HẠNG MỤC ĐẦY ĐỦ ẢNH DRIVE)          -->
        <!-- ================================================================= -->
        <section id="dich-vu" class="py-7 sm:py-10">
            <div class="site-wrap">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title-text">Dịch vụ của chúng tôi</h2>
                </div>

                <!-- Thanh lọc danh mục dịch vụ gọn nhỏ -->
                <div id="service-tabs" class="flex items-center justify-start sm:justify-center overflow-x-auto no-scrollbar gap-2 pb-4 mb-2">
                    <button type="button" data-service-cat="all" onclick="filterServices('all')"
                        class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-brand-700 text-white border border-brand-700 transition">
                        Tất cả dịch vụ
                    </button>
                    <button type="button" data-service-cat="thiet-ke" onclick="filterServices('thiet-ke')"
                        class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Thiết kế cảnh quan
                    </button>
                    <button type="button" data-service-cat="thi-cong" onclick="filterServices('thi-cong')"
                        class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Thi công cây xanh &amp; Cảnh quan
                    </button>
                    <button type="button" data-service-cat="cung-cap" onclick="filterServices('cung-cap')"
                        class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Cung cấp cây xanh &amp; Vật tư
                    </button>
                    <button type="button" data-service-cat="cham-soc" onclick="filterServices('cham-soc')"
                        class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Chăm sóc &amp; Bảo dưỡng định kỳ
                    </button>
                </div>

                <!-- Lưới hiển thị các dịch vụ (render từ JS cho chuẩn & đồng đều) -->
                <div id="services-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 4. SẢN PHẨM CHUẨN FLATSOME (2 CỘT TRÊN MOBILE, % GIẢM GIÁ GÓC TRÁI) -->
        <!-- ================================================================= -->
        <section id="san-pham" class="py-7 sm:py-10 bg-gray-50 border-y border-gray-200/80">
            <div class="site-wrap">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title-text">Sản phẩm cây xanh</h2>
                </div>

                <!-- 4 Danh mục sản phẩm chuẩn gọn -->
                <div id="product-tabs" class="flex items-center justify-start sm:justify-center overflow-x-auto no-scrollbar gap-2 pb-4 mb-2">
                    <button type="button" data-prod-cat="all" onclick="filterProducts('all')"
                        class="prod-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-brand-700 text-white border border-brand-700 transition">
                        Tất cả sản phẩm
                    </button>
                    <button type="button" data-prod-cat="cay-bong-mat" onclick="filterProducts('cay-bong-mat')"
                        class="prod-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Cây bóng mát / Cây công trình
                    </button>
                    <button type="button" data-prod-cat="cay-bui" onclick="filterProducts('cay-bui')"
                        class="prod-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Cây bụi / Cây trồng viền
                    </button>
                    <button type="button" data-prod-cat="cay-noi-that" onclick="filterProducts('cay-noi-that')"
                        class="prod-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Cây nội thất / Cây văn phòng
                    </button>
                    <button type="button" data-prod-cat="co-cong-trinh" onclick="filterProducts('co-cong-trinh')"
                        class="prod-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Các loại cỏ công trình
                    </button>
                </div>

                <!-- Thông báo kết quả tìm kiếm (chỉ hiện khi lọc tìm kiếm) -->
                <div id="search-status-bar" class="hidden mb-4 flex items-center justify-between bg-brand-50 border border-brand-200 px-3.5 py-2 rounded-lg text-xs text-brand-800">
                    <span id="search-status-text"></span>
                    <button type="button" onclick="clearSearch()" class="font-semibold underline hover:text-brand-900">Xem tất cả</button>
                </div>

                <!-- Lưới sản phẩm: 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
                <div id="products-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 5. DỰ ÁN ĐÃ THI CÔNG (4 NHÓM CHÍNH)                               -->
        <!-- ================================================================= -->
        <section id="du-an" class="py-7 sm:py-10">
            <div class="site-wrap">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title-text">Dự án đã thi công</h2>
                </div>
                <div id="projects-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 6. ẢNH THỰC TẾ CÔNG TRÌNH (CHỈ ĐỂ ẢNH, KHÔNG GHI TÊN)            -->
        <!-- ================================================================= -->
        <section id="anh-thuc-te" class="py-7 sm:py-10 bg-brand-50/50 border-y border-gray-200/80">
            <div class="site-wrap">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title-text">Hình ảnh thực tế</h2>
                </div>
                <!-- Chỉ hiển thị hình ảnh thuần, hoàn toàn không ghi tên hay chú thích -->
                <div id="real-photos-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2 sm:gap-3"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 7. DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ                          -->
        <!-- ================================================================= -->
        <section id="tin-tuc" class="py-7 sm:py-10">
            <div class="site-wrap">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title-text">Tin tức &amp; Kiến thức cây xanh</h2>
                </div>

                <!-- Danh mục bài viết gọn nhẹ -->
                <div class="flex items-center justify-start sm:justify-center overflow-x-auto no-scrollbar gap-2 pb-4 mb-2">
                    <button type="button" data-blog-cat="all" onclick="filterPosts('all')"
                        class="blog-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-brand-700 text-white border border-brand-700 transition">
                        Tất cả bài viết
                    </button>
                    <button type="button" data-blog-cat="kinh-nghiem" onclick="filterPosts('kinh-nghiem')"
                        class="blog-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Kinh nghiệm trồng cây
                    </button>
                    <button type="button" data-blog-cat="thiet-ke" onclick="filterPosts('thiet-ke')"
                        class="blog-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Thiết kế sân vườn
                    </button>
                    <button type="button" data-blog-cat="cham-soc" onclick="filterPosts('cham-soc')"
                        class="blog-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition">
                        Chăm sóc cây công trình
                    </button>
                </div>

                <div id="posts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 8. FORM YÊU CẦU BÁO GIÁ + BẢN ĐỒ GOOGLE MAPS + FANPAGE FACEBOOK   -->
        <!-- ================================================================= -->
        <section id="lien-he" class="py-7 sm:py-10 bg-gray-50 border-t border-gray-200">
            <div class="site-wrap">
                <div class="flatsome-title-wrap">
                    <h2 class="flatsome-title-text">Liên hệ &amp; Yêu cầu báo giá</h2>
                </div>

                <!-- Hàng 1: Form yêu cầu báo giá + Bản đồ Google Map -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 mb-6">
                    <!-- Cột trái: Form yêu cầu và báo giá trang chủ -->
                    <div id="form-bao-gia" class="lg:col-span-6 bg-white p-5 sm:p-6 rounded-xl border border-gray-200 shadow-sm">
                        <h3 class="text-base sm:text-lg font-bold text-brand-700 mb-1">Gửi yêu cầu tư vấn &amp; báo giá</h3>
                        <p class="text-xs text-gray-500 mb-4">Để lại thông tin, đội ngũ kỹ sư cảnh quan của caycanhdanang.com sẽ liên hệ khảo sát và báo giá chi tiết trong 15 phút.</p>

                        <form id="quote-form" class="space-y-3">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input id="q-name" type="text" required placeholder="Nguyễn Văn A"
                                        class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-700">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="q-phone" type="tel" required placeholder="0935.xxx.xxx"
                                        class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-700">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Hạng mục quan tâm</label>
                                    <select id="q-service" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-700">
                                        <option value="Thiết kế cảnh quan sân vườn / dự án">Thiết kế cảnh quan sân vườn / dự án</option>
                                        <option value="Thi công trồng cây xanh &amp; cảnh quan">Thi công trồng cây xanh &amp; cảnh quan</option>
                                        <option value="Cung cấp cây công trình, cây bóng mát">Cung cấp cây công trình, cây bóng mát</option>
                                        <option value="Cung cấp &amp; trồng thảm cỏ công trình">Cung cấp &amp; trồng thảm cỏ công trình</option>
                                        <option value="Chăm sóc, cắt tỉa &amp; bảo dưỡng định kỳ">Chăm sóc, cắt tỉa &amp; bảo dưỡng định kỳ</option>
                                        <option value="Mua cây nội thất / cây văn phòng">Mua cây nội thất / cây văn phòng</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-area" class="block text-xs font-semibold text-gray-700 mb-1">Diện tích / Số lượng dự kiến</label>
                                    <input id="q-area" type="text" placeholder="VD: 200m2 hoặc 30 cây bóng mát"
                                        class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-700">
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="q-note" rows="3" placeholder="Nhập địa điểm công trình, loại cây mong muốn hoặc thời gian khảo sát..."
                                    class="w-full p-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-700 resize-none"></textarea>
                            </div>

                            <button type="submit"
                                class="w-full h-11 bg-brand-700 hover:bg-brand-800 text-white text-sm font-bold rounded-lg shadow transition flex items-center justify-center gap-2">
                                <i class="fa-solid fa-paper-plane text-xs"></i>
                                <span>Gửi yêu cầu báo giá miễn phí</span>
                            </button>
                        </form>

                        <!-- Thông báo gửi thành công -->
                        <div id="quote-success-box" class="hidden mt-3 p-3.5 rounded-lg bg-brand-50 border border-brand-200 text-xs text-brand-800">
                            <p class="font-bold mb-1"><i class="fa-solid fa-circle-check mr-1.5 text-brand-600"></i>Đã tiếp nhận yêu cầu báo giá!</p>
                            <p id="quote-success-detail"></p>
                        </div>
                    </div>

                    <!-- Cột phải: Google Map 44 Lê Thanh Nghị, Hòa Cường, Đà Nẵng -->
                    <div class="lg:col-span-6 bg-white p-4 sm:p-5 rounded-xl border border-gray-200 shadow-sm flex flex-col">
                        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                            <div>
                                <h3 class="text-base font-bold text-brand-700">Bản đồ chỉ đường</h3>
                                <p class="text-xs text-gray-600"><i class="fa-solid fa-location-dot text-brand-700 mr-1"></i>44 Lê Thanh Nghị, Hòa Cường, Đà Nẵng</p>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=44+L%C3%AA+Thanh+Ngh%E1%BB%8B,+H%C3%B2a+C%C6%B0%E1%BB%9Dng,+%C4%90%C3%A0+N%E1%BA%B5ng"
                                target="_blank" rel="noopener noreferrer"
                                class="text-xs font-semibold text-brand-700 hover:underline">
                                Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-0.5"></i>
                            </a>
                        </div>
                        <div class="w-full flex-1 min-h-[290px] sm:min-h-[340px] rounded-lg overflow-hidden border border-gray-200">
                            <iframe
                                title="Bản đồ Cây Cảnh Công Trình Đà Nẵng - 44 Lê Thanh Nghị, Hòa Cường, Đà Nẵng"
                                src="https://maps.google.com/maps?q=44%20L%C3%AA%20Thanh%20Ngh%E1%BB%8B,%20H%C3%B2a%20C%C6%B0%E1%BB%9Dng,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[290px] sm:min-h-[340px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                            </iframe>
                        </div>
                    </div>
                </div>

                <!-- Hàng 2: Fanpage Facebook hiển thị trực tiếp ngoài trang chủ -->
                <div class="bg-white p-4 sm:p-6 rounded-xl border border-gray-200 shadow-sm">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
                        <div class="lg:col-span-5 space-y-3">
                            <div class="flex items-center gap-3">
                                <img src="https://lh3.googleusercontent.com/d/1DcWjaUX3cnn7MNuPgoeuhQ2IezkxLyOb=w256" alt="Fanpage Logo" class="w-12 h-12 rounded-full object-contain border border-gray-200 p-1 bg-white" onerror="handleImgError(this, 'Logo')">
                                <div>
                                    <h3 class="text-base font-bold text-gray-900">Fanpage Cây Cảnh Công Trình Đà Nẵng</h3>
                                    <p class="text-xs text-gray-500">facebook.com/caycanhcongtrinhdannang</p>
                                </div>
                            </div>
                            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                                Theo dõi Fanpage chính thức của chúng tôi để cập nhật nhanh các công trình thực tế mới thi công tại Đà Nẵng, hình ảnh cây mới về vườn và ưu đãi giá cây công trình hàng tuần.
                            </p>
                            <div class="flex flex-wrap gap-2.5 pt-1">
                                <a href="https://www.facebook.com/caycanhcongtrinhdannang" target="_blank" rel="noopener noreferrer"
                                    class="inline-flex items-center gap-2 px-4 py-2 bg-[#1877F2] hover:bg-[#1465ce] text-white text-xs font-semibold rounded-lg transition">
                                    <i class="fa-brands fa-facebook text-sm"></i>
                                    <span>Ghé thăm Fanpage</span>
                                </a>
                                <a href="https://zalo.me/0935718939" target="_blank" rel="noopener noreferrer"
                                    class="inline-flex items-center gap-2 px-4 py-2 bg-[#0068FF] hover:bg-[#0055d4] text-white text-xs font-semibold rounded-lg transition">
                                    <i class="fa-solid fa-comment-dots text-sm"></i>
                                    <span>Nhắn Zalo: 0935.718.939</span>
                                </a>
                            </div>
                        </div>

                        <!-- Facebook Page Plugin chính thức nhúng trực tiếp -->
                        <div class="lg:col-span-7 flex justify-center lg:justify-end">
                            <div class="w-full max-w-[500px] rounded-lg overflow-hidden border border-gray-200 bg-gray-50">
                                <iframe
                                    title="Fanpage Cây Cảnh Công Trình Đà Nẵng"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fcaycanhcongtrinhdannang&tabs=timeline&width=500&height=260&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    width="500"
                                    height="260"
                                    style="border:none;overflow:hidden;width:100%;max-width:500px;display:block;"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    loading="lazy"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                                </iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ===================================================================== -->
    <!-- FOOTER CHUẨN FLATSOME                                                 -->
    <!-- ===================================================================== -->
    <footer class="bg-brand-900 text-gray-200 pt-9 pb-20 lg:pb-8">
        <div class="site-wrap">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-7 border-b border-brand-800">
                <!-- Cột 1: Thông tin đơn vị -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://lh3.googleusercontent.com/d/1DcWjaUX3cnn7MNuPgoeuhQ2IezkxLyOb=w300" alt="Logo" class="h-10 w-auto bg-white p-1 rounded-md object-contain" onerror="handleImgError(this, 'Logo')">
                        <div>
                            <div class="text-sm font-bold text-white uppercase">Cây Cảnh Công Trình</div>
                            <div class="text-xs text-brand-200">caycanhdanang.com</div>
                        </div>
                    </div>
                    <p class="text-xs text-gray-300 leading-relaxed">
                        Đơn vị uy tín hàng đầu trong thiết kế, thi công cảnh quan, cung cấp cây xanh công trình, thảm cỏ và bảo dưỡng sân vườn tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Liên hệ -->
                <div class="space-y-2.5 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-2">Thông tin liên hệ</h4>
                    <p class="flex items-start gap-2">
                        <i class="fa-solid fa-location-dot text-brand-300 mt-0.5"></i>
                        <span>44 Lê Thanh Nghị, Hòa Cường, Đà Nẵng</span>
                    </p>
                    <p class="flex items-center gap-2">
                        <i class="fa-solid fa-phone text-brand-300"></i>
                        <a href="tel:0935718939" class="font-semibold text-white hover:text-brand-200">0935.718.939</a>
                    </p>
                    <p class="flex items-center gap-2">
                        <i class="fa-solid fa-globe text-brand-300"></i>
                        <span>caycanhdanang.com</span>
                    </p>
                    <p class="flex items-center gap-2">
                        <i class="fa-brands fa-facebook text-brand-300"></i>
                        <a href="https://www.facebook.com/caycanhcongtrinhdannang" target="_blank" rel="noopener noreferrer" class="hover:text-brand-200">fb.com/caycanhcongtrinhdannang</a>
                    </p>
                </div>

                <!-- Cột 3: Dịch vụ -->
                <div class="space-y-2 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-2">Dịch vụ chính</h4>
                    <ul class="space-y-1.5 text-gray-300">
                        <li><a href="#dich-vu" onclick="filterServices('thiet-ke')" class="hover:text-white transition">• Thiết kế cảnh quan sân vườn, resort, KCN</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('thi-cong')" class="hover:text-white transition">• Thi công cây xanh, thảm cỏ, hồ cá Koi</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cung-cap')" class="hover:text-white transition">• Cung cấp cây bóng mát &amp; thảm cỏ</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cham-soc')" class="hover:text-white transition">• Chăm sóc bảo dưỡng &amp; cắt tỉa cây cao</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Sản phẩm -->
                <div class="space-y-2 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-2">Danh mục sản phẩm</h4>
                    <ul class="space-y-1.5 text-gray-300">
                        <li><a href="#san-pham" onclick="filterProducts('cay-bong-mat')" class="hover:text-white transition">• Cây bóng mát / Cây công trình</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('cay-bui')" class="hover:text-white transition">• Cây bụi / Cây trồng viền</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('cay-noi-that')" class="hover:text-white transition">• Cây nội thất / Cây văn phòng</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('co-cong-trinh')" class="hover:text-white transition">• Các loại cỏ công trình</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 text-center text-xs text-gray-400">
                © 2026 <strong class="text-white">Cây Cảnh Công Trình Đà Nẵng</strong> (caycanhdanang.com). All rights reserved.
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (MOBILE & DESKTOP)  -->
    <!-- ===================================================================== -->
    <div class="fixed right-3 sm:right-5 bottom-4 sm:bottom-6 z-50 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/caycanhcongtrinhdannang" target="_blank" rel="noopener noreferrer"
            aria-label="Facebook Fanpage"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465ce] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <i class="fa-brands fa-facebook-f w-5 h-5 flex items-center justify-center text-sm sm:text-base"></i>
            <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0935718939" target="_blank" rel="noopener noreferrer"
            aria-label="Chat Zalo 0935.718.939"
            class="relative contact-pulse flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055d4] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <span class="w-5 h-5 flex items-center justify-center font-extrabold text-[11px] bg-white text-[#0068FF] rounded-full leading-none">Z</span>
            <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0935718939"
            aria-label="Gọi Hotline 0935.718.939"
            class="relative contact-pulse flex items-center gap-2 bg-[#dc2626] hover:bg-[#b91c1c] text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition">
            <i class="fa-solid fa-phone-volume w-5 h-5 flex items-center justify-center text-sm"></i>
            <span class="hidden sm:inline text-xs font-extrabold pr-0.5">0935.718.939</span>
        </a>
    </div>

    <!-- ===================================================================== -->
    <!-- NGĂN KÉO GIỎ HÀNG (CART DRAWER)                                       -->
    <!-- ===================================================================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-[80] hidden"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[92%] max-w-[380px] bg-white z-[90] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-200 bg-brand-700 text-white">
            <h3 class="text-sm font-bold uppercase tracking-wide"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ hàng của bạn</h3>
            <button id="cart-close-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full hover:bg-brand-800 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-700">Tạm tính:</span>
                <span id="cart-subtotal" class="text-base font-extrabold text-brand-700">0₫</span>
            </div>
            <button type="button" onclick="checkoutCartToQuote()"
                class="w-full py-2.5 bg-brand-700 hover:bg-brand-800 text-white text-xs sm:text-sm font-bold rounded-lg transition">
                Gửi đơn đặt hàng &amp; nhận báo giá
            </button>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- MODAL XEM CHI TIẾT DỊCH VỤ / BÀI VIẾT / SẢN PHẨM                      -->
    <!-- ===================================================================== -->
    <div id="detail-modal" class="fixed inset-0 bg-black/60 z-[95] hidden items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-xl max-w-xl w-full max-h-[90vh] overflow-y-auto shadow-2xl">
            <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 sticky top-0 bg-white z-10">
                <h3 id="modal-title" class="text-sm sm:text-base font-bold text-brand-700 pr-3"></h3>
                <button type="button" onclick="closeDetailModal()" aria-label="Đóng" class="w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 flex items-center justify-center flex-shrink-0">
                    <i class="fa-solid fa-xmark text-sm"></i>
                </button>
            </div>
            <div id="modal-body" class="p-4 sm:p-5 space-y-3 text-sm text-gray-700 leading-relaxed"></div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- LIGHTBOX XEM ẢNH THỰC TẾ PHÓNG TO (KHÔNG GHI TÊN)                     -->
    <!-- ===================================================================== -->
    <div id="lightbox-modal" class="fixed inset-0 bg-black/90 z-[100] hidden items-center justify-center p-3">
        <button type="button" onclick="closeLightbox()" aria-label="Đóng ảnh"
            class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/30 text-white flex items-center justify-center">
            <i class="fa-solid fa-xmark text-lg"></i>
        </button>
        <img id="lightbox-img" src="" alt="" class="max-w-full max-h-[88vh] rounded-lg object-contain shadow-2xl">
    </div>

    <!-- ===================================================================== -->
    <!-- TOAST THÔNG BÁO GỌN NHẸ (KHÔNG DÙNG ALERT)                            -->
    <!-- ===================================================================== -->
    <div id="toast-box" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-[110] hidden px-4 py-2.5 rounded-full bg-brand-800 text-white text-xs font-semibold shadow-xl"></div>

    <!-- ===================================================================== -->
    <!-- JAVASCRIPT: DỮ LIỆU THỰC TẾ, SLIDER 3S, LỌC DANH MỤC, GIỎ HÀNG        -->
    <!-- ===================================================================== -->
    <script>
        /* Hàm tạo link ảnh Google Drive chất lượng cao kèm fallback chống lỗi tải */
        function driveUrl(id, size = 900) {
            return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
        }

        function handleImgError(imgEl, label) {
            const driveId = imgEl.getAttribute('data-drive-id');
            const triedThumb = imgEl.getAttribute('data-tried-thumb');
            if (driveId && !triedThumb) {
                imgEl.setAttribute('data-tried-thumb', '1');
                imgEl.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w900`;
                return;
            }
            imgEl.onerror = null;
            const safeText = encodeURIComponent(label || 'Cay Canh Da Nang');
            imgEl.src = `https://placehold.co/600x450/e8f5e9/1b5e20?text=${safeText}`;
        }

        /* Định dạng tiền VNĐ chuẩn Flatsome WooCommerce */
        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        /* =================================================================== */
        /* 1. DỮ LIỆU DỊCH VỤ (10 HẠNG MỤC VỚI ĐÚNG ẢNH GOOGLE DRIVE CUNG CẤP) */
        /* =================================================================== */
        const SERVICES_DATA = [
            {
                cat: 'thiet-ke',
                groupName: 'Thiết kế cảnh quan',
                title: 'Thiết kế cảnh quan sân vườn biệt thự, nhà phố',
                imgId: '1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h',
                desc: 'Khảo sát hiện trạng, lên bản vẽ phối cảnh 2D/3D tối ưu ánh sáng, phong thủy và hệ thống tưới tự động cho sân vườn biệt thự, nhà phố tại Đà Nẵng.'
            },
            {
                cat: 'thiet-ke',
                groupName: 'Thiết kế cảnh quan',
                title: 'Thiết kế cảnh quan resort, khách sạn, quán cafe',
                imgId: '1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe',
                desc: 'Kiến tạo không gian nghỉ dưỡng xanh mát, điểm nhấn check-in ấn tượng phù hợp khí hậu ven biển Đà Nẵng cho resort, khách sạn và quán cafe sân vườn.'
            },
            {
                cat: 'thiet-ke',
                groupName: 'Thiết kế cảnh quan',
                title: 'Thiết kế cảnh quan khu công nghiệp, nhà máy, công viên, đô thị',
                imgId: '15wKCupAhZYRd5XDrUzPB3-XlI07cpmgs',
                desc: 'Quy hoạch mảng xanh đạt chuẩn tỷ lệ cây xanh KCN, chọn lọc cây chịu gió bão tốt, giảm bụi và tạo cảnh quan xanh sạch đẹp cho nhà máy và khu đô thị.'
            },
            {
                cat: 'thi-cong',
                groupName: 'Thi công cây xanh & Cảnh quan',
                title: 'Thi công trồng cây xanh công trình, cây bóng mát',
                imgId: '13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc',
                desc: 'Trồng mới và di dời cây bóng mát kích thước lớn bằng thiết bị chuyên dụng, xử lý giá thể, chống chỏi an toàn gió bão và bảo hành cây sống khỏe.'
            },
            {
                cat: 'thi-cong',
                groupName: 'Thi công cây xanh & Cảnh quan',
                title: 'Thi công thảm cỏ, mảng xanh văn phòng, vườn tường đứng',
                imgId: '1pcLyF7lhiBgqRa4uagt1DkQ8BhzvXcgR',
                desc: 'Trải thảm cỏ mịn đẹp, lắp đặt vườn tường đứng xanh mát và hệ thống cây xanh văn phòng giúp thanh lọc không khí, nâng tầm không gian làm việc.'
            },
            {
                cat: 'thi-cong',
                groupName: 'Thi công cây xanh & Cảnh quan',
                title: 'Thi công tiểu cảnh sân vườn, hồ cá Koi, hòn non bộ',
                imgId: '1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5',
                desc: 'Thi công trọn gói hồ cá Koi chuẩn hệ lọc sạch trong, thác nước, hòn non bộ và tiểu cảnh đá tự nhiên mang lại sinh khí tài lộc cho gia chủ.'
            },
            {
                cat: 'cung-cap',
                groupName: 'Cung cấp cây xanh & Vật tư',
                title: 'Cung cấp cây công trình, cây bóng mát, cây ăn trái',
                imgId: '1BAb1IC-_xa7qjULPq9Zgy-pUwHD0hsNe',
                desc: 'Nguồn cây dồi dào trực tiếp từ vườn ươm: Bàng Đài Loan, Giáng Hương, Lát Hoa, Lộc Vừng, Xoài, Vú Sữa, Bưởi... Giá cạnh tranh cho nhà thầu và chủ đầu tư.'
            },
            {
                cat: 'cung-cap',
                groupName: 'Cung cấp cây xanh & Vật tư',
                title: 'Cung cấp thảm cỏ (cỏ nhung nhật, cỏ lá gừng...)',
                imgId: '1Z1tbwY2gM3mMwbMxs7BGElkvq3b2N2Bd',
                desc: 'Cung cấp sỉ và lẻ các loại cỏ nhung nhật, cỏ lá gừng thường, cỏ lá gừng thái, cỏ đậu phộng tươi mới cắt trong ngày, giao nhanh tận công trình.'
            },
            {
                cat: 'cham-soc',
                groupName: 'Chăm sóc & Bảo dưỡng định kỳ',
                title: 'Cắt tỉa cây xanh, thảm cỏ, bón phân, phòng trừ sâu bệnh',
                imgId: '1cHrftO3Yhw2CWtOzwdOpYPSfWM59E8vK',
                desc: 'Dịch vụ bảo dưỡng cảnh quan định kỳ theo tháng/quý cho resort, công ty, nhà máy và biệt thự: cắt cỏ, tạo dáng cây, bón phân và phun thuốc sinh học an toàn.'
            },
            {
                cat: 'cham-soc',
                groupName: 'Chăm sóc & Bảo dưỡng định kỳ',
                title: 'Dịch vụ cắt tỉa cây cao đô thị, xử lý cây ngã đổ',
                imgId: '1M4t61jAOHdR37YZFSmaWcGaSWeP2dFCb',
                desc: 'Đội ngũ chuyên nghiệp có xe cẩu, máy cưa chuyên dụng tỉa nhánh phòng chống mùa mưa bão Đà Nẵng và thu dọn xử lý cây ngã đổ nhanh chóng, an toàn.'
            }
        ];

        /* =================================================================== */
        /* 2. DỮ LIỆU SẢN PHẨM CHUẨN DANH MỤC & GIÁ FLATSOME                   */
        /* =================================================================== */
        const PRODUCTS_DATA = [
            // Nhóm 1: Cây bóng mát / Cây công trình
            {
                id: 'p1',
                cat: 'cay-bong-mat',
                catLabel: 'Cây bóng mát / Cây công trình',
                name: 'Cây Bàng Đài Loan công trình tán tầng đẹp',
                oldPrice: 650000,
                price: 550000,
                discount: 15,
                unit: 'Cây',
                imgId: '1mFudmHg2bx2LqNCi5vQrAPAE5KTbHk2w',
                desc: 'Cây Bàng Đài Loan dáng thẳng, tán phân tầng tự nhiên, rụng ít lá, cực kỳ được ưa chuộng cho đường phố, biệt thự và khu công nghiệp tại Đà Nẵng.'
            },
            {
                id: 'p2',
                cat: 'cay-bong-mat',
                catLabel: 'Cây bóng mát / Cây công trình',
                name: 'Cây Giáng Hương bóng mát hoa vàng thơm',
                oldPrice: 1200000,
                price: 980000,
                discount: 18,
                unit: 'Cây',
                imgId: '1BAb1IC-_xa7qjULPq9Zgy-pUwHD0hsNe',
                desc: 'Cây Giáng Hương thân gỗ quý, tán rộng xanh mát quanh năm, hoa màu vàng rực rỡ có hương thơm dịu nhẹ, chịu hạn và gió biển tốt.'
            },
            {
                id: 'p3',
                cat: 'cay-bong-mat',
                catLabel: 'Cây bóng mát / Cây công trình',
                name: 'Cây Lát Hoa công trình dâm ủ rễ khỏe',
                oldPrice: 950000,
                price: 820000,
                discount: 14,
                unit: 'Cây',
                imgId: '13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc',
                desc: 'Cây Lát Hoa đã qua dâm ủ kỹ tại vườn ươm, bầu rễ chắc chắn, sinh trưởng nhanh, thích hợp trồng vỉa hè, công viên và khuôn viên nhà máy.'
            },
            {
                id: 'p4',
                cat: 'cay-bong-mat',
                catLabel: 'Cây bóng mát / Cây công trình',
                name: 'Cây Lộc Vừng công trình tán đẹp phong thủy',
                oldPrice: 1450000,
                price: 1190000,
                discount: 18,
                unit: 'Cây',
                imgId: '1mFudmHg2bx2LqNCi5vQrAPAE5KTbHk2w',
                desc: 'Cây Lộc Vừng biểu tượng tài lộc, chùm hoa đỏ rủ mềm mại, rất phù hợp trồng sân vườn biệt thự, nhà hàng và resort.'
            },

            // Nhóm 2: Cây bụi / Cây trồng viền
            {
                id: 'p5',
                cat: 'cay-bui',
                catLabel: 'Cây bụi / Cây trồng viền',
                name: 'Cây Chuỗi Ngọc trồng viền hàng rào',
                oldPrice: 15000,
                price: 12000,
                discount: 20,
                unit: 'Bầu',
                imgId: '1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV',
                desc: 'Cây Chuỗi Ngọc lá vàng xanh nổi bật, dễ cắt tỉa tạo hình khối, thích hợp trồng viền lối đi, dải phân cách và khuôn viên công viên.'
            },
            {
                id: 'p6',
                cat: 'cay-bui',
                catLabel: 'Cây bụi / Cây trồng viền',
                name: 'Cây Cẩm Tú Mai hoa tím trồng nền cảnh quan',
                oldPrice: 18000,
                price: 14000,
                discount: 22,
                unit: 'Bầu',
                imgId: '1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV',
                desc: 'Cây bụi ra hoa tím quanh năm, phát triển khỏe dưới nắng gắt miền Trung, tạo thảm hoa mềm mại cho bồn cây và sân vườn.'
            },
            {
                id: 'p7',
                cat: 'cay-bui',
                catLabel: 'Cây bụi / Cây trồng viền',
                name: 'Cây Bạch Trinh Biển trồng tiểu cảnh lối đi',
                oldPrice: 25000,
                price: 20000,
                discount: 20,
                unit: 'Bầu',
                imgId: '1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV',
                desc: 'Bạch Trinh Biển lá xanh bóng, hoa trắng thanh lịch, chịu bóng bán phần và chịu gió biển cực tốt cho khách sạn, resort Đà Nẵng.'
            },
            {
                id: 'p8',
                cat: 'cay-bui',
                catLabel: 'Cây bụi / Cây trồng viền',
                name: 'Cây Ắc Ó cắt tỉa hàng rào xanh công trình',
                oldPrice: 16000,
                price: 13000,
                discount: 19,
                unit: 'Bầu',
                imgId: '1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV',
                desc: 'Cây Ắc Ó phân nhánh dày, chịu cắt tỉa thường xuyên, giữ màu xanh đậm bền đẹp cho hàng rào biệt thự và khu đô thị.'
            },

            // Nhóm 3: Cây nội thất / Cây văn phòng
            {
                id: 'p9',
                cat: 'cay-noi-that',
                catLabel: 'Cây nội thất / Cây văn phòng',
                name: 'Cây Kim Tiền chậu sứ trang trí văn phòng',
                oldPrice: 320000,
                price: 260000,
                discount: 19,
                unit: 'Chậu',
                imgId: '1h6rJ4EcqV8Kean-8CHC6TR5rWj0EE8nQ',
                desc: 'Cây Kim Tiền xanh mướt, sức sống bền bỉ trong phòng điều hòa, mang ý nghĩa chiêu tài hút lộc cho văn phòng và phòng khách.'
            },
            {
                id: 'p10',
                cat: 'cay-noi-that',
                catLabel: 'Cây nội thất / Cây văn phòng',
                name: 'Cây Bàng Singapore nội thất dáng cao sang trọng',
                oldPrice: 480000,
                price: 390000,
                discount: 19,
                unit: 'Chậu',
                imgId: '1h6rJ4EcqV8Kean-8CHC6TR5rWj0EE8nQ',
                desc: 'Bàng Singapore lá to xanh đậm, phong cách hiện đại tối giản, tạo điểm nhấn đẳng cấp cho sảnh công ty, showroom và căn hộ.'
            },
            {
                id: 'p11',
                cat: 'cay-noi-that',
                catLabel: 'Cây nội thất / Cây văn phòng',
                name: 'Cây Trầu Bà Thanh Xuân lọc không khí văn phòng',
                oldPrice: 280000,
                price: 230000,
                discount: 18,
                unit: 'Chậu',
                imgId: '1pcLyF7lhiBgqRa4uagt1DkQ8BhzvXcgR',
                desc: 'Trầu Bà Thanh Xuân xẻ thùy nghệ thuật, hấp thụ khí độc hiệu quả, dễ chăm sóc trong không gian nội thất ít nắng.'
            },
            {
                id: 'p12',
                cat: 'cay-noi-that',
                catLabel: 'Cây nội thất / Cây văn phòng',
                name: 'Cây Phát Tài Núi nội thất phong thủy bền đẹp',
                oldPrice: 680000,
                price: 560000,
                discount: 18,
                unit: 'Chậu',
                imgId: '1h6rJ4EcqV8Kean-8CHC6TR5rWj0EE8nQ',
                desc: 'Phát Tài Núi thân gỗ dáng uyển chuyển, lá xanh tụ tán xum xuê, cực kỳ ít rụng lá và dễ chăm sóc trong sảnh khách sạn, văn phòng.'
            },

            // Nhóm 4: Các loại cỏ công trình
            {
                id: 'p13',
                cat: 'co-cong-trinh',
                catLabel: 'Các loại cỏ công trình',
                name: 'Cỏ Nhung Nhật thảm xanh mịn cao cấp',
                oldPrice: 55000,
                price: 45000,
                discount: 18,
                unit: 'm²',
                imgId: '1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4',
                desc: 'Cỏ Nhung Nhật lá kim nhỏ mịn như thảm nhung, chuyên dùng cho sân vườn biệt thự, đồi cỏ resort và khu vui chơi cao cấp.'
            },
            {
                id: 'p14',
                cat: 'co-cong-trinh',
                catLabel: 'Các loại cỏ công trình',
                name: 'Cỏ Lá Gừng Thái xanh đậm chịu bóng tốt',
                oldPrice: 38000,
                price: 30000,
                discount: 21,
                unit: 'm²',
                imgId: '1Z1tbwY2gM3mMwbMxs7BGElkvq3b2N2Bd',
                desc: 'Cỏ Lá Gừng Thái bản lá rộng đều, mọc sát đất, ít phải cắt tỉa và phát triển tốt cả dưới tán cây bóng mát.'
            },
            {
                id: 'p15',
                cat: 'co-cong-trinh',
                catLabel: 'Các loại cỏ công trình',
                name: 'Cỏ Lá Gừng Thường trồng công viên, nhà máy',
                oldPrice: 22000,
                price: 17000,
                discount: 23,
                unit: 'm²',
                imgId: '1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4',
                desc: 'Cỏ Lá Gừng truyền thống sức sống cực khỏe, chi phí kinh tế, chịu giẫm đạp tốt cho khuôn viên KCN, trường học và công viên.'
            },
            {
                id: 'p16',
                cat: 'co-cong-trinh',
                catLabel: 'Các loại cỏ công trình',
                name: 'Cỏ Đậu Phụng (Cỏ Lạc) phủ nền hoa vàng tươi',
                oldPrice: 30000,
                price: 24000,
                discount: 20,
                unit: 'm²',
                imgId: '1Z1tbwY2gM3mMwbMxs7BGElkvq3b2N2Bd',
                desc: 'Cỏ Đậu Phụng phủ xanh nhanh, chống xói mòn đất và nở hoa vàng rực rỡ quanh năm, lý tưởng cho taluy và sân vườn.'
            }
        ];

        /* =================================================================== */
        /* 3. DỮ LIỆU DỰ ÁN ĐÃ THI CÔNG (4 NHÓM CHÍNH)                         */
        /* =================================================================== */
        const PROJECTS_DATA = [
            {
                title: 'Khu công nghiệp & Nhà máy',
                imgId: '1G6ybKTsG3XMo1cwCIl5ll8zCpQX68mo0',
                desc: 'Thi công mảng xanh, trồng cây bóng mát chắn bụi và trải thảm cỏ đạt chuẩn môi trường cho các nhà máy tại KCN Hòa Khánh, KCN Liên Chiểu, KCN Hòa Cầm.'
            },
            {
                title: 'Resort, Khách sạn & Nhà hàng',
                imgId: '1Htt2r1MjYLGwcsj4sXJJcsQSkfPT6GJV',
                desc: 'Thiết kế và thi công cảnh quan nhiệt đới, tiểu cảnh lối vào và chăm sóc định kỳ cho chuỗi khách sạn, nhà hàng ven biển Mỹ Khê và Sơn Trà.'
            },
            {
                title: 'Đô thị, Công viên & Đường phố',
                imgId: '1bdNyoGMazJQeGMAsBLpJvLxFbGZxP703',
                desc: 'Cung cấp và trồng đồng bộ cây xanh vỉa hè, dải phân cách, công viên khu đô thị mới với hệ thống cọc chống an toàn gió bão.'
            },
            {
                title: 'Biệt thự & Sân vườn tư nhân',
                imgId: '1P6sSXCjN7iSZgtcArNeYxH98Dx5ZS9K1',
                desc: 'Hoàn thiện sân vườn biệt thự cao cấp, hồ cá Koi, cây bóng mát kết hợp cây bụi hoa lá màu hài hòa phong thủy.'
            }
        ];

        /* =================================================================== */
        /* 4. ẢNH THỰC TẾ (CHỈ HIỂN THỊ ẢNH THUẦN, KHÔNG GHI TÊN)             */
        /* =================================================================== */
        const REAL_PHOTO_IDS = [
            '1u9D-q5EcvzoH-1Dbga73dqsRhYLiJtCm',
            '1Lw_Pc_nkKOkFU1cME2e9zCJyDw6aEl34',
            '1qB4kgzGLXHybTiePHOM5ZB4z-LKAYRCN',
            '19Qqm2_lPRyksZzHaXvn6OwcMpyIDNSAI',
            '177dZa6XftFixx1-vnmAd6L3ORoM_ZhBh',
            '1egv_N3Qd1EFJ7koio79IdAXFyduPH_Xx',
            '1arAnFcWBwN1UacmWDUJPeMO3smjvbRrd',
            '1LDJPOWh8LM8JnH4jv0-cBCquUCMYKRNI',
            '1yVpqP4-9a9F6hczT7BaS6RVWP2CTWd8G',
            '1yxsgV_uvMRlBhRc3_t5Q7G63AhB9_Ejo',
            '1rUH8OYjK40frprIf6MNf1ofYR5FUA4N7',
            '13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc'
        ];

        /* =================================================================== */
        /* 5. DANH MỤC BÀI VIẾT TRANG CHỦ                                      */
        /* =================================================================== */
        const POSTS_DATA = [
            {
                cat: 'kinh-nghiem',
                catName: 'Kinh nghiệm trồng cây',
                date: '15/12/2026',
                title: 'Top 5 loại cây bóng mát công trình chịu bão tốt nhất tại Đà Nẵng',
                imgId: '1mFudmHg2bx2LqNCi5vQrAPAE5KTbHk2w',
                excerpt: 'Lựa chọn đúng giống cây rễ cọc bám chắc như Bàng Đài Loan, Giáng Hương, Lát Hoa giúp công trình xanh bền vững qua mùa mưa bão miền Trung.',
                content: 'Khí hậu Đà Nẵng có nắng gió biển và mùa mưa bão cuối năm. Vì vậy khi chọn cây công trình, chủ đầu tư nên ưu tiên các loại cây có bộ rễ bám sâu, thân dẻo dai và tán gọn như Bàng Đài Loan, Giáng Hương, Lát Hoa, Muồng Hoàng Yến hoặc Lộc Vừng. Bên cạnh đó, khâu đào hố đúng kỹ thuật và chống chỏi 3-4 trụ chắc chắn trong 6 tháng đầu đóng vai trò quyết định đến tỷ lệ sống khỏe của cây.'
            },
            {
                cat: 'thiet-ke',
                catName: 'Thiết kế sân vườn',
                date: '10/12/2026',
                title: 'Kinh nghiệm thiết kế sân vườn biệt thự kết hợp hồ cá Koi chuẩn phong thủy',
                imgId: '1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5',
                excerpt: 'Cách bố trí hướng nước, chọn cây trồng quanh hồ ít rụng lá và thiết kế hệ lọc đạt chuẩn giúp hồ cá luôn trong vắt quanh năm.',
                content: 'Một sân vườn biệt thự có hồ cá Koi đẹp cần đảm bảo sự cân bằng giữa cây xanh, đá tự nhiên và dòng chảy tuần hoàn. Xung quanh thành hồ nên trồng các loại cây ít rụng lá như Tùng La Hán, Chuối Rẻ Quạt, Dương Xỉ, Cỏ Lan Chi hoặc Lộc Vừng để hạn chế rác hữu cơ làm đục nước. Hệ thống lọc ngăn lắng - ngăn vi sinh cần chiếm từ 25-30% thể tích hồ.'
            },
            {
                cat: 'cham-soc',
                catName: 'Chăm sóc cây công trình',
                date: '04/12/2026',
                title: 'Cách trồng và chăm sóc thảm cỏ Nhung Nhật xanh mướt không bị úa vàng',
                imgId: '1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4',
                excerpt: 'Hướng dẫn làm đất thoát nước, lịch tưới ẩm và chu kỳ bón phân đạm hữu cơ giúp thảm cỏ Nhung Nhật luôn êm mượt như mới trải.',
                content: 'Cỏ Nhung Nhật ưa nắng trực tiếp và đất tơi xốp thoát nước tốt. Trước khi trải cỏ cần dọn sạch cỏ dại, rải lớp đất pha cát và phân hữu cơ hoai mục dày 3-5cm. Trong 15 ngày đầu cần tưới phun sương đều 2 lần/ngày để rễ nhanh bám đất. Định kỳ 30-45 ngày nên cắt tỉa sát mặt 1 lần và bón bổ sung phân NPK loãng để giữ màu xanh non đồng đều.'
            },
            {
                cat: 'cham-soc',
                catName: 'Chăm sóc cây công trình',
                date: '28/11/2026',
                title: 'Quy trình cắt tỉa cây cao đô thị an toàn trước mùa mưa bão',
                imgId: '1M4t61jAOHdR37YZFSmaWcGaSWeP2dFCb',
                excerpt: 'Cắt hạ độ cao hợp lý, tỉa thưa tán gió lùa và kiểm tra sâu mục gốc giúp hạn chế tối đa nguy cơ gãy đổ cây xanh đô thị.',
                content: 'Trước mỗi mùa mưa bão, việc cắt tỉa tạo tán thông thoáng cho cây cao là hạng mục cực kỳ quan trọng tại các khu dân cư, trường học và nhà máy. Kỹ thuật chuẩn là tỉa bỏ cành khô, cành vươn quá dài mất trọng tâm, giữ dáng tán cân đối để gió đi xuyên qua tán thay vì cản gió gây bật gốc.'
            }
        ];

        /* =================================================================== */
        /* TRẠNG THÁI ỨNG DỤNG                                                 */
        /* =================================================================== */
        let currentServiceCat = 'all';
        let currentProdCat = 'all';
        let currentBlogCat = 'all';
        let currentSearchKeyword = '';
        let cart = [];

        /* =================================================================== */
        /* RENDER DỊCH VỤ                                                      */
        /* =================================================================== */
        function renderServices() {
            const container = document.getElementById('services-grid');
            const filtered = currentServiceCat === 'all'
                ? SERVICES_DATA
                : SERVICES_DATA.filter(item => item.cat === currentServiceCat);

            container.innerHTML = filtered.map((item, idx) => `
                <article class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="relative aspect-[4/3] overflow-hidden bg-gray-100 cursor-pointer" onclick="openServiceDetail(${SERVICES_DATA.indexOf(item)})">
                        <img src="${driveUrl(item.imgId, 700)}" data-drive-id="${item.imgId}" alt="${item.title}"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                            loading="lazy" onerror="handleImgError(this, 'Dịch vụ')">
                    </div>
                    <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="text-[10.5px] font-semibold text-brand-600 uppercase mb-1">${item.groupName}</div>
                            <h3 class="text-[12.5px] sm:text-[13px] font-semibold text-gray-800 leading-snug break-words cursor-pointer hover:text-brand-700"
                                onclick="openServiceDetail(${SERVICES_DATA.indexOf(item)})">
                                ${item.title}
                            </h3>
                        </div>
                        <button type="button" onclick="openServiceDetail(${SERVICES_DATA.indexOf(item)})"
                            class="mt-2.5 w-full py-1.5 text-[11.5px] font-semibold text-brand-700 bg-brand-50 hover:bg-brand-700 hover:text-white rounded border border-brand-200 transition">
                            Xem chi tiết
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function filterServices(cat) {
            currentServiceCat = cat;
            document.querySelectorAll('.service-tab-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-service-cat') === cat;
                btn.className = isActive
                    ? 'service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-brand-700 text-white border border-brand-700 transition'
                    : 'service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition';
            });
            renderServices();
        }

        function openServiceDetail(index) {
            const s = SERVICES_DATA[index];
            if (!s) return;
            document.getElementById('modal-title').textContent = s.title;
            document.getElementById('modal-body').innerHTML = `
                <img src="${driveUrl(s.imgId, 1000)}" data-drive-id="${s.imgId}" alt="${s.title}"
                    class="w-full max-h-[280px] object-cover rounded-lg" onerror="handleImgError(this, 'Dịch vụ')">
                <p class="text-xs font-semibold text-brand-700 uppercase">${s.groupName}</p>
                <p>${s.desc}</p>
                <div class="pt-2 flex flex-wrap gap-2">
                    <a href="#form-bao-gia" onclick="prefillQuote('${s.title.replace(/'/g, '')}'); closeDetailModal();"
                        class="flex-1 text-center py-2.5 px-4 bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold rounded-lg transition">
                        Yêu cầu báo giá dịch vụ này
                    </a>
                    <a href="tel:0935718939"
                        class="py-2.5 px-4 border border-brand-700 text-brand-700 hover:bg-brand-50 text-xs font-bold rounded-lg transition">
                        Gọi 0935.718.939
                    </a>
                </div>
            `;
            openDetailModal();
        }

        /* =================================================================== */
        /* RENDER SẢN PHẨM CHUẨN THEME FLATSOME (2 CỘT MOBILE, CHỮ NHỎ RÕ)     */
        /* =================================================================== */
        function renderProducts() {
            const container = document.getElementById('products-grid');
            const statusBar = document.getElementById('search-status-bar');
            const statusText = document.getElementById('search-status-text');

            let filtered = PRODUCTS_DATA;
            if (currentProdCat !== 'all') {
                filtered = filtered.filter(p => p.cat === currentProdCat);
            }
            if (currentSearchKeyword.trim() !== '') {
                const kw = currentSearchKeyword.trim().toLowerCase();
                filtered = filtered.filter(p =>
                    p.name.toLowerCase().includes(kw) ||
                    p.catLabel.toLowerCase().includes(kw) ||
                    p.desc.toLowerCase().includes(kw)
                );
                statusBar.classList.remove('hidden');
                statusText.textContent = `Tìm thấy ${filtered.length} sản phẩm cho từ khóa "${currentSearchKeyword}"`;
            } else {
                statusBar.classList.add('hidden');
            }

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="col-span-full text-center py-10 bg-white rounded-xl border border-gray-200">
                        <p class="text-sm text-gray-600 mb-3">Không tìm thấy sản phẩm phù hợp với từ khóa của bạn.</p>
                        <button type="button" onclick="clearSearch()" class="px-4 py-2 bg-brand-700 text-white text-xs font-semibold rounded-lg">Xem tất cả sản phẩm</button>
                    </div>
                `;
                return;
            }

            container.innerHTML = filtered.map(p => `
                <article class="bg-white rounded-lg border border-gray-200 overflow-hidden hover:shadow-md transition flex flex-col">
                    <!-- Hộp ảnh sản phẩm với badge % giảm giá góc trái bên trên chuẩn Flatsome -->
                    <div class="relative aspect-square bg-gray-100 overflow-hidden cursor-pointer" onclick="openProductDetail('${p.id}')">
                        <span class="flatsome-sale-badge">-${p.discount}%</span>
                        <img src="${driveUrl(p.imgId, 700)}" data-drive-id="${p.imgId}" alt="${p.name}"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                            loading="lazy" onerror="handleImgError(this, 'Sản phẩm')">
                    </div>

                    <!-- Thông tin sản phẩm chuẩn Flatsome: tên chữ nhỏ đầy đủ không cắt, giá gốc gạch ngang + giá giảm -->
                    <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between text-center">
                        <div>
                            <div class="text-[10px] text-gray-400 uppercase tracking-wide mb-1">${p.catLabel}</div>
                            <h3 class="text-[12.5px] sm:text-[13px] font-medium text-gray-800 leading-snug break-words cursor-pointer hover:text-brand-700 mb-1.5"
                                onclick="openProductDetail('${p.id}')">
                                ${p.name}
                            </h3>
                        </div>

                        <div class="pt-1">
                            <!-- Giá chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline justify-center gap-x-1.5 gap-y-0.5 mb-2">
                                <span class="text-[11px] sm:text-xs text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                                <span class="text-[13px] sm:text-sm font-bold text-brand-700">${formatVND(p.price)}</span>
                                <span class="text-[10.5px] text-gray-500">/${p.unit}</span>
                            </div>

                            <button type="button" onclick="addToCart('${p.id}')"
                                class="w-full py-1.5 px-2 bg-brand-700 hover:bg-brand-800 text-white text-[11.5px] font-semibold rounded transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ hàng
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function filterProducts(cat) {
            currentProdCat = cat;
            document.querySelectorAll('.prod-tab-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-prod-cat') === cat;
                btn.className = isActive
                    ? 'prod-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-brand-700 text-white border border-brand-700 transition'
                    : 'prod-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition';
            });
            renderProducts();
        }

        function openProductDetail(id) {
            const p = PRODUCTS_DATA.find(item => item.id === id);
            if (!p) return;
            document.getElementById('modal-title').textContent = p.name;
            document.getElementById('modal-body').innerHTML = `
                <div class="relative rounded-lg overflow-hidden">
                    <span class="flatsome-sale-badge">-${p.discount}%</span>
                    <img src="${driveUrl(p.imgId, 900)}" data-drive-id="${p.imgId}" alt="${p.name}"
                        class="w-full max-h-[290px] object-cover rounded-lg" onerror="handleImgError(this, 'Sản phẩm')">
                </div>
                <div class="text-xs text-gray-500 uppercase font-semibold">${p.catLabel}</div>
                <div class="flex items-baseline gap-2">
                    <span class="text-sm text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                    <span class="text-lg font-extrabold text-brand-700">${formatVND(p.price)}</span>
                    <span class="text-xs text-gray-500">/ ${p.unit}</span>
                </div>
                <p>${p.desc}</p>
                <div class="pt-2 flex flex-wrap gap-2">
                    <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();"
                        class="flex-1 py-2.5 px-4 bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold rounded-lg transition">
                        <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ hàng
                    </button>
                    <a href="#form-bao-gia" onclick="prefillQuote('Đặt mua: ${p.name.replace(/'/g, '')}'); closeDetailModal();"
                        class="py-2.5 px-4 border border-brand-700 text-brand-700 hover:bg-brand-50 text-xs font-bold rounded-lg transition">
                        Báo giá sỉ công trình
                    </a>
                </div>
            `;
            openDetailModal();
        }

        /* =================================================================== */
        /* RENDER DỰ ÁN ĐÃ THI CÔNG                                            */
        /* =================================================================== */
        function renderProjects() {
            const container = document.getElementById('projects-grid');
            container.innerHTML = PROJECTS_DATA.map((proj, idx) => `
                <article class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col cursor-pointer"
                    onclick="openProjectDetail(${idx})">
                    <div class="aspect-[4/3] overflow-hidden bg-gray-100">
                        <img src="${driveUrl(proj.imgId, 800)}" data-drive-id="${proj.imgId}" alt="${proj.title}"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                            loading="lazy" onerror="handleImgError(this, 'Dự án')">
                    </div>
                    <div class="p-3 text-center">
                        <h3 class="text-[13px] sm:text-sm font-bold text-gray-800 hover:text-brand-700 leading-snug">${proj.title}</h3>
                    </div>
                </article>
            `).join('');
        }

        function openProjectDetail(idx) {
            const proj = PROJECTS_DATA[idx];
            if (!proj) return;
            document.getElementById('modal-title').textContent = 'Dự án: ' + proj.title;
            document.getElementById('modal-body').innerHTML = `
                <img src="${driveUrl(proj.imgId, 1000)}" data-drive-id="${proj.imgId}" alt="${proj.title}"
                    class="w-full max-h-[300px] object-cover rounded-lg" onerror="handleImgError(this, 'Dự án')">
                <p>${proj.desc}</p>
                <div class="pt-2">
                    <a href="#form-bao-gia" onclick="prefillQuote('Tư vấn dự án: ${proj.title.replace(/'/g, '')}'); closeDetailModal();"
                        class="block w-full text-center py-2.5 bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold rounded-lg transition">
                        Đăng ký khảo sát dự án tương tự
                    </a>
                </div>
            `;
            openDetailModal();
        }

        /* =================================================================== */
        /* RENDER ẢNH THỰC TẾ (TUYỆT ĐỐI CHỈ ĐỂ ẢNH, KHÔNG GHI TÊN)           */
        /* =================================================================== */
        function renderRealPhotos() {
            const container = document.getElementById('real-photos-grid');
            container.innerHTML = REAL_PHOTO_IDS.map(id => `
                <div class="aspect-[4/3] rounded-lg overflow-hidden bg-gray-200 cursor-pointer shadow-sm hover:shadow-md transition"
                    onclick="openLightbox('${id}')">
                    <img src="${driveUrl(id, 700)}" data-drive-id="${id}" alt=""
                        class="w-full h-full object-cover hover:scale-105 transition duration-500"
                        loading="lazy" onerror="handleImgError(this, 'Ảnh thực tế')">
                </div>
            `).join('');
        }

        function openLightbox(id) {
            const img = document.getElementById('lightbox-img');
            img.setAttribute('data-drive-id', id);
            img.removeAttribute('data-tried-thumb');
            img.src = driveUrl(id, 1400);
            img.onerror = function () { handleImgError(this, 'Ảnh thực tế'); };
            const lb = document.getElementById('lightbox-modal');
            lb.classList.remove('hidden');
            lb.classList.add('flex');
        }

        function closeLightbox() {
            const lb = document.getElementById('lightbox-modal');
            lb.classList.add('hidden');
            lb.classList.remove('flex');
        }

        /* =================================================================== */
        /* RENDER TIN TỨC / BÀI VIẾT TRANG CHỦ                                 */
        /* =================================================================== */
        function renderPosts() {
            const container = document.getElementById('posts-grid');
            const filtered = currentBlogCat === 'all'
                ? POSTS_DATA
                : POSTS_DATA.filter(p => p.cat === currentBlogCat);

            container.innerHTML = filtered.map(post => {
                const realIndex = POSTS_DATA.indexOf(post);
                return `
                    <article class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] bg-gray-100 overflow-hidden cursor-pointer" onclick="openPostDetail(${realIndex})">
                            <img src="${driveUrl(post.imgId, 700)}" data-drive-id="${post.imgId}" alt="${post.title}"
                                class="w-full h-full object-cover hover:scale-105 transition duration-500"
                                loading="lazy" onerror="handleImgError(this, 'Tin tức')">
                        </div>
                        <div class="p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <div class="flex items-center justify-between text-[11px] text-gray-500 mb-1.5">
                                    <span class="font-semibold text-brand-700">${post.catName}</span>
                                    <span>${post.date}</span>
                                </div>
                                <h3 class="text-[13.5px] font-bold text-gray-800 leading-snug mb-1.5 cursor-pointer hover:text-brand-700"
                                    onclick="openPostDetail(${realIndex})">
                                    ${post.title}
                                </h3>
                                <p class="text-xs text-gray-600 leading-relaxed">${post.excerpt}</p>
                            </div>
                            <button type="button" onclick="openPostDetail(${realIndex})"
                                class="mt-3 text-left text-xs font-bold text-brand-700 hover:underline">
                                Đọc bài viết →
                            </button>
                        </div>
                    </article>
                `;
            }).join('');
        }

        function filterPosts(cat) {
            currentBlogCat = cat;
            document.querySelectorAll('.blog-tab-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-blog-cat') === cat;
                btn.className = isActive
                    ? 'blog-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-brand-700 text-white border border-brand-700 transition'
                    : 'blog-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-300 hover:border-brand-700 hover:text-brand-700 transition';
            });
            renderPosts();
        }

        function openPostDetail(idx) {
            const post = POSTS_DATA[idx];
            if (!post) return;
            document.getElementById('modal-title').textContent = post.title;
            document.getElementById('modal-body').innerHTML = `
                <div class="flex items-center gap-3 text-xs text-gray-500">
                    <span class="font-semibold text-brand-700">${post.catName}</span>
                    <span>•</span>
                    <span>${post.date}</span>
                </div>
                <img src="${driveUrl(post.imgId, 1000)}" data-drive-id="${post.imgId}" alt="${post.title}"
                    class="w-full max-h-[280px] object-cover rounded-lg" onerror="handleImgError(this, 'Tin tức')">
                <p class="font-medium text-gray-800">${post.excerpt}</p>
                <p>${post.content}</p>
                <div class="p-3 bg-brand-50 rounded-lg border border-brand-100 text-xs text-brand-800">
                    Cần tư vấn trực tiếp tại Đà Nẵng? Liên hệ Hotline/Zalo: <strong>0935.718.939</strong> — 44 Lê Thanh Nghị, Hòa Cường, Đà Nẵng.
                </div>
            `;
            openDetailModal();
        }

        /* =================================================================== */
        /* QUẢN LÝ GIỎ HÀNG                                                    */
        /* =================================================================== */
        function addToCart(productId) {
            const prod = PRODUCTS_DATA.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${prod.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const subtotal = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            document.getElementById('cart-count-badge').textContent = totalQty;
            document.getElementById('cart-subtotal').textContent = formatVND(subtotal);

            const listEl = document.getElementById('cart-items-list');
            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-12 text-gray-500 text-xs">
                        <i class="fa-solid fa-basket-shopping text-3xl text-gray-300 mb-2 block"></i>
                        Giỏ hàng hiện đang trống.
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex items-center gap-3 p-2.5 bg-gray-50 rounded-lg border border-gray-200">
                    <img src="${driveUrl(item.imgId, 200)}" data-drive-id="${item.imgId}" alt="${item.name}"
                        class="w-14 h-14 rounded object-cover flex-shrink-0" onerror="handleImgError(this, 'SP')">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</div>
                        <div class="text-xs font-bold text-brand-700 mt-0.5">${formatVND(item.price)}</div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 bg-white text-xs font-bold">-</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 bg-white text-xs font-bold">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function checkoutCartToQuote() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm vào giỏ hàng');
                return;
            }
            const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
            const total = cart.reduce((s, i) => s + i.price * i.qty, 0);
            prefillQuote(`Đơn đặt hàng từ giỏ: ${summary} — Tạm tính: ${formatVND(total)}`);
            closeCartDrawer();
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        }

        function openCartDrawer() {
            document.getElementById('cart-overlay').classList.remove('hidden');
            document.getElementById('cart-drawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cart-overlay').classList.add('hidden');
            document.getElementById('cart-drawer').classList.add('translate-x-full');
        }

        /* =================================================================== */
        /* TÌM KIẾM SẢN PHẨM                                                   */
        /* =================================================================== */
        document.getElementById('header-search-form').addEventListener('submit', function (e) {
            e.preventDefault();
            currentSearchKeyword = document.getElementById('header-search-input').value;
            currentProdCat = 'all';
            filterProducts('all');
            document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
        });

        function clearSearch() {
            currentSearchKeyword = '';
            document.getElementById('header-search-input').value = '';
            renderProducts();
        }

        /* =================================================================== */
        /* FORM BÁO GIÁ TRANG CHỦ                                              */
        /* =================================================================== */
        function prefillQuote(text) {
            const noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = text;
                noteEl.focus();
            }
        }

        document.getElementById('quote-form').addEventListener('submit', function (e) {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            const service = document.getElementById('q-service').value;
            const box = document.getElementById('quote-success-box');
            const detail = document.getElementById('quote-success-detail');

            detail.textContent = `Cảm ơn anh/chị ${name} (${phone}). Yêu cầu "${service}" đã được ghi nhận. Cây Cảnh Công Trình Đà Nẵng sẽ gọi lại tư vấn nhanh nhất!`;
            box.classList.remove('hidden');
            this.reset();
            showToast('Gửi yêu cầu báo giá thành công!');
        });

        /* =================================================================== */
        /* BANNER SLIDER TỰ ĐỘNG TRƯỢT 3 GIÂY (3000ms)                         */
        /* =================================================================== */
        let activeSlideIndex = 0;
        let bannerTimer = null;

        function showSlide(index) {
            const slides = document.querySelectorAll('#hero-slider .banner-slide');
            const dots = document.querySelectorAll('#banner-dots button');
            if (!slides.length) return;

            activeSlideIndex = (index + slides.length) % slides.length;
            slides.forEach((s, i) => {
                s.classList.toggle('active', i === activeSlideIndex);
            });
            dots.forEach((d, i) => {
                if (i === activeSlideIndex) {
                    d.className = 'w-6 h-2 rounded-full bg-white transition-all';
                } else {
                    d.className = 'w-2 h-2 rounded-full bg-white/50 transition-all';
                }
            });
        }

        function startBannerAutoPlay() {
            stopBannerAutoPlay();
            bannerTimer = setInterval(() => {
                showSlide(activeSlideIndex + 1);
            }, 3000);
        }

        function stopBannerAutoPlay() {
            if (bannerTimer) {
                clearInterval(bannerTimer);
                bannerTimer = null;
            }
        }

        /* =================================================================== */
        /* MOBILE MENU & MODAL HELPERS                                         */
        /* =================================================================== */
        function openMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
            document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.add('hidden');
            document.getElementById('mobile-drawer').classList.add('-translate-x-full');
        }

        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        function openDetailModal() {
            const m = document.getElementById('detail-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
        }

        function closeDetailModal() {
            const m = document.getElementById('detail-modal');
            m.classList.add('hidden');
            m.classList.remove('flex');
        }

        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toast-box');
            box.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('hidden');
            }, 2600);
        }

        /* =================================================================== */
        /* KHỞI TẠO KHI TRANG TẢI XONG                                         */
        /* =================================================================== */
        window.addEventListener('DOMContentLoaded', () => {
            renderServices();
            renderProducts();
            renderProjects();
            renderRealPhotos();
            renderPosts();
            updateCartUI();

            // Gắn sự kiện banner slider 3 giây
            document.getElementById('banner-prev').addEventListener('click', () => {
                showSlide(activeSlideIndex - 1);
                startBannerAutoPlay();
            });
            document.getElementById('banner-next').addEventListener('click', () => {
                showSlide(activeSlideIndex + 1);
                startBannerAutoPlay();
            });
            document.querySelectorAll('#banner-dots button').forEach(dot => {
                dot.addEventListener('click', () => {
                    showSlide(parseInt(dot.getAttribute('data-slide'), 10));
                    startBannerAutoPlay();
                });
            });
            const sliderEl = document.getElementById('hero-slider');
            sliderEl.addEventListener('mouseenter', stopBannerAutoPlay);
            sliderEl.addEventListener('mouseleave', startBannerAutoPlay);
            startBannerAutoPlay();

            // Gắn sự kiện Menu mobile & Giỏ hàng
            document.getElementById('mobile-menu-open').addEventListener('click', openMobileMenu);
            document.getElementById('mobile-menu-close').addEventListener('click', closeMobileMenu);
            document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileMenu);

            document.getElementById('cart-open-btn').addEventListener('click', openCartDrawer);
            document.getElementById('cart-close-btn').addEventListener('click', closeCartDrawer);
            document.getElementById('cart-overlay').addEventListener('click', closeCartDrawer);

            // Đóng modal khi click ra ngoài
            document.getElementById('detail-modal').addEventListener('click', function (e) {
                if (e.target === this) closeDetailModal();
            });
            document.getElementById('lightbox-modal').addEventListener('click', function (e) {
                if (e.target === this) closeLightbox();
            });
        });
    </script>
</body>
</html>
