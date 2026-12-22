# 🛁 SPA Filtration — Home Assistant Blueprint - BRANCHE DEV V4 en cours de développement!! 

**Gestion intelligente de la filtration du SPA Bestway Lay-Z-SPA**  
Blueprint Home Assistant — automatisation complète basée sur la température, l'utilisation réelle et la plage horaire.

---

## ✨ Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| 🌡️ **3 paliers de température** | Durée de filtration adaptée à la température de l'eau |
| 🔄 **Cycles dynamiques** | Recalcul à chaque cycle selon la température réelle |
| 💧 **Bonus utilisation** | Filtration prolongée selon le temps réel d'utilisation des bulles |
| 🌙 **Plage nocturne** | Fonctionne sur 22h→8h sans coupure à minuit |
| ⏭️ **Skip coupure intelligent** | Pompe et power maintenus si chauffage ou bulles actifs |
| 🏊 **Cycle bonus final** | Filtration supplémentaire automatique après utilisation des bulles |
| 🔌 **Rattrapage WiFi** | Cycle de rattrapage après reconnexion ESP8266 |
| 🛡️ **Watchdog sécurité** | Alerte si pompe allumée anormalement longtemps |
| 🚨 **Stop d'urgence** | Arrêt immédiat via bouton dédié |
| 🔧 **Vérification entités** | Contrôle au démarrage des entités manquantes |

---

## 📦 Fichiers

```
spa_filtrationV4_DEV.yaml          # Blueprint principal — gestion filtration
spa_bulles_auto_offV4_DEV.yaml     # Blueprint compagnon — coupure automatique des bulles
configurationV4_DEV.yaml           # Entités internes requises (à ajouter à votre config HA)
```

> **Pourquoi deux blueprints ?**  
> La coupure automatique des bulles est une sécurité (enfants, oubli) qui doit fonctionner
> même pendant un long cycle de filtration. En séparant les deux automations, chacune
> fonctionne de façon indépendante et fiable.

---


## 📄 Licence

MIT — libre d'utilisation, de modification et de distribution.

---

*Développé avec ❤️ pour automatiser la filtration du SPA sans y penser.*
