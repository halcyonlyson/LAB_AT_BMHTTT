# LAB 4 – DIFFIE-HELLMAN VÀ TCP SOCKET

**Họ và tên:** Đinh Thị Thảo An  
**MSSV:** 1150080083  
**Học phần:** An toàn và Bảo mật thông tin

## 1. Giới thiệu

Bài thực hành xây dựng chương trình minh họa giao thức trao đổi khóa Diffie–Hellman giữa Alice và Bob, sử dụng khóa chung để mã hóa và giải mã DES. Chương trình mở rộng việc trao đổi khóa qua TCP Socket, truyền thông điệp mã hóa AES-GCM giữa Server và Client. Ứng dụng sử dụng Java Swing và kết nối Microsoft SQL Server để ghi nhận, tra cứu lịch sử thao tác.

## 2. Công nghệ sử dụng

- Windows 11 (64-bit)
- OpenJDK Temurin 17.0.16
- Apache Maven 3.9.13
- Apache NetBeans IDE 31 và Java Swing
- Java Cryptography Architecture / Java Cryptography Extension (Diffie–Hellman, SHA-256, DES-CBC, AES-GCM)
- Java TCP Socket (`Socket`, `ServerSocket`) và đa luồng
- Microsoft SQL Server và SQL Server Management Studio (SSMS)
- Microsoft JDBC Driver `mssql-jdbc` phiên bản `12.8.1.jre11`
- VMware Workstation, Ubuntu và mạng VMnet8 (NAT)

## 3. Nội dung thực hành

| Bài | Nội dung | Công nghệ |
|---|---|---|
| 4.1 | Alice và Bob – tạo cặp khóa, trao đổi khóa công khai, tính bí mật chung, đối chiếu vân tay SHA-256 và dẫn xuất khóa DES | Diffie–Hellman, Java Swing |
| 4.1 | DESCS – mã hóa bằng khóa Alice, giải mã bằng khóa Bob, lưu/mở bản mã và thử khóa sai | DES-CBC, Java Swing |
| 4.2 | Server – Client ở chế độ dòng lệnh, trao đổi khóa và truyền thông điệp mã hóa | TCP Socket, Diffie–Hellman, AES-GCM |
| 4.2 | Server – Client giao diện, xử lý Server trên luồng nền, kết nối và truyền nhận dữ liệu | Java Swing, ServerWorker |
| 4.2 | Chạy Server trên Windows và Client trên máy ảo Ubuntu | VMware NAT, TCP Socket |
| Tích hợp | Menu chính, kết nối SQL Server và lưu/xem lịch sử `dbo.EventHistory` | JDBC, SQL Server |

Project Maven: `LAB4_DHSocket`; package: `week_04`; lớp chạy chính: `week_04.frm_Menu`.

## 4. Hướng dẫn chạy

### 4.1. Chạy chương trình Java trong NetBeans

1. Mở NetBeans, chọn **File → Open Project** và mở thư mục `LAB4_DHSocket` (chứa `pom.xml`).
2. Đảm bảo Maven đã tải dependency `mssql-jdbc`.
3. Nhấp phải project → **Clean and Build** (`Shift + F11`), kiểm tra `BUILD SUCCESS`.
4. Để chạy riêng từng form hoặc lớp `socket_Server.java`, `socket_Client.java`, chọn **Run File** (`Shift + F6`).
5. Chọn **Run Project** (`F6`) để mở menu chính và chọn chức năng cần kiểm thử.

### 4.2. Trao đổi khóa Diffie–Hellman và mã hóa DES

1. Mở đồng thời form Alice và Bob.
2. Alice tạo khóa trước, sau đó Bob tạo khóa dựa trên tham số Diffie–Hellman của Alice.
3. Hai bên đọc khóa công khai của nhau bằng nút Key Display, chọn **Make Secret Key** và đối chiếu vân tay SHA-256.
4. Chọn **Encrypt Secret Key** trên cả hai form để dẫn xuất khóa DES. Thư mục `data_lab4` chứa `A.pub`, `B.pub`, `A.txt`, `B.txt`.
5. Mở DESCS, chọn **Open Alice's Key**, nhập bản rõ và chọn **Encrypt**.
6. Chọn **Open Bob's Key**, chọn **Decrypt** và đối chiếu bản rõ ban đầu.

### 4.3. Chạy TCP Socket Server – Client

1. Chạy `socket_Server.java` trước, sau đó chạy `socket_Client.java` trong hai tiến trình riêng; nhập thông điệp tại Client và nhập `exit` để thoát. Dừng Server dòng lệnh trước khi chạy giao diện.
2. Mở `frm_socket_Server`, nhập cổng `12345` và chọn **Start**.
3. Mở `frm_socket_Client`, nhập Server IP `127.0.0.1`, Port `12345` và chọn **Connect**.
4. Đối chiếu vân tay khóa AES của hai bên, nhập thông điệp rồi chọn **Send to Server**. Kiểm tra bản mã và bản rõ tại Server.
5. Chọn **Disconnect** trên Client trước khi chọn **Stop** trên Server.

### 4.4. Chạy bằng hai máy tính (sử dụng máy ảo)

1. Sử dụng máy thật Windows làm Server và máy ảo Ubuntu làm Client, kết nối qua VMware VMnet8 (NAT).
2. Kiểm tra Java 17 trên Ubuntu; build project và sao chép `LAB4_DHSocket-1.0-SNAPSHOT.jar` từ thư mục `target` sang máy ảo.
3. Khởi động Socket Server trên Windows tại cổng `12345`.
4. Trên Ubuntu, tại thư mục chứa JAR, chạy:

   ```bash
   java -cp LAB4_DHSocket-1.0-SNAPSHOT.jar week_04.frm_socket_Client
   ```

5. Nhập IP VMnet8 của Server (trong môi trường thực hành: `192.168.88.1`), Port `12345`, chọn **Connect** và gửi thông điệp. IP Ubuntu được DHCP cấp trong phiên chuẩn bị là `192.168.88.135`.
6. Đối chiếu vân tay khóa AES, bản mã và bản rõ trên hai máy. Nếu cần, cho phép TCP 12345 trong Windows Firewall chỉ trên mạng thực hành; không tắt toàn bộ Firewall.

### 4.5. Kết nối SQL Server

1. Khởi động dịch vụ SQL Server, bật TCP/IP và đặt cổng `14333`.
2. Trong SSMS, chạy lần lượt `01_Tao_CSDL.sql` và `02_Tao_User_SQL.sql`.
3. Database: `LAB4_DHSocket`; bảng lịch sử: `dbo.EventHistory`.
4. Từ `frm_Menu`, mở **Kết nối SQL Server**, nhập thông tin đăng nhập của máy thực hành và chọn **Test Connection**.
5. Thực hiện lại Bài 4.1 và 4.2 từ menu trong cùng tiến trình Java để ghi lịch sử.
6. Mở **Xem lịch sử** (`frm_LichSu`), chọn **Tải lại** để xem bản ghi.
7. Chạy `03_Kiem_Tra.sql` trong SSMS để xem 20 sự kiện gần nhất và tổng số sự kiện (`TotalEvents`).

## 5. Kết quả thực hành và kiểm thử

| Chức năng | Nội dung kiểm thử | Kết quả ghi nhận |
|---|---|---|
| Môi trường và lớp dùng chung | Java, Maven, CryptoUtil, LocalExchange, FileTextIO; Clean and Build | **PASS** |
| Kết nối SQL Server | `frm_KetNoiSQL` → Test Connection | **PASS** |
| Diffie–Hellman – Alice và Bob | Bob tạo khóa trước Alice; trao đổi đúng thứ tự; đối chiếu bí mật chung và vân tay SHA-256 | **PASS** |
| Dẫn xuất khóa DES | Tạo `A.txt`, `B.txt` và đối chiếu khóa | **PASS** |
| DESCS | Alice mã hóa, Bob giải mã; lưu/mở bản mã; thử khóa sai | **PASS** |
| TCP Socket dòng lệnh | Kết nối, đối chiếu vân tay AES, gửi và giải mã thông điệp | **PASS** |
| TCP Socket giao diện | Start, Connect, Send, Disconnect, Stop | **PASS** |
| Chuẩn bị máy ảo | Ubuntu nhận IP NAT, truy cập Internet và sao chép JAR | **PASS** |
| TCP Socket hai máy | Client Ubuntu gửi bản mã, Server Windows giải mã | **PASS** |
| Menu và lịch sử | Run Project (`F6`), kiểm thử từ menu và xem `frm_LichSu` | **PASS** |
| SSMS | Truy vấn `dbo.EventHistory` và kiểm tra `TotalEvents` | **PASS** |

