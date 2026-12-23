# Quản lý hóa đơn: tải và sử dụng

**[Tải bản mới nhất (3.7.0) — file zip](https://quanlyhoadon.alethen.com/tai/zip)** · trang chính thức: **[quanlyhoadon.alethen.com](https://quanlyhoadon.alethen.com/)**

App chỉ phát hành **một file zip**. Cách dùng, 3 bước:
1. Tải file `QuanLyHoaDon-3.7.0.zip`.
2. Chuột phải file zip › **Extract All** (Giải nén tất cả). Nên giải nén vào thư mục riêng, ví dụ `D:\QuanLyHoaDon`, không để trên Desktop.
3. Mở thư mục vừa giải nén, bấm đúp file `QuanLyHoaDon-3.7.0.exe`. Không cần cài đặt.

Đừng bấm đúp file exe ngay trong file zip khi chưa giải nén.

**Mở lần đầu:** app hiện màn hình **Kích hoạt miễn phí**. Bấm **Kích hoạt miễn phí** là dùng được ngay. App **hoàn toàn miễn phí**: ai thu tiền của bạn để có app này là lừa đảo, hãy báo tác giả ngay trên màn hình kích hoạt. Mạng công ty chặn thì bấm **Kích hoạt bằng điện thoại**, quét mã QR rồi gõ mã 20 ký tự hiện trên điện thoại.

**Chỉ tải app tại [quanlyhoadon.alethen.com](https://quanlyhoadon.alethen.com/).** Bản tải ở nơi khác có thể đã bị sửa; app sẽ báo "Bản không chính thức".

**Giới thiệu app:** xem trang trình chiếu [Quản lý hóa đơn làm được gì](https://quanlyhoadon.alethen.com/).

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
  Get-FileHash .\QuanLyHoaDon-3.7.0.zip
  Get-FileHash .\QuanLyHoaDon-3.7.0.exe
  ```
  Kết quả phải trùng mã SHA-256 sau:
  - file zip: `1fdb37f2a72243682867c1206582e9c8073658ec92b363068b70bed6856e0b05`
  - file exe (sau khi giải nén): `b8e9acafb29f318165d91489ad8a5208273e74d530afd344d82a090a4d7e6260`
- Trong app, trang **Giới thiệu và an toàn dữ liệu** ghi rõ app kết nối tới đâu và cách tự kiểm tra code.
- Nếu phần mềm diệt virus chặn hoặc xóa file, hãy quét trên VirusTotal rồi báo tác giả qua trang **Liên hệ** trong app.

## Sử dụng
- **Mở app:** bấm đúp file exe đã giải nén. Màn hình chờ hiện vài giây trong lúc app chuẩn bị, lần đầu có thể lâu hơn. Nên để thư mục app ở chỗ cố định, ví dụ `D:\QuanLyHoaDon`.
- **Dữ liệu:** hóa đơn, tờ khai, tài khoản và cài đặt nằm trên máy bạn, trong `%APPDATA%\quan-ly-hoa-don-local`. Xóa file exe hay tải file zip mới không làm mất dữ liệu. Mật khẩu cổng thuế được Windows mã hóa.
- **Cập nhật:** app tự kiểm tra bản mới mỗi lần mở và mỗi giờ. Có bản mới thì app hiện thông báo **Cần cập nhật app**, bấm **OK** để tải và cài; app tự mở lại bằng bản mới, dữ liệu giữ nguyên. Chưa cập nhật thì chưa dùng tiếp được.
- **Cần hỗ trợ:** vào **Liên hệ & góp ý** trong app. Tin nhắn tới thẳng tác giả.

App do cá nhân phát triển, không phải sản phẩm của cơ quan thuế.
