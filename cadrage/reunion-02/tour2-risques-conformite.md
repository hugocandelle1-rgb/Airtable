# Tour 2 : risques, conformité et avocat du diable (réunion n°2)

## Accords
- **Supercondensateur, alimentation USB, pas de LiPo** (architecte technique) : c'était ma première condition. Avec la limite de 65 °C de l'ESP32-S3, l'emplacement à l'ombre devient une **condition de sécurité**.
- **Version 0 avec un dictaphone du commerce** (produit et UX) : déjà certifié.
- **Publication ouverte** (modèle économique, stratège marché) : c'est le seul moyen de rendre la promesse de confidentialité **vérifiable**.

## Désaccords
- **Le galet aimanté amovible** (produit et UX) :
  1. *Projectile.* Le freinage passe, mais un choc atteint des dizaines de g, et un aimant tient mal en glissement (estimations). Aimant pour l'orientation seulement, plus un verrou mécanique ou une attache au câble.
  2. *Batterie.* « On le retire pour le recharger » réintroduit le lithium écarté par l'architecte et moi. V1 : **objet fixe, sans batterie**.
  3. *Voyant rouge.* Pas un écran (art. R412-6-2), mais de nuit il peut se refléter dans le pare-brise ou passer pour un témoin d'alerte (opinion). Le garder, car il fonde le consentement présumé des passagers (art. 226-1 du Code pénal), mais faible, tourné vers eux et atténué la nuit.
  
  Les gestes à un bouton me conviennent.
- **Distraction « faible »** (architecte technique) : je la maintiens à **moyenne** (voir plus bas).
- **Je corrige mon tour 1.** Il y a mise à disposition quand un produit est fourni « dans le cadre d'une activité commerciale, à titre onéreux ou gratuit » ([règlement 2023/988, art. 3](https://eur-lex.europa.eu/eli/reg/2023/988/oj)). Un cadeau à un ami, probablement pas ; des prêts à des testeurs pour préparer une vente, probablement oui.

## Angles morts
**L'architecture face à mes exigences** (architecte technique) :
- **Marquage CE de la carte.** Le XIAO ESP32-S3 Sense a une déclaration FCC ([fccid.io](https://fccid.io/Z4T-XIAOESP32S3)). Pas de document CE propre trouvé, et son logo CE est contesté ([forum Seeed](https://forum.seeedstudio.com/t/ce-logo-seems-incorrect/294618)) : il faut obtenir la déclaration de conformité.
- **La clé Wi-Fi du domicile, stockée sur l'objet, n'est chiffrée que si le chiffrement de la mémoire flash est activé** ([Espressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/storage/nvs_encryption.html)). Objet volé = réseau de la maison ouvert. Activer ce chiffrement, réseau Wi-Fi dédié à l'objet, envois authentifiés, aucun port ouvert vers Internet.
- **La microSD se lit sur n'importe quel ordinateur.** Il faut chiffrer chaque fichier avec la **clé publique du serveur** : l'objet écrit, mais ne peut pas relire, et un vol ne révèle rien.
- **Si la prise USB reste alimentée à l'arrêt**, l'objet chauffe dans l'habitacle. Il faut une coupure thermique, pas seulement une alarme. Câble du bouton fixé loin des pédales.

**Kits et code ouvert** (modèle économique, stratège marché) :
- **Publier les plans et le code n'est pas une mise sur le marché.** Le CRA ([Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-open-source)) et la nouvelle directive sur la responsabilité du fait des produits ([2024/2853](https://eur-lex.europa.eu/eli/dir/2024/2853/oj/eng)) excluent le logiciel libre fourni hors activité commerciale.
- **Vendre des kits, ou les donner pour faire connaître le projet, fait du porteur le fabricant.** S'appliquent : sécurité générale des produits, directive radio pour le produit entier (le module certifié ne suffit pas), compatibilité électromagnétique, REP DEEE, garantie légale, et la directive 2024/2853 pour les produits mis sur le marché après le 9 décembre 2026 (logiciel compris ; une notice insuffisante peut constituer un défaut).
- **Un utilisateur qui fixe mal l'objet** : des consignes claires réduisent la responsabilité du porteur, mais une clause d'exclusion est sans effet face à un consommateur (opinion). Il faut une **assurance responsabilité civile produits** et l'**avis d'un avocat** avant le premier kit.
- **Dès la publication**, le porteur doit prévoir :
  - des licences explicites : GPL-3.0 ou Apache-2.0 pour le code, CERN-OHL-S v2 pour le matériel, CC BY-SA pour la documentation ;
  - un avertissement : prototype non certifié, rien près des airbags, pas de manipulation en conduisant, passagers informés ;
  - un dépôt sans secrets ni enregistrements, et un nom vérifié comme marque.
- **La vidéo de 30 secondes** (modèle économique) se tourne à l'arrêt, sinon elle contredit le discours de sécurité.

**Le risque que le panel sous-estime : la distraction cognitive, qui est le produit lui-même.** « Un bouton, pas d'écran » protège les yeux, pas l'attention. Après une interaction vocale, la distraction persiste jusqu'à 27 secondes ([IEEE Spectrum](https://spectrum.ieee.org/siri-and-friends-keep-distracting-drivers-up-to-27-seconds-later), études de l'université de l'Utah pour la AAA Foundation, 2015). Or formuler une idée est une tâche cognitive. Les critères de produit et UX (au moins 3 captures par semaine) récompensent la fréquence : **plus l'objet marche, plus il occupe l'esprit du conducteur.** Pistes de réduction :
- dicter un mot-clé, puis développer l'idée à l'arrêt ;
- ne pas capter en ville dense ni pendant une insertion ;
- ajouter un critère de réussite : aucune frayeur liée à une capture.

Autre angle mort : un porteur salarié peut capter des inventions de mission, qui appartiennent à l'employeur (art. L611-7 du Code de la propriété intellectuelle). **Avis d'un avocat** avant de commercialiser.

## Mon verdict révisé
**Vert sous conditions, inchangé pour le prototype**, avec des conditions ajoutées : objet fixe sans batterie, microSD et flash chiffrées, réseau Wi-Fi dédié, voyant atténué, critère de sécurité dans les critères de réussite. **Orange pour les kits**, tant qu'il n'y a ni avis d'avocat ni assurance responsabilité civile produits.
