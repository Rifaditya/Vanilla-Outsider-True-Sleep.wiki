# 🏷️ API & Ekstensi Tag Berbasis Data

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Pemberitahuan Sumber Repositori**: Dokumentasi dalam Wiki ini mencerminkan **kondisi kode sumber terkini dalam repositori**, yang mungkin mencakup komit terbaru yang belum dirilis atau fitur dalam pengembangan sebelum rilis publik di CurseForge dan Modrinth.

---

## 📦 Sistem Tag Berbasis Data

Pembuat datapack dan pengembang mod addon dapat menyesuaikan perilaku mesin dan entitas tanpa menulis kode Java.

---

### 1. Tag Mesin yang Diakselerasi (`#truesleep:accelerated_machines`)
* **Lokasi Berkas Tag**: `data/truesleep/tags/block_entity_type/accelerated_machines.json`
* **Tujuan**: Mendeklarasikan tipe blok entitas yang menerima akselerasi multi-tick saat tidur.

```json
{
  "replace": false,
  "values": [
    "minecraft:furnace",
    "minecraft:blast_furnace",
    "minecraft:smoker",
    "minecraft:brewing_stand",
    "minecraft:campfire",
    "minecraft:soul_campfire",
    "minecraft:beehive",
    "mymod:custom_smelter",
    "mymod:alloy_forge"
  ]
}
```

---

### 2. Tag Mob Pekerja (`#truesleep:worker_mobs`)
* **Lokasi Berkas Tag**: `data/truesleep/tags/entity_type/worker_mobs.json`
* **Tujuan**: Mendeklarasikan tipe entitas yang diatur oleh GameRule `truesleep:freeze_workers` alih-alih `freeze_mobs`.

```json
{
  "replace": false,
  "values": [
    "minecraft:allay",
    "minecraft:villager",
    "mymod:goblin_trader"
  ]
}
```

---

## 💻 Hook Java untuk Pengembang

### 1. Aksesor Statis `TimeWarpManager`
```java
import net.vanillaoutsider.truesleep.logic.TimeWarpManager;

// Check if world time is currently accelerating
boolean isWarping = TimeWarpManager.get().isWarping();

// Get current time stride multiplier
long stride = TimeWarpManager.get().getStride();
```

### 2. Antarmuka Penuaan Efek Ramuan
```java
import net.vanillaoutsider.truesleep.MobEffectInstanceExtensions;

MobEffectInstance effect = mob.getEffect(MobEffects.REGENERATION);
if (effect != null) {
    ((MobEffectInstanceExtensions) effect).truesleep$ageEffect(skipTicks);
}
```
