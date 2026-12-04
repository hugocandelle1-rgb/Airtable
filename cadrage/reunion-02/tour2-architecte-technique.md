# Tour 2 : architecte technique (réunion n°2)

## Accords
- **`produit-ux` : version 0 avec un dictaphone du commerce** (mon option 1a). Leur parcours se réalise entièrement avec mon option 2 : l'appui court et l'appui long, l'arrêt automatique à 3 minutes, les bips et le voyant ne demandent que du micrologiciel. La fusion des « suite… » et le mot « annule » se traitent sur le serveur. Surcoût estimé : 15 à 25 heures de travail et moins de 5 € de pièces (LED, buzzer).
- **`risques-conformite` : pas de batterie, boîtier en ASA ou PETG, adaptateur USB certifié, polyfusible, aucun écran.** Je les intègre tels quels.
- **`strategie-marche` : « vraiment sans téléphone » et le matériel ouvert** sont les seuls angles libres. Mon transfert modulaire les permet.

## Désaccords
- **`strategie-marche` : « la bague Pebble répond déjà au problème du porteur ».** C'est vrai en partie. La bague enregistre elle-même puis envoie l'audio au téléphone, ce qui échappe à la limite d'Android 14, et elle s'actionne au pouce sans lâcher le volant : elle satisfait la contrainte « sans manipuler le téléphone ». Mais :
  - sa pile ne se recharge pas : 12 à 15 heures d'enregistrement en tout, environ deux ans d'usage [1] ;
  - sa qualité en français n'est pas garantie ;
  - des bugs sont signalés sous Android ;
  - sa livraison en Europe est incertaine ;
  - le traitement passe par le téléphone, pas par le serveur de la maison.

  **Ma position :** si elle est livrable en Europe, l'acheter (environ 100 $) comme second test. Si elle suffit, le prototype devient un projet d'apprentissage, légitime sans échéance.
- **`risques-conformite` : version minimale « bouton, bip, audio sur le téléphone ».** Je la déconseille : depuis Android 14, une application en arrière-plan ne peut pas ouvrir le micro sur un événement Bluetooth [2]. La version minimale doit enregistrer sur l'objet.
- **`produit-ux` : un galet qu'« on retire pour le recharger ».** Cela suppose une batterie, ce qui contredit `risques-conformite`. Je propose un galet **sans batterie**, alimenté par sa base aimantée à contacts à ressort (6 à 15 $ la paire [3]). L'usage à pied est reporté à plus tard (pile LiFePO4 éventuelle).
- **Je corrige ma propre option 2.** Je n'ai trouvé **aucune déclaration CE (directive RED)** pour la XIAO ESP32-S3 Sense seule : il existe un agrément FCC, mais le marquage CE de la carte est contesté sur le forum de Seeed [4]. Sa PSRAM la limite aussi probablement à 65 °C. Je la remplace par une **ESP32-S3-DevKitC-1-N8** (15 à 18 € [5]). Son module WROOM-1 a un certificat CE de type RED [6] et, sans PSRAM, il tient 85 °C ambiant [7]. Il faut y ajouter un micro MEMS I2S et un lecteur microSD (quelques euros, estimation).
- **Heures et budget, avec `business-model`.** Mes 40 à 80 heures couvraient la chaîne nue. En ajoutant le parcours de `produit-ux` (15 à 25 h), le galet aimanté et ses itérations en ASA (15 à 30 h), et le chiffrement (5 à 10 h), j'arrive à **80 à 150 heures** : j'accepte le haut de la fourchette de `business-model`.
  - Une unité revient à **60 à 90 €**.
  - Avec les pièces de rechange, une seconde base et les ratés, compter **120 à 200 €**. Leurs 150 à 300 € font un bon plafond.

## Angles morts
- **Alimentation coupée contact retiré.** Ce n'est pas un problème pour enregistrer : on ne capte qu'en roulant. Ça en est un pour le transfert Wi-Fi à l'arrivée, qui peut être coupé net. Deux parades :
  1. poser le galet, le soir, sur une **seconde base USB à la maison** : il démarre et transfère ;
  2. plus tard, l'envoyer **en BLE vers le téléphone juste après chaque capture**, moteur tournant.

  **Le système stop-start est le vrai piège** : chaque redémarrage fait chuter la tension, et peut redémarrer l'objet en pleine capture. Le supercondensateur doit tenir ces creux, à mesurer comme le propose `risques-conformite`.
- **Les dates des idées.** Sans batterie, il n'y a pas d'horloge qui survit à la coupure. Il faut horodater au transfert et garder un numéro de séquence, ou ajouter une horloge sauvegardée par supercondensateur.
- **Le chiffrement de la microSD (réponse à `risques-conformite`) : oui, et peu coûteux.** Chaque fichier est chiffré avec la clé publique du serveur de la maison, grâce à la bibliothèque mbedTLS incluse dans ESP-IDF. L'objet ne peut pas relire ses propres fichiers : **un vol de l'objet ou de la carte n'expose rien.** L'audio est effacé de la carte après l'accusé de réception.
- **La sauvegarde Android** ne concerne pas la version 0, qui se passe du téléphone. La future application BLE la désactivera (`allowBackup=false`) et se passera de la permission INTERNET, ce qui rend la promesse vérifiable.

## Mon verdict révisé
**Vert, avec l'option 2 modifiée** : carte ESP32-S3-DevKitC-1-N8 certifiée CE, galet aimanté sans batterie, microSD chiffrée, 80 à 150 heures de travail. Les deux tests du commerce (dictaphone et, si possible, bague Pebble) se font avant de construire.

---
Sources : [1] https://bgr.com/2048340/pebble-index-01-smart-ring-ai-voice-recording-notes ; https://www.stuff.tv/?p=981038 — [2] https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start — [3] https://www.ebay.com/itm/155160730723 ; https://www.digikey.ca/en/product-highlight/a/attend/303-series-pogo-pin-connectors — [4] https://fccid.io/Z4T-XIAOESP32S3 ; https://forum.seeedstudio.com/t/ce-logo-seems-incorrect/294618 — [5] https://adafruit.com/product/5312 ; https://store.comet.bg/en/CatalogueSchukat/Product/3069003 — [6] https://www.espressif.com/en/certificates?keys=ESP32-S3 — [7] https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.html
