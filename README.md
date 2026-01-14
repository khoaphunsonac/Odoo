# Dự Án Odoo Nhật Bản

Tài liệu này cung cấp hướng dẫn để thiết lập và chạy dự án Odoo.

## Yêu Cầu Trước Khi Bắt Đầu

Trước khi thiết lập dự án, hãy đảm bảo bạn đã cài đặt các công cụ sau:

1. Python 3.8 hoặc cao hơn
2. pip (trình quản lý gói Python)
3. PostgreSQL (phiên bản 12 hoặc cao hơn)
4. Node.js và npm (để xây dựng các tài sản web)
5. wkhtmltopdf (để tạo file PDF)

## Hướng Dẫn Thiết Lập

Thực hiện các bước sau để thiết lập dự án:

### 1. Clone Repository

Clone repository của dự án về máy tính của bạn:
```bash
git clone <repository-url>
cd odoo-japan-project
```

### 2. Cài Đặt Các Gói Python

Di chuyển vào thư mục `odoo-src` và cài đặt các gói Python cần thiết:
```bash
cd odoo-src
pip install -r requirements.txt
```

### 3. Cấu Hình PostgreSQL

1. Tạo một user và database PostgreSQL cho Odoo:
   ```sql
   CREATE USER odoo WITH PASSWORD 'odoo';
   CREATE DATABASE odoo OWNER odoo;
   ```
2. Đảm bảo dịch vụ PostgreSQL đang chạy.

### 4. Cấu Hình Odoo

1. Sao chép file `odoo.conf` vào thư mục `odoo-src` nếu file chưa có sẵn.
2. Cập nhật file `odoo.conf` với thông tin đăng nhập cơ sở dữ liệu:
   ```ini
   [options]
   db_host = localhost
   db_port = 5432
   db_user = odoo
   db_password = odoo
   addons_path = addons,custom_addons
   logfile = odoo.log
   ```

### 5. Cài Đặt Các Gói Node.js

Cài đặt các gói Node.js cần thiết để xây dựng tài sản web:
```bash
npm install -g less less-plugin-clean-css
```

### 6. Chạy Odoo

Khởi động server Odoo:
```bash
python odoo-bin -c odoo.conf
```

Server sẽ được khởi động, và bạn có thể truy cập Odoo tại:
```
http://localhost:8069
```

## Ghi Chú Bổ Sung

- **Custom Addons**: Đặt các addons tùy chỉnh vào thư mục `custom_addons`.
- **Logs**: File log sẽ được ghi vào `odoo.log` như đã chỉ định trong file cấu hình.
- **Quản Lý Cơ Sở Dữ Liệu**: Sử dụng giao diện Odoo để quản lý cơ sở dữ liệu.

## Xử Lý Sự Cố

- Nếu gặp vấn đề với các gói phụ thuộc, hãy đảm bảo bạn đang sử dụng đúng phiên bản Python và đã cài đặt đầy đủ các gói cần thiết.
- Kiểm tra file `odoo.log` để xem chi tiết lỗi.

## Giấy Phép

Dự án này được cấp phép theo các điều khoản trong file LICENSE đi kèm trong repository.