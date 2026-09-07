# ❓ 疑难解答与常见问题 (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **代码仓库源码声明**：本 Wiki 中的文档反映了**代码仓库当前的最新源码状态**，可能包含尚未在 CurseForge 和 Modrinth 上发布的开发中功能或最新提交。

---

## 🔍 常见问题排查与解决之道

### Q1: 黑夜流逝感觉还是有点慢，如何让时间过得更快？
* **解答**：请提升 **虚拟时间速度 (`virtual_tps`)**。
  使用管理员命令：`/truesleep set virtual_tps 5000`（或在 Cloth Config 图形界面中拖动滑块）。
  * **切勿** 盲目拉高 `engine_tps` 来加速夜晚；建议将 `engine_tps` 维持在 40–60 之间，这样 CPU 仅以极低负载运行即可享受超高倍速体验。

---

### Q2: 为什么在黄昏入夜时我的村民停在原地不走路了？
* **解答**：村民和悦灵默认处于解冻状态（`freeze_workers: false`）。如果发现它们被定住，请检查确认游戏规则 `truesleep:freeze_workers` 是否被意外设为了 `true`。

---

### Q3: 为什么我安装的科技模组机器在睡觉时没有被加速？
* **解答**：True Sleep 会自动识别包含常见命名规则的机器（如 `furnace`, `smelter`, `generator`, `crusher`, `alloy`）。如果第三方模组使用了非标准的方块实体名称，只需将该方块实体 ID 添加至数据包标签 `#truesleep:accelerated_machines` 中即可。详见 [[API与数据驱动标签扩展|zh_cn-API-and-Tags]]。

---

### Q4: 玩家可以在雷暴天气（白天）通过睡觉跳过风暴吗？
* **解答**：完全可以！原版床的机制允许在雷暴天气下不受时间限制入睡。True Sleep 会以曲速飞速加速雷暴天气并在苏醒时将天气恢复为晴天。

---

### Q5: True Sleep 是否支持多人联机和专用独立服务器？
* **解答**：绝对完美支持。在多人联机模式下，当满足原版 `playersSleepingPercentage`（就寝玩家百分比）规则的玩家躺下时，True Sleep 就会自动启动。服务器上的所有在线玩家都将同步见证极致震撼的流畅时间曲速加速！
