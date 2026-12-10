# ⏱️ Vanilla Outsider: Wahrer Schlaf (True Sleep) Wiki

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

> 📌 **Hinweis zum Quellcode des Repositorys**: Die Dokumentation in diesem Wiki spiegelt den **aktuellen Quellcode-Zustand im Repository** wider, der neuere, unveröffentlichte Commits oder Entwicklungsfunktionen vor den öffentlichen Release-Builds auf CurseForge und Modrinth enthalten kann.

---

## 🧭 Haupt-Dokumentationsportal

Willkommen zur offiziellen technischen Dokumentation von **Vanilla Outsider: True Sleep (Wahrer Schlaf)**, einer fortschrittlichen Weltsimulations-Modifikation, entwickelt im Rahmen der Designphilosophie **Vanilla Outsider (VO)**.

Im Standard-Minecraft überspringt das Schlafen die Nacht augenblicklich, indem die Weltzeit in 0 Ticks von der Dämmerung auf den Morgen vorspringt ($100\text{ Ticks}$ Ausblendung). Dies ist zwar bequem, stoppt jedoch abrupt jegliche Weltsimulation im Hintergrund: Öfen frieren mitten im Schmelzvorgang ein, Feldfrüchte und Tierbabys pausieren ihr Wachstum, und Tränke brauen nicht weiter.

**True Sleep ersetzt das abrupte Überspringen durch eine extrem geschmeidige, kontinuierliche Server-Tick-Beschleunigungs-Engine (Time Warp)**. Die Zeit beschleunigt sich stufenlos auf das 50- bis 250-Fache, während die lebendige Welt vollständig aktiv bleibt – inklusive Maschinenbeschleunigung, biologischer Farmalterung und nahtloser Himmelskörper-Kinematik.

---

## 🌟 Kern-Subsystem-Matrix

| Subsystem | Technische Beschreibung | Referenzseite |
| :--- | :--- | :--- |
| **⚡ Zeitraffer-Engine & Tick-Beschleunigung** | Skaliert die Server-Tickrate und den Zeitschritt dynamisch ($20\text{ bis }100{,}000\text{ Virtual TPS}$) mit sanfter 15-Tick-Verlangsamung. | [[Zeitraffer-Engine & Tick-Beschleunigung|de_de-Time-Warp-and-Tick-Acceleration]] |
| **🔥 Maschinen- & Trichter-Beschleunigung** | Führt Multi-Ticks auf Öfen, Räucheröfen, Brauständen, Bienenstöcken und Trichtern aus, um mit dem Zeitraffer mitzuhalten. | [[Maschinen- & Trichter-Beschleunigung|de_de-Machine-and-Hopper-Acceleration]] |
| **🐑 Mob-Stasis & Biologische Farmalterung** | Pausiert die Wegfindung feindlicher Kreaturen und simuliert gleichzeitig das Tierwachstum, Eier-Timer und grasende Schafe. | [[Mob-Stasis & Biologische Farmalterung|de_de-Mob-Stasis-and-Biological-Aging]] |
| **🥖 Schlaf-Hunger & Ertrinkungsimmunität** | Simuliert den natürlichen nächtlichen Kalorienverbrauch (Sicherheitsgrenze bei $6\text{ Hungerpunkten}$) und bietet Lungenstasis unter Wasser. | [[Schlaf-Hunger & Ertrinkungsimmunität|de_de-Sleep-Hunger-and-Drown-Immunity]] |
| **🌌 Himmelskörper-Glättung & Kinematik** | Entfernt das schwarze Ausblendfenster und interpoliert Himmelswinkel ($0.35\text{ Faktor}$) für faszinierende Zeitrafferaufnahmen. | [[Himmelskörper-Glättung & Kinematik|de_de-Celestial-Sky-and-Client-Cinematics]] |
| **🎛️ Dynamische GameRules** | Vollständig anpassbare Regeln unter `truesleep:config` sowie individuelle Entfrostungsregeln in `truesleep:mob_settings`. | [[GameRules-Referenz|de_de-GameRules]] |
| **💻 Eigene Brigadier-Befehlssuite** | Vollständiger `/truesleep`-Befehl (`status`, `get`, `set`, `reset`, `reload`) mit Operator-Rechten. | [[Brigadier-Befehlssuite (/truesleep)|de_de-Commands]] |
| **⚙️ Konfigurations-GUI & ModMenu** | JSON-Konfiguration (`truesleep.json`), Cloth Config-Bildschirm und Hot-Reloading. | [[Konfiguration & Grafische Benutzeroberfläche (GUI)|de_de-Configuration]] |
| **🏷️ Datengesteuerte Tags** | Erweiterbare Datapack-Tags: `#truesleep:accelerated_machines` und `#truesleep:worker_mobs`. | [[API & Datengesteuerte Tags|de_de-API-and-Tags]] |

---

## 🚀 Schnellstart & Überlebens-Leitfaden

### 1. Installation
1. Installiere **[Fabric Loader](https://fabricmc.net/)** (`>=0.16.10`).
2. Lade `vanilla-outsider-true-sleep-1.3.22+26.2.jar` (oder den passenden Versions-Build) herunter.
3. Stelle sicher, dass die Abhängigkeit **Dasik Library** (`>=1.8.0`) im Ordner `.minecraft/mods` installiert ist.
4. Starte Minecraft mit **Java 25+** (oder Java 21 für 1.21.x / Java 17 für 1.20.1).

### 2. Verwendung im Spiel
1. Rechtsklicke auf ein beliebiges Bett, sobald die Zeit `12542 Ticks` erreicht (Sonnenuntergang/Nacht).
2. Statt eines pechschwarzen Bildschirms bleibst du in der Welt und erlebst die Nacht im atemberaubenden Zeitraffer!
3. Sieh zu, wie Mond und Sterne über das Firmament gleiten, während deine Öfen Erze in Rekordgeschwindigkeit schmelzen.
4. Wache pünktlich zum Sonnenaufgang (`0 Ticks`) erfrischt auf, bereit für das Frühstück.

---

## 📚 Vollständiger Wiki-Navigationsindex

```
True Sleep Wiki Root
├── 🧭 Compatibility & Lifecycle
│   ├── [[Versionskompatibilität & Lebenszyklus-Matrix|de_de-Version-Compatibility]]
│   ├── [[Entwickler-Setup & Build-Anleitung|de_de-Developer-Setup-and-Building]]
│   └── [[Fehlerbehebung & Häufige Fragen (FAQ)|de_de-Troubleshooting-and-FAQ]]
├── 🎮 Core Gameplay Mechanics
│   ├── [[Zeitraffer-Engine & Tick-Beschleunigung|de_de-Time-Warp-and-Tick-Acceleration]]
│   ├── [[Maschinen- & Trichter-Beschleunigung|de_de-Machine-and-Hopper-Acceleration]]
│   ├── [[Mob-Stasis & Biologische Farmalterung|de_de-Mob-Stasis-and-Biological-Aging]]
│   ├── [[Schlaf-Hunger & Ertrinkungsimmunität|de_de-Sleep-Hunger-and-Drown-Immunity]]
│   └── [[Himmelskörper-Glättung & Kinematik|de_de-Celestial-Sky-and-Client-Cinematics]]
├── 🎛️ Administration & Configuration
│   ├── [[GameRules-Referenz|de_de-GameRules]]
│   ├── [[Brigadier-Befehlssuite (/truesleep)|de_de-Commands]]
│   ├── [[Konfiguration & Grafische Benutzeroberfläche (GUI)|de_de-Configuration]]
│   └── [[API & Datengesteuerte Tags|de_de-API-and-Tags]]
└── 💻 Technical Architecture
    ├── [[Architektur & Mixin-Analyse|de_de-Architecture-and-Mixins]]
    └── [[Himmelskörper-Glättung & Kinematik|de_de-Celestial-Sky-and-Client-Cinematics]]
```

---

## 📜 Mitwirkende & Lizenz

* **Architekt & Hauptentwickler**: **Dasik (Rifaditya)**
* **Kollektion**: **Vanilla Outsider (VO)**
* **Lizenz**: [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
