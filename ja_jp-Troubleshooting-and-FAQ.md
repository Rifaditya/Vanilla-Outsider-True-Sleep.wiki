# ❓ トラブルシューティングとよくある質問 (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **リポジトリソースコードに関する免責事項**: このWikiのドキュメントは**リポジトリ内の現在のソースコードの状態**を反映しており、CurseForgeおよびModrinthでの公式リリース前の最新コミットや開発中の機能が含まれている場合があります。

---

## 🔍 よくある質問とトラブルシューティング

### Q1: 夜が明けるのがまだ遅く感じます。もっと速くするには？
* **回答**: **Virtual TPS**（時間進行速度）の数値を引き上げてください。
  コマンド例: `/truesleep set virtual_tps 5000`（またはCloth Configの設定画面で変更）。
  * 夜を速くするために `engine_tps` を引き上げるのは **避けてください**。CPUに余計な負荷をかけないよう、`engine_tps` は40〜60の範囲に留めるのが推奨設定です。

---

### Q2: 夕暮れ時に村人がその場で立ち止まって動きません。
* **回答**: 村人とアレイはデフォルトで凍結除外設定（`freeze_workers: false`）になっています。もし動かない場合は、ゲームルール `truesleep:freeze_workers` が誤って `true` に設定されていないか確認してください。

---

### Q3: 導入している工業MODのマシンが就寝中に加速されません。
* **回答**: True Sleepは代表的な単語（`furnace`, `smelter`, `generator`, `crusher`, `alloy`）を含むマシンを自動認識します。特殊な命名のブロックエンティティは、データパックの `#truesleep:accelerated_machines` タグにIDを追加してください。詳細は [[APIとデータ駆動型タグ|ja_jp-API-and-Tags]]。

---

### Q4: 昼間の雷雨でもベッドで就寝して時間を進められますか？
* **回答**: もちろん可能です！バニラ仕様通り、雷雨時は時刻に関係なく就寝できます。True Sleepは嵐の時間を猛スピードで駆け抜け、起床時に天候を晴れへとリセットします。

---

### Q5: マルチプレイの専用サーバー（Dedicated Server）に対応していますか？
* **回答**: 完全にサポートしています。マルチプレイではバニラの `playersSleepingPercentage`（必要就寝人数比率）を満たした瞬間に発動し、サーバー内の全プレイヤーが同期した美しいタイムラプスを同時に体験できます！
