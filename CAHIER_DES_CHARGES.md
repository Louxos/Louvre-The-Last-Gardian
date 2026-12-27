# Cahier des charges complet
# Louvre: The Last Guardian

- **Type de document :** cahier des charges fonctionnel, ludique et technique
- **Projet :** Louvre: The Last Guardian
- **Dépôt :** Louxos/Louvre-The-Last-Gardian
- **Version du document :** 1.0 – base de conception
- **Date :** 27 décembre 2026
- **Plateforme cible :** navigateur web sur PC
- **Statut :** conception initiale, avant développement

---

## 1. Présentation générale

### 1.1. Concept

Louvre: The Last Guardian est un jeu vidéo de simulation, de gestion et d'exploration en 3D. Le joueur devient responsable de la sécurité du musée du Louvre pendant une campagne de quatorze jours. Il doit protéger un ensemble de 10 000 œuvres, organiser les agents, gérer les visiteurs, surveiller les espaces, acheter et améliorer les équipements, maîtriser les dépenses et répondre à des événements imprévisibles.

Le jeu doit proposer une véritable expérience 3D dans laquelle le joueur se déplace lui-même dans le musée, tout en pouvant utiliser des interfaces de supervision et de gestion. Il ne doit pas se réduire à un jeu de menus ou à un tableau de bord abstrait.

L'expérience combine :
- exploration immersive à la première personne ;
- simulation de gestion et d'organisation ;
- surveillance et traitement d'incidents fictifs ;
- gestion économique ;
- progression sur une campagne de 14 jours ;
- humour décalé, sans abandonner le ton crédible de la simulation.

### 1.2. Promesse principale

« Prendre la responsabilité du Louvre, maintenir son fonctionnement et protéger ses 10 000 œuvres pendant quatorze jours. »

### 1.3. Plateforme et accès

- Le jeu est conçu en priorité pour un navigateur web sur ordinateur.
- Aucune installation obligatoire ne doit être nécessaire pour jouer à une version web hébergée.
- Le clavier et la souris constituent les périphériques de contrôle de référence.
- L'interface doit être pensée pour un écran de PC. Une adaptation mobile n'est pas une exigence de la première version.
- Le jeu doit rester jouable sur des configurations raisonnables grâce à une optimisation sérieuse de la scène 3D.

### 1.4. Public et ton

Le ton recherché est celui d'une simulation accessible, immersive et parfois absurde. Les situations peuvent être sérieuses dans leurs conséquences ludiques, tandis que certains dialogues, réactions, événements secondaires, sons ou commentaires apportent une touche humoristique.

---

## 2. Objectifs et conditions de réussite

### 2.1. Objectif de campagne

Le joueur doit protéger les 10 000 œuvres suivies par le jeu pendant les 14 jours de la campagne.

Chaque œuvre possède un état, une valeur, un niveau d'importance et une fiche de suivi. Les événements peuvent affecter une ou plusieurs œuvres selon les règles de jeu.

### 2.2. Victoire

La condition principale de victoire est de terminer le quatorzième jour en ayant préservé les œuvres conformément aux conditions de campagne.

À la fin, le jeu présente :
- une évaluation globale ;
- un bilan jour par jour ;
- les incidents rencontrés et leur résolution ;
- les éventuelles pertes ou dégradations ;
- les performances de l'organisation ;
- le bilan des dépenses et des revenus ;
- les statistiques des agents et des équipements ;
- un commentaire final adapté aux résultats.

Le détail du barème de notation devra être défini pendant l'implémentation, mais il doit être cohérent, explicable et reproductible.

### 2.3. Échec et récupération

Une œuvre menacée, signalée ou temporairement manquante ne doit pas nécessairement provoquer immédiatement la fin de partie. Selon l'incident, le joueur peut encore intervenir et récupérer l'œuvre avant que l'événement ne devienne une perte définitive.

Les fenêtres de résolution et les conséquences doivent varier selon le scénario. Les règles restent celles d'un système de jeu fictif et ne doivent pas reproduire des procédures réelles permettant de contourner la sécurité d'un musée.

Une perte définitive ou un niveau de dommages incompatible avec les objectifs de campagne peut conduire à l'échec. Les conditions exactes doivent être clairement affichées au joueur.

### 2.4. Après la campagne

La réussite de la campagne débloque un mode libre. Ce mode permet de continuer à explorer et gérer le musée sans être limité par l'objectif chronométré des quatorze jours. Les paramètres propres au mode libre seront définis pendant le développement.

---

## 3. Structure temporelle

### 3.1. Durée

- Une journée de jeu dure **30 minutes réelles**.
- La campagne comprend **14 journées**.
- Une campagne jouée en continu représente donc environ **7 heures réelles**.
- Le temps continue de progresser lorsque le joueur utilise les menus du jeu.
- Le temps est arrêté lorsque la partie est mise en pause.

### 3.2. Changement d'onglet et perte de focus

Décision validée : **pause automatique lorsque l'onglet du jeu perd le focus**.

Comportement attendu :
1. Le joueur quitte l'onglet du jeu ou passe à une autre application.
2. Le jeu détecte la perte de visibilité/focus.
3. La simulation est mise en pause.
4. Une indication de pause peut être affichée au retour.
5. Lorsque le joueur revient sur l'onglet, il reprend la partie manuellement ou selon le comportement de reprise retenu dans l'interface.

Aucun temps de jeu ne doit s'écouler pendant cette pause. Le comportement doit également être cohérent avec les dialogues, menus et écrans de chargement.

La détection doit utiliser les mécanismes standards du navigateur, sans prétendre empêcher toutes les limitations imposées par le système ou le navigateur.

### 3.3. Horaires du musée

Le musée fonctionne selon des horaires normaux d'ouverture et de fermeture, avec la possibilité d'événements exceptionnels. Les horaires précis, jours de fermeture éventuels et événements spéciaux devront être documentés dans les données de jeu.

La campagne couvre une surveillance continue, y compris les périodes où le public n'est pas présent. Les systèmes, les agents et les événements doivent donc continuer à être simulés pendant les périodes de fermeture, lorsque la partie est active.

---

## 4. Le musée et son environnement

### 4.1. Lieu

Le cadre est le **vrai musée du Louvre**, représenté avec la plus grande fidélité raisonnablement réalisable.

### 4.2. Étendue

- La carte doit être très vaste.
- L'ambition est de représenter l'ensemble du Louvre et ses principales zones.
- Le joueur doit pouvoir accéder à presque toutes les salles et zones prévues.
- Les zones doivent être reliées de manière cohérente.
- Les niveaux, ailes, couloirs, escaliers, halls et espaces de circulation doivent former un ensemble compréhensible.

Il ne faut pas annoncer une reproduction parfaite si certaines zones ne sont pas documentées ou accessibles aux ressources du projet. Les zones non vérifiables devront être signalées comme interprétations ou reconstructions de jeu.

### 4.3. Fidélité architecturale

La priorité est de reproduire la disposition, les volumes, les ambiances et les repères visuels du musée aussi fidèlement que les références et les moyens disponibles le permettent.

La réalisation devra s'appuyer uniquement sur des sources, plans, photographies et ressources dont l'utilisation est autorisée. Les contenus tiers doivent conserver leurs licences et attributions.

### 4.4. Circulation

Le joueur peut explorer presque toutes les zones accessibles dans le jeu. Les déplacements entre zones doivent rester lisibles et fluides.

Des moyens de transport internes peuvent être proposés si leur présence est cohérente avec l'échelle du musée et les zones représentées. Leur forme exacte est laissée à la conception, sans imposer un véhicule particulier.

### 4.5. Visiteurs

Le musée accueille de nombreux visiteurs pendant les horaires d'ouverture. Leur densité varie selon les heures, les jours et les événements.

Les visiteurs doivent :
- se déplacer dans les espaces publics ;
- former des flux et des regroupements crédibles ;
- suivre des comportements variés ;
- respecter les zones qui leur sont accessibles ;
- contribuer à l'ambiance sonore et visuelle ;
- pouvoir être associés à des incidents fictifs générés par le jeu.

La simulation doit être optimisée : tous les visiteurs n'ont pas besoin d'une intelligence artificielle complexe à chaque instant. Des niveaux de simulation adaptés à la distance et à la visibilité sont acceptables.

---

## 5. Personnage et commandes

### 5.1. Perspective

- Vue à la première personne uniquement.
- Aucun mode de jeu à la troisième personne.
- Le joueur contrôle directement son personnage dans le musée.

### 5.2. Commandes

Contrôle de référence : clavier + souris.

Actions prévues :
- marcher ;
- courir ;
- s'accroupir ;
- regarder autour de soi ;
- interagir avec des équipements ;
- utiliser des portes et des ordinateurs ;
- consulter les interfaces ;
- sélectionner des éléments et des zones.

Les touches définitives devront être configurables ou au minimum clairement documentées.

### 5.3. Interactions

Le système mélange :
- interactions directes dans le monde 3D ;
- interfaces contextuelles ;
- menus de gestion plus détaillés.

Une interaction doit fournir un retour visuel et sonore compréhensible. Les actions importantes doivent demander une confirmation lorsqu'elles peuvent modifier durablement la campagne.

### 5.4. Personnage

Aucune personnalisation esthétique du personnage n'est demandée pour la version initiale.

---

## 6. Les œuvres d'art

### 6.1. Quantité et suivi

Le jeu suit **10 000 œuvres**.

Le système combine :
- un suivi individuel de chaque œuvre dans les données ;
- une représentation visuelle adaptée à son importance ;
- des vues synthétiques pour gérer rapidement un grand ensemble.

Il n'est pas nécessaire d'afficher simultanément 10 000 objets 3D détaillés. Le registre complet doit néanmoins contenir une entrée individuelle pour chacune des œuvres simulées.

### 6.2. Fiche individuelle

Chaque œuvre dispose d'une fiche contenant les informations utiles à la simulation, notamment :
- identifiant unique ;
- nom ou désignation ;
- catégorie ;
- zone ou salle d'exposition ;
- valeur fictive utilisée par le jeu ;
- niveau d'importance ;
- état actuel ;
- historique des incidents associés ;
- statut de suivi ;
- informations complémentaires utiles au gameplay.

Les informations historiques ou descriptives réelles ne doivent pas être inventées. Les données fictives doivent être identifiées comme telles.

### 6.3. Valeur et importance

Chaque œuvre possède une valeur et un niveau d'importance propres. Ces paramètres influencent les priorités, les rapports et certains calculs de score.

La valeur de jeu ne doit pas être présentée comme une estimation officielle de la valeur marchande ou patrimoniale réelle.

### 6.4. États

Le système doit permettre de représenter au minimum :
- état normal ;
- surveillance renforcée ;
- incident en cours ;
- état dégradé ;
- récupération ou remise en état ;
- perte définitive, si la campagne l'autorise.

La liste finale et les transitions seront précisées par le système de simulation.

---

## 7. Agents de sécurité

### 7.1. Recrutement

Le joueur recrute librement des agents en fonction du budget disponible. Il n'existe pas de limite arbitraire autre que les règles économiques, les capacités de gestion et les contraintes de simulation.

### 7.2. Profils

Les agents possèdent les mêmes caractéristiques de base. Le système ne doit pas créer artificiellement des classes de personnages aux capacités radicalement différentes.

Une progression d'expérience ou d'efficacité au fil de la campagne peut être ajoutée si elle reste équilibrée et cohérente. Cette progression est une proposition de conception à valider pendant le développement.

### 7.3. Organisation

Le joueur organise librement les équipes et leurs affectations. L'interface doit permettre :
- de consulter la liste des agents ;
- d'ouvrir la fiche individuelle d'un agent ;
- de voir leur position ou leur zone assignée ;
- de créer et modifier des équipes ;
- d'affecter des zones et des missions ;
- de modifier les consignes ;
- de suivre leur état général.

### 7.4. Fatigue et pauses

Les agents se fatiguent. Le joueur doit prévoir des pauses et des rotations. Une équipe ne doit pas être considérée comme disponible en permanence si ses membres ont besoin de repos.

Les indicateurs de fatigue, disponibilité et affectation doivent être lisibles.

### 7.5. Consignes

Le joueur peut donner des consignes détaillées à ses agents à travers une interface de gestion. Ces ordres doivent rester des commandes de jeu abstraites et ne doivent pas exposer de procédures opérationnelles réelles de sécurité.

---

## 8. Systèmes de surveillance et équipements

### 8.1. Caméras

Une interface centralisée permet de consulter l'ensemble des caméras disponibles dans le jeu.

Fonctions attendues :
- liste des caméras ;
- aperçu d'une caméra sélectionnée ;
- indication de la zone associée ;
- état de fonctionnement ;
- signalement des équipements indisponibles ;
- possibilité d'amélioration ou d'achat selon l'économie du jeu.

### 8.2. Carte et supervision

L'interface de supervision doit permettre de comprendre rapidement l'état général du musée. Les agents sont visibles via :
- une carte ;
- une liste ;
- des profils individuels.

La carte doit représenter les zones utiles à la gestion, les positions simulées et les événements actifs, sans surcharger l'écran.

### 8.3. Alarmes et autres équipements

Le jeu comprend des équipements de surveillance et de gestion pouvant être achetés, améliorés ou remplacés. Leur catalogue exact sera déterminé pendant le développement.

Chaque équipement doit avoir :
- un coût ;
- un état ;
- une fonction de jeu claire ;
- éventuellement un niveau ou une amélioration ;
- des besoins de maintenance ou des risques de panne si cela est utile au gameplay.

Les descriptions doivent rester ludiques et abstraites. Le projet ne cherche pas à fournir un guide de conception ou de contournement de dispositifs de sécurité réels.

### 8.4. Interaction directe et menus

Certains équipements sont utilisables directement dans le monde 3D ; d'autres sont gérés depuis des menus. Le choix dépend du contexte et de la lisibilité.

---

## 9. Visiteurs et fonctionnement public

### 9.1. Flux

Le joueur doit gérer les flux et les zones de fréquentation. Les flux évoluent en fonction des horaires et des événements.

### 9.2. Comportements

Les visiteurs ont des comportements variés. Ils peuvent se déplacer, s'arrêter, observer des œuvres, discuter, se regrouper ou déclencher des incidents fictifs.

### 9.3. Événements exceptionnels

Des événements spéciaux peuvent modifier temporairement l'affluence ou les besoins de gestion. Ils doivent être annoncés par l'interface et intégrés au bilan de campagne.

---

## 10. Incidents et événements

### 10.1. Familles d'incidents

Le jeu comprend plusieurs catégories :
- incidents liés à la sécurité dans le cadre fictif du jeu ;
- incidents techniques ;
- incidents impliquant des visiteurs ;
- événements exceptionnels ou scénarisés.

### 10.2. Génération

La campagne mélange :
- événements importants préparés à l'avance ;
- incidents générés de façon variable ;
- événements dont les conséquences évoluent dans le temps.

Les événements doivent varier d'une partie à l'autre afin d'améliorer la rejouabilité.

### 10.3. Gravité et évolution

Un incident possède un niveau de gravité et un état d'avancement. Il peut demander une intervention immédiate ou produire des conséquences progressives.

Le joueur peut :
- intervenir personnellement ;
- envoyer un ou plusieurs agents ;
- utiliser les outils de supervision ;
- suivre l'évolution de la situation ;
- consulter le résultat et les conséquences.

La méthode de résolution doit être propre au scénario et rester abstraite. Les détails ne doivent pas constituer des instructions transposables à une intrusion, un vol ou un contournement de sécurité dans le monde réel.

### 10.4. Alertes

Les alertes doivent être visibles et hiérarchisées. Elles indiquent au minimum la nature générale de l'événement, sa zone de jeu, sa gravité et son état.

Les notifications sont personnalisables : le joueur peut choisir les catégories ou niveaux qu'il souhaite voir signalés, sans masquer les informations indispensables à la compréhension de l'état de la campagne.

### 10.5. Variété

Les incidents ne doivent pas suivre exactement la même séquence à chaque partie. Les événements scénarisés majeurs peuvent rester présents, mais leur contexte, leur timing ou leurs effets secondaires peuvent varier.

---

## 11. Économie

### 11.1. Principes

L'économie doit être équilibrée et compréhensible. Le joueur doit prendre des décisions avec des ressources limitées sans devoir gérer des micro-dépenses inutiles.

### 11.2. Revenus

Le financement combine :
- un budget fixe ;
- des revenus ou bonus variables liés aux performances.

### 11.3. Dépenses

Les dépenses principales retenues sont :
- recrutement et rémunération des agents ;
- achat d'équipements ;
- amélioration et renouvellement des équipements.

Les frais récurrents d'électricité ne sont pas retenus comme dépense de gestion ordinaire. Des pannes ou coupures peuvent toutefois apparaître comme événements techniques.

### 11.4. Prêts

Le joueur peut dépasser son budget grâce à un système de prêt. Le prêt doit afficher clairement :
- le montant emprunté ;
- les conditions de remboursement ;
- les conséquences sur le budget futur ;
- le solde restant.

Les conditions exactes devront être équilibrées pendant les tests.

### 11.5. Difficulté économique

La difficulté économique est équilibrée : le joueur doit arbitrer entre effectifs, équipements, améliorations et marge de sécurité. Il ne doit pas être obligé de connaître une stratégie unique pour réussir.

---

## 12. Interface utilisateur

### 12.1. Direction générale

L'interface combine :
- une UI moderne, discrète et lisible ;
- une esthétique de poste de supervision réaliste ;
- des informations de gestion détaillées lorsqu'elles sont nécessaires.

L'interface ne doit pas masquer inutilement le musée ou gêner la vue à la première personne.

### 12.2. Carte

La minimap est disponible en permanence sous une forme discrète et peut être ouverte en grand lorsque le joueur en a besoin.

### 12.3. Interfaces principales

Les interfaces prévues comprennent :
- tableau de bord général ;
- carte du musée ;
- liste et profils des agents ;
- interface des caméras ;
- registre des œuvres ;
- gestion des équipements ;
- gestion du budget ;
- journal des incidents ;
- notifications ;
- statistiques et rapports.

### 12.4. Lisibilité

Les informations importantes doivent être compréhensibles rapidement. Les couleurs ne doivent pas être le seul moyen de distinguer les états : icônes, libellés et formes doivent aussi être utilisés.

### 12.5. Notifications

Le joueur peut personnaliser les catégories et niveaux de notifications. Les alertes critiques doivent rester suffisamment visibles pour ne pas être confondues avec des messages secondaires.

---

## 13. Audio, ambiance et présentation

### 13.1. Son

Le sound design doit être immersif et dynamique :
- ambiance générale du musée ;
- conversations et bruit de foule ;
- sons des déplacements ;
- retours sonores d'interaction ;
- alertes et notifications ;
- ambiance des zones ;
- sons associés aux événements.

Le volume et la fréquence des notifications doivent éviter la saturation sonore.

### 13.2. Ambiance visuelle

Le rendu est réaliste, mais optimisé pour le navigateur. Les éclairages, matériaux, ombres, effets et animations doivent être utilisés en fonction de leur coût de performance.

### 13.3. Humour

L'humour décalé peut apparaître dans :
- certains événements ;
- les réactions des personnages ;
- les commentaires de fin de journée ;
- les messages secondaires ;
- les situations inattendues.

Il doit enrichir l'expérience sans rendre illisibles les alertes importantes.

---

## 14. Sauvegardes et données

### 14.1. Sauvegardes

Le jeu propose :
- sauvegardes automatiques ;
- sauvegardes manuelles ;
- sauvegardes locales sur l'appareil.

### 14.2. Fiabilité

Le système doit éviter de remplacer une sauvegarde saine par une sauvegarde incomplète. Les écritures doivent être contrôlées et les erreurs signalées clairement.

### 14.3. Contenu sauvegardé

Une sauvegarde doit conserver au minimum :
- jour et temps de campagne ;
- état du joueur et position ;
- état des œuvres ;
- agents, équipes, affectations et fatigue ;
- budget, dépenses, revenus et prêts ;
- équipements et améliorations ;
- incidents actifs et historique utile ;
- paramètres de partie ;
- progression et déblocages.

### 14.4. Données locales

Le jeu vise un fonctionnement local pour les sauvegardes de la version initiale. La technologie exacte de stockage devra être choisie selon la compatibilité des navigateurs, la taille des données et la robustesse nécessaire.

---

## 15. Menu QA – Quality Assurance

### 15.1. Objectif

Un menu QA est obligatoire dans les versions de développement et de test. Il permet de tester les systèmes, les journées et les fins de campagne sans devoir jouer les sept heures réelles d'une campagne complète.

Ce menu est un outil de développement, pas une fonctionnalité de progression destinée aux joueurs de la version publique.

### 15.2. Activation

- Raccourci de développement proposé : **F8**.
- L'ouverture doit être protégée contre les activations accidentelles.
- Une combinaison ou un code QA peut être demandé.
- Le mécanisme définitif doit être documenté pour les développeurs autorisés.
- L'existence du menu ne doit pas dépendre uniquement d'un code secret caché dans l'interface.

**Règle essentielle :** le menu QA doit être entièrement désactivé ou absent des builds publiques de production. Une simple dissimulation visuelle ne constitue pas une protection suffisante. Les fonctions QA doivent être exclues au moment de la compilation ou contrôlées par une configuration de build fiable.

### 15.3. Onglet Temps et campagne

Fonctions :
- choisir directement le jour 1 à 14 ;
- avancer ou reculer dans les scénarios de test sans attendre le temps réel ;
- ajouter 1, 5, 10, 30 ou 60 minutes ;
- terminer immédiatement la journée ;
- recommencer la journée ;
- modifier l'heure simulée ;
- mettre en pause ou reprendre la simulation ;
- accéder directement à un état prédéfini de campagne.

Les sauts temporels doivent déclencher ou ignorer les systèmes de simulation selon un mode explicitement choisi, afin de tester aussi bien les transitions que les états finaux.

### 15.4. Économie

Fonctions :
- activer ou désactiver l'argent illimité ;
- ajouter ou retirer un montant personnalisé ;
- définir un budget de départ ;
- attribuer un bonus de performance ;
- simuler un prêt ou un remboursement ;
- réinitialiser l'économie à un état de test.

### 15.5. Incidents

Fonctions :
- déclencher un incident par catégorie ;
- choisir un niveau de gravité ;
- générer un incident aléatoire ;
- consulter les incidents actifs ;
- terminer ou annuler un incident de test ;
- simuler plusieurs incidents simultanés ;
- tester les notifications et les rapports associés.

Les outils QA doivent invoquer les mêmes systèmes de jeu que la campagne normale, plutôt que modifier uniquement l'affichage.

### 15.6. Musée et agents

Fonctions :
- ajouter ou retirer des agents ;
- restaurer leur énergie ;
- modifier les paramètres de test autorisés ;
- créer ou réinitialiser des équipes ;
- débloquer les équipements ;
- simuler une panne ;
- modifier la densité de visiteurs ;
- définir une affluence faible, normale ou élevée.

### 15.7. Téléportation et exploration

Fonctions :
- choisir une zone ou une salle depuis une liste ;
- téléporter le joueur dans cette zone ;
- revenir à une position de référence ;
- activer un mode de déplacement libre de test ;
- vérifier les transitions entre espaces.

La téléportation doit utiliser les identifiants de zones du jeu et gérer proprement les chargements nécessaires.

### 15.8. Œuvres

Fonctions :
- rechercher une œuvre par identifiant ou nom ;
- consulter sa fiche ;
- simuler différents états ;
- créer un scénario de test lié à une œuvre ;
- réinitialiser l'état de test ;
- tester les alertes et les rapports.

Les modifications doivent être clairement identifiées comme des changements QA.

### 15.9. Fins de campagne

Le QA doit permettre d'atteindre directement :
- une victoire parfaite ;
- une victoire avec incidents résolus ;
- une campagne avec pertes ou dommages simulés ;
- un état d'échec ;
- le bilan final du jour 14 ;
- le déblocage du mode libre.

Le système doit pouvoir générer un rapport de fin cohérent à partir de données de test contrôlées.

### 15.10. Diagnostic technique

Informations souhaitées :
- FPS ;
- temps de chargement ;
- état des sauvegardes ;
- erreurs et avertissements ;
- informations de performance de la scène ;
- nombre d'éléments 3D actifs ou chargés, si disponible ;
- état des principaux systèmes du jeu.

Les données techniques doivent être présentées comme des mesures réelles. Ne jamais afficher de valeurs fictives comme si elles étaient mesurées.

### 15.11. Isolation et traçabilité

- Les sessions QA doivent utiliser une sauvegarde distincte des campagnes normales.
- Les actions QA ne doivent jamais corrompre une sauvegarde utilisateur.
- Une action de modification importante doit pouvoir être annulée ou suivie d'une réinitialisation de scénario.
- Chaque action QA doit être journalisée avec son horodatage simulé/réel, son type et son résultat.
- Une indication permanente doit signaler que le mode QA est actif.
- Les commandes destructrices doivent demander une confirmation.

### 15.12. Présentation

Le menu est organisé en onglets : Temps, Économie, Incidents, Musée, Téléportation, Œuvres, Campagne et Technique. Il doit être utilisable rapidement, sans bloquer l'accès aux informations de diagnostic.

---

## 16. Modes de jeu

### 16.1. Campagne

- 14 jours ;
- progression continue ;
- difficulté progressive ;
- événements variables ;
- objectif de protection des œuvres ;
- évaluation finale.

### 16.2. Mode libre

Débloqué après la campagne réussie. Il permet de continuer à explorer et gérer le musée. Il ne doit pas être confondu avec le menu QA : le mode libre est une fonctionnalité de jeu normale, tandis que le QA est un outil réservé au développement.

### 16.3. Multijoueur

Le jeu est solo dans sa première version. Le multijoueur est une possibilité future, non incluse dans le périmètre initial. L'architecture peut éviter les choix qui rendraient toute évolution impossible, mais il ne faut pas développer un système réseau complet avant que ce soit décidé.

---

## 17. Direction artistique et performances

### 17.1. Qualité visuelle

- Rendu 3D réaliste.
- Ambiance crédible du Louvre.
- Matériaux et éclairages cohérents.
- Animations de personnages et visiteurs.
- Niveau de détail adapté à la distance et à l'importance des objets.

### 17.2. Optimisation

Le jeu doit être conçu pour fonctionner dans un navigateur. Les grandes zones doivent être chargées progressivement. La scène doit utiliser des techniques adaptées aux grandes cartes : niveaux de détail, culling, instanciation, gestion de textures et chargement par zone, selon les besoins.

Les visiteurs éloignés peuvent utiliser une simulation simplifiée. Les éléments invisibles ne doivent pas coûter autant que les éléments proches du joueur.

### 17.3. Objectif de fluidité

L'objectif est une expérience fluide sur des PC de milieu de gamme compatibles avec le navigateur choisi. Les seuils de FPS et les configurations minimales exactes devront être définis après un prototype mesuré. Aucune performance ne doit être promise sans test réel.

---

## 18. Architecture et choix techniques

### 18.1. Principe

Le projet est un jeu web 3D. Une technologie WebGL telle que **Three.js** ou **Babylon.js** est envisagée. Le choix final doit être fait après un prototype comparant :
- performances ;
- gestion des grandes scènes ;
- navigation et collisions ;
- éclairage et matériaux ;
- animations ;
- outils de développement ;
- facilité de chargement progressif ;
- intégration avec l'interface et les sauvegardes.

Aucun moteur n'est imposé définitivement par ce document.

### 18.2. Séparation des systèmes

L'architecture devra séparer autant que possible :
- rendu 3D et monde ;
- déplacement et interactions ;
- simulation temporelle ;
- agents et visiteurs ;
- œuvres et registre ;
- incidents ;
- économie ;
- interfaces ;
- sauvegardes ;
- outils QA ;
- audio et notifications.

Les systèmes de jeu doivent être testables sans dépendre entièrement du rendu graphique.

### 18.3. Données

Les œuvres, zones, équipements, événements et scénarios doivent être définis dans des structures de données maintenables. Les identifiants doivent être stables pour éviter de casser les sauvegardes lorsque les contenus évoluent.

### 18.4. Chargement

La carte étant très grande, le chargement doit être progressif. Le joueur ne doit pas être obligé de charger toutes les ressources du musée au démarrage. Les transitions doivent afficher un retour visuel lorsque le chargement prend du temps.

### 18.5. Développement incrémental

Il est recommandé de construire d'abord un prototype jouable sur une zone limitée, puis d'étendre progressivement la carte et les systèmes. La grande ambition du projet ne doit pas conduire à créer immédiatement une carte entière sans avoir validé le déplacement, les performances, les sauvegardes et la simulation.

---

## 19. Sécurité, droits et conformité des contenus

### 19.1. Ressources tierces

Les plans, photographies, scans, modèles 3D, textures, sons, polices et autres contenus doivent être utilisés conformément à leurs licences et conditions. Une ressource visible sur Internet n'est pas automatiquement libre de réutilisation.

### 19.2. Musée et identité

Le jeu est un projet indépendant. Il ne doit pas laisser entendre qu'il est officiellement développé, validé ou soutenu par le musée du Louvre.

### 19.3. Simulation fictive

Les incidents et mécanismes de sécurité sont des systèmes de gameplay fictifs. La documentation et le jeu ne doivent pas devenir des instructions opérationnelles permettant de contourner la sécurité réelle d'un musée, de voler une œuvre ou d'échapper à une intervention.

### 19.4. Données personnelles

Le jeu n'a pas besoin de collecter des données personnelles pour la version initiale. Les sauvegardes sont locales. Toute future télémétrie ou synchronisation devra être explicitement documentée et limitée au nécessaire.

---

## 20. Accessibilité et confort

Exigences recommandées :
- réglage du volume général et des catégories audio ;
- sensibilité de la souris réglable ;
- commandes affichées clairement ;
- textes lisibles ;
- indicateurs qui ne reposent pas uniquement sur la couleur ;
- options de qualité graphique ;
- possibilité de réduire certains effets visuels coûteux ;
- notifications réglables ;
- sauvegarde et reprise compréhensibles.

Les options exactes pourront évoluer après les premiers tests utilisateurs.

---

## 21. Critères d'acceptation

Une fonctionnalité est considérée comme validée lorsque son comportement est testé dans une version jouable et que ses erreurs bloquantes sont corrigées.

### 21.1. Jeu et déplacement
- Le jeu démarre dans un navigateur PC compatible.
- Le joueur contrôle une vue à la première personne.
- Les commandes de marche, course, accroupissement et interaction fonctionnent.
- Les collisions empêchent les déplacements incohérents.
- Les zones sont reliées de manière cohérente.

### 21.2. Temps
- Une journée complète correspond à 30 minutes de simulation active.
- Le temps continue dans les menus.
- Le temps s'arrête lorsque l'onglet perd le focus.
- La campagne comprend 14 journées.
- Le temps et le jour sont correctement sauvegardés.

### 21.3. Œuvres
- Le registre contient 10 000 entrées identifiables.
- Chaque entrée possède une fiche individuelle.
- Les états changent correctement lors des scénarios.
- Les rapports reflètent les événements réellement enregistrés.

### 21.4. Agents
- Le recrutement respecte le budget.
- Les agents peuvent être affectés et réaffectés.
- La fatigue et les pauses sont prises en compte.
- La carte, la liste et les fiches affichent des informations cohérentes.

### 21.5. Incidents
- Les incidents peuvent être générés et suivis.
- Les alertes sont visibles.
- Les incidents évoluent selon leurs règles.
- Les résolutions et conséquences sont enregistrées.
- Les événements varient entre plusieurs campagnes de test.

### 21.6. Économie
- Les dépenses et revenus sont correctement calculés.
- Les bonus sont attribués selon les règles.
- Le système de prêt fonctionne et affiche ses conséquences.
- Le budget affiché correspond aux données réelles.

### 21.7. Sauvegardes
- Une sauvegarde automatique peut être créée.
- Une sauvegarde manuelle peut être créée.
- Une campagne peut être reprise après rechargement du navigateur.
- Une sauvegarde endommagée ne remplace pas silencieusement une sauvegarde valide.

### 21.8. QA
- Le menu QA s'ouvre dans un build de développement.
- Il est absent ou désactivé dans un build public.
- Les journées et états de campagne peuvent être changés.
- Les incidents peuvent être déclenchés.
- Les états de victoire et d'échec peuvent être testés.
- Les sauvegardes QA sont séparées des sauvegardes normales.
- Les actions QA sont journalisées.

### 21.9. Performance
- Les zones se chargent progressivement.
- La mémoire et les performances sont surveillées.
- Les tests sont réalisés sur plusieurs configurations représentatives.
- Les problèmes de performance majeurs sont corrigés avant une publication.

---

## 22. Découpage de réalisation recommandé

Ce découpage est une proposition de production, pas une promesse de calendrier.

### Phase 0 – Fondations
- choisir le moteur 3D ;
- créer le projet web ;
- mettre en place le système de scènes ;
- tester le chargement et les performances ;
- définir les conventions de données et les identifiants.

### Phase 1 – Prototype jouable
- une zone représentative ;
- déplacement à la première personne ;
- collisions ;
- interaction simple ;
- première interface ;
- première sauvegarde locale ;
- pause sur perte de focus.

### Phase 2 – Simulation principale
- horloge et journées ;
- budget ;
- agents et fatigue ;
- premières œuvres ;
- registre et fiches ;
- premiers incidents.

### Phase 3 – Supervision
- carte ;
- caméras simulées ;
- gestion des équipes ;
- équipements ;
- notifications ;
- gestion des visiteurs.

### Phase 4 – Campagne
- progression sur 14 jours ;
- événements variables ;
- équilibre économique ;
- conditions de victoire et d'échec ;
- évaluation finale et rapport.

### Phase 5 – Outils QA
- accès QA réservé aux builds internes ;
- contrôle du temps ;
- génération d'incidents ;
- gestion de l'économie ;
- téléportation ;
- états de fin de campagne ;
- diagnostics et journalisation ;
- séparation des sauvegardes.

### Phase 6 – Extension du Louvre
- création et intégration progressive des zones ;
- optimisation ;
- amélioration des visiteurs et animations ;
- ambiance sonore ;
- détails visuels.

### Phase 7 – Stabilisation
- tests fonctionnels ;
- tests de sauvegarde ;
- tests de performance ;
- vérification des licences et ressources ;
- correction des bugs ;
- préparation de la version publique.

---

## 23. Hors périmètre de la première version

Les éléments suivants ne sont pas requis pour la première version :
- multijoueur ;
- personnalisation esthétique du personnage ;
- application mobile native ;
- synchronisation cloud obligatoire ;
- simulation détaillée de chaque visiteur à tout moment ;
- reproduction parfaite de zones impossibles à documenter ;
- gestion de dépenses électriques ordinaires ;
- outils QA accessibles dans la version publique.

---

## 24. Décisions confirmées et points à préciser

### 24.1. Décisions confirmées

- Titre : **Louvre: The Last Guardian**.
- Cadre : le vrai Louvre, reproduit aussi fidèlement que possible.
- Échelle : musée très vaste, ambition de couvrir l'ensemble.
- Public : nombreux visiteurs pendant les horaires d'ouverture.
- Contrôle : clavier et souris sur PC.
- Perspective : première personne uniquement.
- Accès : presque toutes les salles prévues sont accessibles.
- Interactions : mélange d'interactions directes et de menus.
- Caméras : interface centralisée.
- Agents : carte, liste et profils individuels.
- Consignes : ordres détaillés via l'interface du jeu.
- Budget initial : moyen.
- Revenus : combinaison fixe et variable.
- Équipements : achats et améliorations.
- Incidents : réguliers, imprévisibles, scénarisés et aléatoires.
- Résolution : intervention du joueur ou envoi d'agents selon la situation.
- Récupération : une œuvre peut être récupérée avant qu'un incident ne devienne une perte définitive.
- Difficulté : progression sur 14 jours.
- Graphismes : réalistes mais optimisés.
- Ton : simulation et humour décalé.
- Mode initial : solo.
- Durée d'une journée : 30 minutes réelles.
- Temps : continue dans les menus, mais s'arrête lorsque l'onglet perd le focus.
- Œuvres : 10 000, suivies individuellement, avec valeur et importance propres.
- Agents : recrutement libre selon le budget, caractéristiques de base identiques, organisation libre.
- Agents : fatigue et pauses à gérer.
- Visiteurs : comportements et flux simulés.
- Économie : dépenses d'agents et d'équipements, bonus, budget fixe et prêts.
- Incidents : sécurité, techniques et publics, avec conséquences immédiates ou évolutives.
- Déplacements : marche, course et accroupissement.
- Carte : minimap permanente et vue détaillée à la demande.
- Notifications : personnalisables.
- Audio : ambiance immersive et dynamique.
- Sauvegardes : automatiques et manuelles, locales.
- Mode libre : débloqué après la campagne.
- QA : menu de test pour accélérer le temps, choisir les journées, modifier les ressources, déclencher des incidents, téléporter le joueur et tester les fins de campagne.

### 24.2. Points à préciser pendant le développement

Ces éléments n'ont pas encore fait l'objet d'une décision définitive :
- moteur 3D final (Three.js, Babylon.js ou autre) ;
- technologie et format exacts des sauvegardes locales ;
- horaires exacts du musée dans la simulation ;
- liste complète des équipements ;
- barème précis de victoire et d'évaluation ;
- catalogue et fréquence des incidents ;
- progression éventuelle de l'expérience des agents ;
- choix exact des moyens de transport internes ;
- configuration minimale et objectifs FPS mesurés ;
- détails du mode libre ;
- interface et touches définitives.

---

## 25. Règle de référence du projet

Ce document constitue la base de référence fonctionnelle du projet. Lorsqu'une fonctionnalité évolue, le cahier des charges doit être mis à jour afin de conserver une description cohérente du jeu.

Les décisions explicitement confirmées par le créateur priment sur les propositions techniques. Les éléments marqués comme « à préciser » ne doivent pas être présentés comme des exigences définitivement validées.

**Fin du cahier des charges initial – Louvre: The Last Guardian.**
