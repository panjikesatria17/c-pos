# POS System - Modern, Secure, Production Ready

Build dengan Laravel 11, MySQL, Sanctum, Service Layer, dan Clean Architecture.

## Tech Stack

- **Backend**: Laravel 11
- **Database**: MySQL
- **Authentication**: Sanctum (API) + Session (Web)
- **UI**: Blade + Tailwind CSS + ChartJS
- **Pattern**: Service Layer, Repository Pattern, Clean Architecture

## Fitur Utama

### Phase 1: Backend API

- ✅ Autentikasi Sanctum dengan device_uuid
- ✅ Sales Sync (batch, UUID, DB transaction, stock decrement)
- ✅ Product Sync (dengan filter updated_at)
- ✅ Cash Session (open/close, audit log, balance validation)

### Phase 2: Web Dashboard

- ✅ Role-Based Access Control (admin, kasir, owner)
- ✅ Dashboard KPI (omzet, profit, expenses)
- ✅ Master Data CRUD (products, categories, suppliers)
- ✅ Reports (sales, stock, financial dengan export CSV)

### Phase 3: Frontend UI

- ✅ Admin Layout (sidebar, topbar, footer dengan Tailwind)
- ✅ Dashboard dengan ChartJS
- ✅ Kasir Web UI (product search, cart, real-time total)

## Instalasi & Setup

### 1. Clone & Install Dependency

```bash
cd d:/sample_project/sample-pos
composer install
npm install
```

### 2. Environment & Database

```bash
cp .env.example .env
php artisan key:generate

# Sesuaikan .env untuk MySQL
php artisan migrate
php artisan db:seed
```

### 3. Jalankan Dev Server

```bash
# Terminal 1: PHP
php artisan serve

# Terminal 2: Vite (untuk Tailwind + assets)
npm run dev
```

Akses:

- Web: http://localhost:8000
- API: http://localhost:8000/api

## Akun Login Default

```
Email: admin@example.com
Password: password
Role: admin
Store: Toko Utama
```

## API Endpoints

### Auth

- `POST /api/login` - Login dengan device_uuid, output: token + store_id

### Sales Sync (Offline)

- `POST /api/sync/sales` - Batch sales dengan UUID untuk offline sync
    - Body: `{ sales: [{ uuid_local, user_id, store_id, total, sold_at, details }] }`

### Product Sync

- `GET /api/sync/products?updated_at=2026-02-04T00:00:00Z` - Ambil produk yang berubah

### Cash Session

- `POST /api/cash-session/open` - Buka sesi kas
    - Body: `{ user_id, store_id, opening_balance }`
- `POST /api/cash-session/close` - Tutup sesi kas
    - Body: `{ user_id, store_id, closing_balance }`

## Web Routes

### Admin/Owner

- `/dashboard` - Dashboard KPI
- `/products` - Manage produk (CRUD)
- `/categories` - Manage kategori
- `/suppliers` - Manage supplier
- `/reports/sales` - Laporan penjualan (dengan export CSV)
- `/reports/stock` - Laporan stok (dengan export CSV)
- `/reports/financial` - Ringkasan keuangan (dengan export CSV)

### Kasir

- `/kasir` - Kasir UI (product search, cart, submit ke API)

## Database Schema

### Tabel Utama

- `users` - User dengan role & store
- `roles` - Role (admin, kasir, owner)
- `stores` - Toko/cabang
- `products` - Produk dengan cost, category, supplier
- `categories` - Kategori produk
- `suppliers` - Supplier
- `sales` - Penjualan dengan uuid_local (offline sync)
- `sales_details` - Detail penjualan
- `stock_histories` - Log perubahan stok
- `devices` - Device kasir (untuk offline sync)
- `cash_sessions` - Sesi kas
- `audit_logs` - Log aksi (untuk compliance)
- `expenses` - Expenses/biaya

## Struktur Folder

```
app/
├── Http/
│   ├── Controllers/ (tipis, hanya request/response)
│   ├── Middleware/ (RoleMiddleware untuk RBAC)
│   └── Requests/ (FormRequest untuk validasi)
├── Models/ (Eloquent dengan relasi)
├── Services/ (logika bisnis)
└── Repositories/ (akses data)

database/
├── migrations/ (UUID, foreign key, index)
└── seeders/ (role, store, admin user)

resources/
├── views/
│   ├── layouts/app.blade.php (sidebar role-based)
│   ├── dashboard/ (KPI + ChartJS)
│   ├── products/ (CRUD UI)
│   ├── categories/ (CRUD UI)
│   ├── suppliers/ (CRUD UI)
│   ├── reports/ (sales, stock, financial)
│   └── cashier/ (kasir web UI)
├── css/app.css (Tailwind v4)
└── js/app.js (ChartJS)

routes/
├── api.php (API endpoints dengan Sanctum)
└── web.php (Web routes dengan RBAC middleware)
```

## Best Practice Diterapkan

✅ **Clean Architecture**: Controller tipis, semua logika di Service Layer
✅ **Repository Pattern**: Database queries terpisah, mudah ditest
✅ **DB Transaction**: Sales sync menggunakan transaction untuk atomicity
✅ **UUID**: Untuk offline sync dan distributed system
✅ **RBAC**: Role-based access control di web dan middleware
✅ **Validation**: FormRequest untuk validasi input
✅ **Logging**: Audit logs untuk compliance
✅ **Error Handling**: Try-catch dan logging error
✅ **Security**: Sanctum untuk API, CSRF protection, password hashing
✅ **Scalability**: Indexed queries, aggregate untuk dashboard, CSV export

## Testing API dengan CURL

### 1. Login & Dapatkan Token

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "password",
    "device_uuid": "device-123"
  }'
```

Response:

```json
{
    "token": "3|xxxx...",
    "user": { "id": "xxx", "name": "Admin", "email": "admin@example.com" },
    "store_id": "xxx"
}
```

### 2. Sync Sales Offline

```bash
curl -X POST http://localhost:8000/api/sync/sales \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer 3|xxxx..." \
  -d '{
    "sales": [{
      "uuid_local": "550e8400-e29b-41d4-a716-446655440000",
      "user_id": "xxx",
      "store_id": "xxx",
      "total": 150000,
      "sold_at": "2026-02-04T10:00:00Z",
      "details": [
        {
          "product_id": "xxx",
          "qty": 2,
          "price": 50000,
          "subtotal": 100000
        }
      ]
    }]
  }'
```

### 3. Sync Products

```bash
curl -X GET 'http://localhost:8000/api/sync/products?updated_at=2026-02-01T00:00:00Z' \
  -H "Authorization: Bearer 3|xxxx..."
```

## Next Steps (Opsional)

- Mobile app (Flutter/React Native) untuk kasir offline-first
- Real-time dashboard websocket (Laravel Reverb)
- Advanced reporting (Excel export, PDF invoice)
- Multi-branch reporting & consolidation
- Notification system (WhatsApp, Email)
- Integration dengan payment gateway

## License

MIT
