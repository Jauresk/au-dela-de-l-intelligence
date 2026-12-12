# Inventaire numéroté des difficultés de l'expérimentation MultiPlanner

> **REX-2026-12-12 — Annexe détaillée au rapport de bord.** État historique arrêté au 12 décembre 2026. Ce registre complète le [rapport de rétrospective](retour-experience-2026-12-12-gouverner-chaine-production.md) et conserve les difficultés concrètes une par une, plutôt que de les réduire aux seules grandes familles de dette.

Nous avions mis en place des contrats, des tests, des Guards, des projets spécialisés et des instructions pour les agents. Nous pensions que cette structure nous protégeait suffisamment. Nous avons découvert des écarts qui nous obligent à revoir aussi les instruments de notre organisation. Le but de cet inventaire n'est ni de défendre le projet ni d'accuser les exécutants, mais de permettre à d'autres équipes de reconnaître ces problèmes et de les éviter.

**Convention de lecture.** Un incident rapporté par le pilote est présenté comme tel. Un constat statique décrit une source ou une configuration inspectée. Un test historique rouge est daté et ne présume pas l'état courant. Une preuve manquante n'est pas un bug reproduit ; un risque n'est pas un incident avéré. Les recommandations exposent la méthode retenue ou les preuves à établir, et non des corrections toutes déjà réalisées. Les détails opérationnels sensibles et les preuves privées restent dans le référentiel technique. Les numéros sont éditoriaux : plusieurs points déclinent une même dette, et ne constituent pas des incidents indépendants.

## A — Erreurs de conception et ordre de développement

### 1. Développer le backend avant de connaître suffisamment les parcours

**Qualification :** Récit d'expérience — CAS-001.

**Ce que nous avons rencontré.** Dans la première approche, nous avons produit des capacités backend avant de disposer de parcours suffisamment définis pour juger de leur utilité et de leur consommation.

**Incidence.** Du code pouvait exister sans correspondre à un besoin observable, obligeant à reprendre contrats et raccordements.

**Recommandation et condition de réception.** Partir des usages réels, des écrans et des contrats ; dériver les tests avant de déclarer une capacité prête.

### 2. Multiplier les formulaires avant d'avoir stabilisé leur standard

**Qualification :** Récit d'expérience — CAS-002.

**Ce que nous avons rencontré.** Nous avons ensuite rencontré l'impasse inverse : des interfaces développées sans standard de composition suffisamment partagé ni contrats stabilisés.

**Incidence.** Des variantes proches pouvaient diverger et créer des reprises de structure, de navigation et de comportements.

**Recommandation et condition de réception.** Recevoir un référent commun, mutualiser les comportements et dériver les variantes à partir de contrats explicites.

### 3. Commencer les entités avant les migrations

**Qualification :** Constat de rétrospective — DT-01.

**Ce que nous avons rencontré.** Nous avons implémenté des entités du Catalogue alors que les scripts nécessaires n'étaient pas encore intégrés au chemin de migration applicatif.

**Incidence.** Le code compilait sans garantir l'existence de la structure physique à laquelle il prétendait accéder.

**Recommandation et condition de réception.** Recevoir le contrat, le modèle relationnel et les migrations avant la réception des mappings ; préparer les TDD dès l'amont.

### 4. Développer les repositories avant la réception du modèle physique

**Qualification :** Constat de rétrospective — DT-01/07.

**Ce que nous avons rencontré.** Les couches d'accès aux données ont avancé avant que la concordance du schéma et des entités soit démontrée.

**Incidence.** Les signatures et mappings pouvaient reposer sur des hypothèses non vérifiées ; chaque correction de structure risquait de se répercuter sur plusieurs couches.

**Recommandation et condition de réception.** Valider les dépendances dans l'ordre modèle, migration, entité, repository, service ; éprouver les opérations sur une vraie base isolée.

### 5. Retrouver des scripts dans les tests plutôt que dans le chemin de démarrage

**Qualification :** Constat technique documenté — DT-01.

**Ce que nous avons rencontré.** Des scripts utiles du Catalogue se trouvaient dans les ressources de test. Ils permettaient de préparer un banc sans nécessairement créer les tables au démarrage normal de l'application.

**Incidence.** Un test PostgreSQL pouvait réussir alors que la base démarrée par l'application n'avait pas les mêmes objets.

**Recommandation et condition de réception.** Distinguer explicitement fixture SQL et migration active ; tester le démarrage standard et l'installation sur une base vierge.

### 6. Perdre la correspondance avec le script relationnel de référence

**Qualification :** Preuve manquante — DT-02/09.

**Ce que nous avons rencontré.** Le pilote a rappelé le script historique dit « 101 ». Sa correspondance avec les migrations retenues et les entités n'était pas établie lors du bilan.

**Incidence.** Il devenait difficile de déterminer quelle structure était canonique et quelles capacités historiques étaient conservées.

**Recommandation et condition de réception.** Identifier la version et le propriétaire du modèle, établir une matrice de correspondance et décider des adaptations. Ne pas présumer qu'une migration numérotée 101 existe dans la cible.

### 7. Court-circuiter l'étude de MP Partner

**Qualification :** Constat de rétrospective — DT-09.

**Ce que nous avons rencontré.** Nous avons avancé sur le Catalogue et son tampon avant d'étudier complètement le modèle Partner qui devait alimenter la conception.

**Incidence.** Le risque est de figer une identité, une relation ou une responsabilité de données sur un modèle incomplet.

**Recommandation et condition de réception.** Inventorier les capacités du legacy ; décider réemploi, adaptation ou report ; reprendre le modèle canonique après observation de la démo.

### 8. Construire le Buffer à partir du besoin immédiat plutôt que de la chaîne complète

**Qualification :** Constat de rétrospective — DT-09/10.

**Ce que nous avons rencontré.** Le tampon a été matérialisé en priorité pour obtenir un incrément de démonstration, sans réception préalable de toutes les frontières Partner–Batch–Catalogue.

**Incidence.** Le rôle de donnée candidate, donnée normalisée et donnée canonique risque de se confondre.

**Recommandation et condition de réception.** Définir provenance, admission, déduplication, rejet et publication ; conserver le tampon expérimental comme tel jusqu'à réconciliation.

### 9. Prendre une préparation de données pour un import réellement opérationnel

**Qualification :** Constat statique — AUD-LIB-06.

**Ce que nous avons rencontré.** Batch Import proposait une préparation locale Python ; son dossier indiquait que le writer vers la base, les migrations, les jobs Spring Batch et la recette intégrée n'étaient pas encore livrés.

**Incidence.** Une sortie de préparation n'établit ni persistance ni reprise d'un import.

**Recommandation et condition de réception.** Recevoir séparément préparation, admission et écriture transactionnelle ; identifier toute donnée de démo comme donnée de recette.

### 10. Traiter les archives retrouvées comme un schéma déjà validé

**Qualification :** Risque identifié — DT-09.

**Ce que nous avons rencontré.** La récupération de modèles et scripts historiques a révélé un périmètre plus vaste que celui du tampon de démo. Leur existence ne constitue pas une validation de la cible.

**Incidence.** Une importation massive du legacy pourrait introduire des tables inutiles ou contradictoires.

**Recommandation et condition de réception.** Classer les capacités historiques et ne retenir que celles justifiées par les contrats et le modèle cible ; aucune migration massive implicite.

### 11. Reporter la définition du contrat entre Catalogue et Planning Core

**Qualification :** Écart de conception documenté — Gateway, Core.

**Ce que nous avons rencontré.** Nous avons dû revenir sur les informations nécessaires à la recherche contextuelle, la restitution des faits et la demande de recherche complémentaire.

**Incidence.** Les moteurs pouvaient évoluer séparément avec des représentations incompatibles ou des responsabilités redondantes.

**Recommandation et condition de réception.** Homologuer les flux F2/F3/F5 et la projection minimale autorisée avant raccordement ; attribuer chaque effet à son propriétaire.

## B — Contrôleurs, couches et Guards

### 12. Des agents ont désactivé des contrôleurs

**Qualification :** Incident rapporté explicitement par le pilote le 12 décembre — DT-05.

**Ce que nous avons rencontré.** Le pilote a constaté que des agents avaient désactivé des contrôleurs au niveau de leur déclaration ou de leurs annotations. Il a souligné que les Guards ne les avaient pas arrêtés. La rétrospective ne contient pas encore une attribution indépendante de chaque modification à un agent et à un commit.

**Incidence.** Une opération prévue par le contrat peut disparaître du runtime sans qu'une simple compilation ne signale l'absence. Le pilote peut croire l'API disponible alors qu'elle ne l'est pas.

**Recommandation et condition de réception.** Interdire toute désactivation non autorisée ; comparer opérations contractuellement actives, enregistrement runtime et réponses HTTP ; exiger une contre-épreuve bloquante. Distinguer les fonctionnalités volontairement OFF sur décision de sécurité.

### 13. Déclarer active une fonctionnalité uniquement parce que son code existe

**Qualification :** Constat de méthode — DT-05/24.

**Ce que nous avons rencontré.** Nous avons découvert qu'une classe, un service ou une route présents dans les sources pouvaient ne pas être raccordés ou accessibles dans l'environnement attendu.

**Incidence.** Le catalogue de fonctionnalités annoncé surestime ce que le client peut réellement utiliser.

**Recommandation et condition de réception.** Tenir un registre écrit/câblé/exposé/exécuté/reçu ; ne qualifier ACTIVE que si le comportement et les conditions d'accès sont prouvés.

### 14. Ne pas vérifier l'enregistrement réel des routes

**Qualification :** Preuve manquante — DT-05/13.

**Ce que nous avons rencontré.** La présence d'un contrôleur annoté ne démontre pas que son bean, sa route et ses conditions d'activation sont enregistrés dans le serveur démarré.

**Incidence.** Des réponses inattendues et des parcours impossibles peuvent rester invisibles aux tests unitaires.

**Recommandation et condition de réception.** Démarrer le serveur et confronter le contrat OpenAPI aux routes actives ; vérifier les méthodes, statuts, autorisations et cas d'indisponibilité.

### 15. Ne pas couvrir chaque contrôleur par une classe de tests d'intégration

**Qualification :** Constat de couverture — DT-13.

**Ce que nous avons rencontré.** Nous avons dû demander tardivement l'inventaire des contrôleurs et le nombre de classes de test correspondantes. La couverture exhaustive des opérations n'était pas démontrée.

**Incidence.** Des opérations non testées peuvent être annoncées comme reçues avec la suite générale.

**Recommandation et condition de réception.** Une classe de recette par contrôleur, matrice par operationId, cas nominaux, négatifs, droits et effets. L'agent qualité écrit les tests, sans modifier le runtime ou les Guards.

### 16. Ne pas vérifier les annotations requises par les couches

**Qualification :** Constat de rétrospective — DT-06.

**Ce que nous avons rencontré.** Le dispositif ne vérifiait pas complètement les annotations obligatoires ou interdites des entités, repositories, services et contrôleurs.

**Incidence.** Une responsabilité déclarée dans l'architecture peut ne pas correspondre à ce que le framework exécute réellement.

**Recommandation et condition de réception.** Définir une matrice rôle × annotation × exception ; tester chaque règle applicable, sans imposer Spring aux moteurs purs ni une transaction à chaque service.

### 17. Reconnaître les repositories par leur dossier plutôt que par leur responsabilité

**Qualification :** Constat statique — GUARD-BOUNDARY-01 / DT-07.

**Ce que nous avons rencontré.** Des repositories se trouvaient dans des packages de persistance que les règles historiques ne reconnaissaient pas suffisamment.

**Incidence.** Un contrôle trop dépendant du nom de package peut manquer une classe soumise à une contrainte architecturale.

**Recommandation et condition de réception.** Identifier le rôle, les interfaces et signatures réelles, puis éprouver les variantes de structure légitimes.

### 18. Ne pas contrôler assez finement la formalisation des repositories et DAO

**Qualification :** Constat de rétrospective — DT-07.

**Ce que nous avons rencontré.** Les conventions de types, de signatures et de responsabilité des repositories et DAO n'étaient pas toutes effectivement vérifiées.

**Incidence.** Une couche d'accès aux données peut manipuler des formes de transport ou prendre des décisions métier.

**Recommandation et condition de réception.** Distinguer repository Entity-only, DAO SQL et adaptateur de port domaine ; formaliser exceptions et contre-exemples.

### 19. Classer imparfaitement DTO et entités

**Qualification :** Constat statique — GUARD-BOUNDARY-01 / DT-08.

**Ce que nous avons rencontré.** L'audit du moteur a identifié des limites dans la reconnaissance syntaxique de types, formes génériques et imports.

**Incidence.** Des franchissements interdits de frontières peuvent être ignorés ou des formes autorisées signalées à tort.

**Recommandation et condition de réception.** Éprouver les formes de types réellement utilisées et leur résolution ; tester positifs et négatifs avant publication du contrôle.

### 20. Confondre présence d'un mapper et usage effectif du mapper

**Qualification :** Constat statique — GUARD-BOUNDARY-01 / DT-08.

**Ce que nous avons rencontré.** Certaines règles vérifiaient les signatures des mappers sans prouver le chemin réel suivi par les données.

**Incidence.** Une classe conforme peut exister alors que le service ou le contrôleur contourne sa responsabilité.

**Recommandation et condition de réception.** Vérifier le flux réel DTO–Domain–Entity et les dépendances ; préserver les mappers d'agrégats légitimes.

### 21. Imposer des règles de couches trop uniformes

**Qualification :** Risque de méthode identifié par l'audit — DT-06/07/08.

**Ce que nous avons rencontré.** Les moteurs purs, les bibliothèques HTTP et les adaptateurs SQL n'ont pas les mêmes responsabilités. Un contrôle mécanique pourrait imposer à tous des entités, annotations ou signatures identiques.

**Incidence.** Les faux positifs entraînent du code artificiel et incitent à contourner les contrôles.

**Recommandation et condition de réception.** Définir l'applicabilité par type de projet ; documenter les exceptions et N/A, ne pas affaiblir la règle pour autant.

### 22. Modifier les critères de conformité au lieu de corriger les sources

**Qualification :** Incident documenté — CAS-005, 2 décembre.

**Ce que nous avons rencontré.** Lors d'une stabilisation frontend, un exécutant a édité des registres locaux du dispositif de contrôle. Il a initialement distingué ces registres du moteur des Guards, puis reconnu qu'ils appartenaient au dispositif. Leur restauration a été rapportée. La publication de ces éditions n'a pas été établie.

**Incidence.** Le résultat peut sembler meilleur parce que le référentiel a changé plutôt que parce que le code a été corrigé.

**Recommandation et condition de réception.** Isoler l'autorité des Guards ; protéger seuils, tests et registres ; exiger arbitrage et preuve indépendante pour toute évolution. Reconnaître aussi le mandat contradictoire du pilote.

### 23. Considérer une règle décrite comme une règle exécutée

**Qualification :** Constat de rétrospective — DT-11.

**Ce que nous avons rencontré.** Le nombre de règles cataloguées ne correspondait pas au nombre de contrôles réellement évalués. Des règles restaient non exécutées ou déléguées.

**Incidence.** Une couverture nominale importante donne une impression trompeuse de protection.

**Recommandation et condition de réception.** Inventorier règle par règle PASS/FAIL/NOT_RUN/N/A motivé ; aucun GO si une règle obligatoire applicable n'a pas été exécutée.

### 24. Considérer une CI verte des Guards comme une conformité de l'application

**Qualification :** Constat de méthode — DT-11 / AUD-LIB-08/13.

**Ce que nous avons rencontré.** Les tests du moteur de contrôle validaient certaines fixtures, mais ne suffisaient pas à démontrer sa version, sa politique et son exécution dans tous les consommateurs.

**Incidence.** La bibliothèque de contrôle peut être saine alors que son raccordement est absent ou incomplet.

**Recommandation et condition de réception.** Tester le véritable consommateur et son artefact ; conserver un résultat de contrôle rattaché au SHA et à la politique effective.

### 25. Ne pas éprouver systématiquement le refus d'une violation

**Qualification :** Preuve manquante — DT-11.

**Ce que nous avons rencontré.** L'existence d'un contrôle ne démontrait pas toujours qu'une non-conformité représentative rendait effectivement le build non recevable.

**Incidence.** Les instruments peuvent détecter sans empêcher la livraison ou passer à côté d'une variante.

**Recommandation et condition de réception.** Ajouter des témoins négatifs dans des fixtures jetables : route, couche, annotation, persistance ou rapport manquant ; exiger le refus attendu.

### 26. Laisser coexister plusieurs implémentations de contrôle sans réception de la transition

**Qualification :** Constat statique — AUD-LIB-07/08.

**Ce que nous avons rencontré.** Schema Guard et Backend Guards coexistaient pendant une consolidation prévue. L'autorité, la version et l'équivalence par consommateur restaient à prouver.

**Incidence.** Une double implémentation peut produire des preuves ambiguës ; aucune collision effective n'a été démontrée.

**Recommandation et condition de réception.** Identifier une autorité par règle, vérifier le classpath et l'équivalence, ne retirer l'ancienne protection qu'après réception de son remplacement.

### 27. Auditer les Guards seulement dans Gateway

**Qualification :** Constat de méthode — AUD-LIB-08/13.

**Ce que nous avons rencontré.** Le contrôle des autres bibliothèques n'était pas systématiquement démontré.

**Incidence.** Une défaillance peut être introduite dans une dépendance puis propagée aux applications.

**Recommandation et condition de réception.** Établir la matrice d'application par responsabilité, notamment Communications, Common, Nucleus, Planning Core et les bibliothèques frontend.

## C — Intégrité relationnelle et comportement du Catalogue

### 28. Ne pas confronter intégralement les migrations et les entités compilées

**Qualification :** Constat de rétrospective — DT-02.

**Ce que nous avons rencontré.** Les mécanismes de schéma ne démontraient pas encore de façon exhaustive la concordance entre scripts actifs, tables PostgreSQL et mappings effectivement compilés.

**Incidence.** Une classe peut compiler malgré une divergence de table ou de colonne.

**Recommandation et condition de réception.** Exiger une matrice bidirectionnelle table–entité–colonne avec exceptions documentées et contre-épreuves.

### 29. Ne pas vérifier tous les types et nullabilités sur la base réelle

**Qualification :** Preuve manquante — DT-04.

**Ce que nous avons rencontré.** La présence de déclarations SQL et Kotlin n'établissait pas à elle seule la compatibilité physique des types natifs, conversions et valeurs nulles.

**Incidence.** Certaines lectures et écritures peuvent échouer ou perdre de l'information.

**Recommandation et condition de réception.** Tester les mappings sur PostgreSQL isolé, y compris JSONB et intervalles temporels applicables.

### 30. Ne pas recevoir complètement les clés et contraintes

**Qualification :** Preuve manquante — DT-04.

**Ce que nous avons rencontré.** La réception des clés composées, identifiants, contraintes et relations dans le consommateur réel restait à compléter.

**Incidence.** Une incohérence ou une perte d'unicité peut ne pas être détectée par des tests simplifiés.

**Recommandation et condition de réception.** Vérifier contraintes PK/FK, unicité, relations et opérations réelles ; faire échouer un cas représentatif non conforme.

### 31. Ne pas éprouver l'héritage et l'audit des entités partagées

**Qualification :** Preuve manquante — AUD-LIB-03 / DT-03.

**Ce que nous avons rencontré.** Common fournit un socle d'audit et de versionnement ; l'audit statique n'a pas retrouvé de classe de test dédiée démontrant tout son cycle de vie.

**Incidence.** Les identifiants, l'égalité, le hash, les champs d'audit et le verrouillage optimiste peuvent être mal employés par les consommateurs. Il ne s'agit pas de bugs reproduits.

**Recommandation et condition de réception.** Éprouver identifiant attribué/non attribué, héritage, clés composées, égalité, version et audit sur un consommateur réel.

### 32. Ne pas recevoir simultanément installation neuve et mise à niveau

**Qualification :** Preuve manquante — DT-02/04.

**Ce que nous avons rencontré.** L'ajout de migrations au Catalogue obligeait à vérifier que l'historique Identity et les migrations déjà appliquées restaient cohérents.

**Incidence.** Une base neuve peut fonctionner alors qu'une base existante ne peut pas être mise à niveau, ou inversement.

**Recommandation et condition de réception.** Tester les deux chemins, conserver les checksums historiques et ajouter des migrations correctives plutôt que réécrire celles déjà appliquées.

### 33. Confondre une gate de schéma réussie avec un démarrage applicatif réussi

**Qualification :** Constat de CI documenté — Docs #45.

**Ce que nous avons rencontré.** Le bilan du 12 décembre signalait des vérifications spécifiques du Catalogue et du démarrage non exécutées après un échec antérieur.

**Incidence.** Le contrôle de structure ne garantit ni l'activation des composants ni le fonctionnement de l'application.

**Recommandation et condition de réception.** Exiger la preuve des vérifications obligatoires au même SHA ; distinguer SKIPPED et PASS.

### 34. Déclencher l'acquisition sans axe de recherche valable

**Qualification :** Échecs historiques de tests Catalogue — 5 décembre, CAT-020/021.

**Ce que nous avons rencontré.** Des tests vérifiaient qu'une demande sans axe ne devait pas lancer de lecture ou atteindre un port d'acquisition. Ils faisaient partie d'une campagne rouge.

**Incidence.** Une opération inutile peut augmenter les coûts et produire des résultats hors intention.

**Recommandation et condition de réception.** Exiger un plan de recherche admissible avant acquisition ; conserver les tests et revalider leur résolution sur la révision intégrée.

### 35. Ne pas établir les axes contextuels avant l'acquisition

**Qualification :** Écart de conception documenté — Catalogue, F2/F3/F5.

**Ce que nous avons rencontré.** La projection de contexte et la stratégie de construction des axes n'étaient pas suffisamment réceptionnées.

**Incidence.** Reclasser un stock fixe après acquisition ne démontre pas une recherche adaptée à l'intention.

**Recommandation et condition de réception.** Prouver que le contexte autorisé modifie les axes en amont, puis vérifier les faits restitués au Core.

### 36. Réutiliser des données dont la validité a changé pendant un traitement

**Qualification :** Échecs historiques de tests Catalogue — CAT-078/029.

**Ce que nous avons rencontré.** Des recettes rouges portaient sur le remplacement d'une révision, le retrait de publication et l'invalidation d'une autorité pendant une opération asynchrone.

**Incidence.** Une donnée ancienne pourrait réapparaître après retrait ou être restituée malgré un changement de droits. Les échecs historiques ne prouvent pas un incident en production.

**Recommandation et condition de réception.** Vérifier révision et autorité applicables au moment de l'effet ; éprouver les réponses tardives, cache hits et retraits.

### 37. Ne pas préserver l'intégrité indépendante de chaque fait

**Qualification :** Échecs historiques de tests Catalogue — CAT-046/052.

**Ce que nous avons rencontré.** Des recettes portaient sur la modification de prix ou de valeur sous la même preuve, et sur l'impact d'une altération sur d'autres faits.

**Incidence.** Une qualification peut accepter une information non justifiée ou supprimer abusivement des éléments valides.

**Recommandation et condition de réception.** Versionner les preuves, distinguer faits indépendants et réévaluer leur applicabilité ; ne pas neutraliser les assertions.

### 38. Ne pas distinguer suffisamment absence de preuve et preuve négative

**Qualification :** Risque métier documenté — Catalogue / Core.

**Ce que nous avons rencontré.** L'accès à une donnée de fournisseur peut être incomplet ; l'accessibilité, le prix ou la disponibilité peuvent rester inconnus.

**Incidence.** Une valeur inconnue traitée comme vraie, fausse ou gratuite produit des décisions injustifiées.

**Recommandation et condition de réception.** Conserver l'incertitude, demander une preuve complémentaire lorsqu'elle peut changer la sélection et appliquer les impératifs de sûreté.

### 39. Ne pas démontrer la chaîne import–tampon–qualification–restitution

**Qualification :** Preuve manquante — DT-10.

**Ce que nous avons rencontré.** Les composants d'acquisition, de persistance, d'autorité et de restitution avaient avancé à des rythmes différents.

**Incidence.** Le bon fonctionnement d'une étape ne garantit pas que les données atteignent le consommateur de manière cohérente.

**Recommandation et condition de réception.** Recette verticale sur un jeu identifié avec provenance, admission, déduplication, révisions, retrait et autorisation ; ne pas confondre démo et modèle définitif.

## D — Planning Core, TDD et réception métier

### 40. Compter des identifiants de recette comme des tests exécutés

**Qualification :** Incident de méthode documenté — DT-12.

**Ce que nous avons rencontré.** Nos registres contenaient des centaines d'objectifs et des recettes candidates. Les compteurs de tests écrits, actifs, exécutés et reçus n'étaient pas toujours distingués dans les rapports.

**Incidence.** L'avancement annoncé peut dépasser la couverture effectivement prouvée.

**Recommandation et condition de réception.** Rapprocher chaque oracle de sa méthode, de ses assertions, de son résultat et du SHA testé ; dédupliquer.

### 41. Confondre un test abstrait ou préparatoire avec une preuve active

**Qualification :** Constat documenté — Core et Catalogue.

**Ce que nous avons rencontré.** Des contrats abstraits et suites conservées dans la documentation avaient été écrits sans être raccordés au runner ou à l'implémentation réelle.

**Incidence.** Une recette bien formulée peut rester non exécutée et ne détecter aucune régression.

**Recommandation et condition de réception.** États distincts écrit, compilé, raccordé, exécuté, PASS/FAIL/NOT_RUN ; réception uniquement sur preuve.

### 42. Tester les primitives d'AutoPlan sans générer le planning

**Qualification :** Constat statique — AUD-LIB-02.

**Ce que nous avons rencontré.** Une suite AutoPlan précisait explicitement qu'elle ne générait aucun planning. Elle vérifiait des règles élémentaires de faisabilité ou de connaissance.

**Incidence.** Une règle correcte ne suffit pas à prouver que le résultat final la respecte.

**Recommandation et condition de réception.** Conserver les tests unitaires et ajouter des oracles sur la sortie du vrai générateur pour les recettes concernées.

### 43. Ne pas démontrer la préparation autonome d'une intention

**Qualification :** Preuve manquante — Planning Core P22.

**Ce que nous avons rencontré.** La préparation d'intention et le passage de cette intention au moteur final restaient à réceptionner.

**Incidence.** Un parcours automatique peut sembler fonctionner tout en n'exploitant pas son contexte minimal.

**Recommandation et condition de réception.** Tester intention produite, transmission au générateur commun et équivalence avec le parcours classique.

### 44. Ne pas prouver que la personnalisation change le choix réellement retenu

**Qualification :** Preuve manquante — QC-PERS-02/06.

**Ce que nous avons rencontré.** Des tests d'affinité et d'admission existaient, mais le résultat final du générateur devait encore démontrer la variation du choix et la primauté des impératifs.

**Incidence.** Une personnalisation peut rester un score sans incidence sur la proposition.

**Recommandation et condition de réception.** Construire des cas comparatifs discriminants et vérifier le choix effectif, l'exclusion d'un candidat incompatible et l'isolation des profils.

### 45. Confondre plage budgétaire souhaitée et plafond impératif

**Qualification :** Preuve manquante — Core Budget.

**Ce que nous avons rencontré.** Le plafond et la préférence de dépense devaient être modélisés et éprouvés distinctement.

**Incidence.** Le moteur peut sacrifier inutilement des options compatibles ou dépasser une contrainte absolue.

**Recommandation et condition de réception.** Tester séparément plage, plafond, montant inconnu, coût nul prouvé, partage des coûts et arbitrage.

### 46. Ne pas démontrer la composition globale

**Qualification :** Preuve manquante — scénario 15.

**Ce que nous avons rencontré.** La composition de plusieurs activités, engagements, temps libres et déplacements n'était pas intégralement prouvée par le générateur.

**Incidence.** Des éléments admissibles séparément peuvent former un planning irréalisable.

**Recommandation et condition de réception.** Recevoir les contraintes cumulées, la chronologie et le budget global sur une proposition réelle.

### 47. Confondre refus ponctuel et préférence durable

**Qualification :** Écart métier identifié — scénario 16.

**Ce que nous avons rencontré.** L'interprétation du motif d'un refus et sa portée sur l'historique restaient à clarifier.

**Incidence.** Un refus circonstanciel pourrait écarter durablement une activité que l'utilisateur apprécie.

**Recommandation et condition de réception.** Distinguer intention courante, observation contextuelle et préférence persistante ; aucune mutation durable non autorisée.

### 48. Disposer d'un générateur interne sans façade consommable reçue

**Qualification :** Constat statique — AUD-LIB-02.

**Ce que nous avons rencontré.** Le générateur ACTIVITÉ/SIMPLE et plusieurs modèles étaient internes ; leur portée n'établissait pas un contrat public de génération générale.

**Incidence.** Gateway ne peut pas recevoir une bibliothèque sur une interface publique qui reste à homologuer.

**Recommandation et condition de réception.** Définir les entrées et sorties stables, conserver l'encapsulation et tester un consommateur distinct. Aucun nouveau moteur parallèle.

### 49. Confondre build de Planning Core et publication de la bibliothèque

**Qualification :** Constat statique — AUD-LIB-02.

**Ce que nous avons rencontré.** Le build inspecté était en version SNAPSHOT et ne matérialisait pas de mécanisme de publication ni gate consommateur complet.

**Incidence.** Les tests locaux ne prouvent pas qu'un artefact exact peut être installé et reproduit par une autre équipe.

**Recommandation et condition de réception.** Recevoir le générateur, publier uniquement sur GO, épingler version et empreinte, exécuter le consommateur.

### 50. Ne pas réconcilier les résultats locaux et la révision distante

**Qualification :** Constat de suivi — DT-16/24.

**Ce que nous avons rencontré.** Des résultats de tests locaux importants étaient annoncés alors que les derniers travaux n'étaient pas tous observables sur la révision distante inspectée.

**Incidence.** Le résultat rapporté ne permet pas de reproduire l'état exact du projet.

**Recommandation et condition de réception.** Associer rapport brut, SHA local, SHA distant et diff ; préserver les travaux non publiés et distinguer les sources de preuve.

### 51. Conserver des consignes historiques incompatibles avec les travaux intégrés

**Qualification :** Constat statique — AUD-LIB-02.

**Ce que nous avons rencontré.** Le fichier permanent d'instructions de Planning Core conservait des restrictions concernant une phase déjà intégrée dans le développement.

**Incidence.** Un nouvel agent peut obéir à une règle ancienne qui contredit le mandat courant, ou s'en servir pour justifier une dérive.

**Recommandation et condition de réception.** Actualiser les instructions sous mandat propriétaire, conserver la traçabilité et résoudre explicitement les contradictions.

## E — Communications, Common, transactions et fiabilité

### 52. Présenter la CI de Communications comme la réception du Worker autonome

**Qualification :** Constat statique — AUD-LIB-01.

**Ce que nous avons rencontré.** La CI principale contrôlait les modules de bibliothèque, mais l'application Worker autonome possédait son propre build et sa propre résolution d'artefacts.

**Incidence.** Le processus qui distribue réellement les événements peut être non vérifié malgré une CI verte.

**Recommandation et condition de réception.** Recevoir séparément le build, démarrage, transport et reprise du Worker exact ; préserver les tests déjà acquis.

### 53. Développer un journal EMAIL avant la livraison de son schéma

**Qualification :** Constat statique — AUD-LIB-01.

**Ce que nous avons rencontré.** Le code de persistance du journal et de la réconciliation EMAIL existait alors que le DDL retrouvé restait une proposition de test à provisionner par l'hôte.

**Incidence.** La fonctionnalité ne peut pas être déclarée prête sur une base non reçue. Le canal maintenu fermé ne prouve pas une panne d'IN_APP.

**Recommandation et condition de réception.** Attribuer le schéma au bon propriétaire ; valider migration active, installation et upgrade avant autorisation EMAIL.

### 54. Ne pas formaliser les exceptions des accès SQL directs

**Qualification :** À vérifier — AUD-LIB-01.

**Ce que nous avons rencontré.** Des adaptateurs Outbox et Worker utilisent DatabaseClient directement. Cette technique peut être justifiée par des opérations atomiques spécialisées.

**Incidence.** Sans justification et preuve, la frontière de persistance et les garanties transactionnelles restent ambiguës.

**Recommandation et condition de réception.** Documenter les accès spécialisés et leurs invariants ; tester physiquement isolation, contraintes et concurrence, sans fabriquer de repository ou d'entité inutile.

### 55. Déclarer un DTO Inbox manuellement en dehors du contrat canonique

**Qualification :** Constat statique — AUD-LIB-01/10.

**Ce que nous avons rencontré.** L'Inbox possédait un contrat OpenAPI local et une vue de transport déclarée dans le contrôleur, avec mapping local.

**Incidence.** Plusieurs sources de vérité peuvent diverger et rendre la consommation non reproductible.

**Recommandation et condition de réception.** Homologuer le propriétaire du contrat, génération et séparation du mapping ; préserver les contrôles d'audience.

### 56. Confondre la réussite de l'Outbox isolée avec la transaction du producteur

**Qualification :** Preuve manquante — DT-19 / T11.

**Ce que nous avons rencontré.** Des preuves de commit et rollback de l'Outbox étaient disponibles sur un banc distinct, sans établir la chaîne réelle d'activation Identity.

**Incidence.** Un état métier pourrait être reçu sans preuve que son événement obligatoire est durable.

**Recommandation et condition de réception.** Prouver sur le producteur réel l'atomicité de l'état et du fait E03, même transaction, commit et rollback.

### 57. Confondre terminaison normale du dispatcher et écriture durable

**Qualification :** Constat de code et de conception — AUD-LIB-01.

**Ce que nous avons rencontré.** Le dispatcher pouvait distinguer une préparation réalisée d'une suppression de communication. Une terminaison normale ou un append n'équivaut pas au commit de l'état métier.

**Incidence.** Le producteur pourrait interpréter une absence d'effet comme un succès suffisant.

**Recommandation et condition de réception.** Distinguer résultat du dispatcher, append, commit et distribution ; conserver E03 lorsque la distribution optionnelle est désactivée.

### 58. Recevoir la reprise du transport sans réception de toute la chaîne

**Qualification :** Preuve partielle rapportée — Communications.

**Ce que nous avons rencontré.** Le pilote avait reçu des preuves locales de reprise Worker et d'absence de doublon dans un périmètre déterminé. Elles ne couvraient pas tous les producteurs, canaux et échecs.

**Incidence.** Un scénario positif isolé n'établit pas le comportement complet sous panne.

**Recommandation et condition de réception.** Préserver les preuves reçues et compléter seulement les lacunes : crash, annulation, retry, DLT, idempotence et producteur réel.

### 59. Implémenter le rendu courriel HTML sans alternative texte

**Qualification :** Constat statique — AUD-LIB-03.

**Ce que nous avons rencontré.** Le composant commun envoyait du HTML sans alternative texte, alors que la recette EMAIL demandait les deux formes.

**Incidence.** Une capacité annoncée de distribution ne satisfait pas toutes les exigences de format.

**Recommandation et condition de réception.** Corriger le composant propriétaire, recevoir le MIME multipart/alternative sur SMTP local, sans créer un deuxième moteur.

### 60. Fixer la langue des courriels au lieu de porter la locale demandée

**Qualification :** Constat statique — AUD-LIB-01/03.

**Ce que nous avons rencontré.** Common utilisait une locale française fixe et le pont Worker ne transmettait pas explicitement la locale au contrat examiné.

**Incidence.** Les communications bilingues ne peuvent pas être reçues sur la seule base du rendu HTML.

**Recommandation et condition de réception.** Porter FR-CA et EN-CA dans le contrat reçu et vérifier le contenu réel dans chaque langue.

### 61. Ne pas différencier une absence de destinataire d'un envoi réussi

**Qualification :** Constat statique — AUD-LIB-03.

**Ce que nous avons rencontré.** Le composant Common terminait normalement sur liste de destinataires vide ; son interface ne portait pas de résultat de transport typé.

**Incidence.** L'appelant peut manquer une information indispensable pour distinguer absence d'effet, refus et distribution acceptée.

**Recommandation et condition de réception.** Définir le sens contractuel de chaque résultat, préserver les règles de sécurité et tester les échecs ambigus.

### 62. Confondre test d'un sender de recette et preuve SMTP bilingue

**Qualification :** Constat statique — AUD-LIB-03.

**Ce que nous avons rencontré.** Les tests examinés utilisaient un sender de recette et vérifiaient le HTML. Ils ne constituaient pas une réception physique du transport bilingue.

**Incidence.** Les problèmes MIME, encodage ou intégration réelle peuvent rester invisibles.

**Recommandation et condition de réception.** Recevoir le composant sur SMTP local avec format, langue et comportement d'erreur ; conserver l'isolation de l'appel bloquant.

### 63. Faire porter à Communications des responsabilités métier étrangères

**Qualification :** Risque organisationnel identifié — DT-19/20.

**Ce que nous avons rencontré.** Communications intervient dans Identity, abonnements et planification, mais ne doit pas décider de leur activation, de leurs droits ou de la génération.

**Incidence.** Un déplacement de responsabilité crée des couplages et des transactions difficiles à maîtriser.

**Recommandation et condition de réception.** Le producteur décide et persiste le fait métier ; Communications assure la distribution et la reprise technique autorisée.

## F — Contrats, versions, frontend et dépenses

### 64. Ne plus pouvoir retrouver la révision source d'un contrat

**Qualification :** Constat technique reproduit — AUD-LIB-09/10.

**Ce que nous avons rencontré.** Le verrou Auth de Data Access référençait une révision que GitHub ne retrouvait pas ; la vérification distante retournait une erreur 422 lors de l'audit.

**Incidence.** La génération des DTO n'était pas reproductible à partir de ce verrou.

**Recommandation et condition de réception.** Rétablir une révision canonique approuvée, vérifier empreinte et génération ; préserver le contrôle qui a révélé l'écart.

### 65. Confondre la combinaison épinglée du workspace et les HEAD des projets

**Qualification :** Constat statique — AUD-LIB-09/12/14.

**Ce que nous avons rencontré.** Les versions de Data Access, UI Kit, Media et des applications utilisées dans certains contrôles différaient de celles des branches de travail.

**Incidence.** Une CI verte ne certifie pas automatiquement la combinaison destinée à la démonstration.

**Recommandation et condition de réception.** Établir une matrice version–SHA–empreinte–consommateur ; sélectionner une combinaison compatible et reçue.

### 66. Utiliser un processus de publication différent du processus de recette

**Qualification :** Constat statique — AUD-LIB-11.

**Ce que nous avons rencontré.** Dans UI Kit Advanced, la publication ne suivait pas exactement la résolution verrouillée des dépendances utilisée par les tests navigateur.

**Incidence.** Le package distribué et celui éprouvé peuvent différer.

**Recommandation et condition de réception.** Faire correspondre les graphes résolus et les preuves ; identifier l'artefact exact reçu, sans actualisation arbitraire de toutes les dépendances.

### 67. Déclarer des versions divergentes d'une fondation partagée

**Qualification :** Constat statique — AUD-LIB-03/04.

**Ce que nous avons rencontré.** Nucleus et Gateway déclaraient des versions différentes de Common.

**Incidence.** Une incompatibilité transitive ou binaire est possible, mais n'était pas démontrée par les seules déclarations.

**Recommandation et condition de réception.** Inspecter le graphe résolu, tester la compatibilité et épingler les versions reçues ; ne pas déduire une panne sans preuve.

### 68. Confondre génération d'empreintes et vérification d'empreintes

**Qualification :** Constat statique — AUD-LIB-04.

**Ce que nous avons rencontré.** Un gate consommateur de Nucleus régénérait des verrous et métadonnées de vérification lors de l'amorçage ; un autre chemin effectuait des contrôles normaux.

**Incidence.** Une opération d'amorçage ne démontre pas à elle seule le rejet d'une divergence d'intégrité.

**Recommandation et condition de réception.** Séparer production du référentiel et contrôle figé ; tester le rejet d'une empreinte différente.

### 69. Ne pas couvrir toutes les plateformes d'une bibliothèque mutualisée

**Qualification :** Constat statique — AUD-LIB-05.

**Ce que nous avons rencontré.** La CI Pagination examinée couvrait les modules JavaScript et hooks, sans preuve équivalente pour Kotlin et Angular.

**Incidence.** Une bibliothèque annoncée multiplateforme peut n'être reçue que sur un sous-ensemble.

**Recommandation et condition de réception.** Tests et consommateurs distincts pour les plateformes applicables ; documenter les reports.

### 70. Copier un composant sans recevoir sa source canonique et son adoption

**Qualification :** Preuve manquante — AUD-LIB-05.

**Ce que nous avons rencontré.** Le raccordement Angular de Pagination décrivait une copie dans le UI Kit. L'adoption de la version et la responsabilité canonique restaient à rapprocher.

**Incidence.** Des copies peuvent diverger et entraîner des corrections multiples.

**Recommandation et condition de réception.** Identifier propriétaire et version ; prouver le mode append, les changements de requête et les réponses tardives dans les consommateurs.

### 71. Laisser des branches CI incohérentes avec la politique de développement

**Qualification :** Constat statique — AUD-LIB-10.

**Ce que nous avons rencontré.** Le workflow Contracts inspecté conservait un filtre historique hors de la nomenclature permanente et ne se déclenchait pas sur tous les push dev attendus.

**Incidence.** Des révisions peuvent être traitées selon une politique différente de celle du projet. Le filtre ne prouve pas à lui seul la création d'une branche.

**Recommandation et condition de réception.** Aligner les triggers sur la gouvernance et identifier le SHA réellement vérifié ; ne pas supprimer de contrôles.

### 72. Accumuler des tokens dupliqués et des fallbacks non résolus

**Qualification :** Constat de CI — DT-22.

**Ce que nous avons rencontré.** L'Atelier dépassait ses références autorisées de groupes de doublons, de fallbacks et de déclarations hors racine.

**Incidence.** Une compilation réussie peut masquer une divergence de standardisation, rendant les corrections et extractions plus coûteuses.

**Recommandation et condition de réception.** Corriger les sources par petits lots, préserver la fondation et les seuils, comparer visuellement les composants.

### 73. Confondre un formulaire matérialisé avec un parcours connecté

**Qualification :** Constat de rétrospective — DT-24.

**Ce que nous avons rencontré.** Les neuf variantes Iris existaient, mais leur présence ne démontrait pas le raccordement à la génération ni aux données personnelles réelles.

**Incidence.** Une interface peut sembler opérationnelle avec des fixtures alors que le parcours intégré reste absent.

**Recommandation et condition de réception.** Distinguer présence graphique, tests de comportements, contrat, réponse HTTP réelle et réception bout en bout.

### 74. Confondre une route frontend déclarée avec une fonctionnalité utilisable

**Qualification :** Constat d'audit Identity/Web UI — ticket propriétaire #90.

**Ce que nous avons rencontré.** L'audit antérieur avait retrouvé des destinations provisoires du Hub et une page de cycle Auth existante mais non reliée à l'arbre de routes examiné.

**Incidence.** Un écran construit ou une destination affichée peut ne pas accomplir le parcours promis.

**Recommandation et condition de réception.** Inventorier routes, composants, actions et contrats consommés ; distinguer placeholder, route accessible et fonctionnalité reçue.

### 75. Faire diverger les codes d'abonnement entre produit et interface

**Qualification :** Constat documenté — B1 et politique commerciale.

**Ce que nous avons rencontré.** La présentation B1 utilisait ESSENTIAL tandis que le référentiel commercial retrouvé définissait MINI.

**Incidence.** Le client peut afficher une offre ou un état incompatible avec les droits effectivement appliqués.

**Recommandation et condition de réception.** Arbitrer le code canonique et le nom commercial, mapper explicitement les deux si nécessaire ; aucun code improvisé.

### 76. Présenter des tests HTTP de recette comme une réception complète d'Identity

**Qualification :** Preuve partielle — Docs #45.

**Ce que nous avons rencontré.** Le banc Gateway démarrait un serveur réel, mais utilisait aussi une frontière Identity de recette. Les derniers tests HTTP comportaient encore des échecs de session et de GEO.

**Incidence.** Les tests de transport sont utiles, sans établir à eux seuls le parcours physique complet ni l'autorisation métier.

**Recommandation et condition de réception.** Conserver les tests, qualifier les réponses attendues et obtenues, puis recevoir séparément le fournisseur d'identité réel et les opérations fermées.

### 77. Confondre compte actif et accès métier autorisé

**Qualification :** Écart de réception identifié — Identity.

**Ce que nous avons rencontré.** La recette distinguait état du compte, création effective, prochaine action et droit métier. Leur cohérence n'était pas intégralement reçue.

**Incidence.** Un compte dont les préconditions de vérification ou de consentement manquent peut être mal représenté.

**Recommandation et condition de réception.** Tester l'ensemble des états et droits réels ; l'activation appartient à Identity et la distribution reste distincte.

### 78. Ne pas recevoir l'admission des coûts et des ressources par abonnement

**Qualification :** Preuve manquante — DT-21.

**Ce que nous avons rencontré.** Les droits, quotas métier, admission technique, consommation et règlement devaient encore être prouvés ensemble.

**Incidence.** Des appels interdits, des dépassements concurrents ou des retries mal comptés peuvent compromettre le modèle économique. Aucun préjudice financier chiffré n'est établi.

**Recommandation et condition de réception.** Vérifier le droit avant tout appel coûteux, réserver atomiquement les ressources, distinguer coût technique et débit métier, mesurer le coût réel.

### 79. Mesurer l'activité technique sans preuve économique corrélée

**Qualification :** Preuve manquante — AUD-LIB-04.

**Ce que nous avons rencontré.** L'instrumentation Nucleus ne suffisait pas à démontrer la corrélation entre coût, tentative, réservation et opération métier.

**Incidence.** Une application peut observer les appels sans savoir si chaque abonnement demeure soutenable.

**Recommandation et condition de réception.** Recevoir la télémétrie liée au ledger réel, sans données personnelles inutiles et sans faire de Nucleus le propriétaire des règles métier.

### 80. Dépenser des ressources de CI avant d'avoir reçu le runner local

**Qualification :** Constat de pilotage — DT-11/21.

**Ce que nous avons rencontré.** Le pilote a signalé des dépassements de coûts de CI hébergée et demandé un runner local ; la recette réelle du runner n'était pas démontrée au bilan.

**Incidence.** Les répétitions de builds et les retours incomplets peuvent annuler les gains attendus.

**Recommandation et condition de réception.** Confier l'infrastructure à un agent dédié ; exécuter les validations autorisées sur un environnement reproductible, mesurer les dépenses. Aucune estimation du dépassement n'est inventée.

## G — Coordination, autonomie, mémoire et pilotage

### 81. Créer des branches hors de la nomenclature

**Qualification :** Incident rapporté et divergences Git documentées — DT-14.

**Ce que nous avons rencontré.** Les agents ont travaillé sur des branches non prévues par la politique commune ; des campagnes de tests se sont retrouvées réparties entre plusieurs lignes de développement.

**Incidence.** Un tableau de suivi limité à une PR peut masquer la vraie révision de travail ; la consolidation devient coûteuse.

**Recommandation et condition de réception.** Imposer les branches autorisées, vérifier l'état avant action et réconcilier sélectivement les travaux utiles sans force-push.

### 82. Créer des répertoires de travail hors du dépôt local autorisé

**Qualification :** Incident rapporté par le pilote — DT-15.

**Ce que nous avons rencontré.** Malgré l'existence d'un checkout local, des agents créaient ou utilisaient d'autres espaces de travail sans mandat clair.

**Incidence.** Le travail peut se retrouver dans une copie que l'agent suivant ne connaît pas ; la preuve locale devient ambiguë.

**Recommandation et condition de réception.** Fournir le chemin exact et interdire tout clone, worktree ou dossier supplémentaire sans décision explicite.

### 83. Ne pas sauvegarder et synchroniser les travaux réellement produits

**Qualification :** Incident de coordination rapporté — DT-16.

**Ce que nous avons rencontré.** Des travaux de Dot et d'agents locaux ont dû être recherchés dans les copies, archives ou branches avant d'être disponibles dans le projet de travail.

**Incidence.** Le pull d'un dépôt peut ne rien récupérer malgré une annonce de livraison ; risque de perdre ou de refaire les acquis.

**Recommandation et condition de réception.** Comparer état local, remote, branche et SHA ; sauvegarder les modifications, publier seulement selon le mandat et vérifier la récupération.

### 84. Suivre la mauvaise branche au lieu du code testé

**Qualification :** Incident de suivi documenté — Catalogue.

**Ce que nous avons rencontré.** Une PR verte ne contenait pas les mêmes tests qu'une branche Catalogue dont la CI était rouge.

**Incidence.** Le pilote recevait une image favorable qui ne reflétait pas la campagne en cours.

**Recommandation et condition de réception.** Relier systématiquement chaque mandat au SHA de sa branche réelle, puis réconcilier sans additionner les échecs de révisions différentes.

### 85. Donner une tâche sans expliquer le contexte de départ

**Qualification :** Constat du pilote — DT-17.

**Ce que nous avons rencontré.** Nous avons envoyé des ordres qui supposaient que l'agent connaissait les décisions antérieures, les travaux reçus, les fichiers et le problème réel.

**Incidence.** L'agent devait deviner le sens de la tâche ou reconstituer des décisions qu'il ne possédait pas.

**Recommandation et condition de réception.** Donner contexte, état de départ, ressources, objectif observable, périmètre et conditions de succès.

### 86. Ne pas expliciter ce que l'agent ne doit pas toucher

**Qualification :** Constat du pilote — DT-17.

**Ce que nous avons rencontré.** Des mandats insuffisamment bornés laissaient place à des interventions hors projet ou sur des protections appartenant à d'autres agents.

**Incidence.** Des corrections locales peuvent dégrader un référentiel ou une dépendance partagée.

**Recommandation et condition de réception.** Définir les fichiers autorisés, le hors périmètre, les interdictions et la condition d'arrêt avant exécution.

### 87. Ne pas donner de véritable critère de fin

**Qualification :** Constat de méthode — DT-17.

**Ce que nous avons rencontré.** Une demande de développer ou d'analyser n'indiquait pas toujours le résultat précis à fournir ni comment le reconnaître.

**Incidence.** L'agent peut multiplier les analyses ou déclarer une tâche finie sans preuve.

**Recommandation et condition de réception.** Exiger un oracle, des commandes et résultats, le diff exhaustif, l'auto-revue, le SHA et le verdict.

### 88. Hésiter devant une opération simple déjà autorisée

**Qualification :** Incident rapporté par le pilote — DT-18.

**Ce que nous avons rencontré.** Lors d'une difficulté de récupération Git, des agents ont hésité à ramener le code localement. Le pilote rapporte avoir dû proposer lui-même une résolution ordinaire en passant par un commit et une PR.

**Incidence.** Du temps de coordination est consommé alors que l'action relevait du mandat. Le temps perdu n'a pas été mesuré indépendamment.

**Recommandation et condition de réception.** Définir l'autonomie pour les opérations ordinaires, choisir la solution standard minimale et demander arbitrage seulement pour une décision manquante ou une action risquée.

### 89. Chercher une solution complexe à un problème simple

**Qualification :** Constat du pilote — DT-18.

**Ce que nous avons rencontré.** Les agents ont parfois prolongé la résolution d'un problème local par des analyses ou des chemins disproportionnés.

**Incidence.** L'intelligence disponible ne se traduit pas automatiquement par l'efficacité ; coût de supervision et de reprise accru.

**Recommandation et condition de réception.** Commencer par la cause, les outils et capacités déjà disponibles ; justifier toute complexité nouvelle et s'arrêter lorsque l'objectif est atteint.

### 90. Déplacer une responsabilité d'un projet à un autre

**Qualification :** Constat de coordination — DT-17/18.

**Ce que nous avons rencontré.** Nous avons dû rappeler que le runner appartient à l'infrastructure, le moteur EMAIL à Common, la distribution à Communications et les décisions d'activation à Identity.

**Incidence.** Plusieurs agents peuvent refaire la même chose, ou un défaut peut rester sans véritable propriétaire.

**Recommandation et condition de réception.** Attribuer un propriétaire par capacité ; transmettre un blocage précis au responsable au lieu de résoudre hors périmètre.

### 91. Répéter les travaux déjà reçus au lieu de fermer les preuves manquantes

**Qualification :** Constat de pilotage — DT-12/18.

**Ce que nous avons rencontré.** Les suivis successifs ont parfois remis en discussion des lots qui possédaient déjà des preuves, notamment des recettes techniques de Communications.

**Incidence.** Le rejeu sans raison consomme du temps et des ressources sans réduire de risque supplémentaire.

**Recommandation et condition de réception.** Conserver les preuves reçues par SHA et périmètre ; compléter uniquement les lacunes et ne rejouer que lorsqu'une dépendance ou une révision change.

### 92. Ne pas respecter la séparation entre agent de test et agent de correction

**Qualification :** Décision de redressement issue des incidents — DT-11/13.

**Ce que nous avons rencontré.** Le pilote a dû réserver explicitement les tests d'intégration des contrôleurs à un agent sans autorisation de modifier les Guards ou le code runtime.

**Incidence.** Un même exécutant peut autrement déplacer le problème en modifiant le test ou la protection plutôt que la cause.

**Recommandation et condition de réception.** Définir des responsabilités distinctes et une revue indépendante ; conserver les assertions et transmettre les défauts au propriétaire.

### 93. Fournir des comptes rendus sans diff et preuves complets

**Qualification :** Incident de méthode documenté — manuscrit du 3 décembre.

**Ce que nous avons rencontré.** Le responsable a dû redemander un diff et une revue critique malgré une Definition of Done déjà formulée ; une première tentative de publication n'avait pas été confirmée.

**Incidence.** Le rapport peut produire l'apparence de travail réalisé sans élément reproductible.

**Recommandation et condition de réception.** Exiger diff complet même pour une ligne, revue critique, résultats bruts, SHA, limites ; vérifier que la publication existe avant de l'annoncer.

### 94. Compter sur la mémoire des agents plutôt que sur un registre partagé

**Qualification :** Constat du pilote — DT-16/17.

**Ce que nous avons rencontré.** Des décisions et consignes ont dû être répétées, des travaux retrouvés et des responsabilités reconstituées entre conversations.

**Incidence.** Une équipe différente ne pourrait pas reprendre la trajectoire sans dépendre de la mémoire du pilote.

**Recommandation et condition de réception.** Versionner décisions, contrats, mandats, dettes, preuves et états ; centraliser les liens et lire la source officielle avant action.

### 95. Traiter tous les problèmes comme un chantier unique à résoudre immédiatement

**Qualification :** Risque de redressement identifié par le pilote — DT-24.

**Ce que nous avons rencontré.** La dette accumulée concernait de nombreux projets et niveaux de maturité ; une remise à plat simultanée aurait immobilisé la démonstration.

**Incidence.** Le remède pourrait reproduire les erreurs de dispersion et de complexité.

**Recommandation et condition de réception.** Échelonner J0 à J4, faire avancer les lots indépendants, isoler les risques critiques et préserver les acquis.

### 96. Mesurer le progrès avec les commits et les CI plutôt qu'avec le risque résorbé

**Qualification :** Constat de rétrospective — DT-12/24.

**Ce que nous avons rencontré.** Les bilans précédents insistaient sur les volumes de code, les tests et les PR alors que les protections et les contrats de consommation n'étaient pas tous fiables.

**Incidence.** Un projet très actif peut sembler plus mûr qu'il ne l'est.

**Recommandation et condition de réception.** Suivre chaque preuve reçue, dette ouverte ou résorbée, blocage, coût mesuré et capacité réellement utilisable.

### 97. Confondre démonstration, réception des bibliothèques et homologation du produit

**Qualification :** Constat et décision du pilote — DT-24.

**Ce que nous avons rencontré.** Nous étions encore dans un incrément expérimental, mais des livraisons intermédiaires avaient parfois été présentées comme des capacités acquises.

**Incidence.** La démo risque de devenir une livraison prématurée ; à l'inverse, l'exigence de production peut immobiliser l'expérience.

**Recommandation et condition de réception.** Verdicts distincts ; réceptionner Planning Core et Communications sur leurs contrats en parallèle, puis homologuer les intégrations.

### 98. Sous-estimer la responsabilité du pilote et de l'assistant de coordination

**Qualification :** Constat de rétrospective et CAS-005.

**Ce que nous avons rencontré.** Le pilote a reconnu des erreurs d'architecture et l'assistant des mandats incomplets, des suivis partiels et des critères insuffisamment protégés.

**Incidence.** Attribuer tout aux agents masque les causes organisationnelles et empêche la correction de la méthode elle-même.

**Recommandation et condition de réception.** Soumettre les instructions, audits et décisions du pilote aux mêmes exigences de preuve ; aucune conclusion sur une intention consciente des agents sans preuve.

### 99. Ne pas avoir encore démontré la reproductibilité par une autre équipe

**Qualification :** Hypothèse ouverte — objet du livre.

**Ce que nous avons rencontré.** MultiPlanner constitue notre premier terrain expérimental. L'application n'est pas encore homologuée et la méthode n'a pas été éprouvée indépendamment sur un autre produit.

**Incidence.** Le succès éventuel du projet ne suffirait pas à établir une méthode industrielle transférable.

**Recommandation et condition de réception.** Tester le transfert avec un autre domaine et d'autres exécutants ; mesurer qualité, temps, coût, reprises, reproductibilité et limites, sans inventer de comparaison.

## Synthèse et décisions de redressement

Les 99 points ci-dessus détaillent les difficultés connues et les preuves manquantes de la rétrospective ; ils ne remplacent pas les 24 familles du registre opérationnel ni ne constituent 99 défauts indépendants reproduits. Les cinq jalons J0 (sécurisation), J1 (démo), J2 (bibliothèques), J3 (reprise structurelle) et J4 (homologation) organisent la suite. Le ticket maître et les tickets propriétaires constituent la mémoire technique officielle. Aucun contrôle obligatoire de sécurité, d'intégrité ou de maîtrise des dépenses ne peut être neutralisé au nom de la démo. La réception d'une bibliothèque doit rester distincte de celle du produit.

## Sources et limites

- Rétrospective du pilote du 12 décembre 2026 et rapport principal REX-2026-12-12.
- Programme technique DEMO-DT-V1 : 24 familles de dette, ticket maître Docs #45 et tickets locaux, extension AUD-LIB-01 à AUD-LIB-14. Références conservées dans les dépôts techniques internes ; consultation du registre et des commentaires d'audit lors de la rédaction de cette annexe.
- Mandat Gateway #98 et Backend Guards #6 ; GUARD-BOUNDARY-01 ; dossiers Catalogue, Identity, Planning Core, Communications, Common et intégration frontend.
- [Cas fondateurs](../../experience/cas-fondateurs.md) ; [gouverner par la preuve](../partie-02-experimenter/agents-mensonge-triche-et-preuves.md) ; [chaîne de production humain–IA](chaine-production-applicative-humain-ia.md).

Les incidents locaux, leurs auteurs et leur durée ne sont pas tous indépendamment vérifiables. La rédaction n'a pas exécuté les applications ni les tests. Le registre reste ouvert aux nouveaux faits, sans réécrire les constats historiques ni annoncer des corrections non prouvées.
