# RIDENOVA SOS Connect

Système d'alerte de chute pour moto qui fonctionne avec le téléphone du motard. Projet open source de la gamme [RIDENOVA](https://ridenova-r1.com).

> ⚠️ **Prototype en développement.** RIDENOVA SOS n'est pas un dispositif de secours certifié. Il ne remplace ni les services d'urgence ni votre vigilance.

## Principe

- Un boîtier installé sous la selle, basé sur le **M5StickC PLUS**.
- Un **bouton SOS déporté** au guidon.
- Une liaison **Bluetooth** avec le téléphone.
- Une **application Android** qui affiche l'inclinaison, la batterie du boîtier, l'état de la connexion et celui du GPS.

## Après une chute détectée

1. Le prototype demande une validation vocale.
2. Sans réponse après 20 secondes, un SMS est envoyé aux proches enregistrés, avec la position si elle est disponible.

La détection et l'envoi doivent encore être validés sur le matériel et sur le téléphone.

## Urgence 114

Une liaison avec Urgence 114 est à l'étude et reste soumise à une validation officielle. Aujourd'hui, l'alerte est envoyée **uniquement aux proches enregistrés**.

Le 114 est réservé aux personnes sourdes, sourdaveugles, malentendantes ou aphasiques.

## Avancement

| Élément | État |
| --- | --- |
| Boîtier M5StickC PLUS + bouton déporté | Prototype |
| Application Android | Prototype |
| Application iPhone | À l'étude |
| Firmware, schémas et fichiers du boîtier | À venir dans ce dépôt |

## Voir aussi

- [RIDENOVA SOS 4G](https://github.com/ridenova-r1/RIDENOVA-SOS-4G) : le projet de boîtier autonome, avec son propre module cellulaire.
- [RIDENOVA R1](https://github.com/ridenova-r1/RIDENOVA-R1) : le tableau de bord moto connecté.
- Site du projet : [ridenova-r1.com](https://ridenova-r1.com)

## Contribuer

Les retours d'essai, les idées et les signalements sont les bienvenus dans les *Issues* de ce dépôt.
