# Tour 1 (réunion n°2) : produit et expérience utilisateur

## Ma lecture de l'idée
Le porteur veut un « bouton à idées » qui marche seul dans sa voiture, sans toucher le téléphone ni dépendre d'Android Auto. Le soir, il retrouve dans son coffre des idées propres, résumées et relancées. Le produit réussit si le geste au volant est aveugle et sûr, si l'objet ne perd jamais une idée et si le récapitulatif du soir est lu.

## Points forts
- **Utilisateur unique, besoin vécu, développeur sur place** : le porteur peut améliorer le prototype chaque semaine, sans recruter de testeurs.
- **Capture hors ligne et sans téléphone** : on supprime le maillon défaillant (câble, Android Auto). C'est aussi plus simple : l'objet n'a besoin d'aucune connexion pendant la conduite.
- **Bonne séparation des moments** : au volant, on ne fait que capter, et on ne retravaille l'idée qu'à l'arrêt. Cette séparation est cohérente avec la sécurité routière.

## Points faibles
- **Le problème du porteur se règle peut-être pour moins de 70 €.** Google attribue souvent les déconnexions filaires au câble ([support Google](https://support.google.com/androidauto/answer/6348190)), et un adaptateur sans fil coûte de 55 à 65 € ([Le Café du Geek](https://lecafedugeek.fr/test-aawireless-two-ladaptateur-android-auto-sans-fil-qui-libere-vos-trajets/), [Dealabs](https://www.dealabs.com/bons-plans/aawireless-two-adaptateur-android-auto-sans-fil-conversion-facile-plug-play-bluetooth-3461241)). L'objet doit donc aussi se justifier par la vie privée et l'autonomie, pas seulement par la fiabilité.
- **Le problème du porteur n'est pas celui de la cible.** Par définition, la cible n'a pas Android Auto. Son problème partagé serait plutôt : « capter une idée sans toucher le téléphone et sans assistant qui écoute ».
- **Un ingénieur risque de soigner le matériel avant l'usage.** La valeur se joue le soir, dans le récapitulatif.

## Risques majeurs
| Risque | Probabilité | Impact | Piste de réduction |
|---|---|---|---|
| Objet mal placé : il faut le chercher des yeux ou lâcher le volant trop longtemps | Moyenne | Fort | Choisir l'emplacement à l'arrêt, puis le valider sur des trajets connus ; jamais sur le volant ni sur l'airbag |
| Idée perdue (batterie vide, transfert raté) : la confiance s'effondre | Moyenne | Fort | Aucun fichier effacé avant accusé de réception ; alerte de batterie au démarrage |
| Coffre « cimetière » : idées captées mais jamais relues | Forte | Moyen | Récapitulatif court, statuts, test de privation (voir annexe C) |
| Des semaines de matériel avant le premier usage réel | Forte | Moyen | Étape 0 avec un dictaphone du commerce |
| Voix des passagers enregistrée sans qu'ils le sachent | Moyenne | Moyen | Voyant rouge visible et bip à chaque début d'enregistrement |

## Hypothèses à valider
- **Un seul bouton, trouvé sans regarder, suffit.** Test : étape 0, une à deux semaines avec un dictaphone du commerce à un bouton (environ 30 à 60 €, estimation) fixé à l'emplacement prévu. Le soir, le porteur transfère les fichiers par câble et lance un script de transcription et de résumé. On teste ainsi le geste, l'emplacement, le bruit et le récapitulatif avant de souder quoi que ce soit.
- **La transcription reste exploitable dans l'habitacle** (H5 de la réunion n°1) : 20 à 50 enregistrements réels.
- **Le récapitulatif est lu et fait agir** : mesure sur 3 à 6 semaines (annexe C).
- **La cible a le même problème, sans contournement satisfaisant** : 5 à 10 entretiens (annexe D).

## Questions au porteur de projet
1. Ta voiture a-t-elle une boîte manuelle ou automatique ? Quelle place libre y a-t-il sur la console, et quelle prise (USB ou allume-cigare) ?
2. As-tu essayé un autre câble, un adaptateur sans fil, ou « Ok Google » avec le téléphone dans un support ? Si tu les écartes, est-ce pour la fiabilité ou pour la vie privée ?
3. Combien d'idées perds-tu par semaine, et sur quels trajets (durée, fréquence) ?
4. Où veux-tu relire tes idées le soir (dossier Markdown ou Obsidian, Airtable, Notion) ?
5. Acceptes-tu une étape 0 d'une à deux semaines avec un dictaphone du commerce ?

## Mon verdict
**Vert pour le prototype personnel**, à deux conditions : une étape 0 avec un dictaphone du commerce, et des critères de réussite écrits d'avance. **Orange pour le volet commercial** : le problème de la cible reste à prouver. Je passerais à l'orange sur le prototype si aucun emplacement ne permet un geste sans regarder, ou si le récapitulatif n'est plus lu au bout de 3 semaines.

---

## Annexe A : parcours du prototype personnel

1. **Avant le départ.** L'objet est clipsé sur sa base aimantée, collée sur la console à portée de la main droite. Dans une voiture bon marché à boîte manuelle, la main va déjà vers le levier de vitesses, donc le geste est naturel (opinion). On ne touche rien au démarrage. Si la batterie est faible ou la mémoire pleine, trois bips graves le signalent.
2. **L'idée surgit.** Un appui court lance l'enregistrement : bip montant et voyant rouge fixe, visible par les passagers. La main revient au volant aussitôt (enregistrement par bascule, pas en maintenant le bouton).
3. **Arrêt.** Un nouvel appui court : double bip descendant, qui veut dire « c'est gardé ». L'enregistrement ne s'arrête pas sur un silence, pour ne pas couper une pause de réflexion. Il s'arrête de lui-même après 3 minutes, avec un bip d'avertissement 15 secondes avant (durées estimées, à ajuster).
4. **Compléter.** On fait une nouvelle capture qui commence par « suite… ». Le traitement du soir la fusionne avec l'idée précédente. Le geste reste le même et il n'y a rien à apprendre.
5. **Annuler.** Un appui long de 2 secondes pendant l'enregistrement ou juste après : bip grave long. L'idée part dans une corbeille, purgée au bout de 7 jours. On peut aussi dire « annule » : c'est traité le soir.
6. **Arrivée.** Le porteur n'a rien à faire. L'objet transfère ses fichiers dès qu'il voit le Wi-Fi du domicile ou le téléphone (choix laissé à l'architecte). Il les efface seulement après accusé de réception. Un voyant orange lent signale des idées en attente, et un éclair vert confirme que tout est transféré.
7. **Rangement dans le coffre.** Une fiche Markdown par idée, rangée par date. Elle contient un titre de 5 à 8 mots, un résumé en 2 ou 3 phrases, la transcription, l'audio (gardé 7 jours ou jusqu'à validation, comme convenu en réunion n°1), un statut (nouvelle, à creuser, en cours, classée) et des étiquettes. Pas de localisation GPS.
8. **Récapitulatif.** Une seule note par soir, à heure fixe (par exemple 20 h 30), et seulement s'il y a eu des idées. Jamais pendant la conduite. Elle tient en un écran : l'idée la plus prometteuse d'abord, puis une ligne par idée avec un lien vers sa fiche. Les transcriptions douteuses sont marquées « à réécouter ».
9. **Relances du LLM.** Au plus 2 ou 3 questions ouvertes et concrètes par idée, toujours écrites dans la fiche (par exemple : « quel est le premier pas ? », « qui en aurait besoin ? »). Un seul rappel à 7 jours pour une idée prometteuse restée sans réponse. Le dimanche, une sélection : « 3 idées qui méritent une suite ». Aucune relance sur une idée classée.
10. **Retravail du soir.** Le porteur répond dans la fiche et change le statut. Plus tard, il pourra répondre à la voix avec l'objet, une fois retiré de sa base.

## Annexe B : forme physique
- **Galet de 4 à 5 cm de diamètre** (estimation : tient dans la paume et se met dans une poche), posé sur une base aimantée orientée. On le retire pour le recharger ou s'en servir à pied.
- **Un seul gros bouton**, concave, avec un relief central (un petit picot) : on le trouve au toucher, et l'aimant le remet toujours dans le même sens. Trois gestes au maximum : appui court, appui long, et le mot « suite ». Un second bouton ajouterait des erreurs sans apporter de valeur au volant.
- **Pas d'écran**, exclu : il attirerait le regard. Les retours passent par les sons (pour le conducteur) et un voyant (pour les passagers).

## Annexe C : périmètre et critères de réussite

| Indispensable | Plus tard | Exclu |
|---|---|---|
| Capture hors ligne à un bouton, avec bips et voyant | Réponse vocale aux relances | Écran |
| Aucune perte : stockage local jusqu'à accusé de réception | Regroupement d'idées voisines, recherche | Mot d'éveil, écoute permanente |
| Transfert automatique à l'arrivée | Connecteurs Airtable et Notion | Toute interaction avec le LLM en conduite |
| Transcription en français, fiche par idée | Classement des idées prometteuses sur plusieurs semaines | Version musiciens (sauf avis du porteur) |
| Annulation, « suite » | Application compagnon | Géolocalisation |
| Récapitulatif du soir | Sélection du dimanche | Notifications en conduite |

**Après 4 à 6 semaines, le prototype remplit sa mission si** (seuils estimés, à figer avant de commencer) :
1. Aucune idée n'a été perdue à cause de l'objet : chaque appui se retrouve dans le coffre sous 24 h.
2. Au moins 9 déclenchements sur 10 se font sans regarder l'objet (journal tenu à l'arrêt), et le porteur n'a jamais pris son téléphone en main pour noter une idée.
3. Au moins 3 captures par semaine, et ce rythme tient encore en semaines 4 à 6.
4. Au moins 80 % des fiches se lisent sans réécouter l'audio.
5. Au moins 50 % des idées sont rouvertes sous 7 jours, et au moins une idée par mois a avancé grâce à une relance.
6. Test de privation : une semaine sans l'objet, le porteur constate qu'il perd des idées.

## Annexe D : la cible commerciale (second plan)
- **Persona (hypothèse).** Léa, 26 ans, aide-soignante à domicile. Elle roule en Clio de 2010 avec un autoradio d'origine, et son Android de milieu de gamme est dans un support à ventouse. Elle refuse que ses notes servent à entraîner une IA. Ce profil est plausible : l'âge moyen des voitures en France atteint 11,8 ans au 1er janvier 2026 ([SDES](https://www.statistiques.developpement-durable.gouv.fr/40-millions-de-voitures-en-circulation-en-france-au-1er-janvier-2026)).
- **Le problème est-il partagé ?** L'instabilité d'Android Auto, non : la cible ne l'a pas. L'interdiction du téléphone tenu en main, oui : 135 € d'amende et 3 points ([L'argus](https://www.largus.fr/actualite-automobile/utiliser-son-telephone-dans-une-voiture-a-l-arret-est-ce-autorise-30000069.html), art. R412-6-1). Mais leur contournement gratuit est « Ok Google » avec le téléphone dans un support. C'est lui qu'il faut battre, sur la fiabilité dans le bruit et sur la vie privée.
- **Ce que la cible change au produit** : un prix bas, une installation sans outil, ni compte ni abonnement obligatoire, et un traitement possible sur un téléphone d'entrée de gamme (à vérifier par l'architecte). L'argument de la vie privée est à prouver : selon une étude Harris pour la CNIL, 51 % des Français placent la protection des données parmi leurs trois critères de choix d'un service, derrière le prix (57 %) et la qualité (61 %). Ces chiffres viennent d'un résultat de recherche ([CNIL](https://cnil.fr/fr/les-francais-sont-ils-prets-payer-pour-des-services-en-ligne-sans-publicite-ciblee)) : la page n'a pas pu être ouverte, ils sont à vérifier.
- **Tests auprès de 5 à 10 personnes** :
  1. Un entretien sur « le dernier trajet où une idée vous est venue », et ce qu'ils en ont fait.
  2. Des photos de l'habitacle : boîte de vitesses, place sur la console, prises.
  3. Une maquette imprimée en 3D posée une semaine : ils notent à l'arrêt chaque fois qu'ils s'en seraient servis.
  4. Un récapitulatif construit à partir de leurs propres idées, pour voir s'ils le lisent.
  5. Un choix entre trois options de traitement (local, cloud européen, cloud américain), pour voir ce qu'ils choisissent vraiment.

## Sources
- https://support.google.com/androidauto/answer/6348190
- https://lecafedugeek.fr/test-aawireless-two-ladaptateur-android-auto-sans-fil-qui-libere-vos-trajets/
- https://www.dealabs.com/bons-plans/aawireless-two-adaptateur-android-auto-sans-fil-conversion-facile-plug-play-bluetooth-3461241
- https://www.statistiques.developpement-durable.gouv.fr/40-millions-de-voitures-en-circulation-en-france-au-1er-janvier-2026
- https://www.largus.fr/actualite-automobile/utiliser-son-telephone-dans-une-voiture-a-l-arret-est-ce-autorise-30000069.html
- https://cnil.fr/fr/les-francais-sont-ils-prets-payer-pour-des-services-en-ligne-sans-publicite-ciblee (non ouverte, cnil.fr inaccessible depuis cette session)
