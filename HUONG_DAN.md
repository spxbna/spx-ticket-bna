# HƯỚNG DẪN ĐƯA "SPX Ticket BNA" LÊN GITHUB PAGES

Bộ file này là **trang bọc** để mọi người cài app ra màn hình điện thoại. App ticket thật (Apps Script v9) **không bị thay đổi**.

## Các file trong bộ

| File | Tác dụng |
|---|---|
| `index.html` | Trang cài đặt. Mở từ icon đã cài thì tự chuyển sang app ticket |
| `manifest.json` | Tên app, màu, icon |
| `sw.js` | Service worker tối thiểu để Chrome cho phép cài |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Icon cho Android |
| `apple-touch-icon.png` | Icon cho iPhone |
| `favicon.png` | Icon tab trình duyệt |

## PHẦN A. Đưa lên GitHub Pages (làm một lần, khoảng 5 phút)

### Bước 1. Tạo repository
1. Vào https://github.com và đăng nhập (chưa có tài khoản thì bấm **Sign up**).
2. Bấm dấu **+** ở góc trên bên phải, chọn **New repository**.
3. Điền:
   - **Repository name:** `spx-ticket-bna` (viết thường, không dấu, không khoảng trắng)
   - Chọn **Public** (tài khoản GitHub miễn phí chỉ bật Pages cho repo Public)
   - Có thể tick **Add a README file** để repo không bị trống
4. Bấm **Create repository**.

### Bước 2. Tải file lên
1. Giải nén file zip này ra máy tính.
2. Trong repository, bấm **Add file → Upload files**.
3. Mở thư mục đã giải nén, chọn **tất cả file bên trong** (không kéo cả thư mục), rồi kéo thả vào trang GitHub.
   - Các file phải nằm **ngay ở thư mục gốc** của repo (`index.html` nằm cùng cấp với `manifest.json`).
4. Kéo xuống cuối trang, bấm **Commit changes**.

### Bước 3. Bật GitHub Pages
1. Vào tab **Settings** của repository.
2. Menu bên trái, chọn **Pages**.
3. Mục **Build and deployment → Source**, chọn **Deploy from a branch**.
4. Mục **Branch**, chọn **main** và thư mục **/ (root)**, bấm **Save**.
5. Đợi 1 đến 2 phút, tải lại trang Pages. Sẽ hiện dòng **"Your site is live at ..."**.

Link của bạn sẽ có dạng:

```
https://<tên-tài-khoản-github>.github.io/spx-ticket-bna/
```

### Bước 4. Tự kiểm tra trước khi gửi mọi người
1. Mở link trên điện thoại của bạn bằng **Chrome (Android)** hoặc **Safari (iPhone)**.
2. Thấy trang cam có logo SPX và tên "SPX Ticket BNA" là đúng.
3. Cài app (xem Phần B), mở icon trên màn hình, đăng nhập tài khoản công ty và kiểm tra app ticket chạy bình thường.

## PHẦN B. Hướng dẫn gửi cho mọi người

Gửi link GitHub Pages ở trên kèm nội dung:

> Mở link bằng **Chrome (Android)** hoặc **Safari (iPhone)**, không mở trong SeaTalk/Zalo.
> Android: bấm nút **Cài đặt ứng dụng**.
> iPhone: bấm **Chia sẻ → Thêm vào Màn hình chính**.
> Đăng nhập bằng tài khoản Google công ty (@spxexpress.com).

## PHẦN C. Khi cần thay đổi sau này

**Đổi link Apps Script** (ví dụ triển khai lại ra link mới):
1. Vào repo trên GitHub, bấm file `index.html`, bấm biểu tượng **bút chì (Edit)**.
2. Tìm dòng `var APP_URL = "..."`, thay bằng link mới (kết thúc bằng `/exec`).
3. Bấm **Commit changes**. Đợi 1 đến 2 phút. Người đã cài **không phải cài lại**.

**Cập nhật code app ticket:** vào Apps Script, chọn **Triển khai → Quản lý bản triển khai → bút chì → Phiên bản mới → Triển khai**. Link giữ nguyên nên không cần sửa gì ở GitHub.

**Đổi icon:** thay các file ảnh cùng tên trong repo. Người đã cài có thể phải xóa icon cũ rồi thêm lại mới thấy icon mới.

## Lưu ý và giới hạn

- **Quyền truy cập:** app vẫn giới hạn trong tài khoản `@spxexpress.com`. Repo GitHub chỉ chứa link, không chứa dữ liệu ticket.
- **Thanh địa chỉ:** khi icon chuyển sang `script.google.com`, một số máy vẫn hiện thanh địa chỉ nhỏ phía trên. Đây là giới hạn của Apps Script, không phải lỗi.
- **Offline:** app không dùng được khi mất mạng (dữ liệu nằm trên Google Sheet).
- **iPhone:** bắt buộc dùng Safari. Chrome trên iPhone không thêm được app ra màn hình chính theo cách này.
- **Lỗi "Bạn cần quyền truy cập":** thường do đang đăng nhập sai tài khoản Google. Đăng xuất, đăng nhập lại bằng tài khoản công ty, hoặc mở bằng tab ẩn danh.
