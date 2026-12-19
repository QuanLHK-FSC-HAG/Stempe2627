# STEMPETITION FPT School Hậu Giang

Trang công khai **chỉ-đọc** của cuộc thi STEMPETITION 2026–2027 tại
FPT School Hậu Giang, gồm 3 hành tinh quay quanh STEMPETITION (Agenda, Checklist,
Quản lý cuộc thi) và tab Thống kê:

- **Agenda** Vòng sơ loại Thứ Bảy 19/12/2026: Phòng 106 Công nghệ kỹ thuật
  (13 đội, 08:00–11:30), Phòng 107 Nghiên cứu khoa học (5 đội, 08:00–09:15).
- **Checklist** tổ chức chụp tĩnh 48 việc, cập nhật 19/12/2026, nguyên trạng
  gồm PIC, deadline, ghi chú và trạng thái, chuyển được giữa hai vòng:
  - **Vòng sơ loại 22 việc (16/22 việc xong)**: sau buổi thi sáng 19/12/2026,
    Điều phối chung, set up Phòng 106/107, họp Ban giám khảo, điều phối đội
    thi, kỹ thuật trình bày và thư ký tổng hợp điểm đã Xong; Công bố kết quả
    Đang làm (deadline 22/12), gửi form feedback Chưa làm, thủ tục thanh
    toán, mail chúc mừng đội vào Chung kết, thư cảm ơn và truyền thông kết
    quả Đang làm.
  - **Chung kết cấp trường Thứ Bảy 16/01/2027: 26 việc** chuẩn bị sớm từ
    22/12/2026, rút kinh nghiệm Vòng sơ loại: 22–23/12/2026 khởi động kế
    hoạch + mời BGK ngoài trường, mượn phòng/thiết bị, bánh nước (QuanLHK
    lead, DangPH tiếp nhận), thiết kế/in ấn; 06/01/2027 chốt agenda,
    08/01/2027 hạn video ý tưởng dưới 3 phút, 13/01/2027 hạn PPT/báo cáo và
    in ấn xong, 15/01/2027 set up + chạy thử kỹ thuật. Các mốc ghi "Mục
    tiêu" là kế hoạch đề xuất; phòng thi và giờ thi chi tiết chờ BTC chốt.
- **Thống kê**: biểu đồ cột ngang Xong / Đang làm / Chưa làm theo giáo viên
  Tổ Khoa học tự nhiên, chuyển phạm vi Vòng sơ loại / Chung kết / Cả hai
  vòng (không tính cô Mai, bỏ HuyenNTK, "TỔNG LỰC" ghi cho Tổ KHTN).
- **Quản lý cuộc thi**: kế hoạch, ban tổ chức, 18 đội thi kèm báo cáo/slide
  mở tab mới, ban giám khảo và tiêu chí chấm; link Google Sheet/Drive gốc
  giữ nguyên.

Bản này không có chức năng sửa/lưu dữ liệu. Việc sửa checklist và lưu dữ
liệu thật chỉ thực hiện trong không gian Muse; khi cần cập nhật bản công
khai, chụp tĩnh lại checklist rồi xuất bản tĩnh mới và commit một lượt.

## Deploy Vercel

- Domain: https://stempe2627.vercel.app/
- Import repo này lên Vercel, Framework Preset: Other.
- Build Command và Output Directory: để trống.
- Trang là một file `index.html` tự chứa (ảnh nhận diện chính thức và favicon
  logo STEMPETITION đã nhúng sẵn, cờ chỉ-đọc bật sẵn).
- Title và ảnh đại diện khi gửi link: "STEMPETITION FPT School Hậu Giang",
  `og:image` cố định tại
  `https://stempe2627.vercel.app/assets/og-stempetition.jpg`.

Designed by QuanLHK with AI
