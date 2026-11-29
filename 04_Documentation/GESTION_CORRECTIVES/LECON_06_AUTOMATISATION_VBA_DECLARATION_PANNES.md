# MODULE 08 — GESTION DE LA MAINTENANCE CORRECTIVE

# LEÇON 06 — AUTOMATISATION VBA DE LA DÉCLARATION DES PANNES

---

# 1. INTRODUCTION

La gestion des pannes constitue une étape essentielle de la maintenance corrective.

Lorsqu'un équipement industriel présente une défaillance, il est nécessaire de créer une déclaration permettant de conserver les informations relatives à cette panne, de faciliter son diagnostic et de suivre son traitement jusqu'à sa résolution.

Dans le système GMI développé sous Microsoft Excel, cette opération est automatisée à l'aide du langage VBA (Visual Basic for Applications).

Cette leçon porte sur la conception d'une interface de déclaration des pannes et sur la programmation des traitements nécessaires à l'enregistrement automatique des informations.

## 1.1. Objectif général

Développer un système automatisé de déclaration et d'enregistrement des pannes à l'aide d'Excel et VBA.

## 1.2. Objectifs spécifiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Comprendre le rôle de VBA dans une application Excel.
- Organiser les feuilles d'une application de gestion.
- Concevoir un formulaire de déclaration.
- Configurer des listes déroulantes.
- Utiliser les variables et les objets VBA.
- Différencier une procédure et une fonction.
- Comprendre le fonctionnement des événements Excel.
- Rechercher automatiquement un équipement dans une feuille.
- Générer des identifiants uniques.
- Contrôler les informations saisies.
- Enregistrer automatiquement des données dans une base Excel.
- Créer des boutons de commande.
- Tester et valider une application Excel automatisée.

---

# 2. RAPPEL : ENVIRONNEMENT VBA

## 2.1. Définition de VBA

VBA signifie Visual Basic for Applications.

C'est un langage de programmation intégré aux applications Microsoft Office, notamment Excel, Word et Access.

Il permet de développer des fonctionnalités personnalisées et d'automatiser des opérations qui seraient autrement réalisées manuellement.

## 2.2. Différence entre Excel et VBA

| Excel | VBA |
|---|---|
| Stocke les données dans des cellules. | Automatise le traitement des données. |
| Effectue des calculs avec des formules. | Exécute des instructions programmées. |
| Permet de créer des tableaux. | Permet de créer des enregistrements automatiquement. |
| Propose des validations de données. | Contrôle les saisies et les traitements. |
| Permet de créer des graphiques. | Permet de générer et actualiser des rapports. |

Excel constitue l'environnement de stockage et de présentation, tandis que VBA permet de programmer les traitements automatisés.

## 2.3. Notions fondamentales

| Notion | Signification |
|---|---|
| VBA | Langage de programmation de Microsoft Office. |
| Macro | Programme exécutant automatiquement une série d'instructions. |
| Sub | Procédure qui réalise une action. |
| Function | Fonction qui retourne un résultat. |
| Variable | Espace mémoire qui conserve une information pendant l'exécution. |
| Objet | Élément Excel manipulable par VBA. |
| Propriété | Caractéristique d'un objet. |
| Méthode | Action réalisable sur un objet. |
| Événement | Action qui déclenche automatiquement une procédure. |
| Module | Espace dans lequel on organise le code VBA. |

## 2.4. Procédure et fonction : quelle différence ?

Une procédure et une fonction sont deux éléments fondamentaux de VBA.

**La procédure (Sub)** permet d'exécuter une ou plusieurs actions.

Exemples dans notre application :
- Enregistrer une déclaration.
- Récupérer les informations d'un équipement.
- Tester une fonctionnalité.

**La fonction (Function)** réalise un traitement et retourne une valeur.

Exemple dans notre application :
- Calculer et retourner le prochain code panne disponible.

La différence essentielle est donc qu'une fonction retourne un résultat exploitable, tandis qu'une procédure exécute principalement des actions.

---

# 3. ARCHITECTURE DE L'APPLICATION

La déclaration automatisée des pannes repose sur trois feuilles principales.

## 3.1. Feuille EQUIPEMENTS

Cette feuille contient les informations relatives au parc d'équipements industriels.

Elle joue le rôle de référentiel.

Lorsqu'une panne est déclarée, le système utilise cette feuille pour vérifier l'existence de l'équipement et récupérer automatiquement certaines de ses caractéristiques.

**Utilité :**
- Éviter la ressaisie des informations.
- Réduire les erreurs d'identification.
- Assurer la cohérence entre le parc équipements et les déclarations de panne.

## 3.2. Feuille PANNES

Cette feuille constitue la base de données des déclarations de panne.

Elle conserve les informations enregistrées et sert de référence pour les futurs traitements.

Elle sera notamment utilisée pour :
- Consulter les pannes enregistrées.
- Suivre leur état d'avancement.
- Associer les pannes aux ordres de travail.
- Conserver les informations de diagnostic.
- Enregistrer les dates de résolution.
- Produire des statistiques et des indicateurs.

**Principe de conception :** cette feuille est destinée à conserver les données. La saisie des nouvelles déclarations s'effectue dans une interface distincte.

## 3.3. Feuille SAISIE_PANNE

Cette feuille constitue l'interface utilisateur de déclaration des pannes.

Elle permet de saisir les informations nécessaires à la création d'une déclaration sans intervenir directement dans la base de données.

Certaines informations sont saisies par l'utilisateur, tandis que d'autres sont récupérées automatiquement à partir du référentiel des équipements.

**Utilité :**
- Simplifier la déclaration.
- Uniformiser les saisies.
- Contrôler les informations avant leur enregistrement.
- Éviter les modifications directes dans la base de données.

## 3.4. Principe général de fonctionnement

Le processus suit cette logique :

1. L'utilisateur ouvre le formulaire de déclaration.
2. Il sélectionne un équipement.
3. Le système récupère automatiquement les informations correspondantes.
4. L'utilisateur renseigne les informations relatives à la panne.
5. Le système vérifie les champs obligatoires.
6. L'utilisateur confirme l'enregistrement.
7. VBA génère un identifiant.
8. Les informations sont transférées dans la base de données.
9. Le formulaire est réinitialisé après l'enregistrement.

Cette architecture sépare clairement l'interface de saisie, le référentiel des équipements et la base de données des pannes.

---

# 4. CONFIGURATION DES VALIDATIONS DE DONNÉES

Les validations de données permettent de limiter les erreurs de saisie et de standardiser les informations.

Elles sont configurées dans Excel à partir de :

**Données → Validation des données.**

## 4.1. Liste des équipements

Une plage nommée `Liste_Equipements` est utilisée pour alimenter la liste déroulante des équipements.

Elle fait référence à la liste des codes disponibles dans la feuille EQUIPEMENTS.

La cellule correspondante du formulaire utilise cette plage comme source de validation.

Cela permet à l'utilisateur de sélectionner un équipement existant plutôt que de saisir librement son code.

## 4.2. Liste des natures de panne

La liste proposée regroupe les principales familles techniques :

- Mécanique
- Électrique
- Automatisme
- Instrumentation
- Hydraulique
- Pneumatique
- Thermique
- Autre

## 4.3. Liste des modes de défaillance

La liste permet de caractériser la manière dont la défaillance se manifeste.

Elle comprend notamment :

- Ne démarre pas
- Arrêt intempestif
- Fuite
- Surchauffe
- Vibration excessive
- Perte de performance
- Défaut électrique
- Défaut de mesure
- Autre

## 4.4. Liste des priorités

Les niveaux de priorité disponibles sont :

- Critique
- Haute
- Moyenne
- Basse

La priorité permet de caractériser l'urgence de traitement de la panne.

## 4.5. Pourquoi utiliser les listes déroulantes ?

Les listes déroulantes permettent :

- D'éviter les différences d'orthographe.
- De standardiser les informations.
- De faciliter les recherches.
- De simplifier les analyses statistiques.
- D'améliorer la fiabilité de la base de données.

**À retenir :** une bonne application de gestion doit limiter autant que possible les saisies libres lorsque les valeurs attendues sont connues à l'avance.

---

# 5. ORGANISATION DU CODE VBA

Les procédures de cette leçon sont regroupées dans un module standard nommé `Module_Pannes`.

Pour accéder à l'éditeur VBA :

1. Appuyer sur ALT + F11.
2. Ouvrir l'explorateur de projets.
3. Développer le projet VBA du classeur.
4. Repérer le module Module_Pannes.

Les événements automatiques sont placés dans les modules de code des feuilles concernées.

Cette distinction est importante :

- Les procédures générales sont placées dans les modules standards.
- Les événements propres à une feuille sont placés dans le module de cette feuille.

## 5.1. Pourquoi organiser les macros dans un module ?

L'organisation des procédures dans des modules facilite :

- La lecture du programme.
- La recherche des fonctionnalités.
- La correction des erreurs.
- La réutilisation des procédures.
- La maintenance de l'application.

Dans une application plus importante, il est possible de créer plusieurs modules spécialisés selon les fonctionnalités.

---

# 6. MACRO 1 — GÉNÉRATION DU CODE PANNE

## 6.1. Type de programme

Fonction VBA.

## 6.2. Rôle

La fonction de génération du code panne attribue automatiquement un identifiant à chaque nouvelle déclaration.

Elle évite à l'utilisateur de créer manuellement les identifiants et garantit une numérotation cohérente.

Le format adopté est :

**PAN-AAAA-NNNN**

Exemple :

PAN-2026-0001

Avec :
- PAN : indique une déclaration de panne.
- AAAA : représente l'année de création.
- NNNN : représente le numéro séquentiel.

## 6.3. Principe de fonctionnement

La fonction réalise les opérations suivantes :

1. Accéder à la feuille contenant les déclarations.
2. Récupérer l'année actuelle.
3. Rechercher la dernière ligne utilisée.
4. Parcourir les identifiants déjà enregistrés.
5. Identifier les codes correspondant à l'année actuelle.
6. Extraire leur partie numérique.
7. Déterminer le numéro le plus élevé.
8. Incrémenter ce numéro.
9. Construire et retourner le nouvel identifiant.

## 6.4. Pourquoi rechercher le numéro maximum ?

Supposons que la base contienne :

- PAN-2026-0001
- PAN-2026-0002
- PAN-2026-0004

Le prochain code doit être :

PAN-2026-0005

La fonction recherche donc le numéro maximum et non le nombre de lignes existantes.

Cela évite de réutiliser un numéro inférieur lorsqu'une déclaration a été supprimée.

## 6.5. Notions VBA utilisées

| Instruction ou fonction | Rôle |
|---|---|
| Year(Date) | Récupère l'année actuelle. |
| ThisWorkbook | Désigne le classeur contenant le code VBA. |
| Worksheets | Permet d'accéder à une feuille Excel. |
| Cells | Permet de désigner une cellule par ses coordonnées. |
| End(xlUp) | Permet de rechercher la dernière cellule utilisée en remontant une colonne. |
| For...Next | Permet de répéter un traitement. |
| Left() | Extrait les premiers caractères d'un texte. |
| Mid() | Extrait une partie d'un texte. |
| Val() | Convertit une partie numérique en valeur numérique. |
| Format() | Formate le numéro sur un nombre déterminé de chiffres. |

## 6.6. Macro de test

Une procédure de test a été créée pour appeler la fonction et afficher le prochain identifiant disponible.

Son rôle est de vérifier la génération du code sans créer réellement une nouvelle déclaration.

**Résultat attendu :** si aucun code n'existe pour l'année en cours, la fonction retourne le premier numéro de la série.

---

# 7. MACRO 2 — RÉCUPÉRATION DES INFORMATIONS D'UN ÉQUIPEMENT DANS PANNES

## 7.1. Type de programme

Procédure VBA.

## 7.2. Rôle

Cette procédure recherche un équipement dans le référentiel EQUIPEMENTS à partir de son code.

Elle récupère automatiquement sa désignation et son service pour compléter les informations de la déclaration.

## 7.3. Principe de fonctionnement

La procédure :

1. Reçoit le numéro de la ligne à traiter.
2. Accède à la feuille PANNES.
3. Lit le code équipement de la ligne concernée.
4. Accède à la feuille EQUIPEMENTS.
5. Recherche le code correspondant.
6. Si l'équipement existe, récupère ses informations.
7. Si l'équipement est introuvable, efface les anciennes informations et signale le problème.

## 7.4. Notions VBA utilisées

| Instruction ou méthode | Rôle |
|---|---|
| Dim | Déclare une variable. |
| Worksheet | Représente une feuille Excel. |
| Range | Représente une cellule ou une plage. |
| Set | Affecte un objet à une variable. |
| Trim() | Supprime les espaces inutiles au début et à la fin d'un texte. |
| Find() | Recherche une valeur dans une plage. |
| LookAt:=xlWhole | Exige une correspondance exacte. |
| Row | Récupère le numéro de ligne d'une cellule. |
| ClearContents | Efface le contenu sans supprimer la mise en forme. |
| Nothing | Indique qu'aucun objet n'a été trouvé. |

## 7.5. Macro de test

Une procédure de test a été créée pour exécuter manuellement la récupération sur une ligne déterminée.

Elle permet de vérifier que les informations sont correctement recherchées et transférées.

Cette méthode est utile pour tester une procédure indépendamment des événements automatiques.

---

# 8. ÉVÉNEMENT 1 — AUTOMATISATION DANS PANNES

## 8.1. Type de programme

Événement VBA : `Worksheet_Change`.

## 8.2. Rôle

Cet événement détecte automatiquement les modifications apportées à la feuille PANNES.

Dans notre application, il surveille la colonne contenant le code équipement.

Lorsqu'un code est modifié, il déclenche la procédure de récupération des informations correspondantes.

## 8.3. Emplacement

Ce code est placé dans le module de code de la feuille PANNES.

Il ne doit pas être placé dans le module standard Module_Pannes.

## 8.4. Principe de fonctionnement

1. Excel détecte une modification dans la feuille.
2. L'événement vérifie si la modification concerne la colonne surveillée.
3. Si la modification ne concerne pas cette colonne, il quitte la procédure.
4. Si elle la concerne, il désactive temporairement les événements.
5. Il appelle la procédure de récupération des informations.
6. Il réactive les événements.
7. En cas d'erreur, un message est affiché et les événements sont réactivés.

## 8.5. Notions VBA utilisées

| Instruction ou propriété | Rôle |
|---|---|
| Worksheet_Change | Détecte une modification dans une feuille. |
| Target | Représente la cellule ou la plage modifiée. |
| Intersect() | Vérifie si une modification concerne une zone déterminée. |
| Me | Désigne la feuille contenant l'événement. |
| EnableEvents | Active ou désactive les événements Excel. |
| For Each | Parcourt les cellules concernées. |
| On Error GoTo | Oriente le programme vers une gestion d'erreur. |
| Resume | Permet de reprendre l'exécution à un emplacement déterminé. |

## 8.6. Pourquoi désactiver les événements ?

La procédure modifie elle-même certaines cellules.

Ces modifications peuvent déclencher d'autres événements Excel.

La désactivation temporaire évite des déclenchements inutiles et des boucles d'événements.

Il faut toujours réactiver les événements à la sortie de la procédure, même lorsqu'une erreur survient.

---

# 9. MACRO 3 — RÉCUPÉRATION DES INFORMATIONS DANS LE FORMULAIRE

## 9.1. Type de programme

Procédure VBA.

## 9.2. Rôle

Cette procédure réalise la recherche de l'équipement sélectionné dans le formulaire SAISIE_PANNE.

Elle récupère automatiquement la désignation et le service de l'équipement sélectionné.

Elle évite à l'utilisateur de saisir manuellement des informations déjà disponibles dans le référentiel.

## 9.3. Principe de fonctionnement

1. Lire le code sélectionné dans le formulaire.
2. Rechercher ce code dans le référentiel des équipements.
3. Vérifier si l'équipement existe.
4. Si le code est trouvé, récupérer les informations correspondantes.
5. Si le code est absent ou introuvable, effacer les informations précédentes.
6. Signaler le problème lorsqu'un code inconnu est sélectionné.

## 9.4. Intérêt de cette automatisation

Cette procédure améliore la qualité des données enregistrées.

Elle permet notamment :
- D'éviter les erreurs de désignation.
- D'éviter les erreurs d'affectation au service.
- D'accélérer la déclaration.
- De conserver une cohérence entre les différentes feuilles.

---

# 10. ÉVÉNEMENT 2 — AUTOMATISATION DU FORMULAIRE

## 10.1. Type de programme

Événement VBA : `Worksheet_Change`.

## 10.2. Rôle

Cet événement détecte automatiquement la modification du code équipement dans le formulaire SAISIE_PANNE.

Lorsqu'un nouvel équipement est sélectionné, il lance la procédure de récupération des informations.

## 10.3. Emplacement

Il est placé dans le module de code de la feuille SAISIE_PANNE.

## 10.4. Principe de fonctionnement

1. L'utilisateur sélectionne un équipement.
2. Excel détecte la modification de la cellule surveillée.
3. L'événement vérifie que la modification concerne bien cette cellule.
4. Il désactive temporairement les événements Excel.
5. Il appelle la procédure de récupération.
6. La désignation et le service sont renseignés automatiquement.
7. Les événements Excel sont réactivés.

## 10.5. Résultat attendu

L'utilisateur sélectionne un équipement dans le formulaire.

Les informations correspondantes apparaissent automatiquement, sans qu'il ait besoin de les saisir.

**À retenir :** un événement VBA permet de déclencher une action en réaction à une opération effectuée dans Excel.

---

# 11. MACRO 4 — ENREGISTREMENT D'UNE PANNE

## 11.1. Type de programme

Procédure VBA.

## 11.2. Rôle

Cette procédure constitue le traitement principal de la déclaration des pannes.

Elle transfère les informations du formulaire SAISIE_PANNE vers la base de données PANNES.

Elle réalise également les contrôles nécessaires avant l'enregistrement.

## 11.3. Contrôle des champs obligatoires

Trois informations sont obligatoires :

- L'identification de l'équipement.
- Le déclarant.
- La description de la panne.

L'enregistrement est refusé lorsqu'une de ces informations est absente.

Cette vérification évite de créer des déclarations incomplètes qui seraient difficiles à exploiter.

## 11.4. Vérification de l'équipement

Avant de poursuivre, la procédure vérifie que le code sélectionné existe réellement dans le référentiel des équipements.

Cette vérification est importante, car une liste déroulante ne constitue pas à elle seule une garantie suffisante contre toutes les incohérences.

Le contrôle permet d'éviter l'enregistrement d'une déclaration associée à un équipement inexistant.

## 11.5. Confirmation de l'enregistrement

Avant d'écrire les données dans la base, la procédure demande une confirmation à l'utilisateur.

Deux possibilités sont proposées :

**Oui :**
- Le traitement d'enregistrement continue.
- Un identifiant est généré.
- Les informations sont transférées dans la base.
- Le formulaire est réinitialisé après l'enregistrement.

**Non :**
- Le traitement est interrompu.
- Aucune nouvelle déclaration n'est créée.
- Les informations restent disponibles dans le formulaire.

Cette confirmation permet d'éviter les validations accidentelles.

## 11.6. Génération de l'identifiant

La procédure appelle la fonction de génération du code panne.

Elle ne calcule donc pas elle-même le numéro.

Cette séparation des responsabilités est une bonne pratique de programmation : une fonction spécialisée réalise la génération de l'identifiant et la procédure d'enregistrement utilise son résultat.

## 11.7. Détermination de la prochaine ligne disponible

La procédure recherche la prochaine ligne libre dans la base de données.

Elle utilise la colonne des identifiants comme référence pour déterminer la dernière ligne occupée.

Cette méthode permet d'ajouter un nouvel enregistrement sans écraser les précédents.

## 11.8. Transfert des informations

Les informations du formulaire sont transférées vers les colonnes correspondantes de la base de données.

Certaines valeurs sont renseignées automatiquement :

- Le code panne.
- La date de détection.
- L'heure de détection.
- Le statut initial.

La cause identifiée reste vide au moment de la déclaration, car elle ne peut être renseignée qu'après le diagnostic.

La référence de l'ordre de travail sera ajoutée lors de l'association avec un OT.

La date de résolution sera renseignée lorsque la panne sera effectivement résolue.

## 11.9. Réinitialisation du formulaire

Après un enregistrement confirmé et réussi, la procédure efface les informations de saisie.

Cette opération permet de préparer le formulaire pour une nouvelle déclaration.

En revanche, lorsque l'utilisateur annule la confirmation, les informations ne sont pas effacées.

## 11.10. Notions VBA utilisées

| Instruction ou fonction | Rôle |
|---|---|
| If...Then | Vérifie une condition. |
| Exit Sub | Interrompt une procédure. |
| Find | Recherche l'existence d'un équipement. |
| MsgBox | Affiche une fenêtre de dialogue. |
| vbYesNo | Propose les réponses Oui et Non. |
| vbQuestion | Affiche une icône de question. |
| Date | Récupère la date actuelle. |
| Time | Récupère l'heure actuelle. |
| With...End With | Regroupe les opérations sur un même objet. |
| ClearContents | Efface le contenu des cellules. |

---

# 12. CRÉATION DU BOUTON D'ENREGISTREMENT

Un bouton de commande permet à l'utilisateur de lancer la procédure sans ouvrir l'éditeur VBA.

## 12.1. Procédure de création

1. Ouvrir la feuille SAISIE_PANNE.
2. Accéder à l'onglet Développeur.
3. Cliquer sur Insérer.
4. Choisir Bouton dans les contrôles de formulaire.
5. Dessiner le bouton.
6. Associer le bouton à la procédure d'enregistrement.
7. Modifier son texte.

Texte du bouton :

**ENREGISTRER LA PANNE**

## 12.2. Rôle du bouton

Le bouton constitue le point de déclenchement de la procédure d'enregistrement.

Il permet à l'utilisateur de lancer le traitement sans manipuler directement le code VBA.

## 12.3. Principe d'utilisation

L'utilisateur remplit le formulaire, vérifie les informations et clique sur le bouton.

Le programme réalise ensuite les contrôles et demande une confirmation avant de créer l'enregistrement.

---

# 13. NOTION DE FORMULAIRE ET DE BASE DE DONNÉES

La séparation entre SAISIE_PANNE et PANNES répond à un principe important de conception des applications de gestion.

## 13.1. Interface de saisie

SAISIE_PANNE est destinée à l'utilisateur.

Elle permet de :
- Sélectionner un équipement.
- Décrire une panne.
- Indiquer les symptômes.
- Choisir une nature.
- Définir une priorité.
- Déclencher l'enregistrement.

## 13.2. Base de données

PANNES conserve les informations enregistrées.

Elle constitue la source des données pour les futurs traitements :
- Suivi des pannes.
- Gestion des OT.
- Analyse des défaillances.
- Calcul des indicateurs.
- Élaboration des historiques.
- Tableaux de bord.

## 13.3. Pourquoi séparer ces deux fonctions ?

La séparation permet de :
- Réduire les modifications accidentelles.
- Contrôler les données avant leur enregistrement.
- Uniformiser la saisie.
- Automatiser les traitements.
- Faciliter l'évolution de l'application.

---

# 14. FORMULES EXCEL ET TRAITEMENTS VBA

Cette leçon utilise principalement VBA pour automatiser la déclaration.

Aucune formule Excel classique n'est nécessaire pour :
- Générer le code panne.
- Rechercher l'équipement.
- Récupérer la désignation.
- Récupérer le service.
- Transférer les données vers la base.
- Enregistrer la date et l'heure.

Ces opérations sont réalisées par les procédures VBA.

En revanche, une plage nommée est utilisée pour la liste déroulante des équipements.

Cette plage nommée fait référence à la liste des équipements disponibles dans le référentiel.

## 14.1. Différence entre formule Excel et instruction VBA

| Formule Excel | Instruction VBA |
|---|---|
| Placée dans une cellule. | Écrite dans une procédure ou une fonction. |
| Sert principalement aux calculs et aux traitements de cellules. | Sert à automatiser des opérations. |
| Peut se recalculer automatiquement. | S'exécute lorsqu'elle est appelée ou lorsqu'un événement se produit. |
| Exemple : SOMME(A1:A10). | Exemple : appel de la fonction de génération d'un code panne. |

**À retenir :** une application Excel peut utiliser simultanément les formules, les validations de données et les macros VBA.

---

# 15. GESTION DES ERREURS ET BONNES PRATIQUES

## 15.1. Contrôler les données avant traitement

Une macro ne doit pas enregistrer des informations incomplètes.

Les champs obligatoires doivent être vérifiés avant toute écriture dans la base.

## 15.2. Éviter les événements récursifs

Lorsqu'un événement modifie lui-même des cellules, il faut envisager la désactivation temporaire des événements Excel.

La propriété EnableEvents permet de contrôler cette activation.

La réactivation doit toujours être prévue, y compris lorsqu'une erreur survient.

## 15.3. Éviter les doublons d'identifiants

La génération des codes doit tenir compte des identifiants déjà utilisés.

Le numéro maximal existant est recherché avant de créer un nouvel identifiant.

## 15.4. Séparer les responsabilités

Chaque procédure doit avoir un rôle précis :

| Élément | Responsabilité |
|---|---|
| Fonction de génération | Produire le prochain identifiant. |
| Procédure de récupération dans PANNES | Rechercher les informations d'un équipement dans le contexte de la base. |
| Procédure de récupération dans le formulaire | Alimenter automatiquement le formulaire. |
| Événement de PANNES | Déclencher la récupération lors d'une modification. |
| Événement de SAISIE_PANNE | Déclencher la récupération dans le formulaire. |
| Procédure d'enregistrement | Contrôler et transférer les données. |
| Procédures de test | Vérifier individuellement les fonctionnalités. |

Cette organisation facilite la maintenance et la correction du programme.

## 15.5. Enregistrer le classeur au bon format

Le classeur doit être enregistré au format :

`.xlsm`

Ce format permet de conserver les macros VBA.

---

# 16. PLAN DE TEST ET VALIDATION

Les tests permettent de vérifier le bon fonctionnement de chaque fonctionnalité.

## 16.1. Tests de génération

| Situation | Résultat attendu |
|---|---|
| Aucun code existant pour l'année | Premier numéro de la série |
| Un premier code existe | Numéro suivant |
| Des numéros intermédiaires manquent | Numéro supérieur au maximum existant |

## 16.2. Tests de récupération des équipements

| Situation | Résultat attendu |
|---|---|
| Sélection d'un équipement existant | Désignation et service récupérés |
| Modification du code équipement | Informations actualisées |
| Suppression du code | Informations récupérées effacées |
| Code inexistant | Message d'erreur |

## 16.3. Tests de validation

| Situation | Résultat attendu |
|---|---|
| Code équipement vide | Enregistrement refusé |
| Déclarant vide | Enregistrement refusé |
| Description vide | Enregistrement refusé |
| Équipement inexistant | Enregistrement refusé |

## 16.4. Tests d'enregistrement

| Situation | Résultat attendu |
|---|---|
| Déclaration complète | Enregistrement effectué |
| Confirmation Oui | Panne enregistrée |
| Confirmation Non | Enregistrement annulé |
| Après enregistrement | Formulaire vidé |
| Après annulation | Informations conservées |

## 16.5. Bilan des tests réalisés

Les tests effectués pendant la formation ont confirmé le fonctionnement des éléments suivants :

- Génération du code panne.
- Récupération automatique des informations équipement.
- Sélection des équipements.
- Enregistrement d'une déclaration complète.
- Contrôle des trois champs obligatoires.
- Refus d'un équipement absent ou introuvable.
- Confirmation avant enregistrement.
- Annulation sans effacement du formulaire.
- Réinitialisation après enregistrement confirmé.

---

# 17. LIMITES ACTUELLES ET AMÉLIORATIONS À PRÉVOIR

La déclaration des pannes est fonctionnelle, mais plusieurs améliorations restent nécessaires avant de considérer le système comme entièrement finalisé.

## 17.1. Protection contre les doublons de déclaration

La confirmation Oui/Non évite une validation accidentelle, mais elle ne détecte pas deux déclarations portant sur le même événement.

Une règle de détection des doublons pourra être étudiée.

## 17.2. Gestion des identifiants

La fonction actuelle recherche le numéro maximal dans la base des pannes.

Pour une utilisation simultanée par plusieurs utilisateurs, une gestion centralisée des compteurs sera préférable.

## 17.3. Contrôle des données

Il faudra renforcer les contrôles concernant :
- La validité des priorités.
- La cohérence des dates.
- La qualité des descriptions.
- L'existence des équipements.
- La cohérence des statuts.

## 17.4. Gestion du cycle de vie

Les fonctions suivantes ne sont pas encore développées dans cette leçon :

- Mise en analyse.
- Diagnostic de panne.
- Enregistrement de la cause.
- Association à un OT.
- Suivi de l'intervention.
- Résolution.
- Clôture.

Elles feront l'objet de la suite de la formation.

---

# 18. SYNTHÈSE DES AUTOMATISMES DÉVELOPPÉS

| Automatisme | Type | Emplacement | Rôle |
|---|---|---|---|
| Génération du code panne | Fonction | Module_Pannes | Générer un identifiant unique |
| Test de génération | Procédure | Module_Pannes | Vérifier la génération |
| Récupération dans la base | Procédure | Module_Pannes | Récupérer les informations d'un équipement |
| Test de récupération | Procédure | Module_Pannes | Vérifier la recherche |
| Détection des modifications dans PANNES | Événement | Feuille PANNES | Déclencher la récupération automatique |
| Récupération dans le formulaire | Procédure | Module_Pannes | Alimenter automatiquement le formulaire |
| Détection des modifications du formulaire | Événement | Feuille SAISIE_PANNE | Déclencher la récupération à la sélection d'un équipement |
| Enregistrement d'une panne | Procédure | Module_Pannes | Contrôler et enregistrer une déclaration |

---

# 19. VOCABULAIRE TECHNIQUE

| Terme | Définition |
|---|---|
| Déclaration de panne | Signalement d'une défaillance constatée sur un équipement. |
| Code panne | Identifiant unique attribué à une déclaration. |
| Nature de panne | Famille technique de la défaillance. |
| Mode de défaillance | Manière dont la défaillance se manifeste. |
| Symptôme | Manifestation observable de la défaillance. |
| Priorité | Niveau d'urgence attribué au traitement de la panne. |
| Base de données | Ensemble organisé des informations enregistrées. |
| Formulaire | Interface destinée à la saisie des informations. |
| Événement VBA | Action déclenchant automatiquement une procédure. |
| Validation de données | Mécanisme limitant les valeurs acceptées dans une cellule. |
| Identifiant unique | Code permettant de distinguer un enregistrement des autres. |
| Référentiel | Ensemble de données servant de source de référence à l'application. |

---

# 20. CONCLUSION

Cette leçon a permis de développer une première fonctionnalité automatisée de gestion de la maintenance corrective.

L'application dispose désormais :

- D'une base de données des pannes.
- D'un formulaire de déclaration distinct.
- De listes déroulantes.
- D'une récupération automatique des informations équipement.
- D'une génération automatique des codes panne.
- De contrôles de saisie.
- D'un mécanisme de confirmation.
- D'un enregistrement automatisé par VBA.

L'architecture mise en place constitue la base du futur système de suivi des pannes.

La prochaine étape sera consacrée à la gestion du cycle de vie d'une panne, depuis sa déclaration jusqu'à sa résolution et sa clôture.

---

**Fin de la leçon 6 — Automatisation VBA de la déclaration des pannes.**
