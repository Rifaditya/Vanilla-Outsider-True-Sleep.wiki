# ⏱️ Vanilla Outsider: Vrai Sommeil (True Sleep) Wiki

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

> 📌 **Avertissement concernant le code source du dépôt** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, qui peut inclure des commits récents non publiés ou des fonctionnalités en cours de développement avant les versions publiques sur CurseForge et Modrinth.

---

## 🧭 Portail Principal de Documentation

Bienvenue sur la documentation technique officielle de **Vanilla Outsider: True Sleep (Vrai Sommeil)**, un mod avancé de simulation de monde conçu selon la philosophie de conception **Vanilla Outsider (VO)**.

Dans Minecraft vanille, dormir passe la nuit instantanément en avançant l'horloge du monde du crépuscule à l'aube en 0 tick (avec une transition noire de $100\text{ ticks}$). Bien que pratique, cela fige totalement la simulation du monde en arrière-plan : les fourneaux s'arrêtent en pleine cuisson, les cultures et bébés animaux cessent de grandir, et les alambics s'interrompent.

**True Sleep remplace le saut temporel instantané par un moteur d'accélération de ticks serveur continu et ultra-fluide (Time Warp)**. Le temps s'accélère harmonieusement de 50x à 250x tout en conservant le monde pleinement actif, avec accélération des machines, croissance biologique des élevages et cinématiques célestes transparentes.

---

## 🌟 Matrice des Sous-systèmes Principaux

| Sous-système | Description Technique | Page de Référence |
| :--- | :--- | :--- |
| **⚡ Moteur Temporel et Accélération des Ticks** | Ajuste dynamiquement la fréquence des ticks serveur et le pas temporel ($20\text{ à }100{,}000\text{ Virtual TPS}$) avec décélération douce sur 15 ticks. | [[Moteur Temporel et Accélération des Ticks|fr_fr-Time-Warp-and-Tick-Acceleration]] |
| **🔥 Accélération des Machines et Entonnoirs** | Applique des salves de multi-ticks aux fourneaux, fumoirs, alambics, ruches et entonnoirs connectés pour égaler la vitesse temporelle. | [[Accélération des Machines et Entonnoirs|fr_fr-Machine-and-Hopper-Acceleration]] |
| **🐑 Stase des Créatures et Vieillissement Biologique** | Met en pause le déplacement des monstres hostiles tout en simulant la croissance des bébés animaux, la ponte et le broutage des moutons. | [[Stase des Créatures et Vieillissement Biologique|fr_fr-Mob-Stasis-and-Biological-Aging]] |
| **🥖 Faim du Sommeil et Immunité à la Noyade** | Simule la dépense énergétique nocturne (seuil de sécurité fixé à $6\text{ points de nourriture}$) et assure la stase pulmonaire aquatique. | [[Faim du Sommeil et Immunité à la Noyade|fr_fr-Sleep-Hunger-and-Drown-Immunity]] |
| **🌌 Lissage Céleste et Ciel Cinématique** | Supprime le voile noir et utilise une interpolation angulaire ($0.35\text{ facteur}$) pour un rendu en accéléré du soleil et de la lune. | [[Lissage Céleste et Ciel Cinématique|fr_fr-Celestial-Sky-and-Client-Cinematics]] |
| **🎛️ Règles de Jeu Dynamiques (GameRules)** | Règles entièrement configurables dans `truesleep:config` et options de dégel personnalisées par entité dans `truesleep:mob_settings`. | [[Référence des Règles de Jeu GameRules|fr_fr-GameRules]] |
| **💻 Suite de Commandes Brigadier** | Ensemble exhaustif `/truesleep` (`status`, `get`, `set`, `reset`, `reload`) avec autorisations de modérateur. | [[Commandes Brigadier (/truesleep)|fr_fr-Commands]] |
| **⚙️ Interface Graphique (GUI) & ModMenu** | Fichier de configuration JSON (`truesleep.json`), écran Cloth Config et rechargement à chaud. | [[Configuration et Interface Graphique (GUI)|fr_fr-Configuration]] |
| **🏷️ Balises de Données Personnalisables** | Balises datapack extensibles : `#truesleep:accelerated_machines` et `#truesleep:worker_mobs`. | [[API et Balises de Données|fr_fr-API-and-Tags]] |

---

## 🚀 Démarrage Rapide & Guide de Survie

### 1. Installation
1. Installez **[Fabric Loader](https://fabricmc.net/)** (`>=0.16.10`).
2. Téléchargez `vanilla-outsider-true-sleep-1.3.22+26.2.jar` (ou la version correspondant à votre jeu).
3. Assurez-vous que la bibliothèque requise **Dasik Library** (`>=1.8.0`) est présente dans `.minecraft/mods`.
4. Lancez Minecraft avec **Java 25+** (ou Java 21 pour 1.21.x / Java 17 pour 1.20.1).

### 2. Utilisation en Jeu
1. Faites un clic droit sur un lit dès que l'heure atteint `12542 ticks` (coucher du soleil / nuit).
2. Fini l'écran noir classique : vous restez dans le monde et contemplez la nuit défiler en accéléré cinématographique !
3. Observez la lune et les étoiles traverser le ciel pendant que vos fourneaux cuisent vos minerais à vitesse grand V.
4. Réveillez-vous au lever du soleil (`0 tick`) revigoré et prêt pour l'aventure.

---

## 📚 Index Complet de Navigation du Wiki

```
True Sleep Wiki Root
├── 🧭 Compatibility & Lifecycle
│   ├── [[Compatibilité des versions et Cycle de vie|fr_fr-Version-Compatibility]]
│   ├── [[Configuration développeur et Compilation|fr_fr-Developer-Setup-and-Building]]
│   └── [[Dépannage et Foire Aux Questions (FAQ)|fr_fr-Troubleshooting-and-FAQ]]
├── 🎮 Core Gameplay Mechanics
│   ├── [[Moteur Temporel et Accélération des Ticks|fr_fr-Time-Warp-and-Tick-Acceleration]]
│   ├── [[Accélération des Machines et Entonnoirs|fr_fr-Machine-and-Hopper-Acceleration]]
│   ├── [[Stase des Créatures et Vieillissement Biologique|fr_fr-Mob-Stasis-and-Biological-Aging]]
│   ├── [[Faim du Sommeil et Immunité à la Noyade|fr_fr-Sleep-Hunger-and-Drown-Immunity]]
│   └── [[Lissage Céleste et Ciel Cinématique|fr_fr-Celestial-Sky-and-Client-Cinematics]]
├── 🎛️ Administration & Configuration
│   ├── [[Référence des Règles de Jeu GameRules|fr_fr-GameRules]]
│   ├── [[Commandes Brigadier (/truesleep)|fr_fr-Commands]]
│   ├── [[Configuration et Interface Graphique (GUI)|fr_fr-Configuration]]
│   └── [[API et Balises de Données|fr_fr-API-and-Tags]]
└── 💻 Technical Architecture
    ├── [[Architecture et Analyse des Mixins|fr_fr-Architecture-and-Mixins]]
    └── [[Lissage Céleste et Ciel Cinématique|fr_fr-Celestial-Sky-and-Client-Cinematics]]
```

---

## 📜 Crédits & Licence

* **Architecte & Développeur Principal** : **Dasik (Rifaditya)**
* **Collection** : **Vanilla Outsider (VO)**
* **Licence** : [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
