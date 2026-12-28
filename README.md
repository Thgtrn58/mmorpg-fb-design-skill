# MMORPG Facebook & Ads Design Skill (`mmorpg-fb-design`)

Skill chuyên thiết kế **Poster** & **Daily Post** cho ngành game **MMORPG (Kiếm Hiệp / Võ Lâm / Thiên Long / Tiên Hiệp — thị trường Việt Nam & SEA)**, tối ưu cho **Facebook Organic** và **Facebook Ads**.

## Cài đặt

Chạy được trên Windows, macOS và Linux. Lệnh cài cần [Node.js](https://nodejs.org).

Cài vào project hiện tại (trình cài tự nhận agent đang có):
```bash
npx skills add Thgtrn58/mmorpg-fb-design-skill
```

Thêm `-g` để dùng cho mọi project trên máy:
```bash
npx skills add Thgtrn58/mmorpg-fb-design-skill -g
```

Chọn đúng agent bằng `-a`:

| Agent | Lệnh |
| :--- | :--- |
| Claude Code | `npx skills add Thgtrn58/mmorpg-fb-design-skill -a claude-code` |
| Cursor | `npx skills add Thgtrn58/mmorpg-fb-design-skill -a cursor` |
| Codex | `npx skills add Thgtrn58/mmorpg-fb-design-skill -a codex` |
| Gemini CLI | `npx skills add Thgtrn58/mmorpg-fb-design-skill -a gemini-cli` |

**Bản web hoặc agent không hỗ trợ lệnh trên:** tải repo về (Code → Download ZIP), rồi:
- Nếu nền tảng có mục tải skill lên: nén riêng thư mục `skills/mmorpg-fb-design` thành ZIP và tải lên.
- Nếu không: đính kèm `SKILL.md` cùng các file trong `references/` vào cuộc trò chuyện hoặc project, rồi nhắn "Làm theo SKILL.md".

**Công cụ tạo ảnh:** không bắt buộc. Nếu agent không tạo được ảnh, skill sẽ giao prompt tạo ảnh và file HTML chờ ghép ảnh nền. Xem [tool-compat.md](skills/mmorpg-fb-design/references/tool-compat.md).

*(Repo: `https://github.com/Thgtrn58/mmorpg-fb-design-skill`).*

---

## Quy trình Hoạt động (v3)
1. **Nhận Brief thông minh:** Tự bóc tách thông tin đầu vào, chỉ hỏi phần còn thiếu; gợi ý concept nếu chưa có ý tưởng; tự động đọc & phân tích **assets thật** (logo, nhân vật PNG, screenshot) để suggest Style, Typography và bảng màu HEX.
2. **Brainstorm Creative Blueprint:** Phân tích sâu 4 lớp (*Assets & Action → Đại cảnh & VFX → Typography & Hierarchy → Color Palette*).
3. **HTML Demo Layout (`demo-layout.html`):** Xuất wireframe tương tác nhiều phương án bố cục đúng tỷ lệ (`4:5`, `1:1`, `9:16`, `16:9`) kèm Safe Zone 8% để user duyệt trước khi gen ảnh cuối.
4. **Sản xuất & QA:** Tạo ảnh nền không chữ, ghép logo và chữ tiếng Việt bằng HTML rồi xuất Poster Final PNG, kiểm tra chính tả tiếng Việt & Safe Zone, kèm gợi ý caption Facebook Ads.

## Cấu trúc Thư mục
```text
skills/mmorpg-fb-design/
├── SKILL.md
└── references/
    ├── fb-ads-specs.md
    ├── idea-bank.md
    ├── layout-wireframe-guide.md
    ├── mmorpg-styles.md
    └── tool-compat.md
```
