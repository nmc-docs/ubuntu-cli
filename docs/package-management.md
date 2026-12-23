---
sidebar_position: 7
---

# Quản lý package

:::info

- Trên Ubuntu, có ba công cụ quản lý package chính mà bạn sẽ gặp: **APT** (giao diện dòng lệnh cấp cao, tự động xử lý dependency), **dpkg** (công cụ cấp thấp, thao tác trực tiếp với file `.deb`), và **Snap** (hệ thống package container hóa của Canonical). Phần lớn công việc thường ngày nên dùng **APT** , vì nó tự động tải và cài đặt các gói phụ thuộc, giữ hệ thống ở trạng thái nhất quán.

:::

## Cập nhật chỉ mục package

- Trước khi cài hoặc nâng cấp bất cứ thứ gì, bạn cần đồng bộ chỉ mục package cục bộ với kho chứa từ xa để biết phiên bản mới nhất:

```Shell
sudo apt update
```

👉 Lệnh này **không** nâng cấp package nào cả — nó chỉ tải về danh sách package mới nhất từ các repository đã khai báo trong `/etc/apt/sources.list.d/` (trên Ubuntu 24.04+ là file `ubuntu.sources`)

## Cài đặt package

```Shell
sudo apt install [PACKAGE_NAME_1] [PACKAGE_NAME_2]...
```

- Một số tùy chọn hữu ích:

| Lệnh                                        | Mục đích                                           |
| ------------------------------------------- | -------------------------------------------------- |
| `sudo apt install -y package_name`          | Tự động đồng ý với mọi câu hỏi (dùng trong script) |
| `sudo apt install --reinstall package_name` | Cài đặt lại package đã có                          |
| `sudo apt install package_name=version`     | Cài đặt một phiên bản cụ thể                       |

## Nâng cấp package

```Shell
sudo apt upgrade -y
```

## Gỡ bỏ package

| Lệnh                               | Mục đích                                     |
| ---------------------------------- | -------------------------------------------- |
| `sudo apt remove [package_name]`   | Gỡ package, giữ file cấu hình (trong `/etc`) |
| `sudo apt purge [package_name] -y` | Gỡ package và xóa sạch cấu hình              |
| `sudo apt autoremove --purge -y`   | Gỡ package và dependency đi kèm              |

## Dọn dẹp cache

- APT lưu các file `.deb` đã tải về trong `/var/cache/apt/archives/`. Theo thời gian, thư mục này có thể chiếm dụng đáng kể dung lượng.

```Shell
sudo apt clean
```

- Xóa **toàn bộ** file `.deb` trong cache.

```Shell
sudo apt autoclean
```

## Tìm kiếm và xem thông tin package

| CLI                       | Mục đích                                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------------------------ |
| `apt search [keyword]`    | Tìm package theo từ khóa trong tên và mô tả.                                                           |
| `apt show [package_name]` | Hiển thị thông tin chi tiết: phiên bản, kích thước, dependency, mô tả, repository nguồn.               |
| `apt list --installed`    | Liệt kê tất cả package đã cài. Có thể kết hợp `grep` để lọc:<br />`apt list --installed \| grep nginx` |
| `apt list --upgradable`   | Liệt kê các package có phiên bản mới hơn đang chờ nâng cấp.                                            |
