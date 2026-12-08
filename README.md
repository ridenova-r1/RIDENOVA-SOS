# RIDENOVA SOS Connect

> Licence : le firmware est soumis aux conditions du fichier [LICENCE.md](LICENCE.md). Usage personnel et non commercial ; toute vente soumise à l'accord préalable du fondateur.

Système d'alerte de chute pour moto, **sans carte SIM** : il utilise le téléphone du motard pour envoyer les SMS. Projet à code source accessible pour usage non commercial de la gamme [RIDENOVA](https://ridenova-r1.com).

> ⚠️ **Prototype en développement.** RIDENOVA SOS n'est pas un dispositif de secours certifié. Il ne remplace ni les services d'urgence ni votre vigilance.

## Usage non commercial

Le firmware est destiné à un usage personnel et non commercial. Il ne peut pas être vendu ni intégré à un produit destiné à la vente sans accord écrit préalable de Philippe Rancillac. Pour tout projet commercial, contactez le fondateur via [ridenova-r1.com](https://ridenova-r1.com) afin de convenir des modalités d'un accord.

## Le matériel

- **Le boîtier**, installé sous la selle. Il est basé sur le **M5StickC PLUS** (ESP32, centrale inertielle avec accéléromètre et gyroscope, petite batterie). C'est lui qui détecte la chute.
- **Le bouton SOS**, fixé au guidon et relié au boîtier. Il sert aussi à déclencher une alerte à la main.
- **Le téléphone du motard**, relié au boîtier en **Bluetooth**. Il fournit la position GPS et envoie les SMS. Aucune carte SIM n'est nécessaire dans le boîtier.
- **Le kit Bluetooth du casque** (facultatif), pour entendre le message vocal.

## Ce qui se passe après une chute

1. **Détection.** Le boîtier détecte la chute et prévient le téléphone en quelques secondes.
2. **Message vocal.** Un message vocal est diffusé dans le kit Bluetooth du casque ou sur le téléphone. Le motard confirme ou annule l'alerte (fausse alerte, moto simplement couchée…).
3. **Premier SMS.** Sans réponse au bout de **5 secondes**, un premier SMS part vers les proches enregistrés, avec la position GPS.
4. **SMS au 114 (prévu).** Si rien ne bouge toujours, un SMS est envoyé au **114** avec la position et le numéro du téléphone, pour que le 114 puisse essayer de rappeler.
5. **Les secours (prévu).** Sans réponse au rappel, le 114 peut envoyer directement les pompiers sur la position.

> ℹ️ **Les étapes 4 et 5 ne fonctionnent pas encore.** Une demande auprès du 114 est en attente de validation officielle. Tant qu'elle n'est pas validée, l'alerte est envoyée **uniquement aux proches enregistrés**. Le 114 est réservé aux personnes sourdes, sourdaveugles, malentendantes ou aphasiques.

La détection de chute et l'envoi des SMS doivent encore être validés sur le matériel et sur le téléphone.

## L'application

L'application Android existe déjà. Elle permet de :

- voir l'**angle d'inclinaison** de la moto en direct ;
- voir la batterie du boîtier, l'état de la connexion Bluetooth et celui du GPS ;
- **calibrer le gyroscope** du boîtier ;
- **mettre à jour le firmware** du boîtier.

## Le boîtier en plastique

- Les fichiers **STL** du boîtier seront publiés dans ce dépôt, pour l'imprimer vous-même.
- Le boîtier pourra aussi être **commandé directement** sur [ridenova-r1.com](https://ridenova-r1.com).

## Avancement

| Élément | État |
| --- | --- |
| Boîtier M5StickC PLUS + bouton SOS au guidon | Prototype |
| Application Android | Disponible (prototype) |
| Application iPhone | À l'étude |
| Firmware du boîtier | En cours, bientôt dans ce dépôt |
| Fichiers STL du boîtier | Bientôt dans ce dépôt |
| SMS au 114 | Demande en attente de validation |

## Voir aussi

- [RIDENOVA SOS 4G](https://github.com/ridenova-r1/RIDENOVA-SOS-4G) : le projet de boîtier autonome, avec sa propre carte SIM.
- [RIDENOVA R1](https://github.com/ridenova-r1/RIDENOVA-R1) : le tableau de bord moto connecté.
- Site du projet : [ridenova-r1.com](https://ridenova-r1.com)

## Contribuer

Les retours d'essai, les idées et les signalements sont les bienvenus dans les *Issues* de ce dépôt.
