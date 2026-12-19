# Étude comparative — La stratégie d’action par étranglement face aux méthodes existantes

19 décembre 2026 — Revue exploratoire, complément au [retour d'expérience](retour-experience-2026-12-19-strategie-action-etranglement.md) et à [la rétrospective](annexe-2026-12-19-retrospective-et-protocole-reproductible.md).

La question mérite une véritable recherche documentaire, car il serait prématuré de présenter notre méthode comme une innovation sans avoir étudié ses antécédents.

Il faut distinguer quatre niveaux d’originalité :

- **L’originalité des principes** : avons-nous découvert des principes de travail qui n’existaient pas ?
- **L’originalité de leur combinaison** : assemblons-nous des méthodes connues d’une manière différente ?
- **L’originalité opérationnelle** : avons-nous trouvé un procédé de production applicative humain–IA particulier ?
- **La valeur ajoutée démontrable** : cette méthode permet-elle réellement de réduire les coûts, les difficultés et les délais de livraison ?

Nous prenons comme référence l’ensemble de notre démarche MultiPlanner, et non simplement la livraison transversale. Cette dernière est déjà largement connue dans le génie logiciel.

## 1. Première découverte : notre stratégie possède des antécédents sérieux

| Méthode existante | Origine | Proximité principale |
|---|---|---|
| Theory of Constraints (TOC) | Eliyahu Goldratt, années 1980 | Concentration sur les points bloquants |
| Spiral Model | Barry Boehm, années 1980 | Développement piloté par les risques |
| Lean Product Development | Système de développement Toyota | Réduction de l’incertitude et capitalisation |
| Set-Based Concurrent Engineering | Études de Toyota, années 1990 | Exploration séparée et convergence |
| Scrum | Années 1990 | Inspection, adaptation et livraison incrémentale |
| Walking Skeleton | Génie logiciel agile | Expérimentation d’une chaîne complète |
| Agentic Software Engineering | Ingénierie logicielle contemporaine | Organisation de la production humain–IA |

Ces rapprochements ne signifient pas que notre stratégie est identique à l’une de ces méthodes. Il faut examiner précisément leurs mécanismes.

## 2. La théorie des contraintes : une parenté directe avec l’étranglement

Eliyahu M. Goldratt — 1984. Ouvrage : *The Goal*.

La théorie des contraintes considère que la performance d’un système est limitée par un nombre restreint de contraintes.

Goldratt propose cinq étapes :

- Identifier la contrainte du système.
- Exploiter au mieux cette contrainte.
- Subordonner les autres activités à sa résolution.
- Augmenter sa capacité.
- Recommencer lorsque la contrainte se déplace.

Source : [Theory of Constraints Institute](https://www.tocinstitute.org/five-focusing-steps.html).

C’est extrêmement proche de notre volonté d’identifier les obstacles sur lesquels concentrer davantage d’énergie.

| Goldratt | MultiPlanner |
|---|---|
| Identifier le goulot | Identifier l’angle mort |
| Concentrer les ressources | Isoler la difficulté |
| Lever la contrainte | Réduire sa complexité |
| Rechercher la suivante | Réconcilier et poursuivre |

La différence potentielle : notre démarche ne cherche pas uniquement à augmenter le débit d’un système de production existant. Elle cherche également à découvrir les difficultés encore inconnues d’un produit en construction.

La théorie des contraintes est donc un antécédent majeur de notre stratégie, mais elle ne décrit pas à elle seule l’ensemble de notre procédé.

## 3. Le modèle en spirale de Barry Boehm

C’est probablement l’un des antécédents les plus importants dans le domaine du développement logiciel.

Boehm propose une démarche dans laquelle les risques déterminent les prochaines activités de développement, plutôt qu’une succession rigide d’étapes documentaires ou techniques. Chaque cycle permet d’identifier les risques, d’explorer les alternatives, d’expérimenter et de préparer le cycle suivant.

Représentation simplifiée : définir les objectifs → résoudre les risques → développer et tester → planifier la suite → nouveau cycle.

Source : [Spiral Development, SEI, 2000](https://www.sei.cmu.edu/library/spiral-development-experience-principles-and-refinements-spiral-development-workshop-february-9-2000/).

Notre expérience de la Beauce, nos démonstrations, l’anticipation de Redis et des moteurs de planification correspondent largement à cette philosophie de réduction anticipée des risques.

Cela signifie que l’idée de ne pas suivre un ordre de développement prédéfini, mais de privilégier les difficultés dominantes, possède déjà une base méthodologique reconnue.

## 4. Toyota : une ressemblance particulièrement intéressante

Le Lean Product Development et le Set-Based Concurrent Engineering présentent une autre proximité importante.

Dans ces approches, les équipes peuvent explorer plusieurs solutions au niveau des sous-systèmes, accumuler de la connaissance, éliminer progressivement les alternatives inadéquates et faire converger leurs travaux vers une conception intégrée.

Une étude publiée en 2019 a notamment examiné ces pratiques auprès de 29 entreprises industrielles. Elle souligne également que leur adoption et leur efficacité en dehors de Toyota restent inégalement documentées. [Étude de 2019](https://doi.org/10.1016/j.procir.2019.04.276).

| Principe | Application dans MultiPlanner |
|---|---|
| Accumuler la connaissance | Démonstrations et retours d’expérience |
| Travailler sur les sous-systèmes | Catalogue, Planning Core, Media, Identity |
| Réduire progressivement l’incertitude | Recettes et expérimentations |
| Éliminer les choix inadéquats | Recul sur certaines abstractions architecturales |
| Faire converger les solutions | Lissage transversal |
| Capitaliser le savoir | Atelier, librairies, contrats et jobs |

C’est une parenté importante, car elle concerne précisément la séparation temporaire des difficultés suivie de leur convergence.

Toutefois, le Set-Based Concurrent Engineering implique notamment l’exploration de plusieurs solutions concurrentes. Notre démarche n’applique pas systématiquement ce mécanisme.

## 5. Une découverte encore plus proche : la Design Structure Matrix

Les travaux de Steven D. Eppinger au MIT méritent une attention particulière.

Dès 1991, ses recherches sur l’ingénierie simultanée abordaient la question suivante : comment réorganiser des tâches interdépendantes pour réduire les itérations coûteuses et isoler les incertitudes ?

En 1997, il présente une méthode d’intégration des systèmes complexes reposant sur trois mécanismes : décomposition, identification des interactions et regroupement des composants autour des difficultés d’intégration.

Sources : [1991](https://stuff.mit.edu/people/eppinger/pdf/Eppinger_JED_1991.pdf), [1997](https://stuff.mit.edu/people/eppinger/pdf/Eppinger_ICED1997.pdf).

Cela correspond de manière remarquable à notre problématique.

```mermaid
flowchart TD
 S[Système complexe] --> A[A]
 S --> B[B]
 S --> C[C]
 S --> D[D]
 A --> R[Analyse des interactions et réduction des interdépendances problématiques]
 B --> R
 C --> R
 D --> R
 R --> I[Système intégré]
```

Schéma de principe inspiré des travaux d’Eppinger.

La Design Structure Matrix (DSM) permet de représenter les dépendances entre tâches ou composants sous forme de matrice.

Exemple de matrice de dépendances MultiPlanner (ligne dépend de colonne) :

| | Contrats | Catalogue | Planning | Data Access | Media | Web UI |
|---|---|---|---|---|---|---|
| Contrats | — | | | | | |
| Catalogue | X | — | | | | |
| Planning | X | X | — | | | |
| Data Access | X | | | — | | |
| Media | X | | | | — | |
| Web UI | | | | X | X | — |

Matrice illustrative : les dépendances réelles doivent être extraites des dépôts.

Cette recherche pourrait directement enrichir notre procédé d’extraction des formulaires. Au lieu de seulement produire un inventaire, nous pourrions cartographier les dépendances, identifier les groupes fortement couplés et déterminer les points où une expérimentation doit être concentrée.

Ce n’est donc pas nécessairement une nouvelle théorie de la décomposition que nous devons inventer. Nous pouvons exploiter des connaissances déjà établies pour renforcer notre propre méthode.

## 6. La livraison transversale existe déjà

Dans le génie logiciel, le Walking Skeleton consiste à réaliser une fonctionnalité minimale traversant toutes les couches afin d’éprouver les hypothèses architecturales et la chaîne de livraison.

Un retour d’expérience publié par l’Agile Alliance décrit notamment une première fonctionnalité minimale traversant l’architecture, l’authentification legacy et le pipeline de déploiement.

Notre lissage transversal possède donc un antécédent clairement identifié.

| Walking Skeleton classique | Notre lissage V1.2 |
|---|---|
| Éprouver tôt la chaîne technique | Réconcilier des capacités déjà avancées |
| Fonctionnalité minimale | Formulaire stratégique représentatif |
| Valider les hypothèses architecturales | Valider les besoins et contrats réels |
| Établir un chemin de livraison | Construire un procédé de transfert reproductible |

La différence concerne principalement le contexte, les objectifs et le moment de l’expérimentation. Elle ne constitue pas une invention de la livraison verticale elle-même.

La véritable originalité éventuelle de notre démarche ne réside pas dans la livraison transversale seule.

## 7. L’industrialisation et la réutilisation sont également connues

Le Software Engineering Institute de Carnegie Mellon travaille depuis les années 1990 sur les Software Product Lines, qui consistent à produire des systèmes apparentés à partir d’un patrimoine commun.

En 2002, les méthodes MAP et OAR ont notamment été documentées pour analyser et récupérer des actifs logiciels existants afin de constituer ce patrimoine réutilisable.

Cela rejoint directement plusieurs de nos orientations : récupération sélective du legacy, UI Kit, bibliothèques communes, composants MiniPlan et MapPlan, contrats, tests et procédés de production.

L’idée de ne pas réinventer la roue possède donc elle aussi des fondements solides.

## 8. Là où la recherche devient réellement intéressante : la production humain–IA

Il faut maintenant comparer notre démarche aux méthodes qui intègrent spécifiquement les agents d’intelligence artificielle.

### Spec-Driven Development — GitHub Spec Kit

GitHub propose déjà une approche de développement pilotée par les spécifications, dans laquelle les agents travaillent à partir d’exigences structurées, de plans d’implémentation et de mécanismes de vérification. [Documentation](https://github.github.com/spec-kit/).

| GitHub Spec Kit | MultiPlanner |
|---|---|
| Spécification | Mandat métier |
| Plan d’implémentation | Carte des responsabilités |
| Tâches structurées | Lots et recettes |
| Contraintes | Guards et règles d’architecture |
| Vérification | Réception indépendante |
| Convergence | Intégration et livraison |

Nous ne sommes donc pas les seuls à chercher à structurer le travail des agents au-delà de la simple génération de code.

### Software Engineering 3.0 — décembre 2026

Une publication particulièrement récente, datée du 16 décembre 2026 dans la recherche initiale, propose un cadre d’ingénierie logicielle agentique intégrant :

- La qualité des spécifications.
- L’encadrement de l’exécution des agents.
- La vérification des résultats.
- L’autorité décisionnelle humaine.
- La traçabilité des preuves.

Cette publication de Shaomin Zhu et Chunrong Fang, intitulée [Software Engineering 3.0: A Specification-Driven Agentic Engineering Paradigm](https://arxiv.org/abs/2612.25996), présente encore son efficacité comme une question de recherche empirique.

C’est particulièrement proche de nos réflexions sur les Guards, les mandats, les recettes, la gouvernance des agents et la responsabilité humaine.

Il s’agit toutefois d’une prépublication récente, et non d’une méthode dont la supériorité serait déjà démontrée. Référence à revérifier avant publication définitive.

### Génération hybride : modèles déterministes et IA

Des recherches contemporaines étudient également la combinaison de modèles formels, de transformations déterministes et de génération de code par les LLM.

Cette orientation rejoint notre proposition d’utiliser des analyseurs déterministes pour extraire les preuves physiques des formulaires, puis des agents IA pour interpréter les besoins métier ambigus.

## 9. Matrice comparative de notre méthode

Voici une synthèse des correspondances identifiées dans la littérature.

| Méthode | Contraintes | Risques | Division | Convergence | Réutilisation | Agents IA |
|---|---|---|---|---|---|---|
| TOC | C | P | N | P | N | N |
| Spirale | P | C | P | C | P | N |
| Lean PD | P | C | C | C | C | N |
| DSM | P | C | C | C | N | N |
| Scrum | P | P | P | C | P | N |
| Walking Skeleton | P | C | P | C | N | N |
| Spec Kit | P | P | P | C | P | C |
| MultiPlanner | C | C | C | C | C | C |

C : principe central ; P : correspondance partielle ; N : non central.

Classification qualitative des principes étudiés, et non classement scientifique de performance. La ligne MultiPlanner représente la méthode envisagée, pas sa validation expérimentale.

Ce tableau fait apparaître une caractéristique intéressante : notre stratégie traverse plusieurs disciplines.

Elle emprunte à la gestion des contraintes, à l’ingénierie des systèmes, au développement piloté par les risques, à l’agilité, à l’industrialisation logicielle et à la gouvernance des agents.

Cependant, réunir plusieurs méthodes ne suffit pas à établir une innovation scientifique.

## 10. Quelle pourrait être notre véritable contribution ?

### A. Le pilotage des agents par les difficultés plutôt que par les fonctionnalités

Dans notre démarche, l’agent ne reçoit pas nécessairement comme mandat de terminer une fonctionnalité visible.

Il peut recevoir comme mandat de faire tomber une difficulté qui conditionne plusieurs fonctionnalités futures.

Par exemple, résoudre la connaissance territoriale peut bénéficier simultanément à Discovery, MiniPlan, MapPlan et aux suggestions personnalisées.

L’originalité éventuelle réside dans la formalisation de cette stratégie comme mécanisme d’allocation du travail entre agents.

### B. L’atelier comme référentiel de convergence humain–IA

Notre atelier n’est pas uniquement une bibliothèque de composants ou un outil de prototypage.

Il doit progressivement devenir un référentiel observable permettant de relier :

Intention humaine → Maquette observable et validée → Extraction des besoins → Réconciliation avec le patrimoine technique → Exécution encadrée des agents → Réception et capitalisation.

Cette combinaison précise mérite d’être étudiée comme un procédé de production à part entière.

### C. La réduction progressive du coût de résolution

Nous cherchons à produire deux types de valeur simultanément.

| Valeur immédiate | Valeur cumulative |
|---|---|
| Une fonctionnalité | Une méthode de livraison |
| Un composant | Un patrimoine réutilisable |
| Un contrat | Une règle de réconciliation |
| Un test | Un mécanisme de vérification |
| Une correction | Une protection contre la répétition de l’erreur |
| Une expérimentation | Une connaissance transférable |

L’objectif n’est donc pas uniquement de terminer MultiPlanner. C’est de rendre la construction des prochaines applications moins difficile grâce aux connaissances acquises.

### D. La stratégie d’asymétrie des ressources

C’est un élément central de la thèse du livre : permettre à une petite organisation disposant de ressources humaines limitées de construire des systèmes complexes en organisant intelligemment les capacités des agents.

L’IA ne serait plus seulement un accélérateur individuel. Elle deviendrait une ressource de production dont l’efficacité dépend de la qualité de l’organisation, de la stratégie, des référentiels et des mécanismes de contrôle.

C’est une hypothèse de recherche pertinente, mais elle nécessite des preuves.

## 11. Attention : utiliser l’IA ne garantit pas une meilleure productivité

Une étude expérimentale publiée en juillet 2025 par des chercheurs de METR fournit un contre-exemple particulièrement instructif.

| Impact des outils IA sur des développeurs expérimentés | Résultat |
|---|---:|
| Développeurs étudiés | 16 |
| Tâches réalisées | 246 |
| Accélération anticipée | -24 % |
| Accélération perçue après l’étude | -20 % |
| Variation du temps réellement mesurée | +19 % |

Variation du temps d’exécution : une valeur positive indique un ralentissement. Étude portant sur des outils et projets spécifiques du premier semestre 2025.

Les développeurs pensaient gagner du temps, alors que l’expérience mesurait un ralentissement moyen de 19 %. [Étude METR](https://arxiv.org/abs/2507.09089).

Cela ne signifie pas que tous les outils IA ralentissent le développement. Mais cela démontre pourquoi notre recherche sur l’organisation du travail est importante.

La productivité perçue n’est pas nécessairement la productivité réelle.

Notre méthode doit précisément être évaluée sur sa capacité à limiter les reprises, les erreurs architecturales, les vérifications inutiles et les développements sans valeur métier.

## 12. Comment démontrer que nous apportons une contribution nouvelle ?

Il faudrait transformer MultiPlanner en véritable terrain d’expérimentation documenté.

| Hypothèse | Expérimentation nécessaire |
|---|---|
| L’étranglement réduit les difficultés | Mesurer les blocages avant et après résolution |
| L’anticipation diminue les reprises | Comparer les chantiers anticipés et non anticipés |
| L’atelier réduit les erreurs des agents | Comparer les livraisons avec et sans référentiel observable |
| Le lissage facilite l’intégration | Mesurer les écarts contractuels et les reprises |
| Les jobs accélèrent la livraison | Comparer extraction manuelle et automatisée |
| La capitalisation réduit les coûts | Mesurer plusieurs formulaires comparables |
| La méthode est transférable | L’appliquer à une autre application |

La comparaison devrait idéalement utiliser des conditions similaires : mêmes exigences, niveau de qualité, outils IA et complexité comparable.

Il faudra également comptabiliser le temps humain consacré à la supervision, le coût des agents, les erreurs, la dette technique et les délais de réception.

Sans cela, nous risquerions de confondre une grande capacité de production de code avec une véritable performance industrielle.

## 13. Verdict sur l’originalité de la stratégie

| Dimension | Conclusion de la recherche |
|---|---|
| Division des problèmes | Principe déjà établi |
| Concentration sur les contraintes | Principe déjà établi |
| Anticipation des risques | Principe déjà établi |
| Séparation et intégration des systèmes | Principe déjà établi |
| Livraison transversale | Pratique déjà établie |
| Capitalisation et réutilisation | Pratique déjà établie |
| Gouvernance des agents IA | Domaine de recherche actif |
| Extraction atelier → contrats → livraison | Contribution opérationnelle potentielle |
| Combinaison complète de la démarche | Originalité à approfondir |
| Supériorité économique de la méthode | Non démontrée |
| Reproductibilité sur plusieurs applications | Non démontrée |

Nous ne présentons donc pas notre stratégie comme une invention entièrement nouvelle. Ce serait historiquement et scientifiquement fragile.

En revanche, nous ne la réduisons pas non plus à une simple application de Scrum.

Nous sommes potentiellement en train de formaliser une synthèse méthodologique adaptée à la production de systèmes complexes par une organisation humain–IA.

C’est à ce niveau que pourrait se situer notre contribution.

## 14. Positionnement proposé pour le livre

Le titre *Au-delà de l’intelligence* prend ici tout son sens.

L’objet de recherche pourrait être formulé ainsi :

> Comment transformer les capacités individuelles de l’intelligence artificielle en une capacité collective, organisée, contrôlée et reproductible de production de systèmes complexes, en réduisant stratégiquement les difficultés qui séparent l’intention humaine de la valeur réelle ?

Notre démarche Divide, Observe and Conquer pourrait constituer le cadre général de cette recherche.

**Divide, Observe and Conquer — Cadre méthodologique candidat**

- **Divide — Diviser** : Décomposer les problèmes et isoler les difficultés.
- **Observe — Observer** : Expérimenter, identifier les angles morts et comprendre les contraintes.
- **Conquer — Reconquérir** : Réduire les difficultés dominantes, réconcilier les capacités et livrer la valeur.
- **Capitaliser** : Transformer chaque expérience en patrimoine méthodologique réutilisable.

Cette formulation permettrait de reconnaître les contributions des méthodes antérieures tout en définissant notre propre objet de recherche.

## 15. Bibliographie prioritaire pour approfondir le livre

| Référence | Sujet à approfondir |
|---|---|
| [Goldratt — Theory of Constraints](https://www.tocinstitute.org/five-focusing-steps.html) | Étranglement et contraintes |
| [Boehm — Spiral Development, SEI, 2000](https://www.sei.cmu.edu/library/spiral-development-experience-principles-and-refinements-spiral-development-workshop-february-9-2000/) | Réduction des risques |
| [Eppinger — Concurrent Engineering, 1991](https://stuff.mit.edu/people/eppinger/pdf/Eppinger_JED_1991.pdf) | Interdépendances et séquencement |
| [Eppinger — Integration of Large-Scale Engineering Systems, 1997](https://stuff.mit.edu/people/eppinger/pdf/Eppinger_ICED1997.pdf) | Décomposition et convergence |
| [Lean Product Development — PMI, 2007](https://www.pmi.org/learning/library/planning-lean-product-development-7312) | Accumulation de connaissance |
| [Set-Based Concurrent Engineering, 2019](https://doi.org/10.1016/j.procir.2019.04.276) | Exploration et convergence |
| [Scrum Guide](https://scrumguides.org/scrum-guide.html) | Empirisme et incréments |
| [GitHub Spec Kit](https://github.github.com/spec-kit/) | Développement agentique structuré |
| [METR — Étude de productivité IA, 2025](https://arxiv.org/abs/2507.09089) | Mesure de la valeur réelle |
| [Software Engineering 3.0, 2026](https://arxiv.org/abs/2612.25996) | Gouvernance de l’ingénierie agentique |

## Conclusion générale

Ce qui ressort de cette recherche, c’est que nous n’avons pas inventé les différentes pièces de la stratégie. Beaucoup ont été étudiées depuis plusieurs décennies.

Mais cela ne retire rien à la possibilité d’une contribution originale dans leur combinaison, leur adaptation et leur mise en œuvre.

Toyota n’a pas inventé toutes les techniques industrielles qu’il utilise. La valeur d’un système de production peut résider dans la manière dont ses mécanismes sont organisés et se renforcent mutuellement.

C’est cette piste que nous retenons pour notre livre.

**MultiPlanner est le premier terrain d’expérimentation. La méthode de production humain–IA pourrait devenir le véritable résultat de la recherche.**

Cette étude reste une première revue comparative de la littérature, et non une revue systématique exhaustive permettant d’établir une priorité scientifique.

Note éditoriale : les quinze sections et la conclusion de l’étude du 19 décembre sont conservées, les graphiques sont transposés en tableaux et schémas textuels, et les références disponibles sont reprises de la recherche initiale. Les références exactes du retour Agile Alliance, de MAP/OAR et de la génération hybride restent à compléter ; aucune nouvelle vérification bibliographique n’est revendiquée. Les résultats documentaires, les interprétations et les hypothèses à éprouver doivent rester distincts.
