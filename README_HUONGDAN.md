# Hướng dẫn build iOS IPA FREE (không tốn RAM/CPU laptop)

Toàn bộ việc build chạy trên **macOS runner của GitHub** (cloud).
Laptop bro chỉ cần push code, KHÔNG build gì cả.

## Bước 1 — Tạo repo PUBLIC trên GitHub
1. Vào https://github.com/new
2. Đặt tên repo (vd: flutter_ios), chọn **Public** (bắt buộc để free unlimited).
3. KHÔNG cần upload file, chỉ tạo repo trống.

## Bước 2 — Push code từ ổ E lên GitHub
Mở PowerShell, chạy:

```powershell
cd E:\flutter_ios
git remote add origin https://github.com/<TEN_BAN>/<TEN_REPO>.git
git push -u origin main
```

(Thay `<TEN_BAN>` và `<TEN_REPO>` bằng của bro.)

## Bước 3 — Lấy file IPA
1. Vào tab **Actions** của repo trên GitHub.
2. Workflow **Build iOS IPA (Free)** tự chạy khi push.
   Muốn chạy tay: bấm **Run workflow**.
3. Chờ ~10-15 phút (lần đầu lâu hơn do cài Flutter).
4. Xong, tải file IPA ở mục **Artifacts** (tên: `flutter_ios_ipa`).

## Lưu ý
- IPA build ra là **unsigned** (không cần Apple Developer).
- Muốn cài lên iPhone: dùng **Sideloadly** / **AltStore** / **TrollStore**.
- Repo để **Private** sẽ bị tính phút (free 2000 phút/tháng), nên để **Public** cho unlimited.

## Chỉnh sửa app
Sửa code trong `E:\flutter_ios\lib\main.dart`, rồi:
```powershell
cd E:\flutter_ios
git add -A
git commit -m "update app"
git push
```
Workflow tự build IPA mới.