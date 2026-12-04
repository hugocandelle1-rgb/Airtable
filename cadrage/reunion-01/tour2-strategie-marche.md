# Tour 2 : stratège marché

*Réactions croisées, 4 décembre 2026. **[F]** fait sourcé, **[E]** estimation, **[O]** opinion.*

## Accords
- **Logiciel d'abord, objet ensuite** (`business-model`, `architecte-technique`, `produit-ux`, `risques-conformite`) : les quatre rôles arrivent à la même conclusion que moi. Côté marché, c'est décisif : l'objet dédié ne crée pas d'avantage concurrentiel (l'architecte le dit : « rien que le téléphone n'ait déjà, sauf un bouton »), alors que Pebble vend déjà ce bouton à 75–99 $.
- **Le bouton Bluetooth au volant comme test** (`produit-ux`, H2) : c'est le moyen le moins cher de vérifier si l'on bat le substitut gratuit (Gemini dans Android Auto). Si ça ne marche pas avec un bouton à 15 €, aucun objet ne sauvera le projet.
- **Sortir la version musiciens du MVP** (tous les rôles) : je confirme. L'offre d'applications est abondante et bon marché, et l'`architecte-technique` montre que la qualité MIDI reste un brouillon. On n'a ni avantage produit ni avantage de prix.
- **Le LTV/CAC grand public est fragile** (`business-model`, ratio de 0,5 à 1,9) : c'est la traduction économique de ma conclusion « marché encombré, substitut gratuit ».

## Désaccords
- **`produit-ux` sous-estime Plaud** : vous parlez de « dizaines de milliers » d'unités, un chiffre de 2024. [F] Plaud revendique aujourd'hui plus de 2 millions d'appareils et 100 M$ de revenus récurrents ([TechCrunch, juin 2026](https://techcrunch.com/2026/06/16/plaud-says-its-software-business-topped-100m-in-arr-after-shipping-over-2m-ai-notetakers/)). Le concurrent est un leader installé, pas un pionnier.
- **`business-model` : « le positionnement idées est moins encombré »**. Je ne suis pas d'accord. Pebble Index 01 (« ne pas oublier sa prochaine grande idée ») et Sandbar Stream (23 M$ levés) visent exactement ce positionnement. Et le « coffre ouvert » ne nous appartient pas : [F] la version gratuite de Voicenotes se connecte déjà à Notion, Obsidian et Zapier ([aide Voicenotes](https://help.voicenotes.com/en/articles/15389129-pricing-and-billing)). C'est une condition d'entrée, pas un avantage défendable.
- **`business-model`, « professionnels itinérants »** : la bonne piste, mais le segment n'est pas vierge (voir angles morts).

## Angles morts
- **La niche B2B a déjà ses acteurs.** [F] Salesforce propose des notes vocales après rendez-vous dans son application mobile ([Salesforce](https://admin.salesforce.com/blog/2026/post-meeting-voice-notes-what-admins-need-to-know)). Bliro et Trustlead font du compte rendu de visite vocal vers HubSpot ([Bliro](https://ecosystem.hubspot.com/marketplace/listing/bliro-1099424), [Trustlead](https://ecosystem.hubspot.com/marketplace/listing/trustlead)), snapADDY VisitReport aussi ([snapADDY](https://snapaddy.com/en/products/visitreport/features/voice-ai/)), et SpeakCRM passe par CarPlay ([App Store](https://apps.apple.com/app/id6761082056)). [O] Le trou se trouve donc chez les **PME francophones qui n'ont pas Salesforce ni HubSpot** : leur « CRM » est un tableur, Airtable, Pipedrive ou un outil français léger. C'est là que le coffre ouvert et Airtable prennent enfin un sens commercial.
- **Pivoter vers les commerciaux change la nature du produit.** On passe de « capter des idées » à « dicter des comptes rendus structurés ». Le porteur doit dire si ce glissement lui convient. Sinon, la niche B2B n'est pas pour lui.
- **Distribution** : en B2B, il faut un cycle de vente et des références. Personne n'a demandé si le porteur a un réseau de directeurs commerciaux. C'est l'avantage le plus défendable possible ici, ou le manque le plus grave.

## Choix de niche (je tranche)
1. **Commerciaux itinérants de PME francophones, équipés par l'entreprise, avec un CRM léger : mon premier choix.** L'acheteur paie (10 à 20 €/poste selon `business-model`), la douleur se mesure (saisie du soir), les géants du CRM ne servent pas bien ce segment, et la contrainte juridique « au volant » est mieux encadrée par une politique d'entreprise (à valider avec `risques-conformite`).
2. **Gros rouleurs grand public : à écarter au lancement.** Substitut gratuit, acquisition chère, et Pebble et Plaud prennent toute l'attention.
3. **Créatifs et musiciens : à écarter.** Le marché est servi, la technique est immature, et c'est un troisième persona.

## Mon verdict révisé
**Orange, mais plus net.** Je passe au vert pour un MVP logiciel visant les commerciaux de PME francophones si au moins 2 ou 3 entreprises signent un pilote payant. Si le porteur ne veut viser que le grand public avec un objet dédié, je passe au rouge.
