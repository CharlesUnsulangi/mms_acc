# MMS ACC - Project Context for AI Assistants

## Tentang Proyek
- **Nama**: MMS ACC (Material Management System - Accounting)
- **Framework**: Laravel
- **Bahasa**: PHP
- **Database**: MySQL

## Tech Stack
- Laravel 10.x / 11.x (sesuaikan versi)
- PHP 8.1+
- MySQL 8.0
- Frontend: Blade Templates / Livewire / Vue.js (sesuaikan)
- CSS: Tailwind CSS / Bootstrap (sesuaikan)

## Struktur Proyek Laravel
```
app/
├── Http/
│   ├── Controllers/    # Controller logic
│   ├── Middleware/     # Request middleware
│   └── Requests/       # Form request validation
├── Models/             # Eloquent models
├── Services/           # Business logic services
└── Repositories/       # Data access layer (jika ada)

database/
├── migrations/         # Database migrations
├── seeders/           # Database seeders
└── factories/         # Model factories

resources/
├── views/             # Blade templates
├── js/                # JavaScript files
└── css/               # Stylesheet files

routes/
├── web.php            # Web routes
└── api.php            # API routes
```

## Konvensi Coding

### Penamaan
- **Model**: Singular, PascalCase (contoh: `Account`, `Transaction`)
- **Controller**: PascalCase + Controller (contoh: `AccountController`)
- **Migration**: snake_case dengan timestamp
- **Table**: Plural, snake_case (contoh: `accounts`, `transactions`)
- **Variable/Method**: camelCase

### Database
- Primary key: `id` (auto increment)
- Foreign key: `{table_singular}_id` (contoh: `account_id`)
- Timestamps: `created_at`, `updated_at`
- Soft delete: `deleted_at` (jika diperlukan)

### Bahasa
- Komentar kode: Bahasa Indonesia
- Nama variabel/fungsi: Bahasa Inggris
- Pesan error/UI: Bahasa Indonesia

## Modul Utama (Sesuaikan)
1. **Master Data**
   - Chart of Accounts (Daftar Akun)
   - Customers (Pelanggan)
   - Suppliers (Pemasok)

2. **Transaksi**
   - Journal Entry (Jurnal Umum)
   - Purchase (Pembelian)
   - Sales (Penjualan)
   - Payment (Pembayaran)

3. **Laporan**
   - General Ledger (Buku Besar)
   - Trial Balance (Neraca Saldo)
   - Income Statement (Laporan Laba Rugi)
   - Balance Sheet (Neraca)

## Instruksi untuk AI

### Saat Generate Code:
1. Selalu gunakan type hints di PHP
2. Gunakan Form Request untuk validasi
3. Implementasi Repository Pattern untuk akses data (opsional)
4. Gunakan Resource untuk API response
5. Tambahkan PHPDoc untuk method penting

### Saat Generate Migration:
1. Selalu tambahkan `->nullable()` untuk field opsional
2. Gunakan `->foreignId()` untuk foreign key
3. Tambahkan index untuk kolom yang sering di-query

### Saat Generate View:
1. Gunakan Blade component untuk reusability
2. Ikuti struktur layout yang sudah ada
3. Pastikan responsive design

### Contoh Format Response yang Diinginkan:
```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\StoreAccountRequest;
use App\Models\Account;
use Illuminate\Http\RedirectResponse;

/**
 * Controller untuk mengelola Chart of Accounts
 */
class AccountController extends Controller
{
    /**
     * Menampilkan daftar akun
     */
    public function index()
    {
        // Implementation
    }
}
```

## Catatan Tambahan
- Gunakan Laravel best practices
- Prioritaskan keamanan (sanitize input, prevent SQL injection)
- Optimasi query dengan eager loading
- Gunakan cache untuk data yang jarang berubah

---
*File ini dibuat untuk memberikan konteks kepada GitHub Copilot dan Claude AI*
*Terakhir diupdate: 18 Januari 2026*
