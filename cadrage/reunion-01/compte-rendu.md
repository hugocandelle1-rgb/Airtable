# Réunion de cadrage n°1 : carnet vocal d'idées

- **Date :** 4 décembre 2026
- **Animation :** maestro
- **Panel :** stratège marché, modèle économique, produit et expérience utilisateur, architecte technique, risques et conformité
- **Base de travail :** [fiche projet v1](fiche-projet.md), deux tours (analyse indépendante, puis réactions croisées)
- **Contributions complètes :** fichiers `tour1-*.md` et `tour2-*.md` de ce dossier

> **Limites.** Les contraintes du porteur (budget, délai, compétences, objectif) n'étaient pas connues : le panel a raisonné par scénarios. Plusieurs sites (OpenAI, Mistral, arXiv) n'ont pas pu être ouverts directement, et des prix viennent de résultats de recherche ; ils sont à reconfirmer. Les montants marqués « estimation » ont été faits par analogie, sans devis. Les chiffres de Plaud sont déclarés par l'entreprise.

---

## 1. La fiche projet telle qu'analysée

Un petit objet de poche, de type dictaphone, pour ne plus perdre les idées qui viennent quand on a les mains prises, en particulier en voiture. Il enregistre, transcrit, range l'idée dans un « coffre » choisi par l'utilisateur (cloud ou local), puis un modèle de langage (LLM) la résume, pose des questions de relance et met en avant les idées prometteuses. L'interface est minimaliste : un outil, pas une distraction. Une version pour musiciens est envisagée : fredonnement conservé et converti en MIDI.

## 2. Verdict du panel

| Rôle | Tour 1 | Tour 2 |
|---|---|---|
| Stratège marché | Orange | Orange, plus net (vert si une niche B2B paie) |
| Modèle économique | Orange (rouge pour l'objet) | Orange, précisé (rouge pour l'objet avant 2027) |
| Produit et UX | Orange | Orange, inchangé, parcours ajusté |
| Architecte technique | Orange tendant au vert | Inchangé |
| Risques et conformité | Orange | Orange, pour une autre raison |

**Verdict global : orange.** L'idée répond à un besoin réel, et des gens paient déjà pour ce type de produit. Mais elle arrive sur un marché occupé, face à un substitut gratuit déjà installé dans la voiture. Le panel est unanime sur la marche à suivre : **valider l'usage avec du logiciel avant de fabriquer quoi que ce soit.**

- **Feu vert immédiat** pour une preuve d'usage sans code, sur les propres trajets du porteur : moins de 1 000 €, quelques jours.
- **Feu orange** pour une application, de 25 à 65 k€ conformité comprise, à lancer seulement si le pilote atteint des seuils fixés à l'avance (section 7).
- **Feu rouge aujourd'hui** pour l'objet dédié : 120 à 300 k€ et plus de 12 à 18 mois avant la première vente, avec une réglementation qui se durcit en 2027.
- **Hors du premier produit :** la version pour musiciens.

## 3. Points forts

| Point fort | Soutenu par |
|---|---|
| **Le besoin est prouvé et se paie.** Plaud revendique plus de 2 millions d'enregistreurs vendus, plus de 100 M$ de revenus récurrents annuels et près de 50 % d'utilisateurs payants (juin 2026). La bague Pebble Index 01 (75 à 99 $) vise exactement « ne pas perdre une idée ». | Marché, modèle économique |
| **Les briques techniques sont mûres et presque gratuites à l'usage.** Environ 0,4 centime par idée (transcription à 0,003 $/min et petit LLM), moins de 1 $ par mois pour un utilisateur moyen. La transcription peut même se faire sur le téléphone, gratuitement. | Architecte, modèle économique |
| **Le moment d'usage est net et facile à observer** : le long trajet. Les testeurs sont faciles à cibler et les mesures rapides. | Produit |
| **Le principe « outil, pas distraction » va dans le sens de la sécurité routière.** C'est un bon argument face aux régulateurs et aux assureurs. | Produit, risques |
| **La valeur payante est dans l'« après »** : résumé, tri, relances et récapitulatif. La transcription seule est gratuite partout. | Produit, modèle économique |
| **Le coffre choisi par l'utilisateur réduit la responsabilité du porteur**, qui détient moins de données. | Risques, architecte |

## 4. Points faibles

### Volet commercial
1. **Le concurrent principal est gratuit et déjà dans la voiture** (point le plus grave, unanime). Gemini dans Android Auto prend des notes vocales dans Google Keep ; Siri se déclenche par le bouton vocal du volant ; le Dictaphone d'Apple transcrit et résume.
2. **Le panel n'a pas trouvé d'avantage défendable clair.** Le « coffre ouvert » est déjà proposé gratuitement par Voicenotes (condition d'entrée, pas un avantage, selon le stratège). Le positionnement « idées » est visé par Pebble et Sandbar (23 M$ levés). Restent comme pistes : la qualité des relances et du récapitulatif, le français, et un traitement local ou européen.
3. **En grand public, un client rapporterait à peu près ce qu'il coûte à acquérir** (rapport valeur vie client / coût d'acquisition estimé entre 0,5 et 1,9, pour un minimum sain de 3). Il faut 1 000 à 1 600 abonnés payants pour couvrir les frais d'une application, soit 20 000 à 50 000 utilisateurs gratuits si 3 à 5 % passent au payant (estimations).
4. **Un objet vendu sans abonnement ne couvre pas le coût de l'IA**, qui revient chaque mois.
5. **La version pour musiciens est déjà servie** par des applications bon marché (Hum2MIDI, Nada, Memody, SoundToMIDI à 2,99 $).

### Volet technique
1. **iOS bloque le démarrage d'un enregistrement en arrière-plan par un bouton Bluetooth.** Sur iPhone, la promesse « un appui et ça enregistre » ne tient pas sans Siri ou sans objet dédié.
2. **L'objet dédié coûte l'application plus le matériel.** Il faut une application compagnon de toute façon, et un microcontrôleur ne fait tourner ni transcription ni LLM : tout le traitement reste sur le téléphone ou dans le cloud.
3. **Un « objet de poche » ne se saisit pas sans lâcher le volant.** Il faut une commande fixe, et un bouton fixé sur le volant gênerait l'airbag (les constructeurs l'interdisent).
4. **Le bruit de l'habitacle dégrade la transcription.** Il faut pouvoir réécouter l'audio.
5. **La conversion d'un fredonnement en MIDI n'est pas fiable** (Spotify dit lui-même de Basic Pitch qu'il reste « loin de la précision humaine »). Au mieux, un brouillon à corriger.
6. **Chaque connecteur de coffre coûte 1 à 2 semaines de développement plus de la maintenance.** Airtable convient comme coffre personnel, pas comme socle pour tous les utilisateurs (5 requêtes par seconde et par base).

## 5. Risques majeurs

| Risque | Probabilité | Impact | Réduction |
|---|---|---|---|
| Les utilisateurs se contentent de l'assistant vocal gratuit | Forte | Fort | Pilote comparatif contre Gemini et Siri, avec critère d'arrêt chiffré |
| Le projet devient « application seulement », puis une fonction absorbée par Apple ou Google | Moyenne | Fort | Critères d'arrêt écrits avant le pilote, et respectés |
| Infraction ou accident attribués à l'usage au volant, ou communication jugée trompeuse | Moyenne | Fort | Avis d'un avocat en droit routier avant tout recrutement ou marketing ; commandes du véhicule ou console, jamais le volant lui-même ; aucune interaction pendant la conduite |
| Voix des passagers captée et données envoyées hors UE | Forte | Moyen à fort | Enregistrement à l'appui uniquement, bip ou voyant, transcription sur l'appareil ou en UE, analyse d'impact (AIPD), contrats de sous-traitance |
| Fuite ou réutilisation des idées des utilisateurs | Moyenne | Fort | Fournisseurs sans entraînement et à rétention nulle, chiffrement, aucune copie chez le porteur |
| Dépendance aux fournisseurs d'IA (retrait de modèles, conditions, conservation imposée par un juge) | Moyenne | Moyen | Couche d'abstraction, fournisseur européen (Mistral) maintenu en alternative réelle |
| Objet matériel hors budget et hors délai | Forte (si lancé) | Fort | Ne pas le lancer avant validation ; module radio pré-certifié ; partenaire électronique |
| Dispersion entre trois cibles et deux produits | Forte | Moyen | Une seule cible au lancement |

## 6. Désaccords et arbitrages

**a. Garder ou supprimer l'audio** (produit et architecte contre risques).
L'audio sert à rattraper une transcription fausse dans une voiture bruyante, mais il contient la voix des passagers.
→ **Compromis proposé par le maestro** : l'audio reste **uniquement sur le téléphone**, chiffré, et il est supprimé quand l'utilisateur valide la transcription ou au bout de 7 jours. Il n'est jamais conservé sur un serveur. L'utilisateur peut choisir de le garder. *Le rôle risques n'a pas encore réagi à ce compromis : à confirmer à la prochaine réunion.*

**b. Faire le pilote sur Android seulement, ou aussi sur iPhone** (architecte contre produit).
Android seul est techniquement plus sûr, mais il ne teste que les utilisateurs qui ont déjà la meilleure alternative gratuite.
→ **Arbitrage** : pilote sur **Android avec bouton**, plus une **branche iPhone par Siri** (« Dis Siri, idée dans Carnet » : Siri dicte et transmet le texte, sans audio). **L'écart entre les deux branches est la mesure qui décidera de l'objet** : si les utilisateurs d'iPhone captent nettement moins d'idées, l'objet dédié a une vraie raison d'exister (c'est la seule réponse robuste à la limite d'iOS).

**c. « Application d'abord » : bonne stratégie ou piège ?** (risques contre le reste du panel).
→ **Arbitrage** : le panel maintient « logiciel d'abord », et le maestro retient la condition posée par les risques : **les critères d'arrêt sont écrits avant le pilote** (section 7).

**d. Grand public ou commerciaux itinérants** (stratège et modèle économique contre produit).
Les commerciaux de PME sont des clients qui paient (10 à 20 € par poste et par mois) et leur besoin se mesure. Mais dicter des comptes rendus de visite est un autre produit que capter des idées. Ce segment a déjà ses acteurs chez les clients de Salesforce et HubSpot, et il exige un avis en droit du travail (obligation de sécurité de l'employeur, consultation du CSE, données des clients).
→ **Non tranché : c'est une décision du porteur.** Le panel ne peut pas choisir à sa place la nature du produit.

**e. Dépendance aux fournisseurs d'API : faible ou moyenne ?**
→ **Retenu : moyenne.** Le prix n'est pas le sujet (le LLM pèse environ 15 % du coût de l'IA), mais le retrait des modèles, les changements de conditions et les décisions de justice le sont.

**f. Récapitulatif quotidien par courriel.**
Il obligerait à stocker les idées sur un serveur, ce qui contredit « aucune copie chez le porteur ».
→ **Retenu** : le récapitulatif est généré sur le téléphone ou écrit dans le coffre, et **jamais envoyé pendant la conduite**.

## 7. Hypothèses à valider en priorité

Ces cinq hypothèses conditionnent tout le reste. Les seuils sont des estimations du panel ; ils sont à fixer définitivement **avant** le pilote.

| # | Hypothèse | Test | Seuil proposé |
|---|---|---|---|
| H1 | Les gros rouleurs perdent des idées qui comptent, plusieurs fois par semaine | 15 à 30 entretiens sur le dernier long trajet | Au moins la moitié cite un cas récent et concret |
| H2 | Notre parcours fait capter plus d'idées que l'assistant vocal gratuit | Pilote de 2 à 3 semaines, 10 à 20 conducteurs, comparé à une semaine avec Gemini ou Siri seul | Au moins 3 captures par semaine et par conducteur, et mieux que l'assistant |
| H3 | Le résumé et le récapitulatif font revenir sur les idées | Même pilote, avec et sans récapitulatif | Au moins 50 % d'idées rouvertes sous 7 jours |
| H4 | Quelqu'un paie | Page de présentation à deux messages (« coffre ouvert » contre « récapitulatif ») avec prépaiement, ou pilote payant en entreprise | Au moins 1 % de prépaiement, ou 2 à 3 PME qui paient |
| H5 | La transcription reste exploitable dans une voiture bruyante | 20 à 50 enregistrements en conduite réelle (porteur passager), passés dans 2 ou 3 moteurs | Transcriptions jugées utilisables sans réécoute dans la majorité des cas |

**Signal d'arrêt** : moins de 30 % des testeurs utilisent encore l'outil après 2 semaines.

## 8. Questions au porteur de projet

Dédoublonnées et classées par importance.

1. **Quel est l'objectif ?** Entreprise rentable, projet personnel ou preuve de concept ? Avec quel budget mobilisable sans financement extérieur, et quel délai ?
2. **Qui fait quoi ?** Quelles compétences as-tu ou as-tu autour de toi (développement mobile, électronique, design) ? As-tu un réseau dans une cible (directeurs commerciaux, musiciens, autre) ?
3. **L'objet est-il essentiel à ta vision**, ou un moyen parmi d'autres d'obtenir « un appui, zéro écran » ? Acceptes-tu de commencer sans matériel ?
4. **Quelle cible unique pour démarrer ?** Gros rouleurs grand public, commerciaux de PME (qui ferait glisser le produit vers des comptes rendus de visite), ou toi-même d'abord ?
5. **As-tu essayé** Gemini dans Android Auto, Siri ou une bague Pebble pour ce besoin ? Qu'est-ce qui ne t'a pas convenu ? Et ton téléphone est-il un iPhone ou un Android ?
6. **Que doit devenir une idée une fois captée ?** Une note, une tâche, un message ? Quel coffre utilises-tu, et pourquoi Airtable ?
7. **Confidentialité** : les idées peuvent-elles quitter l'appareil, et quitter l'UE ?
8. **Musique** : acceptes-tu de reporter la version pour musiciens après le premier produit ?

## 9. Prochaines étapes proposées

1. **Répondre aux questions de la section 8.** Les réponses serviront de base à la réunion n°2.
2. **Semaine 1, preuve d'usage sans code** sur tes propres trajets : un raccourci téléphone, un service d'automatisation (Make ou n8n), un service de transcription européen, un LLM, puis ton coffre (dossier Markdown, Notion ou ton propre Airtable). Coût : moins de 30 €/mois. On mesure en même temps la qualité de transcription en voiture (H5).
3. **Écrire les critères d'arrêt** de la section 7 avant tout recrutement de testeurs.
4. **Consulter un avocat en droit routier** (environ 0,3 à 1 k€, une heure), et préparer une charte de pilote conforme au RGPD : note d'information, consentement écrit, durée de conservation, outils sans entraînement sur les données.
5. **Entretiens et page de présentation** (H1 et H4), pour 300 à 500 € de publicité.
6. **Pilote de 2 à 3 semaines** (H2 et H3) : Android avec bouton multimédia, branche iPhone par Siri, comparaison avec l'assistant natif.
7. **Décision** : application (25 à 65 k€) si les seuils sont atteints. Objet dédié seulement si, en plus, l'écart entre Android et iPhone le justifie et qu'au moins 100 k€ et un partenaire électronique sont disponibles.
