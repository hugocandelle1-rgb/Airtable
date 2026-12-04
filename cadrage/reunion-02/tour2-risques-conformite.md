# Tour 2 : risques, conformité et avocat du diable (réunion n°2)

*Faits sourcés, estimations et opinions sont distingués. Rien ici n'est un conseil juridique définitif.*

## Accords
- **Supercondensateur, alimentation USB, pas de LiPo** (architecte technique) : c'était ma première condition. L'architecte signale que les modules ESP32-S3 à PSRAM octale sont limités à 65 °C ambiant. Placer l'objet à l'ombre, sur la console, devient donc une **condition de sécurité**, pas un confort.
- **Version 0 avec un dictaphone du commerce** (produit et UX) : l'objet est déjà certifié et il n'y a rien à souder. Seule précaution : sa batterie intégrée ne doit pas rester au soleil.
- **Publication ouverte comme premier pas commercial** (modèle économique, stratège marché) : c'est le seul moyen de rendre **vérifiable** la promesse de confidentialité.

## Désaccords
- **Le galet aimanté amovible** (produit et UX) :
  1. *Projectile.* Un freinage d'urgence (environ 1 g) ne pose pas de problème. En revanche, lors d'un choc, la décélération atteint plusieurs dizaines de g, et un aimant tient bien moins en glissement qu'en arrachement (estimations). Un galet de 60 à 80 g risque donc de partir. Il faut réserver l'aimant à l'orientation, et ajouter un verrou mécanique (quart de tour, clip) ou attacher le galet à son câble.
  2. *Batterie.* « On le retire pour le recharger ou s'en servir à pied » réintroduit la batterie lithium que l'architecte et moi avons écartée. Pour la V1, je recommande un **objet fixe, sans batterie**.
  3. *Voyant rouge.* L'art. R412-6-2 vise les écrans, pas un voyant. Mais de nuit, une LED rouge allumée jusqu'à 3 minutes en vision périphérique se reflète dans le pare-brise et peut passer pour un témoin d'alerte (opinion). Il faut garder le voyant, car il sert au consentement des passagers (art. 226-1 du Code pénal). Je le veux faible, diffus, tourné vers les passagers et atténué la nuit.
  
  Les gestes à un seul bouton me conviennent, appui long de 2 secondes compris.
- **Distraction classée « faible »** (architecte technique) : je la maintiens à **moyenne** (voir les angles morts).
- **Je corrige mon tour 1.** Il y a mise à disposition quand la fourniture se fait « dans le cadre d'une activité commerciale, à titre onéreux ou gratuit » ([règlement 2023/988, art. 3](https://eur-lex.europa.eu/eli/reg/2023/988/oj)). Un cadeau à un ami n'entre probablement pas dans ce cas. Des exemplaires prêtés à des testeurs pour préparer une vente y entrent probablement.

## Angles morts
**L'architecture recommandée face à mes exigences** (architecte technique) :
- **Marquage CE de la carte.** Je trouve une déclaration FCC du XIAO ESP32-S3 Sense ([fccid.io](https://fccid.io/Z4T-XIAOESP32S3)), mais le seul document CE de Seeed que j'ai trouvé couvre un autre kit, et un fil du forum Seeed met en doute le logo CE de la carte ([forum Seeed](https://forum.seeedstudio.com/t/ce-logo-seems-incorrect/294618)). Il faut obtenir la déclaration de conformité avant de s'appuyer sur ce marquage.
- **La clé Wi-Fi du domicile est stockée sur l'objet.** Elle n'est chiffrée que si le chiffrement de la mémoire flash est activé ([Espressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/storage/nvs_encryption.html)). Un objet volé dans la voiture peut donc ouvrir le réseau de la maison. Il faut activer le chiffrement de la flash et de la zone de stockage des réglages (NVS), créer un réseau Wi-Fi dédié à l'objet, n'accepter sur le serveur que des envois authentifiés venant de ce réseau, et n'ouvrir aucun port vers Internet.
- **La microSD se lit sur n'importe quel ordinateur.** Il faut chiffrer chaque fichier avec la **clé publique du serveur** : l'objet peut écrire, mais pas relire. Un vol ne révèle alors rien.
- **Câble du bouton déporté** : il doit être fixé, loin des pédales et du frein à main.
- **Prise USB alimentée en permanence** dans certaines voitures : l'objet resterait allumé dans un habitacle à 60 °C. Il faut une coupure thermique dans le firmware, pas seulement une alarme.

**Kits et code ouvert** (modèle économique, stratège marché) :
- **Publier les plans et le code n'est pas une mise sur le marché.** Le CRA ([Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-open-source)) et la nouvelle directive sur la responsabilité du fait des produits ([directive 2024/2853](https://eur-lex.europa.eu/eli/dir/2024/2853/oj/eng)) excluent le logiciel libre fourni hors activité commerciale.
- **Vendre des kits, ou les donner pour faire la promotion du projet, fait du porteur le fabricant.** S'appliquent alors la sécurité générale des produits, la directive radio (pour le produit entier : le module certifié aide, mais ne suffit pas), la compatibilité électromagnétique, la REP DEEE et la garantie légale. S'y ajoute la nouvelle directive sur la responsabilité, applicable aux produits mis sur le marché après le 9 décembre 2026 : elle couvre aussi le logiciel, et une notice de montage insuffisante peut constituer un défaut.
- **Si un utilisateur fixe mal l'objet**, des consignes claires limitent la responsabilité du porteur. Mais face à un consommateur, une clause d'exclusion de responsabilité est sans effet (opinion). Il faut donc une **assurance responsabilité civile produits** et l'**avis d'un avocat** avant le premier kit.
- **Dès la publication du projet personnel** :
  - des licences explicites : GPL-3.0 ou Apache-2.0 pour le code, CERN-OHL-S v2 pour le matériel, CC BY-SA pour la documentation ;
  - dans le README, un avertissement : prototype non certifié, ne pas fixer près des airbags, pas de batterie, ne pas manipuler en conduisant, informer les passagers ;
  - un dépôt purgé des secrets (Wi-Fi, jetons d'accès) et des enregistrements personnels ;
  - une vérification que le nom est disponible comme marque.
- **La vidéo de 30 secondes** (modèle économique) doit être tournée à l'arrêt ou par un passager. Montrer quelqu'un dicter en conduisant contredirait le discours sur la sécurité.

**Le risque que le panel sous-estime collectivement : la distraction cognitive, qui est le produit lui-même.** Le panel considère que « un bouton, pas d'écran » règle la sécurité. Cela règle les mains et les yeux, pas l'esprit. Après une interaction vocale, la distraction persiste jusqu'à 27 secondes ([IEEE Spectrum](https://spectrum.ieee.org/siri-and-friends-keep-distracting-drivers-up-to-27-seconds-later), études de l'université de l'Utah pour la AAA Foundation, 2015). Or formuler une idée est une tâche cognitive. Les critères de réussite de produit et UX (au moins 3 captures par semaine, 9 sur 10 sans regarder) récompensent la fréquence, pas la sécurité : **plus l'objet marche, plus il charge l'attention du conducteur.** Pistes de réduction :
- capter un mot-clé, puis développer l'idée à l'arrêt ;
- s'interdire la capture en ville dense ou lors d'une insertion ;
- ajouter un critère de réussite : aucune situation où le porteur a eu peur liée à une capture.

Second angle mort : un ingénieur salarié qui capte ses idées sur le trajet du travail. Certaines peuvent être des inventions de mission, qui appartiennent à l'employeur (art. L611-7 du Code de la propriété intellectuelle), et son contrat peut contenir une clause d'exclusivité. **Avis d'un avocat** avant toute commercialisation.

## Mon verdict révisé
**Vert sous conditions, inchangé pour le prototype**, avec de nouvelles conditions : objet fixe sans batterie, microSD et flash chiffrées, réseau Wi-Fi dédié, voyant atténué, et un critère de sécurité ajouté aux critères de réussite. **Orange pour les kits** tant qu'il n'y a ni avis d'avocat (sécurité des produits, responsabilité) ni assurance responsabilité civile produits.
