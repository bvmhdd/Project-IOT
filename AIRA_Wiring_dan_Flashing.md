# Panduan Lengkap Wiring Hardware Inti & Flashing ESP32 — Proyek AIRA

Panduan praktik langsung untuk merakit **komponen inti AIRA** di atas breadboard dan melakukan **flashing firmware resmi XiaoZhi (`bread-compact-esp32`)** ke papan **ESP32 DevKit (USB-UART SILABS CP2102)**.

> **PENTING (Perbedaan Pin dengan Simulasi Wokwi):**  
> Karena kita akan mem-flash firmware resmi siap pakai **`bread-compact-esp32`** dari **XiaoZhi Firmware Builder**, pin OLED, amplifier, dan mikrofon **mengikuti standar resmi `config.h` XiaoZhi** (misalnya OLED memakai **D4 & D15**, bukan D21 & D22). Ikuti tabel di bawah ini persis agar semua modul langsung bekerja tanpa perlu edit kode C++.

---

## 0. Checklist Komponen Inti (Tahap Hari Ini)

Pastikan barang berikut sudah siap di meja kerja:
- [ ] **ESP32 DevKit 30-pin / 38-pin (SILABS CP2102)**
- [ ] **Mikrofon I2S INMP441** *(pastikan pin header sudah tersolder rapi)*
- [ ] **Amplifier I2S MAX98357A** + **Speaker Mini 2W 8Ω**
- [ ] **OLED 0.96" SSD1306 (4-pin I2C: GND, VCC, SCL, SDA)**
- [ ] **Breadboard** (1× 830 tie-point atau 2× 400 tie-point) + **Kabel Jumper Male-Male / Male-Female**
- [ ] **Kabel Micro-USB DATA** *(bukan kabel charger HP murah tanpa jalur data)*

> **Tips Aman:** Simpan dulu baterai LiPo, TP4056, DHT22, TTP223, dan LED RGB untuk Tahap 2. Hari ini fokus menyalakan **ESP32 + OLED + Mic + Speaker** via daya USB laptop sampai AIRA sukses menjawab suara kamu!

---

## 1. Diagram Wiring Sesuai Peletakan Fisik Pin ESP32 (`bread-compact-esp32`)

**Orientasi Papan:** Antena / kaleng perak **`ESP-WROOM-32` di ATAS**, port **USB di BAWAH** *(standar ESP32 DevKit 30-pin; jika papanmu 38-pin, tetap ikuti label tulisan sablon di samping tiap pin)*.

```
                         ┌───────────────────────────┐
                         │     [ ANTENA / SHIELD ]   │
                         │       ESP-WROOM-32        │
                         ├───────────────────────────┤
        (kosong)  ───────┼─ 1  EN             D23  1 ─┼─────── (kosong)
        (kosong)  ───────┼─ 2  VP (36)        D22  2 ─┼─────── (kosong)
        (kosong)  ───────┼─ 3  VN (39)        TX0  3 ─┼─────── (kosong)
        (kosong)  ───────┼─ 4  D34            RX0  4 ─┼─────── (kosong)
        (kosong)  ───────┼─ 5  D35            D21  5 ─┼─────── (kosong)
  INMP441  SD   ◄────────┼─ 6  D32            D19  6 ─┼─────── (Opsional: Tap 1x ASR)
  MAX98357 DIN  ◄────────┼─ 7  D33            D18  7 ─┼─────── (kosong)
  INMP441  WS   ◄────────┼─ 8  D25             D5  8 ─┼────────► TTP223 I/O (Hold-to-Talk)
  INMP441  SCK  ◄────────┼─ 9  D26            TX2  9 ─┼─────── (kosong)
  MAX98357 LRC  ◄────────┼─ 10 D27            RX2 10 ─┼─────── (kosong)
  MAX98357 BCLK ◄────────┼─ 11 D14             D4 11 ─┼────────► OLED  SDA
        (kosong)  ───────┼─ 12 D12             D2 12 ─┼─────── (kosong)
        (kosong)  ───────┼─ 13 D13            D15 13 ─┼────────► OLED  SCL
  GND Kiri*     ◄────────┼─ 14 GND            GND 14 ─┼────────► GND Kanan* (OLED + TTP223)
  MAX98357 VIN  ◄────────┼─ 15 VIN (5V!)      3V3 15 ─┼────────► Cabang 3V3* (OLED + TTP223 + INMP441)
                         ├───────────────────────────┤
                         │  [EN]    [ USB ]   [BOOT] │
                         └───────────────────────────┘

  *Tanpa Breadboard (Pembagian Daya & Ground biar rapi):
   - GND Kiri  (Pin 14 Kiri)  : cabang 3 -> INMP441 GND + INMP441 L/R + MAX98357A GND
   - GND Kanan (Pin 14 Kanan) : cabang 2 -> OLED GND + TTP223 GND
   - 3V3 Kanan (Pin 15 Kanan) : cabang 3 -> OLED VCC + TTP223 VCC + INMP441 VDD (JANGAN ke VIN!)
   - VIN Kiri  (Pin 15 Kiri)  : langsung 1 kabel -> MAX98357A VIN (5V)
```

> **Kenapa rapi banget?**  
> - **Semua kabel sinyal Audio (`INMP441` & `MAX98357A`)** mengumpul berurutan di **SISI KIRI (`D32, D33, D25, D26, D27, D14, GND, VIN`)** — cukup 1 kabel `INMP441 VDD` saja yang diseberangkan ke `3V3` di pojok kanan bawah!  
> - **Semua kabel OLED (`D4`, `D15`, `GND`, `3V3`)** mengumpul di **POJOK KANAN BAWAH**!  
> - *Catatan papan 38-pin:* Jika papan ESP32 kamu punya 19 pin per sisi (38-pin), letak `3V3` ada di **pojok kiri atas** (bukan kanan bawah), sedangkan urutan pin `D32–D14` (kiri) dan `D4, D15` (kanan) tetap sama — selalu baca sablon teks di PCB.

### Urutan Wiring Per Komponen (Sesuai Urutan Fisik Pin di Masing-Masing Modul)

Pasang satu modul sampai selesai sebelum pindah ke modul berikutnya:

---

#### Komponen 1 — OLED 0.96" SSD1306 (4 Pin, Kiri → Kanan)
*Urutan paling umum: `[ GND | VCC | SCL | SDA ]` — ⚠️ cek sablon di PCB OLED kamu karena sebagian merek menukar posisi `GND` dan `VCC`!*

| Urutan Pin OLED | Pin OLED | Sambung ke ESP32 DevKit | Lokasi Fisik di ESP32 (30-pin) |
|:---:|:---:|:---:|---|
| 1 | `GND` | **`GND`** | Kanan Pin 14 (Rel Biru `-`) |
| 2 | `VCC` | **`3V3`** | Kanan Pin 15 (Rel Merah `+` 3.3V) |
| 3 | `SCL` | **`D15`** | Kanan Pin 13 |
| 4 | `SDA` | **`D4`** | Kanan Pin 11 |

---

#### Komponen 2 — INMP441 Mikrofon I2S (2 Sisi × 3 Pin)
*Lihat sablon tulisan kecil di sisi belakang modul (2 baris sejajar masing-masing 3 pin):*

```
  [ Sisi A ]  SCK  |  WS   |  L/R
  [ Sisi B ]  GND  |  VDD  |  SD
```

| Sisi & Urutan | Pin INMP441 | Sambung ke ESP32 DevKit | Lokasi Fisik di ESP32 (30-pin) | Catatan |
|:---:|:---:|:---:|---|---|
| Sisi A - 1 | `SCK` | **`D26`** | Kiri Pin 9 | Serial Clock |
| Sisi A - 2 | `WS` | **`D25`** | Kiri Pin 8 | Word Select |
| Sisi A - 3 | `L/R` | **`GND`** | Kiri Pin 14 (Rel Biru `-`) | Wajib GND (channel kiri/mono) |
| Sisi B - 1 | `GND` | **`GND`** | Kiri Pin 14 (Rel Biru `-`) | Ground bersama |
| Sisi B - 2 | `VDD` | **`3V3`** | Kanan Pin 15 (Rel Merah `+`) | **⚠️ WAJIB 3.3V! JANGAN ke VIN 5V!** |
| Sisi B - 3 | `SD` | **`D32`** | Kiri Pin 6 | Data suara ke ESP32 |

---

#### Komponen 3 — MAX98357A Amplifier + Speaker 2W 8Ω (7 Pin, Kiri → Kanan)
*Urutan pin header standar dari kiri ke kanan: `[ LRC | BCLK | DIN | GAIN | SD | GND | VIN ]`*

| Urutan Pin Amp | Pin MAX98357A | Sambung ke ESP32 DevKit | Lokasi Fisik di ESP32 (30-pin) | Catatan |
|:---:|:---:|:---:|---|---|
| 1 | `LRC` | **`D27`** | Kiri Pin 10 | Left/Right Clock |
| 2 | `BCLK` | **`D14`** | Kiri Pin 11 | Bit Clock |
| 3 | `DIN` | **`D33`** | Kiri Pin 7 | Data suara dari ESP32 |
| 4 | `GAIN` | *(kosong)* | — | Default gain 9 dB |
| 5 | `SD` | *(kosong)* | — | Jika speaker bisu, jumper ke `3V3` |
| 6 | `GND` | **`GND`** | Kiri Pin 14 (Rel Biru `-`) | Ground bersama |
| 7 | `VIN` | **`VIN` (5V)** | Kiri Pin 15 | **Kabel khusus 5V, jangan gabung ke rel 3V3!** |
| Terminal Biru | `+` & `-` | **Speaker Mini 2W 8Ω** | — | Kabel merah ke `+`, hitam ke `-` |

---

#### Komponen 4 — TTP223 Touch Sensor (3 Pin: `GND | I/O | VCC`)
*Di firmware `bread-compact-esp32`, **`D5` (`TOUCH_BUTTON_GPIO`)** berfungsi sebagai **Tahan untuk Bicara (Hold-to-Talk)**: sentuh & tahan pad saat bicara, lepas untuk mengirim ke AI!*

| Urutan Pin TTP223 | Pin Modul | Sambung ke ESP32 DevKit | Lokasi Fisik di ESP32 (30-pin) | Catatan |
|:---:|:---:|:---:|---|---|
| 1 | `GND` | **`GND`** | Kanan Pin 14 (Cabang `GND Kanan`) | Gabung dengan OLED GND |
| 2 | `I/O` (SIG) | **`D5`** | Kanan Pin 8 | Hold-to-Talk *(alternatif: `D19` untuk Tap 1x)* |
| 3 | `VCC` | **`3V3`** | Kanan Pin 15 (Cabang `3V3`) | Gabung dengan OLED VCC & INMP441 VDD |

> **Peringatan & Tips Susun di Breadboard:**
> 1. **Lebar ESP32 di Breadboard:** ESP32 DevKit 30-pin cukup lebar (sering menutup kolom `a`–`j` di 1 breadboard). Jika hanya punya **1 breadboard 830 titik**, tancapkan ESP32 agak ke pinggir (kolom `a` sampai `j` masih menyisakan lubang di satu sisi jika board tipe sempit 0.9", atau pasang jumper **di bawah kaki ESP32** terlebih dulu sebelum ESP32 ditancapkan). Paling lega: sambungkan **2 breadboard berdampingan** (lepas 1 rel power tengah) agar kanan-kiri masing-masing sisa 4 lubang!
> 2. **Pemisahan Rel Power Breadboard (SANGAT PENTING):**
>    - **Rel ATAS (Merah `+` / Biru `-`):** Khusus **`3V3`** dan **`GND`** (untuk OLED, INMP441, TTP223).
>    - **Rel BAWAH (Merah `+` / Biru `-`):** Khusus **`VIN (5V)`** (HANYA untuk `MAX98357A VIN`) dan **`GND`**.
>    - **Sambungkan rel Biru (`-`) ATAS ke rel Biru (`-`) BAWAH** dengan 1 kabel hitam supaya semua `GND` menyatu!
>    - **Cek rel tengah baris 30–31:** Pada beberapa breadboard 830 titik, garis merah/biru terputus di tengah — jika putus, pasang jumper pendek penyambung di tengah atau taruh semua modul di zona kiri (baris 1–30).
> 3. **Cek logika TTP223:** Jika setelah disambung ke `D5` malah terbalik *(merekam terus saat tidak disentuh)*, cukup **solder/gabungkan pad `A`** di belakang modul TTP223 untuk membalik output dari Active-HIGH menjadi Active-LOW.
> 4. **Selalu cabut kabel USB** saat sedang menancapkan atau mengubah kabel jumper.

---

### Peta Tata Letak Breadboard 830 Titik (Saran Posisi Rapi)

Posisikan breadboard **horizontal** (memanjang kiri → kanan), baris 1 di kiri dan baris 63 di kanan:

```
  REL ATAS  [ + 3.3V (Merah) ] ═══════════════════════════════════════════════ (OLED VCC, INMP441 VDD, TTP223 VCC)
            [ - GND  (Biru)  ] ═══════════════════════════════════════════════ (Semua GND menyatu ke Rel Bawah -)
  ┌──────────────────────────┬─────────────────────┬──────────────┬───────────┐
  │   BARIS 1 – 16           │   BARIS 20 – 28     │ BARIS 32–38  │ BARIS 42+ │
  │  ┌────────────────────┐  │  ┌───────────────┐  │ ┌──────────┐ │ ┌───────┐ │
  │  │ ESP32 DevKit 30pin │  │  │  MAX98357A    │  │ │ INMP441  │ │ │ OLED  │ │
  │  │ [USB di kiri Baris1│  │  │  (7 pin lurus)│  │ │(2x3 pin, │ │ │ 0.96" │ │
  │  │  Antena ke kanan]  │  │  │  + Speaker 2W │  │ │ rentang  │ │ │ (4pin)│ │
  │  └────────────────────┘  │  └───────────────┘  │ │ parit    │ │ └───────┘ │
  │                          │                     │ │ tengah!) │ │ ┌───────┐ │
  │                          │                     │ └──────────┘ │ │TTP223 │ │
  │                          │                     │              │ │(3 pin)│ │
  └──────────────────────────┴─────────────────────┴──────────────┴───────────┘
  REL BAWAH [ + 5V VIN (Merah) ] ═════════════════════════════════════════════ (HANYA ESP32 VIN -> MAX98357A VIN!)
            [ - GND    (Biru)  ] ═════════════════════════════════════════════ (Sambung 1 kabel hitam ke Rel Atas -)
```

> **⚠️ Wajib perhatikan posisi INMP441:** Karena INMP441 punya 2 baris pin sejajar (3 pin Sisi A + 3 pin Sisi B), tancapkan **melintasi parit tengah breadboard** (Sisi A di kolom `e`, Sisi B di kolom `f`) agar Sisi A dan Sisi B **tidak korslet**!

### Urutan Pasang Step-by-Step di Breadboard (USB dalam Kondisi Tercabut!)
1. **Tancap semua komponen dulu** sesuai peta di atas: **ESP32** (Baris 1–15) → **MAX98357A** (Baris 20–26) → **INMP441 melintasi parit tengah** (Baris 32–34) → **OLED 0.96"** (Baris 42–45) → **TTP223** (Baris 50–52).
2. **Pasang jalur daya & ground dulu (Rel Power):**
   - `ESP32 3V3` → **Rel ATAS Merah (`+`)**
   - `ESP32 GND` → **Rel ATAS Biru (`-`)**, lalu sambung 1 kabel hitam dari **Rel ATAS Biru (`-`)** ke **Rel BAWAH Biru (`-`)**
   - `ESP32 VIN` → **Rel BAWAH Merah (`+`)** *(khusus 5V!)*
3. **Sambung kabel modul 1 per 1** (cek dulu sebelum lanjut ke modul berikutnya):
   - **OLED:** `GND` → Rel Atas `-` | `VCC` → Rel Atas `+ (3V3)` | `SCL` → `D15` | `SDA` → `D4`
   - **INMP441:** `GND` & `L/R` → Rel Atas `-` | `VDD` → Rel Atas `+ (3V3)` | `SCK` → `D26` | `WS` → `D25` | `SD` → `D32`
   - **MAX98357A:** `GND` → Rel Bawah `-` | `VIN` → Rel Bawah `+ (5V)` | `LRC` → `D27` | `BCLK` → `D14` | `DIN` → `D33` | Speaker ke terminal biru `+`/`-`
   - **TTP223:** `GND` → Rel Atas `-` | `VCC` → Rel Atas `+ (3V3)` | `I/O` → `D5`
4. **Cek ulang 10 detik** (khususnya `INMP441 VDD` ada di **Rel ATAS 3.3V**, bukan Rel Bawah 5V!), lalu **colok kabel USB ke laptop**.

---

### Soal Kodenya: Apakah Otomatis dari XiaoZhi?
- **Untuk 4 komponen inti (OLED, INMP441, MAX98357A + Speaker, TTP223 di `D5`):**  
  **YA, 100% OTOMATIS dari firmware `bread-compact-esp32` v2.6.0 yang sudah kamu flash!** Kamu **tidak perlu menulis atau meng-upload kode Arduino/C++ sama sekali** agar AIRA menyala, menampilkan wajah di OLED, mendengar suara, menjawab dengan DeepSeek V4 Bahasa Indonesia, dan merespons sentuhan TTP223. Semua pengaturan suara, persona AIRA, dan layanan (Weather, Music, News, Joke, Knowledge Base) diatur langsung lewat web **`https://xiaozhi.me/console/agents`**.
- **Kapan baru butuh kode tambahan (Tahap 2 — Node-RED & DHT22)?**  
  Firmware standar XiaoZhi belum punya driver `DHT22` & MQTT Node-RED bawaan. Setelah hari ini AIRA sukses bunyi & bicara, kita bisa menghubungkan ke **Node-RED** lewat **2 pilihan**:
  1. **Cara Paling Cepat (Tanpa Ubah Firmware ESP32):** Jalankan skrip **Python MCP Bridge** ringan di laptop yang menghubungkan **`MCP Endpoint` di XiaoZhi Console** langsung ke **Node-RED di laptopmu** — firmware ESP32 tetap stabil bawaan XiaoZhi!
  2. **Cara Custom Firmware (ESP-IDF):** Edit kode C++ `78/xiaozhi-esp32` untuk menambahkan sensor `DHT22` + `MQTT` langsung dari ESP32.

---

## 2. Langkah Flashing ESP32 (Kerjakan SEBELUM Pasang Kabel Jumper!)

> **Tips Anti-Gagal:** Flash ESP32 dalam kondisi **polos (belum ada jumper terpasang)** terlebih dahulu. Ini menghindari konflik *strapping pin* (`D15`/`D4`) atau korsleting saat pertama kali upload firmware.

### Tahap A — Cek Driver CP2102 di Windows
1. Colokkan **ESP32 DevKit (CP2102)** ke laptop menggunakan kabel Micro-USB Data.
2. Tekan `Win + X` → pilih **Device Manager** → buka bagian **Ports (COM & LPT)**.
3. Pastikan muncul: **`Silicon Labs CP210x USB to UART Bridge (COMx)`** (ingat nomor `COM`-nya, misalnya `COM3` atau `COM5`).
4. *Jika muncul tanda seru kuning atau tidak terbaca:* Unduh dan install **CP210x Universal Windows Driver** dari situs resmi Silicon Labs (`silabs.com/developers/usb-to-uart-bridge-vcp-drivers`), lalu colok ulang USB.

### Tahap B — Build & Flash Firmware di XiaoZhi Console
1. Buka **Google Chrome** atau **Microsoft Edge** *(wajib, karena Firefox/Safari tidak mendukung Web Serial)*.
2. Login ke **`https://xiaozhi.me/console/agents`** → klik tab **Firmware Builder** di menu atas.
3. Klik **`+ Create build`**, lalu pilih pengaturan:
   - **Board:** **`bread-compact-esp32`** *(⚠️ JANGAN pilih `bread-compact-wifi`, itu untuk ESP32-S3!)*
   - **Language:** **`Indonesian`** *(atau English jika opsi bahasa Indonesia belum tersedia di menu builder — bahasa bicara AI tetap mengikuti pengaturan Agent `Indonesian` di tab Role)*.
   - **Wake Word:** pilih *None / Disabled* *(karena ESP32 Classic tanpa PSRAM memakai tombol `BOOT` / trigger)*.
4. Tunggu proses *build* di cloud XiaoZhi selesai hingga tombol **Flash** / **Download `.bin`** muncul.
5. **Cara 1 — Flash Langsung lewat Browser (Paling Mudah):**
   - Klik tombol **Flash** di halaman web → pilih port **`CP210x (COMx)`** → klik **Connect**.
   - Jika status berhenti di `Connecting...`, **tahan tombol `BOOT`** di papan ESP32 (tekan singkat `EN/RST` sambil menahan `BOOT`), lalu lepas `BOOT` begitu persentase penulisan berjalan.
   - Tunggu sampai **100% selesai**, lalu tekan tombol **`EN / RST`** di papan ESP32.
6. **Cara 2 — Alternatif Jika Hanya Dapat File `.bin` (Pakai Python `esptool`):**
   - Buka PowerShell di folder tempat file `merged-binary.bin` tersimpan, lalu jalankan:
     ```powershell
     pip install esptool
     python -m esptool --chip esp32 --port COMx --baud 460800 write_flash 0x0 merged-binary.bin
     ```
     *(Ganti `COMx` dengan port COM kamu, misal `COM4`, dan sesuaikan nama file `.bin` hasil unduhan.)*

---

## 3. Rakit Wiring, Setup Wi-Fi & Pairing ke Akun XiaoZhi

1. **Cabut USB ESP32** dari laptop.
2. **Pasang semua kabel wiring** (INMP441, MAX98357A + Speaker, OLED 0.96") di breadboard sesuai **Tabel Pin di Bagian 1**.
3. **Cek ulang 2 kali sebelum colok USB:**
   - Pastikan `INMP441 VDD` ada di **`3V3`** (bukan `VIN`).
   - Pastikan `VCC` dan `GND` OLED tidak terbalik.
4. **Colok kembali kabel USB** ke laptop:
   - Layar **OLED 0.96"** akan menyala menampilkan status *Wi-Fi Configuration / AP Mode*.
5. **Hubungkan Wi-Fi (Captive Portal):**
   - Di HP/laptop kamu, buka pengaturan Wi-Fi dan sambungkan ke hotspot terbuka bernama **`Xiaozhi-XXXXXX`**.
   - Halaman setup akan terbuka otomatis (jika tidak, buka browser ke **`http://192.168.4.1`**).
   - Pilih jaringan **Wi-Fi 2.4GHz** *(ESP32 tidak bisa menangkap Wi-Fi 5GHz — bisa pakai Hotspot HP 2.4GHz)* → masukkan password → klik **Connect**.
6. **Pairing Kode 6-Digit ke Agent "Pocket AI / AIRA":**
   - Setelah ESP32 restart dan terhubung internet, tekan tombol **`BOOT`** sekali.
   - Layar OLED akan menampilkan (dan speaker akan membacakan) **kode verifikasi 6 digit**.
   - Buka `https://xiaozhi.me/console/agents` → pilih Agent **AIRA / Pocket AI** kamu → klik **Add Device / Bind Device** → masukkan **kode 6 digit** tersebut!
7. **Tes Bicara Pertama:**
   - Tekan tombol **`BOOT`** di ESP32 → layar menampilkan status *Listening* → ucapkan *"Halo AIRA, kamu bisa dengar suaraku?"* → tunggu suara respons **DeepSeek V4 Bahasa Indonesia** keluar dari speaker!

---

## 4. Troubleshooting Cepat Saat Tes Hari Ini

| Gejala | Penyebab Paling Sering | Solusi |
|---|---|---|
| Port `COM` tidak muncul di Laptop | Kabel USB hanya kabel charge (tanpa data) atau driver CP210x belum terinstall | Ganti kabel Micro-USB data yang bagus & install driver Silicon Labs CP210x |
| Gagal Flash (`Failed to connect`) | ESP32 belum masuk *Download Mode* atau kabel jumper masih terpasang | Lepas semua kabel jumper, tahan tombol **`BOOT`** saat mulai flash |
| Layar OLED tetap hitam / mati | Kabel `SDA`/`SCL` terbalik, salah pin (`D21/D22` bukan `D4/D15`), atau `VCC`/`GND` tertukar | Pastikan `SDA -> D4`, `SCL -> D15`, `VCC -> 3V3`, dan cek solderan pin header |
| Speaker bisu / tidak bersuara | Pin `DIN/BCLK/LRC` tertukar, atau pin `SD` pada modul MAX98357A butuh HIGH | Cek `DIN -> D33`, `BCLK -> D14`, `LRC -> D27`, `VIN -> 5V`, coba jumper `SD` ke `3V3` |
| AIRA tidak mendengar suara kita | Pin `L/R` INMP441 lupa di-GND, lubang akustik mic terbalik, atau kabel `WS/SCK/SD` tertukar | Pastikan `L/R -> GND`, `WS -> D25`, `SCK -> D26`, `SD -> D32`, `VDD -> 3V3` |
| Wi-Fi rumah/kampus tidak muncul di portal | Router menggunakan frekuensi 5GHz | Aktifkan band **2.4GHz** pada Hotspot HP untuk demo yang paling stabil |
