# Savoir reculer : l'intelligence de la décision réversible

*REX-2026-12-16 — MultiPlanner, étude de cas du 16 décembre 2026. Brouillon éditorial à relire ; réception technique et mesure des gains non établies dans cette étude.*

## 1. Une décision rationnelle peut perdre sa pertinence

Il est relativement facile de défendre une bonne architecture sur le papier. Il est plus difficile de reconnaître, après avoir investi dans sa réalisation, que le chemin choisi ne sert plus suffisamment l'objectif initial.

Le développement du Catalogue de MultiPlanner nous a confrontés à cette difficulté. Nous avions retenu une architecture hexagonale, avec l'intention de protéger le métier des dépendances techniques et de faciliter son évolution. Le choix pouvait être défendu au stade de la conception. Mais l'expérience de l'implémentation a conduit à réexaminer son coût et sa nécessité dans le contexte de la première version du produit.

Le problème n'était pas de déterminer si l'architecture hexagonale était bonne ou mauvaise en général. Il était de savoir si nous avions besoin de l'appliquer avec cette ampleur, à cet endroit et à ce moment.

Selon le retour du pilote, les travaux de raccordement et de structuration du Catalogue avaient occupé près de deux semaines et la réception n'était toujours pas terminée. L'architecture, initialement choisie comme un moyen de rendre le service plus maîtrisable, était devenue un chantier à part entière. L'auteur estime qu'une part de l'ordre de 70 % de l'effort de livraison concernait la transformation et les contraintes techniques de cette architecture. Cette proportion est une appréciation rétrospective, non un résultat de comptabilité des temps.

Nous avions donc deux possibilités : poursuivre le chemin engagé au nom de sa cohérence théorique, ou réviser la décision en conservant la valeur déjà construite.

Nous avons choisi la seconde orientation. Reculer sur l'architecture ne signifiait pas reculer sur le produit.

## 2. Distinguer les valeurs avant d'allouer les ressources

Une capacité métier répond à un besoin réel. Une capacité technique permet de produire, protéger, exploiter ou faire évoluer cette réponse. Elles sont interdépendantes, mais elles ne sont ni identiques ni nécessairement prioritaires au même instant.

| Nature de la valeur | Question à laquelle elle répond | Exemple appliqué au Catalogue |
|---|---|---|
| Métier | Quel service nouveau ou amélioré est rendu ? | Trouver et qualifier les activités correspondant à une demande contextualisée. |
| Technique indispensable | Que faut-il garantir pour rendre ce service fiable ? | Contrats, intégrité des données, droits d'accès, transactions, contrôles et réception. |
| Technique habilitante | Quelles capacités rendent le service réalisable ? | Consommer plusieurs sources, les normaliser, persister et restituer les informations admissibles. |
| Architecturale évolutive | Que rend-on plus facile à modifier demain ? | Isoler des dépendances, remplacer un fournisseur, accueillir d'autres consommateurs. |

Il serait erroné de réduire la valeur technique à une dépense improductive. Une application dont la sécurité, la persistance ou les contrats sont défaillants ne rend pas durablement son service. Mais il serait tout aussi erroné de traiter toutes les améliorations structurelles comme des conditions impératives de livraison.

Le coût d'opportunité est précisément ce que l'on renonce à accomplir en choisissant de poursuivre un investissement plutôt qu'un autre. Tant que la valeur future d'une abstraction est incertaine, son coût présent doit être confronté aux capacités métier reportées, au risque de livraison et aux ressources disponibles. Les heures déjà investies ne constituent pas à elles seules une raison de continuer : elles sont irrécupérables, quel que soit le chemin désormais choisi.

## 3. Revenir à l'intention métier des deux moteurs

Pour juger de l'architecture, il faut d'abord déterminer ce que le logiciel doit faire.

Le Catalogue représente, dans la conception de MultiPlanner, une connaissance exploitable de l'environnement. Une demande définit des critères et un contexte de recherche ; plusieurs sources peuvent fournir des informations. Le Catalogue doit sélectionner les données pertinentes, les qualifier selon les exigences du métier, restituer celles qui sont admissibles et capitaliser durablement ce qui peut être conservé et réutilisé. La réutilisation demeure soumise à la validité des données et aux droits associés à leur source.

Planning Core porte une responsabilité complémentaire : mettre en relation les possibilités de l'environnement avec les besoins de l'individu, ses intérêts, ses préférences et son contexte. L'ambition est de permettre une adaptation plus naturelle à des circonstances et à des lieux différents, en s'appuyant sur les habitudes et les connaissances disponibles. La personnalisation doit se traduire par des décisions pertinentes, réalisables et explicables, et non seulement par un profil renseigné.

Autrement dit, le Catalogue travaille sur la connaissance de l'environnement ; Planning Core exploite cette connaissance au regard des besoins de l'utilisateur pour construire une réponse ou un planning. Ce sont les responsabilités cibles des moteurs, et non la démonstration que toutes ces capacités d'apprentissage, de personnalisation et de planification sont déjà réceptionnées.

C'est à partir de cette distinction que les frontières, les dépendances et les contrats doivent être déterminés. La structure de l'application devrait rendre cette intelligence métier visible, plutôt que la disperser dans une organisation dictée par un modèle abstrait.

## 4. Ce que l'architecture hexagonale apporte — et ce qu'elle coûte

L'architecture hexagonale, ou architecture par ports et adaptateurs, cherche à rendre le coeur applicatif indépendant des mécanismes qui lui permettent de communiquer avec l'extérieur. Ce principe peut faciliter la substitution de dépendances, les tests isolés, la coexistence de plusieurs modes d'accès et l'évolution d'un service.

Spring répond à une autre partie de la difficulté : il fournit des mécanismes communs d'assemblage des composants, d'injection de dépendances et de gestion des préoccupations d'infrastructure. Il n'assure pas automatiquement l'indépendance du domaine ; il ne dispense pas non plus de définir des frontières, des contrats et des responsabilités. Un découpage modulaire orienté métier peut cependant utiliser ces mécanismes et conserver des interfaces explicites aux points où elles sont réellement utiles.

L'existence d'une application tierce n'est pas un prérequis à l'architecture hexagonale. Un monolithe modulaire peut en bénéficier, et un microservice n'est pas tenu de l'adopter dans toute sa profondeur. La vraie question porte sur les variations que l'on veut isoler, les dépendances à maîtriser et les risques que la structure réduit.

Dans notre cas, la perspective d'une bibliothèque réutilisable avait contribué à rendre l'option hexagonale attrayante. Or une bibliothèque ne constitue pas nécessairement un consommateur applicatif distant. Un contrat de module stable, une façade bien délimitée ou une interface ciblée peuvent suffire à rendre le service accessible. Rien dans le retour d'expérience ne démontre qu'il fallait exposer le Catalogue à une application tierce autonome dès cette version.

La multiplicité des sources peut justifier des adaptateurs précis. Elle ne rend pas nécessairement utile la multiplication systématique des interfaces, mappers, classes de délégation et raccordements dans tout le module. Le coût ne réside pas dans le nombre de fichiers en lui-même : il réside dans la charge de compréhension, de synchronisation, de modification et de validation de chaque responsabilité supplémentaire.

Nous ne devons donc pas remplacer un dogme hexagonal par un dogme anti-hexagonal. Nous devons accepter qu'une frontière soit utile ici et inutile ailleurs, et qu'un besoin futur puisse rendre pertinente une abstraction aujourd'hui facultative.

## 5. Trois stratégies pour sortir d'une complexité devenue disproportionnée

Le recul architectural devait préserver le patrimoine métier développé. Il ne s'agissait pas de recommencer le Catalogue à zéro.

| Stratégie envisagée | Démarche | Arbitrage à la date du cas |
|---|---|---|
| Isolation progressive | Identifier les classes utiles, les découpler une à une dans la structure existante. | Écartée comme première voie : estimation d'environ quatre jours, charge importante de navigation dans les dépendances. |
| Séparation des couches | Dissocier d'abord l'architecture hexagonale et le métier, puis réorganiser les composants. | Envisagée, mais jugée plus longue en raison d'une transformation intermédiaire susceptible d'être ensuite abandonnée. Aucun délai mesuré. |
| Extraction par destination fonctionnelle | Extraire et réorganiser les capacités conservées directement dans les modules cibles, préparer le remplacement contrôlé par patch. | Orientation retenue à l'issue de la réflexion humain–IA ; bénéfice attendu, non encore mesuré. |

La troisième proposition change le sens du travail. Les deux premières partent de la structure existante et cherchent à la déconstruire progressivement. La troisième part de la structure métier cible et recherche, dans le patrimoine existant, ce qui permet de la constituer. On ne déplace pas toutes les classes pour honorer une symétrie architecturale ; on conserve chaque comportement nécessaire, ainsi que ses dépendances justifiées.

L'estimation de quatre jours ne correspond pas à une expérience chronométrée de l'isolation. Nous ne disposons pas non plus d'un contrefactuel exécuté qui prouverait que l'extraction est plus rapide. Elle a été retenue parce qu'elle réduit plausiblement le nombre de transformations intermédiaires et permet d'inspecter un candidat cohérent avant son application.

## 6. Extraire ne signifie ni jeter ni réécrire

L'extraction par destination fonctionnelle consiste à reconstituer l'organisation cible en réutilisant le code existant. Le patch est un instrument de transfert traçable, pas une preuve d'équivalence. L'unité de conservation est la capacité métier et son contrat ; elle peut nécessiter la préservation de plusieurs classes, de requêtes, de règles de configuration et de tests.

La méthode proposée comprend les étapes suivantes :

1. Figer une révision source récupérable, inventorier les capacités, les entrées, les sorties, les dépendances, les règles et les tests existants.
2. Définir l'organisation cible par responsabilités métier, en distinguant les dépendances nécessaires des abstractions dont la suppression est justifiée.
3. Extraire le code et ses dépendances utiles vers ces destinations ; conserver les contrats et les invariants, sans réintroduire un chantier de réécriture métier.
4. Préparer un candidat et un patch inspectionnables, en rapprochant chaque suppression, déplacement et modification de sa destination ou de sa justification.
5. Appliquer le remplacement dans un environnement de recette, à partir d'une révision compatible. Éviter l'état intermédiaire où l'ancien module aurait été supprimé sans qu'un remplacement complet soit disponible.
6. Recevoir le candidat avant de retirer définitivement l'ancien socle : compilation, démarrage, routes et contrats réellement raccordés, persistance et transactions, scénarios métier, erreurs, contrôles architecturaux et intégration des consommateurs.
7. Préserver une voie de retour et relever les différences résiduelles. Ne pas modifier ni neutraliser les Guards pour obtenir une validation artificielle. Soumettre séparément toute évolution légitime des règles de gouvernance.

Un premier travail d'extraction et de réorganisation est rapporté à la date du cas. Il ne suffit pas à prouver que toutes les dépendances ont été raccordées, que toutes les capacités sont conservées ou que le remplacement est reçu. La réduction du volume structurel, si elle est constatée, ne constitue pas à elle seule une preuve de maintenabilité ou de performance.

Cette démarche est adaptée lorsqu'un périmètre est suffisamment délimité, que le patrimoine est récupérable et que les invariants sont identifiables. Si les frontières sont très entremêlées, si les contrats sont instables ou si la migration implique des changements irréversibles de données, une transition progressive peut être plus sûre. L'extraction n'est pas une règle universelle : elle est elle-même une décision à soumettre au principe de proportionnalité.

## 7. Le discernement dans une collaboration humain–IA

La rapidité avec laquelle un agent peut produire une architecture ne garantit pas que celle-ci soit adaptée. Un système peut appliquer correctement un modèle, générer des abstractions, écrire des tests et satisfaire des conventions sans évaluer correctement la valeur globale de l'investissement.

Le pilote porte une responsabilité analogue : il ne doit pas conserver une décision uniquement parce qu'elle a été validée auparavant. La collaboration devient plus intéressante lorsque les propositions sont confrontées entre elles, que l'expérience contredit certaines hypothèses et qu'une alternative permet de conserver les acquis. Dans ce cas, l'extraction par destination a émergé de cette confrontation d'approches ; elle reste à éprouver sur le système complet.

Nous distinguons ainsi quatre dimensions complémentaires : la compétence technique qui construit, la compréhension métier qui définit la finalité, le discernement stratégique qui arbitre l'investissement, et l'intelligence adaptative qui réévalue une décision lorsque les conditions changent.

La réversibilité doit être pensée dès le départ : expliciter les hypothèses, les motifs de décision, les alternatives, les critères de réexamen, le coût de sortie et les invariants à préserver. Elle n'est pas l'absence d'engagement. Elle est la possibilité de changer de direction sans effacer inutilement le travail antérieur.

## 8. Une grille d'arbitrage transférable

Avant d'adopter ou d'étendre un pattern architectural, poser les questions suivantes :

- Quel besoin actuel ou risque documenté justifie cette abstraction ?
- Quelle capacité ou exigence serait effectivement compromise sans elle ?
- Quelles variations sont probables, à quel horizon, et quelles preuves les rendent crédibles ?
- Une frontière de module, un contrat explicite ou un adaptateur ciblé suffirait-il ?
- Quel est le coût de construction, de changement, de validation et de maintenance de la solution ?
- Comment préserver les acquis et revenir sur le choix si les hypothèses se révèlent incorrectes ?
- Comment démontrer que le service reste utilisable, fiable et conforme après le changement ?

La décision peut être d'adopter le pattern, de le limiter à certaines frontières, de le différer ou de revenir sur une application existante. Le report d'une ambition architecturale ne doit jamais devenir un report de la sécurité, de l'intégrité des données ou des exigences indispensables à la réception.

## 9. Registre des preuves et des limites

| Élément | Qualification au 16 décembre 2026 |
|---|---|
| Adoption initiale d'une architecture hexagonale et difficultés de raccordement | Observation rapportée par le pilote ; ampleur et chronologie technique détaillée à corroborer. |
| Près de deux semaines de chantier | Durée approximative rapportée ; ne mesure ni les heures de travail ni l'effort exclusivement imputable au pattern. |
| Environ 70 % de l'effort consacré à la dimension architecturale | Estimation subjective de répartition ; pas de relevé d'effort ni de dénominateur précisément instrumenté. |
| Quatre jours pour isoler le code | Estimation prospective de l'alternative non exécutée ; aucun résultat comparatif mesuré. |
| Séparation des couches jugée plus longue | Appréciation qualitative, non quantifiée. |
| Extraction par destination fonctionnelle retenue | Décision de méthode rapportée ; préparation d'un candidat évoquée, réception finale non démontrée ici. |
| Métier déjà largement développé | Appréciation de l'avancement ; implémentation et réception de bout en bout doivent rester distinctes. |
| Suppression de la complexité, gains de maintenance, accélération de la livraison | Bénéfices attendus ; aucun résultat comparatif établi. |
| Réversibilité et équivalence du remplacement | À démontrer par une base récupérable, un diff réconcilié, des tests et une recette intégrée sur la même révision. |

Pour fermer ce cas, il faudra conserver, dans le référentiel de travail approprié, les révisions source et candidate, le manifeste d'extraction et les différences avant/après, les résultats de tests réellement exécutés, la preuve de démarrage et de raccordement, ainsi que les mesures disponibles d'effort et de délai. Les mesures devront préciser leur périmètre et leur méthode. Des résultats locaux ne devront pas être extrapolés à la réception de l'application complète.

## Conclusion — Reculer pour mieux avancer

Ce cas ne nous enseigne pas que l'architecture hexagonale est une erreur. Il nous enseigne qu'une solution peut être pertinente en théorie et disproportionnée dans les circonstances où nous l'appliquons. La maturité ne consiste pas uniquement à anticiper l'avenir ; elle consiste aussi à réévaluer le présent, à protéger l'investissement métier et à savoir renoncer à une complexité dont l'utilité immédiate n'est pas démontrée.

**L'intelligence véritable ne réside pas seulement dans la capacité à avancer, mais dans le discernement nécessaire pour savoir quand avancer, quand s'arrêter et quand reculer.**

### Sources éditoriales et traçabilité

- Retour d'expérience du pilote sur le Catalogue, daté du 16 décembre 2026, et synthèse du dialogue humain–IA. Source narrative, non audit indépendant ; les échanges bruts et les éléments privés ne sont pas reproduits dans ce dépôt public.
- [La maîtrise de la chaîne de production : rapport de bord du 12 décembre 2026](retour-experience-2026-12-12-gouverner-chaine-production.md), notamment la distinction des états de réception, le coût réel, la gouvernance et la réduction de la dette.
- [Inventaire des difficultés du 12 décembre](inventaire-difficultes-retrospective-2026-12-12.md), notamment les points 21, 79, 89 et 96.
- [Études de cas fondatrices](../../experience/cas-fondateurs.md).

Ce texte constitue une étude de terrain à relire, et non un audit du code du Catalogue ni une homologation de sa transformation.
