# TERAS360 × ZeroHarm.tech
**Sistem Pemantauan Lingkungan Kerja, Gas Berbahaya & Proksi Logam Berat Terpadu Berbasis Industrial IoT untuk Kepatuhan K3 (Permenaker No. 5/2018) dan ISO 14001:2015**

[![Compliance](https://img.shields.io/badge/Compliance-ISO%2014001%3A2015%20%7C%20ISO%2045001-emerald)]()
[![Regulation](https://img.shields.io/badge/Regulasi-Permenaker%20No.%205%2F2018-blue)]()
[![Platform](https://img.shields.io/badge/Ecosystem-TERAS360%20%26%20ZeroHarm.tech-orange)]()
[![Protocol](https://img.shields.io/badge/IoT%20Protocol-RS485%20Modbus%20%7C%20MQTT%20TLS-slate)]()

---

## 1. Ringkasan Eksekutif & Ekosistem Sistem

Repositori ini berisi spesifikasi teknis (*Product Requirements Document*), rincian anggaran perangkat keras (*Bill of Materials*), arsitektur perangkat lunak *Web Dashboard*, serta rancangan kerangka penelitian untuk mengintegrasikan **TERAS360** (sistem akuisisi data lapangan 360 derajat / *edge telemetry node*) dengan platform **ZeroHarm.tech** (ekosistem manajemen K3, analitik kepatuhan regulasi, dan peringatan dini berbasis web).

### Tujuan Utama
1. **Perlindungan Keselamatan Pekerja (*Zero Harm*):** Pemantauan *real-time* terhadap 5 gas berbahaya/mudah terbakar ($\text{O}_2, \text{CO}, \text{H}_2\text{S}, \text{SO}_2, \text{LEL}$), kebisingan ($\text{dBA}$), pencahayaan ($\text{Lux}$), dan tekanan panas ($\text{ISBB/WBGT}$).
2. **Deteksi Dini & Manajemen Logam Berat:** Mengatasi keterbatasan sensor IoT terhadap logam berat (Arsen/$\text{As}$, Timbal/$\text{Pb}$, Kadmium/$\text{Cd}$, Merkuri/$\text{Hg}$) melalui pendekatan *hybrid*: pemantauan partikulat laser ($\text{PM}_{1.0}, \text{PM}_{2.5}, \text{PM}_{10}, \text{TSP}$) sebagai *real-time proxy* yang dipadukan dengan modul pencatatan hasil uji laboratorium terakreditasi KAN (metode *AAS/ICP*).
3. **Otomasi Audit ISO 14001:2015 & Regulasi Pemerintah:** Menyediakan *audit trail* berkelanjutan sesuai Klausul 9.1 ISO 14001:2015, Permenaker No. 5 Tahun 2018, dan pelaporan SIMPEL KLHK.

---

## 2. Product Requirements Document (PRD)

### 2.1 Arsitektur Alur Data (*End-to-End Pipeline*)

```text
[Sensor Array RS485 Modbus] 
       │ (2-Wire Shielded Twisted Pair)
       ▼
[TERAS360 Edge Node (ESP32-S3 Industrial + LiFePO4 Backup)]
       │ (MQTT over TLS / Ethernet / 4G LTE Cat-1)
       ▼
[Message Broker (EMQX / Mosquitto)] ──► [Rule Engine & Alerting (WA / Telegram / Sirine)]
       │
       ▼
[Backend API (Node.js / FastAPI)] ──► [Time-Series DB (TimescaleDB / InfluxDB)]
       │
       ▼
[ZeroHarm.tech Web Dashboard (Floor Plan, Real-Time Charts, Lab AAS/ICP, ISO Audit Export)]
```

### 2.2 Spesifikasi Parameter & Nilai Ambang Batas (NAB)

| Kategori | Parameter | Sensor / Metode | Acuan NAB (Permenaker 5/2018) | Respons Sistem ZeroHarm.tech |
| :--- | :--- | :--- | :--- | :--- |
| **5 Gas Industri** | Oksigen ($\text{O}_2$) | Elektrokimia RS485 | $19.5\% - 23.5\% \text{ Vol}$ | Alarm defisiensi/pengayaan $\text{O}_2$ |
| **5 Gas Industri** | Karbon Monoksida ($\text{CO}$) | Elektrokimia RS485 | Maks. $25 \text{ ppm}$ (8 jam) | Aktivasi relay sirine & notifikasi ERT |
| **5 Gas Industri** | Hidrogen Sulfida ($\text{H}_2\text{S}$) | Elektrokimia RS485 | Maks. $1.0 \text{ ppm}$ (8 jam) | Aktivasi relay sirine & evakuasi zona |
| **5 Gas Industri** | Sulfur Dioksida ($\text{SO}_2$) | Elektrokimia RS485 | Maks. $0.25 \text{ ppm}$ (PSD 15m) | Peringatan respirator & kontrol scrubber |
| **5 Gas Industri** | Gas Mudah Terbakar ($\text{LEL}$) | Catalytic / NDIR RS485 | Action Level $< 10\% \text{ LEL}$ | Pemutusan sumber api / alarm ledakan |
| **Proksi Logam Berat** | $\text{PM}_{2.5}, \text{PM}_{10}, \text{TSP}$ | Laser Scattering (SPS30) | Debu Total Maks. $10 \text{ mg/m}^3$ | *Early warning* aerosol pembawa $\text{As, Pb, Hg}$ |
| **Logam Berat Spesifik** | $\text{As, Pb, Cd, Hg}$ | Pompa Sampling + Uji Lab | $\text{As}: 0.01 \text{ mg/m}^3$, $\text{Pb}: 0.05 \text{ mg/m}^3$ | Pengingat jadwal sampling & arsip sertifikat lab |
| **Iklim Kerja** | Suhu, RH, $\text{ISBB (WBGT)}$ | SHT35 + PT100 Black Globe | Maks. $28.0^\circ\text{C}$ (Beban Sedang) | Rekomendasi siklus kerja-istirahat pekerja |
| **Faktor Fisik** | Kebisingan & Pencahayaan | SLM RS485 & Lux RS485 | Maks. $85 \text{ dBA}$ / Min. $300 \text{ Lux}$ | Instruksi APD (*Earplug*) & inspeksi lampu |

### 2.3 Fitur Utama Antarmuka Web (`ZeroHarm.tech`)
* **Interactive Floor Plan Mapping:** Denah digital area kerja interaktif dengan indikator status warna *real-time* (Hijau: Aman, Kuning: Waspada/Wajib APD, Merah: Bahaya Melewati NAB).
* **Multi-Channel Emergency Alerting:** Eskalasi peringatan otomatis melalui Sirine/Strobe Light lokal (via Relay pada node TERAS360), WhatsApp API, dan Telegram Bot.
* **Heavy Metal & Calibration Compliance Tracker:** Pencatatan hasil uji laboratorium logam berat (*AAS/ICP*) dan pengingat otomatis jadwal *Span Calibration* sensor gas setiap 3–6 bulan.
* **One-Click ISO 14001 Audit Export:** Generator laporan kepatuhan bulanan/triwulanan otomatis dalam format `.PDF` dan `.XLSX`.

---

## 3. Bill of Materials (BOM) & Estimasi Anggaran (Per 1 Unit Node TERAS360)

Estimasi biaya berdasarkan harga pasar komponen industri di Indonesia:

| No | Komponen | Spesifikasi Teknis | Qty | Opsi A: Prototipe / R&D | Opsi B: Industrial / Audit ISO |
| :-: | :--- | :--- | :-: | :---: | :---: |
| 1 | **Industrial IoT Gateway** | Waveshare ESP32-S3-ETH-8DI-8RO / KinCony (Isolated RS485) | 1 | Rp 1.250.000 | Rp 1.850.000 |
| 2 | **Modem Backup 4G LTE** | Industrial 4G DTU RS485 (SIM7600E + Antena Eksternal) | 1 | *(Opsional)* | Rp 1.150.000 |
| 3 | **Sensor Gas $\text{O}_2$** | Oxygen Gas Transmitter RS485 ($0-25\% \text{ Vol}$) | 1 | Rp 1.800.000 | Rp 4.500.000 |
| 4 | **Sensor Gas $\text{CO}$** | Carbon Monoxide Transmitter RS485 ($0-500 \text{ ppm}$) | 1 | Rp 1.800.000 | Rp 4.500.000 |
| 5 | **Sensor Gas $\text{H}_2\text{S}$** | Hydrogen Sulfide Transmitter RS485 ($0-100 \text{ ppm}$) | 1 | Rp 2.100.000 | Rp 4.800.000 |
| 6 | **Sensor Gas $\text{SO}_2$** | Sulfur Dioxide Transmitter RS485 ($0-20 \text{ ppm}$) | 1 | Rp 3.300.000 | Rp 7.500.000 |
| 7 | **Sensor Gas $\text{LEL}$** | Combustible Gas Transmitter RS485 ($0-100\% \text{ LEL}$) | 1 | Rp 2.200.000 | Rp 5.500.000 |
| 8 | **Sensor Partikulat Debu** | Sensirion SPS30 / Industrial PM2.5-PM10 RS485 | 1 | Rp 650.000 | Rp 2.200.000 |
| 9 | **Sensor Kebisingan** | Industrial Sound Level Meter RS485 ($30-130 \text{ dBA}$) | 1 | Rp 1.150.000 | Rp 1.150.000 |
| 10 | **Sensor Pencahayaan** | Waterproof Ambient Light Sensor RS485 ($0-200.000 \text{ Lux}$) | 1 | Rp 350.000 | Rp 350.000 |
| 11 | **Sensor Suhu & RH** | Industrial SHT35/SHT40 Probe Waterproof RS485 | 1 | Rp 350.000 | Rp 350.000 |
| 12 | **Sensor Radiasi (ISBB)** | PT100 3-Wire + Black Globe 150mm + Modul PT100-RS485 | 1 | Rp 450.000 | Rp 650.000 |
| 13 | **Power Supply & UPS DC** | Mean Well HDR-60-24 (24V DC) + Baterai LiFePO4 12.8V 6Ah | 1 | Rp 730.000 | Rp 930.000 |
| 14 | **Panel Box & Alarm Lokal** | Box Outdoor IP65/IP66, Filter PTFE, Sirine Strobe 24V, Kabel RS485 | 1 | Rp 1.050.000 | Rp 1.850.000 |
| | **TOTAL ESTIMASI PER NODE** | | | **Rp 17.180.000** | **Rp 37.280.000** |

> **Catatan Efisiensi:** Penggunaan *Multi-Gas Transmitter 4-in-1* ($\text{O}_2, \text{CO}, \text{H}_2\text{S}, \text{LEL}$) dalam satu unit *explosion-proof* ditambah 1 sensor $\text{SO}_2$ terpisah dapat menghemat biaya pengadaan serta menyederhanakan jalur kabel RS485.

---

## 4. Arsitektur Tampilan Web Dashboard (`ZeroHarm.tech`)

Struktur antarmuka pengguna (*UI/UX*) pada platform web dirancang dalam 4 modul utama yang responsif:

1. **Header & Telemetry Control Bar:**
   * Indikator status koneksi *MQTT Broker* (*real-time latency*), pemilih titik *Node* area kerja, tombol **Simulasi Alarm NAB** (untuk pengujian sistem tanggap darurat), dan tombol **Ekspor Laporan Audit ISO**.
2. **Grid Pemantauan 5 Gas & Faktor Lingkungan Kerja:**
   * Kartu indikator individual dengan *progress bar* dinamis terhadap Nilai Ambang Batas (NAB), kode warna status otomatis, serta kalkulasi indeks tekanan panas ($\text{ISBB/WBGT}$).
3. **Peta Digital Sebaran Sensor (*Floor Plan*) & Grafik Tren Historis:**
   * Visualisasi tata letak zona kerja industri (*Smelting, Acid Plant, Anode Furnace, Material Mixing*) lengkap dengan pin status interaktif yang terhubung ke grafik *time-series* (`Chart.js` / `TimescaleDB`).
4. **Modul Kepatuhan Logam Berat & Log Kalibrasi:**
   * Tabel terintegrasi untuk mengunggah hasil uji laboratorium *AAS/ICP* (Arsen, Timbal, Kadmium, Merkuri) serta jadwal kalibrasi berkala sensor gas.

---

## 5. Rekomendasi Judul Tesis / Penelitian Akademik

Berikut adalah pilihan judul tesis yang dirancang dengan mengaitkan perangkat keras **TERAS360** dan platform **ZeroHarm.tech**, disesuaikan dengan fokus bidang keilmuan Anda:

### A. Fokus Teknik Elektro, Instrumentasi & Sistem IoT
1. **"Rancang Bangun Sistem Pemantauan Multi-Gas Berbahaya dan Kualitas Lingkungan Kerja Berbasis Industrial IoT (TERAS360) dengan Protokol RS485 Modbus dan Platform Analitik ZeroHarm.tech"**
2. **"Implementasi Arsitektur Edge-to-Cloud pada Sistem TERAS360 dan ZeroHarm.tech untuk Deteksi Dini Bahaya Gas Beracun dan Partikulat Aerosol di Industri Peleburan Logam"**
3. **"Optimasi Akurasi dan Keandalan Transmisi Data Multi-Sensor Lingkungan Kerja pada Sistem TERAS360 Menggunakan Komunikasi Hybrid Ethernet-4G untuk Mendukung Kepatuhan ISO 14001:2015"**

### B. Fokus Keselamatan dan Kesehatan Kerja (K3 / HSE) & Teknik Lingkungan
4. **"Integrasi Pemantauan Real-Time TERAS360 dan Platform ZeroHarm.tech sebagai Sistem Peringatan Dini Paparan Gas Berbahaya dan Proksi Partikulat Logam Berat dalam Pencegahan Kecelakaan Kerja"**
5. **"Evaluasi Efektivitas Sistem Pemantauan Lingkungan Kerja Berbasis IoT (TERAS360 – ZeroHarm.tech) terhadap Pemenuhan Nilai Ambang Batas (Permenaker No. 5 Tahun 2018) dan Kesiapan Audit ISO 14001:2015"**
6. **"Pengembangan Model Pemantauan Hibrida Kualitas Udara Kerja untuk Mitigasi Risiko Paparan Gas Asam dan Logam Berat (Arsen dan Timbal) Menggunakan Ekosistem TERAS360 dan ZeroHarm.tech"**

### C. Fokus Sistem Informasi, Rekayasa Perangkat Lunak & Data Analytics
7. **"Perancangan Sistem Informasi Manajemen K3 dan Kepatuhan Lingkungan Berbasis Web (ZeroHarm.tech) Terintegrasi Perangkat IoT TERAS360 Menggunakan Time-Series Database"**
8. **"Pengembangan Sistem Pendukung Keputusan (Decision Support System) Peringatan Dini Bahaya Lingkungan Kerja Berbasis Telemetri IoT TERAS360 pada Platform ZeroHarm.tech"**

---

## 6. Roadmap Implementasi

- [x] **Fase 1:** Perancangan PRD, pemilihan sensor industri RS485, dan desain prototipe UI/UX Dashboard `ZeroHarm.tech`.
- [ ] **Fase 2:** Perakitan perangkat keras *Node* `TERAS360` (ESP32-S3 + Modbus RTU) dan pengujian pembacaan *register* sensor.
- [ ] **Fase 3:** Pengujian akurasi sensor gas menggunakan *Calibration Gas Cylinder* bersertifikat & integrasi *MQTT Broker* ke *Time-Series Database*.
- [ ] **Fase 4:** Uji coba lapangan (*Pilot Testing*) di area kerja kritis serta validasi laporan audit ISO 14001:2015.
