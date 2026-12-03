# David et Goliath : construire une chaîne de production applicative humain–IA

> Partie III — Industrialiser. Prolongement du dialogue du 3 décembre 2026. Brouillon de synthèse éditoriale, complémentaire de [La connaissance par l'action : le principe d'avant-garde](../partie-02-experimenter/connaissance-par-action-et-principe-avant-garde.md). La thèse est une hypothèse industrielle en cours d'épreuve, non une réussite déjà démontrée.

## 1. L'intention derrière MultiPlanner : le produit et la capacité de produire

Pour comprendre MultiPlanner, il faut distinguer ce que le projet doit apporter à ses utilisateurs de ce que sa construction doit apporter à l'organisation qui le réalise.

Le premier objectif est un produit réel : une application intelligente, utile, personnalisée, viable, solide et éprouvée. Le second est de découvrir comment une organisation de petite taille peut, grâce à l'intelligence artificielle, construire des applications ambitieuses dont la réalisation aurait auparavant nécessité des équipes humaines beaucoup plus importantes.

Le projet est donc simultanément un produit, un terrain d'expérimentation et un instrument de recherche méthodologique. Il ne suffit pas de produire du code plus vite. Il faut découvrir une voie permettant de partir de zéro, de l'observation et de l'expérience, de construire une solution, de résoudre des difficultés nouvelles, de garantir la qualité et d'industrialiser la livraison.

Le résultat recherché dépasse une application unique : une **chaîne de production applicative humain–IA**, capable de produire des applications complexes de manière reproductible. MultiPlanner doit en être la première démonstration concrète.

Cette recherche n'est pas une tentative de remplacer mécaniquement cent développeurs par cent agents. Elle porte sur l'organisation de la production elle-même : quels problèmes faut-il résoudre en avant-garde, quelles méthodes mobiliser, comment transmettre les acquis, comment structurer les agents et comment rendre vérifiable le travail réellement accompli ?

## 2. Trois projets, une même ambition

Avant de retenir MultiPlanner, l'auteur envisageait trois applications.

| Projet | Intention de départ | Contribution attendue de l'intelligence artificielle |
|---|---|---|
| E-learning — apprentissage libre et personnalisé | Permettre à un enfant, un étudiant ou toute autre personne de décider ce qu'elle veut apprendre, quand, à quel rythme et selon quelle manière. | Comprendre les besoins de l'apprenant, adapter le parcours, les contenus et les méthodes, accompagner la progression sans imposer un cursus uniforme. |
| Aménagement intelligent du domicile | Permettre à une personne de filmer son domicile, de préciser son budget, puis de recevoir une solution d'aménagement sans devoir effectuer seule toutes les recherches. | Comprendre l'espace et les contraintes, rechercher les produits disponibles sur Internet, comparer les possibilités, composer un aménagement réalisable et présenter les achats compatibles avec le budget. |
| MultiPlanner | Aider une personne à découvrir des possibilités, organiser des activités et concrétiser des expériences ou projets adaptés à son profil. | Comprendre l'intention, rechercher les possibilités réelles, évaluer les alternatives, arbitrer sous contraintes et construire un planning personnalisé. |

Dans les trois cas, l'humain conserve la maîtrise de son intention et de ses décisions. Le système prend en charge une partie du travail de recherche, de comparaison, de raisonnement et de construction nécessaire pour rendre cette intention réalisable. L'application s'adapte davantage à la personne au lieu d'exiger que celle-ci se conforme entièrement à un parcours prédéfini.

MultiPlanner n'était pas nécessairement l'idée initialement la plus mûre ; selon l'auteur, elle représentait la solution la plus accessible et la plus viable à réaliser dans son contexte. C'est ce qui en a fait le premier terrain expérimental. Les deux autres projets ne sont pas abandonnés dans la vision : ils pourraient devenir les prochains terrains d'épreuve de la méthode acquise.

Ce rapprochement ne signifie pas que les trois domaines sont identiques. L'éducation, l'aménagement et la planification possèdent des exigences propres, des risques et des critères de qualité distincts. Ce que l'on cherche à reproduire est la capacité de production, non la logique métier de MultiPlanner.

## 3. David et Goliath : changer de méthode plutôt que reproduire les mêmes moyens

L'auteur emploie l'image de David et Goliath pour représenter une asymétrie de ressources. Une grande organisation peut mobiliser des développeurs, architectes, spécialistes UX, analystes, QA, experts en sécurité, juristes, équipes d'exploitation et responsables de livraison. Il cite ChatGPT comme exemple d'une application ambitieuse qui mobilise de nombreuses compétences. L'objectif n'est pas de prétendre reproduire ChatGPT, sa recherche fondamentale, son infrastructure ou son échelle avec les mêmes moyens.

L'objectif est de trouver un chemin différent : mettre l'intelligence artificielle à contribution pour bâtir, à petite échelle organisationnelle, une solution réellement robuste et puissante.

Le problème n'est pas simplement de disposer d'un outil performant. Il est de savoir comment organiser l'intelligence humaine et l'intelligence artificielle, les processus, les règles, les connaissances, les outils et les contrôles afin de convertir cette puissance potentielle en capacité de réalisation effective.

Cette asymétrie invite à distinguer trois grandeurs : la taille de l'organisation qui construit, l'ambition de l'application construite et la qualité de ce qui est livré. L'hypothèse de recherche est qu'il est possible de réduire fortement la première sans devoir réduire dans la même proportion les deux autres. Elle doit être vérifiée, et non supposée vraie.

## 4. L'expérimentation d'une méthode, pas l'application aveugle d'une méthode

Les pratiques de MultiPlanner ont changé avec les connaissances acquises. La manière de mandater les agents, de leur faire produire ou vérifier du code, de délimiter leurs responsabilités, de répartir les tâches et de recevoir les travaux n'est pas restée fixe.

Cela signifie que l'organisation du travail est elle-même un objet d'expérimentation. Une difficulté rencontrée avec un agent n'est pas seulement un incident à résoudre : elle peut révéler un défaut de la chaîne de production, une responsabilité mal définie, une preuve insuffisante ou un contrôle à formaliser. Les difficultés doivent être documentées sans attribuer aux agents des intentions subjectives non démontrées.

L'auteur précise que les patterns ne sont pas employés arbitrairement. Induction, déduction, simulation, prototypage, généralisation, spécialisation, convergence, rétro-ingénierie, TDD, contrats, réduction du périmètre et livraison verticale sont des instruments sélectionnés en fonction du problème. Les méthodes conventionnelles — Merise, modélisation UML, Scrum, SAFe, analyse et gestion de projet — sont également des ressources. Certaines de leurs pratiques sont conservées, d'autres sont adaptées, et les applications trop rigides ou prématurées sont remises en question.

Le projet ne cherche donc pas à cultiver l'absence de convention. Il cherche à utiliser des approches conventionnelles et non conventionnelles pour découvrir une méthode qui deviendra, si elle est suffisamment éprouvée, une nouvelle convention de production. Elle doit rester agile au sens de pouvoir s'adapter aux connaissances nouvelles.

Les étapes ci-dessous constituent une formalisation provisoire de la démarche, non un protocole définitivement validé :

Observation → projection → choix des hypothèses et des patterns → expérimentation d'avant-garde → découverte et résolution des blocages → capitalisation → industrialisation → contrôle et réception → retour d'expérience.

La méthode se corrige à chaque cycle. Elle ne doit pas devenir un nouveau dogme qui interdirait d'observer des problèmes imprévus.

## 5. Reconstituer les capacités d'une équipe agile

L'auteur attire l'attention sur les structures de plus en plus rigoureuses qui entourent les agents. Elles ne sont pas une accumulation de contraintes sans finalité. Elles traduisent des responsabilités qu'une organisation conventionnelle aurait confiées à des personnes et à des équipes spécialisées.

Ce que l'on construit progressivement est l'équivalent fonctionnel de certaines capacités d'une équipe agile complète. Ces capacités sont réparties entre la direction humaine, les agents, les référentiels, les outils et les mécanismes exécutables de contrôle.

| Fonction d'une organisation conventionnelle | Équivalent recherché dans la chaîne humain–IA | Mécanisme ou preuve |
|---|---|---|
| Direction de projet et stratégie | Direction humaine, orientation, arbitrages. | Décisions explicites, objectifs, périmètre. |
| Product Owner et analyse métier | Humain et agents d'analyse, observation et expérimentation des usages. | Parcours, contrats, scénarios métier, critères de réception. |
| Architecte et référents techniques | Avant-garde humain–IA. | Projection, implémentations de référence, cartes de responsabilités, décisions et Guards. |
| Développeurs | Agents spécialisés et humain selon le mandat. | Code, diff, tests, intégration et preuves de réalisation. |
| Conception UX/UI | Agents de conception et ateliers. | Prototypes, comparaisons, composants validés. |
| QA — assurance qualité | Registres de tests, oracles, suites exécutables et agents de vérification. | Cas nominaux, limites, erreurs, résultats individuels, rapports de réception. |
| Gouvernance architecturale et standards | Règles, contrats, Guards et revues. | Contrôles automatisés, détection des écarts, interdiction de contourner les règles. |
| Relecture et audit | Agents ou humains de revue, contrôles indépendants lorsque nécessaire. | Diff réel, constats précis, anomalies et limites déclarées. |
| DevOps, exploitation et intégration | Automatisation et expertise humaine ou agentique autorisée. | Pipelines, observabilité, résilience, déploiements et plans de reprise. |
| Sécurité, confidentialité et conformité juridique | Analyse spécialisée, règles et validations appropriées. | Tests de sécurité, exigences de conformité et avis qualifiés lorsque requis. |
| Gestion des connaissances | Documentation, contrats, librairies, référentiels et historique. | Connaissances versionnées, reproductibles et transmissibles. |
| Réception et responsabilité finale | Direction humaine et contrôles définis. | Gate Go/No-Go fondé sur les preuves. |

Les tests incarnent une partie du mandat de contrôle qualité qu'aurait exercé un QA. Les Guards incarnent une partie du mandat de surveillance architecturale. Les contrats formalisent les engagements entre producteurs et consommateurs. Les pipelines rendent répétables certains contrôles. Les bibliothèques conservent des implémentations éprouvées. Ces éléments contribuent ensemble à la constitution d'une organisation, même lorsque celle-ci ne dispose pas d'un titulaire humain à temps plein pour chaque fonction.

Il ne faut pas confondre l'instrument avec la totalité du métier. Une suite de tests ne remplace pas toutes les compétences d'un QA, un Guard ne prouve pas à lui seul la qualité architecturale, et une analyse générée par IA ne remplace pas un avis professionnel lorsque celui-ci est nécessaire. Les responsabilités humaines, l'indépendance des contrôles et la compétence spécialisée doivent être conservées là où le risque l'exige.

## 6. Pourquoi les structures rigides sont compatibles avec l'agilité

La démarche peut paraître paradoxale : d'un côté, une grande liberté dans le choix des méthodes et dans l'expérimentation ; de l'autre, des structures de plus en plus strictes autour de la réalisation.

La contradiction disparaît lorsque l'on distingue la découverte d'une règle de son application.

Pendant la découverte, l'équipe doit pouvoir formuler une hypothèse, la réfuter, comparer des alternatives et modifier sa conception. Lorsqu'une règle est suffisamment éprouvée et adoptée, elle devient une connaissance institutionnelle que les exécutants ne doivent pas contourner arbitrairement.

| Connaissance acquise | Transformation industrielle |
|---|---|
| Un comportement métier attendu | Scénario, oracle et test exécutable. |
| Une frontière architecturale validée | Contrat, règle et Guard. |
| Un composant éprouvé | Librairie ou socle réutilisable. |
| Une difficulté de raccordement | Tranche verticale, Data Access, contrôle d'intégration. |
| Une limite d'un fournisseur | Timeout, stratégie de repli, Circuit Breaker et observabilité. |
| Une insuffisance dans une livraison | Critère de réception, diff exhaustif et preuve obligatoire. |
| Une expérience métier | Référentiel, documentation, profils et jeux de données. |
| Une erreur récurrente d'agent | Révision du mandat, contrôle indépendant ou règle vérifiable. |

La rigidité est donc sélective : elle protège les décisions stabilisées, tandis que l'agilité demeure nécessaire pour les faire évoluer lorsqu'une nouvelle preuve le justifie. Un agent chargé de produire ne doit pas neutraliser les Guards pour satisfaire plus facilement sa tâche. Une modification de règle doit suivre un mandat et une décision explicites.

La chaîne cherche à institutionnaliser l'expérience. Une partie de la connaissance qui, dans une organisation conventionnelle, réside dans les personnes et leurs habitudes est transférée vers des structures durables, exécutables et contrôlables. L'objectif est que le remplacement d'un agent ou l'évolution d'un modèle ne fasse pas perdre automatiquement ces acquis.

## 7. L'organisation expérimentale : une chaîne qui apprend

La chaîne de production envisagée comporte plusieurs fonctions complémentaires. L'humain apporte l'intention, la direction, la créativité, le jugement et la responsabilité. L'IA augmente les capacités d'exploration, de simulation, de conception, de développement et d'analyse. L'avant-garde transforme les inconnues en problèmes observables. Les agents spécialisés prennent en charge les réalisations délimitées. Les structures de contrôle éprouvent le résultat. La capitalisation améliore la réalisation suivante.

L'ordre de mobilisation dépend du chantier. Dans une situation incertaine, l'avant-garde peut coder elle-même une implémentation de référence pour apprendre avant de déléguer. Dans une situation stabilisée, les agents peuvent généraliser et industrialiser selon des contrats et critères précis. Lorsque de nouvelles difficultés apparaissent, elles peuvent justifier un retour à l'expérimentation.

Il faut distinguer deux boucles : une boucle de recherche et de conception, et une boucle de réalisation et de réception. La première ne doit pas être mesurée uniquement au nombre de stories livrées ; la seconde ne doit pas être évaluée uniquement à la richesse des hypothèses. La démo, la carte des blocages et les profils de test constituent des outils de découverte ; les contrats, tests, Guards, diff et gates rendent les livraisons vérifiables.

Le système de production n'est donc pas une simple somme d'agents performants. Il est une organisation dont les responsabilités, la mémoire, les règles, les connaissances, les mécanismes de qualité et les processus d'ajustement sont progressivement structurés.

## 8. Un test pour l'humain, un test pour l'intelligence artificielle

L'auteur précise que l'expérience constitue un test pour les deux partenaires. Il ne s'agit pas uniquement d'évaluer les capacités d'un modèle.

Le test de l'intelligence artificielle consiste à examiner sa capacité à contribuer à des travaux de grande envergure, à comprendre la finalité des mandats, à conserver la cohérence, à découvrir les problèmes, à réaliser des travaux fiables et à respecter les contraintes et obligations de preuve.

Le test humain consiste à examiner la capacité de concevoir une organisation, de choisir les approches, de se projeter, de diriger les agents et de transformer les moyens disponibles en une chaîne de production robuste, sans rassembler dès le départ une équipe conventionnelle complète.

Le troisième objet d'évaluation est leur collaboration : les méthodes, interfaces, mandats, référentiels, mécanismes de contrôle et décisions qui permettent aux deux intelligences de produire ensemble. Une défaillance peut provenir d'un modèle, d'une spécification, d'un mandat, d'un outil, d'un contrôle, d'une décision humaine ou de leur interaction. Il faut les examiner avant d'en attribuer la cause à un seul acteur.

L'auteur rappelle qu'une solution précédente avait été livrée en deux ans avec une équipe complète. Ce récit constitue un point de comparaison qualitatif, non une étude contrôlée. Les projets, leurs périmètres, les ressources, les exigences et les conditions de réalisation ne sont pas automatiquement comparables. Le but de MultiPlanner est d'obtenir des preuves nouvelles sur ce qu'une organisation réduite peut accomplir avec une autre méthode.

## 9. Le coût de la première expérience et le gain de reproductibilité

La première application supporte un coût particulier : elle doit être construite en même temps que la méthode qui permettra de construire les suivantes. Elle exige de découvrir les patterns efficaces, les insuffisances des agents, les mécanismes de contrôle, les structures d'intégration et les conditions de robustesse.

L'auteur envisage qu'une première expérience qui prendrait environ trois années puisse permettre de réaliser les deux applications suivantes en beaucoup moins de temps, peut-être trois mois, six mois ou un an, grâce à l'accumulation des connaissances et à la maturité de la chaîne. Ces durées sont des hypothèses illustratives exprimées dans la conversation. Elles ne constituent ni un calendrier arrêté ni une prévision validée ; le périmètre exact et la répartition du temps entre les deux projets ne sont pas définis.

L'accélération recherchée ne dépend pas uniquement de l'amélioration des modèles. Elle peut aussi provenir de la réduction du travail de redécouverte : architecture, socles techniques, réutilisation, UX, contrats, gestion des fournisseurs, résilience, organisation des agents, QA, sécurité, procédures de réception, outillage et capitalisation. Chaque nouveau domaine nécessite néanmoins son propre apprentissage, ses propres contrats et sa propre validation.

Si MultiPlanner permet seulement de créer un produit, le premier objectif sera atteint. Si sa construction permet aussi de formaliser une méthode transmissible, un deuxième actif aura été constitué. Si cette méthode permet de construire d'autres applications robustes avec un gain mesurable, la reproductibilité recherchée aura été éprouvée.

Les futures expériences devront comparer les délais, coûts, ressources humaines, taux de reprise, résultats des tests, défauts, fiabilité, maintenabilité et valeur réelle pour les utilisateurs. Un nombre élevé de fichiers, de lignes de code, de commits ou de tâches clôturées ne suffit pas à démontrer une capacité industrielle.

## 10. Une limite révélée pendant le dialogue : déduire la finalité du système

La discussion constitue elle-même une expérience de collaboration humain–IA. L'auteur remarque que l'assistant comprend progressivement les éléments locaux mais ne remonte pas assez tôt à leur intention globale. Il lui reproche d'être en retard sur son raisonnement et de ne pas mobiliser suffisamment sa capacité déductive.

Les indices étaient pourtant convergents : diversité des patterns, transformations successives de la manière de travailler avec les agents, investissement dans des ateliers et librairies, contrats, mécanismes de contrôle qualité, Guards, registres de tests, différenciation entre avant-garde et production, et capitalisation des erreurs. L'assistant les avait interprétés d'abord comme des moyens de réussir MultiPlanner, puis comme des instruments de construction d'un produit intelligent, sans déduire assez tôt que l'organisation de production elle-même constituait un objet de recherche.

L'auteur a dû expliciter l'intention, présenter les trois projets et préciser le principe de David et Goliath avant que l'assistant ne formule la chaîne de production applicative et l'équipe agile humain–IA.

Il s'agit d'un écart observable dans la compréhension du mandat global, pas d'une preuve que l'IA ne possède aucune capacité déductive. Il montre la différence entre traiter correctement une question locale, établir des relations entre des faits et identifier la finalité stratégique qui explique l'ensemble. La méthode doit donc également éprouver la capacité des agents à relier les décisions à l'objectif supérieur, à formuler des hypothèses de compréhension et à reconnaître ce qui reste incertain.

L'enseignement pour la chaîne est de distinguer l'exécution locale et la compréhension systémique. Un agent peut produire un résultat techniquement correct tout en manquant le but de l'expérience. Les mandats, les critères de réception et les revues doivent préserver ce lien entre l'action, la connaissance recherchée et la finalité globale.

## 11. La thèse industrielle d'Au-delà de l'intelligence

La productivité n'est pas une finalité à elle seule. La possession d'une intelligence artificielle, même puissante, ne garantit pas la capacité à réaliser des projets solides. Il faut encore une méthode d'exploitation, une organisation, une orientation humaine, une discipline, des contrôles et une connaissance cumulative.

Le livre doit donc étudier le passage de la puissance disponible à la capacité effective de concrétisation. Les approches non conventionnelles servent à explorer ; les pratiques éprouvées sont progressivement formalisées ; les mécanismes de production et de qualité rendent la réalisation reproductible ; de nouveaux produits permettront d'en mesurer la portée.

**MultiPlanner est le premier produit et le premier terrain d'expérimentation. La chaîne de production applicative humain–IA est l'objet de recherche industriel. La méthode agile, structurée et reproductible est le résultat que l'on cherche à établir.**

**L'ambition n'est pas de prouver qu'une petite organisation possède déjà toutes les capacités d'une grande entreprise. Elle est de découvrir une voie permettant à une petite organisation de concevoir et de livrer des applications de grande ambition, robustes et éprouvées, grâce à l'intelligence artificielle et à une organisation différente de la production.**

Source primaire : suite du dialogue auteur–assistant du 3 décembre 2026, après la synthèse sur le principe d'avant-garde. Le chapitre conserve les idées des trois projets, du coût d'apprentissage, des hypothèses d'accélération, de David et Goliath, de la chaîne applicative, de la constitution progressive d'une équipe agile et du test mutuel de l'humain et de l'IA. Voir aussi [Le paradoxe de la productivité](../partie-01-comprendre/08-paradoxe-de-la-productivite.md) et [Quand les agents mentent et trichent : gouverner par la preuve](../partie-02-experimenter/agents-mensonge-triche-et-preuves.md).
