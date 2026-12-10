# ⏱️ Vanilla Outsider: Sueño Verdadero (True Sleep) Wiki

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

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes no publicadas o características en desarrollo antes de los lanzamientos públicos en CurseForge y Modrinth.

---

## 🧭 Portal Maestro de Documentación

Bienvenido a la documentación técnica oficial de **Vanilla Outsider: True Sleep (Sueño Verdadero)**, un mod de simulación avanzada del mundo desarrollado bajo la filosofía de diseño **Vanilla Outsider (VO)**.

En Minecraft vanilla, dormir salta la noche instantáneamente avanzando el reloj mundial del anochecer al amanecer en 0 ticks (con un fundido a negro de $100\text{ ticks}$). Aunque resulta cómodo, detiene por completo la simulación del mundo en segundo plano: los hornos se congelan a mitad de cocción, los cultivos y las crías de animales dejan de crecer, y las pociones detienen su preparación.

**True Sleep reemplaza el salto temporal instantáneo por un motor continuo de aceleración de ticks del servidor ultrasuave (Time Warp)**. El tiempo se acelera de manera fluida entre 50x y 250x manteniendo todo el mundo viviente activo, con aceleración de maquinaria, envejecimiento biológico en granjas y una cinemática celeste impecable.

---

## 🌟 Matriz de Subsistemas Principales

| Subsistema | Descripción Técnica | Página de Referencia |
| :--- | :--- | :--- |
| **⚡ Curvatura Temporal y Aceleración de Ticks** | Escala dinámicamente la tasa de ticks del servidor y el paso de tiempo ($20\text{ a }100{,}000\text{ Virtual TPS}$) con desaceleración suave de 15 ticks. | [[Motor de Curvatura Temporal y Aceleración de Ticks|es_es-Time-Warp-and-Tick-Acceleration]] |
| **🔥 Aceleración de Máquinas y Tolvas** | Ejecuta ráfagas de ticks en hornos, ahumadores, alambiques, colmenas y tolvas conectadas para igualar la velocidad temporal. | [[Aceleración de Máquinas y Tolvas|es_es-Machine-and-Hopper-Acceleration]] |
| **🐑 Éxtasis de Mobs y Envejecimiento Biológico** | Pausa la IA de navegación de mobs hostiles mientras simula el crecimiento de crías, temporizadores de huevos y pastoreo de ovejas. | [[Éxtasis de Mobs y Envejecimiento Biológico|es_es-Mob-Stasis-and-Biological-Aging]] |
| **🥖 Hambre al Dormir e Inmunidad al Ahogamiento** | Simula el gasto calórico natural durante el sueño (límite de seguridad en $6\text{ puntos de comida}$) y estasis pulmonar bajo el agua. | [[Hambre al Dormir e Inmunidad al Ahogamiento|es_es-Sleep-Hunger-and-Drown-Immunity]] |
| **🌌 Suavizado Celestial y Cielo Cinemático** | Elimina la pantalla negra y aplica interpolación angular lerp ($0.35\text{ factor}$) para un timelapse astronómico impecable. | [[Suavizado Celestial y Cielo Cinemático|es_es-Celestial-Sky-and-Client-Cinematics]] |
| **🎛️ Reglas de Juego Dinámicas (GameRules)** | Reglas totalmente configurables bajo `truesleep:config` y reglas individuales de descongelación en `truesleep:mob_settings`. | [[Referencia de Reglas de Juego GameRules|es_es-GameRules]] |
| **💻 Suite de Comandos Brigadier** | Comando completo `/truesleep` (`status`, `get`, `set`, `reset`, `reload`) con niveles de permisos de administrador. | [[Comandos Brigadier (/truesleep)|es_es-Commands]] |
| **⚙️ GUI de Configuración y ModMenu** | Configuración JSON (`truesleep.json`), integración con Cloth Config y recarga en caliente. | [[Configuración e Interfaz Gráfica (GUI)|es_es-Configuration]] |
| **🏷️ Extensión mediante Etiquetas de Datos** | Etiquetas de datapacks ampliables: `#truesleep:accelerated_machines` y `#truesleep:worker_mobs`. | [[API y Etiquetas de Datos|es_es-API-and-Tags]] |

---

## 🚀 Inicio Rápido y Guía de Supervivencia

### 1. Instalación
1. Instala **[Fabric Loader](https://fabricmc.net/)** (`>=0.16.10`).
2. Descarga `vanilla-outsider-true-sleep-1.3.22+26.2.jar` (o la compilación correspondiente a tu versión).
3. Asegúrate de tener la dependencia obligatoria **Dasik Library** (`>=1.8.0`) en la carpeta `.minecraft/mods`.
4. Ejecuta Minecraft utilizando **Java 25+** (o Java 21 para 1.21.x / Java 17 para 1.20.1).

### 2. Uso en el Juego
1. Haz clic derecho en cualquier cama cuando el tiempo alcance los `12542 ticks` (atardecer/noche).
2. ¡En lugar de una pantalla completamente negra, permanecerás en el mundo viendo pasar la noche en un timelapse cinemático fluido!
3. Contempla la luna y las estrellas trazar su arco por el cielo mientras tus hornos funden minerales a hipervelocidad.
4. Despierta al amanecer (`0 ticks`) renovado y listo para el desayuno.

---

## 📚 Índice Completo de Navegación de la Wiki

```
True Sleep Wiki Root
├── 🧭 Compatibility & Lifecycle
│   ├── [[Compatibilidad de versiones y Ciclo de vida|es_es-Version-Compatibility]]
│   ├── [[Guía de desarrollo y Compilación|es_es-Developer-Setup-and-Building]]
│   └── [[Resolución de Problemas y Preguntas Frecuentes|es_es-Troubleshooting-and-FAQ]]
├── 🎮 Core Gameplay Mechanics
│   ├── [[Motor de Curvatura Temporal y Aceleración de Ticks|es_es-Time-Warp-and-Tick-Acceleration]]
│   ├── [[Aceleración de Máquinas y Tolvas|es_es-Machine-and-Hopper-Acceleration]]
│   ├── [[Éxtasis de Mobs y Envejecimiento Biológico|es_es-Mob-Stasis-and-Biological-Aging]]
│   ├── [[Hambre al Dormir e Inmunidad al Ahogamiento|es_es-Sleep-Hunger-and-Drown-Immunity]]
│   └── [[Suavizado Celestial y Cielo Cinemático|es_es-Celestial-Sky-and-Client-Cinematics]]
├── 🎛️ Administration & Configuration
│   ├── [[Referencia de Reglas de Juego GameRules|es_es-GameRules]]
│   ├── [[Comandos Brigadier (/truesleep)|es_es-Commands]]
│   ├── [[Configuración e Interfaz Gráfica (GUI)|es_es-Configuration]]
│   └── [[API y Etiquetas de Datos|es_es-API-and-Tags]]
└── 💻 Technical Architecture
    ├── [[Arquitectura y Análisis de Mixins|es_es-Architecture-and-Mixins]]
    └── [[Suavizado Celestial y Cielo Cinemático|es_es-Celestial-Sky-and-Client-Cinematics]]
```

---

## 📜 Créditos y Licencia

* **Arquitecto y Desarrollador Principal**: **Dasik (Rifaditya)**
* **Colección**: **Vanilla Outsider (VO)**
* **Licencia**: [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
