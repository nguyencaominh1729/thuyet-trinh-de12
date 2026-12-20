# Đề 12 · Hệ Quản Trị CSDL Quản Lý Quán Cà Phê (Three.js Interactive Deck)

Web thuyết trình tương tác 3D bằng **Three.js + Vite** cho bài tập lớn môn **Cơ sở dữ liệu (FIT1203)** — Trường Đại học Thăng Long, **Nhóm 4 – Lớp TA3801**:

- **Nguyễn Cao Minh** (`A52337`) — Phân tích, Thiết kế ERD/EER, 3NF & Đại số quan hệ
- **Lê Ngân Hà** (`A52695`) — Cài đặt CSDL, Dữ liệu mẫu (172 dòng), View & 10 Truy vấn SQL
- **Nguyễn Thế Anh** (`A53806`) — Trigger trừ kho, 2 Stored Procedure & Giao dịch ACID

## Tính năng nổi bật
- **14 slide tương tác** đầy đủ dữ liệu thật từ `De12_QuanLyQuanCaPhe.sql` và 21 ảnh chụp đối chiếu SSMS/ERD/EER.
- **Tương tác 3D trực tiếp** (kéo chuột xoay, cuộn thu phóng, nhấp đúp đặt lại góc nhìn) ngay cả khi đang mở khung nội dung.
- **Sơ đồ 8 bảng 3D** (Slide 04) & **Mô hình EER 3D biến hình trực tiếp EER ↔ PP1 ↔ PP2** (Slide 05).
- **Mô phỏng trực tiếp** 10 câu truy vấn SQL, Trigger trừ kho (`Case 1` / `Case 2`), `sp_DoUongBanChay`, `sp_ThanhToan`, và giao dịch ACID (`ROLLBACK` vs `COMMIT`).
- **36 tệp font tiếng Việt WOFF2 đóng gói sẵn** (`Be Vietnam Pro`, `Playfair Display`, `Roboto Mono`) — hiển thị mượt mà cả trên GitHub Pages lẫn khi trình chiếu offline.

## Phím tắt khi thuyết trình
- `←` / `→` hoặc `Space`: chuyển slide
- `G` (hoặc bấm số trang góc dưới phải): mở Mục lục 14 slide
- `N`: bật/tắt Ghi chú thuyết trình
- `T`: đổi giao diện Nền sáng / Nền tối
- `3`: bật/tắt chế độ xem 3D toàn màn hình
- `F`: toàn màn hình

## Chạy cục bộ
```bash
npm install
npm run dev
```
Hoặc mở nhanh bản đóng gói trên Windows bằng cách nhấp đúp `MO_THUYET_TRINH.bat`.
