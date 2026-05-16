# Optical Retail Management System

Ứng dụng quản lý và bán lẻ kính mắt dạng full-stack, gồm backend Express/MySQL và frontend React/Vite. Project hiện có luồng mua hàng cho khách, trang quản trị cho staff/admin, thử kính ảo bằng camera và chatbot tư vấn sản phẩm dựa trên RAG.

## Trạng thái hiện tại

- Backend Node.js/Express theo hướng MVC, dùng CommonJS.
- Database MySQL, truy cập qua Sequelize. Schema và dữ liệu mẫu nằm trong `backend/eyewear_db.sql`.
- Frontend React 19 + Vite, dùng React Router, Axios, Tailwind CSS.
- Xác thực bằng JWT access token và refresh token qua cookie.
- Phân quyền `customer`, `staff`, `admin`.
- Upload/static assets phục vụ qua `/uploads`.
- Chatbot RAG gọi DeepSeek API và AI service Python nội bộ để embedding/rerank.
- Chưa có test tự động thực sự: script `npm test` trong `backend` hiện chỉ báo `No tests configured`.

## Tính năng chính

### Khách hàng

- Đăng ký, đăng nhập, đăng xuất, refresh token.
- Quên mật khẩu, đặt lại mật khẩu bằng OTP, đổi mật khẩu.
- Cập nhật hồ sơ cá nhân.
- Xem danh sách sản phẩm, lọc/tìm kiếm/sắp xếp sản phẩm.
- Xem chi tiết sản phẩm, biến thể màu, hình ảnh, model 3D nếu có.
- Thử kính ảo bằng webcam với MediaPipe + Three.js.
- Giỏ hàng cho khách chưa đăng nhập bằng `localStorage`.
- Giỏ hàng tài khoản đăng nhập qua backend.
- Hợp nhất giỏ hàng local sau khi đăng nhập.
- Checkout, xem lịch sử đơn hàng, hủy đơn.
- Quản lý địa chỉ.
- Đánh giá/comment sản phẩm đã mua.
- Chat với trợ lý tư vấn kính.

### Staff/Admin

- Đăng nhập khu vực quản trị.
- Dashboard quản trị.
- Quản lý sản phẩm và biến thể.
- Quản lý danh mục, thương hiệu.
- Quản lý mã giảm giá và gán/bỏ sản phẩm khỏi mã giảm giá.
- Quản lý đơn hàng, cập nhật trạng thái, đánh dấu đã thanh toán.
- Kiểm duyệt/xóa comment.
- Admin có thêm quyền quản lý người dùng, đổi role, khóa/mở tài khoản.

## Tech Stack

### Backend

- Node.js
- Express 5
- Sequelize 6
- MySQL/MySQL2
- JWT
- bcryptjs
- nodemailer
- express-validator
- cors
- morgan
- DeepSeek API
- Python FastAPI AI service cho embedding/rerank

### Frontend

- React 19
- Vite 8
- React Router DOM 7
- Axios
- Tailwind CSS 4
- Three.js
- MediaPipe Tasks Vision

## Cấu trúc thư mục

```text
optical_retail_management_system/
|-- backend/
|   |-- ai-service/              # FastAPI service cho embedding/rerank
|   |-- data/rag/                # Dataset JSONL cho chatbot RAG
|   |-- scripts/                 # Script setup AI, build index, test chatbot
|   |-- src/
|   |   |-- config/
|   |   |-- controllers/
|   |   |-- middlewares/
|   |   |-- models/
|   |   |-- repositories/
|   |   |-- routes/
|   |   |-- services/
|   |   |-- utils/
|   |   `-- validators/
|   |-- uploads/                 # Ảnh sản phẩm và model 3D
|   |-- .env.example
|   |-- eyewear_db.sql
|   |-- package.json
|   `-- server.js
|-- frontend/
|   |-- public/
|   |-- src/
|   |   |-- components/
|   |   |-- context/
|   |   |-- layouts/
|   |   |-- pages/
|   |   |-- services/
|   |   `-- utils/
|   |-- package.json
|   `-- vite.config.js
`-- README.md
```

## Yêu cầu môi trường

- Node.js LTS mới, khuyến nghị Node.js 20+.
- npm.
- MySQL 8+ hoặc MariaDB tương thích.
- Python 3.10+ nếu chạy chatbot AI service.
- Browser hỗ trợ camera nếu dùng tính năng thử kính ảo.

## Cài đặt nhanh

### 1. Tạo database

Tạo database MySQL, ví dụ:

```sql
CREATE DATABASE eyewear_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Import schema và seed:

```bash
mysql -u root -p eyewear_db < backend/eyewear_db.sql
```

File SQL hiện tạo các bảng `Users`, `Address`, `User_Address`, `Categories`, `Brands`, `Products`, `Product_Variants`, `Discounts`, `Product_Discount`, `Orders`, `Product_Order`, `Comments` và dữ liệu mẫu.

### 2. Cài backend

```bash
cd backend
npm install
```

Tạo file `.env` từ file mẫu:

```powershell
Copy-Item .env.example .env
```

Hoặc trên macOS/Linux:

```bash
cp .env.example .env
```

Cấu hình tối thiểu trong `backend/.env`:

```env
PORT=3000
CORS_ORIGIN=http://localhost:5173

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=eyewear_db

JWT_ACCESS_SECRET=change_me_access_secret
JWT_REFRESH_SECRET=change_me_refresh_secret
ACCESS_TOKEN_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d
REFRESH_TOKEN_COOKIE_NAME=refreshToken
REFRESH_TOKEN_COOKIE_SAME_SITE=lax

OTP_EXPIRES_IN_MINUTES=5
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_FROM=
```

Chạy backend:

```bash
npm run dev
```

Hoặc:

```bash
npm start
```

Backend mặc định chạy tại:

```text
http://localhost:3000
```

Health check:

```http
GET /
```

Response mong đợi:

```json
{
  "message": "Optical retail management API is running"
}
```

### 3. Cài frontend

Mở terminal khác:

```bash
cd frontend
npm install
```

Tạo `frontend/.env.local`:

```env
VITE_API_URL=http://localhost:3000
```

Chạy frontend:

```bash
npm run dev
```

Vite thường chạy tại:

```text
http://localhost:5173
```

## Scripts

### Backend

Chạy trong thư mục `backend/`.

| Lệnh | Mô tả |
| --- | --- |
| `npm run dev` | Chạy Express bằng nodemon |
| `npm start` | Chạy Express bằng Node |
| `npm run chatbot:setup-ai` | Tạo Python venv và cài dependencies cho AI service |
| `npm run chatbot:ai` | Chạy AI service embedding/rerank |
| `npm run chatbot:index` | Build `data/rag/vector_index.json` từ `data/rag/rag_chunks.jsonl` |
| `npm run chatbot:test` | Gửi bộ câu hỏi test chatbot |
| `npm test` | Hiện chưa có test tự động |

### Frontend

Chạy trong thư mục `frontend/`.

| Lệnh | Mô tả |
| --- | --- |
| `npm run dev` | Chạy Vite dev server |
| `npm run build` | Build production |
| `npm run preview` | Preview bản build |
| `npm run lint` | Chạy ESLint |

## Tài khoản và phân quyền

| Role | Đăng nhập qua | Quyền chính |
| --- | --- | --- |
| `customer` | `/auth/login` | Mua hàng, quản lý profile/địa chỉ/giỏ hàng/đơn hàng, đánh giá sản phẩm |
| `staff` | `/admin/login` | Quản lý catalog, mã giảm giá, đơn hàng, comment |
| `admin` | `/admin/login` | Toàn bộ quyền staff và quản lý người dùng |

Seed SQL hiện có tài khoản staff:

```text
email: staff@mail.com
password: Staff@123
```

Với khách hàng, có thể đăng ký tài khoản mới từ UI hoặc API `/auth/register`.

## Frontend Routes

### Public/customer

```text
/
/login
/register
/forgot-password
/reset-password
/products
/products/:id
/cart
/checkout
/my-account
```

### Admin

```text
/admin
/admin/products
/admin/products/new
/admin/products/:id/edit
/admin/orders
/admin/users
/admin/categories
/admin/brands
/admin/discounts
```

## API chính

Base URL backend mặc định:

```text
http://localhost:3000
```

| Nhóm | Endpoint chính |
| --- | --- |
| Health | `GET /` |
| Static uploads | `GET /uploads/<file>` |
| Auth customer | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `POST /auth/refresh-token`, `POST /auth/forgot-password`, `POST /auth/reset-password`, `POST /auth/change-password`, `PUT /auth/profile`, `PUT /auth/me` |
| Auth admin/staff | `POST /admin/login`, `POST /admin/refresh-token`, `POST /admin/logout`, `GET /admin/me` |
| User management | `GET /admin/users`, `GET /admin/users/:id`, `PATCH /admin/users/:id/role`, `PATCH /admin/users/:id/active` |
| Products | `GET /products`, `GET /products/:productId`, `GET /products/:productId/related`, `POST /products`, `PUT /products/:productId`, `DELETE /products/:productId`, `DELETE /products/:productId/variants/:variantId` |
| Categories | `GET /categories`, `GET /categories/:id`, `POST /categories`, `PUT /categories/:id`, `DELETE /categories/:id` |
| Brands | `GET /brands`, `GET /brands/:id`, `POST /brands`, `PUT /brands/:id`, `DELETE /brands/:id` |
| Cart | `GET /cart`, `POST /cart/items`, `PUT /cart/items/:variantId`, `DELETE /cart/items/:variantId`, `DELETE /cart` |
| Addresses | `GET /addresses`, `GET /addresses/:id`, `POST /addresses`, `PUT /addresses/:id`, `DELETE /addresses/:id` |
| Discounts | `GET /discounts`, `GET /discounts/:id`, `POST /discounts`, `PUT /discounts/:id`, `DELETE /discounts/:id`, `POST /discounts/:id/products/:productId`, `DELETE /discounts/:id/products/:productId` |
| Orders | `POST /orders/checkout`, `GET /orders`, `GET /orders/:id`, `POST /orders/:id/cancel`, `GET /orders/admin/all`, `GET /orders/admin/:id`, `PATCH /orders/admin/:id/status`, `PATCH /orders/admin/:id/mark-paid` |
| Comments | `GET /variants/:variantId/comments`, `GET /comments/:id`, `POST /comments`, `PUT /comments/:id`, `DELETE /comments/:id` |
| Chatbot | `POST /api/chatbot/chat` |

Các endpoint ghi dữ liệu cho catalog/discount/order admin cần token của `staff` hoặc `admin`. Các endpoint giỏ hàng, địa chỉ, checkout, đổi mật khẩu cần token đăng nhập.

## Chatbot RAG

Chatbot gồm 3 phần:

- Backend route: `POST /api/chatbot/chat`.
- Dữ liệu RAG: `backend/data/rag/rag_chunks.jsonl`.
- AI service Python: `backend/ai-service/`, cung cấp `/embed` và `/rerank`.

Cấu hình thêm trong `backend/.env` nếu chạy chatbot:

```env
DEEPSEEK_API_KEY=
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-chat

RAG_CHUNKS_PATH=data/rag/rag_chunks.jsonl
RAG_INDEX_PATH=data/rag/vector_index.json
RAG_TEST_QUESTIONS_PATH=data/rag/test_questions.jsonl

EMBEDDING_API_URL=http://localhost:8001/embed
RERANK_API_URL=http://localhost:8001/rerank
USE_RERANK=false

AI_SERVICE_DIR=ai-service
AI_SERVICE_HOST=127.0.0.1
AI_SERVICE_PORT=8001

RAG_TOP_K=5
RAG_MIN_SCORE=0.3
```

Thiết lập lần đầu:

```bash
cd backend
npm run chatbot:setup-ai
```

Chạy chatbot local:

```bash
cd backend
npm run chatbot:ai
```

Mở terminal khác để build vector index:

```bash
cd backend
npm run chatbot:index
```

Sau đó chạy backend:

```bash
cd backend
npm run dev
```

Test API:

```http
POST http://localhost:3000/api/chatbot/chat
Content-Type: application/json
```

```json
{
  "message": "Gọng kính nào phù hợp để đi nắng?"
}
```

Lưu ý: lần đầu chạy AI service có thể tải model về máy, nên sẽ mất thời gian và cần kết nối mạng.

## Ghi chú vận hành

- Không commit `.env`, `.env.local`, `node_modules`, `dist`, `backend/ai-service/.venv`.
- Không commit `backend/data/rag/vector_index.json` vì có thể build lại.
- Nếu frontend bị lỗi CORS khi gọi API, kiểm tra `CORS_ORIGIN` trong `backend/.env`; với Vite dev thường cần `http://localhost:5173`.
- Frontend đang đọc API base URL từ `VITE_API_URL`, fallback là `http://localhost:3000`.
- Access token được frontend lưu trong `localStorage` với key `accessToken`.
- Thông tin user được lưu trong `localStorage` với key `user`.
- Refresh token được gửi qua cookie, request Axios bật `withCredentials`.
- Tính năng thử kính ảo cần camera và các file model 3D/image trong `backend/uploads`.
- Một số dữ liệu seed và assets hiện chỉ phục vụ demo/local development.

## Khoiwashere