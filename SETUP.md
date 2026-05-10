# 🚀 Setup & Deployment Guide

## 📋 Mục Lục

1. [Setup Local](#-setup-local)
2. [Chạy Ứng Dụng](#-chạy-ứng-dụng)
3. [Deploy Online](#-deploy-online)
4. [Troubleshooting](#-troubleshooting)
5. [Performance](#-performance)

---

## 🏠 Setup Local

### Bước 1: Clone Repository

```bash
git clone https://github.com/hoanqguan/versionterminantrwa.git
cd versionterminantrwa
```

### Bước 2: Tải Brainpool Library

```bash
# Tạo thư mục lib
mkdir -p lib

# Cách 1: Tải qua curl
curl -o lib/brainpool.js https://raw.githubusercontent.com/hoanqguan/ECC-SHA512bit/main/src/lib/brainpool.js

# Cách 2: Tải qua wget
wget -O lib/brainpool.js https://raw.githubusercontent.com/hoanqguan/ECC-SHA512bit/main/src/lib/brainpool.js

# Cách 3: Manual - Copy từ ECC-SHA512bit repo
# 1. Mở https://github.com/hoanqguan/ECC-SHA512bit
# 2. Navigate to src/lib/brainpool.js
# 3. Copy nội dung vào lib/brainpool.js
```

### Bước 3: Verify Installation

```bash
# Kiểm tra file tồn tại
ls -la lib/brainpool.js

# Kiểm tra kích thước file (nên > 50KB)
wc -c lib/brainpool.js
```

---

## ▶️ Chạy Ứng Dụng

### 🥇 Option 1: Live Server (VS Code) - RECOMMENDED

**Yêu cầu**: VS Code + Live Server extension

```bash
# 1. Cài extension Live Server (nếu chưa có)
#    Ctrl+Shift+X hoặc Cmd+Shift+X
#    Tìm "Live Server" → Install

# 2. Chuột phải index.html → Open with Live Server

# 3. Browser sẽ tự mở tại http://localhost:5500
```

**Ưu điểm:**
- Tự động reload khi file thay đổi
- Hot reload
- Không cần terminal

### 🥈 Option 2: Python HTTP Server

**Yêu cầu**: Python 3.x

```bash
# Python 3
python -m http.server 8000

# hoặc
python3 -m http.server 8000

# Truy cập: http://localhost:8000
```

**Ưu điểm:**
- Đơn giản, built-in
- Không cần cài package

### 🥉 Option 3: Node.js HTTP Server

**Yêu cầu**: Node.js

```bash
# Cách 1: npx (nếu có npm)
npx http-server
# Truy cập: http://localhost:8080

# Cách 2: npm global install
npm install -g http-server
http-server
# Truy cập: http://localhost:8080

# Cách 3: Với port custom
http-server -p 3000
# Truy cập: http://localhost:3000
```

**Ưu điểm:**
- Nhanh, mạnh mẽ
- Nhiều options

### Option 4: Ruby SimpleHTTPServer

**Yêu cầu**: Ruby

```bash
# Ruby 2.4.2+
ruby -run -ehttpd . -p 8000
# Truy cập: http://localhost:8000
```

---

## 🌐 Deploy Online

### 🥇 Option 1: GitHub Pages - RECOMMENDED

**Ưu điểm:**
- Miễn phí
- HTTPS tự động
- Không cần server

**Bước 1: Push lên GitHub**

```bash
git add .
git commit -m "Initial commit: ECC P-512 Web App"
git push -u origin main
```

**Bước 2: Enable GitHub Pages**

```
1. Trên GitHub, vào Settings
2. Chọn Pages (trái sidebar)
3. Source: Deploy from a branch
4. Branch: main, Folder: / (root)
5. Save
6. Sẽ có URL: https://hoanqguan.github.io/versionterminantrwa
```

**Bước 3: Test**

```bash
# Chờ 1-2 phút, sau đó truy cập
https://hoanqguan.github.io/versionterminantrwa
```

**Cấu hình Custom Domain (Optional):**

```
1. Mua domain từ Namecheap, GoDaddy, v.v.
2. Setup DNS records (A record hoặc CNAME)
3. Thêm custom domain vào GitHub Pages settings
```

### 🥈 Option 2: Vercel

**Yêu điểm:**
- HTTPS tự động
- CDN global
- Analytics

**Bước 1: Tạo tài khoản**

```bash
# Truy cập https://vercel.com
# Đăng ký/Đăng nhập
```

**Bước 2: Deploy**

```bash
# Cài Vercel CLI
npm install -g vercel

# Deploy
vercel

# Chọn project name & region
# Sẽ có URL: https://ecc-webapp.vercel.app
```

### 🥉 Option 3: Netlify

**Ưu điểm:**
- HTTPS tự động
- Continuous deployment
- Form submissions

**Bước 1: Connect GitHub**

```bash
# Truy cập https://netlify.com
# Chọn "Connect from Git"
# Chọn GitHub repo
```

**Bước 2: Configure**

```
Build command: (leave empty)
Publish directory: .
```

**Bước 3: Deploy**

```
Netlify sẽ tự deploy
URL: https://ecc-webapp.netlify.app
```

### Option 4: Self-Hosted VPS

**Yêu cầu**: Server, Domain

**Nginx Setup:**

```bash
# 1. SSH vào server
ssh user@your-vps.com

# 2. Clone repo
git clone https://github.com/hoanqguan/versionterminantrwa.git
cd versionterminantrwa

# 3. Cấu hình Nginx
sudo nano /etc/nginx/sites-available/default

# Thêm:
server {
    listen 80;
    server_name yourdomain.com;
    
    location / {
        root /path/to/versionterminantrwa;
        index index.html;
    }
}

# 4. Restart Nginx
sudo systemctl restart nginx

# 5. Setup HTTPS (Let's Encrypt)
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
```

---

## 🔧 Troubleshooting

### ❌ "404 Not Found" hoặc "File not found"

**Vấn đề**: Brainpool.js không được tìm thấy

**Giải pháp**:
```bash
# Kiểm tra file tồn tại
ls -la lib/brainpool.js

# Nếu không tồn tại, tải lại
mkdir -p lib
curl -o lib/brainpool.js https://raw.githubusercontent.com/hoanqguan/ECC-SHA512bit/main/src/lib/brainpool.js
```

### ❌ "CORS Error" hoặc "Cross-Origin Request Blocked"

**Vấn đề**: Ứng dụng bị block bởi CORS policy

**Giải pháp**:
```bash
# Chạy qua HTTP server (không phải file://)
python -m http.server 8000

# Hoặc dùng Live Server
# Hoặc deploy lên domain khác với header CORS
```

### ❌ "app.js is not a module" hoặc "import error"

**Vấn đề**: Browser không nhận diện ES6 modules

**Giải pháp**:
```html
<!-- Kiểm tra index.html có dòng này không: -->
<script src="app.js" type="module"></script>

<!-- Nếu không có, thêm type="module" -->
```

### ❌ "Blank page" hoặc "Nothing displays"

**Vấn đề**: JavaScript lỗi

**Giải pháp**:
```bash
# 1. Mở DevTools (F12)
# 2. Chọn tab Console
# 3. Xem lỗi nào
# 4. Fix theo error message

# Thường là:
# - brainpool.js path sai
# - Syntax error trong app.js
# - Missing dependency
```

### ❌ "Slow performance" hoặc "Freezing"

**Vấn đề**: Sinh khoá/mã hóa lâu

**Giải pháp**:
```
- Đó là bình thường (JavaScript pure)
- Chờ hoàn tất (1-5 giây)
- Nếu > 10 giây, check browser console
- Nếu cần nhanh hơn, dùng WebAssembly
```

### ❌ "Private key không hoạt động"

**Vấn đề**: Paste private key sai định dạng

**Giải pháp**:
```
1. Kiểm tra format PEM:
   -----BEGIN PRIVATE KEY-----
   [base64 content]
   -----END PRIVATE KEY-----

2. Không có khoảng trắng hoặc ký tự lạ
3. Không được break line
```

---

## ⚡ Performance

### Benchmark

| Operation | Time (ms) |
|-----------|----------|
| Generate Key | 500-1000 |
| Sign | 300-500 |
| Verify | 300-500 |
| Encrypt | 400-800 |
| Decrypt | 400-800 |

**Note**: Thời gian phụ thuộc vào browser và máy

### Optimization Tips

1. **Minimize**: Dùng minifier cho styles.css và app.js
   ```bash
   npm install -g minify
   minify styles.css > styles.min.css
   ```

2. **Gzip**: Bật compression trên server
   ```nginx
   gzip on;
   gzip_types text/plain text/css application/javascript;
   ```

3. **Cache**: Dùng service worker
   ```javascript
   // Create service-worker.js
   self.addEventListener('install', event => {
       event.waitUntil(
           caches.open('v1').then(cache => {
               return cache.addAll([
                   '/',
                   '/index.html',
                   '/styles.css',
                   '/app.js',
                   '/lib/brainpool.js'
               ]);
           })
       );
   });
   ```

4. **WebAssembly**: Rewrite cryptographic operations
   - Nhanh hơn JavaScript 10-100x
   - Complex setup
   - Recommended cho production

---

## 📊 Monitoring

### Google Analytics

```html
<!-- Thêm vào </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'GA_ID');
</script>
```

### Error Tracking (Sentry)

```html
<!-- Thêm vào </head> -->
<script src="https://browser.sentry-cdn.com/7.0.0/bundle.min.js"></script>
<script>
    Sentry.init({ dsn: 'YOUR_DSN' });
</script>
```

---

## 🎓 Next Steps

1. ✅ Deploy ứng dụng online
2. ✅ Setup custom domain
3. ✅ Enable HTTPS (Let's Encrypt)
4. ✅ Add analytics
5. ✅ Add error tracking
6. ✅ Optimize performance
7. ✅ Add PWA support

---

## 💬 Support

Cần giúp?
- 📧 Email: hoanqguan@gmail.com
- 🐛 Issues: https://github.com/hoanqguan/versionterminantrwa/issues
- 💬 Discussions: https://github.com/hoanqguan/versionterminantrwa/discussions

---

**Happy deploying! 🚀**
