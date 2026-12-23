# Quản lý hóa đơn: tải và sử dụng

**[Tải bản mới nhất (3.5.2)](https://github.com/athelen-nqtp/quan-ly-hoa-don-update/releases/latest/download/QuanLyHoaDon-3.5.2.exe)**

Bạn chỉ cần tải một file `QuanLyHoaDon-3.5.2.exe` rồi bấm đúp để mở. Không cần giải nén, không cần cài đặt.

**Máy không cho tải file .exe** (máy công ty, trình duyệt chặn): **[tải bản zip](https://github.com/athelen-nqtp/quan-ly-hoa-don-update/releases/latest/download/QuanLyHoaDon-3.5.2.zip)**, chuột phải vào file zip › **Extract All** (Giải nén tất cả), rồi bấm đúp file `QuanLyHoaDon-3.5.2.exe` vừa giải nén ra. File exe trong zip giống hệt file exe tải trực tiếp, cùng mã SHA-256 ghi bên dưới.

**Giới thiệu app:** xem trang trình chiếu [Quản lý hóa đơn làm được gì](https://athelen-nqtp.github.io/quan-ly-hoa-don-update/gioi-thieu/).

## Khi tải về bị cảnh báo

App miễn phí, do cá nhân phát triển, và **chưa mua chữ ký số thương mại**. Vì vậy Windows và trình duyệt ghi "Publisher: Unknown" và cảnh báo file "không phổ biến". Đây là cảnh báo chung cho mọi phần mềm chưa ký số, **không phải phát hiện virus**.

**Trên Edge** (hiện "Make sure you trust … before you open it"):
1. Bấm mũi tên **⌄** cạnh nút Delete, chọn **Keep** (Giữ lại).
2. Nếu Edge hỏi thêm, bấm **Show more** rồi **Keep anyway**.

**Trên Chrome** (hiện "file không thường được tải xuống"):
- Mở danh sách tải xuống, bấm vào file, chọn **Giữ lại** (Keep).

**Khi mở file lần đầu** (hiện "Windows protected your PC"):
- Bấm **More info** (Thông tin thêm), rồi **Run anyway** (Vẫn chạy).

**Khi Windows Security báo "Unauthorized changes blocked / Controlled folder access blocked …"**
(máy bật tính năng chống mã độc tống tiền):
- Nên để file app trong một thư mục riêng, ví dụ `D:\QuanLyHoaDon` hoặc `C:\QuanLyHoaDon`, không để trên Desktop hoặc trong Documents. Tạo lối tắt ra Desktop nếu cần.
- Hoặc cho phép app: Windows Security › Virus & threat protection › Ransomware protection › **Allow an app through Controlled folder access** › **Add an allowed app** › **Recently blocked apps**, chọn QuanLyHoaDon.
- Dữ liệu của app nằm trong AppData nên không bị ảnh hưởng.

Mỗi máy chỉ phải làm vậy một lần cho mỗi file tải về. Bản cập nhật tải trong app không bị cảnh báo này.

## Muốn chắc chắn file an toàn
- **Quét virus:** tải file lên https://www.virustotal.com, hơn 60 phần mềm diệt virus cùng kiểm tra.
- **Kiểm tra file đúng của tác giả:** mở PowerShell trong thư mục chứa file và chạy:
  ```
  Get-FileHash .\QuanLyHoaDon-3.5.2.exe
  ```
  Kết quả phải trùng mã SHA-256 sau:
  `02904c55e886a2543ad96eae5d0a9c8849498340c5618cd284a9171d2ebd3158`
- Trong app, trang **Giới thiệu và an toàn dữ liệu** ghi rõ app kết nối tới đâu và cách tự kiểm tra code.
- Nếu phần mềm diệt virus chặn hoặc xóa file, hãy quét trên VirusTotal rồi báo tác giả qua trang **Liên hệ** trong app.

## Sử dụng
- **Mở app:** bấm đúp file exe. Màn hình chờ hiện vài giây trong lúc app tự giải nén, lần đầu có thể lâu hơn. Nên để file ở chỗ cố định, ví dụ Desktop hoặc `D:\QuanLyHoaDon`.
- **Dữ liệu:** hóa đơn, tờ khai, tài khoản và cài đặt nằm trên máy bạn, trong `%APPDATA%\quan-ly-hoa-don-local`. Xóa file exe hay tải file mới không làm mất dữ liệu. Mật khẩu cổng thuế được Windows mã hóa.
- **Cập nhật:** khi có bản mới, app báo "Có bản mới" ở góc dưới thanh bên. Bấm **Tải và cài**, app tự mở lại bằng bản mới. Có nút quay về bản trước nếu cần.
- **Cần hỗ trợ:** vào **Liên hệ & góp ý** trong app. Tin nhắn tới thẳng tác giả.

App do cá nhân phát triển, không phải sản phẩm của cơ quan thuế.
