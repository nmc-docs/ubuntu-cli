---
sidebar_position: 1
slug: /
---

# Thiết lập login bằng SSH Key

## Thiết lập SSH Key

- Ở máy laptop, vào git bash chạy:

```Shell
cd ~/.ssh && ssh-keygen -t ed25519 -C "vpssieutoc"

# 👉 Enter file in which to save the key (/c/Users/MINH CHI/.ssh/id_ed25519): id_ed25519_vpssieutoc
```

💡 Lệnh trên sẽ tạo ra 2 file: `id_ed25519_vpssieutoc.pub` (**Public Key**) và `id_ed25519_vpssieutoc` (**Private key**)

- Tiếp theo, ta sẽ thêm public key vào VPS bằng lệnh:

```Shell
ssh-copy-id -i ~/.ssh/id_ed25519_vpssieutoc.pub root@[IP_VPS]
```

- Bây giờ, ta sẽ thiết lập SSH config ở máy tính ta, mục đích là để login vào VPS bằng SSH Key một cách ngắn gọn. Mở file `~/.ssh/config` và thêm nội dung sau vào cuối file:

```
Host vpssieutoc
HostName YOUR_VPS_IP
User root
IdentityFile ~/.ssh/id_ed25519_vpssieutoc
IdentitiesOnly yes
```

✅ Bây giờ ta chỉ cần login bằng vào VPS bằng lệnh: `ssh root@vpssieutoc`

## Tắt đăng nhập bằng mật khẩu vào VPS

- Trên nhiều bản Ubuntu (22.04/24.04 trở lên), file `sshd_config` có dòng `Include /etc/ssh/sshd_config.d/*.conf` ở đầu. OpenSSH sẽ **ưu tiên giá trị đầu tiên nó đọc được** , nên nếu có file con đặt `PasswordAuthentication yes`, nó có thể ghi đè thiết lập `no` trong file chính.
- Kiểm tra thư mục này:

```Shell
ls /etc/ssh/sshd_config.d/
grep -R "PasswordAuthentication" /etc/ssh/sshd_config.d/
```

- Nếu thấy file như `50-cloud-init.conf` đang đặt `PasswordAuthentication yes`, hãy tạo một file mới có số thứ tự nhỏ hơn (ví dụ `00-security.conf`) và đặt:

```Shell
sudo nano /etc/ssh/sshd_config.d/00-security.conf
```

- Paste nội dung sau vào và lưu lại (`Ctrl + O` → `Enter` → `Ctrl + X`):

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitRootLogin prohibit-password
```

👉 File có số nhỏ hơn sẽ được đọc trước và có hiệu lực.

- Kiểm tra cú pháp và khởi động lại SSH:

```Shell
sudo sshd -t

# Không có output nghĩa là cấu hình hợp lệ.
```

- Sau đó khởi động lại dịch vụ SSH:

```Shell
sudo systemctl restart ssh
```

- Thử đăng nhập bằng mật khẩu (nếu muốn chắc chắn):

```Shell
ssh -o PreferredAuthentications=password root@[IP_VPS]
```

→ Phải bị từ chối với thông báo `Permission denied (publickey)`.
