# Tour 2 (réunion n°2) : produit et expérience utilisateur

## Accords
- **L'objet enregistre lui-même, la carte microSD fait foi, rien n'est effacé avant l'accusé de réception** (`architecte-technique`) : c'est ma promesse « aucune idée perdue ». Je reprends son bouton déporté près du levier, avec l'électronique à l'ombre.
- **Pas de batterie, une fixation solide, aucun écran, un bip et un voyant pour les passagers** (`risques-conformite`). J'ajoute à mes critères son test des 20 appuis à l'arrêt, les yeux fermés.
- **Se méfier de l'enlisement** (`risques-conformite`, `business-model`) : un plafond d'heures et une première version qui roule vite.
- **« Vraiment sans téléphone » et « pensé pour la voiture »** (`strategie-marche`) : ce sont les bons axes de différenciation.

## Désaccords
- **Mon galet aimanté amovible : je l'abandonne** (réponse à `risques-conformite`). Sans batterie, le retirer n'a plus d'intérêt. Au choc, un objet pèse au moins 20 fois son poids (environ 0,8 kgf pour 40 g), et un aimant tient moins bien en glissement qu'en traction (estimation) : il risque de lâcher. Je retiens donc un gros bouton concave à picot, collé ou vissé sur la console en ASA ou PETG, relié par câble à un boîtier fixé à l'ombre.
- **« Rien à faire à l'arrivée » ne tient pas avec l'architecture proposée** (`architecte-technique`). Si la prise USB est coupée au retrait de la clé, les idées du dernier trajet ne partent qu'au démarrage suivant. Je l'accepte, à trois conditions :
  1. le voyant indique au démarrage qu'il reste des idées en attente ;
  2. le récapitulatif signale « N idées encore sur l'objet » au lieu de les taire ;
  3. le critère passe de « dans le coffre sous 24 h » à « au plus tard après le trajet suivant ».
  Son test de 10 minutes (portée du Wi-Fi, prise USB) devient prioritaire : il décide du parcours.
- **Le récapitulatif dépend d'une machine allumée à la maison** (`architecte-technique`). Si elle dort à 20 h 30, l'habitude du soir disparaît. Le récapitulatif doit être rattrapé dès son réveil, jamais en double.
- **La bague Pebble Index 01 « répond déjà au problème du porteur »** (`strategie-marche`) : en partie seulement. Son geste est meilleur (le pouce, sans lâcher le volant), mais il faut maintenir l'appui pendant toute la dictée, le français n'est pas garanti, Android a des bugs et la livraison en Europe est incertaine. Ce n'est pas un meilleur point de départ, c'est un **étalon** : si elle est livrable en France vers 100 €, deux semaines d'essai en parallèle mesureraient ce que l'objet fixe apporte en plus.
- **Ma V0 « dictaphone du commerce »** : je corrige mon prix. Le modèle de l'architecte coûte environ 110 €, plus que sa carte ESP32 (40 à 60 €) : la V0 ne fait gagner que du temps (5 à 10 h contre 40 à 80 h). Sans échéance, j'accepte une **V1 minimale** sur ESP32 si elle roule vite : bouton, bip, carte SD, transfert manuel ; serveur, Wi-Fi et LLM ensuite.
- **Le câble neuf ou l'adaptateur sans fil** : je maintiens le fait, mais je change la façon de le présenter. Ce n'est pas « tu n'as pas besoin d'objet ». Réparer Android Auto règle la navigation et la musique, mais la capture passerait par Gemini, donc par Google, contre son exigence de vie privée. L'objet se justifie par le hors-ligne, le téléphone non touché et les données gardées chez soi. C'est une ligne de comparaison, pas un préalable.

## Angles morts
- **Le temps de démarrage.** Si l'objet n'est alimenté que contact mis, un appui pendant le démarrage ne doit pas se perdre : il faut le mémoriser, puis enregistrer dès que l'objet est prêt. Une lueur faible sur le bouton suffit à dire « prêt », sans bip à chaque démarrage.
- **Trois sons au plus** (`architecte-technique`). Mon parcours en demandait cinq. Je supprime l'appui long d'annulation : on dit « annule » pendant la dictée, et c'est traité le soir. Il reste **un seul geste** (appui court) et trois sons (début, fin, erreur), ce qui fait moins d'erreurs au volant.
- **Le voyant la nuit** éblouit : il faut l'atténuer, hors du champ de vision du conducteur mais visible des passagers.
- **La vidéo de 30 secondes « dans une voiture »** (`business-model`). Montrer l'objet manipulé en roulant contredirait la règle de la réunion n°1 (pas de « en conduisant » dans les messages). Il faut filmer le geste à l'arrêt, avec un message centré sur « ne pas toucher au téléphone ».

## Mon verdict révisé
**Vert maintenu pour le prototype personnel, avec un parcours simplifié** : un seul geste, un bouton fixe déporté, plus d'aimant amovible, une V1 minimale sur ESP32 (ou la V0 si le porteur préfère), et Pebble comme étalon s'il est disponible. Le transfert et le récapitulatif doivent supporter une prise USB coupée et un serveur éteint. **Orange inchangé pour le volet commercial.**
