# Quy chuẩn Xuất HTML Demo Layout (`demo-layout.html`)

Dùng tài liệu này ở **Giai đoạn 3** để ghép các assets & elements vừa tạo vào một file HTML, giúp user duyệt hình thật và bố cục trước khi xuất bản Final.

---

## 1. Nguyên tắc Cốt lõi của HTML Demo Layout
- **Độc lập, mở ngay được:** Chỉ dùng 1 file HTML (CSS + SVG inline) đặt cùng thư mục với các file ảnh (có thể nhúng Google Fonts tiếng Việt như `Playfair Display`, `Montserrat`, `Be Vietnam Pro`, `Charm`/`Dancing Script` cho chữ thông tin; luôn kèm font dự phòng ở mục 6 của [tool-compat.md](tool-compat.md) để đúng dấu khi không có mạng). Không cần build step hay backend.
- **Đa phương án (2–3 Tabs):** Luôn tạo **2–3 tab phương án bố cục** khác nhau trong cùng file (ví dụ: *Option A: Đại Cảnh Đường Chéo*, *Option B: Phá Khung 3D Pop-Out*, *Option C: POV Phối Cảnh Cực Đại*) để user bấm chuyển so sánh ngay.
- **Đúng Tỷ lệ Khung hình:** Khung preview (`.canvas`) phải giữ chính xác `aspect-ratio` đã chốt (`4 / 5`, `1 / 1`, `9 / 16`, `16 / 9`; Ảnh bìa `1640 / 924`).

---

## 2. Các Thành phần Bắt buộc trên Mỗi Phương án Layout
1. **Lớp Nền & Color Palette:** Dùng ảnh hậu cảnh đã tạo. Nếu chưa có ảnh, áp dụng đúng dải màu HEX (`Background`, `Primary`, `Accent`) từ **Creative Blueprint** (dùng CSS radial/linear gradient để mô phỏng ánh sáng & chiều sâu).
2. **Đường Safe Zone 8%:** Khung viền đứt nét (`border: 1.5px dashed rgba(255,255,255,0.28)`) cách mép 8% kèm nhãn nhỏ `SAFE ZONE 8%` để user thấy chữ và logo nằm gọn trong vùng an toàn.
3. **Nhân vật, Elements & Hướng Chuyển động:**
   - Đặt assets thật và assets vừa tạo vào đúng vị trí. Chỉ dùng khối SVG dưới đây cho phần **chưa có hình**, và ghi nhãn rõ là khối thay chỗ.
   - Xếp lớp theo Bảng Tầng và luật chồng lớp trong [depth-guide.md](depth-guide.md), dùng cấu trúc của [depth-template.html](depth-template.html).
   - Vẽ các khối/hình bóng (silhouette) hoặc hộp đánh dấu rõ vị trí từng tầng (ví dụ: `[TIÊU PHONG — Hàng Long Chưởng]`, `[RỒNG VÀNG THỦY MẶC]`, `[ĐOÀN DỰ — Lục Mạch Thần Kiếm]`, `[ĐẠI CẢNH THÀNH CỔ]`).
   - Với khối thay chỗ, thêm **mũi tên chuyển động (SVG motion arrows / diagonal slash lines)** thể hiện rõ hướng lao của nhân vật, hướng bay của rồng/kiếm khí và góc máy (POV / Low-angle / Diagonal).
4. **Typography & Thứ bậc Chữ thật:**
   - Headline là khối chữ đã thiết kế theo [typography-guide.md](typography-guide.md), không phải chữ gõ màu trơn. Mỗi phương án thử một kiểu headline khác nhau.
   - Hiển thị **đúng câu chữ thật** user đã chốt (`NPH`, `Tên game`, `Headline`, `Sub-text`, `CTA`), đúng vị trí neo (ví dụ góc trên-trái, dưới-trái, hay dải băng chéo), với font pairing & màu sắc tương ứng để kiểm tra độ tương phản và tránh đè lên mặt nhân vật.
5. **Thanh Tóm tắt Blueprint bên cạnh (Side Panel):**
   - Hiển thị gọn: *Assets & Action*, *Elements & VFX*, *Typography*, *Color Swatches (HEX)* của phương án đang xem.

---

## 3. Lưu ý Kỹ thuật
- Nếu user có gửi **assets thật** (logo PNG, nhân vật PNG), có thể nhúng trực tiếp đường dẫn tương đối của asset vào thẻ `<img>` trong HTML Demo để user thấy luôn vị trí ghép thật!
- Sau khi xuất file `demo-layout.html` vào workspace, nhắc user mở xem (hoặc tự chụp preview nếu agent có công cụ trình duyệt và user muốn xem ngay trong khung chat).
