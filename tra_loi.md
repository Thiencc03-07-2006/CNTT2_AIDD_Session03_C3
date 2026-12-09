# Trả lời bài C3

## 1. Kết quả lệnh so báo cáo chung trước khi sửa
Chạy trong `todo-c3`:
```bash
node src/app.js 2026-12-11 | diff ban_luu.txt -
```
Kết quả (exit code `1`):
```text
11c11
< Sắp đến hạn (thứ Bảy – thứ Hai):
---
> Sắp đến hạn (thứ Bảy - thứ Hai):
```

## 2. Dòng khác biệt được phát hiện
- Dòng 11 của báo cáo chung bị sai ký tự gạch nối trong tiêu đề phần Sắp đến hạn:
  - Bản lưu (`ban_luu.txt`): `Sắp đến hạn (thứ Bảy – thứ Hai):` (dùng en-dash `–`)
  - Đầu ra thực tế trước sửa: `Sắp đến hạn (thứ Bảy - thứ Hai):` (dùng dấu gạch ngang thường `-`)

## 3. Dòng code đã sửa trong `src/report.js`
- Dòng **24** trong `src/report.js`:
  - Trước sửa: `const SOON_TITLE = 'Sắp đến hạn (thứ Bảy - thứ Hai):';`
  - Sau sửa: `const SOON_TITLE = 'Sắp đến hạn (thứ Bảy – thứ Hai):';`
- Phần dùng chung (`line` và `SOON_TITLE` cho cả `weeklyReport` và `personalReport`) được giữ nguyên.

## 4. Kết quả lệnh so sau khi sửa
Chạy lại:
```bash
node src/app.js 2026-12-11 | diff ban_luu.txt -
```
- Lệnh không in ra gì.
- Exit code: `0`.

## 5. Kết quả kiểm tra báo cáo riêng của Bình
Chạy:
```bash
node src/app.js 2026-12-11 Bình
```
Kết quả:
```text
Báo cáo tuần của Bình đến 11/12/2026
Quá hạn: 0
Sắp đến hạn (thứ Bảy – thứ Hai):
- Chuẩn bị demo · Bình · 14/12
```
Báo cáo riêng của Bình hoạt động bình thường, lọc đúng việc của Bình và dùng chung `SOON_TITLE` cùng `line`.

## 6. Kết quả commit và trạng thái Git cuối cùng
- `git log --oneline`:
  ```text
  e3225d2 Bước 1: giữ nguyên kết quả báo cáo và gom phần dùng chung
  73f5642 Báo cáo riêng: quá hạn và sắp đến hạn (4/4 test)
  ```
- `git status --short`: không in gì (working tree sạch).
- `npm test`: 4/4 test qua (`pass 4`, `fail 0`).
