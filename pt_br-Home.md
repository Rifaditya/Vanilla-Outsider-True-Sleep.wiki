# ⏱️ Vanilla Outsider: Sono Verdadeiro (True Sleep) Wiki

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

> 📌 **Aviso Legal do Código-Fonte do Repositório**: A documentação nesta Wiki reflete o **estado atual do código-fonte no repositório**, que pode incluir commits recentes não lançados ou recursos em desenvolvimento antes dos lançamentos públicos no CurseForge e Modrinth.

---

## 🧭 Portal Mestre de Documentação

Bem-vindo à documentação técnica oficial de **Vanilla Outsider: True Sleep (Sono Verdadeiro)**, um mod avançado de simulação de mundo desenvolvido sob a filosofia de design **Vanilla Outsider (VO)**.

No Minecraft vanilla, dormir pula a noite instantaneamente avançando o relógio do mundo do anoitecer ao amanhecer em 0 ticks (com uma transição escura de $100\text{ ticks}$). Embora prático, isso interrompe abruptamente a simulação do mundo em segundo plano: fornalhas congelam no meio da fundição, plantações e filhotes pausam o crescimento, e poções não progridem.

**True Sleep substitui o salto instantâneo por um motor contínuo e suave de aceleração de ticks do servidor (Time Warp)**. O tempo acelera suavemente de 50x a 250x enquanto mantém todo o mundo vivo ativo, com aceleração de máquinas, envelhecimento biológico nas fazendas e renderização cinemática celeste perfeita.

---

## 🌟 Matriz de Subsistemas Principais

| Subsistema | Descrição Técnica | Página de Referência |
| :--- | :--- | :--- |
| **⚡ Motor de Dobra Temporal e Aceleração de Ticks** | Escala dinamicamente a taxa de ticks do servidor e o passo temporal ($20\text{ a }100{,}000\text{ Virtual TPS}$) com desaceleração suave de 15 ticks. | [[Motor de Dobra Temporal e Aceleração de Ticks|pt_br-Time-Warp-and-Tick-Acceleration]] |
| **🔥 Aceleração de Máquinas e Funis** | Executa múltiplos ticks em fornalhas, defumadores, suportes de poções, colmeias e funis conectados para acompanhar a dobra temporal. | [[Aceleração de Máquinas e Funis|pt_br-Machine-and-Hopper-Acceleration]] |
| **🐑 Estase de Mobs e Envelhecimento Biológico** | Pausa a navegação de criaturas hostis enquanto simula o crescimento de filhotes, temporizadores de ovos e pastoreio de ovelhas. | [[Estase de Mobs e Envelhecimento Biológico|pt_br-Mob-Stasis-and-Biological-Aging]] |
| **🥖 Fome ao Dormir e Imunidade a Afogamento** | Simula o gasto calórico noturno (com piso de segurança em $6\text{ pontos de fome}$) e estase pulmonar subaquática. | [[Fome ao Dormir e Imunidade a Afogamento|pt_br-Sleep-Hunger-and-Drown-Immunity]] |
| **🌌 Suavização Celeste e Céu Cinemático** | Remove o escurecimento de tela e aplica interpolação angular lerp ($0.35\text{ fator}$) para um timelapse celeste espetacular. | [[Suavização Celeste e Céu Cinemático|pt_br-Celestial-Sky-and-Client-Cinematics]] |
| **🎛️ Regras de Jogo Dinâmicas (GameRules)** | Regras personalizáveis sob `truesleep:config` e regras individuais de descongelação em `truesleep:mob_settings`. | [[Referência de Regras de Jogo GameRules|pt_br-GameRules]] |
| **💻 Suíte de Comandos Brigadier** | Comando completo `/truesleep` (`status`, `get`, `set`, `reset`, `reload`) com níveis de permissão de operador. | [[Comandos Brigadier (/truesleep)|pt_br-Commands]] |
| **⚙️ Interface Gráfica (GUI) e ModMenu** | Configuração JSON (`truesleep.json`), suporte a Cloth Config e recarga a quente. | [[Configuração e Interface Gráfica (GUI)|pt_br-Configuration]] |
| **🏷️ Extensão de Tags Orientada a Dados** | Tags de datapack configuráveis: `#truesleep:accelerated_machines` e `#truesleep:worker_mobs`. | [[API e Tags de Dados|pt_br-API-and-Tags]] |

---

## 🚀 Início Rápido & Guia de Sobrevivência

### 1. Instalação
1. Instale o **[Fabric Loader](https://fabricmc.net/)** (`>=0.16.10`).
2. Baixe o arquivo `vanilla-outsider-true-sleep-1.3.22+26.2.jar` (ou a versão correspondente).
3. Certifique-se de que a biblioteca **Dasik Library** (`>=1.8.0`) esteja na pasta `.minecraft/mods`.
4. Inicie o Minecraft usando o **Java 25+** (ou Java 21 para 1.21.x / Java 17 para 1.20.1).

### 2. Uso no Jogo
1. Clique com o botão direito em qualquer cama quando o tempo atingir `12542 ticks` (pôr do sol / noite).
2. Em vez de uma tela preta, você permanece no mundo enquanto a noite passa em um timelapse cinematográfico suave!
3. Veja a lua e as estrelas cruzarem o céu enquanto suas fornalhas fundem minérios em velocidade máxima.
4. Acorde ao amanhecer (`0 ticks`) revigorado e pronto para o café da manhã.

---

## 📚 Índice Completo de Navegação da Wiki

```
True Sleep Wiki Root
├── 🧭 Compatibility & Lifecycle
│   ├── [[Compatibilidade de Versões e Ciclo de Vida|pt_br-Version-Compatibility]]
│   ├── [[Guia de Desenvolvimento e Compilação|pt_br-Developer-Setup-and-Building]]
│   └── [[Solução de Problemas e Perguntas Frequentes (FAQ)|pt_br-Troubleshooting-and-FAQ]]
├── 🎮 Core Gameplay Mechanics
│   ├── [[Motor de Dobra Temporal e Aceleração de Ticks|pt_br-Time-Warp-and-Tick-Acceleration]]
│   ├── [[Aceleração de Máquinas e Funis|pt_br-Machine-and-Hopper-Acceleration]]
│   ├── [[Estase de Mobs e Envelhecimento Biológico|pt_br-Mob-Stasis-and-Biological-Aging]]
│   ├── [[Fome ao Dormir e Imunidade a Afogamento|pt_br-Sleep-Hunger-and-Drown-Immunity]]
│   └── [[Suavização Celeste e Céu Cinemático|pt_br-Celestial-Sky-and-Client-Cinematics]]
├── 🎛️ Administration & Configuration
│   ├── [[Referência de Regras de Jogo GameRules|pt_br-GameRules]]
│   ├── [[Comandos Brigadier (/truesleep)|pt_br-Commands]]
│   ├── [[Configuração e Interface Gráfica (GUI)|pt_br-Configuration]]
│   └── [[API e Tags de Dados|pt_br-API-and-Tags]]
└── 💻 Technical Architecture
    ├── [[Arquitetura e Análise de Mixins|pt_br-Architecture-and-Mixins]]
    └── [[Suavização Celeste e Céu Cinemático|pt_br-Celestial-Sky-and-Client-Cinematics]]
```

---

## 📜 Créditos e Licença

* **Arquiteto e Desenvolvedor Principal**: **Dasik (Rifaditya)**
* **Coleção**: **Vanilla Outsider (VO)**
* **Licença**: [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
