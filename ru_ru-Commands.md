# 💻 Специализированный набор команд Brigadier (`/truesleep`)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Отказ от ответственности за исходный код**: Документация в этой Вики отражает **текущее состояние исходного кода в репозитории**, которое может включать недавние невыпущенные коммиты или разрабатываемые функции до публичных релизов на CurseForge и Modrinth.

---

## 🌳 Дерево иерархии команд

True Sleep предоставляет внутриигровой интерфейс команд `/truesleep` с автодополнением по Tab и двусторонней синхронизацией с файлом конфигурации.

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

## 📖 Справочник подкоманд и примеры

### 1. `/truesleep status`
Выводит текущие метрики ускорения времени и состояния всех игровых правил:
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
Запрашивает текущее значение любого параметра.
* **Синтаксис**: `/truesleep get virtual_tps`
* **Ответ сервера**: `[True Sleep] Time Speed (Virtual TPS): 1000 TPS`

---

### 3. `/truesleep set <setting> <value>`
Динамически обновляет правило и автоматически сохраняет изменения в `config/truesleep.json`.
* **Увеличить скорость времени до 250x ($5000\text{ TPS}$)**:
```
/truesleep set virtual_tps 5000
```
* **Разрешить сон в любое время суток (порог $0\text{ тиков}$)**:
```
/truesleep set sleep_threshold 0
```
* **Просыпаться в полдень ($6000\text{ тиков}$)**:
```
/truesleep set wake_time 6000
```
* **Отключить заморозку мобов**:
```
/truesleep set freeze_mobs false
```

---

### 4. `/truesleep reset`
Сбрасывает все настройки до значений по умолчанию и обновляет `truesleep.json`.

---

### 5. `/truesleep reload`
Перезагружает `config/truesleep.json` с диска и применяет новые значения к активному миру.
