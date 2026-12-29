# 🛁 SPA Filtration — Blueprint Home Assistant (V4_DEV)

Filtration automatique d'un SPA **Bestway Lay-Z-SPA** : vous choisissez une durée par jour, le blueprint s'assure qu'elle est atteinte.

> ⚠️ **Version de développement.** La V4 est testée avec un spa **simulé** dans Home Assistant, pas encore sur un spa réel. Pour un usage quotidien, gardez la v3 (branche `main`).

## ✨ Fonctionnalités

- Durée quotidienne répartie en plusieurs cycles sur une plage horaire (de jour ou de nuit).
- Rattrapage après une coupure WiFi ou un redémarrage de Home Assistant.
- Modes Automatique, Éco (durée divisée par deux), Forcé et Inactif.
- Paliers de température en option.
- Bonus de filtration après l'utilisation des bulles, même hors plage.
- Rien n'est coupé pendant que le chauffage chauffe ou que les bulles tournent (hors STOP).
- Allumage manuel limité dans le temps, bouton « Mélange » pour les produits d'entretien.
- STOP d'urgence, Reset, notification à chaque coupure et bilan quotidien.

## 🧠 Comment ça marche

Chaque minute, et à chaque changement d'état, le blueprint répond à une question : *le spa a-t-il assez filtré à cette heure-ci ?*

Exemple avec 6 h entre 08h00 et 22h00, en 3 cycles :

| Début du créneau | Total à atteindre |
|---|---|
| 08h00 | 2 h |
| 12h40 | 4 h |
| 17h20 | 6 h |

Tout temps de pompe compte (chauffage et manuel compris). Si le temps restant dans la plage devient égal au temps à filtrer, la pompe tourne sans attendre.

**Priorités, de haut en bas**

| Situation | Action |
|---|---|
| STOP | pompe coupée, jusqu'au Reset |
| Connexion perdue ou entité indisponible | aucune commande |
| Mode Forcé | pompe allumée |
| Chauffage, bulles, ou délai après les bulles | on ne touche à rien |
| Mélange ou allumage manuel | pompe laissée allumée jusqu'à la fin du minuteur |
| Mode Inactif | pas de filtration |
| Quota non atteint | pompe allumée |
| Sinon | pompe coupée (et power, si l'option est activée) |

(Une coupure de connexion passe avant tout : le STOP est mémorisé et appliqué au retour.)

## 📦 Fichiers

| Fichier | Rôle | Nécessaire |
|---|---|---|
| `spa_filtration_v4_dev.yaml` | blueprint de filtration | oui |
| `packages/spa_v4_helpers.yaml` | entités internes | oui |
| `spa_bulles_auto_off.yaml` | coupe les bulles après un délai | recommandé |
| `dev/spa_v4_simulation.yaml` | faux spa | tests seulement |
| `dev/spa_v4_tests.yaml` | scripts de tests | tests seulement |

## 🔌 Prérequis

- Home Assistant 2024.8 ou plus récent (la simulation demande une version récente).
- SPA Bestway Lay-Z-SPA avec [WiFi-remote-for-Bestway-Lay-Z-SPA](https://github.com/visualapproach/WiFi-remote-for-Bestway-Lay-Z-SPA).

## 🔧 Installation

1. Activez les packages dans `configuration.yaml` :

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Copiez `spa_v4_helpers.yaml` dans `config/packages/`.
3. Copiez `spa_filtration_v4_dev.yaml` dans `config/blueprints/automation/spa/`, ou importez-le :

   [![Importer](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/thed6bel/Spa-Filtration/blob/dev/spa_filtration_v4_dev.yaml)
4. Redémarrez Home Assistant.
5. **Désactivez l'automatisation v3** si elle existe.
6. **Paramètres → Automatisations et scènes → Blueprints**, puis créez l'automatisation.

## ⚙️ Configuration

### Entités du spa

| Paramètre | Entité habituelle |
|---|---|
| Interrupteur power | `switch.layzspa_power_switch` |
| Pompe | `switch.layzspa_pump` |
| Bulles | `switch.layzspa_airbubbles` |
| Chauffage actif | `binary_sensor.layzspa_heater` |
| Connexion WiFi | `binary_sensor.layzspa_connection` |
| Température | `sensor.layzspa_temp_c` |
| Temps pompe (heures, cumulé) | `sensor.layzspa_pump_time` |
| Temps bulles (heures, cumulé) | `sensor.layzspa_air_time` |

### Réglages principaux

| Réglage | Par défaut |
|---|---|
| Plage horaire | 08:00 à 22:00 |
| Durée par jour | 360 min |
| Nombre de cycles | 3 |
| Manque minimum pour relancer | 15 min |
| Paliers de température (option) | < 25 °C : 240 min, 25 à 35 °C : 360 min, ≥ 35 °C : 480 min |
| Bonus bulles | dès 10 min : +60 min ; dès 30 min : +120 min |
| Délai après les bulles | 30 min |
| Minuteur manuel et mélange | 30 min |
| Heure du bilan | 23:00 |

## 📊 Carte de tableau de bord

```yaml
type: entities
title: SPA
entities:
  - input_select.spa_v4_etat
  - input_number.spa_v4_minutes_jour
  - input_button.spa_v4_melange
  - input_button.spa_v4_stop
  - input_button.spa_v4_reset
```

## 🧪 Tester sans spa

1. Ajoutez sous `homeassistant:` :

   ```yaml
     allowlist_external_dirs:
       - /config
   ```
2. Copiez les deux fichiers de `dev/` dans `config/packages/` et redémarrez.
3. Ajoutez l'intégration **File** (service de notification), chemin `/config/spa_v4_debug.jsonl`, sans horodatage, puis renommez l'ID de l'entité en `notify.spa_v4_debug`.
4. Créez une automatisation avec les entités `sim_spa_*` (une seule automatisation V4 active).
5. Activez `input_boolean.sim_spa_connexion` pour un essai manuel.

**Configuration de base des tests** : plage 00:00 à 23:59, mode Automatique, paliers désactivés, durée 30, cycles 1, manque minimum 1, seuils bulles 5 et 15, bonus 5 et 10, délai après bulles 1, manuel 2, bonus hors plage activé.

| Script « SPA V4 test … » | Changement par rapport à la base |
|---|---|
| A complet (environ 1h20, avant 22h) | aucun |
| chaos complet (avant 22h) | aucun |
| reboot_1, redémarrage, reboot_2 | aucun ; attendre la ligne `avant reboot` avant de redémarrer |
| b_bonus_hors_plage | début = maintenant −2h, fin = maintenant −1h |
| c_bulles_a_cheval | début = maintenant −1h, fin = maintenant +10 min |
| d_eco | mode Éco |
| e_force | mode Forcé |
| f_inactif | mode Inactif |
| g_paliers | paliers activés, seuils 25 et 35, durées 10, 20 et 40 |

Lancez un seul script à la fois. Chaque ligne du fichier de débogage contient le test, l'étape, `ok` et l'état complet.

## ⚠️ Limites connues

- Éteindre la pompe à la main pendant un quota ne suffit pas : elle redémarre. Utilisez le STOP.
- Si la température est atteinte (chauffage en veille) et les bulles éteintes depuis plus longtemps que le délai, le power peut être coupé.
- Pas de pause minimale entre deux cycles, ni de watchdog ou de vérification des entités comme en v3.
- Des bulles à cheval sur l'heure de début peuvent faire perdre le bonus.
- Un seul spa par installation (noms des helpers fixes).
- Si Home Assistant est arrêté, rien n'est piloté.

## 📄 Licence

MIT — libre d'utilisation, de modification et de distribution.
