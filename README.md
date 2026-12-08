# RIDENOVA SOS Connect

> Licence : le firmware est soumis aux conditions du fichier [LICENCE.md](LICENCE.md). Usage personnel et non commercial ; toute vente soumise à l'accord préalable du fondateur.

Système d'alerte de chute pour moto, **sans carte SIM** : il utilise le téléphone du motard pour envoyer les SMS. Projet à code source accessible pour usage non commercial de la gamme [RIDENOVA](https://ridenova-r1.com).

> ⚠️ **Prototype en développement.** RIDENOVA SOS n'est pas un dispositif de secours certifié. Il ne remplace ni les services d'urgence ni votre vigilance.

## Usage non commercial

Le firmware est destiné à un usage personnel et non commercial. Il ne peut pas être vendu ni intégré à un produit destiné à la vente sans accord écrit préalable de Philippe Rancillac. Pour tout projet commercial, contactez le fondateur via [ridenova-r1.com](https://ridenova-r1.com) afin de convenir des modalités d'un accord.

## Le matériel

| Élément | Installation prévue |
| --- | --- |
| M5StickC PLUS K016-P | Démontable, ajouté après réception de la carte. |
| PCB REV 1.0, FR4 double face noir 1,6 mm, 100 × 55 mm provisoires | Assemblage prévu avec PCA9536, trois LED, R1–R7, C1–C3, protections ESD et connecteurs J1–J4. |
| Alimentation régulée 5 V, bouton SOS et faisceau | Montage et raccordement après assemblage du PCB. |
| Boîtier sous la selle | Prototype imprimable, avec vis M3 et passages pour trois guides LED. |
| Téléphone Android et intercom en option | Le téléphone fournit la position GPS et gère le dialogue et les alertes. |

### PCB et intérieur du boîtier

![Vue de dessus de la carte RIDENOVA SOS V2 REV 1.0 et de ses composants](RIDENOVA-SOS-V2-PCB-REV1.svg)

| Boîtier fermé · rendu 3D | Intérieur · rendu 3D |
| --- | --- |
| ![Rendu 3D du boîtier fermé](RIDENOVA-SOS-V2-boitier-ferme.png) | ![Rendu 3D montrant la carte, le M5StickC PLUS et l’alimentation](RIDENOVA-SOS-V2-boitier-interieur.png) |

[Notice de montage et où commander le PCB](NOTICE-MONTAGE-RIDENOVA-SOS-V2.md) · [RIDENOVA R1](https://ridenova-r1.com/)

Le circuit affiché est une implantation de principe. Les Gerber, perçages, BOM et CPL sont à valider avant fabrication.

## Ce qui se passe après une chute

1. Le Stick détecte une chute et signale l’événement au téléphone.
2. Le téléphone déclenche la préalerte et propose une annulation. Le délai V2 de banc est de 30 secondes.
3. En mode trajet réel, le téléphone peut prévenir les proches configurés, sous réserve de la liaison, des autorisations, de la position disponible et du réseau.

Le mode simulation ne transmet aucun SMS ni appel. L’envoi au 114 demeure verrouillé. Le comportement sur moto, le casque et la liaison BLE restent à valider sur matériel.

## L'application

L'application Android existe déjà. Elle permet de :

- voir l'**angle d'inclinaison** de la moto en direct ;
- voir la batterie du boîtier, l'état de la connexion Bluetooth et celui du GPS ;
- **calibrer le gyroscope** du boîtier ;
- consulter les statistiques de trajet. L’OTA signée fait partie des travaux restants.

## Firmware du M5StickC PLUS

[Télécharger le binaire V2 d’essai pour K016-P](https://github.com/ridenova-r1/RIDENOVA-SOS/raw/refs/heads/main/RIDENOVA-SOS-V2-K016-P.bin). Image complète à flasher à l’adresse `0x0`. La notice précise le montage et l’écart de brochage à résoudre avant d’utiliser le PCB REV1 avec le bouton déporté.

## Avancement

| Élément | État |
| --- | --- |
| Boîtier M5StickC PLUS + bouton SOS au guidon | Prototype |
| Application Android | APK de banc distribué séparément |
| Application iPhone | À l'étude |
| Firmware du boîtier | Binaire V2 de banc publié, essai matériel à faire |
| Boîtier | Maquette 3D et STL REV1 d’essai préparés |
| SMS au 114 | Demande en attente de validation |

## Voir aussi

- [RIDENOVA SOS 4G](https://github.com/ridenova-r1/RIDENOVA-SOS-4G) : le projet de boîtier autonome, avec sa propre carte SIM.
- [RIDENOVA R1](https://github.com/ridenova-r1/RIDENOVA-R1) : le tableau de bord moto connecté.
- Site du projet : [ridenova-r1.com](https://ridenova-r1.com)

## Contribuer

Les retours d'essai, les idées et les signalements sont les bienvenus dans les *Issues* de ce dépôt.


<!-- Provenance du projet : RIDENOVA R1 · Philippe Rancillac · SOS V2 REV 1.0 -->
