# ⏱️ Vanilla Outsider: Tidur Nyata (True Sleep) Wiki

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

<div align="center">

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Time_Warp_Engine-blue?style=for-the-badge" alt="Time Warp Engine">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&logo=openjdk" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL%20v1.0-blue?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.2+-brightgreen?style=for-the-badge&logo=minecraft" alt="Minecraft 26.2+">
</p>

</div>

---

> 📌 **Pemberitahuan Sumber Repositori**: Dokumentasi dalam Wiki ini mencerminkan **kondisi kode sumber terkini dalam repositori**, yang mungkin mencakup komit terbaru yang belum dirilis atau fitur dalam pengembangan sebelum rilis publik di CurseForge dan Modrinth.

---

## 🧭 Portal Dokumentasi Utama

Selamat datang di dokumentasi teknis resmi **Vanilla Outsider: True Sleep (Tidur Nyata)**, mod simulasi dunia mutakhir yang dikembangkan di bawah filosofi desain **Vanilla Outsider (VO)**.

Dalam Minecraft vanilla, tidur melompati malam secara instan dengan memajukan jam dunia dari senja ke fajar dalam 0 tick (dengan transisi layar gelap $100\text{ tick}$). Meski praktis, hal ini seketika menghentikan simulasi dunia di latar belakang: tungku membeku di tengah peleburan, tanaman dan bayi hewan berhenti tumbuh, dan ramuan berhenti diseduh.

**True Sleep menggantikan lompatan instan dengan mesin akselerasi tick server yang sangat mulus dan berkelanjutan (Time Warp)**. Waktu berakselerasi lancar hingga kecepatan 50x–250x sembari menjaga seluruh dunia tetap aktif, lengkap dengan akselerasi mesin, penuaan biologis peternakan, dan pergerakan langit sinematik yang memukau.

---

## 🌟 Matriks Subsistem Inti

| Subsistem | Deskripsi Teknis | Halaman Rujukan |
| :--- | :--- | :--- |
| **⚡ Mesin Time Warp & Akselerasi Tick** | Menskalakan tick rate server dan time stride secara dinamis ($20\text{ hingga }100{,}000\text{ Virtual TPS}$) dengan perlambatan 15-tick yang mulus. | [[Mesin Time Warp & Akselerasi Tick|id_id-Time-Warp-and-Tick-Acceleration]] |
| **🔥 Akselerasi Mesin & Hopper** | Memproses multi-tick untuk tungku, pengasap, alat ramuan, sarang lebah, dan hopper yang terhubung agar sejalan dengan kecepatan warp. | [[Akselerasi Mesin & Hopper|id_id-Machine-and-Hopper-Acceleration]] |
| **🐑 Stasis Mob & Penuaan Biologis Peternakan** | Membekukan pergerakan mob berbahaya sembari tetap mensimulasikan pertumbuhan anakan hewan, pengeluaran telur, dan domba memakan rumput. | [[Stasis Mob & Penuaan Biologis Peternakan|id_id-Mob-Stasis-and-Biological-Aging]] |
| **🥖 Pengurasan Lapar Tidur & Imunitas Tenggelam** | Mensimulasikan pembakaran kalori alami saat tidur (batas aman di $6\text{ poin kelaparan}$) dan stasis pernapasan di bawah air. | [[Pengurasan Lapar Tidur & Imunitas Tenggelam|id_id-Sleep-Hunger-and-Drown-Immunity]] |
| **🌌 Penghalusan Langit & Sinematik Klien** | Menghapus layar hitam tidur dan menerapkan interpolasi sudut ($0.35\text{ faktor}$) untuk memperindah pergerakan matahari dan bulan. | [[Penghalusan Langit & Sinematik Klien|id_id-Celestial-Sky-and-Client-Cinematics]] |
| **🎛️ GameRules Dinamis Bernamespace** | Aturan permainan yang dapat dikonfigurasi penuh pada `truesleep:config` dan aturan unfreeze per-mob pada `truesleep:mob_settings`. | [[Referensi GameRules Bernamespace|id_id-GameRules]] |
| **💻 Perintah Brigadier Khusus** | Rangkaian perintah `/truesleep` lengkap (`status`, `get`, `set`, `reset`, `reload`) dengan otorisasi operator. | [[Rangkaian Perintah Brigadier (/truesleep)|id_id-Commands]] |
| **⚙️ GUI Konfigurasi & ModMenu** | Konfigurasi JSON (`truesleep.json`), layar konfigurasi Cloth Config, dan kemampuan hot-reload. | [[Konfigurasi & Antarmuka Grafis (GUI)|id_id-Configuration]] |
| **🏷️ Ekstensi Tag Berbasis Data** | Tag datapack yang dapat diperluas: `#truesleep:accelerated_machines` dan `#truesleep:worker_mobs`. | [[API & Tag Berbasis Data|id_id-API-and-Tags]] |

---

## 🚀 Panduan Memulai Cepat & Bertahan Hidup

### 1. Langkah Pemasangan
1. Pasang **[Fabric Loader](https://fabricmc.net/)** (`>=0.16.10`).
2. Unduh `vanilla-outsider-true-sleep-1.3.22+26.2.jar` (atau versi yang sesuai).
3. Pastikan pustaka wajib **Dasik Library** (`>=1.8.0`) telah terpasang di folder `.minecraft/mods`.
4. Jalankan Minecraft menggunakan **Java 25+** (atau Java 21 untuk 1.21.x / Java 17 untuk 1.20.1).

### 2. Penggunaan di Dalam Game
1. Klik kanan pada tempat tidur saat waktu mencapai `12542 ticks` (matahari terbenam/malam).
2. Alih-alih layar hitam pekat, Anda tetap berada di dunia menyaksikan malam melintas dalam time-lapse sinematik yang memukau!
3. Saksikan bulan dan bintang melintas di langit sementara tungku Anda melebur bijih besi dengan kecepatan super.
4. Bangun tepat saat matahari terbit (`0 ticks`) dengan segar dan siap berpetualang.

---

## 📚 Indeks Navigasi Wiki Lengkap

```
True Sleep Wiki Root
├── 🧭 Compatibility & Lifecycle
│   ├── [[Kompatibilitas Versi & Matriks Siklus Hidup|id_id-Version-Compatibility]]
│   ├── [[Panduan Pengembang & Kompilasi Gradle|id_id-Developer-Setup-and-Building]]
│   └── [[Pemecahan Masalah & Tanya Jawab (FAQ)|id_id-Troubleshooting-and-FAQ]]
├── 🎮 Core Gameplay Mechanics
│   ├── [[Mesin Time Warp & Akselerasi Tick|id_id-Time-Warp-and-Tick-Acceleration]]
│   ├── [[Akselerasi Mesin & Hopper|id_id-Machine-and-Hopper-Acceleration]]
│   ├── [[Stasis Mob & Penuaan Biologis Peternakan|id_id-Mob-Stasis-and-Biological-Aging]]
│   ├── [[Pengurasan Lapar Tidur & Imunitas Tenggelam|id_id-Sleep-Hunger-and-Drown-Immunity]]
│   └── [[Penghalusan Langit & Sinematik Klien|id_id-Celestial-Sky-and-Client-Cinematics]]
├── 🎛️ Administration & Configuration
│   ├── [[Referensi GameRules Bernamespace|id_id-GameRules]]
│   ├── [[Rangkaian Perintah Brigadier (/truesleep)|id_id-Commands]]
│   ├── [[Konfigurasi & Antarmuka Grafis (GUI)|id_id-Configuration]]
│   └── [[API & Tag Berbasis Data|id_id-API-and-Tags]]
└── 💻 Technical Architecture
    ├── [[Arsitektur & Analisis Mixin|id_id-Architecture-and-Mixins]]
    └── [[Penghalusan Langit & Sinematik Klien|id_id-Celestial-Sky-and-Client-Cinematics]]
```

---

## 📜 Kredit & Lisensi

* **Arsitek & Pengembang Utama**: **Dasik (Rifaditya)**
* **Koleksi**: **Vanilla Outsider (VO)**
* **Lisensi**: [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
