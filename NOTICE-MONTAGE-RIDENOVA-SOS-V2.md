# Notice de montage · RIDENOVA SOS V2 Connect

Prototype Bluetooth pour essais sur banc. Le PCB REV 1.0, les cotes et les vues du boîtier décrivent l’implantation envisagée. Les références définitives des composants, les empreintes, le routage et les fichiers de fabrication restent à valider.

## Matériel

| Élément | Qui le monte |
| --- | --- |
| Circuit double face FR4 noir 1,6 mm, format provisoire 100 × 55 mm, quatre fixations M3 | Fabricant de PCB |
| PCA9536, trois LED, R1 à R7, C1 à C3, protections ESD, connecteurs J1 (5 V), J2 (SOS), J3 (support Stick) et J4 (Grove) | Assembleur du PCB |
| M5StickC PLUS K016-P démontable et alimentation régulée 5 V | Philippe, après réception |
| Bouton SOS au guidon, faisceau, boîtier imprimé et fixation sous la selle | Philippe, après réception |
| Téléphone Android 12 ou plus récent et intercom Bluetooth en option | Motard |

## Montage et vérification sur banc

1. Vérifier les cotes du PCB réel, les quatre trous, le passage du câble et la hauteur du M5Stick. Poser la carte sur les entretoises, avec les fixations M3 adaptées.
2. Insérer le K016-P dans son support en suivant le détrompage du schéma électrique validé. Installer l’alimentation 5 V séparée, avec la bonne polarité et un câble retenu mécaniquement.
3. Vérifier la révision du faisceau SOS. Le firmware V2 publié utilise **GPIO 26** avec un contact sec vers GND. Le PCB REV1 prévoit **GPIO 36**. Réconcilier la broche et la résistance de rappel avant de raccorder le bouton à J2.
4. Mettre le Stick sous tension sur le banc. Installer le [binaire K016-P](RIDENOVA-SOS-V2-K016-P.bin) par USB avec esptool 4.x à l’adresse `0x0`. L’image complète réinitialise le calibrage et l’appairage.
5. Appairer le Stick avec le téléphone. Calibrer capteur immobile et moto droite, puis tester le bouton, la chute simulée, la perte de liaison et le délai de 10 minutes à la coupure de l’USB. L’envoi au 114 demeure verrouillé.
6. Fermer le boîtier après contrôle du faisceau et des jeux mécaniques. Vérifier l’ajustement, l’accès USB et le comportement de la batterie avant tout montage sur moto.

## Où commander le PCB

- **RIDENOVA R1** · demander la disponibilité, une date ou le prix d’une carte assemblée en indiquant « Carte RIDENOVA SOS V2 Connect REV 1.0 ». [Site RIDENOVA R1](https://ridenova-r1.com/)
- **Fabricant de PCB assemblés** · demander un devis prototype avec Gerber et perçages, nomenclature BOM et fichier de placement CPL. Préciser que le M5Stick, l’alimentation et le faisceau sont montés ensuite. [JLCPCB, commande PCBA](https://jlcpcb.com/fr/help/article/how-do-i-place-a-pcba-order) · [PCBWay, assemblage](https://www.pcbway.com/pcb-assembly.html)

La vue d’implantation sert à préparer le devis. La fabrication du PCB dépend des fichiers CAO vérifiés.
