# 💻 Suite de Commandes Brigadier (`/truesleep`)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Avertissement concernant le code source du dépôt** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, qui peut inclure des commits récents non publiés ou des fonctionnalités en cours de développement avant les versions publiques sur CurseForge et Modrinth.

---

## 🌳 Arborescence des Commandes

True Sleep intègre une suite de commandes `/truesleep` avec complétion automatique par tabulation et synchronisation bidirectionnelle avec la configuration.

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

## 📖 Référence des Sous-Commandes & Exemples

### 1. `/truesleep status`
Affiche en direct les métriques du moteur temporel et l'état des GameRules :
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
Consulte la valeur actuelle de n'importe quel paramètre.
* **Syntaxe** : `/truesleep get virtual_tps`
* **Réponse** : `[True Sleep] Time Speed (Virtual TPS): 1000 TPS`

---

### 3. `/truesleep set <setting> <value>`
Modifie une règle en direct et enregistre automatiquement les changements dans `config/truesleep.json`.
* **Passer la vitesse à 250x ($5000\text{ TPS}$)** :
```
/truesleep set virtual_tps 5000
```
* **Autoriser le sommeil à toute heure (seuil à $0\text{ tick}$)** :
```
/truesleep set sleep_threshold 0
```
* **Se réveiller à midi ($6000\text{ ticks}$)** :
```
/truesleep set wake_time 6000
```
* **Désactiver le gel des monstres** :
```
/truesleep set freeze_mobs false
```

---

### 4. `/truesleep reset`
Restaure tous les paramètres aux valeurs d'origine et synchronise `truesleep.json`.

---

### 5. `/truesleep reload`
Recharge `config/truesleep.json` depuis le disque et applique les valeurs aux règles du monde.
