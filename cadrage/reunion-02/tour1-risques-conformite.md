# Tour 1 : risques, conformité et avocat du diable (réunion n°2)

*4 décembre 2026. Faits sourcés, estimations et opinions sont distingués. Rien ici n'est un conseil juridique définitif.*

## Ma lecture de l'idée
Un objet fait par et pour le porteur, fixé dans sa voiture, alimenté en 12 V ou USB, qui enregistre à l'appui d'un bouton ; traitement sur son téléphone ou son ordinateur. Le risque principal n'est plus réglementaire, il devient **physique** (fixation, chaleur, alimentation) et **routier**.

## Points forts
- **Sans mise sur le marché, presque toute la pile réglementaire de la réunion n°1 disparaît.** Selon le Guide bleu, un produit fabriqué pour son propre usage n'est pas « mis sur le marché », sauf texte visant expressément cet usage ([Guide bleu 2022](https://single-market-economy.ec.europa.eu/news/blue-guide-implementation-product-rules-2022-published-2022-06-29_en), [citation EDANA](https://www.edana.org/hubfs/Advocacy_Regulatory%20Affairs/regulatory-affairs/GPSR%20Guidelines/EDANA_guidelines_GPSR_Feb26_AnnexI.pdf?hsLang=en)). CE, CRA, batterie amovible (règlement 2023/1542, art. 11), REP DEEE et Data Act ne s'appliquent pas au prototype.
- **Le traitement local règle le transfert hors UE et les sous-traitants.** Pour un usage strictement personnel, le RGPD ne s'applique pas (art. 2.2.c et considérant 18, [texte](https://gdpr-text.com/fr/read/article-2)).
- **Un bouton fixe n'est pas un téléphone tenu en main** : il sort *a priori* le porteur de l'art. R412-6-1 ([DRIEAT](https://www.drieat.ile-de-france.developpement-durable.gouv.fr/IMG/pdf/dispositifs_audio_au_volant_visuels.pdf)), alors qu'il est aujourd'hui exposé en manipulant son téléphone.
- **Aucun délai imposé** : le porteur peut tester la tenue de l'objet sur toute une année (été, hiver) avant de s'y fier.

## Points faibles
1. **Une exception à vérifier : la radio.** La directive RED vise aussi la « mise en service » (première utilisation par l'utilisateur final), autorisée seulement pour un équipement conforme (art. 7, [EUR-Lex](https://eur-lex.europa.eu/eli/dir/2014/53/eng)). *Opinion* : un émetteur conçu de zéro serait en zone grise ; un **module radio déjà certifié CE** (ESP32, nRF52) règle la question.
2. **La chaleur et le froid.** Au soleil, un tableau de bord atteint environ 69 °C en une heure ([UC San Diego](https://today.ucsd.edu/story/hot_cars_can_hit_life_threatening_levels_in_approximately_one_hour)). Charger du lithium sous 0 °C dépose du lithium métallique, ce qui dégrade la cellule et accroît le risque ([UCL, 2025](https://discovery.ucl.ac.uk/id/eprint/10215263/1/Robinson_1-s2.0-S0378775325024012-main.pdf)). Le PLA, plastique d'impression 3D courant, ramollit vers 60 °C ([All3DP](https://all3dp.com/2/pla-petg-glass-transition-temperature-3d-printing/)).
3. **La fixation.** À 50 km/h, un objet non arrimé pèse au moins 20 fois son poids au choc ([Protégez-vous](https://www.protegez-vous.ca/nouvelles/automobile/avez-vous-des-ovnis-dans-votre-auto)). Fixation interdite sur ou près du module d'airbag ([Kia](https://ownersmanual.kia.com/full_webhelp/MV1/2024/fr_FR/topics/idEmpty00145.html)). Pas de réduction du champ de vision (art. R412-6, [texte](https://content.preventionbtp.fr/pdf/droit_de_la_prevention/article-r412-6-du-code-de-la-route-conduite-des-vehicules.pdf)). Un écran allumé qui n'aide pas à la conduite relève de l'art. R412-6-2 : jusqu'à 1 500 € et 3 points ([Legipermis](https://www.legipermis.com/infractions/appareil-champ-vision-amende.html)).
4. **« Local » ne veut pas dire « privé ».** Sur Android, la sauvegarde automatique des données d'application vers Google Drive est activée par défaut ([Android Developers](https://developer.android.com/identity/data/autobackup)). Un téléphone volé ou un objet gardant l'audio dans une voiture forcée exposent aussi les idées.
5. **L'alimentation.** *Estimation* : le fusible de la prise allume-cigare (10 à 20 A) protège le câblage de la voiture, pas le prototype. Un court-circuit dans l'objet peut chauffer longtemps sans le faire sauter.
6. **Sans échéance, le risque d'exécution change de nature** : non plus des délais irréalistes, mais l'enlisement (perfectionner sans jamais rouler avec) ou l'abandon après un incident.

## Risques majeurs
| Risque | Probabilité | Impact | Piste de réduction |
|---|---|---|---|
| Batterie lithium endommagée par la chaleur ou chargée par temps de gel | Moyenne | Fort | **Pas de batterie** (USB seul) ; sinon supercondensateur ou LiFePO4, charge coupée sous 0 °C et au-dessus de 45 °C |
| Fixation qui ramollit ou lâche, objet dans les pédales ou projeté | Moyenne | Fort | Boîtier ASA ou PETG, pas PLA ; support du commerce sur console ou aérateur ; objet léger ; rien près des airbags |
| Court-circuit ou échauffement sur l'alimentation | Faible à moyenne | Fort | Adaptateur USB certifié, polyfusible dans l'objet, pas de branchement au faisceau |
| Distraction : regarder l'objet, vérifier que ça a enregistré | Moyenne | Fort | Bouton reconnaissable au toucher, bip, aucun écran ni relance en conduite |
| Contestation par l'assureur après un sinistre impliquant l'objet | Faible | Moyen | Demander par écrit à l'assureur s'il faut le déclarer |
| Fuite des idées ou de la voix des passagers (sauvegarde cloud, vol) | Moyenne | Moyen | Sauvegarde automatique désactivée, chiffrement, audio effacé de l'objet après transfert |
| Enlisement ou abandon, faute d'échéance | Moyenne | Moyen | Version minimale (bouton, bip, audio sur le téléphone) en voiture d'abord ; puis une amélioration à la fois |

## Prototype personnel : points complémentaires
- **Assurance.** Les victimes sont indemnisées dans tous les cas : déchéances et réduction de l'art. L113-9 ne leur sont pas opposables (art. R211-13, [texte](https://french-business-law.com/french-legislation/legiscta000006158281-legiscta000006175427-section-iii-deductibles-exclusions-from-cover-forfeiture-and-recourse-by-the-insurer) ; [Cass. 2e civ., 2 avril 2026](https://www.labase-lextenso.fr/gazette-du-palais/2026-n13/non-paiement-des-cotisations-pas-d-incidence-pour-la-victime-de-l-accident-GPL489l0)). *Opinion* : un accessoire USB amovible n'aggrave probablement pas le risque (art. L113-4) ; le vrai danger est un refus de couvrir un incendie causé par l'objet. **Avis de l'assureur ou d'un courtier nécessaire.**
- **Passagers.** L'exception domestique couvre probablement la voiture familiale, mais pas un appareil qui capte l'espace public ([CJUE, Ryneš](https://curia.europa.eu/jcms/upload/docs/application/pdf/2014-12/cp140175fr.pdf)) ni des enregistrements partagés. Le pénal reste applicable (art. 226-1 du Code pénal, [Juritravail](https://www.juritravail.com/code/code-penal/article/226-1)) ; le consentement est présumé si l'enregistrement se fait au vu et au su des personnes : bip et voyant visible.
- **Fin de vie** : objet et batterie en point de collecte.

## Second plan, si commercialisation
- **Ce qui redeviendra obligatoire :** marquage CE, sécurité radio et cybersécurité (EN 18031, depuis août 2025, [BSI](https://www.bsigroup.com/en-US/products-and-services/assessment-and-certification/product-testing-certification/radio-equipment-directive-cybersecurity-testing-for-radio-products/)), CRA complet en décembre 2027 ([Element](https://www.element.com/resources/articles/cyber-resilience-act-article-14-reporting-obligations-guide)), batterie amovible pour les appareils mis sur le marché à partir de février 2027 ([Deloitte Avocats](https://blog.avocats.deloitte.fr/reglement-europeen-sur-les-batteries-quelles-obligations-anticiper-en-2027/)), REP DEEE, RGPD dès que le porteur traite lui-même des données (serveur, télémétrie), sécurité générale des produits (règlement 2023/988).
- **À quel moment :** dès le **premier exemplaire remis à autrui, même gratuitement** (la mise à disposition gratuite compte, selon le Guide bleu). Avant de prêter l'objet à des testeurs : **avis professionnel nécessaire**.
- **Pour ne pas fermer la porte :** module radio certifié, pas de batterie ou batterie remplaçable, aucun service cloud du porteur.
- **La promesse « contrôle et intimité » tient, si elle se vérifie.** Cette cible est méfiante, et une promesse fausse serait une pratique commerciale trompeuse. Une application Android sans permission INTERNET n'accède pas directement au réseau, et chacun peut le vérifier dans son manifeste ([Android](https://developer.android.com/reference/android/Manifest.permission#INTERNET)) ; ajouter code ouvert et sauvegarde automatique désactivée. Avec un LLM dans le cloud, « local » devient « européen et sans rétention », promesse plus faible, vérifiable seulement par contrat.

## Hypothèses à valider
- **L'objet survit à l'habitacle** : une journée d'été au soleil sur le tableau de bord, une nuit de gel ; noter déformations et démarrages ratés.
- **Le porteur appuie sans regarder** : 20 essais à l'arrêt, yeux fermés.
- **La prise USB suffit** : mesurer la tension au démarrage du moteur, dont les chutes peuvent faire redémarrer l'objet.

## Questions au porteur de projet
1. L'objet a-t-il besoin d'une batterie, ou peut-il vivre seulement sur l'USB de la voiture ?
2. Où comptes-tu le fixer, et avec quelle matière ?
3. Le LLM tournera-t-il en local, ou dans un cloud (lequel) ?
4. Prévois-tu de prêter l'objet à des proches pour le tester ?
5. As-tu un écran sur l'objet ?

## Pré-mortem
Juin 2028. Sans échéance, le prototype a mis un an à quitter l'établi. Il a marché trois mois. En juillet, le boîtier en PLA, collé au double face près du volant, s'est ramolli au soleil et a glissé ; le porteur a cherché le bouton du regard dans un virage. Pas d'accident, mais une frayeur, et il a débranché l'objet. La petite LiPo ajoutée « pour ne pas perdre le dernier enregistrement » avait aussi gonflé. L'idée meurt de **méfiance envers son propre objet**, pas de la loi. *Signal d'alerte* : une déformation, ou un bouton qu'il faut chercher du regard, après la première chaleur ; ou aucun trajet réel au bout de trois mois. *Probabilité estimée* : moyenne avec PLA et batterie, faible sans batterie, en ASA, sur un support du commerce.

## Mon verdict
**Vert sous conditions** pour le prototype personnel : module radio certifié, pas de batterie (ou chimie protégée), fixation solide hors airbags, aucun écran, bip. Orange dès que l'objet est prêté ou que les données partent dans un cloud hors UE. Rouge avec une fixation bricolée près du volant.
