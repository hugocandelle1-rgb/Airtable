# Tour 2 : modèle économique et mise sur le marché (réunion n°2)

*4 décembre 2026. **[fait]** = sourcé, **[estim.]** = estimation raisonnée.*

## Accords
- **Avec l'architecte technique : pas de batterie, un supercondensateur.** C'est aussi un gain économique : pas d'obligation de batterie amovible en 2027 (rôle risques-conformité), moins de coût et de retours sous garantie.
- **Avec le rôle produit-UX : V0 avec un dictaphone du commerce**, le test de prise de son le moins cher, et revendable.
- **Avec le stratège marché : code ouvert pour garder la porte ouverte.**
- **Avec le rôle risques-conformité : prêter ou donner un objet, c'est le mettre sur le marché.** Mon « plus petit pas » se limite donc à publier code, plans et vidéo.

## Désaccords
- **Avec l'architecte technique (40 à 60 €, 40 à 80 h).** Son chiffre est un coût unitaire ; le mien (150 à 300 €), l'enveloppe du projet (V0, rechanges, adaptateur USB certifié, support, impression PETG ou ASA). Budget consolidé [estim.] :

| Étape | Argent | Heures de travail |
|---|---|---|
| V0 : dictaphone + script (produit-UX, architecte 1a) | 30 à 110 €, en partie revendables | 5 à 10 h |
| V1 : ESP32-S3, Wi-Fi vers le domicile (architecte 2) | 80 à 180 € | 40 à 80 h |
| Outils, s'il n'en a pas (fer à souder, imprimante 3D) | 0 à 400 € | — |
| V2 : BLE et application compagnon | 0 à 30 € | 20 à 40 h |
| **Total pour un usage personnel** | **110 à 320 € hors outils** | **65 à 130 h** |
| V3 : circuit sur mesure (architecte 3), seulement pour vendre | 150 à 400 € | 150 à 300 h |

Coût d'usage : 0 € en local sur une machine existante, moins de 1 €/mois dans le cloud européen. Acheter un mini-PC exprès coûterait cher : [fait] la mémoire a flambé en 2026 ([BGR](https://bgr.com/2150106/raspberry-pi-cost-ram-crisis/)).

- **Avec le stratège marché (« vert à coût nul »).** Vrai pour publier du code, faux dès qu'on vend des kits, mis sur le marché eux aussi (rôle risques-conformité). Je corrige mon tour 1 : le kit demande un avis professionnel préalable et coûte plus que « quelques k€ ».

## Angles morts
- **Un coût de revient de 20 € n'est pas atteignable avec la nomenclature du prototype.** [estim.] À 1 000 unités : carte XIAO 12 à 15 €, microSD industrielle 3 à 6 €, supercondensateur, gros bouton et buzzer 3 à 5 €, boîtier imprimé 3 à 6 € (temps machine), câble et emballage 3 à 5 €, soit **24 à 37 €**. Pour descendre à 18 à 22 €, il faut :
  - remplacer la XIAO par un module ESP32-S3 pré-certifié sur un circuit sur mesure, ce qui suppose la V3 ;
  - étudier, avec l'architecte, la mémoire flash interne en Opus à la place de la microSD ;
  - mouler le boîtier, pour 10 à 30 k€.

  Le BLE, déjà présent sur l'ESP32-S3, ne coûte rien en matériel mais impose une application de qualité produit. S'y ajoutent, selon le rôle risques-conformité, le marquage CE (RED), l'EN 18031 et le CRA (décembre 2027), qui impose des mises à jour de sécurité pendant la période de support : un **coût récurrent sans recette récurrente** en vente unique. Conclusion : **prix réaliste de 69 €**, pas 49 €.
- **Mon point mort contre la taille du stratège marché.** 1 400 à 3 700 unités, face à environ 5 000 objets en France sur plusieurs années : il faudrait capter **30 à 75 % de la niche**, sans publicité et face à Pebble. **Un objet fini vendu en France seulement ne tient pas.** Seule l'Europe change l'échelle : [estim.] ses taux appliqués aux 256 millions de voitures de l'UE (40 millions en France) donnent environ 30 000 objets.
- **Le serveur domestique exclut la cible**, comme le note l'architecte : la persona du rôle produit-UX n'en a pas. Cela fragilise aussi l'angle « vraiment sans téléphone » du stratège. Trois modes à prévoir :
  1. **Tout sur le téléphone** (BLE, transcription locale). Sans coût d'IA, il permet la vente unique. Mais le LLM retenu par l'architecte demande environ 12 Go de mémoire : sur un téléphone d'entrée de gamme, le résumé risque de manquer (à confirmer).
  2. **Ordinateur portable personnel** (synchronisation par USB ou Wi-Fi). Il exclut moins de monde qu'un serveur.
  3. **Option cloud européen payante**, à 2 à 3 €/mois, pour le résumé et les relances. Le porteur devient alors responsable de traitement (RGPD), et l'option paie la maintenance.

  Cela change le modèle : **l'application compagnon devient le principal poste de coût**, avant le matériel. Le produit devient « objet + application + option ».

## Mon verdict révisé
**Modifié.** Prototype personnel : **vert**, 110 à 320 € hors outils et 65 à 130 heures de travail. Objet fini vendu en France : **passé de l'orange au rouge** (point mort à 30–75 % du marché estimé, coût de revient réel de 24 à 37 €). **Orange** pour le code ouvert publié en anglais avec l'option cloud européen. Il passerait au vert si la publication gratuite attire 300 inscrits, dont une majorité hors de France.
