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
6. Dilengkapi **Client Console** (`client-bookings.js`), dokumentasi **OpenAPI 3.0.3** (`openapi.yaml` di root proyek + `GET /openapi.yaml`), dan **Postman Collection v3 Local View (YAML)** yang dapat dijalankan berulang kali lewat Collection Runner pada Postman v12 Local Mode.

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
| 8 | Pengujian Postman | Postman Collection v3 Local View (YAML) + Environment YAML lokal, skenario uji positif & negatif, token tersimpan otomatis, dapat diulang di Collection Runner. |
| 9 | Client Console | `client-bookings.js` diperbarui: kirim `x-api-key`, menu login, token di memori, dukung `/v2` & `/v1`, menu Package, Refnusa, BMKG, GraphQL, pesan 401/403 jelas. |

---

## 4. Pembagian Tugas Anggota (Orang 1 – Orang 4)

| Peran | Anggota | Branch Git | Tanggung Jawab Utama | File yang Dibuat / Diubah |
|---|---|---|---|---|
| **Orang 1** | Anggota 1 | `feature/rest-versioning` | Resource `Package`, relasi Booking–Package, write queue & atomic JSON, REST `/v1` (dengan header `Sunset`) & `/v2` (camelCase breaking change), `Allow` pada `405`. | `data/packages.json`, `server-bookings.js` |
| **Orang 2** | Anggota 2 | `feature/security` | `.gitignore`, `.env.example`, `.env`, utilitas `buat-user.js`, pemeriksaan `x-api-key`, `POST /login` + lockout `429`, token HMAC-SHA256, `GET /me`, otorisasi role `admin` & `staff`. | `.gitignore`, `.env.example`, `buat-user.js`, `server-bookings.js` |
| **Orang 3** | Anggota 3 | `feature/integrasi-graphql` | Integrasi Refnusa (cache + fallback), integrasi BMKG (`data[].cuaca[][]`, `local_datetime`, `Asia/Makassar`, `out_of_range`, atribusi), `Promise.allSettled`, endpoint `/v2/holidays` & `/v2/weather`, `graphql@16` (`POST /graphql`). | `package.json`, `package-lock.json`, `server-bookings.js` |
| **Orang 4** | Anggota 4 | `feature/client-dokumentasi` | Pembaruan `client-bookings.js`, dokumen `openapi.yaml` di root, endpoint `GET /openapi.yaml`, Postman Collection v3 Local View & Environment YAML lokal, pembaruan `package.json` (`scripts`). | `client-bookings.js`, `server-bookings.js`, `package.json`, `openapi.yaml`, `postman/collections/BookingAPI Project Based 2/`, `postman/environments/local.environment.yaml` |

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

1. Ketua kelompok menggunakan repository GitHub **`project-based-2-kelompok-7-api`** (`https://github.com/farridfaqih-beep/project-based-2-kelompok-7-api.git`) dalam keadaan kosong tanpa README/gitignore/license (atau meng-clone jika `main` awal sudah di-push).
2. Pada folder bersih `BookingAPI-PBL2`, inisialisasi Git dan buat commit awal PBL 1:
   ```powershell
   git init
   git branch -M main
   git add .
   git commit -m "chore: kondisi awal BookingAPI Project Based 1"
   git remote add origin https://github.com/farridfaqih-beep/project-based-2-kelompok-7-api.git
   git push -u origin main
   ```
3. **Aturan identitas Git:** Setiap anggota **wajib** mengatur `user.name` dan `user.email` miliknya sendiri sebelum membuat commit:
   ```powershell
   git config user.name "Nama Lengkap Anggota"
   git config user.email "email-github-anggota@contoh.com"
   ```
4. **Aturan kerja berurutan (anti-konflik):** Karena `server-bookings.js` disentuh oleh semua tahap, kerjakan tahap **secara berurutan**:
   - Orang 1 mengerjakan `feature/rest-versioning` dari `main` -> PR -> Merge ke `main`.
   - Orang 2 menarik `main` terbaru (`git switch main; git pull origin main`), lalu membuat `feature/security` -> PR -> Merge ke `main`.
   - Orang 3 menarik `main` terbaru, lalu membuat `feature/integrasi-graphql` -> PR -> Merge ke `main`.
   - Orang 4 menarik `main` terbaru, lalu membuat `feature/client-dokumentasi` -> PR -> Merge ke `main`.

---

## 8. Tahap Orang 1 — REST, Resource Package, Relasi, JSON Aman, dan Versioning

- **Penanggung Jawab:** Orang 1
- **Branch:** `feature/rest-versioning`
- **Tujuan Tahap:** Menambahkan resource `Package` (`data/packages.json`), relasi Booking–Package, penyimpanan JSON aman (write queue + atomic rename + ID tidak pernah dipakai ulang), serta memindahkan endpoint lama ke `/v1` (dengan header `Sunset`) dan menyediakan kontrak baru `/v2` (camelCase breaking change).
- **Prasyarat:** Folder PBL 1 bersih sudah berada di branch `main` dan sudah di-push.

### Langkah-langkah Pengerjaan Orang 1

1. **Buat branch baru dari `main` terbaru:**
   ```powershell
   git switch main
   git pull origin main
   git switch -c feature/rest-versioning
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
   git push -u origin feature/rest-versioning
   ```
7. Buat Pull Request ke `main`, review, dan merge sebelum Orang 2 memulai.

---


## 9. Tahap Orang 2 — Keamanan API (`buat-user.js`, API Key, Login, Token, Role, dan Lockout)

- **Penanggung Jawab:** Orang 2
- **Branch:** `feature/security`
- **Tujuan Tahap:** Mengamankan seluruh endpoint API menggunakan `x-api-key`, manajemen akun lokal dengan salt + `crypto.scryptSync` melalui `buat-user.js`, endpoint `POST /login` dengan lockout 60 detik (`429`) setelah 3 kali gagal login, token bertanda tangan HMAC-SHA256, `GET /me`, serta otorisasi berbasis role (`admin` dan `staff`).
- **Prasyarat:** Branch `feature/rest-versioning` sudah di-merge ke `main`.

### Langkah-langkah Pengerjaan Orang 2

1. **Tarik `main` terbaru dan buat branch baru:**
   ```powershell
   git switch main
   git pull origin main
   git switch -c feature/security
   ```

2. **Buat `.gitignore` dan `.env.example`, lalu buat `.env` lokal:**
   - Buat `.gitignore` di root proyek agar `.env`, `data/users.json`, `node_modules/`, dan `*.log` tidak masuk Git:
     ```gitignore
     node_modules/
     .env
     data/users.json
     *.log
     ```
   - Buat `.env.example` (boleh di-commit, hanya placeholder):
     ```dotenv
     PORT=4000
     API_KEY=GANTI_DENGAN_API_KEY_LOKAL
     TOKEN_SECRET=GANTI_DENGAN_SECRET_RANDOM_MINIMAL_32_KARAKTER
     TOKEN_TTL_SECONDS=3600
     BMKG_ADM4_CODE=72.71.08.1002
     BMKG_LOCATION_NAME=Tondo, Mantikulore, Kota Palu, Sulawesi Tengah
     ```
   - Salin `.env.example` menjadi `.env` dan isi nilai lokal yang kuat (`API_KEY` dan `TOKEN_SECRET` minimal 32 karakter). Jangan pernah menyalin isi `.env` ke README atau Git.

3. **Buat utilitas CLI `buat-user.js` di root proyek (sejajar `server-bookings.js`):**
   - File ini menerima `<username> <password> <admin|staff>`, menghasilkan `salt` 16 byte acak dengan `crypto.randomBytes(16).toString('hex')`, menghitung hash dengan `crypto.scryptSync(password, salt, 32).toString('hex')`, menolak username duplikat, dan menyimpan ke `data/users.json` tanpa mencetak password atau hash ke terminal.
   - Jalankan untuk membuat akun lokal:
     ```powershell
     node buat-user.js admin <PASSWORD_ADMIN_LOKAL> admin
     node buat-user.js staff <PASSWORD_STAFF_LOKAL> staff
     ```

4. **Perbarui `server-bookings.js` (dari hasil Tahap Orang 1):**
   - **Anchor `// ---------- IMPORTS DAN KONFIGURASI ----------`:** tambahkan `const fsSync = require('fs');`, `const crypto = require('crypto');`, `USERS_FILE`, `ENV_FILE`, `LOCKOUT_MAX_ATTEMPTS = 3`, `LOCKOUT_DURATION_MS = 60 * 1000`.
   - **Tambahkan `// ---------- PEMBACAAN ENVIRONMENT ----------`:** fungsi `muatEnvFallback()` yang membaca `.env` hanya jika variabel belum ada di `process.env` OS, lalu validasi wajib `API_KEY` dan `TOKEN_SECRET`.
   - **Anchor `// ---------- DATA STORAGE ----------`:** tambahkan `bacaUsers()`.
   - **Tambahkan `// ---------- CRYPTO DAN AUTENTIKASI ----------`:** fungsi `samaAman` (`crypto.timingSafeEqual`), `passwordCocok`, `keBase64Url`, `tandaTangan` (HMAC-SHA256), `buatToken`, `bacaToken`, `bacaPengguna`, `periksaLockout`, `catatKegagalanLogin`, `hapusKegagalanLogin`.
   - **Tambahkan `// ---------- API KEY DAN ROLE ----------`:** fungsi `periksaApiKey`, `wajibLogin`, `wajibRole`, `tanganiLogin` (`POST /login`), `tanganiMe` (`GET /me`).
   - **Anchor `// ---------- REST V1 ----------` dan `// ---------- REST V2 ----------`:** pasang `wajibRole(bacaPengguna(req), ['admin', 'staff'])` pada `POST` dan `PUT`, serta `wajibRole(bacaPengguna(req), ['admin'])` pada `DELETE`.
   - **Anchor `// ---------- MAIN ROUTER ----------`:** panggil `periksaApiKey(req)` di bagian atas `router` (setelah header `Sunset` untuk `/v1`), lalu daftarkan `/login` dan `/me`.

### Kode Utuh `buat-user.js` Hasil Akhir Tahap Orang 2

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

### Kode Utuh `server-bookings.js` Hasil Akhir Tahap Orang 2

```javascript
console.log('BookingAPI Project Based 2 - Kelompok 7 Rekayasa API');
console.log('Muhammad Fariid Faqih - F5512510007');
console.log('Muhamad Algifahri - F5512510008');
console.log('Selli Selvianti - F5512510023');
console.log('Fivian Dwi Intan - F5512510025');

// ---------- IMPORTS DAN KONFIGURASI ----------
const http = require('http');
const fs = require('fs/promises');
const fsSync = require('fs');
const path = require('path');
const crypto = require('crypto');

const DATA_FILE = path.join(__dirname, 'data', 'bookings.json');
const PACKAGES_FILE = path.join(__dirname, 'data', 'packages.json');
const USERS_FILE = path.join(__dirname, 'data', 'users.json');
const ENV_FILE = path.join(__dirname, '.env');

const V1_SUNSET = 'Wed, 30 Jun 2027 00:00:00 GMT';
const VALID_STATUSES = ['menunggu', 'dikonfirmasi', 'selesai', 'dibatalkan'];
const LOCKOUT_MAX_ATTEMPTS = 3;
const LOCKOUT_DURATION_MS = 60 * 1000;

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
    throw buatError(401, 'Format token tidak valid');
  }
  const [header, payload, ttd] = bagian;
  if (!samaAman(ttd, tandaTangan(`${header}.${payload}`))) {
    throw buatError(401, 'Tanda tangan token tidak cocok');
  }
  let isi;
  try {
    isi = JSON.parse(Buffer.from(payload, 'base64url').toString('utf8'));
  } catch {
    throw buatError(401, 'Payload token tidak valid');
  }
  if (typeof isi.exp !== 'number' || isi.exp < Math.floor(Date.now() / 1000)) {
    throw buatError(401, 'Token sudah kedaluwarsa, silakan login kembali');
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
    loginFailures.set(username, { count: nextCount, lockedUntil: Date.now() + LOCKOUT_DURATION_MS });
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
    throw buatError(401, 'Anda belum login. Kirim token melalui header Authorization');
  }
  return pengguna;
}

function wajibRole(pengguna, roleYangBoleh) {
  wajibLogin(pengguna);
  if (!roleYangBoleh.includes(pengguna.role)) {
    throw buatError(403, `Role ${pengguna.role} tidak berhak melakukan tindakan ini`);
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
    && typeof input.username === 'string' && input.username.trim() !== ''
    && typeof input.password === 'string' && input.password !== '';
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
  if (index === -1) throw buatError(404, `Booking dengan id ${id} tidak ditemukan`);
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
  if (index === -1) throw buatError(404, `Booking dengan id ${id} tidak ditemukan`);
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

// ---------- MAIN ROUTER ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  if (segmen[0] === 'v1') {
    res.setHeader('Sunset', V1_SUNSET);
  }

  periksaApiKey(req);

  if (segmen[0] === 'login' && segmen.length === 1) {
    return tanganiLogin(req, res);
  }
  if (segmen[0] === 'me' && segmen.length === 1) {
    return tanganiMe(req, res);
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

### Pengujian Tahap Orang 2, Commit, dan Push

1. Jalankan server dengan `--env-file=.env`:
   ```powershell
   node --env-file=.env server-bookings.js
   ```
2. Uji `GET /v2/bookings` tanpa `x-api-key` -> `401`.
3. Uji `POST /login` dengan password salah -> `401`; ulangi 3x pada akun uji -> percobaan ke-4 -> `429`.
4. Uji `POST /login` dengan `admin` dan `staff` -> `200` + `token`.
5. Uji `GET /me` dengan Bearer token -> `200` (tanpa `salt`/`passwordHash`).
6. Uji `POST` & `PUT` dengan token `staff` -> `201` / `200`; `DELETE` dengan token `staff` -> `403`; `DELETE` dengan token `admin` -> `204`.
7. Commit dan push (pastikan `.env` dan `data/users.json` **tidak** muncul di `git status`):
   ```powershell
   git status
   git add .gitignore .env.example buat-user.js server-bookings.js
   git commit -m "feat: implementasi keamanan API key, scrypt hash, token HMAC, role, dan lockout"
   git push -u origin feature/security
   ```
8. Buat Pull Request ke `main`, review, dan merge sebelum Orang 3 memulai.

---


## 10. Tahap Orang 3 — Integrasi Refnusa, BMKG, Cache/Fallback, dan GraphQL

- **Penanggung Jawab:** Orang 3
- **Branch:** `feature/integrasi-graphql`
- **Tujuan Tahap:** Memasang satu-satunya dependency eksternal `graphql@16`, meningkatkan integrasi **Refnusa** (timeout, validasi JSON, cache, fallback), mengintegrasikan **BMKG** (`https://api.bmkg.go.id/publik/prakiraan-cuaca?adm4=72.71.08.1002`, meratakan `data[].cuaca[][]`, mencocokkan `local_datetime`, mempertahankan timezone `Asia/Makassar`, status `out_of_range` untuk tanggal di luar ~3 hari, cache 30 menit, atribusi resmi), menggabungkan keduanya via `Promise.allSettled`, menambah `/v2/holidays` & `/v2/weather`, serta membangun `POST /graphql` pada server yang sama.
- **Prasyarat:** Branch `feature/security` sudah di-merge ke `main`.

### Langkah-langkah Pengerjaan Orang 3

1. **Tarik `main` terbaru, buat branch baru, dan pasang `graphql@16`:**
   ```powershell
   git clone https://github.com/farridfaqih-beep/project-based-2-kelompok-7-api.git
   cd project-based2-kelompok-7-api
   git switch main
   git pull origin main
   git switch -c feature/integrasi-graphql
   npm.cmd install graphql@16
   ```

2. **Pastikan `.env` memuat konfigurasi BMKG default:**
   ```dotenv
   BMKG_ADM4_CODE=72.71.08.1002
   BMKG_LOCATION_NAME=Tondo, Mantikulore, Kota Palu, Sulawesi Tengah
   ```

3. **Perbarui `server-bookings.js` (dari hasil Tahap Orang 2):**
   - **Anchor `// ---------- IMPORTS DAN KONFIGURASI ----------`:** tambahkan `const { buildSchema, graphql } = require('graphql');`, `BMKG_ATTRIBUTION`, `REFNUSA_ATTRIBUTION`, `REFNUSA_CACHE_TTL_MS`, `BMKG_CACHE_TTL_MS`.
   - **Anchor `// ---------- PEMBACAAN ENVIRONMENT ----------`:** tambahkan `BMKG_ADM4_CODE` dan `BMKG_LOCATION_NAME`.
   - **Anchor `// ---------- HTTP HELPERS ----------`:** perbarui `buatError(statusCode, pesan, extensions)` agar dapat membawa `extensions` untuk GraphQL (`UNAUTHENTICATED`/401, `FORBIDDEN`/403).
   - **Anchor `// ---------- REFNUSA ----------`:** ganti fungsi Refnusa sementara dengan `cekHariLibur(tanggal)` dan `ambilKalenderTahun(tahun)` yang memiliki cache in-memory, `AbortSignal.timeout(8000)`, pemeriksaan `response.ok` & struktur JSON, serta status `live`, `stale_cache`, dan `fallback`.
   - **Tambahkan `// ---------- BMKG ----------`:** fungsi `ratakanSlotBMKG`, `formatSlotCuaca`, `ambilDataBMKG(adm4)`, dan `ambilPrakiraanCuacaUntukTanggal(eventDate, adm4)` yang meratakan `data[].cuaca[][]`, mencocokkan `local_datetime`, mengembalikan `out_of_range` + `cuaca: null` bila tanggal acara di luar jendela ~3 hari BMKG, serta menyertakan atribusi `Sumber: BMKG (Badan Meteorologi, Klimatologi, dan Geofisika)`.
   - **Anchor `// ---------- BOOKING DAN PACKAGE ----------`:** tambahkan `ambilIntegrasiUntukTanggal(eventDate)` dengan `Promise.allSettled` sehingga kegagalan Refnusa atau BMKG tidak menggagalkan penyimpanan booking.
   - **Anchor `// ---------- REST V2 ----------`:** tambahkan route `/v2/holidays`, `/v2/holidays/:date`, dan `/v2/weather`.
   - **Tambahkan `// ---------- GRAPHQL SCHEMA ----------`, `// ---------- GRAPHQL RESOLVERS ----------`, dan `// ---------- GRAPHQL HANDLER ----------`:**
     - Query: `bookings(status, packageId)`, `booking(id)`, `packages`, `package(id)`, `holidays(year)`, `weather(adm4, date)`.
     - Relasi: `Booking.package` melalui `lengkapiBookingGraphQL`.
     - Mutation: `createBooking`, `updateBooking` (admin/staff), `deleteBooking` (admin saja) menggunakan validasi & logika bersama REST.
     - Auth error di GraphQL tetap HTTP `200` dengan `errors[0].extensions.code` dan `errors[0].extensions.httpStatus`.
   - **Anchor `// ---------- MAIN ROUTER ----------`:** daftarkan `if (segmen[0] === 'graphql' && segmen.length === 1) return tanganiGraphQL(req, res);`.

### Kode Utuh `server-bookings.js` Hasil Akhir Tahap Orang 3

```javascript
console.log('BookingAPI Project Based 2 - Kelompok 7 Rekayasa API');
console.log('Muhammad Fariid Faqih - F5512510007');
console.log('Muhamad Algifahri - F5512510008');
console.log('Selli Selvianti - F5512510023');
console.log('Fivian Dwi Intan - F5512510025');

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

const V1_SUNSET = 'Wed, 30 Jun 2027 00:00:00 GMT';
const VALID_STATUSES = ['menunggu', 'dikonfirmasi', 'selesai', 'dibatalkan'];
const BMKG_ATTRIBUTION = 'Sumber: BMKG (Badan Meteorologi, Klimatologi, dan Geofisika)';
const REFNUSA_ATTRIBUTION = 'Refnusa API (https://refnusa.dev/)';

const REFNUSA_CACHE_TTL_MS = 6 * 60 * 60 * 1000;
const BMKG_CACHE_TTL_MS = 30 * 60 * 1000;
const LOCKOUT_MAX_ATTEMPTS = 3;
const LOCKOUT_DURATION_MS = 60 * 1000;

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
  if (extensions) err.extensions = extensions;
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
  if (typeof tanggalStr !== 'string' || !/^\d{4}-\d{2}-\d{2}$/.test(tanggalStr)) return false;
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
  if (!pkg) return { error: `Package dengan id ${packageId} tidak ditemukan` };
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
    throw buatError(401, 'Format token tidak valid', { code: 'UNAUTHENTICATED', httpStatus: 401 });
  }
  const [header, payload, ttd] = bagian;
  if (!samaAman(ttd, tandaTangan(`${header}.${payload}`))) {
    throw buatError(401, 'Tanda tangan token tidak cocok', { code: 'UNAUTHENTICATED', httpStatus: 401 });
  }
  let isi;
  try {
    isi = JSON.parse(Buffer.from(payload, 'base64url').toString('utf8'));
  } catch {
    throw buatError(401, 'Payload token tidak valid', { code: 'UNAUTHENTICATED', httpStatus: 401 });
  }
  if (typeof isi.exp !== 'number' || isi.exp < Math.floor(Date.now() / 1000)) {
    throw buatError(401, 'Token sudah kedaluwarsa, silakan login kembali', { code: 'UNAUTHENTICATED', httpStatus: 401 });
  }
  return isi;
}

function bacaPengguna(req) {
  const nilai = req.headers['authorization'];
  if (!nilai || !nilai.startsWith('Bearer ')) return null;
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
    loginFailures.set(username, { count: nextCount, lockedUntil: Date.now() + LOCKOUT_DURATION_MS });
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
    && typeof input.username === 'string' && input.username.trim() !== ''
    && typeof input.password === 'string' && input.password !== '';
  if (!lengkap) return kirimError(res, 400, 'Body harus memuat username dan password');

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
    const response = await fetch(`https://refnusa.dev/v1/holidays/${encodeURIComponent(tanggal)}`, {
      signal: AbortSignal.timeout(8000)
    });
    if (!response.ok) throw new Error(`Refnusa HTTP ${response.status}`);
    const hasil = await response.json();
    if (!hasil || typeof hasil.is_holiday !== 'boolean') throw new Error('Format respons Refnusa tidak valid');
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
    if (cached) return { ...cached.value, status_data: 'stale_cache' };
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
    const response = await fetch(`https://refnusa.dev/v1/holidays?year=${encodeURIComponent(tahun)}`, {
      signal: AbortSignal.timeout(8000)
    });
    if (!response.ok) throw new Error(`Refnusa HTTP ${response.status}`);
    const hasil = await response.json();
    if (!hasil || !Array.isArray(hasil.holidays)) throw new Error('Format respons Refnusa tidak valid');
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
    if (cached) return { ...cached.value, status_data: 'stale_cache' };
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
          if (slot && typeof slot === 'object') slots.push(slot);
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
    if (!response.ok) throw new Error(`BMKG HTTP ${response.status}`);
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
        : { adm4: kode, label: BMKG_LOCATION_NAME, timezone: 'Asia/Makassar' },
      timezone: lokasi?.timezone || 'Asia/Makassar',
      slots: slots.map(formatSlotCuaca),
      sumber: BMKG_ATTRIBUTION
    };
    bmkgCache.set(kode, { value: nilai, fetchedAt: now });
    return { ...nilai, status_data: 'live' };
  } catch {
    if (cached) return { ...cached.value, status_data: 'stale_cache' };
    return {
      adm4: kode,
      lokasi: { adm4: kode, label: BMKG_LOCATION_NAME, timezone: 'Asia/Makassar' },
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
  if (index === -1) throw buatError(404, `Booking dengan id ${id} tidak ditemukan`);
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
  if (index === -1) throw buatError(404, `Booking dengan id ${id} tidak ditemukan`);
  data.splice(index, 1);
  await simpanData(data);
  return true;
}

// ---------- REST V1 ----------
async function tanganiRestV1(req, res, url, alamat) {
  if (alamat[0] === 'holidays' && alamat.length === 1) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }
    const tahun = Number(url.searchParams.get('year') || new Date().getFullYear());
    if (!Number.isInteger(tahun) || tahun < 2000 || tahun > 2100) {
      return kirimError(res, 400, 'Tahun kalender tidak valid');
    }
    return kirimJSON(res, 200, await ambilKalenderTahun(tahun));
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
      return kirimJSON(res, 200, await ambilKalenderTahun(tahun));
    }
    const dateParam = alamat[1];
    if (!isValidDateString(dateParam)) {
      return kirimError(res, 400, 'Tanggal harus menggunakan format YYYY-MM-DD yang valid');
    }
    return kirimJSON(res, 200, { date: dateParam, ...(await cekHariLibur(dateParam)) });
  }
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
      return kirimJSON(res, 200, await ambilPrakiraanCuacaUntukTanggal(date, adm4));
    }
    return kirimJSON(res, 200, await ambilDataBMKG(adm4));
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
  type Package { id: ID! name: String! }
  type HolidayInfo {
    hari_libur: Boolean nama_hari_libur: String jenis_hari_libur: String
    keterangan: String sumber: String status_data: String
  }
  type WeatherSlot {
    local_datetime: String utc_datetime: String temperature_c: Float
    humidity_pct: Float weather_desc: String weather_desc_en: String
    wind_speed_kmh: Float wind_direction: String
  }
  type WeatherLocation {
    adm4: String provinsi: String kotkab: String kecamatan: String desa: String timezone: String
  }
  type WeatherInfo {
    status_data: String! adm4: String timezone: String lokasi: WeatherLocation
    cuaca: WeatherSlot slots: [WeatherSlot] sumber: String keterangan: String
  }
  type HolidayEntry { date: String name: String type: String }
  type HolidayCalendar {
    year: Int! source: String! total: Int! status_data: String! holidays: [HolidayEntry]
  }
  type Booking {
    id: ID! customerName: String! eventDate: String! packageId: Int
    package: Package participantCount: Int! status: String!
    holidayInfo: HolidayInfo weatherInfo: WeatherInfo
  }
  input BookingInput {
    customerName: String! eventDate: String! packageId: Int! participantCount: Int! status: String!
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
  if (context.authError) throw context.authError;
  return wajibRole(context.pengguna, roles);
}

const resolver = {
  bookings: async (args) => {
    const [data, packages] = await Promise.all([bacaData(), bacaPackages()]);
    let hasil = data.map((b) => lengkapiBookingGraphQL(b, packages));
    if (args.status) hasil = hasil.filter((b) => b.status === args.status);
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
      throw buatError(404, `Booking dengan id ${args.id} tidak ditemukan`, { code: 'NOT_FOUND', httpStatus: 404 });
    }
    return lengkapiBookingGraphQL(item, packages);
  },
  packages: async () => bacaPackages(),
  package: async (args) => {
    const id = Number(args.id);
    const packages = await bacaPackages();
    const pkg = packages.find((p) => p.id === id);
    if (!pkg) {
      throw buatError(404, `Package dengan id ${args.id} tidak ditemukan`, { code: 'NOT_FOUND', httpStatus: 404 });
    }
    return pkg;
  },
  holidays: async (args) => ambilKalenderTahun(args.year || new Date().getFullYear()),
  weather: async (args) => {
    const adm4 = args.adm4 || BMKG_ADM4_CODE;
    if (args.date) {
      if (!isValidDateString(args.date)) {
        throw buatError(400, 'Format date harus YYYY-MM-DD', { code: 'BAD_USER_INPUT', httpStatus: 400 });
      }
      return ambilPrakiraanCuacaUntukTanggal(args.date, adm4);
    }
    return ambilDataBMKG(adm4);
  },
  createBooking: async (args, context) => {
    periksaAuthGraphQL(context, ['admin', 'staff']);
    const packages = await bacaPackages();
    const { error, data: dataValid } = validasiV2(args.input, packages);
    if (error) throw buatError(400, error, { code: 'BAD_USER_INPUT', httpStatus: 400 });
    const { record, packages: pkgs } = await buatBookingBersama(dataValid);
    return lengkapiBookingGraphQL(record, pkgs);
  },
  updateBooking: async (args, context) => {
    periksaAuthGraphQL(context, ['admin', 'staff']);
    const id = Number(args.id);
    if (!Number.isInteger(id) || id < 1) {
      throw buatError(400, 'ID harus berupa bilangan bulat positif', { code: 'BAD_USER_INPUT', httpStatus: 400 });
    }
    const packages = await bacaPackages();
    const { error, data: dataValid } = validasiV2(args.input, packages);
    if (error) throw buatError(400, error, { code: 'BAD_USER_INPUT', httpStatus: 400 });
    const { record, packages: pkgs } = await ubahBookingBersama(id, dataValid);
    return lengkapiBookingGraphQL(record, pkgs);
  },
  deleteBooking: async (args, context) => {
    periksaAuthGraphQL(context, ['admin']);
    const id = Number(args.id);
    if (!Number.isInteger(id) || id < 1) {
      throw buatError(400, 'ID harus berupa bilangan bulat positif', { code: 'BAD_USER_INPUT', httpStatus: 400 });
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

// ---------- MAIN ROUTER ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  if (segmen[0] === 'v1') {
    res.setHeader('Sunset', V1_SUNSET);
  }

  periksaApiKey(req);

  if (segmen[0] === 'login' && segmen.length === 1) return tanganiLogin(req, res);
  if (segmen[0] === 'me' && segmen.length === 1) return tanganiMe(req, res);
  if (segmen[0] === 'graphql' && segmen.length === 1) return tanganiGraphQL(req, res);

  const versi = segmen[0];
  if (versi !== 'v1' && versi !== 'v2') {
    return kirimError(res, 404, 'Endpoint tidak ditemukan. Gunakan awalan /v1 atau /v2');
  }

  const alamat = segmen.slice(1);
  if (versi === 'v1') return tanganiRestV1(req, res, url, alamat);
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

### Pengujian Tahap Orang 3, Commit, dan Push

1. Jalankan server: `node --env-file=.env server-bookings.js`.
2. Uji `GET /v2/holidays?year=2026` -> pastikan `status_data` bernilai `live` / `stale_cache` / `fallback`.
3. Uji `GET /v2/weather?adm4=72.71.08.1002` -> pastikan `timezone: "Asia/Makassar"`, `slots` rata, dan ada atribusi `Sumber: BMKG (Badan Meteorologi, Klimatologi, dan Geofisika)`.
4. Uji `GET /v2/weather?adm4=72.71.08.1002&date=2026-12-25` -> pastikan `status_data: "out_of_range"` dan `cuaca: null` (tidak memalsukan cuaca hari ini).
5. Uji `POST /graphql`:
   - Query `bookings(packageId: 2) { id customerName package { id name } }` -> `200` tanpa `errors`.
   - Mutation `createBooking` tanpa token -> `200` dengan `errors[0].extensions.httpStatus === 401`.
   - Mutation `deleteBooking` dengan token `staff` -> `200` dengan `errors[0].extensions.httpStatus === 403`.
6. Commit dan push:
   ```powershell
   git status
   git add package.json package-lock.json server-bookings.js
   git commit -m "feat: integrasi Refnusa, BMKG, cache/fallback, dan endpoint GraphQL"
   git push -u origin feature/integrasi-graphql
   ```
7. Buat Pull Request ke `main`, review, dan merge sebelum Orang 4 memulai.

---


## 11. Tahap Orang 4 — Client Console, OpenAPI di Root, dan Postman Collection

- **Penanggung Jawab:** Orang 4
- **Branch:** `feature/client-dokumentasi`
- **Tujuan Tahap:** Memperbarui `client-bookings.js` agar mendukung `x-api-key`, login (token di memori), `/v2` & `/v1`, menu Package, Refnusa, BMKG, dan GraphQL; membuat `openapi.yaml` (OpenAPI 3.0.3) di **root proyek**; menyajikan `GET /openapi.yaml` pada `server-bookings.js` tanpa API key; memperbarui `scripts` di `package.json`; serta membuat Postman Collection v2.1 dan Environment lokal dengan 23 test case.
- **Prasyarat:** Branch `feature/integrasi-graphql` sudah di-merge ke `main`.

### Langkah-langkah Pengerjaan Orang 4

1. **Tarik `main` terbaru dan buat branch baru:**
   ```powershell
   git clone https://github.com/farridfaqih-beep/project-based-2-kelompok-7-api.git
   cd project-based2-kelompok-7-api
   git switch main
   git pull origin main
   git switch -c feature/client-dokumentasi
   ```

2. **Tambahkan endpoint `GET /openapi.yaml` di `server-bookings.js`:**
   - **Anchor `const ENV_FILE = path.join(__dirname, '.env');`:** tambahkan di bawahnya:
     ```javascript
     const OPENAPI_FILE = path.join(__dirname, 'openapi.yaml');
     ```
   - **Anchor `// ---------- MAIN ROUTER ----------`:** tambahkan tepat di atasnya:
     ```javascript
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
     ```
   - **Di dalam `router(req, res)`:** tepat di atas `periksaApiKey(req);`, tambahkan pengecualian khusus dokumentasi:
     ```javascript
     if (segmen[0] === 'openapi.yaml' && segmen.length === 1) {
       return tanganiOpenAPI(req, res);
     }
     ```

3. **Buat `openapi.yaml` di root proyek (OpenAPI 3.0.3):**
   - Dokumentasikan `/openapi.yaml` (`security: []`), `/login`, `/me`, seluruh `/v2/*` (`bookings`, `bookings/summary`, `bookings/{id}`, `packages`, `packages/{id}`, `holidays`, `holidays/{date}`, `weather`), dan seluruh `/v1/*` (`deprecated: true` + header `Sunset`).
   - Pastikan nilai string yang mengandung titik dua (`:`) seperti `"Sumber: BMKG (Badan Meteorologi, Klimatologi, dan Geofisika)"` dan `"Wed, 30 Jun 2027 00:00:00 GMT"` diapit tanda kutip agar valid di Swagger Editor.

4. **Perbarui `package.json` (`scripts`):**
   ```json
   "scripts": {
     "start": "node --env-file=.env server-bookings.js",
     "dev": "node --watch --env-file=.env server-bookings.js",
     "client": "node --env-file=.env client-bookings.js",
     "user:create": "node buat-user.js",
     "check": "node --check server-bookings.js && node --check client-bookings.js && node --check buat-user.js"
   }
   ```

5. **Buat Postman Collection v3 Local View & Environment v3 YAML lokal:**
   - `postman/collections/BookingAPI Project Based 2/` berisi folder, `.resources/definition.yaml`, serta file `.request.yaml` untuk seluruh skenario uji (positif & negatif), lengkap dengan script `afterResponse` (`pm.test(...)` dan `pm.collectionVariables.set(...)`) untuk menyimpan `token_admin`, `token_staff`, `created_booking_id`, dan `graphql_booking_id` secara otomatis.
   - `postman/environments/local.environment.yaml` (`name: BookingAPI PBL2 Local`) hanya berisi placeholder kosong (`""`) untuk secret (`api_key`, `api_key_postman`, `admin_password`, `staff_password`, `token_admin`, `token_staff`) agar aman di-commit ke Git.

6. **Perbarui `client-bookings.js` secara menyeluruh.**

### Kode Utuh `client-bookings.js` Hasil Akhir Tahap Orang 4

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

### Commit dan Push Tahap Orang 4

```powershell
git status
git add client-bookings.js server-bookings.js openapi.yaml package.json "postman/collections/BookingAPI Project Based 2" postman/environments/local.environment.yaml
git commit -m "feat: perbarui client console, OpenAPI 3.0.3, dan Postman Collection PBL2"
git push -u origin feature/client-dokumentasi
```

---

## 12. Integrasi Akhir Seluruh Pekerjaan

1. Gabungkan PR `feature/client-dokumentasi` ke `main`.
2. Seluruh anggota menarik kondisi terbaru:
   ```powershell
   git switch main
   git pull origin main
   ```
3. Pastikan file berikut **ada secara lokal** (tidak di-commit):
   - `.env` (berisi `API_KEY`, `TOKEN_SECRET`, `BMKG_ADM4_CODE=72.71.08.1002`, dll.)
   - `data/users.json` (dibuat dengan `node buat-user.js ...`)

---

## 13. Cara Menjalankan Server dan Client

1. **Periksa sintaks seluruh file JS:**
   ```powershell
   npm.cmd run check
   ```
2. **Jalankan server (Terminal 1):**
   ```powershell
   npm.cmd start
   # atau mode auto-reload:
   npm.cmd run dev
   ```
3. **Jalankan client console (Terminal 2):**
   ```powershell
   npm.cmd run client
   ```

---

## 14. Cara Menguji REST, GraphQL, Keamanan, dan Public API

- **Tanpa API key:** `GET http://localhost:4000/v2/bookings` -> `401`
- **REST v1 + Sunset:** `GET http://localhost:4000/v1/bookings` (header `x-api-key`) -> `200`, field snake_case, header `Sunset: Wed, 30 Jun 2027 00:00:00 GMT`
- **REST v2 + Relasi:** `GET http://localhost:4000/v2/bookings` -> `200`, field camelCase + objek `package`
- **Login & Lockout:** `POST http://localhost:4000/login` -> `200` + `token`; gagal 3x pada username yang sama -> percobaan ke-4 `429` selama 60 detik
- **Role:** `staff` dapat `POST` (`201` + `Location`) dan `PUT` (`200`), ditolak `403` saat `DELETE`; `admin` dapat `DELETE` (`204` tanpa body)
- **Refnusa:** `GET http://localhost:4000/v2/holidays?year=2026`
- **BMKG:** `GET http://localhost:4000/v2/weather?adm4=72.71.08.1002` (atribusi BMKG, `Asia/Makassar`) dan `?date=2026-12-25` (`out_of_range`, `cuaca: null`)
- **GraphQL:** `POST http://localhost:4000/graphql` dengan query `bookings(packageId: 2) { id customerName package { id name } }` dan mutation `createBooking` / `deleteBooking`

---

## 15. Cara Membuka OpenAPI di Swagger Editor

1. Pastikan server berjalan atau buka file `openapi.yaml` di root proyek.
2. Buka https://editor.swagger.io/ di browser.
3. Salin seluruh isi `openapi.yaml` (atau akses `http://localhost:4000/openapi.yaml`) lalu tempel ke panel kiri Swagger Editor.
4. Pastikan panel kanan tampil tanpa error, tombol **Authorize** menampilkan `ApiKeyAuth` dan `BearerAuth`, dan operasi `/v1/*` ditandai *deprecated*.

---

## 16. Cara Menjalankan Postman Collection Runner Berulang Kali (Postman v12 Local Mode)

1. Buka **Postman Desktop (v12+)** dalam **Local Mode / Local View**, lalu buka folder proyek ini sebagai workspace lokal. Postman akan otomatis membaca:
   - Collection v3 YAML di `postman/collections/BookingAPI Project Based 2/`
   - Environment v3 YAML di `postman/environments/local.environment.yaml` (**BookingAPI PBL2 Local**)
   *(Tidak perlu melakukan import file Collection JSON.)*
2. Pilih environment **BookingAPI PBL2 Local**, lalu isi nilai **Current Value** (lokal, jangan di-commit) pada variable berikut agar cocok dengan `.env`, `data/api-keys.json`, dan `data/users.json` lokal Anda:
   - `api_key` -> key untuk `BookingAPI Client Console` (sama dengan `API_KEY` di `.env` / `data/api-keys.json`)
   - `api_key_postman` -> key untuk `BookingAPI Postman` pada `data/api-keys.json`
   - `admin_password` -> password akun `admin` yang dibuat via `buat-user.js`
   - `staff_password` -> password akun `staff` yang dibuat via `buat-user.js`
3. Pastikan server berjalan (`npm.cmd start`), lalu klik kanan collection **BookingAPI Project Based 2** -> **Run** (Collection Runner).
4. Pastikan urutan seluruh request (`01` hingga `23`) tetap berurutan, lalu klik **Run BookingAPI Project Based 2**.
5. Collection ini aman dijalankan berulang kali karena data uji yang dibuat pada test case `07` dan `19a` otomatis dihapus kembali pada `10` dan `19b`, dan skenario lockout `23` memakai username uji terpisah (`uji_lockout_pbl2`).

---

## 17. Cara Membuat Tag Rilis Final

Setelah seluruh branch ter-merge ke `main` dan seluruh pengujian lolos:

```powershell
git switch main
git pull origin main
git tag v2.2.0
git push origin main
git push origin v2.2.0
```

---

## 18. Persiapan Demo 15 Menit

1. **Menit 0–2:** Latar proyek (BookingAPI Palu & Sulteng) dan perbandingan PBL 1 vs PBL 2.
2. **Menit 2–4:** Dokumentasi `openapi.yaml` di Swagger Editor + `GET /openapi.yaml`.
3. **Menit 4–7:** Keamanan (tanpa API key `401`, login `admin` & `staff`, `/me`, `staff` `DELETE` -> `403`, `admin` `DELETE` -> `204`, lockout `429`).
4. **Menit 7–10:** REST `/v2` vs `/v1` (`Sunset`), relasi `Package`, Refnusa & BMKG (`Asia/Makassar`, `out_of_range`, atribusi).
5. **Menit 10–12:** GraphQL query ber-argumen + relasi `package` + mutation + error `extensions`.
6. **Menit 12–14:** Postman Collection Runner (23 skenario) dan Client Console.
7. **Menit 14–15:** Repository GitHub (4 branch, commit per anggota, tag `v2.2.0`, bebas `.env` & `users.json`).

---

## 19. Persiapan Tanya Jawab dan Wawancara Individu

- **Orang 1:** Jelaskan struktur relasi `Package`–`Booking`, write queue + atomic rename pada JSON, breaking change `/v1` -> `/v2`, dan header `Sunset` + `Allow`.
- **Orang 2:** Jelaskan perbedaan autentikasi (`401`) dan otorisasi (`403`), cara kerja `scryptSync` + `salt` pada `buat-user.js`, struktur token HMAC-SHA256, dan mekanisme lockout `429`.
- **Orang 3:** Jelaskan mengapa BMKG diratakan (`data[].cuaca[][]`) dan dicocokkan via `local_datetime`, alasan status `out_of_range` untuk tanggal jauh, `Promise.allSettled` agar booking tidak gagal, serta bagaimana GraphQL berbagi logika dengan REST.
- **Orang 4:** Jelaskan cara `client-bookings.js` menyimpan token di memori, struktur `openapi.yaml` (security scheme gabungan), serta cara test script Postman menyimpan variable dan menjaga Collection Runner tetap idempotent.

---

## 20. Checklist Sembilan Persyaratan Wajib & Keamanan Distribusi

- [x] **1. REST & Relasi:** `Booking` + `Package`, CRUD lengkap, `405` + `Allow`, `201` + `Location`, `204` tanpa body, JSON persisten & aman.
- [x] **2. GraphQL:** `POST /graphql` pada server sama, query ber-argumen, relasi `Package`, mutation + auth `extensions`.
- [x] **3. Integrasi Public API:** Refnusa + BMKG (tanpa Open-Meteo), cache, timeout, fallback, `out_of_range`, `Promise.allSettled`, atribusi BMKG.
- [x] **4. Keamanan:** `x-api-key`, `buat-user.js` (`scryptSync` + `salt`), `POST /login` + lockout `429`, token HMAC, `GET /me`, role `admin` & `staff`.
- [x] **5. Versioning:** `/v1` (snake_case + `Sunset`) & `/v2` (camelCase breaking change) berjalan berdampingan.
- [x] **6. Git & GitHub:** 4 branch berurutan, commit atas nama masing-masing anggota, `.env` & `data/users.json` di-ignore, tag `v2.2.0`.
- [x] **7. Dokumentasi OpenAPI:** `openapi.yaml` di root (OpenAPI 3.0.3), `/v1` *deprecated*, `GET /openapi.yaml` (`text/yaml`).
- [x] **8. Pengujian Postman:** Postman Collection v3 Local View (YAML) + Environment YAML lokal, repeatable di Collection Runner.
- [x] **9. Client Console:** `client-bookings.js` mendukung API key, login, token in-memory, `/v2` & `/v1`, Package, Refnusa, BMKG, GraphQL.

> **Catatan Keamanan Distribusi (ZIP & Git):**
> Jika proyek dikemas menjadi file ZIP untuk pengumpulan atau dibagikan, **JANGAN** menyertakan `.env`, `data/users.json`, dan folder `node_modules/`. Penerima cukup menyalin `.env.example` menjadi `.env`, menjalankan `npm.cmd install`, dan membuat akun lokal menggunakan `node buat-user.js ...`.

---

## 21. Troubleshooting

1. **`npm` diblokir ExecutionPolicy di PowerShell:** Gunakan `npm.cmd` (misalnya `npm.cmd install graphql@16` atau `npm.cmd run check`).
2. **`API_KEY dan TOKEN_SECRET wajib diatur`:** Pastikan file `.env` sudah dibuat dari `.env.example` dan server dijalankan dengan `node --env-file=.env server-bookings.js`.
3. **`401 Username atau password salah` di Postman:** Pastikan `api_key`, `admin_password`, dan `staff_password` pada **Current Value** di Postman Environment sudah diisi sesuai `.env` dan akun yang dibuat lewat `buat-user.js`.
4. **BMKG mengembalikan `out_of_range`:** Wajar jika tanggal acara berada di luar jendela ~3 hari ke depan dari hari ini. Sistem sengaja tidak memalsukan cuaca hari ini untuk tanggal jauh.
5. **Swagger Editor menampilkan error YAML:** Pastikan seluruh string yang mengandung `:` (seperti header `Sunset` atau atribusi BMKG) diapit tanda kutip di `openapi.yaml`.

---

## 22. Panduan Lanjutan — Registry `data/api-keys.json` dan Pemilihan Versi REST V1/V2 di Client Console

Bagian ini melengkapi modul pengerjaan untuk fitur **registry API key JSON** (mengikuti Praktikum 5) dan **pemilihan versi REST API V1 (Legacy) / V2 (Current)** pada `client-bookings.js`.

### 22.1 Cara Kerja & Pembuatan `data/api-keys.json`

1. **Template Aman (`data/api-keys.example.json`):**
   File ini boleh masuk Git dan hanya berisi placeholder:
   ```json
   [
     {
       "client": "BookingAPI Client Console",
       "key": "GANTI_DENGAN_API_KEY_CLIENT_CONSOLE"
     },
     {
       "client": "BookingAPI Postman",
       "key": "GANTI_DENGAN_API_KEY_POSTMAN"
     }
   ]
   ```

2. **Menghasilkan API Key Acak dengan `crypto`:**
   Gunakan perintah satu baris Node.js untuk membuat key acak 64 karakter hex:
   ```powershell
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```
   Jalankan dua kali: satu untuk **BookingAPI Client Console** (simpan juga ke `API_KEY` di `.env`) dan satu untuk **BookingAPI Postman** (simpan ke `API_KEY_POSTMAN` di `.env` atau langsung ke `data/api-keys.json`).

3. **Inisialisasi Otomatis oleh Server:**
   Saat `server-bookings.js` dijalankan (`npm.cmd start`), fungsi `inisialisasiApiKeys()` akan:
   - Memastikan folder `data/` tersedia.
   - Jika `data/api-keys.json` belum ada, server membuatnya otomatis dengan `BookingAPI Client Console` (mengambil `API_KEY` dari `.env` atau `crypto.randomBytes(32).toString('hex')`) dan `BookingAPI Postman` (mengambil `API_KEY_POSTMAN` dari `.env` atau `crypto.randomBytes(32).toString('hex')`).
   - Jika `data/api-keys.json` sudah ada, server **tidak menimpa** key lama saat restart, tetapi memvalidasi bahwa format JSON valid dan tidak ada key duplikat. Jika file rusak, server menolak request dan tidak pernah meloloskan akses secara default.

4. **Mendaftarkan Aplikasi Client Baru Tanpa Mengubah Kode Server:**
   Buka `data/api-keys.json` secara lokal, lalu tambahkan objek baru `{ "client": "Nama Aplikasi Baru", "key": "<HASIL_RANDOM_BYTES>" }` ke dalam array JSON.

5. **Menjaga `data/api-keys.json` Tidak Masuk GitHub:**
   Pastikan [.gitignore](.gitignore) memuat:
   ```gitignore
   node_modules/
   .env
   data/users.json
   data/api-keys.json
   *.log
   ```
   Jangan pernah menuliskan key aktif di `README.md`, `data/api-keys.example.json`, atau `postman/environments/local.environment.yaml`.

### 22.2 Mengirim & Menguji API Key (`x-api-key`), Token, dan Role

1. **Mengirim API Key:** Setiap request REST maupun GraphQL (kecuali `GET /openapi.yaml`) wajib menyertakan header:
   ```http
   x-api-key: <API_KEY_TERDAFTAR_DI_DATA_API_KEYS_JSON>
   ```
2. **Menguji API Key Salah / Kosong vs Benar:**
   - Kirim `GET /v2/bookings` tanpa header `x-api-key` -> server menjawab `401 Unauthorized`.
   - Kirim `GET /v2/bookings` dengan `x-api-key: salah` -> server menjawab `401 Unauthorized`.
   - Kirim `GET /v2/bookings` dengan key **Client Console** atau key **Postman** dari `data/api-keys.json` -> server menjawab `200 OK` dan terminal server mencatat `aplikasi: BookingAPI Client Console` atau `aplikasi: BookingAPI Postman`.
3. **Menguji Token dan Role:**
   - Login via `POST /login` (wajib bawa `x-api-key`) dengan akun `admin` atau `staff` dari `data/users.json`.
   - Salin token ke header `Authorization: Bearer <token>`.
   - `staff` dapat `POST` (`201`) dan `PUT` (`200`), tetapi ditolak `403 Forbidden` saat `DELETE`.
   - `admin` dapat `DELETE` (`204 No Content`).

### 22.3 Cara Memilih Versi REST API V1 / V2 pada `client-bookings.js`

1. Jalankan client console:
   ```powershell
   npm.cmd run client
   ```
2. Secara default, client menggunakan **V2 - Current** (`versiRestAktif = 'v2'`).
3. Pilih menu **`1. Pilih versi REST API`**:
   - Pilih **`1. V1 - Legacy`** untuk mengarahkan operasi REST ke prefix `/v1` (`GET/POST/PUT/DELETE /v1/bookings`, `/v1/bookings/summary`, `/v1/holidays`). Client akan menampilkan peringatan *deprecated* dan header `Sunset: Wed, 30 Jun 2027 00:00:00 GMT` baik saat memilih versi maupun pada setiap response dari server V1.
   - Pilih **`2. V2 - Current`** untuk kembali ke prefix `/v2`.
4. **Perubahan versi tidak menghapus sesi login (`sessionToken`)** di memori client.
5. **Perbedaan Format Data & Operasi:**
   - **V1 (Legacy):** memakai field snake_case (`nama_pelanggan`, `tanggal_booking`, `paket`, `jumlah_orang`, `status`). Operasi yang hanya tersedia di V2 (seperti `6. Daftar paket acara` dan `8. Prakiraan cuaca BMKG`) tidak akan dikirim ke V1 dan menampilkan pesan:
     `Operasi ini tidak tersedia pada REST API V1. Silakan ganti versi API ke V2 - Current.`
   - **V2 (Current):** memakai field camelCase (`customerName`, `eventDate`, `packageId`, `participantCount`, `status`) serta mendukung relasi `package` dan prakiraan cuaca BMKG.
