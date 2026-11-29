# Support technique de formation -- Gestion des interventions

## 1. Finalité

La gestion des interventions organise le traitement d'un besoin de
maintenance depuis son signalement jusqu'à la clôture des travaux. Le
système GMI utilise trois objets principaux : - **DI -- Demande
d'intervention** : expression initiale d'un problème ou d'un besoin ; -
**OT -- Ordre de travail** : autorisation et organisation du travail à
réaliser ; - **CRI -- Compte rendu d'intervention** : trace des travaux
réellement effectués et de leurs résultats.

La DI ne doit pas être confondue avec l'OT : une DI décrit le besoin ;
l'OT organise l'intervention.

## 2. Cycle de vie d'une demande d'intervention

Les statuts utilisés dans le code sont : - `Nouvelle` - `En analyse` -
`Validée` - `Rejetée` - `En attente` - `OT créé`

Le code `Changer_Statut_DI` applique les transitions suivantes : - vide
→ Nouvelle ; - Nouvelle → En analyse ; - En analyse → Validée, Rejetée
ou En attente ; - En attente → En analyse. Les états Validée, Rejetée et
OT créé sont bloqués dans cette procédure.

**Règle de gestion :** seule une DI en analyse peut être validée,
rejetée ou mise en attente par les procédures dédiées. La validation est
effectuée par `Valider_DI`, qui renseigne aussi la date de validation en
colonne O. Pour la mise en attente et le rejet, le motif est stocké en
colonne P.

## 3. Données nécessaires à une DI

D'après `Verifier_Champs_Obligatoires` et `Creer_DI`, les champs
obligatoires contrôlés sont : - colonne B : date de demande ; - colonne
D : demandeur ; - colonne E : service demandeur ; - colonne F : code
équipement ; - colonne J : description du problème.

La macro `Creer_DI` vérifie également que le code équipement existe dans
la première colonne de `EQUIPEMENTS` et qu'un numéro DI n'a pas déjà été
affecté à la ligne.

Le code fourni ne contrôle pas explicitement `IsDate` sur la date de DI
avant d'utiliser `Year`. Il faut donc s'assurer que la date est bien une
date Excel valide au moment de la saisie.

## 4. Numérotation des DI

Le format généré est `DI-AAAA-NNNN`. Le code récupère l'année à partir
de la date de demande et lit le numéro dans `COMPTEUR_DI!C2`. Il écrit
ensuite le numéro lu dans `COMPTEUR_DI!B2` et la date du jour dans
`COMPTEUR_DI!E2`.

**Point de vérification important :** `Creer_DI` ne modifie pas
directement `C2`. Il faut vérifier dans le classeur si `C2` est une
formule calculée à partir de `B2` ou si un autre mécanisme incrémente
cette cellule. Sans cette vérification, il n'est pas possible de
garantir que deux créations successives produiront des numéros
différents.

## 5. Analyse et décision

La priorité est lue en colonne L de `DEMANDES_INTERVENTION`. Les macros
`Controle_Priorite_DI`, `Compter_DI_Critiques` et
`Identifier_DI_Critiques` permettent respectivement : - d'afficher une
alerte lorsqu'une DI est critique ; - de compter les DI critiques ; -
d'afficher les numéros et équipements des DI critiques.

Les procédures de diagnostic et de recherche (`Rechercher_DI`) sont des
outils de consultation. La recherche simple et les macros de
comptage/identification parcourent les lignes 2 à 21 : cette plage est
fixe dans le code fourni. Elle devra être adaptée si le tableau dépasse
cette plage.

## 6. Création d'un OT correctif

`Creer_OT` demande le numéro de DI et recherche cette référence dans la
colonne A de `DEMANDES_INTERVENTION`.

Conditions : 1. la DI doit exister ; 2. son statut doit être `Validée` ;
3. aucun OT ne doit déjà être associé à cette DI dans la colonne B de
`ORDRES_TRAVAIL`.

Le numéro OT est de la forme `OT-AAAA-NNNN`. L'année utilisée est
l'année courante au moment de la création (`Year(Date)`), et non
nécessairement l'année de la DI.

La macro copie dans `ORDRES_TRAVAIL` les informations de la DI : - DI
liée en colonne B ; - date de création en C ; - type de travaux en D ; -
priorité en E ; - équipement en F ; - désignation en G ; - localisation
en H ; - description en I ; - statut initial `À planifier` en M.

Elle met ensuite la DI au statut `OT créé`, actualise le compteur OT et
appelle `Enregistrer_Historique_OT`.

## 7. Cycle de vie de l'OT

Les statuts manipulés par les procédures sont : - `À planifier` -
`Planifié` - `En cours` - `Suspendu` - `Reporté` - `Terminé` - `Annulé`

Transitions codées : - `Planifier_OT` : `À planifier` ou `Reporté` →
`Planifié` ; - `Demarrer_OT` : `Planifié` → `En cours` et enregistre la
date/heure réelle de début en N ; - `Suspendre_OT` : `En cours` →
`Suspendu`, avec motif en Q ; - `Reprendre_OT` : `Suspendu` → `En cours`
; - `Reporter_OT` : `Planifié` → `Reporté`, avec motif en Q ; -
`Annuler_OT` : annule un OT dans l'un des états `À planifier`,
`Planifié`, `En cours`, `Suspendu` ou `Reporté`, avec motif en Q ; -
`Terminer_OT` : `En cours` → `Terminé`, sous les conditions décrites
plus loin.

La planification demande un responsable, une date prévisionnelle de
début et une date prévisionnelle de fin. La macro vérifie le format des
dates et que la date de fin n'est pas antérieure à la date de début.
Elle ne vérifie pas que les dates sont dans le futur.

## 8. Clôture et compte rendu

### OT correctif

Pour un OT qui n'est pas identifié comme préventif (`R` différent de
`PREVENTIF`), `Terminer_OT` : 1. exige un OT en cours et une date réelle
de démarrage valide ; 2. interdit un second CRI pour le même OT ; 3.
demande le technicien, les travaux, la cause, le diagnostic, les actions
correctives, les pièces, les essais et les recommandations ; 4. accepte
les observations comme facultatives ; 5. calcule la durée entre la
date/heure de début réelle (N) et l'instant de clôture ; 6. crée un
numéro CRI `CRI-AAAA-NNNN` ; 7. renseigne les colonnes A à M de
`COMPTES_RENDU_INTERVENTION` ; 8. met à jour le compteur CRI ; 9.
inscrit la date de fin en O, le statut `Terminé` en M et ajoute un
événement à l'historique OT.

La durée est calculée en heures décimales et arrondie à deux décimales
dans le CRI.

### OT préventif

Si la colonne R de l'OT contient `PREVENTIF`, la procédure suit un autre
chemin : - un CRI associé à l'OT doit déjà exister ; - la macro ne crée
pas de deuxième CRI ; - elle clôture l'OT, enregistre l'historique et
appelle `Traiter_Cloture_OT_Preventif` pour actualiser le plan
préventif.

Cette séparation est essentielle : le CRI préventif est créé par
`Creer_CRI_Preventif`, avant la clôture de l'OT.

## 9. Historique et consultation

`Enregistrer_Historique_OT` ajoute une ligne dans `HISTORIQUE_OT` avec
: - identifiant séquentiel ; - numéro OT ; - ancien statut ; - nouveau
statut ; - date ; - heure ; - motif ; - nom d'utilisateur Excel
(`Application.UserName`).

`Rechercher_Intervention` utilise la feuille
`CONSULTATION_INTERVENTIONS`. L'utilisateur saisit en B3 un numéro de DI
ou d'OT. La macro renseigne les cellules B5:B24 avec les informations
disponibles de la DI, de l'OT et du CRI.

## 10. Indicateurs et pilotage

Le tableau de bord des interventions est ouvert par
`Ouvrir_Tableau_De_Bord`. Les formules et la structure détaillée du
tableau de bord ne sont pas présentes dans le code Module 1 transmis ;
ce support ne leur attribue donc pas de formule non vérifiée.

Les indicateurs de gestion à suivre dans un système de maintenance sont
notamment : - volume des DI reçues ; - répartition des DI par statut et
priorité ; - nombre d'OT créés ; - OT en cours, terminés, reportés ou
annulés ; - durée d'arrêt ; - respect des dates planifiées ; - qualité
et complétude des CRI.

## 11. Contrôles et limites identifiés dans le code

1.  Plusieurs macros de test et messages affichent encore le terme
    `GMAO`, alors que le nom du système est GMI. Cela concerne notamment
    `Test_GMI`, `Controle_Priorite_DI`, `Compter_DI_Critiques`,
    `Identifier_DI_Critiques` et plusieurs macros de recherche/contrôle.
2.  `Rechercher_DI`, `Compter_DI_Critiques` et `Identifier_DI_Critiques`
    parcourent les lignes 2 à 21 uniquement.
3.  `Creer_DI` ne vérifie pas explicitement que la date est valide avant
    d'appeler `Year`.
4.  Le mécanisme exact d'incrémentation du compteur DI doit être
    confirmé dans le classeur (voir section 4).
5.  `Changer_Statut_DI` peut faire passer une DI d'En analyse à Validée
    sans renseigner la date de validation en colonne O. Pour conserver
    cette date, utiliser `Valider_DI`.
6.  La clôture corrective comporte un gestionnaire d'erreur, mais le
    code fourni ne met pas en place une transaction complète de retour
    arrière si une erreur survient après certaines écritures. Il faut
    vérifier les données après une erreur de clôture.
7.  `Terminer_OT` calcule une durée pour le chemin préventif, mais ce
    chemin conserve le CRI existant et ne réécrit pas sa durée ; la
    durée du CRI préventif dépend donc de sa création en amont.

## 12. Compétences à acquérir

À la fin de la formation, l'apprenant doit pouvoir : - distinguer DI, OT
et CRI ; - appliquer le circuit d'analyse et de validation ; - contrôler
les informations obligatoires ; - créer et planifier un OT ; - suivre
les changements de statut ; - produire un CRI exploitable ; - comprendre
la traçabilité assurée par l'historique ; - interpréter les principales
informations de suivi.
