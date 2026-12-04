# Tour 1 (réunion n°2) : produit et expérience utilisateur

## Ma lecture de l'idée
Un « bouton à idées » autonome dans la voiture, sans téléphone ni Android Auto, et le soir, des idées propres et relancées dans le coffre. Trois conditions de réussite : un geste fait sans regarder, aucune idée perdue, un récapitulatif lu.

## Points forts
- **Un utilisateur unique, qui vit le besoin et n'a pas de délai** : il peut améliorer son prototype version après version.
- **Une capture hors ligne et sans téléphone** : le maillon défaillant (câble, Android Auto) disparaît.
- **Capter au volant, retravailler à l'arrêt** : cohérent avec la sécurité routière.

## Points faibles
- **Le problème du porteur se règle peut-être pour moins de 70 €.** Google attribue souvent les déconnexions filaires au câble ([support Google](https://support.google.com/androidauto/answer/6348190)), et un adaptateur sans fil coûte de 55 à 65 € ([Le Café du Geek](https://lecafedugeek.fr/test-aawireless-two-ladaptateur-android-auto-sans-fil-qui-libere-vos-trajets/)). L'objet doit aussi se justifier par la vie privée.
- **Le problème du porteur n'est pas celui de la cible**, qui n'a pas Android Auto (annexe D).
- **Sans échéance, un ingénieur risque de peaufiner le matériel avant de vérifier l'usage**, alors que la valeur se joue dans le récapitulatif du soir.

## Risques majeurs
| Risque | Probabilité | Impact | Piste de réduction |
|---|---|---|---|
| L'objet est mal placé : il faut le chercher des yeux | Moyenne | Fort | Choisir l'emplacement à l'arrêt ; jamais sur le volant ni sur l'airbag |
| Une idée est perdue (batterie vide, transfert raté) | Moyenne | Fort | Ne rien effacer avant l'accusé de réception ; alerte de batterie au démarrage |
| Le coffre devient un « cimetière » d'idées jamais relues | Forte | Moyen | Récapitulatif court, statuts, test de privation |
| Le matériel est longtemps peaufiné sans retour d'usage | Forte | Moyen | Version 0 avec un dictaphone du commerce |
| Les passagers sont enregistrés à leur insu | Moyenne | Moyen | Voyant rouge et bip à chaque enregistrement |

## Hypothèses à valider
- **Un bouton, trouvé sans regarder, suffit, et la transcription tient dans le bruit (H5 de la réunion n°1).** Version 0 : un dictaphone du commerce à un bouton (30 à 60 €, estimation) fixé à l'emplacement prévu ; le soir, transfert par câble et script de transcription et de résumé. Une à deux semaines, rien à souder.
- **Le récapitulatif fait agir** (annexe C) et **la cible partage le problème** (annexe D).

## Questions au porteur de projet
1. Ta voiture a-t-elle une boîte manuelle ou automatique ? Quelle place libre sur la console, et quelle prise (USB, allume-cigare) ?
2. As-tu écarté un autre câble, un adaptateur sans fil, ou « Ok Google » avec le téléphone dans un support ? Pour quelle raison : fiabilité ou vie privée ?
3. Combien d'idées perds-tu par semaine, et sur quels trajets ?
4. Où veux-tu relire tes idées le soir (Obsidian ou dossier Markdown, Airtable, Notion) ?
5. Acceptes-tu de commencer par la version 0 avec un dictaphone ?

## Mon verdict
**Vert pour le prototype personnel**, à deux conditions : commencer par la version 0 et écrire les critères de réussite avant de démarrer. **Orange pour le volet commercial** : le problème de la cible reste à prouver. Le prototype passerait à l'orange si aucun emplacement ne permet de déclencher sans regarder, ou si le récapitulatif n'est plus lu au bout de 3 semaines.

---

## Annexe A : parcours du prototype personnel
1. **Avant le départ.** L'objet est clipsé sur une base aimantée, sur la console, à portée de la main droite, qui va déjà vers le levier en boîte manuelle (opinion). Trois bips graves au démarrage si la batterie est faible ou la mémoire pleine.
2. **L'idée surgit.** Un appui court : bip montant, voyant rouge visible des passagers. La main revient aussitôt au volant (pas besoin de maintenir le bouton).
3. **Arrêt.** Un nouvel appui court : double bip descendant (« c'est gardé »). Pas d'arrêt sur un silence, qui couperait une pause de réflexion ; arrêt automatique à 3 minutes, annoncé 15 secondes avant (estimations).
4. **Compléter.** Faire une nouvelle capture qui commence par « suite… ». Le traitement du soir la fusionne avec l'idée précédente.
5. **Annuler.** Un appui long de 2 secondes, pendant l'enregistrement ou juste après, déclenche un bip grave. L'idée part dans une corbeille vidée au bout de 7 jours. Dire « annule » marche aussi : c'est traité le soir.
6. **Arrivée.** Rien à faire : transfert dès que l'objet capte le Wi-Fi du domicile ou le téléphone (choix de l'architecte), effacement après accusé de réception. Voyant orange lent : idées en attente ; éclair vert : tout est transféré.
7. **Rangement dans le coffre.** Une fiche Markdown par idée, rangée par date : titre de 5 à 8 mots, résumé de 2 ou 3 phrases, transcription, audio (gardé 7 jours ou jusqu'à validation, comme en réunion n°1), statut (nouvelle, à creuser, en cours, classée), étiquettes. Pas de géolocalisation.
8. **Récapitulatif.** Une note par soir à heure fixe (vers 20 h 30), seulement s'il y a eu des idées, jamais en conduite. Un écran : l'idée la plus prometteuse d'abord, puis une ligne par idée avec lien vers sa fiche, « à réécouter » si la transcription est douteuse.
9. **Relances du LLM.** Deux ou trois questions écrites au plus par idée, concrètes (« quel premier pas ? », « pour qui ? »). Un seul rappel à 7 jours pour une idée prometteuse restée sans réponse. Le dimanche, « 3 idées qui méritent une suite ». Rien sur une idée classée.
10. **Le soir.** Le porteur répond dans la fiche et change le statut.

## Annexe B : forme physique
- **Un galet de 4 à 5 cm** (estimation : tient dans la paume et dans une poche), sur une base aimantée qui l'oriente toujours de la même façon. On le retire pour le recharger ou s'en servir à pied.
- **Un seul gros bouton concave, avec un picot central**, pour le trouver au toucher. Trois gestes seulement : appui court, appui long, mot « suite ». Un second bouton ajouterait des risques d'erreur au volant.
- **Pas d'écran** : il attirerait le regard. Le conducteur est guidé par des sons, les passagers sont prévenus par un voyant.

## Annexe C : périmètre et critères de réussite
L'absence de délai permet d'avancer par versions, chacune validée par l'usage avant la suivante.

| Indispensable (V0 puis V1) | Plus tard (V2 et suivantes) | Exclu |
|---|---|---|
| Capture hors ligne à un bouton, bips, voyant | Réponse vocale aux relances, avec l'objet | Écran |
| Aucune perte : stockage local jusqu'à l'accusé de réception | Regroupement d'idées voisines, recherche | Mot d'éveil, écoute permanente |
| Transfert automatique (en V0, câble manuel) | Connecteurs Airtable, Notion | Interaction avec le LLM en conduite |
| Transcription en français, une fiche par idée | Classement des idées sur plusieurs semaines | Version musiciens (sauf avis du porteur) |
| Annulation, « suite », récapitulatif du soir | Sélection du dimanche, application compagnon | Géolocalisation, notifications en conduite |

**Le prototype remplit sa mission si, après 4 à 6 semaines d'usage** (seuils estimés, à figer avant de commencer) :
1. aucune idée n'a été perdue à cause de l'objet ;
2. au moins 9 déclenchements sur 10 se sont faits sans regarder, et jamais avec le téléphone en main ;
3. il y a eu au moins 3 captures par semaine, et ce rythme tient encore en semaines 4 à 6 ;
4. au moins 80 % des fiches se lisent sans réécouter l'audio ;
5. au moins 50 % des idées ont été rouvertes sous 7 jours, et au moins une idée par mois a avancé grâce à une relance ;
6. test de privation : sur une semaine sans l'objet, le porteur constate qu'il perd des idées.

## Annexe D : la cible commerciale (second plan)
- **Persona (hypothèse) :** Léa, 26 ans, aide-soignante à domicile. Elle a une Clio de 2010 avec l'autoradio d'origine et un Android de milieu de gamme sur un support à ventouse. Elle refuse que ses notes entraînent une IA. Ce profil est plausible : en France, les voitures ont 11,8 ans en moyenne au 1er janvier 2026 ([SDES](https://www.statistiques.developpement-durable.gouv.fr/40-millions-de-voitures-en-circulation-en-france-au-1er-janvier-2026)).
- **Le problème est-il partagé ?** L'instabilité d'Android Auto, non. L'interdiction du téléphone tenu en main, oui : 135 € d'amende et 3 points ([L'argus](https://www.largus.fr/actualite-automobile/utiliser-son-telephone-dans-une-voiture-a-l-arret-est-ce-autorise-30000069.html), article R412-6-1 du Code de la route). Mais la cible a un contournement gratuit : « Ok Google » avec le téléphone dans un support (opinion, non testé). C'est lui qu'il faut battre, sur la fiabilité dans le bruit et sur la vie privée.
- **Ce que la cible change au produit :** prix bas, installation sans outil, pas de compte ni d'abonnement obligatoire, traitement possible sur un téléphone d'entrée de gamme (à confirmer par l'architecte). L'argument de la vie privée reste à prouver. Selon une étude Harris pour la CNIL, 51 % des Français placent la protection des données parmi leurs trois premiers critères, derrière le prix (57 %) et la qualité (61 %) ([CNIL](https://cnil.fr/fr/les-francais-sont-ils-prets-payer-pour-des-services-en-ligne-sans-publicite-ciblee) ; chiffres tirés d'un extrait de recherche, la page n'a pas pu être ouverte).
- **Tests auprès de 5 à 10 personnes :**
  1. entretien sur « le dernier trajet où une idée vous est venue » et photos de l'habitacle ;
  2. maquette imprimée en 3D posée une semaine : la personne note à l'arrêt chaque usage qu'elle en aurait fait ;
  3. récapitulatif construit avec ses propres idées : est-il lu ?
  4. choix entre traitement local, cloud européen et cloud américain.

