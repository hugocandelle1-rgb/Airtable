# Tour 1 : risques, conformité et avocat du diable (réunion n°2)

*4 décembre 2026. Faits sourcés, estimations et opinions sont distingués. Rien ici n'est un conseil juridique définitif.*

## Ma lecture de l'idée
Un objet fabriqué par le porteur pour lui seul, fixé dans sa voiture, alimenté par la prise 12 V ou USB, qui enregistre sa voix à l'appui d'un bouton et la traite sur son téléphone ou son ordinateur. Le risque principal n'est plus réglementaire : il devient **physique** (fixation, chaleur, alimentation) et **routier**.

## Points forts
- **Ne pas mettre l'objet sur le marché fait disparaître presque toute la pile réglementaire de la réunion n°1.** Selon le Guide bleu de la Commission, un produit fabriqué pour son propre usage n'est pas « mis sur le marché », sauf si un texte vise expressément cet usage ([Guide bleu 2022](https://single-market-economy.ec.europa.eu/news/blue-guide-implementation-product-rules-2022-published-2022-06-29_en), [citation EDANA](https://www.edana.org/hubfs/Advocacy_Regulatory%20Affairs/regulatory-affairs/GPSR%20Guidelines/EDANA_guidelines_GPSR_Feb26_AnnexI.pdf?hsLang=en)). Le marquage CE, le CRA, l'amovibilité des batteries (règlement 2023/1542, art. 11), la REP DEEE et le Data Act ne s'appliquent donc pas au prototype.
- **Le traitement local règle le transfert hors UE et les sous-traitants.** Pour un usage strictement personnel, le RGPD ne s'applique pas (art. 2.2.c et considérant 18, [texte](https://gdpr-text.com/fr/read/article-2)).
- **Un bouton fixe, qui n'est pas un téléphone tenu en main,** sort *a priori* le porteur de l'art. R412-6-1 ([DRIEAT](https://www.drieat.ile-de-france.developpement-durable.gouv.fr/IMG/pdf/dispositifs_audio_au_volant_visuels.pdf)). C'est justement le problème actuel du porteur, qui a besoin de manipuler son téléphone.

## Points faibles
1. **Une exception à vérifier : la radio.** La directive RED 2014/53 vise aussi la « mise en service », définie comme la première utilisation par l'utilisateur final, et l'art. 7 n'autorise cette mise en service que pour un équipement conforme ([EUR-Lex](https://eur-lex.europa.eu/eli/dir/2014/53/eng)). *Opinion* : un émetteur Bluetooth conçu de zéro serait en zone grise ; un **module radio déjà certifié CE** (type ESP32 ou nRF52 vendu en module) supprime la question.
2. **La chaleur et le froid.** Après une heure au soleil, le tableau de bord atteint environ 69 °C en moyenne ([UC San Diego](https://today.ucsd.edu/story/hot_cars_can_hit_life_threatening_levels_in_approximately_one_hour)). Charger une cellule lithium sous 0 °C provoque un dépôt de lithium métallique qui dégrade la cellule et augmente le risque ([UCL, 2025](https://discovery.ucl.ac.uk/id/eprint/10215263/1/Robinson_1-s2.0-S0378775325024012-main.pdf)). Le PLA, matière d'impression 3D la plus courante, ramollit vers 60 °C ([All3DP](https://all3dp.com/2/pla-petg-glass-transition-temperature-3d-printing/)).
3. **La fixation.** Lors d'un choc à 50 km/h, un objet non arrimé pèse au moins 20 fois son poids ([Protégez-vous](https://www.protegez-vous.ca/nouvelles/automobile/avez-vous-des-ovnis-dans-votre-auto)). Fixation interdite sur ou près du module d'airbag ([Kia](https://ownersmanual.kia.com/full_webhelp/MV1/2024/fr_FR/topics/idEmpty00145.html)). L'objet ne doit pas réduire le champ de vision (art. R412-6, [texte](https://content.preventionbtp.fr/pdf/droit_de_la_prevention/article-r412-6-du-code-de-la-route-conduite-des-vehicules.pdf)). S'il a un écran allumé qui n'aide pas à la conduite, il tombe sous l'art. R412-6-2 : 1 500 € et 3 points ([Legipermis](https://www.legipermis.com/infractions/appareil-champ-vision-amende.html)).
4. **« Local » ne veut pas dire « privé ».** Sur Android, la sauvegarde automatique des données d'application vers Google Drive est activée par défaut ([Android Developers](https://developer.android.com/identity/data/autobackup)). Un téléphone volé, ou un objet qui garde l'audio dans sa mémoire et reste dans une voiture forcée, expose aussi les idées.
5. **L'alimentation.** *Estimation* : la prise allume-cigare est protégée par un fusible de 10 à 20 A, prévu pour protéger le câblage de la voiture, pas un prototype. Un court-circuit dans l'objet peut donc chauffer longtemps avant que le fusible ne saute.

## Risques majeurs
| Risque | Probabilité | Impact | Piste de réduction |
|---|---|---|---|
| Batterie lithium endommagée par la chaleur ou chargée par temps de gel | Moyenne | Fort | **Pas de batterie** : alimentation USB seule. Sinon, supercondensateur ou LiFePO4 avec un circuit qui coupe la charge sous 0 °C et au-dessus de 45 °C. Ne pas laisser l'objet au soleil |
| Fixation qui ramollit ou lâche, objet dans les pédales ou projeté | Moyenne | Fort | Boîtier en ASA ou PETG, pas en PLA ; support du commerce vissé ou clipsé sur la console ou une grille d'aération ; poids minimal ; aucune fixation près des airbags ni sur le pare-brise |
| Court-circuit ou échauffement sur l'alimentation | Faible à moyenne | Fort | Adaptateur USB du commerce certifié, fusible ou polyfusible dans l'objet, aucun branchement direct au faisceau de la voiture |
| Distraction : regarder l'objet, vérifier que ça a enregistré | Moyenne | Fort | Bouton reconnaissable au toucher, bip de confirmation, aucun écran, aucune relance pendant la conduite |
| Contestation par l'assureur après un sinistre impliquant l'objet | Faible | Moyen | Demander par écrit à l'assureur si cet accessoire doit être déclaré |
| Fuite des idées ou de la voix des passagers (sauvegarde cloud, vol) | Moyenne | Moyen | Désactiver la sauvegarde automatique, chiffrer, effacer l'audio de l'objet dès le transfert |

## Prototype personnel : points complémentaires
- **Assurance.** Les victimes sont indemnisées dans tous les cas : la plupart des sanctions contre l'assuré (déchéance, réduction proportionnelle de l'art. L113-9) ne leur sont pas opposables (art. R211-13, [texte](https://french-business-law.com/french-legislation/legiscta000006158281-legiscta000006175427-section-iii-deductibles-exclusions-from-cover-forfeiture-and-recourse-by-the-insurer) ; [Cass. 2e civ., 2 avril 2026](https://www.labase-lextenso.fr/gazette-du-palais/2026-n13/non-paiement-des-cotisations-pas-d-incidence-pour-la-victime-de-l-accident-GPL489l0)). *Opinion* : un accessoire amovible branché en USB n'aggrave probablement pas le risque au sens de l'art. L113-4. Le vrai danger, c'est que l'assureur refuse de couvrir un incendie du véhicule dont l'objet serait la cause. **Avis de l'assureur ou d'un courtier nécessaire.**
- **Passagers.** L'exception domestique couvre probablement un enregistrement fait dans la voiture familiale. Elle cesse si l'appareil capte l'espace public ([CJUE, Ryneš](https://curia.europa.eu/jcms/upload/docs/application/pdf/2014-12/cp140175fr.pdf)) ou si les enregistrements sont partagés. Le droit pénal continue de s'appliquer : capter des paroles privées sans consentement est puni (art. 226-1 du Code pénal, [Juritravail](https://www.juritravail.com/code/code-penal/article/226-1)). Le consentement est présumé quand l'enregistrement se fait au vu et au su des personnes, d'où l'intérêt du bip et d'un voyant visible.
- **Fin de vie.** L'objet et sa batterie partent en point de collecte, pas à la poubelle.

## Second plan, si commercialisation
- **Ce qui redeviendra obligatoire :** marquage CE, sécurité radio et cybersécurité (EN 18031, depuis août 2025, [BSI](https://www.bsigroup.com/en-US/products-and-services/assessment-and-certification/product-testing-certification/radio-equipment-directive-cybersecurity-testing-for-radio-products/)), CRA complet en décembre 2027 ([Element](https://www.element.com/resources/articles/cyber-resilience-act-article-14-reporting-obligations-guide)), batterie amovible pour les appareils mis sur le marché à partir de février 2027 ([Deloitte Avocats](https://blog.avocats.deloitte.fr/reglement-europeen-sur-les-batteries-quelles-obligations-anticiper-en-2027/)), REP DEEE, RGPD (le porteur deviendrait éditeur), sécurité générale des produits (règlement 2023/988).
- **À quel moment :** dès le **premier exemplaire remis à quelqu'un d'autre, même gratuitement** : la mise à disposition gratuite compte comme une mise sur le marché. Prêter l'objet à des testeurs demande donc un avis préalable. **Avis professionnel nécessaire** à ce moment-là.
- **Pour ne pas fermer la porte dès maintenant :** module radio certifié, design sans batterie ou à batterie remplaçable, et aucune dépendance à un service cloud du porteur.
- **La promesse « contrôle et intimité » tient, mais seulement si elle se vérifie.** Cette cible est méfiante, et une promesse de confidentialité fausse serait une pratique commerciale trompeuse (Code de la consommation). Une application Android sans la permission INTERNET ne peut techniquement rien envoyer, et n'importe qui peut le vérifier dans son manifeste ([Android](https://developer.android.com/reference/android/Manifest.permission#INTERNET)). Il faut y ajouter un code source ouvert et la sauvegarde automatique désactivée. La promesse se fragilise dès qu'un LLM tourne dans le cloud : à ce moment-là, « local » devient « européen et sans rétention », qui est une promesse plus faible, vérifiable seulement par contrat.

## Hypothèses à valider
- **L'objet survit à l'habitacle.** Le laisser une journée d'été sur la plage arrière, puis une nuit de gel, et noter les déformations et les redémarrages ratés.
- **Le porteur appuie sans regarder.** Le tester à l'arrêt, les yeux fermés, 20 fois.
- **La prise USB de la voiture suffit.** Mesurer la tension au démarrage du moteur : des chutes de tension peuvent faire redémarrer l'objet.

## Questions au porteur de projet
1. L'objet a-t-il besoin d'une batterie, ou peut-il vivre seulement sur l'USB de la voiture ?
2. Où comptes-tu le fixer, et avec quelle matière ?
3. Le LLM tournera-t-il en local, ou dans un cloud (lequel) ?
4. Prévois-tu de prêter l'objet à des proches pour le tester ?
5. As-tu un écran sur l'objet ?

## Pré-mortem
Juin 2028. Le prototype a marché trois mois. En juillet, le boîtier en PLA, collé avec un adhésif double face près du volant, s'est ramolli au soleil. Il a glissé et le porteur a cherché le bouton du regard dans un virage. Sans accident, mais il a eu peur, puis a débranché l'objet. Une petite batterie LiPo, ajoutée « pour ne pas perdre le dernier enregistrement », avait aussi gonflé. L'idée meurt de **méfiance envers son propre objet**, pas de la loi. *Signal d'alerte précoce* : toute déformation ou tout bouton qu'il faut chercher du regard après le premier épisode de chaleur. *Probabilité estimée* : moyenne si le prototype est bricolé en PLA avec une batterie, faible avec un objet sans batterie, en ASA, sur un support du commerce.

## Mon verdict
**Vert sous conditions** pour le prototype personnel : aucune obligation lourde, à condition d'utiliser un module radio certifié, de n'avoir aucune batterie ou une chimie protégée, une fixation solide hors des airbags, aucun écran, et le bip. Il passe à l'orange dès que l'objet est prêté ou que le LLM part dans le cloud. Il passe au rouge si le porteur choisit une fixation bricolée près du volant.
