# Tour 2 : stratège marché (réunion n°2)

*4 décembre 2026. **[F]** fait sourcé, **[E]** estimation, **[O]** opinion.*

## Accords
- **Architecte technique : la capture autonome** (microSD comme source de vérité, aucun lien en roulant) **correspond à l'angle libre** que j'ai identifié. La limite d'Android 14 renforce cet angle face aux boutons BLE qui pilotent le téléphone (Flic), mais pas face à Pebble, dont la bague enregistre elle-même.
- **Produit et UX, modèle économique : le problème du porteur se règle peut-être sans objet** (de 18 à 65 € selon l'adaptateur). **Commercialement, seul l'argument « vie privée » tient.**
- **Risques et conformité : pas de batterie, module radio certifié.** C'est aussi un argument de vente face à la bague jetable de Pebble.
- **Modèle économique : plans ouverts et kits comme premier pas**, avec une option cloud européenne payante.

## Désaccords
- **Architecte technique : la version produit qu'il prévoit (BLE vers le téléphone, traitement sur le téléphone) reproduit l'architecture de Pebble**, et perd le seul différenciateur. Pour rester dans l'angle, trois conditions :
  1. la capture reste autonome, avec une grande mémoire et une synchronisation en différé, jamais de flux en direct ;
  2. le transfert reste un module interchangeable : BLE vers le téléphone une fois à l'arrêt, Wi-Fi vers un ordinateur, un NAS ou Home Assistant, ou la carte SD ;
  3. une application de bureau est proposée à côté de l'application Android.

  Le BLE devient alors une option, pas une dépendance.
- **Produit et UX : le galet amovible avec batterie, utilisable à pied**, dilue « pensé pour la voiture » et entre sur le terrain de Pebble, Plaud et Bee (Amazon, 74,99 $, cité par le modèle économique). Pour le produit, je garde l'objet fixe, alimenté par l'USB.
- **Modèle économique, et ma propre fiche : le premier acheteur n'est sans doute pas « 18-35 ans, voiture peu chère ».** Le persona Léa (produit et UX) n'a ni serveur ni goût pour le montage, et « Ok Google » lui est gratuit. [O] Les premiers acheteurs plausibles sont **les auto-hébergeurs soucieux de leur vie privée, de tout âge**. [F] Home Assistant revendique plus de 2 millions d'installations actives ([Open Home Foundation](https://www.openhomefoundation.org/blog/the-first-of-many-our-2025-annual-report/)).
- **Volumes (modèle économique).** Mes 5 000 objets sont un **total atteignable sur plusieurs années**, pas une part captée. En capter 1 400 à 3 700 (28 à 74 %) sans publicité **n'est pas crédible en France seule**. [E] À l'échelle de l'UE (environ 6 fois le parc français), on arrive à quelque 30 000 objets : le point mort tombe à 5 à 12 % de part, ce qui est exigeant mais concevable. **L'objet fini n'est donc crédible qu'à l'échelle européenne, après preuve de la demande.** Les kits, eux, n'ont pas de point mort à franchir.
- **Modèle économique : le test de publication.**
  - **Où publier.** Pour les bricoleurs : Hackaday, r/esp32, r/selfhosted, forum Home Assistant. Pour la cible : vidéos courtes (TikTok, Reels, Shorts) tournées dans une voiture ancienne, centrées sur l'usage et non sur la technique, plus des communautés soucieuses de vie privée sans être bricoleuses (r/degoogle, forums Obsidian francophones).
  - **Comment mesurer.** Un lien suivi par canal, et la question « Saurais-tu monter un kit ? » dans le formulaire. Sans cela, « un tiers hors bricoleurs » ne se mesure pas.
  - **Le seuil.** [E] 300 inscrits suffisent pour les kits. Pour l'objet fini, si 10 à 20 % passent à l'achat, cela fait 30 à 60 acheteurs, loin d'un lot de 500. Je propose donc un second seuil : **environ 2 000 abonnés sur une page de pré-lancement (Crowd Supply ou Kickstarter), plus des précommandes remboursables.**

## Angles morts
- **Pebble Index 01 pour l'usage personnel : oui, à essayer avant de construire, si elle est livrable en Europe.** À 75-99 $, c'est une version 0 moins chère que le dictaphone Sony (architecte, produit et UX). Elle teste l'habitude du bouton, le français et le bruit de la voiture. C'est aussi une veille concurrentielle : **si elle suffit au porteur, le projet devient un loisir et la porte commerciale se rétrécit.** Réserves : bugs sous Android, batterie non rechargeable, sauvegarde automatique Android. Il faut aussi juger si maintenir le pouce appuyé en parlant est acceptable en conduite (rôle risques et conformité).
- **Pebble peut ajouter un « mode voiture » à tout moment** : son application est ouverte. Notre différence tient au matériel (fixe, sans batterie, autonome), pas au logiciel.

## Mon verdict révisé
**Inchangé, précisé.** Orange tendant au rouge pour un objet fini vendu en France ; vert pour les plans ouverts et les kits. Je passe à l'orange franc si le pré-lancement dépasse environ 2 000 abonnés européens, majoritairement hors bricoleurs.
