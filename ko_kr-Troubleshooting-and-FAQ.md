# ❓ 문제 해결 및 자주 묻는 질문 (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **저장소 소스 코드 고지 사항**: 이 위키의 문서는 CurseForge 및 Modrinth의 공개 릴리스 빌드에 앞서 최근 릴리스되지 않은 커밋 또는 개발 기능을 포함할 수 있는 **저장소의 현재 소스 코드 상태**를 반영합니다.

---

## 🔍 자주 발생하는 문제 및 해결 방법

### Q1: 밤이 지나가는 속도가 여전히 느립니다. 어떻게 더 빠르게 하나요?
* **답변**: **Virtual TPS** (`시간 속도`) 값을 높이세요.
  명령어: `/truesleep set virtual_tps 5000` (또는 Cloth Config 설정 화면에서 조절).
  * 밤을 빠르게 넘기기 위해 `engine_tps`를 무리하게 올리지 **마세요**. CPU가 헛돌지 않도록 `engine_tps`는 40~60 수준으로 유지하는 것이 가장 이상적입니다.

---

### Q2: 황혼/일몰 시간에 주민들이 침대로 가지 않고 굳어 있습니다.
* **답변**: 주민과 알레이는 기본적으로 동결 해제되어 있습니다 (`freeze_workers: false`). 만약 멈춰 있다면 `truesleep:freeze_workers` 규칙이 `false`로 되어 있는지 확인하세요.

---

### Q3: 외부 기술 모드의 기계가 수면 중에 가속되지 않습니다.
* **답변**: True Sleep은 널리 사용되는 기계 패턴(`furnace`, `smelter`, `generator`, `crusher`, `alloy`)을 자동 인식합니다. 비표준 이름의 블록 엔티티는 데이터팩 태그 `#truesleep:accelerated_machines`에 ID를 등록하세요. 참조: [[API 및 데이터 태그|ko_kr-API-and-Tags]]。

---

### Q4: 낮 시간대라도 뇌우(Thunderstorm) 발생 시 수면이 가능한가요?
* **답변**: 가능합니다! 바닐라 침대 메커니즘과 마찬가지로 뇌우 시각에는 낮에도 잘 수 있습니다. True Sleep은 폭풍우를 광속으로 지나가게 하고 일어날 때 맑은 날씨로 바꿉니다.

---

### Q5: 멀티플레이 전용 서버(Dedicated Server)에서도 지원되나요?
* **답변**: 완벽히 지원됩니다. 멀티플레이 환경에서는 바닐라의 `playersSleepingPercentage` 규정을 충족하는 인원이 잠자리에 들면 즉시 작동하며, 서버 내의 모든 플레이어가 실시간 타임랩스를 공유합니다!
