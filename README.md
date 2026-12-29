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

## Quy trình Hoạt động (v6)
1. **Soát brief — dừng hỏi:** Đối chiếu yêu cầu với danh sách mục bắt buộc (mục tiêu, kích cỡ, assets thật, concept & nhân vật, chữ trên ảnh), hỏi gộp phần còn thiếu và chờ trả lời.
2. **Creative Blueprint:** Phân tích 4 lớp (*Assets & Action → Các tầng xa gần & VFX → Typography & Hierarchy → Color Palette*).
3. **Tạo assets & elements — dừng duyệt:** Xếp chỗ các lớp, vẽ từng lớp và khối chữ headline riêng, ghép vào `demo-layout.html` với 2–3 phương án bố cục và chờ user duyệt.
4. **Xuất Final:** Dùng đúng assets đã duyệt, ghép logo, headline và chữ thông tin rồi xuất PNG.
5. **QA & bàn giao:** Kiểm tra chính tả tiếng Việt, Safe Zone, chiều sâu và chồng lớp, kèm gợi ý caption.

Muốn bỏ qua bước hỏi hoặc duyệt, nói rõ với agent, ví dụ: "tự quyết hết, ra final luôn".

## Cấu trúc Thư mục
```text
skills/mmorpg-fb-design/
├── SKILL.md
└── references/
    ├── depth-guide.md
    ├── depth-template.html
    ├── fb-ads-specs.md
    ├── headline-template.html
    ├── idea-bank.md
    ├── layout-wireframe-guide.md
    ├── mmorpg-styles.md
    ├── tool-compat.md
    └── typography-guide.md
```
