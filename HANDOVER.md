# HANDOVER - VĂN PHÒNG MetaDNAG-TN-01 - AI NÀO CŨNG TIẾP TỤC ĐƯỢC

## 1. Dự án là gì
- Tên: VĂN PHÒNG MetaDNAG-TN-01
- Nhóm duy nhất hiện tại: DNAG-TN Gừng viên
- Sản phẩm: Gừng viên mật ong, Gừng viên chanh muối
- Biến thể: 200g / 500g / 1kg, Combo, Sỉ / Lẻ
- Repo GitHub: MINH-HUNG (Private), thư mục van-phong-MetaDNAG-TN-01-fullcode/

## 2. Nguyên tắc bắt buộc - KHÔNG ĐƯỢC ĐỔI
- 1 Dashboard 4 tầng: Tầng 1 Lõi & Dữ liệu, Tầng 2 Điều phối, Tầng 3 Kiểm duyệt, Tầng 4 Đa kênh 2 chiều
- Luồng: Workflow -> Kiểm soát 90% -> Điều hành phê duyệt cuối -> mới gửi ra ngoài
- Đơn giá trong Phòng Kinh doanh là nguồn duy nhất. AI không tự đổi giá.
- Không tạo đơn khi thiếu SĐT + Địa chỉ + Xác nhận mua
- API lỗi thì ghi lỗi, không báo đã xong
- Nhật ký không xóa được
- Chế độ Chạy thử trước, Chạy thật sau, cần xác nhận 2 lần khi đổi sang Chạy thật
- .env, Token, API key, SĐT khách, dữ liệu khách KHÔNG đưa lên GitHub

## 3. Cấu trúc code hiện tại
- index.html: giao diện Dashboard 4 tầng
- app.js: toàn bộ logic - tạo việc, kiểm soát, duyệt, tạo đơn, giá, nhật ký, trợ lý chat
- style.css: giao diện, màu chính #0C572C
- config/platforms.json: Fanpage, Facebook cá nhân, Zalo OA, TikTok, Shopee, Website, Gmail
- config/products.json: (trong bản fullcode, giá nằm trong app.js)
- docs/: hướng dẫn + quy trình

## 4. Đã làm xong (Bảng 01 - Chạy thử)
- Dashboard 4 tầng chạy được bằng file index.html, không cần server
- Tạo việc, Kiểm soát 90%, Duyệt cuối
- Đơn giá sửa 1 chỗ, đơn hàng lấy theo
- Chặn tạo đơn thiếu thông tin
- Phản hồi từ kênh, đưa vào Kho tri thức
- Nhật ký, Xuất dữ liệu, Trợ lý chat, Công tắc Chạy thử

## 5. Chưa làm - AI tiếp theo làm tiếp
- Bảng 02: Backend + Database (lưu lâu dài, nhiều người cùng vào)
- Kết nối thật: Fanpage, Zalo OA, TikTok, Shopee - cần Token chính chủ của chủ doanh nghiệp, AI không tự lấy Token
- Đăng nhập / Phân quyền theo Phòng
- Multi nhóm: khi chủ yêu cầu mới làm, hiện tại chỉ 1 nhóm Gừng viên. Khi làm Multi, mỗi nhóm phải có Token riêng, giá riêng, duyệt riêng, chặn đăng chéo
- Multi nền tảng mở rộng: Lazada, Amazon - để trong mục Mở rộng, chưa bật

## 6. Cách AI tiếp theo tiếp tục
1. Đọc file này trước, không hỏi lại chủ những gì đã có ở trên
2. Đọc README.md + docs/ + index.html + app.js
3. Hỏi chủ 1 câu duy nhất: "Làm tiếp phần nào trong mục 5?"
4. Khi sửa, giữ nguyên nguyên tắc mục 2, không đổi tên VĂN PHÒNG MetaDNAG-TN-01
5. Sau khi sửa, đóng ZIP mới, ghi rõ đã sửa gì, chưa sửa gì, không nói đã xong phần chưa làm
6. Không đưa Token / SĐT khách vào code, không đẩy .env lên GitHub

## 7. Cách chủ kiểm tra
- Mở index.html
- Tạo 1 việc -> Kiểm soát 90% -> Duyệt cuối -> kiểm tra Nhật ký có ghi
- Tạo 1 đơn thiếu SĐT -> phải bị chặn
- Đổi giá ở Tầng 1 -> tạo đơn mới phải lấy giá mới
