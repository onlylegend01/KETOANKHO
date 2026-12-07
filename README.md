# 📦 KETOANKHO — Nền Tảng SaaS Tự Động Hóa Kế Toán Kho, Hóa Đơn Điện Tử & Trợ Lý AI

![Status](https://img.shields.io/badge/Status-Production%20Live-10b981?style=flat-square)
![Frontend](https://img.shields.io/badge/Frontend-React%2019%20%7C%20Vite%208%20%7C%20Tailwind%204-0284c7?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-Python%203.12%20%7C%20FastAPI%20%7C%20Pandas-0f766e?style=flat-square)
![Database](https://img.shields.io/badge/Database-Supabase%20PostgreSQL%20%28RLS%29-3ecf8e?style=flat-square)
![AI](https://img.shields.io/badge/AI%20Copilot-Google%20Gemini%20Function%20Calling-6366f1?style=flat-square)
![Security](https://img.shields.io/badge/Auth-Firebase%20RS256%20%2B%20Multi--Tenant%20RBAC-f59e0b?style=flat-square)
![Tests](https://img.shields.io/badge/Unit%20Tests-58%20Passing-22c55e?style=flat-square)

> **KETOANKHO** là hệ thống SaaS đa doanh nghiệp (Multi-Tenant ERP) tự động hóa toàn diện quy trình kế toán kho & kiểm soát hóa đơn điện tử chuẩn **Thông tư 78** — giúp kế toán loại bỏ hoàn toàn khâu nhập liệu thủ công, đối soát công nợ/tồn kho thời gian thực, phát hiện hóa đơn bất thường và tương tác trực tiếp với **Trợ lý AI Kế Toán** trên dữ liệu thật.
>
> *Lưu ý dành cho Nhà tuyển dụng: Kho lưu trữ công khai này chỉ chứa tài liệu giới thiệu kiến trúc & tính năng. Toàn bộ mã nguồn sản phẩm thực tế được quản lý riêng tư do hệ thống đang vận hành Production cho doanh nghiệp.*

---

## 🌐 Trải Nghiệm Trực Tiếp (Live Production & Interactive Demo)

- 🚀 **Website Production:** **https://ketoan-frontend.vercel.app/**
  - Hỗ trợ **Chế độ Xem Demo Tương Tác 1-Click** ngay tại màn hình đăng nhập (**không cần tạo tài khoản**) với đầy đủ 7 phân hệ, biểu đồ ECharts, bảng AG Grid Master-Detail và công nợ tương tác.
- 🎥 **Video Demo Hoạt Động Thực Tế:** [Xem Video trên Google Drive](https://drive.google.com/file/d/1gtgtBqp2QuZVYM-Amzf80rafm0kWDiHW/view?usp=sharing)

---

## 🏗️ Kiến Trúc Hệ Thống (System Architecture)

```mermaid
flowchart LR
    subgraph Client["Frontend (Vercel — React 19 + Vite 8 + Tailwind 4)"]
        UI["AG Grid Master-Detail & Apache ECharts"]
        AI_UI["Accounting AI Copilot Drawer"]
        Demo["Interactive Client-Side Demo"]
    end

    subgraph Auth["Identity & Security"]
        FB["Firebase Auth (RS256 JWT)"]
    end

    subgraph Server["Backend API (Render — FastAPI + Python 3.12)"]
        GW["RBAC + Rate Limiter + IP Security"]
        ETL["Invoice ETL Engine (XML / ZIP-HTML / PDF)"]
        INV["Inventory Weighted-Avg & Audit Engine"]
        AI_ENG["Gemini Function-Calling Orchestrator"]
    end

    subgraph Data["Data & Cloud Services"]
        PG[("Supabase PostgreSQL\n(RLS + SQL Views)")]
        ST[("Supabase Storage\n(Original Invoices)")]
        BR["Brevo Transactional Email"]
        GH["GitHub Actions\n(Weekly AES-256 Backup)"]
        UR["UptimeRobot 24/7 Keep-Alive"]
    end

    Client -->|"RS256 Bearer Token"| GW
    Client <--> FB
    GW --> ETL & INV & AI_ENG
    ETL --> PG & ST
    INV --> PG
    AI_ENG -->|"6 Read-Only SQL Tools"| PG
    GW -->|"Security Alerts & Approvals"| BR
    GH -->|"AES-256 Encrypted ZIP"| PG & BR
    UR -->|"/health Keep-Alive"| Server
```

---

## 🚀 Toàn Bộ Tính Năng Đang Vận Hành (Production Features)

### 1. 🤖 Trợ Lý AI Kế Toán Độc Lập (Gemini Function Calling)
- **Kiến trúc Tool-Use chỉ đọc (100% không bịa số, không tự ý sửa DB):** AI gọi trực tiếp **6 công cụ truy vấn SQL thời gian thực** cô lập nghiêm ngặt theo `workspace_id` của người dùng đang đăng nhập:
  1. Tổng hợp Nhập kho / Xuất kho & Top hóa đơn theo kỳ.
  2. Tồn kho bình quân gia quyền & tự phát hiện toàn bộ **mặt hàng bị âm kho**.
  3. Tổng quan Công nợ Phải thu / Phải trả & danh sách hóa đơn quá hạn chi tiết.
  4. Rà soát bất thường (lệch tiền, hóa đơn điều chỉnh/thay thế, chiết khấu, chi phí ăn tiệc/hoa tươi).
  5. Thống kê mặt hàng chưa gắn mã để nhắc chạy Cấp mã tự động.
  6. Tìm kiếm nhanh hóa đơn theo đối tác, số HĐ hoặc tháng/năm.
- **Tác vụ tự động hóa 1 chạm:** Tóm tắt chốt sổ cuối kỳ, kiểm tra âm kho & sai sót, liệt kê khách nợ quá hạn và **soạn sẵn tin nhắn Zalo / Email nhắc công nợ** theo đúng số hóa đơn & tổng tiền thật.
- Hiển thị minh bạch các nguồn dữ liệu SQL mà AI vừa tra cứu, kèm Rate Limit bảo vệ hạn mức API.

### 2. 📄 Động Cơ Bóc Tách Hóa Đơn Đa Định Dạng (Chuẩn Thông Tư 78)
- **Upload Hàng Loạt (Batch Upload):** Tải cùng lúc hàng trăm file **XML, PDF** và file nén **ZIP** (tự động giải nén an toàn chống *Zip Slip* và đọc cấu trúc XML/HTML ẩn bên trong).
- **Bảo toàn 100% số liệu nguyên bản:** Trích xuất trực tiếp `Tổng tiền chưa thuế`, `Số lượng`, `Đơn giá` và cột `Thành tiền chưa có thuế GTGT` (`<ThTien>`) — **không tự nhân đè hay làm tròn sai lệch**.
- **Xử lý chuẩn các nghiệp vụ hóa đơn đặc biệt của Việt Nam:**
  - **Hóa đơn Điều chỉnh giảm (giá trị âm):** Tự giữ đúng dấu âm từ XML (`TChat = 4`) / HTML / PDF và đối chiếu chéo tổng chi tiết.
  - **Hóa đơn Điều chỉnh thông tin (0đ, không có dòng hàng) & Hóa đơn Thay thế:** Tự trích xuất số hóa đơn gốc bị điều chỉnh (vd: *Điều chỉnh cho HĐ 22033 ngày 16/11/2026*), tự đánh dấu đã thanh toán để không nhảy vào công nợ và gắn banner cảnh báo cố định trên bảng.
  - **Chiết khấu thương mại (`TChat = 3`):** Tự loại dòng chiết khấu khỏi tồn kho hàng hóa, giữ nguyên `Tổng tiền chưa thuế` sau chiết khấu và thông báo chi tiết trên giao diện.
  - **MST chi nhánh 13 số (`-001`) & Tên công ty nhiều dòng:** Tự động phân luồng Nhập kho / Xuất kho theo MST và cắt gọn an toàn các chuỗi siêu dài vượt giới hạn `VARCHAR`.
- **Chống trùng lặp tuyệt đối (Deduplication):** Kiểm tra duy nhất theo `(Số HĐ + Ký hiệu + MST + Workspace)` trên các chứng từ đang hoạt động.

### 3. 🧠 Cấp Mã Hàng Tự Động 3 Lớp (3-Layer Smart Item Code Assignment)
- Quét toàn bộ mặt hàng chưa có mã trong kho, tự nhận diện tiền tố mã đang dùng (vd: `MH`, `HH`) và đối chiếu với từ điển nội bộ qua **3 tầng thuật toán**:
  1. **Tầng 1 — Trích xuất Mã Model kỹ thuật:** Tự nhận diện mã model chuyên dụng (`EMDK-120`, `F-60MZ2-S`, `CAT.6`...), loại trừ thông minh các thông số chung (`36W`, `220V`, `1m2`, `16A`) để tránh gộp nhầm.
  2. **Tầng 2 — Token Set Similarity:** So sánh tập từ không phụ thuộc thứ tự từ.
  3. **Tầng 3 — SequenceMatcher:** Đo độ tương đồng chuỗi chi tiết.
- **Phân luồng thông minh theo ngưỡng 50%:**
  - `< 50%` (mặt hàng mới): Tự động cấp mã tăng dần hàng loạt (`MH141`, `MH142`...) có checkbox chọn từng dòng.
  - `≥ 50%` (nghi trùng): Giữ lại cho kế toán duyệt tay với nút **`Dùng mã gợi ý`** hoặc nút **`+ Cấp mã mới (MHxxx)`** tự tính mã kế tiếp.
- Đồng bộ tức thì cả bảng `tu_dien` lẫn toàn bộ `chi_tiet_hoa_don` cũ trong kho.

### 4. 📊 7 Phân Hệ Quản Trị Kho, Công Nợ & Kiểm Soát Chứng Từ
1. **Tổng quan (Overview Dashboard):** KPI Cards + 4 biểu đồ **Apache ECharts** tương tác (So sánh tháng, Cơ cấu tỷ trọng, Top đối tác, Xu hướng cả năm).
2. **Nhập kho & Xuất kho (AG Grid Master-Detail):** Xổ chi tiết từng mặt hàng, sửa mã hàng trực tiếp đồng bộ từ điển, giữ vị trí cuộn (*Scroll Retention*), gắn nhãn `[⚠️ Điều chỉnh]` & `[🏷️ Chiết khấu TM]`, mở thẳng chứng từ gốc trên Supabase Storage.
3. **Thẻ kho (Perpetual Inventory):** Theo dõi biến động nhập/xuất chi tiết theo từng mã hàng và thời gian thực.
4. **Tồn kho Bình quân Gia quyền:** Tự động tính tồn đầu kỳ, nhập/xuất trong kỳ, đơn giá bình quân và tồn cuối kỳ; **Xuất Excel 1-Click** định dạng chuẩn kế toán MISA.
5. **Công nợ 2 lớp VAT (Phải thu / Phải trả):** Gom nhóm theo đối tác, tính tự động tiền thuế VAT, số ngày nợ quá hạn và đánh dấu thanh toán 1 chạm.
6. **Tab Đối chiếu Chứng từ (Cho cả Kế toán & Super Admin):**
   - Tự động quét phát hiện **Hóa đơn lệch tiền**, **Hóa đơn Điều chỉnh / Thay thế**, **Chiết khấu thương mại**, và **Hóa đơn nghi chi phí ngoài kho** (nhà hàng, ăn tiệc, tiếp khách, lẵng hoa, quà tặng, khách sạn, xăng dầu, điện nước...).
   - Trang bị nút **`Xem gốc`**, nút **`↗ Tới kỳ này`** nhảy thẳng về đúng Tháng/Năm cần xử lý và nút **`✓ Đã đối chiếu`** xác nhận hợp lệ.
7. **Thùng rác Xóa mềm 30 ngày (Soft Delete):**
   - Xóa hóa đơn chỉ ẩn khỏi sổ kho/công nợ và lưu an toàn trong **Thùng rác 30 ngày** (giữ nguyên chi tiết hàng hóa, mã hàng và file gốc).
   - Khôi phục 1 chạm nếu xóa nhầm; tự động dọn vĩnh viễn sau 30 ngày để tiết kiệm dung lượng.

### 5. 🔐 Bảo Mật Tiêu Chuẩn Doanh Nghiệp, Multi-Tenant SaaS & Vận Hành 24/7
- **Kiến trúc Multi-Tenant & RBAC 3 vai trò:** Cô lập dữ liệu hoàn toàn giữa các doanh nghiệp thuê kho (`workspaces`), phân quyền chi tiết `Quản trị (admin)` / `Kế toán (ke_toan)` / `Chỉ xem (chi_xem)` kèm nhật ký thao tác (`audit_logs`).
- **Xác thực Firebase RS256 JWT & Khóa tức thì:** Backend tự xác minh chữ ký RS256 của Google và kiểm tra trạng thái tài khoản trực tiếp trên DB — khi Admin khóa tài khoản, phiên đăng nhập bị thu hồi ngay lập tức.
- **Chính sách mật khẩu chuẩn ngân hàng & Rate Limit:** Mật khẩu tối thiểu 10 ký tự (chữ hoa, thường, số, ký tự đặc biệt); quy trình yêu cầu đổi mật khẩu qua Super Admin xác minh; giới hạn tần suất (Sliding-Window Rate Limit) chống spam/brute-force.
- **Cảnh báo IP đăng nhập lạ qua Gmail (Brevo):**
  - Tự động phát hiện IP mới chưa được xác nhận, tra cứu **Thành phố & Nhà mạng (ISP)** và gửi cảnh báo ngay về Gmail Admin.
  - Quản lý trong tab **Nhật ký đăng nhập** với nút **`✓ Tin cậy`** thủ công, tách biệt lượt **`Khách xem Demo`** và tự động làm sạch nhật ký lúc **09:00 sáng** hằng ngày (vẫn giữ vĩnh viễn danh sách IP tin cậy).
- **Trang Quản trị Super Admin toàn diện:** Duyệt tài khoản, cấp/khóa kho, đối chiếu chứng từ đa kho (kèm SQL Views `security_invoker = true`), và **Chốt sổ / Dọn dẹp năm cũ** bảo vệ bằng mã PIN bí mật.
- **Sao lưu tự động có mật khẩu AES-256 (GitHub Actions):** Hằng tuần lúc 02:00 sáng Chủ Nhật tự động xuất 6 bảng CSDL cốt lõi, nén `.zip` mã hóa **AES-256**, gửi đính kèm về Gmail Admin và lưu dự phòng trên GitHub Artifacts 30 ngày.
- **Vận hành 24/7 & Trải nghiệm hiện đại:** Endpoint `/health` kết nối **UptimeRobot** giữ ấm liên tục cả Render và Supabase; giao diện SaaS mượt mà với Framer Motion, Sonner Toast và hiệu ứng 4 mùa tự động có nút bật/tắt 1 chạm.

---

## 💻 Công Nghệ Sử Dụng (Tech Stack)

| Tầng hệ thống | Công nghệ & Công cụ | Vai trò chính |
|---|---|---|
| **Frontend** | React 19, Vite 8, Tailwind CSS 4, Framer Motion, Sonner, Lucide Icons | Giao diện SaaS hiện đại, Lazy Loading tối ưu tốc độ tải |
| **Data & Charts** | AG Grid Community, Apache ECharts | Bảng dữ liệu Master-Detail hiệu năng cao & biểu đồ 360° |
| **Backend API** | Python 3.12, FastAPI, Uvicorn, Pydantic v2, HTTPX | Kiến trúc phân tầng Router → Service, nén GZip, Rate Limit |
| **Data & ETL** | Pandas, OpenPyXL, pdfplumber, BeautifulSoup4 (`lxml`), `xml.etree` | Bóc tách hóa đơn XML/ZIP/PDF, tính bình quân gia quyền & xuất Excel |
| **AI Copilot** | Google Gemini API (`gemini-2.5-flash` / `2.0-flash`) | Function Calling trên 6 công cụ SQL chỉ đọc theo từng kho |
| **Database & Storage** | Supabase PostgreSQL (`SQLAlchemy` + `pg8000`), Supabase Storage | Dữ liệu quan hệ có RLS, SQL Views `security_invoker`, lưu file chứng từ gốc |
| **Auth & Email** | Firebase Authentication (RS256 JWT), Brevo Transactional API | Xác thực đa tầng, thông báo duyệt tài khoản, cảnh báo IP lạ & gửi backup |
| **DevOps & Quality** | Vercel, Render, GitHub Actions, UptimeRobot, `unittest`, ESLint | CI/CD tự động, sao lưu mã hóa AES-256 hằng tuần, 58 unit test tự động |

---

## 🏆 Điểm Nhấn Kỹ Thuật (Engineering Highlights)

- **Kiến trúc Modular sạch sẽ:** Toàn bộ mã nguồn Backend & Frontend được chia tách rõ theo trách nhiệm (`routers/`, `services/`, `extractors/`, `components/`, `hooks/`), tuân thủ nghiêm ngặt giới hạn kích thước file (`< 500` dòng/file) giúp dễ bảo trì và mở rộng.
- **Kiểm thử tự động (58 Unit Tests):** Bao phủ các nghiệp vụ trọng yếu: xác thực JWT RS256, bóc tách hóa đơn điều chỉnh/chiết khấu/nguyên bản `Thành tiền`, thuật toán cấp mã 3 lớp, tính công nợ VAT, tồn kho bình quân, xóa mềm Thùng rác 30 ngày, nhận diện chi phí ngoài kho, bảo mật IP đăng nhập và vòng gọi công cụ AI Copilot.
- **Tối ưu hiệu năng & chi phí vận hành 0đ ban đầu:** In-memory TTL Cache 60s tự xóa cache theo `workspace_id`, GZip nén JSON 75–85%, Lazy Load từng phân hệ Frontend, và cơ chế tự dọn nhật ký/thùng rác không phụ thuộc dịch vụ cron trả phí.

---

## 👨‍💻 Tác Giả & Liên Hệ

- **Phát triển bởi:** **Trương Duy Thoại**
- **GitHub:** [@onlylegend01](https://github.com/onlylegend01)
- **Live System:** https://ketoan-frontend.vercel.app/
