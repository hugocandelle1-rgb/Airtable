# Tour 1 : architecte technique

## Ma lecture de l'idée
Techniquement, le projet est une chaîne **capture audio → transcription → LLM → rangement** dont toutes les briques existent déjà et coûtent peu. Le choix structurant n'est pas logiciel : c'est **construire ou non un objet matériel**, qui multiplie le coût et le délai par un facteur que j'estime entre 5 et 10.

### Options d'architecture

| | **C. Sans code (preuve d'usage)** | **A. Application téléphone** | **B. Objet dédié + application compagnon** |
|---|---|---|---|
| Principe | Raccourci iOS ou Android → service d'automatisation (Make, n8n) → API de transcription → LLM → Airtable ou Notion | Application qui enregistre, transcrit (sur l'appareil ou dans le cloud), appelle le LLM et exporte vers des connecteurs | Pince ou porte-clés avec bouton, micro et Bluetooth Low Energy (BLE). L'audio part vers le téléphone, qui fait tout le reste comme en A |
| Avantages | Quelques jours, presque gratuit, teste le vrai besoin sur les trajets du porteur | Aucun matériel, mises à jour immédiates, le micro et la batterie sont déjà là | Un geste unique sans écran, cohérent avec la promesse « outil, pas distraction » |
| Limites | Mono-utilisateur, fragile, peu d'ergonomie en voiture | Sur iOS, impossible de déclencher un enregistrement de façon fiable depuis l'arrière-plan avec un bouton Bluetooth [12]. Le téléphone reste une source de distraction | Il faut **de toute façon** une application compagnon, donc B coûte A plus le matériel. Logistique, SAV, stocks |
| Coût (estimation) | 0 à 30 €/mois | 20 à 50 k€ en prestation, ou 2 à 3 mois d'un développeur expérimenté | Prototype : 2 à 5 k€. Industrialisation : 100 à 250 k€ (conception, moules, certification, première série) |
| Délai (estimation) | 2 à 5 jours | 6 à 10 semaines pour un MVP Android puis iOS | Prototype en 1 mois ; produit vendable en 12 à 18 mois |

Montants estimés par analogie, sans devis.

**Chaîne de traitement commune (A et B).** Le texte et l'audio sont stockés dans un format pivot (Markdown + JSON + fichier audio), puis poussés vers le coffre par des adaptateurs.
- **Transcription :** Voxtral Mini Transcribe V2 à 0,003 $/min [2] ; gpt-4o-mini-transcribe à environ 0,003 $/min et gpt-4o-transcribe à environ 0,006 $/min [1] (prix relevés sur des agrégateurs, à reconfirmer). Sur l'appareil, gratuit : SpeechAnalyzer d'Apple (iOS 26), qui gère le français selon une source tierce [5], ou whisper.cpp sur iOS et Android [6].
- **LLM :** Claude Haiku 5.5 à 0,10 $ en entrée et 0,50 $ en sortie par million de jetons ; Claude Sonnet 5.5 à 2 $ / 10 $ [3]. Gemini 3.1 Flash-Lite à 0,50 $ par million de jetons d'entrée audio, l'audio comptant pour environ 25 jetons par seconde [4].
- **Coût par idée (calcul) :** pour 1 min d'audio, environ 1 500 jetons en entrée et 800 en sortie. Avec Haiku : 0,003 $ (transcription) + environ 0,0006 $ (LLM), soit **0,4 centime par idée**, ou à peu près 1 $/mois pour 300 idées. Avec Sonnet : environ 1,4 centime par idée. Le coût d'usage n'est **pas** un sujet ; le coût de développement, si.

**Local ou cloud.** Transcrire sur le téléphone est réaliste et gratuit. Le résumé et les relances restent nettement meilleurs dans le cloud en français (opinion), donc je propose un modèle hybride : transcription locale par défaut, LLM dans le cloud avec consentement explicite. Sur un objet dédié, il n'y aura **aucun traitement local** : un microcontrôleur de type nRF52840 ou ESP32-S3 ne fait pas tourner Whisper, il ne fait qu'enregistrer et transmettre (estimation fondée sur les architectures Omi [13]).

**Connecteurs vers les coffres.** Chaque connecteur demande environ 1 à 2 semaines de développement, plus une maintenance continue (estimation). Ordre proposé :
1. dossier local Markdown (compatible Obsidian, sans API) ;
2. Google Drive avec le droit d'accès `drive.file`, classé non sensible par Google, ce qui évite l'audit de sécurité CASA [11] ;
3. Notion, dont l'API est soumise à des limites de débit [10] ;
4. Airtable.

Airtable est un bon coffre pour C et pour un usage personnel, mais un mauvais socle multi-utilisateur. Sa limite est de 5 requêtes par seconde et par base, sans plan pour la relever, avec un plafond de 1 000 appels par mois sur l'offre gratuite [9].

**Fredonnement → MIDI.** Les outils existent : Basic Pitch de Spotify [7], SOME (openvpi), et des détecteurs de hauteur comme pYIN et CREPE [8]. Mais Spotify écrit lui-même que la qualité MIDI obtenue reste « loin de la précision humaine » [7]. Avec un fredonnement, la hauteur dérive, le vibrato brouille les notes, il n'y a pas de tonalité de référence et le rythme est flou. La hauteur est le problème le plus facile ; la segmentation et la quantification rythmique sont les vrais verrous. Il faut toujours conserver l'audio et présenter le MIDI comme un **brouillon corrigeable**.

**Contraintes de l'objet matériel (option B) :**
- **Bruit en voiture :** il faut un micro à courte distance ou deux micros MEMS avec formation de faisceau, et un appui pour parler plutôt qu'une détection vocale permanente.
- **Autonomie :** une batterie LiPo de 150 à 300 mAh tient plusieurs jours si le BLE ne transmet qu'après l'enregistrement (estimation). Omi annonce de 24 heures à quelques jours selon l'appareil [13].
- **Bluetooth :** les reconnexions et le fonctionnement en arrière-plan sur iOS sont des sources classiques de bugs. Un stockage tampon en mémoire flash sur l'objet est obligatoire.
- **Certification :** CE au titre de la directive RED, avec les normes EN 300 328 (radio 2,4 GHz) et EN 301 489 (compatibilité électromagnétique) [15]. Un module radio pré-certifié réduit les essais [15]. S'y ajoutent la FCC (États-Unis) et le transport des batteries lithium.
- **Concurrence :** le Plaud NotePin est vendu 159 $, plus un abonnement Pro à 99,99 $/an [14].

## Points forts
- **Briques mûres et bon marché** : la transcription en français et les LLM sont des produits standards à moins d'un centime par idée [1][2][3].
- **Prototype rapide** : l'option C se monte en quelques jours et valide l'usage réel avant tout investissement.
- **Architecture découplable** : le format pivot plus les adaptateurs permettent d'ajouter des coffres sans tout réécrire et de changer de fournisseur.
- **Transcription locale possible** sur téléphone [5][6] : c'est un argument de confidentialité qui ne coûte rien à l'usage.

## Points faibles
- **L'objet dédié n'apporte techniquement rien que le téléphone n'ait déjà**, sauf l'ergonomie d'un bouton. Il ajoute pourtant tout le coût et le délai, et il reste dépendant d'une application.
- **iOS bride l'enregistrement déclenché en arrière-plan** [12] : la promesse « un appui et ça enregistre » est difficile à tenir sur iPhone sans objet dédié ou sans Siri.
- **Le MIDI à partir d'un fredonnement n'est pas fiable** [7] : c'est une fonctionnalité de démonstration avant d'être une fonctionnalité de production.
- **La multiplication des connecteurs** crée une dette de maintenance permanente, car les API changent et les quotas varient.

## Risques majeurs
| Risque | Probabilité (faible/moyenne/forte) | Impact (faible/moyen/fort) | Piste de réduction |
|---|---|---|---|
| L'objet matériel dépasse le budget et le délai | forte | fort | Commencer par A ou C, ne lancer B qu'après une traction mesurée ; module pré-certifié ; partenaire de conception électronique |
| Enregistrement non fiable en voiture (bruit, Bluetooth, arrière-plan iOS) | moyenne | fort | Tester sur 20 trajets réels ; Android d'abord ; appui pour parler ; stockage tampon local |
| Qualité MIDI jugée inutilisable par les musiciens | forte | moyen | Banc d'essai sur le jeu de données HumTrans [8] et sur des enregistrements réels ; sortie présentée comme brouillon ; fonctionnalité placée en v2 |
| Dépendance aux prix et conditions des API (transcription, LLM, coffres) | moyenne | moyen | Couche d'abstraction entre fournisseurs ; repli sur la transcription locale |
| Connecteurs coûteux à maintenir | moyenne | moyen | Limiter à 2 ou 3 coffres au MVP ; export par fichiers et webhook générique |

## Hypothèses à valider
- *Les gens captent réellement des idées en voiture si la friction est minimale.* Test : option C sur les trajets du porteur et de 5 proches pendant 2 semaines, en comptant les idées par trajet.
- *Une transcription en cabine bruyante reste exploitable.* Test : 20 enregistrements faits au téléphone et au micro-cravate, passés dans 2 ou 3 moteurs de transcription, avec un taux d'erreur mesuré à la main. Coût : moins de 5 €.
- *Un fredonnement donne un MIDI utile.* Test : 2 ou 3 jours avec Basic Pitch et SOME sur 30 fredonnements, notés par 3 musiciens.
- *Un bouton physique vaut un objet dédié.* Test : bouton Bluetooth du commerce couplé à une application Android prototype.

## Questions au porteur de projet
1. Visez-vous un produit commercial ou un outil personnel, avec quel budget et quel délai ?
2. Quelles compétences avez-vous dans l'équipe (mobile, électronique, industrialisation) ?
3. L'objet dédié est-il essentiel à votre vision, ou un moyen parmi d'autres d'obtenir « un appui, zéro écran » ?
4. Quels coffres vos premiers utilisateurs emploient-ils réellement (Notion, Drive, Obsidian, Airtable…) ?
5. La version pour musiciens fait-elle partie du MVP ou d'une seconde étape ?

## Mon verdict
**Orange tendant au vert.** Feu vert pour C puis A : les briques sont mûres et le coût d'usage est inférieur à 1 centime par idée. Feu orange pour l'objet dédié et pour le MIDI, à ne lancer qu'après validation de l'usage. Je passerais au vert franc si le test en voiture montre une transcription fiable et un usage régulier ; au rouge si le porteur impose l'objet matériel sans budget d'au moins 100 k€ ni partenaire électronique.

---
### Sources
Plusieurs pages n'ont pu être consultées directement ; les chiffres viennent des résultats de recherche et sont à reconfirmer.
1. OpenAI, modèles de transcription : https://developers.openai.com/api/docs/models/gpt-4o-transcribe ; prix relevés sur https://www.economize.cloud/resources/open-ai/pricing/gpt-4o-transcribe/
2. Mistral, Voxtral Transcribe 2 : https://mistral.ai/news/voxtral-transcribe-2
3. Anthropic, tarifs (Haiku 5.5, Sonnet 5.5) : https://platform.claude.com/docs/en/about-claude/pricing
4. Google, tarifs de l'API Gemini : https://ai.google.dev/gemini-api/docs/pricing
5. Apple SpeechAnalyzer : https://developer.apple.com/videos/play/wwdc2025/277/ ; langues prises en charge : https://blog.addpipe.com/apple-speechanalyzer-api/
6. whisper.cpp : https://github.com/ggml-org/whisper.cpp
7. Basic Pitch : https://github.com/spotify/basic-pitch ; https://newsroom.spotify.com/2022-09-01/rachel-bittner-on-basic-pitch-an-open-source-tool-for-musicians/
8. HumTrans : https://arxiv.org/pdf/2309.09623 ; SOME : https://github.com/openvpi/SOME
9. Limites de l'API Airtable : https://airtable.com/developers/web/api/rate-limits ; https://support.airtable.com/docs/managing-api-call-limits-in-airtable
10. Limites de l'API Notion : https://developers.notion.com/reference/request-limits
11. Droits d'accès Google Drive : https://developers.google.com/workspace/drive/api/guides/api-specific-auth
12. Enregistrement en arrière-plan sur iOS : https://developer.apple.com/forums/thread/674632 ; https://developer.apple.com/forums/thread/816408
13. Omi DevKit : https://docs.omi.me/doc/hardware/DevKit1.md ; https://github.com/BasedHardware/omi
14. Tarifs Plaud : https://www.getvoibe.com/resources/plaud-pricing/
15. Directive RED : https://single-market-economy.ec.europa.eu/sectors/electrical-and-electronic-engineering-industries-eei/radio-equipment-directive-red_en ; modules pré-certifiés : https://vde.com/resource/blob/2257746/305090fb24a3738e51dbe4a523c4be35/red-kundeninformation-en-data.pdf
