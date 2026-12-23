---
sidebar_position: 8
---

# Một số lệnh cài đặt khác

## Cài Docker

- Chạy 2 câu lệnh sau để cài Docker:

```Shell
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

- Kiểm tra trạng thái Docker:

```Shell
sudo systemctl status docker
```

- Cho Docker tự khởi động khi VPS reboot:

```Shell
sudo systemctl enable docker
```

## Cài aaPanel (Quản lý VPS bằng giao diện)

- Chạy lệnh sau để tiến hành cài aaPanel:

```Shell
URL=https://www.aapanel.com/script/install_panel_en.sh && if [ -f /usr/bin/curl ];then curl -ksSO $URL ;else wget --no-check-certificate -O install_panel_en.sh $URL;fi;bash install_panel_en.sh ipssl
```

- Xem thông tin url, username:

```Shell
bt default
```

- Đổi password:

```Shell
bt 5
```

## Cài Speedtest CLI (Công cụ kiểm tra tốc độ mạng)

- Cài đặt:

```Shell
sudo apt update
sudo apt install speedtest-cli -y
```

- Kiểm tra tốc độ mạng:

```Shell
speedtest-cli
```

## Xem thông tin chi tiết của CPU

```Shell
lscpu
```

- Ví dụ kết quả:

```
Architecture:             x86_64
CPU(s):                   4
Vendor ID:                GenuineIntel
Model name:               Intel(R) Xeon(R) Platinum 8259CL CPU @ 2.50GHz
CPU MHz:                  2500.000
Core(s) per socket:       2
Socket(s):                1
Thread(s) per core:       2
```

- Các thông tin quan trọng:

| Thông số           | Ý nghĩa                          |
| ------------------ | -------------------------------- |
| Architecture       | Kiến trúc CPU (x86_64, ARM64...) |
| Model name         | Tên dòng CPU                     |
| CPU(s)             | Tổng số logical CPU (vCPU)       |
| Core(s) per socket | Số core mỗi socket               |
| Thread(s) per core | Số thread trên mỗi core          |
| CPU MHz            | Xung nhịp CPU                    |

- Một số lệnh xem thông số CPU/Ram khác:

| CLI                                   | Mô tả                       |
| ------------------------------------- | --------------------------- |
| `grep -m1 "model name" /proc/cpuinfo` | Chỉ xem tên CPU             |
| `nproc`                               | Xem số lượng CPU (vCPU)     |
| `free -h`                             | Xem thông tin RAM tổng quát |
