# 🔐 ECC P-512 Web Application

Ứng dụng web mã hóa, giải mã và ký điện tử sử dụng đường cong Elliptic P-512 Brainpool (RFC 5639).

## ✨ Tính Năng Chính

### 🔑 **Sinh Khoá**
- Tạo cặp private/public key mới
- Private key: 64 bytes scalar (giữ bí mật!)
- Public key: 129 bytes uncompressed point
- Fingerprint: SHA-256 của public key

### 🔒 **Mã Hóa**
- ECIES-style encryption
- Ephemeral ECDH key agreement
- SHA-512 KDF (Key Derivation Function)
- AES-256-CBC encryption
- HMAC-SHA256 message authentication
- Output: Base64 encoded (R || IV || Ciphertext || MAC)

### 🔓 **Giải Mã**
- Decrypt ECIES ciphertext
- MAC verification trước decrypt (tránh padding oracle attacks)
- Trả về plaintext hoặc lỗi nếu không hợp lệ

### ✍️ **Ký Điện Tử**
- ECDSA-SHA512 digital signature
- Random k value cho mỗi lần ký
- Output: Base64 encoded (r || s, mỗi 64 bytes)

### ✔️ **Xác Minh Chữ Ký**
- Verify ECDSA-SHA512 signatures
- Kiểm tra tính toàn vẹn và xác thực của tin nhắn
- Trả về true/false hoặc lỗi

---

## 🚀 Chạy Ứng Dụng

### Yêu Cầu
- Web browser (Chrome, Firefox, Safari, Edge)
- Modern JavaScript support (ES6 modules)
- File `lib/brainpool.js` từ repository ECC-SHA512bit

### Bước 1: Tải Brainpool Library

```bash
# Tạo thư mục lib
mkdir -p lib

# Tải brainpool.js
curl -o lib/brainpool.js https://raw.githubusercontent.com/hoanqguan/ECC-SHA512bit/main/src/lib/brainpool.js
```

### Bước 2: Chọn Một Cách Chạy

#### 🥇 Option A: Live Server (VS Code) - RECOMMENDED
```
1. Chuột phải index.html
2. Chọn "Open with Live Server"
3. Trang sẽ mở tự động
```

#### 🥈 Option B: Python HTTP Server
```bash
python -m http.server 8000
# Truy cập: http://localhost:8000
```

#### 🥉 Option C: Node.js HTTP Server
```bash
npm install -g http-server
http-server
# Truy cập: http://localhost:8080
```

#### Option D: npm http-server
```bash
npx http-server
# Truy cập: http://localhost:8080
```

---

## 📖 Hướng Dẫn Sử Dụng

### Tab 🔑 Sinh Khoá

1. Nhấn nút "Sinh khoá mới"
2. Ứng dụng sẽ tạo private key và public key
3. Copy hoặc tải xuống cả hai khoá
4. Lưu private key ở nơi an toàn
5. Chia sẻ public key với người khác

**Lưu ý:**
- Private key **KHÔNG BAO GIỜ** chia sẻ
- Nếu mất private key, không thể giải mã tin nhắn
- Fingerprint giúp xác minh chính xác của public key

### Tab 🔒 Mã Hóa

1. Dán public key của người nhận
2. Nhập tin nhắn cần mã hóa
3. Nhấn "Mã hóa"
4. Copy hoặc tải bản mã hóa
5. Gửi cho người nhận

**Ví dụ:**
```
Public Key: -----BEGIN PUBLIC KEY-----
             AAAA1234567890ABCDEF...
             -----END PUBLIC KEY-----

Tin nhắn: Hello, World!

Bản mã hóa: FqkqNFXXXXX...[dài 200+ ký tự]
```

### Tab 🔓 Giải Mã

1. Dán private key của bạn
2. Dán bản mã hóa
3. Nhấn "Giải mã"
4. Xem tin nhắn gốc

**Lưu ý:**
- Chỉ người có private key mới giải mã được
- Nếu chữ ký sai, sẽ báo lỗi
- Không thể giải mã bản mã hóa do người khác tạo

### Tab ✍️ Ký

1. Dán private key của bạn
2. Nhập tin nhắn cần ký
3. Nhấn "Ký"
4. Copy hoặc tải chữ ký
5. Chia sẻ tin nhắn + chữ ký + public key

**Ví dụ:**
```
Tin nhắn: I agree to this contract
Chữ ký: ABC123DEF456...[128 bytes base64]
Public Key: -----BEGIN PUBLIC KEY-----...
```

### Tab ✔️ Xác Minh

1. Dán public key của người ký
2. Nhập tin nhắn gốc
3. Dán chữ ký
4. Nhấn "Xác minh"
5. Xem kết quả (✓ hợp lệ hoặc ✕ không hợp lệ)

**Lưu ý:**
- Nếu tin nhắn bị sửa → chữ ký không hợp lệ
- Nếu chữ ký bị sửa → không hợp lệ
- Nếu dùng public key sai → không hợp lệ

---

## 💡 Ví Dụ Thực Tế

### Ví Dụ 1: Trao Đổi Tin Nhắn Bí Mật

**Alice và Bob muốn gửi tin nhắn bí mật cho nhau**

```
1. Alice sinh khoá: [Alice-Private, Alice-Public]
2. Bob sinh khoá: [Bob-Private, Bob-Public]
3. Alice và Bob chia sẻ public key cho nhau
4. Alice muốn gửi "Secret message" cho Bob:
   - Dùng Tab "Mã hóa"
   - Dán Bob-Public
   - Nhập "Secret message"
   - Copy bản mã hóa gửi cho Bob
5. Bob nhận bản mã hóa:
   - Dùng Tab "Giải mã"
   - Dán Bob-Private
   - Dán bản mã hóa
   - Đọc: "Secret message"
```

### Ví Dụ 2: Ký Và Xác Minh Tài Liệu

**Alice muốn ký tài liệu để Bob xác minh**

```
1. Alice sinh khoá: [Alice-Private, Alice-Public]
2. Alice ký tài liệu:
   - Dùng Tab "Ký"
   - Dán Alice-Private
   - Nhập nội dung tài liệu
   - Copy chữ ký
3. Alice gửi:
   - Nội dung tài liệu
   - Chữ ký
   - Alice-Public
4. Bob xác minh:
   - Dùng Tab "Xác minh"
   - Dán Alice-Public
   - Nhập nội dung tài liệu
   - Dán chữ ký
   - Kết quả: ✓ Chữ ký hợp lệ!
```

---

## 🔒 Bảo Mật

### ✅ Điểm Mạnh

- **P-512 Brainpool**: 512-bit elliptic curve (RFC 5639)
- **ECDSA-SHA512**: Digital signatures (FIPS-level)
- **ECIES**: Integrated encryption scheme
- **AES-256-CBC**: Military-grade encryption
- **HMAC-SHA256**: Message authentication
- **Client-side processing**: Không gửi data lên server
- **No external dependencies**: Chỉ cần brainpool.js

### ⚠️ Lưu Ý

- **Private key bảo mật**: Giữ bí mật, không chia sẻ
- **Browser security**: Sử dụng HTTPS khi deploy online
- **Backup keys**: Lưu backup private key ở nơi an toàn
- **Don't lose private key**: Không thể khôi phục
- **Performance**: JavaScript implementation chậm hơn native

### 🛡️ Recommendations

1. **Sử dụng HTTPS** khi deploy online
2. **Backup private key** trước khi sử dụng
3. **Xác minh public key** bằng fingerprint
4. **Không dùng trên public WiFi** (nếu khả dĩ)
5. **Update browser** để bảo mật tốt nhất

---

## ❓ FAQ

### Q: Dữ liệu được gửi đâu?
**A:** Không được gửi đâu! Tất cả xử lý diễn ra trên browser của bạn (client-side).

### Q: Private key lưu ở đâu?
**A:** Private key không được lưu anywhere. Bạn phải copy/tải về và lưu an toàn.

### Q: Nếu mất private key sao?
**A:** Không thể khôi phục. Hãy backup private key ngay khi sinh.

### Q: Dùng ký nào cho production?
**A:** ECDSA-SHA512 đủ an toàn cho production. Nhưng nên dùng hardware security key.

### Q: Tại sao mã hóa lâu?
**A:** JavaScript pure không nhanh bằng native. Nếu cần tốc độ, dùng WebAssembly.

### Q: Có thể dùng trên mobile không?
**A:** Được! Ứng dụng responsive trên tất cả devices (iPhone, Android).

### Q: Có thể deploy online không?
**A:** Được! Xem file SETUP.md để biết cách deploy lên GitHub Pages, Vercel, Netlify.

---

## 📁 Cấu Trúc File

```
versionterminantrwa/
├── index.html              # Giao diện HTML
├── styles.css              # Thiết kế CSS
├── app.js                  # Logic JavaScript
├── README.md               # Tài liệu này
├── SETUP.md                # Hướng dẫn setup & deploy
├── package.json            # NPM config (optional)
└── lib/
    └── brainpool.js        # ECC library (tải từ ECC-SHA512bit)
```

---

## 🔗 Liên Kết

- **GitHub Repository**: https://github.com/hoanqguan/versionterminantrwa
- **ECC-SHA512bit Library**: https://github.com/hoanqguan/ECC-SHA512bit
- **RFC 5639 Brainpool**: https://tools.ietf.org/html/rfc5639
- **ECIES Specification**: https://en.wikipedia.org/wiki/Integrated_Encryption_Scheme

---

## 📄 Giấy Phép

MIT License - Tự do sử dụng, sửa đổi, và phân phối.

---

## 👨‍💻 Người Phát Triển

- **Tác Giả**: Hoàn Quan (@hoanqguan)
- **Năm**: 2026
- **Ngôn Ngữ**: JavaScript (ES6 Modules)
- **Browser Support**: Chrome 90+, Firefox 88+, Safari 15+, Edge 90+

---

## 🐛 Bug Report

Tìm thấy bug? Vui lòng tạo issue:
https://github.com/hoanqguan/versionterminantrwa/issues

---

## 💬 Liên Hệ

Có câu hỏi? Liên hệ tôi:
- GitHub: @hoanqguan
- Email: hoanqguan@gmail.com

---

**Enjoy secure encryption! 🔐**
