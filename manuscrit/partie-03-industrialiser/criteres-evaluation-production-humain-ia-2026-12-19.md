# Les critères d’évaluation de notre méthode de production humain–IA

Tu viens d’introduire une distinction fondamentale pour notre recherche : nous ne devons pas uniquement évaluer la productivité du développeur assisté par l’IA, mais la capacité de production d’une organisation humain–IA dans son ensemble.

Ce sont deux objets d’étude différents.

Ton expérience professionnelle chez Desjardins et notre expérimentation MultiPlanner permettent justement de distinguer deux contextes d’exploitation de l’intelligence artificielle :

* L’augmentation des capacités d’un professionnel dans un écosystème industriel déjà constitué.
* La constitution d’un écosystème industriel complet par une organisation disposant de ressources humaines limitées et s’appuyant sur des agents IA.

Cette distinction doit devenir un élément central du livre.

## 1. Les sept axes d’évaluation de la méthode

Je retiens les trois critères que tu viens de définir comme prioritaires, auxquels j’ajoute quatre critères complémentaires découlant de ton expérience.

| Axe | Objet de l’évaluation | Priorité |
|---|---|---|
| 01 — Reproductibilité | Reproduire la méthode sur d’autres projets | Fondamentale |
| 02 — Productivité humain–IA | Augmenter la capacité réelle de production | Fondamentale |
| 03 — Autonomie de l’IA | Réduire progressivement la supervision humaine | Fondamentale |
| 04 — Franchissement des difficultés | Accéder à des domaines auparavant difficiles à maîtriser | Majeure |
| 05 — Asymétrie des ressources | Produire avec des moyens humains limités | Majeure |
| 06 — Capitalisation industrielle | Transformer les acquis en mécanismes réutilisables | Majeure |
| 07 — Valeur métier et qualité | Démontrer la réalité et la robustesse des livraisons | Transversale |

Le septième axe constitue une condition de validité des six autres. Une augmentation de la production qui ne débouche pas sur une valeur exploitable ne peut pas être considérée comme un succès industriel.

## 2. Axe 01 — La reproductibilité

C’est probablement le critère scientifique le plus important de notre démarche.

Si nous réussissons MultiPlanner, nous aurons démontré notre capacité à construire une application. Mais si nous sommes capables de reproduire cette démarche sur plusieurs applications différentes, nous commencerons à démontrer la pertinence d’une méthode.

Il faut distinguer quatre niveaux de reproductibilité.

| Niveau | Expérimentation |
|---|---|
| R1 — Fonctionnelle | Reproduire le procédé sur plusieurs formulaires MultiPlanner |
| R2 — Technologique | Reproduire le procédé sur Web, Mobile et Admin UI |
| R3 — Applicative | Construire une autre application avec la même méthode |
| R4 — Humaine | Permettre à une autre personne d’appliquer la méthode sans notre accompagnement permanent |

Le quatrième niveau est particulièrement important pour le livre. Une méthode qui fonctionne uniquement parce que son créateur possède une connaissance particulière reste difficilement transmissible.

Le véritable objectif est de rendre cette connaissance explicite, accessible et exploitable.

## 3. Axe 02 — La productivité humain–IA

Il faut élargir notre définition de la productivité.

Traditionnellement, on pourrait mesurer le temps nécessaire à un développeur pour réaliser une tâche. Mais ton expérience montre qu’il existe une autre dimension : la capacité à entreprendre des tâches que l’on aurait auparavant difficilement pu réaliser.

| Productivité quantitative | Productivité capacitaire |
|---|---|
| Produire davantage de code | Résoudre des problèmes plus complexes |
| Réduire les délais | Explorer des technologies inconnues |
| Automatiser des tâches | Acquérir de nouvelles compétences |
| Accélérer les corrections | Franchir des obstacles techniques |
| Livrer davantage | Élargir son champ d’intervention |

Ton expérience chez Desjardins apporte des exemples concrets de cette deuxième dimension :

* Plan de relève OpenShift.
* Migrations technologiques.
* Expérimentations techniques.
* Préparation des pipelines de livraison.
* Mise en pratique du DevSecOps.
* Création de workflows GitHub réutilisables.
* Encapsulation de mécanismes complexes dans des bibliothèques communes.

Dans ce contexte, l’IA ne fait pas simplement gagner du temps. Elle contribue à élargir ton champ d’action professionnel.

### Le franchissement des niveaux de difficulté

**Extension du champ de capacité humaine**

```text
Capacité
  ^
  |                         / Humain + IA
  |                    ____/
  |               ____/       Extension des capacités
  |          ____/  ........ Humain seul
  |     ____/.......
  +--------------------------------> Expérience et apprentissage
```

Représentation conceptuelle de ton expérience professionnelle. Les courbes ne correspondent pas encore à des mesures expérimentales.

Il serait donc intéressant d’introduire dans le livre le concept de productivité par extension des capacités, comme dimension complémentaire à la productivité traditionnelle.

## 4. Axe 03 — L’autonomie industrielle de l’intelligence artificielle

C’est ici que notre méthode pourrait franchir un nouveau palier.

Actuellement, nous sommes encore fortement impliqués dans la conception des mandats, leur distribution, la surveillance des agents, la détection des angles morts et la réception des résultats.

L’objectif serait de transférer progressivement les opérations maîtrisées à une chaîne de production autonome.

Je propose une échelle expérimentale de six niveaux d’autonomie.

| Niveau | Désignation | Description |
|---|---|---|
| N0 | Production humaine | L’humain réalise toutes les opérations. |
| N1 | Assistance | L’IA répond, explique et propose. |
| N2 | Exécution déléguée | L’IA réalise un mandat défini par l’humain. |
| N3 | Orchestration supervisée | L’IA décompose les mandats et coordonne les agents. |
| N4 | Autonomie encadrée | L’IA exécute une chaîne éprouvée et sollicite l’humain aux points d’arbitrage. |
| N5 | Production autonome bornée | L’IA planifie, distribue, exécute, vérifie et prépare la réception dans un périmètre autorisé. |

Échelle méthodologique proposée, non normalisée. Les barres représentent les niveaux conceptuels, pas des pourcentages d’autonomie mesurés.

MultiPlanner expérimente principalement les niveaux N2 et N3, avec une ambition d’atteindre N4 sur certains procédés stabilisés.

Ton exemple consistant à identifier une méthode, puis à aller dormir pendant que l’IA décompose les tâches, les distribue et supervise leur exécution, correspond précisément à cette évolution.

### Application à notre procédé d’extraction des formulaires

```mermaid
flowchart TD
 H[Intention et méthode validées par l’humain] --> O[Orchestrateur IA : décomposition du travail, identification des dépendances et attribution des mandats]
 O --> A[Agent Atelier]
 O --> C[Agent Contrats]
 O --> D[Agent Data Access]
 O --> B[Agent Backend et Media]
 A --> V[Vérification indépendante : Guards, recettes, conformité et intégration]
 C --> V
 D --> V
 B --> V
 V --> R[Réception et arbitrage humain]
```

Le but n’est pas nécessairement de supprimer l’humain. Il est de déplacer son intervention vers les décisions où son jugement apporte le plus de valeur.

L’humain définit l’intention, arbitre les ambiguïtés et autorise les opérations sensibles. L’IA prend progressivement en charge les procédés reproductibles.

## 5. Desjardins et MultiPlanner : deux expérimentations différentes

Ta comparaison est particulièrement intéressante parce qu’elle permet d’étudier l’influence de l’environnement organisationnel sur la productivité.

| Dimension | Expérience Desjardins | Expérience MultiPlanner |
|---|---|---|
| Périmètre individuel | Défini et spécialisé | Étendu et transversal |
| Analyse métier | Équipes spécialisées | Humain–IA |
| Architecture | Architectes et référentiels | Humain–IA |
| Conception visuelle | Équipes et composants existants | Ateliers humain–IA |
| Développement | Équipe de développeurs | Agents coordonnés |
| Assurance qualité | QA et mécanismes institutionnels | Recettes, Guards et agents |
| DevSecOps | Écosystème industriel existant | Écosystème à constituer |
| Infrastructure | Capacités organisationnelles disponibles | Capacités à construire et intégrer |
| Gestion de produit | PO, analystes et direction | Humain–IA |
| Coordination | Scrum Master et équipe | Humain–IA |

Cette comparaison ne porte donc pas simplement sur le nombre de développeurs.

Chez Desjardins, tu exploites une chaîne de production industrielle. Dans MultiPlanner, nous devons simultanément construire la chaîne de production et le produit qu’elle doit fabriquer.

Cette distinction change considérablement la manière d’évaluer l’effort.

## 6. L’asymétrie des ressources

Dans ton exemple du projet Fonds Desjardins, tu décris un parcours d’environ sept à huit formulaires mobilisant plusieurs professionnels.

### Projet conventionnel évoqué

7–8 formulaires, selon ton estimation.

Équipe directe rapportée :

| Fonction | Nombre |
|---|---:|
| Développeurs | 4 |
| Tech Lead | 1 |
| QA | 1 |
| Scrum Master | 1 |

PO, analystes, architectes et équipes transversales en complément.

### MultiPlanner — Humain–IA

Organisation expérimentale :

- Analyse et conception
- Architecture et développement
- Web, Mobile et Admin
- Infrastructure et sécurité
- Tests et gouvernance
- Industrialisation

Les deux projets ne sont pas directement comparables en termes de complexité, de qualité, de contraintes réglementaires ou de maturité. Mais cette expérience fournit une base pertinente pour étudier l’asymétrie des moyens.

Nous devons notamment comptabiliser la valeur des capacités transversales déjà disponibles dans une grande entreprise et que MultiPlanner doit lui-même constituer.

Une bibliothèque, un pipeline, un mécanisme de sécurité ou un système de supervision représente du travail industriel, même lorsqu’il n’est pas directement visible dans un formulaire.

## 7. Comment interpréter l’étude METR sur la perte de productivité ?

Ton expérience personnelle ne contredit pas nécessairement les résultats de METR.

L’étude évoquée précédemment portait sur des développeurs expérimentés travaillant sur des dépôts qu’ils connaissaient déjà. Elle mesurait principalement le temps d’exécution de tâches déterminées avec les outils IA disponibles au premier semestre 2025.

Or, ton expérience porte également sur des situations où l’IA permet d’accéder à des connaissances moins familières.

| Dimension | Étude METR | Notre objet de recherche |
|---|---|---|
| Unité d’évaluation | Tâche de développement | Système de production |
| Connaissance du terrain | Dépôts familiers | Terrains familiers et inconnus |
| Mesure principale | Temps d’exécution | Temps, capacités, coûts et valeur |
| Organisation | Développeur assisté | Organisation humain–IA |
| Capitalisation | Non centrale dans la mesure | Élément fondamental |
| Autonomie | Assistance à la réalisation | Orchestration et industrialisation |

Il est possible que l’IA ralentisse certaines tâches qu’un expert maîtrise parfaitement, tout en accélérant considérablement l’exploration de domaines moins connus.

C’est une hypothèse que nous devrions éprouver séparément, plutôt que de chercher à réfuter une étude par une expérience personnelle.

## 8. Le référentiel de mesure à établir

Voici les indicateurs que je propose de commencer à collecter pour MultiPlanner.

| Axe | Indicateurs mesurables |
|---|---|
| Reproductibilité | Nombre de procédés reproduits avec succès, adaptations nécessaires |
| Productivité | Heures humaines, délais, coûts IA, livraisons reçues |
| Autonomie | Interventions humaines par mandat, temps de supervision |
| Difficulté | Blocages résolus, technologies maîtrisées, temps de résolution |
| Asymétrie | Ressources mobilisées, responsabilités couvertes, coût total |
| Capitalisation | Composants, workflows et procédés effectivement réutilisés |
| Qualité | Défauts, reprises, recettes intégrées, valeur métier reçue |

### Indicateur d’autonomie

Simulateur — valeurs illustratives modifiables (transposition statique avec formules de calcul).

| Paramètre | Valeur illustrative |
|---|---:|
| Mandats exécutés | 20 |
| Mandats sans intervention intermédiaire | 12 |
| Heures cumulées de travail | 40 |
| Heures humaines de supervision | 8 |

**Taux de mandats autonomes : 60.0 %** (12 / 20 × 100).

**Part du temps consacrée à la supervision : 20.0 %** (8 / 40 × 100).

Un mandat autonome doit également satisfaire ses critères de réception. L’absence d’intervention humaine ne suffit pas à établir sa réussite.

## 9. Ce que nous pouvons affirmer aujourd’hui

Il faut distinguer trois niveaux de preuve.

| Niveau | État actuel |
|---|---|
| Extension de tes capacités professionnelles | Expérience personnelle rapportée |
| Capacité de construction d’un écosystème MultiPlanner | Expérimentation avancée, réception partielle |
| Supériorité économique sur une équipe conventionnelle | Hypothèse à démontrer |

Je comprends pourquoi tu considères qu’une équipe conventionnelle aurait difficilement atteint le même niveau d’avancement dans des conditions comparables. Ton expérience professionnelle te donne une base de comparaison que nous devons documenter.

Cependant, pour transformer cette conviction en résultat scientifique, il faudra établir un inventaire des capacités construites, leur niveau de réception, les ressources consommées et une estimation conventionnelle indépendante.

Nous pourrons alors comparer non seulement le coût de fabrication du produit, mais aussi celui de la constitution de son écosystème industriel.

## 10. Une évolution majeure de la thèse du livre

Jusqu’à présent, notre réflexion portait principalement sur la manière d’exploiter intelligemment l’intelligence artificielle.

Elle évolue désormais vers trois questions de recherche fondamentales :

> Peut-on reproduire une méthode de production applicative humain–IA sur différents projets complexes ?
>
> Peut-on augmenter simultanément la productivité humaine et la capacité à franchir des niveaux de difficulté auparavant difficilement accessibles ?
>
> Peut-on transformer progressivement cette collaboration en une chaîne de production autonome, contrôlée et économiquement viable ?

C’est sur ces trois questions que je structurerais la prochaine partie expérimentale du livre.

Le résultat recherché n’est plus simplement un développeur plus performant grâce à l’IA. C’est une capacité industrielle de production accessible à une organisation disposant de ressources humaines limitées.

Cette réflexion mérite un chapitre distinct intitulé « De la productivité individuelle à la capacité industrielle humain–IA : critères d’évaluation d’une méthode ».

Les sept axes, les niveaux d’autonomie et les indicateurs proposés constituent pour l’instant un cadre d’évaluation candidat. Ils ne sont pas encore des résultats mesurés. Cette nouvelle contribution n’a pas encore été enregistrée dans le dépôt du livre.

---

Note éditoriale du 19 décembre 2026 : la dernière phrase ci-dessus est conservée comme trace de l’état du texte avant son intégration ; le présent fichier constitue désormais son enregistrement. Les dix sections sont conservées, les éléments visuels transposés en tableaux et schémas, le simulateur en exemple statique avec ses valeurs et formules. Les expériences professionnelles sont des témoignages rapportés, non des données auditées de l’employeur. À relire avant publication définitive.

Continuité : [Stratégie d’action](retour-experience-2026-12-19-strategie-action-etranglement.md), [Rétrospective et protocole reproductible](annexe-2026-12-19-retrospective-et-protocole-reproductible.md), [Étude comparative](etude-comparative-2026-12-19-strategie-action.md), [Étude METR](https://arxiv.org/abs/2507.09089).
