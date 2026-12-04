# Tour 2 : produit et expérience utilisateur

## Accords
- **Logiciel d'abord, objet ensuite** (`architecte-technique`, `business-model`, `strategie-marche`, `risques-conformite`). Mon pilote avec bouton du commerce, l'option C de l'architecte et le test à 20 testeurs du modèle économique doivent fusionner en un seul pilote.
- **Le contournement gratuit est plus fort que je ne l'écrivais** (`strategie-marche`, `business-model`). Gemini dans Android Auto prend déjà des notes dans Keep à la voix. Le pilote doit donc comparer notre parcours à cette référence, et pas seulement à un mémo vocal.
- **Aucune relance vocale pendant la conduite** (`risques-conformite`).
- **Version musicien hors MVP** : unanimité.

## Désaccords
- **Supprimer l'audio par défaut après transcription** (`risques-conformite`). Je conteste la suppression immédiate. En cabine bruyante, la transcription sera parfois fausse, et l'audio est alors le seul moyen de récupérer l'idée. Le perdre détruit la promesse « ne plus perdre d'idée ». L'architecte recommande aussi de conserver l'audio. Je propose un compromis :
  - l'audio est conservé uniquement sur l'appareil ou dans le coffre de l'utilisateur, jamais chez le porteur ;
  - il est supprimé automatiquement lorsque l'utilisateur valide la transcription, ou au plus tard après 7 jours (durée à arbitrer avec `risques-conformite`) ;
  - l'utilisateur peut choisir de le garder.
- **Un pilote Android uniquement** (`architecte-technique`). Techniquement sage, il biaise l'échantillon vers les utilisateurs qui ont déjà la meilleure alternative gratuite (Gemini dans Android Auto). Il faut une branche iOS dans le pilote, même dégradée (voir plus bas).
- **Le coffre ouvert comme critère d'achat** (`strategie-marche`, `business-model`). C'est mon opinion : ce critère parle aux technophiles (Obsidian, Notion), pas forcément aux gros rouleurs. Ces derniers perçoivent la valeur au moment du récapitulatif, pas au moment du stockage. Il faut tester les deux messages séparément sur la page d'atterrissage.
- **Les commerciaux terrain comme cible payante** (`business-model`). La piste est intéressante, mais le problème change : un compte rendu de visite est une obligation structurée versée dans un CRM, pas une idée spontanée. Autre persona, autre acheteur : hypothèse parallèle, hors MVP « idées ».

## Angles morts
- **Mon parcours ne tient pas sur iPhone.** L'architecte signale qu'iOS ne permet pas de démarrer de façon fiable un enregistrement en arrière-plan avec un bouton Bluetooth. Ajustements :
  1. Le pilote démarre sur Android avec bouton et application.
  2. La branche iOS passe par le bouton vocal du volant, qui lance Siri, puis un raccourci « Note d'idée ». L'architecte doit confirmer que ce parcours fonctionne sans regarder l'écran.
  3. La contrainte iOS est, à ce stade, le seul argument utilisateur solide en faveur d'un objet dédié, qui enregistre sur sa propre mémoire. Je réoriente donc mon hypothèse H2 : on mesure l'écart entre les branches Android et iOS. Si les utilisateurs d'iPhone captent nettement moins d'idées, l'objet gagne une raison d'exister.
- **Écoute uniquement à l'appui** (`risques-conformite`). Cette exigence est compatible avec mon parcours (appui, bip, arrêt par un second appui ou par le silence), mais elle impose deux corrections. Le mot d'éveil vocal passe de « plus tard » à « exclu ». Un voyant ou un bip doit aussi rendre l'enregistrement perceptible par les passagers. À la prise en main, une phrase leur rappellera de prévenir leurs passagers.
- **Le récapitulatif ne doit jamais arriver pendant la conduite.** Personne ne l'a relevé : une notification « 3 idées résumées » reçue en roulant recrée la distraction. Le récapitulatif ne part qu'après l'arrêt du trajet (détection de fin de trajet) ou à heure fixe le soir.
- **Zones blanches.** L'enregistrement doit fonctionner hors ligne, avec traitement différé, sinon la première idée perdue ruine la confiance.
- **Le consentement au traitement cloud est une étape de prise en main.** Le choix local ou cloud (`risques-conformite`) se pose une seule fois, à l'installation, en une phrase.
- **Cadre du pilote.** Tant que l'avis de l'avocat n'est pas rendu, il faut recruter des testeurs avec une charte d'usage écrite (bouton fixé avant le départ, jamais de manipulation du téléphone) et ne pas employer « en conduisant » dans les messages de recrutement.

## Mon verdict révisé
**Orange, inchangé sur le fond.** Mon parcours MVP tient, à trois ajustements près :
- Android d'abord, avec une branche iOS qui passe par Siri ;
- audio conservé chez l'utilisateur jusqu'à validation ou 7 jours au plus, au lieu d'une suppression immédiate ;
- récapitulatif bloqué pendant la conduite.

Je passe au vert si le pilote fusionné atteint au moins 3 captures par semaine et au moins 50 % d'idées rouvertes, sur les deux branches.
