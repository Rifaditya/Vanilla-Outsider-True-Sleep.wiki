# 💻 Rangkaian Perintah Brigadier Khusus (`/truesleep`)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Pemberitahuan Sumber Repositori**: Dokumentasi dalam Wiki ini mencerminkan **kondisi kode sumber terkini dalam repositori**, yang mungkin mencakup komit terbaru yang belum dirilis atau fitur dalam pengembangan sebelum rilis publik di CurseForge dan Modrinth.

---

## 🌳 Hierarki Pohon Perintah

True Sleep mencakup rangkaian perintah lengkap di bawah `/truesleep` dengan pelengkapan otomatis tombol Tab dan sinkronisasi konfigurasi dua arah.

```
/truesleep
├── [no args]
├── help
├── status
├── get <setting>
├── set <setting> <value> [Permission Level 2]
├── reset [Permission Level 2]
└── reload [Permission Level 2]
```

---

## 📖 Referensi Sub-Perintah & Contoh Praktis

### 1. `/truesleep status`
Menampilkan metrik waktu nyata mesin time warp dan status GameRules aktif:
```
=== True Sleep Live Status ===
• Warp State: ACTIVE (Accelerating)
• Current Stride: 20x
• Performance Limit (Engine TPS): 50 TPS
• Time Speed (Virtual TPS): 1000 TPS
• Sleep Threshold: 12542 ticks (Night Start)
• Wake Time: 0 ticks (Sunrise)
• Freeze Mobs: ON
• Freeze Villagers: OFF
• Drown Immunity: ON
• Accelerate Machines: ON
• Accelerate Hoppers: ON
• Biological Farm Aging: ON
• Sleep Hunger Drain: ON
```

---

### 2. `/truesleep get <setting>`
Menanyakan nilai terkini dari pengaturan apa pun.
* **Sintaks**: `/truesleep get virtual_tps`
* **Tanggapan**: `[True Sleep] Time Speed (Virtual TPS): 1000 TPS`

---

### 3. `/truesleep set <setting> <value>`
Memperbarui GameRule secara dinamis dan menyimpannya langsung ke `config/truesleep.json`.
* **Meningkatkan kecepatan waktu ke 250x ($5000\text{ TPS}$)**:
```
/truesleep set virtual_tps 5000
```
* **Mengizinkan tidur sepanjang hari (ambang $0\text{ tick}$)**:
```
/truesleep set sleep_threshold 0
```
* **Mengatur bangun saat siang hari ($6000\text{ tick}$)**:
```
/truesleep set wake_time 6000
```
* **Menonaktifkan pembekuan mob**:
```
/truesleep set freeze_mobs false
```

---

### 4. `/truesleep reset`
Mengembalikan semua pengaturan ke bawaan dan menyinkronkan `truesleep.json`.

---

### 5. `/truesleep reload`
Memuat ulang `config/truesleep.json` dari disk dan menerapkannya ke GameRules dunia aktif.
