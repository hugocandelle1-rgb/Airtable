# Fiche projet : réunion de cadrage n°2

Nom provisoire : **carnet vocal d'idées**.
Version de la fiche : 2, rédigée par le maestro le 4 décembre 2026, après les réponses du porteur au compte rendu de la [réunion n°1](../reunion-01/compte-rendu.md).

## Rappel de l'idée
Un petit objet de type dictaphone pour capter à la voix les idées qui viennent quand on a les mains prises, en particulier en voiture. L'idée est enregistrée, transcrite, rangée dans un « coffre » choisi par l'utilisateur, puis un LLM la résume, pose des questions de relance et met en avant les idées prometteuses. Interface minimaliste : un outil, pas une distraction. Une version pour musiciens (fredonnement converti en MIDI) a été évoquée.

## Ce que le porteur a précisé depuis la réunion n°1

1. **Objectif : d'abord un outil pour son usage personnel.** Un éventuel produit commercial vient ensuite.
2. **Le porteur est ingénieur** (spécialité non précisée) et développera lui-même. **Il n'a pas de délai** : le prototype peut avancer à son rythme.
3. **L'objet physique est essentiel, pour une raison concrète.** Le porteur a un téléphone **Android**, relié à **Android Auto en filaire**. La connexion est mauvaise : le téléphone se déconnecte au moindre mouvement. Et tenir le téléphone au volant est interdit. Le substitut gratuit identifié en réunion n°1 (Gemini dans Android Auto) **ne fonctionne donc pas de façon fiable pour lui.** L'objet doit marcher **sans manipuler le téléphone et sans dépendre d'Android Auto.**
4. **Cible commerciale envisagée plus tard** : les 18-35 ans et plus, qui roulent dans des voitures **peu chères, sans options modernes** (pas de CarPlay ni d'Android Auto sans fil, peut-être pas de commandes vocales au volant), et qui veulent **garder le contrôle et l'intimité de leurs données.**

## Ce que cela change par rapport à la réunion n°1

- La recommandation « application d'abord, objet seulement après validation » reposait sur un objectif commercial et sur l'existence d'un substitut gratuit. Pour un usage personnel, avec un substitut qui ne marche pas, **la question n'est plus « faut-il un objet ? » mais « comment construire un bon prototype personnel, simplement, sûrement et en respectant la vie privée ? »**
- Le contexte « voitures sans options modernes » et « contrôle des données » pousse vers un objet **autonome** et un traitement **local** (sur l'appareil, le téléphone ou un ordinateur du porteur), ou à défaut européen.
- Les acquis de la réunion n°1 qui restent valables : aucune interaction avec le LLM pendant la conduite ; enregistrement uniquement à l'appui, avec un bip ; jamais de fixation sur le module d'airbag ; la version musiciens reste hors du premier prototype, sauf avis contraire du porteur.

## Les deux horizons de cette réunion
1. **Priorité : le prototype personnel** du porteur (conception, matériel, chaîne de traitement, coût, délai, sécurité).
2. **Second plan : le potentiel commercial** auprès de la cible décrite au point 4, pour que les choix du prototype ne ferment pas cette porte.

## Ce qui n'est pas encore connu
Le panel doit proposer des scénarios plutôt que supposer une réponse.
- Spécialité d'ingénieur du porteur (électronique embarquée, logiciel, autre) et outillage disponible (impression 3D, soudure).
- Budget pour le prototype (le délai, lui, est libre).
- La voiture : année, alimentation disponible (prise USB, allume-cigare), commandes au volant ou non.
- Où le traitement peut se faire : téléphone, ordinateur ou serveur personnel à domicile, cloud européen.
- Le coffre préféré (dossier local, Notion, Obsidian, Airtable…).
- L'intérêt du porteur pour la version musiciens à terme.
