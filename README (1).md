<div align="center">

# ⚡ Zamzzx Zyx Tools

**Satu halaman web, 37 tools siap pakai.**
Downloader, generator, stalker, AI, bot stiker WhatsApp, komik, sampai jadwal sholat. Semuanya dalam satu file HTML tanpa build, tanpa framework.

![HTML5](https://img.shields.io/badge/HTML5-single%20file-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Tools](https://img.shields.io/badge/tools-37-d9603b)
![Bahasa](https://img.shields.io/badge/bahasa-Indonesia-red)
![API](https://img.shields.io/badge/API-api.nexadev.my.id-1d1b18)

</div>

---

## 📖 Daftar Isi

- [Tentang](#-tentang)
- [Fitur Utama](#-fitur-utama)
- [Daftar Tools](#-daftar-tools)
- [Bot Stiker WhatsApp](#-bot-stiker-whatsapp)
- [Cara Menjalankan](#-cara-menjalankan)
- [Deploy](#-deploy)
- [Konfigurasi](#%EF%B8%8F-konfigurasi)
- [Struktur Kode](#-struktur-kode)
- [Menambah Tool Baru](#-menambah-tool-baru)
- [Navigasi & URL](#-navigasi--url)
- [Kompatibilitas](#-kompatibilitas)
- [Kontak Developer](#-kontak-developer)

---

## 🧭 Tentang

**Zamzzx Zyx Tools** adalah web kumpulan tools serba guna yang dibuat oleh **Zamzzx Zyx**. Seluruh tampilan, logika, ikon, dan gaya ada di satu file `zamzzx-zyx-tools.html`, jadi bisa langsung dibuka di browser atau di-hosting di mana saja tanpa proses build.

Semua tools mengambil data dari **[api.nexadev.my.id](https://api.nexadev.my.id)**, sedangkan unggahan file memakai **clooud.my.id**.

---

## ✨ Fitur Utama

| Fitur | Keterangan |
|---|---|
| 🧩 **37 tools** | Terbagi dalam 9 kategori: Downloader, Generator, Stalker, Tools, AI, Bot, Islami, Komik |
| 🔎 **Pencarian tools** | Kolom "Cari tools..." untuk menemukan tool dengan cepat |
| 🌗 **Tema terang & gelap** | Bisa diganti lewat tombol matahari; pilihan tersimpan di browser (`localStorage`) |
| 🔗 **Routing hash** | Setiap tool punya URL sendiri (`#/tiktok`, `#/sholat`, dst) sehingga bisa dibagikan dan dibookmark |
| ✏️ **Ikon animasi** | Ikon SVG bawaan dengan efek "gambar garis", tanpa library ikon eksternal |
| 🟢 **Status API** | Indikator *API aktif / API offline* yang mengecek server secara otomatis |
| 📋 **Tombol Tempel** | Tempel link dari clipboard dengan satu ketukan |
| 📤 **Upload file** | Tools yang butuh gambar bisa langsung unggah dari perangkat |
| 🤖 **Bot stiker WA** | Kirim stiker teks/media dan MP3 ke saluran WhatsApp langsung dari web |
| 📚 **Pembaca komik** | Cari dan baca komik dari komiku di dalam web |
| 📱 **Responsif** | Nyaman dipakai di HP maupun desktop |
| 📣 **Popup saluran WA** | Ajakan bergabung ke saluran WhatsApp Zamzzx Zyx, bisa ditutup dengan "Nanti saja" |

---

## 🧰 Daftar Tools

### ⬇️ Downloader (8)
| Tool | Fungsi |
|---|---|
| TikTok | Unduh video/audio TikTok tanpa watermark |
| Instagram | Unduh reels, foto, dan video Instagram |
| CapCut | Unduh video template CapCut |
| Pinterest | Unduh gambar/video Pinterest |
| Spotify | Unduh lagu dari link Spotify |
| Apple Music | Unduh lagu dari link Apple Music |
| SoundCloud | Unduh audio SoundCloud |
| MediaFire | Ambil link unduhan langsung MediaFire |

### 🎨 Generator (12)
| Tool | Fungsi |
|---|---|
| QC WhatsApp | Buat gambar bubble chat WhatsApp palsu (mode terang/gelap) |
| IQC / IQC Dark | Quote chat gaya iPhone |
| TTQC | Quote chat gaya TikTok |
| Instagram Story | Gambar story Instagram |
| Fake Call | Tampilan panggilan masuk palsu |
| Fake FF Solo / Duo | Kartu profil Free Fire palsu |
| Nokia | Teks dengan gaya layar Nokia jadul |
| WMP 1 / WMP 2 | Template meme gaya Windows Media Player |
| To QR | Ubah teks atau link menjadi kode QR |

### 🕵️ Stalker (3)
| Tool | Fungsi |
|---|---|
| Stalker FF | Info akun Free Fire: rank, aset, klan, pet, credit score, Booyah Pass |
| Stalker Instagram | Info profil Instagram |
| Stalker Roblox | Info akun Roblox |

### 🛠️ Tools (7)
| Tool | Fungsi |
|---|---|
| Remove Background | Hapus latar belakang gambar |
| Wink HD | Tingkatkan kualitas foto |
| PNG to JPG | Konversi format gambar |
| Auto Trace | Ubah gambar menjadi vektor |
| AM Preset | Ambil preset Alight Motion dari link TikTok |
| NGL | Kirim pesan anonim NGL |
| Uploader | Unggah file dan dapatkan link langsung |

### 🤖 AI (1)
| Tool | Fungsi |
|---|---|
| ChatGPT Pro | Tanya jawab dengan AI |

### 💬 Bot (2)
| Tool | Fungsi |
|---|---|
| Bot Stiker WA | Buat dan kirim stiker ke WhatsApp |
| MP3 ke Saluran | Kirim audio MP3 ke saluran WhatsApp |

### 🕌 Islami (2)
| Tool | Fungsi |
|---|---|
| Jadwal Sholat | Jadwal sholat harian |
| Quran Audio | Dengarkan murottal per surat (1–114) dengan teks Arab |

### 📚 Komik (1)
| Tool | Fungsi |
|---|---|
| komiku | Cari, buka, dan baca komik langsung di web |

---

## 💬 Bot Stiker WhatsApp

Fitur bot memakai nomor WhatsApp kamu sendiri sebagai **session**.

**1. Tautkan nomor**
1. Masukkan nomor dalam format internasional tanpa `+` (awalan `0` otomatis diubah ke `62`).
2. Web akan menampilkan **kode pairing**.
3. Di HP, buka WhatsApp → **⋮ / Setelan → Perangkat tertaut → Tautkan perangkat → Tautkan dengan nomor telepon saja**.
4. Masukkan kode tersebut.

**2. Pilih mode**

| Mode | Isi |
|---|---|
| **Teks** | Stiker dari teks: Brat, Brat HD, Brat Video, Brat Video 1, Drake Meme |
| **Media** | Stiker dari gambar atau video (video otomatis dipotong dan dikompres) |
| **Saluran** | Kirim MP3 ke saluran WhatsApp (nomor harus admin saluran) |

Stiker dikirim ke chat WhatsApp nomor itu sendiri. Semua kiriman tercatat di bagian **Riwayat kirim**.

**Batas bawaan**

| Pengaturan | Nilai |
|---|---|
| Ukuran file maksimum | 20 MB |
| Ukuran audio untuk saluran | 15 MB |
| Durasi stiker video | 0,5 – 10 detik |
| Target kompres video | 1,5 MB |

---

## 🚀 Cara Menjalankan

Tidak perlu instalasi apa pun.

```bash
# Cara 1: buka langsung
# Klik dua kali zamzzx-zyx-tools.html

# Cara 2: server lokal (disarankan, agar clipboard & fetch berjalan normal)
npx serve .
# atau
python3 -m http.server 8080
```

Lalu buka `http://localhost:8080/zamzzx-zyx-tools.html`.

> 💡 Ganti nama file menjadi `index.html` supaya bisa dibuka langsung dari root domain.

---

## 🌐 Deploy

Karena hanya satu file statis, web ini bisa di-deploy ke hosting statis mana pun.

**Vercel**
```bash
mv zamzzx-zyx-tools.html index.html
npx vercel --prod
```

**GitHub Pages**
1. Unggah `index.html` ke repository.
2. Buka **Settings → Pages**, pilih branch `main` dan folder `/root`.

**Netlify / Cloudflare Pages**
Seret folder berisi `index.html` ke dashboard, selesai.

---

## ⚙️ Konfigurasi

Semua alamat server ada di bagian atas `<script>`:

```js
const API = 'https://api.nexadev.my.id',   // server semua tools
      UP  = 'https://clooud.my.id/uploder/', // server unggah file
      DOCS = API;                            // link tombol "API" di header
```

Endpoint dan batas bot ada di objek `BOT`:

```js
const BOT = {
  pair:    '/bot/pair',          // minta kode pairing
  status:  '/bot/status',        // cek status koneksi
  send:    '/bot/sticker/send',  // kirim stiker
  make:    '/bot/sticker',       // buat stiker .webp
  channel: '/bot/tochannel',     // kirim MP3 ke saluran
  maxMB: 20, audioMB: 15, maxSec: 10, minSec: 0.5, shrinkMB: 1.5,
  types: [['brat','Brat'], ['brathd','Brat HD'], ...]
};
```

**Warna tema** diatur lewat variabel CSS di `:root` (terang) dan `:root.d` (gelap):

```css
:root   { --bg:#f3efe6; --fg:#1d1b18; --ac:#d9603b; ... }
:root.d { --bg:#151412; --fg:#f1ece2; --ac:#e0693f; ... }
```

---

## 🗂️ Struktur Kode

```
zamzzx-zyx-tools.html
├── <head>
│   ├── Meta, judul, Google Fonts (Instrument Sans, JetBrains Mono, Amiri)
│   └── <style>            → variabel tema, layout, animasi, komponen
├── <body>
│   ├── Header             → logo, status API, tombol API & tema
│   ├── #view              → tempat halaman home / tool dirender
│   ├── Kartu developer    → tombol GitHub, WhatsApp, Saluran WA, Telegram, TikTok
│   ├── Popup saluran WA
│   └── Toast notifikasi
└── <script>
    ├── Konfigurasi API & uploader
    ├── ICN                → kumpulan ikon SVG + fungsi ic()
    ├── Status API         → ping()
    ├── Parser respons     → objek P (tiktok, quran, gpt, dll)
    ├── Daftar tools       → array T
    ├── Komik, Sholat, Uploader, Bot (BOT)
    ├── Router             → route() berbasis location.hash
    └── Tema               → setTheme() + localStorage
```

---

## ➕ Menambah Tool Baru

Cukup tambahkan satu objek ke array `T`:

```js
{
  id: 'contoh',                 // dipakai di URL → #/contoh
  c: 'Tools',                   // kategori
  n: 'Nama Tool',               // nama yang tampil
  i: 'sparkles',                // nama ikon di objek ICN
  p: '/api/endpoint',           // path di server API
  kind: 'json',                 // 'json' | 'img' | tipe khusus
  parse: P.namaParser,          // pengolah respons (khusus kind 'json')
  f: [                          // field input
    { k: 'url', l: 'Link', t: LK, ph: 'https://...' }
  ]
}
```

- `kind:'img'` → respons ditampilkan langsung sebagai gambar.
- `kind:'json'` → respons diolah oleh fungsi di objek `P`.
- Kalau ikon belum ada, tambahkan path SVG-nya ke objek `ICN`.

---

## 🔗 Navigasi & URL

| URL | Halaman |
|---|---|
| `#/` | Beranda (daftar semua tools) |
| `#/tiktok` | Downloader TikTok |
| `#/sholat` | Jadwal sholat |
| `#/quran` | Quran audio |
| `#/komik/home/1` | Beranda komik |
| `#/<id-tool>` | Tool apa pun sesuai `id` di array `T` |

---

## 📱 Kompatibilitas

- Chrome, Edge, Firefox, Safari versi terbaru
- Android (Chrome / WebView) dan iOS Safari
- Bisa dibungkus menjadi APK lewat WebView

---

## 👤 Kontak Developer

<div align="center">

**Zamzzx Zyx** — Developer & pemilik web

[![GitHub](https://img.shields.io/badge/GitHub-zamzzxzyx-181717?logo=github)](https://github.com/zamzzxzyx)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Chat-25D366?logo=whatsapp&logoColor=white)](https://wa.me/6285809466395)
[![Saluran WA](https://img.shields.io/badge/Saluran-WhatsApp-25D366?logo=whatsapp&logoColor=white)](https://whatsapp.com/channel/0029VbDXyc3I7Be8R0nG8U2n)
[![Telegram](https://img.shields.io/badge/Telegram-ZamzzxAM-26A5E4?logo=telegram&logoColor=white)](https://t.me/ZamzzxAM)
[![TikTok](https://img.shields.io/badge/TikTok-zamzzx23-000000?logo=tiktok&logoColor=white)](https://tiktok.com/@zamzzx23)

Gabung saluran WhatsApp untuk info fitur baru, maintenance, dan tips.

</div>

---

## ⚠️ Catatan

- Semua data diambil dari API pihak ketiga; jika status menunjukkan **API offline**, tunggu server kembali aktif.
- Gunakan tools downloader dan stalker dengan bijak dan hormati hak cipta serta privasi orang lain.
- Fitur generator "fake" dibuat untuk hiburan, bukan untuk menipu.

<div align="center">

© Zamzzx Zyx

</div>
