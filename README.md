# ShoeStore Online

Website thương mại điện tử bán giày thể thao (bản demo Frontend).
Đồ án môn **Quản lý dự án Công nghệ thông tin** – Nhóm 5, Khoa CNTT, Trường ĐH Sư phạm TP.HCM (mã lớp học phần 2611COMP130501).

## Tính năng (theo 08 Use Case trong SRS)

| UC | Chức năng | Trong bản demo |
|----|-----------|----------------|
| UC-01, UC-02 | Đăng ký, đăng nhập, phân quyền | Giả lập bằng ô chọn vai trò (Khách / Khách hàng / Quản trị viên) |
| UC-03 | Lọc và tìm giày (size 36–45, màu, giá, thương hiệu), sắp xếp, phân trang | Có |
| UC-04 | Quản lý giỏ hàng, kiểm tra tồn kho | Có |
| UC-05 | Đặt hàng COD hoặc PayOS (QR, hết hạn 15 phút, Webhook idempotent) | Giả lập |
| UC-06 | Quản lý giày (ẩn/bán lại, không xóa cứng) | Có |
| UC-07 | Xem và duyệt đơn hàng, tách trạng thái đơn và thanh toán | Có |
| UC-08 | Giữ/trừ kho nguyên tử, hoàn kho đúng một lần | Có |

## Cách chạy

Không cần cài đặt. Mở file `index.html` bằng trình duyệt, hoặc bật GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root).

## Công nghệ

Bản demo: HTML, CSS, JavaScript thuần, dữ liệu lưu trong bộ nhớ (tải lại trang sẽ mất).

Công nghệ dự kiến cho hệ thống đầy đủ theo báo cáo: ReactJS + Bootstrap 5, Node.js + Express.js, MySQL 8 + Sequelize, PayOS, Nginx + PM2 trên Linux VPS.

## Thành viên Nhóm 5

Dương Thành Nhân, Phạm Nguyễn Trường Huy, Trần Minh Quân, Lê Viết Thành Thái, Nguyễn Thị Bích Hằng, Trần Thị Mỹ Dung.

Giảng viên hướng dẫn: ThS. Nguyễn Văn Tuấn.
