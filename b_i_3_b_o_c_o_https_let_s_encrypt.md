# Bài 3: Vận dụng chuyên sâu - "Bảo mật bằng HTTPS với Let's Encrypt"

- **Domain mục tiêu:** `api.my-ecommerce.com`
- **Hệ điều hành:** Ubuntu Server
- **Web server / Reverse proxy:** Nginx

---

## 1. Cài đặt Certbot và plugin Nginx trên Ubuntu

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Kiểm tra cấu hình Nginx hiện tại trước khi cấp chứng chỉ:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## 2. Cấp phát SSL và tự động cấu hình Nginx

```bash
sudo certbot --nginx -d api.my-ecommerce.com --redirect --agree-tos -m ops@my-ecommerce.com
```

- `--nginx`: Sử dụng plugin Nginx để xác thực (HTTP-01 challenge) và tự cập nhật file cấu hình.
- `--redirect`: Tự động cấu hình chuyển hướng từ HTTP (port 80) sang HTTPS (port 443).
- `--agree-tos` & `-m`: Đồng ý điều khoản Let's Encrypt và đăng ký email nhận cảnh báo hết hạn.

---

## 3. Cấu hình Nginx thủ công cho HTTPS (Port 443) & Redirect

Chứng chỉ Let's Encrypt được lưu tại `/etc/letsencrypt/live/api.my-ecommerce.com/`:
- `fullchain.pem`: Chuỗi chứng chỉ đầy đủ → cấu hình qua `ssl_certificate`.
- `privkey.pem`: Khóa riêng tư → cấu hình qua `ssl_certificate_key`.

File cấu hình mẫu xem tại `api.my-ecommerce.com.conf`:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name api.my-ecommerce.com;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name api.my-ecommerce.com;

    ssl_certificate     /etc/letsencrypt/live/api.my-ecommerce.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.my-ecommerce.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;

    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Kiểm tra và nạp lại Nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## 4. Tự động gia hạn chứng chỉ (Xử lý bẫy hết hạn 90 ngày)

`certbot renew` chỉ thực hiện gia hạn khi chứng chỉ còn dưới 30 ngày.

### Cách 1: `systemd timer` (Khuyến nghị trên Ubuntu hiện đại)

```bash
sudo systemctl status certbot.timer
sudo systemctl enable --now certbot.timer
sudo systemctl list-timers | grep certbot
```

### Cách 2: `cronjob`

Mở crontab của `root` (`sudo crontab -e`) và thêm:

```cron
15 3 * * * /usr/bin/certbot renew --quiet --deploy-hook "systemctl reload nginx"
```

### Kiểm thử gia hạn

```bash
sudo certbot renew --dry-run
```