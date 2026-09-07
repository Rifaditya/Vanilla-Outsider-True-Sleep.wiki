# 🛠️ Penyiapan Lingkungan Pengembang & Panduan Kompilasi Gradle

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Pemberitahuan Sumber Repositori**: Dokumentasi dalam Wiki ini mencerminkan **kondisi kode sumber terkini dalam repositori**, yang mungkin mencakup komit terbaru yang belum dirilis atau fitur dalam pengembangan sebelum rilis publik di CurseForge dan Modrinth.

---

## 🏗️ Prasyarat Lingkungan Pengembangan

Membangun True Sleep dari kode sumber memerlukan toolchain berikut:

1. **Java Development Kit (JDK)**: JDK 25 atau lebih tinggi (misalnya Eclipse Temurin 25 atau GraalVM 25).
2. **Git**: Versi 2.40+.
3. **IDE**: IntelliJ IDEA 2026.1+ atau VS Code dengan Java Extension Pack.

---

## 📥 Mengkloning Repositori

```bash
git clone https://github.com/Rifaditya/Vanilla-Outsider-True-Sleep.git
cd Vanilla-Outsider-True-Sleep
```

---

## 🔨 Panduan Kompilasi Gradle

True Sleep menggunakan Fabric Loom dengan Gradle 9.3+ dan aturan build tanpa daemon (`--no-daemon`).

### 1. Kompilasi dan Pemaketan JAR
```bash
./gradlew build --no-daemon
```
Berkas JAR mod dan JAR sumber akan dihasilkan di folder `build/libs/`:
* `vanilla-outsider-true-sleep-1.3.22+26.2.jar`
* `vanilla-outsider-true-sleep-1.3.22+26.2-sources.jar`

### 2. Menjalankan Pengujian Unit Headless
```bash
./gradlew test --no-daemon
```

### 3. Meluncurkan Klien Pengembangan
```bash
./gradlew runClient --no-daemon
```

### 4. Meluncurkan Server Khusus Pengembangan
```bash
./gradlew runServer --no-daemon
```

---

## 📐 Peta Struktur Proyek

```
Vanilla-Outsider-True-Sleep/
├── build.gradle                 # Loom build script (Java 25 release)
├── gradle.properties            # Target Minecraft & mod versions
├── src/main/java/net/vanillaoutsider/truesleep/
│   ├── TrueSleep.java           # Entrypoint & ModVersionGuard init
│   ├── TrueSleepTags.java       # Datapack tag constants
│   ├── command/
│   │   └── TrueSleepCommand.java# Brigadier /truesleep command tree
│   ├── config/
│   │   ├── TrueSleepRules.java  # Namespaced GameRule definitions
│   │   ├── TrueSleepConfig.java # GSON JSON config persistence
│   │   ├── ClothConfigScreenHelper.java # Cloth Config GUI builder
│   │   └── ModMenuIntegration.java      # ModMenu API integration
│   ├── logic/
│   │   ├── TimeWarpManager.java        # Hyperspace acceleration engine
│   │   ├── BiologicalStasisHelper.java # Farm aging math & potion aging
│   │   ├── SleepHungerHelper.java      # Sleep hunger exhaustion math
│   │   └── QuietClockManager.java      # World clock interfaces
│   ├── mixin/
│   │   ├── BedRuleMixin.java           # Bed threshold override
│   │   ├── EntityMixin.java            # Drown immunity pulmonary stasis
│   │   ├── LevelMixin.java             # Machine & hopper tick multiplier
│   │   ├── LivingEntityMixin.java      # Active potion effect aging
│   │   ├── MobEffectInstanceMixin.java # Cascade duration decrement
│   │   ├── MobMixin.java               # Mob freeze & aging bridge
│   │   ├── ServerLevelMixin.java       # Sleep suppression & warp hook
│   │   └── VibrationSystemListenerMixin.java # Warden vibration mute
│   └── mixin/client/
│       ├── HudMixin.java               # Sleep black fade cancellation
│       └── SkyRendererMixin.java       # Angular celestial sky lerp
└── src/main/resources/
    ├── fabric.mod.json          # Mod metadata & dependencies
    ├── truesleep.mixins.json    # Common mixin configuration
    ├── truesleep.client.mixins.json # Client mixin configuration
    └── data/truesleep/tags/     # Machine & worker mob tags
```
