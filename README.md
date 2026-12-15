# AIRA — Artificial Intelligence Research Assistant (Project IoT)

Proyek IoT Semester 5: asisten suara AI portabel berbahasa Indonesia berbasis **ESP32 DevKit 30-pin** dan **XiaoZhi AI Gateway** (`bread-compact-esp32` v2.6.0) dengan DeepSeek V4..

## Hardware Utama
- **MCU:** ESP32 DevKit 30-pin
- **Mikrofon:** INMP441 I2S MEMS (`D32`, `D25`, `D26`, `3.3V`)
- **Amplifier & Speaker:** MAX98357A I2S Class-D (`D33`, `D27`, `D14`, `VIN 5V`) + Speaker
- **Input Sentuh:** TTP223 Capacitive Touch (`D5`, *Active-LOW*)
- **Sensor & Layar:** DHT22 (`D22`) & OLED 0.96" SSD1306 (`SDA=D4`, `SCL=D15`)
- **Daya Portabel:** Baterai MCOM 402030 (3.7V 550mAh) + HW-373 V1.2.1 (TP4056 USB-C) + Saklar + Step-Up Boost 5V

## Daftar File & Dokumentasi
- [`AIRA_PCB_Wiring_9x15.png`](AIRA_PCB_Wiring_9x15.png) — Diagram tata letak & jalur solder PCB 9×15 cm (*modular casing-ready*)
- [`AIRA_Panduan_PCB_9x15.md`](AIRA_Panduan_PCB_9x15.md) — Panduan lengkap perakitan PCB 9×15 cm
- [`AIRA_Panduan_Breadboard.md`](AIRA_Panduan_Breadboard.md) — Panduan wiring breadboard 30-baris
- [`AIRA_Wiring_dan_Flashing.md`](AIRA_Wiring_dan_Flashing.md) — Panduan flashing firmware XiaoZhi & pinout ESP32
- [`AIRA_Diagrams.md`](AIRA_Diagrams.md) — Diagram arsitektur & alur kerja (Mermaid)
- [`diagram.json`](diagram.json) — Skema simulasi rangkaian Wokwi
- [`AIRA_PPT_Content.md`](AIRA_PPT_Content.md) & [`AIRA_PPT_Content.pdf`](AIRA_PPT_Content.pdf) — Materi presentasi & rincian anggaran
- [`Soul.md`](Soul.md) — Catatan konsep & karakter AIRA
- [`Dokumentasi/`](Dokumentasi/) — Screenshot dokumentasi proyek
