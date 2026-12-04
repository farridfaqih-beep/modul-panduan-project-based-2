# BookingAPI — Modul Pengerjaan Project Based 2 (Rekayasa API F09252013)

**Kelompok 7 — Sistem Pemesanan Paket Acara di Kota Palu dan Sulawesi Tengah**

- Muhammad Fariid Faqih — `F5512510007`
- Muhamad Algifahri — `F5512510008`
- Selli Selvianti — `F5512510023`
- Fivian Dwi Intan — `F5512510025`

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
6. Dilengkapi **Client Console** (`client-bookings.js`), dokumentasi **OpenAPI 3.0.3** (`postman/specs/openapi.yaml` + `GET /openapi.yaml`), dan **Postman Collection v2.1** yang dapat dijalankan berulang kali lewat Collection Runner.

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
| 7 | Dokumentasi OpenAPI | `postman/specs/openapi.yaml` (OpenAPI 3.0.3), seluruh `/v2`, `/login`, `/me`, dan `/v1` (`deprecated: true`, `Sunset`), `ApiKeyAuth` + `BearerAuth`, disajikan via `GET /openapi.yaml` (`text/yaml`). |
| 8 | Pengujian Postman | Collection v2.1 + Environment lokal, 23 skenario uji (positif & negatif), token tersimpan otomatis, dapat diulang di Collection Runner. |
| 9 | Client Console | `client-bookings.js` diperbarui: kirim `x-api-key`, menu login, token di memori, dukung `/v2` & `/v1`, menu Package, Refnusa, BMKG, GraphQL, pesan 401/403 jelas. |

---

## 4. Pembagian Tugas Anggota (Orang 1 – Orang 4)

| Peran | Anggota | Branch Git | Tanggung Jawab Utama | File yang Dibuat / Diubah |
|---|---|---|---|---|
| **Orang 1** | Anggota 1 | `feature/orang-1-rest-versioning` | Resource `Package`, relasi Booking–Package, write queue & atomic JSON, REST `/v1` (dengan header `Sunset`) & `/v2` (camelCase breaking change), `Allow` pada `405`. | `data/packages.json`, `server-bookings.js` |
| **Orang 2** | Anggota 2 | `feature/orang-2-security` | `.gitignore`, `.env.example`, `.env`, utilitas `buat-user.js`, pemeriksaan `x-api-key`, `POST /login` + lockout `429`, token HMAC-SHA256, `GET /me`, otorisasi role `admin` & `staff`. | `.gitignore`, `.env.example`, `buat-user.js`, `server-bookings.js` |
| **Orang 3** | Anggota 3 | `feature/orang-3-integrasi-graphql` | Integrasi Refnusa (cache + fallback), integrasi BMKG (`data[].cuaca[][]`, `local_datetime`, `Asia/Makassar`, `out_of_range`, atribusi), `Promise.allSettled`, endpoint `/v2/holidays` & `/v2/weather`, `graphql@16` (`POST /graphql`). | `package.json`, `package-lock.json`, `server-bookings.js` |
| **Orang 4** | Anggota 4 | `feature/orang-4-client-dokumentasi` | Pembaruan `client-bookings.js`, dokumen `postman/specs/openapi.yaml`, endpoint `GET /openapi.yaml`, Postman Collection v2.1 & Environment lokal, pembaruan `package.json` (`scripts`). | `client-bookings.js`, `server-bookings.js`, `package.json`, `postman/specs/openapi.yaml`, `postman/collections/Project Based 2/BookingAPI_PBL2.postman_collection.json`, `postman/environments/local.postman_environment.json` |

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
console.log('BookingAPI Project Based 2 - Kelompok 7 Rekayasa API');
console.log('Muhammad Fariid Faqih - F5512510007');
console.log('Muhamad Algifahri - F5512510008');
console.log('Selli Selvianti - F5512510023');
console.log('Fivian Dwi Intan - F5512510025');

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
