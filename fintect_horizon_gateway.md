# Jurnal Belajar KILAS_CYBERLAB: FinTech Horizon Gateway

* **Tanggal:** 29 November 2026
* **Lingkungan:** Kali Linux (`gobuster v3.8.2`, `curl`)
* **Target:** `[http://192.168.0.100:8002](http://192.168.0.100:8002)` (Werkzeug / Python)
* **Flag Ditemukan:** `KILAS{ffuf_d1r3ct0ry_fuzz_g4t3w4y_7c3a91e5}`
* **Topik / Relevansi:** Web Reconnaissance, Sensitive File Exposure, Broken Access Control / Header Bypass.

---

## 1. Ringkasan Alur Serangan (High-Level Flow)

Secara sederhana, skenario tantangan ini mengikuti pola **3 tahap klasik**:

1. **Reconnaissance (Pengintaian Direktori/File):** Mencari file konfigurasi atau *backup* yang lupa dihapus dari server web menggunakan `gobuster`.
2. **Information Disclosure (Kebocoran Informasi):** Membaca isi file yang ditemukan untuk mendapatkan nama *endpoint* tersembunyi dan *secret header* internal.
3. **Authorization Bypass via Custom Header:** Mengakses *endpoint* rahasia menggunakan `curl` sambil menyisipkan HTTP header yang diminta agar server mengembalikan flag.

---

## 2. Catatan Langkah Demi Langkah & Analisis Teknis

### Langkah 1: Enumeration File Cadangan dengan `gobuster`

**Perintah yang dijalankan:**

```bash
gobuster dir -u http://192.168.0.100:8002 -w /usr/share/wordlists/dirb/common.txt -x .bak,.json

```

**Ulasan tiap argumen:**

* `gobuster dir`: Menjalankan mode *directory/file brute-forcing*. Tool ini akan mencoba menebak nama path berdasarkan *wordlist* satu per satu.
* `-u [http://192.168.0.100:8002](http://192.168.0.100:8002)`: Menentukan URL target beserta port non-standar (`8002`). Di soal LKS atau lab lokal, aplikasi web sering berjalan di port selain `80` atau `443`.
* `-w /usr/share/wordlists/dirb/common.txt`: Menentukan *wordlist* berisi daftar kata umum (`admin`, `backup`, `config`, `api`, dll.). Total ada `13839` percobaan (karena kombinasi kata di *wordlist* dan ekstensi yang diberikan).
* `-x .bak,.json`: Meminta Gobuster menambahkan ekstensi `.bak` dan `.json` ke setiap kata di *wordlist*. Ini sangat krusial karena developer sering meninggalkan file cadangan (`config.bak`) atau file konfigurasi/API (`backup.json`) di *web root*.

**Hasil temuan:**

* `backup.json` (`Status: 200`, `Size: 352`)
* `config.bak` (`Status: 200`, `Size: 352`)

> **Catatan Pemula:** Status `200` berarti file benar-benar ada dan bisa diakses publik. Ukuran (`Size: 352`) yang sama persis menandakan kedua file kemungkinan berisi data yang identik atau salinan satu sama lain.

---

### Langkah 2: Membaca Isi File & Menggali Petunjuk

Dari isi file yang ditemukan, didapat data JSON berikut:

```json
{
  "author": "devops-team@fintech-horizon.internal",
  "endpoints": {
    "internal_reserve_vault": "/api/v2/internal/vault",
    "public_status": "/api/v1/status"
  },
  "environment": "production-fintech-node",
  "internal_routing": {
    "access_token": "fintech-dev-access-2026",
    "required_header": "X-Internal-Secret"
  },
  "notes": "TODO: Migrasikan secret header sebelum rilis publik Q3"
}

```

**Kenapa ini berbahaya di dunia nyata (dan jadi celah di CTF)?**

1. **Sensitive Data Exposure:** File `.bak` dan `.json` tidak seharusnya bisa diakses langsung lewat browser/HTTP.
2. **Hardcoded Secret / Token:** Nilai `fintech-dev-access-2026` ditulis langsung di file konfigurasi dan dibocorkan ke publik, padahal dipakai untuk validasi akses internal.
3. **Security Misconfiguration / Broken Access Control:** Server mempercayai *custom header* `X-Internal-Secret` yang dikirim oleh klien tanpa mekanisme autentikasi yang lebih kuat.

Saat `/api/v2/internal/vault` dibuka langsung tanpa header khusus, server menolak dengan pesan:

```json
{"message":"Akses Ditolak: Diperlukan header 'X-Internal-Secret: fintech-dev-access-2026' yang sah.","status":"error"}

```

Pesan error ini memperjelas bahwa *endpoint* tersebut memang ada dan hanya mengecek keberadaan serta nilai header `X-Internal-Secret`.

---

### Langkah 3: Mengirim Custom Header dengan `curl`

**Perintah yang dijalankan:**

```bash
curl -i -H "X-Internal-Secret: fintech-dev-access-2026" http://192.168.0.100:8002/api/v2/internal/vault

```

**Ulasan tiap argumen:**

* `curl`: Tool CLI untuk mengirim dan menerima data lewat protokol jaringan seperti HTTP/HTTPS. Sangat ringan, cepat, dan wajib dikuasai untuk pengujian API/web.
* `-i` (`--include`): Menampilkan **response header** HTTP (`HTTP/1.1 200 OK`, `Server: Werkzeug/3.1.9 Python/3.14.7`, `Content-Type`, dll.) di bagian atas sebelum *body* respons. Berguna untuk melihat informasi server atau jika flag diselipkan di header respons.
* `-H "X-Internal-Secret: fintech-dev-access-2026"`: Menyisipkan *custom HTTP header* ke dalam permintaan yang dikirim ke server.

**Hasil respons:**
Server membalas dengan `HTTP/1.1 200 OK` dan JSON berisi flag:

```json
{
  "authorized_by": "FinTech Security Architecture Team",
  "security_token": "KILAS{ffuf_d1r3ct0ry_fuzz_g4t3w4y_7c3a91e5}",
  "status": "authorized",
  "total_liquidity_usd": 1250000000.0,
  "vault_ledger": "Horizon Bank Sovereign Reserve #001"
}

```

---

## 3. Teknik & Command Serupa untuk Kasus Lain di CTF

Kalau nanti ketemu soal yang polanya mirip—misalnya ada *endpoint* terkunci, file tersembunyi, atau API yang butuh parameter/header khusus—kamu bisa pakai variasi teknik berikut:

### A. Memperluas Ekstensi & Filter Saat Fuzzing

Jangan cuma terpaku pada `.bak` dan `.json`. Pada kasus lain, file penting bisa berformat `.php`, `.zip`, `.tar.gz`, `.env`, `.sql`, `.old`, atau `.txt`.

```bash
gobuster dir -u http://192.168.0.100:8002 \
  -w /usr/share/wordlists/dirb/common.txt \
  -x .php,.txt,.zip,.bak,.env,.old \
  -t 30 \
  --exclude-length 0

```

* `-t 30`: Menaikkan jumlah *threads* agar *scan* lebih cepat (sesuaikan agar server target tidak *down* atau *rate-limited*).
* `--exclude-length 0`: Menyembunyikan respons kosong berukuran `0` byte jika server sering mengembalikan `200 OK` tapi halamannya kosong.

### B. Mengecek File Tersembunyi Tanpa Ekstensi (Seperti `.git` atau `.env`)

Kadang file sensitif diawali titik (`.`), misalnya `.env` (sering menyimpan API key/secret) atau `.git/HEAD` (bisa di-*dump* untuk melihat *source code* dan riwayat commit).

```bash
curl -i http://192.168.0.100:8002/.env
curl -i http://192.168.0.100:8002/.git/HEAD

```

### C. Mengirim Beberapa Header Sekaligus atau Menguji Bypass Header

Pada soal yang lebih menantang, server bisa meminta lebih dari satu header (misalnya header API key + header role), atau mengecek header IP/asal request.

```bash
# Mengirim lebih dari satu header
curl -i \
  -H "X-Internal-Secret: fintech-dev-access-2026" \
  -H "X-Role: admin" \
  http://192.168.0.100:8002/api/v2/internal/vault

```

Jika suatu saat aplikasi mengecek asal IP internal, penguji keamanan kadang menguji header seperti `X-Forwarded-For: 127.0.0.1` atau `X-Real-IP: 127.0.0.1` (tergantung konfigurasi aplikasi/proxy).

### D. Mengirim Request `POST`, JSON Body, atau Cookie

Tidak semua *endpoint* menerima metode `GET`. Jika `GET` mengembalikan `405 Method Not Allowed` atau meminta data input, gunakan `-X POST` dan `-d` (data).

```bash
# Mengirim request POST dengan payload JSON
curl -i -X POST \
  -H "Content-Type: application/json" \
  -H "X-Internal-Secret: fintech-dev-access-2026" \
  -d '{"action":"unlock","code":"1234"}' \
  http://192.168.0.100:8002/api/v2/internal/vault

```

```bash
# Mengirim cookie session (misalnya hasil login sebelumnya)
curl -i -b "session=nilai_cookie_kamu" http://192.168.0.100:8002/api/v2/internal/vault

```

### E. Merapikan Output JSON di Terminal dengan `jq` atau Python

Respons API sering kali berbentuk JSON satu baris yang rapat. Kamu bisa merapikannya langsung di terminal agar mudah dibaca:

```bash
curl -s -H "X-Internal-Secret: fintech-dev-access-2026" \
  http://192.168.0.100:8002/api/v2/internal/vault | jq .

```

*(Atau pakai bawaan Python jika `jq` belum terpasang: `... | python3 -m json.tool`)*

---

## 4. Refleksi & Lesson Learned untuk Latihan 

* **Jangan berhenti di halaman utama:** Tampilan web yang terlihat polos atau hanya menampilkan pesan error bukan berarti tidak ada file/rute tersembunyi. Selalu lakukan *enumeration* terstruktur.
* **Baca setiap respons dengan teliti:** File `config.bak` dan `backup.json` terlihat sederhana, tetapi memuat struktur *endpoint*, nama header, dan nilai rahasia yang menjadi kunci utama.
* **Pahami konsepnya, bukan cuma hafal perintahnya:** `gobuster` dipakai untuk menemukan *path*, sedangkan `curl` dipakai untuk berinteraksi langsung dengan HTTP request/response (header, method, body, status code). Memahami cara kerja HTTP akan sangat membantu saat naik ke level soal yang lebih kompleks.