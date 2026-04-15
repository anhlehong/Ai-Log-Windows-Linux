# AI-Log Setup for Linux & Windows (Including Antigravity)

>Bổ sung hỗ trợ đầy đủ cho **Windows** và tích hợp thêm **Antigravity AI agent**, trong khi vẫn giữ nguyên khả năng tương thích hoàn toàn với **Linux/macOS**.

---

## 📖 Giới thiệu

`ai-log` là công cụ tự động ghi lại các prompt bạn gửi cho AI coding assistant (Claude Code, Cursor, Copilot, Codex, Gemini, Antigravity, v.v.) và submit log lên server mỗi khi bạn `git push`.

**Repo này bổ sung:**
- ✅ Hỗ trợ **Windows** (PowerShell & CMD) cho toàn bộ hooks và scripts.
- ✅ Tích hợp **Antigravity** (`AI_TOOL_NAME=antigravity`).
- ✅ Cú pháp rõ ràng cho **cả hai nền tảng** trong mọi bước hướng dẫn.

---

## 🚀 Hướng dẫn cài đặt từng bước

### Bước 1 — Copy các folder vào repo của bạn
Copy toàn bộ các folder trong repo này và dán đè (thay thế) vào thư mục gốc trong repo dự án của bạn.

---

### Bước 2 — Tạo file `.env`
Trong repo **gốc của chương trình** (repo bạn muốn tích hợp AI-Log), đã có sẵn file `.env.example`. Hãy tạo một file `.env` mới dựa theo mẫu đó:

```bash
# Linux/macOS
cp .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
```

---

### Bước 3 — Tạo môi trường ảo Python (Virtual Environment)
Tạo `venv` trong thư mục gốc của repo:

```bash
# Linux/macOS
python3 -m venv .venv

# Windows (PowerShell hoặc CMD)
python -m venv .venv
```

Kích hoạt môi trường ảo:

```bash
# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

# Windows CMD
.venv\Scripts\activate.bat
```

---

### Bước 4 — Cài đặt dependencies
Cài đặt các thư viện cần thiết từ file `requirements.txt` của **repo chương trình gốc**:

```bash
# Linux/macOS
pip install -r requirements.txt

# Windows
pip install -r requirements.txt
```
> **Lưu ý:** Đảm bảo bạn đã kích hoạt `venv` ở Bước 3 trước khi chạy lệnh này.

---

### Bước 5 — Cài đặt Git hook (chỉ cần chạy 1 lần sau khi clone)
Script này sẽ tự động cài đặt `pre-push` hook vào thư mục `.git/hooks/` của repo, cho phép tự động submit log mỗi khi bạn `git push`.

```bash
# Linux/macOS
python3 scripts/setup_hooks.py

# Windows
python scripts/setup_hooks.py
```

✅ **Hoàn tất cài đặt!** Từ bây giờ, AI-Log đã hoạt động tự động ngầm.

---

## 🧪 Kiểm tra hoạt động

### Bước kiểm tra 1 — Sử dụng AI coding tool của bạn
Mở bất kỳ AI coding assistant được hỗ trợ (Claude Code, Cursor, Gemini, Antigravity, v.v.) và thực hiện một vài lệnh/prompt thông thường trong repo đã được tích hợp.

### Bước kiểm tra 2 — Xem file log
Bạn chỉ cần mở file `.ai-log/session.jsonl` lên để đọc. Nếu thấy file có ghi lại nội dung log dưới dạng JSON thì công cụ đang hoạt động đúng. ✅

### Bước kiểm tra 3 — Submit log thủ công

Thực hiện gửi log lên server để kiểm tra kết nối:

> **Lưu ý quan trọng:** Bạn cần kích hoạt môi trường ảo `.venv` trước khi chạy lệnh này cũng như trước mỗi lần thực hiện `git push` để đảm bảo các script được thực thi chính xác trong môi trường đã thiết lập.

```bash
# Linux/macOS
python3 scripts/submit_log.py

# Windows
python scripts/submit_log.py
```

Kết quả thành công sẽ hiển thị:
```
[ai-log] Submitted ...
```

---

## 🛠️ Danh sách AI tools được hỗ trợ

| AI Tool           | File cấu hình hook                |
|-------------------|-----------------------------------|
| Claude Code       | `.claude/settings.json`           |
| Cursor            | `.cursor/hooks.json`              |
| OpenAI Codex      | `.codex/hooks.json`               |
| Gemini CLI        | `.gemini/settings.json`           |
| GitHub Copilot    | `.github/hooks/hooks.json`        |
| **Antigravity** | `.agents/rules/log_hook.md`       |
