# Notification API + Web Admin (Python Flask + MySQL)

Backend untuk **Pertemuan 4: Dasar-Dasar API & Membangun REST API dengan Flask + MySQL**
(Mata Kuliah Aplikasi Mobile, KB1185), melanjutkan proyek `login_firebase`
(Login Firebase + Push Notification FCM).

Satu aplikasi Flask yang melayani dua client:

```
 Web Admin (browser) ──fetch + X-API-Key──────────┐
                                                  ▼
                                         Flask  /api/...  ──► MySQL (kampus_notif)
                                                  ▲       └─► FCM ──► HP
 Aplikasi Flutter ──http + Bearer Firebase ID token┘
```

## Fitur

- Login Firebase di aplikasi Flutter, token FCM perangkat otomatis terdaftar ke server.
- Web admin: data user, data device, kirim notifikasi, dan riwayat notifikasi.
- Kirim notifikasi ke satu user atau per prodi.
- Filter data user berdasarkan angkatan.
- Riwayat notifikasi beserta status penerima (terkirim / dibaca).
- Daftar notifikasi yang diterima tiap user.

## Struktur

```
notification_api/
├── app.py              ← titik masuk: daftar blueprint, error handler JSON
├── config.py           ← membaca .env
├── db.py               ← koneksi MySQL (PyMySQL) + query_all / query_one / execute
├── auth.py             ← @require_api_key (web admin) & @require_firebase_user (Flutter)
├── fcm.py              ← kirim ke FCM HTTP v1 (service account)
├── responses.py        ← format JSON seragam {success, message, data}
├── routes/
│   ├── admin_api.py    ← /api/users, /api/devices, /api/notifications, /api/stats
│   ├── mobile_api.py   ← /api/me/...  (profil, device, kotak masuk)
│   └── web.py          ← halaman HTML web admin
├── templates/          ← send, users, devices, history (data diambil via fetch)
├── static/api.js       ← fungsi api() untuk memanggil API dari browser
├── screenshot/         ← bukti hasil pengujian
├── schema.sql          ← struktur database
├── seed.sql            ← data contoh (opsional)
└── Dockerfile, docker-compose.yml  ← alternatif menjalankan dengan Docker
```

## Menjalankan

1. **MySQL**: buka Laragon → *Start All*. Import `schema.sql`, lalu `seed.sql` (opsional),
   lewat HeidiSQL/phpMyAdmin, atau:
   ```bash
   mysql -u root < schema.sql
   mysql -u root < seed.sql
   ```
2. **Konfigurasi**: salin `.env.example` menjadi `.env`, lalu isi `ADMIN_API_KEY`.
3. **Service account**: taruh `service-account.json` (Firebase Console → Project settings → Service accounts → Generate new private key) di folder ini.
   Project Firebase-nya harus sama dengan project aplikasi Flutter, kalau tidak akan muncul error `SENDER_ID_MISMATCH`.
4. **Install & jalankan**:
   ```bash
   cd notification_api
   python -m venv venv
   venv\Scripts\activate          # Windows  (Linux/macOS: source venv/bin/activate)
   pip install -r requirements.txt
   python app.py
   ```
5. Buka http://localhost:5000, isi **API Key** di kanan atas, lalu klik **Simpan**.

Saat start, terminal mencetak alamat untuk emulator (`10.0.2.2`) dan untuk HP fisik (IP WiFi laptop).

## Alternatif: Docker Compose (tanpa Laragon & venv)

Cukup **Docker Desktop**. MySQL, API, dan web admin berjalan dalam container.

```bash
cd notification_api
copy .env.example .env          # Linux/macOS: cp .env.example .env  → isi ADMIN_API_KEY
docker compose up --build       # Ctrl+C untuk berhenti
```

| Service | Isi | Dari laptop |
|---|---|---|
| `db`  | MySQL 8.4. `schema.sql` + `seed.sql` di-import **otomatis** saat pertama kali | `127.0.0.1:3307`, user `root`, password `MYSQL_ROOT_PASSWORD` (default `rahasia`) |
| `api` | Flask `app.py` (API + web admin) | http://localhost:5000, emulator `http://10.0.2.2:5000/api` |

| Perintah | Fungsi |
|---|---|
| `docker compose up -d --build` | Jalankan di background |
| `docker compose logs -f api` | Lihat log Flask |
| `docker compose down` | Hentikan (data MySQL tetap ada) |
| `docker compose down -v` | Hentikan + **hapus data** |

## Endpoint

| Untuk | Header | Endpoint |
|---|---|---|
| Umum | – | `GET /api/health` |
| Web admin | `X-API-Key` | `GET /api/stats`, `GET/PUT/DELETE /api/users[/<id>]`, `GET /api/prodi`, `GET/DELETE /api/devices[/<id>]`, `GET/POST /api/notifications`, `GET /api/notifications/<id>` |
| Aplikasi | `Authorization: Bearer <Firebase ID token>` | `POST /api/me/login`, `GET/PUT /api/me`, `POST/DELETE /api/me/devices`, `GET /api/me/notifications`, `PATCH /api/me/notifications/<id>/read`, `PATCH /api/me/notifications/read-all` |

Rincian tiap endpoint ada di docstring `routes/admin_api.py` dan `routes/mobile_api.py`.

## Screenshot

Semua gambar ada di folder screenshot.

### Web Admin

**1. Data User (filter angkatan)**

![Data User](screenshot/01-data-user-filter-angkatan.jpeg)

**2. Kirim Notifikasi**

![Kirim Notifikasi](screenshot/02-kirim-notifikasi.jpeg)

**3. Riwayat Notifikasi (status terkirim / dibaca)**

![Riwayat Notifikasi](screenshot/03-riwayat-notifikasi.jpeg)

### Aplikasi Flutter

**4. Detail notifikasi di aplikasi (data payload kategori dan notification_id)**

![Detail Notifikasi](screenshot/04-detail-user-notifikasi-diterima.jpeg)

> ⚠️ `.env` dan `service-account.json` berisi rahasia. Keduanya sudah ada di `.gitignore`, jadi jangan dibagikan.