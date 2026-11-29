# Support technique de formation -- Gestion de la maintenance préventive (Module 7)

## 1. Objectif du module

La maintenance préventive consiste à réaliser des opérations planifiées
afin de réduire la probabilité de défaillance et de maintenir les
équipements dans un état de fonctionnement acceptable.

Dans le GMI, le processus est organisé autour d'un plan préventif
associé à un équipement et à une opération de maintenance. Le plan
définit le déclenchement, la périodicité, la référence de calcul et la
prochaine échéance.

## 2. Référentiels nécessaires

### Équipements

Le code VBA vérifie l'existence d'un équipement dans la feuille
`EQUIPEMENTS`, colonne A. Les plans conservent le code équipement ; la
désignation peut être récupérée à partir du référentiel.

### Opérations préventives

La feuille `OPERATIONS_PREVENTIVES` contient les opérations
réutilisables. Le code de création de plan recherche le code opération
dans la colonne A de cette feuille.

Une opération décrit le travail à réaliser : inspection, contrôle,
nettoyage, graissage, réglage, remplacement, essai ou mesure, selon le
référentiel utilisé dans le classeur.

## 3. Structure d'un plan préventif

La table `T_PlansPreventifs` de `PLANS_PREVENTIFS` utilise les colonnes
suivantes :

  Colonne   Champ
  --------- ----------------------------
  A         CODE_PLAN
  B         CODE_EQUIPEMENT
  C         CODE_OPERATION
  D         DESIGNATION_EQUIPEMENT
  E         DESIGNATION_OPERATION
  F         DATE_DEBUT_PLAN
  G         MODE_DECLENCHEMENT
  H         PERIODICITE_VALEUR
  I         PERIODICITE_UNITE
  J         DATE_DERNIERE_REALISATION
  K         INDEX_DERNIERE_REALISATION
  L         PROCHAINE_ECHEANCE_DATE
  M         PROCHAIN_INDEX_ECHEANCE
  N         RESPONSABLE_PLAN
  O         STATUT_PLAN
  P         CONSIGNES_SPECIFIQUES
  Q         OBSERVATIONS

Les statuts de plan traités par les procédures sont `ACTIF`, `SUSPENDU`,
`TERMINE` et `ARCHIVE`. Les procédures de suspension, réactivation et
annulation modifient le statut selon les règles définies dans le code.

## 4. Deux modes de déclenchement

### 4.1 Déclenchement calendaire

L'échéance est calculée à partir d'une date de référence et d'une
périodicité exprimée en : - jour ; - semaine ; - mois ; - année.

La procédure `Actualiser_Echeances_Preventives` utilise en priorité la
date de dernière réalisation (J), puis la date de début du plan (F) si
aucune date de réalisation n'est disponible. Elle écrit la prochaine
échéance dans L.

Exemples conceptuels : - périodicité 7 jours : date de référence + 7
jours ; - périodicité 1 mois : date de référence + 1 mois ; -
périodicité 1 année : date de référence + 1 année.

### 4.2 Déclenchement par compteur

L'échéance dépend d'un index d'utilisation, par exemple : - heures de
fonctionnement ; - cycles.

Le système utilise les relevés valides de `RELEVES_COMPTEURS`. La
prochaine échéance est calculée par :

**Prochain index d'échéance = index de référence + périodicité**

Le type de compteur est contrôlé. Un relevé dont l'index est inférieur
au dernier index valide est refusé par `Enregistrer_Releve_Compteur`.

## 5. Relevés de compteurs

La table `T_RelevesCompteurs` de `RELEVES_COMPTEURS` est alimentée par
`Enregistrer_Releve_Compteur`.

Les informations enregistrées comprennent : - identifiant du relevé ; -
code équipement ; - date et heure ; - type de compteur ; - valeur de
l'index ; - unité ; - agent releveur ; - observations ; - statut
`VALIDE`.

La fonction `DernierIndex` parcourt les relevés et renvoie l'index
valide ayant la date/heure la plus récente pour l'équipement et le type
de compteur demandés. Elle renvoie 0 lorsqu'aucun relevé valide n'est
trouvé.

**Point de vigilance :** le code compare les dates et heures des relevés
pour déterminer le plus récent. La qualité du résultat dépend donc de la
cohérence des dates et heures enregistrées.

## 6. Création d'un plan

`Creer_Plan_Preventif` : 1. demande le code équipement et vérifie son
existence ; 2. demande le code opération et vérifie sa présence dans
`OPERATIONS_PREVENTIVES` ; 3. interdit un doublon pour le même
équipement et la même opération lorsqu'un plan est déjà `ACTIF` ou
`SUSPENDU` ; 4. demande le mode `CALENDRIER` ou `COMPTEUR` ; 5. contrôle
l'unité ou le type de compteur ; 6. pour un plan compteur, exige un
relevé valide et un index de référence positif ; 7. demande une
périodicité entière positive ; 8. demande la date de début et les
informations complémentaires ; 9. génère un code `PLAN-AAAA-NNNN` avec
le compteur `PLAN` de `COMPTEURS_GMI` ; 10. enregistre le plan et
prépare son échéance.

Un plan terminé ou archivé n'est pas considéré comme un doublon bloquant
par la règle de contrôle visible dans le code.

## 7. Calcul et actualisation des échéances

`Actualiser_Echeances_Preventives` parcourt les lignes de la table des
plans et traite les plans actifs. Les plans suspendus ne sont pas
recalculés par cette procédure.

Pour un plan calendaire, elle calcule la date en L. Pour un plan
compteur, elle calcule l'index en M à partir de l'index de référence et
de la périodicité.

La procédure `Actualiser_Planning_Preventif` actualise la feuille de
planning à partir des plans et des échéances. Les données du planning
permettent de distinguer les échéances à venir et échues, selon le mode
de déclenchement.

## 8. Génération des OT préventifs

`Generer_OT_Preventifs` identifie les plans actifs arrivés à échéance et
génère les OT préventifs correspondants, en évitant de créer un OT en
double pour une même échéance selon les contrôles de la fonction
`OTPreventifExiste`.

Les OT préventifs sont enregistrés dans `ORDRES_TRAVAIL` et identifiés
par : - origine en colonne R : `PREVENTIF` ; - code plan en S ; - date
d'échéance calendaire en T ; - index d'échéance en U.

Le statut initial est `À planifier`. Les champs spécifiques permettent
de relier l'ordre de travail au plan qui l'a généré.

## 9. Traitement d'un OT préventif

L'OT préventif suit le cycle de traitement d'un OT : planification,
démarrage, exécution, compte rendu et clôture.

Le CRI préventif est créé par `Creer_CRI_Preventif`. La procédure : -
vérifie que l'OT existe ; - vérifie son origine `PREVENTIF` et son
statut `En cours` ; - empêche la création d'un second CRI pour le même
OT ; - recueille les informations du technicien et les informations de
réalisation ; - génère un numéro CRI ; - écrit le compte rendu et met à
jour le compteur.

À la clôture, `Terminer_OT` vérifie qu'un CRI existe déjà pour l'OT
préventif. Il ne crée pas un second CRI. Il appelle
`Traiter_Cloture_OT_Preventif`.

## 10. Actualisation du plan après réalisation

`Traiter_Cloture_OT_Preventif` : - retrouve le plan associé à l'OT ; -
enregistre la date de réalisation ; - pour un plan calendaire, calcule
la prochaine date ; - pour un plan compteur, récupère le dernier index
valide et calcule le prochain index ; - actualise la ligne
correspondante du planning ; - ajoute un événement `REALISATION` dans
`HISTORIQUE_PREVENTIF` ; - renseigne la date de mise à jour du plan sur
l'OT.

Le plan reste dans son cycle de vie ; la réalisation d'un OT ne signifie
pas automatiquement que le plan est terminé.

## 11. Suspension, réactivation et annulation des plans

Les procédures dédiées sont : - `Suspendre_Plan_Preventif` : met un plan
en suspension ; - `Reactiver_Plan_Preventif` : réactive un plan suspendu
; - `Annuler_Plan_Preventif` : applique l'annulation prévue par le code
; - `Actualiser_Systeme_Preventif` : lance les actualisations regroupées
du système préventif.

Une suspension doit être distinguée d'une annulation : un plan suspendu
peut être réactivé ; un plan annulé ne doit pas être traité comme un
plan actif.

## 12. Historique et tableau de bord

`Enregistrer_Historique_Preventif` ajoute les événements de suivi dans
`HISTORIQUE_PREVENTIF`. `Actualiser_Tableau_Bord_Preventif` calcule les
indicateurs du tableau de bord préventif à partir des données du
système.

Les indicateurs suivis dans le classeur comprennent notamment : - nombre
de plans actifs ; - nombre de plans suspendus ; - échéances à venir ; -
échéances échues ; - OT préventifs en cours ; - OT préventifs terminés
; - taux de réalisation préventive.

Le taux de réalisation observé dans le tableau de bord doit être
interprété selon sa formule actuelle. Dans l'état de travail communiqué,
il correspond au rapport des OT préventifs terminés sur les OT
préventifs générés (terminés + en cours), et non à un taux global de
respect de toutes les échéances planifiées.

## 13. Logique de gestion complète

Référentiel équipement + opération → plan actif → calcul d'échéance →
planning → génération OT → planification et démarrage → exécution → CRI
→ clôture → mise à jour du plan → historique → indicateurs.

## 14. Contrôles à maîtriser

-   Un équipement doit exister dans `EQUIPEMENTS`.
-   Une opération doit exister dans `OPERATIONS_PREVENTIVES`.
-   Un plan actif ou suspendu ne doit pas être dupliqué pour le même
    couple équipement/opération.
-   Une périodicité doit être un entier strictement positif.
-   Un plan compteur doit disposer d'un relevé valide.
-   Un index de compteur ne doit pas diminuer.
-   Un OT préventif doit être associé à son plan.
-   Un CRI préventif doit exister avant la clôture de l'OT préventif.
-   Les actualisations doivent être relancées après les opérations qui
    modifient les échéances ou les réalisations.

## 15. Compétences attendues

L'apprenant doit pouvoir concevoir un plan préventif, choisir un mode de
déclenchement, exploiter les relevés de compteurs, suivre les échéances,
traiter les OT préventifs et interpréter les indicateurs de performance.
