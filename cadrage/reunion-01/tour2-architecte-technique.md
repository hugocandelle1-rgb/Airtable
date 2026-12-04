# Tour 2 : architecte technique

## Accords
- **Logiciel d'abord** (tous les rôles). `business-model` trouve les mêmes ordres de grandeur que moi : moins de 1 $/mois d'IA par utilisateur, 100 à 250 k€ avant de vendre un objet.
- **Pas de relance du LLM pendant la conduite** (`produit-ux`, `risques-conformite`). Cela simplifie l'architecture : ni transcription en temps réel ni synthèse vocale, et la transcription par lot coûte deux fois moins cher. Le LLM traite à la fin du trajet, détectée par la déconnexion du Bluetooth de la voiture ou de CarPlay.
- **Couche d'abstraction entre fournisseurs et export en Markdown ou JSON** (`risques-conformite`). C'est mon format pivot.
- **Pile réglementaire du matériel** (`risques-conformite`). Avec EN 18031, le Cyber Resilience Act et la batterie amovible exigée en février 2027, mon délai de 12 à 18 mois devient optimiste.

## Désaccords
- **`produit-ux`, test H2 (« bouton Bluetooth du commerce qui lance l'enregistrement »).** Sur iPhone, ce test échouera. iOS bloque l'ouverture d'une session d'enregistrement depuis l'arrière-plan [1]. Même la voie prévue par Apple suppose, selon les forums développeurs, une session démarrée au premier plan [2]. Pilote sur Android, ou parcours Siri ci-dessous.
- **`business-model`, scénario C (« objet sans abonnement, traitement local »).** Ce n'est pas l'option la moins chère, c'est la plus coûteuse à développer. Un microcontrôleur ne fait tourner ni transcription ni LLM : « local » veut dire « sur le téléphone », et un LLM local correct en français reste à démontrer.
- **`risques-conformite` contre `produit-ux` (et moi) sur l'audio.** Suppression par défaut contre conservation pour la réécoute ou le MIDI. Mon arbitrage : l'audio reste **uniquement sur le téléphone**, chiffré, purgé après validation de la transcription ou au bout de 7 jours, jamais conservé côté serveur. Le mode musicien le garde sur option explicite.

## Angles morts
- **Ce que les exigences de `risques-conformite` changent à mon architecture.**
  - *Traitement local ou en UE* : transcription sur l'appareil par défaut (SpeechAnalyzer sur iOS, whisper.cpp sur Android) avec Voxtral en secours. Pour le LLM, Mistral Small, autour de 0,10 à 0,15 $ par million de jetons en entrée selon les sources, à confirmer [3]. Coût négligeable, qualité à tester. Hébergement dans l'UE et rétention nulle à vérifier contractuellement.
  - *Aucune copie chez le porteur* : l'orchestration se fait sur le téléphone. Les jetons d'accès aux coffres restent sur l'appareil ; le serveur n'est qu'un relais **sans état** (clés d'API, quotas). Le **récapitulatif quotidien par courriel** de `produit-ux` obligerait à stocker les idées côté serveur : il faut le générer sur le téléphone ou l'écrire dans le coffre.
  - *File d'attente hors ligne* : zones blanches et tunnels ; on stocke d'abord sur l'appareil, on envoie au retour du réseau.
- **Rendre le « bouton au volant » faisable**, par ordre de priorité :
  1. **Android** : un service de premier plan démarré au début du trajet reçoit les appuis du bouton multimédia. Faisable, mais les restrictions d'accès au micro en arrière-plan sont à prototyper (1 à 2 semaines, estimation).
  2. **iOS par Siri** : le bouton vocal du volant déclenche « Dis Siri, idée dans Carnet ». Siri dicte et passe le texte à l'application, qui n'enregistre rien elle-même. Cela marche en arrière-plan, sans audio brut (ce qui convient à `risques-conformite`). Longueur de dictée à tester.
  3. **iOS par une session de trajet** démarrée d'un geste au premier plan, ou par une automatisation à la connexion CarPlay, avec une activité en direct. Le bouton marque ensuite des segments, mais le micro reste ouvert : tension avec « jamais d'écoute permanente », à soumettre à `risques-conformite`.
  4. **CarPlay** : la catégorie « applications conversationnelles vocales » existe depuis iOS 26.4, sur droit accordé par Apple et avec un écran vocal imposé [4]. Piste v2, sans garantie d'acceptation.
  5. **Objet dédié avec son propre micro** : il enregistre lui-même, puis transfère en BLE, ce que iOS autorise en arrière-plan. C'est la seule solution robuste pour « un appui, zéro écran » sur iPhone, donc le vrai argument technique du matériel, à n'activer qu'après validation de l'usage.

## Mon verdict révisé
**Inchangé : orange tendant au vert.** L'architecture recommandée devient : téléphone d'abord, pilote sur Android, traitement local ou dans l'UE, audio éphémère gardé sur l'appareil, LLM différé à la fin du trajet. Le matériel reste orange et plus cher qu'estimé, mais c'est la seule réponse robuste à la limite d'iOS si la cible est surtout sur iPhone.

Sources : [1] https://developer.apple.com/forums/thread/674632 ; [2] https://developer.apple.com/documentation/appintents/audiorecordingintent , https://developer.apple.com/forums/thread/815725 ; [3] https://mistral.ai/pricing/api/ , https://metronome.com/pricing-index/mistral-api ; [4] https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.carplay-voice-based-conversation , https://9to5mac.com/2026/02/18/ios-26-4-adds-support-for-voice-based-ai-apps-to-carplay/
