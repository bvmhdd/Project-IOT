# Diagram Mermaid (Landscape 16:9 PPT) & Panduan Wokwi — Proyek AIRA

Semua diagram di bawah sudah diatur **horizontal / landscape (rasio 16:9)** dengan ukuran font besar (**18px**) dan label ringkas agar terbaca jelas saat diekspor ke slide PowerPoint / Canva melalui [Mermaid Live Editor](https://mermaid.live).

File simulasi rangkaian: [`diagram.json`](file:///D:/Belajar/Semester%205/IOT/Project%20IOT/diagram.json)

---

## 1. Mermaid Arsitektur Sistem — Landscape 16:9 (Untuk Slide 6 PPT)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px', 'fontFamily': 'Arial', 'primaryColor': '#e8f4fb', 'primaryTextColor': '#0d1b2a', 'primaryBorderColor': '#00a8cc', 'lineColor': '#334155'}, 'flowchart': {'nodeSpacing': 25, 'rankSpacing': 50}}}%%
flowchart LR
    subgraph COL1["1. PENGGUNA & INPUT"]
        direction TB
        USR["Pengguna<br/>Sentuh & Bicara"]
        TTP["TTP223 Touch<br/>GPIO 19"]
        MIC["INMP441 Mic I2S<br/>GPIO 25, 26, 32"]
        DHT["DHT22 Sensor<br/>GPIO 4"]
        USR --> TTP
        USR --> MIC
    end

    subgraph COL2["2. KONTROLER & DAYA"]
        direction TB
        ESP["ESP32 DevKit<br/>(SILABS CP2102)<br/>Firmware XiaoZhi"]
        PWR["Power Supply<br/>LiPo 3.7V 500mAh<br/>+ TP4056 USB-C"]
        PWR -.-> ESP
    end

    subgraph COL3["3. CLOUD AI & OUTPUT"]
        direction TB
        subgraph CLD["XiaoZhi Cloud Gateway"]
            direction LR
            STT["STT<br/>Suara->Teks"] --> LLM["DeepSeek V4<br/>Persona + DHT22"] --> TTS["TTS<br/>Suara Indo"]
        end
        subgraph OUT["Output Hardware"]
            direction LR
            SPK["MAX98357A<br/>+ Speaker 2W<br/>GPIO 18,23,33"]
            OLED["OLED 0.96<br/>SSD1306 I2C<br/>GPIO 21, 22"]
            LED["LED RGB CC<br/>GPIO 13,14,27"]
        end
    end

    TTP --> ESP
    MIC --> ESP
    DHT --> ESP
    ESP -->|"Wi-Fi WebSocket"| STT
    TTS -.->|"Audio Balik"| ESP
    ESP --> SPK
    ESP --> OLED
    ESP --> LED

    classDef userStyle fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef inStyle fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef mcuStyle fill:#0d1b2a,stroke:#00d4ff,stroke-width:3px,color:#ffffff
    classDef pwrStyle fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#1e293b
    classDef cldStyle fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef outStyle fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#581c87

    class USR userStyle
    class TTP,MIC,DHT inStyle
    class ESP mcuStyle
    class PWR pwrStyle
    class STT,LLM,TTS cldStyle
    class SPK,OLED,LED outStyle
```

---

## 2. Mermaid Alur Kerja Sistem — Landscape 2 Baris 16:9 (Untuk Slide 7 PPT)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px', 'fontFamily': 'Arial', 'lineColor': '#334155'}, 'flowchart': {'nodeSpacing': 30, 'rankSpacing': 45}}}%%
flowchart TB
    subgraph ROW1["FASE 1: INISIALISASI & INPUT PENGGUNA"]
        direction LR
        S1(["1. Start<br/>Switch ON"]) --> S2["2. Koneksi Wi-Fi<br/>& XiaoZhi Ready"]
        S2 --> S3["3. Mode Idle<br/>OLED + Baca DHT22"]
        S3 --> S4{"4. Sentuh TTP223<br/>(Tap-to-Talk)?"}
        S4 -->|"Belum"| S3
    end

    subgraph ROW2["FASE 2: STREAMING, CLOUD AI & RESPON"]
        direction LR
        S5["5. Listening<br/>INMP441 + LED Biru"] --> S6["6. WebSocket<br/>Audio + Suhu DHT22"]
        S6 --> S7["7. XiaoZhi Cloud<br/>STT -> DeepSeek V4 -> TTS"]
        S7 --> S8["8. Responding<br/>Speaker + OLED + LED"]
    end

    S4 -->|"Ya"| S5
    S8 -.->|"Siap Lagi"| S3

    classDef startStyle fill:#0d1b2a,stroke:#00d4ff,stroke-width:2px,color:#ffffff
    classDef idleStyle fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a
    classDef decStyle fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    classDef actStyle fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef cldStyle fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef outStyle fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e

    class S1,S2 startStyle
    class S3 idleStyle
    class S4 decStyle
    class S5,S6 actStyle
    class S7 cldStyle
    class S8 outStyle
```

---

## 3. Mermaid Sequence Diagram — Ringkas & Terbaca (Pendukung Slide 7)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '17px', 'fontFamily': 'Arial'}}}%%
sequenceDiagram
    actor U as Pengguna
    participant HW as TTP223 + DHT22
    participant ESP as ESP32 CP2102
    participant AI as XiaoZhi + DeepSeek V4
    participant OUT as Speaker + OLED + RGB

    U->>HW: Sentuh TTP223 (Tap-to-Talk)
    HW->>ESP: Trigger GPIO 19 + Data Suhu
    ESP->>OUT: LED Biru + Animasi Mendengar
    U->>ESP: Tanya Suhu Ruangan (INMP441)
    ESP->>AI: Audio + DHT22 (27.3C, 68%)
    AI-->>ESP: Audio Jawaban Bahasa Indo
    ESP->>OUT: Putar Speaker + LED Hijau
    OUT-->>U: Jawab Suhu & Saran Hangat
```

---

## 4. Pemetaan Pin Hardware Asli vs Simulasi Wokwi (`diagram.json`)

File [`diagram.json`](file:///D:/Belajar/Semester%205/IOT/Project%20IOT/diagram.json) siap dipakai langsung di **Wokwi (`wokwi.com`)**. Karena Wokwi belum memiliki komponen bawaan untuk modul **INMP441**, **MAX98357A**, dan **TTP223**, simulasi menggunakan komponen pengganti yang secara logika/sinyal setara:

| Komponen AIRA Asli | Pin di ESP32 DevKit (CP2102) | Representasi di Wokwi `diagram.json` | Keterangan |
|---|---|---|---|
| **ESP32 DevKit (CP2102)** | Board utama | `wokwi-esp32-devkit-v1` | Board identik 30-pin |
| **OLED 0.96" SSD1306** | `SDA -> D21`, `SCL -> D22`, `VCC -> 3V3` | `board-ssd1306` | Sama persis (alamat `0x3c`) |
| **DHT22** | `SDA -> D4`, `VCC -> 3V3`, `GND -> GND` | `wokwi-dht22` | Sama persis (simulasi 27.3°C / 68%) |
| **LED RGB (Common Cathode)** | `R -> D13`, `G -> D14`, `B -> D27`, `COM -> GND` | `wokwi-rgb-led` + 3x `220Ω` resistor | Sama persis |
| **TTP223 Touch Sensor** | `OUT -> D19`, `VCC -> 3V3`, `GND -> GND` | `wokwi-pushbutton` (`D19` ke `GND`) | Simulasi pemicu *Tap-to-Talk* |
| **MAX98357A + Speaker 2W** | `BCLK -> D18`, `LRC -> D33`, `DIN -> D23` | `wokwi-buzzer` (`D18` ke `GND`) | Simulasi sinyal output audio |
| **INMP441 I2S Mic** | `WS -> D25`, `SCK -> D26`, `SD -> D32`, `L/R -> GND` | *(tidak ada di Wokwi bawaan)* | Ditulis di dokumentasi hardware asli |
| **LiPo 500mAh + TP4056 + Switch** | Power ke `VIN` / `3V3` regulator | *(ditenagai USB Wokwi)* | Power portabel pada rakitan fisik |

### Cara Export ke PPT Biar Tajam & Tidak Pecah:
1. Buka `https://mermaid.live` → tempel kode Mermaid dari blok di atas.
2. Klik **Actions → SVG** (paling tajam di PowerPoint/Canva — bisa diperbesar tanpa pecah!) atau **PNG (Hi-Res)**.
3. Karena orientasinya sudah **Landscape 16:9** dengan font `18px`, saat ditempel ke slide tinggal tarik penuh selebar slide — teks langsung terbaca jelas.
