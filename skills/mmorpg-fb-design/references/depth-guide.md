# Hướng dẫn Chiều sâu — Nhiều Lớp Xa Gần, không phải Một Tấm Tranh

Đọc ở Giai đoạn 2 và 3. Một ảnh AI vẽ liền cả cảnh rồi đặt chữ lên trên luôn trông phẳng, và không dời được nhân vật khi bố cục sai. Vì vậy poster được dựng từ các lớp riêng, có lớp vượt ra trước khung hoặc bị mép ảnh cắt ngang.

## 1. Chọn Kiểu dựng
| Kiểu | Hợp với | Cách dựng |
| :--- | :--- | :--- |
| **Khung nghiêng vượt khung** | Giới thiệu cộng đồng, tính năng, ảnh trong game, banner cũ | Khung/thẻ xoay chéo, cạnh gần cao hơn cạnh xa, có độ dày. Nhân vật đứng ngoài khung ở góc dưới, chồng lên một góc khung |
| **Đội hình vòng cung** | Chọn phái, nhiều nhân vật, mở máy chủ | Một chủ tướng ở giữa phía trước. Các hàng sau nhỏ dần, cao dần, nhạt dần, mỗi người bị che một phần vai hoặc thân |
| **Phối cảnh cực gần** | Quảng cáo hành động, tung chiêu | Bàn tay hoặc vũ khí lao vào người xem, to gấp 2–3 lần đầu nhân vật; thân thu nhỏ nhanh về phía sau |

Ở DỪNG 2, các phương án nên dùng kiểu dựng khác nhau khi nội dung cho phép.

## 2. Bảng Tầng (viết trong Blueprint)
Dùng ít nhất 4 tầng. Mỗi tầng ghi: nội dung, vị trí, cỡ, hướng nhìn hoặc hướng bay.

| Tầng | Nội dung | Xử lý |
| :--- | :--- | :--- |
| 1. Hậu cảnh xa | Trời, núi, thành, rồng mờ | Sáng, nhạt, ít tương phản, ngả màu nền, hơi mờ |
| 2. Nhóm phụ / cảnh gần | Nhân vật hàng sau, mái ngói, cây | Màu giảm nhẹ, còn rõ mặt |
| 3. Khung / đạo cụ | Thẻ cộng đồng, ảnh game, cờ | Nghiêng theo phối cảnh, có độ dày và bóng |
| 4. Không khí | Sương, bụi sáng | Nằm **giữa** hai lớp để tách chúng ra |
| 5. Nhân vật chính | Một chủ thể | Nét nhất, tương phản cao nhất, có bóng tiếp xúc |
| 6. Tiền cảnh | Mây, đá, đuôi rồng, lá | To, hơi mờ, bị mép ảnh cắt ngang |

Mọi tầng dùng chung **một hướng sáng, một độ cao máy ảnh, một tông màu**. Khác nhau ở điểm này là nguyên nhân chính làm ảnh trông như cắt dán.

## 3. Luật Chồng lớp
Chồng lớp tạo chiều sâu, nhưng chồng sai chỗ thì hai ảnh dính vào nhau.

1. **Khoanh vùng cấm che trước khi đặt lớp trên:** mặt, bàn tay đang hành động, vũ khí chính, logo, chữ, thông tin trên khung. Tóc, áo choàng và khói cũng tính là che.
2. **Chỉ đè lên vùng ít thông tin:** góc khung, thân dưới, trời, đất. Lớp trước che tối đa khoảng 25% khung phía sau; phần lớn thân nhân vật nằm ngoài khung. Trong đội hình, người trước được che vai và thân người sau, không che mặt.
3. **Phần bay hướng ra ngoài:** tóc, áo choàng, vũ khí bay ra xa nội dung phía sau, không bay vào nó.
4. **Tách nhau bằng sắc độ:** hai lớp chồng nhau phải khác rõ về sáng tối hoặc màu. Trùng màu thì đổi màu áo, thêm sương ở giữa, bóng đổ hoặc viền sáng mảnh 1–2 px. Viền dày trông như miếng dán.
5. **Khác cỡ rõ ràng:** hình người trong khung và nhân vật ngoài khung chênh nhau từ 1.5 lần. Thẻ có tên hoặc thông tin thì đặt phần đó ở đầu thẻ, vì đáy thẻ thường bị nhân vật và headline che. Trong khung là cận mặt thật lớn, hoặc cảnh rộng với người nhỏ, không để hai bên gần bằng nhau. Trong đội hình có ít nhất ba cỡ người: đầu người đứng cạnh bằng khoảng 60–75% đầu chủ tướng, đầu người ở xa khoảng 35–50%. Các đầu gần bằng nhau nhìn như ảnh chụp tập thể.
6. **Không cắt dở:** mỗi gương mặt hoặc thấy rõ, hoặc bị che hẳn.

Các tỷ lệ là mốc để bắt đầu; điều cần đạt là nhìn rõ nội dung của cả hai lớp.

## 4. Thứ tự làm: Xếp chỗ trước, Vẽ sau
1. Chép [depth-template.html](depth-template.html), đổi kích thước và **đặt ô cho từng lớp**, kể cả logo, headline và CTA. Ô chưa có ảnh hiện thành khối có nhãn; ô không dùng thì xoá đi. Sửa đến khi không ô nào phạm mục 3.
2. Vẽ từng lớp **vừa với ô của nó**. Ảnh nằm sau phải chừa trống đúng góc sẽ bị che.
3. Thay ảnh vào ô (cắt sát hình, bỏ phần nền thừa để cỡ ô đúng với cỡ nhân vật), chỉnh vị trí, thêm sương và bóng.
4. Đánh dấu vùng cấm bằng `<i class="keep">`, mở file với `#zones` để đối chiếu.

**Tiết kiệm lượt vẽ:** thường chỉ cần 3 ảnh: hậu cảnh, nội dung khung hoặc hàng sau vẽ chung, nhân vật chính. Hàng sau vẽ chung phải chừa trống giữa-dưới cho chủ tướng. Vẽ chung nhiều người để tách riêng thì yêu cầu khoảng trống rộng giữa họ, và tóc, áo, vũ khí không chạm nhau hoặc chạm mép ảnh. Người chồng lên nhau mặc màu khác nhau. Sương, bóng, khung và thẻ tên dựng bằng HTML. PNG nhân vật thật của user luôn được ưu tiên hơn nhân vật AI.

## 5. Prompt Vẽ một Lớp Tách nền
Đừng tin yêu cầu "nền trong suốt": nhiều công cụ vẽ luôn ô caro vào ảnh. Chỉ dùng khi đã kiểm tra file có kênh trong suốt thật. Cách chắc chắn là vẽ trên nền một màu rồi lọc:

- `Single game character cutout, isolated on a perfectly flat uniform pure chroma green #00FF00 background, evenly lit, no gradient, no shadow on the background, no green anywhere on the character, no green reflections.`
- Nhân vật mặc đồ xanh lá hoặc ngọc: đổi sang `pure magenta #FF00FF`, `no pink or purple on the character`. Các trường hợp khác dùng nền xanh vì viền tóc sạch hơn.
- Tả tiếp: tư thế, góc máy và hướng sáng giống bảng tầng; **hướng tóc, áo, vũ khí bay** (ví dụ `hair and scarf stream to the RIGHT, away from the panel on the left`); `full silhouette inside the frame, nothing cropped`. Bàn tay ở gần thì ghi rõ tay trái hay phải, lòng hay mu bàn tay, ngón cái ở phía nào, và soát lại sau khi vẽ.
- Kết thúc: `No scenery, no ground, no text, no watermark.`

Gắn lớp `green` hoặc `magenta` cho thẻ `<img>` để mẫu tự lọc nền. Khói, lửa, tia sáng thì vẽ trên nền đen `#000000` và gắn lớp `vfx`.

Chỉ lật ngang ảnh AI. Không lật nhân vật thật có chữ, phù hiệu, hoặc logo.

**Không tạo được ảnh:** vẫn dựng khung nghiêng, bóng, sương từ ảnh user gửi. Không có ảnh nào thì giao prompt riêng cho từng lớp cùng file mẫu đã xếp chỗ.

## 6. Kiểm tra Chiều sâu trước khi Gửi
Xem ở cỡ thật, ở bề rộng 400 px và ở đen trắng (`#gray`):
1. Đếm được từ 4 tầng, ít nhất 2 chỗ chồng lớp, và 1 vật vượt khung hoặc bị mép ảnh cắt.
2. Không vùng cấm nào bị che; không gương mặt nào bị cắt dở.
3. Ở đen trắng vẫn tách được lớp trước với lớp sau.
4. Hướng sáng, góc máy, tông màu khớp giữa các lớp; nhân vật có bóng, không lơ lửng ngoài ý đồ.
5. Không còn viền xanh, viền hồng hoặc viền trắng dày quanh tóc và áo.

Tóc hoặc lông sáng màu còn ám xanh: vẽ lại với tóc tối màu, ít sợi bay. Lỗi vị trí thì sửa lần lượt: dời → thu nhỏ → lật → đổi ảnh phía sau → vẽ lại.
