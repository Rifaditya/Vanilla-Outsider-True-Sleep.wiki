# ❓ Dépannage et Foire Aux Questions (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> > 📌 **Avertissement concernant le code source du dépôt** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, qui peut inclure des commits récents non publiés ou des fonctionnalités en cours de développement avant les versions publiques sur CurseForge et Modrinth.

---

## 🔍 Problèmes Fréquents & Solutions

### Q1: La nuit passe trop lentement. Comment l'accélérer davantage ?
* **Réponse** : Augmentez les **Virtual TPS** (`Vitesse Temporelle`).
  Commande : `/truesleep set virtual_tps 5000` (ou ajustez le curseur dans Cloth Config).
  * Ne montez **PAS** `engine_tps` pour accélérer la nuit ; gardez `engine_tps` entre 40 et 60 pour préserver le processeur.

---

### Q2: Pourquoi mes villageois restent-ils immobiles au coucher du soleil ?
* **Réponse** : Les villageois et allays sont actifs par défaut (`freeze_workers: false`). S'ils sont figés, vérifiez que `truesleep:freeze_workers` est bien réglé sur `false`.

---

### Q3: Les machines de mes mods technologiques ne s'accélèrent pas.
* **Réponse** : True Sleep détecte les termes courants (`furnace`, `smelter`, `generator`, `crusher`, `alloy`). Pour les blocs aux noms spécifiques, ajoutez leur identifiant à la balise `#truesleep:accelerated_machines`. Voir [[API et Balises de Données|fr_fr-API-and-Tags]]。

---

### Q4: Les joueurs peuvent-ils dormir pendant les orages en plein jour ?
* **Réponse** : Oui ! Le jeu permet de dormir par temps d'orage quelle que soit l'heure. True Sleep accélère l'orage et dissipe le mauvais temps au réveil.

---

### Q5: True Sleep fonctionne-t-il sur les serveurs dédiés multijoueurs ?
* **Réponse** : Absolument. En multijoueur, True Sleep s'active dès que le pourcentage requis de dormeurs est atteint (`playersSleepingPercentage`). Tous les joueurs profitent ensemble de l'accéléré temporel !
