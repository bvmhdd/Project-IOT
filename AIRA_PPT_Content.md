# 📊 Konten PPT — AIRA: AI Research Assistant
### Pocket AI Assistant berbasis ESP32 DevKit (CP2102) + XiaoZhi Gateway
> **Copy-paste siap pakai** untuk Canva / Google Slides / PowerPoint

---

## 🎯 PETUNJUK PENGGUNAAN
- Setiap **[SLIDE X]** = satu halaman slide
- Teks dalam `**kotak tebal**` = judul/heading utama di slide
- Teks biasa = isi konten / bullet point
- `[CATATAN DESAINER]` = saran visual untuk desainer slide (tidak perlu dimunculkan di slide)

---

---

## [SLIDE 1] — JUDUL

```
[CATATAN DESAINER]
Layout: Tengah, fullscreen background
Background: Gelap (hitam/navy tua) dengan aksen glow biru/cyan
Gunakan animasi fade-in atau glitch text untuk judul utama
Tambahkan visual: gambar device AIRA (project box smoked-transparan), waveform suara, atau ilustrasi AI
```

**Judul Utama:**
# AIRA
## Artificial Intelligence Research Assistant

**Sub-judul:**
> *Pocket AI Voice Assistant berbasis ESP32 DevKit (CP2102) & XiaoZhi AI Gateway*

**Label:**
Proyek Akhir Semester — Mata Kuliah Internet of Things
Semester 5 | 2026

---

---

## [SLIDE 2] — DESKRIPSI MASALAH

```
[CATATAN DESAINER]
Layout: Dua kolom atau card-based
Gunakan ikon masalah (❌ atau ⚠️) di setiap poin
Warna aksen: merah/oranye untuk masalah
```

**Judul Slide:**
## 🔍 Latar Belakang Masalah

**Narasi Pembuka:**
Di era digital saat ini, akses terhadap asisten AI yang cerdas dan responsif semakin diminati, namun sebagian besar solusi yang tersedia memiliki keterbatasan signifikan.

**Poin Masalah:**

❌ **Ketergantungan Layar (Screen-Dependent)**
Hampir semua AI assistant (Siri, Google Assistant) mensyaratkan smartphone atau perangkat besar — tidak praktis saat tangan sedang sibuk atau tidak ada akses ke layar.

❌ **Harga yang Tidak Terjangkau Mahasiswa**
Perangkat AI komersial (smart speaker, earbuds AI) dibanderol mulai Rp 500.000 hingga jutaan rupiah — jauh dari jangkauan kantong mahasiswa.

❌ **Minim Sensor Lingkungan**
Asisten AI konvensional tidak dilengkapi sensor kontekstual (suhu, kelembaban, sentuh) yang bisa membuat interaksi lebih "sadar situasi" (*context-aware*).

❌ **Kurangnya Personalisasi Lokal**
Kebanyakan asisten AI tidak dirancang untuk Bahasa Indonesia secara native, menghasilkan respons yang kaku dan tidak natural.

**Kesimpulan Masalah:**
> *Dibutuhkan sebuah asisten AI suara yang portable, terjangkau (≤ Rp 250.000), context-aware, dan berbahasa Indonesia secara natural.*

---

---

## [SLIDE 3] — DESKRIPSI IDE SOLUSI

```
[CATATAN DESAINER]
Layout: Center dengan visual device di tengah, poin solusi melingkar di sekitarnya
Warna aksen: hijau/cyan untuk solusi
Gunakan ikon positif (✅ atau 💡)
```

**Judul Slide:**
## 💡 Solusi: AIRA — Pocket AI Voice Assistant

**Deskripsi Singkat:**
AIRA adalah sebuah asisten AI suara genggam (pocket-sized) yang dibangun di atas mikrokontroler **ESP32 DevKit (USB-UART SILABS CP2102)** yang terhubung ke layanan AI cloud **XiaoZhi Gateway** dengan model bahasa **DeepSeek V4**.

**Inovasi Utama vs Referensi DIY:**

| Aspek | Referensi (HuyVector) | AIRA (Proyek Ini) |
|---|---|---|
| Board / MCU | ESP32-C3 | ✅ **ESP32 DevKit (CP2102)** — memanfaatkan board mahasiswa, hemat biaya & banyak GPIO |
| Sensor Lingkungan | ❌ Tidak ada | ✨ **DHT22** — AIRA tahu suhu & kelembaban ruangan real-time |
| Interaksi | Push-to-Talk tombol fisik | ✨ **Touch sensor TTP223** (*Tap-to-Talk*) — responsif & tanpa tombol mekanis |
| Feedback Visual | OLED basic | ✨ **OLED + RGB LED** — wajah AIRA, info suhu & indikator emosi warna |
| Model AI | Xiaozhi Lite (default) | ✨ **DeepSeek V4** (lebih ekspresif & cerdas) |
| Bahasa | Campuran (tidak dikonfigurasi) | ✨ **100% Bahasa Indonesia** — persona native & empatik |
| Form Factor | Kawat kuningan terbuka | ✨ **Project box smoked-transparan** — rapi, modern & aman dibawa |

**Tagline AIRA:**
> *"Teman bicara yang cerdas, muat di genggaman kamu."*

---

---

## [SLIDE 4] — TUJUAN

```
[CATATAN DESAINER]
Layout: Numbered list dengan ikon berbeda tiap poin
Background bisa dibuat lebih terang dari slide sebelumnya
```

**Judul Slide:**
## 🎯 Tujuan Proyek

**Tujuan Umum:**
Merancang dan mengimplementasikan prototipe asisten AI suara berbentuk pocket device yang terjangkau, fungsional, dan context-aware berbasis platform IoT.

**Tujuan Khusus:**

**1. 🔧 Hardware**
Membangun prototipe fisik kompak menggunakan ESP32 DevKit (CP2102) yang mengintegrasikan modul audio I2S (INMP441 + MAX98357A), sensor suhu-kelembaban DHT22, display OLED 0.96", sensor sentuh TTP223, dan LED RGB dalam satu project box smoked-transparan.

**2. 🌐 Konektivitas AI**
Menghubungkan perangkat ke XiaoZhi AI Gateway (profil *classic ESP32*) melalui protokol WebSocket via Wi-Fi, dengan model bahasa DeepSeek V4 sebagai otak percakapan berbahasa Indonesia.

**3. 🧠 Context-Awareness**
Mengintegrasikan data sensor real-time (suhu & kelembaban dari DHT22) ke dalam konteks percakapan AI, sehingga AIRA dapat merespons pertanyaan kontekstual seperti *"Seberapa panas ruangan ini?"*

**4. 🎨 Personalisasi**
Mengkonfigurasi persona AI "AIRA" dengan karakter khas — suara Indonesia natural, respons empatik, dan visual feedback LED RGB sesuai kondisi.

**5. 📋 Dokumentasi**
Mendokumentasikan seluruh proses desain, perancangan BOM, arsitektur, dan alur kerja sistem sebagai referensi pembelajaran IoT.

---

---

## [SLIDE 5] — MANFAAT

```
[CATATAN DESAINER]
Layout: Grid 2x2 card atau icon-centric
Gunakan ikon yang berbeda untuk setiap manfaat
Buat dengan warna yang warm & approachable
```

**Judul Slide:**
## 🌟 Manfaat Proyek

**Kelompok Manfaat:**

### 🎓 Manfaat Akademis
- Menjadi wadah implementasi nyata konsep IoT: mikrokontroler, sensor, cloud connectivity, dan embedded audio processing
- Melatih kemampuan system integration lintas hardware dan software
- Referensi proyek open-source bagi mahasiswa IoT lainnya

### 💰 Manfaat Ekonomis
- Memanfaatkan board ESP32 yang sudah dimiliki — total belanja komponen tambahan hanya **~Rp 178.000 – 231.500** (batas maks Rp 250.000)
- Biaya operasional AI sangat rendah (< Rp 200/hari untuk pemakaian normal mahasiswa)
- Komponen modular dapat digunakan ulang untuk proyek IoT lain

### 🧑‍💻 Manfaat Teknologi
- Menghadirkan AI conversational berbahasa Indonesia ke perangkat embedded terjangkau
- Membuktikan bahwa edge device ESP32 klasik dapat menjadi antarmuka AI yang bermakna melalui strategi *Tap-to-Talk*
- Mengeksplorasi integrasi protokol MCP (Model Context Protocol) di perangkat IoT

### 🌍 Manfaat Sosial
- Memperkenalkan aksesibilitas AI kepada pengguna yang tidak memiliki smartphone canggih
- Potensi pengembangan menjadi alat bantu belajar atau teman bagi lansia/disabilitas
- Mendorong ekosistem maker lokal Indonesia dalam bidang AI hardware

---

---

## [SLIDE 6] — DIAGRAM SISTEM

```
[CATATAN DESAINER]
Layout: Diagram blok horizontal/vertikal
Gunakan warna berbeda untuk setiap layer (Hardware / Network / Cloud / User)
Buat dengan shape/box yang terkoneksi dengan panah
Recommended: buat di Canva menggunakan template diagram
```

**Judul Slide:**
## 🏗️ Arsitektur Sistem AIRA

**Diagram Blok (reproduksi sebagai teks untuk referensi):**

```
┌─────────────────────────────────────────────────────────────┐
│                     LAYER PENGGUNA                          │
│        👤 Pengguna menyentuh TTP223 & berbicara ke AIRA     │
└───────────────────────┬─────────────────────────────────────┘
                        │ Suara / Sentuhan
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                   LAYER HARDWARE (Edge)                     │
│                                                             │
│  [INMP441 Mic]──▶ [ESP32 DevKit CP2102] ◀──[TTP223 Touch]   │
│  [DHT22 Sensor]─▶         │                                 │
│                           │                                 │
│                    ┌──────▼──────┐                          │
│                    │  Firmware   │                          │
│                    │   XiaoZhi   │                          │
│                    │ (ESP32 Mode)│                          │
│                    └──────┬──────┘                          │
│                           │                                 │
│          [OLED Display] ◀─┼─▶ [LED RGB]                     │
│          [MAX98357A]    ◀─┘                                 │
│          [Speaker 2W]                                       │
└───────────────────────┬─────────────────────────────────────┘
                        │ Wi-Fi WebSocket
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                  LAYER JARINGAN & CLOUD                     │
│                                                             │
│  Internet ──▶ XiaoZhi Gateway (xiaozhi.me)                  │
│                   │                                         │
│        ┌──────────┼──────────┐                              │
│        ▼          ▼          ▼                              │
│     [STT/ASR] [DeepSeek V4] [TTS Engine]                   │
│    Suara→Teks  Proses LLM   Teks→Suara                      │
│        │          │          │                              │
│        └──────────┴──────────┘                              │
│                   │                                         │
│          Respons Audio + Text                               │
│                   ▼                                         │
│       Dikirim balik ke ESP32 DevKit (CP2102)                │
└─────────────────────────────────────────────────────────────┘
```

**Keterangan Layer:**
- 🟦 **Hardware Layer** — ESP32 DevKit (CP2102) & semua sensor/aktuator (edge device)
- 🟨 **Network Layer** — Wi-Fi 2.4GHz, protokol WebSocket
- 🟩 **Cloud Layer** — XiaoZhi Gateway: ASR → LLM → TTS pipeline

---

---

## [SLIDE 7] — ALUR KERJA SISTEM

```
[CATATAN DESAINER]
Layout: Flowchart vertikal atau horizontal dengan ikon di tiap node
Gunakan warna berbeda untuk setiap fase alur
Tambahkan angka urutan di setiap langkah
```

**Judul Slide:**
## ⚙️ Alur Kerja Sistem AIRA

**Flowchart Alur (Step-by-Step):**

```
START
  │
  ▼
[1] 🔌 AIRA Dinyalakan
    ├─ Koneksi Wi-Fi (auto-reconnect)
    ├─ Registrasi ke XiaoZhi Gateway
    └─ OLED tampil "AIRA Ready..." + LED putih solid
  │
  ▼
[2] ⏳ MODE IDLE — Menunggu Interaksi
    ├─ Sensor DHT22 membaca suhu & kelembaban ruangan berkala
    └─ OLED tampilkan jam / suhu ruangan / wajah idle AIRA

  ┌─ Pengguna menyentuh sensor TTP223 (Tap-to-Talk)
  │  *(solusi hemat memori tanpa PSRAM pada ESP32 Classic)*
  │
  ▼
[3] 🎙️ MODE LISTENING — Merekam Suara
    ├─ INMP441 mikrofon I2S aktif merekam
    ├─ LED berkedip biru (mendengarkan)
    ├─ OLED tampil animasi waveform / mendengarkan
    └─ Audio distream ke XiaoZhi Gateway via WebSocket

  │
  ▼
[4] ☁️ CLOUD PROCESSING
    ├─ XiaoZhi Gateway: Audio → STT (Speech-to-Text)
    ├─ Teks + data konteks sensor dikirim ke DeepSeek V4 LLM
    ├─ LLM memproses + menghasilkan respons natural
    └─ Respons → TTS (Text-to-Speech) → Audio

  │
  ▼
[5] 🔊 MODE RESPONDING — AIRA Menjawab
    ├─ Audio respons diterima & diputar via MAX98357A + Speaker
    ├─ OLED tampil animasi "berbicara" / emoji emosi
    ├─ LED RGB menyesuaikan suasana respons:
    │     😊 Positif → LED hijau hangat
    │     🤔 Berpikir → LED kuning
    │     ⚡ Siap  → LED putih solid
    └─ Jika ditanya kondisi ruangan → data suhu/kelembaban DHT22 disisipkan

  │
  ▼
[6] 🔄 Kembali ke MODE IDLE
    └─ Siap untuk sentuhan interaksi berikutnya

REPEAT
```

**Contoh Skenario Interaksi:**

> 👆 *Pengguna menyentuh pad TTP223 lalu berkata:*  
> 👤 *"AIRA, berapa suhu ruangan sekarang?"*
> 
> AIRA: *"Suhu ruangan saat ini 27.3 derajat Celsius dengan kelembaban 68 persen. Lumayan panas ya, mungkin kamu perlu minum air dulu."* 🌡️

---

---

## [SLIDE 8] — TABEL KOMPONEN & ESTIMASI HARGA

```
[CATATAN DESAINER]
Layout: Tabel bersih dengan header warna gelap (navy/hitam)
Gunakan zebra stripes (baris berganti warna)
Tampilkan breakdown budget di bawah tabel dengan highlight cyan/hijau
Tambahkan badge "🎓 Budget Mahasiswa — Maks Rp 250.000" di sudut kanan atas
```

**Judul Slide:**
## 🛒 Komponen & Estimasi Anggaran

**Sub-judul:**
*Semua komponen tersedia di Tokopedia / Shopee Indonesia | Budget Maks: Rp 250.000*

---

### 📦 Tabel Bill of Materials (BOM) — Versi Final (ESP32 DevKit CP2102)

| No | Komponen | Fungsi | Est. Harga (IDR) | Link Pembelian |
|:---:|---|---|:---:|:---:|
| 1 | **ESP32 DevKit (SILABS CP2102)** | Otak utama (Classic ESP32 Wi-Fi/BLE) — **sudah dimiliki mahasiswa** | **Rp 0** *(milik pribadi, pasar ~Rp 55rb)* | [Tokopedia](https://www.tokopedia.com/search?q=ESP32+DevKit+CP2102) |
| 2 | **INMP441** | Mikrofon digital I2S MEMS — menangkap suara pengguna dengan jernih | Rp 30.000 – 38.000 | [Tokopedia](https://www.tokopedia.com/search?q=INMP441) |
| 3 | **MAX98357A** | Amplifier audio I2S 3W Class-D — menggerakkan speaker mini | Rp 45.000 – 52.000 | [Tokopedia](https://www.tokopedia.com/search?q=MAX98357A) |
| 4 | **Speaker Mini 2W 8Ω** | Output suara respons AI — ukuran kecil, suara jelas | Rp 8.000 – 12.000 | [Tokopedia](https://www.tokopedia.com/search?q=speaker+mini+8+ohm+2W) |
| 5 | **OLED 0.96" SSD1306 (I2C)** | Layar tampil wajah/emosi AIRA, suhu, dan status percakapan | Rp 28.000 – 35.000 | [Tokopedia](https://www.tokopedia.com/search?q=OLED+0.96+SSD1306+I2C) |
| 6 | **DHT22 / AM2302** | Sensor suhu & kelembaban — AIRA bisa jawab *"Seberapa panas ruangan ini?"* | Rp 23.000 – 28.000 | [Tokopedia](https://www.tokopedia.com/search?q=sensor+DHT22) |
| 7 | **TTP223** | Sensor sentuh kapasitif — pemicu *Tap-to-Talk* tanpa tombol fisik | Rp 1.500 – 3.000 | [Tokopedia](https://www.tokopedia.com/search?q=TTP223+touch+sensor) |
| 8 | **LED RGB (Common Cathode)** | Visual feedback emosi: 🔵 mendengar · 🟢 menjawab · ⚪ idle | Rp 1.000 – 2.500 | [Tokopedia](https://www.tokopedia.com/search?q=LED+RGB+5mm+common+cathode) |
| 9 | **Baterai LiPo 3.7V 500mAh** | Daya portabel — ±2 jam pemakaian aktif, cukup untuk demo | Rp 22.000 – 30.000 | [Tokopedia](https://www.tokopedia.com/search?q=baterai+lipo+3.7V+500mAh) |
| 10 | **TP4056 Type-C + Proteksi** | Pengisian daya baterai Li-ion via USB-C | Rp 3.000 – 5.000 | [Tokopedia](https://www.tokopedia.com/search?q=TP4056+type+C+proteksi) |
| 11 | **Mini Slide Switch** | Tombol daya ON/OFF | Rp 1.500 – 3.000 | [Tokopedia](https://www.tokopedia.com/search?q=mini+slide+switch) |
| 12 | **Project Box Plastik (10×6×3.5 cm)** | Casing smoked/transparan ukuran lega untuk ESP32 DevKit + baterai | Rp 10.000 – 15.000 | [Tokopedia](https://www.tokopedia.com/search?q=project+box+plastik+transparan) |
| 13 | **Kabel Jumper + Pin Header** | Koneksi antar komponen | Rp 5.000 – 8.000 | [Tokopedia](https://www.tokopedia.com/search?q=kabel+jumper+female+male) |

---

### 💰 Rincian Estimasi Total Anggaran

| Kategori | Komponen | Estimasi |
|---|---|:---:|
| 🧠 **Otak (Sudah Ada)** | ESP32 DevKit SILABS CP2102 | Rp 0 *(milik pribadi)* |
| 🔊 **Modul Audio** | INMP441 + MAX98357A + Speaker 2W | Rp 83.000 – 102.000 |
| 🖥️ **Display** | OLED 0.96" SSD1306 | Rp 28.000 – 35.000 |
| 🌡️ **Sensor Context** | DHT22 | Rp 23.000 – 28.000 |
| 👆 **Interaksi & Visual** | TTP223 + LED RGB | Rp 2.500 – 5.500 |
| 🔋 **Power** | Baterai LiPo 500mAh + TP4056 + Switch | Rp 26.500 – 38.000 |
| 📦 **Casing & Kabel** | Project Box 10×6×3.5cm + Jumper | Rp 15.000 – 23.000 |
| | | |
| **💵 TOTAL BELANJA BARU** | *(tanpa beli ESP32 lagi)* | **Rp 178.000 – 231.500 ✅** |
| **🎯 Target Realistis Belanja** | *(beli di 1–2 toko promo/bundle)* | **~Rp 180.000 – 200.000 ✅** |
| **📊 Total Nilai Aset** | *(jika dihitung harga pasar ESP32 ~Rp 55rb)* | *~Rp 233.000 – 286.500* |
| **🔝 Batas Maksimum** | | **Rp 250.000 ✅** |

---

### 📊 Perbandingan Evolusi Budget

| Versi | Komponen Utama | Total Belanja | Status |
|---|---|:---:|:---:|
| **V1 — Awal** | S3 + OLED + DHT22 + BH1750 + 3D Print + LiPo 1000mAh | ~Rp 341.000 | ❌ Melebihi budget |
| **V2 — Dipangkas** | C3 + tanpa OLED + tanpa DHT22 + Project Box | ~Rp 165.000 | ⚠️ Fitur terlalu minim |
| **V3 — S3 SuperMini** | S3 + OLED + DHT22 + TTP223 + RGB + Project Box | ~Rp 232.000–248.000 | ✅ Pas batas 250rb |
| **V4 — Final (Board Sendiri) ✅** | **ESP32 DevKit CP2102 (dimiliki) + OLED + DHT22 + TTP223 + RGB + Box** | **~Rp 180.000–200.000** | ✅ **Paling hemat & lengkap!** |

---

> ✅ **Keunggulan menggunakan ESP32 DevKit CP2102 milik sendiri:** Menghemat Rp 55.000–65.000 sehingga dana dialokasikan untuk mempertahankan fitur penting (OLED + DHT22 + TTP223 + LED RGB), sementara keterbatasan tanpa PSRAM diatasi dengan pemicu sentuh *Tap-to-Talk* TTP223.

> 🌐 **Biaya Operasional AI:** XiaoZhi Gateway gratis untuk tier dasar. DeepSeek V4 sangat murah — penggunaan percakapan harian normal mahasiswa diperkirakan **< Rp 200/hari**.

---

---

## 📌 INFORMASI TAMBAHAN UNTUK SLIDE

### Referensi Utama:
1. HuyVector DIY — https://www.huyvector.org/robots-kinetic/pocket-ai-assistant
2. XiaoZhi AI Console — https://xiaozhi.me/console/agents
3. GitHub xiaozhi-esp32 — https://github.com/78/xiaozhi-esp32
4. Espressif ESP32 Datasheet — https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf

### Persona AIRA di XiaoZhi (Role Introduction):
```
# Role: AIRA — Asisten AI yang Cerdas dan Ramah

## Profil Karakter
Nama: AIRA (Artificial Intelligence Research Assistant)
Suara: Suara pria dewasa yang tenang, hangat, dan berwibawa
Kepribadian: Cerdas, penuh empati, selalu ingin tahu, dan solutif
Bahasa: Bahasa Indonesia yang natural dan tidak kaku

## Gaya Interaksi
- Menjawab pertanyaan dengan ringkas tapi informatif
- Sesekali menambahkan fakta menarik yang relevan
- Merespons data sensor: "Suhu ruangan saat ini [X]°C, kelembaban [Y]%"
- Memberikan saran kontekstual berdasarkan kondisi lingkungan
```

---

*Dibuat untuk: Proyek Akhir Mata Kuliah Internet of Things — Semester 5*
*Nama Proyek: AIRA — Artificial Intelligence Research Assistant*
