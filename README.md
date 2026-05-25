# 漢字 HánTự Cards – Web Bán Bộ Bài Tiếng Trung

> Website thương mại điện tử bán bộ bài flash card học tiếng Trung, xây dựng bằng HTML/CSS thuần + Python FastAPI.

---

## 📁 Cấu trúc dự án

```
chinese-cards/
├── frontend/
│   ├── assets/
│   │   └── css/
│   │       └── main.css          ← CSS dùng chung cho toàn bộ trang
│   └── pages/
│       ├── index.html            ← Trang chủ
│       ├── products.html         ← Danh sách sản phẩm + lọc/tìm kiếm
│       ├── product-detail.html   ← Chi tiết sản phẩm
│       ├── cart.html             ← Giỏ hàng + mã giảm giá
│       ├── checkout.html         ← Thanh toán (PayOS QR, COD, Momo)
│       ├── auth.html             ← Đăng nhập / Đăng ký / Quên MK
│       ├── account.html          ← Tài khoản người dùng
│       └── admin.html            ← Bảng điều khiển admin
│
└── backend/
    ├── main.py                   ← FastAPI app entry point
    ├── database.py               ← SQLAlchemy setup
    ├── models.py                 ← Database models
    ├── schemas.py                ← Pydantic schemas
    ├── requirements.txt
    ├── .env.example
    ├── routers/
    │   ├── auth.py               ← Đăng ký, đăng nhập, OAuth, OTP
    │   ├── products.py           ← CRUD sản phẩm, upload ảnh
    │   ├── orders.py             ← Tạo/xem/hủy đơn hàng
    │   ├── cart.py               ← Giỏ hàng
    │   ├── users.py              ← Profile, địa chỉ, wishlist
    │   ├── reviews.py            ← Đánh giá sản phẩm
    │   ├── blog.py               ← Blog học tiếng Trung
    │   ├── coupons.py            ← Mã giảm giá
    │   ├── payment.py            ← PayOS integration
    │   └── admin.py              ← Admin dashboard & quản lý
    └── utils/
        └── auth_utils.py         ← JWT, bcrypt, helpers
```

---

## 🚀 Cài đặt và chạy

### Frontend (mở trực tiếp trên trình duyệt)

```bash
# Mở file trực tiếp
open frontend/pages/index.html

# Hoặc dùng Live Server (VS Code extension)
# Hoặc dùng Python HTTP server
cd frontend
python -m http.server 3000
# Truy cập: http://localhost:3000/pages/index.html
```

### Backend (FastAPI)

```bash
cd backend

# 1. Tạo virtual environment
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# 2. Cài thư viện
pip install -r requirements.txt

# 3. Cấu hình biến môi trường
cp .env.example .env
# Chỉnh sửa .env với thông tin thực tế

# 4. Chạy server
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# API docs: http://localhost:8000/api/docs
```

---

## 🌐 Các trang Frontend

| Trang | File | Mô tả |
|-------|------|-------|
| Trang chủ | `index.html` | Hero, sản phẩm nổi bật, testimonials, video demo |
| Sản phẩm | `products.html` | Tìm kiếm, lọc (tuổi/HSK/chủ đề/giá), sắp xếp |
| Chi tiết | `product-detail.html` | Gallery, thông số, đánh giá, thêm giỏ |
| Giỏ hàng | `cart.html` | Chỉnh số lượng, mã giảm giá, gợi ý sản phẩm |
| Thanh toán | `checkout.html` | PayOS QR, Momo, COD, nhập địa chỉ |
| Đăng nhập | `auth.html` | Login, Register, Quên MK + OTP |
| Tài khoản | `account.html` | Đơn hàng, yêu thích, profile, địa chỉ |
| Admin | `admin.html` | Dashboard, quản lý tất cả |

---

## 🔌 API Endpoints

### Auth
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| POST | `/api/auth/register` | Đăng ký |
| POST | `/api/auth/login` | Đăng nhập |
| POST | `/api/auth/oauth` | OAuth Google/Facebook |
| POST | `/api/auth/forgot-password` | Gửi OTP email |
| POST | `/api/auth/verify-otp` | Xác thực OTP |
| POST | `/api/auth/reset-password` | Đặt lại mật khẩu |
| GET  | `/api/auth/me` | Thông tin user hiện tại |

### Products
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET  | `/api/products` | Danh sách (có lọc, phân trang) |
| GET  | `/api/products/featured` | Sản phẩm nổi bật |
| GET  | `/api/products/new-arrivals` | Mới nhất |
| GET  | `/api/products/{slug}` | Chi tiết sản phẩm |
| POST | `/api/products` | [Admin] Tạo sản phẩm |
| PUT  | `/api/products/{id}` | [Admin] Cập nhật |
| DELETE | `/api/products/{id}` | [Admin] Xóa |
| POST | `/api/products/{id}/upload-image` | [Admin] Upload ảnh |
| POST | `/api/products/{id}/upload-preview` | [Admin] Upload preview lá bài |

### Orders
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| POST | `/api/orders` | Tạo đơn hàng |
| GET  | `/api/orders` | Lịch sử đơn của tôi |
| GET  | `/api/orders/{code}` | Chi tiết đơn |
| POST | `/api/orders/{code}/cancel` | Hủy đơn |

### Payment (PayOS)
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| POST | `/api/payment/create-payment-link` | Tạo link PayOS |
| POST | `/api/payment/payos-webhook` | Nhận webhook PayOS |
| GET  | `/api/payment/check-payment/{code}` | Kiểm tra trạng thái |
| POST | `/api/payment/mark-paid/{code}` | Xác nhận đã TT thủ công |

### Admin
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/api/admin/dashboard` | Thống kê tổng quan |
| GET | `/api/admin/orders` | Tất cả đơn hàng |
| PUT | `/api/admin/orders/{code}/status` | Đổi trạng thái đơn |
| GET | `/api/admin/customers` | Danh sách khách hàng |
| GET | `/api/admin/reviews` | Quản lý đánh giá |
| GET | `/api/admin/revenue-chart` | Dữ liệu biểu đồ doanh thu |

---

## 💳 Tích hợp PayOS

1. Đăng ký tại [payos.vn](https://payos.vn)
2. Lấy `Client ID`, `API Key`, `Checksum Key`
3. Thêm vào file `.env`
4. Cấu hình webhook URL: `https://your-domain.com/api/payment/payos-webhook`

**Phương thức thanh toán hỗ trợ:**
- ✅ QR Code chuyển khoản ngân hàng (VietQR)
- ✅ Thanh toán online (Visa, Mastercard, JCB)
- ✅ Ví MoMo
- ✅ COD (thanh toán khi nhận hàng)

---

## 🔐 Đăng nhập mạng xã hội

### Google OAuth
1. Tạo project tại [Google Cloud Console](https://console.cloud.google.com)
2. Enable Google+ API
3. Tạo OAuth 2.0 credentials
4. Thêm `GOOGLE_CLIENT_ID` và `GOOGLE_CLIENT_SECRET` vào `.env`

### Facebook OAuth
1. Tạo app tại [Facebook Developers](https://developers.facebook.com)
2. Thêm Facebook Login product
3. Lấy `App ID` và `App Secret`
4. Thêm vào `.env`

---

## 🗄️ Database

Mặc định dùng **SQLite** (phát triển). Chuyển sang **PostgreSQL** cho production:

```bash
# .env
DATABASE_URL=postgresql://user:password@localhost:5432/hantucards
```

---

## 📦 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3 (thuần), Vanilla JavaScript |
| Backend | Python 3.11+, FastAPI |
| Database | SQLite / PostgreSQL |
| ORM | SQLAlchemy 2.0 |
| Auth | JWT (python-jose), bcrypt (passlib) |
| Payment | PayOS |
| File Upload | Python multipart |
| CSS Fonts | Google Fonts (Noto Serif SC, Noto Sans SC) |
| Icons | Font Awesome 6 |

---

## 👨‍💻 Tài khoản Admin mặc định

Sau khi chạy server lần đầu, tạo admin bằng cách gọi API:

```bash
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@hantucards.vn","password":"Admin@123","full_name":"Admin"}'

# Sau đó update role trong database:
# UPDATE users SET role='admin' WHERE email='admin@hantucards.vn';
```

---

## 📄 License

© 2025 HánTự Cards. Made with ❤️ in Vietnam 🇻🇳
