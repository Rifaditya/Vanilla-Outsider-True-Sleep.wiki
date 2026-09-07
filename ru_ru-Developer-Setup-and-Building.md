# 🛠️ Руководство по настройке среды разработчика и сборке в Gradle

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Отказ от ответственности за исходный код**: Документация в этой Вики отражает **текущее состояние исходного кода в репозитории**, которое может включать недавние невыпущенные коммиты или разрабатываемые функции до публичных релизов на CurseForge и Modrinth.

---

## 🏗️ Необходимое программное обеспечение

Для сборки True Sleep из исходного кода требуются следующие инструменты:

1. **Java Development Kit (JDK)**: JDK 25 или выше (например, Eclipse Temurin 25 или GraalVM 25).
2. **Git**: Версия 2.40+.
3. **IDE**: IntelliJ IDEA 2026.1+ или VS Code с Java Extension Pack.

---

## 📥 Клонирование репозитория

```bash
git clone https://github.com/Rifaditya/Vanilla-Outsider-True-Sleep.git
cd Vanilla-Outsider-True-Sleep
```

---

## 🔨 Инструкции по сборке Gradle

True Sleep использует Fabric Loom с Gradle 9.3+ и собирается в режиме `--no-daemon`.

### 1. Компиляция и сборка JAR-архива
```bash
./gradlew build --no-daemon
```
Скомпилированные файлы мода и исходников появятся в каталоге `build/libs/`:
* `vanilla-outsider-true-sleep-1.3.22+26.2.jar`
* `vanilla-outsider-true-sleep-1.3.22+26.2-sources.jar`

### 2. Запуск автономных (Headless) тестов
```bash
./gradlew test --no-daemon
```

### 3. Запуск тестового клиента
```bash
./gradlew runClient --no-daemon
```

### 4. Запуск тестового выделенного сервера
```bash
./gradlew runServer --no-daemon
```

---

## 📐 Архитектурная карта проекта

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
