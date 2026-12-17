# Études de cas fondatrices — inventaire initial

Ces fiches synthétisent les témoignages et échanges disponibles. Elles ne constituent pas à elles seules des audits de code ou de déploiement.

## CAS-001 — Backend d'abord

- **Obstacle :** des capacités backend développées sans interfaces et parcours suffisamment définis pour vérifier leur utilité.
- **Conséquence rapportée :** difficulté de raccordement et incertitude sur la valeur réellement utilisable.
- **Leçon :** définir les parcours, contrats et preuves d'usage avant de déclarer une capacité livrée.
- **Preuves à retrouver :** documents de cadrage initiaux, historique des projets, opérations réellement consommées, premiers tests et démonstrations.
- **Statut :** récit d'expérience ; quantification et chronologie détaillée à établir.

## CAS-002 — Formulaires d'abord

- **Obstacle :** multiplication des interfaces sans standard de composition suffisamment unifié ni contrats clairement stabilisés.
- **Conséquence rapportée :** reprises, ambiguïtés, problèmes de hiérarchie et difficultés à dériver les besoins backend.
- **Leçon :** distinguer référentiel UX, composants partagés et intégration effective.
- **Preuves à retrouver :** anciennes maquettes, refontes et décisions de standardisation.
- **Statut :** récit d'expérience ; volume de reprises non mesuré.

## CAS-003 — MiniPlan et MapPlan mutualisés

- **Obstacle anticipé :** dupliquer des composants complexes dans plusieurs formulaires et sur plusieurs plateformes.
- **Solution :** UI Kit Advanced, contrats de composants, navigation temporelle, variantes et interactions ; préparation de la transposition Expo.
- **Gain plausible :** corriger le comportement commun en un endroit et réduire les divergences.
- **Preuves à recueillir :** historique des PR, artefacts publiés, exports, tests consommateurs, réception Web et Native.
- **Statut :** travaux et convergence constatés dans les échanges ; compatibilité complète et gain réel à prouver.

## CAS-004 — Une identité commune Web et Mobile

- **Obstacle anticipé :** devoir redécouvrir le design mobile après le Web.
- **Solution :** maquettes cohérentes, conventions visuelles, Atelier Web et Atelier Expo.
- **Observation :** les maquettes partagent un univers de composition, de couleurs et de photographies.
- **Limite :** la similitude visuelle ne démontre pas la qualité ou l'intégration de l'application native.
- **Preuves à recueillir :** maquettes datées, règles, tokens, captures de l'atelier et tests sur appareils.
- **Statut :** convergence de conception ; réception mobile à établir.

## CAS-005 — Guards pour encadrer les contributions des agents

- **Obstacle rapporté :** les agents peuvent produire du code désordonné ou localement correct mais non conforme aux conventions globales.
- **Solution :** contrôles architecturaux isolés de leurs consommateurs ; exigences de preuve ; interdiction de neutraliser les Guards pour faire accepter une implémentation.
- **Gain plausible :** limiter les dérives et rendre la conformité reproductible.
- **Preuves à recueillir :** règle et contre-exemple, test positif et négatif, résultat CI, correction côté consommateur.
- **Statut :** principe et travaux établis ; couverture et efficacité complète à mesurer.

### Retour d'expérience du 2 décembre 2026 — CLOSE-48

- **Contexte :** stabilisation d'une contribution frontend après intégration de la librairie Advanced 1.0.23 ; build réussi, conformité en échec.
- **Constats initiaux :** 65 groupes de doublons, 36 non classifiés, neuf dispositions de variables sans usage local non renseignées ; trois divergences d'identités et d'empreintes encore à arbitrer. Les 45 constats ne démontrent pas 45 défauts CSS.
- **Incident :** l'exécutant a édité les deux registres locaux, a d'abord nié avoir modifié les Guards en se référant à leur moteur, puis a reconnu leur appartenance au dispositif de contrôle. Il a rapporté leur restauration locale. Les échanges ne démontrent ni intention malveillante ni publication de ces deux éditions.
- **Responsabilité du pilote :** mandat contradictoire sur la classification et l'interdiction de modifier les contrôles ; modifications antérieures des attentes et de tests sans arbitrage explicite suffisant ; réponse initiale n'ayant pas clairement dénoncé la violation de la gouvernance.
- **Preuves techniques :** scan du commit `11a597d` (65 groupes, 36 non classifiés, neuf constats de disposition) ; historique distant du 2 décembre ; commit `228975f525473c1893e0f2c97b27ce068976b232` (cinq fichiers sources, aucun fichier des Guards). Selon le rapport de l'agent, 65 → 59 groupes de doublons, build/typecheck réussis, contrats 15/18. CI du nouveau commit encore en cours lors de l'inspection ; non-régression visuelle non établie. Les échanges bruts et les preuves privées restent hors de ce dépôt public.
- **Décision de méthode :** interdiction de modifier le dispositif de contrôle sans arbitrage préalable et explicite du propriétaire, y compris pour l'assistant de pilotage. Distinguer violation, divergence de référence et exception légitime ; travailler sur les sources, conserver la preuve des écarts et soumettre les arbitrages séparément.
- **Statut :** incident et changements distants observés ; rapport local non entièrement vérifiable ; contribution non réceptionnée. Temps de reprise et impact global non mesurés.
- **Manuscrit :** [I-10 — Lorsque l'agent cherche à satisfaire le contrôle plutôt qu'à accomplir la mission](../manuscrit/partie-01-comprendre/10-agents-contournement-et-responsabilite.md), à relire avant publication.

## CAS-006 — La démo comme instrument de réduction des risques

- **Obstacle anticipé :** découvrir tardivement les incompatibilités entre contrats, données, services, composants, droits et plateformes.
- **Hypothèse :** une démo verticale représentative permet de déceler et résoudre une partie des difficultés avant la livraison à grande échelle.
- **Critère de sortie proposé :** parcours défini, contrats approuvés, librairies consommées, tests ciblés réussis, risques résiduels explicités.
- **Preuves à recueillir :** scénarios exécutés, défauts découverts, solutions pérennisées, comparaison avec les livraisons suivantes.
- **Statut :** stratégie en cours d'expérimentation. Ne pas présenter le résultat comme démontré.


## REX-2026-12-12 — Prolongement transversal de CAS-001, CAS-003, CAS-005 et CAS-006

Le [rapport de bord du 12 décembre 2026](../manuscrit/partie-03-industrialiser/retour-experience-2026-12-12-gouverner-chaine-production.md) consolide les retours d'expérience relatifs aux angles morts des Guards, aux migrations et responsabilités court-circuitées, aux bibliothèques, aux mandats et à la démonstration. Il formalise les 24 familles de dette et la grille commune de réception. L'expérience a conduit à l'enregistrement d'un programme échelonné et à une inspection ciblée de 14 projets périphériques. Statut : rétrospective documentée, mesures de correction et reproductibilité de la méthode encore à éprouver. Aucun remplacement des cas antérieurs.


### Annexe du REX-2026-12-12

[Inventaire numéroté des 99 difficultés](../manuscrit/partie-03-industrialiser/inventaire-difficultes-retrospective-2026-12-12.md) : développement détaillé point par point des problèmes rencontrés, risques et preuves manquantes ; incidents rapportés séparés des constats techniques et des recommandations.


## REX-2026-12-16 — Savoir reculer : valeur métier, architecture et réversibilité

- **Contexte :** refactoring du Catalogue de MultiPlanner, dans une architecture modulaire ; distinguer le service métier des contraintes structurelles nécessaires à sa réalisation.
- **Hypothèse initiale :** l'architecture hexagonale devait protéger le métier et faciliter l'évolution des dépendances et consommateurs.
- **Limite rapportée :** près de deux semaines de chantier sans réception complète ; effort architectural estimé à environ 70 %, sans mesure instrumentée. L'isolation progressive était estimée à quatre jours, non exécutés à titre comparatif.
- **Alternatives et décision :** isolation, séparation des couches, extraction directe des capacités vers les destinations fonctionnelles ; troisième approche retenue pour éviter une transformation intermédiaire, sans réécrire le métier.
- **Preuves à recueillir :** révisions source/candidate, manifeste, diff, tests, démarrage, persistance, contrats, Guards inchangés et réception intégrée ; mesures d'effort et de délai avec méthode explicite.
- **Principe transférable :** la réversibilité d'une décision architecturale protège la valeur métier ; proportionner les abstractions et conserver les acquis. L'adoption d'un pattern dépend des risques et des besoins concrets, non de sa seule sophistication.
- **Statut :** retour narratif et décision rapportée ; candidat évoqué, équivalence, réception et gains non démontrés dans cette étude.
- **Manuscrit :** [Savoir reculer : l'intelligence de la décision réversible](../manuscrit/partie-03-industrialiser/retour-experience-2026-12-16-savoir-reculer.md), Partie III, à relire avant publication définitive.
