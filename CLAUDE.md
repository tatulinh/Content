# CLAUDE.md — Content (Affiliate Research)

Folder mẹ `Content/` là **research workspace** dùng để **spy / scrape / phân tích content affiliate** từ 3 nền tảng: **Threads**, **TikTok**, **Instagram**. Mục tiêu cuối cùng: rút ra pattern + playbook để áp dụng cho niche của user.

> Nguyên tắc: **mỗi platform = 1 folder riêng**. Không trộn data giữa các platform trong cùng 1 file. Cross-platform insight để ở `99-synthesis/`.

---

## 1. Cấu trúc thư mục

```
Content/
├── CLAUDE.md                  ← file này (quy định chung)
├── 00-meta/                   ← danh sách account target, keyword, niche, tooling notes
│   ├── accounts.md            ← list account affiliate cần theo dõi (per platform)
│   ├── keywords.md            ← hashtag / từ khoá spy theo niche
│   └── tooling.md             ← ghi chú về pw wrapper, cookies, profile
├── 01-threads/                ← mọi thứ liên quan Threads
├── 02-tiktok/                 ← mọi thứ liên quan TikTok
├── 03-instagram/              ← mọi thứ liên quan Instagram
└── 99-synthesis/              ← so sánh pattern, playbook cuối cùng
    ├── comparisons.md
    └── playbook.md
```

### Quy ước tên file con trong từng platform folder (01/02/03)

Mỗi platform folder dùng chung convention:

| Loại file             | Pattern tên                | Ví dụ                                |
| --------------------- | -------------------------- | ------------------------------------ |
| Raw scrape (JSON)     | `raw/YYYY-MM-DD__handle__topic.json` | `raw/2026-06-30@chubbybunny__plumper-lips.json` |
| Screenshot            | `screenshots/YYYY-MM-DD__handle__postid.png` | `screenshots/2026-06-30@chubbybunny__C123.png` |
| Transcript video      | `transcripts/YYYY-MM-DD__handle__videoId.txt` | `transcripts/2026-06-30@creator__1234.txt` |
| Note phân tích        | `notes/YYYY-MM-DD__topic.md` | `notes/2026-06-30__hook-formula.md`  |
| Pattern tổng hợp      | `patterns/<pattern-name>.md` | `patterns/3-second-hook.md`        |

---

## 2. Quy trình spy 1 account / 1 post (chuẩn)

1. **Pre-flight**: Chrome đã chạy với profile `pw-chrome-profile` qua `pw` wrapper (CDP `127.0.0.1:9222`).
   - Nếu Chrome chưa chạy, xem lệnh start ở `.claude/CLAUDE.md` (global rules).
2. **Load skill `pw-playwright`** trước khi gọi `pw` để biết command syntax mới nhất.
3. **Mở URL** bằng `pw open <url>`. Với các nền tảng cần login (Threads, IG, TikTok) → **đăng nhập thủ công 1 lần**, session được lưu trong `pw-chrome-profile`.
4. **Spy**: dùng `pw scrape`, `pw shot`, `pw exec` (JS) để lấy:
   - Text post / caption
   - Hashtags
   - Số liệu (like / comment / share / view / save)
   - Link affiliate / bio link / link-in-bio tool
   - Screenshot để lưu visual hook
5. **Lưu raw** vào `01-threads|02-tiktok|03-instagram/raw/` đúng convention trên.
6. **Phân tích** ngay trong session: viết `notes/YYYY-MM-DD__topic.md` — ghi hook, cấu trúc, CTA, cảm xúc, takeaway.
7. **Nếu phát hiện pattern lặp lại ≥ 3 account** → tách thành `patterns/<name>.md`.
8. **Cuối tuần / mỗi đợt spy**: cập nhật `99-synthesis/comparisons.md` và `playbook.md`.

---

## 3. Quy tắc bắt buộc

- **Không commit cookie / session token** ra khỏi máy local. Profile `pw-chrome-profile` đã ở `AppData\Local\` — không move nó vào repo.
- **Không scrape account private** hoặc nội dung yêu cầu paywall. Threads/IG có thể chặn — chuyển sang dùng post public hoặc dừng.
- **Rate limit tự chỉnh**: mỗi lệnh `pw open / scrape` cách nhau tối thiểu 2–3s; mỗi 10 request thì `sleep 15s`. Tránh bị block IP.
- **Không gộp data nhiều platform** vào 1 file. Có thể tham chiếu chéo bằng link `[xem 01-threads/patterns/3s-hook.md](01-threads/patterns/3s-hook.md)`.
- **Mỗi file note phải có header**:
  ```markdown
  ---
  platform: threads | tiktok | instagram
  date: YYYY-MM-DD
  account: @handle
  topic: <ngắn gọn>
  source_url: <link gốc nếu có>
  ---
  ```
- **Ảnh / video reference**: lưu trong `screenshots/` của đúng platform, **không** commit binary lớn > 5MB — dùng `.gitignore` hoặc upload lên cloud riêng và paste link.

---

## 4. Cách dùng `pw` wrapper (tóm tắt)

Wrapper `pw` đã được cài tại `C:\Users\mento\bin\pw.cmd` và tự động kết nối Chrome thật qua CDP port 9222.

Ví dụ workflow:

```bash
# Mở trang profile Threads cần spy
pw open "https://www.threads.net/@chubbybunny"

# Scrape các post hiện trên trang → lưu JSON
pw scrape "thread/post" --out 01-threads/raw/2026-06-30@chubbybunny__plumper-lips.json

# Screenshot full page
pw shot 01-threads/screenshots/2026-06-30@chubbybunny__profile.png --full

# Lấy text/HTML 1 element cụ thể (dùng CSS selector)
pw exec "JSON.stringify(Array.from(document.querySelectorAll('[data-pressable-container]')).slice(0,10).map(p => p.innerText))"
```

> Mỗi task nên **load skill `pw-playwright`** lại để chắc chắn dùng đúng flag mới nhất (`--out`, `--full`, `--wait`, v.v.).

---

## 5. Workflow đề xuất khi user yêu cầu "spy Threads/TikTok/IG về affiliate X"

Khi nhận yêu cầu kiểu *"spy content affiliate trên Threads / TikTok / Instagram về niche Y"*, đi theo các bước:

1. **Hỏi làm rõ** (nếu thiếu) — bằng `AskUserQuestion`:
   - **Niche / ngách** cụ thể (skincare, fitness, AI tool, crypto…?)
   - **Target audience** (nam/nữ, độ tuổi, quốc gia)
   - **Số lượng account** muốn spy tối thiểu (khuyến nghị 5–10 / platform)
   - **Format output** mong muốn (playbook viết tay? bảng so sánh? file CSV? script content mẫu?)
2. **Cập nhật `00-meta/accounts.md`** — liệt kê các handle cần theo dõi + lý do chọn.
3. **Lên kế hoạch batch** (dùng `EnterPlanMode` nếu > 20 account / > 3 nền tảng).
4. **Chạy spy** theo từng platform, song song nếu được. Với mỗi post:
   - raw JSON + screenshot → đúng folder
   - note phân tích → `notes/`
5. **Tổng hợp pattern** → `patterns/` trong từng platform.
6. **So sánh & viết playbook** cuối cùng vào `99-synthesis/playbook.md`.

---

## 6. Khi mở session mới

- Đọc file `00-meta/accounts.md` và `99-synthesis/playbook.md` trước để biết đã spy tới đâu, đã rút ra insight gì.
- Không spy lại những account đã có trong `accounts.md` mà chưa có lý do mới.
- Cập nhật `accounts.md` ngay khi thêm handle mới.

---

## 7. Lệnh nhanh hay dùng

| Lệnh                                       | Mục đích                              |
| ------------------------------------------ | ------------------------------------- |
| `pw open <url>`                            | Mở trang trong Chrome thật            |
| `pw shot <path> --full`                    | Screenshot full page                  |
| `pw scrape <selector> --out <file.json>`   | Scrape element → JSON                 |
| `pw exec "<js>"`                           | Chạy JS trong page, in ra kết quả     |
| `pw cookies list` / `pw cookies export`    | Quản lý session đăng nhập             |
| `ls 01-threads/raw/ \| wc -l`              | Đếm số post đã scrape của Threads     |

---

*Cập nhật lần cuối: 2026-06-30*
