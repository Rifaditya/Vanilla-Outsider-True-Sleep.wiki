# ⏱️ Vanilla Outsider: 트루 슬립 (True Sleep) 위키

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

> 📌 **저장소 소스 코드 고지 사항**: 이 위키의 문서는 CurseForge 및 Modrinth의 공개 릴리스 빌드에 앞서 최근 릴리스되지 않은 커밋 또는 개발 기능을 포함할 수 있는 **저장소의 현재 소스 코드 상태**를 반영합니다.

---

## 🧭 마스터 문서 포털

**Vanilla Outsider: 트루 슬립 (True Sleep)** 의 공식 기술 문서에 오신 것을 환영합니다. 본 프로젝트는 바닐라 외연 확장 철학인 **Vanilla Outsider (VO)** 디자인에 따라 개발된 고급 월드 시뮬레이션 모드입니다.

바닐라 마인크래프트에서는 침대에서 잠을 자면 0틱($100\text{ 틱}$ 페이드 연출)만에 세계 시간이 황혼에서 여명으로 즉시 건너뜁니다. 편리하지만 이는 백그라운드 월드 시뮬레이션을 즉시 정지시킵니다. 화로는 제련 도중 멈추고, 작물과 아기 동물의 성장은 정체되며, 물약 양조도 진행되지 않습니다.

**True Sleep은 바닐라의 즉각적인 시간 스킵을 부드럽고 연속적인 서버 틱 가속 엔진(Time Warp)으로 완전히 대체합니다**. 전체 생태계를 온전히 활성화한 상태에서 시간을 50배~250배 속도로 매끄럽게 가속하며, 기계 가속, 생물학적 농장 성장, 매끄러운 천체 렌더링을 지원합니다.

---

## 🌟 핵심 서브시스템 매트릭스

| 서브시스템 | 기술 설명 | 참조 페이지 |
| :--- | :--- | :--- |
| **⚡ 타임 워프 및 틱 가속 엔진** | 서버 틱레이트와 시간 스트라이드를 동적으로 조절($20\text{ ~ }100{,}000\text{ Virtual TPS}$)하며 매끄러운 15틱 감속을 적용합니다. | [[타임 워프 및 틱 가속 엔진|ko_kr-Time-Warp-and-Tick-Acceleration]] |
| **🔥 기계 및 깔때기 가속** | 화로, 훈연기, 양조기, 벌집 및 연결된 깔때기를 워프 속도에 맞춰 다중 틱으로 고속 처리합니다. | [[기계 및 깔때기 가속|ko_kr-Machine-and-Hopper-Acceleration]] |
| **🐑 몹 정지 및 생물학적 농장 성장** | 적대적 몹의 길찾기를 정지시키면서도 아기 동물의 성장, 달걀 타이머, 양의 풀 뜯기 양모 재생을 정밀 시뮬레이션합니다. | [[몹 정지 및 생물학적 농장 성장|ko_kr-Mob-Stasis-and-Biological-Aging]] |
| **🥖 수면 배고픔 소모 및 익사 면역** | 수면 중 자연스러운 칼로리 소모(최소 안전선 $6\text{ 배고픔 포인트}$)를 시뮬레이션하고 수중 폐 정지 호흡 보호를 제공합니다. | [[수면 배고픔 소모 및 익사 면역|ko_kr-Sleep-Hunger-and-Drown-Immunity]] |
| **🌌 천체 보간 및 시네마틱 하늘** | 수면 시 검은 화면 암전을 제거하고 각도 보간($0.35\text{ 팩터}$)을 통해 해와 달의 매끄러운 타임랩스를 렌더링합니다. | [[천체 보간 및 시네마틱 하늘|ko_kr-Celestial-Sky-and-Client-Cinematics]] |
| **🎛️ 동적 게임 규칙 (GameRules)** | `truesleep:config` 및 몹별 개별 해제 규칙인 `truesleep:mob_settings`를 포괄하는 네임스페이스 게임 규칙입니다. | [[네임스페이스 게임 규칙 (GameRules)|ko_kr-GameRules]] |
| **💻 전용 Brigadier 명령어** | 관리자 권한을 지원하는 풍부한 `/truesleep` 명령어 세트(`status`, `get`, `set`, `reset`, `reload`). | [[Brigadier 명령어 세트 (/truesleep)|ko_kr-Commands]] |
| **⚙️ 설정 GUI 및 ModMenu 지원** | JSON 구성 파일(`truesleep.json`), Cloth Config 그래픽 화면 지원 및 실시간 핫 리로드를 제공합니다. | [[설정 및 그래픽 인터페이스 (GUI)|ko_kr-Configuration]] |
| **🏷️ 데이터 기반 태그 확장** | 데이터팩으로 자유롭게 확장 가능한 `#truesleep:accelerated_machines` 및 `#truesleep:worker_mobs` 태그. | [[API 및 데이터 태그|ko_kr-API-and-Tags]] |

---

## 🚀 빠른 시작 및 생존 가이드

### 1. 설치 방법
1. **[Fabric Loader](https://fabricmc.net/)** (`>=0.16.10`)를 설치합니다.
2. `vanilla-outsider-true-sleep-1.3.22+26.2.jar` (또는 해당 게임 버전 빌드)를 다운로드합니다.
3. 필수 라이브러리인 **Dasik Library** (`>=1.8.0`)가 `.minecraft/mods` 폴더에 설치되어 있는지 확인합니다.
4. **Java 25+** 환경에서 마인크래프트를 실행합니다 (1.21.x는 Java 21, 1.20.1은 Java 17 권장).

### 2. 게임 내 사용법
1. 시간이 `12542 ticks`(일몰/밤 시작)에 도달하면 침대를 우클릭하여 수면을 취합니다.
2. 답답한 검은 암전 화면 대신, 아름다운 시네마틱 타임랩스를 통해 밤이 빠르게 흘러가는 것을 직접 감상할 수 있습니다!
3. 화로에서 광석이 초고속으로 제련되는 동안 밤하늘을 수놓는 달과 별의 움직임을 관찰하세요.
4. 일출(`0 ticks`)에 상쾌하게 기상하여 활기찬 아침을 맞이하세요.

---

## 📚 전체 위키 탐색 인덱스

```
True Sleep Wiki Root
├── 🧭 Compatibility & Lifecycle
│   ├── [[버전 호환성 및 수명 주기 매트릭스|ko_kr-Version-Compatibility]]
│   ├── [[개발자 환경 및 빌드 가이드|ko_kr-Developer-Setup-and-Building]]
│   └── [[문제 해결 및 자주 묻는 질문 (FAQ)|ko_kr-Troubleshooting-and-FAQ]]
├── 🎮 Core Gameplay Mechanics
│   ├── [[타임 워프 및 틱 가속 엔진|ko_kr-Time-Warp-and-Tick-Acceleration]]
│   ├── [[기계 및 깔때기 가속|ko_kr-Machine-and-Hopper-Acceleration]]
│   ├── [[몹 정지 및 생물학적 농장 성장|ko_kr-Mob-Stasis-and-Biological-Aging]]
│   ├── [[수면 배고픔 소모 및 익사 면역|ko_kr-Sleep-Hunger-and-Drown-Immunity]]
│   └── [[천체 보간 및 시네마틱 하늘|ko_kr-Celestial-Sky-and-Client-Cinematics]]
├── 🎛️ Administration & Configuration
│   ├── [[네임스페이스 게임 규칙 (GameRules)|ko_kr-GameRules]]
│   ├── [[Brigadier 명령어 세트 (/truesleep)|ko_kr-Commands]]
│   ├── [[설정 및 그래픽 인터페이스 (GUI)|ko_kr-Configuration]]
│   └── [[API 및 데이터 태그|ko_kr-API-and-Tags]]
└── 💻 Technical Architecture
    ├── [[아키텍처 및 Mixin 분석|ko_kr-Architecture-and-Mixins]]
    └── [[천체 보간 및 시네마틱 하늘|ko_kr-Celestial-Sky-and-Client-Cinematics]]
```

---

## 📜 크레딧 및 라이선스

* **설계자 및 수석 개발자**: **Dasik (Rifaditya)**
* **컬렉션**: **Vanilla Outsider (VO)**
* **라이선스**: [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
