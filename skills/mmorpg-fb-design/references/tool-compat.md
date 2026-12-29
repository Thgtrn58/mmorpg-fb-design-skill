# Tương thích Công cụ — Mọi Hệ điều hành, Mọi Agent

Skill này mô tả **việc cần làm**, không bắt buộc công cụ cụ thể. Trước Giai đoạn 1, tự kiểm tra agent đang có năng lực nào trong bảng dưới. Thiếu năng lực nào thì dùng cách dự phòng của dòng đó, **không dừng quy trình** và nói rõ với user phần nào chưa làm được.

## 1. Bảng Năng lực & Dự phòng

| Năng lực | Cách ưu tiên | Khi không có |
| :--- | :--- | :--- |
| **Xem ảnh** | Công cụ đọc/xem ảnh của agent, hoặc ảnh user đính kèm trong chat | Hỏi user màu chủ đạo, phong cách và kiểu chữ logo. Không đoán nội dung ảnh chưa xem được. |
| **Tạo ảnh** | Bất kỳ công cụ, MCP hay skill tạo ảnh nào đang có | Giao **prompt tạo ảnh** để user dán vào công cụ tạo ảnh của họ, kèm `poster.html` chờ sẵn ảnh nền (mục 3). |
| **Ghi file** | Ghi vào workspace | Trả toàn bộ HTML trong khối code, hướng dẫn user lưu thành file `.html`. |
| **Đổi kích thước** | Đặt ảnh vào khung HTML đúng kích thước (mục 2) | Không cần phần mềm chỉnh ảnh riêng. |
| **Xuất PNG** | Công cụ chụp trang của agent, hoặc trình duyệt chạy ngầm (mục 4) | Giao `poster.html` kèm cách tự chụp (mục 5). |

## 2. Khung `poster.html`

Poster nhiều lớp thì bắt đầu từ [depth-template.html](depth-template.html). Khung tối giản dưới đây dành cho trường hợp chỉ có một ảnh nền.

Khung có kích thước pixel cố định. Ví dụ `4:5` (đổi hai số cho tỷ lệ khác):

```html
<!doctype html>
<html lang="vi">
<meta charset="utf-8">
<!-- Replace with the approved fonts -->
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;700;900&display=swap">
<style>
  html, body { margin: 0; background: #0D0907; }
  .poster { font-family: "Be Vietnam Pro", "Segoe UI", "Helvetica Neue", "Noto Sans", Arial, sans-serif; position: relative; width: 1080px; height: 1350px; overflow: hidden; }
  .bg { position: absolute; inset: 0; background: url("background.png") center / cover no-repeat; }
  .text { position: absolute; left: 8%; right: 8%; bottom: 8%; }
</style>
<div class="poster">
  <div class="bg"></div>
  <div class="text"><!-- Logo, Headline, Sub-text, CTA --></div>
</div>
</html>
```

- `cover` lấp đầy khung nhưng cắt bớt mép. Chỉnh vị trí (`center`) để không mất đầu nhân vật hoặc vũ khí. Nếu vẫn mất chi tiết quan trọng, dùng `contain` với nền cùng màu.
- Lề an toàn là 8%; riêng `9:16` chừa trên 15%, dưới 20%.
- Dùng đường dẫn tương đối cho mọi ảnh và để ảnh cùng thư mục với `poster.html`.
- Không kéo giãn ảnh hoặc logo sai tỷ lệ gốc.
- Bản xuất cuối không chứa khung Safe Zone, nhãn hay mũi tên của bản demo.

## 3. Khi Không Tạo Được Ảnh

Giao cho user đủ 3 thứ:
1. **Prompt tạo ảnh** cho từng lớp theo [depth-guide.md](depth-guide.md), ghi rõ tỷ lệ và yêu cầu không có chữ, logo, watermark. Headline dựng bằng Cách B trong [typography-guide.md](typography-guide.md).
2. **`poster.html`** đã có đủ chữ, logo và màu, với ô đã xếp chỗ và tên file ảnh của từng lớp (ví dụ `background.png`, `hero.png`). Khi chưa có ảnh, nền gradient theo palette phải giữ chữ đọc được.
3. **Hướng dẫn:** lưu ảnh tạo được đúng tên file của từng lớp, cùng thư mục với `poster.html`, rồi mở lại file hoặc gửi ảnh cho agent để xuất PNG. Liệt kê tên mọi file ảnh khác (logo, nhân vật) cần đặt cùng thư mục.

Gọi đây là bản chờ ảnh nền, không gọi là Poster Final.

## 4. Xuất PNG bằng Trình duyệt Chạy ngầm

Dùng Chrome, Edge hoặc Chromium có sẵn. Thay đường dẫn và kích thước cho đúng; dùng **đường dẫn tuyệt đối**, và mã hoá ký tự đặc biệt trong URL như các lệnh dưới. **Không tìm thấy trình duyệt thì chuyển sang mục 5.**

**Windows (PowerShell):**
```powershell
$ErrorActionPreference = "Stop"
$browser = @(
  "$env:ProgramFiles\Google\Chrome\Application\chrome.exe",
  "$env:LOCALAPPDATA\Google\Chrome\Application\chrome.exe",
  "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe",
  "$env:ProgramFiles\Microsoft\Edge\Application\msedge.exe"
) | Where-Object { Test-Path $_ } | Select-Object -First 1
if (-not $browser) { throw "Chrome or Edge not found" }
$html = (New-Object System.Uri (Resolve-Path .\poster.html).Path).AbsoluteUri
$png = Join-Path (Get-Location).Path "poster-final.png"
if (Test-Path $png) { Remove-Item $png }
$tmp = Join-Path $env:TEMP "poster-export-profile"
Start-Process -Wait -FilePath $browser -ArgumentList "--headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 --window-size=1080,1350 --virtual-time-budget=5000 --user-data-dir=`"$tmp`" --screenshot=`"$png`" `"$html`""
if (-not (Test-Path $png)) { throw "Export failed: PNG was not created" }
```

**macOS:**
```bash
U="${PWD//\%/%25}"; U="${U//\#/%23}"; U="${U// /%20}"
rm -f "$PWD/poster-final.png"
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=1080,1350 --virtual-time-budget=5000 \
  --user-data-dir="$(mktemp -d)" --screenshot="$PWD/poster-final.png" "file://$U/poster.html"
```
Dùng Edge: thay bằng `/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge`.

**Linux:**
```bash
U="${PWD//\%/%25}"; U="${U//\#/%23}"; U="${U// /%20}"
rm -f "$PWD/poster-final.png"
BROWSER_BIN="$(command -v google-chrome || command -v chromium || command -v chromium-browser || command -v microsoft-edge)"
"$BROWSER_BIN" --headless=new --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=1080,1350 --virtual-time-budget=5000 \
  --user-data-dir="$(mktemp -d)" --screenshot="$PWD/poster-final.png" "file://$U/poster.html"
```

Chỉ khi chạy bằng root trong container và chỉ mở `poster.html` của mình, thêm `--no-sandbox`.

Sau khi xuất, **kiểm tra file PNG mới có tồn tại và kích thước thật của PNG** và xem lại ảnh. Nếu mép dưới bị trống hoặc bị cắt, dùng công cụ chụp trang khác hoặc cách ở mục 5.

## 5. User Tự Xuất PNG

1. Mở `poster.html` bằng Chrome hoặc Edge.
2. Nhấn `F12`. Bật Device Toolbar và đặt DPR bằng 1 để ảnh không bị phóng to theo màn hình.
3. Trong tab Elements, chọn thẻ `<div class="poster">`.
4. Nhấn `Ctrl+Shift+P` (macOS: `Cmd+Shift+P`), gõ `Capture node screenshot` rồi Enter.

## 6. Font Tiếng Việt Dự phòng

Bảng này dành cho chữ thông tin; headline làm theo [typography-guide.md](typography-guide.md). Luôn khai báo font dự phòng để chữ vẫn đúng dấu khi không có mạng:

| Nhóm chữ | `font-family` |
| :--- | :--- |
| Sans đậm (Sub-text, CTA) | `"Be Vietnam Pro", "Montserrat", "Segoe UI", "Helvetica Neue", "Noto Sans", Arial, sans-serif` |
| Serif cổ trang | `"Playfair Display", "Palatino Linotype", Palatino, "Noto Serif", "Times New Roman", serif` |

Font dự phòng khác nhau giữa các máy nên độ rộng chữ có thể đổi. Luôn xem lại PNG cuối để bắt lỗi tràn dòng hoặc thiếu dấu.
