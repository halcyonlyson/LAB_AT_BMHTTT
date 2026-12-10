# LAB 5 – HÀM BĂM, CHỨNG CHỈ SỐ, BCRYPT

**Họ và tên:** Đinh Thị Thảo An  
**MSSV:** 1150080083  
**Học phần:** An toàn và Bảo mật thông tin

## 1. Giới thiệu

Bài thực hành xây dựng chương trình minh họa các hàm băm MD5, SHA-1, SHA-256 và SHA-512; kiểm tra tính toàn vẹn tệp tin bằng SHA-256; tạo chứng chỉ X.509 tự ký sử dụng RSA 2048 bit và SHA256withRSA; băm và xác minh mật khẩu bằng BCrypt. Ứng dụng sử dụng Java Swing và kết nối Microsoft SQL Server để lưu lịch sử băm, thông tin chứng chỉ và tài khoản có mật khẩu đã băm.

## 2. Công nghệ sử dụng

- Windows 11 (64-bit)
- OpenJDK 17
- Apache Maven
- Apache NetBeans IDE 31 và Java Swing
- Java Cryptography Architecture (`MessageDigest`, `KeyPairGenerator`, `X509Certificate`)
- BouncyCastle `bcprov-jdk18on` và `bcpkix-jdk18on` phiên bản `1.78.1`
- jBCrypt `0.4` (cost = 12)
- Microsoft SQL Server và SQL Server Management Studio (SSMS)
- Microsoft JDBC Driver `mssql-jdbc` phiên bản `12.8.1.jre11`

## 3. Nội dung thực hành

| Bài | Nội dung | Công nghệ |
|---|---|---|
| 5.1 | Băm văn bản, kiểm tra giá trị chuẩn và hiệu ứng tuyết lở | MD5, Java Swing |
| 5.2 | Băm văn bản và so sánh độ dài, giá trị băm | SHA-1, SHA-256, SHA-512 |
| 5.3 | Băm tệp, lưu tệp `.sha256`, kiểm tra MATCH và MISMATCH | SHA-256, Java File I/O |
| 5.4 | Tạo chứng chỉ tự ký, tính fingerprint, lưu PEM và kiểm tra chứng chỉ | X.509, RSA 2048 bit, SHA256withRSA, BouncyCastle |
| 5.5 | Băm, xác minh mật khẩu, đăng ký và đăng nhập SQL Server | BCrypt, JDBC |
| Tích hợp | Menu chính, kết nối SQL Server, lưu và xem lịch sử | Java Swing, JDBC, SQL Server |

Project Maven: `LAB5_HamBam`; package: `week_05`; lớp chạy chính: `week_05.frm_Menu`.

## 4. Hướng dẫn chạy

### 4.1. Chạy chương trình Java trong NetBeans

1. Mở NetBeans, chọn **File → Open Project** và mở thư mục `LAB5_HamBam` (chứa `pom.xml`).
2. Đảm bảo Maven đã tải đầy đủ các dependency `mssql-jdbc`, `bcprov-jdk18on`, `bcpkix-jdk18on` và `jbcrypt`.
3. Nhấp phải project → **Clean and Build** (`Shift + F11`), kiểm tra `BUILD SUCCESS`.
4. Để chạy riêng từng form, chọn **Run File** (`Shift + F6`).
5. Chọn **Run Project** (`F6`) để mở menu chính. Kết nối SQL Server trước khi kiểm thử các chức năng cần lưu dữ liệu.

### 4.2. Hàm băm MD5 và SHA

1. Mở `frm_MD5`, nhập `abc`, chọn **MD5 Hash** và đối chiếu kết quả `900150983cd24fb0d6963f7d28e17f72`.
2. Thử chuỗi `abd`, văn bản dài và chuỗi rỗng; kiểm tra kết quả luôn dài 32 ký tự HEX.
3. Mở `frm_SHA`, nhập `abc`, chọn **SHA Hash** và đối chiếu các giá trị chuẩn của SHA-1, SHA-256, SHA-512.
4. Thử `abd` và văn bản tiếng Việt có dấu; kiểm tra độ dài kết quả lần lượt là 40, 64 và 128 ký tự HEX.

### 4.3. Kiểm tra tính toàn vẹn tệp tin

1. Tạo tệp `hopdong.txt` (UTF-8) với nội dung: `Hợp đồng số 01/2026. Bên A trả cho bên B 10.000.000 đồng.`
2. Mở `frm_FileHash`, chọn **Choose File** → **File Hash** → **Save Hash** để tạo `hopdong.txt.sha256`.
3. Chọn **Verify Hash**, kiểm tra kết quả `MATCH`.
4. Sửa `10.000.000` thành `90.000.000`, lưu tệp và chọn **Verify Hash** để kiểm tra `MISMATCH`. Không lưu lại giá trị băm trong bước này.
5. Khôi phục nội dung ban đầu và kiểm tra lại kết quả `MATCH`.

### 4.4. Tạo chứng chỉ X.509

1. Mở `frm_SSL`, nhập các trường CN, O, OU, L, ST, C (CN mẫu: `lab5.local`).
2. Chọn **Generate Certificate**, kiểm tra Subject, Issuer, Serial, thời hạn, thuật toán ký và SHA-256 fingerprint.
3. Chọn **Save Certificate**, lưu `lab5_certificate.pem.txt` và đổi tên thành `lab5_certificate.crt`.
4. Mở chứng chỉ trên Windows, chọn tab **Details** để kiểm tra thông tin và thuật toán ký `sha256RSA`.
5. Tại thư mục chứa chứng chỉ, chạy:

   ```cmd
   certutil -dump lab5_certificate.crt
   ```

6. Bỏ trống CN và chọn **Generate Certificate** để kiểm tra thông báo lỗi. Chứng chỉ tự ký chỉ dùng cho thực hành, không cần cài vào Trusted Root.

### 4.5. Băm và xác minh mật khẩu BCrypt

1. Mở `frm_BCrypt`, nhập mật khẩu mẫu `MatKhau@123`, chọn **Hash Password** hai lần và đối chiếu hai chuỗi băm khác nhau do salt ngẫu nhiên.
2. Chọn **Verify Password** với mật khẩu đúng, sau đó đổi thành `MatKhau@124` và xác minh lại mà không băm lại mật khẩu.
3. Nhập `123`, chọn **Hash Password** để kiểm tra yêu cầu mật khẩu tối thiểu 8 ký tự.
4. Sau khi kết nối SQL Server từ menu chính, mở lại `frm_BCrypt`, nhập Username `sinhvien01` và mật khẩu mẫu, chọn **Register SQL**.
5. Chọn **Login SQL** với mật khẩu đúng và sai; kiểm tra kết quả đăng nhập tương ứng.

### 4.6. Kết nối SQL Server

1. Khởi động dịch vụ SQL Server, bật TCP/IP, đặt cổng `14333` và sử dụng SQL Server and Windows Authentication.
2. Trong SSMS, chạy lần lượt `03_SQL_SERVER/01_TAO_CSDL.sql` và `03_SQL_SERVER/02_TAO_TAI_KHOAN.sql` bằng tài khoản quản trị.
3. Database: `LAB5_HamBam`; tài khoản: `lab5_user`; các bảng: `dbo.HashHistory`, `dbo.PasswordUsers`, `dbo.CertificateHistory`.
4. Từ `frm_Menu`, mở **Kết nối SQL Server**, nhập Server `127.0.0.1`, Port `14333`, Database `LAB5_HamBam`, User `lab5_user` và mật khẩu đã cấu hình trên máy thực hành, chọn **Test Connection**.
5. Thực hiện lại Bài 5.1–5.5 từ menu trong cùng tiến trình Java để lưu dữ liệu.
6. Mở **Xem lịch sử băm** (`frm_LichSu`), chọn **Tải lại** để xem tối đa 50 bản ghi băm mới nhất.
7. Chạy `03_SQL_SERVER/03_KIEM_TRA.sql` trong SSMS để kiểm tra dữ liệu của ba bảng, đặc biệt xác nhận `PasswordUsers` chỉ lưu chuỗi BCrypt, không lưu mật khẩu gốc.

## 5. Kết quả thực hành và kiểm thử

| Chức năng | Nội dung kiểm thử | Kết quả ghi nhận |
|---|---|---|
| Môi trường và lớp dùng chung | Java, Maven, HashUtil, FileTextIO; Clean and Build | **PASS** |
| Kết nối SQL Server | `frm_KetNoiSQL` → Test Connection | **PASS** |
| MD5 | Chuỗi `abc`, `abd`, văn bản dài và chuỗi rỗng | **PASS** |
| SHA | Giá trị chuẩn của `abc`, thay đổi đầu vào và văn bản tiếng Việt có dấu | **PASS** |
| Toàn vẹn tệp tin | File Hash, Save Hash, Verify Hash; MATCH → MISMATCH → MATCH | **PASS** |
| Chứng chỉ X.509 | Generate Certificate, Save Certificate, kiểm tra bằng Windows và certutil; bỏ trống CN | **PASS** |
| BCrypt | Băm hai lần, xác minh đúng/sai mật khẩu, kiểm tra mật khẩu dưới 8 ký tự | **PASS** |
| Đăng ký và đăng nhập SQL | Register SQL, Login SQL đúng/sai mật khẩu | **PASS** |
| Menu và lịch sử | Run Project (`F6`), thực hiện lại các bài từ menu và xem `frm_LichSu` | **PASS** |
| SSMS | Truy vấn ba bảng và kiểm tra mật khẩu chỉ được lưu dưới dạng BCrypt | **PASS** |

