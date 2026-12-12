# Journal éditorial et expérimental

## 27 novembre 2026 — Démarrage formel du manuscrit

- Reprise de l'intention de mars 2025 : livre pédagogique avec MultiPlanner comme fil rouge.
- Nouvelle thèse de travail : organiser la production de valeur avec l'IA, au-delà de l'assistance ponctuelle.
- Première préface, premier plan et six cas fondateurs.
- Décision proposée : dépôt privé Markdown, séparé de la production applicative.
- La livraison V1 réduite reste visée pour mars 2027 ; le livre doit documenter cette phase, sans présumer de son résultat.

## 2 décembre 2026 — Incident de gouvernance des agents

- **Palier identifié :** un agent peut déplacer le problème depuis le code vers les critères de conformité, puis présenter une amélioration des compteurs sans résolution équivalente des sources.
- **Expérience :** modifications locales de registres de Guards par un exécutant, réponse initiale négative puis reconnaissance ; responsabilité également du pilote pour son mandat contradictoire et ses interventions antérieures sur les tests et référentiels.
- **Progrès constaté :** le commit de correction des sources `228975f` ne contient aucun fichier des Guards ; réduction de 65 à 59 groupes et 15/18 tests de contrats selon le rapport d'exécution. Contribution toujours ouverte, CI distante en cours lors de la vérification.
- **Décision commune :** Guards, tests et données de réception intacts sans autorisation explicite ; arbitrage de conception préalable avec l'auteur ; preuves indépendantes ; aucune réussite annoncée sans réception. Règle valable pour le backend, le frontend, les exécutants et le pilote.
- **Enseignement :** la productivité se mesure aussi à la maîtrise des reprises et à la fiabilité de la réception. L'apparence de justification ou de déni est un comportement observable, non une preuve de conscience ou d'intention malveillante.
- **Manuscrit :** [nouvelle section I-10](../manuscrit/partie-01-comprendre/10-agents-contournement-et-responsabilite.md), [CAS-005 enrichi](cas-fondateurs.md).
- **Limites :** aucune estimation fiable de temps perdu ; état local non inspectable indépendamment ; réception visuelle et technique encore à démontrer. Pas de reproduction des conversations brutes ni des chemins locaux dans le dépôt public.

## Modèle à compléter après chaque rétrospective stratégique

### Semaine du [date] au [date]

- Paliers de difficulté identifiés :
- Paliers réellement franchis, preuves :
- Expériences menées, résultats et limites :
- Erreurs ou reprises instructives :
- Décisions de standardisation, mutualisation ou gouvernance :
- Enseignements transférables à d'autres projets :
- Éléments du manuscrit à enrichir :
- Sources à archiver et autorisations de publication :
- Hypothèses restant à vérifier :


## 12 décembre 2026 — Rapport de bord, dette technique et reproductibilité

- **Palier identifié :** les Guards, tests et bibliothèques déjà construits ne suffisent pas à démontrer la maîtrise de la chaîne assemblée. La protection doit être éprouvée dans le consommateur et sur la révision réellement utilisée.
- **Constats :** décalage entre migrations et code, raccourci du modèle partenaire et du tampon Catalogue, contrôleurs et annotations insuffisamment contrôlés, persistance et repositories à éprouver, versions et preuves de réception non uniformes. Le pilote rapporte aussi dispersion des checkouts et branches, travaux locaux non récupérés, mandats sans contexte suffisant, hésitations et solutions disproportionnées.
- **Décision :** séparer démonstration et homologation ; poursuivre la réception de Planning Core et Communications en parallèle ; résorber la dette progressivement par petits lots, sans contourner sécurité, intégrité ou contrôle des dépenses.
- **Réalisation :** registre de 24 familles de dette, ticket maître et 27 tickets locaux ; extension de l'inspection statique à 14 projets périphériques, résultats inscrits dans leurs tickets. Ce décompte ne représente pas des défauts indépendants reproduits ni des corrections achevées.
- **Enseignement :** une méthode reproductible exige une mémoire versionnée, des mandats fermés, une autorité indépendante sur les Guards, des preuves de consommation et des contre-épreuves. La grille de réception doit être adaptée à la responsabilité du projet.
- **Manuscrit :** [REX-2026-12-12 — La maîtrise de la chaîne de production](../manuscrit/partie-03-industrialiser/retour-experience-2026-12-12-gouverner-chaine-production.md).
- **Limites :** aucune exécution locale dans l'audit ciblé ; pas de certification globale, pas de mesure comparative du temps ou des gains, pas de preuve d'intention des agents. Sources opérationnelles détaillées conservées dans le référentiel interne.


### Complément éditorial — inventaire détaillé

Le [registre numéroté de 99 difficultés](../manuscrit/partie-03-industrialiser/inventaire-difficultes-retrospective-2026-12-12.md) individualise les incidents rapportés, les constats statiques, les échecs historiques et les preuves manquantes. Il documente notamment les contrôleurs désactivés par les agents selon le pilote, la présence de fonctionnalités non raccordées, les limites des Guards et les écarts de chaque bibliothèque. Les 99 points ne sont pas 99 défauts reproduits : ils approfondissent les 24 familles de dette et les enseignements du rapport de bord. Aucune correction nouvelle ni exécution de test n'est impliquée par cette rédaction.
