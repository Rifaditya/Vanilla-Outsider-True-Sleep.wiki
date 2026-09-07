# 💻 Suite de Comandos Brigadier (`/truesleep`)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes no publicadas o características en desarrollo antes de los lanzamientos públicos en CurseForge y Modrinth.

---

## 🌳 Jerarquía del Árbol de Comandos

True Sleep incluye una suite completa de comandos bajo `/truesleep` con autocompletado por tabulador y sincronización bidireccional con el archivo de configuración.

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

## 📖 Referencia de Subcomandos y Ejemplos

### 1. `/truesleep status`
Muestra diagnósticos en vivo de la curvatura temporal y el estado de todas las GameRules:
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
Consulta el valor actual de cualquier parámetro.
* **Sintaxis**: `/truesleep get virtual_tps`
* **Respuesta**: `[True Sleep] Time Speed (Virtual TPS): 1000 TPS`

---

### 3. `/truesleep set <setting> <value>`
Actualiza una GameRule de forma dinámica y guarda el cambio automáticamente en `config/truesleep.json`.
* **Aumentar la velocidad temporal a 250x ($5000\text{ TPS}$)**:
```
/truesleep set virtual_tps 5000
```
* **Permitir dormir a cualquier hora (umbral de $0\text{ ticks}$)**:
```
/truesleep set sleep_threshold 0
```
* **Despertar al mediodía ($6000\text{ ticks}$)**:
```
/truesleep set wake_time 6000
```
* **Desactivar la congelación de criaturas**:
```
/truesleep set freeze_mobs false
```

---

### 4. `/truesleep reset`
Restaura todos los parámetros a sus valores iniciales y sincroniza `truesleep.json`.

---

### 5. `/truesleep reload`
Recarga `config/truesleep.json` desde el disco y aplica los valores a las GameRules del mundo actual.
