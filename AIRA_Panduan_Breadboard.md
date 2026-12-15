# Panduan Perakitan Breadboard 30 Baris (Tanpa OLED — Mode Serial Monitor) — Proyek AIRA

Panduan siap praktik khusus untuk **breadboard 30 baris (400 titik)** bersama **ESP32 DevKit (30-pin)** dan **3 komponen inti tanpa OLED** (**MAX98357A + Speaker**, **INMP441**, dan **TTP223**), menggunakan firmware resmi XiaoZhi **`bread-compact-esp32` (v2.6.0)** dan **Serial Monitor (`COM11`, `115200 baud`)** sebagai pengganti layar sementara.

---

## 1. Bisa Tanpa OLED & Pakai Serial Monitor?

- **BISA 100%!** Buktinya kemarin ESP32 polos kamu (tanpa OLED) sudah sukses boot dan memancarkan hotspot `Xiaozhi-0D21` tanpa *boot-loop*.
- **Status Kode:** Tetap **100% OTOMATIS** dari firmware **`bread-compact-esp32` v2.6.0** yang sudah kamu flash — tidak perlu coding Arduino/C++ lagi.
- **Yang Bisa Dipantau di Serial Monitor (`COM11`, `115200 baud`):**
  - Status koneksi Wi-Fi & server XiaoZhi
  - **Kode verifikasi 6 digit** *(sekaligus dibacakan lewat speaker MAX98357A)*
  - Respon sentuhan **TTP223 (`D5`)** (`Listening` / `Idle`)
  - Teks suara kita (STT) dan teks jawaban AI (**DeepSeek V4**) secara *real-time*
- **Slot Cadangan OLED:** **Baris 18–21 Bawah** serta pin **`D4` (Baris 5 Bawah)** dan **`D15` (Baris 3 Bawah)** sengaja **dikosongkan** agar nanti begitu OLED datang, tinggal tancap tanpa membongkar kabel lain!

---

## 2. Peta Tata Letak Breadboard 30 Baris (Baris 1 → 30, Posisi Horizontal)

> **Posisi ESP32:** Horizontal dengan **port USB di ujung KIRI (Baris 1)** dan **antena perak di KANAN (Baris 15)**.  
> **Pemisahan Daya:** Rel ATAS = **`5V VIN` (khusus MAX98357A)** | Rel BAWAH = **`3.3V` (TTP223 & INMP441)**.

```text
  REL ATAS  [ + 5V VIN (Merah) ] ═════════════════════════════════════════ (HANYA ESP32 VIN -> MAX98357A VIN!)
            [ - GND    (Biru)  ] ═════════════════════════════════════════ (GND Atas <-> sambung ke GND Bawah)
  ┌─────────────────────────────────┬─────┬─────────────────┬────┬────────┐
  │ SISI ATAS (Kolom a–e)           │16-17│  BARIS 18 – 24  │ 26 │ 27–29  │
  │ Baris 1..15 = ESP32 (Audio/5V)  │(ru- │  MAX98357A      │(ko-│INMP441 │
  │ [1:VIN 2:GND 5:D14 6:D27 7:D26  │ ang │  (7 pin lurus)  │song│ Sisi A │
  │  8:D25 9:D33 10:D32 ... 15:EN]  │ante-│  + Speaker 2W   │)   │(kol. e)│
  ╠═════════════════════════════════╪ na) ╪═════════════════╪════╪═PARIT══╣
  │ SISI BAWAH (Kolom f–j)          │     │ 18–21   │ 23–25 │    │INMP441 │
  │ Baris 1..15 = ESP32 (3V3/Touch) │     │(KOSONG: │TTP223 │    │ Sisi B │
  │ [1:3V3 2:GND 3:D15* 5:D4*       │     │cadangan │(3 pin)│    │(kol. f)│
  │  8:D5 10:D19 ... 15:D23]        │     │ OLED)   │       │    │        │
  └─────────────────────────────────┴─────┴─────────┴───────┴────┴────────┘
  REL BAWAH [ + 3.3V   (Merah) ] ═════════════════════════════════════════ (TTP223 VCC & INMP441 VDD!)
            [ - GND    (Biru)  ] ═════════════════════════════════════════ (Sambung 1 kabel hitam ke Rel Atas -)
```

> *`*D4` & `*D15` sengaja dibiarkan kosong untuk OLED nanti.*

---

## 3. Referensi Nomor Baris Pin ESP32 (Saat USB di Baris 1 Kiri)

| Baris Breadboard | Pin Sisi ATAS (`a–e`) | Dipakai Untuk | Pin Sisi BAWAH (`f–j`) | Dipakai Untuk |
|:---:|:---:|---|:---:|---|
| **Baris 1** | **`VIN` (5V)** | → Rel ATAS Merah (`+` 5V) | **`3V3`** | → Rel BAWAH Merah (`+` 3.3V) |
| **Baris 2** | **`GND`** | → Rel ATAS Biru (`-` GND) | **`GND`** | → Rel BAWAH Biru (`-` GND) |
| **Baris 3** | `D13` | *(kosong)* | `D15` | *(kosong — cadangan OLED `SCL`)* |
| **Baris 4** | `D12` | *(kosong)* | `D2` | *(kosong)* |
| **Baris 5** | **`D14`** | → **MAX98357A `BCLK`** | `D4` | *(kosong — cadangan OLED `SDA`)* |
| **Baris 6** | **`D27`** | → **MAX98357A `LRC`** | `RX2` (16) | *(kosong)* |
| **Baris 7** | **`D26`** | → **INMP441 `SCK`** | `TX2` (17) | *(kosong)* |
| **Baris 8** | **`D25`** | → **INMP441 `WS`** | **`D5`** | → **TTP223 `I/O`** |
| **Baris 9** | **`D33`** | → **MAX98357A `DIN`** | `D18` | *(kosong)* |
| **Baris 10** | **`D32`** | → **INMP441 `SD`** | `D19` | *(opsional: Tap 1× ASR)* |
| **Baris 11–15** | `D35..EN` | *(kosong)* | `D21..D23` | *(kosong)* |

---

## 4. Urutan Perakitan Step-by-Step *(Kabel USB HARUS Tercabut!)*

### Langkah 1 — Tancap Komponen di Breadboard
- [ ] **ESP32 DevKit** di **Baris 1 – 15** *(USB menjulur keluar kiri Baris 1; Baris 16–17 kosong ruang antena)*.
- [ ] **MAX98357A** di **Baris 18 – 24**, Sisi **ATAS (`a–e`)** *(7 pin lurus sejajar)*.
- [ ] **Baris 18 – 21 Bawah (`f–j`)** → **BIARKAN KOSONG** *(cadangan OLED nanti)*.
- [ ] **TTP223** di **Baris 23 – 25**, Sisi **BAWAH (`f–j`)** *(3 pin lurus, pad sentuh menghadap keluar ke bawah)*.
- [ ] **INMP441** di **Baris 27 – 29**, **melintasi parit tengah** *(Sisi A `SCK|WS|L/R` di kolom `e` atas, Sisi B `GND|VDD|SD` di kolom `f` bawah)*.

### Langkah 2 — Pasang Rel Daya & Ground Dulu
- [ ] `ESP32 VIN` (Baris 1 Atas) → **Rel ATAS Merah (`+` 5V)**
- [ ] `ESP32 GND` (Baris 2 Atas) → **Rel ATAS Biru (`-` GND)**
- [ ] `ESP32 3V3` (Baris 1 Bawah) → **Rel BAWAH Merah (`+` 3.3V)**
- [ ] `ESP32 GND` (Baris 2 Bawah) → **Rel BAWAH Biru (`-` GND)**
- [ ] 1 kabel hitam penghubung **Rel ATAS Biru (`-`) ↔ Rel BAWAH Biru (`-`)** *(di ujung baris 30)*

### Langkah 3 — Wiring MAX98357A + Speaker Samsung A10 *(Baris 18–24 Atas | `LRC | BCLK | DIN | GAIN | SD | GND | VIN`)*
- [ ] `MAX98357A LRC` → **`ESP32 D27`** (Baris 6 Atas)
- [ ] `MAX98357A BCLK` → **`ESP32 D14`** (Baris 5 Atas)
- [ ] `MAX98357A DIN` → **`ESP32 D33`** (Baris 9 Atas)
- [ ] `MAX98357A GAIN` → **Jumper ke `VIN`** *(6 dB — lebih aman & jernih untuk speaker HP Samsung A10; kosong = 9 dB)*
- [ ] `MAX98357A SD` → *kosong dulu* *(jika speaker bisu, jumper `SD` ke Rel Bawah 3.3V)*
- [ ] `MAX98357A GND` → **Rel ATAS Biru (`-` GND)**
- [ ] `MAX98357A VIN` → **Rel BAWAH Merah (`+` 3.3V)** *(disarankan 3.3V dulu agar speaker HP ~1W awet & tidak pecah; jika kurang keras, baru pindah ke Rel ATAS 5V dengan `GAIN -> VIN`)*
- [ ] **Speaker Samsung A10** → sambungkan 2 pad/pegas tembaga speaker ke terminal biru `+` dan `-` MAX98357A *(untuk 1 speaker mono, `+`/`-` bebas; saat solder pad speaker HP cukup 1–2 detik agar rumah plastiknya tidak meleleh)*

### Langkah 4 — Wiring TTP223 Touch Sensor *(Baris 23–25 Bawah | `GND | I/O | VCC`)*
- [ ] `TTP223 GND` → **Rel BAWAH Biru (`-` GND)**
- [ ] `TTP223 I/O` → **`ESP32 D5`** (Baris 8 Bawah — *Hold-to-Talk*; alternatif `D19` Baris 10 Bawah untuk *Tap 1×*)
- [ ] `TTP223 VCC` → **Rel BAWAH Merah (`+` 3.3V)**

### Langkah 5 — Wiring INMP441 Mikrofon I2S *(Baris 27–29 Melintasi Parit Tengah)*
- [ ] *(Kolom `e` Atas)* `INMP441 SCK` → **`ESP32 D26`** (Baris 7 Atas)
- [ ] *(Kolom `e` Atas)* `INMP441 WS` → **`ESP32 D25`** (Baris 8 Atas)
- [ ] *(Kolom `e` Atas)* `INMP441 L/R` → **Rel ATAS Biru (`-` GND)** *(wajib GND untuk mono kiri)*
- [ ] *(Kolom `f` Bawah)* `INMP441 GND` → **Rel BAWAH Biru (`-` GND)**
- [ ] *(Kolom `f` Bawah)* `INMP441 VDD` → **Rel BAWAH Merah (`+` 3.3V)** *(⚠️ WAJIB 3.3V! JANGAN ke Rel Atas 5V!)*
- [ ] *(Kolom `f` Bawah)* `INMP441 SD` → **`ESP32 D32`** (Baris 10 Atas)

### Langkah 6 — Cek Keamanan 10 Detik & Colok USB!
- [ ] Pastikan **`INMP441 VDD` ada di Rel BAWAH (3.3V)**, bukan Rel Atas (5V).
- [ ] Pastikan **`MAX98357A VIN` saja** yang memakai **Rel ATAS (5V)**.
- [ ] Pastikan kaki **INMP441** melintasi parit tengah (`e` dan `f`).
- [ ] Pastikan **`D4` & `D15`** dibiarkan kosong.
- [ ] **Colok kabel Micro-USB ke laptop!**

---

## 5. Cara Buka Serial Monitor XiaoZhi (`COM11`, `115200 baud`)

Pilih salah satu cara paling mudah di laptop kamu:

- **Cara A — Lewat Browser Chrome / Edge *(Tanpa Install Apa-Apa!)*:**
  1. Buka **`https://googlechromelabs.github.io/serial-terminal/`** (atau tab Console di `https://espressif.github.io/esptool-js/`).
  2. Set **Baud rate:** **`115200`** → klik **Connect** → pilih **`USB-SERIAL CH340 (COM11)`**.
  3. Tekan tombol **`EN / RST`** sekali di papan ESP32 → log XiaoZhi langsung mengalir!
- **Cara B — Lewat Arduino IDE:**
  1. Pilih `Tools → Port → COM11`.
  2. Klik ikon **Serial Monitor** (pojok kanan atas) → ubah baud rate di kanan bawah ke **`115200 baud`**.
  3. Tekan tombol **`EN / RST`** di papan ESP32.

### Yang Perlu Dilihat di Serial Monitor:
1. Jika ada log peringatan singkat soal I2C/SSD1306 *(karena OLED belum dipasang)*, **abaikan saja** selama log terus berlanjut ke koneksi Wi-Fi.
2. Begitu Wi-Fi terhubung, **sentuh & tahan TTP223 (`D5`)** *(atau tekan tombol `BOOT` di ESP32)* → lihat **kode verifikasi 6 digit** di Serial Monitor (dan dengarkan juga suara pembacaannya dari speaker!).
3. Masukkan kode 6 digit ke **`https://xiaozhi.me/console/agents`** → **Add Device**.
4. **Tes bicara:** Sentuh & tahan **TTP223**, ucapkan *"Halo AIRA, apa kabar?"*, lepas jari → teks percakapan tampil di Serial Monitor dan suara balasan AIRA keluar dari speaker!

---

## 6. Troubleshooting Cepat (Mode Serial Monitor)

| Gejala | Penyebab Umum | Solusi |
|---|---|---|
| Serial Monitor kosong / tulisan aneh (``) | Baud rate bukan `115200` atau port COM salah | Pastikan port **`COM11`** dan baud **`115200`**, lalu tekan tombol **`EN/RST`** |
| ESP32 terus reboot (*boot-loop*) di log I2C SSD1306 | Firmware `SSD1306` gagal inisialisasi saat tanpa OLED | Di XiaoZhi Firmware Builder, cek apakah ada pilihan `No display` — jika tidak, kita bisa tes dulu log error persisnya di Serial Monitor |
| TTP223 bekerja terbalik *(merekam terus saat tidak disentuh)* | Output default TTP223 Active-HIGH sementara firmware membaca Active-LOW | **Solder/gabungkan pad `A`** di belakang PCB TTP223 agar berubah menjadi Active-LOW |
| Speaker bisu / tidak bunyi | Pin `LRC/BCLK/DIN` tertukar, kabel speaker longgar, atau `SD` butuh HIGH | Cek `LRC -> D27 (B6)`, `BCLK -> D14 (B5)`, `DIN -> D33 (B9)`, coba jumper `SD` ke Rel Bawah `3.3V` |
| AIRA tidak menangkap suara kita | `L/R` belum di-GND atau pin INMP441 belum melintasi parit tengah | Pastikan INMP441 melintasi parit (`e` & `f`), `L/R -> GND`, `VDD -> Rel Bawah 3.3V` |
