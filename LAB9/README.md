# LAB 10 – Remote DNS Cache Poisoning với pfSense

## 1. Thông tin sinh viên
- **Họ và tên:** Đinh Thị Thảo An
- **Mã số sinh viên:** 1150080083
- **Lớp:** 11DHCNPM1
- **Môn học:** An toàn hệ thống thông tin

## 2. Tên bài Lab
**LAB 10: Remote DNS Cache Poisoning trong môi trường pfSense cô lập**

## 3. Nội dung đã thực hiện
- Kế thừa mô hình mạng pfSense trên VMware Workstation, tạo snapshot và bổ sung mạng **ATTACKNET (VMnet9)** với dải địa chỉ `10.10.0.0/24` và interface pfSense `10.10.0.1/24`.
- Chuyển Kali Linux khỏi DNSLAB (VMnet7) sang ATTACKNET (VMnet9), cấu hình địa chỉ IP `10.10.0.200/24` và gateway `10.10.0.1`.
- Thiết lập firewall rules phục vụ DNS và HTTP hợp lệ, bảo vệ mạng LAN, MGMT và duy trì chính sách cô lập DNSLAB, ATTACKNET.
- Kế thừa các máy **DNS-SERVER** (`10.9.0.10`), **VICTIM** (`10.9.0.100`), **APP-TEST** (`172.16.6.20`) và **DMZ-WEB** (`172.16.6.10`); bổ sung thư viện dnspython trên DNS-SERVER và APP-TEST.
- Sao lưu cấu hình BIND9 của LAB trước, thiết lập baseline với forward zone `example.lab10.test` và sử dụng BIND9 trên APP-TEST làm authoritative DNS thay thế.
- Kiểm tra phân giải DNS và truy cập website hợp lệ từ VICTIM bằng dig, resolvectl và curl; quan sát lưu lượng DNS trên Kali và DNS-SERVER bằng tcpdump.
- Phân tích gói DNS hợp lệ bằng Wireshark; tìm hiểu nguyên lý resolver mô phỏng, bản ghi NS, Glue A và cơ chế kiểm tra bailiwick.
- Kiểm tra recursion ACL, source-port randomization và cấu hình DNSSEC trên BIND9; tổng hợp báo cáo và trả lời 12 câu hỏi phân tích.

## 4. Kết quả thực hiện
- Đã bổ sung interface ATTACKNET trên pfSense và chuyển Kali sang VMnet9. Kali nhận đúng địa chỉ IP `10.10.0.200/24` và nhận diện được gateway qua ARP; ICMP không nhận được phản hồi.
- Đã thiết lập các quy tắc firewall bảo vệ LAN, MGMT và cô lập mạng. Chưa hoàn thành toàn bộ các ngoại lệ firewall phục vụ pha mô phỏng theo phần C.4 của tài liệu.
- Đã kiểm thử baseline thành công: tên miền `www.example.lab10.test` được phân giải về `172.16.6.10` và website hợp lệ trên DMZ-WEB trả về `HTTP/1.1 200 OK`.
- Sử dụng BIND9 trên APP-TEST thay cho script AUTH-DNS/RELAY gốc trong giai đoạn baseline do điều kiện kiểm tra cổng nguồn cố định của script chưa tương thích với cơ chế lựa chọn cổng nguồn ngẫu nhiên của BIND9.
- Trong các ảnh bắt gói, lưu lượng DNS giữa DNS-SERVER và AUTH-DNS được ghi nhận trên DNS-SERVER, không xuất hiện trong ảnh capture trên Kali. Kết quả minh họa khả năng phân đoạn mạng; chưa xác nhận thiết lập tương đương Promiscuous Mode = Deny của VirtualBox.
- Đã phân tích phản hồi DNS hợp lệ bằng Wireshark với Transaction ID `0xed75`, bản ghi A, TTL 60 giây và địa chỉ IP `172.16.6.10`.
- Đã kiểm tra cơ chế source-port randomization của BIND9 thông qua ba cổng nguồn UDP khác nhau (`46759`, `54695`, `38139`); kiểm tra cấu hình recursion ACL và DNSSEC validation ở chế độ `auto`, ngoại trừ namespace thử nghiệm nội bộ.
- Chưa hoàn thành thực nghiệm resolver mô phỏng, Remote DNS Cache Poisoning và phân tích cache sau mô phỏng (phần F–G–H); chưa có minh chứng log PENDING/HIT/CACHE, forged response hoặc chuyển hướng VICTIM đến Fake Site. Chưa kiểm chứng quá trình khôi phục sau tấn công.
- Đã hoàn thiện báo cáo trong phạm vi kết quả thực tế đạt được và trả lời đầy đủ 12 câu hỏi phân tích. Môi trường sử dụng VMware Workstation, pfSense 2.7.2, Ubuntu 26.04.1 LTS và Kali Linux.
