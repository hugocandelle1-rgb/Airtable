# Tour 1 : produit et expérience utilisateur

## Ma lecture de l'idée
Le problème, dit avec les mots de l'utilisateur : « J'ai une bonne idée au volant, je ne peux pas la noter, et à l'arrivée je l'ai oubliée. » Le projet promet de capter l'idée sans danger puis d'en faire quelque chose d'utile. À mon avis, la valeur se joue moins sur l'enregistrement que sur ce qui se passe après : retrouver l'idée, la relire, la faire avancer.

## Points forts
- **Moment de besoin net et facile à observer** : le long trajet en voiture. On peut recruter des testeurs précis (commerciaux itinérants, artisans, consultants qui roulent beaucoup) et mesurer vite.
- **Principe « outil, pas distraction »** : c'est exactement l'exigence de sécurité du cas voiture. Il faut un geste unique, pas d'écran et une confirmation sonore.
- **Le traitement par LLM répond au vrai manque** : les mémos vocaux bruts existent déjà, mais personne ne les réécoute (opinion, à vérifier). Un résumé et un tri des idées prometteuses apportent un bénéfice perçu après le trajet.
- **Un marché existe pour les enregistreurs à IA** : Plaud vend son NotePin 169 $ et revendique « des dizaines de milliers » d'unités livrées (fait, source fabricant relayée par la presse). Il vise toutefois les réunions professionnelles, pas la voiture.

## Points faibles
1. **Le contournement actuel est gratuit et « assez bon »** : Siri ou Google Assistant s'activent par le bouton vocal du volant et peuvent lancer un mémo vocal. La friction réelle porte sur l'arrêt de l'enregistrement et sur l'organisation des notes, pas sur le déclenchement (des utilisateurs le signalent sur les forums Apple). Le produit doit battre ce contournement sur un point précis.
2. **« Objet de poche » et voiture vont mal ensemble** : en conduisant, l'objet est dans une poche ou un vide-poche. Le saisir, c'est lâcher le volant et chercher à tâtons. Il faut donc un support fixe (volant, tableau de bord) ou une commande vocale, et l'objet change de nature.
3. **Les questions de relance du LLM sont dangereuses si on les pose pendant la conduite** : les études AAA montrent qu'une interaction vocale « mains libres » reste exigeante, et que composer une réponse se classe dans la catégorie de charge mentale la plus élevée. Pendant le trajet, on doit seulement capter. On relance à l'arrêt.
4. **Le périmètre de départ est trop large** : conducteurs, tous les nomades, créatifs, et une version musicien avec conversion en MIDI. Cela fait trois personas et deux produits. La conversion d'une mélodie fredonnée en MIDI existe déjà dans les logiciels de musique (Ableton « Convert Melody »), avec une précision imparfaite qui demande des retouches.
5. **Bruit de l'habitacle** (moteur, route, radio, passagers) : la transcription sera parfois fausse. Il faut toujours conserver l'audio brut, et l'utilisateur doit pouvoir le réécouter en un geste.

## Risques majeurs
| Risque | Probabilité | Impact | Piste de réduction |
|---|---|---|---|
| Les utilisateurs se contentent du téléphone et de l'assistant vocal | Forte | Fort | Tester d'abord avec une application et un bouton Bluetooth au volant. Ne fabriquer l'objet que si le test montre un gain net. |
| Échec du type « gadget IA » (Humane, Rabbit : un appareil dédié sans raison d'exister face au téléphone) | Moyenne | Fort | Formuler en une phrase ce que l'objet fait mieux que le téléphone, et le vérifier en test. |
| Idées captées jamais relues (cimetière de notes) | Forte | Fort | Envoyer un récapitulatif quotidien ou hebdomadaire. Indicateur : part des idées rouvertes sous 7 jours. |
| Accident ou responsabilité liés à la manipulation au volant | Faible à moyenne | Fort | Un seul bouton fixe, pas d'écran, aucune sollicitation vocale pendant la conduite. Faire vérifier par un juriste le statut d'un objet tenu en main (l'article R412-6-1 vise le téléphone tenu en main : 135 €, 3 points). |
| Transcription dégradée par le bruit | Moyenne | Moyen | Garder l'audio, poser le micro près du conducteur, signaler les passages incertains. |
| Dispersion vers la version musicien | Moyenne | Moyen | La sortir du MVP et la traiter comme une piste ultérieure. |

## Hypothèses à valider
- **H1 : Les grands rouleurs perdent des idées qui comptent, plusieurs fois par semaine.** Test : 15 entretiens (commerciaux, artisans, consultants) sur leur dernier trajet long. Une question : « Qu'avez-vous pensé et perdu ? » Mise à jour possible du critère : si moins de la moitié citent un cas récent et concret, le problème est faible.
- **H2 : Un bouton physique au volant fait capter nettement plus qu'un assistant vocal.** Test « magicien d'Oz » sur 2 semaines avec 10 conducteurs. Matériel : un bouton Bluetooth du commerce fixé au volant (type Satechi Media Button) qui lance l'enregistrement sur le téléphone. La transcription et le résumé sont faits à la main ou avec un LLM générique, puis envoyés par courriel le soir. Mesure : nombre de captures par semaine, comparé à une semaine de référence avec l'assistant vocal seul.
- **H3 : Le résumé et le récapitulatif font revenir l'utilisateur sur ses idées.** Test : dans le même pilote, comparer un groupe qui reçoit un récapitulatif à un groupe qui ne reçoit que la transcription brute. Mesure : taux d'ouverture, idées marquées « à creuser ».
- **H4 : Certains paieraient pour un objet dédié.** Test : une page de présentation avec une précommande ou une liste d'attente, comparant deux offres : application seule, ou application avec bouton. Le prix est à fixer par le rôle `business-model`.
- **H5 : Les musiciens ont un besoin distinct, non couvert par leurs mémos vocaux.** Test : 8 entretiens. Montrer une conversion d'un enregistrement fredonné en MIDI faite avec un logiciel existant et observer la réaction.

## Questions au porteur de projet
1. Avez-vous vous-même perdu des idées au volant ? Combien de fois par mois, et qu'auriez-vous fait de ces idées ?
2. L'objectif est-il un produit commercial ou un projet personnel ? Cela change le seuil de validation.
3. Accepteriez-vous de commencer sans matériel propre (une application et un bouton du commerce) pour valider l'usage ?
4. Une fois l'idée captée, que doit-elle devenir pour vous : une tâche, une note dans un outil (Airtable, Notion), un message à quelqu'un ?
5. Si vous ne deviez garder qu'un seul persona pour les 6 premiers mois, lequel choisiriez-vous ?

## Mon verdict
**Feu orange.** Le problème est plausible, mais le contournement gratuit est sérieux et l'objet de poche ne convient pas à la conduite. Je passe au vert pour un MVP logiciel avec bouton au volant si le pilote H2/H3 montre au moins 3 captures par semaine et par conducteur et au moins 50 % d'idées rouvertes (estimations à ajuster). Je passe au rouge pour un objet dédié si les testeurs se contentent de l'assistant vocal.

---

## Annexe produit : découpage du MVP

**Parcours cible en voiture.** Une pression sur un bouton fixé au volant déclenche un bip de début. L'utilisateur parle librement, et l'enregistrement s'arrête par une seconde pression ou après un silence (par exemple 5 s), avec un double bip. Il n'y a ni écran, ni retour vocal, ni question. À l'arrêt, ou le soir, l'utilisateur reçoit le récapitulatif : idées résumées, idées marquées prometteuses, questions de relance. Il décide alors : garder, creuser, archiver.

| Indispensable (MVP) | Plus tard | Exclu du MVP |
|---|---|---|
| Déclenchement et arrêt en un geste sans regarder, avec retour sonore | Objet matériel dédié (après validation H2/H4) | Version musicien, conversion en MIDI |
| Conservation de l'audio brut | Mot d'éveil vocal | Questions de relance ou dialogue pendant la conduite |
| Transcription, et marquage des passages douteux | Plusieurs « coffres » au choix | Écran sur l'objet |
| Résumé court et titre par idée | Regroupement des idées par thème ou projet | Partage social et collaboration |
| Récapitulatif quotidien (courriel ou application) | Questions de relance interactives à l'arrêt | Traitement entièrement sur l'appareil (le rôle `architecte-technique` en décidera) |
| Un seul coffre d'export (un service courant) | Intégration CarPlay et Android Auto | Cibles autres que les conducteurs |

**Indicateurs de succès à 4 semaines** (estimations) :
- nombre de captures par utilisateur actif et par semaine ;
- part des idées rouvertes sous 7 jours ;
- rétention à la semaine 4 ;
- part des transcriptions jugées « utilisables sans réécoute ».

## Sources
- Article R412-6-1, sanction (135 €, 3 points) : https://www.largus.fr/actualite-automobile/utiliser-son-telephone-dans-une-voiture-a-l-arret-est-ce-autorise-30000069.html ; https://selectra.info/telecom/actualites/marche/telephone-dans-la-voiture-ce-qui-est-autorise
- Charge mentale des interactions vocales (AAA Foundation) : https://aaafoundation.org/mental-workload-common-voice-based-vehicle-interactions-across-six-different-vehicle-systems/ ; https://newsroom.aaa.com/wp-content/uploads/2014/10/Cognitive-Distraction-Phase-II-Report-Foundation-October-2014.pdf
- Siri via le bouton du volant (CarPlay) : https://support.apple.com/en-asia/guide/iphone/iphadacf963f/15.0/ios ; mémo vocal impossible à arrêter sans les mains : https://discussions.apple.com/thread/255557740
- Plaud NotePin (prix, volumes, limites) : https://techcrunch.com/2024/09/20/plauds-169-chatgpt-powered-notepin-has-a-permanent-place-in-my-travel-bag ; https://the-gadgeteer.com/2025/04/09/plaud-notepin-review-ai-wearable-note-taker
- Échecs Humane et Rabbit : https://spectrum.ieee.org/ai-gadgets-2024 ; https://www.engadget.com/ai/the-humane-ai-pin-debacle-is-a-reminder-that-ai-alone-doesnt-make-a-compelling-product-190119112.html
- Conversion d'une mélodie en MIDI (Ableton) : https://www.ableton.com/en/live-manual/12/converting-audio-to-midi/
- Bouton Bluetooth au volant : https://the-gadgeteer.com/2015/03/05/satechi-bluetooth-button-series-media-button-review/
