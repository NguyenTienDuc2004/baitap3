# Bài 3 - Deploy Django + MariaDB + phpMyAdmin + Cloudflare Tunnel

## Thông tin sinh viên
| Thông tin | Chi tiết |
|---|---|
| **Họ tên** | Nguyễn Tiến Đức |
| **MSSV** | K225480106010 |
| **Lớp** | 58KTPM |
| **Môn** | Phát triển ứng dụng với phần mềm nguồn mở (TEE0421) |

---

## Mô tả dự án

Bài tập triển khai ứng dụng web **Quản lý Nhân viên** hoàn chỉnh trên Ubuntu Server 24.04, sử dụng Django làm web framework, MariaDB làm cơ sở dữ liệu, phpMyAdmin để quản lý DB qua giao diện web, Gunicorn làm WSGI server, và Cloudflare Tunnel để public ứng dụng ra internet thông qua domain tùy chỉnh mà không cần mở port hay có IP tĩnh.

Ứng dụng cho phép quản lý danh sách nhân viên với các thông tin: họ tên, phòng ban, chức vụ, lương và ngày vào làm. Người dùng có thể thêm, sửa, xóa và tìm kiếm nhân viên thông qua giao diện Django Admin.

---

## Kiến trúc hệ thống

```
Internet
    │
    ▼
Cloudflare Tunnel (django.nguyentienduc04.io.vn)
    │
    ▼
Ubuntu Server 24.04 (172.23.57.18)
    │
    ├── Gunicorn :8000 ──► Django 6.0.5
    │                          │
    │                          ▼
    │                      MariaDB :3306
    │                      (nhanvien_db)
    │
    └── Apache :8888 ──► phpMyAdmin
```

---

## Công nghệ sử dụng

| Công nghệ | Phiên bản | Vai trò |
|---|---|---|
| Ubuntu Server | 24.04.4 LTS | Hệ điều hành server |
| Python | 3.12 | Ngôn ngữ lập trình |
| Django | 6.0.5 | Web framework |
| MariaDB | 10.11.14 | Cơ sở dữ liệu quan hệ |
| phpMyAdmin | 5.2.1 | Quản lý DB qua web |
| Gunicorn | 26.0.0 | WSGI HTTP Server |
| WhiteNoise | 6.12.0 | Serve static files |
| Cloudflare Tunnel | 2026.3.0 | Expose server ra internet |
| Apache2 | 2.4.58 | Web server cho phpMyAdmin |

### Giải thích công nghệ

**Django** là web framework mã nguồn mở viết bằng Python, theo mô hình MVT (Model-View-Template). Django cung cấp sẵn hệ thống admin, ORM để làm việc với database, xác thực người dùng và nhiều tính năng khác giúp phát triển web nhanh chóng.

**MariaDB** là hệ quản trị cơ sở dữ liệu quan hệ mã nguồn mở, được fork từ MySQL. MariaDB tương thích hoàn toàn với MySQL nhưng có hiệu suất tốt hơn và nhiều tính năng bổ sung.

**phpMyAdmin** là công cụ quản lý MySQL/MariaDB qua giao diện web, cho phép thực hiện các thao tác với database mà không cần dùng command line.

**Gunicorn** (Green Unicorn) là WSGI HTTP Server cho Python, được dùng để chạy ứng dụng Django trong môi trường production thay cho development server mặc định của Django.

**Cloudflare Tunnel** cho phép expose server nội bộ ra internet một cách an toàn mà không cần cấu hình firewall hay có IP tĩnh. Tunnel tạo kết nối outbound đến Cloudflare network và định tuyến traffic từ domain về server.

---

## Quá trình thực hiện

### Bước 1: Cài đặt MariaDB

MariaDB được cài đặt làm hệ quản trị cơ sở dữ liệu cho ứng dụng Django.

```bash
sudo apt update
sudo apt install -y mariadb-server
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

Tạo database và user cho Django:

```bash
sudo mysql -u root
```

```sql
CREATE DATABASE nhanvien_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'django_user'@'localhost' IDENTIFIED BY 'Django@123';
GRANT ALL PRIVILEGES ON nhanvien_db.* TO 'django_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> **Lưu ý:** Sử dụng charset `utf8mb4` để hỗ trợ đầy đủ Unicode bao gồm tiếng Việt và emoji.

<img width="1481" height="758" alt="image" src="https://github.com/user-attachments/assets/93c7e7d8-648a-48cd-8e1f-4c93f2e1a2a7" />


---

### Bước 2: Cài đặt phpMyAdmin

phpMyAdmin được cài đặt cùng Apache2 để quản lý database qua giao diện web. Do port 80 đã bị Docker chiếm, Apache được cấu hình chạy trên port 8888.

```bash
sudo apt install -y phpmyadmin php-mbstring php-zip php-gd php-json php-curl
```

Khi cài đặt chọn: **apache2** làm web server, **Yes** để cấu hình database tự động.

Đổi port Apache sang 8888 do port 80 bị chiếm:

```bash
sudo sed -i 's/Listen 80/Listen 8888/' /etc/apache2/ports.conf
sudo sed -i 's/:80>/:8888>/' /etc/apache2/sites-enabled/000-default.conf
sudo systemctl start apache2
sudo ufw allow 8888/tcp
```

Đặt password cho root MariaDB để đăng nhập phpMyAdmin:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'Admin@123';
FLUSH PRIVILEGES;
```

**Truy cập phpMyAdmin:** `http://172.23.57.18:8888/phpmyadmin`
- Username: `root`
- Password: `Admin@123`

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/68605348-c70c-4261-865f-a35fd0e6e20c" />


<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/760da40a-c6ec-4de7-99ac-cb012788d1e3" />

---

### Bước 3: Cài đặt Django và kết nối MariaDB

#### 3.1 Tạo môi trường ảo và cài đặt các thư viện

```bash
sudo apt install -y python3-pip python3-venv pkg-config libmariadb-dev
mkdir ~/nhanvien && cd ~/nhanvien
python3 -m venv venv
source venv/bin/activate
pip install django mysqlclient gunicorn whitenoise
```

**Giải thích các thư viện:**
- `django` - Web framework chính
- `mysqlclient` - Driver kết nối Python với MySQL/MariaDB
- `gunicorn` - WSGI server để chạy Django trong production
- `whitenoise` - Serve static files (CSS, JS) trực tiếp từ Django

#### 3.2 Tạo project và app Django

```bash
django-admin startproject quanlynhanvien .
python manage.py startapp nhanvien
```

#### 3.3 Cấu hình settings.py

Chỉnh sửa file `quanlynhanvien/settings.py`:

```python
ALLOWED_HOSTS = ['*']

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'nhanvien',  # Thêm app nhân viên
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',  # Thêm WhiteNoise
    # ... các middleware khác
]

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'nhanvien_db',
        'USER': 'django_user',
        'PASSWORD': 'Django@123',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}

STATIC_ROOT = BASE_DIR / 'staticfiles'
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```

#### 3.4 Tạo Model Nhân viên

File `nhanvien/models.py`:

```python
from django.db import models

class NhanVien(models.Model):
    ho_ten = models.CharField(max_length=100)
    phong_ban = models.CharField(max_length=100)
    chuc_vu = models.CharField(max_length=100)
    luong = models.DecimalField(max_digits=10, decimal_places=2)
    ngay_vao = models.DateField()

    def __str__(self):
        return self.ho_ten

    class Meta:
        verbose_name = 'Nhân viên'
        verbose_name_plural = 'Danh sách nhân viên'
```

#### 3.5 Đăng ký Model vào Admin

File `nhanvien/admin.py`:

```python
from django.contrib import admin
from .models import NhanVien

@admin.register(NhanVien)
class NhanVienAdmin(admin.ModelAdmin):
    list_display = ['ho_ten', 'phong_ban', 'chuc_vu', 'luong', 'ngay_vao']
    search_fields = ['ho_ten', 'phong_ban']
```

#### 3.6 Migrate database và tạo superuser

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py collectstatic --noinput
```

<img width="1476" height="756" alt="image" src="https://github.com/user-attachments/assets/4e334f03-98b3-43c3-8d03-89fc19f4a5e4" />


---

### Bước 4: Chạy ứng dụng với Gunicorn

```bash
gunicorn --bind 0.0.0.0:8000 quanlynhanvien.wsgi
sudo ufw allow 8000/tcp
```

**Truy cập Django Admin:** `http://172.23.57.18:8000/admin`
- Username: `admin`
- Password: `Admin@123`

<img width="1916" height="1079" alt="image" src="https://github.com/user-attachments/assets/4590a31d-7ef7-47b7-9124-225bd3398f6b" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/03b06c77-e6b6-4947-a87d-34333f5fed43" />



---

### Bước 5: Cài đặt Cloudflare Tunnel

Cloudflare Tunnel cho phép public ứng dụng ra internet thông qua domain `django.nguyentienduc04.io.vn` mà không cần cấu hình port forwarding hay IP tĩnh.

#### 5.1 Cài đặt cloudflared

```bash
curl -L --output cloudflared.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared.deb
cloudflared --version
```

#### 5.2 Đăng nhập Cloudflare

```bash
cloudflared tunnel login
```

Mở URL hiện ra trong trình duyệt, đăng nhập Cloudflare và chọn domain `nguyentienduc04.io.vn`.

#### 5.3 Tạo tunnel và cấu hình DNS

```bash
cloudflared tunnel create django-tunnel
cloudflared tunnel route dns django-tunnel django.nguyentienduc04.io.vn
```

#### 5.4 Chạy tunnel

```bash
cloudflared tunnel run --url http://localhost:8000 django-tunnel
```
<img width="1483" height="756" alt="image" src="https://github.com/user-attachments/assets/83d66217-340d-40a4-987f-84e186d24f09" />

<img width="1485" height="756" alt="image" src="https://github.com/user-attachments/assets/a5c04e5c-6443-4af7-9bbc-e8e9a502f7ea" />

<img width="1484" height="759" alt="image" src="https://github.com/user-attachments/assets/da3ae75e-529d-424a-893d-01f306186fa4" />



---

## Kết quả

Ứng dụng đã được deploy thành công và có thể truy cập từ internet:

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/cfb33ee6-68b1-402e-86fc-5c52fd9b4d37" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/5044b224-bc75-4dc1-9875-396e3b4b9aa2" />


### Địa chỉ truy cập

| Thành phần | Địa chỉ | Ghi chú |
|---|---|---|
| phpMyAdmin | http://172.23.57.18:8888/phpmyadmin | Truy cập nội bộ |
| Django Admin (local) | http://172.23.57.18:8000/admin | Truy cập nội bộ |
| Django Admin (public) | https://django.nguyentienduc04.io.vn/admin | Truy cập toàn cầu |

---

## Xử lý sự cố (Troubleshooting)

### 1. Apache không start được - Port 80 bị chiếm
**Nguyên nhân:** Docker container từ bài trước đang chạy và chiếm port 80.

**Giải pháp:** Đổi Apache sang port 8888:
```bash
sudo sed -i 's/Listen 80/Listen 8888/' /etc/apache2/ports.conf
sudo sed -i 's/:80>/:8888>/' /etc/apache2/sites-enabled/000-default.conf
sudo systemctl restart apache2
```

### 2. mysqlclient không cài được
**Nguyên nhân:** Thiếu `pkg-config` và `libmariadb-dev`.

**Giải pháp:**
```bash
sudo apt install -y pkg-config libmariadb-dev
pip install mysqlclient
```

### 3. Trình duyệt không kết nối được (ERR_CONNECTION_TIMED_OUT)
**Nguyên nhân:** Firewall chặn port.

**Giải pháp:**
```bash
sudo ufw allow 8000/tcp
sudo ufw allow 8888/tcp
sudo ufw reload
```

### 4. Giao diện Django Admin không có CSS
**Nguyên nhân:** Gunicorn không tự serve static files.

**Giải pháp:** Cài WhiteNoise và collect static:
```bash
pip install whitenoise
python manage.py collectstatic --noinput
```
Thêm `whitenoise.middleware.WhiteNoiseMiddleware` vào `MIDDLEWARE` trong `settings.py`.

### 5. Đăng nhập phpMyAdmin không được (AllowNoPassword)
**Nguyên nhân:** phpMyAdmin không cho phép đăng nhập không có password.

**Giải pháp:** Đặt password cho root:
```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'Admin@123';
FLUSH PRIVILEGES;
```

---

## Cấu trúc thư mục dự án

```
~/nhanvien/
├── venv/                          # Môi trường ảo Python
├── quanlynhanvien/                # Project Django
│   ├── settings.py                # Cấu hình project
│   ├── urls.py                    # URL routing
│   └── wsgi.py                    # WSGI entry point
├── nhanvien/                      # App quản lý nhân viên
│   ├── models.py                  # Model NhanVien
│   ├── admin.py                   # Cấu hình Django Admin
│   └── migrations/                # Database migrations
├── staticfiles/                   # Static files đã collect
└── manage.py                      # Django management script
```

--
