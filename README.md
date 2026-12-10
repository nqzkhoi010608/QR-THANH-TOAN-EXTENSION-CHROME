<div align="center">

<img src="./docs/images/readme-banner.png" alt="Sổ Tài Khoản QR Chuyển Khoản — Banner" width="100%" />

<br/>

# Sổ Tài Khoản QR Chuyển Khoản (VietQR · FT Reconciliation)

**Tiện ích Chrome Manifest V3 giúp lưu sổ tài khoản ngân hàng, tạo mã VietQR ngoại tuyến, tự sinh mã đối soát `FT + 8 số` không trùng lặp và tự động báo "Thanh toán hoàn thành!" qua SePay, Casso hoặc Gmail.**

<p>
  <img src="https://img.shields.io/badge/Chrome-Manifest%20V3-1d4ed8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/VietQR-NAPAS%20247-0b2259?style=for-the-badge" alt="VietQR NAPAS 247" />
  <img src="https://img.shields.io/badge/Đối%20soát-FT%20%2B%208%20số-059669?style=for-the-badge" alt="FT Reconciliation" />
  <img src="https://img.shields.io/badge/Version-1.3.5-2563eb?style=for-the-badge" alt="Version 1.3.5" />
  <img src="https://img.shields.io/badge/Mobile%20PWA-Android%20%26%20iOS-0ea5e9?style=for-the-badge" alt="Mobile PWA Android & iOS" />
</p>

**[📱 Mở Web App Mobile (Android / iOS)](https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/app/)** ·
**[🌐 Website Dự Án](https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/)** ·
**[📖 Hướng Dẫn Sử Dụng](https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/guide/)** ·
**[🔒 Chính Sách Bảo Mật](https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/privacy/)** ·
**[📜 Điều Khoản](https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/terms/)** ·
**[🐛 Báo Lỗi & Hỗ Trợ](https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/support/)**

</div>

---

## Tính năng nổi bật

- **Tạo mã VietQR chuẩn NAPAS 247 ngoại tuyến & trực tuyến**: Hoạt động với 40+ ngân hàng Việt Nam, vẽ mã QR ngay trên trình duyệt bằng JavaScript (hoặc tải thẻ chính thức `img.vietqr.io`), ghi nhớ số tiền & mẫu nội dung hay dùng cho từng tài khoản.
- **Mã đối soát `FT + 8 số` chống trùng lặp**: Sinh ngẫu nhiên bằng `crypto.getRandomValues` từ kho **100 triệu mã**, tự khóa chống cấp trùng kể cả khi bạn xóa nhật ký hiển thị, hỗ trợ biến mẫu (`{ft}`, `{toi}`, `{nguoinhan}`, `{ngay}`, `{thang}`) và xuất bảng đối chiếu `.csv` / `.json`.
- **Tự động xác nhận "Thanh toán hoàn thành!"**:
  - Kết nối realtime **SePay API**, **Casso API v2**, hoặc dùng **Google Apps Script đọc Email ngân hàng Gmail miễn phí** (`google-apps-script/bank-email-watcher.gs`).
  - Khi khớp mã `FTxxxxxxxx` và số tiền vào, tự động đóng dấu **`ĐÃ THANH TOÁN`** lên mã QR, phát âm báo ting-ting, gửi thông báo Chrome/Windows chạy ngầm và cập nhật nhật ký.
  - Hỗ trợ xác nhận **1 chạm (Hoàn thành / Hoàn tác)** ngay cả khi chưa kết nối API.
- **Web App PWA cho Android & iOS (iPhone / iPad)**: Chạy trực tiếp tại [`/app/`](https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/app/), hỗ trợ cài ra Màn hình chính, hoạt động ngoại tuyến nhờ Service Worker, chuẩn Safe Area (Dynamic Island / thanh Home iOS), chia sẻ ảnh QR qua Zalo/Messenger bằng `navigator.share` và quét Camera trực tiếp trên điện thoại.
- **1 Bộ Quét QR Thông Minh duy nhất**: Từ nút quét trên thanh công cụ hoặc dán ảnh `Ctrl+V`, hệ thống tự động nhận dạng mã QR là **QR Ngân hàng (VietQR)** để điền form thêm tài khoản, **Mã đồng bộ thiết bị (`VQSYNC2` / `VQR-XXXX-XXXX`)** để ghép nối, hay **Bản sao lưu JSON**.
- **Đồng bộ theo Mã Định Danh Thiết Bị (`VQR-XXXX-XXXX` & `VQSYNC2:`)**: Mỗi trình duyệt Laptop hay Mobile PWA tự cấp một **Mã định danh riêng**. Dán **Mã đồng bộ** hoặc quét **QR ghép đôi** giữa 2 thiết bị để đồng bộ toàn bộ *Tài khoản, Cài đặt, Nhật ký FT, Webhook SePay/Casso và Google Sheet Sync* chỉ trong 1 chạm (mã hóa AES-256-GCM, hỗ trợ PIN bảo vệ tuỳ chọn) — không cần nhập lại thủ công.
- **Cài đặt hệ thống tinh gọn cho Laptop & Mobile + Sao lưu JSON v4 Mã hóa 3 Lớp**:
  - Thiết kế lại 4 tab gọn thoáng (*Chung & QR*, *FT & Webhook*, *Sao lưu JSON*, *Thiết bị*) dùng công tắc Switch hiện đại, ẩn gọn các tuỳ chọn nâng cao ít dùng và giữ nút mắt ẩn/hiện mật khẩu rõ ràng.
  - Đóng gói nhị phân + bảng từ điển chuỗi + nén delta-varint mã FT + `deflate-raw` + Base85 (tổng dung lượng giảm ~80–90%+) và khóa nhiều lớp từ PBKDF2-SHA512 (310.000 vòng) + PBKDF2-SHA256 (120.000 vòng) + HKDF. Bắt buộc chính sách mật khẩu ≥ 12 ký tự (HOA, thường, số, ký tự ĐB) + tùy chọn Khóa Lớp 2, không lộ siêu dữ liệu ra file.
- **Tối ưu RAM & Hiệu suất mượt 60fps**: Bộ đệm ảnh LRU 40 mục PNG, tự đóng Tesseract WASM sau 12 giây nhàn rỗi, thu hồi canvas camera/scanner và xóa trắng bộ nhớ byte tạm (`wipeBytes`) ngay sau khi mã hóa/giải mã.
- **Đồng bộ đám mây tuỳ chọn**: Đồng bộ hai chiều ra **Google Sheet** (`google-apps-script/vietqr-sheet-sync.gs`, đồng bộ cả sổ TK, danh sách FT & thiết bị đã ghép đôi) hoặc sao lưu vào **Google Drive** cá nhân.
- **Phím tắt tăng tốc**: `Alt+Shift+Q` mở nhanh popup · `/` nhảy vào ô tìm kiếm · `Enter` mở ngay QR tài khoản đầu tiên.

---

## Quy trình đối soát & xác nhận thanh toán tự động

<div align="center">
  <img src="./docs/images/ft-flow-illustration.png" alt="Quy trình tạo QR, sinh mã FT và tự động xác nhận hoàn thành" width="100%" />
</div>

---

## Ảnh chụp thực tế & Minh họa giao diện

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/images/screen-tab.png" alt="Bảng điều khiển toàn màn hình" width="100%" />
      <br/><sub><b>Chế độ Toàn màn hình</b> — Bố cục thẻ ngân hàng 3 phân khu rõ ràng</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/images/screen-ledger.png" alt="Nhật ký đối soát mã FT" width="100%" />
      <br/><sub><b>Nhật ký đối soát mã FT</b> — Lọc trạng thái Chờ / Đã thanh toán &amp; xuất CSV</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/images/screen-qr-pending.png" alt="Hộp thoại tạo QR kèm mã FT" width="100%" />
      <br/><sub><b>Hộp thoại VietQR</b> — Hiển thị thanh theo dõi &amp; kiểm tra biến động số dư</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/images/screen-qr-paid.png" alt="Trạng thái đóng dấu đã thanh toán" width="100%" />
      <br/><sub><b>Thanh toán hoàn thành</b> — Tự động đóng dấu ĐÃ THANH TOÁN qua SePay</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/images/screen-settings.png" alt="Cài đặt hệ thống dạng Tab" width="100%" />
      <br/><sub><b>Cài đặt hệ thống chia Tab</b> — Rõ ràng, có tài liệu hướng dẫn liên thông Website</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/images/screen-backup.png" alt="Tải xuống và Tải lên file JSON" width="100%" />
      <br/><sub><b>Sao lưu &amp; Khôi phục JSON</b> — Tải dữ liệu/cài đặt về máy và nạp lên trình duyệt</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/images/screen-popup.png" alt="Cửa sổ Popup 440x600" width="100%" />
      <br/><sub><b>Cửa sổ Popup gọn 440×600</b> — Mở nhanh mọi lúc bằng <code>Alt+Shift+Q</code></sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/images/hero-illustration.png" alt="Minh họa bảo mật cục bộ VietQR" width="100%" />
      <br/><sub><b>Minh họa dự án</b> — Dữ liệu lưu cục bộ, chỉ đồng bộ khi người dùng bật</sub>
    </td>
  </tr>
</table>

---

## Cài đặt nhanh trên Chrome / Edge

1. Tải mã nguồn về máy (bấm **Code → Download ZIP** rồi giải nén, hoặc `git clone https://github.com/nqzkhoi010608/QR-THANH-TOAN-EXTENSION-CHROME.git`).
2. Mở `chrome://extensions` (hoặc `edge://extensions`), bật **Chế độ dành cho nhà phát triển (Developer mode)**.
3. Bấm **Tải tiện ích đã giải nén (Load unpacked)** → chọn thư mục gốc chứa file `manifest.json`.
4. Xem hướng dẫn thiết lập chi tiết **SePay / Casso / Gmail / Google Sheet** tại [Tài liệu Hướng dẫn Sử dụng](https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/guide/).

---

## Cấu trúc thư mục

```text
├── manifest.json                         # Cấu hình Chrome Extension Manifest V3
├── background.js                         # Service worker đồng bộ ngầm & giám sát FT
├── popup.html                            # Giao diện Popup & Toàn màn hình (?view=tab)
├── icons/                                # Bộ 4 icon QR Royal Sapphire (16/32/48/128px)
├── popup/                                # Các module giao diện (QR, FT Ledger, Scanner, Settings...)
├── shared/                               # Lưu trữ, ngân hàng, sinh mã FT, đồng bộ & Webhook monitor
├── google-apps-script/                   # Script đồng bộ Google Sheet & tự đọc Email NH Gmail
├── styles/ & fonts/                      # Giao diện Royal-Sapphire Blue & bộ font Inter
├── docs/                                 # Website tĩnh triển khai GitHub Pages (Trang chủ, Hướng dẫn, Pháp lý)
└── .github/ISSUE_TEMPLATE/               # Biểu mẫu Báo cáo lỗi & Khiếu nại/Hỗ trợ chuẩn GitHub
```

---

## Triển khai Website lên GitHub Pages

Sau khi đẩy mã nguồn lên kho `https://github.com/nqzkhoi010608/QR-THANH-TOAN-EXTENSION-CHROME`:
1. Vào **Settings → Pages** trên GitHub Repository.
2. Tại mục **Build and deployment**: chọn **Deploy from a branch** → nhánh `main` → thư mục **`/docs`** → bấm **Save**.
3. Sau 1–2 phút, website đầy đủ gồm Trang chủ, Hướng dẫn, Chính sách bảo mật, Điều khoản và Hỗ trợ sẽ chạy tại:
   `https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/`

---

## Báo lỗi, Hỗ trợ & Ủng hộ tác giả

- **Báo cáo lỗi / Khiếu nại / Đề xuất:** Tạo yêu cầu tại [GitHub Issues](https://github.com/nqzkhoi010608/QR-THANH-TOAN-EXTENSION-CHROME/issues/new/choose) hoặc điền biểu mẫu tại [Trang Hỗ trợ](https://nqzkhoi010608.github.io/QR-THANH-TOAN-EXTENSION-CHROME/support/).
- **Tác giả:** `NGUYEN MINH KHOI`
- **Mời tác giả một ly cà phê (tự nguyện):** Techcombank · STK `220868822222` · Chủ TK `NGUYEN MINH KHOI` · Nội dung `MOI CA PHE TAC GIA`.
