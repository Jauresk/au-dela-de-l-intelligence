# La stratégie d'action : diviser, étrangler, réconcilier et livrer

*Retour d'expérience du 19 décembre 2026 — Verlaine Jaures Nzouombo Kuiche. Brouillon éditorial issu des échanges sur MultiPlanner, à relire par l'auteur.*

## 1. La destination est fixe, le chemin ne l'est pas

Une intention n'est pas un ordre de fabrication. Lorsque je sais quelle valeur je veux produire, je peux rechercher le chemin qui réduit le mieux les difficultés qui me séparent de cette valeur. Je ne suis pas obligé de construire chaque élément dans l'ordre où il apparaîtra dans le produit final.

Cette approche prolonge Divide, Observe and Conquer et la connaissance par l'action. Elle partage avec Scrum l'inspection, l'adaptation et l'orientation vers la valeur. Scrum ne prescrit d'ailleurs pas un ordre technique fixe. La distinction recherchée ici porte sur la stratégie de résolution : isoler temporairement les difficultés, concentrer l'effort sur les obstacles dominants, puis réunir les capacités dans une livraison réelle. Il ne s'agit ni de remplacer Scrum ni de démontrer une supériorité générale.

## 2. Rétrospective : de la réduction à l'anticipation

MultiPlanner a d'abord réduit son périmètre afin de rendre sa complexité maîtrisable. Les impasses antérieures — backend sans consommateurs suffisamment définis, formulaires sans raccordement cohérent — ont conduit à privilégier les parcours, les maquettes et les démonstrations.

L'expérience de planification en Beauce a notamment révélé des difficultés de latence, de densité territoriale et de pertinence. Elle a nourri les choix FAST/DEEP, acquisition multisource, connaissance du territoire et représentation des parcours. La démonstration est ainsi devenue un instrument de découverte des obstacles plutôt qu'une simple présentation.

Les travaux de décembre ont anticipé des capacités prévues dans des incréments ultérieurs : Redis, acquisition externe, Catalogue, Planning Core, droits et communications. Cette avance concerne la construction et certaines preuves techniques ; elle ne vaut pas réception intégrée. L'expérience du Catalogue, documentée le 16 décembre, rappelle également que la valeur architecturale ne suffit pas à justifier le coût d'une abstraction.

La réduction du périmètre, l'anticipation des difficultés et la réversibilité des décisions constituent les premières composantes de la méthode.

## 3. Réconcilier la feuille de route sans changer la destination

La transition V1.1–V1.2 doit conserver le train directeur historique. Elle doit cependant tenir compte des travaux anticipés. Redis et l'acquisition Google Places, notamment, ne doivent pas être reconstruits si leur réception confirme leur disponibilité. Google Pay est une capacité distincte dont l'état n'est pas établi ici.

La clôture V1.1 porte sur Identity, les abonnements, les mandats Catalogue V2/V3, Planning Core et les démonstrations. Les modèles MiniPlan et MapPlan doivent devenir exploitables dans les applications finales. Les ateliers Mobile Expo et Admin UI avancent prioritairement en parallèle, avec récupération sélective du patrimoine existant et consolidation des maquettes.

La reprise V1.2 doit privilégier les vitrines des entreprises, non le Store Editor complet : espace de démonstration, modèle public, renderer Web et Expo, médias autorisés, approvisionnement et exploitation dans Discovery. Les fondations anticipées deviennent des capacités à réceptionner et réutiliser. La V1.3 conserve ses objectifs de personnalisation et de planification persistante, en capitalisant sur les acquis. Les gates historiques et le périmètre réduit restent applicables.

## 4. Étrangler la difficulté, pas la valeur

Diviser ne signifie pas seulement découper un backlog. Il s'agit de séparer les couches et les problèmes afin de réduire le nombre d'inconnues à résoudre simultanément. On peut travailler sur un moteur, un contrat, une maquette ou une bibliothèque sans prétendre avoir livré le produit qui les utilisera.

L'étranglement consiste à concentrer les ressources sur le point qui limite réellement la progression. Une difficulté de connaissance territoriale appelle une expérimentation ciblée ; une difficulté d'intégration appelle une preuve de raccordement ; une difficulté de contrat appelle une confrontation avec le consommateur. Le choix de l'ordre découle de ces obstacles, des dépendances et des preuves, non d'une séquence arbitraire.

Cette liberté d'exécution n'autorise ni la dispersion ni la séparation permanente. Il faut préserver les interfaces, les responsabilités et les conditions de convergence. Si les pièces ne peuvent pas être réunies pour livrer une valeur réelle, le travail isolé ne constitue pas une réussite produit.

## 5. Les deux angles morts de la fin de chantier

Le premier danger est de sous-estimer les besoins des formulaires stratégiquement choisis. Une maquette contient des exigences visibles et implicites : champs, actions, états, validations, permissions, données, médias, navigation et effets métier. Copier son apparence ne suffit pas.

Le second danger est de supposer que les contrats backend anticipés répondent exactement à ces besoins. Un contrat peut être présent sans implémentation effective, trop large, incomplet, dupliqué ou dépourvu de consommateur. Le frontend peut également simuler une capacité inexistante. La couche Media n'est pas encore pleinement active au moment de cette réflexion.

Le lissage transversal doit confronter ces deux ensembles de preuves. L'atelier exprime le besoin ; OpenAPI formalise le contrat ; le backend démontre la capacité ; Data Access transporte et mappe ; Media fournit les ressources autorisées ; les applications rendent le service. Les contradictions sont arbitrées explicitement, sans imposer automatiquement la maquette au contrat ni le contrat à la maquette.

## 6. L'expérimentation sur une seule unité

Avant de construire une usine d'extraction, il faut apprendre à fabriquer le premier produit. Sélectionner un formulaire stratégique, suffisamment représentatif mais dont les dépendances sont maîtrisables. C1, C2, C3 ou une surface MiniPlan sont des candidats, pas des décisions arrêtées.

1. Figer la révision de référence du formulaire et son comportement attendu.
2. Extraire les champs, actions, états, transitions, validations et permissions.
3. Identifier les données affichées, saisies et calculées, les médias et les dépendances physiques.
4. Rechercher les méthodes Data Access, DTO, operationId, propriétaires backend et recettes existantes.
5. Classer les écarts : réutilisation, raccordement, complément, contrat manquant, décision requise.
6. Valider les arbitrages et dériver les tests avant les modifications.
7. Livrer dans l'ordre contractuel : contrat validé, backend, Data Access, dépendances Media/UI Kit, application cible, tests et gate.
8. Comparer le résultat à la maquette et démontrer les parcours réels, y compris erreurs, droits et états vides.
9. Capitaliser les étapes, les obstacles, les reprises et les décisions.

L'analyse part donc du besoin frontend ; la livraison traverse les couches depuis le contrat et le backend jusqu'au formulaire final. Ces deux sens de circulation sont complémentaires.

## 7. Le lissage transversal comme preuve

La livraison transversale est indispensable, mais elle n'est pas à elle seule l'originalité de la stratégie. Elle est le moment de vérité de la séparation antérieure. Elle démontre que les capacités développées à des moments différents peuvent produire ensemble une valeur observable.

Une matrice de réconciliation doit relier chaque besoin à sa preuve source, son contrat, sa méthode Data Access, son propriétaire, ses dépendances Media, ses effets et ses tests. Aucun appel HTTP direct dans les vues, aucun DTO concurrent, aucun contournement des Guards. Les états de réception doivent distinguer capacité présente, test isolé et parcours intégré.

Le premier formulaire doit produire deux résultats : une fonctionnalité reçue et une méthode transmissible. Le deuxième doit éprouver la répétabilité ; les suivants doivent bénéficier de la capitalisation.

## 8. Industrialiser seulement ce qui a été éprouvé

Les jobs d'extraction envisagés couvrent l'inventaire, les comportements, les besoins de données, la recherche Data Access, la réconciliation OpenAPI, les dépendances, le paquet de transfert et la vérification finale. Ce sont des responsabilités candidates, non huit services à créer.

L'analyse statique TypeScript/Angular ou Expo, les graphes de dépendances et les tests comportementaux peuvent fournir des preuves déterministes. L'IA peut assister l'interprétation des besoins implicites. Elle ne doit pas inventer des contrats ni approuver seule les arbitrages. Les jobs doivent produire des propositions et des diffs contrôlés, préserver les raccordements existants et détecter les évolutions de l'atelier.

MiniPlan et MapPlan illustrent la mutualisation au bon niveau : modèles, contrats et comportements partageables lorsque cela est démontré ; composants visuels natifs adaptés à Expo plutôt qu'une conversion mécanique d'Angular. Les points d'entrée Iris font partie du patrimoine Mobile à consolider.

## 9. Mesurer la diminution des difficultés

Le nombre de commits ou de tests n'est pas une mesure suffisante. Pour chaque expérimentation, relever les besoins couverts, les écarts contractuels, les dépendances résolues, les recettes intégrées, la fidélité visuelle, les reprises, le temps de livraison et la réutilisation. Comparer les formulaires suivants au premier en tenant compte de leur complexité.

L'hypothèse est que l'effort marginal de livraison diminue lorsque les difficultés communes sont résolues et les mécanismes éprouvés capitalisés. Elle doit être testée, non proclamée. Un échec de convergence doit conduire à réexaminer les frontières ou les décisions, pas à multiplier les couches.

## 10. Une approche d'action

La force de la stratégie réside dans la capacité à identifier le besoin, observer les angles morts, réduire les difficultés dominantes, séparer ce qui doit être maîtrisé séparément, puis rassembler les éléments au service de l'intention initiale.

Réduire → anticiper → diviser et observer → étrangler les difficultés → réconcilier → livrer → capitaliser → répéter.

La destination reste la valeur. L'ordre de résolution reste adaptable. La preuve finale reste la livraison.

## Statut et continuité éditoriale

Cette synthèse consolide les quatre échanges du 19 décembre : feuille de route et angle mort V1.2, rétrospective stratégique, extraction des formulaires, lissage transversal. Elle prolonge [la connaissance par l'action](../partie-02-experimenter/connaissance-par-action-et-principe-avant-garde.md), [la chaîne de production humain–IA](chaine-production-applicative-humain-ia.md) et [Savoir reculer](retour-experience-2026-12-16-savoir-reculer.md), et prépare les chapitres 13 à 15 de la Partie IV.

Les observations sont rapportées à partir des échanges de projet ; aucun nouvel audit technique n'est revendiqué. Le premier formulaire pilote, les jobs, la réception Media, la convergence complète et les gains de productivité restent à démontrer. Aucune réussite future n'est présentée comme acquise.
