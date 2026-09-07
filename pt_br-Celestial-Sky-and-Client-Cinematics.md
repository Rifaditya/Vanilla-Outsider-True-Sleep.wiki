# 🌌 Suavização Celeste e Céu Cinemático

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Aviso Legal do Código-Fonte do Repositório**: A documentação nesta Wiki reflete o **estado atual do código-fonte no repositório**, que pode incluir commits recentes não lançados ou recursos em desenvolvimento antes dos lançamentos públicos no CurseForge e Modrinth.

---

## 🎬 Renovação Visual Cinemática

No Minecraft vanilla, dormir escurece totalmente a tela (`extractSleepOverlay()`), cegando o jogador até a manhã seguinte.

**O True Sleep remove completamente a tela preta**, permitindo acompanhar a passagem acelerada do sol, lua, nuvens e constelações em tempo real!

---

## 📐 Suavização Angular Celeste (Lerp)

Quando o servidor salta a 50 TPS com passo de 20x, os pacotes de horário chegam em degraus perceptíveis. Sem suavização, os astros se moveriam aos trancos.

O True Sleep injeta um filtro de interpolação angular no cliente em `SkyRenderer.extractRenderState()`:

### Fórmula Matemática de Interpolação (Lerp)
$$\Delta\theta = \text{normalize}(\text{targetAngle} - \text{lastVisualAngle})$$
$$\text{sunAngle} = \text{lastVisualAngle} + \Delta\theta \times 0.35$$
$$\text{moonAngle} = \text{sunAngle} + \pi$$
$$\text{starAngle} = \text{sunAngle}$$

* O fator de **0.35** equilibra com perfeição alta precisão de resposta e fluidez extrema em taxas de 60 a 240 FPS.

---

## 🤫 Supressão de Vibrações do Warden

O Warden e os sensores de sculk detectam movimentos dos jogadores através de vibrações acústicas `GameEvent`.

Durante a dobra temporal, milhares de ticks comprimidos gerariam uma torrente de vibrações, enfurecendo o Warden e gerando lag.

O True Sleep adiciona um Mixin em `VibrationSystem$Listener.handleGameEvent()`:
* Silencia e anula todas as vibrações de eventos do jogo enquanto o tempo estiver acelerado.
* Evita despertar o Warden por acidente enquanto você dorme nas profundezas escuras.

---

## 🤝 Sinergia com o Mod Bed Chat Hider

Para desfrutar de um timelapse limpo e panorâmico, combine o True Sleep com o mod **[Bed Chat Hider](https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider)**:
* * Insere o botão **«Ocultar Chat»** ao lado de «Sair da Cama».
* * Esconde as mensagens e a barra de digitação para uma visão desimpedida do céu!
