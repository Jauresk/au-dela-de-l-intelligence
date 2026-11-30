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

## CAS-006 — La démo comme instrument de réduction des risques

- **Obstacle anticipé :** découvrir tardivement les incompatibilités entre contrats, données, services, composants, droits et plateformes.
- **Hypothèse :** une démo verticale représentative permet de déceler et résoudre une partie des difficultés avant la livraison à grande échelle.
- **Critère de sortie proposé :** parcours défini, contrats approuvés, librairies consommées, tests ciblés réussis, risques résiduels explicités.
- **Preuves à recueillir :** scénarios exécutés, défauts découverts, solutions pérennisées, comparaison avec les livraisons suivantes.
- **Statut :** stratégie en cours d'expérimentation. Ne pas présenter le résultat comme démontré.
