
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nội Trú Số - Ứng dụng nội trú thông minh | Trường PT DTNT TP Huế</title>
  <!-- Tải Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Tải phông chữ Inter hỗ trợ tiếng Việt rõ nét -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Tải icon Phosphor để thao tác trên điện thoại trực quan -->
  <script src="https://unpkg.com/@phosphor-icons/web"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
          },
          colors: {
            hueIndigo: {
              50: '#eef2ff',
              100: '#e0e7ff',
              500: '#4f46e5',
              600: '#4338ca',
              700: '#3730a3',
              900: '#1e1b4b',
            },
            hueTeal: {
              50: '#f0fdfa',
              100: '#ccfbf1',
              600: '#0d9488',
              700: '#0f766e',
            },
            hueEmerald: {
              50: '#ecfdf5',
              100: '#d1fae5',
              600: '#059669',
              700: '#047857',
            }
          }
        }
      }
    };
  </script>

  <style>
    * {
      -webkit-tap-highlight-color: transparent;
    }
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #f4f7fb;
      color: #0f172a;
      overflow-x: hidden;
    }
    /* Thanh cuộn tinh tế cho bảng & danh sách ngang */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    .glass-header {
      background: linear-gradient(135deg, #1e1b4b 0%, #312e81 55%, #0f766e 100%);
    }
    .card-hover {
      transition: transform 0.16s ease, box-shadow 0.16s ease, border-color 0.16s ease;
    }
    .card-hover:active {
      transform: scale(0.99);
    }
    .card-hover:hover {
      box-shadow: 0 10px 25px -5px rgba(30, 27, 75, 0.08), 0 8px 10px -6px rgba(15, 118, 110, 0.06);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Thanh thông báo nổi thay thế alert() -->
  <div id="toast-container" class="fixed top-4 right-4 z-[90] flex flex-col gap-2 max-w-sm w-full pointer-events-none px-3 sm:px-0"></div>

  <!-- Phần đầu ứng dụng kiểu Hue-S -->
  <header class="glass-header text-white shadow-md">
    <div class="max-w-6xl mx-auto px-4 py-3.5 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-11 h-11 rounded-2xl bg-white/15 backdrop-blur-md border border-white/25 flex items-center justify-center shrink-0 shadow-inner">
          <i class="ph-duotone ph-buildings text-2xl text-teal-200"></i>
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2 flex-wrap">
            <h1 class="font-bold text-base sm:text-lg tracking-tight truncate">SmartDorm Huế</h1>
            <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-teal-400/20 text-teal-100 border border-teal-300/30">
              Trung tâm Dữ liệu Nội trú
            </span>
          </div>
          <p class="text-xs text-indigo-100/90 truncate">
            Trường PT DTNT TP Huế • Thời tiết hôm nay: Mưa lạnh nhẹ, độ ẩm cao (21°C)
          </p>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <button onclick="openBackupModal()" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-white/12 hover:bg-white/20 border border-white/20 text-xs sm:text-sm font-medium transition" title="Sao lưu & Lịch sử dữ liệu">
          <i class="ph-bold ph-database text-teal-200"></i>
          <span class="hidden sm:inline">Sao lưu & Lịch sử</span>
          <span class="px-1.5 py-0.2 rounded-full bg-emerald-400/25 text-emerald-100 text-[10px] font-bold" id="header-sync-badge">LIVE</span>
        </button>
        <button id="btn-logout" onclick="handleLogout()" class="hidden inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-rose-500/20 hover:bg-rose-500/35 border border-rose-300/30 text-xs sm:text-sm font-medium text-rose-100 transition">
          <i class="ph-bold ph-sign-out"></i>
          <span class="hidden sm:inline">Đăng xuất</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Khung nội dung chính -->
  <main id="app-root" class="flex-1 max-w-6xl w-full mx-auto px-3 sm:px-4 py-5 pb-24 sm:pb-10"></main>

  <!-- Thanh điều hướng dưới cho điện thoại khi đã đăng nhập -->
  <nav id="mobile-bottom-nav" class="hidden sm:hidden fixed bottom-0 inset-x-0 bg-white/95 backdrop-blur-md border-t border-slate-200 z-30 px-2 py-1.5 shadow-lg">
    <div id="mobile-nav-items" class="grid grid-cols-3 gap-1"></div>
  </nav>

  <!-- Cửa sổ (Modal) Quên mật khẩu / Yêu cầu cấp lại -->
  <div id="forgot-password-modal" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-slate-100">
      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-2.5">
          <div class="w-10 h-10 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center">
            <i class="ph-bold ph-key text-xl"></i>
          </div>
          <div>
            <h3 class="font-bold text-slate-900 text-base">Quên mật khẩu / Cấp lại</h3>
            <p class="text-xs text-slate-500">Gửi yêu cầu xác minh tới bộ phận phụ trách</p>
          </div>
        </div>
        <button onclick="closeForgotModal()" class="p-2 rounded-xl text-slate-400 hover:text-slate-700 hover:bg-slate-100">
          <i class="ph-bold ph-x text-lg"></i>
        </button>
      </div>
      <form onsubmit="submitPasswordReset(event)" class="space-y-3.5">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Tên đăng nhập hoặc Số điện thoại</label>
          <input id="reset-identifier" type="text" required placeholder="VD: 0912345601 hoặc gvcn.11a1" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Đối tượng tài khoản</label>
          <select id="reset-group" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none focus:ring-2 focus:ring-indigo-500">
            <option value="Học sinh nội trú">Học sinh nội trú (GVCN / Quản nhiệm xác nhận)</option>
            <option value="Cán bộ, Giáo viên & Nhân viên">Cán bộ, Giáo viên & Nhân viên (Ban Giám hiệu / Mã nội bộ)</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú hỗ trợ thêm (nếu đổi SĐT/phòng)</label>
          <textarea id="reset-note" rows="2" placeholder="VD: Em quên mật khẩu, đang ở Phòng A2.04..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
        </div>
        <div class="flex gap-2 pt-2">
          <button type="button" onclick="closeForgotModal()" class="flex-1 py-2.5 px-4 rounded-xl border border-slate-200 text-slate-700 text-sm font-semibold hover:bg-slate-50">
            Đóng
          </button>
          <button type="submit" class="flex-1 py-2.5 px-4 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm">
            Gửi yêu cầu cấp lại
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Cửa sổ (Modal) Sao lưu tự động, Phục hồi bản chụp & Nhật ký hệ thống -->
  <div id="backup-modal" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-3xl max-w-3xl w-full max-h-[88vh] flex flex-col shadow-2xl border border-slate-100 overflow-hidden">
      <div class="px-5 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-10 h-10 rounded-2xl bg-teal-500/20 text-teal-300 flex items-center justify-center border border-teal-400/30">
            <i class="ph-bold ph-hard-drives text-xl"></i>
          </div>
          <div>
            <h3 class="font-bold text-base">Sao lưu tự động, Phục hồi & Nhật ký dữ liệu</h3>
            <p class="text-xs text-slate-300">Kho dữ liệu tập trung kiểu Hue-S • Tự động tạo ảnh chụp (snapshot) & lưu vết thao tác</p>
          </div>
        </div>
        <button onclick="closeBackupModal()" class="p-2 rounded-xl text-slate-300 hover:text-white hover:bg-white/10">
          <i class="ph-bold ph-x text-lg"></i>
        </button>
      </div>

      <div class="p-4 sm:p-5 overflow-y-auto space-y-5 flex-1">
        <div class="flex flex-wrap items-center justify-between gap-3 bg-teal-50 border border-teal-200/80 rounded-2xl p-3.5">
          <div class="text-xs text-teal-950 space-y-0.5">
            <p class="font-bold flex items-center gap-1.5">
              <i class="ph-fill ph-shield-check text-teal-600 text-base"></i>
              Cơ chế bảo vệ chống mất mát & lộ lọt dữ liệu đang bật
            </p>
            <p class="text-teal-800">Tự động sao lưu khi có thay đổi • Lưu lịch sử trạng thái thay vì xóa trắng • Khóa dữ liệu nhạy cảm theo vai trò.</p>
          </div>
          <button onclick="createManualSnapshot()" class="px-3.5 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-semibold inline-flex items-center gap-1.5 shadow-sm shrink-0">
            <i class="ph-bold ph-camera-plus"></i>
            Tạo bản sao lưu ngay
          </button>
        </div>

        <!-- Danh sách bản chụp sao lưu -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2.5">Các bản chụp sao lưu (Snapshots) có thể khôi phục</h4>
          <div id="snapshots-list" class="space-y-2"></div>
        </div>

        <!-- Nhật ký đồng bộ & thay đổi trạng thái -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2.5">Nhật ký đồng bộ & thay đổi trạng thái (Audit Log)</h4>
          <div id="audit-log-list" class="space-y-2 max-h-60 overflow-y-auto pr-1"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- Cửa sổ (Modal) Chỉnh sửa hồ sơ nơi ở của học sinh -->
  <div id="edit-dorm-modal" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-slate-100">
      <div class="flex items-center justify-between mb-4">
        <h3 class="font-bold text-slate-900 text-base flex items-center gap-2">
          <i class="ph-bold ph-bed text-indigo-600"></i>
          Cập nhật Lớp & Chỗ ở nội trú
        </h3>
        <button onclick="closeEditDormModal()" class="p-2 rounded-xl text-slate-400 hover:text-slate-700">
          <i class="ph-bold ph-x text-lg"></i>
        </button>
      </div>
      <form onsubmit="saveStudentDormUpdate(event)" class="space-y-3">
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Khối</label>
            <select id="edit-khoi" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white">
              <option value="Khối 10">Khối 10</option>
              <option value="Khối 11">Khối 11</option>
              <option value="Khối 12">Khối 12</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Lớp</label>
            <input id="edit-lop" type="text" required placeholder="VD: 11A1" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
        </div>
        <div class="grid grid-cols-3 gap-2.5">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Khu ở</label>
            <input id="edit-khu" type="text" required placeholder="VD: Khu A" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Số phòng</label>
            <input id="edit-phong" type="text" required placeholder="VD: A2.04" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Số giường</label>
            <input id="edit-giuong" type="text" required placeholder="VD: G01" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
        </div>
        <p class="text-[11px] text-slate-500 bg-slate-50 p-2.5 rounded-xl">
          Sau khi lưu, mọi phiếu check-in, suất cháo, cắt cơm và báo hỏng của bạn sẽ tự động gắn địa chỉ mới.
        </p>
        <div class="flex gap-2 pt-2">
          <button type="button" onclick="closeEditDormModal()" class="flex-1 py-2.5 rounded-xl border border-slate-200 text-sm font-semibold text-slate-700">Hủy</button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold">Lưu cập nhật</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    /**
     * =========================================================================
     * NỘI TRÚ SỐ - Giải pháp chuyển đổi số hỗ trợ quản lý đời sống và chăm sóc sức khỏe học sinh nội trú Huế
     * Mọi mảng/đối tượng dữ liệu đều khởi tạo rỗng và chỉ sinh ra từ thao tác thật
     * của người dùng trên giao diện.
     * =========================================================================
     */

    const STORAGE_KEY = 'smartdorm_hue_empty_store_v1';
    const INTERNAL_STAFF_CODE = 'SMARTDORM-HUE';
    const MEAL_CUTOFF_MINUTES = 120; // Chốt trước giờ phục vụ bữa ăn tối thiểu 120 phút (2 tiếng)
    const MEAL_SCHEDULE_MINUTES = {
      'Sáng': 6 * 60 + 30,  // 06:30
      'Trưa': 11 * 60 + 30, // 11:30
      'Chiều': 17 * 60 + 30 // 17:30
    };

    function getNowTimeStr() {
      const now = new Date();
      return now.toLocaleTimeString('vi-VN', { hour: '2-digit', minute: '2-digit' }) + ' • ' + now.toLocaleDateString('vi-VN');
    }

    function createInitialState() {
      return {
        currentUserId: null,
        authTab: 'login',         // 'login' | 'register'
        registerGroup: 'student', // 'student' | 'staff'
        rememberedLogin: { identifier: '', password: '' },
        activeStudentTab: 'home',   // 'home' | 'room_mgmt' | 'counseling'
        activeStudentModule: null,  // null | 'health' | 'kitchen' | 'sharing' | 'maintenance'

        users: [],
        healthCheckins: [],
        porridgeRequests: [],
        mealCuts: [],
        sharingItems: [],
        maintenanceTickets: [],
        counselingThreads: [],
        passwordResetRequests: [],
        auditLogs: [],
        snapshots: []
      };
    }

    let db = loadDatabase();

    function loadDatabase() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.users)) {
            return {
              ...createInitialState(),
              ...parsed
            };
          }
        }
      } catch (err) {
        console.warn('Khởi tạo kho dữ liệu rỗng mới:', err);
      }
      const fresh = createInitialState();
      saveDatabase(fresh, false, false);
      return fresh;
    }

    function saveDatabase(targetDb = db, recordAutoSnapshot = true, showSyncBadge = true) {
      try {
        if (recordAutoSnapshot) {
          const snapshotPayload = {
            ...targetDb,
            snapshots: []
          };
          const snapEntry = {
            id: 'snap_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
            label: 'Tự động sao lưu đồng bộ',
            createdAt: getNowTimeStr(),
            data: JSON.stringify(snapshotPayload)
          };
          targetDb.snapshots = [snapEntry, ...(targetDb.snapshots || [])].slice(0, 12);
        }
        localStorage.setItem(STORAGE_KEY, JSON.stringify(targetDb));
        if (showSyncBadge) {
          const badge = document.getElementById('header-sync-badge');
          if (badge) {
            badge.textContent = 'ĐÃ ĐỒNG BỘ';
            badge.className = 'px-1.5 py-0.2 rounded-full bg-emerald-400/30 text-white text-[10px] font-bold';
            setTimeout(() => {
              badge.textContent = 'LIVE';
              badge.className = 'px-1.5 py-0.2 rounded-full bg-emerald-400/25 text-emerald-100 text-[10px] font-bold';
            }, 1400);
          }
        }
      } catch (err) {
        showToast('Không thể ghi vào bộ nhớ trình duyệt; dữ liệu vẫn giữ trên phiên hiện tại.', 'warning');
      }
    }

    function addAuditLog(actor, action, category = 'Hệ thống') {
      db.auditLogs.unshift({
        id: 'log_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
        time: getNowTimeStr(),
        actor,
        action,
        category
      });
      db.auditLogs = db.auditLogs.slice(0, 60);
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const colors = {
        success: 'bg-emerald-900 text-emerald-50 border-emerald-500/40',
        warning: 'bg-amber-900 text-amber-50 border-amber-500/40',
        info: 'bg-indigo-950 text-indigo-50 border-indigo-500/40',
        error: 'bg-rose-950 text-rose-50 border-rose-500/40'
      };
      const icons = {
        success: 'ph-check-circle',
        warning: 'ph-warning',
        info: 'ph-info',
        error: 'ph-x-circle'
      };
      const el = document.createElement('div');
      el.className = `pointer-events-auto flex items-start gap-2.5 px-4 py-3 rounded-2xl border shadow-xl text-xs sm:text-sm font-medium ${colors[type] || colors.info}`;
      el.innerHTML = `
        <i class="ph-fill ${icons[type] || icons.info} text-lg shrink-0 mt-0.5"></i>
        <span class="leading-snug">${escapeHtml(message)}</span>
      `;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s ease';
        setTimeout(() => el.remove(), 260);
      }, 3200);
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function getCurrentUser() {
      if (!db.currentUserId) return null;
      return db.users.find(u => u.id === db.currentUserId) || null;
    }

    function checkWithinMealCutoff(fromDateStr, meals) {
      const now = new Date();
      const todayIso = now.toISOString().slice(0, 10);
      if (fromDateStr !== todayIso) {
        return true;
      }
      const currentMinutes = now.getHours() * 60 + now.getMinutes();
      return meals.every(meal => {
        const mealMin = MEAL_SCHEDULE_MINUTES[meal];
        if (typeof mealMin !== 'number') return true;
        return (mealMin - currentMinutes) >= MEAL_CUTOFF_MINUTES;
      });
    }

    /**
     * =========================================================================
     * ĐIỀU HƯỚNG & ĐĂNG XUẤT
     * =========================================================================
     */
    function handleLogout() {
      const user = getCurrentUser();
      if (user) {
        addAuditLog(`${user.name} (${user.roleLabel})`, 'Đăng xuất khỏi hệ thống', 'Bảo mật');
      }
      db.currentUserId = null;
      db.activeStudentTab = 'home';
      db.activeStudentModule = null;
      saveDatabase(db, false, true);
      showToast('Đã đăng xuất khỏi SmartDorm Huế.', 'info');
      renderApp();
    }

    function renderApp() {
      const user = getCurrentUser();
      const logoutBtn = document.getElementById('btn-logout');
      const mobileNav = document.getElementById('mobile-bottom-nav');

      if (!user) {
        logoutBtn.classList.add('hidden');
        mobileNav.classList.add('hidden');
        renderAuthScreen();
        return;
      }

      logoutBtn.classList.remove('hidden');

      if (user.group === 'student') {
        renderStudentPortal(user);
        renderStudentMobileNav(user);
      } else if (user.group === 'teacher') {
        mobileNav.classList.add('hidden');
        renderTeacherPortal(user);
      } else if (user.group === 'care') {
        mobileNav.classList.add('hidden');
        renderCarePortal(user);
      } else if (user.group === 'logistics') {
        mobileNav.classList.add('hidden');
        renderLogisticsPortal(user);
      } else if (user.group === 'management') {
        mobileNav.classList.add('hidden');
        renderManagementPortal(user);
      }
    }

    /**
     * =========================================================================
     * 1. MÀN HÌNH ĐĂNG NHẬP & ĐĂNG KÝ THỐNG NHẤT (MOBILE-FIRST)
     * =========================================================================
     */
    function renderAuthScreen() {
      const root = document.getElementById('app-root');
      const isLogin = db.authTab === 'login';
      const isStudentReg = db.registerGroup === 'student';

      root.innerHTML = `
        <div class="max-w-xl mx-auto">
          <div class="bg-white rounded-3xl shadow-sm border border-slate-200/80 overflow-hidden">
            <!-- Chuyển đổi Đăng nhập / Đăng ký -->
            <div class="grid grid-cols-2 p-1.5 bg-slate-100 m-4 rounded-2xl">
              <button onclick="setAuthTab('login')" class="py-2.5 rounded-xl text-sm font-bold transition flex items-center justify-center gap-2 ${isLogin ? 'bg-white text-indigo-700 shadow-xs' : 'text-slate-600 hover:text-slate-900'}">
                <i class="ph-bold ph-sign-in"></i>
                Đăng nhập
              </button>
              <button onclick="setAuthTab('register')" class="py-2.5 rounded-xl text-sm font-bold transition flex items-center justify-center gap-2 ${!isLogin ? 'bg-white text-teal-700 shadow-xs' : 'text-slate-600 hover:text-slate-900'}">
                <i class="ph-bold ph-user-plus"></i>
                Đăng ký
              </button>
            </div>

            ${isLogin ? `
              <!-- FORM ĐĂNG NHẬP CHUNG -->
              <form onsubmit="handleLoginSubmit(event)" class="px-5 pb-6 pt-1 space-y-4">
                <div>
                  <h2 class="text-xl font-extrabold text-slate-900">Đăng nhập SmartDorm Huế</h2>
                  <p class="text-xs sm:text-sm text-slate-500 mt-0.5">
                    Hệ thống tự động mở đúng giao diện theo chức vụ sau khi đăng nhập.
                  </p>
                </div>

                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1.5">Tên đăng nhập hoặc Số điện thoại</label>
                  <div class="relative">
                    <i class="ph-bold ph-user text-slate-400 absolute left-3.5 top-3 text-base"></i>
                    <input id="login-identifier" type="text" required value="${escapeHtml(db.rememberedLogin?.identifier || '')}" placeholder="Nhập tên đăng nhập hoặc SĐT" class="w-full pl-10 pr-4 py-3 rounded-2xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none" />
                  </div>
                </div>

                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1.5">Mật khẩu</label>
                  <div class="relative">
                    <i class="ph-bold ph-lock-simple text-slate-400 absolute left-3.5 top-3 text-base"></i>
                    <input id="login-password" type="password" required value="${escapeHtml(db.rememberedLogin?.password || '')}" placeholder="Nhập mật khẩu" class="w-full pl-10 pr-4 py-3 rounded-2xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none" />
                  </div>
                </div>

                <div class="flex items-center justify-between text-xs sm:text-sm pt-0.5">
                  <label class="inline-flex items-center gap-2 cursor-pointer text-slate-700 font-medium select-none">
                    <input id="login-remember" type="checkbox" ${db.rememberedLogin?.identifier ? 'checked' : ''} class="w-4 h-4 rounded accent-indigo-600" />
                    Ghi nhớ đăng nhập
                  </label>
                  <button type="button" onclick="openForgotModal()" class="text-indigo-600 hover:text-indigo-800 font-semibold">
                    Quên mật khẩu / Yêu cầu cấp lại
                  </button>
                </div>

                <button type="submit" class="w-full py-3.5 px-5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 active:scale-[0.99] text-white font-bold text-sm sm:text-base shadow-md shadow-indigo-600/20 transition flex items-center justify-center gap-2">
                  <span>Đăng nhập SmartDorm Huế</span>
                  <i class="ph-bold ph-arrow-right"></i>
                </button>

                <div class="pt-3 border-t border-slate-100 text-center text-xs text-slate-500">
                  Chưa có tài khoản?
                  <button type="button" onclick="setAuthTab('register')" class="text-teal-700 font-bold hover:underline ml-1">
                    Đăng ký tài khoản mới
                  </button>
                </div>
              </form>
            ` : `
              <!-- FORM ĐĂNG KÝ TÁCH 2 NHÓM RÕ RÀNG -->
              <div class="px-5 pb-6 pt-1 space-y-4">
                <div>
                  <h2 class="text-xl font-extrabold text-slate-900">Đăng ký tài khoản SmartDorm Huế</h2>
                  <p class="text-xs sm:text-sm text-slate-500 mt-0.5">
                    Chọn đúng nhóm đối tượng để phân luồng và bảo mật thông tin nội trú.
                  </p>
                </div>

                <!-- Chọn nhóm đăng ký -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                  <button type="button" onclick="setRegisterGroup('student')" class="p-3 rounded-2xl border text-left transition ${isStudentReg ? 'border-teal-600 bg-teal-50/80 ring-2 ring-teal-500/20' : 'border-slate-200 hover:border-slate-300 bg-white'}">
                    <div class="flex items-center justify-between">
                      <span class="font-bold text-sm ${isStudentReg ? 'text-teal-900' : 'text-slate-800'}">1. Học sinh nội trú</span>
                      <i class="ph-bold ph-graduation-cap text-lg ${isStudentReg ? 'text-teal-600' : 'text-slate-400'}"></i>
                    </div>
                    <p class="text-[11px] text-slate-600 mt-1">Điền Khối, Lớp, Khu ở, Số phòng, Số giường</p>
                  </button>

                  <button type="button" onclick="setRegisterGroup('staff')" class="p-3 rounded-2xl border text-left transition ${!isStudentReg ? 'border-indigo-600 bg-indigo-50/80 ring-2 ring-indigo-500/20' : 'border-slate-200 hover:border-slate-300 bg-white'}">
                    <div class="flex items-center justify-between">
                      <span class="font-bold text-sm ${!isStudentReg ? 'text-indigo-900' : 'text-slate-800'}">2. Cán bộ, GV & Nhân viên</span>
                      <i class="ph-bold ph-shield-check text-lg ${!isStudentReg ? 'text-indigo-600' : 'text-slate-400'}"></i>
                    </div>
                    <p class="text-[11px] text-slate-600 mt-1">Chọn chức vụ, phạm vi & Mã xác thực nội bộ</p>
                  </button>
                </div>

                ${isStudentReg ? `
                  <form onsubmit="handleStudentRegister(event)" class="space-y-3">
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Họ và tên</label>
                      <input id="reg-hs-name" type="text" required placeholder="Nhập họ và tên học sinh" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-teal-500" />
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Tên đăng nhập / SĐT</label>
                        <input id="reg-hs-user" type="text" required placeholder="Nhập tên đăng nhập hoặc SĐT" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-teal-500" />
                      </div>
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Mật khẩu</label>
                        <input id="reg-hs-pass" type="password" required minlength="6" placeholder="Ít nhất 6 ký tự" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-teal-500" />
                      </div>
                    </div>

                    <div class="grid grid-cols-2 gap-3">
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Khối</label>
                        <select id="reg-hs-khoi" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none focus:ring-2 focus:ring-teal-500">
                          <option value="Khối 10">Khối 10</option>
                          <option value="Khối 11">Khối 11</option>
                          <option value="Khối 12">Khối 12</option>
                        </select>
                      </div>
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Lớp</label>
                        <input id="reg-hs-lop" type="text" required placeholder="VD: 11A1" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-teal-500" />
                      </div>
                    </div>

                    <div class="grid grid-cols-3 gap-2.5">
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Khu ở</label>
                        <input id="reg-hs-khu" type="text" required placeholder="VD: Khu A" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-teal-500" />
                      </div>
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Số phòng</label>
                        <input id="reg-hs-phong" type="text" required placeholder="VD: A2.04" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-teal-500" />
                      </div>
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Số giường</label>
                        <input id="reg-hs-giuong" type="text" required placeholder="VD: G01" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-teal-500" />
                      </div>
                    </div>

                    <div class="bg-amber-50 border border-amber-200/80 rounded-xl p-2.5 text-[11px] text-amber-900 flex items-start gap-2">
                      <i class="ph-fill ph-lock-key text-amber-600 text-sm mt-0.5 shrink-0"></i>
                      <span>Quyền <strong>Trưởng phòng</strong> không tự chọn khi đăng ký; chỉ Giáo viên quản nhiệm mới cấp quyền này cho học sinh trong phòng.</span>
                    </div>

                    <button type="submit" class="w-full py-3.5 rounded-2xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-sm shadow-md shadow-teal-600/20 transition">
                      Kích hoạt tài khoản Học sinh
                    </button>
                  </form>
                ` : `
                  <form onsubmit="handleStaffRegister(event)" class="space-y-3">
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Họ và tên</label>
                      <input id="reg-st-name" type="text" required placeholder="Nhập họ và tên cán bộ / giáo viên / nhân viên" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-indigo-500" />
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Tên đăng nhập / SĐT</label>
                        <input id="reg-st-user" type="text" required placeholder="Nhập tên đăng nhập hoặc SĐT" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-indigo-500" />
                      </div>
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Mật khẩu</label>
                        <input id="reg-st-pass" type="password" required minlength="6" placeholder="Ít nhất 6 ký tự" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-indigo-500" />
                      </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                      <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Nhóm chức vụ</label>
                        <select id="reg-st-role" onchange="toggleStaffScopeFields()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none focus:ring-2 focus:ring-indigo-500">
                          <option value="gvcn">Giáo viên — Chủ nhiệm</option>
                          <option value="quannhiem">Giáo viên — Quản nhiệm</option>
                          <option value="yte">Y tế & Tư vấn tâm lý — Y tế</option>
                          <option value="tamly">Y tế & Tư vấn tâm lý — Tư vấn tâm lý</option>
                          <option value="bepan">Nhà ăn & Cơ sở vật chất — Bếp ăn</option>
                          <option value="baotri">Nhà ăn & Cơ sở vật chất — Bảo trì</option>
                          <option value="bgh">Ban Giám hiệu</option>
                        </select>
                      </div>

                      <div id="scope-class-wrap">
                        <label class="block text-xs font-bold text-slate-700 mb-1">Phạm vi lớp chủ nhiệm</label>
                        <input id="reg-st-class" type="text" required placeholder="VD: 11A1" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-indigo-500" />
                      </div>

                      <div id="scope-zone-wrap" class="hidden">
                        <label class="block text-xs font-bold text-slate-700 mb-1">Phạm vi khu nội trú</label>
                        <input id="reg-st-zone" type="text" placeholder="VD: Khu A" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-indigo-500" />
                      </div>
                    </div>

                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Mã xác thực nội bộ</label>
                      <input id="reg-st-code" type="text" required placeholder="Nhập mã xác thực nội bộ" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-indigo-500" />
                    </div>

                    <button type="submit" class="w-full py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm shadow-md shadow-indigo-600/20 transition">
                      Xác thực & Kích hoạt tài khoản
                    </button>
                  </form>
                `}
              </div>
            `}
          </div>
        </div>
      `;
    }

    function setAuthTab(tab) {
      db.authTab = tab;
      renderApp();
    }

    function setRegisterGroup(group) {
      db.registerGroup = group;
      renderApp();
    }

    function toggleStaffScopeFields() {
      const role = document.getElementById('reg-st-role')?.value;
      const classWrap = document.getElementById('scope-class-wrap');
      const zoneWrap = document.getElementById('scope-zone-wrap');
      const classInput = document.getElementById('reg-st-class');
      const zoneInput = document.getElementById('reg-st-zone');
      if (!classWrap || !zoneWrap) return;

      const isGvcn = role === 'gvcn';
      const isQn = role === 'quannhiem';

      classWrap.classList.toggle('hidden', !isGvcn);
      zoneWrap.classList.toggle('hidden', !isQn);

      if (classInput) classInput.required = isGvcn;
      if (zoneInput) zoneInput.required = isQn;
    }

    function handleLoginSubmit(e) {
      e.preventDefault();
      const identifier = document.getElementById('login-identifier').value.trim();
      const password = document.getElementById('login-password').value;
      const remember = document.getElementById('login-remember').checked;

      const found = db.users.find(
        u => u.username.toLowerCase() === identifier.toLowerCase() && u.password === password
      );

      if (!found) {
        showToast('Không tìm thấy tài khoản hoặc mật khẩu chưa đúng. Hãy đăng ký tài khoản mới trước.', 'error');
        return;
      }

      db.rememberedLogin = remember ? { identifier, password } : { identifier: '', password: '' };
      db.currentUserId = found.id;
      db.activeStudentTab = 'home';
      db.activeStudentModule = null;
      addAuditLog(`${found.name} (${found.roleLabel})`, 'Đăng nhập thành công vào hệ thống', 'Bảo mật');
      saveDatabase(db, false, true);
      showToast(`Xin chào ${found.name}!`, 'success');
      renderApp();
    }

    function handleStudentRegister(e) {
      e.preventDefault();
      const name = document.getElementById('reg-hs-name').value.trim();
      const username = document.getElementById('reg-hs-user').value.trim();
      const password = document.getElementById('reg-hs-pass').value;
      const khoi = document.getElementById('reg-hs-khoi').value;
      const lop = document.getElementById('reg-hs-lop').value.trim();
      const khu = document.getElementById('reg-hs-khu').value.trim();
      const phong = document.getElementById('reg-hs-phong').value.trim();
      const giuong = document.getElementById('reg-hs-giuong').value.trim();

      if (db.users.some(u => u.username.toLowerCase() === username.toLowerCase())) {
        showToast('Tên đăng nhập hoặc SĐT này đã tồn tại.', 'warning');
        return;
      }

      const newUser = {
        id: 'hs_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
        name,
        username,
        password,
        group: 'student',
        roleLabel: 'Học sinh nội trú',
        khoi,
        lop,
        khu,
        phong,
        giuong,
        isRoomLeader: false,
        approved: true
      };

      db.users.push(newUser);
      db.currentUserId = newUser.id;
      db.activeStudentTab = 'home';
      db.activeStudentModule = null;
      addAuditLog(`${name} (Học sinh)`, `Đăng ký hồ sơ ${lop} • ${khu} – ${phong} – ${giuong}`, 'Hồ sơ');
      saveDatabase(db, true, true);
      showToast('Đã kích hoạt tài khoản Học sinh nội trú!', 'success');
      renderApp();
    }

    function handleStaffRegister(e) {
      e.preventDefault();
      const name = document.getElementById('reg-st-name').value.trim();
      const username = document.getElementById('reg-st-user').value.trim();
      const password = document.getElementById('reg-st-pass').value;
      const role = document.getElementById('reg-st-role').value;
      const code = document.getElementById('reg-st-code').value.trim();

      if (code !== INTERNAL_STAFF_CODE) {
        showToast('Mã xác thực nội bộ không hợp lệ.', 'error');
        return;
      }

      if (db.users.some(u => u.username.toLowerCase() === username.toLowerCase())) {
        showToast('Tên đăng nhập hoặc SĐT này đã tồn tại.', 'warning');
        return;
      }

      const scopeClass = (document.getElementById('reg-st-class')?.value || '').trim();
      const scopeZone = (document.getElementById('reg-st-zone')?.value || '').trim();

      const roleMeta = {
        gvcn: { group: 'teacher', subRole: 'gvcn', label: `Giáo viên chủ nhiệm (${scopeClass})`, scopeClass },
        quannhiem: { group: 'teacher', subRole: 'quannhiem', label: `Giáo viên quản nhiệm (${scopeZone})`, scopeZone },
        yte: { group: 'care', subRole: 'yte', label: 'Y tế học đường' },
        tamly: { group: 'care', subRole: 'tamly', label: 'Tư vấn tâm lý học đường' },
        bepan: { group: 'logistics', subRole: 'bepan', label: 'Nhà ăn nội trú' },
        baotri: { group: 'logistics', subRole: 'baotri', label: 'Cơ sở vật chất / Bảo trì' },
        bgh: { group: 'management', subRole: 'bgh', label: 'Ban Giám hiệu' }
      };

      const meta = roleMeta[role];
      const newStaff = {
        id: role + '_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
        name,
        username,
        password,
        group: meta.group,
        subRole: meta.subRole,
        roleLabel: meta.label,
        scopeClass: meta.scopeClass || null,
        scopeZone: meta.scopeZone || null,
        approved: true
      };

      db.users.push(newStaff);
      db.currentUserId = newStaff.id;
      addAuditLog(`${name} (${meta.label})`, 'Xác thực mã nội bộ & kích hoạt tài khoản', 'Phân quyền');
      saveDatabase(db, true, true);
      showToast(`Đã kích hoạt tài khoản ${meta.label}!`, 'success');
      renderApp();
    }

    function openForgotModal() {
      document.getElementById('forgot-password-modal').classList.remove('hidden');
    }

    function closeForgotModal() {
      document.getElementById('forgot-password-modal').classList.add('hidden');
    }

    function submitPasswordReset(e) {
      e.preventDefault();
      const identifier = document.getElementById('reset-identifier').value.trim();
      const group = document.getElementById('reset-group').value;
      const note = document.getElementById('reset-note').value.trim();

      db.passwordResetRequests.unshift({
        id: 'pwd_' + Date.now(),
        identifier,
        group,
        note,
        status: 'Chờ xác nhận cấp lại',
        time: getNowTimeStr()
      });
      addAuditLog(identifier, `Gửi yêu cầu cấp lại mật khẩu (${group})`, 'Bảo mật');
      saveDatabase(db, true, true);
      closeForgotModal();
      showToast('Đã ghi nhận yêu cầu cấp lại mật khẩu.', 'success');
    }

    /**
     * =========================================================================
     * 2. GIAO DIỆN HỌC SINH NỘI TRÚ (3 TẦNG + 4 THẺ CHỨC NĂNG + TRƯỞNG PHÒNG)
     * =========================================================================
     */
    function renderStudentMobileNav(user) {
      const nav = document.getElementById('mobile-bottom-nav');
      const wrap = document.getElementById('mobile-nav-items');
      nav.classList.remove('hidden');

      const items = [
        { key: 'home', label: 'Trang chủ', icon: 'ph-house' },
        ...(user.isRoomLeader ? [{ key: 'room_mgmt', label: 'Quản lý phòng', icon: 'ph-users-four' }] : []),
        { key: 'counseling', label: 'Tâm lý', icon: 'ph-heart-straight' }
      ];

      wrap.className = `grid gap-1 grid-cols-${items.length}`;
      wrap.innerHTML = items.map(it => {
        const active = db.activeStudentTab === it.key;
        return `
          <button onclick="setStudentTab('${it.key}')" class="flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-semibold transition ${active ? 'bg-indigo-50 text-indigo-700' : 'text-slate-500'}">
            <i class="${active ? 'ph-fill' : 'ph-bold'} ${it.icon} text-lg"></i>
            <span>${it.label}</span>
          </button>
        `;
      }).join('');
    }

    function setStudentTab(tab) {
      db.activeStudentTab = tab;
      if (tab !== 'home') {
        db.activeStudentModule = null;
      }
      renderApp();
    }

    function openStudentModule(mod) {
      db.activeStudentTab = 'home';
      db.activeStudentModule = mod;
      renderApp();
    }

    function renderStudentPortal(user) {
      const root = document.getElementById('app-root');
      const todayCheckin = db.healthCheckins.find(h => h.studentId === user.id);

      const desktopTabs = `
        <div class="hidden sm:flex items-center justify-between gap-3 mb-4 bg-white p-2 rounded-2xl border border-slate-200/80 shadow-2xs">
          <div class="flex items-center gap-1.5">
            <button onclick="setStudentTab('home')" class="px-3.5 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition ${db.activeStudentTab === 'home' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'}">
              <i class="ph-bold ph-house"></i>
              Trang chủ sinh hoạt
            </button>
            ${user.isRoomLeader ? `
              <button onclick="setStudentTab('room_mgmt')" class="px-3.5 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition ${db.activeStudentTab === 'room_mgmt' ? 'bg-teal-600 text-white' : 'text-slate-600 hover:bg-slate-100'}">
                <i class="ph-bold ph-users-four"></i>
                Quản lý phòng (${escapeHtml(user.phong)})
              </button>
            ` : ''}
            <button onclick="setStudentTab('counseling')" class="px-3.5 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition ${db.activeStudentTab === 'counseling' ? 'bg-emerald-600 text-white' : 'text-slate-600 hover:bg-slate-100'}">
              <i class="ph-bold ph-heart-straight"></i>
              Góc lắng nghe / Tư vấn tâm lý
            </button>
          </div>
          <span class="text-xs text-slate-500 pr-2">
            Hồ sơ: <strong class="text-slate-700">${escapeHtml(user.khoi)} • ${escapeHtml(user.lop)}</strong>
          </span>
        </div>
      `;

      // Tầng 1: Lời chào + thẻ Lớp • Khu – Phòng – Giường + trạng thái check-in + nút Quản lý phòng nếu được cấp
      const layer1 = `
        <section class="bg-white rounded-3xl p-4 sm:p-5 border border-slate-200/80 shadow-2xs mb-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <div class="flex items-center gap-2 flex-wrap">
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-700 border border-indigo-200/60">
                  ${escapeHtml(user.roleLabel)}
                </span>
                ${user.isRoomLeader ? `
                  <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-teal-50 text-teal-700 border border-teal-200">
                    <i class="ph-bold ph-crown"></i> Trưởng phòng
                  </span>
                ` : ''}
              </div>
              <h2 class="text-lg sm:text-xl font-extrabold text-slate-900 mt-1.5">
                Xin chào, ${escapeHtml(user.name)}
              </h2>

              <div class="flex items-center gap-2 flex-wrap mt-2">
                <button onclick="openEditDormModal()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-indigo-50 text-slate-800 hover:text-indigo-700 text-xs font-bold transition border border-slate-200/80" title="Cập nhật khi chuyển lớp/phòng/giường">
                  <i class="ph-bold ph-map-pin text-indigo-600"></i>
                  <span>${escapeHtml(user.lop)} • ${escapeHtml(user.khu)} – Phòng ${escapeHtml(user.phong)} – Giường ${escapeHtml(user.giuong)}</span>
                  <i class="ph-bold ph-pencil-simple text-slate-400"></i>
                </button>
              </div>
            </div>

            <div class="flex sm:flex-col items-center sm:items-end justify-between gap-2 pt-2 sm:pt-0 border-t sm:border-t-0 border-slate-100">
              ${todayCheckin ? `
                <div class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-2xl bg-emerald-50 text-emerald-800 border border-emerald-200 text-xs font-bold">
                  <i class="ph-fill ph-check-circle text-emerald-600 text-base"></i>
                  <span>Đã check-in (${escapeHtml(todayCheckin.timeStr)})</span>
                </div>
              ` : `
                <button onclick="openStudentModule('health')" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-2xl bg-amber-50 hover:bg-amber-100 text-amber-900 border border-amber-300 text-xs font-bold transition">
                  <i class="ph-fill ph-bell-ringing text-amber-600 text-base"></i>
                  <span>Chưa check-in • Bấm để check-in</span>
                </button>
              `}

              ${user.isRoomLeader ? `
                <button onclick="setStudentTab('room_mgmt')" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold shadow-xs transition">
                  <i class="ph-bold ph-users-four"></i>
                  <span>Quản lý phòng</span>
                </button>
              ` : ''}
            </div>
          </div>
        </section>
      `;

      if (db.activeStudentTab === 'room_mgmt') {
        root.innerHTML = desktopTabs + layer1 + renderStudentRoomLeaderView(user);
        return;
      }

      if (db.activeStudentTab === 'counseling') {
        root.innerHTML = desktopTabs + layer1 + renderStudentCounselingView(user);
        return;
      }

      if (db.activeStudentModule) {
        root.innerHTML = desktopTabs + layer1 + renderStudentActiveModule(user, db.activeStudentModule);
        return;
      }

      // Tầng 2: Lưới 4 thẻ chức năng chính
      const myPorridgeCount = db.porridgeRequests.filter(p => p.studentId === user.id).length;
      const myMealCutCount = db.mealCuts.filter(m => m.studentId === user.id).length;
      const roomRepairCount = db.maintenanceTickets.filter(t => t.khu === user.khu && t.phong === user.phong).length;
      const sharingCount = db.sharingItems.length;

      const layer2 = `
        <section class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-4">
          <button onclick="openStudentModule('health')" class="card-hover text-left bg-white rounded-3xl p-5 border border-slate-200/80 hover:border-emerald-400 flex flex-col justify-between gap-4">
            <div class="flex items-start justify-between gap-3">
              <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-700 flex items-center justify-center border border-emerald-200/60">
                <i class="ph-duotone ph-heartbeat text-2xl"></i>
              </div>
              <span class="text-xs font-bold px-2.5 py-1 rounded-full ${todayCheckin ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-800'}">
                ${todayCheckin ? 'Đã check-in' : 'Chưa check-in'}
              </span>
            </div>
            <div>
              <h3 class="font-extrabold text-base text-slate-900">Check-in sức khỏe & giấc ngủ</h3>
              <p class="text-xs text-slate-600 mt-1 leading-relaxed">
                Cập nhật thể trạng, triệu chứng và giấc ngủ hằng ngày.
              </p>
            </div>
            <div class="flex items-center justify-between text-xs font-bold text-emerald-700 pt-2 border-t border-slate-100">
              <span>${todayCheckin ? escapeHtml(todayCheckin.sleepQuality) : 'Mở biểu mẫu check-in'}</span>
              <i class="ph-bold ph-arrow-right"></i>
            </div>
          </button>

          <button onclick="openStudentModule('kitchen')" class="card-hover text-left bg-white rounded-3xl p-5 border border-slate-200/80 hover:border-amber-400 flex flex-col justify-between gap-4">
            <div class="flex items-start justify-between gap-3">
              <div class="w-12 h-12 rounded-2xl bg-amber-50 text-amber-700 flex items-center justify-center border border-amber-200/60">
                <i class="ph-duotone ph-bowl-steam text-2xl"></i>
              </div>
              <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-amber-50 text-amber-800">
                ${myPorridgeCount} cháo • ${myMealCutCount} cắt cơm
              </span>
            </div>
            <div>
              <h3 class="font-extrabold text-base text-slate-900">Bếp ăn nội trú</h3>
              <p class="text-xs text-slate-600 mt-1 leading-relaxed">
                Đăng ký suất cháo khi đau ốm và gửi đơn xin cắt cơm theo mốc chốt bữa.
              </p>
            </div>
            <div class="flex items-center justify-between text-xs font-bold text-amber-700 pt-2 border-t border-slate-100">
              <span>Đăng ký suất cháo & Đơn xin cắt cơm</span>
              <i class="ph-bold ph-arrow-right"></i>
            </div>
          </button>

          <button onclick="openStudentModule('sharing')" class="card-hover text-left bg-white rounded-3xl p-5 border border-slate-200/80 hover:border-teal-400 flex flex-col justify-between gap-4">
            <div class="flex items-start justify-between gap-3">
              <div class="w-12 h-12 rounded-2xl bg-teal-50 text-teal-700 flex items-center justify-center border border-teal-200/60">
                <i class="ph-duotone ph-hands-clapping text-2xl"></i>
              </div>
              <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-teal-50 text-teal-800">
                ${sharingCount} tin chia sẻ
              </span>
            </div>
            <div>
              <h3 class="font-extrabold text-base text-slate-900">Chia sẻ đồ dùng phát sinh</h3>
              <p class="text-xs text-slate-600 mt-1 leading-relaxed">
                Mượn/cho mượn nhanh vật dụng với chế độ <strong>“Chỉ hiện Phòng – Khu”</strong>.
              </p>
            </div>
            <div class="flex items-center justify-between text-xs font-bold text-teal-700 pt-2 border-t border-slate-100">
              <span>Đăng & xem tin chia sẻ</span>
              <i class="ph-bold ph-arrow-right"></i>
            </div>
          </button>

          <button onclick="openStudentModule('maintenance')" class="card-hover text-left bg-white rounded-3xl p-5 border border-slate-200/80 hover:border-indigo-400 flex flex-col justify-between gap-4">
            <div class="flex items-start justify-between gap-3">
              <div class="w-12 h-12 rounded-2xl bg-indigo-50 text-indigo-700 flex items-center justify-center border border-indigo-200/60">
                <i class="ph-duotone ph-wrench text-2xl"></i>
              </div>
              <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-indigo-50 text-indigo-800">
                ${roomRepairCount} phiếu phòng
              </span>
            </div>
            <div>
              <h3 class="font-extrabold text-base text-slate-900">Báo hỏng phòng ở</h3>
              <p class="text-xs text-slate-600 mt-1 leading-relaxed">
                Tự động gắn <strong>Khu – Phòng – Giường</strong> và theo dõi tiến độ sửa chữa.
              </p>
            </div>
            <div class="flex items-center justify-between text-xs font-bold text-indigo-700 pt-2 border-t border-slate-100">
              <span>Gửi phiếu báo hỏng</span>
              <i class="ph-bold ph-arrow-right"></i>
            </div>
          </button>
        </section>
      `;

      // Tầng 3: Thẻ Góc lắng nghe / Tư vấn tâm lý đặt kín đáo cuối trang
      const layer3 = `
        <section class="bg-gradient-to-r from-indigo-950 via-indigo-900 to-teal-900 text-white rounded-3xl p-5 shadow-md">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div class="space-y-1">
              <span class="inline-flex items-center gap-1.5 text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-white/15 text-teal-200">
                <i class="ph-fill ph-shield-check"></i>
                Ẩn danh hoặc Riêng tư 1-1
              </span>
              <h3 class="text-base sm:text-lg font-extrabold flex items-center gap-2 pt-0.5">
                <i class="ph-duotone ph-heart-half text-teal-300 text-xl"></i>
                Góc lắng nghe / Tư vấn tâm lý
              </h3>
              <p class="text-xs sm:text-sm text-indigo-100/90 max-w-2xl">
                Trao đổi riêng tư với chuyên viên tư vấn tâm lý; nội dung được cô lập khỏi các vai trò khác.
              </p>
            </div>
            <button onclick="setStudentTab('counseling')" class="px-4 py-3 rounded-2xl bg-teal-400 hover:bg-teal-300 text-slate-950 font-extrabold text-xs sm:text-sm shrink-0 inline-flex items-center justify-center gap-2 shadow-sm transition">
              <span>Mở Góc tâm lý</span>
              <i class="ph-bold ph-arrow-right"></i>
            </button>
          </div>
        </section>
      `;

      root.innerHTML = desktopTabs + layer1 + layer2 + layer3;
    }

    function renderStudentActiveModule(user, mod) {
      const backBtn = `
        <button onclick="openStudentModule(null)" class="inline-flex items-center gap-1.5 text-xs font-bold text-slate-600 hover:text-indigo-700 mb-3 px-3 py-1.5 rounded-xl bg-white border border-slate-200">
          <i class="ph-bold ph-arrow-left"></i>
          Quay lại Trang chủ học sinh
        </button>
      `;

      if (mod === 'health') {
        const myCheckins = db.healthCheckins.filter(h => h.studentId === user.id);
        const latest = myCheckins[0];
        const showCounselingSuggestion = Boolean(
          latest && (
            latest.consecutivePoorSleepDays >= 2 ||
            (latest.stressLevel && (latest.stressLevel.includes('căng thẳng') || latest.stressLevel.includes('Áp lực')))
          )
        );

        return backBtn + `
          <div class="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-2xs space-y-5">
            <div>
              <h3 class="text-lg font-extrabold text-slate-900">Check-in sức khỏe & giấc ngủ</h3>
              <p class="text-xs text-slate-500">
                Địa chỉ tự động gắn: <strong>${escapeHtml(user.khu)} – Phòng ${escapeHtml(user.phong)} – Giường ${escapeHtml(user.giuong)}</strong> (${escapeHtml(user.lop)})
              </p>
            </div>

            ${showCounselingSuggestion ? `
              <div class="p-4 rounded-2xl bg-teal-50 border border-teal-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div class="text-xs text-teal-950">
                  <p class="font-bold">Gợi ý hỗ trợ tinh thần</p>
                  <p class="mt-0.5 text-teal-800">Bạn có thể gửi chia sẻ hoặc đặt lịch trao đổi tại Góc lắng nghe / Tư vấn tâm lý.</p>
                </div>
                <button onclick="setStudentTab('counseling')" class="px-3.5 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold shrink-0">
                  Mở Góc tâm lý
                </button>
              </div>
            ` : ''}

            <form onsubmit="submitHealthCheckin(event)" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1.5">Cảm giác cơ thể</label>
                  <select id="hc-body" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none focus:ring-2 focus:ring-emerald-500">
                    <option value="Khỏe mạnh, tỉnh táo">Khỏe mạnh, tỉnh táo</option>
                    <option value="Hơi mệt / lạnh người">Hơi mệt / lạnh người</option>
                    <option value="Cần theo dõi">Cần theo dõi</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1.5">Chất lượng giấc ngủ</label>
                  <select id="hc-sleep" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none focus:ring-2 focus:ring-emerald-500">
                    <option value="Ngủ ngon">Ngủ ngon</option>
                    <option value="Ngủ chập chờn">Ngủ chập chờn</option>
                    <option value="Ngủ kém">Ngủ kém</option>
                    <option value="Ngủ ít">Ngủ ít</option>
                  </select>
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1.5">Triệu chứng (chỉ gửi Y tế)</label>
                <div class="flex flex-wrap gap-2">
                  ${['Ho', 'Sổ mũi', 'Đau họng', 'Đau đầu', 'Lạnh người', 'Mệt mỏi'].map(sym => `
                    <label class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-50 border border-slate-200 text-xs font-medium cursor-pointer">
                      <input type="checkbox" name="hc-symptom" value="${sym}" class="rounded accent-emerald-600" />
                      <span>${sym}</span>
                    </label>
                  `).join('')}
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1.5">Trạng thái tinh thần</label>
                  <select id="hc-stress" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white outline-none focus:ring-2 focus:ring-emerald-500">
                    <option value="Thoải mái">Thoải mái</option>
                    <option value="Nhớ nhà / hơi căng thẳng">Nhớ nhà / hơi căng thẳng</option>
                    <option value="Áp lực học tập">Áp lực học tập</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1.5">Ghi chú cho Y tế</label>
                  <input id="hc-note" type="text" placeholder="Ghi chú thêm (nếu có)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:ring-2 focus:ring-emerald-500" />
                </div>
              </div>

              <button type="submit" class="w-full sm:w-auto px-6 py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm shadow-sm transition">
                Gửi check-in
              </button>
            </form>

            <div class="pt-3 border-t border-slate-100">
              <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">Lịch sử check-in của bạn</h4>
              <div class="space-y-2">
                ${myCheckins.length ? myCheckins.map(item => `
                  <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200/70 text-xs flex flex-wrap items-center justify-between gap-2">
                    <div>
                      <span class="font-bold text-slate-900">${escapeHtml(item.timeStr)}</span>
                      <span class="text-slate-600">• ${escapeHtml(item.bodyStatus)} • ${escapeHtml(item.sleepQuality)}</span>
                      ${item.symptoms.length ? `<div class="text-emerald-800 mt-0.5">Triệu chứng: ${escapeHtml(item.symptoms.join(', '))}</div>` : ''}
                    </div>
                    <span class="px-2.5 py-1 rounded-full bg-white border border-slate-200 font-semibold text-slate-700">
                      ${escapeHtml(item.stressLevel)}
                    </span>
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có bản ghi check-in nào.</p>'}
              </div>
            </div>
          </div>
        `;
      }

      if (mod === 'kitchen') {
        const myPorridge = db.porridgeRequests.filter(p => p.studentId === user.id);
        const myCuts = db.mealCuts.filter(m => m.studentId === user.id);
        const defaultDate = new Date().toISOString().slice(0, 10);

        return backBtn + `
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
            <!-- Đăng ký suất cháo khi đau ốm -->
            <div class="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-2xs space-y-4">
              <div>
                <h3 class="text-base font-extrabold text-slate-900 flex items-center gap-2">
                  <i class="ph-duotone ph-bowl-steam text-amber-600 text-xl"></i>
                  Đăng ký suất cháo khi đau ốm
                </h3>
                <p class="text-xs text-slate-500">Nhà ăn chỉ thấy bữa & hình thức nhận; triệu chứng bệnh lý không hiển thị ở danh sách bếp.</p>
              </div>

              <form onsubmit="submitPorridgeRequest(event)" class="space-y-3">
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Bữa ăn</label>
                    <select id="pr-meal" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                      <option value="Sáng">Sáng</option>
                      <option value="Trưa">Trưa</option>
                      <option value="Chiều">Chiều</option>
                    </select>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Hình thức nhận</label>
                    <select id="pr-pickup" onchange="togglePickupNote()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                      <option value="Tự xuống lấy">Tự xuống lấy</option>
                      <option value="Nhờ bạn cùng phòng mang lên">Nhờ bạn cùng phòng mang lên</option>
                    </select>
                  </div>
                </div>

                <div id="pr-pickup-note-wrap" class="hidden">
                  <label class="block text-xs font-bold text-slate-700 mb-1">Ghi chú bạn nhận hộ (tên / số giường)</label>
                  <input id="pr-pickup-note" type="text" placeholder="Nhập tên hoặc số giường bạn nhận hộ" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Tình trạng sức khỏe (chỉ gửi Y tế)</label>
                  <input id="pr-medical-note" type="text" required placeholder="Mô tả tình trạng đau ốm" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
                </div>

                <button type="submit" class="w-full py-3 rounded-2xl bg-amber-600 hover:bg-amber-700 text-white font-bold text-sm transition">
                  Gửi đăng ký suất cháo
                </button>
              </form>

              <div class="pt-2 border-t border-slate-100 space-y-2">
                <h4 class="text-xs font-bold text-slate-500 uppercase">Suất cháo của bạn</h4>
                ${myPorridge.length ? myPorridge.map(p => `
                  <div class="p-3 rounded-2xl bg-amber-50/60 border border-amber-200/70 text-xs space-y-1">
                    <div class="flex items-center justify-between font-bold text-slate-900">
                      <span>Bữa ${escapeHtml(p.meal)} • ${escapeHtml(p.pickupMethod)}</span>
                      <span class="px-2 py-0.5 rounded-full bg-white text-amber-800 border border-amber-200">${escapeHtml(p.kitchenStatus)}</span>
                    </div>
                    <p class="text-slate-600">Y tế: <strong>${escapeHtml(p.healthStatus)}</strong> • ${escapeHtml(p.createdAt)}</p>
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có đăng ký suất cháo nào.</p>'}
              </div>
            </div>

            <!-- Đơn xin cắt cơm -->
            <div class="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-2xs space-y-4">
              <div>
                <h3 class="text-base font-extrabold text-slate-900 flex items-center gap-2">
                  <i class="ph-duotone ph-calendar-x text-indigo-600 text-xl"></i>
                  Đơn xin cắt cơm
                </h3>
                <p class="text-xs text-slate-500">
                  Học sinh gửi $\rightarrow$ <strong>GVCN xác nhận</strong> $\rightarrow$ <strong>Nhà ăn chốt suất</strong> (mốc chốt trước bữa ${MEAL_CUTOFF_MINUTES} phút).
                </p>
              </div>

              <form onsubmit="submitMealCut(event)" class="space-y-3">
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Từ ngày</label>
                    <input id="mc-from" type="date" required value="${defaultDate}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Đến ngày</label>
                    <input id="mc-to" type="date" required value="${defaultDate}" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
                  </div>
                </div>

                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Các bữa xin cắt</label>
                  <div class="flex gap-2">
                    ${['Sáng', 'Trưa', 'Chiều'].map(m => `
                      <label class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs font-bold cursor-pointer">
                        <input type="checkbox" name="mc-meal" value="${m}" class="accent-indigo-600" />
                        <span>${m}</span>
                      </label>
                    `).join('')}
                  </div>
                </div>

                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Lý do</label>
                  <select id="mc-reason" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                    <option value="Về quê">Về quê</option>
                    <option value="Đi thi / hoạt động ngoài">Đi thi / hoạt động ngoài</option>
                    <option value="Có việc gia đình">Có việc gia đình</option>
                    <option value="Khác">Khác</option>
                  </select>
                </div>

                <button type="submit" class="w-full py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm transition">
                  Gửi đơn xin cắt cơm
                </button>
              </form>

              <div class="pt-2 border-t border-slate-100 space-y-2">
                <h4 class="text-xs font-bold text-slate-500 uppercase">Đơn xin cắt cơm của bạn</h4>
                ${myCuts.length ? myCuts.map(c => `
                  <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200/70 text-xs space-y-1">
                    <div class="flex items-center justify-between font-bold text-slate-900">
                      <span>${escapeHtml(c.fromDate)} → ${escapeHtml(c.toDate)} (${escapeHtml(c.meals.join(', '))})</span>
                      <span class="px-2 py-0.5 rounded-full bg-indigo-50 text-indigo-700">${escapeHtml(c.gvcnStatus)}</span>
                    </div>
                    <p class="text-slate-600">
                      ${c.withinCutoff ? '<span class="text-emerald-700 font-semibold">Đúng mốc chốt</span>' : '<span class="text-amber-700 font-semibold">Gửi sát mốc chốt</span>'}
                      • Lý do: <strong>${escapeHtml(c.reason)}</strong> • Bếp ăn: <strong>${escapeHtml(c.kitchenStatus)}</strong>
                    </p>
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có đơn xin cắt cơm nào.</p>'}
              </div>
            </div>
          </div>
        `;
      }

      if (mod === 'sharing') {
        return backBtn + `
          <div class="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-2xs space-y-5">
            <div>
              <h3 class="text-lg font-extrabold text-slate-900">Chia sẻ đồ dùng phát sinh</h3>
              <p class="text-xs text-slate-500">
                Hỗ trợ mượn/cho mượn nhanh quanh khu ở (${escapeHtml(user.khu)} – Phòng ${escapeHtml(user.phong)}).
              </p>
            </div>

            <form onsubmit="submitSharingItem(event)" class="bg-teal-50/50 border border-teal-200/70 rounded-2xl p-4 space-y-3">
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Hình thức</label>
                  <select id="sh-type" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white">
                    <option value="Cần mượn tạm">Cần mượn tạm</option>
                    <option value="Cho mượn">Cho mượn</option>
                  </select>
                </div>
                <div class="sm:col-span-2">
                  <label class="block text-xs font-bold text-slate-700 mb-1">Tên đồ dùng</label>
                  <input id="sh-name" type="text" required placeholder="Nhập đồ dùng cần chia sẻ" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white" />
                </div>
              </div>

              <label class="inline-flex items-center gap-2 text-xs font-bold text-teal-950 cursor-pointer bg-white px-3 py-2 rounded-xl border border-teal-200">
                <input id="sh-hide-personal" type="checkbox" checked class="w-4 h-4 accent-teal-600 rounded" />
                <span>Chỉ hiện Phòng – Khu</span>
              </label>

              <button type="submit" class="px-5 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs sm:text-sm font-bold">
                Đăng tin chia sẻ
              </button>
            </form>

            <div class="space-y-2.5">
              ${db.sharingItems.length ? db.sharingItems.map(item => {
                const isMine = item.ownerId === user.id;
                const displayIdentity = (item.hidePersonalUntilAccepted && !isMine && item.status !== 'Đã kết nối')
                  ? `Chỉ hiện ${escapeHtml(item.phong)} – ${escapeHtml(item.khu)}`
                  : `${escapeHtml(item.ownerName)} • ${escapeHtml(item.khu)} – Phòng ${escapeHtml(item.phong)} – Giường ${escapeHtml(item.giuong)}`;
                return `
                  <div class="p-4 rounded-2xl border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="space-y-1">
                      <div class="flex items-center gap-2 flex-wrap">
                        <span class="text-xs font-bold px-2.5 py-0.5 rounded-full ${item.type === 'Cho mượn' ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-800'}">
                          ${escapeHtml(item.type)}
                        </span>
                        <span class="font-bold text-sm text-slate-900">${escapeHtml(item.itemName)}</span>
                      </div>
                      <p class="text-xs text-slate-600">${displayIdentity} • ${escapeHtml(item.createdAt)}</p>
                    </div>
                    <div class="flex items-center gap-2">
                      <span class="text-xs font-bold px-3 py-1 rounded-full bg-slate-100 text-slate-700">${escapeHtml(item.status)}</span>
                      ${!isMine && item.status !== 'Đã kết nối' ? `
                        <button onclick="connectSharingItem('${item.id}')" class="px-3 py-1.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold">
                          Kết nối
                        </button>
                      ` : ''}
                    </div>
                  </div>
                `;
              }).join('') : '<p class="text-xs text-slate-500">Chưa có tin chia sẻ đồ dùng nào.</p>'}
            </div>
          </div>
        `;
      }

      if (mod === 'maintenance') {
        const roomTickets = db.maintenanceTickets.filter(t => t.khu === user.khu && t.phong === user.phong);
        return backBtn + `
          <div class="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-2xs space-y-5">
            <div>
              <h3 class="text-lg font-extrabold text-slate-900">Báo hỏng phòng ở</h3>
              <p class="text-xs text-slate-500">
                Tự động gắn: <strong>${escapeHtml(user.khu)} – Phòng ${escapeHtml(user.phong)} – Giường ${escapeHtml(user.giuong)}</strong>
              </p>
            </div>

            <form onsubmit="submitMaintenanceTicket(event)" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Hạng mục / đồ dùng</label>
                  <input id="mt-type" type="text" required placeholder="VD: Quạt, đèn, vòi nước, giường, cửa..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Mức độ</label>
                  <select id="mt-urgency" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                    <option value="Bình thường">Bình thường</option>
                    <option value="Cần sửa gấp">Cần sửa gấp</option>
                  </select>
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Mô tả tình trạng</label>
                <textarea id="mt-desc" rows="2" required placeholder="Mô tả ngắn gọn tình trạng hỏng hóc" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"></textarea>
              </div>

              <button type="submit" class="px-5 py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-bold">
                Gửi phiếu báo hỏng
              </button>
            </form>

            <div class="pt-3 border-t border-slate-100 space-y-2.5">
              <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500">Phiếu báo hỏng tại Phòng ${escapeHtml(user.phong)}</h4>
              ${roomTickets.length ? roomTickets.map(t => `
                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 text-xs space-y-1.5">
                  <div class="flex items-center justify-between gap-2 flex-wrap">
                    <span class="font-bold text-sm text-slate-900">${escapeHtml(t.itemType)} (${escapeHtml(t.khu)} – ${escapeHtml(t.phong)} – ${escapeHtml(t.giuong)})</span>
                    <span class="px-2.5 py-1 rounded-full font-bold bg-indigo-100 text-indigo-800">${escapeHtml(t.status)}</span>
                  </div>
                  <p class="text-slate-700">${escapeHtml(t.description)} • Mức độ: <strong>${escapeHtml(t.urgency)}</strong></p>
                  ${t.maintenanceNote ? `<p class="text-teal-800 font-medium">Ghi chú sửa chữa: ${escapeHtml(t.maintenanceNote)}</p>` : ''}
                  <p class="text-[11px] text-slate-400">Cập nhật: ${escapeHtml(t.updatedAt)}</p>
                </div>
              `).join('') : '<p class="text-xs text-slate-500">Chưa có phiếu báo hỏng nào cho phòng này.</p>'}
            </div>
          </div>
        `;
      }
      return '';
    }

    /**
     * Bảng trạng thái phòng dành cho Trưởng phòng (chỉ hiện Đã/Chưa check-in & báo hỏng chung)
     */
    function renderStudentRoomLeaderView(user) {
      const roommates = db.users.filter(u => u.group === 'student' && u.khu === user.khu && u.phong === user.phong);
      const roomRepairs = db.maintenanceTickets.filter(t => t.khu === user.khu && t.phong === user.phong);

      return `
        <div class="bg-white rounded-3xl p-5 border border-teal-200 shadow-2xs space-y-5">
          <div>
            <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-teal-50 text-teal-700">
              Trưởng phòng • Chỉ xem trạng thái check-in & báo hỏng chung
            </span>
            <h3 class="text-lg font-extrabold text-slate-900 mt-1">
              Phòng ${escapeHtml(user.phong)} (${escapeHtml(user.khu)})
            </h3>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2.5">Trạng thái check-in trong phòng</h4>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5">
              ${roommates.length ? roommates.map(rm => {
                const checked = db.healthCheckins.some(h => h.studentId === rm.id);
                return `
                  <div class="p-3.5 rounded-2xl border border-slate-200 flex items-center justify-between gap-2">
                    <div>
                      <p class="text-sm font-bold text-slate-900">${escapeHtml(rm.name)}</p>
                      <p class="text-xs text-slate-500">Giường ${escapeHtml(rm.giuong)} • ${escapeHtml(rm.lop)}</p>
                    </div>
                    ${checked ? `
                      <span class="px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-bold">Đã check-in</span>
                    ` : `
                      <button onclick="remindRoommateCheckin('${escapeHtml(rm.name)}', '${escapeHtml(rm.giuong)}')" class="px-2.5 py-1 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-bold">
                        Chưa check-in • Nhắc
                      </button>
                    `}
                  </div>
                `;
              }).join('') : '<p class="text-xs text-slate-500">Chưa có học sinh nào đăng ký chung phòng này.</p>'}
            </div>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2.5">Báo hỏng chung của phòng</h4>
            <div class="space-y-2">
              ${roomRepairs.length ? roomRepairs.map(r => `
                <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200 text-xs flex items-center justify-between gap-2">
                  <div>
                    <span class="font-bold text-slate-900">${escapeHtml(r.itemType)}</span>
                    <span class="text-slate-600">• ${escapeHtml(r.description)}</span>
                  </div>
                  <span class="px-2.5 py-1 rounded-full bg-white border border-slate-200 font-bold text-indigo-700">${escapeHtml(r.status)}</span>
                </div>
              `).join('') : '<p class="text-xs text-slate-500">Chưa có phiếu báo hỏng nào của phòng.</p>'}
            </div>
          </div>
        </div>
      `;
    }

    /**
     * Góc lắng nghe / Tư vấn tâm lý (chế độ Ẩn danh hoặc Riêng tư 1-1)
     */
    function renderStudentCounselingView(user) {
      const myThreads = db.counselingThreads.filter(t => t.studentId === user.id);

      return `
        <div class="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-2xs space-y-5">
          <div>
            <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-teal-50 text-teal-700">
              <i class="ph-fill ph-lock-key"></i> Bảo mật 1-1 / Ẩn danh
            </span>
            <h3 class="text-lg font-extrabold text-slate-900 mt-1">Góc lắng nghe / Tư vấn tâm lý</h3>
          </div>

          <form onsubmit="submitCounselingMessage(event)" class="bg-slate-50 border border-slate-200/80 rounded-2xl p-4 space-y-3">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Chế độ gửi</label>
                <select id="cs-mode" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                  <option value="Ẩn danh">Ẩn danh</option>
                  <option value="Riêng tư 1-1">Riêng tư 1-1</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Khung giờ hẹn trao đổi (tùy chọn)</label>
                <input id="cs-slot" type="text" placeholder="VD: 17:30" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white" />
              </div>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Nội dung chia sẻ</label>
              <textarea id="cs-text" rows="2" required placeholder="Nhập nội dung cần chia sẻ hoặc đặt lịch" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white"></textarea>
            </div>
            <button type="submit" class="px-5 py-2.5 rounded-2xl bg-teal-600 hover:bg-teal-700 text-white text-xs sm:text-sm font-bold">
              Gửi chia sẻ
            </button>
          </form>

          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500">Trao đổi riêng tư của bạn</h4>
            ${myThreads.length ? myThreads.map(th => `
              <div class="p-4 rounded-2xl border border-slate-200 space-y-2.5">
                <div class="flex items-center justify-between flex-wrap gap-2 text-xs">
                  <span class="font-bold px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-700">${escapeHtml(th.mode)} • ${escapeHtml(th.aliasCode)}</span>
                  <span class="text-slate-500">Lịch: <strong>${escapeHtml(th.bookingSlot || 'Trao đổi trực tuyến')}</strong></span>
                </div>
                <div class="space-y-2">
                  ${th.messages.map(m => `
                    <div class="p-3 rounded-2xl text-xs ${m.sender === 'counselor' ? 'bg-teal-50 text-teal-950 ml-4 border border-teal-200/70' : 'bg-slate-100 text-slate-800 mr-4'}">
                      <span class="font-bold">${m.sender === 'counselor' ? 'Tư vấn tâm lý' : 'Bạn'}:</span> ${escapeHtml(m.text)}
                      <span class="block text-[10px] text-slate-400 mt-0.5">${escapeHtml(m.time)}</span>
                    </div>
                  `).join('')}
                </div>
              </div>
            `).join('') : '<p class="text-xs text-slate-500">Chưa có tin nhắn nào.</p>'}
          </div>
        </div>
      `;
    }

    function openEditDormModal() {
      const u = getCurrentUser();
      if (!u || u.group !== 'student') return;
      document.getElementById('edit-khoi').value = u.khoi || 'Khối 10';
      document.getElementById('edit-lop').value = u.lop || '';
      document.getElementById('edit-khu').value = u.khu || '';
      document.getElementById('edit-phong').value = u.phong || '';
      document.getElementById('edit-giuong').value = u.giuong || '';
      document.getElementById('edit-dorm-modal').classList.remove('hidden');
    }

    function closeEditDormModal() {
      document.getElementById('edit-dorm-modal').classList.add('hidden');
    }

    function saveStudentDormUpdate(e) {
      e.preventDefault();
      const u = getCurrentUser();
      if (!u) return;
      u.khoi = document.getElementById('edit-khoi').value;
      u.lop = document.getElementById('edit-lop').value.trim();
      u.khu = document.getElementById('edit-khu').value.trim();
      u.phong = document.getElementById('edit-phong').value.trim();
      u.giuong = document.getElementById('edit-giuong').value.trim();

      addAuditLog(`${u.name} (HS)`, `Cập nhật hồ sơ thành ${u.lop} • ${u.khu} – ${u.phong} – ${u.giuong}`, 'Hồ sơ');
      saveDatabase(db, true, true);
      closeEditDormModal();
      showToast('Đã cập nhật thông tin lớp & chỗ ở!', 'success');
      renderApp();
    }

    function submitHealthCheckin(e) {
      e.preventDefault();
      const user = getCurrentUser();
      const bodyStatus = document.getElementById('hc-body').value;
      const sleepQuality = document.getElementById('hc-sleep').value;
      const stressLevel = document.getElementById('hc-stress').value;
      const noteForHealth = document.getElementById('hc-note').value.trim();
      const symptoms = Array.from(document.querySelectorAll('input[name="hc-symptom"]:checked')).map(el => el.value);

      const prev = db.healthCheckins.find(h => h.studentId === user.id);
      const isPoorSleep = sleepQuality.includes('kém') || sleepQuality.includes('ít') || sleepQuality.includes('chập chờn');
      const consecutivePoorSleepDays = isPoorSleep ? ((prev?.consecutivePoorSleepDays || 0) + 1) : 0;

      db.healthCheckins = db.healthCheckins.filter(h => h.studentId !== user.id);
      db.healthCheckins.unshift({
        id: 'hc_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
        studentId: user.id,
        studentName: user.name,
        lop: user.lop,
        khu: user.khu,
        phong: user.phong,
        giuong: user.giuong,
        timeStr: getNowTimeStr(),
        bodyStatus,
        symptoms,
        sleepQuality,
        stressLevel,
        consecutivePoorSleepDays,
        noteForHealth
      });

      addAuditLog(`${user.name} (HS)`, `Check-in sức khỏe & giấc ngủ (${user.khu} – ${user.phong} – ${user.giuong})`, 'Y tế');
      saveDatabase(db, true, true);
      showToast('Đã gửi check-in!', 'success');
      renderApp();
    }

    function togglePickupNote() {
      const method = document.getElementById('pr-pickup')?.value;
      const wrap = document.getElementById('pr-pickup-note-wrap');
      if (wrap) {
        wrap.classList.toggle('hidden', method !== 'Nhờ bạn cùng phòng mang lên');
      }
    }

    function submitPorridgeRequest(e) {
      e.preventDefault();
      const user = getCurrentUser();
      const meal = document.getElementById('pr-meal').value;
      const pickupMethod = document.getElementById('pr-pickup').value;
      const pickupNote = document.getElementById('pr-pickup-note')?.value.trim() || '';
      const medicalNotePrivate = document.getElementById('pr-medical-note').value.trim();

      db.porridgeRequests.unshift({
        id: 'pr_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
        studentId: user.id,
        studentName: user.name,
        lop: user.lop,
        khu: user.khu,
        phong: user.phong,
        giuong: user.giuong,
        meal,
        pickupMethod,
        pickupNote,
        medicalNotePrivate,
        healthStatus: 'Chờ Y tế xác nhận',
        kitchenStatus: 'Chờ chuẩn bị',
        createdAt: getNowTimeStr()
      });

      addAuditLog(`${user.name} (HS)`, `Đăng ký suất cháo bữa ${meal} (${pickupMethod})`, 'Bếp ăn');
      saveDatabase(db, true, true);
      showToast('Đã gửi đăng ký suất cháo!', 'success');
      renderApp();
    }

    function submitMealCut(e) {
      e.preventDefault();
      const user = getCurrentUser();
      const fromDate = document.getElementById('mc-from').value;
      const toDate = document.getElementById('mc-to').value;
      const reason = document.getElementById('mc-reason').value;
      const meals = Array.from(document.querySelectorAll('input[name="mc-meal"]:checked')).map(el => el.value);

      if (!meals.length) {
        showToast('Chọn ít nhất một bữa xin cắt cơm.', 'warning');
        return;
      }

      const withinCutoff = checkWithinMealCutoff(fromDate, meals);

      db.mealCuts.unshift({
        id: 'mc_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
        studentId: user.id,
        studentName: user.name,
        lop: user.lop,
        khu: user.khu,
        phong: user.phong,
        giuong: user.giuong,
        fromDate,
        toDate,
        meals,
        reason,
        withinCutoff,
        gvcnStatus: 'Chờ GVCN xác nhận',
        kitchenStatus: 'Chờ chốt',
        createdAt: getNowTimeStr()
      });

      addAuditLog(`${user.name} (HS ${user.lop})`, `Gửi đơn xin cắt cơm (${fromDate} → ${toDate})`, 'Bếp ăn');
      saveDatabase(db, true, true);
      showToast('Đã gửi đơn xin cắt cơm tới GVCN!', 'success');
      renderApp();
    }

    function submitSharingItem(e) {
      e.preventDefault();
      const user = getCurrentUser();
      const type = document.getElementById('sh-type').value;
      const itemName = document.getElementById('sh-name').value.trim();
      const hidePersonalUntilAccepted = document.getElementById('sh-hide-personal').checked;

      db.sharingItems.unshift({
        id: 'sh_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
        ownerId: user.id,
        ownerName: user.name,
        lop: user.lop,
        khu: user.khu,
        phong: user.phong,
        giuong: user.giuong,
        type,
        itemName,
        hidePersonalUntilAccepted,
        status: 'Đang mở',
        requesterName: null,
        createdAt: getNowTimeStr()
      });

      addAuditLog(`${user.name} (${user.khu} – ${user.phong})`, `Đăng chia sẻ đồ dùng: ${itemName}`, 'Chia sẻ');
      saveDatabase(db, true, true);
      showToast('Đã đăng tin chia sẻ đồ dùng!', 'success');
      renderApp();
    }

    function connectSharingItem(itemId) {
      const user = getCurrentUser();
      const target = db.sharingItems.find(s => s.id === itemId);
      if (!target) return;
      target.status = 'Đã kết nối';
      target.requesterName = user.name;
      addAuditLog(`${user.name} (${user.khu} – ${user.phong})`, `Kết nối chia sẻ "${target.itemName}"`, 'Chia sẻ');
      saveDatabase(db, true, true);
      showToast('Đã kết nối chia sẻ đồ dùng!', 'success');
      renderApp();
    }

    function submitMaintenanceTicket(e) {
      e.preventDefault();
      const user = getCurrentUser();
      const itemType = document.getElementById('mt-type').value.trim();
      const urgency = document.getElementById('mt-urgency').value;
      const description = document.getElementById('mt-desc').value.trim();

      db.maintenanceTickets.unshift({
        id: 'mt_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
        reporterId: user.id,
        reporterName: user.name,
        lop: user.lop,
        khu: user.khu,
        phong: user.phong,
        giuong: user.giuong,
        itemType,
        urgency,
        description,
        status: 'Chờ Quản nhiệm xác nhận',
        maintenanceNote: '',
        updatedAt: getNowTimeStr()
      });

      addAuditLog(`${user.name} (${user.khu} – ${user.phong} – ${user.giuong})`, `Báo hỏng: ${itemType} (${urgency})`, 'Cơ sở vật chất');
      saveDatabase(db, true, true);
      showToast('Đã gửi phiếu báo hỏng!', 'success');
      renderApp();
    }

    function remindRoommateCheckin(name, giuong) {
      addAuditLog('Trưởng phòng', `Nhắc check-in ${name} (Giường ${giuong})`, 'Tự quản phòng');
      saveDatabase(db, false, true);
      showToast(`Đã nhắc check-in cho ${name} (Giường ${giuong}).`, 'info');
    }

    function submitCounselingMessage(e) {
      e.preventDefault();
      const user = getCurrentUser();
      const mode = document.getElementById('cs-mode').value;
      const bookingSlot = document.getElementById('cs-slot').value.trim() || 'Trao đổi trực tuyến';
      const text = document.getElementById('cs-text').value.trim();

      const existing = db.counselingThreads.find(t => t.studentId === user.id && t.mode === mode);
      const timeNow = getNowTimeStr();

      if (existing) {
        existing.bookingSlot = bookingSlot;
        existing.messages.push({ sender: 'student', text, time: timeNow });
      } else {
        db.counselingThreads.unshift({
          id: 'cs_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
          studentId: user.id,
          studentRealName: user.name,
          khu: user.khu,
          phong: user.phong,
          mode,
          aliasCode: mode === 'Ẩn danh' ? `Ẩn danh #${Math.floor(100 + Math.random() * 899)}` : `1-1 • ${user.phong}`,
          bookingSlot,
          messages: [{ sender: 'student', text, time: timeNow }]
        });
      }

      addAuditLog(mode === 'Ẩn danh' ? 'Học sinh (Ẩn danh)' : `${user.name} (Riêng tư 1-1)`, 'Gửi tin nhắn tư vấn tâm lý', 'Tâm lý (Cô lập)');
      saveDatabase(db, true, true);
      showToast('Đã gửi tin nhắn tới Tư vấn tâm lý.', 'success');
      renderApp();
    }

    /**
     * =========================================================================
     * 3. GIAO DIỆN GIÁO VIÊN (GVCN theo lớp | QUẢN NHIỆM theo khu)
     * =========================================================================
     */
    function renderTeacherPortal(user) {
      const root = document.getElementById('app-root');

      if (user.subRole === 'gvcn') {
        const myClass = user.scopeClass || '';
        const classCheckins = db.healthCheckins.filter(h => h.lop === myClass);
        const classMealCuts = db.mealCuts.filter(m => m.lop === myClass);

        root.innerHTML = `
          <div class="space-y-5">
            <div class="bg-white rounded-3xl p-5 border border-slate-200/80">
              <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-700">GVCN • Phạm vi lớp ${escapeHtml(myClass)}</span>
              <h2 class="text-xl font-extrabold text-slate-900 mt-1">Xin chào, ${escapeHtml(user.name)}</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
              <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-3">
                <h3 class="font-extrabold text-base text-slate-900">Sức khỏe & giấc ngủ lớp ${escapeHtml(myClass)}</h3>
                ${classCheckins.length ? classCheckins.map(c => `
                  <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 text-xs space-y-1">
                    <div class="flex items-center justify-between font-bold text-slate-900">
                      <span>${escapeHtml(c.studentName)} (${escapeHtml(c.khu)} – ${escapeHtml(c.phong)} – ${escapeHtml(c.giuong)})</span>
                      <span class="px-2 py-0.5 rounded-full bg-indigo-50 text-indigo-700">${escapeHtml(c.sleepQuality)}</span>
                    </div>
                    <p class="text-slate-600">Thể trạng: <strong>${escapeHtml(c.bodyStatus)}</strong> • Tinh thần: <strong>${escapeHtml(c.stressLevel)}</strong></p>
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có dữ liệu check-in của lớp này.</p>'}
              </div>

              <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-3">
                <h3 class="font-extrabold text-base text-slate-900">Đơn xin cắt cơm lớp ${escapeHtml(myClass)}</h3>
                ${classMealCuts.length ? classMealCuts.map(mc => `
                  <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 text-xs space-y-2">
                    <div class="flex items-center justify-between gap-2">
                      <div>
                        <span class="font-bold text-slate-900">${escapeHtml(mc.studentName)}</span>
                        <span class="text-slate-500">• ${escapeHtml(mc.fromDate)} → ${escapeHtml(mc.toDate)} (${escapeHtml(mc.meals.join(', '))})</span>
                      </div>
                      <span class="px-2.5 py-0.5 rounded-full font-bold bg-indigo-50 text-indigo-700">${escapeHtml(mc.gvcnStatus)}</span>
                    </div>
                    <div class="flex items-center justify-between gap-2">
                      <span class="text-slate-600">Lý do: <strong>${escapeHtml(mc.reason)}</strong> • Bếp ăn: ${escapeHtml(mc.kitchenStatus)}</span>
                      ${mc.gvcnStatus !== 'Đã xác nhận' ? `
                        <button onclick="approveMealCutByGvcn('${mc.id}')" class="px-3 py-1.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold">
                          Xác nhận
                        </button>
                      ` : ''}
                    </div>
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có đơn xin cắt cơm nào.</p>'}
              </div>
            </div>
          </div>
        `;
        return;
      }

      // Giáo viên quản nhiệm
      const zone = user.scopeZone || '';
      const zoneStudents = db.users.filter(u => u.group === 'student' && u.khu === zone);
      const zoneCheckins = db.healthCheckins.filter(h => h.khu === zone);
      const zoneTickets = db.maintenanceTickets.filter(t => t.khu === zone);

      root.innerHTML = `
        <div class="space-y-5">
          <div class="bg-white rounded-3xl p-5 border border-slate-200/80">
            <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-teal-50 text-teal-700">Quản nhiệm • Phạm vi ${escapeHtml(zone)}</span>
            <h2 class="text-xl font-extrabold text-slate-900 mt-1">Xin chào, ${escapeHtml(user.name)}</h2>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
            <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-3">
              <h3 class="font-extrabold text-base text-slate-900">Cấp quyền Trưởng phòng (${escapeHtml(zone)})</h3>
              <div class="space-y-2">
                ${zoneStudents.length ? zoneStudents.map(st => `
                  <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200/80 flex items-center justify-between gap-2 text-xs">
                    <div>
                      <p class="font-bold text-slate-900">${escapeHtml(st.name)} <span class="text-slate-500 font-normal">(${escapeHtml(st.lop)})</span></p>
                      <p class="text-slate-500">${escapeHtml(st.khu)} – Phòng ${escapeHtml(st.phong)} – Giường ${escapeHtml(st.giuong)}</p>
                    </div>
                    <button onclick="toggleRoomLeaderPermission('${st.id}')" class="px-3 py-1.5 rounded-xl font-bold transition ${st.isRoomLeader ? 'bg-teal-600 text-white' : 'bg-white border border-slate-300 text-slate-700'}">
                      ${st.isRoomLeader ? 'Bỏ Trưởng phòng' : 'Cấp Trưởng phòng'}
                    </button>
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có học sinh nào đăng ký thuộc khu này.</p>'}
              </div>
            </div>

            <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-3">
              <h3 class="font-extrabold text-base text-slate-900">Phiếu báo hỏng phòng ở (${escapeHtml(zone)})</h3>
              <div class="space-y-2.5">
                ${zoneTickets.length ? zoneTickets.map(tk => `
                  <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 text-xs space-y-2">
                    <div class="flex items-center justify-between gap-2">
                      <span class="font-bold text-slate-900">${escapeHtml(tk.khu)} – Phòng ${escapeHtml(tk.phong)} – Giường ${escapeHtml(tk.giuong)} • ${escapeHtml(tk.itemType)}</span>
                      <span class="px-2.5 py-0.5 rounded-full font-bold bg-indigo-100 text-indigo-800">${escapeHtml(tk.status)}</span>
                    </div>
                    <p class="text-slate-700">${escapeHtml(tk.description)} [${escapeHtml(tk.urgency)}]</p>
                    ${tk.status === 'Chờ Quản nhiệm xác nhận' ? `
                      <button onclick="confirmTicketToMaintenance('${tk.id}')" class="px-3 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold">
                        Xác nhận & chuyển Bảo trì
                      </button>
                    ` : ''}
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có phiếu báo hỏng nào trong khu này.</p>'}
              </div>
            </div>
          </div>

          <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-2.5">
            <h3 class="font-extrabold text-base text-slate-900">Theo dõi theo cụm phòng (${escapeHtml(zone)})</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5 text-xs">
              ${zoneCheckins.length ? zoneCheckins.map(ch => `
                <div class="p-3 rounded-2xl border border-slate-200 bg-slate-50/70">
                  <p class="font-bold text-slate-900">Phòng ${escapeHtml(ch.phong)} • Giường ${escapeHtml(ch.giuong)}</p>
                  <p class="text-slate-600 mt-0.5">Trạng thái: <strong>${escapeHtml(ch.bodyStatus)}</strong></p>
                  <p class="text-slate-500">Giấc ngủ: ${escapeHtml(ch.sleepQuality)}</p>
                </div>
              `).join('') : '<p class="text-xs text-slate-500">Chưa có check-in nào trong khu này.</p>'}
            </div>
          </div>
        </div>
      `;
    }

    function approveMealCutByGvcn(id) {
      const mc = db.mealCuts.find(item => item.id === id);
      if (!mc) return;
      mc.gvcnStatus = 'Đã xác nhận';
      mc.kitchenStatus = 'Đã chuyển Nhà ăn chốt suất';
      addAuditLog('GVCN', `Xác nhận đơn cắt cơm của ${mc.studentName} (${mc.lop})`, 'Bếp ăn');
      saveDatabase(db, true, true);
      showToast('Đã xác nhận đơn cắt cơm!', 'success');
      renderApp();
    }

    function toggleRoomLeaderPermission(studentId) {
      const st = db.users.find(u => u.id === studentId);
      if (!st) return;
      st.isRoomLeader = !st.isRoomLeader;
      st.roleLabel = st.isRoomLeader ? 'Học sinh nội trú (Trưởng phòng)' : 'Học sinh nội trú';
      addAuditLog('Giáo viên quản nhiệm', `${st.isRoomLeader ? 'Cấp' : 'Bỏ'} quyền Trưởng phòng cho ${st.name}`, 'Phân quyền');
      saveDatabase(db, true, true);
      showToast(`Đã cập nhật quyền Trưởng phòng cho ${st.name}.`, 'success');
      renderApp();
    }

    function confirmTicketToMaintenance(ticketId) {
      const tk = db.maintenanceTickets.find(t => t.id === ticketId);
      if (!tk) return;
      tk.status = 'Đã tiếp nhận';
      tk.updatedAt = getNowTimeStr();
      addAuditLog('Giáo viên quản nhiệm', `Xác nhận phiếu ${tk.itemType} (${tk.khu} – ${tk.phong}) & chuyển Bảo trì`, 'Cơ sở vật chất');
      saveDatabase(db, true, true);
      showToast('Đã chuyển phiếu sang Bảo trì!', 'success');
      renderApp();
    }

    /**
     * =========================================================================
     * 4. GIAO DIỆN Y TẾ & TƯ VẤN TÂM LÝ
     * =========================================================================
     */
    function renderCarePortal(user) {
      const root = document.getElementById('app-root');
      if (user.subRole === 'yte') {
        root.innerHTML = `
          <div class="space-y-5">
            <div class="bg-white rounded-3xl p-5 border border-slate-200/80">
              <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-700">Y tế học đường</span>
              <h2 class="text-xl font-extrabold text-slate-900 mt-1">Xin chào, ${escapeHtml(user.name)}</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
              <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-3">
                <h3 class="font-extrabold text-base text-slate-900">Chi tiết sức khỏe & triệu chứng</h3>
                ${db.healthCheckins.length ? db.healthCheckins.map(hc => `
                  <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 text-xs space-y-1">
                    <div class="flex items-center justify-between font-bold text-slate-900">
                      <span>${escapeHtml(hc.studentName)} • ${escapeHtml(hc.khu)} – Phòng ${escapeHtml(hc.phong)} – Giường ${escapeHtml(hc.giuong)}</span>
                      <span class="text-emerald-700">${escapeHtml(hc.lop)}</span>
                    </div>
                    <p class="text-slate-700">Thể trạng: <strong>${escapeHtml(hc.bodyStatus)}</strong> • Ngủ: ${escapeHtml(hc.sleepQuality)}</p>
                    <p class="text-emerald-900">Triệu chứng: <strong>${hc.symptoms.length ? escapeHtml(hc.symptoms.join(', ')) : 'Không có'}</strong></p>
                    ${hc.noteForHealth ? `<p class="text-slate-600">${escapeHtml(hc.noteForHealth)}</p>` : ''}
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có bản ghi check-in nào.</p>'}
              </div>

              <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-3">
                <h3 class="font-extrabold text-base text-slate-900">Đăng ký suất cháo đau ốm</h3>
                ${db.porridgeRequests.length ? db.porridgeRequests.map(pr => `
                  <div class="p-3.5 rounded-2xl bg-amber-50/50 border border-amber-200/80 text-xs space-y-2">
                    <div class="flex items-center justify-between font-bold text-slate-900">
                      <span>${escapeHtml(pr.studentName)} (${escapeHtml(pr.khu)} – ${escapeHtml(pr.phong)} – ${escapeHtml(pr.giuong)}) • Bữa ${escapeHtml(pr.meal)}</span>
                      <span class="px-2.5 py-0.5 rounded-full bg-white border border-amber-200 text-amber-900">${escapeHtml(pr.healthStatus)}</span>
                    </div>
                    <p class="text-slate-700">Tình trạng: <strong>${escapeHtml(pr.medicalNotePrivate)}</strong></p>
                    <p class="text-slate-600">Nhận: ${escapeHtml(pr.pickupMethod)} ${pr.pickupNote ? `(${escapeHtml(pr.pickupNote)})` : ''}</p>
                    ${pr.healthStatus !== 'Y tế đã xác nhận' ? `
                      <button onclick="confirmPorridgeByHealth('${pr.id}')" class="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold">
                        Xác nhận ca đau ốm
                      </button>
                    ` : ''}
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có đăng ký suất cháo nào.</p>'}
              </div>
            </div>
          </div>
        `;
        return;
      }

      // Tư vấn tâm lý
      root.innerHTML = `
        <div class="space-y-5">
          <div class="bg-white rounded-3xl p-5 border border-slate-200/80">
            <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-teal-50 text-teal-700">Tư vấn tâm lý học đường</span>
            <h2 class="text-xl font-extrabold text-slate-900 mt-1">Xin chào, ${escapeHtml(user.name)}</h2>
          </div>

          <div class="space-y-3">
            ${db.counselingThreads.length ? db.counselingThreads.map(th => {
              const isAnon = th.mode === 'Ẩn danh';
              const title = isAnon
                ? `${escapeHtml(th.aliasCode)} (Ẩn danh)`
                : `${escapeHtml(th.studentRealName)} (${escapeHtml(th.khu)} – Phòng ${escapeHtml(th.phong)})`;
              return `
                <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-3">
                  <div class="flex items-center justify-between flex-wrap gap-2">
                    <span class="font-bold text-sm text-slate-900">${title}</span>
                    <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-teal-50 text-teal-800">${escapeHtml(th.mode)} • ${escapeHtml(th.bookingSlot)}</span>
                  </div>
                  <div class="space-y-2">
                    ${th.messages.map(m => `
                      <div class="p-3 rounded-2xl text-xs ${m.sender === 'counselor' ? 'bg-teal-50 text-teal-950 ml-6' : 'bg-slate-100 text-slate-800 mr-6'}">
                        <strong>${m.sender === 'counselor' ? 'Tư vấn tâm lý' : 'Học sinh'}:</strong> ${escapeHtml(m.text)}
                        <span class="block text-[10px] text-slate-400 mt-0.5">${escapeHtml(m.time)}</span>
                      </div>
                    `).join('')}
                  </div>
                  <form onsubmit="replyCounselingThread(event, '${th.id}')" class="flex gap-2 pt-1">
                    <input id="reply-${th.id}" type="text" required placeholder="Nhập phản hồi" class="flex-1 px-3.5 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm outline-none focus:ring-2 focus:ring-teal-500" />
                    <button type="submit" class="px-4 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs sm:text-sm font-bold">
                      Gửi
                    </button>
                  </form>
                </div>
              `;
            }).join('') : '<p class="text-xs text-slate-500">Chưa có tin nhắn tư vấn tâm lý nào.</p>'}
          </div>
        </div>
      `;
    }

    function confirmPorridgeByHealth(id) {
      const pr = db.porridgeRequests.find(p => p.id === id);
      if (!pr) return;
      pr.healthStatus = 'Y tế đã xác nhận';
      pr.kitchenStatus = 'Đã xác nhận — Chờ nấu';
      addAuditLog('Y tế', `Xác nhận suất cháo bữa ${pr.meal} cho ${pr.studentName}`, 'Y tế & Bếp ăn');
      saveDatabase(db, true, true);
      showToast('Đã xác nhận ca đau ốm!', 'success');
      renderApp();
    }

    function replyCounselingThread(e, threadId) {
      e.preventDefault();
      const input = document.getElementById(`reply-${threadId}`);
      const text = input.value.trim();
      const th = db.counselingThreads.find(t => t.id === threadId);
      if (!th || !text) return;

      th.messages.push({
        sender: 'counselor',
        text,
        time: getNowTimeStr()
      });
      addAuditLog('Tư vấn tâm lý', `Phản hồi luồng (${th.mode})`, 'Tâm lý (Cô lập)');
      saveDatabase(db, true, true);
      showToast('Đã gửi phản hồi!', 'success');
      renderApp();
    }

    /**
     * =========================================================================
     * 5. GIAO DIỆN NHÀ ĂN & CƠ SỞ VẬT CHẤT / BẢO TRÌ
     * =========================================================================
     */
    function renderLogisticsPortal(user) {
      const root = document.getElementById('app-root');

      if (user.subRole === 'bepan') {
        const approvedCuts = db.mealCuts.filter(m => m.gvcnStatus === 'Đã xác nhận');
        root.innerHTML = `
          <div class="space-y-5">
            <div class="bg-white rounded-3xl p-5 border border-slate-200/80">
              <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-amber-50 text-amber-800">Nhà ăn nội trú • Không hiển thị triệu chứng bệnh lý</span>
              <h2 class="text-xl font-extrabold text-slate-900 mt-1">Xin chào, ${escapeHtml(user.name)}</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
              <!-- Danh sách suất cháo: chỉ hiển thị hậu cần bữa & hình thức nhận -->
              <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-3">
                <h3 class="font-extrabold text-base text-slate-900">Danh sách suất cháo</h3>
                ${db.porridgeRequests.length ? db.porridgeRequests.map(pr => `
                  <div class="p-3.5 rounded-2xl bg-amber-50/50 border border-amber-200/80 text-xs space-y-2">
                    <div class="flex items-center justify-between font-bold text-slate-900">
                      <span>${escapeHtml(pr.studentName)} (${escapeHtml(pr.lop)}) • ${escapeHtml(pr.khu)} – ${escapeHtml(pr.phong)} – ${escapeHtml(pr.giuong)}</span>
                      <span class="px-2.5 py-0.5 rounded-full bg-white border border-amber-200 text-amber-900">Bữa ${escapeHtml(pr.meal)}</span>
                    </div>
                    <p class="text-slate-700">Hình thức nhận: <strong>${escapeHtml(pr.pickupMethod)}</strong> ${pr.pickupNote ? `• ${escapeHtml(pr.pickupNote)}` : ''}</p>
                    <div class="flex items-center justify-between pt-1">
                      <span class="text-slate-500">Trạng thái: <strong>${escapeHtml(pr.kitchenStatus)}</strong></span>
                      <button onclick="markPorridgeReady('${pr.id}')" class="px-3 py-1.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white font-bold">
                        Hoàn tất suất cháo
                      </button>
                    </div>
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có suất cháo nào.</p>'}
              </div>

              <!-- Đơn xin cắt cơm đã được GVCN xác nhận -->
              <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-3">
                <h3 class="font-extrabold text-base text-slate-900">Đơn xin cắt cơm đã xác nhận</h3>
                ${approvedCuts.length ? approvedCuts.map(mc => `
                  <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 text-xs space-y-1.5">
                    <div class="flex items-center justify-between font-bold text-slate-900">
                      <span>${escapeHtml(mc.studentName)} (${escapeHtml(mc.lop)}) • ${escapeHtml(mc.khu)} – ${escapeHtml(mc.phong)}</span>
                      <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800">${mc.withinCutoff ? 'Đúng mốc chốt' : 'Sát mốc chốt'}</span>
                    </div>
                    <p class="text-slate-700">${escapeHtml(mc.fromDate)} → ${escapeHtml(mc.toDate)} • Bữa: <strong>${escapeHtml(mc.meals.join(', '))}</strong></p>
                    <p class="text-slate-500">Lý do: ${escapeHtml(mc.reason)}</p>
                  </div>
                `).join('') : '<p class="text-xs text-slate-500">Chưa có đơn cắt cơm nào đã được GVCN xác nhận.</p>'}
              </div>
            </div>
          </div>
        `;
        return;
      }

      // Cơ sở vật chất / Bảo trì
      root.innerHTML = `
        <div class="space-y-5">
          <div class="bg-white rounded-3xl p-5 border border-slate-200/80">
            <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-700">Cơ sở vật chất / Bảo trì</span>
            <h2 class="text-xl font-extrabold text-slate-900 mt-1">Xin chào, ${escapeHtml(user.name)}</h2>
          </div>

          <div class="space-y-3">
            ${db.maintenanceTickets.length ? db.maintenanceTickets.map(tk => `
              <div class="bg-white rounded-3xl p-5 border border-slate-200/80 text-xs sm:text-sm space-y-2.5">
                <div class="flex items-center justify-between flex-wrap gap-2">
                  <div>
                    <span class="font-extrabold text-slate-900">${escapeHtml(tk.khu)} – Phòng ${escapeHtml(tk.phong)} – Giường ${escapeHtml(tk.giuong)}</span>
                    <span class="ml-2 px-2.5 py-0.5 rounded-full text-xs font-bold bg-slate-100 text-slate-700">${escapeHtml(tk.itemType)}</span>
                  </div>
                  <span class="px-3 py-1 rounded-full text-xs font-bold bg-indigo-100 text-indigo-800">${escapeHtml(tk.status)}</span>
                </div>
                <p class="text-slate-700">${escapeHtml(tk.description)} • Mức độ: <strong>${escapeHtml(tk.urgency)}</strong></p>
                ${tk.maintenanceNote ? `<p class="text-xs text-teal-800 bg-teal-50 px-3 py-2 rounded-xl">${escapeHtml(tk.maintenanceNote)}</p>` : ''}

                <div class="flex flex-wrap items-center gap-2 pt-1">
                  <input id="mnote-${tk.id}" type="text" value="${escapeHtml(tk.maintenanceNote || '')}" placeholder="Ghi chú sửa chữa" class="flex-1 min-w-[200px] px-3 py-2 rounded-xl border border-slate-300 text-xs" />
                  <button onclick="updateMaintenanceStatus('${tk.id}', 'Đang sửa')" class="px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold">
                    Đang sửa
                  </button>
                  <button onclick="updateMaintenanceStatus('${tk.id}', 'Đã sửa xong')" class="px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">
                    Đã sửa xong
                  </button>
                </div>
              </div>
            `).join('') : '<p class="text-xs text-slate-500">Chưa có phiếu sửa chữa nào.</p>'}
          </div>
        </div>
      `;
    }

    function markPorridgeReady(id) {
      const pr = db.porridgeRequests.find(p => p.id === id);
      if (!pr) return;
      pr.kitchenStatus = 'Đã hoàn tất';
      addAuditLog('Nhà ăn', `Hoàn tất suất cháo bữa ${pr.meal} (${pr.khu} – ${pr.phong})`, 'Bếp ăn');
      saveDatabase(db, true, true);
      showToast('Đã cập nhật trạng thái suất cháo!', 'success');
      renderApp();
    }

    function updateMaintenanceStatus(id, nextStatus) {
      const tk = db.maintenanceTickets.find(t => t.id === id);
      if (!tk) return;
      const noteInput = document.getElementById(`mnote-${id}`);
      if (noteInput) {
        tk.maintenanceNote = noteInput.value.trim();
      }
      tk.status = nextStatus;
      tk.updatedAt = getNowTimeStr();
      addAuditLog('Bảo trì', `Cập nhật phiếu ${tk.itemType} (${tk.khu} – ${tk.phong}) → "${nextStatus}"`, 'Cơ sở vật chất');
      saveDatabase(db, true, true);
      showToast(`Đã cập nhật trạng thái: ${nextStatus}`, 'success');
      renderApp();
    }

    /**
     * =========================================================================
     * 6. GIAO DIỆN BAN GIÁM HIỆU
     * =========================================================================
     */
    function renderManagementPortal(user) {
      const root = document.getElementById('app-root');
      const totalStudents = db.users.filter(u => u.group === 'student').length;
      const checkedCount = db.healthCheckins.length;
      const activeRepairs = db.maintenanceTickets.filter(t => t.status !== 'Đã sửa xong').length;
      const porridgeCount = db.porridgeRequests.length;
      const approvedCutsCount = db.mealCuts.filter(m => m.gvcnStatus === 'Đã xác nhận').length;

      root.innerHTML = `
        <div class="space-y-5">
          <div class="bg-white rounded-3xl p-5 border border-slate-200/80">
            <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-purple-50 text-purple-700">Ban Giám hiệu</span>
            <h2 class="text-xl font-extrabold text-slate-900 mt-1">Xin chào, ${escapeHtml(user.name)}</h2>
          </div>

          <div class="grid grid-cols-2 lg:grid-cols-4 gap-3.5">
            <div class="bg-white rounded-3xl p-4 border border-slate-200/80">
              <p class="text-xs text-slate-500 font-semibold">Check-in</p>
              <p class="text-2xl font-extrabold text-emerald-700 mt-1">${checkedCount}/${totalStudents}</p>
            </div>
            <div class="bg-white rounded-3xl p-4 border border-slate-200/80">
              <p class="text-xs text-slate-500 font-semibold">Suất cháo</p>
              <p class="text-2xl font-extrabold text-amber-700 mt-1">${porridgeCount}</p>
            </div>
            <div class="bg-white rounded-3xl p-4 border border-slate-200/80">
              <p class="text-xs text-slate-500 font-semibold">Đơn cắt cơm đã duyệt</p>
              <p class="text-2xl font-extrabold text-indigo-700 mt-1">${approvedCutsCount}</p>
            </div>
            <div class="bg-white rounded-3xl p-4 border border-slate-200/80">
              <p class="text-xs text-slate-500 font-semibold">Phiếu hỏng đang mở</p>
              <p class="text-2xl font-extrabold text-rose-700 mt-1">${activeRepairs}</p>
            </div>
          </div>

          <div class="bg-white rounded-3xl p-5 border border-slate-200/80 space-y-2.5">
            <h3 class="font-extrabold text-base text-slate-900">Tiến độ sửa chữa phòng ở</h3>
            ${db.maintenanceTickets.length ? db.maintenanceTickets.map(tk => `
              <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200/80 flex items-center justify-between gap-2 text-xs">
                <span><strong>${escapeHtml(tk.khu)} – Phòng ${escapeHtml(tk.phong)}</strong>: ${escapeHtml(tk.itemType)} (${escapeHtml(tk.urgency)})</span>
                <span class="font-bold text-indigo-700">${escapeHtml(tk.status)}</span>
              </div>
            `).join('') : '<p class="text-xs text-slate-500">Chưa có phiếu sửa chữa nào.</p>'}
          </div>
        </div>
      `;
    }

    /**
     * =========================================================================
     * 7. SAO LƯU TỰ ĐỘNG, KHÔI PHỤC BẢN CHỤP & NHẬT KÝ DỮ LIỆU
     * =========================================================================
     */
    function openBackupModal() {
      renderBackupModalContent();
      document.getElementById('backup-modal').classList.remove('hidden');
    }

    function closeBackupModal() {
      document.getElementById('backup-modal').classList.add('hidden');
    }

    function renderBackupModalContent() {
      const snapWrap = document.getElementById('snapshots-list');
      const logWrap = document.getElementById('audit-log-list');

      snapWrap.innerHTML = (db.snapshots || []).length ? db.snapshots.map(snap => `
        <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-3 text-xs">
          <div>
            <p class="font-bold text-slate-900">${escapeHtml(snap.label)}</p>
            <p class="text-slate-500">${escapeHtml(snap.createdAt)}</p>
          </div>
          <button onclick="restoreSnapshot('${snap.id}')" class="px-3 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold shrink-0">
            Khôi phục
          </button>
        </div>
      `).join('') : '<p class="text-xs text-slate-500">Chưa có bản sao lưu nào.</p>';

      logWrap.innerHTML = (db.auditLogs || []).length ? db.auditLogs.map(log => `
        <div class="p-2.5 rounded-xl bg-slate-50 border border-slate-200/70 text-xs flex items-start justify-between gap-2">
          <div>
            <span class="font-bold text-slate-800">${escapeHtml(log.actor)}:</span>
            <span class="text-slate-600">${escapeHtml(log.action)}</span>
          </div>
          <span class="text-[11px] text-slate-400 whitespace-nowrap">${escapeHtml(log.time)}</span>
        </div>
      `).join('') : '<p class="text-xs text-slate-500">Chưa có nhật ký nào.</p>';
    }

    function createManualSnapshot() {
      saveDatabase(db, true, true);
      addAuditLog('Hệ thống', 'Tạo bản sao lưu thủ công', 'Sao lưu');
      saveDatabase(db, false, true);
      renderBackupModalContent();
      showToast('Đã tạo bản sao lưu!', 'success');
    }

    function restoreSnapshot(snapId) {
      const target = (db.snapshots || []).find(s => s.id === snapId);
      if (!target || !target.data) {
        showToast('Không tìm thấy bản sao lưu.', 'error');
        return;
      }
      try {
        const restored = JSON.parse(target.data);
        const currentUserId = db.currentUserId;
        const oldSnapshots = db.snapshots;
        restored.currentUserId = currentUserId;
        restored.snapshots = oldSnapshots;
        restored.auditLogs = [
          {
            id: 'log_restore_' + Date.now(),
            time: getNowTimeStr(),
            actor: 'Khôi phục dữ liệu',
            action: `Khôi phục về bản sao lưu (${target.createdAt})`,
            category: 'An toàn dữ liệu'
          },
          ...(restored.auditLogs || [])
        ];
        db = restored;
        saveDatabase(db, false, true);
        renderBackupModalContent();
        renderApp();
        showToast('Đã khôi phục dữ liệu!', 'success');
      } catch (err) {
        showToast('Không thể khôi phục bản sao lưu này.', 'error');
      }
    }

    window.addEventListener('DOMContentLoaded', () => {
      renderApp();
    });
  </script>
</body>
</html>
