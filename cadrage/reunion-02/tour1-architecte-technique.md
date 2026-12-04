# Tour 1 : architecte technique (réunion n°2)

## Ma lecture de l'idée
Le prototype personnel est un **enregistreur autonome fixé dans la voiture** : un bouton, un bip, un micro, une carte microSD. Le transfert et le traitement se font **après le trajet**, chez le porteur. C'est à la portée d'un ingénieur qui développe seul, pour moins de 100 € de matériel. Comme le porteur n'a pas d'échéance, je privilégie une **architecture propre et évolutive** plutôt que le chemin le plus court. Les durées indiquées ci-dessous sont du **temps de travail estimé**, pas des échéances.

**Un fait change l'analyse de la réunion n°1.** Depuis Android 14, une application en arrière-plan ne peut pas ouvrir un service d'enregistrement micro sur un simple événement Bluetooth. Les exceptions autorisées sont un widget, une notification ou un composant système ; le gestionnaire d'appareils compagnons n'en fait pas partie [1]. Un bouton BLE qui « démarre l'enregistrement du téléphone en poche » est donc fragile. Un objet qui **enregistre lui-même** contourne le problème : c'est désormais l'argument technique principal du matériel, sur Android comme sur iPhone.

### Trois options de prototype

| | **1. Détournement du commerce** | **2. Carte ESP32-S3 (recommandée)** | **3. Objet intégré** |
|---|---|---|---|
| Matériel | **1a.** Dictaphone Sony ICD-UX570, environ 106 à 110 € [2], fixé sur la console. **1b.** Bouton BLE (Flic 2, 35 à 40 € [3]) et application Android | Seeed XIAO ESP32-S3 Sense, 17 à 20 $ (micro numérique et lecteur microSD intégrés [4][5]), carte microSD 32 Go « industrielle » (~10 €), gros bouton déporté (~3 €), buzzer (~2 €), supercondensateur, boîtier imprimé en 3D. **Total : 40 à 60 €** (estimation) | Circuit sur mesure autour d'un module radio pré-certifié (ESP32-S3 ou nRF52840, XIAO nRF52840 Sense à environ 17 $ [6]), deux micros MEMS, boîtier fini. **150 à 400 €** avec 2 ou 3 itérations de circuit (estimation) |
| Compétences | Scripts sur ordinateur (1a) ; Kotlin et services Android (1b) | C/C++ embarqué (Arduino ou ESP-IDF), soudure légère, Python côté serveur | Conception de circuit, soudure CMS, firmware basse consommation, application Android |
| Temps de travail (estimation) | 5 à 10 h (1a) ; 20 à 40 h (1b) | 40 à 80 h, avec ESP-IDF et des tests | 150 à 300 h |
| Avantages | 1a : aucune électronique, test immédiat de la prise de son. 1b : le moins cher | Autonome, sans téléphone ni Android Auto. Bonne documentation (enregistreur WAV vers microSD [5]) | Meilleure prise de son, base du produit |
| Limites | 1a : petites touches, pas de bip, transfert par câble à la main. 1b : bute sur la limite d'Android 14 [1], micro du téléphone au fond d'une poche | Micro unique, boîtier artisanal, tenue à la chaleur limitée (voir plus bas) | À faire en étape suivante, une fois l'usage confirmé par l'option 2 : c'est la suite logique de l'option 2, pas un autre projet |

Je ne retiens pas le **Raspberry Pi Zero 2 W** (prix épargné par les hausses de 2026 [7]). Il met longtemps à démarrer, sa carte SD se corrompt à la coupure du contact, et il ne fait tourner correctement que les petits modèles Whisper, médiocres en français (estimation).

### Chaîne recommandée, sans toucher au téléphone

1. **Capture.** Un appui démarre l'enregistrement, avec un bip court. Un second appui l'arrête, avec deux bips. Un son grave signale une erreur (carte pleine ou absente). L'audio est écrit sur la microSD en blocs courts : à 16 kHz en mono, environ 1,9 Mo par minute, soit près de 280 heures sur 32 Go (calcul). **La carte microSD est la source de vérité.**
2. **Transfert.** Quand l'appareil détecte le Wi-Fi du domicile, il envoie chaque fichier au serveur de la maison (HTTP), qui renvoie une empreinte ; le fichier n'est effacé de la carte qu'après cet accusé de réception. En secours : retirer la carte, ou brancher l'appareil en USB sur l'ordinateur. **Variante v1** : envoi en BLE vers le téléphone resté en poche. Recevoir des données ne demande pas l'accès au micro, et une application compagnon peut tourner en arrière-plan [1]. C'est 1 à 2 semaines de développement Android (estimation).
3. **Traitement local**, sur un ordinateur ou un mini-PC du porteur :
   - **Transcription** : whisper.cpp (version 1.9.6, sortie le 23 novembre [8]) avec le modèle large-v3-turbo ou un modèle affiné pour le français [9] ; faster-whisper en alternative. Voxtral Realtime a des poids ouverts sous licence Apache 2.0 [10], mais il demande un GPU d'au moins 16 Go de mémoire en BF16 [11], et la version de février est déjà dépréciée chez Mistral [10].
   - **LLM** : Ministral 3 8B (Apache 2.0), qui tient dans moins de 12 Go de mémoire une fois quantifié [12] et produit environ 20 à 30 jetons par seconde sur un processeur récent, selon une source tierce [13]. Mistral Small 4 (119 milliards de paramètres) est trop lourd pour une machine personnelle [14]. La qualité en français n'a fait l'objet d'aucun banc d'essai sérieux [15] : **à tester sur ses propres idées.**
   - **Repli dans le cloud européen** : la transcription Voxtral Mini Transcribe V2 coûte 0,003 $ par minute, mais elle n'existe que par API [10]. Le lieu d'hébergement et la durée de conservation sont à vérifier.
4. **Coffre.** Un fichier Markdown par idée, avec un en-tête JSON (date, durée, titre, résumé, relances, lien vers l'audio), dans un dossier Obsidian ou synchronisé. Un adaptateur facultatif pousse une ligne dans l'Airtable personnel. L'audio reste sur le serveur domestique et il est purgé au bout de 7 jours, ou plus tôt si la transcription est validée. Cela remplace le compromis de la réunion n°1 (« audio uniquement sur le téléphone »).

**Rien ne quitte le domicile.** Le récapitulatif se lit à la maison, jamais au volant.

### Contraintes propres à la voiture

- **Alimentation.** Le prototype se branche sur la prise USB. Il ne faut **pas de batterie LiPo** : un tableau de bord au soleil dépasse 60 à 70 °C, selon des sources de fabricants de caméras embarquées (peu neutres) [16]. Un supercondensateur de quelques farads suffit à fermer proprement le fichier quand on coupe le contact. **Point critique** : sur les modules ESP32-S3 à 8 Mo de PSRAM octale, Espressif limite la température ambiante à 65 °C (85 °C avec la correction d'erreurs activée) [17]. Il faut donc installer l'appareil à l'ombre et en bas, sur la console, jamais sur le dessus du tableau de bord. Par grand froid (en dessous de –20 °C), la carte SD grand public devient le maillon faible.
- **Fixation.** Jamais sur le volant ni sur les couvercles d'airbag, ni sur la zone de l'airbag passager [18]. Le boîtier se fixe sur la console ou sur une grille d'aération basse. Le bouton est déporté par un câble à portée de main droite, par exemple près du levier de vitesse.
- **Prise de son.** Le micro doit être à 40 à 60 cm de la bouche, orienté vers le conducteur, loin de la ventilation. L'enregistrement ne se déclenche qu'à l'appui, il n'y a jamais d'écoute permanente.
- **Retour sonore.** Un buzzer audible par-dessus la radio, avec trois sons au maximum.

### Du prototype au produit (second plan)

À garder : le format pivot (audio Opus + Markdown/JSON), le code du traitement, le code sonore et la fixation.

À changer :
- **Le transfert**, qui passe en BLE vers une application compagnon : la cible n'a pas de serveur chez elle.
- **Le traitement**, qui se fait sur le téléphone ou dans le cloud européen sans conservation.
- **Le matériel** : module pré-certifié pour le marquage CE (directive RED), composants tenant 85 °C, deux micros, chiffrement de la carte, mises à jour à distance.

Pour ne pas fermer cette porte, il suffit de **concevoir dès maintenant le transfert comme un module interchangeable.**

## Points forts
- **Faisable seul, et formateur** : 40 à 80 heures de travail sur des briques documentées [4][5][8], qui couvrent l'embarqué, le réseau et l'IA locale.
- **Il ne dépend ni du téléphone ni d'Android Auto**, ce qui répond exactement au problème du porteur.
- **La chaîne est entièrement locale**, sous licences ouvertes (Apache 2.0, MIT) [10][12].
- **Le matériel a désormais une justification technique** (la limite d'Android 14 [1]), en plus de l'ergonomie.

## Points faibles
- **La qualité d'un LLM local en français n'est pas prouvée** [15].
- **On ne corrige rien dans la voiture** : tout se reprend à la maison.
- **La chaleur dans l'habitacle** contraint l'emplacement et le choix des composants [16][17].
- **Le transfert par Wi-Fi suppose que le domicile soit à portée de la place de stationnement** et que la prise USB reste alimentée quelques instants.

## Risques majeurs
| Risque | Probabilité | Impact | Piste de réduction |
|---|---|---|---|
| Transcription dégradée par le bruit (micro unique) | Moyenne | Fort | Tester l'option 1a dès la première semaine ; placer le micro plus près ; modèle affiné pour le français |
| Fichiers corrompus à la coupure du contact | Moyenne | Moyen | Écriture par blocs, supercondensateur, vérification au démarrage |
| Panne due à la chaleur en été | Moyenne | Moyen | Installation à l'ombre, module tenant 85 °C, alarme de température |
| Wi-Fi du domicile hors de portée de la voiture | Moyenne | Moyen | Mesure sur place ; repli USB ou carte ; puis variante BLE |
| Distraction au moment de l'appui | Faible | Fort | Gros bouton repérable au toucher, aucun écran (point à valider par `risques-conformite`) |

## Hypothèses à valider
- *Le micro capte une voix exploitable en roulant.* Test : 20 trajets avec le dictaphone de l'option 1a, transcrits avec whisper.cpp. Coût : environ 110 €, revendable.
- *Le Wi-Fi du domicile atteint la place de stationnement, et la prise USB reste alimentée.* Test : téléphone et multimètre, 10 minutes.
- *Ministral 3 8B résume correctement en français.* Test : 30 idées réelles, comparées à un modèle dans le cloud, en une soirée.

## Questions au porteur de projet
1. Quelle spécialité d'ingénieur : électronique embarquée, logiciel, autre ? As-tu une imprimante 3D et un fer à souder ?
2. As-tu une machine allumée en permanence à la maison, et avec combien de mémoire vive (et un GPU) ?
3. La voiture stationne-t-elle à portée de ton Wi-Fi ? Sa prise USB est-elle coupée quand tu retires la clé ?
4. Quel coffre : Obsidian, un dossier, Airtable ?
5. Acceptes-tu un repli vers le cloud européen si le LLM local déçoit ?

## Mon verdict
**Vert pour le prototype personnel.** Je recommande l'option 2, précédée d'un essai de prise de son avec l'option 1a, puis l'option 3 comme évolution. Coût : 40 à 60 € ; chaîne 100 % locale ; transfert conçu dès le départ comme un module interchangeable. Il passerait à l'orange si le test de transcription en voiture échoue, ou si le LLM local est insuffisant en français.

---
### Sources
Plusieurs sites (huggingface.co, mistral.ai) n'ont pas pu être ouverts directement : les informations qui en viennent sont issues de résultats de recherche et sont à reconfirmer.

1. Restrictions Android sur les services de premier plan : https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start
2. Sony ICD-UX570 chez LDLC : https://www.ldlc.com/fr-lu/fiche/PB00622197.html
3. Flic 2 : https://flic.io/shop/flic-2 ; https://smarthomecompared.com/buttons/flic-2
4. XIAO ESP32-S3 Sense : https://ca.robotshop.com/products/seeed-studio-xiao-esp32-s3-sense ; https://www.cnx-software.com/2023/03/29/xiao-esp32s3-sense-camera-and-a-microphone-round-touchscreen-display/
5. Enregistrement sur microSD avec le micro du XIAO : https://wiki.seeedstudio.com/xiao_esp32s3_sense_mic/
6. XIAO nRF52840 Sense : https://robotshop.com/products/seeed-studio-xiao-nrf52840-sense
7. Prix Raspberry Pi en 2026 : https://www.raspberrypi.com/news/more-memory-driven-price-rises/
8. whisper.cpp, versions publiées : https://github.com/ggml-org/whisper.cpp/releases
9. Whisper affiné pour le français : https://huggingface.co/bofenghuang/whisper-large-v3-french
10. Voxtral Transcribe 2 : https://mistral.ai/news/voxtral-transcribe-2 ; https://the-decoder.com/voxtral-transcribe-2-offers-speech-recognition-at-0-003-per-minute/ ; https://docs.mistral.ai/models/voxtral-mini-transcribe-realtime-26-02.md
11. Recette vLLM pour Voxtral Realtime : https://recipes.vllm.ai/mistralai/Voxtral-Mini-4B-Realtime-2602
12. Ministral 3 : https://mistral.ai/news/mistral-3 ; https://unsloth.ai/docs/models/tutorials/ministral-3
13. Vitesse de Ministral 3 sur processeur : https://tinyweights.dev/posts/run-ministral-3-locally/
14. Mistral Small 4 : https://mistral.ai/news/mistral-small-4/
15. Comparatif multilingue des LLM locaux (source peu solide) : https://www.promptquorum.com/local-llms/multilingual-local-llms
16. Température d'un tableau de bord : https://www.getnexar.com/blogs/blog/dash-cam-summer-heat-protection ; https://wolfbox.com/blogs/dash-cams/best-dash-cam-for-summer-heat-2026-supercapacitor-vs-battery-and-what-actually-survives
17. Fiche technique ESP32-S3-WROOM-1 : https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.html
18. Airbags et supports de téléphone : https://www.matmut.fr/assurance/auto/conseils/choix-support-smartphone ; https://www.volvocars.com/fr-ch/support/car/ex60/article/47d2c97fd33effd3c0a8cc3718c999b7-15e4092ad326b207c0a8cc374ca398b0-8664b2fa77a7e089c0a8296870d1a409/
