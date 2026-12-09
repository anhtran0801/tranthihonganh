---
description: Tự động đồng bộ các thay đổi lên GitHub repository khi chỉnh sửa dự án trên Antigravity.
---

# Quy tắc đồng bộ GitHub (Auto-Sync)

- Repository GitHub của dự án: `https://github.com/anhtran0801/tranthihonganh.git` (remote `origin`, nhánh `main`).
- Sau khi hoàn tất các chỉnh sửa file trong dự án này (trừ khi người dùng yêu cầu không đẩy lên GitHub), hãy tự động:
  1. Kiểm tra `git status` để chắc chắn chỉ stage các thay đổi liên quan đến dự án.
  2. Chạy `git add` và `git commit -m "<mô tả ngắn gọn thay đổi>"`.
  3. Chạy `git push origin main` để đồng bộ trực tiếp lên GitHub.
- Nếu cần lấy thay đổi mới nhất từ GitHub trước khi chỉnh sửa hoặc trước khi push bị lệch commit, hãy chạy `git pull --rebase origin main`.
