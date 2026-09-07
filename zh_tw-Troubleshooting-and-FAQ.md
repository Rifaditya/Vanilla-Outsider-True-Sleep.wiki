# ❓ 疑難排解與常見問題 (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **程式碼儲存庫原始碼聲明**：本 Wiki 中的文件反映了**程式碼儲存庫目前的最新原始碼狀態**，可能包含尚未在 CurseForge 和 Modrinth 上發布的開發中功能或最新提交。

---

## 🔍 常見問題排查與解決之道

### Q1: 黑夜流逝感覺還是有點慢，如何讓時間過得更快？
* **解答**：請提升 **虛擬時間速度 (`virtual_tps`)**。
  使用管理員指令：`/truesleep set virtual_tps 5000`（或在 Cloth Config 圖形介面中拖曳滑桿）。
  * **切勿** 盲目拉高 `engine_tps` 來加速夜晚；建議將 `engine_tps` 維持在 40–60 之間，這樣 CPU 僅以極低負載運行即可享受超高倍速體驗。

---

### Q2: 為什麼在黃昏入夜時我的村民停在原地不走路了？
* **解答**：村民和悅靈預設處於解凍狀態（`freeze_workers: false`）。如果發現它們被定住，請檢查確認遊戲規則 `truesleep:freeze_workers` 是否被意外設為了 `true`。

---

### Q3: 為什麼我安裝的科技模組機器在睡覺時沒有被加速？
* **解答**：True Sleep 會自動識別包含常見命名規則的機器（如 `furnace`, `smelter`, `generator`, `crusher`, `alloy`）。如果第三方模組使用了非標準的方塊實體名稱，只需將該方塊實體 ID 新增至資料包標籤 `#truesleep:accelerated_machines` 中即可。詳見 [[API與資料驅動標籤擴充|zh_tw-API-and-Tags]]。

---

### Q4: 玩家可以在雷暴天氣（白天）透過睡覺跳過風暴嗎？
* **解答**：完全可以！原版床的機制允許在雷暴天氣下不受時間限制入睡。True Sleep 會以曲速飛速加速雷暴天氣並在甦醒時將天氣恢復為晴天。

---

### Q5: True Sleep 是否支援多人連線與專用獨立伺服器？
* **解答**：絕對完美支援。在多人連線模式下，當滿足原版 `playersSleepingPercentage`（就寢玩家百分比）規則的玩家躺下時，True Sleep 就會自動啟動。伺服器上的所有線上玩家都將同步見證極致震撼的流暢時間曲速加速！
