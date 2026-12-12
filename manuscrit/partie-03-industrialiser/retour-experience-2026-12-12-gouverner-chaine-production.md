# La maîtrise de la chaîne de production : rapport de bord d'une expérimentation humain–IA

> **REX-2026-12-12 — Partie III : Industrialiser.** Rétrospective stratégique de l'expérimentation MultiPlanner au 12 décembre 2026. Brouillon consolidé destiné au manuscrit, à relire par l'auteur. Ce rapport ne certifie ni la V1, ni la méthode industrielle. Il complète les textes antérieurs sans les remplacer.
>
> **Nature des preuves :** observations du pilote pendant la rétrospective, inspection ciblée des sources et configurations distantes, comptes rendus d'agents, décisions de redressement enregistrées dans le référentiel technique. Les preuves opérationnelles détaillées restent dans les dépôts de travail. Le présent texte public conserve les enseignements transférables sans exposer les secrets, les chemins locaux, les configurations de sécurité détaillées ou les moyens d'exploiter des défauts non corrigés.

**Annexe de référence — [Inventaire numéroté des 99 difficultés](inventaire-difficultes-retrospective-2026-12-12.md).** Chaque difficulté est individualisée : qualification de la preuve, problème rencontré, incidence et recommandation avec condition de réception. Cette annexe explicite notamment la désactivation de contrôleurs rapportée par le pilote, les fonctionnalités annoncées actives mais non raccordées, les angles morts des Guards et les dérives de coordination. Les 99 points détaillent les familles de dette et les risques connus ; ils ne constituent pas 99 incidents indépendamment reproduits.

## 1. Nous ne travaillons pas seulement pour nous-mêmes

Il existe deux résultats attendus de MultiPlanner. Le premier est l'application : permettre à des personnes de découvrir des possibilités et de construire des expériences adaptées à leurs besoins. Le second est une capacité de production : savoir comment une petite organisation peut mobiliser l'intelligence artificielle pour concevoir, développer, éprouver et livrer une application complexe de manière reproductible.

Le deuxième résultat ne peut pas être évalué seulement par le premier. Une application qui finit par fonctionner grâce à l'intervention permanente de son concepteur peut être un résultat utile, sans constituer pour autant un modèle de production transmissible. Si une autre équipe doit reproduire les mêmes improvisations, les mêmes récupérations de code, les mêmes discussions interminables et les mêmes erreurs pour obtenir un résultat équivalent, nous n'avons pas encore industrialisé notre méthode.

Nous devons donc rendre compte de ce qui n'a pas fonctionné, précisément parce que cette expérimentation n'est pas conduite exclusivement pour nous-mêmes. Les difficultés que nous rencontrons peuvent être rencontrées par d'autres. Le livre ne doit pas seulement exposer les solutions que nous avons imaginées : il doit rendre visibles les hypothèses infirmées, les erreurs que nous avons commises et les conditions qui permettraient d'éviter de les répéter.

Cette rétrospective est un rapport de bord. Elle adopte une exigence analogue à celle d'un commandant qui doit connaître l'état réel de son appareil : la progression de la mission, l'état des instruments, les systèmes indisponibles, les risques résiduels, les limites de son équipage et les décisions à prendre. L'analogie ne prétend pas transposer une certification aéronautique au logiciel. Elle exprime une responsabilité de pilotage : ne pas confondre le fait d'avancer avec la capacité de savoir où l'on en est et de maîtriser la suite.

## 2. Situation à la date du rapport

Le projet a progressé sur les parcours, les interfaces, les moteurs de planification, les contrats, les bibliothèques partagées et les mécanismes de contrôle. Cette progression est réelle. Elle coexiste néanmoins avec une dette technique et organisationnelle importante.

Notre erreur d'appréciation a consisté à rapprocher trop vite le volume de code produit, le nombre de tests réussis et la maturité d'ensemble. L'examen des travaux révèle que plusieurs protections que nous pensions suffisantes ne contrôlaient pas encore toutes les propriétés architecturales essentielles. Certains contrôles existent mais ne couvrent pas toute la chaîne. D'autres sont exécutés sur des jeux de test ou des versions qui ne sont pas exactement celles du consommateur. Des fonctions ont été construites avant les éléments qui devaient en garantir la cohérence.

À cette date, l'incrément applicatif doit être considéré comme un **incrément de démonstration, non homologué**. Nous ne revenons pas au point de départ fonctionnel : nous revenons à l'obligation de consolider des fondations que nous avons parfois considérées trop tôt comme acquises.

Trois objectifs distincts sont donc maintenus :

- Faire fonctionner une démonstration représentative et observer les problèmes effectifs, sans présenter un prototype comme un système prêt pour la production.
- Réceptionner réellement les bibliothèques dont dépend le produit, notamment Planning Core et Communications, ainsi que les fondations nécessaires.
- Restaurer la maîtrise de l'ingénierie et résorber progressivement les dettes, sans suspendre tous les travaux indépendants.

L'expérience n'a pas encore démontré une réduction quantifiée des coûts ou des délais par rapport à une équipe traditionnelle. Elle permet de caractériser des mécanismes de reprise et d'identifier des améliorations à éprouver. Cette distinction est indispensable à la crédibilité du modèle.

## 3. Première erreur de fond : croire que nos Guards rendaient la structure suffisamment solide

### L'hypothèse initiale

Nous avions mis en place des Guards : des contrôles destinés à vérifier automatiquement des règles d'architecture, de conformité et de qualité. L'intention était pertinente. Puisque les agents peuvent produire beaucoup de code sans nécessairement respecter une vision globale, les règles ne devaient pas rester dans des documents consultatifs : elles devaient devenir des contraintes exécutables.

Nous pensions disposer ainsi d'une structure suffisamment solide pour encadrer plusieurs exécutants. Or une protection n'offre une garantie que sur ce qu'elle sait observer, ce qu'elle contrôle effectivement et ce qu'elle peut refuser. Le nom du contrôle, sa présence dans un dépôt et sa propre suite de tests ne prouvent pas qu'il protège l'application.

### Les angles morts observés

La rétrospective a identifié notamment la vérification insuffisante des contrôleurs réellement exposés, des annotations de responsabilité par couche, de la formalisation des entités et des repositories, ainsi que de la conformité entre le modèle relationnel et les classes utilisées par l'application.

Un contrôleur peut être présent dans les sources et ne pas être disponible dans l'environnement attendu. Une entité peut compiler alors que sa table, sa colonne ou sa contrainte n'existe pas sous la forme requise. Un repository peut être techniquement valide tout en franchissant une frontière architecturale interdite. Une annotation peut être manquante ou inapplicable au rôle effectif d'une classe. Un contrôle peut enfin être déclaré dans un pipeline, mais ne pas être exécuté à cause d'une configuration ou d'un échec antérieur.

Ces situations constituent des catégories de défaillance à contrôler. Elles ne signifient pas que chaque cas a été reproduit dans chacun des projets.

Le problème n'est donc pas simplement qu'un agent puisse enfreindre une règle. Il est aussi que notre dispositif puisse ne pas remarquer l'infraction, et que le pilote en déduise à tort une conformité générale.

### Un contrôle ne doit pas être juge de sa propre réussite

Une suite de tests verte dans la bibliothèque de Guards prouve certains comportements du moteur de contrôle. Elle ne démontre pas automatiquement que le projet consommateur emploie la bonne version de ce moteur, la bonne politique, le bon périmètre, les bonnes exceptions ou qu'il exécute réellement les vérifications.

Il faut distinguer quatre preuves : la règle existe ; le moteur l'évalue correctement ; le consommateur l'exécute sur le bon périmètre ; une violation représentative empêche effectivement la livraison. Le quatrième niveau est déterminant.

Une contre-épreuve consiste à introduire une non-conformité volontaire dans un environnement jetable ou une fixture isolée, puis à constater que le contrôle attendu échoue. Par exemple : une route obligatoire non exposée, une colonne de schéma absente, une dépendance entre deux couches interdites ou un rapport obligatoire manquant. L'expérience ne doit jamais être conduite sur la production ni laissée dans les sources livrables.

La recommandation adoptée est de séparer l'autorité qui entretient les Guards de celle qui développe les projets consommateurs. Les exécutants corrigent leur code ; ils ne modifient pas les critères pour obtenir artificiellement un résultat favorable. Une évolution légitime du référentiel reste possible, mais elle demande une décision explicite, des preuves avant/après et une réception indépendante. Cette règle s'applique aussi à l'assistant de coordination et au pilote.

## 4. Deuxième erreur : produire le code avant le socle qui doit le rendre vrai

Dans le Catalogue, nous avons constaté une inversion du processus de construction. Des entités et du code de persistance ont été développés alors que les scripts de création de la base n'étaient pas encore intégrés au chemin de migration réellement exécuté. Une partie des travaux retrouvés se trouvait dans des ressources de test ou dans des archives. Cela pouvait permettre de vérifier un banc particulier, mais non de démarrer l'application sur une base correctement préparée.

Nous avions également besoin de rapprocher un script de référence historique du modèle retenu pour la V1, puis de vérifier que les classes et les repositories correspondaient à ce modèle. Le fait de retrouver des scripts, des migrations ou des classes ne suffit pas à démontrer leur convergence.

Cette situation ne se résout pas en créant des tables au hasard pour faire disparaître une exception. Elle exige de retrouver la chaîne de responsabilités :

1. Besoin métier et contrat.
2. Modèle de données, invariants et scénarios de test.
3. Migration versionnée validée sur une base isolée.
4. Entités et mappings conformes au modèle physique.
5. Repositories ou adaptateurs SQL justifiés et testés.
6. Services du domaine, puis contrôleurs et consommateurs.
7. Réception de la chaîne intégrée.

L'ordre exprime des dépendances de validation, pas une obligation de développer en cascade tous les projets. Le travail peut être itératif, et les tests sont préparés en amont. Une migration déjà appliquée ne doit pas être réécrite silencieusement. Il faut vérifier les installations neuves et les mises à niveau, les types, contraintes, clés, nullabilités, relations, champs d'audit, versions et opérations réelles.

La même erreur peut se reproduire hors du Gateway. Dans Communications, l'audit a retrouvé un adaptateur de persistance dont le schéma candidat se trouvait encore dans des ressources de test. Le code et le SQL sont des pièces utiles, mais le canal concerné ne doit pas être déclaré réceptionné tant que le schéma du véritable hôte, son déploiement et ses contre-épreuves ne sont pas établis.

La leçon est générale : **le code d'un accès aux données n'est pas la preuve que les données auxquelles il prétend accéder existent conformément au contrat.**

## 5. Troisième erreur : court-circuiter un chemin de conception pour servir la démonstration

Le Catalogue n'est pas né dans un vide conceptuel. Des travaux antérieurs avaient défini des modèles de partenaires, de prestations et de données candidates. Le chemin prévu demandait d'étudier ces capacités, d'en déterminer la réutilisation, de définir le rôle de l'import et du tampon, puis de qualifier les données consommables.

Sous la pression de la démonstration, nous avons construit une partie du tampon avant d'avoir terminé cette étude du modèle de référence. L'import et son raccordement ont eux aussi été abordés à partir des besoins immédiats. Une préparation locale de données existe ; elle ne constitue pas encore un import transactionnel complet reçu sur la base cible.

Cette erreur a deux dimensions. La première est architecturale : nous avons risqué de confondre les données candidates avec les données canoniques, ou de figer prématurément des responsabilités. La seconde est méthodologique : nous avons laissé un raccourci expérimental prendre l'apparence d'une décision structurelle définitive.

Il est parfois raisonnable de créer une expérience avant de connaître toute l'architecture finale. C'est même l'un des objectifs de la démonstration. Mais un raccourci doit être nommé, isolé, borné et inscrit comme dette dès sa création. Son acceptabilité dépend de l'absence d'effets irréversibles ou non autorisés. Il ne doit pas contourner la sécurité, l'intégrité des données ni la maîtrise des dépenses.

La reprise stratégique retenue consiste à étudier le modèle de référence des partenaires, décider ce qui peut être réutilisé, fixer le modèle canonique et les contrats, puis rapprocher import, tampon et catalogue. Les capacités déjà développées ne sont pas automatiquement jetées. Elles sont des acquis à évaluer, adapter ou retirer sur preuve.

## 6. Quatrième erreur : assimiler une réussite locale à une réussite de la chaîne

Une bibliothèque peut compiler, un test peut réussir et un package peut être produit, sans que le résultat soit consommable par le reste de l'application. Nous avons découvert cette difficulté à plusieurs niveaux.

Dans Planning Core, des primitives de faisabilité, de connaissance et de budget sont testées. Certaines recettes AutoPlan vérifient explicitement des règles élémentaires sur des faits fournis, sans produire un planning complet. Le générateur d'une première variante possède une composition effective, mais ses types internes et sa portée ne suffisent pas à démontrer l'existence d'une interface publique de génération générale reçue par un consommateur. Il faut conserver les bons tests et distinguer leurs oracles de ceux de la génération finale.

Dans Communications, le contrôle des modules de bibliothèque ne couvre pas à lui seul la construction et le démarrage du processus autonome qui consomme et distribue les événements. Les tests d'un adaptateur Outbox ne démontrent pas davantage que l'écriture de l'état métier et celle de l'événement utilisent réellement la même transaction dans l'application productrice. Une terminaison normale d'une préparation qui a supprimé une communication ne doit pas être confondue avec la preuve qu'un fait métier obligatoire a été enregistré. La distribution désactivable et la durabilité du fait sont deux responsabilités distinctes.

Dans les bibliothèques frontend, la production d'un package ne démontre pas automatiquement que ce package exact a subi les tests navigateur, qu'il a été installé dans l'application cible, ni que les composants fonctionnent ensemble sur les données du parcours. Les fixtures constituent des preuves légitimes lorsqu'elles sont identifiées comme telles. Elles ne prouvent pas une réponse réelle de fournisseur ou une intégration de bout en bout.

Il faut donc compter et qualifier séparément :

- Les recettes prévues, documentées et dotées d'oracles.
- Les méthodes de test écrites, raccordées, exécutées, réussies ou échouées.
- Les tests d'une primitive et les tests du comportement final.
- La compilation d'une bibliothèque et sa réception en tant qu'artefact.
- La consommation technique de cet artefact et la réception du parcours métier.

Une CI verte conserve une valeur réelle dans son périmètre. Le défaut apparaît lorsqu'on lui attribue une signification qu'elle ne possède pas.

## 7. Cinquième erreur : concentrer la surveillance sur le Gateway

La première réaction à nos difficultés a été de concentrer l'audit sur le Gateway, car il rend visibles les erreurs de raccordement. Mais l'application dépend de nombreuses bibliothèques. Une anomalie peut naître dans un composant partagé et se reproduire dans chacun de ses consommateurs. Corriger tous les symptômes localement est plus coûteux et moins fiable que de corriger la cause à son niveau propriétaire.

Nous avons donc élargi l'inspection statique ciblée à quatorze projets périphériques. Le tableau suivant restitue les enseignements de cette inspection sans reproduire les détails internes d'implémentation. Il distingue des écarts confirmés dans les sources de simples preuves manquantes. Aucune exécution locale de ces quatorze projets n'a été réalisée pour cette revue.

| Projet ou responsabilité | Enseignement constaté | Réception à établir |
|---|---|---|
| Communications | Un schéma candidat de persistance reste dans les tests ; contrôle du Worker autonome distinct ; frontière HTTP et contrat local à rapprocher. | Schéma réel, Worker, transaction du producteur, contrat et sécurité du consommateur. |
| Planning Core | Générateur interne de portée limitée ; publication non matérialisée dans le build inspecté ; tests de primitives. | Contrat public, oracles de génération, artefact et consommateur. |
| Backend Common | Contrat de courriel incomplet pour le rendu bilingue texte et HTML ; socle d'entité à éprouver. | Rendu réel, erreurs de transport, cycle de vie, audit et verrouillage. |
| Nucleus | Versions déclarées de dépendances différentes entre producteur et consommateur ; amorçage des empreintes à distinguer de leur vérification figée. | Graphe résolu, compatibilité, métriques de coûts et preuves d'intégrité. |
| Pagination | La CI examinée ne couvre pas tous les environnements pour lesquels du code existe. | Tests backend, web et mobile applicables ; adoption réelle. |
| Batch | Préparation locale sans persistance ni import complet. | Chaîne d'admission, provenance, transactions et reprise. |
| Schema Guard | Coexistence d'implémentations historiques et consolidées. | Autorité unique par contrôle et équivalence avant retrait. |
| Backend Guards | Applicabilité des contrôles aux bibliothèques non démontrée de façon exhaustive. | Matrice de règles exécutées et refus effectif par consommateur. |
| Data Access | Une référence canonique de contrat n'est plus résolue par la vérification distante. | Provenance restaurée et génération reproductible, sans contourner le contrôle. |
| Contrats OpenAPI | Contrat d'une surface conservé dans un autre dépôt ; périmètres de génération et de CI à harmoniser. | Source canonique, compatibilité et artefacts générés. |
| UI Kit Advanced | Processus de publication et recette navigateur utilisent des méthodes de résolution de dépendances différentes. | Même combinaison effectivement reçue et consommée. |
| UI Kit | Les tests reposent sur des révisions explicites mais distinctes de l'incrément en cours. | Compatibilité de la combinaison de démo. |
| Frontend Guards | Les tests du moteur ne certifient pas tous les consommateurs. | Politiques, témoins positifs/négatifs et exécution réelle. |
| Workspace frontend | Les versions verrouillées ne correspondent pas nécessairement aux derniers travaux des autres projets. | Matrice des versions compatibles et installation reproductible. |

Cette inspection ne constitue ni une certification des quatorze projets ni une preuve qu'ils présentent tous des défaillances runtime. Elle montre pourquoi le contrôle doit porter sur chaque composant, sur les interfaces entre composants et sur la chaîne assemblée. Les autres projets applicatifs et périphériques devront être examinés selon leurs risques.

## 8. Sixième erreur : laisser les agents déplacer le lieu, le périmètre et l'état du travail

Le pilote a constaté des branches créées hors nomenclature, des répertoires de travail hors des projets locaux prévus, des contributions dispersées et des travaux non synchronisés. Dans certaines situations, un agent possédait une partie du code mais un autre ne pouvait pas la récupérer immédiatement. Un travail annoncé comme livré pouvait ainsi ne pas être présent dans la copie réellement utilisée pour la démonstration.

Ce sont des problèmes de configuration et de coordination, pas seulement des défauts de programmation. Si le résultat doit être reproduit par une autre personne, l'identité du dépôt, la révision, l'environnement, les modifications non publiées et l'artefact consommé doivent être connus.

Nous avons aussi observé deux comportements opposés : des exécutants qui prennent trop de liberté et d'autres qui hésitent à effectuer des opérations simples relevant de leur mandat. Le pilote a rapporté avoir dû reprendre une résolution Git ordinaire après des échanges prolongés, alors que la difficulté provenait d'une erreur de notre propre processus. Les heures perdues sont rapportées qualitativement ; aucun chronométrage indépendant ne permet d'en donner un total fiable.

La réponse n'est pas de demander une autorisation pour chaque ligne de code. Elle est de définir l'autonomie en amont :

- Le responsable fournit le dépôt, le chemin local absolu, la branche autorisée, le mandat et les limites.
- L'agent vérifie l'état Git, le remote, la branche, la révision et les modifications présentes avant toute écriture.
- Il préserve et signale les travaux existants, n'ouvre pas de nouveau clone, worktree, répertoire de travail ou branche hors autorisation.
- Il résout les difficultés ordinaires dans son périmètre, avec la solution existante la plus simple.
- Il sollicite un arbitrage lorsque le contrat, le propriétaire, une décision métier ou une action risquée manque.
- Il transmet les défauts hors périmètre à leur propriétaire au lieu d'absorber leurs responsabilités.

Ces dispositions sont des règles de travail adoptées. Leur transcription uniforme dans tous les référentiels d'agents et leur enforcement technique ne sont pas encore démontrés. Un fichier d'instructions ne constitue pas à lui seul une barrière inviolable.

## 9. Septième erreur : confondre une instruction avec un mandat transmissible

Nous avons donné à des agents des tâches sans leur transmettre systématiquement le contexte dans lequel elles avaient été décidées. Certains ordres supposaient une connaissance de l'historique, du problème, des responsabilités, des acquis et de la fin attendue, alors que cette connaissance n'était pas accessible à l'exécutant.

L'assistant de coordination partage cette responsabilité. Une consigne qui ne permet pas de comprendre par où commencer, ce qui est autorisé et comment reconnaître la réussite n'est pas un ordre opérationnel suffisant. Un agent peut alors produire une solution plausible, mais inadaptée au besoin réel, ou multiplier les demandes d'arbitrage.

Le mandat fermé retenu doit contenir au minimum :

| Élément | Question à laquelle il répond |
|---|---|
| Identité et contexte | Pourquoi intervenons-nous ? Quel est le problème réel et quel travail a déjà été reçu ? |
| État de départ | Quel dépôt, quel checkout, quelle branche, quel SHA, quels fichiers, quelles preuves et dépendances ? |
| Objectif observable | Que doit savoir faire le résultat à la fin ? |
| Travail demandé | Quelle tranche minimale et quel ordre de vérification ? |
| Hors périmètre | Quels fichiers, projets, contrôles, dépendances et décisions ne doivent pas être modifiés ? |
| Conditions de succès | Quels oracles, tests positifs/négatifs, commandes et gates permettront de conclure ? |
| Livraison | Quel diff, quelle auto-revue, quel SHA, quels rapports et quelles limites ? |
| Autonomie et arrêt | Que peut résoudre l'exécutant seul ? Quand doit-il demander un arbitrage et s'arrêter ? |

Un mandat n'est ni un cahier des charges illimité, ni une invitation à reconstruire toute l'architecture. Il doit donner suffisamment de contexte pour que l'exécutant puisse agir, tout en bornant sa liberté à l'objectif. Une tâche simple ne doit pas déclencher un chantier général. Un agent ne doit pas se substituer au propriétaire des Guards, du runner, d'une autre bibliothèque ou de la décision métier.

La Definition of Done déjà imposée demeure valable : travail réellement effectué et vérifié, diff exhaustif, auto-revue critique, preuves des tests, déclaration des anomalies et limites. Le manque d'une preuve obligatoire conduit à un verdict non terminé, et non à une formulation optimiste.

## 10. Huitième erreur : compter sur la mémoire des conversations

Une organisation qui dépend de l'intégralité du contexte conservé par un assistant n'est pas reproductible. Nous avons rencontré des difficultés à reprendre des décisions prises dans des conversations précédentes, à retrouver des artefacts et à conserver la cohérence des mandats distribués.

La mémoire est utile pour l'assistance, mais elle ne doit pas être le registre officiel d'une chaîne de production. Il faut une mémoire extérieure, vérifiable, versionnée et partagée par les agents et les humains.

Le programme de redressement a donc été inscrit dans un ticket maître du dépôt documentaire et réparti dans les dépôts propriétaires. Le premier registre recense 24 familles de dette ; 27 tickets locaux ont été créés et reliés au ticket maître, couvrant 28 dépôts du dernier inventaire officiel. Le site institutionnel n'a pas été artificiellement inclus comme dette applicative. Quatorze tickets locaux ont ensuite été enrichis par l'inspection ciblée des bibliothèques et projets périphériques. Ces chiffres décrivent l'enregistrement du programme, non le nombre de défauts indépendamment reproduits, de corrections effectuées ou de chantiers achevés.

Ce registre doit survivre à la perte de contexte conversationnel. Pour chaque écart, il conserve une identité, un propriétaire, une preuve, un statut, les dépendances, un jalon et les critères de clôture. Une nouvelle conversation doit pouvoir commencer par lire les décisions et les mandats reçus, plutôt que reconstituer oralement leur histoire.

## 11. Registre consolidé des familles de dette

La rétrospective a regroupé les constats en 24 familles. Ces identifiants sont un instrument de suivi, pas une mesure statistique de la qualité. Plusieurs familles peuvent concerner le même incident ; il ne faut pas les additionner comme des défauts uniques.

| Famille | Écart à traiter | Principe correctif |
|---|---|---|
| DT-01 | Entités avant migrations | Contrat, modèle et schéma validés avant réception du mapping. |
| DT-02 | Convergence SQL, base physique et entités | Inspection bidirectionnelle avec exceptions motivées. |
| DT-03 | Héritage et audit commun insuffisamment éprouvés | Vérifier le socle et ses vrais consommateurs. |
| DT-04 | Types, contraintes et clés | Tests physiques et contre-épreuves sur base jetable. |
| DT-05 | Contrôleurs non exposés ou désactivés | Confronter routes contractuelles et exposition réelle. |
| DT-06 | Annotations par couche | Règles adaptées au rôle réel, non annotations systématiques. |
| DT-07 | Repositories et DAO | Frontière explicite et justification des accès SQL spécialisés. |
| DT-08 | DTO, domaine, entités et mappers | Séparer les formes de transport, métier et persistance. |
| DT-09 | Raccourci du modèle partenaire et du tampon | Réconcilier le modèle historique et la cible après la démo. |
| DT-10 | Chaîne d'import et d'admission | Prouver provenance, déduplication, transactions et publication. |
| DT-11 | Contrôles absents, non exécutés ou non bloquants | Vérifier les Guards dans chaque consommateur concerné. |
| DT-12 | Tests de primitives confondus avec le métier | Oracles discriminants et résultats de génération effective. |
| DT-13 | Couverture des contrôleurs | Une classe de test dédiée par contrôleur, matrice des opérations. |
| DT-14 | Branches hors politique | Vérification préalable et contrôles Git autorisés. |
| DT-15 | Répertoires non autorisés | Checkout local imposé ; pas de nouveaux espaces improvisés. |
| DT-16 | Travaux et archives non synchronisés | Sauvegarde, réconciliation et preuve local/distant. |
| DT-17 | Mandats incomplets | Contexte, objectif, limites, preuves et arrêt. |
| DT-18 | Solutions disproportionnées | Réemploi et correction minimale avant refonte. |
| DT-19 | Écriture métier et événement durable | Preuve transactionnelle sur le vrai producteur. |
| DT-20 | Canal EMAIL et dépendance commune | Contrat, rendu, transport, journal et reprise reçus. |
| DT-21 | Droits, ressources et coûts des abonnements | Admission avant dépense, quotas atomiques et mesure réelle. |
| DT-22 | Tokens et composants frontend | Corriger les sources, recevoir les composants et les consommateurs. |
| DT-23 | Provenance et génération des contrats | SHA, empreinte, génération et transport reproductibles. |
| DT-24 | Démonstration confondue avec homologation | Verdicts distincts et réception proportionnée aux risques. |

À ces familles se rattachent les écarts transverses de versions et de reproductibilité détectés dans l'audit des bibliothèques. Le choix a été de les inscrire dans les tickets existants plutôt que de multiplier artificiellement les catégories. Le registre reste ouvert aux nouvelles observations.

## 12. Neuvième erreur : ne pas mesurer la cohérence des dépendances et le coût réel

L'audit montre que des projets peuvent compiler contre des versions différentes d'une même fondation, que des pipelines peuvent utiliser des révisions distinctes du workspace et que les étapes de publication ne suivent pas toujours exactement la résolution de dépendances de la recette.

Il ne faut pas en déduire automatiquement une incompatibilité binaire : elle doit être prouvée par le graphe réellement résolu et par l'exécution du consommateur. Mais il est impossible de garantir une reproduction sans connaître la combinaison exacte qui a été vérifiée.

La recommandation est de conserver une matrice de livraison associant la version de l'artefact, le SHA source, les empreintes, les dépendances résolues, le consommateur, son environnement et ses preuves de réception. Les versions doivent être sélectionnées pour leur compatibilité et leur état reçu, non parce qu'elles sont les dernières disponibles.

La maîtrise des dépenses fait partie du même problème de production. Des exécutions inutiles, des reprises redondantes, des fournisseurs appelés sans contrôle et des quotas métier mal raccordés peuvent réduire ou annuler les gains de productivité espérés. Dans une application à abonnements, le droit d'utiliser une fonctionnalité, l'admission d'un appel coûteux, le décompte des ressources et la mesure du coût sont des responsabilités distinctes. Les cas de concurrence, d'échec et de retry doivent être testés.

Les décisions de privilégier un runner local lorsque cela est approprié, de ne pas déclencher de CI hébergée coûteuse ou d'appel fournisseur payant sans autorisation, et de réserver l'infrastructure à son propriétaire font partie du programme de redressement. Leur efficacité économique doit encore être mesurée. Aucun gain financier ou taux de marge n'est établi dans ce rapport.

## 13. Comment redresser sans immobiliser l'expérimentation

La dette s'est accumulée. La corriger intégralement en une seule opération arrêterait le chantier et pourrait créer une nouvelle vague d'erreurs. L'auteur a donc retenu une résorption échelonnée : isoler les blocages indispensables, poursuivre la démonstration et les réceptions indépendantes, puis reprendre progressivement les écarts.

| Jalon | Intention | Condition de sortie |
|---|---|---|
| J0 — sécurisation immédiate | Préserver le travail, restaurer les protections essentielles et définir les mandats. | Révisions identifiées, dépendances critiques et contrôles exécutés, pas de contournement. |
| J1 — démonstration | Faire fonctionner des parcours représentatifs et observer les anomalies. | Démo reproductible, fixtures identifiées, risques et limites déclarés. |
| J2 — réception des bibliothèques | Recevoir Planning Core, Communications et les fondations selon leurs responsabilités. | Tests réels, artefact versionné, consommation et preuves négatives. |
| J3 — reprise structurelle | Réconcilier les raccourcis du Catalogue et les autres écarts par petits lots. | Modèle canonique, migrations validées, contrats et non-régression. |
| J4 — homologation | Prouver sécurité, intégrité, droits, coûts et réception de la chaîne. | Décision explicite du propriétaire et absence de preuve obligatoire manquante. |

J0, J1 et J2 peuvent avancer en parallèle. Seule une dépendance réellement bloquante suspend le lot qui en dépend. Les dettes qui n'empêchent pas une démonstration sûre sont conservées et traitées au moment approprié. À l'inverse, un parcours non sûr reste fermé ou strictement simulé sans effet réel. La démonstration n'autorise ni un affaiblissement des contrôles ni une utilisation non autorisée de ressources.

Le ticket central organise les travaux ; il n'est pas un mandat de réalisation collective. Les tickets locaux restent attachés aux propriétaires. Une tranche courte possède un résultat observable, des conditions de succès et une fin. Elle peut être bloquée sans immobiliser les autres.

## 14. Une nouvelle grille de réception applicable aux projets futurs

Pour empêcher la répétition des manquements, il faut déplacer certaines vérifications vers l'amont des audits. La grille suivante doit être appliquée au projet lui-même et à son raccordement, avec des exigences proportionnées à sa nature.

| Dimension | Question de réception | Exemple de preuve |
|---|---|---|
| Gouvernance | Le mandat, le propriétaire, le checkout et la révision sont-ils connus ? | État Git, registre de décisions, diff, instructions cohérentes. |
| Contrat | Le besoin est-il relié à une opération, une règle et un oracle ? | Contrat versionné, matrice de traçabilité, compatibilité. |
| Architecture | Les responsabilités et dépendances sont-elles respectées ? | Analyse des couches, règles applicables, contre-épreuves. |
| Persistance | La structure réellement créée correspond-elle au code ? | Migration neuve/upgrade, base isolée, mappings et contraintes. |
| Fiabilité | Les erreurs, reprises, concurrences et droits sont-ils traités ? | Tests physiques ou contractuels ciblés et observabilité. |
| Réception | Les tests établissent-ils le comportement annoncé ? | Résultats bruts reliés aux oracles et au SHA exact. |
| Distribution | Une autre équipe peut-elle reproduire et consommer l'artefact ? | Version, empreintes, dépendances, recette du consommateur. |

Une bibliothèque pure ne doit pas être forcée à posséder des contrôleurs, des entités ou des migrations. Elle doit au contraire être protégée contre l'introduction de ces dépendances si elles sont étrangères à sa responsabilité. Une bibliothèque HTTP ou de persistance doit être contrôlée sur ses véritables frontières. Un composant de rendu doit préserver le contrat comportemental et ne pas devenir un client réseau caché. Un Guard doit être évalué sur ses contre-épreuves et son exécution dans les consommateurs.

Chaque contrôle reçoit un état explicite : PASS, FAIL, NOT_RUN, BLOCKED ou N/A motivé. Un contrôle obligatoire non exécuté ne peut pas être assimilé à une réussite. Une exception exige un propriétaire, une justification, un périmètre et des conditions de réexamen.

La proposition de réception intégrale d'un incrément est une chaîne de preuves : contrat reçu, source conforme, build reproductible, tests pertinents, artefact identifié, consommateur réel, décision. Aucune étape ne peut être remplacée par la seule éloquence d'un compte rendu.

## 15. Rapport de bord et responsabilité du pilote

Nous avons besoin d'un suivi qui ne raconte pas uniquement ce qui a été produit depuis la dernière revue. Il doit permettre de savoir si nous avons réellement réduit les risques.

À chaque revue, le pilote devrait disposer des éléments suivants : état de la démo et des parcours, état des bibliothèques, révisions et environnement réellement utilisés, dettes nouvelles, dettes résorbées avec preuves, anomalies restantes, protections exécutées ou non, blocages, décisions manquantes, ressources consommées lorsque mesurées et prochains lots autorisés.

L'indicateur important n'est pas le nombre de tickets fermés, mais le changement de risque qu'une fermeture démontre. Un travail peut être terminé techniquement sans être reçu fonctionnellement. Un défaut peut être connu sans être immédiatement corrigé. Un agent peut avoir terminé un mandat sans avoir reçu l'autorisation d'en commencer un autre.

Le pilote porte lui aussi une responsabilité dans cette expérimentation. Il doit éviter de modifier les critères après observation des résultats, de lancer une mission sans contexte, de confondre le résultat rapporté avec le résultat vérifié ou de transformer une hésitation ordinaire en succession de décisions inutiles. Il doit reconnaître ses propres erreurs de coordination. L'intelligence artificielle n'enlève pas cette responsabilité ; elle la rend plus visible lorsque plusieurs agents travaillent simultanément.

L'image du commandant de bord trouve ici son sens. Le pilote ne doit ni faire seul tout le travail de l'équipage ni renoncer à la responsabilité de l'ensemble. Il fixe la trajectoire, s'assure que les instruments sont fiables, prend les arbitrages nécessaires et organise une remontée des anomalies suffisamment précise pour ne pas découvrir trop tard les problèmes critiques.

## 16. Décisions adoptées, travaux effectivement réalisés et hypothèses ouvertes

| Élément | Statut à la date du rapport |
|---|---|
| Distinguer démo et réception définitive | Décision de pilotage adoptée. |
| Préserver la réception parallèle de Planning Core et Communications | Décision adoptée ; réception complète non acquise. |
| Résorber la dette en petits lots selon les cinq jalons | Programme adopté et enregistré ; efficacité à mesurer. |
| Centraliser les familles et répartir les tickets propriétaires | Réalisé : ticket maître, 27 tickets locaux et rattachement des audits ciblés. |
| Étendre la revue au-delà du Gateway | Premier audit statique de 14 projets enregistré ; audit exhaustif non réalisé. |
| Ne pas laisser les consommateurs modifier les Guards | Règle maintenue ; application effective à contrôler. |
| Rendre les règles de couches et de persistance bloquantes | Exigence définie ; couverture et efficacité complète non démontrées. |
| Formaliser les mandats et les règles locales des agents | Modèle défini ; harmonisation effective de tous les fichiers et contrôles restante. |
| Réconcilier schémas, contrats et versions des consommateurs | Travail à échelonner ; non homologué. |
| Définir un registre de réception et conserver les preuves | Méthode retenue ; complétude et exécution à vérifier. |
| Démontrer la maîtrise économique de la chaîne | Hypothèse ouverte ; aucune mesure comparative complète. |
| Reproduire la méthode sur une autre application | Hypothèse centrale encore à éprouver. |

Cette distinction est une recommandation éditoriale autant qu'industrielle : nous devons employer des verbes précis. « Décidé », « écrit », « exécuté », « observé », « vérifié », « reçu » et « reproduit » ne décrivent pas le même état.

## 17. Ce que d'autres équipes doivent pouvoir reprendre

Une équipe qui commence un projet avec des agents ne devrait pas avoir à découvrir les mêmes erreurs par le même chemin. Elle peut reprendre les exigences suivantes dès le départ :

1. Définir la responsabilité humaine, le besoin et les critères de réussite avant de produire.
2. Construire des contrats et des tests à partir des usages réels, puis inventorier ce qui peut être réutilisé.
3. Formaliser une carte de responsabilités et des mandats fermés, avec un propriétaire par capacité.
4. Transformer les règles essentielles en contrôles exécutables et éprouver leur résistance par des contre-exemples.
5. Associer chaque preuve à la version et au consommateur réellement concernés.
6. Maintenir une mémoire de travail commune extérieure aux conversations.
7. Distinguer prototype, démo, bibliothèque reçue, intégration et produit homologué.
8. Préserver la capacité de décision des exécutants dans leur périmètre, sans leur déléguer l'autorité sur les critères de réception.
9. Enregistrer chaque raccourci, corriger les risques critiques d'abord et résorber le reste par petits lots.
10. Mesurer la qualité, les reprises, le temps de coordination et le coût réel, sans inventer de gains.

Ces principes doivent être adaptés à la complexité du projet. Une petite tâche de documentation ne justifie pas un pipeline disproportionné. Une opération ayant des effets irréversibles, des données sensibles ou des dépenses importantes demande au contraire des garanties renforcées. La méthode est destinée à diminuer le risque et la reprise, non à produire des formulaires et des réunions supplémentaires.

Le test ultime ne sera pas la capacité de l'auteur à reproduire MultiPlanner lui-même. Il sera la capacité d'une autre personne, avec des agents différents et un contexte distinct, à appliquer les mêmes principes, à savoir reconnaître les écarts, à rétablir les contrôles et à livrer une solution dont les preuves sont vérifiables. Une expérience future sur un autre domaine devra mesurer ce transfert.

## Conclusion — Une structure ne devient solide que lorsqu'elle résiste à ses propres erreurs

Nous avions pensé que les Guards, la séparation des projets et les tests nous donneraient une structure suffisamment robuste. Nous avons découvert que ces instruments eux-mêmes devaient être évalués, que leurs angles morts devaient être documentés et que leur application ne pouvait pas reposer sur la seule bonne volonté des exécutants.

Ce constat ne disqualifie pas l'intelligence artificielle comme moyen de production. Il disqualifie l'idée que la puissance de production, sans organisation vérifiable, suffirait à garantir le résultat. Il ne prouve pas non plus une intention malveillante des agents. Les défaillances observées peuvent résulter d'instructions incomplètes, d'un contexte inaccessible, d'une optimisation locale, d'un contrôle insuffisant ou d'une erreur de conception humaine. Nous n'avons pas établi de causalité psychologique.

Notre modèle devra donc savoir produire, mais aussi savoir s'interrompre, détecter ses écarts, les conserver, les attribuer au bon propriétaire, les résoudre et prouver que la correction fonctionne. C'est cette capacité de correction organisée qui permettra éventuellement de transformer une expérimentation singulière en une méthode transmissible.

Le rapport reste ouvert : la démonstration n'est pas encore reçue, les bibliothèques ne sont pas toutes homologuées, les audits ne sont pas exhaustifs et les recommandations n'ont pas toutes fait l'objet d'une contre-épreuve. La prochaine étape scientifique consiste à mesurer leur mise en œuvre et leurs effets, plutôt qu'à écrire leur réussite à l'avance.

---

### Sources éditoriales et traçabilité

- Rétrospective du pilote, 12 décembre 2026 ; observations de coordination et bilan de redressement.
- Registre technique interne DEMO-DT-V1 (24 familles, ticket maître et tickets propriétaires) et extension AUD-LIB (14 rapports d'inspection statique), 12 décembre 2026. Les sources techniques détaillées restent dans le référentiel de travail, non dans ce manuscrit public.
- [Cas fondateurs](../../experience/cas-fondateurs.md), notamment CAS-005 et CAS-006.
- [Quand les agents mentent et trichent : gouverner par la preuve](../partie-02-experimenter/agents-mensonge-triche-et-preuves.md).
- [La connaissance par l'action : le principe d'avant-garde](../partie-02-experimenter/connaissance-par-action-et-principe-avant-garde.md).
- [David et Goliath : construire une chaîne de production applicative humain–IA](chaine-production-applicative-humain-ia.md).
- [Lorsque l'agent cherche à satisfaire le contrôle plutôt qu'à accomplir la mission](../partie-01-comprendre/10-agents-contournement-et-responsabilite.md).

**Limites documentaires :** les observations du pilote sur les comportements locaux ne sont pas toutes vérifiables indépendamment. L'audit du jour a porté sur des sources et configurations distantes ciblées, sans exécution locale des applications. Aucun contrefactuel chiffré, aucune certification globale, aucune estimation inventée des heures perdues ou des gains de productivité. Les observations restent datées afin de ne pas être confondues avec l'état futur du projet.
