# BookingAPI — Modul Pengerjaan Project Based 2 (Rekayasa API F09252013)

**Kelompok 7 — Sistem Pemesanan Paket Acara di Kota Palu dan Sulawesi Tengah**

- Orang 1 — `[Nama Lengkap]` — `[Stambuk]`
- Orang 2 — `[Nama Lengkap]` — `[Stambuk]`
- Orang 3 — `[Nama Lengkap]` — `[Stambuk]`
- Orang 4 — `[Nama Lengkap]` — `[Stambuk]`

---

## 1. Judul dan Identitas Proyek

- **Nama Proyek:** BookingAPI
- **Mata Kuliah:** Rekayasa API (F09252013)
- **Evaluasi:** Project Based Learning 2 (Evaluasi Sub-CPMK 5)
- **Domain:** Simulasi Sistem Pencatatan Pemesanan Paket Acara di Kota Palu dan Sulawesi Tengah
- **Kategori Paket Acara (dipertahankan dari PBL 1):** `Prewedding`, `Wedding`, `Graduation`, `Family`
- **Versi Rilis Target:** `v2.2.0`
- **Runtime & Stack:** Node.js v24 (CommonJS, core module `http`, `fs/promises`, `path`, `crypto`, `readline/promises`, global `fetch`, `AbortSignal`) + satu-satunya package eksternal `graphql@16`.

---

## 2. Deskripsi dan Tujuan BookingAPI

BookingAPI adalah layanan API berbasis REST dan GraphQL untuk mencatat pemesanan paket acara di Kota Palu dan Sulawesi Tengah. Pada Project Based 1 (PBL 1), aplikasi hanya memiliki endpoint CRUD sederhana tanpa autentikasi, tanpa relasi resource, tanpa versioning, dan baru terintegrasi dengan Refnusa API.

Pada Project Based 2 (PBL 2), BookingAPI dikembangkan menjadi API berstandar industri yang:

1. Memisahkan resource **Booking** dan **Package** secara relasional (`data/bookings.json` dan `data/packages.json`) dengan penyimpanan JSON yang aman terhadap penulisan bersamaan (write queue + atomic write).
2. Menyediakan **API Versioning** `/v1` (legacy snake_case + header `Sunset: Wed, 30 Jun 2027 00:00:00 GMT`) dan `/v2` (camelCase breaking change + relasi `package`).
3. Menerapkan **Keamanan API from Scratch** menggunakan `x-api-key`, hash password `crypto.scryptSync` + `salt` (`buat-user.js`), token HMAC-SHA256 ber-expiry, otorisasi berbasis role (`admin` dan `staff`), serta lockout 60 detik (`429`) setelah 3 kali gagal login.
4. Mengintegrasikan **tepat dua public API** dari sisi server: **Refnusa API** (hari libur nasional) dan **Data Prakiraan Cuaca Terbuka BMKG** (kode wilayah `72.71.08.1002` — Tondo, Mantikulore, Kota Palu, Sulawesi Tengah, timezone `Asia/Makassar`), lengkap dengan cache in-memory, timeout, validasi JSON, `Promise.allSettled`, status `out_of_range`, dan fallback terstruktur.
5. Menyediakan endpoint **GraphQL** (`POST /graphql`) pada server HTTP yang sama dengan query ber-argumen, related field `Booking.package`, serta mutation yang dilindungi token dan role (`errors` + `extensions`).
6. Dilengkapi **Client Console** (`client-bookings.js`), dokumentasi **OpenAPI 3.0.3** (`openapi.yaml` + `GET /openapi.yaml`), dan **Postman Collection v2.1** yang dapat dijalankan berulang kali lewat Collection Runner.

> **Catatan Penting:** Dokumen ini dirancang sebagai **modul pengerjaan ulang dari folder Project Based 1 asli yang masih bersih**. Jangan menyalin langsung hasil *reference implementation* sebagai pengganti pengerjaan. Setiap anggota wajib mengerjakan bagiannya pada branch masing-masing dengan identitas Git (`user.name` dan `user.email`) sendiri.

---

## 3. Ringkasan Persyaratan Project Based 2

| No | Aspek | Ketentuan Minimum yang Dipenuhi |
|---|---|---|
| 1 | REST API & Relasi | Resource `Booking` dan `Package` berelasi, CRUD lengkap (`GET`, `POST`, `PUT`, `DELETE`), status `200/201/204/400/401/403/404/405/429`, header `Location` & `Allow`, penyimpanan JSON persisten dan aman. |
| 2 | GraphQL | `POST /graphql` pada server yang sama, minimal 2 query (dengan argumen), related field `Booking.package`, mutation `createBooking`, `updateBooking`, `deleteBooking`, berbagi logika & validasi dengan REST, `errors` + `extensions` untuk 401/403. |
| 3 | Integrasi Public API | Tepat 2 provider: **Refnusa** dan **BMKG** (tanpa Open-Meteo). Dipanggil dari server, timeout, `response.ok`, validasi JSON, cache, fallback, `Promise.allSettled`, `out_of_range` untuk tanggal di luar jendela ~3 hari BMKG, atribusi resmi BMKG. |
| 4 | Keamanan | `x-api-key` pada semua endpoint (kecuali `GET /openapi.yaml`), `buat-user.js` + `scryptSync` + `salt` ke `data/users.json`, token HMAC-SHA256, `POST /login` (lockout 3x -> 429), `GET /me`, role `admin` (full) & `staff` (tanpa DELETE). |
| 5 | Versioning | `/v1` (format lama snake_case + header `Sunset` pada semua response v1) berjalan berdampingan dengan `/v2` (camelCase breaking change). |
| 6 | Git & GitHub | 1 repository bersama, dikerjakan berurutan per branch, tiap anggota punya commit atas namanya sendiri, `.env` & `data/users.json` di-ignore, tag rilis `v2.2.0`. |
| 7 | Dokumentasi OpenAPI | `openapi.yaml` (OpenAPI 3.0.3), seluruh `/v2`, `/login`, `/me`, dan `/v1` (`deprecated: true`, `Sunset`), `ApiKeyAuth` + `BearerAuth`, disajikan via `GET /openapi.yaml` (`text/yaml`). |
| 8 | Pengujian Postman | Collection v2.1 + Environment lokal, 23 skenario uji (positif & negatif), token tersimpan otomatis, dapat diulang di Collection Runner. |
| 9 | Client Console | `client-bookings.js` diperbarui: kirim `x-api-key`, menu login, token di memori, dukung `/v2` & `/v1`, menu Package, Refnusa, BMKG, GraphQL, pesan 401/403 jelas. |

---

## 4. Pembagian Tugas Anggota (Orang 1 – Orang 4)

| Peran | Anggota | Branch Git | Tanggung Jawab Utama | File yang Dibuat / Diubah |
|---|---|---|---|---|
| **Orang 1** | Orang 1 | `feature/orang-1-rest-versioning` | Resource `Package`, relasi Booking–Package, write queue & atomic JSON, REST `/v1` (dengan header `Sunset`) & `/v2` (camelCase breaking change), `Allow` pada `405`. | `data/packages.json`, `server-bookings.js` |
| **Orang 2** | Orang 2 | `feature/orang-2-security` | `.gitignore`, `.env.example`, `.env`, utilitas `buat-user.js`, pemeriksaan `x-api-key`, `POST /login` + lockout `429`, token HMAC-SHA256, `GET /me`, otorisasi role `admin` & `staff`. | `.gitignore`, `.env.example`, `buat-user.js`, `server-bookings.js` |
| **Orang 3** | Orang 3 | `feature/orang-3-integrasi-graphql` | Integrasi Refnusa (cache + fallback), integrasi BMKG (`data[].cuaca[][]`, `local_datetime`, `Asia/Makassar`, `out_of_range`, atribusi), `Promise.allSettled`, endpoint `/v2/holidays` & `/v2/weather`, `graphql@16` (`POST /graphql`). | `package.json`, `package-lock.json`, `server-bookings.js` |
| **Orang 4** | Orang 4 | `feature/orang-4-client-dokumentasi` | Pembaruan `client-bookings.js`, dokumen `openapi.yaml`, endpoint `GET /openapi.yaml`, Postman Collection v2.1 & Environment lokal, pembaruan `package.json` (`scripts`). | `client-bookings.js`, `server-bookings.js`, `package.json`, `openapi.yaml`, `postman/collections/Project Based 2/BookingAPI_PBL2.postman_collection.json`, `postman/environments/local.postman_environment.json` |

---

## 5. Persiapan Perangkat

Pastikan seluruh perangkat berikut terpasang di komputer masing-masing anggota:

1. **Node.js v24** (mendukung `fetch`, `AbortSignal.timeout`, `node --env-file=.env`, `node --watch`):
   ```powershell
   node --version
   npm.cmd --version
   ```
   *(Catatan Windows PowerShell: jika `npm` diblokir ExecutionPolicy, gunakan `npm.cmd`.)*
2. **Git**:
   ```powershell
   git --version
   ```
3. **Text Editor / IDE**: Antigravity IDE atau VS Code.
4. **Postman Desktop** (untuk menjalankan Collection Runner) dan browser (untuk **Swagger Editor**: https://editor.swagger.io/).

---

## 6. Menyiapkan Folder Project Based 1 yang Bersih

Jangan menyalin folder hasil *reference implementation*. Lakukan langkah berikut:

1. Salin folder **Project Based 1 asli** ke lokasi kerja baru, misalnya `BookingAPI-PBL2`:
   ```powershell
   Copy-Item -Recurse -Path "C:\lokasi\Project_Based-1-Asli" -Destination "C:\lokasi\BookingAPI-PBL2"
   Set-Location "C:\lokasi\BookingAPI-PBL2"
   ```
2. Pastikan isi awal folder bersih hanya terdiri dari file PBL 1 asli:
   - `server-bookings.js`
   - `client-bookings.js`
   - `package.json`
   - `data/bookings.json`
   - `postman/collections/Project Based 1/...`
3. Uji bahwa PBL 1 asli berjalan sebelum diubah:
   ```powershell
   node --check server-bookings.js
   node --check client-bookings.js
   ```

---

## 7. Menyiapkan GitHub dan Aturan Branching Tim

1. Ketua kelompok membuat **1 repository kosong** di GitHub (misalnya `bookingapi-pbl2`), tanpa mencentang README/gitignore/license.
2. Pada folder bersih `BookingAPI-PBL2`, inisialisasi Git dan buat commit awal PBL 1:
   ```powershell
   git init
   git branch -M main
   git add .
   git commit -m "chore: kondisi awal BookingAPI Project Based 1"
   git remote add origin https://github.com/<ORG_ATAU_USER>/<NAMA_REPO>.git
   git push -u origin main
   ```
3. **Aturan identitas Git:** Setiap anggota **wajib** mengatur `user.name` dan `user.email` miliknya sendiri sebelum membuat commit:
   ```powershell
   git config user.name "Nama Lengkap Anggota"
   git config user.email "email-github-anggota@contoh.com"
   ```
4. **Aturan kerja berurutan (anti-konflik):** Karena `server-bookings.js` disentuh oleh semua tahap, kerjakan tahap **secara berurutan**:
   - Orang 1 mengerjakan `feature/orang-1-rest-versioning` dari `main` -> PR -> Merge ke `main`.
   - Orang 2 menarik `main` terbaru (`git switch main; git pull origin main`), lalu membuat `feature/orang-2-security` -> PR -> Merge ke `main`.
   - Orang 3 menarik `main` terbaru, lalu membuat `feature/orang-3-integrasi-graphql` -> PR -> Merge ke `main`.
   - Orang 4 menarik `main` terbaru, lalu membuat `feature/orang-4-client-dokumentasi` -> PR -> Merge ke `main`.

---

## 8. Tahap Orang 1 — REST, Resource Package, Relasi, JSON Aman, dan Versioning

- **Penanggung Jawab:** Orang 1
- **Branch:** `feature/orang-1-rest-versioning`
- **Tujuan Tahap:** Menambahkan resource `Package` (`data/packages.json`), relasi Booking–Package, penyimpanan JSON aman (write queue + atomic rename + ID tidak pernah dipakai ulang), serta memindahkan endpoint lama ke `/v1` (dengan header `Sunset`) dan menyediakan kontrak baru `/v2` (camelCase breaking change).
- **Prasyarat:** Folder PBL 1 bersih sudah berada di branch `main` dan sudah di-push.

### Langkah-langkah Pengerjaan Orang 1

1. **Buat branch baru dari `main` terbaru:**
   ```powershell
   git switch main
   git pull origin main
   git switch -c feature/orang-1-rest-versioning
   ```

2. **Buat file baru `data/packages.json`:**
   Isi dengan tepat empat kategori paket acara yang sudah ada pada PBL 1 (tanpa mengarang harga/kapasitas):
   ```json
   [
     { "id": 1, "name": "Prewedding" },
     { "id": 2, "name": "Wedding" },
     { "id": 3, "name": "Graduation" },
     { "id": 4, "name": "Family" }
   ]
   ```

3. **Buka `server-bookings.js` dan perbarui bagian konstanta & data storage:**
   - Cari anchor `const DATA_FILE = path.join(__dirname, 'data', 'bookings.json');`.
   - Tambahkan konstanta `PACKAGES_FILE`, `V1_SUNSET`, `VALID_STATUSES`, serta mekanisme `writeQueue`, `tulisJSONAtomik`, `bacaPackages`, dan `buatIdBookingBaru` agar penulisan bersamaan tidak menimpa data dan ID maksimum yang pernah ada tidak digunakan ulang setelah DELETE.

4. **Tambahkan fungsi validasi `validasiV1` dan `validasiV2`:**
   - `validasiV1` memvalidasi field snake_case (`nama_pelanggan`, `tanggal_booking`, `paket`, `jumlah_orang`, `status`) dan mencocokkan nama `paket` dengan `data/packages.json`.
   - `validasiV2` memvalidasi field camelCase (`customerName`, `eventDate`, `packageId`, `participantCount`, `status`) dan memastikan `packageId` ada di `data/packages.json`.

5. **Tambahkan mapper kompatibilitas `keBentukV1` dan `keBentukV2`:**
   - Record lama di `data/bookings.json` tidak diubah secara destruktif; saat dibaca di `/v2`, `packageId` dicocokkan dari field `paket`.
   - Record baru menyimpan `package_id` dan `paket` sekaligus agar tetap terbaca di `/v1` maupun `/v2`.

6. **Pisahkan handler `/v1` dan `/v2` serta pasang header `Sunset`:**
   - Di awal `router(req, res)`, jika `segmen[0] === 'v1'`, pasang `res.setHeader('Sunset', V1_SUNSET);` sebelum handler atau error terjadi.
   - Sediakan `/v1/bookings`, `/v1/bookings/summary`, `/v1/bookings/:id`, `/v1/holidays`.
   - Sediakan `/v2/bookings`, `/v2/bookings/summary`, `/v2/bookings/:id`, `/v2/packages`, `/v2/packages/:id`.
   - Pastikan method yang tidak didukung mengembalikan `405` dengan header `Allow`.

### Kode Utuh `server-bookings.js` Hasil Akhir Tahap Orang 1

```javascript
console.log('BookingAPI Project Based 2 - Sistem Pemesanan Paket Acara Palu dan Sulawesi Tengah');

// ---------- IMPORTS DAN KONFIGURASI ----------
const http = require('http');
const fs = require('fs/promises');
const path = require('path');

const PORT = Number(process.env.PORT || 4000);
const DATA_FILE = path.join(__dirname, 'data', 'bookings.json');
const PACKAGES_FILE = path.join(__dirname, 'data', 'packages.json');

const V1_SUNSET = 'Wed, 30 Jun 2027 00:00:00 GMT';
const VALID_STATUSES = ['menunggu', 'dikonfirmasi', 'selesai', 'dibatalkan'];

// ---------- DATA STORAGE ----------
let writeQueue = Promise.resolve();
let lastBookingId = 0;

function jalankanTulisBerurutan(tugas) {
  const hasil = writeQueue.then(tugas, tugas);
  writeQueue = hasil.catch(() => {});
  return hasil;
}

async function tulisJSONAtomik(filePath, data) {
  return jalankanTulisBerurutan(async () => {
    const dir = path.dirname(filePath);
    await fs.mkdir(dir, { recursive: true });
    const tempPath = `${filePath}.${process.pid}.${Date.now()}.tmp`;
    await fs.writeFile(tempPath, JSON.stringify(data, null, 2), 'utf8');
    await fs.rename(tempPath, filePath);
  });
}

async function bacaData() {
  const isi = await fs.readFile(DATA_FILE, 'utf8');
  const data = JSON.parse(isi);
  for (const item of data) {
    if (Number.isInteger(item.id) && item.id > lastBookingId) {
      lastBookingId = item.id;
    }
  }
  return data;
}

async function simpanData(data) {
  await tulisJSONAtomik(DATA_FILE, data);
}

async function bacaPackages() {
  const isi = await fs.readFile(PACKAGES_FILE, 'utf8');
  return JSON.parse(isi);
}

function buatIdBookingBaru(data) {
  const maxDalamFile = data.length ? Math.max(...data.map((b) => Number(b.id) || 0)) : 0;
  lastBookingId = Math.max(lastBookingId, maxDalamFile) + 1;
  return lastBookingId;
}

// ---------- HTTP HELPERS ----------
function kirimJSON(res, status, data) {
  const body = JSON.stringify(data);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body)
  });
  res.end(body);
}

function kirimError(res, status, pesan) {
  kirimJSON(res, status, { error: pesan });
}

function buatError(statusCode, pesan) {
  const err = new Error(pesan);
  err.statusCode = statusCode;
  return err;
}

function bacaBody(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    req.on('data', (chunk) => { body += chunk; });
    req.on('end', () => {
      if (!body.trim()) return resolve(null);
      try {
        resolve(JSON.parse(body));
      } catch {
        reject(buatError(400, 'Body request bukan JSON yang valid'));
      }
    });
    req.on('error', reject);
  });
}

// ---------- VALIDASI ----------
function isValidDateString(tanggalStr) {
  if (typeof tanggalStr !== 'string' || !/^\d{4}-\d{2}-\d{2}$/.test(tanggalStr)) {
    return false;
  }
  const tanggal = new Date(`${tanggalStr}T00:00:00Z`);
  return !Number.isNaN(tanggal.getTime()) && tanggal.toISOString().slice(0, 10) === tanggalStr;
}

function validasiV1(input, packages) {
  if (!input || typeof input !== 'object' || Array.isArray(input)) {
    return { error: 'Body harus berupa objek JSON' };
  }
  for (const field of ['nama_pelanggan', 'tanggal_booking', 'paket', 'status']) {
    if (typeof input[field] !== 'string' || !input[field].trim()) {
      return { error: `Field ${field} wajib diisi` };
    }
  }
  if (!isValidDateString(input.tanggal_booking)) {
    return { error: 'Tanggal harus menggunakan format YYYY-MM-DD yang valid' };
  }
  if (!Number.isInteger(input.jumlah_orang) || input.jumlah_orang < 1) {
    return { error: 'jumlah_orang harus berupa bilangan bulat minimal 1' };
  }
  const statusBersih = input.status.trim().toLowerCase();
  if (!VALID_STATUSES.includes(statusBersih)) {
    return { error: `Status harus salah satu dari: ${VALID_STATUSES.join(', ')}` };
  }
  const pkg = packages.find((p) => p.name.toLowerCase() === input.paket.trim().toLowerCase());
  if (!pkg) {
    return { error: `Paket tidak dikenal. Pilihan tersedia: ${packages.map((p) => p.name).join(', ')}` };
  }
  return {
    error: null,
    data: {
      customerName: input.nama_pelanggan.trim(),
      eventDate: input.tanggal_booking,
      packageId: pkg.id,
      packageName: pkg.name,
      participantCount: input.jumlah_orang,
      status: statusBersih
    }
  };
}

function validasiV2(input, packages) {
  if (!input || typeof input !== 'object' || Array.isArray(input)) {
    return { error: 'Body harus berupa objek JSON' };
  }
  if (typeof input.customerName !== 'string' || !input.customerName.trim()) {
    return { error: 'Field customerName wajib diisi' };
  }
  if (!isValidDateString(input.eventDate)) {
    return { error: 'Field eventDate harus menggunakan format YYYY-MM-DD yang valid' };
  }
  const packageId = Number(input.packageId);
  if (!Number.isInteger(packageId) || packageId < 1) {
    return { error: 'Field packageId harus berupa bilangan bulat positif' };
  }
  const pkg = packages.find((p) => p.id === packageId);
  if (!pkg) {
    return { error: `Package dengan id ${packageId} tidak ditemukan` };
  }
  if (!Number.isInteger(input.participantCount) || input.participantCount < 1) {
    return { error: 'Field participantCount harus berupa bilangan bulat minimal 1' };
  }
  if (typeof input.status !== 'string' || !input.status.trim()) {
    return { error: 'Field status wajib diisi' };
  }
  const statusBersih = input.status.trim().toLowerCase();
  if (!VALID_STATUSES.includes(statusBersih)) {
    return { error: `Status harus salah satu dari: ${VALID_STATUSES.join(', ')}` };
  }
  return {
    error: null,
    data: {
      customerName: input.customerName.trim(),
      eventDate: input.eventDate,
      packageId: pkg.id,
      packageName: pkg.name,
      participantCount: input.participantCount,
      status: statusBersih
    }
  };
}

// ---------- REFNUSA (SEMENTARA DARI PBL 1) ----------
async function cekHariLibur(tanggal) {
  try {
    const response = await fetch(`https://refnusa.dev/v1/holidays/${tanggal}`, {
      signal: AbortSignal.timeout(8000)
    });
    if (!response.ok) return null;
    const hasil = await response.json();
    if (typeof hasil.is_holiday !== 'boolean') return null;
    return {
      hari_libur: hasil.is_holiday,
      nama_hari_libur: hasil.name || 'Tidak ada',
      jenis_hari_libur: hasil.type || 'hari_biasa',
      keterangan: hasil.is_holiday
        ? `Tanggal acara bertepatan dengan ${hasil.name || 'hari libur'}.`
        : 'Tanggal acara bukan hari libur yang tercatat di Refnusa.'
    };
  } catch {
    return null;
  }
}

async function kalenderHariLibur(req, res, url) {
  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, 'Method tidak didukung');
  }
  const tahun = Number(url.searchParams.get('year') || new Date().getFullYear());
  if (!Number.isInteger(tahun) || tahun < 2000 || tahun > 2100) {
    return kirimError(res, 400, 'Tahun kalender tidak valid');
  }
  try {
    const response = await fetch(`https://refnusa.dev/v1/holidays?year=${tahun}`, {
      signal: AbortSignal.timeout(8000)
    });
    if (!response.ok) return kirimError(res, 502, 'Gagal mengambil kalender hari libur');
    const hasil = await response.json();
    return kirimJSON(res, 200, {
      year: hasil.year || tahun,
      source: 'Refnusa API',
      total: Array.isArray(hasil.holidays) ? hasil.holidays.length : 0,
      source_url: hasil.source_url || null,
      holidays: hasil.holidays || []
    });
  } catch {
    return kirimError(res, 502, 'Tidak dapat menghubungi Refnusa API');
  }
}

// ---------- BOOKING DAN PACKAGE ----------
function cariPackageUntukRecord(record, packages) {
  if (Number.isInteger(record.package_id)) {
    const byId = packages.find((p) => p.id === record.package_id);
    if (byId) return byId;
  }
  if (typeof record.paket === 'string') {
    const nama = record.paket.trim().toLowerCase();
    const byName = packages.find((p) => p.name.toLowerCase() === nama);
    if (byName) return byName;
  }
  return null;
}

function keBentukV1(record) {
  return {
    id: record.id,
    nama_pelanggan: record.nama_pelanggan,
    tanggal_booking: record.tanggal_booking,
    paket: record.paket,
    jumlah_orang: record.jumlah_orang,
    status: record.status,
    informasi_tanggal: record.informasi_tanggal || null
  };
}

function keBentukV2(record, packages, sertakanObjekPackage = true) {
  const pkg = cariPackageUntukRecord(record, packages);
  const hasil = {
    id: record.id,
    customerName: record.nama_pelanggan,
    eventDate: record.tanggal_booking,
    packageId: pkg ? pkg.id : (record.package_id || null),
    participantCount: record.jumlah_orang,
    status: record.status,
    holidayInfo: record.informasi_tanggal || null,
    weatherInfo: record.informasi_cuaca || null
  };
  if (sertakanObjekPackage) {
    hasil.package = pkg ? { id: pkg.id, name: pkg.name } : null;
  }
  return hasil;
}

async function buatBookingBersama(dataValid) {
  const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
  const id = buatIdBookingBaru(data);
  const holidayInfo = await cekHariLibur(dataValid.eventDate);

  const recordBaru = {
    id,
    nama_pelanggan: dataValid.customerName,
    tanggal_booking: dataValid.eventDate,
    package_id: dataValid.packageId,
    paket: dataValid.packageName,
    jumlah_orang: dataValid.participantCount,
    status: dataValid.status,
    informasi_tanggal: holidayInfo,
    informasi_cuaca: null
  };

  data.push(recordBaru);
  await simpanData(data);
  return { record: recordBaru, packages };
}

async function ubahBookingBersama(id, dataValid) {
  const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
  const index = data.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Booking dengan id ${id} tidak ditemukan`);
  }
  const holidayInfo = await cekHariLibur(dataValid.eventDate);
  data[index] = {
    id,
    nama_pelanggan: dataValid.customerName,
    tanggal_booking: dataValid.eventDate,
    package_id: dataValid.packageId,
    paket: dataValid.packageName,
    jumlah_orang: dataValid.participantCount,
    status: dataValid.status,
    informasi_tanggal: holidayInfo,
    informasi_cuaca: null
  };
  await simpanData(data);
  return { record: data[index], packages };
}

async function hapusBookingBersama(id) {
  const data = await bacaData();
  const index = data.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Booking dengan id ${id} tidak ditemukan`);
  }
  data.splice(index, 1);
  await simpanData(data);
  return true;
}

// ---------- REST V1 ----------
async function tanganiRestV1(req, res, url, alamat) {
  if (alamat[0] === 'holidays' && alamat.length === 1) {
    return kalenderHariLibur(req, res, url);
  }
  if (alamat[0] !== 'bookings' || alamat.length > 2) {
    return kirimError(res, 404, 'Endpoint tidak ditemukan');
  }
  if (alamat.length === 1) {
    if (req.method === 'GET') {
      const data = await bacaData();
      let hasil = data;
      const status = url.searchParams.get('status');
      const paket = url.searchParams.get('paket');
      if (status) hasil = hasil.filter((b) => b.status === status);
      if (paket) hasil = hasil.filter((b) => b.paket === paket);
      return kirimJSON(res, 200, hasil.map(keBentukV1));
    }
    if (req.method === 'POST') {
      const [input, packages] = await Promise.all([bacaBody(req), bacaPackages()]);
      const { error, data: dataValid } = validasiV1(input, packages);
      if (error) return kirimError(res, 400, error);
      const { record } = await buatBookingBersama(dataValid);
      res.setHeader('Location', `/v1/bookings/${record.id}`);
      return kirimJSON(res, 201, keBentukV1(record));
    }
    res.setHeader('Allow', 'GET, POST');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }
  if (alamat[1] === 'summary') {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    const data = await bacaData();
    const status = url.searchParams.get('status');
    const ringkasan = data
      .filter((b) => !status || b.status === status)
      .map((b) => ({
        id: b.id,
        nama_pelanggan: b.nama_pelanggan,
        tanggal_booking: b.tanggal_booking,
        status: b.status,
        informasi_tanggal: b.informasi_tanggal || null
      }));
    return kirimJSON(res, 200, ringkasan);
  }
  const id = Number(alamat[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'ID harus berupa bilangan bulat positif');
  }
  if (req.method === 'GET') {
    const data = await bacaData();
    const item = data.find((b) => b.id === id);
    if (!item) return kirimError(res, 404, 'Booking tidak ditemukan');
    return kirimJSON(res, 200, keBentukV1(item));
  }
  if (req.method === 'PUT') {
    const [input, packages] = await Promise.all([bacaBody(req), bacaPackages()]);
    const { error, data: dataValid } = validasiV1(input, packages);
    if (error) return kirimError(res, 400, error);
    const { record } = await ubahBookingBersama(id, dataValid);
    return kirimJSON(res, 200, keBentukV1(record));
  }
  if (req.method === 'DELETE') {
    await hapusBookingBersama(id);
    res.writeHead(204);
    return res.end();
  }
  res.setHeader('Allow', 'GET, PUT, DELETE');
  return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
}

// ---------- REST V2 ----------
async function tanganiRestV2(req, res, url, alamat) {
  if (alamat[0] === 'packages' && alamat.length <= 2) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    const packages = await bacaPackages();
    if (alamat.length === 1) return kirimJSON(res, 200, packages);
    const pkgId = Number(alamat[1]);
    if (!Number.isInteger(pkgId) || pkgId < 1) {
      return kirimError(res, 400, 'ID package harus berupa bilangan bulat positif');
    }
    const pkg = packages.find((p) => p.id === pkgId);
    if (!pkg) return kirimError(res, 404, `Package dengan id ${pkgId} tidak ditemukan`);
    return kirimJSON(res, 200, pkg);
  }
  if (alamat[0] !== 'bookings' || alamat.length > 2) {
    return kirimError(res, 404, 'Endpoint tidak ditemukan');
  }
  if (alamat.length === 1) {
    if (req.method === 'GET') {
      const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
      let hasil = data.map((b) => keBentukV2(b, packages, true));
      const status = url.searchParams.get('status');
      const packageIdParam = url.searchParams.get('packageId');
      if (status) hasil = hasil.filter((b) => b.status === status);
      if (packageIdParam !== null) {
        const pkgId = Number(packageIdParam);
        if (!Number.isInteger(pkgId) || pkgId < 1) {
          return kirimError(res, 400, 'Parameter packageId harus berupa bilangan bulat positif');
        }
        hasil = hasil.filter((b) => b.packageId === pkgId);
      }
      return kirimJSON(res, 200, hasil);
    }
    if (req.method === 'POST') {
      const [input, packages] = await Promise.all([bacaBody(req), bacaPackages()]);
      const { error, data: dataValid } = validasiV2(input, packages);
      if (error) return kirimError(res, 400, error);
      const { record, packages: pkgs } = await buatBookingBersama(dataValid);
      res.setHeader('Location', `/v2/bookings/${record.id}`);
      return kirimJSON(res, 201, keBentukV2(record, pkgs, true));
    }
    res.setHeader('Allow', 'GET, POST');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }
  if (alamat[1] === 'summary') {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
    const status = url.searchParams.get('status');
    const ringkasan = data
      .filter((b) => !status || b.status === status)
      .map((b) => {
        const v2 = keBentukV2(b, packages, true);
        return {
          id: v2.id,
          customerName: v2.customerName,
          eventDate: v2.eventDate,
          packageId: v2.packageId,
          package: v2.package,
          status: v2.status,
          holidayInfo: v2.holidayInfo,
          weatherInfo: v2.weatherInfo
        };
      });
    return kirimJSON(res, 200, ringkasan);
  }
  const id = Number(alamat[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'ID harus berupa bilangan bulat positif');
  }
  if (req.method === 'GET') {
    const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
    const item = data.find((b) => b.id === id);
    if (!item) return kirimError(res, 404, `Booking dengan id ${id} tidak ditemukan`);
    return kirimJSON(res, 200, keBentukV2(item, packages, true));
  }
  if (req.method === 'PUT') {
    const [input, packages] = await Promise.all([bacaBody(req), bacaPackages()]);
    const { error, data: dataValid } = validasiV2(input, packages);
    if (error) return kirimError(res, 400, error);
    const { record, packages: pkgs } = await ubahBookingBersama(id, dataValid);
    return kirimJSON(res, 200, keBentukV2(record, pkgs, true));
  }
  if (req.method === 'DELETE') {
    await hapusBookingBersama(id);
    res.writeHead(204);
    return res.end();
  }
  res.setHeader('Allow', 'GET, PUT, DELETE');
  return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
}

// ---------- MAIN ROUTER ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  if (segmen[0] === 'v1') {
    res.setHeader('Sunset', V1_SUNSET);
  }

  const versi = segmen[0];
  if (versi !== 'v1' && versi !== 'v2') {
    return kirimError(res, 404, 'Endpoint tidak ditemukan. Gunakan awalan /v1 atau /v2');
  }

  const alamat = segmen.slice(1);
  if (versi === 'v1') {
    return tanganiRestV1(req, res, url, alamat);
  }
  return tanganiRestV2(req, res, url, alamat);
}

// ---------- SERVER INITIALIZATION ----------
const server = http.createServer(async (req, res) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
  try {
    await router(req, res);
  } catch (err) {
    if (err.statusCode) return kirimError(res, err.statusCode, err.message);
    console.error(err.message);
    return kirimError(res, 500, 'Terjadi kesalahan pada server');
  }
});

async function mulaiServer() {
  await fs.mkdir(path.dirname(DATA_FILE), { recursive: true });
  await bacaData();
  server.listen(PORT, () => {
    console.log(`Server BookingAPI berjalan di http://localhost:${PORT}`);
  });
}

mulaiServer();
```

### Pengujian Tahap Orang 1, Commit, dan Push

1. Jalankan server: `node server-bookings.js`.
2. Uji `GET http://localhost:4000/v1/bookings` -> pastikan status `200`, format snake_case, dan header `Sunset: Wed, 30 Jun 2027 00:00:00 GMT`.
3. Uji `GET http://localhost:4000/v2/bookings` -> pastikan status `200`, format camelCase + objek `package`.
4. Uji `GET http://localhost:4000/v2/packages` -> pastikan 4 paket tampil.
5. Uji `PATCH http://localhost:4000/v2/bookings` -> pastikan status `405` dan header `Allow: GET, POST`.
6. Commit dan push (pastikan `data/bookings.json` bersih jika hanya uji baca):
   ```powershell
   git status
   git add server-bookings.js data/packages.json
   git commit -m "feat: implementasi REST relasi Package dan versioning v1/v2"
   git push -u origin feature/orang-1-rest-versioning
   ```
7. Buat Pull Request ke `main`, review, dan merge sebelum Orang 2 memulai.

---

---

## 9. Tahap Orang 2 — Pengguna, API Key, Login, Token, dan Role

- **Penanggung Jawab:** Orang 2
- **Branch:** `feature/orang-2-security`
- **File utama yang diubah:** `server-bookings.js`, `buat-user.js`, `.env.example`, `.gitignore`, `package.json`
- **Tujuan:** Mengamankan seluruh endpoint bisnis memakai API key, membuat akun dengan password hash, menerbitkan token HMAC-SHA256, membedakan role `admin` dan `staff`, menyediakan `/login` dan `/me`, serta menerapkan lockout login.

### 9.1 Ambil `main` terbaru dan buat branch

Pastikan tahap Orang 1 sudah di-merge ke `main`. Jalankan dari root proyek:

```powershell
git switch main
git pull origin main
git switch -c feature/orang-2-security
git branch --show-current
```

Output terakhir harus menunjukkan `feature/orang-2-security`.

### 9.2 Siapkan `.env.example`, `.env`, dan `.gitignore`

1. Buka `.env.example` di root proyek.
2. Pastikan isinya memiliki key berikut. Nilai secret harus berupa placeholder, bukan secret yang digunakan anggota lain.

```dotenv
PORT=4000
API_KEY=GANTI_DENGAN_API_KEY_LOKAL
TOKEN_SECRET=GANTI_DENGAN_SECRET_RANDOM_MINIMAL_32_KARAKTER
TOKEN_TTL_SECONDS=3600
BMKG_ADM4_CODE=72.71.08.1002
BMKG_LOCATION_NAME=Tondo, Mantikulore, Kota Palu, Sulawesi Tengah
```

3. Buat file lokal `.env` dari PowerShell:

```powershell
Copy-Item .env.example .env
```

4. Buat secret lokal secara acak. Perintah berikut hanya menampilkan nilai acak ke terminal; salin nilainya ke `.env` lokal, jangan ke README atau repository.

```powershell
node -e "console.log(require('crypto').randomBytes(24).toString('hex'))"
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Gunakan hasil pertama untuk `API_KEY` dan hasil kedua untuk `TOKEN_SECRET`. Setiap komputer/kelompok dapat menggunakan nilai sendiri. `TOKEN_TTL_SECONDS` tetap `3600` untuk masa berlaku satu jam.

5. Buka `.gitignore` dan pastikan minimal berisi:

```gitignore
node_modules/
.env
data/users.json
*.log
```

6. Periksa file yang akan di-commit:

```powershell
git status --short
```

`.env` dan `data/users.json` tidak boleh muncul sebagai file yang akan ditambahkan ke repository. `.env.example` harus tetap dapat di-commit.

### 9.3 Pahami file `buat-user.js`

`buat-user.js` adalah utilitas pembuatan pengguna sesuai Praktikum 5. File ini berada sejajar dengan `server-bookings.js` dan `client-bookings.js`. File ini bukan server dan tidak menerima HTTP request.

Buka `buat-user.js`. Pastikan file melakukan hal berikut:

1. Membaca `username`, `password`, dan `role` dari argumen terminal.
2. Hanya menerima role `admin` atau `staff`.
3. Membuat salt acak menggunakan `crypto.randomBytes(16)`.
4. Membuat password hash menggunakan `crypto.scryptSync(password, salt, 32)`.
5. Menyimpan `id`, `username`, `role`, `salt`, dan `passwordHash` ke `data/users.json`.
6. Menolak username yang sudah terdaftar.
7. Tidak menyimpan password asli.

Buat folder data jika belum ada. Kemudian buat dua akun lokal. Ganti contoh password di bawah dengan password lokal yang kuat dan jangan menggunakan password yang sama dengan akun pribadi lain.

```powershell
node buat-user.js admin "PasswordLokalAdmin!2026" admin
node buat-user.js staff "PasswordLokalStaff!2026" staff
```

Catatan: password sebagai argumen dapat tertulis di riwayat terminal. Gunakan password khusus proyek dan jangan gunakan ulang password layanan pribadi. Jangan menyalin password contoh ke README publik.

Periksa isi `data/users.json`. Setiap record hanya boleh memiliki field `id`, `username`, `role`, `salt`, dan `passwordHash`. Tidak boleh ada field `password` berisi plaintext.

### 9.4 Periksa konfigurasi pada `server-bookings.js`

Buka `server-bookings.js`, lalu cari heading berikut:

```javascript
// ---------- PEMBACAAN ENVIRONMENT ----------
```

Di bagian ini server membaca `.env` dengan module `fs` bawaan. Pastikan nilai `API_KEY`, `TOKEN_SECRET`, dan `TOKEN_TTL_SECONDS` dibaca dari environment. Jangan menulis secret secara literal di source code.

Cari heading:

```javascript
// ---------- CRYPTO DAN AUTENTIKASI ----------
```

Pastikan fungsi berikut tersedia dan digunakan:

- `samaAman()` untuk perbandingan aman;
- `passwordCocok()` untuk memeriksa hasil `scrypt`;
- `keBase64Url()` untuk encoding token;
- `tandaTangan()` untuk HMAC-SHA256;
- `buatToken()` untuk menerbitkan token dengan `iat` dan `exp`;
- `bacaToken()` untuk memeriksa format, signature, dan expiry;
- `bacaPengguna()` untuk membaca `Authorization: Bearer`;
- `periksaLockout()`, `catatKegagalanLogin()`, dan `hapusKegagalanLogin()`.

Cari heading:

```javascript
// ---------- API KEY DAN ROLE ----------
```

Pastikan terdapat fungsi `periksaApiKey()`, `wajibLogin()`, dan `wajibRole()`. Pengecekan API key dilakukan di router sebelum handler endpoint bisnis dijalankan.

### 9.5 Periksa route login dan profil

Cari fungsi `tanganiLogin(req, res)`. Perilaku yang harus terlihat:

- hanya menerima `POST`;
- memeriksa body `username` dan `password`;
- membaca pengguna dari `data/users.json`;
- memverifikasi password berdasarkan salt dan hash;
- mengembalikan token Bearer dan `expiresIn` saat berhasil;
- mengembalikan `401` bila username/password salah;
- mengembalikan `429` setelah tiga kegagalan untuk username yang sama selama 60 detik.

Cari fungsi `tanganiMe(req, res)`. Endpoint `GET /me` harus memerlukan API key dan token, serta hanya mengembalikan identitas dan masa berlaku token. Jangan mengembalikan `salt` atau `passwordHash`.

### 9.6 Uji keamanan dengan PowerShell atau Postman

Pastikan server dijalankan dengan `.env`:

```powershell
npm.cmd start
```

Di terminal kedua, contoh GET tanpa API key harus menghasilkan `401`:

```powershell
Invoke-WebRequest -Uri "http://localhost:4000/v2/bookings" -Method GET
```

Uji GET dengan API key. Ganti placeholder dengan nilai lokal dari `.env`:

```powershell
$headers = @{ "x-api-key" = "ISI_API_KEY_LOKAL" }
Invoke-RestMethod -Uri "http://localhost:4000/v2/bookings" -Headers $headers -Method GET
```

Uji login admin:

```powershell
$body = @{ username = "admin"; password = "PASSWORD_ADMIN_LOKAL" } | ConvertTo-Json
$login = Invoke-RestMethod -Uri "http://localhost:4000/login" -Method POST -Headers $headers -ContentType "application/json" -Body $body
$tokenAdmin = $login.token
```

Uji profil:

```powershell
$headersAuth = @{
  "x-api-key" = "ISI_API_KEY_LOKAL"
  "Authorization" = "Bearer $tokenAdmin"
}
Invoke-RestMethod -Uri "http://localhost:4000/me" -Method GET -Headers $headersAuth
```

Lakukan login staff dengan cara yang sama. Pastikan aturan akses:

| Aksi | Admin | Staff |
|---|---|---|
| GET | Diizinkan | Diizinkan |
| POST | Diizinkan | Diizinkan |
| PUT | Diizinkan | Diizinkan |
| DELETE | Diizinkan | Ditolak (`403`) |

Kasus tanpa API key atau token yang diwajibkan harus mendapat `401`, sedangkan token valid dengan role tidak berhak harus mendapat `403`.

### 9.7 Periksa mode lockout

Gunakan username pengujian yang tidak dipakai untuk akun utama. Tiga percobaan gagal pertama menghasilkan `401`; percobaan berikutnya selama masa penguncian menghasilkan `429`. Jangan menggunakan username admin/staff asli untuk pengujian lockout.

### 9.8 Perbarui dan uji client console

Orang 2 perlu berkoordinasi dengan Orang 4 karena client dikerjakan pada tahap berikut. Pastikan server telah menyediakan `/login`, `/me`, token, dan aturan role sebelum client diselesaikan.

### 9.9 Commit dan Pull Request

```powershell
git status
git diff
git add server-bookings.js buat-user.js .env.example .gitignore package.json
git commit -m "feat: implement API key login token and role security"
git push -u origin feature/orang-2-security
```

Jangan menjalankan `git add .` tanpa memeriksa `.env` dan `data/users.json`. Buat Pull Request ke `main`, tunggu review, lalu merge sesuai kebijakan repository.

---

## 10. Tahap Orang 3 — Refnusa, BMKG, Fallback, dan GraphQL

- **Penanggung Jawab:** Orang 3
- **Branch:** `feature/orang-3-integrasi-graphql`
- **File utama:** `server-bookings.js`, `package.json`, `package-lock.json`
- **Tujuan:** Memastikan dua public API benar-benar terintegrasi di sisi server, penanganan kegagalan tidak menggagalkan penyimpanan booking, dan GraphQL memakai data serta validasi yang sama dengan REST.

### 10.1 Ambil `main` terbaru

```powershell
git switch main
git pull origin main
git switch -c feature/orang-3-integrasi-graphql
git branch --show-current
```

### 10.2 Pertahankan dan perbaiki Refnusa

Buka `server-bookings.js`, cari heading:

```javascript
// ---------- REFNUSA ----------
```

Periksa fungsi `cekHariLibur(tanggal)` dan `ambilKalenderTahun(tahun)`. Pertahankan endpoint Refnusa yang sudah digunakan Project Based 1. Pastikan:

- request dilakukan dari server;
- ada timeout;
- `response.ok` diperiksa;
- JSON divalidasi sebelum field dibaca;
- network error, timeout, HTTP error, dan JSON tidak valid ditangani;
- cache memiliki TTL;
- fallback menyebutkan `status_data: 'fallback'` bila tidak ada data live atau cache.

Uji endpoint Refnusa melalui:

```powershell
$headers = @{ "x-api-key" = "ISI_API_KEY_LOKAL" }
Invoke-RestMethod -Uri "http://localhost:4000/v2/holidays?year=2026" -Headers $headers
```

Response harus memperlihatkan kalender aktual atau fallback terstruktur, bukan menghentikan server.

### 10.3 Implementasikan BMKG berdasarkan kode ADM4 yang sudah diverifikasi

Kode default yang telah diuji pengguna:

```text
72.71.08.1002
```

Lokasi: Tondo, Mantikulore, Kota Palu, Sulawesi Tengah. Timezone: `Asia/Makassar`.

Konfigurasi berada di `.env` lokal dan template `.env.example`:

```dotenv
BMKG_ADM4_CODE=72.71.08.1002
BMKG_LOCATION_NAME=Tondo, Mantikulore, Kota Palu, Sulawesi Tengah
```

Buka `server-bookings.js` dan cari heading:

```javascript
// ---------- BMKG ----------
```

Pastikan parser `ratakanSlotBMKG(json)` membaca semua kelompok pada `data[].cuaca[][]`, tidak hanya slot pertama. Fungsi `formatSlotCuaca(slot)` harus memetakan field seperti:

- `local_datetime`;
- `utc_datetime`;
- `t` menjadi suhu Celsius;
- `hu` menjadi kelembapan;
- `weather_desc` dan `weather_desc_en`;
- `ws` menjadi kecepatan angin;
- `wd` menjadi arah angin;
- `tcc` menjadi tutupan awan;
- `tp` menjadi curah hujan.

Pastikan `ambilDataBMKG()` menerapkan timeout, memeriksa `response.ok`, memeriksa struktur JSON, memakai cache, dan memberikan fallback. Fungsi `ambilPrakiraanCuacaUntukTanggal()` harus mencocokkan `local_datetime` dengan tanggal acara. Jangan menggunakan prakiraan hari ini untuk tanggal acara di luar jendela prakiraan. Gunakan `status_data: 'out_of_range'` jika tanggal tidak tercakup.

Uji endpoint:

```powershell
Invoke-RestMethod -Uri "http://localhost:4000/v2/weather?adm4=72.71.08.1002" -Headers $headers
```

Jika ingin menguji tanggal tertentu:

```powershell
Invoke-RestMethod -Uri "http://localhost:4000/v2/weather?adm4=72.71.08.1002&date=2026-12-06" -Headers $headers
```

Tanggal tersebut hanya contoh. Pilih tanggal yang sesuai dengan waktu saat pengujian. Response harus membedakan `live`, `stale_cache`, `fallback`, dan `out_of_range`. Atribusi BMKG harus disertakan.

Dokumentasi resmi: <https://data.bmkg.go.id/prakiraan-cuaca/>. Refnusa: <https://refnusa.dev/>. Jangan menggunakan Open-Meteo.

### 10.4 Pastikan booking tetap dapat disimpan ketika provider gagal

Cari fungsi `ambilIntegrasiUntukTanggal(eventDate)` serta fungsi `buatBookingBersama(dataValid)` dan `ubahBookingBersama(id, dataValid)`.

Pemeriksaan Refnusa dan BMKG harus independen, misalnya menggunakan `Promise.allSettled`. Jika salah satu provider gagal, bagian integrasi terkait diberi fallback. Jangan melempar error upstream ke proses penyimpanan sehingga booking ikut gagal hanya karena layanan publik tidak tersedia.

Uji dua keadaan:

1. Provider tersedia: response booking berisi informasi provider.
2. Provider gagal atau timeout: booking tetap disimpan dan informasi provider diberi status fallback.

Jangan mengklaim pengujian live berhasil jika yang diterima sebenarnya fallback.

### 10.5 Tambahkan GraphQL

Instal dependency yang diizinkan:

```powershell
npm.cmd install graphql@16
```

Pastikan `graphql` menjadi satu-satunya dependency eksternal pada `package.json`.

Cari heading pada `server-bookings.js`:

```javascript
// ---------- GRAPHQL SCHEMA ----------
// ---------- GRAPHQL RESOLVERS ----------
// ---------- GRAPHQL HANDLER ----------
```

Schema minimal mencakup:

- `Query.bookings(status, packageId)` sebagai query ber-argument;
- `Query.booking(id)`;
- `Query.packages` dan `Query.package(id)`;
- `Query.holidays(year)`;
- `Query.weather(adm4, date)`;
- related field `Booking.package`;
- mutation `createBooking`, `updateBooking`, `deleteBooking`.

Resolver wajib menggunakan `bacaData()`, `bacaPackages()`, `validasiV2()`, `buatBookingBersama()`, `ubahBookingBersama()`, dan `hapusBookingBersama()` yang sama dengan REST. Jangan membuat penyimpanan atau aturan validasi GraphQL tersendiri.

Pemeriksaan API key dilakukan di router sebelum `/graphql`. Query cukup API key. Mutation membutuhkan token serta role. `admin` boleh DELETE; `staff` tidak boleh DELETE.

### 10.6 Uji GraphQL melalui request HTTP

Query booking beserta related package:

```json
{
  "query": "{ bookings(status: \"menunggu\") { id customerName package { id name } } }"
}
```

Mutation create memerlukan API key dan Bearer token staff/admin:

```json
{
  "query": "mutation { createBooking(input: { customerName: \"Uji GraphQL\", eventDate: \"2026-12-06\", packageId: 2, participantCount: 4, status: \"menunggu\" }) { id customerName package { name } } }"
}
```

Uji mutation tanpa token. Sesuai pola Praktikum 4/5, HTTP response GraphQL dapat tetap `200`, tetapi array `errors` harus menunjukkan `extensions.code: UNAUTHENTICATED` dan `extensions.httpStatus: 401`. Uji DELETE oleh staff dan pastikan `extensions.code: FORBIDDEN`, `httpStatus: 403`. Konfirmasi kepada dosen apabila penilaian mengharuskan status HTTP literal 401/403 untuk GraphQL.

### 10.7 Commit dan Pull Request

```powershell
git status
git diff
git add server-bookings.js package.json package-lock.json
git commit -m "feat: integrate Refnusa BMKG and GraphQL"
git push -u origin feature/orang-3-integrasi-graphql
```

Buat Pull Request dan merge setelah review. Jangan commit `.env` atau `data/users.json`.

---

## 11. Tahap Orang 4 — Client Console, OpenAPI, dan Postman

- **Penanggung Jawab:** Orang 4
- **Branch:** `feature/orang-4-client-dokumentasi`
- **File utama:** `client-bookings.js`, `openapi.yaml`, `server-bookings.js` (hanya penyesuaian route file OpenAPI bila diperlukan), `postman/`, `package.json`.
- **Tujuan:** Memperbarui client console untuk keamanan dan fitur baru, melengkapi dokumentasi OpenAPI di root proyek, serta menyiapkan pengujian otomatis Postman.

### 11.1 Ambil `main` terbaru

```powershell
git switch main
git pull origin main
git switch -c feature/orang-4-client-dokumentasi
git branch --show-current
```

### 11.2 Periksa dan perbarui client console

Buka `client-bookings.js`. Cari heading:

```javascript
// ---------- HTTP REQUEST HELPER ----------
// ---------- LOGIN DAN PROFIL ----------
// ---------- MENU BOOKING V2 & V1 ----------
// ---------- MENU PACKAGE, REFNUSA, BMKG, GRAPHQL ----------
// ---------- MENU UTAMA ----------
```

Pastikan request helper mengirim `x-api-key`. Bila opsi `pakaiToken` bernilai true, tambahkan `Authorization: Bearer <token>`. Token harus disimpan dalam variabel memory selama sesi program berjalan, bukan disimpan ke file.

Pastikan menu dapat:

1. Login dan logout.
2. Melihat profil `/me`.
3. Menampilkan daftar dan detail booking.
4. Membuat, mengubah, dan menghapus booking sesuai role.
5. Menampilkan daftar Package.
6. Menampilkan response v1 untuk kompatibilitas.
7. Memeriksa kalender hari libur Refnusa.
8. Menampilkan prakiraan BMKG beserta atribusi dan status data.
9. Menjalankan GraphQL query/mutation.
10. Menampilkan pesan berbeda untuk 401, 403, fallback, dan out_of_range.

Uji client secara interaktif dari terminal kedua:

```powershell
npm.cmd run client
```

Jangan menganggap pengujian client berhasil hanya karena `node --check` berhasil. Lakukan satu alur login, GET, POST, PUT, DELETE sesuai role, kalender, cuaca, dan GraphQL.

### 11.3 Letakkan `openapi.yaml` di root proyek

File OpenAPI harus berada sejajar dengan `server-bookings.js` dan `client-bookings.js`:

```text
Project_Based-1/
├── server-bookings.js
├── client-bookings.js
├── buat-user.js
├── openapi.yaml
└── postman/
    ├── collections/
    └── environments/
```

Buka `server-bookings.js`, cari konstanta `OPENAPI_FILE`. Path yang benar:

```javascript
const OPENAPI_FILE = path.join(__dirname, 'openapi.yaml');
```

Jangan menyimpan duplikasi OpenAPI pada `postman/specs/`. Route HTTP tetap `GET /openapi.yaml` dan membaca file root. Endpoint dokumentasi mengirim `Content-Type: text/yaml; charset=utf-8`.

Pastikan OpenAPI menggunakan versi `3.0.3`, mendokumentasikan semua operasi REST `/v2`, endpoint `/login` dan `/me`, seluruh operasi `/v1` yang dipertahankan dengan `deprecated: true`, header `Sunset`, parameter, body, response, `ApiKeyAuth`, dan `BearerAuth`.

Pengecualian dokumentasi: `GET /openapi.yaml` dapat diakses tanpa API key sesuai Praktikum 7. Endpoint bisnis lainnya tetap mengikuti pemeriksaan API key.

Validasi file:

1. Buka https://editor.swagger.io/.
2. Pilih atau gunakan editor YAML.
3. Buka file root `openapi.yaml` melalui editor lokal atau salin seluruh isinya.
4. Periksa panel validasi.
5. Perbaiki seluruh error, terutama indentasi dan nilai string yang berisi tanda titik dua.
6. Simpan perubahan pada `openapi.yaml` root.
7. Ambil screenshot asli dari Swagger Editor untuk laporan.

Uji route lokal:

```powershell
Invoke-WebRequest -Uri "http://localhost:4000/openapi.yaml" -Method GET
```

Pastikan status `200`, `Content-Type` mengandung `text/yaml`, dan body dimulai dengan `openapi: 3.0.3`.

### 11.4 Import Postman Collection dan Environment

Gunakan file:

```text
postman/collections/Project Based 2/BookingAPI_PBL2.postman_collection.json
postman/environments/local.postman_environment.json
```

Cara import:

1. Buka Postman Desktop.
2. Klik **Import**.
3. Pilih file Collection JSON.
4. Klik **Import** lagi untuk Environment JSON.
5. Pilih environment `BookingAPI PBL2 - Local`.
6. Isi `api_key` dengan nilai `API_KEY` dari `.env` lokal.
7. Isi `admin_username`, `admin_password`, `staff_username`, dan `staff_password` sesuai akun yang dibuat dengan `buat-user.js`.
8. Jangan mengekspor environment berisi secret/password ke GitHub.

Collection menyimpan token hasil login otomatis melalui test script ke collection variables `token_admin` dan `token_staff`. Jangan menulis token secara manual ke file Collection.

### 11.5 Urutan test Collection Runner

Collection mencakup test positif dan negatif, termasuk:

- request tanpa API key (401);
- GET dengan API key (200);
- login salah (401);
- login admin/staff dan penyimpanan token otomatis;
- POST tanpa token (401);
- POST/PUT oleh staff (201/200);
- DELETE oleh staff (403);
- DELETE oleh admin (204);
- resource tidak ditemukan (404);
- body tidak valid (400);
- `/v1` dengan Sunset dan bentuk snake_case;
- `/v2` dengan bentuk camelCase;
- Package dan related data GraphQL;
- mutation GraphQL tidak terautentikasi/role tidak berhak;
- integrasi Refnusa dan BMKG live atau fallback;
- `GET /openapi.yaml`.

Di folder lockout, request pertama membuat username pengujian unik setiap kali Collection Runner dijalankan. Ini penting agar run berikutnya tidak mewarisi lockout 60 detik dari run sebelumnya. Jangan mengganti username lockout menjadi username admin/staff.

Cara menjalankan:

1. Pilih Collection `BookingAPI Project Based 2`.
2. Klik **Run**.
3. Pilih environment lokal yang sudah diisi.
4. Pastikan urutan request tidak diacak.
5. Jalankan seluruh collection.
6. Periksa status setiap test.
7. Jalankan kembali collection untuk membuktikan repeatability.
8. Jika test lockout dijalankan segera setelah run sebelumnya, pastikan username unik dibuat ulang oleh pre-request script.
9. Simpan screenshot hasil Runner yang benar-benar muncul.

Jangan mengklaim seluruh test lulus sebelum menjalankan Runner pada Postman Desktop. Jika provider publik tidak bisa dijangkau, test integrasi dapat memeriksa fallback terstruktur, tetapi catat bahwa pengujian live provider belum berhasil.

### 11.6 Commit dan Pull Request

```powershell
git status
git diff
git add client-bookings.js server-bookings.js openapi.yaml postman/collections postman/environments package.json package-lock.json
git commit -m "docs: complete client OpenAPI and Postman tests"
git push -u origin feature/orang-4-client-dokumentasi
```

Pastikan `.env`, `data/users.json`, dan `node_modules/` tidak ikut. Buat Pull Request ke `main`, review, kemudian merge.

---

## 12. Integrasi Akhir Seluruh Anggota

Setelah seluruh Pull Request Orang 1 sampai Orang 4 digabung ke `main`, setiap anggota harus mengambil versi terbaru:

```powershell
git switch main
git pull origin main
git status
```

Dari root proyek, jalankan:

```powershell
npm.cmd install
npm.cmd run check
```

Pastikan `graphql` menjadi satu-satunya dependency eksternal. Buat `.env` lokal dari `.env.example`, lalu buat akun admin dan staff menggunakan `buat-user.js` jika `data/users.json` belum ada.

Jalankan server:

```powershell
npm.cmd start
```

Buka terminal kedua dan jalankan client:

```powershell
npm.cmd run client
```

Pastikan semua fitur tetap berjalan bersama, bukan hanya ketika masing-masing diuji terpisah.

### 12.1 Checklist sembilan persyaratan Project Based 2

| No. | Persyaratan | Bukti yang harus diperiksa |
|---:|---|---|
| 1 | REST API | Booking dan Package berelasi; CRUD; status HTTP; data bertahan setelah restart. |
| 2 | GraphQL | Dua query, argument, related data, mutation; memakai data/validasi yang sama dengan REST. |
| 3 | Dua public API | Refnusa dan BMKG dipanggil dari server; data atau fallback terlihat di response; server/booking tidak gagal. |
| 4 | Keamanan | API key, login, password hash, token signed dan expiry, admin/staff, 401/403, lockout. |
| 5 | Versioning | `/v1` dan `/v2` bersamaan; breaking change; bentuk lama v1; Sunset header. |
| 6 | Git/GitHub | Satu repository; branch/commit empat anggota; merge ke main; tag final; rahasia tidak di-commit. |
| 7 | OpenAPI | `openapi.yaml` valid pada Swagger Editor; seluruh operasi v2/login; v1 deprecated; security scheme lengkap. |
| 8 | Postman | Minimal lima test, minimal dua negatif, token otomatis, Collection Runner berulang. |
| 9 | Client console | API key, login, token, REST, integrasi, dan GraphQL dapat digunakan. |

### 12.2 Kesesuaian Dokumentasi dan Pengujian

Buat tabel untuk laporan yang memetakan setiap operasi OpenAPI ke request Postman dan hasil aktualnya. Periksa bahwa status code, nama field, header, dan schema pada OpenAPI sama dengan server. Jika menemukan perbedaan, tentukan apakah server atau dokumentasi yang harus diperbaiki; jangan membiarkan keduanya berbeda.

---

## 13. Rilis Final Git dan Tag

Tag rilis hanya dibuat setelah seluruh pekerjaan berada di `main`, seluruh test yang dapat dijalankan sudah diperiksa, dan working tree bersih.

```powershell
git status
git log --oneline --decorate -10
git branch -a
git tag
```

Jika belum ada tag final yang sama:

```powershell
git tag -a v2.2.0 -m "BookingAPI Project Based 2 final"
git push origin v2.2.0
```

Jangan menimpa tag yang sudah ada. Pastikan empat anggota memiliki commit nyata berdasarkan pekerjaan mereka sendiri. Jangan membuat commit palsu atau mengubah author commit anggota lain.

---

## 14. Persiapan Demo 15 Menit

Gunakan pembagian demo yang sesuai instruksi tugas:

| Durasi | Materi |
|---:|---|
| 2 menit | Latar proyek dan perkembangan PBL1 ke PBL2. |
| 2 menit | Dokumentasi OpenAPI pada Swagger Editor. |
| 3 menit | API key, login, 401, dan 403. |
| 3 menit | REST v1/v2 serta Refnusa dan BMKG. |
| 2 menit | GraphQL query related data dan mutation. |
| 2 menit | Postman Collection Runner. |
| 1 menit | Repository GitHub, branch, commit, dan tag. |

Server harus dijalankan langsung dari laptop kelompok. Jangan menggunakan rekaman layar untuk menggantikan demo. Setiap anggota harus menjelaskan bagian yang benar-benar dikerjakannya.

## 15. Persiapan Wawancara Individu

Setiap anggota harus mampu:

1. Membuka file yang menjadi tanggung jawabnya.
2. Menunjukkan bagian kode yang dibuat atau diubah.
3. Menjelaskan alur data dan alasan implementasi.
4. Menunjukkan commit sendiri di GitHub.
5. Menjalankan satu request/test yang relevan.
6. Menjelaskan hubungan pekerjaan sendiri dengan bagian anggota lain.

Jangan menghafal jawaban tanpa memahami kode. Dosen dapat meminta perubahan kecil secara langsung.

## 16. Troubleshooting

### 16.1 `npm.ps1 cannot be loaded`

Gunakan `npm.cmd` pada PowerShell:

```powershell
npm.cmd install
npm.cmd start
npm.cmd run client
```

### 16.2 API key menghasilkan 401

Periksa bahwa nilai `API_KEY` pada `.env` sama persis dengan variable `api_key` pada Postman Environment. Jangan menambahkan spasi atau tanda kutip yang tidak diperlukan.

### 16.3 Login menghasilkan 401

Pastikan username ada pada `data/users.json`, role benar, dan password yang digunakan sama dengan password saat akun dibuat. Jika lupa password, buat akun baru atau buat ulang data akun sesuai prosedur lokal. Jangan mengubah algoritma scrypt hanya agar login berhasil.

### 16.4 Staff mendapatkan 403 saat DELETE

Ini perilaku yang benar. Hanya admin yang boleh menghapus booking.

### 16.5 Token kedaluwarsa

Login kembali untuk memperoleh token baru. Masa berlaku default adalah 3600 detik.

### 16.6 `EADDRINUSE: address already in use :::4000`

Port 4000 sudah digunakan server lain. Hentikan server lama atau ubah `PORT` pada `.env`, lalu jalankan ulang.

### 16.7 BMKG mengembalikan fallback

Periksa koneksi internet, kode ADM4, response langsung endpoint resmi BMKG, timeout, dan struktur JSON. Fallback tidak selalu menandakan source code salah; dapat disebabkan layanan/network tidak dapat dijangkau. Jangan mengklaim data live ketika response berstatus fallback.

### 16.8 Tanggal acara `out_of_range`

BMKG hanya menyediakan jendela prakiraan terbatas. Gunakan tanggal yang tercakup untuk demo live, atau jelaskan bahwa tanggal jauh di masa depan belum dapat memiliki prakiraan.

### 16.9 Refnusa tidak tersedia

Periksa endpoint resmi dan response. Booking tetap harus dapat disimpan dengan informasi hari libur fallback.

### 16.10 YAML error di Swagger Editor

Periksa indentasi, tanda kutip, tipe data OpenAPI, serta setiap `$ref`. Nilai string yang mengandung titik dua harus diberi tanda kutip.

### 16.11 Postman login 401

Periksa environment aktif, API key, username/password, dan akun dalam `data/users.json`. Token yang tersimpan di collection variables akan diisi ulang setelah login berhasil.

### 16.12 Postman lockout gagal pada run kedua

Pastikan request pertama di folder lockout menjalankan pre-request script pembuat username unik. Jangan menggunakan akun admin atau staff untuk test lockout.

### 16.13 Git meminta identitas

Atur identitas milik sendiri:

```powershell
git config user.name "Nama Lengkap"
git config user.email "Email GitHub"
```

Jangan menggunakan identitas anggota lain.

### 16.14 `.env` atau `data/users.json` terlanjur staged

Sebelum commit:

```powershell
git restore --staged .env data/users.json
```

Periksa `.gitignore`, lalu pastikan `git status` tidak menampilkan file sensitif. Jika secret pernah ter-push, ganti secret tersebut; menghapus file pada commit berikutnya tidak menghapus riwayat secret.

---

## 17. Deklarasi Penggunaan Generative AI

Kelompok wajib melampirkan deklarasi penggunaan generative AI. Isi deklarasi secara jujur, termasuk alat yang digunakan, bagian yang dibantu, dan cara kelompok memeriksa hasilnya. Jangan menyatakan AI tidak digunakan jika memang digunakan. Anggota tetap harus memahami dan mempertanggungjawabkan kode yang dikumpulkan.

---

## 18. Checklist Akhir Kelompok

- [ ] BookingAPI dikembangkan dari codebase Project Based 1 asli.
- [ ] Tidak ada fitur fotografi yang dikarang.
- [ ] Dua resource Booking dan Package saling berelasi.
- [ ] CRUD REST berjalan dan data persisten setelah restart.
- [ ] `/v1` dan `/v2` berjalan berdampingan.
- [ ] Semua response `/v1` membawa Sunset dan OpenAPI menandai v1 deprecated.
- [ ] API key, login, password hash, token expiry, role, dan lockout diuji.
- [ ] GraphQL query, argument, related data, dan mutation diuji.
- [ ] Refnusa dan BMKG dipanggil dari sisi server.
- [ ] Fallback provider tidak menggagalkan penyimpanan booking.
- [ ] BMKG hanya dipakai pada rentang prakiraan yang tersedia dan atribusi dicantumkan.
- [ ] Client console menggunakan API key dan token.
- [ ] `openapi.yaml` berada di root proyek dan valid di Swagger Editor.
- [ ] Postman Collection memuat minimal lima test, minimal dua negatif, token otomatis, dan dapat diulang.
- [ ] README ini dapat digunakan untuk merekonstruksi proyek dari folder PBL1 bersih.
- [ ] `.env`, `data/users.json`, dan `node_modules/` tidak masuk repository/ZIP distribusi.
- [ ] Empat anggota memiliki branch dan commit masing-masing.
- [ ] Tag final dibuat setelah seluruh pekerjaan selesai.
- [ ] Demo dan wawancara telah dipersiapkan seluruh anggota.

---

## 19. Lampiran — Kode Utuh Reference Implementation

Bagian ini adalah snapshot kode aktual dari reference implementation. Snapshot ini berguna untuk membandingkan atau memulihkan hasil akhir, tetapi pengerjaan ulang tetap harus dimulai dari folder Project Based 1 bersih dan mengikuti tahapan di atas.

### 19.1 `buat-user.js`

```javascript
const crypto = require('crypto');
const fs = require('fs');
const path = require('path');

const USER_FILE = path.join(__dirname, 'data', 'users.json');
const ROLE_SAH = ['admin', 'staff'];

const [username, password, role] = process.argv.slice(2);

if (!username || !password || !ROLE_SAH.includes(role)) {
  console.log('Cara pakai: node buat-user.js <username> <password> <admin|staff>');
  process.exit(1);
}

const usernameBersih = username.trim();
if (!usernameBersih) {
  console.log('Username tidak boleh kosong.');
  process.exit(1);
}

const dirData = path.dirname(USER_FILE);
if (!fs.existsSync(dirData)) {
  fs.mkdirSync(dirData, { recursive: true });
}

let users = [];
if (fs.existsSync(USER_FILE)) {
  const isi = fs.readFileSync(USER_FILE, 'utf8').trim();
  users = isi ? JSON.parse(isi) : [];
}

if (users.some((u) => u.username === usernameBersih)) {
  console.log(`Username ${usernameBersih} sudah terdaftar.`);
  process.exit(1);
}

const salt = crypto.randomBytes(16).toString('hex');
const passwordHash = crypto.scryptSync(password, salt, 32).toString('hex');
const idBaru = users.length === 0 ? 1 : Math.max(...users.map((u) => u.id)) + 1;

users.push({
  id: idBaru,
  username: usernameBersih,
  role,
  salt,
  passwordHash
});

fs.writeFileSync(USER_FILE, JSON.stringify(users, null, 2));
console.log(`User ${usernameBersih} dengan role ${role} berhasil dibuat.`);
```

### 19.2 `server-bookings.js`

```javascript
console.log('BookingAPI Project Based 2 - Sistem Pemesanan Paket Acara Palu dan Sulawesi Tengah');

// ---------- IMPORTS DAN KONFIGURASI ----------
const http = require('http');
const fs = require('fs/promises');
const fsSync = require('fs');
const path = require('path');
const crypto = require('crypto');
const { buildSchema, graphql } = require('graphql');

const DATA_FILE = path.join(__dirname, 'data', 'bookings.json');
const PACKAGES_FILE = path.join(__dirname, 'data', 'packages.json');
const USERS_FILE = path.join(__dirname, 'data', 'users.json');
const ENV_FILE = path.join(__dirname, '.env');
const OPENAPI_FILE = path.join(__dirname, 'openapi.yaml');

const V1_SUNSET = 'Wed, 30 Jun 2027 00:00:00 GMT';
const VALID_STATUSES = ['menunggu', 'dikonfirmasi', 'selesai', 'dibatalkan'];
const BMKG_ATTRIBUTION = 'Sumber: BMKG (Badan Meteorologi, Klimatologi, dan Geofisika)';
const REFNUSA_ATTRIBUTION = 'Refnusa API (https://refnusa.dev/)';

const REFNUSA_CACHE_TTL_MS = 6 * 60 * 60 * 1000; // 6 jam
const BMKG_CACHE_TTL_MS = 30 * 60 * 1000; // 30 menit
const LOCKOUT_MAX_ATTEMPTS = 3;
const LOCKOUT_DURATION_MS = 60 * 1000; // 60 detik

// ---------- PEMBACAAN ENVIRONMENT ----------
function muatEnvFallback() {
  if (!fsSync.existsSync(ENV_FILE)) return;
  const isi = fsSync.readFileSync(ENV_FILE, 'utf8');
  for (const barisMentah of isi.split(/\r?\n/)) {
    const baris = barisMentah.trim();
    if (!baris || baris.startsWith('#')) continue;
    const idx = baris.indexOf('=');
    if (idx === -1) continue;
    const key = baris.slice(0, idx).trim();
    const val = baris.slice(idx + 1).trim();
    if (key && process.env[key] === undefined) {
      process.env[key] = val;
    }
  }
}

muatEnvFallback();

const PORT = Number(process.env.PORT || 4000);
const API_KEY = process.env.API_KEY;
const TOKEN_SECRET = process.env.TOKEN_SECRET;
const TOKEN_TTL_SECONDS = Number(process.env.TOKEN_TTL_SECONDS || 3600);
const BMKG_ADM4_CODE = process.env.BMKG_ADM4_CODE || '72.71.08.1002';
const BMKG_LOCATION_NAME = process.env.BMKG_LOCATION_NAME || 'Tondo, Mantikulore, Kota Palu, Sulawesi Tengah';

if (!API_KEY || !TOKEN_SECRET) {
  console.error('API_KEY dan TOKEN_SECRET wajib diatur pada .env. Jalankan: node --env-file=.env server-bookings.js');
  process.exit(1);
}

// ---------- DATA STORAGE ----------
let writeQueue = Promise.resolve();
let lastBookingId = 0;

function jalankanTulisBerurutan(tugas) {
  const hasil = writeQueue.then(tugas, tugas);
  writeQueue = hasil.catch(() => {});
  return hasil;
}

async function tulisJSONAtomik(filePath, data) {
  return jalankanTulisBerurutan(async () => {
    const dir = path.dirname(filePath);
    await fs.mkdir(dir, { recursive: true });
    const tempPath = `${filePath}.${process.pid}.${Date.now()}.tmp`;
    await fs.writeFile(tempPath, JSON.stringify(data, null, 2), 'utf8');
    await fs.rename(tempPath, filePath);
  });
}

async function bacaData() {
  const isi = await fs.readFile(DATA_FILE, 'utf8');
  const data = JSON.parse(isi);
  for (const item of data) {
    if (Number.isInteger(item.id) && item.id > lastBookingId) {
      lastBookingId = item.id;
    }
  }
  return data;
}

async function simpanData(data) {
  await tulisJSONAtomik(DATA_FILE, data);
}

async function bacaPackages() {
  const isi = await fs.readFile(PACKAGES_FILE, 'utf8');
  return JSON.parse(isi);
}

async function bacaUsers() {
  try {
    const isi = await fs.readFile(USERS_FILE, 'utf8');
    return JSON.parse(isi);
  } catch (err) {
    if (err.code === 'ENOENT') return [];
    throw err;
  }
}

function buatIdBookingBaru(data) {
  const maxDalamFile = data.length ? Math.max(...data.map((b) => Number(b.id) || 0)) : 0;
  lastBookingId = Math.max(lastBookingId, maxDalamFile) + 1;
  return lastBookingId;
}

// ---------- HTTP HELPERS ----------
function kirimJSON(res, status, data) {
  const body = JSON.stringify(data);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body)
  });
  res.end(body);
}

function kirimError(res, status, pesan) {
  kirimJSON(res, status, { error: pesan });
}

function buatError(statusCode, pesan, extensions) {
  const err = new Error(pesan);
  err.statusCode = statusCode;
  if (extensions) {
    err.extensions = extensions;
  }
  return err;
}

function bacaBody(req) {
  return new Promise((resolve, reject) => {
    let body = '';

    req.on('data', (chunk) => {
      body += chunk;
    });

    req.on('end', () => {
      if (!body.trim()) {
        return resolve(null);
      }
      try {
        resolve(JSON.parse(body));
      } catch {
        reject(buatError(400, 'Body request bukan JSON yang valid'));
      }
    });

    req.on('error', reject);
  });
}

// ---------- VALIDASI ----------
function isValidDateString(tanggalStr) {
  if (typeof tanggalStr !== 'string' || !/^\d{4}-\d{2}-\d{2}$/.test(tanggalStr)) {
    return false;
  }
  const tanggal = new Date(`${tanggalStr}T00:00:00Z`);
  return !Number.isNaN(tanggal.getTime()) && tanggal.toISOString().slice(0, 10) === tanggalStr;
}

function validasiV1(input, packages) {
  if (!input || typeof input !== 'object' || Array.isArray(input)) {
    return { error: 'Body harus berupa objek JSON' };
  }

  for (const field of ['nama_pelanggan', 'tanggal_booking', 'paket', 'status']) {
    if (typeof input[field] !== 'string' || !input[field].trim()) {
      return { error: `Field ${field} wajib diisi` };
    }
  }

  if (!isValidDateString(input.tanggal_booking)) {
    return { error: 'Tanggal harus menggunakan format YYYY-MM-DD yang valid' };
  }

  if (!Number.isInteger(input.jumlah_orang) || input.jumlah_orang < 1) {
    return { error: 'jumlah_orang harus berupa bilangan bulat minimal 1' };
  }

  const statusBersih = input.status.trim().toLowerCase();
  if (!VALID_STATUSES.includes(statusBersih)) {
    return { error: `Status harus salah satu dari: ${VALID_STATUSES.join(', ')}` };
  }

  const paketInput = input.paket.trim().toLowerCase();
  const pkg = packages.find((p) => p.name.toLowerCase() === paketInput);
  if (!pkg) {
    return {
      error: `Paket tidak dikenal. Pilihan tersedia: ${packages.map((p) => p.name).join(', ')}`
    };
  }

  return {
    error: null,
    data: {
      customerName: input.nama_pelanggan.trim(),
      eventDate: input.tanggal_booking,
      packageId: pkg.id,
      packageName: pkg.name,
      participantCount: input.jumlah_orang,
      status: statusBersih
    }
  };
}

function validasiV2(input, packages) {
  if (!input || typeof input !== 'object' || Array.isArray(input)) {
    return { error: 'Body harus berupa objek JSON' };
  }

  if (typeof input.customerName !== 'string' || !input.customerName.trim()) {
    return { error: 'Field customerName wajib diisi' };
  }

  if (!isValidDateString(input.eventDate)) {
    return { error: 'Field eventDate harus menggunakan format YYYY-MM-DD yang valid' };
  }

  const packageId = Number(input.packageId);
  if (!Number.isInteger(packageId) || packageId < 1) {
    return { error: 'Field packageId harus berupa bilangan bulat positif' };
  }

  const pkg = packages.find((p) => p.id === packageId);
  if (!pkg) {
    return { error: `Package dengan id ${packageId} tidak ditemukan` };
  }

  if (!Number.isInteger(input.participantCount) || input.participantCount < 1) {
    return { error: 'Field participantCount harus berupa bilangan bulat minimal 1' };
  }

  if (typeof input.status !== 'string' || !input.status.trim()) {
    return { error: 'Field status wajib diisi' };
  }

  const statusBersih = input.status.trim().toLowerCase();
  if (!VALID_STATUSES.includes(statusBersih)) {
    return { error: `Status harus salah satu dari: ${VALID_STATUSES.join(', ')}` };
  }

  return {
    error: null,
    data: {
      customerName: input.customerName.trim(),
      eventDate: input.eventDate,
      packageId: pkg.id,
      packageName: pkg.name,
      participantCount: input.participantCount,
      status: statusBersih
    }
  };
}

// ---------- CRYPTO DAN AUTENTIKASI ----------
const loginFailures = new Map();

function samaAman(a, b) {
  if (typeof a !== 'string' || typeof b !== 'string') return false;
  const x = Buffer.from(a);
  const y = Buffer.from(b);
  return x.length === y.length && crypto.timingSafeEqual(x, y);
}

function passwordCocok(password, user) {
  const hash = crypto.scryptSync(password, user.salt, 32).toString('hex');
  return samaAman(hash, user.passwordHash);
}

function keBase64Url(data) {
  return Buffer.from(JSON.stringify(data)).toString('base64url');
}

function tandaTangan(teks) {
  return crypto.createHmac('sha256', TOKEN_SECRET).update(teks).digest('base64url');
}

function buatToken(user) {
  const now = Math.floor(Date.now() / 1000);
  const header = keBase64Url({ alg: 'HS256', typ: 'JWT' });
  const payload = keBase64Url({
    sub: String(user.id),
    username: user.username,
    role: user.role,
    iat: now,
    exp: now + TOKEN_TTL_SECONDS
  });
  const ttd = tandaTangan(`${header}.${payload}`);
  return `${header}.${payload}.${ttd}`;
}

function bacaToken(token) {
  const bagian = token.split('.');
  if (bagian.length !== 3) {
    throw buatError(401, 'Format token tidak valid', {
      code: 'UNAUTHENTICATED',
      httpStatus: 401
    });
  }

  const [header, payload, ttd] = bagian;
  if (!samaAman(ttd, tandaTangan(`${header}.${payload}`))) {
    throw buatError(401, 'Tanda tangan token tidak cocok', {
      code: 'UNAUTHENTICATED',
      httpStatus: 401
    });
  }

  let isi;
  try {
    isi = JSON.parse(Buffer.from(payload, 'base64url').toString('utf8'));
  } catch {
    throw buatError(401, 'Payload token tidak valid', {
      code: 'UNAUTHENTICATED',
      httpStatus: 401
    });
  }

  if (typeof isi.exp !== 'number' || isi.exp < Math.floor(Date.now() / 1000)) {
    throw buatError(401, 'Token sudah kedaluwarsa, silakan login kembali', {
      code: 'UNAUTHENTICATED',
      httpStatus: 401
    });
  }

  return isi;
}

function bacaPengguna(req) {
  const nilai = req.headers['authorization'];
  if (!nilai || !nilai.startsWith('Bearer ')) {
    return null;
  }
  return bacaToken(nilai.slice(7).trim());
}

function periksaLockout(username) {
  const state = loginFailures.get(username);
  if (!state || !state.lockedUntil) return;
  const sisaMs = state.lockedUntil - Date.now();
  if (sisaMs > 0) {
    const sisaDetik = Math.ceil(sisaMs / 1000);
    throw buatError(429, `Terlalu banyak percobaan login gagal. Coba lagi dalam ${sisaDetik} detik.`);
  }
  loginFailures.delete(username);
}

function catatKegagalanLogin(username) {
  const prev = loginFailures.get(username) || { count: 0, lockedUntil: null };
  const nextCount = prev.count + 1;
  if (nextCount >= LOCKOUT_MAX_ATTEMPTS) {
    loginFailures.set(username, {
      count: nextCount,
      lockedUntil: Date.now() + LOCKOUT_DURATION_MS
    });
  } else {
    loginFailures.set(username, { count: nextCount, lockedUntil: null });
  }
}

function hapusKegagalanLogin(username) {
  loginFailures.delete(username);
}

// ---------- API KEY DAN ROLE ----------
function periksaApiKey(req) {
  const kunci = req.headers['x-api-key'];
  if (!kunci || typeof kunci !== 'string') {
    throw buatError(401, 'API key tidak disertakan. Kirim melalui header x-api-key');
  }
  if (!samaAman(kunci, API_KEY)) {
    throw buatError(401, 'API key tidak dikenal');
  }
}

function wajibLogin(pengguna) {
  if (!pengguna) {
    throw buatError(401, 'Anda belum login. Kirim token melalui header Authorization', {
      code: 'UNAUTHENTICATED',
      httpStatus: 401
    });
  }
  return pengguna;
}

function wajibRole(pengguna, roleYangBoleh) {
  wajibLogin(pengguna);
  if (!roleYangBoleh.includes(pengguna.role)) {
    throw buatError(403, `Role ${pengguna.role} tidak berhak melakukan tindakan ini`, {
      code: 'FORBIDDEN',
      httpStatus: 403
    });
  }
  return pengguna;
}

async function tanganiLogin(req, res) {
  if (req.method !== 'POST') {
    res.setHeader('Allow', 'POST');
    return kirimError(res, 405, 'Endpoint /login hanya menerima method POST');
  }

  const input = await bacaBody(req);
  const lengkap = input !== null
    && typeof input.username === 'string'
    && input.username.trim() !== ''
    && typeof input.password === 'string'
    && input.password !== '';

  if (!lengkap) {
    return kirimError(res, 400, 'Body harus memuat username dan password');
  }

  const username = input.username.trim();
  periksaLockout(username);

  const users = await bacaUsers();
  const user = users.find((u) => u.username === username);

  if (!user || !passwordCocok(input.password, user)) {
    catatKegagalanLogin(username);
    return kirimError(res, 401, 'Username atau password salah');
  }

  hapusKegagalanLogin(username);

  return kirimJSON(res, 200, {
    token: buatToken(user),
    tokenType: 'Bearer',
    expiresIn: TOKEN_TTL_SECONDS
  });
}

async function tanganiMe(req, res) {
  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, 'Endpoint /me hanya menerima method GET');
  }

  const pengguna = wajibRole(bacaPengguna(req), ['admin', 'staff']);
  const sisaDetik = Math.max(0, pengguna.exp - Math.floor(Date.now() / 1000));

  return kirimJSON(res, 200, {
    id: Number(pengguna.sub) || pengguna.sub,
    username: pengguna.username,
    role: pengguna.role,
    expiresIn: sisaDetik
  });
}

// ---------- REFNUSA ----------
const refnusaDateCache = new Map();
const refnusaYearCache = new Map();

async function cekHariLibur(tanggal) {
  const now = Date.now();
  const cached = refnusaDateCache.get(tanggal);
  if (cached && now - cached.fetchedAt < REFNUSA_CACHE_TTL_MS) {
    return { ...cached.value, status_data: 'live' };
  }

  try {
    const response = await fetch(
      `https://refnusa.dev/v1/holidays/${encodeURIComponent(tanggal)}`,
      { signal: AbortSignal.timeout(8000) }
    );

    if (!response.ok) {
      throw new Error(`Refnusa HTTP ${response.status}`);
    }

    const hasil = await response.json();
    if (!hasil || typeof hasil.is_holiday !== 'boolean') {
      throw new Error('Format respons Refnusa tidak valid');
    }

    const nilai = {
      hari_libur: hasil.is_holiday,
      nama_hari_libur: hasil.name || 'Tidak ada',
      jenis_hari_libur: hasil.type || 'hari_biasa',
      keterangan: hasil.is_holiday
        ? `Tanggal acara bertepatan dengan ${hasil.name || 'hari libur'}.`
        : 'Tanggal acara bukan hari libur yang tercatat di Refnusa.',
      sumber: REFNUSA_ATTRIBUTION
    };

    refnusaDateCache.set(tanggal, { value: nilai, fetchedAt: now });
    return { ...nilai, status_data: 'live' };
  } catch {
    if (cached) {
      return { ...cached.value, status_data: 'stale_cache' };
    }
    return {
      hari_libur: null,
      nama_hari_libur: null,
      jenis_hari_libur: null,
      keterangan: 'Informasi hari libur sedang tidak tersedia (fallback).',
      sumber: REFNUSA_ATTRIBUTION,
      status_data: 'fallback'
    };
  }
}

async function ambilKalenderTahun(tahun) {
  const now = Date.now();
  const cached = refnusaYearCache.get(tahun);
  if (cached && now - cached.fetchedAt < REFNUSA_CACHE_TTL_MS) {
    return { ...cached.value, status_data: 'live' };
  }

  try {
    const response = await fetch(
      `https://refnusa.dev/v1/holidays?year=${encodeURIComponent(tahun)}`,
      { signal: AbortSignal.timeout(8000) }
    );

    if (!response.ok) {
      throw new Error(`Refnusa HTTP ${response.status}`);
    }

    const hasil = await response.json();
    if (!hasil || !Array.isArray(hasil.holidays)) {
      throw new Error('Format respons Refnusa tidak valid');
    }

    const nilai = {
      year: hasil.year || tahun,
      source: REFNUSA_ATTRIBUTION,
      total: hasil.holidays.length,
      source_url: hasil.source_url || null,
      holidays: hasil.holidays
    };

    refnusaYearCache.set(tahun, { value: nilai, fetchedAt: now });
    return { ...nilai, status_data: 'live' };
  } catch {
    if (cached) {
      return { ...cached.value, status_data: 'stale_cache' };
    }
    return {
      year: tahun,
      source: REFNUSA_ATTRIBUTION,
      total: 0,
      source_url: null,
      holidays: [],
      status_data: 'fallback',
      keterangan: 'Kalender hari libur sedang tidak tersedia (fallback).'
    };
  }
}

// ---------- BMKG ----------
const bmkgCache = new Map();

function ratakanSlotBMKG(json) {
  const lokasi = json.lokasi || (Array.isArray(json.data) && json.data[0]?.lokasi) || null;
  const slots = [];

  if (Array.isArray(json.data)) {
    for (const item of json.data) {
      if (!item || !Array.isArray(item.cuaca)) continue;
      for (const kelompokHari of item.cuaca) {
        if (!Array.isArray(kelompokHari)) continue;
        for (const slot of kelompokHari) {
          if (slot && typeof slot === 'object') {
            slots.push(slot);
          }
        }
      }
    }
  }

  return { lokasi, slots };
}

function formatSlotCuaca(slot) {
  return {
    local_datetime: slot.local_datetime || null,
    utc_datetime: slot.utc_datetime || null,
    temperature_c: slot.t ?? null,
    humidity_pct: slot.hu ?? null,
    weather_desc: slot.weather_desc || null,
    weather_desc_en: slot.weather_desc_en || null,
    wind_speed_kmh: slot.ws ?? null,
    wind_direction: slot.wd || null,
    cloud_cover_pct: slot.tcc ?? null,
    precipitation_mm: slot.tp ?? null,
    visibility_text: slot.vs_text || null,
    image: slot.image || null
  };
}

async function ambilDataBMKG(adm4 = BMKG_ADM4_CODE) {
  const kode = String(adm4 || BMKG_ADM4_CODE).trim();
  const now = Date.now();
  const cached = bmkgCache.get(kode);

  if (cached && now - cached.fetchedAt < BMKG_CACHE_TTL_MS) {
    return { ...cached.value, status_data: 'live' };
  }

  try {
    const response = await fetch(
      `https://api.bmkg.go.id/publik/prakiraan-cuaca?adm4=${encodeURIComponent(kode)}`,
      { signal: AbortSignal.timeout(8000) }
    );

    if (!response.ok) {
      throw new Error(`BMKG HTTP ${response.status}`);
    }

    const json = await response.json();
    if (!json || !Array.isArray(json.data) || json.data.length === 0) {
      throw new Error('Struktur JSON BMKG tidak valid');
    }

    const { lokasi, slots } = ratakanSlotBMKG(json);
    const nilai = {
      adm4: lokasi?.adm4 || kode,
      lokasi: lokasi
        ? {
            adm4: lokasi.adm4 || kode,
            provinsi: lokasi.provinsi || null,
            kotkab: lokasi.kotkab || null,
            kecamatan: lokasi.kecamatan || null,
            desa: lokasi.desa || null,
            lon: lokasi.lon ?? null,
            lat: lokasi.lat ?? null,
            timezone: lokasi.timezone || 'Asia/Makassar'
          }
        : {
            adm4: kode,
            label: BMKG_LOCATION_NAME,
            timezone: 'Asia/Makassar'
          },
      timezone: lokasi?.timezone || 'Asia/Makassar',
      slots: slots.map(formatSlotCuaca),
      sumber: BMKG_ATTRIBUTION
    };

    bmkgCache.set(kode, { value: nilai, fetchedAt: now });
    return { ...nilai, status_data: 'live' };
  } catch {
    if (cached) {
      return { ...cached.value, status_data: 'stale_cache' };
    }
    return {
      adm4: kode,
      lokasi: {
        adm4: kode,
        label: BMKG_LOCATION_NAME,
        timezone: 'Asia/Makassar'
      },
      timezone: 'Asia/Makassar',
      slots: [],
      sumber: BMKG_ATTRIBUTION,
      status_data: 'fallback'
    };
  }
}

async function ambilPrakiraanCuacaUntukTanggal(eventDate, adm4 = BMKG_ADM4_CODE) {
  const data = await ambilDataBMKG(adm4);

  if (data.status_data === 'fallback') {
    return {
      status_data: 'fallback',
      adm4: data.adm4,
      timezone: data.timezone,
      lokasi: data.lokasi,
      cuaca: null,
      slots: [],
      sumber: BMKG_ATTRIBUTION,
      keterangan: 'Prakiraan cuaca BMKG sedang tidak tersedia (fallback).'
    };
  }

  const slotCocok = data.slots.filter(
    (s) => typeof s.local_datetime === 'string' && s.local_datetime.slice(0, 10) === eventDate
  );

  if (slotCocok.length === 0) {
    return {
      status_data: 'out_of_range',
      adm4: data.adm4,
      timezone: data.timezone,
      lokasi: data.lokasi,
      cuaca: null,
      slots: [],
      sumber: BMKG_ATTRIBUTION,
      keterangan: `Tanggal ${eventDate} berada di luar jendela prakiraan BMKG (~3 hari).`
    };
  }

  return {
    status_data: data.status_data,
    adm4: data.adm4,
    timezone: data.timezone,
    lokasi: data.lokasi,
    cuaca: slotCocok[0],
    slots: slotCocok,
    sumber: BMKG_ATTRIBUTION,
    keterangan: `Prakiraan cuaca tersedia untuk tanggal ${eventDate} (${data.timezone}).`
  };
}

// ---------- BOOKING DAN PACKAGE ----------
function cariPackageUntukRecord(record, packages) {
  if (Number.isInteger(record.package_id)) {
    const byId = packages.find((p) => p.id === record.package_id);
    if (byId) return byId;
  }
  if (typeof record.paket === 'string') {
    const nama = record.paket.trim().toLowerCase();
    const byName = packages.find((p) => p.name.toLowerCase() === nama);
    if (byName) return byName;
  }
  return null;
}

function keBentukV1(record) {
  return {
    id: record.id,
    nama_pelanggan: record.nama_pelanggan,
    tanggal_booking: record.tanggal_booking,
    paket: record.paket,
    jumlah_orang: record.jumlah_orang,
    status: record.status,
    informasi_tanggal: record.informasi_tanggal || null
  };
}

function keBentukV2(record, packages, sertakanObjekPackage = true) {
  const pkg = cariPackageUntukRecord(record, packages);
  const hasil = {
    id: record.id,
    customerName: record.nama_pelanggan,
    eventDate: record.tanggal_booking,
    packageId: pkg ? pkg.id : (record.package_id || null),
    participantCount: record.jumlah_orang,
    status: record.status,
    holidayInfo: record.informasi_tanggal || null,
    weatherInfo: record.informasi_cuaca || null
  };
  if (sertakanObjekPackage) {
    hasil.package = pkg ? { id: pkg.id, name: pkg.name } : null;
  }
  return hasil;
}

async function ambilIntegrasiUntukTanggal(eventDate) {
  const [liburRes, cuacaRes] = await Promise.allSettled([
    cekHariLibur(eventDate),
    ambilPrakiraanCuacaUntukTanggal(eventDate, BMKG_ADM4_CODE)
  ]);

  const holidayInfo = liburRes.status === 'fulfilled'
    ? liburRes.value
    : {
        hari_libur: null,
        nama_hari_libur: null,
        jenis_hari_libur: null,
        keterangan: 'Informasi hari libur sedang tidak tersedia (fallback).',
        sumber: REFNUSA_ATTRIBUTION,
        status_data: 'fallback'
      };

  const weatherInfo = cuacaRes.status === 'fulfilled'
    ? cuacaRes.value
    : {
        status_data: 'fallback',
        adm4: BMKG_ADM4_CODE,
        timezone: 'Asia/Makassar',
        cuaca: null,
        slots: [],
        sumber: BMKG_ATTRIBUTION,
        keterangan: 'Prakiraan cuaca BMKG sedang tidak tersedia (fallback).'
      };

  return { holidayInfo, weatherInfo };
}

async function buatBookingBersama(dataValid) {
  const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
  const id = buatIdBookingBaru(data);
  const { holidayInfo, weatherInfo } = await ambilIntegrasiUntukTanggal(dataValid.eventDate);

  const recordBaru = {
    id,
    nama_pelanggan: dataValid.customerName,
    tanggal_booking: dataValid.eventDate,
    package_id: dataValid.packageId,
    paket: dataValid.packageName,
    jumlah_orang: dataValid.participantCount,
    status: dataValid.status,
    informasi_tanggal: holidayInfo,
    informasi_cuaca: weatherInfo
  };

  data.push(recordBaru);
  await simpanData(data);
  return { record: recordBaru, packages };
}

async function ubahBookingBersama(id, dataValid) {
  const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
  const index = data.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Booking dengan id ${id} tidak ditemukan`);
  }

  const { holidayInfo, weatherInfo } = await ambilIntegrasiUntukTanggal(dataValid.eventDate);

  data[index] = {
    id,
    nama_pelanggan: dataValid.customerName,
    tanggal_booking: dataValid.eventDate,
    package_id: dataValid.packageId,
    paket: dataValid.packageName,
    jumlah_orang: dataValid.participantCount,
    status: dataValid.status,
    informasi_tanggal: holidayInfo,
    informasi_cuaca: weatherInfo
  };

  await simpanData(data);
  return { record: data[index], packages };
}

async function hapusBookingBersama(id) {
  const data = await bacaData();
  const index = data.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Booking dengan id ${id} tidak ditemukan`);
  }
  data.splice(index, 1);
  await simpanData(data);
  return true;
}

// ---------- REST V1 ----------
async function tanganiRestV1(req, res, url, alamat) {
  // /v1/holidays
  if (alamat[0] === 'holidays' && alamat.length === 1) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    const tahun = Number(url.searchParams.get('year') || new Date().getFullYear());
    if (!Number.isInteger(tahun) || tahun < 2000 || tahun > 2100) {
      return kirimError(res, 400, 'Tahun kalender tidak valid');
    }
    const kalender = await ambilKalenderTahun(tahun);
    return kirimJSON(res, 200, kalender);
  }

  if (alamat[0] !== 'bookings' || alamat.length > 2) {
    return kirimError(res, 404, 'Endpoint tidak ditemukan');
  }

  // /v1/bookings
  if (alamat.length === 1) {
    if (req.method === 'GET') {
      const data = await bacaData();
      let hasil = data;
      const status = url.searchParams.get('status');
      const paket = url.searchParams.get('paket');
      if (status) hasil = hasil.filter((b) => b.status === status);
      if (paket) hasil = hasil.filter((b) => b.paket === paket);
      return kirimJSON(res, 200, hasil.map(keBentukV1));
    }

    if (req.method === 'POST') {
      wajibRole(bacaPengguna(req), ['admin', 'staff']);
      const [input, packages] = await Promise.all([bacaBody(req), bacaPackages()]);
      const { error, data: dataValid } = validasiV1(input, packages);
      if (error) return kirimError(res, 400, error);

      const { record } = await buatBookingBersama(dataValid);
      res.setHeader('Location', `/v1/bookings/${record.id}`);
      return kirimJSON(res, 201, keBentukV1(record));
    }

    res.setHeader('Allow', 'GET, POST');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }

  // /v1/bookings/summary
  if (alamat[1] === 'summary') {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    const data = await bacaData();
    const status = url.searchParams.get('status');
    const ringkasan = data
      .filter((b) => !status || b.status === status)
      .map((b) => ({
        id: b.id,
        nama_pelanggan: b.nama_pelanggan,
        tanggal_booking: b.tanggal_booking,
        status: b.status,
        informasi_tanggal: b.informasi_tanggal || null
      }));
    return kirimJSON(res, 200, ringkasan);
  }

  // /v1/bookings/:id
  const id = Number(alamat[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'ID harus berupa bilangan bulat positif');
  }

  if (req.method === 'GET') {
    const data = await bacaData();
    const item = data.find((b) => b.id === id);
    if (!item) return kirimError(res, 404, 'Booking tidak ditemukan');
    return kirimJSON(res, 200, keBentukV1(item));
  }

  if (req.method === 'PUT') {
    wajibRole(bacaPengguna(req), ['admin', 'staff']);
    const [input, packages] = await Promise.all([bacaBody(req), bacaPackages()]);
    const { error, data: dataValid } = validasiV1(input, packages);
    if (error) return kirimError(res, 400, error);

    const { record } = await ubahBookingBersama(id, dataValid);
    return kirimJSON(res, 200, keBentukV1(record));
  }

  if (req.method === 'DELETE') {
    wajibRole(bacaPengguna(req), ['admin']);
    await hapusBookingBersama(id);
    res.writeHead(204);
    return res.end();
  }

  res.setHeader('Allow', 'GET, PUT, DELETE');
  return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
}

// ---------- REST V2 ----------
async function tanganiRestV2(req, res, url, alamat) {
  // /v2/packages dan /v2/packages/:id
  if (alamat[0] === 'packages' && alamat.length <= 2) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    const packages = await bacaPackages();
    if (alamat.length === 1) {
      return kirimJSON(res, 200, packages);
    }
    const pkgId = Number(alamat[1]);
    if (!Number.isInteger(pkgId) || pkgId < 1) {
      return kirimError(res, 400, 'ID package harus berupa bilangan bulat positif');
    }
    const pkg = packages.find((p) => p.id === pkgId);
    if (!pkg) return kirimError(res, 404, `Package dengan id ${pkgId} tidak ditemukan`);
    return kirimJSON(res, 200, pkg);
  }

  // /v2/holidays dan /v2/holidays/:date
  if (alamat[0] === 'holidays' && alamat.length <= 2) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    if (alamat.length === 1) {
      const tahun = Number(url.searchParams.get('year') || new Date().getFullYear());
      if (!Number.isInteger(tahun) || tahun < 2000 || tahun > 2100) {
        return kirimError(res, 400, 'Parameter year harus berupa tahun valid (2000-2100)');
      }
      const kalender = await ambilKalenderTahun(tahun);
      return kirimJSON(res, 200, kalender);
    }
    const dateParam = alamat[1];
    if (!isValidDateString(dateParam)) {
      return kirimError(res, 400, 'Tanggal harus menggunakan format YYYY-MM-DD yang valid');
    }
    const info = await cekHariLibur(dateParam);
    return kirimJSON(res, 200, { date: dateParam, ...info });
  }

  // /v2/weather?adm4=...&date=...
  if (alamat[0] === 'weather' && alamat.length === 1) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    const adm4 = url.searchParams.get('adm4') || BMKG_ADM4_CODE;
    const date = url.searchParams.get('date');
    if (date) {
      if (!isValidDateString(date)) {
        return kirimError(res, 400, 'Parameter date harus menggunakan format YYYY-MM-DD yang valid');
      }
      const cuacaTanggal = await ambilPrakiraanCuacaUntukTanggal(date, adm4);
      return kirimJSON(res, 200, cuacaTanggal);
    }
    const cuacaUmum = await ambilDataBMKG(adm4);
    return kirimJSON(res, 200, cuacaUmum);
  }

  if (alamat[0] !== 'bookings' || alamat.length > 2) {
    return kirimError(res, 404, 'Endpoint tidak ditemukan');
  }

  // /v2/bookings
  if (alamat.length === 1) {
    if (req.method === 'GET') {
      const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
      let hasil = data.map((b) => keBentukV2(b, packages, true));
      const status = url.searchParams.get('status');
      const packageIdParam = url.searchParams.get('packageId');

      if (status) {
        hasil = hasil.filter((b) => b.status === status);
      }
      if (packageIdParam !== null) {
        const pkgId = Number(packageIdParam);
        if (!Number.isInteger(pkgId) || pkgId < 1) {
          return kirimError(res, 400, 'Parameter packageId harus berupa bilangan bulat positif');
        }
        hasil = hasil.filter((b) => b.packageId === pkgId);
      }

      return kirimJSON(res, 200, hasil);
    }

    if (req.method === 'POST') {
      wajibRole(bacaPengguna(req), ['admin', 'staff']);
      const [input, packages] = await Promise.all([bacaBody(req), bacaPackages()]);
      const { error, data: dataValid } = validasiV2(input, packages);
      if (error) return kirimError(res, 400, error);

      const { record, packages: pkgs } = await buatBookingBersama(dataValid);
      res.setHeader('Location', `/v2/bookings/${record.id}`);
      return kirimJSON(res, 201, keBentukV2(record, pkgs, true));
    }

    res.setHeader('Allow', 'GET, POST');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }

  // /v2/bookings/summary
  if (alamat[1] === 'summary') {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
    const status = url.searchParams.get('status');
    const ringkasan = data
      .filter((b) => !status || b.status === status)
      .map((b) => {
        const v2 = keBentukV2(b, packages, true);
        return {
          id: v2.id,
          customerName: v2.customerName,
          eventDate: v2.eventDate,
          packageId: v2.packageId,
          package: v2.package,
          status: v2.status,
          holidayInfo: v2.holidayInfo,
          weatherInfo: v2.weatherInfo
        };
      });
    return kirimJSON(res, 200, ringkasan);
  }

  // /v2/bookings/:id
  const id = Number(alamat[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'ID harus berupa bilangan bulat positif');
  }

  if (req.method === 'GET') {
    const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
    const item = data.find((b) => b.id === id);
    if (!item) return kirimError(res, 404, `Booking dengan id ${id} tidak ditemukan`);
    return kirimJSON(res, 200, keBentukV2(item, packages, true));
  }

  if (req.method === 'PUT') {
    wajibRole(bacaPengguna(req), ['admin', 'staff']);
    const [input, packages] = await Promise.all([bacaBody(req), bacaPackages()]);
    const { error, data: dataValid } = validasiV2(input, packages);
    if (error) return kirimError(res, 400, error);

    const { record, packages: pkgs } = await ubahBookingBersama(id, dataValid);
    return kirimJSON(res, 200, keBentukV2(record, pkgs, true));
  }

  if (req.method === 'DELETE') {
    wajibRole(bacaPengguna(req), ['admin']);
    await hapusBookingBersama(id);
    res.writeHead(204);
    return res.end();
  }

  res.setHeader('Allow', 'GET, PUT, DELETE');
  return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
}

// ---------- GRAPHQL SCHEMA ----------
const schema = buildSchema(`
  type Package {
    id: ID!
    name: String!
  }

  type HolidayInfo {
    hari_libur: Boolean
    nama_hari_libur: String
    jenis_hari_libur: String
    keterangan: String
    sumber: String
    status_data: String
  }

  type WeatherSlot {
    local_datetime: String
    utc_datetime: String
    temperature_c: Float
    humidity_pct: Float
    weather_desc: String
    weather_desc_en: String
    wind_speed_kmh: Float
    wind_direction: String
  }

  type WeatherLocation {
    adm4: String
    provinsi: String
    kotkab: String
    kecamatan: String
    desa: String
    timezone: String
  }

  type WeatherInfo {
    status_data: String!
    adm4: String
    timezone: String
    lokasi: WeatherLocation
    cuaca: WeatherSlot
    slots: [WeatherSlot]
    sumber: String
    keterangan: String
  }

  type HolidayEntry {
    date: String
    name: String
    type: String
  }

  type HolidayCalendar {
    year: Int!
    source: String!
    total: Int!
    status_data: String!
    holidays: [HolidayEntry]
  }

  type Booking {
    id: ID!
    customerName: String!
    eventDate: String!
    packageId: Int
    package: Package
    participantCount: Int!
    status: String!
    holidayInfo: HolidayInfo
    weatherInfo: WeatherInfo
  }

  input BookingInput {
    customerName: String!
    eventDate: String!
    packageId: Int!
    participantCount: Int!
    status: String!
  }

  type Query {
    bookings(status: String, packageId: Int): [Booking]
    booking(id: ID!): Booking
    packages: [Package]
    package(id: ID!): Package
    holidays(year: Int): HolidayCalendar
    weather(adm4: String, date: String): WeatherInfo
  }

  type Mutation {
    createBooking(input: BookingInput!): Booking
    updateBooking(id: ID!, input: BookingInput!): Booking
    deleteBooking(id: ID!): Boolean
  }
`);

// ---------- GRAPHQL RESOLVERS ----------
function lengkapiBookingGraphQL(record, packages) {
  const v2 = keBentukV2(record, packages, false);
  return {
    ...v2,
    package: async () => {
      const pkgs = await bacaPackages();
      return pkgs.find((p) => p.id === v2.packageId) || null;
    }
  };
}

function periksaAuthGraphQL(context, roles) {
  if (context.authError) {
    throw context.authError;
  }
  return wajibRole(context.pengguna, roles);
}

const resolver = {
  bookings: async (args) => {
    const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
    let hasil = data.map((b) => lengkapiBookingGraphQL(b, packages));
    if (args.status) {
      hasil = hasil.filter((b) => b.status === args.status);
    }
    if (args.packageId !== undefined && args.packageId !== null) {
      hasil = hasil.filter((b) => b.packageId === args.packageId);
    }
    return hasil;
  },

  booking: async (args) => {
    const id = Number(args.id);
    const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
    const item = data.find((b) => b.id === id);
    if (!item) {
      throw buatError(404, `Booking dengan id ${args.id} tidak ditemukan`, {
        code: 'NOT_FOUND',
        httpStatus: 404
      });
    }
    return lengkapiBookingGraphQL(item, packages);
  },

  packages: async () => {
    return bacaPackages();
  },

  package: async (args) => {
    const id = Number(args.id);
    const packages = await bacaPackages();
    const pkg = packages.find((p) => p.id === id);
    if (!pkg) {
      throw buatError(404, `Package dengan id ${args.id} tidak ditemukan`, {
        code: 'NOT_FOUND',
        httpStatus: 404
      });
    }
    return pkg;
  },

  holidays: async (args) => {
    const tahun = args.year || new Date().getFullYear();
    return ambilKalenderTahun(tahun);
  },

  weather: async (args) => {
    const adm4 = args.adm4 || BMKG_ADM4_CODE;
    if (args.date) {
      if (!isValidDateString(args.date)) {
        throw buatError(400, 'Format date harus YYYY-MM-DD', {
          code: 'BAD_USER_INPUT',
          httpStatus: 400
        });
      }
      return ambilPrakiraanCuacaUntukTanggal(args.date, adm4);
    }
    return ambilDataBMKG(adm4);
  },

  createBooking: async (args, context) => {
    periksaAuthGraphQL(context, ['admin', 'staff']);
    const packages = await bacaPackages();
    const { error, data: dataValid } = validasiV2(args.input, packages);
    if (error) {
      throw buatError(400, error, {
        code: 'BAD_USER_INPUT',
        httpStatus: 400
      });
    }
    const { record, packages: pkgs } = await buatBookingBersama(dataValid);
    return lengkapiBookingGraphQL(record, pkgs);
  },

  updateBooking: async (args, context) => {
    periksaAuthGraphQL(context, ['admin', 'staff']);
    const id = Number(args.id);
    if (!Number.isInteger(id) || id < 1) {
      throw buatError(400, 'ID harus berupa bilangan bulat positif', {
        code: 'BAD_USER_INPUT',
        httpStatus: 400
      });
    }
    const packages = await bacaPackages();
    const { error, data: dataValid } = validasiV2(args.input, packages);
    if (error) {
      throw buatError(400, error, {
        code: 'BAD_USER_INPUT',
        httpStatus: 400
      });
    }
    const { record, packages: pkgs } = await ubahBookingBersama(id, dataValid);
    return lengkapiBookingGraphQL(record, pkgs);
  },

  deleteBooking: async (args, context) => {
    periksaAuthGraphQL(context, ['admin']);
    const id = Number(args.id);
    if (!Number.isInteger(id) || id < 1) {
      throw buatError(400, 'ID harus berupa bilangan bulat positif', {
        code: 'BAD_USER_INPUT',
        httpStatus: 400
      });
    }
    return hapusBookingBersama(id);
  }
};

// ---------- GRAPHQL HANDLER ----------
async function tanganiGraphQL(req, res) {
  if (req.method !== 'POST') {
    res.setHeader('Allow', 'POST');
    return kirimError(res, 405, 'Endpoint /graphql hanya menerima method POST');
  }

  let pengguna = null;
  let authError = null;
  try {
    pengguna = bacaPengguna(req);
  } catch (err) {
    authError = err;
  }

  const body = await bacaBody(req);
  if (body === null || typeof body.query !== 'string') {
    return kirimError(res, 400, 'Body harus berupa JSON yang memiliki field query');
  }

  const hasil = await graphql({
    schema,
    source: body.query,
    rootValue: resolver,
    contextValue: { pengguna, authError },
    variableValues: body.variables || undefined
  });

  return kirimJSON(res, 200, hasil);
}

// ---------- OPENAPI HANDLER ----------
async function tanganiOpenAPI(req, res) {
  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, 'Endpoint /openapi.yaml hanya menerima method GET');
  }

  try {
    const isi = await fs.readFile(OPENAPI_FILE, 'utf8');
    res.writeHead(200, {
      'Content-Type': 'text/yaml; charset=utf-8',
      'Content-Length': Buffer.byteLength(isi)
    });
    return res.end(isi);
  } catch (err) {
    if (err.code === 'ENOENT') {
      return kirimError(res, 404, 'File openapi.yaml tidak ditemukan');
    }
    throw err;
  }
}

// ---------- MAIN ROUTER ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  // Pasang header Sunset pada seluruh response /v1 (termasuk error)
  if (segmen[0] === 'v1') {
    res.setHeader('Sunset', V1_SUNSET);
  }

  // Pengecualian khusus dokumentasi OpenAPI (tanpa API key)
  if (segmen[0] === 'openapi.yaml' && segmen.length === 1) {
    return tanganiOpenAPI(req, res);
  }

  // Pemeriksaan API key untuk seluruh endpoint lain
  periksaApiKey(req);

  if (segmen[0] === 'login' && segmen.length === 1) {
    return tanganiLogin(req, res);
  }

  if (segmen[0] === 'me' && segmen.length === 1) {
    return tanganiMe(req, res);
  }

  if (segmen[0] === 'graphql' && segmen.length === 1) {
    return tanganiGraphQL(req, res);
  }

  const versi = segmen[0];
  if (versi !== 'v1' && versi !== 'v2') {
    return kirimError(res, 404, 'Endpoint tidak ditemukan. Gunakan awalan /v1 atau /v2');
  }

  const alamat = segmen.slice(1);
  if (versi === 'v1') {
    return tanganiRestV1(req, res, url, alamat);
  }

  return tanganiRestV2(req, res, url, alamat);
}

// ---------- SERVER INITIALIZATION ----------
const server = http.createServer(async (req, res) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);

  try {
    await router(req, res);
  } catch (err) {
    if (err.statusCode) {
      return kirimError(res, err.statusCode, err.message);
    }

    console.error(err.message);
    return kirimError(res, 500, 'Terjadi kesalahan pada server');
  }
});

async function mulaiServer() {
  await fs.mkdir(path.dirname(DATA_FILE), { recursive: true });

  for (const [file, defaultVal] of [
    [DATA_FILE, '[]'],
    [PACKAGES_FILE, '[]']
  ]) {
    try {
      await fs.access(file);
    } catch {
      await fs.writeFile(file, defaultVal, 'utf8');
    }
  }

  await bacaData();

  server.listen(PORT, () => {
    console.log(`Server BookingAPI berjalan di http://localhost:${PORT}`);
  });
}

mulaiServer();
```

### 19.3 `client-bookings.js`

```javascript
// ---------- KONFIGURASI DAN ENVIRONMENT ----------
const readline = require('node:readline/promises');
const { stdin, stdout } = require('node:process');
const fsSync = require('node:fs');
const path = require('node:path');

function muatEnvFallback() {
  const envPath = path.join(__dirname, '.env');
  if (!fsSync.existsSync(envPath)) return;
  const isi = fsSync.readFileSync(envPath, 'utf8');
  for (const barisMentah of isi.split(/\r?\n/)) {
    const baris = barisMentah.trim();
    if (!baris || baris.startsWith('#')) continue;
    const idx = baris.indexOf('=');
    if (idx === -1) continue;
    const key = baris.slice(0, idx).trim();
    const val = baris.slice(idx + 1).trim();
    if (key && process.env[key] === undefined) {
      process.env[key] = val;
    }
  }
}

muatEnvFallback();

const PORT = process.env.PORT || '4000';
const BASE_URL = process.env.BASE_URL || `http://localhost:${PORT}`;
const API_KEY = process.env.API_KEY || '';
const DEFAULT_ADM4 = process.env.BMKG_ADM4_CODE || '72.71.08.1002';

const rl = readline.createInterface({ input: stdin, output: stdout });
const PILIHAN_STATUS = ['menunggu', 'dikonfirmasi', 'selesai', 'dibatalkan'];

// ---------- STATE SESI (IN-MEMORY) ----------
let sessionToken = null;
let sessionUser = null;

// ---------- INPUT TERMINAL ----------
async function tanya(pesan) {
  return (await rl.question(pesan)).trim();
}

async function pilihDariDaftar(judul, daftar, labelFn = (x) => String(x)) {
  console.log(`\n${judul}`);
  daftar.forEach((item, index) => {
    console.log(`${index + 1}. ${labelFn(item)}`);
  });

  while (true) {
    const pilihan = await tanya(`Pilih nomor (1-${daftar.length}): `);
    const nomor = Number(pilihan);

    if (/^\d+$/.test(pilihan) && nomor >= 1 && nomor <= daftar.length) {
      return daftar[nomor - 1];
    }

    console.log(`Pilihan tidak valid. Masukkan angka 1 sampai ${daftar.length}.`);
  }
}

// ---------- HTTP REQUEST HELPER ----------
async function requestAPI(endpoint, { method = 'GET', body, pakaiToken = false } = {}) {
  const headers = {
    Accept: 'application/json'
  };

  if (API_KEY) {
    headers['x-api-key'] = API_KEY;
  }

  if (pakaiToken && sessionToken) {
    headers['Authorization'] = `Bearer ${sessionToken}`;
  }

  if (body !== undefined) {
    headers['Content-Type'] = 'application/json';
  }

  try {
    const response = await fetch(`${BASE_URL}${endpoint}`, {
      method,
      headers,
      body: body === undefined ? undefined : JSON.stringify(body),
      signal: AbortSignal.timeout(10000)
    });

    const teks = await response.text();
    let data = null;

    if (teks) {
      try {
        data = JSON.parse(teks);
      } catch {
        data = { pesan: teks };
      }
    }

    if (!response.ok) {
      if (response.status === 401) {
        console.log(`\n[401 Unauthorized] ${data?.error || 'API key atau token tidak sah. Silakan login terlebih dahulu.'}`);
      } else if (response.status === 403) {
        console.log(`\n[403 Forbidden] ${data?.error || 'Role akun Anda tidak berhak melakukan tindakan ini.'}`);
      } else {
        console.log(`\nPermintaan gagal: HTTP ${response.status} ${response.statusText}`);
        console.log(`Pesan: ${data?.error || data?.pesan || 'Tidak ada detail kesalahan.'}`);
      }
      return { ok: false, status: response.status, headers: response.headers, data };
    }

    return { ok: true, status: response.status, headers: response.headers, data };
  } catch (err) {
    if (err.name === 'TimeoutError' || err.name === 'AbortError') {
      console.log('\nRequest melewati batas waktu. Periksa koneksi atau server.');
    } else {
      console.log(`\nTidak dapat terhubung ke ${BASE_URL}. Pastikan server berjalan.`);
    }

    return { ok: false, status: null, headers: null, data: null };
  }
}

// ---------- LOGIN DAN PROFIL ----------
async function loginMenu() {
  const username = await tanya('Username: ');
  const password = await tanya('Password: ');

  if (!username || !password) {
    console.log('Username dan password wajib diisi.');
    return;
  }

  const hasil = await requestAPI('/login', {
    method: 'POST',
    body: { username, password }
  });

  if (!hasil.ok) return;

  sessionToken = hasil.data.token;
  const me = await requestAPI('/me', { pakaiToken: true });
  sessionUser = me.ok ? me.data : { username };

  console.log(`\nLogin berhasil sebagai ${sessionUser.username} (role: ${sessionUser.role || '-'}).`);
  console.log(`Token disimpan di memori sesi (berlaku ${hasil.data.expiresIn} detik).`);
}

async function profilSaya() {
  const hasil = await requestAPI('/me', { pakaiToken: true });
  if (hasil.ok) {
    console.log('\nProfil Pengguna Saat Ini:');
    console.log(JSON.stringify(hasil.data, null, 2));
  }
}

function logoutMenu() {
  sessionToken = null;
  sessionUser = null;
  console.log('\nLogout berhasil. Token sesi telah dihapus dari memori.');
}

// ---------- TAMPILAN RINGKASAN ----------
function ringkasInfoTanggal(info) {
  if (!info) return 'Tidak tersedia';
  if (info.status_data === 'fallback') return 'Fallback (Refnusa tidak tersedia)';
  return info.hari_libur
    ? `Libur: ${info.nama_hari_libur || 'Hari libur'}`
    : 'Bukan hari libur';
}

function ringkasInfoCuaca(info) {
  if (!info) return 'Tidak tersedia';
  if (info.status_data === 'out_of_range') return 'Di luar jangkauan BMKG (~3 hari)';
  if (info.status_data === 'fallback') return 'Fallback (BMKG tidak tersedia)';
  if (!info.cuaca) return `Status: ${info.status_data}`;
  return `${info.cuaca.weather_desc || '-'}, ${info.cuaca.temperature_c ?? '-'}°C`;
}

// ---------- MENU BOOKING V2 & V1 ----------
async function ambilDaftarPackage() {
  const hasil = await requestAPI('/v2/packages');
  if (!hasil.ok || !Array.isArray(hasil.data) || hasil.data.length === 0) {
    console.log('Gagal mengambil daftar package.');
    return null;
  }
  return hasil.data;
}

async function isiDataBookingV2() {
  const packages = await ambilDaftarPackage();
  if (!packages) return null;

  const customerName = await tanya('Nama pelanggan: ');
  const eventDate = await tanya('Tanggal acara (YYYY-MM-DD): ');
  const pkg = await pilihDariDaftar('Pilih jenis paket acara:', packages, (p) => `${p.name} (ID: ${p.id})`);
  const jumlahTeks = await tanya('Jumlah peserta (bilangan bulat positif): ');
  const status = await pilihDariDaftar('Pilih status booking:', PILIHAN_STATUS);

  return {
    customerName,
    eventDate,
    packageId: pkg.id,
    participantCount: jumlahTeks === '' ? null : Number(jumlahTeks),
    status
  };
}

async function daftarBookingV2() {
  const status = await tanya('Filter status (kosongkan jika tidak digunakan): ');
  const packageId = await tanya('Filter packageId (kosongkan jika tidak digunakan): ');

  const params = new URLSearchParams();
  if (status) params.set('status', status);
  if (packageId) params.set('packageId', packageId);

  const query = params.toString();
  const hasil = await requestAPI(`/v2/bookings${query ? `?${query}` : ''}`);
  if (!hasil.ok) return;

  if (!Array.isArray(hasil.data) || hasil.data.length === 0) {
    console.log('Tidak ada booking yang sesuai.');
    return;
  }

  console.table(hasil.data.map((b) => ({
    id: b.id,
    customerName: b.customerName,
    eventDate: b.eventDate,
    package: b.package ? `${b.package.name} (#${b.packageId})` : `#${b.packageId}`,
    participantCount: b.participantCount,
    status: b.status,
    holidayInfo: ringkasInfoTanggal(b.holidayInfo),
    weatherInfo: ringkasInfoCuaca(b.weatherInfo)
  })));
}

async function tambahBookingV2() {
  console.log('\nMasukkan data booking baru (v2).');
  const body = await isiDataBookingV2();
  if (!body) return;

  const hasil = await requestAPI('/v2/bookings', {
    method: 'POST',
    body,
    pakaiToken: true
  });

  if (hasil.ok) {
    console.log('\nBooking v2 berhasil dibuat:');
    console.log(JSON.stringify(hasil.data, null, 2));
  }
}

async function detailBookingV2() {
  const id = await tanya('ID booking: ');
  if (!id) return console.log('ID wajib diisi.');

  const hasil = await requestAPI(`/v2/bookings/${encodeURIComponent(id)}`);
  if (hasil.ok) {
    console.log('\nDetail booking (v2):');
    console.log(JSON.stringify(hasil.data, null, 2));
  }
}

async function ubahBookingV2() {
  const id = await tanya('ID booking yang ingin diubah: ');
  if (!id) return console.log('ID wajib diisi.');

  console.log('\nMasukkan seluruh data baru untuk booking ini (v2).');
  const body = await isiDataBookingV2();
  if (!body) return;

  const hasil = await requestAPI(`/v2/bookings/${encodeURIComponent(id)}`, {
    method: 'PUT',
    body,
    pakaiToken: true
  });

  if (hasil.ok) {
    console.log('\nBooking v2 berhasil diperbarui:');
    console.log(JSON.stringify(hasil.data, null, 2));
  }
}

async function hapusBookingV2() {
  const id = await tanya('ID booking yang ingin dihapus: ');
  if (!id) return console.log('ID wajib diisi.');

  const konfirmasi = await tanya(`Yakin menghapus booking ID ${id}? (y/t): `);
  if (konfirmasi.toLowerCase() !== 'y') {
    return console.log('Penghapusan dibatalkan.');
  }

  const hasil = await requestAPI(`/v2/bookings/${encodeURIComponent(id)}`, {
    method: 'DELETE',
    pakaiToken: true
  });

  if (hasil.ok && hasil.status === 204) {
    console.log('Booking berhasil dihapus.');
  }
}

async function ringkasanBookingV2() {
  const status = await tanya('Filter status (kosongkan untuk semua): ');
  const query = status ? `?${new URLSearchParams({ status })}` : '';
  const hasil = await requestAPI(`/v2/bookings/summary${query}`);
  if (hasil.ok) {
    console.log('\nRingkasan booking (v2):');
    console.log(JSON.stringify(hasil.data, null, 2));
  }
}

async function daftarBookingV1() {
  const hasil = await requestAPI('/v1/bookings');
  if (!hasil.ok) return;

  const sunset = hasil.headers.get('sunset');
  if (sunset) {
    console.log(`\n[Peringatan Deprecation] Endpoint /v1 akan dihentikan pada: ${sunset}`);
  }

  console.table(hasil.data.map((b) => ({
    id: b.id,
    nama_pelanggan: b.nama_pelanggan,
    tanggal_booking: b.tanggal_booking,
    paket: b.paket,
    jumlah_orang: b.jumlah_orang,
    status: b.status,
    informasi_tanggal: ringkasInfoTanggal(b.informasi_tanggal)
  })));
}

// ---------- MENU PACKAGE, REFNUSA, BMKG, GRAPHQL ----------
async function daftarPackageMenu() {
  const hasil = await requestAPI('/v2/packages');
  if (hasil.ok) {
    console.log('\nDaftar Paket Acara:');
    console.table(hasil.data);
  }
}

async function kalenderHariLiburMenu() {
  const tahunInput = await tanya(`Tahun kalender (default ${new Date().getFullYear()}): `);
  const tahun = tahunInput || String(new Date().getFullYear());
  const hasil = await requestAPI(`/v2/holidays?year=${encodeURIComponent(tahun)}`);
  if (!hasil.ok) return;

  const kalender = hasil.data;
  console.log(`\nKalender Hari Libur ${kalender.year} — Sumber: ${kalender.source}`);
  console.log(`Status data: ${kalender.status_data} | Total entri: ${kalender.total}`);

  if (Array.isArray(kalender.holidays) && kalender.holidays.length > 0) {
    console.table(kalender.holidays.map((h) => ({
      tanggal: h.date,
      nama: h.name,
      jenis: h.type
    })));
  } else {
    console.log(kalender.keterangan || 'Tidak ada data hari libur yang ditampilkan.');
  }
}

async function prakiraanCuacaBMKGMenu() {
  const adm4Input = await tanya(`Kode wilayah ADM4 (default ${DEFAULT_ADM4}): `);
  const dateInput = await tanya('Tanggal acara YYYY-MM-DD (kosongkan untuk semua slot): ');

  const params = new URLSearchParams();
  params.set('adm4', adm4Input || DEFAULT_ADM4);
  if (dateInput) params.set('date', dateInput);

  const hasil = await requestAPI(`/v2/weather?${params.toString()}`);
  if (!hasil.ok) return;

  const w = hasil.data;
  console.log(`\nPrakiraan Cuaca BMKG — ${w.sumber}`);
  console.log(`Lokasi ADM4: ${w.adm4} | Timezone: ${w.timezone} | Status data: ${w.status_data}`);
  if (w.keterangan) console.log(`Keterangan: ${w.keterangan}`);

  if (Array.isArray(w.slots) && w.slots.length > 0) {
    console.table(w.slots.slice(0, 12).map((s) => ({
      local_datetime: s.local_datetime,
      suhu_C: s.temperature_c,
      kelembapan_pct: s.humidity_pct,
      cuaca: s.weather_desc,
      angin_kmh: s.wind_speed_kmh
    })));
  } else {
    console.log('Tidak ada slot prakiraan cuaca untuk ditampilkan.');
  }
}

async function menuGraphQL() {
  console.log('\n=== MENU GRAPHQL ===');
  console.log('1. Query daftar booking beserta package');
  console.log('2. Query daftar package');
  console.log('3. Query prakiraan cuaca BMKG via GraphQL');
  console.log('4. Mutation createBooking (butuh login admin/staff)');
  const pilih = await tanya('Pilih aksi GraphQL (1-4): ');

  let query = '';
  let variables = {};
  let pakaiToken = false;

  if (pilih === '1') {
    query = `query { bookings { id customerName eventDate status package { id name } } }`;
  } else if (pilih === '2') {
    query = `query { packages { id name } }`;
  } else if (pilih === '3') {
    query = `query($adm4: String) { weather(adm4: $adm4) { status_data adm4 timezone sumber slots { local_datetime temperature_c weather_desc } } }`;
    variables = { adm4: DEFAULT_ADM4 };
  } else if (pilih === '4') {
    const body = await isiDataBookingV2();
    if (!body) return;
    query = `mutation($input: BookingInput!) { createBooking(input: $input) { id customerName eventDate status package { id name } } }`;
    variables = { input: body };
    pakaiToken = true;
  } else {
    console.log('Pilihan GraphQL tidak valid.');
    return;
  }

  const hasil = await requestAPI('/graphql', {
    method: 'POST',
    body: { query, variables },
    pakaiToken
  });

  if (!hasil.ok) return;

  if (Array.isArray(hasil.data?.errors) && hasil.data.errors.length > 0) {
    console.log('\nGraphQL mengembalikan errors:');
    console.log(JSON.stringify(hasil.data.errors, null, 2));
  }
  if (hasil.data?.data) {
    console.log('\nHasil GraphQL:');
    console.log(JSON.stringify(hasil.data.data, null, 2));
  }
}

// ---------- MENU UTAMA ----------
function tampilkanMenu() {
  const statusLogin = sessionUser
    ? `Login: ${sessionUser.username} (${sessionUser.role})`
    : 'Belum login';

  console.log(`\n=== CLIENT CONSOLE BOOKINGAPI PBL2 (${statusLogin}) ===`);
  console.log('1. Login');
  console.log('2. Profil saya (GET /me)');
  console.log('3. Logout');
  console.log('4. Daftar booking (v2)');
  console.log('5. Tambah booking (v2)');
  console.log('6. Detail booking (v2)');
  console.log('7. Ubah booking (v2)');
  console.log('8. Hapus booking (v2 - admin)');
  console.log('9. Ringkasan booking (v2)');
  console.log('10. Daftar booking (v1 legacy + header Sunset)');
  console.log('11. Daftar paket acara (v2/packages)');
  console.log('12. Kalender hari libur (Refnusa)');
  console.log('13. Prakiraan cuaca lokal (BMKG)');
  console.log('14. Uji endpoint GraphQL');
  console.log('0. Keluar');
}

async function main() {
  console.log('BookingAPI Project Based 2 - Client Console');
  console.log(`Server API: ${BASE_URL}`);
  console.log(`API Key terkonfigurasi: ${API_KEY ? 'Ya' : 'Tidak (set API_KEY di .env)'}`);

  try {
    while (true) {
      tampilkanMenu();
      const pilihan = await tanya('Pilih menu: ');

      switch (pilihan) {
        case '1': await loginMenu(); break;
        case '2': await profilSaya(); break;
        case '3': logoutMenu(); break;
        case '4': await daftarBookingV2(); break;
        case '5': await tambahBookingV2(); break;
        case '6': await detailBookingV2(); break;
        case '7': await ubahBookingV2(); break;
        case '8': await hapusBookingV2(); break;
        case '9': await ringkasanBookingV2(); break;
        case '10': await daftarBookingV1(); break;
        case '11': await daftarPackageMenu(); break;
        case '12': await kalenderHariLiburMenu(); break;
        case '13': await prakiraanCuacaBMKGMenu(); break;
        case '14': await menuGraphQL(); break;
        case '0':
          console.log('Client ditutup.');
          return;
        default:
          console.log('Pilihan tidak valid. Masukkan angka 0 sampai 14.');
      }
    }
  } catch {
    console.log('\nClient dihentikan karena input terminal ditutup atau tidak tersedia.');
  } finally {
    rl.close();
  }
}

main();
```

**Catatan:** jangan menyalin `.env` atau `data/users.json` dari reference implementation. Buat konfigurasi rahasia dan akun lokal masing-masing sesuai tahap Orang 2.
