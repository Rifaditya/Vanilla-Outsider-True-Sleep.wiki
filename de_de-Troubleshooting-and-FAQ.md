# ❓ Fehlerbehebung & Häufig gestellte Fragen (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Hinweis zum Quellcode des Repositorys**: Die Dokumentation in diesem Wiki spiegelt den **aktuellen Quellcode-Zustand im Repository** wider, der neuere, unveröffentlichte Commits oder Entwicklungsfunktionen vor den öffentlichen Release-Builds auf CurseForge und Modrinth enthalten kann.

---

## 🔍 Häufige Probleme & Lösungen

### Q1: Die Nacht vergeht zu langsam. Wie kann ich sie beschleunigen?
* **Antwort**: Erhöhe die **Virtual TPS** (`Zeitgeschwindigkeit`).
  Befehl: `/truesleep set virtual_tps 5000` (oder im Cloth Config Menü einstellen).
  * Erhöhe **NICHT** die `engine_tps`, um die Nacht zu beschleunigen; belasse `engine_tps` bei 40–60 für optimale CPU-Entlastung.

---

### Q2: Warum bewegen sich Dorfbewohner bei Sonnenuntergang nicht?
* **Antwort**: Dorfbewohner und Allays sind standardmäßig entfrostet (`freeze_workers: false`). Prüfe, ob `truesleep:freeze_workers` versehentlich auf `true` steht.

---

### Q3: Mod-Maschinen beschleunigen beim Schlafen nicht.
* **Antwort**: True Sleep erkennt bekannte Muster automatisch (`furnace`, `smelter`, `generator`, `crusher`, `alloy`). Bei unüblichen Block-IDs trage die ID in das Datapack-Tag `#truesleep:accelerated_machines` ein. Siehe [[API & Datengesteuerte Tags|de_de-API-and-Tags]]。

---

### Q4: Kann man bei Gewitter auch tagsüber schlafen?
* **Antwort**: Ja! Minecraft erlaubt das Schlafen bei Gewitter zu jeder Zeit. True Sleep beschleunigt das Unwetter und sorgt beim Aufwachen für klaren Himmel.

---

### Q5: Funktioniert True Sleep auf dedizierten Multiplayer-Servern?
* **Antwort**: Absolut. Auf Servern aktiviert sich True Sleep, sobald genügend Spieler schlafen (geregelt durch `playersSleepingPercentage`). Alle Spieler erleben den Zeitraffer gemeinsam synchron!
