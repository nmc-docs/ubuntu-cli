---
sidebar_position: 8
---

# Quản lý Port và Firewall

> Tài liệu hướng dẫn sử dụng Ubuntu Command Line để quản lý cổng mạng (Port), tiến trình (Process), Firewall và xử lý các vấn đề liên quan đến kết nối mạng trên Ubuntu Server.
>
> **Đối tượng:** Ubuntu Server 20.04 / 22.04 / 24.04 / 26.04  
> **Mức độ:** Cơ bản đến nâng cao  
> **Quyền thực thi:** Một số lệnh yêu cầu `sudo`.

---

## 1. Tổng quan về Port và Firewall

### 1.1. Port là gì?

Port (cổng mạng) là một số định danh được sử dụng để phân biệt các dịch vụ hoặc ứng dụng đang giao tiếp qua mạng trên cùng một địa chỉ IP.

Ví dụ:

| Port  | Dịch vụ thường sử dụng          |
| ----- | ------------------------------- |
| 22    | SSH                             |
| 25    | SMTP                            |
| 53    | DNS                             |
| 80    | HTTP                            |
| 443   | HTTPS                           |
| 3306  | MySQL                           |
| 5432  | PostgreSQL                      |
| 6379  | Redis                           |
| 27017 | MongoDB                         |
| 3000  | Node.js / NestJS                |
| 8080  | HTTP Alternative                |
| 9000  | PHP-FPM hoặc ứng dụng tùy chỉnh |

Port có giá trị từ `0` đến `65535`.

Có ba nhóm port:

- **Well-known Ports:** 0–1023.
- **Registered Ports:** 1024–49151.
- **Dynamic / Private Ports:** 49152–65535.

Lưu ý: Đây là phân loại theo quy ước, không có nghĩa một ứng dụng không thể sử dụng port ngoài nhóm thường dành cho nó.

### 1.2. TCP và UDP

Hai giao thức truyền tải phổ biến:

**TCP (Transmission Control Protocol)**

- Thiết lập kết nối trước khi truyền dữ liệu.
- Đảm bảo dữ liệu được truyền theo thứ tự.
- Thường được sử dụng cho HTTP, HTTPS, SSH, MySQL, Redis.

**UDP (User Datagram Protocol)**

- Không cần thiết lập kết nối trước.
- Không đảm bảo dữ liệu đến nơi hoặc đúng thứ tự.
- Thường được sử dụng cho DNS, DHCP, VoIP, streaming.

Một port TCP và UDP có thể tồn tại đồng thời trên cùng một số port.

Ví dụ:

```bash
TCP 8080
UDP 8080
```

Đây là hai endpoint khác nhau.

### 1.3. Port Binding

Một ứng dụng cần bind vào địa chỉ IP và port để nhận kết nối.

Ví dụ:

```bash
0.0.0.0:3000
127.0.0.1:3000
192.168.1.10:3000
```

Ý nghĩa:

| Địa chỉ        | Ý nghĩa                                                  |
| -------------- | -------------------------------------------------------- |
| `127.0.0.1`    | Chỉ nhận kết nối từ localhost                            |
| `0.0.0.0`      | Nhận kết nối trên tất cả IPv4 interfaces                 |
| `192.168.1.10` | Chỉ nhận kết nối qua IP interface tương ứng              |
| `::`           | Wildcard IPv6, tùy cấu hình hệ thống có thể nhận cả IPv4 |

Ví dụ trong NestJS:

```typescript
await app.listen(3000, "127.0.0.1");
```

Chỉ có thể truy cập từ chính server.

```typescript
await app.listen(3000, "0.0.0.0");
```

Có thể nhận kết nối từ các interface mạng khác, nếu firewall và các lớp mạng cho phép.

**Lưu ý:** Bind vào `0.0.0.0` không đồng nghĩa port chắc chắn truy cập được từ Internet.

---

## 2. Kiểm tra Port đang hoạt động

### 2.1. Sử dụng lệnh `ss`

`ss` (Socket Statistics) là công cụ hiện đại để kiểm tra socket và port trên Linux.

#### Kiểm tra tất cả port đang LISTEN

```bash
sudo ss -tulnp
```

Ý nghĩa các tham số:

| Tham số | Ý nghĩa                                            |
| ------- | -------------------------------------------------- |
| `-t`    | Hiển thị TCP                                       |
| `-u`    | Hiển thị UDP                                       |
| `-l`    | Chỉ hiển thị socket LISTEN                         |
| `-n`    | Hiển thị port dạng số, không phân giải tên dịch vụ |
| `-p`    | Hiển thị process đang sử dụng socket               |

Ví dụ kết quả:

```text
Netid State  Local Address:Port  Peer Address:Port Process
tcp   LISTEN 0.0.0.0:22          0.0.0.0:*         users:(("sshd",pid=1000,fd=3))
tcp   LISTEN 0.0.0.0:80          0.0.0.0:*         users:(("nginx",pid=1200,fd=6))
tcp   LISTEN 0.0.0.0:443         0.0.0.0:*         users:(("nginx",pid=1200,fd=7))
tcp   LISTEN 127.0.0.1:3000      0.0.0.0:*         users:(("node",pid=1500,fd=21))
```

Trong đó:

- `LISTEN`: Đang chờ kết nối.
- `0.0.0.0:80`: Đang lắng nghe port 80 trên tất cả IPv4 interfaces.
- `127.0.0.1:3000`: Chỉ lắng nghe trên localhost.
- `pid=1500`: Process ID của ứng dụng.

#### Kiểm tra riêng TCP

```bash
sudo ss -tlnp
```

#### Kiểm tra riêng UDP

```bash
sudo ss -ulnp
```

#### Kiểm tra tất cả kết nối TCP

```bash
sudo ss -tnp
```

Lệnh này hiển thị cả kết nối đang thiết lập, thay vì chỉ các port LISTEN.

#### Kiểm tra một port cụ thể

Ví dụ kiểm tra port 3000:

```bash
sudo ss -tulnp | grep ':3000'
```

Kiểm tra port 80:

```bash
sudo ss -tulnp | grep ':80'
```

Kiểm tra nhiều port:

```bash
sudo ss -tulnp | grep -E ':(3000|8080|443)\b'
```

#### Kiểm tra kết nối TCP ESTABLISHED

```bash
sudo ss -tnp state established
```

Một số trạng thái TCP thường gặp:

| State      | Ý nghĩa                            |
| ---------- | ---------------------------------- |
| LISTEN     | Đang chờ kết nối                   |
| ESTAB      | Kết nối đã thiết lập               |
| TIME-WAIT  | Đang chờ kết thúc hoàn toàn        |
| CLOSE-WAIT | Đầu bên kia đã đóng kết nối        |
| SYN-SENT   | Đang gửi yêu cầu thiết lập kết nối |
| SYN-RECV   | Đang chờ hoàn tất handshake        |

---

### 2.2. Sử dụng `lsof`

`lsof` (List Open Files) cho phép xem các file và socket đang được process sử dụng.

Cài đặt:

```bash
sudo apt update
sudo apt install lsof -y
```

#### Kiểm tra process sử dụng port

```bash
sudo lsof -i :3000
```

Ví dụ:

```text
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
node    1500 root   21u  IPv4 123456      0t0  TCP *:3000 (LISTEN)
```

#### Chỉ kiểm tra TCP

```bash
sudo lsof -iTCP:3000
```

#### Chỉ kiểm tra UDP

```bash
sudo lsof -iUDP:3000
```

#### Chỉ hiển thị socket LISTEN

```bash
sudo lsof -iTCP:3000 -sTCP:LISTEN
```

#### Kiểm tra các port của một process

```bash
sudo lsof -Pan -p 1500 -i
```

Trong đó:

- `-p`: PID của process.
- `-P`: Không chuyển port thành tên dịch vụ.
- `-n`: Không phân giải hostname.

---

## 3. Quản lý Process chiếm Port

Khi một ứng dụng đang sử dụng port, bạn không thể khởi chạy ứng dụng khác bind vào cùng địa chỉ IP và port với giao thức tương ứng.

Ví dụ:

```text
Error: listen EADDRINUSE: address already in use :::3000
```

Điều này có nghĩa port 3000 đang được sử dụng.

### 3.1. Tìm PID đang chiếm port

```bash
sudo lsof -i :3000
```

Hoặc:

```bash
sudo ss -tulnp | grep ':3000'
```

### 3.2. Kill process theo PID

Giả sử PID là 1500:

```bash
sudo kill 1500
```

Lệnh này gửi tín hiệu `SIGTERM`, yêu cầu process kết thúc một cách bình thường.

Nếu process không chịu dừng:

```bash
sudo kill -9 1500
```

`-9` tương ứng `SIGKILL`, buộc process kết thúc ngay lập tức.

**Khuyến nghị:** Ưu tiên `kill` thông thường. Chỉ sử dụng `kill -9` khi thực sự cần thiết.

### 3.3. Kill process theo Port

Sử dụng `fuser`:

Cài đặt:

```bash
sudo apt install psmisc -y
```

Kiểm tra process sử dụng port:

```bash
sudo fuser -v 3000/tcp
```

Kill process sử dụng port:

```bash
sudo fuser -k 3000/tcp
```

Đối với UDP:

```bash
sudo fuser -k 3000/udp
```

Lưu ý: `fuser -k` có thể kết thúc process quan trọng. Hãy kiểm tra process trước khi thực hiện.

### 3.4. Kill theo tên process

Ví dụ kill tất cả process Python:

```bash
sudo pkill python
```

Kill process Python 3:

```bash
sudo pkill python3
```

Kill theo tên process với độ chính xác hơn:

```bash
sudo pkill -f 'python app.py'
```

Kiểm tra trước khi kill:

```bash
ps aux | grep python
```

**Cảnh báo:** Không nên kill process theo tên nếu chưa biết nó thuộc ứng dụng hoặc dịch vụ nào.

### 3.5. Quản lý process bằng `systemctl`

Nếu process thuộc một systemd service, nên quản lý bằng `systemctl` thay vì kill trực tiếp.

Kiểm tra trạng thái:

```bash
sudo systemctl status nginx
```

Dừng service:

```bash
sudo systemctl stop nginx
```

Khởi động service:

```bash
sudo systemctl start nginx
```

Khởi động lại service:

```bash
sudo systemctl restart nginx
```

Reload cấu hình:

```bash
sudo systemctl reload nginx
```

Tự khởi động cùng hệ thống:

```bash
sudo systemctl enable nginx
```

Tắt tự khởi động:

```bash
sudo systemctl disable nginx
```

---

## 4. Kiểm tra kết nối mạng đến Port

Sau khi ứng dụng đã LISTEN trên port, bạn cần kiểm tra khả năng kết nối.

### 4.1. Sử dụng `nc` (Netcat)

Cài đặt:

```bash
sudo apt install netcat-openbsd -y
```

Kiểm tra kết nối đến localhost:

```bash
nc -zv 127.0.0.1 3000
```

Kiểm tra kết nối đến server khác:

```bash
nc -zv 103.130.219.254 8080
```

Kiểm tra nhiều port:

```bash
nc -zv 103.130.219.254 80 443 8080
```

Ý nghĩa:

- `-z`: Chỉ kiểm tra kết nối, không gửi dữ liệu.
- `-v`: Hiển thị thông tin chi tiết.

Kết quả thành công:

```text
Connection to 127.0.0.1 3000 port [tcp/*] succeeded!
```

Kết quả thất bại:

```text
nc: connect to 127.0.0.1 port 3000 (tcp) failed: Connection refused
```

### 4.2. Sử dụng `curl`

Kiểm tra HTTP:

```bash
curl http://localhost:3000
```

Kiểm tra HTTP response headers:

```bash
curl -I http://localhost:3000
```

Kiểm tra API:

```bash
curl -v http://localhost:3000/api/v1
```

Kiểm tra HTTPS:

```bash
curl -Iv https://example.com
```

Các tham số hữu ích:

| Tham số               | Ý nghĩa                                 |
| --------------------- | --------------------------------------- |
| `-I`                  | Chỉ lấy HTTP headers                    |
| `-v`                  | Hiển thị thông tin kết nối chi tiết     |
| `-k`                  | Bỏ qua kiểm tra chứng chỉ SSL           |
| `-L`                  | Tự động theo redirect                   |
| `--connect-timeout 5` | Timeout khi thiết lập kết nối là 5 giây |
| `-X POST`             | Sử dụng HTTP POST                       |

---

## 5. Firewall trên Ubuntu

### 5.1. Firewall là gì?

Firewall (tường lửa) là hệ thống kiểm soát lưu lượng mạng ra vào máy chủ.

Firewall có thể quyết định:

- Cho phép kết nối vào port nào.
- Chặn kết nối vào port nào.
- Cho phép kết nối từ IP nào.
- Chặn kết nối từ IP nào.
- Kiểm soát TCP, UDP và các giao thức mạng khác.

Ví dụ:

```text
Internet
   |
   |
Firewall
   |
   |---- Port 22   -> Allow SSH
   |
   |---- Port 80   -> Allow HTTP
   |
   |---- Port 443  -> Allow HTTPS
   |
   |---- Port 3000 -> Deny
   |
Ubuntu Server
```

### 5.2. Các công cụ Firewall trên Ubuntu

Ubuntu có một số công cụ quản lý firewall:

| Công cụ   | Mô tả                                         |
| --------- | --------------------------------------------- |
| UFW       | Công cụ quản lý firewall đơn giản, dễ sử dụng |
| iptables  | Công cụ quản lý các rule Netfilter            |
| nftables  | Framework firewall hiện đại của Linux         |
| Netfilter | Hệ thống xử lý packet nằm trong Linux Kernel  |

#### Nên sử dụng công cụ nào?

**UFW:**

- Phù hợp với người quản trị Ubuntu Server.
- Cú pháp đơn giản.
- Dễ quản lý port, IP và protocol.
- Phù hợp với phần lớn VPS thông thường.

**iptables:**

- Phù hợp với các hệ thống có cấu hình firewall phức tạp.
- Có khả năng kiểm soát packet chi tiết.
- Vẫn được sử dụng rộng rãi trong nhiều hệ thống.

**nftables:**

- Framework firewall hiện đại.
- Là hướng phát triển thay thế iptables.
- Hỗ trợ cấu hình rule phức tạp.

Trong tài liệu này, UFW sẽ là công cụ chính được sử dụng.

---

## 6. Quản lý Firewall bằng UFW

### 6.1. Kiểm tra UFW đã cài đặt chưa

```bash
sudo ufw version
```

Nếu chưa cài đặt:

```bash
sudo apt update
sudo apt install ufw -y
```

### 6.2. Kiểm tra trạng thái Firewall

```bash
sudo ufw status
```

Ví dụ:

```text
Status: inactive
```

Nghĩa là UFW hiện chưa được bật.

Kiểm tra chi tiết:

```bash
sudo ufw status verbose
```

Kiểm tra các rule kèm số thứ tự:

```bash
sudo ufw status numbered
```

Ví dụ:

```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 443/tcp                    ALLOW IN    Anywhere
```

### 6.3. Enable Firewall

Trước khi bật UFW trên VPS, phải đảm bảo SSH đã được cho phép.

```bash
sudo ufw allow 22/tcp
```

Sau đó bật firewall:

```bash
sudo ufw enable
```

Kiểm tra:

```bash
sudo ufw status
```

**CẢNH BÁO QUAN TRỌNG:**

Nếu bật UFW mà chưa cho phép SSH, bạn có thể mất quyền truy cập VPS qua SSH.

Nếu SSH sử dụng port khác 22, ví dụ 2222:

```bash
sudo ufw allow 2222/tcp
```

Hãy mở một phiên SSH thứ hai để kiểm tra kết nối trước khi đóng phiên hiện tại.

### 6.4. Disable Firewall

```bash
sudo ufw disable
```

Lệnh này tắt UFW nhưng không xóa các rule đã cấu hình.

### 6.5. Reset Firewall

```bash
sudo ufw reset
```

Lệnh này đưa UFW về trạng thái mặc định và xóa các rule đã cấu hình.

Không nên thực hiện tùy tiện trên VPS production.

### 6.6. Reload Firewall

Sau khi thay đổi cấu hình:

```bash
sudo ufw reload
```

### 6.7. Default Policy

UFW có thể thiết lập chính sách mặc định cho lưu lượng vào và ra.

Chặn tất cả kết nối đi vào:

```bash
sudo ufw default deny incoming
```

Cho phép tất cả kết nối đi ra:

```bash
sudo ufw default allow outgoing
```

Chặn tất cả kết nối đi ra:

```bash
sudo ufw default deny outgoing
```

Cho phép tất cả kết nối đi vào:

```bash
sudo ufw default allow incoming
```

Một cấu hình phổ biến cho VPS:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Ý nghĩa:

- Mặc định chặn các kết nối mới từ bên ngoài đi vào.
- Mặc định cho phép ứng dụng trên server kết nối ra Internet.
- Các port cần thiết phải được mở bằng rule riêng.

---

## 7. Quản lý Port với UFW

### 7.1. Mở một Port

Cú pháp:

```bash
sudo ufw allow PORT
```

Ví dụ mở port 3000:

```bash
sudo ufw allow 3000
```

Mở port 8080:

```bash
sudo ufw allow 8080
```

Mở port 443:

```bash
sudo ufw allow 443
```

### 7.2. Mở Port theo TCP

```bash
sudo ufw allow 3000/tcp
```

Ví dụ:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 8080/tcp
```

### 7.3. Mở Port theo UDP

```bash
sudo ufw allow 53/udp
```

### 7.4. Mở một dải Port

Ví dụ mở từ port 3000 đến 3010:

```bash
sudo ufw allow 3000:3010/tcp
```

Đối với UDP:

```bash
sudo ufw allow 3000:3010/udp
```

### 7.5. Chặn một Port

```bash
sudo ufw deny 3000
```

Chặn TCP:

```bash
sudo ufw deny 3000/tcp
```

Chặn UDP:

```bash
sudo ufw deny 3000/udp
```

### 7.6. Xóa Rule mở Port

Cách 1: Xóa theo port và protocol.

```bash
sudo ufw delete allow 3000/tcp
```

Cách 2: Xóa theo số thứ tự.

Đầu tiên:

```bash
sudo ufw status numbered
```

Ví dụ:

```text
[ 1] 22/tcp       ALLOW IN    Anywhere
[ 2] 80/tcp       ALLOW IN    Anywhere
[ 3] 3000/tcp     ALLOW IN    Anywhere
```

Xóa rule số 3:

```bash
sudo ufw delete 3
```

**Lưu ý:** Sau khi xóa một rule, số thứ tự của các rule còn lại có thể thay đổi.

### 7.7. Chỉ cho phép một IP truy cập Port

Ví dụ chỉ cho IP `203.0.113.10` truy cập SSH:

```bash
sudo ufw allow from 203.0.113.10 to any port 22 proto tcp
```

Chỉ cho IP trên truy cập port 3000:

```bash
sudo ufw allow from 203.0.113.10 to any port 3000 proto tcp
```

### 7.8. Chặn một IP cụ thể

```bash
sudo ufw deny from 203.0.113.10
```

Chặn IP truy cập port 3000:

```bash
sudo ufw deny from 203.0.113.10 to any port 3000 proto tcp
```

### 7.9. Cho phép một dải IP truy cập Port

Ví dụ cho phép mạng `192.168.1.0/24` truy cập port 3000:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 3000 proto tcp
```

### 7.10. Giới hạn số lần kết nối SSH

UFW có tính năng rate limiting:

```bash
sudo ufw limit 22/tcp
```

Tính năng này giúp hạn chế các kết nối SSH lặp lại quá nhanh từ một địa chỉ IP.

### 7.11. Mở Port theo Application Profile

Kiểm tra các application profile:

```bash
sudo ufw app list
```

Ví dụ:

```text
Available applications:
  OpenSSH
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
```

Mở SSH:

```bash
sudo ufw allow OpenSSH
```

Mở Nginx HTTP:

```bash
sudo ufw allow 'Nginx HTTP'
```

Mở Nginx HTTPS:

```bash
sudo ufw allow 'Nginx HTTPS'
```

Mở cả HTTP và HTTPS:

```bash
sudo ufw allow 'Nginx Full'
```

Kiểm tra thông tin profile:

```bash
sudo ufw app info 'Nginx Full'
```

---

## 8. Các cấu hình thực tế trên VPS

### 8.1. Cấu hình Firewall cơ bản cho VPS

Giả sử VPS có các dịch vụ:

| Dịch vụ    |  Port | Mục đích     |
| ---------- | ----: | ------------ |
| SSH        |    22 | Quản trị VPS |
| HTTP       |    80 | Nginx        |
| HTTPS      |   443 | Nginx SSL    |
| NestJS API |  3000 | Backend      |
| Redis      |  6379 | Cache        |
| MongoDB    | 27017 | Database     |

Nếu NestJS, Redis và MongoDB chỉ giao tiếp nội bộ hoặc thông qua Docker Network thì không cần mở trực tiếp các port đó ra Internet.

Cấu hình UFW:

```bash
# Thiết lập chính sách mặc định
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Cho phép SSH
sudo ufw allow 22/tcp

# Cho phép HTTP
sudo ufw allow 80/tcp

# Cho phép HTTPS
sudo ufw allow 443/tcp

# Bật Firewall
sudo ufw enable

# Kiểm tra
sudo ufw status verbose
```

Không cần thực hiện:

```bash
sudo ufw allow 3000/tcp
sudo ufw allow 6379/tcp
sudo ufw allow 27017/tcp
```

nếu các dịch vụ này không cần nhận kết nối trực tiếp từ Internet.

---

## 9. Bảng tổng hợp các lệnh thường dùng

### 9.1. Kiểm tra Port

| Lệnh                                | Chức năng                     |
| ----------------------------------- | ----------------------------- |
| `sudo ss -tulnp`                    | Xem tất cả port LISTEN        |
| `sudo ss -tlnp`                     | Xem TCP LISTEN                |
| `sudo ss -ulnp`                     | Xem UDP LISTEN                |
| `sudo ss -tnp`                      | Xem kết nối TCP               |
| `sudo ss -tnp state established`    | Xem kết nối ESTABLISHED       |
| `sudo lsof -i :3000`                | Tìm process sử dụng port 3000 |
| `sudo lsof -iTCP:3000 -sTCP:LISTEN` | Tìm TCP LISTEN port 3000      |
| `sudo netstat -tulnp`               | Xem port bằng netstat         |

### 9.2. Quản lý Process

| Lệnh                           | Chức năng                 |
| ------------------------------ | ------------------------- |
| `ps aux`                       | Xem các process           |
| `ps -fp PID`                   | Xem thông tin process     |
| `sudo kill PID`                | Yêu cầu process dừng      |
| `sudo kill -9 PID`             | Buộc process kết thúc     |
| `sudo fuser -v 3000/tcp`       | Xem process sử dụng port  |
| `sudo fuser -k 3000/tcp`       | Kill process sử dụng port |
| `sudo pkill python`            | Kill process theo tên     |
| `sudo systemctl restart nginx` | Restart service           |

### 9.3. Quản lý UFW

| Lệnh                             | Chức năng              |
| -------------------------------- | ---------------------- |
| `sudo ufw status`                | Kiểm tra trạng thái    |
| `sudo ufw status verbose`        | Kiểm tra chi tiết      |
| `sudo ufw status numbered`       | Xem rule kèm số thứ tự |
| `sudo ufw enable`                | Bật firewall           |
| `sudo ufw disable`               | Tắt firewall           |
| `sudo ufw reload`                | Reload firewall        |
| `sudo ufw reset`                 | Reset firewall         |
| `sudo ufw allow 3000/tcp`        | Mở port 3000           |
| `sudo ufw deny 3000/tcp`         | Chặn port 3000         |
| `sudo ufw delete allow 3000/tcp` | Xóa rule mở port       |
| `sudo ufw allow 80,443/tcp`      | Mở port 80 và 443      |
| `sudo ufw limit 22/tcp`          | Giới hạn kết nối SSH   |

### 9.4. Kiểm tra kết nối

| Lệnh                            | Chức năng                 |
| ------------------------------- | ------------------------- |
| `nc -zv localhost 3000`         | Kiểm tra kết nối TCP      |
| `curl -I URL`                   | Kiểm tra HTTP headers     |
| `curl -v URL`                   | Debug HTTP/HTTPS          |
| `sudo tcpdump -i any port 3000` | Theo dõi packet port 3000 |
| `ip addr`                       | Xem địa chỉ IP            |
| `ip route`                      | Xem bảng định tuyến       |

---

## 10. Những lưu ý bảo mật quan trọng

1. Không nên mở tất cả port trên VPS nếu không thực sự cần thiết.
2. Không expose trực tiếp Redis (6379) và MongoDB (27017) ra Internet.
3. Luôn đảm bảo SSH được phép trước khi bật hoặc thay đổi Firewall.
4. Nên sử dụng SSH key thay vì chỉ sử dụng password authentication.
5. Hạn chế quyền truy cập SSH theo IP nếu có thể.
6. Chỉ publish port Docker ra `0.0.0.0` khi thực sự cần thiết.
7. Ưu tiên sử dụng Nginx Reverse Proxy để expose các ứng dụng HTTP/HTTPS.
8. Không nên tùy tiện kết hợp chỉnh sửa UFW, iptables và nftables.
9. Luôn kiểm tra trạng thái firewall sau khi thay đổi.
10. Nên có phương án truy cập VPS qua Console của Cloud Provider để khôi phục nếu cấu hình firewall sai.

---

## 11. Cheat Sheet – Các lệnh quan trọng nhất

```bash
# Xem tất cả port đang LISTEN
sudo ss -tulnp

# Kiểm tra một port
sudo ss -tulnp | grep ':3000'

# Tìm process chiếm port
sudo lsof -i :3000

# Kill process theo PID
sudo kill PID

# Kill process sử dụng port
sudo fuser -k 3000/tcp

# Kiểm tra UFW
sudo ufw status verbose

# Bật UFW
sudo ufw enable

# Tắt UFW
sudo ufw disable

# Mở port
sudo ufw allow 3000/tcp

# Chặn port
sudo ufw deny 3000/tcp

# Xóa rule
sudo ufw delete allow 3000/tcp

# Xem rule có số thứ tự
sudo ufw status numbered

# Kiểm tra kết nối
nc -zv SERVER_IP 3000

# Kiểm tra HTTP
curl -v http://localhost:3000

# Theo dõi packet
sudo tcpdump -i any port 3000

# Xem Docker port
docker ps
```

**Kết luận:**

Đối với Ubuntu VPS thông thường, bạn nên nắm vững bốn công cụ:

- `ss`: Kiểm tra port và socket.
- `lsof` / `fuser`: Xác định process đang chiếm port.
- `ufw`: Quản lý firewall.
- `nc` / `curl`: Kiểm tra khả năng kết nối.

Đây là bộ công cụ đủ để xử lý phần lớn các vấn đề liên quan đến Port và Firewall khi triển khai Backend, Docker, Redis, MongoDB và Nginx trên Ubuntu Server.
