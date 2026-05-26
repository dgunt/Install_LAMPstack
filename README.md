# LAMP Stack Onboarding

Hướng dẫn cài đặt LAMP stack (Linux, Apache, MySQL, PHP) trên Ubuntu chạy qua WSL2 (Windows Subsystem for Linux).

## Yêu cầu hệ thống

- Windows 10/11 với WSL2 đã được bật
- Ubuntu >= 20.04 (cài từ Microsoft Store)
- Quyền `sudo`

---

## Các bước thực hiện

### Bước 1 — Cài đặt Linux (Ubuntu trên WSL2)

Mở PowerShell với quyền Administrator và chạy:

```powershell
wsl --install -d Ubuntu
```

Sau khi cài xong, mở Ubuntu và cập nhật package list:

```bash
sudo apt update && sudo apt upgrade -y
```

---

### Bước 2 — Cài đặt Apache

```bash
sudo apt install apache2 -y
```

Khởi động và bật Apache tự động khi hệ thống khởi động:

```bash
sudo service apache2 start
```

Kiểm tra Apache đang chạy:

```bash
sudo service apache2 status
```

Truy cập `http://localhost` trên trình duyệt — nếu thấy trang **Apache2 Ubuntu Default Page** là thành công.

---

### Bước 3 — Cài đặt MySQL

```bash
sudo apt install mysql-server -y
```

Khởi động MySQL:

```bash
sudo service mysql start
```

Chạy script bảo mật để thiết lập mật khẩu root và cấu hình ban đầu:

```bash
sudo mysql_secure_installation
```

Đăng nhập vào MySQL để kiểm tra:

```bash
sudo mysql -u root -p
```

---

### Bước 4 — Cài đặt PHP

```bash
sudo apt install php libapache2-mod-php php-mysql -y
```

Kiểm tra phiên bản PHP đã cài:

```bash
php -v
```

Khởi động lại Apache để load module PHP:

```bash
sudo service apache2 restart
```

---

### Bước 5 — Kiểm tra toàn bộ LAMP stack

Tạo file PHP test trong thư mục web root:

```bash
sudo cp src/index.php /var/www/html/index.php
```

Truy cập `http://localhost/index.php` trên trình duyệt. Nếu thấy nội dung PHP được render (không hiển thị raw code), LAMP stack đã hoạt động thành công.

---

## Cấu trúc thư mục

```
lamp-stack-onboarding/
├── README.md
├── src/
│   └── index.php       # File PHP mẫu để test
└── screenshots/        # Ảnh chụp màn hình kết quả
```

---

## Kiểm tra nhanh các service

```bash
sudo service apache2 status
sudo service mysql status
php -v
```

---

## Phiên bản đã kiểm tra

| Thành phần | Phiên bản |
|------------|-----------|
| Ubuntu     | 24.04 LTS |
| Apache     | 2.4.5     |
| MySQL      | 8.0.45    |
| PHP        | 8.3.6     |
