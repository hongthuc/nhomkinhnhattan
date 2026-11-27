<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN | nhomkinhnhattan.com</title>
  <meta name="description" content="CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN - Chuyên thiết kế, sản xuất, thi công Cửa nhôm Xingfa, Cửa kính cường lực, Cửa tự động, Cầu thang kính, Kính ốp bếp, Phòng tắm kính tại Đà Nẵng. Hotline: 0909.601.890" />

  <!-- Open Graph & Thumbnail Chia Sẻ Mạng Xã Hội (Sử dụng Logo Công Ty) -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://nhomkinhnhattan.com/" />
  <meta property="og:site_name" content="CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN" />
  <meta property="og:title" content="CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN - Cửa Nhôm Xingfa & Kính Cường Lực Đà Nẵng" />
  <meta property="og:description" content="Thi công cửa nhôm Xingfa chính hãng, cửa kính cường lực, cầu thang kính, kính ốp bếp, phòng tắm kính tại Đà Nẵng. Hotline: 0909.601.890." />
  <meta property="og:image" content="https://nhomkinhnhattan.com/wp-content/uploads/logo-nhom-kinh-nhat-tan.png" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN" />
  <meta name="twitter:description" content="Nhôm kính xây dựng Nhật Tân Đà Nẵng - Uy tín, chất lượng, giá tốt nhất. Hotline: 0909.601.890" />
  <meta name="twitter:image" content="https://nhomkinhnhattan.com/wp-content/uploads/logo-nhom-kinh-nhat-tan.png" />

  <!-- Google Font Inter hỗ trợ đầy đủ tiếng Việt -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    // Cấu hình màu chủ đạo đồng bộ theo Logo Công ty Nhật Tân (Xanh Navy kiến trúc & Vàng Đồng cao cấp)
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: '#0B3B6E', // Xanh Navy đậm từ logo
              dark: '#07274A',
              mid: '#145293',
              light: '#EAF2FA',
              gold: '#D98218',    // Vàng đồng điểm nhấn từ logo
              goldDark: '#B86A0E',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Reset chuẩn đảm bảo không lệch phải, không tràn viền trên mọi trình duyệt */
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
      color: #1e293b;
      background-color: #ffffff;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 95% kích thước màn hình máy tính */
    .nt-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }
    @media (min-width: 768px) {
      .nt-container {
        width: 96%;
        max-width: 96%;
        padding-left: 14px;
        padding-right: 14px;
      }
    }
    @media (min-width: 1024px) {
      .nt-container {
        width: 95%;
        max-width: 95%;
        padding-left: 0;
        padding-right: 0;
      }
    }

    /* Dropdown Menu Flatsome mượt mà trên Desktop */
    .nav-dropdown {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }
    .nav-item:hover .nav-dropdown,
    .nav-item:focus-within .nav-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Tiêu đề Section phong cách Flatsome đơn giản, dễ dựng lại trên UX Builder */
    .flatsome-title-wrap {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      margin-bottom: 1.5rem;
    }
    .flatsome-title-line {
      height: 2px;
      background: #e2e8f0;
      flex: 1;
      max-width: 120px;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes ntPulse {
      0%, 100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(217, 130, 24, 0.45); }
      50% { transform: scale(1.05); box-shadow: 0 0 0 10px rgba(217, 130, 24, 0); }
    }
    .nt-pulse {
      animation: ntPulse 2.2s infinite;
    }
  </style>
</head>

<body class="bg-white text-slate-800 antialiased">

  <!-- ======================================================================= -->
  <!-- PHẦN 1: HEADER FLATSOME 2 HÀNG (KHÔNG CÓ NÚT GỌI NGAY, KHÔNG UXBUILDER BAR) -->
  <!-- ======================================================================= -->
  <header id="site-header" class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">

    <!-- HÀNG TRÊN: LOGO GỌN NHỎ + TÌM KIẾM + GIỎ HÀNG -->
    <div class="nt-container py-2.5 sm:py-3">
      <div class="flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút Menu Mobile (chỉ hiện trên điện thoại & tablet nhỏ) -->
        <button
          id="mobile-menu-btn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden inline-flex items-center justify-center p-2.5 rounded-lg border border-slate-200 text-brand hover:bg-brand-light transition shrink-0"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo Công Ty Chuyên Nghiệp (Chỉnh gọn nhỏ, sắc nét) -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group focus:outline-none" title="CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN">
          <svg class="w-9 h-9 sm:w-10 sm:h-10 shrink-0" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <!-- Khung nhôm kiến trúc bo góc -->
            <rect x="3" y="3" width="58" height="58" rx="12" fill="#0B3B6E" />
            <rect x="7" y="7" width="50" height="50" rx="9" stroke="#D98218" stroke-width="2" stroke-opacity="0.9" />
            <!-- Biểu tượng cánh cửa nhôm kính + mặt trời Nhật Tân -->
            <circle cx="44" cy="19" r="5" fill="#D98218" />
            <!-- Khung cửa chữ N-T cách điệu -->
            <path d="M16 46V20L32 39V20" stroke="#FFFFFF" stroke-width="4.2" stroke-linecap="round" stroke-linejoin="round" />
            <path d="M36 27H50M43 27V46" stroke="#F8FAFC" stroke-width="4.2" stroke-linecap="round" />
            <!-- Đường ánh kính chéo -->
            <path d="M16 48H50" stroke="#D98218" stroke-width="2.4" stroke-linecap="round" />
          </svg>
          <div class="leading-tight">
            <div class="text-[14px] sm:text-[16px] font-extrabold tracking-tight text-brand group-hover:text-brand-mid transition">
              NHẬT TÂN <span class="text-brand-gold">WINDOW</span>
            </div>
            <div class="text-[9.5px] sm:text-[10.5px] font-semibold uppercase tracking-wide text-slate-500">
              Nhôm Kính Xây Dựng
            </div>
          </div>
        </a>

        <!-- Thanh Tìm Kiếm (Hiển thị đầy đủ trên Desktop/Tablet, gọn đẹp) -->
        <form id="desktop-search-form" class="hidden md:flex flex-1 max-w-xl items-center bg-slate-50 border border-slate-300 rounded-lg overflow-hidden focus-within:border-brand focus-within:ring-2 focus-within:ring-brand/15 transition">
          <select id="search-category" aria-label="Chọn danh mục" class="bg-slate-100 text-slate-700 text-xs font-medium px-3 py-2.5 border-r border-slate-200 focus:outline-none cursor-pointer">
            <option value="all">Tất cả danh mục</option>
            <option value="xingfa">Cửa nhôm Xingfa</option>
            <option value="cuakinh">Cửa kính cường lực</option>
            <option value="cuanhua">Cửa nhựa lõi thép</option>
            <option value="tudong">Cửa kính tự động</option>
            <option value="cauthang">Cầu thang kính</option>
            <option value="kinhbep">Kính ốp bếp</option>
            <option value="phongtam">Phòng tắm kính</option>
          </select>
          <input
            id="desktop-search-input"
            type="text"
            placeholder="Tìm cửa nhôm Xingfa, kính cường lực, báo giá..."
            class="w-full bg-transparent px-3.5 py-2 text-sm text-slate-800 placeholder-slate-400 focus:outline-none"
          />
          <button
            type="submit"
            aria-label="Tìm kiếm"
            class="bg-brand hover:bg-brand-dark text-white px-4 py-2.5 text-sm font-semibold inline-flex items-center gap-1.5 transition shrink-0"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z" />
            </svg>
            <span class="hidden xl:inline">Tìm</span>
          </button>
        </form>

        <!-- Cụm nút bên phải: Nút tìm kiếm Mobile + Giỏ hàng (KHÔNG có nút Gọi ngay) -->
        <div class="flex items-center gap-2 shrink-0">
          <!-- Nút mở thanh tìm kiếm trên điện thoại -->
          <button
            id="mobile-search-toggle"
            type="button"
            aria-label="Tìm kiếm sản phẩm"
            class="md:hidden inline-flex items-center justify-center p-2.5 rounded-lg border border-slate-200 text-slate-700 hover:text-brand hover:bg-brand-light transition"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z" />
            </svg>
          </button>

          <!-- Nút Giỏ hàng -->
          <button
            id="cart-open-btn"
            type="button"
            class="relative inline-flex items-center gap-2 px-3 py-2 sm:px-3.5 sm:py-2 rounded-lg bg-brand-light hover:bg-brand text-brand hover:text-white border border-brand/15 font-semibold text-xs sm:text-sm transition"
          >
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span class="hidden sm:inline whitespace-nowrap">Giỏ hàng</span>
            <span
              id="cart-badge"
              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold rounded-full bg-brand-gold text-white"
            >0</span>
          </button>
        </div>
      </div>

      <!-- Thanh tìm kiếm xổ xuống trên điện thoại -->
      <form id="mobile-search-form" class="hidden md:hidden mt-2.5 flex items-center bg-slate-50 border border-slate-300 rounded-lg overflow-hidden">
        <input
          id="mobile-search-input"
          type="text"
          placeholder="Tìm sản phẩm nhôm kính Nhật Tân..."
          class="w-full bg-transparent px-3 py-2 text-sm text-slate-800 focus:outline-none"
        />
        <button type="submit" class="bg-brand text-white px-4 py-2 text-sm font-semibold shrink-0">Tìm</button>
      </form>
    </div>

    <!-- HÀNG DƯỚI: THANH DANH MỤC TRÊN MÁY TÍNH (CHỮ NHỎ GỌN, VIẾT LIỀN TRÊN 1 HÀNG, KHÔNG XUỐNG DÒNG TÊN DANH MỤC) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand text-white border-t border-white/10">
      <div class="nt-container">
        <ul class="flex flex-wrap xl:flex-nowrap items-center justify-center gap-x-1 xl:gap-x-2 py-0.5 text-[12.5px] font-semibold tracking-tight">

          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2.5 xl:px-3 py-2.5 whitespace-nowrap rounded-md hover:bg-white/10 hover:text-amber-300 transition">
              Trang chủ
            </a>
          </li>

          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3 py-2.5 whitespace-nowrap rounded-md hover:bg-white/10 hover:text-amber-300 transition">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown: Cửa nhôm xingfa -->
          <li class="nav-item relative shrink-0">
            <a href="#san-pham-xingfa" class="inline-flex items-center gap-1 px-2.5 xl:px-3 py-2.5 whitespace-nowrap rounded-md hover:bg-white/10 hover:text-amber-300 transition">
              <span>Cửa nhôm xingfa</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <ul class="nav-dropdown absolute left-0 top-full w-56 bg-white text-slate-700 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
              <li><a href="#san-pham-xingfa" onclick="filterProducts('1-canh')" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Cửa nhôm xingfa 1 cánh</a></li>
              <li><a href="#san-pham-xingfa" onclick="filterProducts('2-canh')" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Cửa nhôm xingfa 2 cánh</a></li>
              <li><a href="#san-pham-xingfa" onclick="filterProducts('3-canh')" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Cửa nhôm xingfa 3 cánh</a></li>
              <li><a href="#san-pham-xingfa" onclick="filterProducts('4-canh')" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Cửa nhôm xingfa 4 cánh</a></li>
              <li><a href="#san-pham-xingfa" onclick="filterProducts('xep-truot')" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Cửa nhôm xingfa 5 cánh</a></li>
            </ul>
          </li>

          <li class="shrink-0">
            <a href="#danh-muc-san-pham" class="block px-2.5 xl:px-3 py-2.5 whitespace-nowrap rounded-md hover:bg-white/10 hover:text-amber-300 transition">
              Cửa kính cường lực
            </a>
          </li>

          <!-- Dropdown: Sản phẩm -->
          <li class="nav-item relative shrink-0">
            <a href="#danh-muc-san-pham" class="inline-flex items-center gap-1 px-2.5 xl:px-3 py-2.5 whitespace-nowrap rounded-md hover:bg-white/10 hover:text-amber-300 transition">
              <span>Sản phẩm</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <ul class="nav-dropdown absolute left-0 top-full w-56 bg-white text-slate-700 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
              <li><a href="#san-pham-xingfa" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Cửa nhôm xingfa</a></li>
              <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Cửa nhựa lõi thép</a></li>
              <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Cửa kính tự động</a></li>
              <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Cầu thang kính</a></li>
              <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Kính ốp bếp</a></li>
              <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-[13px] whitespace-nowrap hover:bg-brand-light hover:text-brand transition">Phòng tắm kính</a></li>
            </ul>
          </li>

          <li class="shrink-0">
            <a href="#cong-trinh" class="block px-2.5 xl:px-3 py-2.5 whitespace-nowrap rounded-md hover:bg-white/10 hover:text-amber-300 transition">
              Công trình
            </a>
          </li>

          <li class="shrink-0">
            <a href="#bao-gia" class="block px-2.5 xl:px-3 py-2.5 whitespace-nowrap rounded-md hover:bg-white/10 hover:text-amber-300 transition">
              Báo giá
            </a>
          </li>

          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2.5 xl:px-3 py-2.5 whitespace-nowrap rounded-md hover:bg-white/10 hover:text-amber-300 transition">
              Tin tức
            </a>
          </li>

          <li class="shrink-0">
            <a href="#lien-he" class="block px-2.5 xl:px-3 py-2.5 whitespace-nowrap rounded-md hover:bg-white/10 hover:text-amber-300 transition">
              Liên hệ
            </a>
          </li>

        </ul>
      </div>
    </nav>
  </header>

  <!-- MENU MOBILE DRAWER (TỐI ƯU ĐẸP, DỄ BẤM TRÊN ĐIỆN THOẠI) -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs hidden transition-opacity"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 z-50 h-full w-[82%] max-w-xs bg-white shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
      <span class="font-bold text-sm tracking-wide">DANH MỤC NHẬT TÂN</span>
      <button id="mobile-drawer-close" type="button" aria-label="Đóng menu" class="p-1.5 rounded-lg hover:bg-white/15">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>
    <nav class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm font-medium text-slate-700">
      <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Trang chủ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Giới thiệu</a>

      <!-- Accordion: Cửa nhôm xingfa -->
      <div>
        <button type="button" onclick="toggleMobileSub('sub-xingfa', this)" class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light hover:text-brand">
          <span>Cửa nhôm xingfa</span>
          <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
        <div id="sub-xingfa" class="hidden bg-slate-50 pl-6 pr-4 py-1 text-[13px] space-y-1 border-t border-slate-100">
          <a href="#san-pham-xingfa" onclick="filterProducts('1-canh')" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Cửa nhôm xingfa 1 cánh</a>
          <a href="#san-pham-xingfa" onclick="filterProducts('2-canh')" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Cửa nhôm xingfa 2 cánh</a>
          <a href="#san-pham-xingfa" onclick="filterProducts('3-canh')" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Cửa nhôm xingfa 3 cánh</a>
          <a href="#san-pham-xingfa" onclick="filterProducts('4-canh')" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Cửa nhôm xingfa 4 cánh</a>
          <a href="#san-pham-xingfa" onclick="filterProducts('xep-truot')" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Cửa nhôm xingfa 5 cánh</a>
        </div>
      </div>

      <a href="#danh-muc-san-pham" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Cửa kính cường lực</a>

      <!-- Accordion: Sản phẩm -->
      <div>
        <button type="button" onclick="toggleMobileSub('sub-sanpham', this)" class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light hover:text-brand">
          <span>Sản phẩm</span>
          <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
        <div id="sub-sanpham" class="hidden bg-slate-50 pl-6 pr-4 py-1 text-[13px] space-y-1 border-t border-slate-100">
          <a href="#san-pham-xingfa" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Cửa nhôm xingfa</a>
          <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Cửa nhựa lõi thép</a>
          <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Cửa kính tự động</a>
          <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Cầu thang kính</a>
          <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Kính ốp bếp</a>
          <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand">+ Phòng tắm kính</a>
        </div>
      </div>

      <a href="#cong-trinh" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Công trình</a>
      <a href="#bao-gia" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Báo giá</a>
      <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Tin tức</a>
      <a href="#lien-he" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Liên hệ</a>
    </nav>
    <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
      <div class="font-bold text-brand">CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN</div>
      <div>Hotline: <a href="tel:0909601890" class="font-bold text-brand-gold">0909.601.890</a></div>
      <div>Khối phố An Hà Trung, P. Quảng Phú, TP Đà Nẵng</div>
    </div>
  </aside>

  <!-- ======================================================================= -->
  <!-- PHẦN 2: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (KÍCH THƯỚC BẰNG NHAU, CHỮ CÁCH XA VIỀN) -->
  <!-- ======================================================================= -->
  <section id="trang-chu" class="w-full bg-slate-50 py-3 sm:py-5">
    <div class="nt-container">
      <div id="hero-slider" class="relative w-full overflow-hidden rounded-2xl shadow-md border border-slate-200 bg-brand">
        <!-- Track chứa 2 Slide kích thước bằng nhau tuyệt đối -->
        <div id="hero-track" class="flex w-full transition-transform duration-700 ease-in-out">

          <!-- BANNER 1: CỬA NHÔM XINGFA NHẬP KHẨU CHÍNH HÃNG -->
          <div class="w-full shrink-0 bg-gradient-to-br from-[#07274A] via-[#0B3B6E] to-[#145293] text-white">
            <div class="h-full min-h-[390px] sm:min-h-[410px] lg:min-h-[430px] grid grid-cols-1 md:grid-cols-12 items-center gap-5 md:gap-8 px-11 py-8 sm:px-14 sm:py-10 lg:px-20 lg:py-12">
              <!-- Khối chữ cách xa hoàn toàn 4 viền banner -->
              <div class="md:col-span-7 space-y-3 sm:space-y-4 text-left">
                <p class="text-[11px] sm:text-xs font-bold uppercase tracking-widest text-amber-300">
                  CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN
                </p>
                <h1 class="text-xl sm:text-3xl lg:text-[36px] font-extrabold leading-snug text-white">
                  CỬA NHÔM XINGFA NHẬP KHẨU CHÍNH HÃNG TẠI ĐÀ NẴNG
                </h1>
                <p class="text-xs sm:text-sm lg:text-[15px] text-blue-100 leading-relaxed max-w-xl">
                  Thiết kế, sản xuất & lắp đặt trọn gói cửa nhôm Xingfa tem đỏ Quảng Đông, phụ kiện đồng bộ chính hãng. Cách âm, cách nhiệt vượt trội, bảo hành dài hạn.
                </p>
                <div class="pt-1 flex flex-wrap items-center gap-2.5 sm:gap-3">
                  <a href="#bao-gia" class="inline-flex items-center justify-center px-4 py-2.5 sm:px-5 sm:py-2.5 rounded-lg bg-brand-gold hover:bg-brand-goldDark text-white text-xs sm:text-sm font-bold shadow transition">
                    Nhận báo giá ngay
                  </a>
                  <a href="#san-pham-xingfa" class="inline-flex items-center justify-center px-4 py-2.5 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-xs sm:text-sm font-semibold transition">
                    Xem mẫu cửa
                  </a>
                </div>
              </div>

              <!-- Khối ảnh nằm gọn bên trong banner -->
              <div class="md:col-span-5 flex justify-center">
                <div class="w-full max-w-[360px] md:max-w-full aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-lg bg-white/10">
                  <img
                    src="https://lh3.googleusercontent.com/d/1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-=w1000"
                    onerror="handleDriveError(this, '1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-', 'Cua Nhom Xingfa Nhat Tan')"
                    alt="Cửa nhôm Xingfa nhập khẩu Nhật Tân Đà Nẵng"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2: THI CÔNG DỰ ÁN KHÁCH SẠN - BIỆT THỰ - NHÀ PHỐ -->
          <div class="w-full shrink-0 bg-gradient-to-br from-[#0A2E57] via-[#0F457E] to-[#082B52] text-white">
            <div class="h-full min-h-[390px] sm:min-h-[410px] lg:min-h-[430px] grid grid-cols-1 md:grid-cols-12 items-center gap-5 md:gap-8 px-11 py-8 sm:px-14 sm:py-10 lg:px-20 lg:py-12">
              <!-- Khối chữ cách xa hoàn toàn 4 viền banner -->
              <div class="md:col-span-7 space-y-3 sm:space-y-4 text-left">
                <p class="text-[11px] sm:text-xs font-bold uppercase tracking-widest text-amber-300">
                  GIẢI PHÁP NHÔM KÍNH TOÀN DIỆN • NHOMKINHNHATTAN.COM
                </p>
                <h2 class="text-xl sm:text-3xl lg:text-[36px] font-extrabold leading-snug text-white">
                  THI CÔNG KÍNH CƯỜNG LỰC, CẦU THANG & PHÒNG TẮM KÍNH
                </h2>
                <p class="text-xs sm:text-sm lg:text-[15px] text-blue-100 leading-relaxed max-w-xl">
                  Đối tác tin cậy của hàng trăm công trình khách sạn, resort, biệt thự và nhà phố tại Đà Nẵng. Khảo sát tận nơi miễn phí, thi công chuẩn tiến độ.
                </p>
                <div class="pt-1 flex flex-wrap items-center gap-2.5 sm:gap-3">
                  <a href="#cong-trinh" class="inline-flex items-center justify-center px-4 py-2.5 sm:px-5 sm:py-2.5 rounded-lg bg-brand-gold hover:bg-brand-goldDark text-white text-xs sm:text-sm font-bold shadow transition">
                    Xem dự án đã thi công
                  </a>
                  <a href="#lien-he" class="inline-flex items-center justify-center px-4 py-2.5 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-xs sm:text-sm font-semibold transition">
                    Liên hệ tư vấn
                  </a>
                </div>
              </div>

              <!-- Khối ảnh nằm gọn bên trong banner -->
              <div class="md:col-span-5 flex justify-center">
                <div class="w-full max-w-[360px] md:max-w-full aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-lg bg-white/10">
                  <img
                    src="https://lh3.googleusercontent.com/d/1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ=w1000"
                    onerror="handleDriveError(this, '1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ', 'Du An Thi Cong Nhat Tan')"
                    alt="Dự án thi công nhôm kính Nhật Tân Đà Nẵng"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút chuyển trái / phải gọn sát mép (không đè lên chữ nhờ padding rộng) -->
        <button
          id="slider-prev"
          type="button"
          aria-label="Banner trước"
          class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition focus:outline-none"
        >
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        <button
          id="slider-next"
          type="button"
          aria-label="Banner tiếp theo"
          class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition focus:outline-none"
        >
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>

        <!-- Chấm chỉ báo vị trí Slide -->
        <div class="absolute bottom-3 left-1/2 -translate-x-1/2 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" aria-label="Slide 1" class="slider-dot w-6 h-2 rounded-full bg-brand-gold transition-all"></button>
          <button type="button" onclick="goToSlide(1)" aria-label="Slide 2" class="slider-dot w-2.5 h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- ======================================================================= -->
  <!-- PHẦN 3: GIỚI THIỆU NGẮN CÔNG TY (BỐ CỤC FLATSOME TƯƠNG TỰ WEB MẪU)      -->
  <!-- ======================================================================= -->
  <section id="gioi-thieu" class="py-8 sm:py-12 bg-white">
    <div class="nt-container">
      <div class="max-w-4xl mx-auto text-center space-y-3">
        <div class="flatsome-title-wrap mb-2">
          <span class="flatsome-title-line"></span>
          <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-brand tracking-tight">
            CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN
          </h2>
          <span class="flatsome-title-line"></span>
        </div>
        <p class="text-sm sm:text-[15px] text-slate-600 leading-relaxed">
          Nhôm Kính Xây Dựng Nhật Tân là đơn vị chuyên thiết kế, gia công và thi công lắp đặt trọn gói các hạng mục nhôm kính cao cấp tại TP Đà Nẵng và khu vực Miền Trung. Các dòng sản phẩm chủ lực bao gồm: <strong>Cửa nhôm Xingfa nhập khẩu, Cửa kính cường lực, Cửa nhựa lõi thép, Cửa kính tự động, Cầu thang kính, Kính ốp bếp và Phòng tắm kính</strong>. Với phương châm <em>“Chất lượng tạo niềm tin – Cửa đẹp cho mọi công trình”</em>, chúng tôi cam kết sản phẩm chính hãng, thẩm mỹ tinh tế và chính sách bảo hành chu đáo.
        </p>
      </div>

      <!-- 4 Ô Thống Kê Năng Lực (Flatsome 4-col đơn giản) -->
      <div class="mt-7 grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
        <div class="rounded-xl bg-brand-light/70 border border-brand/10 p-4 sm:p-5 text-center">
          <div class="text-2xl sm:text-3xl font-extrabold text-brand">150+</div>
          <div class="mt-1 text-xs sm:text-sm font-medium text-slate-600">Dự án đã hoàn thành</div>
        </div>
        <div class="rounded-xl bg-brand-light/70 border border-brand/10 p-4 sm:p-5 text-center">
          <div class="text-2xl sm:text-3xl font-extrabold text-brand">50+</div>
          <div class="mt-1 text-xs sm:text-sm font-medium text-slate-600">Kỹ thuật viên tay nghề cao</div>
        </div>
        <div class="rounded-xl bg-brand-light/70 border border-brand/10 p-4 sm:p-5 text-center">
          <div class="text-2xl sm:text-3xl font-extrabold text-brand">100+</div>
          <div class="mt-1 text-xs sm:text-sm font-medium text-slate-600">Mẫu cửa nhôm kính đa dạng</div>
        </div>
        <div class="rounded-xl bg-brand-light/70 border border-brand/10 p-4 sm:p-5 text-center">
          <div class="text-2xl sm:text-3xl font-extrabold text-brand-gold">100%</div>
          <div class="mt-1 text-xs sm:text-sm font-medium text-slate-600">Khách hàng hài lòng</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ======================================================================= -->
  <!-- PHẦN 4: SẢN PHẨM CỬA NHÔM XINGFA (2 CỘT TRÊN MOBILE, CÓ GIÁ & GIẢM GIÁ %) -->
  <!-- ======================================================================= -->
  <section id="san-pham-xingfa" class="py-8 sm:py-12 bg-slate-50 border-y border-slate-200/80">
    <div class="nt-container">
      <div class="flatsome-title-wrap">
        <span class="flatsome-title-line"></span>
        <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-brand text-center">
          CỬA NHÔM XINGFA CHÍNH HÃNG
        </h2>
        <span class="flatsome-title-line"></span>
      </div>

      <!-- Bộ lọc nhanh danh mục nhỏ gọn -->
      <div class="flex flex-wrap items-center justify-center gap-2 mb-6">
        <button type="button" onclick="filterProducts('all')" data-filter="all" class="product-filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand text-white transition">Tất cả</button>
        <button type="button" onclick="filterProducts('1-canh')" data-filter="1-canh" class="product-filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition">1 cánh</button>
        <button type="button" onclick="filterProducts('2-canh')" data-filter="2-canh" class="product-filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition">2 cánh</button>
        <button type="button" onclick="filterProducts('3-canh')" data-filter="3-canh" class="product-filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition">3 cánh</button>
        <button type="button" onclick="filterProducts('4-canh')" data-filter="4-canh" class="product-filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition">4 cánh</button>
        <button type="button" onclick="filterProducts('xep-truot')" data-filter="xep-truot" class="product-filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition">Xếp trượt / Cửa sổ</button>
      </div>

      <!-- Lưới sản phẩm: 2 cột trên điện thoại, 3 cột trên máy tính (Tên sản phẩm hiển thị đầy đủ, không bị cắt thiếu chữ) -->
      <div id="product-grid" class="grid grid-cols-2 lg:grid-cols-3 gap-3 sm:gap-5">
        <!-- Render tự động bằng JS từ dữ liệu sản phẩm thật -->
      </div>
    </div>
  </section>

  <!-- ======================================================================= -->
  <!-- PHẦN 5: DANH MỤC SẢN PHẨM NỔI BẬT (6 DANH MỤC TỪ WEB MẪU + ẢNH THỰC TẾ)  -->
  <!-- ======================================================================= -->
  <section id="danh-muc-san-pham" class="py-8 sm:py-12 bg-white">
    <div class="nt-container">
      <div class="flatsome-title-wrap">
        <span class="flatsome-title-line"></span>
        <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-brand text-center">
          DANH MỤC SẢN PHẨM NỔI BẬT
        </h2>
        <span class="flatsome-title-line"></span>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-5">
        <!-- Danh mục 1: Cửa nhôm Xingfa -->
        <a href="#san-pham-xingfa" class="group block rounded-xl overflow-hidden bg-white border border-slate-200 shadow-xs hover:shadow-md hover:border-brand/40 transition">
          <div class="aspect-[4/3] overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX=w800"
              onerror="handleDriveError(this, '1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX', 'Cua Nhom Xingfa')"
              alt="Cửa nhôm Xingfa"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-3 sm:p-4 text-center">
            <h3 class="text-xs sm:text-sm font-bold uppercase text-brand group-hover:text-brand-gold transition">
              Cửa nhôm Xingfa
            </h3>
            <p class="mt-1 text-[11px] sm:text-xs text-slate-500">Hệ 55, 63, 93 nhập khẩu chính hãng</p>
          </div>
        </a>

        <!-- Danh mục 2: Cửa nhựa lõi thép -->
        <a href="#bao-gia" onclick="preselectCategory('Cửa nhựa lõi thép')" class="group block rounded-xl overflow-hidden bg-white border border-slate-200 shadow-xs hover:shadow-md hover:border-brand/40 transition">
          <div class="aspect-[4/3] overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA=w800"
              onerror="handleDriveError(this, '1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA', 'Cua Nhua Loi Thep')"
              alt="Cửa nhựa lõi thép"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-3 sm:p-4 text-center">
            <h3 class="text-xs sm:text-sm font-bold uppercase text-brand group-hover:text-brand-gold transition">
              Cửa nhựa lõi thép
            </h3>
            <p class="mt-1 text-[11px] sm:text-xs text-slate-500">uPVC gia cường cách âm vượt trội</p>
          </div>
        </a>

        <!-- Danh mục 3: Cửa tự động -->
        <a href="#bao-gia" onclick="preselectCategory('Cửa kính tự động')" class="group block rounded-xl overflow-hidden bg-white border border-slate-200 shadow-xs hover:shadow-md hover:border-brand/40 transition">
          <div class="aspect-[4/3] overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ=w800"
              onerror="handleDriveError(this, '1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ', 'Cua Kinh Tu Dong')"
              alt="Cửa tự động"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-3 sm:p-4 text-center">
            <h3 class="text-xs sm:text-sm font-bold uppercase text-brand group-hover:text-brand-gold transition">
              Cửa kính tự động
            </h3>
            <p class="mt-1 text-[11px] sm:text-xs text-slate-500">Cảm biến thông minh cho khách sạn, showroom</p>
          </div>
        </a>

        <!-- Danh mục 4: Cầu thang kính -->
        <a href="#bao-gia" onclick="preselectCategory('Cầu thang kính')" class="group block rounded-xl overflow-hidden bg-white border border-slate-200 shadow-xs hover:shadow-md hover:border-brand/40 transition">
          <div class="aspect-[4/3] overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul=w800"
              onerror="handleDriveError(this, '1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul', 'Cau Thang Kinh')"
              alt="Cầu thang kính"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-3 sm:p-4 text-center">
            <h3 class="text-xs sm:text-sm font-bold uppercase text-brand group-hover:text-brand-gold transition">
              Cầu thang kính
            </h3>
            <p class="mt-1 text-[11px] sm:text-xs text-slate-500">Kính cường lực 10mm - 12mm sang trọng</p>
          </div>
        </a>

        <!-- Danh mục 5: Kính ốp bếp -->
        <a href="#bao-gia" onclick="preselectCategory('Kính ốp bếp')" class="group block rounded-xl overflow-hidden bg-white border border-slate-200 shadow-xs hover:shadow-md hover:border-brand/40 transition">
          <div class="aspect-[4/3] overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb=w800"
              onerror="handleDriveError(this, '1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb', 'Kinh Op Bep')"
              alt="Kính ốp bếp"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-3 sm:p-4 text-center">
            <h3 class="text-xs sm:text-sm font-bold uppercase text-brand group-hover:text-brand-gold transition">
              Kính ốp bếp
            </h3>
            <p class="mt-1 text-[11px] sm:text-xs text-slate-500">Kính màu cường lực chịu nhiệt, dễ lau chùi</p>
          </div>
        </a>

        <!-- Danh mục 6: Phòng tắm kính -->
        <a href="#bao-gia" onclick="preselectCategory('Phòng tắm kính')" class="group block rounded-xl overflow-hidden bg-white border border-slate-200 shadow-xs hover:shadow-md hover:border-brand/40 transition">
          <div class="aspect-[4/3] overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH=w800"
              onerror="handleDriveError(this, '1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH', 'Phong Tam Kinh')"
              alt="Phòng tắm kính"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-3 sm:p-4 text-center">
            <h3 class="text-xs sm:text-sm font-bold uppercase text-brand group-hover:text-brand-gold transition">
              Phòng tắm kính
            </h3>
            <p class="mt-1 text-[11px] sm:text-xs text-slate-500">Cabin tắm đứng phụ kiện inox 304 chống gỉ</p>
          </div>
        </a>
      </div>
    </div>
  </section>

  <!-- ======================================================================= -->
  <!-- PHẦN 6: CÁC DỰ ÁN TIÊU BIỂU TẠI ĐÀ NẴNG (6 CÔNG TRÌNH THỰC TẾ)          -->
  <!-- ======================================================================= -->
  <section id="cong-trinh" class="py-8 sm:py-12 bg-slate-50 border-y border-slate-200/80">
    <div class="nt-container">
      <div class="flatsome-title-wrap">
        <span class="flatsome-title-line"></span>
        <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-brand text-center">
          CÁC DỰ ÁN TIÊU BIỂU TẠI ĐÀ NẴNG
        </h2>
        <span class="flatsome-title-line"></span>
      </div>

      <div id="project-grid" class="grid grid-cols-2 lg:grid-cols-3 gap-3 sm:gap-5">
        <!-- Render 6 dự án Đà Nẵng bằng JS -->
      </div>
    </div>
  </section>

  <!-- ======================================================================= -->
  <!-- PHẦN 7: BẢNG BÁO GIÁ THAM KHẢO & FORM YÊU CẦU BÁO GIÁ TRANG CHỦ         -->
  <!-- ======================================================================= -->
  <section id="bao-gia" class="py-8 sm:py-12 bg-white">
    <div class="nt-container">
      <div class="flatsome-title-wrap">
        <span class="flatsome-title-line"></span>
        <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-brand text-center">
          BÁO GIÁ & ĐĂNG KÝ TƯ VẤN MIỄN PHÍ
        </h2>
        <span class="flatsome-title-line"></span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Cột trái: Bảng báo giá tham khảo nhanh -->
        <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-xs overflow-hidden">
          <div class="bg-brand text-white px-4 py-3 font-bold text-sm sm:text-base">
            Bảng giá tham khảo Cửa Nhôm Xingfa & Kính Cường Lực tại Đà Nẵng
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-brand-light text-brand border-b border-slate-200">
                  <th class="py-2.5 px-3 font-bold">Hạng mục sản phẩm</th>
                  <th class="py-2.5 px-3 font-bold">Quy cách / Hệ nhôm</th>
                  <th class="py-2.5 px-3 font-bold text-right">Đơn giá (VNĐ/m²)</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100">
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Cửa đi mở quay 1, 2, 3, 4 cánh</td>
                  <td class="py-2.5 px-3 text-slate-600">Xingfa hệ 55 dày 2.0mm</td>
                  <td class="py-2.5 px-3 text-right font-bold text-brand-gold whitespace-nowrap">1.850.000 - 2.100.000 ₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Cửa đi mở xếp trượt gấp</td>
                  <td class="py-2.5 px-3 text-slate-600">Xingfa hệ 63 dày 2.0mm</td>
                  <td class="py-2.5 px-3 text-right font-bold text-brand-gold whitespace-nowrap">1.950.000 - 2.200.000 ₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Cửa sổ mở hất / mở quay / lùa</td>
                  <td class="py-2.5 px-3 text-slate-600">Xingfa hệ 55 / 93 dày 1.4mm</td>
                  <td class="py-2.5 px-3 text-right font-bold text-brand-gold whitespace-nowrap">1.690.000 - 1.950.000 ₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Cửa kính cường lực 10mm - 12mm</td>
                  <td class="py-2.5 px-3 text-slate-600">Phụ kiện VVP / Hafele</td>
                  <td class="py-2.5 px-3 text-right font-bold text-brand-gold whitespace-nowrap">650.000 - 850.000 ₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Phòng tắm kính / Cầu thang kính</td>
                  <td class="py-2.5 px-3 text-slate-600">Kính 10mm + Inox 304</td>
                  <td class="py-2.5 px-3 text-right font-bold text-brand-gold whitespace-nowrap">1.150.000 - 1.450.000 ₫</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Kính ốp bếp màu cường lực</td>
                  <td class="py-2.5 px-3 text-slate-600">Kính 8mm sơn chịu nhiệt</td>
                  <td class="py-2.5 px-3 text-right font-bold text-brand-gold whitespace-nowrap">750.000 - 950.000 ₫/md</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 text-xs text-slate-600">
            * Đơn giá trên mang tính tham khảo và đã bao gồm công khảo sát, vận chuyển, lắp đặt tại nội thành TP Đà Nẵng. Liên hệ <strong>0909.601.890</strong> để nhận chiết khấu cho công trình lớn.
          </div>
        </div>

        <!-- Cột phải: Form Yêu Cầu & Báo Giá Trang Chủ -->
        <div class="lg:col-span-5 bg-brand-light/50 rounded-xl border border-brand/15 p-5 sm:p-6 shadow-xs">
          <h3 class="text-base sm:text-lg font-extrabold text-brand mb-1">
            YÊU CẦU KHẢO SÁT & BÁO GIÁ NHANH
          </h3>
          <p class="text-xs sm:text-sm text-slate-600 mb-4">
            Để lại thông tin bên dưới, kỹ thuật viên Nhật Tân sẽ liên hệ tư vấn và gửi báo giá chi tiết trong 15 phút.
          </p>

          <form id="quote-form" class="space-y-3">
            <div>
              <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
              <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-sm focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/15" />
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại *</label>
                <input id="q-phone" type="tel" required placeholder="VD: 0909 601 890" class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-sm focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/15" />
              </div>
              <div>
                <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Hạng mục quan tâm</label>
                <select id="q-service" class="w-full px-3 py-2.5 rounded-lg bg-white border border-slate-300 text-sm focus:outline-none focus:border-brand">
                  <option value="Cửa nhôm Xingfa">Cửa nhôm Xingfa</option>
                  <option value="Cửa kính cường lực">Cửa kính cường lực</option>
                  <option value="Cửa nhựa lõi thép">Cửa nhựa lõi thép</option>
                  <option value="Cửa kính tự động">Cửa kính tự động</option>
                  <option value="Cầu thang kính">Cầu thang kính</option>
                  <option value="Kính ốp bếp">Kính ốp bếp</option>
                  <option value="Phòng tắm kính">Phòng tắm kính</option>
                </select>
              </div>
            </div>

            <div>
              <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến / Địa chỉ công trình</label>
              <textarea id="q-note" rows="3" placeholder="VD: Làm cửa đi 4 cánh nhôm Xingfa màu xám ghi tại Đà Nẵng..." class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-sm focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/15"></textarea>
            </div>

            <button type="submit" class="w-full py-3 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-sm shadow transition cursor-pointer">
              GỬI YÊU CẦU BÁO GIÁ
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <!-- ======================================================================= -->
  <!-- PHẦN 8: DANH MỤC CÁC BÀI VIẾT & TIN TỨC NỔI BẬT TRANG CHỦ               -->
  <!-- ======================================================================= -->
  <section id="tin-tuc" class="py-8 sm:py-12 bg-slate-50 border-y border-slate-200/80">
    <div class="nt-container">
      <div class="flatsome-title-wrap">
        <span class="flatsome-title-line"></span>
        <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-brand text-center">
          DANH MỤC BÀI VIẾT & TIN TỨC NỔI BẬT
        </h2>
        <span class="flatsome-title-line"></span>
      </div>

      <!-- Danh mục bài viết trang chủ (Lọc theo chuyên mục) -->
      <div class="flex flex-wrap items-center justify-center gap-2 mb-6">
        <button type="button" onclick="filterPosts('all')" data-post-cat="all" class="post-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand text-white transition">Tất cả bài viết</button>
        <button type="button" onclick="filterPosts('kien-thuc')" data-post-cat="kien-thuc" class="post-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition">Kiến thức nhôm Xingfa</button>
        <button type="button" onclick="filterPosts('tu-van')" data-post-cat="tu-van" class="post-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition">Tư vấn chọn cửa</button>
        <button type="button" onclick="filterPosts('thi-cong')" data-post-cat="thi-cong" class="post-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition">Kinh nghiệm thi công</button>
      </div>

      <!-- Lưới bài viết -->
      <div id="posts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5">
        <!-- Render tự động bằng JS -->
      </div>
    </div>
  </section>

  <!-- ======================================================================= -->
  <!-- PHẦN 9: ĐỐI TÁC CỦA CHÚNG TÔI (6 ẢNH ĐỐI TÁC USER CUNG CẤP)             -->
  <!-- ======================================================================= -->
  <section class="py-8 sm:py-10 bg-white">
    <div class="nt-container">
      <div class="flatsome-title-wrap">
        <span class="flatsome-title-line"></span>
        <h2 class="text-lg sm:text-xl font-extrabold uppercase text-brand text-center">
          ĐỐI TÁC CỦA CHÚNG TÔI
        </h2>
        <span class="flatsome-title-line"></span>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 sm:gap-4 items-center">
        <div class="h-20 sm:h-24 p-3 rounded-xl border border-slate-200 bg-white flex items-center justify-center hover:border-brand/40 hover:shadow-xs transition">
          <img src="https://lh3.googleusercontent.com/d/13il4TeS8ZnrK0CD4VDPMdNX3EKxY8AFk=w500" onerror="handleDriveError(this, '13il4TeS8ZnrK0CD4VDPMdNX3EKxY8AFk', 'Doi Tac 1')" alt="Đối tác Nhật Tân 1" class="max-h-full max-w-full object-contain" />
        </div>
        <div class="h-20 sm:h-24 p-3 rounded-xl border border-slate-200 bg-white flex items-center justify-center hover:border-brand/40 hover:shadow-xs transition">
          <img src="https://lh3.googleusercontent.com/d/1QRcPtjWfg5PEQXw6UMg6ZylQhg8BpzUq=w500" onerror="handleDriveError(this, '1QRcPtjWfg5PEQXw6UMg6ZylQhg8BpzUq', 'Doi Tac 2')" alt="Đối tác Nhật Tân 2" class="max-h-full max-w-full object-contain" />
        </div>
        <div class="h-20 sm:h-24 p-3 rounded-xl border border-slate-200 bg-white flex items-center justify-center hover:border-brand/40 hover:shadow-xs transition">
          <img src="https://lh3.googleusercontent.com/d/1-Ka-zScPzx653Tg2oWE9-qmFtTdn3Svn=w500" onerror="handleDriveError(this, '1-Ka-zScPzx653Tg2oWE9-qmFtTdn3Svn', 'Doi Tac 3')" alt="Đối tác Nhật Tân 3" class="max-h-full max-w-full object-contain" />
        </div>
        <div class="h-20 sm:h-24 p-3 rounded-xl border border-slate-200 bg-white flex items-center justify-center hover:border-brand/40 hover:shadow-xs transition">
          <img src="https://lh3.googleusercontent.com/d/1Oy52Wdfy5x6DKF1lyfYxpZTD5fvGH5vT=w500" onerror="handleDriveError(this, '1Oy52Wdfy5x6DKF1lyfYxpZTD5fvGH5vT', 'Doi Tac 4')" alt="Đối tác Nhật Tân 4" class="max-h-full max-w-full object-contain" />
        </div>
        <div class="h-20 sm:h-24 p-3 rounded-xl border border-slate-200 bg-white flex items-center justify-center hover:border-brand/40 hover:shadow-xs transition">
          <img src="https://lh3.googleusercontent.com/d/1SDcarhnX0yypmqdbawICjYBRtFnKngn-=w500" onerror="handleDriveError(this, '1SDcarhnX0yypmqdbawICjYBRtFnKngn-', 'Doi Tac 5')" alt="Đối tác Nhật Tân 5" class="max-h-full max-w-full object-contain" />
        </div>
        <div class="h-20 sm:h-24 p-3 rounded-xl border border-slate-200 bg-white flex items-center justify-center hover:border-brand/40 hover:shadow-xs transition">
          <img src="https://lh3.googleusercontent.com/d/1Ua4C1iiZqrjkWx-3h2quvqM0w_Xj33fg=w500" onerror="handleDriveError(this, '1Ua4C1iiZqrjkWx-3h2quvqM0w_Xj33fg', 'Doi Tac 6')" alt="Đối tác Nhật Tân 6" class="max-h-full max-w-full object-contain" />
        </div>
      </div>
    </div>
  </section>

  <!-- ======================================================================= -->
  <!-- PHẦN 10: GOOGLE MAP & FANPAGE FACEBOOK HIỂN THỊ TRỰC TIẾP TRANG CHỦ     -->
  <!-- ======================================================================= -->
  <section id="lien-he" class="py-8 sm:py-12 bg-slate-50 border-t border-slate-200">
    <div class="nt-container">
      <div class="flatsome-title-wrap">
        <span class="flatsome-title-line"></span>
        <h2 class="text-lg sm:text-2xl font-extrabold uppercase text-brand text-center">
          BẢN ĐỒ CHỈ ĐƯỜNG & FANPAGE CHÍNH THỨC
        </h2>
        <span class="flatsome-title-line"></span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 items-stretch">

        <!-- Google Maps trực tiếp ra ngoài trang chủ -->
        <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-xs overflow-hidden flex flex-col">
          <div class="px-4 py-3 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-sm sm:text-base font-bold text-brand">Bản đồ Công Ty TNHH Nhôm Kính Xây Dựng Nhật Tân</h3>
              <p class="text-xs text-slate-500">Khối phố An Hà Trung, Phường Quảng Phú, TP Đà Nẵng</p>
            </div>
            <a
              href="https://www.google.com/maps/search/?api=1&query=Kh%E1%BB%91i+ph%E1%BB%91+An+H%C3%A0+Trung,+Ph%C6%B0%E1%BB%9Dng+Qu%E1%BA%A3ng+Ph%C3%BA,+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-brand-light text-brand hover:bg-brand hover:text-white text-xs font-semibold transition"
            >
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              Mở Google Maps
            </a>
          </div>
          <div class="w-full flex-1 min-h-[280px] sm:min-h-[330px] bg-slate-100">
            <iframe
              title="Bản đồ Công Ty TNHH Nhôm Kính Xây Dựng Nhật Tân"
              src="https://maps.google.com/maps?q=An%20Ha%20Trung,%20Quang%20Phu,%20Da%20Nang&t=&z=14&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full min-h-[280px] sm:min-h-[330px] border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Fanpage Facebook trực tiếp ra ngoài trang chủ -->
        <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-xs overflow-hidden flex flex-col">
          <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between">
            <h3 class="text-sm sm:text-base font-bold text-brand flex items-center gap-2">
              <svg class="w-5 h-5 text-[#1877F2]" fill="currentColor" viewBox="0 0 24 24">
                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" />
              </svg>
              Fanpage Facebook Nhật Tân
            </h3>
            <span class="text-xs text-slate-500">Cập nhật hằng ngày</span>
          </div>

          <!-- Khung Fanpage chuẩn giao diện Facebook Page Plugin -->
          <div class="p-4 flex-1 flex flex-col justify-between gap-4">
            <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-50">
              <!-- Ảnh bìa Fanpage -->
              <div class="relative h-32 sm:h-36 bg-brand overflow-hidden">
                <img
                  src="https://lh3.googleusercontent.com/d/1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ=w800"
                  onerror="handleDriveError(this, '1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ', 'Fanpage Nhat Tan')"
                  alt="Ảnh bìa Fanpage Nhôm Kính Nhật Tân"
                  class="w-full h-full object-cover opacity-55"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-slate-900/80 via-slate-900/30 to-transparent p-3.5 flex items-end gap-3">
                  <!-- Avatar Logo trên Fanpage -->
                  <div class="w-12 h-12 rounded-lg bg-white p-1 shadow shrink-0 flex items-center justify-center">
                    <svg class="w-full h-full" viewBox="0 0 64 64" fill="none">
                      <rect x="2" y="2" width="60" height="60" rx="10" fill="#0B3B6E" />
                      <circle cx="44" cy="19" r="5" fill="#D98218" />
                      <path d="M16 46V20L32 39V20" stroke="#FFFFFF" stroke-width="4.2" stroke-linecap="round" stroke-linejoin="round" />
                      <path d="M36 27H50M43 27V46" stroke="#FFFFFF" stroke-width="4.2" stroke-linecap="round" />
                    </svg>
                  </div>
                  <div class="text-white min-w-0">
                    <div class="font-bold text-sm leading-tight truncate">Nhôm Kính Xây Dựng Nhật Tân</div>
                    <div class="text-[11px] text-slate-200 mt-0.5">nhomkinhnhattan.com • 4.820 lượt theo dõi</div>
                  </div>
                </div>
              </div>

              <!-- Bài ghim mẫu trên Fanpage -->
              <div class="p-3.5 bg-white text-xs sm:text-[13px] text-slate-600 space-y-2">
                <p class="leading-relaxed">
                  Chuyên sản xuất & thi công <strong>Cửa nhôm Xingfa nhập khẩu, Cửa kính cường lực, Cầu thang kính, Phòng tắm kính</strong> tại TP Đà Nẵng. Hỗ trợ đo đạc, lên bản vẽ và báo giá tận công trình miễn phí!
                </p>
                <div class="text-[11px] text-slate-500">
                  Hotline / Zalo tư vấn trực tiếp: <strong class="text-brand">0909.601.890</strong>
                </div>
              </div>
            </div>

            <!-- Nút tương tác Fanpage -->
            <div class="grid grid-cols-2 gap-2.5">
              <a
                href="https://www.facebook.com/"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1465CC] text-white text-xs sm:text-sm font-bold transition"
              >
                <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M14 9V5a3 3 0 00-3-3l-4 9v11h11.28a2 2 0 002-1.7l1.38-9a2 2 0 00-2-2.3H14zM7 22H4a2 2 0 01-2-2v-7a2 2 0 012-2h3" />
                </svg>
                Thích Trang
              </a>
              <a
                href="https://m.me/"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs sm:text-sm font-bold transition"
              >
                <svg class="w-4 h-4 text-[#1877F2]" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 2C6.477 2 2 6.145 2 11.258c0 2.908 1.454 5.503 3.726 7.197V22l3.405-1.868c.909.252 1.872.385 2.869.385 5.523 0 10-4.145 10-9.259S17.523 2 12 2z" />
                </svg>
                Nhắn tin ngay
              </a>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ======================================================================= -->
  <!-- PHẦN 11: FOOTER FLATSOME 4 CỘT                                          -->
  <!-- ======================================================================= -->
  <footer class="bg-brand-dark text-slate-200 pt-10 pb-6">
    <div class="nt-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">

        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <svg class="w-9 h-9 shrink-0" viewBox="0 0 64 64" fill="none">
              <rect x="2" y="2" width="60" height="60" rx="12" fill="#0B3B6E" stroke="#D98218" stroke-width="2.5" />
              <circle cx="44" cy="19" r="5" fill="#D98218" />
              <path d="M16 46V20L32 39V20" stroke="#FFFFFF" stroke-width="4.2" stroke-linecap="round" stroke-linejoin="round" />
              <path d="M36 27H50M43 27V46" stroke="#FFFFFF" stroke-width="4.2" stroke-linecap="round" />
            </svg>
            <div>
              <div class="font-extrabold text-white text-sm tracking-wide">NHẬT TÂN WINDOW</div>
              <div class="text-[11px] text-amber-300">nhomkinhnhattan.com</div>
            </div>
          </div>
          <p class="text-xs sm:text-[13px] text-slate-300 leading-relaxed">
            <strong>CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN</strong> – Đơn vị uy tín hàng đầu chuyên thi công nhôm kính cao cấp tại Đà Nẵng.
          </p>
          <ul class="text-xs sm:text-[13px] space-y-1.5 text-slate-300">
            <li><strong>Địa chỉ:</strong> Khối phố An Hà Trung, Phường Quảng Phú, TP Đà Nẵng</li>
            <li><strong>Hotline / Zalo:</strong> <a href="tel:0909601890" class="text-amber-300 font-bold hover:underline">0909.601.890</a></li>
            <li><strong>Website:</strong> <a href="https://nhomkinhnhattan.com" class="hover:text-white underline">nhomkinhnhattan.com</a></li>
          </ul>
        </div>

        <!-- Cột 2: Cửa nhôm Xingfa -->
        <div>
          <h4 class="text-sm font-bold uppercase text-white mb-3 pb-1.5 border-b border-brand-gold/60 inline-block">
            Cửa nhôm Xingfa
          </h4>
          <ul class="space-y-2 text-xs sm:text-[13px] text-slate-300">
            <li><a href="#san-pham-xingfa" onclick="filterProducts('1-canh')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 1 cánh</a></li>
            <li><a href="#san-pham-xingfa" onclick="filterProducts('2-canh')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 2 cánh</a></li>
            <li><a href="#san-pham-xingfa" onclick="filterProducts('3-canh')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 3 cánh</a></li>
            <li><a href="#san-pham-xingfa" onclick="filterProducts('4-canh')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 4 cánh</a></li>
            <li><a href="#san-pham-xingfa" onclick="filterProducts('xep-truot')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 5 cánh / Xếp trượt</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục sản phẩm -->
        <div>
          <h4 class="text-sm font-bold uppercase text-white mb-3 pb-1.5 border-b border-brand-gold/60 inline-block">
            Danh mục dịch vụ
          </h4>
          <ul class="space-y-2 text-xs sm:text-[13px] text-slate-300">
            <li><a href="#danh-muc-san-pham" class="hover:text-amber-300 transition">Cửa kính cường lực</a></li>
            <li><a href="#danh-muc-san-pham" class="hover:text-amber-300 transition">Cửa nhựa lõi thép</a></li>
            <li><a href="#danh-muc-san-pham" class="hover:text-amber-300 transition">Cửa kính tự động</a></li>
            <li><a href="#danh-muc-san-pham" class="hover:text-amber-300 transition">Cầu thang kính cường lực</a></li>
            <li><a href="#danh-muc-san-pham" class="hover:text-amber-300 transition">Kính ốp bếp & Phòng tắm kính</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-sm font-bold uppercase text-white mb-3 pb-1.5 border-b border-brand-gold/60 inline-block">
            Hỗ trợ & Cam kết
          </h4>
          <ul class="space-y-2 text-xs sm:text-[13px] text-slate-300">
            <li>• Khảo sát, đo đạc miễn phí tận nơi</li>
            <li>• Phụ kiện chính hãng đồng bộ 100%</li>
            <li>• Bảo hành kỹ thuật dài hạn 24 - 60 tháng</li>
            <li>• Thời gian làm việc: 07:30 - 18:00 (Thứ 2 - CN)</li>
            <li><a href="#bao-gia" class="inline-block mt-2 px-3.5 py-2 rounded-lg bg-brand-gold hover:bg-brand-goldDark text-white font-bold text-xs transition">Đăng ký nhận báo giá</a></li>
          </ul>
        </div>

      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400 text-center sm:text-left">
        <div>Copyright © 2026 <strong>CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN</strong>. All rights reserved.</div>
        <div>Website: nhomkinhnhattan.com • Hotline: 0909.601.890</div>
      </div>
    </div>
  </footer>

  <!-- ======================================================================= -->
  <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MOBILE & PC) -->
  <!-- ======================================================================= -->
  <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0909601890"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0909.601.890"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition"
    >
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap pr-1">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Nhật Tân"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465CC] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition"
    >
      <svg class="w-6 h-6 shrink-0" fill="currentColor" viewBox="0 0 24 24">
        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" />
      </svg>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap pr-1">Facebook</span>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a
      href="tel:0909601890"
      aria-label="Gọi Hotline 0909.601.890"
      class="nt-pulse flex items-center gap-2 bg-brand-gold hover:bg-brand-goldDark text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-xl transition"
    >
      <svg class="w-6 h-6 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
      <span class="hidden md:inline text-xs font-extrabold whitespace-nowrap">0909.601.890</span>
    </a>
  </div>

  <!-- ======================================================================= -->
  <!-- NGĂN KÉO GIỎ HÀNG (CART DRAWER)                                         -->
  <!-- ======================================================================= -->
  <div id="cart-overlay" class="fixed inset-0 z-50 bg-slate-900/50 hidden"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 z-50 h-full w-[88%] max-w-sm bg-white shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
      <h3 class="font-bold text-sm">GIỎ HÀNG CỦA BẠN</h3>
      <button id="cart-close-btn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded-lg hover:bg-white/15">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>
    <div id="cart-items" class="flex-1 overflow-y-auto p-4 space-y-3 text-sm">
      <!-- Render các sản phẩm trong giỏ hàng -->
    </div>
    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between font-bold text-slate-800">
        <span>Tạm tính:</span>
        <span id="cart-total" class="text-brand-gold text-base">0 ₫</span>
      </div>
      <a href="#bao-gia" onclick="closeCart()" class="block w-full text-center py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-sm transition">
        Gửi yêu cầu báo giá theo giỏ hàng
      </a>
    </div>
  </aside>

  <!-- ======================================================================= -->
  <!-- MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT                             -->
  <!-- ======================================================================= -->
  <div id="detail-modal" class="fixed inset-0 z-50 bg-slate-900/60 hidden items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-slate-200">
      <div class="flex items-center justify-between px-5 py-3.5 border-b border-slate-200 sticky top-0 bg-white z-10">
        <h3 id="modal-title" class="font-bold text-sm sm:text-base text-brand pr-4">Chi tiết</h3>
        <button onclick="closeDetailModal()" type="button" aria-label="Đóng" class="p-1.5 rounded-lg text-slate-500 hover:bg-slate-100">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div id="modal-body" class="p-5"></div>
    </div>
  </div>

  <!-- THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) -->
  <div id="toast-box" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 hidden bg-brand text-white px-4 py-2.5 rounded-xl shadow-xl text-xs sm:text-sm font-semibold max-w-[90vw] text-center"></div>

  <!-- ======================================================================= -->
  <!-- JAVASCRIPT TƯƠNG TÁC TOÀN BỘ WEBSITE                                    -->
  <!-- ======================================================================= -->
  <script>
    // 1. HÀM DỰ PHÒNG ẢNH GOOGLE DRIVE (Tự động chuyển sang link thumbnail nếu link chính lỗi)
    function handleDriveError(img, fileId, label) {
      try {
        const step = img.getAttribute('data-fallback-step') || '0';
        if (step === '0') {
          img.setAttribute('data-fallback-step', '1');
          img.src = 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w1000';
        } else if (step === '1') {
          img.setAttribute('data-fallback-step', '2');
          img.src = 'https://placehold.co/600x450/0B3B6E/FFFFFF?text=' + encodeURIComponent(label || 'Nhat Tan Window');
        }
      } catch (e) {
        console.error('Lỗi tải ảnh dự phòng:', e);
      }
    }

    // 2. DỮ LIỆU 6 SẢN PHẨM CỬA NHÔM XINGFA CHÍNH HÃNG (KÈM GIÁ & GIẢM GIÁ %)
    const PRODUCTS = [
      {
        id: 'sp-1',
        name: 'Cửa đi quay mở 1 cánh nhôm xingfa',
        category: '1-canh',
        oldPrice: 2450000,
        price: 2050000,
        discount: 16,
        driveId: '1-0eBWGjPwzQ-C9c1Wjws9wt0gbsulkPm',
        spec: 'Nhôm Xingfa hệ 55 nhập khẩu dày 2.0mm, kính an toàn 6.38mm hoặc cường lực 8mm, phụ kiện Kinlong đồng bộ chính hãng.'
      },
      {
        id: 'sp-2',
        name: 'Cửa đi quay mở 2 cánh nhôm xingfa',
        category: '2-canh',
        oldPrice: 2480000,
        price: 2100000,
        discount: 15,
        driveId: '1h2r2rbPrEL7dgLE-MiE5lBBuE8gFNehb',
        spec: 'Nhôm Xingfa tem đỏ Quảng Đông hệ 55 dày 2.0mm, gioăng EPDM kín khít tuyệt đối, màu xám ghi / đen / trắng sứ / vân gỗ.'
      },
      {
        id: 'sp-3',
        name: 'Cửa đi quay mở 3 cánh nhôm xingfa',
        category: '3-canh',
        oldPrice: 2500000,
        price: 2100000,
        discount: 16,
        driveId: '17Qi2D8ntACnVrTeRPZ2V7rC0FmI8ecaR',
        spec: 'Thiết kế tối ưu cho nhà phố mặt tiền vừa, mở rộng linh hoạt, kết cấu ép góc CNC cứng cáp và bền bỉ trước gió bão.'
      },
      {
        id: 'sp-4',
        name: 'Cửa đi quay mở 4 cánh nhôm xingfa',
        category: '4-canh',
        oldPrice: 2550000,
        price: 2100000,
        discount: 18,
        driveId: '1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-',
        spec: 'Phù hợp cửa chính mặt tiền nhà phố, biệt thự. Chịu lực va đập cao, cách âm cách nhiệt hiệu quả, sơn tĩnh điện ngoài trời.'
      },
      {
        id: 'sp-5',
        name: 'Cửa Nhôm Xingfa Cửa Đi Xếp Trượt',
        category: 'xep-truot',
        oldPrice: 2600000,
        price: 2150000,
        discount: 17,
        driveId: '1lJpUJBpR_cJp8mIaZ4FnRTynQ_-paNwZ',
        spec: 'Nhôm Xingfa hệ 63 chuyên dụng cho cửa 4 cánh, 5 cánh, 6 cánh xếp gấp mở rộng tối đa 95% không gian mặt tiền.'
      },
      {
        id: 'sp-6',
        name: 'Cửa sổ mở hất 2 cánh nhôm Xingfa',
        category: 'xep-truot',
        oldPrice: 2200000,
        price: 1890000,
        discount: 14,
        driveId: '11fS_oEeJtnDICQZ77fJlYl6GhHf-GOhA',
        spec: 'Nhôm Xingfa hệ 55 dày 1.4mm, thanh định vị chống gió đập góc mở 45 độ, chống hắt nước mưa hiệu quả tại Đà Nẵng.'
      }
    ];

    // 3. DỮ LIỆU 6 DỰ ÁN TIÊU BIỂU TẠI ĐÀ NẴNG
    const PROJECTS = [
      {
        title: 'DỰ ÁN RESORT MỸ SƠN 4 SAO “MY SON HERITAGE RESORT & SPA”',
        driveId: '1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ',
        location: 'Đà Nẵng - Quảng Nam',
        desc: 'Hạng mục cung cấp và thi công hệ cửa nhôm Xingfa nhập khẩu, vách kính mặt dựng và phòng tắm kính cường lực đạt chuẩn resort 4 sao.'
      },
      {
        title: 'DỰ ÁN KHÁCH SẠN RUBY LIGHT',
        driveId: '1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ',
        location: 'TP Đà Nẵng',
        desc: 'Thi công trọn gói hệ cửa đi, cửa sổ cách âm nhôm Xingfa chịu gió biển và cửa kính tự động sảnh chính khách sạn Ruby Light.'
      },
      {
        title: 'THI CÔNG DỰ ÁN KHÁCH SẠN GODEN LINE',
        driveId: '1YeuDLiSXUK_Epupq9QiGzM90_EGW3Kfy',
        location: 'TP Đà Nẵng',
        desc: 'Lắp đặt đồng bộ toàn bộ hệ nhôm kính mặt tiền, lan can kính cường lực và vách tắm kính cho hệ thống phòng lưu trú cao cấp.'
      },
      {
        title: 'THI CÔNG DỰ ÁN RAON ĐÀ NẴNG BEACH HOTEL',
        driveId: '1za_IJpAm850uulT6IuhBsk1THb3LuPuc',
        location: 'Biển Mỹ Khê, TP Đà Nẵng',
        desc: 'Thi công giải pháp nhôm kính chống ăn mòn muối biển, cách âm tiêu chuẩn khách sạn ven biển tại Đà Nẵng.'
      },
      {
        title: 'THI CÔNG DỰ ÁN KHÁCH SẠN JOLIA',
        driveId: '1WRgx-EUIrn8IKFZdpmdv6Z2Xyb7L8_64',
        location: 'TP Đà Nẵng',
        desc: 'Sản xuất và lắp đặt cửa nhôm Xingfa hệ 55, kính hộp cách âm và hệ cửa kính cường lực khu vực sảnh và nhà hàng.'
      },
      {
        title: 'THI CÔNG DỰ ÁN KHÁCH SẠN SOHO',
        driveId: '1-C5bdt4K-PpLX_KqSN6QAR5ULo1WnNzt',
        location: 'TP Đà Nẵng',
        desc: 'Hoàn thiện toàn bộ hệ vách kính cường lực, cửa đi mở quay, cửa sổ mở hất nhôm Xingfa chính hãng đúng tiến độ bàn giao.'
      }
    ];

    // 4. DỮ LIỆU DANH MỤC BÀI VIẾT TRANG CHỦ
    const POSTS = [
      {
        id: 'bv-1',
        cat: 'kien-thuc',
        catName: 'Kiến thức nhôm Xingfa',
        date: '15/11/2026',
        driveId: '1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX',
        title: 'Cửa nhôm Xingfa có phù hợp với khí hậu ven biển Đà Nẵng không?',
        excerpt: 'Tìm hiểu khả năng chống ăn mòn, chịu bão gió và cách âm vượt trội của thanh nhôm Xingfa nhập khẩu sơn tĩnh điện cao cấp.',
        content: 'Thanh nhôm Xingfa nhập khẩu chính hãng có cấu trúc khoang rỗng kết hợp các đường gân gia cường chịu lực tốt, bề mặt phủ sơn tĩnh điện ngoài trời cao cấp giúp chống oxy hóa hiệu quả trước hơi muối biển tại Đà Nẵng. Khi kết hợp gioăng EPDM và phụ kiện đồng bộ, cửa kín nước và chống gió bão rất tốt.'
      },
      {
        id: 'bv-2',
        cat: 'tu-van',
        catName: 'Tư vấn chọn cửa',
        date: '10/11/2026',
        driveId: '1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-',
        title: 'Nên chọn cửa nhôm Xingfa 2 cánh, 3 cánh hay 4 cánh cho nhà phố?',
        excerpt: 'Hướng dẫn chọn quy cách số cánh chuẩn phong thủy, tối ưu diện tích mở và thẩm mỹ mặt tiền cho từng kích thước nhà phố.',
        content: 'Với mặt tiền rộng từ 2.4m đến 3.6m, cửa nhôm Xingfa 4 cánh mở quay hoặc xếp trượt là lựa chọn cân đối nhất. Nếu chiều ngang khung cửa từ 1.8m đến 2.3m, phương án cửa đi 3 cánh hoặc 2 cánh lệch giúp không gian thông thoáng mà vẫn giữ kết cấu cánh vững chắc.'
      },
      {
        id: 'bv-3',
        cat: 'thi-cong',
        catName: 'Kinh nghiệm thi công',
        date: '04/11/2026',
        driveId: '1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH',
        title: '5 lưu ý quan trọng khi lắp đặt phòng tắm kính và cầu thang kính cường lực',
        excerpt: 'Cách chọn độ dày kính 10mm – 12mm, phụ kiện Inox 304 chống gỉ và keo silicone chống thấm để công trình bền đẹp trên 15 năm.',
        content: 'Phòng tắm kính cường lực nên sử dụng kính chuẩn 10mm tôi nhiệt, bản lề và kẹp định vị bằng Inox 304 để không bị gỉ sét trong môi trường ẩm ướt. Quá trình thi công cần đo đạc chuẩn xác độ dốc sàn giúp ngăn nước tràn ra khu vực khô ráo.'
      },
      {
        id: 'bv-4',
        cat: 'kien-thuc',
        catName: 'Kiến thức nhôm Xingfa',
        date: '28/10/2026',
        driveId: '1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb',
        title: 'Cách phân biệt nhôm Xingfa nhập khẩu tem đỏ chính hãng và hàng nhái',
        excerpt: 'Kiểm tra mã QR, độ dày 1.4mm - 2.0mm, ánh kim mặt cắt thanh nhôm và chất lượng sơn tĩnh điện để tránh mua nhầm hàng kém chất lượng.',
        content: 'Nhôm Xingfa Quảng Đông tem đỏ chính hãng có mặt cắt thanh nhôm ánh kim đặc trưng do công nghệ mạ crom bên trong khoang nhôm, chữ in trên tem sắc nét, quét mã QR truy xuất rõ nguồn gốc nhà máy và độ dày đạt chuẩn 2.0mm cho cửa đi hệ 55.'
      }
    ];

    // Trạng thái giỏ hàng
    let cart = [];

    function formatVND(num) {
      return num.toLocaleString('vi-VN') + ' ₫';
    }

    // HIỂN THỊ THÔNG BÁO TOAST GỌN ĐẸP
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      if (!box) return;
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    // RENDER LƯỚI SẢN PHẨM (2 CỘT TRÊN MOBILE, GIÁ & GIẢM GIÁ % GÓC TRÊN BÊN TRÁI)
    function renderProducts(filterKey = 'all', searchTerm = '') {
      const grid = document.getElementById('product-grid');
      if (!grid) return;

      const normalizedSearch = searchTerm.trim().toLowerCase();
      const filtered = PRODUCTS.filter(p => {
        const matchCat = filterKey === 'all' || p.category === filterKey;
        const matchText = !normalizedSearch || p.name.toLowerCase().includes(normalizedSearch);
        return matchCat && matchText;
      });

      if (filtered.length === 0) {
        grid.innerHTML = '<div class="col-span-full text-center py-8 text-sm text-slate-500">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác.</div>';
        return;
      }

      grid.innerHTML = filtered.map(p => `
        <article class="bg-white rounded-xl border border-slate-200 shadow-xs hover:shadow-md hover:border-brand/35 transition flex flex-col overflow-hidden">
          <!-- Khung ảnh sản phẩm kèm nhãn giảm giá % góc trên bên trái -->
          <div class="relative aspect-[4/3] bg-slate-100 overflow-hidden group">
            <span class="absolute top-2 left-2 z-10 inline-flex items-center justify-center px-2 py-0.5 sm:px-2.5 sm:py-1 rounded-md bg-red-600 text-white text-[11px] sm:text-xs font-extrabold shadow-sm">
              -${p.discount}%
            </span>
            <img
              src="https://lh3.googleusercontent.com/d/${p.driveId}=w800"
              onerror="handleDriveError(this, '${p.driveId}', '${p.name}')"
              alt="${p.name}"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500 cursor-pointer"
              onclick="openProductModal('${p.id}')"
            />
          </div>

          <!-- Nội dung sản phẩm: Tên đầy đủ, không bị tràn hoặc thiếu chữ trên mobile -->
          <div class="p-2.5 sm:p-4 flex-1 flex flex-col justify-between gap-2">
            <div>
              <h3
                onclick="openProductModal('${p.id}')"
                class="text-[12.5px] sm:text-[15px] font-bold text-slate-800 hover:text-brand leading-snug break-words cursor-pointer min-h-[2.4rem] sm:min-h-[2.7rem]"
              >
                ${p.name}
              </h3>

              <!-- Giá gốc gạch ngang + Giá ưu đãi -->
              <div class="mt-2 flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                <span class="text-[13px] sm:text-base font-extrabold text-brand-gold">${formatVND(p.price)}</span>
                <span class="text-[11px] sm:text-xs text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
              </div>
            </div>

            <!-- Nút Xem nhanh & Mua hàng -->
            <div class="pt-1.5 grid grid-cols-1 sm:grid-cols-2 gap-1.5 sm:gap-2">
              <button
                type="button"
                onclick="openProductModal('${p.id}')"
                class="w-full py-1.5 sm:py-2 px-2 rounded-lg border border-brand/25 text-brand hover:bg-brand-light text-[11px] sm:text-xs font-semibold transition cursor-pointer"
              >
                Xem chi tiết
              </button>
              <button
                type="button"
                onclick="addToCart('${p.id}')"
                class="w-full py-1.5 sm:py-2 px-2 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs font-bold transition cursor-pointer"
              >
                Thêm vào giỏ
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function filterProducts(filterKey) {
      document.querySelectorAll('.product-filter-btn').forEach(btn => {
        const active = btn.getAttribute('data-filter') === filterKey;
        btn.className = active
          ? 'product-filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand text-white transition'
          : 'product-filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition';
      });
      renderProducts(filterKey);
    }

    // RENDER 6 DỰ ÁN TIÊU BIỂU TẠI ĐÀ NẴNG
    function renderProjects() {
      const grid = document.getElementById('project-grid');
      if (!grid) return;
      grid.innerHTML = PROJECTS.map((proj, idx) => `
        <article
          onclick="openProjectModal(${idx})"
          class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-xs hover:shadow-md hover:border-brand/40 transition cursor-pointer flex flex-col"
        >
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://lh3.googleusercontent.com/d/${proj.driveId}=w800"
              onerror="handleDriveError(this, '${proj.driveId}', 'Du An Da Nang')"
              alt="${proj.title}"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
            <h3 class="text-[12px] sm:text-[14px] font-bold text-slate-800 group-hover:text-brand leading-snug break-words">
              ${proj.title}
            </h3>
            <div class="mt-2 text-[11px] sm:text-xs text-slate-500 flex items-center gap-1">
              <span class="w-1.5 h-1.5 rounded-full bg-brand-gold shrink-0"></span>
              <span>${proj.location}</span>
            </div>
          </div>
        </article>
      `).join('');
    }

    // RENDER DANH MỤC BÀI VIẾT TRANG CHỦ
    function renderPosts(cat = 'all') {
      const grid = document.getElementById('posts-grid');
      if (!grid) return;
      const list = POSTS.filter(p => cat === 'all' || p.cat === cat);
      grid.innerHTML = list.map(post => `
        <article
          onclick="openPostModal('${post.id}')"
          class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-xs hover:shadow-md hover:border-brand/40 transition cursor-pointer flex flex-col"
        >
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://lh3.googleusercontent.com/d/${post.driveId}=w800"
              onerror="handleDriveError(this, '${post.driveId}', 'Tin Tuc Nhat Tan')"
              alt="${post.title}"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-3.5 sm:p-4 flex-1 flex flex-col justify-between">
            <div>
              <div class="text-[11px] font-semibold text-brand-gold mb-1">${post.catName} • ${post.date}</div>
              <h3 class="text-sm font-bold text-slate-800 group-hover:text-brand leading-snug mb-2">
                ${post.title}
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed line-clamp-3">
                ${post.excerpt}
              </p>
            </div>
            <div class="mt-3 text-xs font-bold text-brand group-hover:text-brand-gold transition">
              Xem chi tiết →
            </div>
          </div>
        </article>
      `).join('');
    }

    function filterPosts(cat) {
      document.querySelectorAll('.post-cat-btn').forEach(btn => {
        const active = btn.getAttribute('data-post-cat') === cat;
        btn.className = active
          ? 'post-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand text-white transition'
          : 'post-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand transition';
      });
      renderPosts(cat);
    }

    // CHỌN SẴN HẠNG MỤC TRONG FORM BÁO GIÁ
    function preselectCategory(catName) {
      const sel = document.getElementById('q-service');
      if (sel) sel.value = catName;
    }

    // LOGIC GIỎ HÀNG
    function addToCart(productId) {
      const prod = PRODUCTS.find(p => p.id === productId);
      if (!prod) return;
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...prod, qty: 1 });
      }
      updateCartUI();
      showToast('Đã thêm "' + prod.name + '" vào giỏ hàng!');
    }

    function changeQty(productId, delta) {
      const item = cart.find(i => i.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(i => i.id !== productId);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cart-badge');
      const container = document.getElementById('cart-items');
      const totalEl = document.getElementById('cart-total');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalMoney = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

      if (badge) badge.textContent = totalQty;
      if (totalEl) totalEl.textContent = formatVND(totalMoney);

      if (!container) return;
      if (cart.length === 0) {
        container.innerHTML = '<div class="text-center py-10 text-slate-500 text-sm">Chưa có sản phẩm nào trong giỏ hàng.</div>';
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 rounded-xl border border-slate-200 bg-slate-50/70">
          <img
            src="https://lh3.googleusercontent.com/d/${item.driveId}=w300"
            onerror="handleDriveError(this, '${item.driveId}', 'SP')"
            alt="${item.name}"
            class="w-16 h-16 rounded-lg object-cover shrink-0 bg-white"
          />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-bold text-slate-800 leading-snug">${item.name}</div>
            <div class="text-xs font-bold text-brand-gold mt-1">${formatVND(item.price)}</div>
            <div class="mt-2 flex items-center gap-2">
              <button type="button" onclick="changeQty('${item.id}', -1)" class="w-6 h-6 rounded bg-white border border-slate-300 font-bold text-xs hover:bg-slate-100">-</button>
              <span class="text-xs font-bold min-w-[20px] text-center">${item.qty}</span>
              <button type="button" onclick="changeQty('${item.id}', 1)" class="w-6 h-6 rounded bg-white border border-slate-300 font-bold text-xs hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cart-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
    }

    function closeCart() {
      document.getElementById('cart-overlay').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
    }

    // MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT
    function openDetailModal(title, htmlContent) {
      const modal = document.getElementById('detail-modal');
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-body').innerHTML = htmlContent;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openProductModal(id) {
      const p = PRODUCTS.find(item => item.id === id);
      if (!p) return;
      openDetailModal(p.name, `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
          <div class="relative rounded-xl overflow-hidden bg-slate-100 aspect-[4/3]">
            <span class="absolute top-2.5 left-2.5 px-2.5 py-1 rounded-md bg-red-600 text-white text-xs font-extrabold">-${p.discount}%</span>
            <img src="https://lh3.googleusercontent.com/d/${p.driveId}=w900" onerror="handleDriveError(this, '${p.driveId}', '${p.name}')" alt="${p.name}" class="w-full h-full object-cover" />
          </div>
          <div class="space-y-3">
            <div class="flex items-baseline gap-2.5">
              <span class="text-xl font-extrabold text-brand-gold">${formatVND(p.price)} / m²</span>
              <span class="text-sm text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
            </div>
            <p class="text-sm text-slate-600 leading-relaxed">${p.spec}</p>
            <ul class="text-xs text-slate-600 space-y-1 bg-brand-light/60 p-3 rounded-lg">
              <li>• Bảo hành thanh nhôm 5 năm, phụ kiện chính hãng 24 tháng</li>
              <li>• Khảo sát đo đạc & vận chuyển miễn phí tại TP Đà Nẵng</li>
              <li>• Hotline tư vấn trực tiếp: <strong>0909.601.890</strong></li>
            </ul>
            <div class="flex gap-2 pt-1">
              <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();" class="flex-1 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-sm font-bold transition cursor-pointer">Thêm vào giỏ hàng</button>
              <a href="tel:0909601890" class="py-2.5 px-4 rounded-lg bg-brand-gold hover:bg-brand-goldDark text-white text-sm font-bold transition">Gọi tư vấn</a>
            </div>
          </div>
        </div>
      `);
    }

    function openProjectModal(idx) {
      const proj = PROJECTS[idx];
      if (!proj) return;
      openDetailModal(proj.title, `
        <div class="space-y-4">
          <div class="rounded-xl overflow-hidden bg-slate-100 aspect-[16/10]">
            <img src="https://lh3.googleusercontent.com/d/${proj.driveId}=w1000" onerror="handleDriveError(this, '${proj.driveId}', 'Du An')" alt="${proj.title}" class="w-full h-full object-cover" />
          </div>
          <div class="text-xs font-semibold text-brand-gold">Địa điểm: ${proj.location}</div>
          <p class="text-sm text-slate-600 leading-relaxed">${proj.desc}</p>
          <div class="pt-1">
            <a href="#bao-gia" onclick="closeDetailModal()" class="inline-block px-5 py-2.5 rounded-lg bg-brand text-white text-sm font-bold hover:bg-brand-dark transition">Yêu cầu báo giá dự án tương tự</a>
          </div>
        </div>
      `);
    }

    function openPostModal(id) {
      const post = POSTS.find(p => p.id === id);
      if (!post) return;
      openDetailModal(post.title, `
        <div class="space-y-4">
          <div class="rounded-xl overflow-hidden bg-slate-100 aspect-[16/9]">
            <img src="https://lh3.googleusercontent.com/d/${post.driveId}=w1000" onerror="handleDriveError(this, '${post.driveId}', 'Bai Viet')" alt="${post.title}" class="w-full h-full object-cover" />
          </div>
          <div class="text-xs font-semibold text-brand-gold">${post.catName} • Ngày đăng: ${post.date}</div>
          <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
          <div class="p-3.5 rounded-xl bg-brand-light/70 text-xs sm:text-sm text-slate-700">
            Cần tư vấn miễn phí về sản phẩm và báo giá chi tiết? Liên hệ <strong>CÔNG TY TNHH NHÔM KÍNH XÂY DỰNG NHẬT TÂN</strong> qua Hotline/Zalo: <a href="tel:0909601890" class="font-bold text-brand">0909.601.890</a>.
          </div>
        </div>
      `);
    }

    // SLIDER 2 BANNER TỰ TRƯỢT + HỖ TRỢ VUỐT TRÊN ĐIỆN THOẠI
    let currentSlide = 0;
    const totalSlides = 2;
    let sliderInterval = null;

    function updateSlider() {
      const track = document.getElementById('hero-track');
      if (track) {
        track.style.transform = 'translateX(-' + (currentSlide * 100) + '%)';
      }
      document.querySelectorAll('.slider-dot').forEach((dot, i) => {
        if (i === currentSlide) {
          dot.classList.add('w-6', 'bg-brand-gold');
          dot.classList.remove('w-2.5', 'bg-white/50');
        } else {
          dot.classList.remove('w-6', 'bg-brand-gold');
          dot.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function goToSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      updateSlider();
      resetSliderTimer();
    }

    function resetSliderTimer() {
      clearInterval(sliderInterval);
      sliderInterval = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSlider();
      }, 5000);
    }

    // MENU MOBILE ACCORDION
    function toggleMobileSub(id, btn) {
      const el = document.getElementById(id);
      if (!el) return;
      el.classList.toggle('hidden');
      const svg = btn.querySelector('svg');
      if (svg) svg.classList.toggle('rotate-180');
    }

    // KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
    window.addEventListener('DOMContentLoaded', () => {
      renderProducts();
      renderProjects();
      renderPosts();
      updateCartUI();
      resetSliderTimer();

      // Nút điều hướng banner
      document.getElementById('slider-prev').addEventListener('click', () => goToSlide(currentSlide - 1));
      document.getElementById('slider-next').addEventListener('click', () => goToSlide(currentSlide + 1));

      // Vuốt cảm ứng cho banner trên điện thoại
      const sliderEl = document.getElementById('hero-slider');
      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderEl.addEventListener('touchend', (e) => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 45) {
          goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
        }
      }, { passive: true });

      // Đóng / mở Menu Mobile
      const drawer = document.getElementById('mobile-drawer');
      const drawerOverlay = document.getElementById('mobile-drawer-overlay');
      function openMobileMenu() {
        drawerOverlay.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      }
      function closeMobileMenu() {
        drawerOverlay.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
      document.getElementById('mobile-menu-btn').addEventListener('click', openMobileMenu);
      document.getElementById('mobile-drawer-close').addEventListener('click', closeMobileMenu);
      drawerOverlay.addEventListener('click', closeMobileMenu);
      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', closeMobileMenu);
      });

      // Bật tắt thanh tìm kiếm mobile
      document.getElementById('mobile-search-toggle').addEventListener('click', () => {
        const mf = document.getElementById('mobile-search-form');
        mf.classList.toggle('hidden');
        if (!mf.classList.contains('hidden')) {
          document.getElementById('mobile-search-input').focus();
        }
      });

      // Xử lý tìm kiếm trên Desktop & Mobile
      function handleSearch(query) {
        renderProducts('all', query);
        document.getElementById('san-pham-xingfa').scrollIntoView({ behavior: 'smooth' });
        if (query.trim()) {
          showToast('Đang hiển thị kết quả tìm kiếm cho: "' + query.trim() + '"');
        }
      }
      document.getElementById('desktop-search-form').addEventListener('submit', (e) => {
        e.preventDefault();
        handleSearch(document.getElementById('desktop-search-input').value);
      });
      document.getElementById('mobile-search-form').addEventListener('submit', (e) => {
        e.preventDefault();
        handleSearch(document.getElementById('mobile-search-input').value);
      });

      // Đóng / mở Giỏ hàng
      document.getElementById('cart-open-btn').addEventListener('click', openCart);
      document.getElementById('cart-close-btn').addEventListener('click', closeCart);
      document.getElementById('cart-overlay').addEventListener('click', closeCart);

      // Đóng modal khi click ra ngoài
      document.getElementById('detail-modal').addEventListener('click', (e) => {
        if (e.target.id === 'detail-modal') closeDetailModal();
      });

      // Xử lý Form Yêu Cầu & Báo Giá
      document.getElementById('quote-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('q-name').value.trim();
        const phone = document.getElementById('q-phone').value.trim();
        const service = document.getElementById('q-service').value;
        if (!name || !phone) {
          showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại!');
          return;
        }
        showToast('Cảm ơn ' + name + '! Nhật Tân đã nhận yêu cầu báo giá ' + service + ' và sẽ gọi lại số ' + phone + ' ngay.');
        e.target.reset();
      });
    });
  </script>
</body>
</html>
