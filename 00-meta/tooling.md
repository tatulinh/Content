# Tooling Notes

## pw wrapper
- Wrapper: `C:\Users\mento\bin\pw.cmd` (gọi qua bash / PowerShell)
- Chrome thật, profile `C:\Users\mento\AppData\Local\pw-chrome-profile\`
- CDP: `http://127.0.0.1:9222`
- Start Chrome nếu chưa chạy: xem `.claude/CLAUDE.md` ở folder user root

## Skills liên quan
- **`pw-playwright`** — bắt buộc load trước mỗi session có dùng `pw`. Cho biết flag mới nhất (`--out`, `--full`, `--wait`, ...).

## Login state
- Threads / TikTok / Instagram đều cần login 1 lần, session cache trong `pw-chrome-profile`.
- Nếu bị logout / checkpoint: vào Chrome thật, login lại thủ công, KHÔNG ghi password ra file.

## Rate limit & chống block
- Delay tối thiểu 2–3s giữa mỗi request
- Mỗi 10 request → sleep 15s
- Scrape theo batch nhỏ (5–10 post / lượt), không scrape feed infinite
- Khi gặp captcha / wall: dừng, báo user, đổi account hoặc đổi IP
