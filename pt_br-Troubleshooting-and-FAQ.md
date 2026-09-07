# ❓ Solução de Problemas e Perguntas Frequentes (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Aviso Legal do Código-Fonte do Repositório**: A documentação nesta Wiki reflete o **estado atual do código-fonte no repositório**, que pode incluir commits recentes não lançados ou recursos em desenvolvimento antes dos lançamentos públicos no CurseForge e Modrinth.

---

## 🔍 Problemas Comuns e Soluções

### Q1: A noite passa devagar demais. Como torná-la mais rápida?
* **Resposta**: Aumente o **Virtual TPS** (`Velocidade do Tempo`).
  Comando: `/truesleep set virtual_tps 5000` (ou ajuste no Cloth Config).
  * **NÃO** aumente o `engine_tps` para acelerar a noite; mantenha entre 40–60 para poupar uso desnecessário do processador.

---

### Q2: Por que meus aldeões não andam ao pôr do sol?
* **Resposta**: Aldeões e allays ficam descongelados por padrão (`freeze_workers: false`). Se estiverem parados, verifique se `truesleep:freeze_workers` está configurado como `false`.

---

### Q3: As máquinas dos meus mods não aceleram durante o sono.
* **Resposta**: O True Sleep detecta automaticamente padrões comuns (`furnace`, `smelter`, `generator`, `crusher`, `alloy`). Para blocos com nomes diferentes, insira o ID na tag `#truesleep:accelerated_machines`. Consulte [[API e Tags de Dados|pt_br-API-and-Tags]]。

---

### Q4: É possível dormir durante tempestades durante o dia?
* **Resposta**: Sim! A mecânica da cama permite dormir em tempestades a qualquer hora. O True Sleep acelera o temporal e limpa o clima ao amanhecer.

---

### Q5: O True Sleep funciona em servidores dedicados multiplayer?
* **Resposta**: Com certeza. No multiplayer, o True Sleep é ativado quando jogadores suficientes vão dormir (conforme `playersSleepingPercentage`). Todos no servidor acompanham o timelapse juntos!
