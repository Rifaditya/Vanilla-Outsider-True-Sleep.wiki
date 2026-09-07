# 💻 전용 Brigadier 명령어 세트 (`/truesleep`)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **저장소 소스 코드 고지 사항**: 이 위키의 문서는 CurseForge 및 Modrinth의 공개 릴리스 빌드에 앞서 최근 릴리스되지 않은 커밋 또는 개발 기능을 포함할 수 있는 **저장소의 현재 소스 코드 상태**를 반영합니다.

---

## 🌳 명령어 트리 계층 구조

True Sleep은 Tab 키 자동 완성을 완벽 지원하며 구성 파일과 양방향으로 동기화되는 강력한 `/truesleep` 명령어 세트를 갖추고 있습니다.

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

## 📖 하위 명령어 상세 참조 및 예시

### 1. `/truesleep status`
타임 워프 진단 지표와 모든 활성 게임 규칙 상태를 실시간으로 출력합니다:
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
지정한 설정 항목의 현재 적용 값을 확인합니다.
* **명령어 구문**: `/truesleep get virtual_tps`
* **서버 응답**: `[True Sleep] Time Speed (Virtual TPS): 1000 TPS`

---

### 3. `/truesleep set <setting> <value>`
게임 규칙을 실시간 업데이트하고 `config/truesleep.json` 파일에 즉시 영구 저장합니다.
* **시간 속도를 250배속 ($5000\text{ TPS}$)으로 변경**:
```
/truesleep set virtual_tps 5000
```
* **하루 중 언제든 수면 가능하게 설정 (임계값을 $0\text{ 틱}$으로 설정)**:
```
/truesleep set sleep_threshold 0
```
* **정오 ($6000\text{ 틱}$)에 기상하도록 설정**:
```
/truesleep set wake_time 6000
```
* **적대적 몹 동결 기능 끄기**:
```
/truesleep set freeze_mobs false
```

---

### 4. `/truesleep reset`
모든 설정을 기본값으로 복원하고 `truesleep.json` 파일을 동기화합니다.

---

### 5. `/truesleep reload`
디스크에서 `config/truesleep.json`을 다시 읽어 현재 활성 월드의 게임 규칙에 핫 리로드 적용합니다.
