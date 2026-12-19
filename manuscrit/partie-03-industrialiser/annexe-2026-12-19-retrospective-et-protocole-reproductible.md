# De l'expérience à la méthode : rétrospective et guide de reproduction

Annexe au [retour d'expérience du 19 décembre](retour-experience-2026-12-19-strategie-action-etranglement.md). Brouillon éditorial. Les observations historiques sont rapportées par le responsable du projet ; les résultats futurs ne sont pas acquis.

## 1. Pourquoi raconter le cheminement

Le lecteur ne doit pas découvrir une méthode abstraite sans comprendre le problème qui l'a fait naître. MultiPlanner constitue un terrain d'expérimentation de la production humain–IA, pas une preuve universelle de réussite. Le but est de construire une application complexe avec des ressources limitées et de découvrir une manière reproductible de maîtriser ses difficultés.

## 2. Chronologie causale

| Étape | Difficulté observée | Réponse stratégique | Enseignement |
|---|---|---|---|
| Premiers travaux backend | Faisabilité technique mais difficulté de raccorder les formulaires | Construire les capacités et examiner les consommateurs | Un service disponible ne garantit pas un parcours utilisable |
| Recentrage sur les formulaires | Multiplication des services sans contrats suffisamment alignés | Partir des actions et des contrats | La valeur doit guider les frontières |
| Réduction V1 | Périmètre trop vaste et incertitudes simultanées | Conserver le cœur du produit, réduire la surface | Réduire le champ de bataille sans abandonner l'intention |
| Atelier | Risque de reconstruire les interfaces et de perdre la cohérence | Maquettes validées, UI Kit, catalogue de composants, règles | Rendre le résultat observable avant sa livraison |
| Démonstrations | Les découpages initiaux ne révèlent pas tous les obstacles | Expérimenter des parcours stratégiques | La démo est un instrument d'action et de découverte |
| Beauce | Latence rapportée de 5 à 8 minutes et manque de données territoriales | FAST/DEEP, résilience, connaissance territoriale, catégories et cache | Les contraintes réelles modifient les priorités |
| Construction anticipée | Certaines capacités futures deviennent nécessaires plus tôt | Travailler sur Redis, acquisition, moteurs, droits, communications | L'ordre de résolution diffère de l'ordre de livraison |
| Catalogue, décembre | Complexité architecturale et valeur métier insuffisamment démontrée | Recul, extraction par destination, réévaluation des abstractions | Une décision techniquement séduisante doit rester réversible |
| Préparation V1.2 | Contrats anticipés et formulaires non encore systématiquement réconciliés | Lissage expérimental sur une seule unité | La convergence est une preuve, pas une présomption |
| Industrialisation future | Risque de répéter manuellement les mêmes opérations | Capitaliser après expérimentation puis automatiser | La répétabilité doit être démontrée |

Voir également les études du [3 décembre](../partie-02-experimenter/connaissance-par-action-et-principe-avant-garde.md), du [12 décembre](retour-experience-2026-12-12-gouverner-chaine-production.md) et du [16 décembre](retour-experience-2026-12-16-savoir-reculer.md).

## 3. Le changement de nature du problème

Au départ, il fallait déterminer quoi construire. À la fin de la V1 réduite, l'intention et les principaux parcours sont beaucoup mieux définis. La question devient : comment assembler les capacités, prouver leur adéquation et reproduire la livraison sans recommencer la conception ?

Il ne faut pas confondre maquette validée, contrat écrit, service testé et fonctionnalité reçue. Ces quatre niveaux constituent des preuves différentes. La couche Media, notamment, demeure un point de convergence à éprouver.

## 4. La feuille de route comme destination, non comme ordre rigide

La V1.1 a servi à réduire et anticiper des difficultés. La V1.2 conserve la trajectoire historique mais réordonne les priorités selon les acquis effectivement réceptionnés. Les capacités Redis et acquisition externe ne doivent pas être refaites si leur disponibilité est prouvée. Google Pay, distinct de Google Places, doit faire l'objet d'une vérification propre ; son état ne peut être déduit des travaux cartographiques.

Les mandats de clôture Identity, Abonnements, Catalogue, Planning Core et démonstrations se poursuivent. Les ateliers Mobile et Admin UI sont prioritaires en parallèle. Le Mobile récupère sélectivement le patrimoine Expo, notamment les composants MiniPlan/MapPlan et les points d'entrée Iris ; Admin conserve sa direction visuelle et intègre les contenus définis. La reprise V1.2 privilégie les vitrines d'entreprises et leur approvisionnement, avant le Store Editor. Le lissage transversal est une modalité d'exécution, pas un changement de périmètre.

## 5. Protocole de décision transférable

Pour reproduire la méthode sur un autre projet :

1. Définir la valeur finale et ses critères observables.
2. Cartographier les inconnues, les dépendances et les difficultés.
3. Choisir un obstacle dominant selon son impact, son incertitude et le coût de son report.
4. Isoler un périmètre expérimental et définir la preuve attendue avant d'agir.
5. Concentrer les ressources sur cet obstacle, sans perdre les interfaces nécessaires à la convergence.
6. Observer le résultat réel, distinguer réussite locale et valeur intégrée.
7. Réviser l'ordre des travaux à partir des nouvelles preuves ; reculer si le coût de la décision dépasse sa valeur.
8. Réunir les capacités sur une tranche fonctionnelle et réceptionner.
9. Capitaliser les mécanismes communs ; répéter sur une deuxième unité avant de généraliser.

Ce protocole est une boucle adaptable, non une séquence de production obligatoire. L'ordre dépend des obstacles ; les dépendances réelles et les obligations de réception ne disparaissent pas.

## 6. Exemple de lissage : une vitrine publique

Exemple hypothétique, non choix définitif du pilote. Une vitrine présente une entreprise, ses prestations, ses horaires, ses images et sa localisation. Un bouton favori introduit éventuellement un besoin d'identité et de persistance. Avant tout transfert, examiner les sources de l'atelier : composants, templates, événements, mocks, états et dépendances. Ne pas déduire une opération réelle d'un simple bouton.

| Besoin | Preuve à rechercher | Réconciliation |
|---|---|---|
| Identité et description | Champ et modèle de présentation | Catalogue/Showcase, DTO et opération existants |
| Galerie | Référence image, provenance et état | Media, droits, publication, indisponibilité |
| Horaires et prestations | Modèles et variantes d'affichage | Contrat, fraîcheur, données manquantes |
| Localisation | Coordonnées et action carte | GEO, projection et composant cartographique |
| Favori | Handler, états connecté/non connecté | Identity, Access, persistance et idempotence si requise |

Pour chaque ligne, enregistrer révision source, fichier, action, operationId réel, DTO, méthode Data Access, service propriétaire, dépendances, écart, décision et test. Si aucun contrat ne correspond, proposer le plus petit complément justifié. Si un contrat existe sans service effectif, ne pas le déclarer disponible. Si un mock masque un besoin, le rendre explicite.

Livrer ensuite depuis les contrats et le backend vers Data Access, Media, UI Kit et application cible. Vérifier les états chargement, vide, erreur, droits, données réelles, fidélité visuelle et parcours de bout en bout. La réception doit être traçable.

## 7. Comment passer du premier formulaire à une chaîne de production

Deux extractions sont nécessaires : fonctionnelle (besoins, actions, règles) et physique (composants, styles, assets, imports). Les jobs candidats couvrent découverte, comportements, données, rapprochement Data Access, contrats, dépendances, paquet de transfert et vérification. L'analyse statique et les tests produisent les preuves ; l'IA assiste les interprétations ambiguës. Aucun job ne décide seul d'un changement métier.

Commencer par un formulaire. Documenter les opérations réellement nécessaires, puis éprouver leur répétition sur un deuxième. Ne généraliser qu'après réception. Prévoir versionnement, diffs, détection des évolutions de l'atelier et préservation des raccordements. Ne pas modifier les Guards pour faire passer une livraison.

## 8. Échecs possibles et règles d'arrêt

- Division sans convergence : arrêter l'accumulation de capacités isolées et éprouver une tranche réelle.
- Automatisation prématurée : revenir au protocole manuel jusqu'à comprendre les étapes.
- Contrat anticipé inadéquat : réconcilier avec le consommateur, sans reconstruire systématiquement le backend.
- Maquette trompeuse : distinguer simulation et service réel.
- Pilote trop vaste : réduire son périmètre sans supprimer les exigences de réception.
- Gains non démontrés : mesurer les reprises, délais et écarts sur des unités comparables.
- Abstraction disproportionnée : examiner une solution plus simple et réversible.

## 9. Canevas à réutiliser

Pour chaque mandat : intention ; valeur observable ; obstacle dominant ; hypothèses ; périmètre isolé ; dépendances préservées ; preuve attendue ; résultats ; écarts ; décision de poursuivre ou reculer ; condition de convergence ; enseignement capitalisable.

Pour chaque livraison : couverture des besoins, adéquation contractuelle, Data Access, Media, fidélité, recettes intégrées, effort et reprises. Une baisse du niveau de difficulté est une hypothèse à vérifier, non un graphique mesuré à ce stade.

## 10. Rapport à Scrum et portée de la méthode

Scrum organise un travail empirique autour de la valeur, de l'inspection et de l'adaptation ; il ne prescrit pas un ordre technique fixe. La stratégie d'action étudiée ici décrit plutôt comment choisir les problèmes à résoudre, les isoler, réduire leur difficulté et les réunir. Elle peut être pratiquée dans Scrum ou dans un autre cadre. Elle ne dispense pas de livrer des incréments utilisables ni de gérer le risque d'intégration.

La force recherchée est la diminution progressive des difficultés dominantes, pas la seule livraison transversale. Cette dernière reste la preuve indispensable que la séparation a servi la valeur.

## 11. Limites documentaires

Cette annexe approfondit les échanges du 19 décembre et les relie aux études précédentes. Elle ne constitue ni une transcription exhaustive de toutes les conversations ni un audit actualisé des dépôts. Le pilote, les jobs, la réception Media, la convergence et les gains restent à démontrer. Les exemples et le canevas sont des propositions éditoriales à relire par l'auteur.
