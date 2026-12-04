# Tour 1 : modèle économique et mise sur le marché (réunion n°2)

*4 décembre 2026. **[fait]** = sourcé, **[estim.]** = estimation raisonnée. Prix en $ repris tels que publiés. Mes heures de développement sont un ordre de grandeur, à corriger par l'architecte.*

## Ma lecture de l'idée
L'objet devient d'abord une dépense de loisir utile, sans revenu attendu : le bon critère est « combien d'argent et de temps pour un outil qui marche », pas la rentabilité. Côté commercial, le traitement local change bien le calcul : sans coût d'IA récurrent, **une vente unique redevient arithmétiquement possible**. Elle exige toutefois un objet à moins de 20–25 € de coût rendu et des milliers d'unités vendues sans publicité payante.

## Points forts
- **Le prototype coûte peu en argent.** [fait] Carte ESP32-S3 avec micro intégré : 14,70 € TTC ([Farnell](https://ie.farnell.com/seeed-studio/113991115/development-board-32bit-xtensa/dp/4200197)) ; M5Stack Atom VoiceS3R : environ 14,50 $ HT ([Switch Science](https://www.switch-science.com/products/10808)). Circuit imprimé assemblé : 8,18 $ de mise en route chez JLCPCB, plus les composants ([JLCPCB](https://jlcpcb.com/help/article/pcb-assembly-price)).
- **Le traitement européen coûte quelques centimes.** [fait] Whisper large v3 chez Scaleway : 0,003 €/min, 60 min offertes ([Scaleway](https://www.scaleway.com/en/pricing/model-as-a-service)) ; Mistral Small 4 : 0,15 $ / 0,60 $ par million de jetons ([Mistral](https://docs.mistral.ai/models/mistral-small-4-0-26-03)). [estim.] Pour 150 idées d'une minute par mois : 0,45 € de transcription + 0,11 $ de LLM, soit **moins de 1 €/mois**.
- **Le marché valide le prix bas et l'absence d'abonnement.** [fait] Pebble Index 01 : 75 $ en précommande, 99 $ ensuite, traitement sur le téléphone ([MacRumors](https://www.macrumors.com/2025/12/09/pebble-index-01-smart-ring/)) ; Bee Frontier (Amazon) : 74,99 $, abonnement facultatif à 11,99 $/mois ([TechCrunch](https://techcrunch.com/2026/10/15/amazons-bee-launches-two-new-personal-ai-devices-starting-at-75/)) ; Home Assistant Voice, matériel et logiciel ouverts, traitement local : 59 $ ([home-assistant.io](https://home-assistant.io/blog/2024/12/19/voice-preview-edition-the-era-of-open-voice)).
- **« Données privées + code ouvert » est un argument vérifiable** que Plaud ou Amazon ne peuvent pas reprendre.

## Points faibles
1. **Le vrai coût du prototype est le temps.** [estim.] 60 à 150 heures de travail (micrologiciel, chaîne de traitement, boîtier), sans échéance : le porteur avance à son rythme. Même valorisées à 30 €/h, c'est 2 000 à 4 500 €, face à des alternatives achetées entre 40 € (bouton Flic 2, [smarthomecompared](https://smarthomecompared.com/buttons/flic-2)) et 179 € (Plaud NotePin S, [Plaud EU](https://eu.plaud.ai/collections/plaud-notepin-series)). Rationnel par plaisir ou pour apprendre, pas comme économie.
2. **Le local déplace le coût récurrent : l'IA laisse place à la maintenance logicielle.** Pour des clients, il faut une application qui suive les versions d'Android, voire iOS. [estim.] 5 à 15 k€/an de temps, que seules de nouvelles ventes financent dans un modèle sans abonnement.
3. **La pénurie de mémoire renchérit le « local » hors téléphone.** [fait] Raspberry Pi 5 8 Go : 80 $ au lancement, 175 $ en avril 2026 ([BGR](https://bgr.com/2150106/raspberry-pi-cost-ram-crisis/)) ; Hetzner CX23 : de 2,99 € à 5,49 €/mois en 2026 ([heise](https://heise.de/-11333037)).
4. **La cible 18-35 ans au budget serré se paie cher en publicité.** Le coût d'acquisition de 30 à 80 € estimé en réunion n°1 dépasse la marge unitaire calculée plus bas.

## Le calcul de la vente unique, refait
[estim.] Hypothèses : TVA 20 %, 5 % de frais de paiement ou de plateforme, 10 % de provision pour retours et garantie légale. Frais fixes avant vente : **30 à 80 k€**. Ils supposent un module radio pré-certifié (certification 5 à 15 k€), pas de moule d'injection, un lot de 500 unités et 5 à 15 k€ de conformité.

| Prix TTC | Recette HT nette | Coût rendu maximal | Marge/unité | Unités pour couvrir 30–80 k€ |
|---|---|---|---|---|
| 39 € | 27,6 € | 15 € | 12,6 € | 2 400 – 6 300 |
| **59 €** | 41,8 € | **20 €** | 21,8 € | **1 400 – 3 700** |
| 79 € | 56,0 € | 25 € | 31,0 € | 1 000 – 2 600 |

**Prix acceptable pour la cible : 49 à 69 € TTC** [opinion]. Au-dessus, on rejoint Pebble et Bee, adossés à de grandes marques. En dessous de 40 €, on rivalise avec un bouton Flic et un téléphone, et la marge disparaît. Un coût rendu de 20 € est plausible dès 1 000 unités (une carte complète coûte déjà 15 € au détail), mais ne laisse **aucune place à la publicité payante**. L'acquisition doit être organique : communauté, bouche-à-oreille, financement participatif.

## Comparaison des modèles

| Modèle | Prix indicatif | Argent engagé | Ce que ça rapporte | Avis |
|---|---|---|---|---|
| Objet fini | 49–69 € | 30–80 k€, stock, SAV, garantie | Point mort à 1 400–3 700 unités | Seulement après preuve de demande |
| Kit à monter | 29–45 € | Quelques k€ | 10–20 €/kit, quelques centaines d'unités | Touche les bricoleurs, pas la cible grand public |
| Plans et code ouverts + kits (Crowd Supply, Tindie) | 29–59 € | Quasi nul au départ | Petit, mais crédibilise la promesse de vie privée | **Meilleur premier pas commercial** |
| Financement participatif | 49–59 € en précommande | Vidéo, échantillons : 1–3 k€ | Kickstarter : 5 % + 3 à 5 % de paiement ([Kickstarter](https://help.kickstarter.com/hc/en-us/articles/115005028634-What-are-the-fees)) ; Ulule : environ 8 % ([La Fabrique du Net](https://www.lafabriquedunet.fr/logiciel/ulule)) ; Crowd Supply : environ 12 % ([OSHWA](https://2025.oshwa.org/tables/310-crowdsupply/)) | Outil de validation, pas de financement : au plus 32 % des projets matériels livrent à l'heure ([Design Science](https://www.cambridge.org/core/journals/design-science/article/identifying-challenges-in-crowdfunded-product-development-a-review-of-kickstarter-projects/F2659234936B8349EAF5AFCFBA2199E8)) |
| Option cloud européen | 2–3 €/mois ou 20–30 €/an | Faible | Plus de 60 % de marge (coût inférieur à 1 €/mois) | Bon complément : finance la maintenance sans trahir « local par défaut » |

Combinaison la plus saine [estim.] : **objet vendu une fois, traitement local par défaut, option européenne payante** qui couvre le vrai coût récurrent, la maintenance.

## Le plus petit pas, sans argent
Publier le projet personnel une fois qu'il marche : dépôt de code ouvert, page Hackaday.io, une vidéo de 30 s dans une voiture ancienne (TikTok, Instagram, Reddit r/selfhosted ou r/esp32), et un formulaire « préviens-moi », avec la question « paierais-tu 49 € ou 69 € ? ». Coût : **0 €**, quelques heures. Seuil [estim.], fixé avant de publier : **300 inscrits en 3 mois**, dont un tiers hors bricoleurs. Ensuite, une page Kickstarter de pré-lancement gratuite, dont on compte les abonnés.

## Risques majeurs
| Risque | Probabilité | Impact | Piste de réduction |
|---|---|---|---|
| Le prototype dévore le temps du porteur sans aboutir | Moyenne | Moyen | Plafond de 300 € et d'environ 100 h, avec un point d'arrêt |
| La maintenance logicielle n'est financée par rien | Forte (si vente) | Fort | Option cloud payante, ou code ouvert avec contributions extérieures |
| L'intérêt mesuré vient de bricoleurs, pas de la cible | Forte | Moyen | Mesurer séparément le canal grand public (vidéo courte) |
| Réglementation de l'objet (radio, cybersécurité, batteries 2027) | Moyenne | Fort | Module pré-certifié ; avis du rôle risques |

## Hypothèses à valider
- **Un coût rendu de 20 € est atteignable.** Devis JLCPCB à 500 et 1 000 unités, nomenclature chiffrée par l'architecte.
- **La cible paie 49 à 69 € une fois.** Formulaire à choix de prix, puis précommande remboursable à 1 €.
- **5 à 10 % des acheteurs prennent l'option cloud.** Ajouter la question au formulaire.

## Questions au porteur de projet
1. Quel plafond d'argent et d'heures de travail acceptes-tu pour le prototype, sachant qu'il n'a pas d'échéance ?
2. Acceptes-tu de publier le code et les plans en licence ouverte ?
3. Maintiendrais-tu une application pour d'autres pendant 2 ou 3 ans ?
4. As-tu déjà un ordinateur ou un serveur allumé en permanence à la maison ?
5. Accepterais-tu de te filmer avec l'objet pour mesurer l'intérêt ?

## Mon verdict
**Vert pour le prototype personnel** : 150 à 300 € de matériel (400 à 700 € avec une imprimante 3D), 60 à 150 heures de travail à son rythme, moins de 1 €/mois en traitement européen, 0 € en local. **Orange pour la vente** : la vente unique à 49–69 € devient possible, mais elle demande 1 400 à 3 700 unités sans publicité. Passage au vert commercial si la publication gratuite atteint 300 inscrits en 3 mois, majoritairement hors bricoleurs.
