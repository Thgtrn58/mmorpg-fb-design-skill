# MMORPG Facebook & Ads Design Skill (`mmorpg-fb-design`)

Skill chuyên thiết kế **Poster** & **Daily Post** cho ngành game **MMORPG (Kiếm Hiệp / Võ Lâm / Thiên Long / Tiên Hiệp — thị trường Việt Nam & SEA)**, tối ưu cho **Facebook Organic** và **Facebook Ads**.

## Cài đặt cho Team (`npx skills add`)

Cài vào project hiện tại:
```bash
npx skills add Thgtrn58/mmorpg-fb-design-skill
```

Hoặc cài global để dùng cho mọi project trên máy:
```bash
npx skills add Thgtrn58/mmorpg-fb-design-skill -g
```

*(Repo: `https://github.com/Thgtrn58/mmorpg-fb-design-skill`).*

---

## Quy trình Hoạt động (v3)
1. **Nhận Brief thông minh:** Tự bóc tách thông tin đầu vào, chỉ hỏi phần còn thiếu; gợi ý concept nếu chưa có ý tưởng; tự động đọc & phân tích **assets thật** (logo, nhân vật PNG, screenshot) để suggest Style, Typography và bảng màu HEX.
2. **Brainstorm Creative Blueprint:** Phân tích sâu 4 lớp (*Assets & Action → Đại cảnh & VFX → Typography & Hierarchy → Color Palette*).
3. **HTML Demo Layout (`demo-layout.html`):** Xuất wireframe tương tác nhiều phương án bố cục đúng tỷ lệ (`4:5`, `1:1`, `9:16`, `16:9`) kèm Safe Zone 8% để user duyệt trước khi gen ảnh cuối.
4. **Sản xuất & QA:** Tạo mới hoặc ghép assets thật thành Poster Final, kiểm tra chính tả tiếng Việt & Safe Zone, kèm gợi ý caption Facebook Ads.

## Cấu trúc Thư mục
```text
skills/mmorpg-fb-design/
├── SKILL.md
└── references/
    ├── fb-ads-specs.md
    ├── idea-bank.md
    ├── layout-wireframe-guide.md
    └── mmorpg-styles.md
```
