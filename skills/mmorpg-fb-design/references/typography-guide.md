# Hướng dẫn Typography — Headline là Tranh, không phải Chữ gõ

Đọc ở Giai đoạn 2 và 3. Người lướt Facebook nhìn headline như một phần của tranh. Chữ gõ phẳng đặt lên tranh game sẽ lạc chất liệu, dù font đẹp và đúng dấu. Vì vậy chia chữ thành hai loại:

| Loại | Gồm | Cách làm |
| :--- | :--- | :--- |
| **Chữ trình diễn** | Headline, con số lớn, tên chiêu/sự kiện | Khối chữ được thiết kế riêng (mục 2–4) |
| **Chữ thông tin** | Sub-text, CTA, giờ, mã code, điều kiện | Chữ HTML thật, dễ đọc và dễ sửa, có họ hàng với headline (mục 2) |

Logo thật của user luôn giữ nguyên file, không vẽ lại.

## 1. Chọn Kiểu chữ
Xét theo thứ tự: **chất liệu logo → concept → loại ấn phẩm**. Headline phải trông cùng thế giới với logo nhưng không nhái logo.

| Kiểu | Hợp với | Hình chữ & chất liệu | Font khi dựng bằng mẫu |
| :--- | :--- | :--- | :--- |
| **Đao bút** | Kiếm hiệp, hoài niệm, nhân vật tung chiêu | Nét cọ nặng, đầu nét sắc như lưỡi đao, vàng cũ hoặc mực | Bangers, Protest Revolution |
| **Khối chiến** | Mở máy chủ, đua top, công thành | Nét dày, vát cạnh, vàng/thép, viền tối | Anton, Bangers |
| **Cổ trang** | Tiên hiệp, môn phái mới, thời trang | Có chân, thanh đậm rõ, ánh kim hoặc ngọc | Alegreya SC 900, Playfair Display 900 |
| **Thông tin nhanh** | Giftcode, mẹo chơi, bảo trì | Sans đậm, khung thẻ, màu phẳng có chủ đích | Be Vietnam Pro 900, Paytone One |

Các font trên có đủ dấu tiếng Việt trên Google Fonts. Tránh Cinzel, Bebas Neue, Metal Mania, Kaushan Script vì thiếu dấu tiếng Việt. Tránh nét mảnh như Water Brush, Smooch vì khó đọc trên điện thoại.

## 2. Bố cục Khối chữ
- **Ngắt dòng theo nghĩa**, 2–3 dòng, mỗi dòng 2–4 từ. Headline dài hơn 8 từ thì đề xuất câu ngắn hơn cho user.
- **Một điểm nhấn:** dòng hoặc từ khoá quan trọng nhất to hơn phần còn lại khoảng 1.3–1.8 lần. Các dòng bằng nhau nhìn như phụ đề.
- **Khoá thành một khối:** các dòng sát và lệch nhau có chủ đích, nhưng dấu của dòng dưới không chạm chữ dòng trên.
- **Theo chuyển động của tranh:** nghiêng nhẹ 3–8° cùng hướng chiêu thức. Tranh tĩnh hoặc kiểu Thông tin nhanh thì để thẳng.
- **Gắn với tranh:** khối chữ chồng nhẹ lên áo, khói hoặc đá, lấy màu sáng từ nguồn sáng trong tranh. Không che mặt, vũ khí, lòng bàn tay đang tung chiêu.
- **Chữ thông tin ăn theo headline:** sub-text và CTA để chữ trơn màu trắng sẽ lạc hẳn bên cạnh headline có chất liệu. Lấy màu sáng của headline phủ chuyển sắc nhẹ, thêm viền tối mảnh; nút dùng cùng kim loại hoặc màu viền. Với Đao bút và Cổ trang, có thể dùng font có nét như Alegreya SC 800–900. Vẫn giữ chữ đứng, nét dày, không vân, để đọc được ở 400 px.
- **Kích thước:** headline rộng khoảng 70–85% khung với `4:5`, `1:1`, `9:16`; 35–50% với khung ngang. Khi nhân vật chiếm một góc dưới, headline có thể thu còn khoảng 55% để không đè lên mặt hoặc tay.

## 3. Cách A — AI vẽ Khối chữ (ưu tiên khi có công cụ tạo ảnh)
Chốt câu chữ với user trước, vì đổi câu là phải vẽ lại. Vẽ khối chữ **riêng, trên nền đen tuyền**, không vẽ chung với cảnh, để sửa chữ mà không đụng tới tranh.

Prompt gồm bốn phần:
1. `Game title lettering artwork only, isolated on a pure flat black #000000 background, no scenery, no character.`
2. Từng dòng chữ trong ngoặc kép, ghi rõ số dòng.
3. **Mô tả cách ghép từng dấu.** Chỉ đưa câu chữ thì AI hay vẽ nhầm móc của Ư/Ơ thành dấu hỏi. Mô tả từng ký tự có dấu:
   - Ư: `a plain capital U whose RIGHT stem has one short horn growing out of its top-right corner; NOTHING above the U`
   - Ơ: `a capital O with the same short horn attached at its upper right`
   - Â/Ê/Ô: `one circumflex centred above`; Ă: `one breve (cup shape) centred above`; Đ: `a D with one short bar crossing its left stem`
   - Sắc: `a stroke rising to the right`; huyền: `a stroke falling to the right`; hỏi: `a small hook like a question mark without a dot`; ngã: `a tilde`; nặng: `one dot BELOW the letter`
   - Chữ có hai dấu (Ế, Ộ, Ờ, Ữ): tả cả hai dấu. Thêm `No other letter carries any mark.`
4. Hình chữ, chất liệu, độ nghiêng, tỷ lệ giữa các dòng, màu HEX. Kết thúc: `No other words, letters, Chinese characters, underline swash or watermark.`

**Soát dấu:** phóng to ảnh, đọc lại từng ký tự và so với câu đã chốt; chú ý Ư/Ủ, Ơ/Ở, Ô/Ố. Sai thì vẽ lại, **tối đa 2 lần**, rồi chuyển sang Cách B. Không giao chữ sai dấu dù đẹp. Không xem được ảnh thì dùng Cách B.

**Ghép vào poster** không cần phần mềm tách nền, dùng bộ lọc biến nền đen thành trong suốt:

```html
<svg width="0" height="0" style="position:absolute"><filter id="key" color-interpolation-filters="sRGB">
  <feColorMatrix values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  5 5 5 0 -0.35"/>
</filter></svg>
<div style="filter: drop-shadow(0 3px 2px #1a0603) drop-shadow(0 14px 16px #000c)">
  <img src="headline.png" alt="Headline" style="display:block; width:100%; filter:url(#key)">
</div>
```

Bộ lọc này chỉ hợp với chữ sáng. Chữ tối hoặc kiểu mực thì vẽ trên nền trong suốt nếu công cụ hỗ trợ, nếu không thì dùng Cách B.

## 4. Cách B — Mẫu Chữ kim loại (không tạo được ảnh, hoặc AI sai dấu)
Chép khối `#headline`, các thẻ `<link>`, `<style>` và `<script>` từ [headline-template.html](headline-template.html) vào poster, rồi sửa `CONFIG`: câu chữ, font, bề rộng từng dòng, độ nghiêng và màu theo palette. Đổi font thì đổi cả tên trong thẻ `<link>`. Mẫu tự đo nét chữ nên dấu không đè nhau. Không thay bằng `text-shadow` trên chữ màu trơn.

## 5. Đưa User duyệt Kiểu chữ
Ở DỪNG 2, các phương án phải khác nhau cả về **kiểu headline**, không chỉ vị trí. Để tiết kiệm lượt tạo ảnh, có thể dùng một khối AI vẽ và một khối từ mẫu. Hỏi user chọn kiểu chữ cùng lúc với chọn bố cục.

## 6. Kiểm tra Chữ trước khi Gửi
Xem ảnh ở cỡ thật và ở bề rộng 400 px. Sửa trước khi gửi nếu có mục không đạt:
1. Từng ký tự và dấu đúng với câu đã chốt.
2. Đọc được headline trong một giây ở 400 px; sub-text và CTA vẫn rõ.
3. Nhìn ra ngay từ khoá chính, không phải các dòng bằng nhau.
4. Chất liệu và hướng sáng của headline hợp với logo và tranh; headline không trông như chữ gõ; sub-text và CTA cùng tông với headline.
5. Chữ không che điểm chính của tranh, không tràn lề an toàn, không lẫn vào vùng cùng màu.
