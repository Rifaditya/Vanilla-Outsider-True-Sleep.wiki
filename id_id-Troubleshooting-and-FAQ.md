# ❓ Pemecahan Masalah & Tanya Jawab (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Pemberitahuan Sumber Repositori**: Dokumentasi dalam Wiki ini mencerminkan **kondisi kode sumber terkini dalam repositori**, yang mungkin mencakup komit terbaru yang belum dirilis atau fitur dalam pengembangan sebelum rilis publik di CurseForge dan Modrinth.

---

## 🔍 Masalah Umum & Solusi Pemecahan

### Q1: Malam masih terasa lambat berlalu. Bagaimana mempercepatnya?
* **Jawaban**: Naikkan nilai **Virtual TPS** (`Kecepatan Waktu`).
  Gunakan perintah: `/truesleep set virtual_tps 5000` (atau sesuaikan di Cloth Config).
  * **JANGAN** menaikkan `engine_tps` untuk mempercepat malam; pertahankan `engine_tps` antara 40–60 agar CPU tidak bekerja lebih keras dari yang diperlukan.

---

### Q2: Mengapa penduduk desa saya tidak bergerak saat senja?
* **Jawaban**: Penduduk desa dan allay tidak dibekukan secara default (`freeze_workers: false`). Jika mereka berhenti bergerak, pastikan `truesleep:freeze_workers` bernilai `false`.

---

### Q3: Mesin mod teknologi saya tidak bertambah cepat saat tidur.
* **Jawaban**: True Sleep otomatis mendeteksi pola umum (`furnace`, `smelter`, `generator`, `crusher`, `alloy`). Untuk blok kustom dengan nama berbeda, tambahkan ID ke tag datapack `#truesleep:accelerated_machines`. Lihat [[API & Tag Berbasis Data|id_id-API-and-Tags]]。

---

### Q4: Bisakah pemain tidur saat badai petir di siang hari?
* **Jawaban**: Tentu saja! Logika vanilla mengizinkan tidur saat badai petir tanpa memandang waktu. True Sleep akan mempercepat badai dan mencerahkan cuaca saat bangun.

---

### Q5: Apakah True Sleep bekerja di server multiplayer khusus (Dedicated Server)?
* **Jawaban**: Sangat mendukung. Dalam multiplayer, True Sleep aktif ketika jumlah pemain tidur mencukupi (berdasarkan `playersSleepingPercentage`). Semua pemain di server akan menikmati pergerakan waktu sinematik bersama-sama!
