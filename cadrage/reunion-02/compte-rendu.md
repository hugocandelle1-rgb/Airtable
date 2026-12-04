# Réunion de cadrage n°2 : carnet vocal d'idées

- **Date :** 4 décembre 2026
- **Animation :** maestro
- **Panel :** stratège marché, modèle économique, produit et expérience utilisateur, architecte technique, risques et conformité
- **Base de travail :** [fiche projet v2](fiche-projet.md), rédigée après les réponses du porteur au [compte rendu n°1](../reunion-01/compte-rendu.md)
- **Contributions complètes :** fichiers `tour1-*.md` et `tour2-*.md` de ce dossier

> **Limites.** Plusieurs sites (huggingface.co, mistral.ai, cnil.fr, crowdsupply.com, entre autres) n'ont pas pu être ouverts : certains chiffres viennent d'extraits de résultats de recherche et sont à reconfirmer. Les heures de travail et les coûts marqués « estimation » ont été établis sans devis. Rien dans ce document n'est un conseil juridique : les points qui demandent un professionnel sont signalés.

---

## 1. Ce qui a changé depuis la réunion n°1

Le porteur a précisé quatre choses, qui ont réorienté toute la réunion :
1. l'objectif est d'abord **un outil pour son usage personnel** ;
2. il est **ingénieur**, développe lui-même et **n'a pas de délai** ;
3. l'**objet physique est essentiel** : son téléphone Android est relié à Android Auto par un câble qui décroche au moindre mouvement, et tenir le téléphone au volant est interdit ;
4. la cible commerciale envisagée plus tard : les 18-35 ans et plus, dans des **voitures sans options modernes**, qui veulent **garder le contrôle de leurs données**.

La question n'était donc plus « faut-il un objet ? », mais « comment construire un bon prototype personnel, sûr et respectueux de la vie privée, sans fermer la porte à un produit ».

## 2. Verdict du panel

| Rôle | Tour 1 | Tour 2 |
|---|---|---|
| Architecte technique | Vert pour le prototype | Vert, avec une carte corrigée (certifiée CE) |
| Produit et UX | Vert pour le prototype ; orange pour le commercial | Vert, parcours simplifié ; orange pour le commercial |
| Risques et conformité | Vert sous conditions | Vert sous conditions renforcées ; orange pour les kits |
| Stratège marché | Orange tendant au rouge pour un produit ; vert pour un projet ouvert | Inchangé, précisé |
| Modèle économique | Vert pour le prototype ; orange pour la vente | Vert pour le prototype ; **rouge** pour un objet fini vendu en France ; orange pour le projet ouvert |

**Verdict global :**
- **Prototype personnel : vert, à l'unanimité**, sous les conditions de sécurité de la section 6.
- **Publier le projet en code et matériel ouverts : vert.** C'est la façon la moins chère de garder la porte commerciale ouverte et de rendre la promesse de confidentialité vérifiable.
- **Vendre des kits : orange**, seulement après l'avis d'un avocat et une assurance responsabilité civile produits.
- **Vendre un objet fini en France : rouge.** Il deviendrait concevable à l'échelle européenne, après une preuve de la demande.

## 3. Le prototype recommandé

### Principe
**Un objet fixé dans la voiture, qui enregistre lui-même**, sans toucher au téléphone et sans dépendre d'Android Auto. L'audio est traité **après le trajet, chez le porteur**, par des modèles qui tournent sur sa propre machine. Rien ne quitte le domicile.

L'architecte a confirmé l'intuition du porteur par un fait technique : **depuis Android 14, une application en arrière-plan ne peut pas allumer le micro sur un appui de bouton Bluetooth.** Un bouton qui « déclencherait le téléphone en poche » ne marcherait pas de façon fiable. L'objet doit enregistrer lui-même.

### Matériel (option retenue après le tour 2)
- **Carte ESP32-S3-DevKitC-1-N8** (15 à 18 €). Son module est certifié CE (directive radio) et tient 85 °C ambiant, sans mémoire PSRAM. *La carte XIAO ESP32-S3 Sense, proposée au tour 1, est écartée : aucune déclaration CE trouvée, et elle est limitée à 65 °C.*
- Un micro numérique MEMS (I2S) orienté vers le conducteur, et un lecteur microSD avec une carte « industrielle ».
- Un **supercondensateur**, pour fermer proprement le fichier quand le contact est coupé. **Aucune batterie lithium.**
- Un **gros bouton concave à picot**, reconnaissable au toucher, déporté sur la console, et un buzzer.
- Un boîtier imprimé en **ASA ou PETG** (pas de PLA, qui ramollit vers 60 °C), fixé **à l'ombre**, loin de tout airbag.
- Alimentation par la prise USB de la voiture, avec un **adaptateur certifié** et un **polyfusible** dans l'objet.

### Parcours au volant
- **Un seul geste.** Un appui court démarre l'enregistrement (bip montant), un second l'arrête (double bip). Un son grave signale une erreur. Trois sons au total.
- On dit « **annule** » pour supprimer, ou « **suite…** » pour compléter l'idée précédente : c'est traité le soir.
- Arrêt automatique au bout de 3 minutes. Aucun écran. Une lueur faible indique que l'objet est prêt.
- Un **voyant atténué, tourné vers les passagers**, signale l'enregistrement : il fonde le consentement présumé des passagers.
- Un appui pendant le démarrage de l'objet n'est pas perdu : il est mémorisé.

### Chaîne de traitement
1. **Capture.** L'audio est écrit sur la microSD par petits blocs, **chiffré avec la clé publique du serveur de la maison** : l'objet ne peut pas relire ses propres fichiers, et un vol de l'objet ou de la carte n'expose rien.
2. **Transfert.** Par Wi-Fi quand la voiture est à portée du domicile, sur un réseau dédié à l'objet ; en secours, par la carte ou un câble. Un fichier n'est effacé de la carte qu'après accusé de réception. Le transfert est conçu comme un **module interchangeable** (Wi-Fi, carte, plus tard Bluetooth à l'arrêt).
3. **Traitement à la maison.** Transcription avec **whisper.cpp** (modèle large-v3-turbo, ou un modèle affiné pour le français), résumé et relances avec **Ministral 3 8B**, un modèle de langage ouvert de Mistral qui tient dans moins de 12 Go de mémoire. *Sa qualité en français n'est pas prouvée : elle est à tester sur de vraies idées.* Repli possible vers un cloud européen pour moins de 1 €/mois.
4. **Coffre.** Une fiche Markdown par idée (titre, résumé, transcription, relances, statut, lien vers l'audio), dans un dossier compatible Obsidian. L'audio reste sur la machine de la maison et s'efface après validation de la transcription, ou au bout de 7 jours.
5. **Récapitulatif du soir.** Il est généré à la maison, jamais envoyé pendant la conduite, et rattrapé si la machine était éteinte. Il signale les idées encore en attente sur l'objet. Deux ou trois relances écrites au plus par idée.

### Budget et temps de travail consolidés

| Étape | Argent (estimation) | Heures de travail (estimation) |
|---|---|---|
| Tests préalables : prise de son, modèles locaux | 0 à 110 € | 5 à 10 h |
| V1 minimale : bouton, bip, microSD, transfert manuel, traitement à la maison | 80 à 180 € | 40 à 80 h |
| V2 : Wi-Fi, chiffrement, récapitulatif, relances | quelques euros | 25 à 50 h |
| Outils, si besoin (fer à souder, imprimante 3D) | 0 à 400 € | — |
| **Total pour l'usage personnel** | **environ 120 à 320 €, hors outils** | **environ 70 à 150 h** |

Coût d'usage : **0 €** sur une machine déjà présente à la maison. Acheter un mini-PC exprès coûterait cher, car le prix de la mémoire a flambé en 2026.

## 4. Points forts

| Point fort | Soutenu par |
|---|---|
| **Répond exactement au problème du porteur** : ni téléphone ni Android Auto, et la limite d'Android 14 donne à l'objet une justification technique, en plus de l'ergonomie | Architecte, produit |
| **Faisable seul, peu cher, formateur** : briques documentées, sous licences ouvertes, sur l'embarqué, le réseau et l'IA locale | Architecte, modèle économique |
| **Fabriqué pour soi, l'objet échappe presque à toute la réglementation produit** (CE, CRA, batteries, recyclage, Data Act), et le RGPD ne s'applique pas à un usage strictement personnel | Risques |
| **Un bouton fixe n'est pas un téléphone tenu en main** : l'objet sort *a priori* le porteur de l'article R412-6-1 du Code de la route, alors qu'il y est exposé aujourd'hui | Risques |
| **Aucun délai** : le porteur peut éprouver l'objet un été et un hiver avant de s'y fier | Risques, produit |
| **Un angle commercial encore libre existe** : un boîtier **vraiment autonome** (sans téléphone), **pensé pour la voiture** (alimenté, sans pile), en **matériel ouvert** | Stratège |

## 5. Points faibles

### Volet technique et usage
1. **La qualité d'un modèle de langage local en français n'est pas prouvée.**
2. **Le transfert à l'arrivée est fragile.** Si la prise USB est coupée au retrait de la clé, ou si le Wi-Fi n'atteint pas la place de stationnement, les idées ne partent qu'au trajet suivant. Le système stop-start peut aussi faire chuter la tension et redémarrer l'objet en pleine capture.
3. **La chaleur** impose un emplacement à l'ombre et des matériaux adaptés. Une carte SD grand public est le maillon faible par grand froid.
4. **Sans batterie, il n'y a pas d'horloge** : les idées sont datées au moment du transfert, avec un numéro d'ordre.
5. **Sans délai, le risque est l'enlisement** : peaufiner le matériel sans jamais rouler avec.

### Volet commercial
1. **La bague Pebble Index 01** (75 à 99 $) occupe déjà l'angle « autonome, local, ouvert, pas cher ». Ses faiblesses pour cette cible : dépendance au téléphone, pile non rechargeable, français non garanti, bugs sous Android, livraison en Europe incertaine.
2. **La cible n'a pas le problème du porteur** : sans Android Auto, elle n'a pas de câble qui décroche. Et beaucoup régleraient ce problème avec un autre câble ou un adaptateur sans fil (18 à 65 €). **Seul l'argument de la vie privée tient.**
3. **La cible est étroite** : environ 5 000 objets en France sur plusieurs années (estimation du stratège, chaque taux pouvant se tromper d'un facteur 3).
4. **Le coût de revient n'est pas de 20 € mais de 24 à 37 €** pour 1 000 unités avec le matériel du prototype. Le prix réaliste serait de 69 €.
5. **Le serveur à la maison exclut la plupart des gens** : un produit demanderait aussi un mode « tout sur le téléphone » ou un ordinateur portable, et l'application deviendrait le premier poste de coût.

## 6. Risques majeurs et conditions de sécurité

| Risque | Probabilité | Impact | Réduction |
|---|---|---|---|
| **Distraction cognitive** : formuler une idée occupe l'esprit, jusqu'à 27 s après une interaction vocale (études de l'université de l'Utah pour la AAA Foundation, 2015) | Moyenne | Fort | Dicter un mot-clé et développer à l'arrêt ; ne pas capter en ville dense ni pendant une insertion ; critère « aucune frayeur » |
| Objet qui se détache au choc ou glisse vers les pédales | Moyenne | Fort | Objet **fixe**, vissé ou collé, en ASA ou PETG ; câble du bouton loin des pédales ; rien près des airbags |
| Batterie qui gonfle ou s'abîme (chaleur, gel) | Moyenne si batterie | Fort | **Pas de batterie** |
| Échauffement ou court-circuit sur l'alimentation | Faible à moyenne | Fort | Adaptateur USB certifié, polyfusible, **coupure thermique** si la prise reste alimentée à l'arrêt |
| Vol de l'objet : idées et accès au Wi-Fi de la maison exposés | Moyenne | Moyen | Fichiers chiffrés pour le serveur, **chiffrement de la mémoire flash** (sinon la clé Wi-Fi est lisible), réseau Wi-Fi dédié, aucun port ouvert vers Internet |
| Assureur qui refuse de couvrir un incendie causé par l'objet | Faible | Moyen | **Demander par écrit** à l'assureur ou à un courtier |
| Enlisement ou abandon | Moyenne | Moyen | V1 minimale qui roule vite, puis une amélioration à la fois |
| Pebble arrive en Europe et ferme la porte commerciale | Forte | Fort pour le commercial | Différence par le matériel (fixe, sans pile, autonome), pas par le logiciel |

**Ce qui fait basculer le prototype à l'orange ou au rouge** (risques) : prêter l'objet, ou envoyer les données dans un cloud hors UE, le fait passer à l'orange. Une fixation bricolée près du volant le fait passer au rouge.

## 7. Désaccords et arbitrages

**a. Galet aimanté amovible ou objet fixe** (architecte contre produit et risques).
Le produit proposait un galet aimanté qu'on retire pour le recharger. L'architecte le gardait, sans batterie, sur une base à contacts. Le produit et les risques l'ont abandonné : au choc, un aimant tient mal en glissement, et « retirer pour recharger » ramène la batterie.
→ **Arbitrage : objet fixe pour la V1** (boîtier à l'ombre, bouton déporté sur la console). Un support amovible ne sera envisagé plus tard qu'avec un verrou mécanique.

**b. Commencer par un dictaphone du commerce, ou directement par l'ESP32 ?** (produit contre architecte, puis convergence).
Le dictaphone conseillé coûte environ 110 €, plus que la carte ; il ne fait gagner que du temps.
→ **Arbitrage : V1 minimale sur ESP32 directement**, puisque le porteur est ingénieur et sans délai, à condition qu'elle roule vite. Le test de prise de son reste à faire avant de figer le micro.
→ *Suggestion du maestro, non examinée par le panel* : ce test peut se faire **sans rien acheter**, avec le téléphone posé sur un support et l'enregistrement lancé avant le départ, sans le toucher en roulant, puis transcrit à la maison avec whisper.cpp.

**c. La bague Pebble : à essayer avant de construire ?** (stratège pour, produit et architecte : comme étalon seulement).
Elle respecte la contrainte « sans toucher au téléphone », mais traite les idées sur le téléphone, pas à la maison, et sa pile n'est pas rechargeable.
→ **Arbitrage : facultative.** Si elle est livrable en Europe, deux semaines d'essai en parallèle mesureraient ce que l'objet fixe apporte en plus. Ce n'est pas un préalable.

**d. Version produit : envoi par Bluetooth vers le téléphone ?** (stratège contre architecte).
Envoyer l'audio au téléphone reproduirait le fonctionnement de Pebble et effacerait la seule différence.
→ **Arbitrage, en faveur du stratège : la capture reste autonome.** Le Bluetooth n'est qu'une option de synchronisation à l'arrêt, à côté du Wi-Fi, de la carte et d'une application de bureau. Le transfert modulaire de l'architecte le permet déjà.

**e. Distraction : faible ou moyenne ?** (architecte contre risques).
→ **Retenu : moyenne.** Un critère de sécurité entre dans les critères de réussite (section 8), et la fréquence des captures n'est pas un objectif à maximiser.

**f. Le câble ou l'adaptateur Android Auto « suffirait-il » ?** (produit et stratège contre la position du porteur).
→ **Retenu comme ligne de comparaison, pas comme préalable.** Réparer Android Auto règle la navigation et la musique, mais la capture passerait alors par Gemini, donc par Google, contre l'exigence de vie privée du porteur.

**g. Qui achèterait le premier ?** (stratège, non tranché).
Le stratège pense désormais que les premiers acheteurs ne sont pas « 18-35 ans en voiture peu chère », qui ont l'assistant gratuit et pas de serveur, mais **les auto-hébergeurs soucieux de leur vie privée, de tout âge** (Home Assistant revendique plus de 2 millions d'installations actives).
→ **Décision du porteur**, à éclairer par le test de publication.

## 8. Critères de réussite du prototype

À figer **avant** de commencer à rouler avec. Sur 4 à 6 semaines d'usage (seuils estimés par le panel) :
1. **aucune idée perdue** à cause de l'objet ;
2. **aucune frayeur** liée à une capture ;
3. au moins **9 déclenchements sur 10 sans regarder**, et jamais avec le téléphone en main (vérifié d'abord par 20 appuis à l'arrêt, les yeux fermés) ;
4. au moins **80 % des fiches lisibles sans réécouter** l'audio ;
5. au moins **50 % des idées rouvertes sous 7 jours**, et une idée par mois avancée grâce à une relance ;
6. l'objet **passe une journée d'été et une nuit de gel** sans déformation ni démarrage raté ;
7. **test de privation** : une semaine sans l'objet montre au porteur qu'il perd des idées.

Le panel proposait aussi « au moins 3 captures par semaine ». Le maestro le garde comme **indicateur d'usage**, pas comme objectif (arbitrage e).

## 9. Le volet commercial, en bref

- **Publier n'est pas vendre.** Mettre en ligne le code et les plans, hors activité commerciale, n'est pas une mise sur le marché. **Vendre des kits, ou en donner pour faire connaître le projet, fait du porteur le fabricant** : sécurité des produits, directive radio pour l'objet entier, recyclage, garantie, responsabilité du fait des produits (y compris le logiciel, pour les produits mis sur le marché après le 9 décembre 2026).
- **Dès la publication** : licences explicites (par exemple GPL-3.0 ou Apache-2.0 pour le code, CERN-OHL-S v2 pour le matériel, CC BY-SA pour la documentation) ; avertissement « prototype non certifié, rien près des airbags, pas de manipulation en conduisant, passagers informés » ; dépôt sans secrets ni enregistrements ; vidéo tournée **à l'arrêt**.
- **Test d'intérêt, à coût nul** : publier une fois que le prototype marche (dépôt, Hackaday, r/esp32, r/selfhosted, forum Home Assistant, plus des vidéos courtes pour toucher au-delà des bricoleurs), avec un formulaire « préviens-moi » et un lien suivi par canal. **Seuils** : 300 inscrits en 3 mois pour envisager des kits ; environ 2 000 abonnés européens sur une page de pré-lancement pour envisager un objet fini.
- **Modèle le plus sain si un jour il y a vente** : objet vendu une fois (vers 69 €), traitement local par défaut, **option cloud européen payante** (2 à 3 €/mois) pour financer la maintenance de l'application.
- **Le porteur est-il salarié ?** Les inventions faites dans le cadre de sa mission peuvent appartenir à l'employeur (article L611-7 du Code de la propriété intellectuelle). **Avis d'un avocat** avant toute commercialisation.

## 10. Questions au porteur de projet

Dédoublonnées et classées par importance.
1. **Ta voiture** : modèle et année, boîte manuelle ou automatique, stop-start ? La prise USB est-elle coupée quand tu retires la clé ? Le Wi-Fi de la maison atteint-il ta place de stationnement ?
2. **Ta machine à la maison** : as-tu un ordinateur ou un serveur allumé en permanence, avec combien de mémoire vive (et un GPU) ? Sinon, un ordinateur portable suffit-il ?
3. **Ta spécialité et tes outils** : électronique embarquée, logiciel ? As-tu un fer à souder et une imprimante 3D ?
4. **Ton plafond** : combien d'argent et d'heures de travail acceptes-tu pour la V1 ?
5. **Ton coffre** : dossier Markdown ou Obsidian, Airtable, Notion ?
6. **Le repli cloud européen** : l'acceptes-tu si le modèle local déçoit en français ?
7. **L'ouverture** : es-tu prêt à publier le code et les plans en licence ouverte, et à partir de quand ?
8. **Ta situation** : es-tu salarié (question des inventions de mission) ?
9. **La bague Pebble** : veux-tu l'essayer en parallèle si elle est livrable en Europe ?

## 11. Prochaines étapes proposées

1. **Mesures dans ta voiture (environ 1 heure, 0 €)** : portée du Wi-Fi à la place de stationnement ; prise USB coupée ou non contact retiré ; chute de tension au démarrage et avec le stop-start ; emplacements possibles pour le boîtier (à l'ombre) et le bouton (à portée de main droite, loin des airbags).
2. **Écrire les critères de réussite** de la section 8, et ton plafond d'heures et d'argent.
3. **Test de prise de son et des modèles locaux** : une vingtaine d'idées dictées en conduisant, transcrites avec whisper.cpp ; puis 30 idées résumées par Ministral 3 8B, comparées à un modèle dans le cloud.
4. **Demander par écrit à ton assureur** si l'objet doit être déclaré et si un incendie qu'il causerait serait couvert.
5. **V1 minimale** sur ESP32-S3-DevKitC-1-N8 : bouton, bip, microSD, transfert manuel, traitement à la maison. Rouler avec dès que possible.
6. **V2** : transfert Wi-Fi sur réseau dédié, chiffrement (fichiers et mémoire flash), récapitulatif du soir et relances.
7. **4 à 6 semaines d'usage**, dont si possible un épisode de chaleur et de froid, puis bilan sur les critères.
8. **Plus tard, si tu le souhaites** : publication ouverte et test d'intérêt (section 9). Avant tout prêt ou kit : avocat et assurance responsabilité civile produits.
