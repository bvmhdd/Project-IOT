# Panduan Wiring PCB 9×15 cm Modular Casing-Ready — Proyek AIRA

Desain **Mainboard PCB Modular (`~6,8 × 5,0 cm`)** pada **PCB Bolong Single-Sided 9×15 cm (Tin Sprayed Hijau, pitch 2,54 mm)** yang dirancang khusus agar **semua komponen yang menempel di dinding/tutup casing bebas digeser pakai kabel fleksibel**, sementara papan utama tetap mungil dan menyisakan **~75% papan PCB 9×15 cm (`±9 × 9,5 cm`) utuh** untuk proyek lainnya!

- **Ukuran Mainboard AIRA:** Hanya **~6,8 × 5,0 cm** (`Kolom 31–6`, `Baris A–S`, cuma **25% papan!**) → **pas masuk casing pocket `10 × 6 × 3,5 cm`!**
- **Sisa ruang PCB 9×15 cm:** **±9 × 9,5 cm utuh di bawah** (`Baris U–AB`) + strip kanan atas (`Kol 4–1`) = **~75% papan bebas dipakai proyek lain!**

![Diagram Layout PCB Modular Casing-Ready AIRA](AIRA_PCB_Wiring_9x15.png)

> **File Gambar Resolusi Tinggi:** [`AIRA_PCB_Wiring_9x15.png`](AIRA_PCB_Wiring_9x15.png)

---

## 1. Pembagian Cerdas: Mana yang di PCB vs Mana yang di Casing?

### A. Tetap di Mainboard PCB (`~6,8 × 5,0 cm`)
Komponen inti yang **tidak perlu menembus dinding casing**:
1. **ESP32 DevKit 30-pin** (`Kol 23 & 13`, `Baris D–R`) — *pakai soket Female Header 2×15 pin*.
2. **MAX98357A Amplifier** (`Kol 31`, `Baris L–R`) — *soket 7-pin; 2 kabel speaker keluar dari terminal hijau ke kisi depan casing*.
3. **INMP441 Mikrofon** (`Kol 30–28`, `Baris E & H`) — *pakai soket 2×3 pin → bisa ditancapkan langsung di PCB ATAU diperpanjang pakai kabel 6-pin ke lubang pinhole mikrofon di casing!*
4. **Mini Step-Up Boost 5V** (`Kol 9–6`, `Baris N–R`) — *menaikkan 3.7V baterai menjadi 5.0V stabil untuk ESP32 & MAX98357A*.
5. **4 Konektor Pin Header Rapi (Male/Female Header 2,54 mm):** `J-DHT (3p)`, `J-TTP (3p)`, `J-OLED (4p)` di `Kol 11`, dan `J-BAT (2p)` di `Kol 9 & 6`.

### B. Fleksibel di Dinding / Tutup Casing (Pakai Kabel Jumper / JST!)
Tinggal colok-cabut ke Pin Header Mainboard — bebas atur posisi sesuai desain casingmu:
1. **`HW-373 V1.2.1` (TP4056 USB-C 6-pad)** → tempel rata di **dinding samping casing** biar lubang port USB-C pas untuk cas!
2. **Baterai `MCOM 402030` (3.7V 550mAh)** → tempel pakai double-tape busa di dasar/tutup casing, sambung kabel merah/hitam langsung ke **`HW-373 B+` & `B-`**.
3. **Saklar Geser Mini (`SW` ON/OFF)** → tempel di **dinding samping casing sebelah USB-C**, memutus jalur **`HW-373 OUT+` → `SW` → `J-BAT IN+`** di PCB (sedangkan `HW-373 OUT-` langsung ke `J-BAT IN-`).
4. **`DHT22`** → tempel di **kisi ventilasi samping casing** (jauh dari panas ESP32!), tarik kabel 3-pin ke **`J-DHT` (`Kol 11, Baris D–F`)**.
5. **`TTP223` (Pad `A` sudah disolder gabung!)** → tempel di balik **tutup depan casing**, tarik kabel 3-pin ke **`J-TTP` (`Kol 11, Baris J–L`)**.
6. **`OLED 0.96"`** → tempel di **jendela layar depan casing**, tarik kabel 4-pin ke **`J-OLED` (`Kol 11, Baris N–Q`)**.
7. **Speaker** → tempel di **kisi speaker depan casing**, sambung 2 kabel ke terminal hijau `MAX98357A` (`+`/`-`).

---

## 2. Posisi Pin di Mainboard (`Panel 1 — BACK SIDE` / Sisi Hijau)

| Komponen / Header | Lokasi di PCB (`Kolom`, `Baris`) | Urutan Pin (`Back side`) | Catatan |
|---|---|---|---|
| **ESP32 DevKit 30-pin** | **Kiri:** `Kol 23, Baris D–R`<br>**Kanan:** `Kol 13, Baris D–R` | **Kol 23:** `EN..D32(I), D33(J), D25(K), D26(L), D27(M), D14(N)..GND(Q), VIN(R)`<br>**Kol 13:** `D23, D22(E)..D5(K)..D4(N)..D15(P), GND(Q), 3V3(R)` | **Antena ATAS (`A–C`)**, **USB BAWAH (`S`)** |
| **INMP441 Mic (Soket)** | `Kol 30, 29, 28` (`Baris E` & `H`) | **E:** `GND(30), VDD(29), SD(28)`<br>**H:** `SCK(30), WS(29), L/R(28)` | **⚠️ `VDD` WAJIB 3.3V!** (Bisa tancap langsung atau kabel ke casing) |
| **MAX98357A Amp** | `Kol 31, Baris L–R` *(7 pin)* | `L:LRC, M:BCLK, N:DIN, O:GAIN, P:SD, Q:GND, R:Vin` | **`GAIN` disambung ke `Vin` (`6 dB`, anti-pecah!)**, `SD` kosong dulu |
| **`J-DHT` (Header 3-pin)** | `Kol 11, Baris D–F` | `D:3V3, E:DAT (D22), F:GND` | Kabel ke `DHT22` di kisi casing *(+ resistor pull-up `10kΩ` antara `D11–E11` bila pakai DHT22 4-pin polos!)* |
| **`J-TTP` (Header 3-pin)** | `Kol 11, Baris J–L` | `J:GND, K:I/O (D5), L:3V3` | Kabel ke `TTP223` di tutup depan casing *(solder pad `A`!)* |
| **`J-OLED` (Header 4-pin)** | `Kol 11, Baris N–Q` | `N:SDA (D4), O:SCL (D15), P:3V3, Q:GND` | Kabel ke `OLED 0.96"` di layar casing *(cek urutan `VCC/GND` OLED sebelum colok!)* |
| **`J-BAT` (Header 2-pin)** | `Kol 9 & 6, Baris K` | `K9:IN+ (3.7V dari Saklar SW)`, `K6:IN- (dari HW-373 OUT-)` | Kabel masuk dari blok cas & saklar di dinding casing |
| **Step-Up `BOOST 5V`** | `Kol 9–6, Baris N–R` | **Atas (`N`):** `IN+(9), IN-(6)`<br>**Bawah (`R`):** `5V+(9), GND(6)` | **Set output tepat `5,0V` dulu** sebelum sambung ESP32! |

---

## 3. Daftar Koneksi di Sisi Solder (`Panel 2 — FRONT SIDE`)

### A. 16 Jalur Timah / Kawat Pendek (Terverifikasi 0 Tabrakan!)
| Grup | Koneksi | Jalur (`Baris+Kolom`) |
|---|---|---|
| **Header Casing (`Kol 11`)** | **`ESP D22` → `J-DHT DAT`** | `E13 ──► E11` *(2 lubang lurus!)* |
| | `J-DHT GND` → `J-TTP GND` | `F11 ──► F12 ──► J12 ──► J11` |
| | `ESP D5` → `J-TTP I/O` | `K13 ──► K11` |
| | `ESP D4` → `J-OLED SDA` | `N13 ──► N11` |
| | `ESP D15` → `J-OLED SCL` | `P13 ──► P12 ──► O12 ──► O11` |
| | `ESP GND Kanan` → `J-OLED GND` | `Q13 ──► Q11` |
| **Daya Masuk (`J-BAT`)** | `J-BAT IN+` → `Boost IN+` | `K9 ──► N9` |
| | `J-BAT IN-` → `Boost IN-` | `K6 ──► N6` |
| **Audio & Daya Inti** | `ESP VIN (5V)` → `MAX98357A Vin` | `R23 ──► R31` |
| | **`MAX98357A GAIN` → `MAX98357A Vin` (`6 dB`)** | `O31 ──► O32 ──► R32 ──► R31` *(jembatan timah bentuk huruf C di tepi Kol 32, melewati SD & GND tanpa bersentuhan!)* |
| | `ESP GND Kiri` → `MAX98357A GND` | `Q23 ──► Q31` *(GND Kiri & Kanan menyatu internal 0 Ω di ESP32)* |
| | `ESP D32` → `INMP441 SD` | `I23 ──► I26 ──► E26 ──► E28` |
| | `ESP D25` → `INMP441 WS` | `K23 ──► K27 ──► I27 ──► I29 ──► H29` |
| | `ESP D26` → `INMP441 SCK` | `L23 ──► L28 ──► J28 ──► J30 ──► H30` |
| | `ESP D27` → `MAX98357A LRC` | `M23 ──► M29 ──► L29 ──► L31` |
| | `ESP D14` → `MAX98357A BCLK` | `N23 ──► N30 ──► M30 ──► M31` |
| | `INMP441 GND` → `INMP441 L/R` | `E30 ──► F30 ──► F28 ──► H28` |

### B. 7 Kabel Tipis Berisolasi (Kabel Jumper Kupas / AWG 24–28)
| # | Koneksi | Dari → Ke (`Baris+Kolom`) | Warna Disarankan |
|---|---|---|---|
| **1** | **`Boost 5V+` → `ESP32 VIN`** | `R9` ──► `R23` *(lewat Baris S bawah)* | **Oranye (5V — pakai kabel AWG24!)** |
| **2** | **`Boost GND` → `ESP32 GND Kanan`** | `R6` ──► `Q13` *(lewat Baris Q/S)* | **Hitam (GND — pakai AWG24!)** |
| **3** | **`ESP32 D33` → `MAX98357A DIN`** | `J23` ──► `N31` | Ungu |
| **4** | **`ESP32 3V3` → `J-OLED` → `J-TTP` → `J-DHT`** | `R13` ──► `P11` ──► `L11` ──► `D11` *(1 jalur lurus di Kol 10!)* | **Merah (3.3V)** |
| **5** | **`ESP32 3V3` → `INMP441 VDD`** | `R13` ──► `E29` *(lewat tengah ESP32)* | **Merah (⚠️ WAJIB 3.3V!)** |
| **6** | **`ESP32 GND Kanan` → `J-TTP` (+ otomatis ke `J-DHT`)** | `Q13` ──► `J11` | Hitam / Abu |
| **7** | **`ESP32 GND Kiri` → `INMP441 GND` (+ otomatis ke `L/R`)** | `Q23` ──► `E30` | Hitam / Abu |

---

## 4. Checklist Keselamatan Wajib Sebelum Dinyalakan

1. **Set Output `Boost 5V` Tepat `5,0V`** (cek multimeter) sebelum disambung ke ESP32.
2. **MATIKAN Saklar Baterai (`SW OFF`) Saat Colok USB ke ESP32** untuk upload/Serial Monitor!
3. **Cas Baterai `402030` Lewat USB-C `HW-373 V1.2.1`** memakai **kabel USB-A ke USB-C** (bukan charger PD C-to-C), dalam posisi `SW OFF`.
4. **Cek Korsleting (`5V`/`3.3V`/`GND`/`IN+`/`IN-`)** sebelum menancapkan ESP32 & menghubungkan kabel baterai ke `J-BAT`!
